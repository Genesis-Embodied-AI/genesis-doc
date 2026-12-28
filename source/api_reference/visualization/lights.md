# Lights

Lights illuminate a rendered scene. How you add them depends on the backend:

- **Rasterizer (and the viewer):** pass a light from `gs.lights` to `scene.add_light(...)` before the build. With no light declared, the scene gets a single directional light, so it is lit out of the box. Set ambient fill separately through `VisOptions.ambient_light`.
- **RayTracer:** there are no light objects. A light is an entity with an `Emission` {doc}`surface </api_reference/engine/entity/surface/emission>`, plus the optional `SphereLight` area lights below and the mesh lights that `scene.add_mesh_light(...)` adds.
- **BatchRenderer:** `scene.add_light(...)` takes the directional, point, and spot lights of `gs.lights`, or the keyword form specific to this renderer; see {doc}`renderers/batch_renderer`.

For usage and worked examples, see {doc}`/user_guide/rendering/cameras`.

## Scene lights

### `gs.lights.DirectionalLight`

```{eval-rst}
.. autoclass:: genesis.options.lights.DirectionalLight
```

### `gs.lights.PointLight`

```{eval-rst}
.. autoclass:: genesis.options.lights.PointLight
```

### `gs.lights.SpotLight`

```{eval-rst}
.. autoclass:: genesis.options.lights.SpotLight
```

### `gs.lights.AreaLight`

```{eval-rst}
.. autoclass:: genesis.options.lights.AreaLight
```

## Area light shapes and beams

```{eval-rst}
.. autoclass:: genesis.options.lights.Rectangle
.. autoclass:: genesis.options.lights.Disc
.. autoclass:: genesis.options.lights.Sphere
.. autoclass:: genesis.options.lights.Tube
.. autoclass:: genesis.options.lights.BarnDoors
.. autoclass:: genesis.options.lights.Spread
```

## Units and color temperature

```{eval-rst}
.. autoclass:: genesis.options.lights.Lux
.. autoclass:: genesis.options.lights.Lumen
.. autoclass:: genesis.options.lights.Candela
.. autoclass:: genesis.options.lights.Nit
.. autoclass:: genesis.options.lights.EV100
.. autoclass:: genesis.options.lights.Kelvin
```

## Light handle

`scene.add_light(options)` returns this handle, which changes the light after the build.

```{eval-rst}
.. autoclass:: genesis.engine.light.Light
    :members:
    :undoc-members:
    :show-inheritance:
```

## SphereLight

A spherical area light for the `RayTracer` renderer. Pass one or more in `gs.renderers.RayTracer(lights=[...])` to illuminate a scene, controlling position, color, intensity, and radius. Color values are not restricted to `[0, 1]`, so they can express HDR intensities.

```{eval-rst}
.. autoclass:: genesis.options.renderers.SphereLight
```

## See also

- {doc}`viewer`: `VisOptions`, which holds the ambient light and the shadow settings.
- {doc}`renderers/raytracer`: photorealistic rendering.
- {doc}`/api_reference/engine/entity/surface/emission`: emissive surfaces.
