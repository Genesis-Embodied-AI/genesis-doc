# Surface distance

{py:class}`gs.sensors.SurfaceDistanceProbe <genesis.options.sensors.options.SurfaceDistanceProbe>` reports the nearest distance from one or more probe points to the mesh surfaces of a set of tracked rigid links. Each probe is mounted in the local frame of a link and moves with it, so the sensor answers "how close is this point on my robot to those objects?" as the scene evolves.

The complete script is [`examples/sensors/surface_distance_shadowhand.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/sensors/surface_distance_shadowhand.py), which mounts probes on the palm and fingertips of a Shadow Hand and measures distance to a duck mesh and a box under keyboard teleoperation.

## Minimal example

```python
import genesis as gs

gs.init(backend=gs.cpu)

scene = gs.Scene()
robot = scene.add_entity(gs.morphs.URDF(file="urdf/shadow_hand/shadow_hand.urdf"))
duck = scene.add_entity(
    gs.morphs.Mesh(file="meshes/duck.obj", scale=0.06, pos=(-0.2, 0.4, 0.6)),
    name="duck",
)

sensor = robot.get_link("palm").add_sensor(
    gs.sensors.SurfaceDistanceProbe(
        probe_local_pos=((0.0, 0.0, 0.0),),  # one probe at the palm-link origin
        probe_radius=0.5,                     # max sensing range, meters
        track_link_idx=gs.indices.Entity.named("duck"),  # every link of the duck
    )
)

scene.build()
scene.step()

distances = sensor.read()        # shape ([n_envs,] n_probes), meters
points = sensor.nearest_points   # shape (B, n_probes, 3), world frame
```

## Probes and tracked links

A probe is a point fixed in a link's local frame. `probe_local_pos` is a sequence of `(x, y, z)` offsets in meters, one per probe, all mounted on the link that `add_sensor()` is called on. Mounting several probes on fingertips and the palm, as the example does, gives a cheap spatial picture of how the hand is approaching an object.

`track_link_idx` selects the links to measure against with `gs.indices` selectors. `gs.indices.Entity.named("duck", "box")` selects every link of the entities of those names, so name the entities with the `name` argument of `scene.add_entity()`. `gs.indices.Entity.named("arm").select(gs.indices.Link.named("hand"))` selects a specific link of an articulated entity. The sensor queries the triangle faces of every mesh geom on those links, so distances are to actual surfaces, not bounding boxes or centers.

## Reading the sensor

`read()` returns the nearest surface distance for each probe:

```python
distances = sensor.read()  # shape ([n_envs,] n_probes), meters
```

The `nearest_points` attribute holds the matching point on each tracked surface:

```python
points = sensor.nearest_points  # shape (B, n_probes, 3), world frame
```

The `[n_envs,]` axis of `read()` is present only when the scene is built with multiple environments. `nearest_points` always keeps its batch axis `B`, which is 1 in a scene without parallel environments. Genesis World writes `nearest_points` on each step, so read it after at least one `scene.step()`; before the first step it holds zeros.

<video preload="auto" controls="True" width="100%" aria-label="Shadow Hand with surface-distance probes on its palm and fingertips; lines connect each probe to the nearest point on a tracked duck mesh and box as the hand moves">
<source src="../../_static/videos/proximity.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>

## See also

- {doc}`Sensors overview <index>`: how sensors are sampled, read, and configured with noise, delay, and history.
- {doc}`Raycaster sensors <raycaster>`: distance measurements by casting rays instead of querying nearest surface points.
