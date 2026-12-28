# Conventions

This page covers the conventions used throughout the API, including coordinate systems, rotations, physical units, tensor shapes, data types, and how imported assets are oriented.

## Coordinate system

We use a right-handed, Z-up coordinate system. In the default viewer, the camera is positioned along the +X axis, looking toward the origin:

- **+X**: points out of the screen, toward the viewer.
- **+Y**: points to the viewer's right.
- **+Z**: points up.

## Quaternion representation

Quaternions follow the `(w, x, y, z)` convention:

- **w**: scalar (real) component.
- **x, y, z**: vector (imaginary) components.

We use the scalar-first Hamilton convention. All quaternions passed to the API must follow this order.

```python
# 90-degree rotation about the +Z axis
quat = (0.707, 0.0, 0.0, 0.707)  # (w, x, y, z)
```

Euler angles (where accepted) are extrinsic x-y-z in degrees (SciPy's convention).

## Gravity

Gravity defaults to **`(0, 0, -9.81)`**, pointing along -Z with a magnitude of 9.81 m/s². Without other forces, objects fall along -Z.

Set gravity globally through `gs.options.SimOptions(gravity=...)` or per solver through its options. To change gravity at runtime, call the solver's `set_gravity()` method, for example, `scene.rigid_solver.set_gravity(gravity, envs_idx)`.

## Axis conversion at import time

Asset formats use different up axes, and some do not specify one at all. The following sections describe how each format is converted to the Z-up coordinate system during import.

### Choosing one Y-up mapping

A Y-up-to-Z-up conversion is a 3×3 rotation. Several rotations are possible, depending on the forward axis used by the asset. Two meshes can both be labeled Y-up yet import with different orientations. The forward axis determines the correct rotation.

The API uses a single mapping: `(X, Y, Z) → (X, -Z, Y)`, corresponding to **Y-up** and **-Z-forward**. This matches Blender's default export configuration for Y-up formats. Blender is used to create robotics and simulation assets, and its exporters apply well-defined axis conversions for each target format.

Assets exported from Blender with default settings keep their original orientation when imported as glTF, STL, OBJ, or meshes referenced from URDF. Throughout this User Guide, "Y-up" refers specifically to this mapping.

### glTF (.gltf, .glb)

glTF assets are [always Y-up by specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#coordinate-system-and-units). Always convert them by default. A glTF file that follows the spec then behaves the same everywhere.

Blender can export Z-up glTF files by disabling the **+Y Up** option, but cannot correctly read those files back afterward. Because the default conversion assumes Y-up, a Z-up glTF imports with the wrong orientation unless `file_meshes_are_zup=True` is set. This option applies a compensating rotation through the morph's `offset_quat`.

For best results, use Blender's default **+Y Up** export setting rather than overriding the axis.

![Blender glTF exporter panel with the +Y-up transform option enabled](../../_static/images/blender_gltf_export.png)

See [Blender's glTF exporter documentation](https://docs.blender.org/manual/en/2.83/addons/import_export/scene_gltf2.html#transform) for the transform settings.

### STL (.stl) and Wavefront OBJ (.obj)

Neither format records a coordinate system. Files of both kinds arrive Y-up or Z-up depending on the tool that authored them. You can declare which one you have:

- **Z-up (default):** the mesh is assumed to be in Z-up space already, and nothing is converted.
- **Y-up:** we apply the `(X, Y, Z) → (X, -Z, Y)` mapping above.

Declaring the coordinate system at import allows assets from different sources to coexist in one scene without modifying the files.

![Blender Wavefront OBJ exporter panel showing the up-axis and forward-axis settings](../../_static/images/blender_yup_export.png)

See [Blender's Wavefront OBJ exporter](https://docs.blender.org/manual/en/4.0/files/import_export/obj.html#object-properties) and [Blender's STL exporter](https://docs.blender.org/manual/fr/3.6/addons/import_export/mesh_stl.html#transform) documentation.

### Declaring the up-axis on import

Pass `file_meshes_are_zup` to a mesh morph to specify the orientation of the referenced meshes in Genesis World. The default is `None`. It assumes Z-up for all formats except glTF and GLB, which are Y-up by specification. Set it to `False` for Y-up OBJ or STL assets that require conversion:

```python
obj = scene.add_entity(
    gs.morphs.Mesh(
        file="my_obj_file.obj",
        file_meshes_are_zup=False,  # mesh is Y-up; convert to Z-up on import
    ),
)
```

After import, the `imported_as_zup` metadata flag on each mesh records whether a conversion ran:

```python
obj.vgeoms[0].vmesh.metadata["imported_as_zup"]  # False if a Y-up -> Z-up conversion ran
```

## Units

All built-in defaults use **SI units**, and the API assumes the same convention. Genesis World does not convert the values you pass. It converts units only on import, when a mesh file such as a COLLADA `.dae` declares its length unit: the mesh is scaled to meters.

- **Length** in meters, **mass** in kilograms, **time** in seconds.
- **Angles** in radians, with one deliberate exception. Euler angles passed to morphs are in **degrees** (see the rotation section above).
- **Derived quantities** follow from these: 
  - Density in kg/m³

  - Force in newtons

  - Gravitational acceleration in m/s²

The simulation timestep is a duration in seconds, defaulting to `dt = 1e-2` (10 ms):

```python
gs.options.SimOptions(dt=0.01)  # seconds
```

A few APIs use their own natural units where SI would be awkward. For example, a drone's propellers take angular speed in revolutions per minute (**RPM**), and the temperature-grid sensor reports **degrees Celsius**. The pages and docstrings where these APIs appear state the units. If a unit is not stated, assume SI.

## Tensor shapes and batching

Genesis World simulates many environments in parallel ((see {doc}`/user_guide/getting_started/parallel_simulation`), so most quantities have an optional leading **batch** dimension. The docs and docstrings describe shapes with bracket notation:

```
distances  # shape ([n_envs,] n_probes)
points     # shape ([n_envs,] n_probes, 3)
```

The `[n_envs,]` bracket means **present when the scene is built with multiple environments, absent otherwise.** A scene built with `scene.build(n_envs=4096)` returns tensors with a leading `4096` dimension. A scene built without `n_envs` drops that dimension entirely rather than using a size-1 axis.

Methods that read or write per-environment state take an `envs_idx` argument to address a subset of environments. Passing `envs_idx=None` (the default) applies to all of them. Passing a tensor of indices selects only those rows along the batch dimension.

## Index arguments

`envs_idx` and the per-entity index arguments (`links_idx_local`, `dofs_idx_local`, `qs_idx_local`, e.t.c) accept the same forms:

- an integer

- a `range`

- a `slice`

- a list or tuple

- a NumPy array

- a PyTorch tensor

`None` selects everything. Negative indices count from the end, as in Python and NumPy, so `envs_idx=-1` is the last environment. A boolean array acts as a mask. It must span the full length of the dimension it selects from.

## Data types and precision

Tensors that the API returns are **PyTorch tensors,** which are placed on the active device (`gs.device`). Their dtype follows the precision chosen at initialization:

- **Floating-point values** are `float32` by default, or `float64` when you initialize with `precision="64"`.
- **Integer indices** (entity, link, and dof indices, `envs_idx`, and the like) are always `int32`, independent of the float precision.

`gs.init()` leaves PyTorch's global default dtype and device untouched. Pass `dtype=gs.tc_float` (or `gs.tc_int`) and `device=gs.device` to tensors to line them up with what the API returns. See {doc}`initialization` for how to choose the backend and precision.
