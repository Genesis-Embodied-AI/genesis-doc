# Visualization

This page covers watching a Genesis World scene as it runs: the interactive **viewer** window, and the `gs` command-line tools that open it without writing a script. Both are for developing on a machine with a display. To render images off-screen (color, depth, segmentation, video) or produce photorealistic frames, see {doc}`Rendering </user_guide/rendering/cameras>`.

Every scene owns a `visualizer` (`scene.visualizer`) that drives both the viewer and the cameras added with `scene.add_camera()`. The viewer runs in a background thread (on the main thread on macOS) and follows the simulation in real time; cameras render frames on demand and work headless.

## Viewer

Configure the scene's visuals through two options objects. `viewer_options` controls the interactive window; `vis_options` controls visual properties shared by the viewer *and* every camera (frame gizmos, lighting, reflections). Pass `show_viewer=True` to open the window:

```python
scene = gs.Scene(
    viewer_options=gs.options.ViewerOptions(
        res=(1280, 960),
        camera_pos=(3.5, 0.0, 2.5),
        camera_lookat=(0.0, 0.0, 0.5),
        camera_fov=40,
    ),
    vis_options=gs.options.VisOptions(
        show_world_frame=True,  # draw the world coordinate frame at the origin
        world_frame_size=1.0,  # length of each axis, in meters
        show_cameras=False,  # do not draw camera meshes and frustums
        plane_reflection=True,
        ambient_light=(0.1, 0.1, 0.1),
    ),
    show_viewer=True,
)
```

`camera_pos` and `camera_lookat` are in meters, in the right-handed, Z-up world frame. `camera_fov` is the vertical field of view in degrees. If `res` is `None`, Genesis World opens a 4:3 window sized to half your display height.

The viewer always renders with the rasterizer. To select the backend used by the scene's cameras (rasterizer, ray tracer, or batch renderer), see {doc}`Rendering backends </user_guide/rendering/cameras>`.

:::{note}
To cap the viewer frame rate, set `refresh_rate` on `ViewerOptions`. The older `max_FPS` argument is deprecated and maps to `refresh_rate`.
:::

`realtime_factor` sets the pace of the simulation itself: how many seconds of simulated time one second of wall-clock time covers, `1.0` for real time and `2.0` for twice as fast. When the viewer is shown, each step of the simulation is throttled to it and falls behind gracefully when it cannot keep up; set it to `None` to always run as fast as possible. It also sets the playback speed of the videos recorded by a {doc}`camera </user_guide/rendering/cameras>`, viewer or not, with `None` recording at real time since there is no pace to follow. `scene.viewer.realtime_factor` changes it while the scene runs.

Only the steps of the simulation are paced. A change of state made outside of a step by a setter such as `entity.set_qpos(...)` is shown by the viewer on its own at its next refresh, without calling `scene.visualizer.update()`. `scene.reset()` redraws the viewer right away. While the simulation is paused from the viewer, the stepping loop waits for the next refresh of the viewer instead of the pace of the simulation. The window stays responsive while a step waits for its pace: on macOS, where the window is driven by the stepping loop, it keeps being repainted and handles the mouse and keyboard during the wait.

A step run with `scene.step(update_visualizer=False)` leaves the viewer untouched and is not paced. Call `scene.visualizer.update(force=False)` after such a step to show it and pace it like any other, or `scene.visualizer.update()` to redraw everything right away.

Once the scene exists, reach the viewer through the `scene.viewer` shortcut to read or set the camera pose at runtime:

```python
pose = scene.viewer.camera_pose
scene.viewer.set_camera_pose(pos=(3.5, 0.0, 2.5), lookat=(0, 0, 0.5))
```

(debug-view)=
## Debug view

The debug view shows the scene as the simulation sees it rather than as it looks: the collision geometry of a rigid entity, the particles of an MPM, SPH, or PBD entity, and the tetrahedra of an FEM entity. Use it to check that the collision meshes match the visual ones, or to see how a deformable entity is discretized. Enable it with `VisOptions(debug=True)`, or toggle it with the "Debug View" checkbox of the {doc}`GUI panel </user_guide/interaction/interactive_debugging>`. A camera added with `scene.add_camera(debug=True)` shows what the viewer shows, debug view included, so it records the debug view headless.

```python
scene = gs.Scene(
    vis_options=gs.options.VisOptions(debug=True),
)
```

To inspect a few entities while the rest of the scene keeps its looks, set `vis` on the spec of each one with {py:class}`gs.options.EntityVisOptions <genesis.options.vis.EntityVisOptions>`. With `debug=True`, the viewer shows that entity in its debug representation whatever `VisOptions.debug` says.:

```python
duck = scene.add_entity(
    spec=gs.entities.Rigid(
        morph=gs.morphs.Mesh(file="meshes/duck/duck.obj", scale=0.05),
        vis=gs.options.EntityVisOptions(debug=True),
    ),
)
```

