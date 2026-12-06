# Concepts and Configuration

Getting Started shows what a program looks like. This section explains the reasoning behind why it works this way. It follows the two-phase model at the heart of the API: describe a scene, then build it once and step it. Almost every configuration choice belongs to the describe phase, and `build()` freezes it. Read this section to understand the object model, and to choose backends, options, conventions, and saved state deliberately.

```{toctree}
:hidden:
:maxdepth: 1

concepts
initialization
config_system
conventions
simulation_tuning
checkpoints
differentiable_simulation
```
