# Camera sensors

A camera sensor renders the scene to an RGB image off-screen and returns it through the sensor pipeline, with no viewer window involved. Add one with `scene.add_sensor(...)`, step the simulation, and call `read()` to get pixels back as a tensor. It is a first-class {doc}`sensor <index>`: it renders lazily on `read()` and mounts on a moving link like any other sensor. Read cameras individually: `scene.read_sensors()` does not render them.

Genesis World has two other ways to look at a scene:

- The **viewer** (`show_viewer=True`) is the interactive window a human watches. It renders live and hands nothing back to your code. See {doc}`/user_guide/interaction/visualization`.
- The **visualization camera** (`scene.add_camera().render(...)`) renders color, depth, segmentation, and surface-normal images on demand, and captures video with `start_recording()`. Use it when you want those four channels or a video of the scene. See {doc}`/user_guide/rendering/cameras`.

The complete script is [`examples/sensors/camera_as_sensor.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/sensors/camera_as_sensor.py).

## Minimal example

```python
import genesis as gs

gs.init(backend=gs.gpu)

scene = gs.Scene(show_viewer=False)
scene.add_entity(gs.morphs.Plane())
scene.add_entity(gs.morphs.Sphere(radius=0.5, pos=(0.0, 0.0, 2.0)))

camera = scene.add_sensor(
    gs.sensors.RasterizerCameraOptions(
        res=(500, 600),        # (width, height), pixels
        pos=(3.0, 0.0, 2.0),   # world frame when unattached, meters
        lookat=(0.0, 0.0, 1.0),
        fov=60.0,              # vertical field of view, degrees
    ),
)

scene.build()
scene.step()

data = camera.read()
print(data.rgb.shape)  # (600, 500, 3) - (H, W, 3), H and W from res=(W, H)
```

`add_sensor` returns the sensor object; interact with the camera through it rather than a global handle. The default renderer is the rasterizer, so this runs on any platform without extra setup.

## What `read()` returns

`read()` renders the current scene state if it is stale, then returns a `CameraReturnType`, a `NamedTuple` whose single field is the color image:

```python
data = camera.read()
rgb = data.rgb  # shape ([n_envs,] H, W, 3), dtype uint8, values 0-255
```

The image is `(H, W, 3)` with `H = res[1]` and `W = res[0]`: `res` is `(width, height)`, while the array is row-major `(height, width)` to match NumPy's image conventions. The leading `n_envs` axis is present only when the scene is built with environments (`scene.build(n_envs=...)`); an unbatched `scene.build()` drops it.

Pass `envs_idx` to read a subset of environments:

```python
data = camera.read(envs_idx=[0, 2])
print(data.rgb.shape)  # (2, H, W, 3)
```

The example saves each frame with matplotlib; `read()` returns a GPU tensor, so convert it first:

```python
from genesis.utils.misc import tensor_to_array

data = camera.read()
rgb = data.rgb[0] if data.rgb.ndim > 3 else data.rgb  # drop the env axis if present
plt.imsave("frame.png", tensor_to_array(rgb))
```

## Rendering backends

Three backends render RGB. They share the common options below and differ in speed, fidelity, and platform support:

| Options class | Backend | Environments | Best for |
|---|---|---|---|
| {py:class}`RasterizerCameraOptions <genesis.options.sensors.camera.RasterizerCameraOptions>` | OpenGL | sequential | fast real-time rendering on any platform |
| {py:class}`RaytracerCameraOptions <genesis.options.sensors.camera.RaytracerCameraOptions>` | LuisaRender | single environment | photo-realistic offline renders |
| {py:class}`BatchRendererCameraOptions <genesis.options.sensors.camera.BatchRendererCameraOptions>` | Madrona (GPU) | parallel | high-throughput RL training (CUDA only) |

Select a backend by choosing the matching options class. The rasterizer and the batch renderer set themselves up from it, while a raytracer camera also needs its renderer on the scene, `gs.Scene(renderer=gs.renderers.RayTracer(...))`, and raises at build time without it. For photo-realistic path tracing, prefer the Nyx renderer described in {doc}`/user_guide/rendering/nyx_renderer`.

Common parameters (all backends):

```python
gs.sensors.RasterizerCameraOptions(
    res=(512, 512),        # (width, height), pixels
    pos=(3.5, 0.0, 1.5),   # camera position; link-relative when attached
    lookat=(0.0, 0.0, 0.0),
    up=(0.0, 0.0, 1.0),
    fov=60.0,              # vertical field of view, degrees
    lights=[],             # per-camera lights, backend-specific dicts
)
```

Backend-specific options include `near` / `far` clipping planes (rasterizer and batch renderer, meters), the fisheye `model` and `lens` (rasterizer, see [Fisheye cameras](#fisheye-cameras)), `model` / `spp` / `denoise` and thin-lens depth-of-field controls (ray tracer), and `use_rasterizer` (batch renderer). See the options classes in [`genesis/options/sensors/camera.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/genesis/options/sensors/camera.py) for the full list and defaults.

