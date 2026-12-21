# RigidEntity

```{eval-rst}
.. autoclass:: genesis.engine.entities.rigid_entity.rigid_entity.RigidEntity
    :members:
    :inherited-members:
    :undoc-members:
    :show-inheritance:
```

## PlannerPath

A `PlannerPath` holds the trajectory that `RigidEntity.plan_path` returns. See
{doc}`/user_guide/robot_control/path_planning` for how to execute it.

```{eval-rst}
.. autoclass:: genesis.engine.solvers.rigid.planner.planner.PlannerPath
    :members:
```

## Equality constraint types

The value returned by `RigidEquality.type`, for the equality constraints an entity carries. How each one
enters the constraint solve is described in {doc}`/user_guide/theory/rigid_solver/constraints`.

```{eval-rst}
.. autoclass:: genesis.constants.EQUALITY_TYPE()
```