The markers that the viewer and the debug cameras draw on top of the scene belong to the options of the solver that draws them: link frames and contact-force arrows to {py:class}`gs.options.RigidVisOptions <genesis.options.solvers.RigidVisOptions>`, and the box bounding the particle domain to the options of each particle solver, such as {py:class}`gs.options.MPMVisOptions <genesis.options.solvers.MPMVisOptions>` for MPM. Pass them as the `vis` of the solver options:

```python
scene = gs.Scene(
    rigid_options=gs.options.RigidOptions(
        vis=gs.options.RigidVisOptions(link_frames=True),
    ),
    mpm_options=gs.options.MPMOptions(
        vis=gs.options.MPMVisOptions(boundary=True),
    ),
)
```

`RigidVisOptions` also colors the links in the debug view, so you can watch {ref}`contact islands <contact-islands>` form and fall asleep. With `islands=True`, the links that the solver solves together share one hue. With `hibernation=True`, the sleeping links fade toward grey, which requires `use_hibernation=True`. The "Islands" and "Hibernation" checkboxes of the GUI panel toggle the same colors at runtime.

```python
scene = gs.Scene(
    rigid_options=gs.options.RigidOptions(
        use_hibernation=True,
        vis=gs.options.RigidVisOptions(
            islands=True,
            hibernation=True,
        ),
    ),
    vis_options=gs.options.VisOptions(debug=True),
)
```

Two more `RigidVisOptions` fields help debug collisions and applied loads. With `external_forces=True`, the default, the debug view draws the external forces and torques applied to each link over the last step, such as those that `link.apply_external_wrench(...)` applies. It draws a force as a yellow arrow along its line of action and a torque as a yellow circular arrow around its axis, both scaled like the contact forces. With `collision_wireframe=True`, the debug view draws the triangle edges of the collision geoms, which shows how finely each one is tessellated. Only the rasterizer draws the edges, and they clutter the view of finely tessellated geoms.

```python
scene = gs.Scene(
    rigid_options=gs.options.RigidOptions(
        vis=gs.options.RigidVisOptions(
            external_forces=False,  # hide the force and torque arrows
            collision_wireframe=True,
        ),
    ),
    vis_options=gs.options.VisOptions(debug=True),
)
```

## Command-line tools

Installing Genesis World adds a `gs` command with a few subcommands, so you can open the viewer without writing a script. Run `gs` with no arguments to list them.

Every subcommand runs on the CPU by default. Pass `-b BACKEND` to run it on `gpu`, `cuda`, `amdgpu`, or `metal` instead: keep the CPU for a few environments, because it compiles faster, and switch to a GPU for many environments, which it simulates faster. `gpu` picks the first GPU backend available on your machine and falls back to the CPU.

**`gs launch [asset]`** opens an asset in the interactive viewer. It accepts a Mesh, URDF, MJCF, or USD file, and for a USD stage it loads every rigid entity in the stage. It also opens a `.gscene` file written by `scene.export`, with every entity and physics option the scene was exported with (see {doc}`Checkpoints and simulation state </user_guide/configuration/checkpoints>`). The viewer's overlay exposes per-joint sliders and play, pause, step, and reset controls, and it starts paused so you can inspect and pose the asset first. With no file, it opens an empty scene to which you can add entities live. Useful flags: `-c` visualize collision geometry, `-r` slowly rotate the asset, `-s SCALE` scale it, and `-l` show link frames.

```bash
gs launch xml/franka_emika_panda/panda.xml
```

**`gs play [asset]`** opens the same interactive viewer but runs the physics simulation, so joints and bodies respond under gravity and contact. With no file, it loads a demo scene (a Franka arm on a ground plane). It accepts `-c` and `-s SCALE`.

```bash
gs play xml/franka_emika_panda/panda.xml
```

**`gs animate 'pattern'`** combines every image matching a glob pattern into a video written to `video.mp4`. Pass `--fps` to set the frame rate (default 30).

```bash
gs animate 'frames/*.png' --fps 60
```

**`gs replay file.gstraj`** opens the scene a trajectory was recorded from and replays the recording in the viewer, in a loop, until the viewer is closed. The recording plays at the pace the simulation would run, honoring `realtime_factor`, each frame being held for the steps it spans. See {doc}`Checkpoints and simulation state </user_guide/configuration/checkpoints>` for recording one. Pass `-e` with the indices of the environments to render, so that a recording of many environments replays faster by drawing only a few of them.

```bash
gs replay run.gstraj -b gpu -e 0 3
```

:::{note}
`gs view` still works as a deprecated alias of `gs launch` and prints a deprecation warning. Use `gs launch` instead.
:::

## See also

- {doc}`Rendering </user_guide/rendering/cameras>`: cameras, image types, video, lighting, and rendering backends.
- {doc}`Interactive GUI and debugging </user_guide/interaction/interactive_debugging>`: inspecting objects, drawing debug geometry, and the in-viewer control panel.
- {doc}`Viewer interaction and plugins </user_guide/interaction/viewer_plugin>`: extending the viewer with keybindings and plugins.
