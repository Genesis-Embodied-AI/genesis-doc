# Parallel simulation

```{figure} ../../_static/images/parallel_sim.png
:alt: A grid of Franka arms, each one a separate simulated environment running in parallel.
```

Training a policy takes millions of interaction steps. You need many environments running at once. This tutorial shows how to run many copies of one scene on the GPU and step them all with a single call. The runnable script is [`examples/tutorials/parallel_simulation.py`](https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/examples/tutorials/parallel_simulation.py).

## Why parallelism matters

A single environment cannot keep a GPU busy. A GPU has thousands of cores, and stepping one Franka arm leaves almost all of them idle. Genesis World instead steps many identical copies of a scene at once, so one pass of the physics kernels advances the whole batch.

The learning literature calls this **batching**. In Genesis World, one copy of the scene is an **environment** (**env**), and `n_envs` counts them. Parallelism is not a property of the entities. Describe the plane and the Franka arm exactly as in {doc}`hello_genesis`, then choose the number of copies when you build the scene.

## Building parallel environments

Initialize on a GPU backend, so the batch has cores to run on:

```python
gs.init(backend=gs.gpu)
```

Scene creation and entity loading are unchanged. The only line that differs is `scene.build()`, which takes the number of environments:

```python
# create 20 parallel environments
B = 20
scene.build(n_envs=B, env_spacing=(1.0, 1.0))
```

- `n_envs` is the batch size. With `n_envs=0` (the default) the scene has no batch dimension. With `n_envs > 0`, every state you set or read carries a leading batch dimension of that size.
- `env_spacing` is a `(x, y)` offset in meters that lays the environments out on a grid in the viewer. It affects visualization only. The environments start from identical states, and the spacing does not change any entity's simulated position.

The environments are independent. Each has its own copy of every entity's state, and stepping the scene advances all of them together with one `scene.step()` call.

## Batched tensor shapes

Once the scene is built with `n_envs > 0`, every per-environment quantity has a leading batch dimension. Genesis World documents this with the bracket notation `([n_envs,] ...)`, where the bracketed dimension is present only when the scene is batched. For the Franka arm, which has 9 **dofs** (degrees of freedom):

```python
q = franka.get_dofs_position()  # shape ([n_envs,] n_dofs) -> (20, 9) here
```

The same rule applies to the commands you send. `control_dofs_position` expects a target of shape `([n_envs,] n_dofs)`. To drive all 20 arms to the same joint configuration, tile a single 9-dof pose across the batch:

```python
# control all the robots
franka.control_dofs_position(
    torch.tile(torch.tensor([0, 0, 0, -1.0, 0, 1.0, 0, 0.02, 0.02], device=gs.device), (B, 1)),
)
```

Because the simulation runs on the GPU, build these tensors directly on `gs.device`. This is the Torch device Genesis World selected during `gs.init()`. Keeping data there avoids copying between host and device on every step, which is the dominant cost at large batch sizes. NumPy arrays also work, but incur that transfer.

## Controlling a subset of environments

To act on only some environments, pass `envs_idx`. The batch dimension of the command must then match the number of selected environments, not `n_envs`:

```python
# control only 3 environments: 1, 5, and 7.
franka.control_dofs_position(
    position=torch.zeros(3, 9, device=gs.device),
    envs_idx=torch.tensor([1, 5, 7], device=gs.device),
)
```

The same `envs_idx` argument is available on the state-reading methods (for example `get_dofs_position`) and on the other `control_dofs_*` and `set_dofs_*` methods. You can reset or query individual environments. This is the typical pattern in training, where environments finish episodes at different times.

## Scaling up

Genesis World supports tens of thousands of environments on a single GPU. Turn off the viewer for headless throughput and raise `n_envs`. Memory use grows with the batch. Reduce it if your GPU runs out of VRAM. To measure throughput on your own hardware, use the scripts in [`examples/speed_benchmark`](https://github.com/Genesis-Embodied-AI/genesis-world/tree/main/examples/speed_benchmark) and see {doc}`/user_guide/performance/profiling`.

:::{tip}
Genesis World prints the real-time simulation speed in frames per second (FPS) to the terminal by default. To quiet it, pass `profiling_options=gs.options.ProfilingOptions(show_FPS=False)` to `gs.Scene`.
:::

## See also

- {doc}`hello_genesis`: the single-environment scene this tutorial parallelizes.
- {doc}`control_your_robot`: the full set of `control_dofs_*` and `set_dofs_*` methods, all of which accept a batch dimension and `envs_idx`.
