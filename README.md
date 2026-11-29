# glib3d

**Glib3D** is the 3D sibling of [glib](../glib): a Silver library, shipped as a
QuickSilver bundle (`build/glib3d.qs`), for textured 3D rendering in Silver games.
It loads OBJ models, decodes PNG textures, builds procedural meshes, animates
skinned characters, and drives a depth-tested Vulkan renderer through
[`vulkan.qs`](../vulkan-silver) — all without exposing raw Vulkan handles.

It deliberately does **not** replace glib: no 2D, GUI, audio, fonts, or gameplay
classes. For a full 3D game, import both.

## Features

- `Vector3` / `Matrix4` math in `double`, with degree-based trig helpers.
- `Mesh3D` with positions, UVs, optional normals, and 16 ready-to-draw shape
  factories (plane, square, disc, polygon, box, cube, sphere, cylinder, cone,
  capsule, pyramid, frustum, prism, trapezoid prism, torus, wedge).
- `Model3D` — OBJ parsing (including skinned `vs` lines) and one PNG texture per
  model, decoded once and shared by path.
- `Entity3D` — placement, rotation, scale, tint, visibility, model and animator.
- `Camera3D` — five modes: free, first person, second person, third person,
  spectator.
- `Animation3D` / `Animator3D` — `.anim3d` clips, sockets, and smooth crossfades
  for skeletal animation (up to 256 joints per mesh).
- `Renderer3D` — device/swapchain/depth setup, opaque + translucent + outline
  pipelines, MSAA, mipmaps, per-pixel shading, cel shading, ink outlines, a 2D
  overlay stage, and frame screenshots.

## glib vs. glib3d

| Import | You get | Typical use |
| --- | --- | --- |
| `glib.qs` only | 2D: GUI, audio, fonts, 2D camera, gameplay classes | 2D game |
| `glib3d.qs` only | 3D rendering only | renderer test / tech demo |
| **both** | glib for UI and gameplay + glib3d for camera and 3D rendering | full 3D game |

The bundles merge flat into the consumer, so glib3d adds no names that collide
with glib, vulkan, or png. glib3d itself never imports glib.

## Requirements

- The Silver toolchain (`silverc` 0.7.9+); the project is Windows/Linux x86-64.
- `vulkan.qs` from `../vulkan-silver` and `png.qs` from `../png-codec` at build
  time (see [`glib3d.srp`](glib3d.srp)).
- Vulkan at runtime: `vulkan-1.dll` on Windows, `libvulkan.so.1` on Linux.
- `glib.qs` from `../glib` only if you want the full 3D-game setup.

## Build

From this directory:

```bash
silverc glib3d.srp          # produces build/glib3d.qs
```

## Using the library

Consumers need **two** steps: declare the bundle in the project manifest, then
import it in source.

```srp
{
    imports: ["path/to/glib.qs", "path/to/glib3d.qs",
              "path/to/vulkan.qs", "path/to/png.qs"],
    nativeModules: [
        { module: "vulkan1", windows: "vulkan-1.dll", linux: "libvulkan.so.1" }
    ]
}
```

```silver
import * from glib;      // optional: gui, sfx, fonts, gameplay classes
import * from glib3d;    // 3D camera + textured model rendering
```

A typical frame is: create a `Renderer3D` from a window `Instance` + `Surface`,
`prepare` your models, then per frame `beginFrame(clearColor)` → `drawEntity` /
`drawModel` / `drawMesh` / `drawOverlay` → `endFrame()`. See
[`examples/glib3d_test/src/main.sr`](examples/glib3d_test/src/main.sr) for
working API usage.

### Camera modes

| Constant | Mode |
| --- | --- |
| `CAMERA3D_FREE` | Free-fly camera (default) |
| `CAMERA3D_FIRST_PERSON` | At the followed entity's eye |
| `CAMERA3D_THIRD_PERSON` | Behind and above the followed entity |
| `CAMERA3D_SECOND_PERSON` | In front, looking back at the entity |
| `CAMERA3D_SPECTATOR` | Watches the target while free to move |

A mode that needs a target degrades gracefully to free camera when `follow()`
has not been called. Default field of view is 60 degrees.

### Silver caveat

With `silverc` 0.7.9, a method returning `double` is only read correctly when
its result is passed straight into a call or returned; assigned to a local or
used in arithmetic, it is misread as an `int`. Wrap such reads with the exported
identity function:

```silver
double x = readDouble(entity.x());
```

Bulk readers (`Vector3.copyTo`, `Matrix4.copyTo`, `Camera3D.eyeAndDirection`,
`Mesh3D.bounds`) avoid the issue entirely. Note also that compiled `math.sin`,
`math.cos`, `math.sqrt`, etc. return 0 in this toolchain, so glib3d ships its own
`sinDegrees`, `cosDegrees`, `squareRoot`, `atan2Degrees`, and `wrapDegrees`.

## Tests

`examples/glib3d_test` is a headless test runner (no window or GPU needed). From
that directory:

```bash
silverc glib3d_test.srp
build/glib3d_test.exe [assetDir]
```

`assetDir` defaults to `../../../anime3d/assets`. The suite covers math goldens,
all 16 shapes and their winding, OBJ/PNG loading, texture sharing, animation,
all five camera modes, and invalid-input degrade paths; the recorded result is
121/121 checks. Interpreted runs (`silveri`) are not available for `vulkan.qs`
consumers in this toolchain version.

## Layout

```text
glib3d/
  SPEC.md                       normative design + implementation record
  glib3d.srp                    QuickSilver build manifest
  src/
    glib3d.sr                   facade, camera-mode constants, version
    math3d.sr                   Vector3, Matrix4, degree math helpers
    mesh.sr                     Mesh3D + GPU vertex packing
    shapes.sr                   16 shape factories
    model.sr                    Model3D, Texture3D (OBJ + PNG)
    anim.sr                     Animation3D, Animator3D
    entity.sr                   Entity3D
    camera3d.sr                 Camera3D
    renderer.sr                 Renderer3D
  examples/glib3d_test/         headless checks
  build/glib3d.qs               produced bundle
```

For the full specification — including conventions, toolchain findings, and the
verification record — see [`SPEC.md`](SPEC.md). Copyright 2026 Silver.
