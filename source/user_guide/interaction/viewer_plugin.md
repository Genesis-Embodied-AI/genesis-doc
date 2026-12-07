# Viewer interaction and plugins

The Genesis World **viewer** is the interactive window that shows a simulation as it runs. Beyond the built-in camera, recording, and visualization controls, extend it two ways: register **keybindings** to bind a key to a callback, and add **viewer plugins** that receive mouse and keyboard events, draw debug geometry each frame, and run logic on every simulation step. Use a plugin for interactive tooling such as picking points on a mesh or dragging bodies with the mouse.

This page assumes a scene built with `show_viewer=True` (see {doc}`Hello, Genesis World </user_guide/getting_started/hello_genesis>`). The runnable examples live under [`examples/viewer_plugin/`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/viewer_plugin).

## Minimal working example

This scene adds the built-in `MouseInteractionPlugin` so you can click and drag the box, and binds `Esc` to quit. Register keybindings after `build()`, since they need a built viewer. Plugins can be added before or after `build()`.

```python
import genesis as gs
from genesis.vis.keybindings import Key, KeyAction, Keybind

gs.init(backend=gs.cpu)

scene = gs.Scene(show_viewer=True)
scene.add_entity(gs.morphs.Plane())
scene.add_entity(gs.morphs.Box(pos=(0, 0, 0.5), size=(0.2, 0.2, 0.2)))

# Plugins attach to the viewer at build time, so register them first.
scene.viewer.add_plugin(gs.vis.viewer_plugins.MouseInteractionPlugin())

scene.build()

is_running = True

def stop():
    global is_running
    is_running = False

# register_keybinds requires a built scene; call it after build().
scene.viewer.register_keybinds(
    Keybind("quit", Key.ESCAPE, KeyAction.RELEASE, callback=stop),
)

while is_running:
    scene.step()
```

## Keybindings

A keybinding maps a key (optionally with modifiers) to a callback. Register one or more with `scene.viewer.register_keybinds()`, passing `genesis.vis.keybindings.Keybind` objects:

```python
from genesis.vis.keybindings import Key, KeyAction, Keybind, KeyMod

scene.viewer.register_keybinds(
    Keybind("greeting", Key.G, KeyAction.PRESS, callback=lambda: print("Hello!")),
    Keybind("quit", Key.ESCAPE, KeyAction.RELEASE, callback=stop),
)
```

`register_keybinds` requires a built scene, so it raises if called before `scene.build()`.

A `Keybind` takes a unique `name`, a `key` from the `Key` enum, and a `key_action`:

- `KeyAction.PRESS` fires once when the key goes down.
- `KeyAction.HOLD` fires repeatedly while the key is held.
- `KeyAction.RELEASE` fires once when the key is released.

Pass `key_mods=(KeyMod.CTRL,)` to require modifiers, and `args` / `kwargs` to forward arguments to the callback. Names must be unique; reusing a key with the same action raises unless you pass `overwrite=True`.

```{figure} ../../_static/images/keybindings_instructions.png
:alt: Viewer overlay listing keyboard instructions, including custom keybindings
```

Registered keybindings appear in the viewer's instructions overlay, so users can discover controls without reading the code. To hide that overlay or drop the default camera and recording shortcuts, set the corresponding {doc}`ViewerOptions </api_reference/visualization/viewer>` fields when creating the scene:

```python
scene = gs.Scene(
    viewer_options=gs.options.ViewerOptions(
        enable_help_text=False,         # hide the instructions overlay
        enable_default_keybinds=False,  # drop the built-in viewer shortcuts
    ),
    show_viewer=True,
)
```

## Viewer plugins

A viewer plugin is an object the viewer calls back into as things happen. The viewer dispatches window events (mouse, keyboard, resize) to each plugin, calls it once per simulation step, and once per rendered frame. This lets a plugin maintain its own state, respond to input, and draw debug geometry, all without touching the render loop directly.

Add a plugin with `scene.viewer.add_plugin(plugin)`, before or after `scene.build()`; the viewer calls the plugin's `build()` hook once the scene is built, or right away if it already is. The built-in `MouseInteractionPlugin` is ready to use; anything more specific you write by subclassing `ViewerPlugin`.

:::{note}
The ImGui overlay plugin (the entity browser, joint sliders, and simulation controls) is enabled with `ViewerOptions(enable_gui=True)` and documented on the {doc}`Interactive GUI and debugging </user_guide/interaction/interactive_debugging>` page.
:::

### Event handling and the interaction model

Every event hook returns one of two things: `EVENT_HANDLED` (an alias for `True`) to consume the event, or `None` to pass it on. When a plugin consumes an event, later plugins and the default viewer controls do not see it. This is how a plugin claims, say, left-click for itself while leaving the scroll wheel to the camera. Return `None` for events you do not care about.

Subclass `genesis.vis.viewer_plugins.ViewerPlugin` and override only the hooks you need:

| Method | Called when |
|--------|-------------|
| `build(viewer, camera, scene)` | Once, after the scene is built. Override to store references and set up state; call `super().build(...)` first. |
| `on_mouse_motion(x, y, dx, dy)` | Mouse moved. |
| `on_mouse_drag(x, y, dx, dy, buttons, modifiers)` | Mouse moved with a button held. |
| `on_mouse_press(x, y, button, modifiers)` | Mouse button pressed. |
| `on_mouse_release(x, y, button, modifiers)` | Mouse button released. |
| `on_mouse_scroll(x, y, dx, dy)` | Scroll wheel moved. |
| `on_key_press(symbol, modifiers)` | Key pressed. |
| `on_key_release(symbol, modifiers)` | Key released. |
| `on_resize(width, height)` | Window resized. |
| `update_on_sim_step(advanced)` | Every `scene.step()`, from the thread stepping the simulation. `advanced` is `False` while the scene is paused. |
| `on_draw()` | Every rendered frame; issue debug-draw calls here. |
| `on_close()` | Once, when the viewer closes. |

