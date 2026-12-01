# MPMSolver

The `MPMSolver` implements the Material Point Method (MPM) for simulating elastic solids, granular materials, fluids, and phase transitions. It combines Lagrangian particles that track material points with a background Eulerian grid that solves the momentum equations. The materials it supports are listed in {doc}`/api_reference/engine/material/mpm/index`. For usage, see {doc}`/user_guide/physics/beyond_rigid_bodies`.

## Options

```{eval-rst}
.. autoclass:: genesis.options.solvers.MPMOptions
```

```{eval-rst}
.. autoclass:: genesis.options.solvers.MPMVisOptions
```

`MPMVisOptions` extends {py:class}`ParticleVisOptions <genesis.options.solvers.ParticleVisOptions>`, documented with the {doc}`SPH solver <sph_solver>`.

## MPMSolver

```{eval-rst}
.. autoclass:: genesis.engine.solvers.mpm_solver.MPMSolver
    :members:
    :undoc-members:
    :show-inheritance:
```

## See also

- {doc}`/api_reference/engine/entity/mpm_entity`: MPMEntity.
- {doc}`/api_reference/engine/material/mpm/index`: MPM materials.
