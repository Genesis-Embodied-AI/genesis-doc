# Hello, Genesis World

```{figure} ../../_static/images/hello_genesis.png
:alt: A Franka arm resting on the ground plane in the Genesis World viewer
```

This tutorial builds the smallest complete Genesis World program: load a Franka arm above a ground plane and let it fall under gravity. It is under fifteen lines, and it already contains every step common to any Genesis World simulation: initialize, create a scene, add entities, build, and step.

The complete script is [`examples/tutorials/hello_genesis.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/tutorials/hello_genesis.py):

```python
import genesis as gs

gs.init(backend=gs.cpu)

scene = gs.Scene()

plane = scene.add_entity(gs.morphs.Plane())
franka = scene.add_entity(
    gs.morphs.MJCF(file="xml/franka_emika_panda/panda.xml"),
)

scene.build()
for i in range(1000):
    scene.step()
```

The rest of this page explains what each step is for.

## Initialize

`gs.init()` must run once before you touch any other part of the API. Its most important argument is the compute **backend**:

```python
gs.init(backend=gs.cpu)
```

- **Backend.** `gs.cpu` runs anywhere. For GPU-accelerated {doc}`parallel simulation <parallel_simulation>`, use `gs.cuda`, `gs.amdgpu`, or `gs.metal`. `gs.gpu` picks the right one for your machine (CUDA where available, Metal on Apple Silicon).
- **Precision.** Genesis World uses 32-bit floats by default. Pass `precision="64"` when you need double precision.
- **Logging.** On init, Genesis World logs system and version information. Set `logging_level="warning"` to quiet it, and `theme="light"` for light-background terminals.
- **Performance mode.** With `performance_mode=True`, Genesis World bakes static tensor shapes into its compiled kernels for roughly 30% faster simulation, at the cost of recompiling whenever the scene changes (several minutes per change). Leave it off for research, debugging, and interactive work; turn it on for policy training and production runs.

For the full set of `gs.init()` arguments (backend selection and fallback, precision, seeding and determinism, logging, and environment variables), see {doc}`Initialization and backends </user_guide/configuration/initialization>`.

## Create a scene

Every object, robot, camera, and light lives in a scene (see the {doc}`Scene API </api_reference/engine/scene>`). A scene owns a `simulator` (the physics solvers) and a `visualizer` (everything you see):

```python
scene = gs.Scene()
```

The default scene is headless. Pass `show_viewer=True` to open the interactive window, and use the options objects to configure physics and the camera:

```python
scene = gs.Scene(
    sim_options=gs.options.SimOptions(dt=0.01, gravity=(0, 0, -10.0)),
    viewer_options=gs.options.ViewerOptions(
        camera_pos=(3.5, 0.0, 2.5),
        camera_lookat=(0.0, 0.0, 0.5),
        camera_fov=40,
    ),
    show_viewer=True,
)
```

Here `dt` is the simulation timestep in seconds, `gravity` points down along `-Z`, and the viewer options set the initial camera pose.

## Add entities

Objects and robots are {doc}`entities </api_reference/engine/entity/index>`. The API is object-oriented, so `add_entity` returns the entity itself and you drive it through its own methods and attributes.

The first argument to `add_entity` is a {doc}`morph </api_reference/engine/entity/morph/index>`: a combined description of an entity's geometry *and* initial pose. Build a morph from a shape primitive, or load one from a file:

```python
plane = scene.add_entity(gs.morphs.Plane())
franka = scene.add_entity(
    gs.morphs.MJCF(file="xml/franka_emika_panda/panda.xml"),
)
```

Shape primitives include `Plane`, `Box`, `Cylinder`, `Capsule`, `Sphere`, and `Ellipsoid`. `Terrain` builds a height-field ground (see the {doc}`terrain tutorial </user_guide/physics/terrain>`), and `Drone` loads a quadrotor from a URDF file. Supported file formats include:

- {py:class}`gs.morphs.MJCF <genesis.options.morphs.MJCF>`: MuJoCo `.xml` models
- {py:class}`gs.morphs.URDF <genesis.options.morphs.URDF>`: robot descriptions (`.urdf`, and `.xacro`, which is preprocessed automatically)
- {py:class}`gs.morphs.USD <genesis.options.morphs.USD>`: Universal Scene Description (`.usd`, `.usda`, `.usdc`, `.usdz`); see the {doc}`USD import tutorial </user_guide/assets/usd_import>`
- {py:class}`gs.morphs.Mesh <genesis.options.morphs.Mesh>`: non-articulated meshes (`.obj`, `.stl`, `.glb`, `.gltf`); see {doc}`Conventions </user_guide/configuration/conventions>` for Y-up vs. Z-up handling

A morph also accepts pose and scale. Orientation is either `euler` (SciPy extrinsic x-y-z, in degrees) or `quat` (`(w, x, y, z)`):

```python
franka = scene.add_entity(
    gs.morphs.MJCF(
        file="xml/franka_emika_panda/panda.xml",
        pos=(0, 0, 0),
        euler=(0, 0, 90),
        scale=1.0,
    ),
)
```

File paths may be absolute or relative. Genesis World resolves a relative path against your working directory *and* against the bundled asset directory (`genesis/assets`), so `xml/franka_emika_panda/panda.xml` loads the Franka model that ships with Genesis World.

:::{note}
An MJCF file specifies the joint connecting the robot's base to the world; a URDF does not. A URDF base is therefore free (a 6-dof joint to the world) unless you pass `fixed=True`. The same applies to `gs.morphs.Mesh`.
:::

## Build and step

```python
scene.build()
for i in range(1000):
    scene.step()
```

`scene.build()` is a required, explicit step. Genesis World compiles GPU kernels just-in-time, so building is what allocates device memory, creates the simulation data fields, and triggers that compilation. With `show_viewer=True`, the viewer window opens once the scene is built. Each `scene.step()` then advances the simulation by one `dt`. When the viewer is shown, stepping is paced to real time by default; pass `gs.options.ViewerOptions(realtime_factor=None)` to run as fast as possible.

:::{note}
**Kernel compilation and caching.** The first build with a new scene configuration (different robots, a different number of objects, anything that changes the internal data layout) compiles kernels on the fly, which is slow. Genesis World caches compiled kernels: as long as the first run exits normally or via `Ctrl-C` (**not** `Ctrl-\`), later runs with the same configuration load from cache and start quickly.
:::

## Next steps

- {doc}`Control your robot <control_your_robot>`: actuate the Franka you just loaded.
- {doc}`Visualization </user_guide/interaction/visualization>`: watch a scene in the interactive viewer.
- {doc}`Rendering </user_guide/rendering/cameras>`: capture images and video from a camera.
