# Lights

Lights illuminate a rendered scene. How you add them depends on the backend:

- **Rasterizer (and the viewer):** lights come from the `lights` list on `gs.options.VisOptions`, using the light classes in `gs.options.vis`. With no configuration the scene gets a single directional light, so it is lit out of the box. Set ambient fill separately through `VisOptions.ambient_light`.
- **RayTracer:** there are no light objects. A light is an entity with an `Emission` {doc}`surface </api_reference/engine/entity/surface/emission>`, plus the optional `SphereLight` area lights below and the mesh lights that `scene.add_mesh_light(...)` adds.
- **BatchRenderer:** lights are added at runtime with `scene.add_light(...)`; see {doc}`renderers/batch_renderer`.

For usage and worked examples, see {doc}`/user_guide/rendering/cameras`.

## Rasterizer lights

These classes populate the `lights` list on `gs.options.VisOptions` and light the rasterizer and the viewer.

### `gs.options.vis.DirectionalLight`

A light with parallel rays and no position, like the sun. The scene's default light is one of these.

```{eval-rst}
.. autoclass:: genesis.options.vis.DirectionalLight
```

### `gs.options.vis.PointLight`

A light that emits from a point in space, falling off with distance.

```{eval-rst}
.. autoclass:: genesis.options.vis.PointLight
```

### `gs.options.vis.SpotLight`

A light that emits within a cone from a point in space, brightest along its axis and fading out towards its edge.

```{eval-rst}
.. autoclass:: genesis.options.vis.SpotLight
```

## SphereLight

A spherical area light for the `RayTracer` renderer. Pass one or more in `gs.renderers.RayTracer(lights=[...])` to illuminate a scene, controlling position, color, intensity, and radius. Color values are not restricted to `[0, 1]`, so they can express HDR intensities.

```{eval-rst}
.. autoclass:: genesis.options.renderers.SphereLight
```

## See also

- {doc}`viewer`: `VisOptions`, which holds the rasterizer light list.
- {doc}`renderers/raytracer`: photorealistic rendering.
- {doc}`/api_reference/engine/entity/surface/emission`: emissive surfaces.
