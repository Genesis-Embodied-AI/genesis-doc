# Rigid bodies

A rigid body is the default kind of entity in Genesis World: a solid that does not deform, simulated by the rigid solver. It is what you get from {doc}`Hello, Genesis World </user_guide/getting_started/hello_genesis>`, and it covers most of robotics: robot arms, grippers, mobile bases, and the props they interact with. The linked guides cover joint parameters, drones, and terrain. For materials that deform or flow, see {doc}`Deformables and fluids <beyond_rigid_bodies>`.

## Adding a rigid body

An entity is rigid whenever its `material` is {py:class}`gs.materials.Rigid <genesis.engine.materials.rigid.Rigid>`, which is the default, so you usually pass only a {doc}`morph </user_guide/assets/loading_assets>`:

```python
box = scene.add_entity(gs.morphs.Box(pos=(0, 0, 0.5), size=(0.2, 0.2, 0.2)))
franka = scene.add_entity(gs.morphs.MJCF(file="xml/franka_emika_panda/panda.xml"))
```

Both are rigid entities. The box is a single body; the Franka is **articulated**, a tree of rigid **links** connected by **joints**.

## Single bodies and articulated bodies

Every rigid entity is a {py:class}`RigidEntity <genesis.engine.entities.rigid_entity.rigid_entity.RigidEntity>`, driven through its own methods rather than a global handle. An articulated entity exposes its structure:

- **Links** (`entity.links`, `entity.n_links`): the individual rigid bodies in the tree.
- **Joints** (`entity.joints`, `entity.n_joints`): the connections between links.
- **Degrees of freedom** (`entity.n_dofs`): the independent coordinates the joints move along. A single free body has 6 dofs; a fixed box has none.

Read and write state through the entity: `get_pos()` and `get_quat()` for the base pose, and `get_dofs_position()` for joint positions. {doc}`Control your robot </user_guide/getting_started/control_your_robot>` covers driving those dofs with a controller, and {doc}`Robot control </user_guide/robot_control/inverse_kinematics_motion_planning>` does the same for arms.

## Fixed and free bases

Whether an entity's base is bolted to the world or floats freely depends on the morph. An MJCF file specifies the base joint itself; a URDF base is free (a 6-dof joint to the world) unless you pass `fixed=True`. See {doc}`Loading assets </user_guide/assets/loading_assets>` for the details.

## Physical properties

The rigid material sets how a body interacts physically. Pass a configured `gs.materials.Rigid` to override the defaults:

```python
box = scene.add_entity(
    gs.morphs.Box(pos=(0, 0, 0.5), size=(0.2, 0.2, 0.2)),
    material=gs.materials.Rigid(
        rho=1000.0,               # density in kg/m3, used to estimate mass
        friction=1.0,             # sliding (Coulomb) friction coefficient
        friction_torsional=0.005, # resists spin about the contact normal (meters)
        friction_rolling=0.0001,  # resists rolling about the tangent axes (meters)
    ),
)
```

Torsional and rolling friction take effect only once you enable them on the solver, since they slow down the constraint solve on every contact:

```python
scene = gs.Scene(
    rigid_options=gs.options.RigidOptions(
        friction_cone=gs.friction_cone.elliptic,  # exact isotropic cone (default: pyramidal)
        enable_torsional_friction=True,
        enable_rolling_friction=True,              # requires enable_torsional_friction
    ),
)
```

Choose the elliptic `friction_cone` when resting objects have to stay put rather than creeping slowly. Paired with the default Newton `constraint_solver` it also unlocks the `signorini` contact resolution, which we then select by default: friction is bounded by the normal force the contact has developed, so a fast-sliding body decelerates at `friction` times gravity instead of lifting off a flat floor. Set `contact_resolution` explicitly to override that choice. If you set `contact_resolution=gs.contact_resolution.signorini` and leave `friction_cone` unset, Genesis World selects the elliptic cone, because `signorini` requires it.

Two examples show each coefficient on its own. [`examples/rigid/torsional_grasp.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/rigid/torsional_grasp.py) pinches a ball between two plates and spins it, and the point contact resists the spin only through `friction_torsional`. [`examples/rigid/rolling_coast.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/rigid/rolling_coast.py) rolls two balls side by side, and only the one with a `friction_rolling` coefficient coasts to a stop.

### Properties of selected links and geoms

The material applies to every collision geom of the entity. To give some links or geoms their own density or friction, build the entity from an entity spec, {py:class}`gs.entities.Rigid <genesis.options.entities.Rigid>`, and select those parts on it before adding it. Here the fingers of a Franka arm grip harder than the rest of the arm:

```python
franka_spec = gs.entities.Rigid(
    morph=gs.morphs.MJCF(file="xml/franka_emika_panda/panda.xml"),
)
franka_spec.select(gs.indices.Link.named("left_finger", "right_finger")).set_friction(1.5)
franka = scene.add_entity(spec=franka_spec)
```

`gs.indices.Link` selects links by name or glob pattern, and `gs.indices.Geom` selects collision geoms by name or by their order in the asset. The selection setters are `set_rho`, `set_friction`, `set_friction_torsional` and `set_friction_rolling`. A value set on geoms overrides one set on their links, which overrides the material. {doc}`/api_reference/engine/entity/entity_spec` lists the selectors and setters. [`examples/rigid/franka_cube.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/rigid/franka_cube.py) raises the friction of the fingertip pads alone.

The rigid solver governs how these bodies actually push on each other: contact, collision geometry, and constraints. {doc}`Theory and modeling </user_guide/theory/rigid_solver/index>` documents that model, and covers {doc}`contact resolution </user_guide/theory/rigid_solver/constraints>` in full.

```{toctree}
:hidden:
:maxdepth: 1

joints_and_actuators
```

## See also

- {doc}`/user_guide/getting_started/control_your_robot`: driving a rigid robot with the built-in controller.
- {doc}`/user_guide/robot_control/inverse_kinematics_motion_planning`: inverse kinematics and collision-free planning.
- {doc}`beyond_rigid_bodies`: the non-rigid solvers (MPM, FEM, PBD, SPH) that share the scene.
- {doc}`/user_guide/theory/rigid_solver/index`: the contact and constraint model behind rigid dynamics.

```{toctree}
:hidden:
:maxdepth: 1

dynamic_equality_constraints
drone_entity
terrain
```