## Attaching a camera to a link

Set `entity_idx` (and optionally `link_idx_local`) to mount the camera on an entity. The camera then follows that link's motion each step, so `read()` always renders from the current pose:

```python
camera = scene.add_sensor(
    gs.sensors.RasterizerCameraOptions(
        res=(500, 600),
        pos=(0.0, 0.0, 1.0),        # relative to the link frame once attached
        lookat=(0.0, 0.0, 0.0),
        fov=70.0,
        entity_idx=robot.idx,       # -1 or None for a static, world-fixed camera
        link_idx_local=0,           # which link of the entity to mount on
    ),
)
```

For a fixed mounting transform relative to the link, pass `offset_T`, a 4×4 homogeneous matrix. When given, it takes priority over `pos_offset` / `euler_offset`:

```python
import numpy as np

gs.sensors.RasterizerCameraOptions(
    # ... res, fov, entity_idx, link_idx_local as above ...
    offset_T=np.eye(4),  # camera pose relative to the attached link
)
```

## Fisheye cameras

A rasterizer camera with `model="fisheye"` sees through a fisheye lens, whose view may span more than the half space in front of it. Without a lens, it is an equidistant projection, and `fov` is the angle the circle inscribed in the image spans, up to 360 degrees:

```python
gs.sensors.RasterizerCameraOptions(
    res=(640, 640),
    model="fisheye",
    fov=220.0,  # degrees, across the inscribed circle
)
```

To match a real camera, pass its calibration from the fisheye module of OpenCV (the Kannala-Brandt model) as a {py:class}`gs.options.FisheyeLens <genesis.options.vis.FisheyeLens>`. The lens selects the fisheye model and gives the field of view, so leave `model` and `fov` unset. Calibrated intrinsics hold for the resolution of the calibration, so scale them with the image. This excerpt from [`examples/sensors/fisheye_camera_franka.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/sensors/fisheye_camera_franka.py) mounts a calibrated wrist camera on a Franka arm, at half its resolution:

```python
scale = 0.5
wrist_camera = scene.add_sensor(
    gs.sensors.RasterizerCameraOptions(
        res=(int(1600 * scale), int(1200 * scale)),
        lens=gs.options.FisheyeLens(
            intrinsics=(
                (532.684 * scale, 0.0, 821.626 * scale),
                (0.0, 532.656 * scale, 615.761 * scale),
                (0.0, 0.0, 1.0),
            ),
            distortion=(0.033033, 0.0017692, 0.0023736, -0.00081624),  # (k1, k2, k3, k4)
        ),
        entity_idx=franka.idx,
        link_idx_local=franka.get_link("hand").idx_local,
        offset_T=np.array(
            (
                (1.0, 0.0, 0.0, 0.09),
                (0.0, -1.0, 0.0, 0.0),
                (0.0, 0.0, -1.0, 0.04),
                (0.0, 0.0, 0.0, 1.0),
            )
        ),
        near=0.02,
        far=10.0,
    )
)
```

The rasterizer renders each face of a cube map around the camera that the image reaches, then resamples them into the fisheye image. A fisheye image therefore costs up to six passes of the scene, against one for a pinhole image. `scene.add_camera()` takes the same `model`, `fov`, and `lens` arguments.

## Multiple environments

Build with `n_envs` to render every environment in one pass. The batch renderer runs them in parallel on the GPU; the rasterizer renders them sequentially:

```python
scene.build(n_envs=4)
scene.step()

data = camera.read()
print(data.rgb.shape)  # (4, H, W, 3)
```

:::{note}
All `BatchRendererCameraOptions` cameras in a scene must share the same resolution.
:::

## Notes and gotchas

:::{note}
**Camera sensors return RGB only.** `read()` returns the color image and nothing else. For depth, segmentation masks, or surface normals, use the visualization camera's `render()` method (see {doc}`/user_guide/rendering/cameras`) or, for depth specifically, the {doc}`depth-camera raycaster sensor <raycaster>`.
:::

:::{warning}
Camera sensors do not support `history_length`. They render lazily on `read()` and bypass the shared sensor cache that backs the history buffer, so setting it raises an error at construction. Read once per step instead.
:::

## See also

- {doc}`/user_guide/rendering/cameras`: the visualization camera's four image channels, video recording, and rendering backends.
- {doc}`Sensors <index>`: the sensor pipeline, batched reads, and other sensor families.
- {doc}`Raycaster sensors <raycaster>`: depth camera and lidar with configurable ray patterns.
