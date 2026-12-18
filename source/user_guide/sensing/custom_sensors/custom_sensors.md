# Writing a custom sensor

This page is for advanced users adding a new sensor type. It is the author's counterpart to the {doc}`sensor pipeline <sensor_pipeline>`, which describes how sensors execute at runtime; here the focus is the interface you implement, the shape and dtype contracts each override must honor, and how the framework pairs your sensor with its options automatically. If you only want to *use* the built-in sensors, start with {doc}`/user_guide/sensing/index` instead.

The base classes live in `genesis/engine/sensors/base_sensor.py`. In almost every case, derive your array from `SimpleSensorArray` and your handle from `SimpleSensor`, and override only the hooks you need. Derive directly from `SensorArray` only for a sensor that bypasses the standard pipeline entirely, as the built-in cameras do through `CameraSensorArray`.

## Minimal working example

A complete sensor is three classes: a user-facing options dataclass, an *array* holding the per-field aggregate tensors of every sensor of the type and running the per-step computation over all of them at once, and the *handle* the user receives from `link.add_sensor(...)` / `entity.add_sensor(...)` / `scene.add_sensor(...)`. The following proximity sensor reports the distance from an attached link to the world origin, clamped to a maximum range. It is enough to be usable through `link.add_sensor(...)`, and it inherits every imperfection feature (noise, bias, random walk, delay, jitter, history) from `SimpleSensorArray`, which applies them uniformly.

```python
# my_plugin/options.py
from genesis.options.sensors.options import RigidSensorOptionsMixin, SimpleSensorOptions


class MyProximity(
    RigidSensorOptionsMixin["MyProximitySensor"],
    SimpleSensorOptions["MyProximitySensor"],
):
    max_range: float = 1.0  # meters
```

```python
# my_plugin/sensor.py
import torch

import genesis as gs
from genesis.engine.sensors.base_sensor import (
    FieldSpec,
    RigidSensorArrayMixin,
    RigidSensorMixin,
    Sensor,
    SimpleSensor,
    SimpleSensorArray,
)

from .options import MyProximity


class MyProximitySensorArray(RigidSensorArrayMixin, SimpleSensorArray[MyProximity, torch.Tensor]):
    def build(self, n_envs: int) -> None:
        # The manager calls build() once per array after every sensor of the type is added. Stack the parameters of
        # all of them into one tensor so one computation runs over every sensor.
        super().build(n_envs)
        self.max_range = torch.tensor(
            [sensor.options.max_range for sensor in self._sensors], dtype=gs.tc_float, device=gs.device
        )

    def _get_field_specs(self, sensor: Sensor) -> FieldSpec:
        return FieldSpec((1,), elem_ndim=0)  # one float scalar per sensor; aggregate shape (B, n_sensors)

    def _update_raw_data(self, raw_data: torch.Tensor) -> None:
        pos = self.solver.get_links_pos(self.links_idx)  # ([B,] n_sensors, 3)
        if self.solver.n_envs == 0:
            pos = pos[None]  # (1, n_sensors, 3)
        dist = pos.norm(dim=-1).clamp(max=self.max_range)  # (B, n_sensors)
        raw_data.copy_(dist)  # write in place into the array-owned buffer


class MyProximitySensor(RigidSensorMixin, SimpleSensor[MyProximity, MyProximitySensorArray]):
    pass
```

The rest of this page explains why each piece exists and which additional hooks the more elaborate sensors override.

## Classes you write

Every sensor contributes the same three artifacts, plus two optional ones.

