# PBDSolver

The `PBDSolver` implements Position Based Dynamics for simulating cloth, soft bodies, and particle systems with fast, stable steps. The materials it supports are listed in {doc}`/api_reference/engine/material/pbd/index`. For the algorithm, its constraint groups, and usage, see {doc}`/user_guide/theory/soft_solvers` and {doc}`/user_guide/physics/beyond_rigid_bodies`.

## Options

```{eval-rst}
.. autoclass:: genesis.options.solvers.PBDOptions
```

```{eval-rst}
.. autoclass:: genesis.options.solvers.PBDVisOptions
```

`PBDVisOptions` extends {py:class}`ParticleVisOptions <genesis.options.solvers.ParticleVisOptions>`, documented with the {doc}`SPH solver <sph_solver>`.

## PBDSolver

```{eval-rst}
.. autoclass:: genesis.engine.solvers.pbd_solver.PBDSolver
    :members:
    :undoc-members:
    :show-inheritance:
```

## See also

- {doc}`/api_reference/engine/entity/pbd_entity/index`: PBD entities.
- {doc}`/api_reference/engine/material/pbd/index`: PBD materials.
