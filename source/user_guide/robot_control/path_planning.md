# Path planning

`plan_path` finds a collision-free, time-parametrized trajectory through a robot's joint space, from its current configuration to a goal. The goal is either a joint configuration or a Cartesian pose of one link. It is a kinematic planner: it checks which joint angles collide with the scene and limits how fast each dof moves, without computing forces or dynamics. It returns a {py:class}`PlannerPath <genesis.engine.solvers.rigid.planner.planner.PlannerPath>`, whose waypoints you execute with the controller of your choice.

This page covers `plan_path` on its own. For the full pick-and-place workflow that pairs it with inverse kinematics and gripper control, see {doc}`inverse_kinematics_motion_planning`, whose runnable script ([`examples/tutorials/IK_motion_planning_grasp.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/tutorials/IK_motion_planning_grasp.py)) is the source of truth for the excerpts below.

## Mental model

Planning happens in **configuration space**: a point is a full joint configuration (`qpos`). Give the planner a goal, and it searches for a sequence of configurations that connects the start to the goal without any of them putting the robot in collision.

Two consequences follow:

- **The goal is a configuration or a link pose.** Pass `qpos_goal` when you already have a joint configuration, for example from {doc}`inverse_kinematics_motion_planning`. Pass `goal_link` with `goal_pos`, `goal_quat`, or both, and the planner solves for the configuration.
- **Planning does not move the robot.** `plan_path` plans on a copy of the obstacles and leaves the scene state unchanged. The robot moves only when you send the waypoints to a controller and call `scene.step()`.

The planner starts from the straight line between start and goal, and optimizes it into a path that clears every obstacle. If this attempt fails in an environment, the planner grows one random tree from the start and one from the goal until they connect (RRT-Connect), then optimizes the path they form. It certifies a candidate path when the whole motion, including the motion between waypoints, keeps `safety_margin` from every obstacle. From the certified candidates, it selects the one with the lowest cost. Finally, it times that path under the velocity and acceleration limits of each dof, so each waypoint has a velocity and an acceleration as well as a position.

## Minimal example

Solve IK for a goal pose, plan a path to that configuration, then drive the robot along it:

```python
end_effector = franka.get_link("hand")

qpos_goal = franka.inverse_kinematics(
    link=end_effector,
    pos=np.array([0.65, 0.0, 0.25]),  # world-frame target, meters, Z-up
    quat=np.array([0, 1, 0, 0]),  # w-x-y-z; gripper points down
)

path = franka.plan_path(qpos_goal=qpos_goal)

for waypoint in path.qpos:
    franka.control_dofs_position(waypoint)
    scene.step()
```

The returned `PlannerPath` has these fields:

| Field | Shape | Meaning |
|---|---|---|
| `qpos` | `(n_waypoints, [n_envs,] n_qs)` | Joint configuration at each waypoint. |
| `dofs_vel` | `(n_waypoints, [n_envs,] n_qs)` | Joint velocity at each waypoint. |
| `dofs_acc` | `(n_waypoints, [n_envs,] n_qs)` | Joint acceleration at each waypoint. |
| `dt` | `([n_envs,])` | Time between two waypoints, in seconds. |
| `is_valid` | `([n_envs,])` | Whether the planner certified the trajectory collision-free. |

By default, the waypoints are one simulation step apart, so sending one waypoint per `scene.step()` plays the motion at its planned speed. Pass `num_waypoints` to resample the same motion to a fixed number of waypoints instead. The time between two waypoints, `path.dt`, then generally differs from the simulation step.

:::{tip}
Let the controller settle after the last waypoint. Position control is a PD controller, so the arm trails its commanded target by a small error; stepping a little longer lets it converge before the next phase begins.

```python
for i in range(100):
    scene.step()
```
:::

Preview a planned path in the viewer before executing it:

```python
path_debug = scene.draw_debug_path(path.qpos, franka)  # renders the trajectory
# ... execute the path ...
scene.clear_debug_object(path_debug)  # remove it afterward
```

## Planning to a link pose

Name the link and its target pose in the world frame, and the planner solves for the goal configuration during the search. Joints outside the chain from the root to `goal_link` stay where they are:

```python
path = franka.plan_path(
    goal_link=franka.get_link("hand"),
    goal_pos=(0.65, 0.0, 0.25),  # meters, Z-up
    goal_quat=(0, 1, 0, 0),  # w-x-y-z
)
```

Pass exactly one kind of goal: `plan_path` raises an error when it receives both `qpos_goal` and a Cartesian goal, or neither.

## Parameters

{py:meth}`RigidEntity.plan_path <genesis.engine.entities.rigid_entity.rigid_entity.RigidEntity.plan_path>` lists the default of each argument.

| Argument | Meaning |
|---|---|
| `qpos_goal` | Goal configuration. |
| `goal_link`, `goal_pos`, `goal_quat` | Cartesian goal: the target pose of one link, in the world frame. |
| `qpos_start` | Start configuration; `None` uses the robot's current `qpos`. |
| `num_waypoints` | Number of waypoints to resample the motion to; `None` spaces them one simulation step apart. |
| `max_retry` | Extra attempts for the environments that are still unsolved. Solved environments stop early. |
| `safety_margin` | Minimum clearance, in meters, between the certified path and every obstacle. |
| `ignore_collision` | Skip collision checking and return a straight line in joint space. |
| `seed` | Random seed for this call. Set it to get a reproducible plan. |

The planner keeps each dof within its velocity limit. Set the limit with `set_dofs_vel_limit` and read it with `get_dofs_vel_limit`. Genesis World reads the limit of a URDF joint from the file. For a dof with no limit, the planner uses π rad/s, or π m/s for a prismatic joint.

:::{warning}
A larger `safety_margin` leaves room for the tracking error of the controller, but it also narrows the passages the planner can use. If every route to the goal passes through a gap too narrow for the margin, planning fails and `path.is_valid` is `False`.
:::

## Planning while carrying an object

When the robot holds an object, the planner has to check that object for collision too. By default, `plan_path` detects an entity squeezed between two links of the robot, such as a cube between the gripper fingers, and plans as if the entity moves with them. Set `attach_held_entities=False` to turn the detection off.

To attach an object explicitly, name the link that carries it and pass the entity:

```python
path = franka.plan_path(
    qpos_goal=place_qpos,
    ee_link_name="hand",  # link the object is rigidly attached to
    with_entity=cube,
)
```

The planner accounts for the attachment while it searches, and creates no physical constraint. One explicit attachment covers a single non-articulated entity. To weld links together in the simulation itself, see {doc}`/user_guide/physics/dynamic_equality_constraints`.

## Checking whether planning succeeded

`path.is_valid` is `True` when the planner certified the trajectory collision-free. For a single environment it is a scalar boolean tensor:

```python
path = franka.plan_path(qpos_goal=qpos_goal)
if not path.is_valid:
    print("no collision-free path found within the retry budget")
```

When planning fails, every returned waypoint is the start configuration, so check `path.is_valid` before you execute the path.

## Planning across parallel environments

In a {doc}`batched scene </user_guide/getting_started/parallel_simulation>`, `plan_path` plans for every environment at once. Each field of the path gains an environment dimension, between the waypoint and joint dimensions for `qpos`, `dofs_vel`, and `dofs_acc`:

```python
scene.build(n_envs=16)

path = franka.plan_path(qpos_goal=qpos_goal)
print(path.qpos.shape)  # (n_waypoints, n_envs, n_qs)
print(path.is_valid.shape)  # (n_envs,)
```

Every environment gets the same number of waypoints. An environment whose motion is shorter than the longest one holds its final configuration for the remaining waypoints.

Pass `envs_idx` to plan for a subset; the environment dimension of the result then matches the number of indices:

```python
path = franka.plan_path(
    qpos_goal=qpos_goal,
    envs_idx=[0, 5, 10],
)  # path.qpos: (n_waypoints, 3, n_qs); path.is_valid: (3,)
```

## Notes and gotchas

- **Free and spherical joints are unsupported.** The planner rejects an entity with a free or spherical joint, so a mobile base modeled as a free joint cannot be planned for directly.
- **Plans are reproducible with a seed.** Without `seed`, each call derives its seed from the global seed and a call counter, so two calls on the same problem can return different paths.
- **`ignore_collision=True` returns a straight line.** The planner skips the search and times a straight line in joint space. Use it only when you already know the space is clear.

## See also

- {doc}`inverse_kinematics_motion_planning`: IK, planning, and gripper control in one pick-and-place task.
- {doc}`advanced_ik`: multi-link IK, parallel IK, forward kinematics and the Jacobian.
- {doc}`/user_guide/getting_started/control_your_robot`: position, velocity, and force control in depth.
- {doc}`/user_guide/physics/dynamic_equality_constraints`: weld and screw constraints added at runtime.
