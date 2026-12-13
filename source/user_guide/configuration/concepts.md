# Core concepts

Every Genesis World program is built from the same handful of objects, and every program runs in two phases: you describe a scene, then you build it and step it. This page explains the object model and the computation model. It then covers the local and global indexing scheme, which lets one entity address its own slice of a solver's data. It assumes you have seen the {doc}`minimal example </user_guide/getting_started/hello_genesis>`.

## Object model

```{figure} ../../_static/images/overview.png
:alt: Diagram of the Genesis World object model, showing a scene that contains entities and a simulator, where the simulator holds physics solvers and a coupler
```

A **scene** (see the {doc}`Scene API </api_reference/engine/scene>`) is the top-level container. It owns two things:

-  A simulator that advances the physics.

- A visualizer that draws what you see. 

Add everything to the scene, then build and step it.

An **entity** is one object in the scene, such as a robot, a rigid body, or a body of fluid. Interact with it through its own methods and attributes rather than a global handle. Each entity is described by three pieces:

- **Morph:** the geometry and initial pose, either a primitive shape or a loaded model (see the {doc}`morph API </api_reference/engine/entity/morph/index>`).
- **Material:** the physical model. The material chooses which solver simulates the entity. Liquids exist for both MPM and SPH, for example, and they behave differently.
- **Surface:** the visual surface properties, such as texture, roughness, and reflectivity.

The scene delegates all physics to a **simulator** (see the {doc}`Simulator API </api_reference/engine/simulator>`), which coordinates two kinds of component:

- **Solver:** a physics engine for one class of material. Genesis World ships solvers for rigid bodies, the Material Point Method (MPM), the Finite Element Method (FEM), Position-Based Dynamics (PBD), and Smoothed-Particle Hydrodynamics (SPH), among others. Each entity belongs to exactly one solver, chosen by its material.
- **Coupler:** the bridge between solvers. It transfers forces and resolves interactions across material types, so an MPM fluid can push a rigid body it lands on.

See {doc}`Solvers and coupling </user_guide/physics/coupling/index>` for how to configure them.

## Build and step

Genesis World separates *describing* a simulation from *running* it, and the boundary is `scene.build()`:

```python
scene.build(n_envs=0)
for i in range(1000):
    scene.step()
```

Before `build()`, the scene is only a description. Adding entities registers their morphs, materials, and surfaces, but no simulation data exists yet. `build()` lays out that data, allocates device memory, and compiles the GPU kernels just in time for this exact configuration. Compilation depends on the data layout, so the scene must be frozen first. Note that you cannot add entities after building.

`n_envs` controls parallelism. At `0`, the scene runs a single environment, and results have no batch dimension. With `n_envs > 0`, Genesis World replicates the scene across that many parallel environments (envs), and every input and output has a leading batch dimension. This is why shapes throughout the docs are written `([n_envs,] ...)`: the `n_envs` axis is present when you build with multiple environments and absent otherwise. See {doc}`Parallel simulation </user_guide/getting_started/parallel_simulation>`.

Each `scene.step()` advances the simulation by one timestep `dt`. To capture or restore the full simulation at a point in time, use `scene.get_state()`, which returns a {py:class}`SimState <genesis.engine.states.solvers.SimState>`, and `scene.reset(state)`.

:::{note}
The first build of a new configuration compiles kernels, so it takes longer. Genesis World caches the compiled kernels, and later builds of the same scene configuration reuse the cache and build faster. See {doc}`Hello, Genesis World </user_guide/getting_started/hello_genesis>` for the caching details.
:::

## Local and global indexing

A single scene often holds many entities of the same kind, and a solver stores their data together in one flat array. Understanding how an entity addresses its own portion of that array answers most questions about reading and setting simulation data.

### One field for the whole scene

A solver keeps its state in **fields**. A field is an array that holds one element per particle, dof, or other unit of every entity of its kind, across all environments. For example, the particle fields of the material point method (MPM) solver span the particles of all MPM entities in the scene.

Genesis World stores these entities contiguously and records where each one starts. It does not tag each element with an entity ID, which would cost memory and bandwidth in every kernel that touches the field.

### Two views of the same data

The offset scheme gives you two indexing schemes over the same array:

- **Local indexing:** addresses data within one entity, counting from zero. Examples are the first joint of a robot or the 30th particle of a body of fluid.
- **Global indexing:** addresses the solver's field directly, across every entity in the scene.

```{figure} ../../_static/images/local_global_indexing.png
:alt: Two entities laid out contiguously in a single solver field, each entity's local indices mapping to a global range via a start offset
```

Local indexing is the interface you use. Global indexing is the layout underneath. Entity APIs convert between them by adding the entity's start offset, so you do not handle raw global indices in normal use.

For a particle entity, `set_velocity(vel)` takes velocities shaped for that entity's particles alone. It writes them into the shared field, offset by the entity's `particle_start`, which is its first index in the field. `particle_end` is `particle_start` plus the entity's particle count.

For a rigid entity, arguments named `*_idx_local` are local indices. To read the third degree of freedom (dof), pass a local index:

```python
pos = rigid_entity.get_dofs_position(dofs_idx_local=[2])  # shape ([n_envs,] 1)
```

Internally, this maps to global index `2 + rigid_entity.dof_start` before touching the solver's field. The related [entity component system (ECS)](https://en.wikipedia.org/wiki/Entity_component_system) pattern is a good companion read.

### Direct access to a field

Getters and setters are available at the solver, entity, link, and joint levels, such as `RigidEntity.get_dofs_position`. They apply the offset, return batch-first tensors, and stay correct as the internals change. Read the field directly only for a value that no API exposes. That code is slower and more fragile.

Every entity exposes its solver through `entity.solver`, and the solver's fields are globally indexed. A supported call like this one:

```python
tgt = entity.get_dofs_position()  # shape ([n_envs,] entity.n_dofs)
```

Reading the dofs this way returns the same values you would get by slicing the solver's global field with `entity.dof_start:entity.dof_end`. For the full map from physical quantities to solver fields, see Naming and variables. See {doc}`Naming and variables </user_guide/developers/naming_and_variables>`.

## See also

- {doc}`Hello, Genesis World </user_guide/getting_started/hello_genesis>`: the minimal build-and-step program.
- {doc}`Parallel simulation </user_guide/getting_started/parallel_simulation>`: running many environments at once.
- {doc}`Solvers and coupling </user_guide/physics/coupling/index>`: configuring solvers and the coupler.
- {doc}`Naming and variables </user_guide/developers/naming_and_variables>`: the map from quantities to solver fields.