After `build()`, `self.viewer`, `self.camera`, and `self.scene` are set, so a hook can read entity state or draw into the scene:

```python
from genesis.vis.viewer_plugins import ViewerPlugin, EVENT_HANDLED, EVENT_HANDLE_STATE

class MyPlugin(ViewerPlugin):
    def on_key_press(self, symbol: int, modifiers: int) -> EVENT_HANDLE_STATE:
        if symbol == ord("x"):
            # ... handle the key ...
            return EVENT_HANDLED  # consume it; don't let the viewer also act on "x"
        return None

    def on_draw(self) -> None:
        self.scene.clear_debug_objects()  # debug geometry persists, so clear last frame's first
        self.scene.draw_debug_sphere((0.0, 0.0, 1.0), radius=0.05)
```

### Dragging bodies: MouseInteractionPlugin

`gs.vis.viewer_plugins.MouseInteractionPlugin` lets you click and drag rigid bodies. By default it moves a body toward the cursor with a spring force (`use_force=True`); pass `use_force=False` to set the body's position directly instead. It also takes the `use_visual_geom` option described below. The full script, including the `--use-force` and `--use-visual-geom` command-line flags and a multi-environment build, is [`examples/viewer_plugin/mouse_interaction.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/viewer_plugin/mouse_interaction.py):

```python
scene.viewer.add_plugin(
    gs.vis.viewer_plugins.MouseInteractionPlugin(
        use_force=True,      # spring force; False sets position directly
        spring_slack=0.02,   # distance in m the body hangs below the cursor; only used when use_force=True
        color=(0.1, 0.6, 0.8, 0.6),
    )
)
```

<video preload="auto" controls="True" width="100%">
<source src="../../_static/videos/viewer_plugin_mouse_spring.mp4" type="video/mp4">
</video>

### Screen-to-world rays: RaycasterViewerPlugin

Click-to-select and drag-in-3D need a ray from the camera through the cursor. Subclass `RaycasterViewerPlugin` instead of `ViewerPlugin`: it builds a raycaster over the scene's rigid collision geometry and gives you `_screen_position_to_ray(x, y)`, which returns a `Ray` (origin and direction in the world frame). It also overrides `update_on_sim_step()` to keep the raycaster in sync as bodies move, so hits stay accurate while the simulation runs.

Pass `use_visual_geom=True` to cast against visual meshes instead, so picking follows what is drawn on screen and reaches entities whose only geometry is visual. The cost is rescanning every visual triangle each step, several times the price of the collision meshes on detailed geometry. Only entities whose spec sets `use_visual_raycasting=True`, such as `gs.entities.Rigid(..., use_visual_raycasting=True)`, are visible to that cast, the same opt-in the {doc}`raycaster sensors </user_guide/sensing/raycaster>` use.

Cast the ray with `self._raycaster.cast(*ray)`. A hit is a `RayHit` with `distance`, `position`, `normal` (all in the world frame), and `geom`, the `RigidGeom` that was struck, or the `RigidVisGeom` under `use_visual_geom=True`; `geom.link` is the owning link:

```python
from genesis.vis.viewer_plugins import RaycasterViewerPlugin, EVENT_HANDLED

class PickerPlugin(RaycasterViewerPlugin):
    def on_mouse_press(self, x: int, y: int, button: int, modifiers: int):
        if button != 1:  # left button only
            return None
        ray = self._screen_position_to_ray(x, y)
        hit = self._raycaster.cast(*ray)
        if hit is not None and hit.geom is not None:
            link = hit.geom.link
            world_pos = hit.position  # shape (3,), world frame
            # ... use the hit ...
            return EVENT_HANDLED
        return None
```

For a complete plugin built this way, see [`examples/viewer_plugin/mesh_point_selector.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/viewer_plugin/mesh_point_selector.py). Its `MeshPointSelectorPlugin` (defined in that script, not part of the public API) raycasts on each click to select points on a rigid mesh, draws them as spheres in `on_draw()`, and on close writes them to a CSV in link-local coordinates. That last step is useful for finding local positions when placing sensors on an entity. It converts each world-space hit into the link frame so a selected point tracks the body as it moves:

```python
# In on_mouse_press, after a hit:
link_pos = tensor_to_array(link.get_pos())    # world position of the link
link_quat = tensor_to_array(link.get_quat())  # (w, x, y, z), scalar-first
local_pos = gu.inv_transform_by_trans_quat(world_pos, link_pos, link_quat)
```

<video preload="auto" controls="True" width="100%">
<source src="../../_static/videos/viewer_plugin_mesh_point.mp4" type="video/mp4">
</video>

Draw debug geometry from `on_draw()`, which runs every frame. Call `self.scene.clear_debug_objects()` at the top and re-issue your draws so stale geometry does not accumulate. `draw_debug_sphere`, `draw_debug_spheres`, and `draw_debug_arrow` are the usual primitives. Register any mode-toggle or quit keys with `scene.viewer.register_keybinds()` so they show up in the instructions overlay alongside the defaults.

## See also

- {doc}`Interactive GUI and debugging </user_guide/interaction/interactive_debugging>`: the ImGui overlay, joint sliders, and simulation controls.
- {doc}`Rendering </user_guide/rendering/cameras>`: cameras, rendering, and recording video.
