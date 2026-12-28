# File I/O utilities

Genesis World provides utilities for file operations, path handling, and loading robot and scene descriptions.

## Cache and source directories

Genesis World caches compiled kernels and processed assets. These helpers resolve the cache, source, and asset directories, and clear the in-memory caches.

```{eval-rst}
.. autofunction:: genesis.utils.cache.get_cache_dir
.. autofunction:: genesis.utils.cache.get_gsd_cache_dir
.. autofunction:: genesis.utils.misc.get_src_dir
.. autofunction:: genesis.utils.misc.get_assets_dir
.. autofunction:: genesis.utils.cache.clear_caches
```

## Loading models and meshes

Load a robot description or a mesh by passing a file-based morph (`gs.morphs.URDF`, `gs.morphs.MJCF`, `gs.morphs.Mesh`, `gs.morphs.USD`) to `scene.add_entity(...)`. Supported mesh formats:

| Format | Extension | Notes |
|--------|-----------|-------|
| OBJ | `.obj` | Wavefront OBJ |
| STL | `.stl` | Stereolithography |
| GLB/GLTF | `.glb`, `.gltf` | GL Transmission Format |
| DAE | `.dae` | COLLADA |
| USD | `.usd`, `.usda`, `.usdc`, `.usdz` | Universal Scene Description (via `gs.morphs.USD`) |

For usage, see {doc}`/user_guide/assets/loading_assets`. Each morph and its options are documented under {doc}`/api_reference/engine/entity/morph/file_morph/index`.

## Asset paths

Genesis World resolves a morph's `file` in order:

1. Absolute path (if provided)
2. Relative to current working directory
3. Genesis World assets directory
4. Genesis World asset repository on Hugging Face, downloaded on first use

These functions resolve and download the assets of Genesis World from your own code. For how downloads are approved, see {ref}`asset-downloads`.

```{eval-rst}
.. autofunction:: genesis.utils.assets.get_asset_path
.. autofunction:: genesis.utils.assets.download_assets
```

## See also

- {doc}`/user_guide/assets/loading_assets`: loading robot descriptions and meshes.
- {doc}`/api_reference/engine/entity/morph/file_morph/index`: file-based morphs.
- {doc}`/api_reference/engine/entity/index`: entity loading.
