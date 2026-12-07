# Contact and force sensors

{py:class}`Contact <genesis.options.sensors.options.Contact>`, {py:class}`ContactForce <genesis.options.sensors.options.ContactForce>`, and {py:class}`JointTorque <genesis.options.sensors.options.JointTorque>` read how a rigid link or joint interacts with the rest of the scene straight from the rigid solver. They are **solver-based**: physically consistent with the simulation, but they only report where the solver actually resolves a contact. Use them when you want ground-truth interaction at the level of a link or a joint. For a dense field of per-taxel readings across a surface, use the {doc}`tactile sensors <tactile>` instead.

For how sensors are sampled, read back, batched with `scene.read_sensors()`, and configured with noise, delay, and `history_length`, see the {doc}`sensors overview <index>`.

## Choosing a sensor

| Sensor | `read()` returns | Shape | Frame / units |
|---|---|---|---|
| `Contact` | in-contact flag | `([n_envs,] 1)` | bool |
| `ContactForce` | net contact force on the link | `([n_envs,] 3)` | link-local, N |
| `JointTorque` | actuator effort per dof | `([n_envs,] n_dofs)` | N·m (revolute) / N (prismatic) |

The `[n_envs,]` axis is present only when the scene is built with multiple environments. A sensor created with `history_length > 0` gains an extra axis after the batch axis (see the {doc}`overview <index>`).

## Contact and contact force

`Contact` and `ContactForce` both read the rigid solver's contact impulses for one link. `Contact` reports whether the link is touching anything; `ContactForce` reports the net force vector acting on it, rotated into the link's own frame.

The full script is [`examples/sensors/contact_force_go2.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/sensors/contact_force_go2.py), which mounts a sensor on each foot of a Go2 quadruped (pass `--no-force` to swap `ContactForce` for `Contact`):

```python
foot_link_names = ("FR_foot", "FL_foot", "RR_foot", "RL_foot")
go2 = scene.add_entity(
    gs.morphs.URDF(
        file="urdf/go2/urdf/go2.urdf",
        pos=(0.0, 0.0, 0.2),
        links_to_keep=foot_link_names,
    )
)

for link_name in foot_link_names:
    sensor = go2.get_link(link_name).add_sensor(
        gs.sensors.ContactForce(
            draw_debug=True,
        )
    )
```

`add_sensor()` of a link binds the sensor to that link. After building and stepping, read it:

```python
force = sensor.read()  # shape ([n_envs,] 3), N, in the link-local frame
```

Both `Contact` and `ContactForce` accept `filter_link_idx`, the links to ignore, so the sensor reads as if those counterparts were not touching. Use it to scope a reading, for example a foot's force from the ground while excluding self-contact. Pass `gs.indices` selectors: `gs.indices.Link.named(...)` selects links of the entity the sensor is on, and `gs.indices.Entity.named(...)` selects every link of the entities of those names. `Contact` additionally has a contact `threshold`, and `ContactForce` zeroes any axis whose magnitude is below `min_force` and saturates each axis at `max_force`; see {doc}`the contact reference </api_reference/engine/sensors/contact>` for these and their defaults.

```{figure} ../../_static/images/contact_force_sensor.png
:alt: A Go2 quadruped standing on a ground plane, with a magenta arrow drawn at each foot showing the contact force reported by that foot's ContactForce sensor
```

## Joint torque

`JointTorque` measures the generalized effort delivered at each actuator's output shaft: torque for revolute dofs, force for prismatic dofs. It is a proprioceptive way to sense interaction: an external contact shows up as a change in the effort the joints must supply, without any dedicated contact sensor on the touching link.

The reading models the effort at the gearbox interface:

```
actuator_force = tau_control - armature * qacc + tau_frictionloss + tau_damping
```

Because `qacc` is the constraint-solved acceleration, the reading captures gravity, Coriolis, and contact loads implicitly. In free space the reading is roughly the gravity-plus-Coriolis load; when the arm presses into an obstacle it also carries the contact reaction.

The full script is [`examples/sensors/joint_torque_franka.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/sensors/joint_torque_franka.py), which holds a Franka arm against a fixed wall box and plots control torque against sensed torque:

```python
joint_torque = franka.add_sensor(
    gs.sensors.JointTorque(
        # The joints from the root down to the hand: the seven arm joints. Omit to select every dof.
        dofs_idx_local=gs.indices.Joint.between(None, "hand"),
    )
)

# ... build, then each step ...
tau = joint_torque.read()  # shape ([n_envs,] n_dofs)
```

## Reading contacts without a sensor

Read the contacts from the most recent `scene.step()` with `get_contacts()` on any {doc}`rigid entity </api_reference/engine/entity/rigid_entity/rigid_entity>`. It returns a dict of parallel arrays, one entry per contact that involves the entity.

```python
import genesis as gs

gs.init(backend=gs.gpu)

scene = gs.Scene()
plane = scene.add_entity(gs.morphs.Plane())
ball = scene.add_entity(gs.morphs.Sphere(radius=0.2, pos=(0.0, 0.0, 0.5)))

scene.build()
for _ in range(200):
    scene.step()

contacts = ball.get_contacts()  # all contacts involving the ball
positions = contacts["position"]  # world-frame contact points, shape ([n_envs,] n_contacts, 3)
forces = contacts["force_a"]  # force on geom A, shape ([n_envs,] n_contacts, 3), N
```

Each entry shares a leading contact axis. Index and scalar fields have shape `([n_envs,] n_contacts)`; vector fields have shape `([n_envs,] n_contacts, 3)`. The fields are:

- **`geom_a`, `geom_b`:** global geometry indices of the two geometries in the pair. Recover a geometry with `scene.rigid_solver.geoms[idx]`.
- **`link_a`, `link_b`:** global link indices of the links owning those geometries, recoverable via `scene.rigid_solver.links[idx]`.
- **`position`:** contact point in the world frame, in meters.
- **`normal`:** contact normal, a world-space unit vector.
- **`penetration`:** penetration depth, positive when the geometries overlap.
- **`force_a`, `force_b`:** contact force on geometry A and on geometry B. They are equal and opposite, in newtons.
- **`valid_mask`:** present only when the scene is parallelized. See the note below.

To restrict the result to contacts against one other entity, pass `with_entity`. Passing the entity itself returns self-collisions only, and `exclude_self_contact=True` drops them:

```python
contacts = ball.get_contacts(with_entity=plane)  # only ball-plane contacts
```

:::{note}
With multiple environments, every field carries a leading `n_envs` axis and is padded to the largest contact count across environments, so the same array is rectangular. `valid_mask` (shape `(n_envs, n_contacts)`) marks which rows are real; filter with it before using the data. A scene built without environments returns the fields already trimmed, with no `valid_mask`.
:::

## Net contact force per link

When you only need the total external contact force on each link rather than the individual contact points, use `get_links_net_contact_force()`. It sums the contact forces the solver applied to every link of the entity:

```python
net = ball.get_links_net_contact_force()  # world frame, shape ([n_envs,] n_links, 3), N
```

This is the aggregate the constraint solver accumulated, so it reflects the resolved contact forces rather than the raw manifold. For a link resting on the ground, it balances gravity.

## When to use a contact sensor instead

`get_contacts()` and `get_links_net_contact_force()` pull the whole contact set on demand, which is convenient for scripting and debugging. For a per-link signal you sample every step in a control or training loop (with history, noise, and delay handled for you), attach a contact sensor instead. {py:class}`ContactForce <genesis.options.sensors.options.ContactForce>` reports the net force on a link in its own frame, and the tactile probes estimate dense per-taxel forces. See {doc}`/user_guide/sensing/contact`.

## See also

- {doc}`Tactile <tactile>`: dense per-taxel contact fields (probes and taxels) for tactile skins.
- {doc}`Sensors overview <index>`: sampling rate, `read_ground_truth()`, batched `scene.read_sensors()`, noise, delay, and `history_length`.
- {doc}`Extending Genesis World → Sensors </user_guide/sensing/custom_sensors/index>`: the sensor pipeline and how to add your own sensor type.