- **Options class:** a public dataclass carrying every per-sensor parameter, inheriting `SimpleSensorOptions` (or the appropriate mixin). It is generic-parameterized with the handle class as a forward reference, `SimpleSensorOptions["MyProximitySensor"]`. This is the only object the user constructs.
- **Array class:** the implementation. One instance exists per sensor type and scene; it owns every tensor of the type and computes one step for all its sensors at once. It inherits `SimpleSensorArray[OptionsT]` and overrides the hooks below.
- **Handle class:** what `scene.add_sensor(...)` returns. It inherits `SimpleSensor[OptionsT, ArrayT]` and is usually an empty class body: `read`, `read_ground_truth`, `start_recording` and every setter are inherited and delegate to the array with the sensor's per-array index. Add a method only for a per-sensor query of your own (the surface distance probe exposes its nearest points this way), delegating to the array with `self._idx_local`.
- **A `NamedTuple` return type (optional):** declare one when the sensor returns several tensors, and pass it as the second type parameter of the array. See [Returning a NamedTuple](#returning-a-namedtuple).
- **A `SharedSensorContext` subclass (optional):** declare one only when this sensor shares an expensive resource with *other* sensor types, and fetch it from the manager in the array's `build`. See [Sharing a resource across sensor types](#sharing-a-resource-across-sensor-types).

The generic signatures are `SensorArray[OptionsT, DataT]` and `Sensor[OptionsT, ArrayT]`: options first, then the data type for the array (`DataT` defaults to `torch.Tensor`) and the array type for the handle.

## Registration is automatic

Sensors are never registered by hand. When a `Sensor` subclass names its options class as the first type parameter, `Sensor.__init_subclass__` records the pairing in `SensorManager.SENSOR_TYPES_MAP` the moment the class body runs, and the array class named as the second parameter is what the manager constructs for that type. The user then only ever constructs the options instance and hands it to `add_sensor(...)` of a link, an entity, or the scene, which resolves the handle class, constructs the array of the type on its first sensor, and returns the handle.

That leaves two supported placements:

- **In-tree (built-in sensors):** options in `genesis/options/sensors/*.py`, array and handle in `genesis/engine/sensors/*.py`. Both are imported through their package `__init__`, so the pairing is registered at import.
- **Out-of-tree (third-party plugins):** put your options and sensor in sibling submodules of one package (for example `my_plugin/options.py` and `my_plugin/sensor.py`). As long as your code imports the options module before constructing the options, the framework resolves the handle class transparently on the first `add_sensor(...)` call.

:::{note}
`__init_subclass__` also enforces the contract: a concrete handle that declares its own options class must also declare its array type, and a violation raises `TypeError` at class-definition time, before any scene is built.
:::

## Required overrides

One override is required of every concrete ring-pipeline array, and `SimpleSensorArray` adds a second.

- **`_get_field_specs(self, sensor) -> FieldSpec | DataT`:** declares the shape, dtype, and packing layout of what `read()` produces for `sensor` via `FieldSpec(shape, dtype=None, elem_ndim=None)`. `dtype` defaults to `gs.tc_float` at build time and is per-field, so a `NamedTuple` sensor can freely mix dtypes across fields (for example `uint8` RGB and `float32` depth). `elem_ndim` controls how heterogeneous per-sensor shapes pack along the aggregate axis: leave `None` for fixed-shape sensors (`(B, n_sensors, *shape)`), set `elem_ndim=1` to pack variable-length vectors (`(B, total_probes, 3)`), or set `elem_ndim=0` to pack variable-length scalars (`(B, total_elements)`). Optional fields may return `None` for sensors that disable them.
- **`_update_raw_data(self, raw_data)`:** the `SimpleSensorArray` computation producing the *ground-truth* value of every sensor of the type at the current step. This is its single abstract producing hook.

`raw_data` is already structured as `DataT` — a single `(B, count, *elem_shape)` tensor for single-field arrays, or a `NamedTuple` of per-field aggregate tensors for multi-field arrays. Always populate its tensors in place:

```python
def _update_raw_data(self, raw_data: torch.Tensor) -> None:
    pos = self.solver.get_links_pos(self.links_idx)  # ([B,] n_sensors, 3)
    if self.solver.n_envs == 0:
        pos = pos[None]
    raw_data.copy_(pos)  # (B, n_sensors, 3) for FieldSpec((3,))
```

Hooks are called once per type per step, never per sensor and never per environment, so vectorize accordingly.

## Choosing a base class

| Base | When to use |
|---|---|
| `SimpleSensorArray[OptionsT]` + `SimpleSensor[OptionsT, ArrayT]` | Almost always. The standard per-step pipeline: raw, physics imperfections, transform, hardware imperfections, post-process, delay sampling. |
| `SimpleSensorArray[OptionsT, DataT]` + `SimpleSensor[OptionsT, ArrayT]` | Same pipeline, but `read()` returns an instance of `DataT`, a `NamedTuple`, instead of a single tensor. The IMU is the canonical example. |
| `CameraSensorArray[OptionsT]` + `CameraSensor[OptionsT, ArrayT]` | Camera-style sensors that render an image on `read()`. See [Camera-style sensors](#camera-style-sensors). |
| `SensorArray[OptionsT, DataT]` + `Sensor[OptionsT, ArrayT]` | Only when neither standard pipeline fits. Implement `_update_cache` yourself, or set `has_ring_pipeline = False` and override `read` for a type computing its data on read. |

Mixins compose onto the base:

- **`RigidSensorOptionsMixin` / `KinematicSensorOptionsMixin`:** on the options side, for sensors attached to a `RigidEntity` or any `KinematicEntity` respectively. Combine with `SimpleSensorOptions` through multiple inheritance.
- **`LinkAttachedSensorArrayMixin`:** on the array side, for any sensor attached to a link: per-environment pose offsets `offsets_pos` / `offsets_quat` (backed by `SensorsLinksInfo` when `use_qd_storage = True`). `RigidSensorArrayMixin` adds the rigid `solver` and the global `links_idx` tensor; `KinematicSensorArrayMixin` buckets the sensors per kinematic solver in `solver_groups`.
- **`LinkAttachedSensorMixin` / `LinkPoseSensorMixin` / `RigidSensorMixin`:** on the handle side, exposing `sensor.link`, `sensor.link_idx`, and `set_pos_offset` / `set_quat_offset`.

## Build-time tables

Everything the hooks read is born in `build(self, n_envs: int)`, from all the sensors at once: solver and link references, per-sensor parameters stacked into tensors (`links_idx`, `thresholds`, `max_range`), per-sensor offsets, filter coefficients, and Python flags that gate slow paths. The constructor holds nothing but the resources `destroy` must release after an aborted build (a renderer handle, for instance).

Inside `build(self, n_envs)`, `self._sensors` is the list of handles of the type in insertion order, indexed by each handle's `idx_local` (while `sensor.idx` is its scene-wide ordinal rank in `scene.sensors`), `self.n_envs_` is the allocated batch size (`1` when `n_envs == 0`), and every option is `sensor.options`. Call `super().build(n_envs)` first: `SensorArray.build` resolves every field's layout and allocates the per-field caches, rings, and delay tables, and each mixin stacks its own tables before yours.

`SensorArray.build` stacks the read jitter of every sensor (`jitter_ts`), and `SimpleSensorArray.build` allocates per-field imperfection tables (`noise`, `bias`, `random_walk`, `resolution`) with the matching `has_any_*` flags for every floating-point intermediate field (leaving integer and boolean fields untouched). Array-level setters follow the solver API: `(value, sensors_idx=None, envs_idx=None)` writes the selected sensors (all sensors when `sensors_idx is None`) across the active floating-point fields for the selected environments, and handle setters delegate with `sensors_idx=self._idx_local`. Follow the same pattern via `SensorArray._set_field` for a setter of your own. Array-level getters such as `SensorArray.read(sensors_idx=None, envs_idx=None, *, is_ground_truth=False, copy=True)` likewise accept `sensors_idx` and `copy: bool | None = True` (`copy=True` returns fresh tensors, `copy=None` returns a view when zero-copy allows it, and `copy=False` raises if allocation is required). Debug visualization is also batched per array: override `SensorArray._update_markers(self, markers, envs_idx)` to update markers for all `self._debug_sensors_idx` sensors at once.

## Optional pipeline hooks

`SimpleSensorArray` runs a fixed per-step pipeline and gives every stage a default. Override a stage only when your sensor needs it. The stages run per branch, in this order:

- **Ground-truth branch:** `_update_raw_data`, then `_apply_transform(is_measured=False)`, then `_post_process(is_measured=False)`.
- **Measured branch:** `_update_raw_data`, then `_apply_physics_imperfections`, then `_apply_transform(is_measured=True)`, then `_apply_hardware_imperfections`, then `_post_process(is_measured=True)`, then delay sampling.

Both branches keep their own intermediate-space timeline ring holding post-transform, pre-hardware-imperfection values, so a stateful `_apply_transform` filter always reads previous slots that are clean of hardware noise. The distinction between the three noise stages is where the perturbation physically originates.

- **`_apply_physics_imperfections(self, measured_slot_0, timeline)`:** random fluctuation of the underlying phenomenon that the simulator does not model (genuine drift, fine-scale turbulence on the field). Measured-only, applied before `_apply_transform`, so it propagates through the response model on later steps. Default: no-op.
- **`_apply_transform(self, data, timeline, *, is_measured)`:** a coordinate transform and/or a stateful response model of the *sensor element* (thermal mass, RC time constant, mechanical bandwidth). Called on both branches; the coordinate part runs unconditionally, and you gate an element-specific effect that must not appear in ground truth on `if is_measured:`. Mutate `data` in place; read history with `timeline.at(1)`, `timeline.at(2)`. The temperature-grid sensor uses this for an RC filter, and the tactile arrays use it for spatial crosstalk and viscoelastic hysteresis.
- **`_apply_hardware_imperfections(self, measured_slot_0)`:** the perturbations the readout electronics introduce at the sensor output. `SimpleSensorArray` already implements `noise`, `bias`, `random_walk`, and `resolution` here, gated by the `has_any_*` flags so an all-zero type skips them entirely. Override only for a non-standard model, and call `super()` first for the standard terms:

```python
def _apply_hardware_imperfections(self, measured_slot_0):
    super()._apply_hardware_imperfections(measured_slot_0)
    # Signal-dependent noise floor, resampled each step.
    measured_slot_0 += torch.normal(0.0, self.signal_noise_coeff) * measured_slot_0.abs()
```

For a sensor whose noise is intrinsic to the physics computation (a single kernel pass must produce both the ideal and the noised value because the noise shapes the kernel's branches), override `_update_current_timestep_data(self, ground_truth_slot_0, measured_slot_0)` instead. It writes the ground-truth slot and the noised measured slot in one pass, and the rest of the pipeline still runs on top. A sensor whose current value depends on its previous ground truth (the temperature grid) reads it from `self._ground_truth_cache`, which still holds the previous step when `_update_raw_data` runs.

### Projecting to a different return type

`_post_process(self, data, timeline, *, is_measured) -> DataT` projects from the pipeline-internal intermediate space into the user-facing return space. Override it when the output type differs from the internal representation: a bool threshold on `ContactSensorArray`, a Schmitt-trigger latch on `ContactProbeSensorArray`, or a deadband and saturation on `ContactForceSensorArray`. Return the projected tensor or `NamedTuple`; `step` writes it into the return-space ring and delay-samples it.

```python
def _post_process(self, data, timeline, *, is_measured):
    return data > self.thresholds  # float intermediate, bool return
```

`_get_intermediate_specs(self, sensor)` defaults to `_get_field_specs(sensor)`, the return specification. Override it when the computation needs a different intermediate dtype or shape: `ContactSensorArray` returns `FieldSpec((1,), gs.tc_float, elem_ndim=0)` because its kernel counts contacts in float while its return spec is `gs.tc_bool`. A projection that preserves shape and dtype, such as the clamp of `ContactForceSensorArray`, needs no `_get_intermediate_specs` override. The intermediate buffer stays distinct from the return buffer either way, because the timeline ring lives in intermediate space and an `_apply_transform` filter reads its previous slots there.

## Returning a NamedTuple

For a multi-tensor return, declare a `NamedTuple` and pass it as the second type parameter of the array. `_get_field_specs` returns an instance of that `NamedTuple` populated with one `FieldSpec` (or `None` for an omitted optional field) per field. Fields may have different shapes and different dtypes:

```python
class RGBDReturnType(NamedTuple):
    rgb: torch.Tensor
    depth: torch.Tensor


class MyRGBDSensorArray(RigidSensorArrayMixin, SimpleSensorArray[MyRGBD, RGBDReturnType]):
    def _get_field_specs(self, sensor: Sensor) -> RGBDReturnType:
        h, w = sensor.options.res
        return RGBDReturnType(
            rgb=FieldSpec((h, w, 3), dtype=torch.uint8),
            depth=FieldSpec((h, w), dtype=gs.tc_float),
        )

    def _update_raw_data(self, raw_data: RGBDReturnType) -> None:
        # raw_data.rgb has shape (B, n_sensors, h, w, 3) uint8
        # raw_data.depth has shape (B, n_sensors, h, w) float
        ...


class MyRGBDSensor(RigidSensorMixin, SimpleSensor[MyRGBD, MyRGBDSensorArray]):
    pass
```

The array allocates one aggregate buffer per present field (and wraps multi-field timelines as per-field `TensorRingBuffer`s sharing one host cursor, exposing the same `.at(...)`, `.set(...)`, and `.N` interface). Hardware imperfections (`noise`, `bias`, `random_walk`, `resolution`) apply automatically to every floating-point intermediate field and leave integer/boolean fields such as `rgb` untouched. `read(sensors_idx=..., envs_idx=..., copy=...)` slices each field for a single sensor (integer `sensors_idx`) or an aggregate selection (`None`, slice, list, or tensor) and reconstructs `DataT`, dropping the leading batch dimension when `n_envs == 0`.

## Sharing a resource across sensor types

An array and a shared context are both manager-held state, but they solve different problems and must not be conflated. An array is *per-type*: it aggregates the per-sensor rows of one type so a single kernel can vectorize over them, and it grows with the number of sensors. A context is *cross-type*: a single resource, `O(1)` in the number of sensors, that several arrays read.

The canonical context is the collision BVH that the raycasters and the raycast-mode tactile sensors cast against. Building it once and letting every array read it avoids rebuilding identical trees per type. A context is purely an optimization: results must be identical whether or not it is shared, so cross-sensor consistency stays the manager's responsibility.

`SharedSensorContext` is an abstract base built around `activate` / `is_active`; a subclass must implement every lifecycle method. Reading the resource before activation must raise, and `update` / `reset` must no-op while inactive:

```python
from genesis.engine.sensors.base_sensor import SharedSensorContext


class MyBVHContext(SharedSensorContext):
    def __init__(self, sim):
        super().__init__(sim)  # stores the sim, marks the context inactive
        self._bvh = None

    @property
    def bvh(self):
        if not self.is_active:
            raise gs.GenesisException("MyBVHContext queried before activation.")
        return self._bvh

    def activate(self):  # idempotent; the first consumer's build() triggers construction
        if self.is_active:
            return
        self._active = True
        self._bvh = build_bvh(self._sim)

    def update(self):  # once per step, before any consuming array steps
        if self.is_active:
            self._bvh.refresh()

    def reset(self, envs_idx):  # on scene.reset()
        if self.is_active:
            self._bvh.flag_rebuild()

    def destroy(self):  # on teardown
        self._bvh = None
```

Fetch it from the manager and activate it in `build()`, and read it from the producing hooks:

```python
class MySensorArray(SimpleSensorArray[MyOptions, torch.Tensor]):
    def build(self, n_envs: int) -> None:
        super().build(n_envs)
        self._bvh_context = self._manager.get_context(MyBVHContext)
        self._bvh_context.activate()  # idempotent; the first consumer builds the resource

    def _update_raw_data(self, raw_data: torch.Tensor) -> None:
        raw_data.copy_(query(self._bvh_context.bvh, ...))
```

Every array asking for the same context class shares one instance, constructed by the manager on the first request. The manager refreshes every active context once per step before the arrays step, so a context read inside `_update_raw_data` is already current.

## Camera-style sensors

`CameraSensorArray` is a `SensorArray`-direct subclass that codifies the render-on-read pattern of every built-in camera (`RasterizerCameraSensor`, `RaytracerCameraSensor`, `BatchRendererCameraSensor`). Use it for any sensor that produces an image by rendering the scene rather than by reading physics signals each step. It gives you:

- **Render-on-read with frames kept between reads:** a read renders again once the scene stepped since the last render or a reset restored a state, and serves the frames of the last render otherwise, so you never implement `_update_cache`. Several `read()` calls in one step share a single render.
- **Link attachment** with `pos` / `lookat` / `up` or an authored `offset_T`, handing you the world-space transform of each camera to apply to your renderer.
- **An RGB output** of shape `([n_envs,] h, w, 3)` and dtype `torch.uint8`, declared from `options.res`, returned as a `CameraReturnType` `NamedTuple`.

It opts out of the ring pipeline (`has_ring_pipeline = False`) and rejects `delay`, `jitter`, and `history_length` when the sensor is added, since those depend on the per-step storage it does not allocate. Implement two hooks on the array; the handle derives from `CameraSensor` and needs no body:

```python
class MyCameraSensorArray(CameraSensorArray[MyCameraOptions]):
    def _apply_camera_transform(self, i_s: int, camera_T: torch.Tensor) -> None:
        # camera_T is the world-space transform of camera i_s, (4, 4) or (B, 4, 4). Apply it to your renderer.
        ...

    def _render_current_state(self, i_s: int) -> None:
        # Render camera i_s across every environment and write the frames into self.images[i_s].
        ...


class MyCameraSensor(CameraSensor[MyCameraOptions, MyCameraSensorArray]):
    pass
```

A backend rendering every camera of the type in one pass (the batch renderer) sets `has_batch_render = True` and, in `_render_current_state`, also writes the frames of the other cameras into their `self.images` entry; the array then records the render for all of them. See `RasterizerCameraSensorArray` for a complete worked example. The standard imperfection knobs are unavailable here; any imperfection model must live inside `_render_current_state`. For non-RGB output (depth, segmentation, normals), override `read` and adapt the backing store, or drop down to a bare `SensorArray` subclass.

## What the built-in sensors override

To pick the right hooks, mirror the closest built-in sensor. Every ring-pipeline array implements `_get_field_specs`; the table shows the additional overrides.

| Array | `_update_raw_data` / `_update_current_timestep_data` | `_apply_transform` | `_post_process` / `_qd_projector` (+ `_get_intermediate_specs`) |
|---|---|---|---|
| `JointTorqueSensorArray` | `_update_raw_data` | - | identity; `FieldSpec((n_dofs,), elem_ndim=0)` |
| `ContactSensorArray` | `_update_current_timestep_data` | - | bool threshold (`_qd_projector`); `bool` return, `float` intermediate |
| `ContactForceSensorArray` | `_update_current_timestep_data` | - | clamp and deadband (`_qd_projector`); `FieldSpec((3,))` |
| `IMUSensorArray` | `_update_current_timestep_data` (with body-frame alignment) | - | identity; `IMUReturnType` `NamedTuple` |
| `RaycasterSensorArray` (Raycaster and DepthCamera) | `_update_raw_data` | - | identity; optional `points` field + `distances` |
| `TemperatureGridSensorArray` | `_update_raw_data` | yes (RC filter reading `timeline.at(1)`) | identity; `FieldSpec(grid_size, elem_ndim=0)` |
| Any `*CameraSensorArray` | - | - | `has_ring_pipeline = False`; derives from `CameraSensorArray` |

Every `SimpleSensorArray` inherits `_apply_hardware_imperfections` unchanged (probe sensors extend it for dead taxels); override it only for a non-standard imperfection model. Kernel-backed built-in arrays fuse simple elementwise projections into `_qd_projector` (a `@qd.func`), while custom Python arrays override `_post_process` directly.

## Drawing debug markers

Sensors created with `draw_debug=True` draw markers in the viewer and in cameras rendering debug geometry. Override `_update_markers(self, markers, envs_idx)` on the array to build and refresh markers for all `self._debug_sensors_idx` sensors at once. On the first call `markers` is empty: allocate each marker shape once across every environment (`self.n_envs_`), then write the readings of `envs_idx` into those arrays in place and return the tuple of markers. `envs_idx` is `None` in a non-parallelized scene (`n_envs == 0`), which selects the single row.

```python
import torch

import genesis as gs
from genesis.engine.render_context import Points
from genesis.engine.state_change import StateChange


def _update_markers(self, markers, envs_idx):
    # A red sphere on each debug sensor's link whenever it detects a contact
    debug_idx = self._debug_sensors_idx
    if not markers:
        self._debug_links_idx = torch.tensor(
            [self._sensors[i_s].link_idx for i_s in debug_idx], dtype=gs.tc_int, device=gs.device
        )
        markers = (
            Points(
                torch.zeros((self.n_envs_, len(debug_idx), 3), dtype=gs.tc_float, device=gs.device),
                radius=0.02,
                color=(1.0, 0.0, 0.0, 1.0),
                is_active=torch.zeros((self.n_envs_, len(debug_idx)), dtype=gs.tc_bool, device=gs.device),
                invalidated_by={
                    self.solver: (StateChange.GEOMETRY, StateChange.MODEL),
                    self: (StateChange.MODEL,),
                },
            ),
        )
    (marker,) = markers
    env_sel = slice(None) if envs_idx is None else envs_idx
    marker.pos[env_sel] = self.solver.get_links_pos(self._debug_links_idx, envs_idx, relative=False)
    marker.is_active[env_sel] = self.read(debug_idx, envs_idx, copy=None).reshape((-1, len(debug_idx)))
    return markers
```

The `invalidated_by` map on each marker lists the `StateChange` kinds that make its content stale until the next `scene.step()` (for instance after `entity.set_qpos(...)` or a sensor setter); the marker stays hidden in affected environments until refreshed.

## Things to double-check

- **Populate `raw_data` in place; never rebind it.** Assigning `raw_data = something_new` leaves the framework-owned buffers untouched and silently breaks the pipeline. Write via `raw_data.copy_(...)`, `raw_data[...] = ...`, or a kernel that takes the backing buffer as an output argument.
- **Reads are idempotent.** Do not mutate state inside `read()`. State changes belong in the per-step hooks the manager calls once per step.
- **Hooks run once per type, not per sensor or per environment.** Vectorize over the tables stacked at build.
- **Everything is born in `build(self, n_envs)`.** No table is grown sensor by sensor; `build` sees every sensor of the type and stacks them at once.
- **Shape is per-sensor; dtype is per-field.** `_get_field_specs(self, sensor)` can vary `shape` per sensor (using `elem_ndim` to pack heterogeneous counts) while keeping one dtype per field across all sensors of the type.
- **Reuse the codebase utilities.** `indices_to_mask` and `tensor_to_array` from `genesis.utils.misc`, and the conventions every built-in sensor follows.

## See also

- {doc}`sensor_pipeline`: how the pipeline executes at runtime, and the intermediate-versus-return separation in full.
- {doc}`/user_guide/sensing/index`: using the built-in sensors.
