# Control your robot

Without actuation, the arm from {doc}`hello_genesis` falls under gravity. Genesis World has a built-in [PD controller](https://en.wikipedia.org/wiki/Proportional%E2%80%93integral%E2%80%93derivative_controller) that takes a target joint position or velocity, plus a force path that bypasses it. This tutorial covers both, and shows how to write the joint state directly, without going through physics. The complete script is [`examples/tutorials/control_your_robot.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/tutorials/control_your_robot.py).

## Scene setup

The scene is the same single-arm setup as in {doc}`hello_genesis`: a ground plane and a Franka arm loaded from MuJoCo XML Format (MJCF), simulated at `dt=0.01` s.

```python
gs.init(backend=gs.gpu)

scene = gs.Scene(
    viewer_options=gs.options.ViewerOptions(
        camera_pos=(0, -3.5, 2.5),
        camera_lookat=(0.0, 0.0, 0.5),
        camera_fov=30,
    ),
    sim_options=gs.options.SimOptions(
        dt=0.01,
    ),
    show_viewer=True,
)

plane = scene.add_entity(gs.morphs.Plane())
franka = scene.add_entity(
    gs.morphs.MJCF(
        file="xml/franka_emika_panda/panda.xml",
    ),
)
scene.build()
```

In every snippet below, the control command comes after `scene.build()` and holds or moves the arm.

## Joints and degrees of freedom

A **joint** connects two links. A degree of freedom (**dof**) is one independent coordinate that a joint contributes. On the Franka arm, each joint contributes one dof: 7 revolute arm joints and 2 prismatic gripper joints make a 9-dof articulated body. Other joint types contribute more. A free joint contributes 6 dofs, and a ball joint contributes 3.

The distinction matters because every control method addresses dofs by the index. Start by mapping the joint names in the MJCF/URDF file to the dof indices the solver assigned them:

```python
joints_name = (
    "joint1",
    "joint2",
    "joint3",
    "joint4",
    "joint5",
    "joint6",
    "joint7",
    "finger_joint1",
    "finger_joint2",
)
motors_dof_idx = [franka.get_joint(name).dofs_idx_local[0] for name in joints_name]
```

`dofs_idx_local` is the dof index relative to this entity, and each single-dof joint exposes a one-element list; hence, the `[0]`. Use `joint.dofs_idx` when you need the dof's global index within the scene.

## Control gains

Position and velocity control run through a PD controller with two gains:

- `kp` (stiffness) scales the force by the distance to the target.

-  `kv` (damping) opposes the motion in proportion to the current velocity, which keeps the dof from overshooting. 

Genesis World reads both gains from the MJCF or URDF file when the model provides them. Set them explicitly to make the behavior reproducible. `set_dofs_force_range` caps the controller's output.

```python
franka.set_dofs_kp(
    kp=np.array([4500, 4500, 3500, 3500, 2000, 2000, 2000, 100, 100]),
    dofs_idx_local=motors_dof_idx,
)
franka.set_dofs_kv(
    kv=np.array([450, 450, 350, 350, 200, 200, 200, 10, 10]),
    dofs_idx_local=motors_dof_idx,
)
franka.set_dofs_force_range(
    lower=np.array([-87, -87, -87, -87, -12, -12, -12, -100, -100]),  # N*m / N
    upper=np.array([87, 87, 87, 87, 12, 12, 12, 100, 100]),
    dofs_idx_local=motors_dof_idx,
)
```

These methods share one pattern, used throughout the control API: you pass a tensor of values and the dof indices they apply to, and the two line up element.

## Setting state versus controlling

`set_*` and `control_*` look similar but do different things:

- `set_*` writes the robot state directly, without consulting the dynamics. The dof reaches the requested value in a single step.

- `control_*` sends a target to the controller. The controller produces forces that move the robot toward the target over several steps, within the dynamics and the force range set above.

Use `set_dofs_position` to reset an episode or place a robot at a starting configuration. Do not use it in a control loop. On a rigid entity, `set_dofs_position` also zeros the velocities of all the entity's dofs by default (`zero_velocity=True`), so the robot starts from rest. Pass `zero_velocity=False` to keep them:

```python
for i in range(150):
    if i < 50:
        franka.set_dofs_position(np.array([1, 1, 0, 0, 0, 0, 0, 0.04, 0.04]), motors_dof_idx)
    elif i < 100:
        franka.set_dofs_position(np.array([-1, 0.8, 1, -2, 1, 0.5, -0.5, 0.04, 0.04]), motors_dof_idx)
    else:
        franka.set_dofs_position(np.array([0, 0, 0, 0, 0, 0, 0, 0, 0]), motors_dof_idx)
    scene.step()
```

With the viewer on, the arm snaps to a new configuration every 50 steps.

## PD and force control

Switching from `set_*` to the matching `control_*` method turns a state assignment into an actuated command. The controller holds a position target until you replace it, so a single call is enough.

```python
franka.control_dofs_position(
    np.array([1, 1, 0, 0, 0, 0, 0, 0.04, 0.04]),
    motors_dof_idx,
)
```

Different dofs can run under different control modes at the same time. If you pass a subset of indices, the remaining dofs keep their previous command. Here the first dof follows a velocity target, and the rest stay under position control.

```python
# control first dof with velocity, and the rest with position
franka.control_dofs_position(
    np.array([0, 0, 0, 0, 0, 0, 0, 0, 0])[1:],
    motors_dof_idx[1:],
)
franka.control_dofs_velocity(
    np.array([1.0, 0, 0, 0, 0, 0, 0, 0, 0])[:1],
    motors_dof_idx[:1],
)
```

`control_dofs_force` applies a torque directly, or a force for prismatic dofs, and skips the PD controller. If you command zero force, gravity takes over and the arm falls:

```python
franka.control_dofs_force(
    np.array([0, 0, 0, 0, 0, 0, 0, 0, 0]),
    motors_dof_idx,
)
```

## Reading forces back

Three accessors report the forces at each dof after a step:

```python
# force applied by the controller
print("control force:", franka.get_dofs_control_force(motors_dof_idx))
# control force plus passive forces, minus bias forces
print("internal force:", franka.get_dofs_force(motors_dof_idx))
# force delivered at the actuator output, after gearbox losses
print("actuator force:", franka.get_dofs_actuator_force(motors_dof_idx))
```

These methods report the force over the last step:

- `get_dofs_control_force:`the force the controller applied. Under position or velocity control, it is computed from the target and gains. Under force control, it equals your input. It is clamped to the dof's force range. A target set since the last step shows only in the next step's force. 

- `get_dofs_force:` the control force plus the passive damping and stiffness forces, minus the bias forces of gravity, Coriolis, and centrifugal effects. It excludes constraint, contact, and external forces.

-  `get_dofs_actuator_force: `the effort the actuator delivers to the dof after gearbox losses. It is the control force minus the armature inertia load, plus the friction loss and passive damping.

Running the full example produces this sequence:

<video preload="auto" controls="True" width="100%">
<source src="../../_static/videos/control_your_robot.mp4" type="video/mp4">
Video: the Franka arm cycling through position, velocity, and force control.
</video>

## Applying external forces

The `control_*` methods act in joint space, through the dofs. Sometimes you need to push or twist a link directly in Cartesian space instead. Examples include a thruster, wind, a scripted tug on a payload, or a disturbance to test how a controller recovers. To apply a **wrench** to a link, a linear force and a torque together, use `apply_external_wrench`.

A wrench lasts for a single step and is then cleared, so reapply it on every step you want it active:

```python
hand = franka.get_link("hand")

for i in range(150):
    # push the hand straight up in the world frame, 50 N
    hand.apply_external_wrench(force=(0.0, 0.0, 50.0))
    scene.step()
```

Both components are optional. `apply_external_force` and `apply_external_torque` are shortcuts for applying only a force or only a torque. Forces are in newtons and torques in newton-meters (N·m). 

To drive many links in one call, use `RigidEntity.apply_links_external_wrench` or `RigidSolver.apply_links_external_wrench`. They take the same arguments, plus the link indices: `links_idx_local` on the entity and the scene-level `links_idx` on the solver. Force and torque have shape `([n_envs,] n_links, 3)`.

Three arguments decide where the wrench acts and which coordinates it uses:

- **`ref`**: the reference frame, either `gs.link_ref_frame.link_origin` (default) or `gs.link_ref_frame.link_COM`, the link's center of mass. It sets the frame that the input coordinates are expressed in. When you give no `pos`, it also sets the point where the force acts.
- **`local`**: by default, the wrench is expressed in world coordinates. Set `local=True` to express it in the reference frame's own coordinates, so the force rotates with the link.
- **`pos`**: the point where the linear force acts. It sets the moment arm of the torque the force induces. With `local=True`, `pos` is an offset from the reference frame's origin, so the point follows the link as it moves. Otherwise, `pos` is a world position. A torque has the same effect wherever it is applied, so `pos` requires a force.e.

A force applied away from the center of mass makes a body rotate as well as translate.  The viewer's {doc}`mouse interaction plugin </user_guide/interaction/viewer_plugin>` works this way. It pulls at the point you grabbed, and the moment about the center of mass turns the body to follow the cursor.

## Pick and place with a suction cup

An industrial suction gripper behaves like an instant rigid grasp. To reproduce it, weld two links together for the duration of the grasp. The rigid solver provides `add_weld_constraint` and `delete_weld_constraint`, which each take the two link indices to attach or detach. The runnable version is [`examples/rigid/suction_cup.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/rigid/suction_cup.py). It moves the end-effector above a cube, welds the two together, carries the cube, and releases it.

Move to a pose above the cube using {doc}`inverse kinematics </user_guide/robot_control/inverse_kinematics_motion_planning>`. Then activate the suction by welding the cube's link to the gripper's `hand` link:

```python
# ... arm moved above the cube via inverse_kinematics + control_dofs_position ...
rigid = scene.sim.rigid_solver
link_cube = cube.get_link("box_baselink").idx
link_franka = franka.get_link("hand").idx
rigid.add_weld_constraint(link_cube, link_franka)
```

While the weld is active, the cube follows the gripper. To move the cube, send more IK targets. To release it, make one call:

```python
rigid.delete_weld_constraint(link_cube, link_franka)
```

:::{note}
The weld is an ideal rigid attachment. It fixes the relative pose of the two links, and it models neither compliance nor a grasp-force limit. For a physically grounded grasp, control the gripper fingers against the object instead.
:::

## See also

- {doc}`hello_genesis`: the minimal scene this tutorial builds on.
- {doc}`/user_guide/robot_control/inverse_kinematics_motion_planning`: solving for joint targets from a desired end-effector pose.
- {doc}`/api_reference/engine/entity/index`: the full entity control API.
