# Glib3D (`glib3d.qs`)

> **TL;DR for AIs:** Glib3D is the 3D sibling of `glib.qs` — NOT a replacement for
> it. Written in Silver, shipped as a QuickSilver library **`glib3d.qs`**. It adds
> 3D model loading, texture mapping, 3D shape rendering, and a 3D camera with
> first-person / second-person / third-person / spectator / free modes. It sits on
> `vulkan.qs` for all draw calls. It does NOT do 2D, GUI, audio, or fonts — that
> is glib's job; import BOTH libraries for a full 3D game (glib = gui, sfx, fonts,
> gameplay classes; glib3d = 3D camera + textured model rendering). This file is
> the contract — normative keywords (MUST / MUST NOT / SHOULD) apply to every
> implementation step.

## 0. How to read this spec (prerequisites)

Read in this order before writing any code:

1. `SILVER_REASON_OF_EXISTENCE.md` — the one layering rule: terse `private` guts + friendly `public` wrappers with full-word names. Glib3D MUST follow it.
2. `REQUIRED_CODE_STYLE.md` — `i++` loops (never `i = i + 1` / `i += 1`); whole-string `==` / `startsWith` / `endsWith` checks, never per-char chains.
3. `../glib/SPEC.md` — the 2D sibling. EVERY convention it defines applies here too (manifest shape, `valid()` results, idempotent teardown, naming, no `#on` regions in bundle sources). Read it before this file's S3 onward.
4. `../vulkan-silver/SPEC.md` S0–S8 — what `vulkan.qs` provides (buffers, textured pipelines, `floatBits` staging protocol, `double[]` geometry findings in S10.9). Glib3D MUST reuse it, not reimplement it.
5. `../DOCS/222. qs lib files.md` — what a `.qs` bundle is, how to produce one (`type: quicksilver`), how to consume one (`imports` + `import`).
6. `../DOCS/254. native modules.md` — the ONLY native bridge. Glib3D adds NO new native bridge except through `vulkan.qs`.
7. `../DOCS/225. keyboard input.md` + `../DOCS/226. mouse input.md` — input event model the free camera builds on.
8. `../DOCS/194. image.md` — image/PNG handling reference (textures).

## 1. Relationship to glib (the one rule this library exists by)

Glib and glib3d are siblings, not layers, not alternatives:

- **glib** = 2D: GUI, sound effects, font rendering, 2D camera, 2D asset loading, and the premade gameplay "boxes" (Character / health / Projectile / Npc classes).
- **glib3d** = 3D: model loading, texture mapping, 3D shapes, 3D camera (all five modes in S8).

| You import | You get | Typical use |
|---|---|---|
| `glib.qs` only | 2D everything | 2D game (see `../megaman`) |
| `glib3d.qs` only | 3D rendering only — no gui/audio/loop niceties | 3D tech demo, renderer test |
| **both** | glib for gui, sfx, fonts, gameplay classes + glib3d for 3D camera + textured models | **full 3D game — the main use case** |

Rules that follow from this split:

- glib3d MUST NOT depend on or import `glib.qs` (pairing happens in the CONSUMER's manifest — S3).
- glib3d MUST NOT re-provide anything glib already provides (no audio, no GUI widgets, no 2D camera, no font rendering).
- Both bundles merge FLAT into one consumer program, so no glib3d name may collide with a glib / vulkan / png name (S11 naming rules).

## 2. Goal and non-goals

**Goal:** a Silver-importable `glib3d` module that makes 3D games as readable as glib makes 2D games:

```silver
import * from glib;      // gui, sfx, fonts, gameplay classes
import * from glib3d;    // 3D camera + textured model rendering

void main() {
    Game game = new Game("Silver 3D Game", 1280, 720);

    Model3D heroModel = new Model3D("assets/hero.obj");
    heroModel.setTexture("assets/hero.png");       // PNG texture
    Entity3D hero = new Entity3D("hero", 0.0, 0.0, 0.0);
    hero.setModel(heroModel);

    Camera3D camera = new Camera3D(0.0, 2.0, 6.0);
    camera.follow(hero);
    camera.setMode(CAMERA3D_THIRD_PERSON);

    // ... run the loop (glib Game or consumer loop), update + draw per frame
}
```

The per-frame drawing is textured 3D meshes through `vulkan.qs`; the consumer
never touches a raw handle, vertex buffer, or projection matrix (S7/S9).

**Non-goals (explicitly out of scope for v1):**

- Replacing glib (no 2D, GUI, audio, font rendering — ever, that is glib's surface).
- A physics engine, scene-graph editor, or shader compiler.
- Animation / skeletal skinning, PBR lighting, multi-material models (v1 is static meshes + one texture; see S14).
- Own `vk*` grants or any native bridge beyond what `vulkan.qs` already declares.
- macOS / MoltenVK (inherits the `vulkan.qs` platform matrix).

## 3. Hard constraints (no exceptions)

- MUST be Silver (`.sr`) + emitted x86-64 only. MUST NOT add `.c/.h/.cpp/.hpp` anywhere.
- MUST NOT spawn `cmd` / `powershell` / `bash` / any shell, and MUST NOT ship `.ps1/.bat/.sh` helpers.
- MUST NOT shell out to `gcc`/`ld`/linkers. The compilers emit PE (Windows) / ELF (Linux) themselves.
- MUST NOT add own `vk*` grants. All Vulkan goes through `vulkan.qs`. Glib3d calls `vulkan.qs` public API only.
- MUST NOT import `glib.qs` (standalone library; pairing is consumer-side).
- MUST be memory-safe. Oversized read buffers are preferred over exact fits — never undersize a DLL-written struct.
- New code MUST run under both `silveri` (interpret) and `silverc` (compile) with identical behavior.
- `#on WINDOWS` / `#on LINUX` regions are FORBIDDEN in all `src/*.sr` bundle sources (bundles are not preprocessed at consumption — `vulkan-silver/SPEC.md` S10.8).

## 4. Deliverable: a `.qs` library

- The product is **one bundle**: `glib3d/build/glib3d.qs` (QuickSilver v2 container, magic `QSLIB2` — see `DOCS/222`).
- Producing manifest (`glib3d/glib3d.srp`, to be created):

```srp
{
    name: "glib3d",
    version: "0.1.0",
    type: "quicksilver",
    entry: "src/glib3d.sr",
    sources: [ "src/glib3d.sr", "src/math3d.sr", "src/mesh.sr", "src/shapes.sr", "src/model.sr", "src/entity.sr", "src/camera3d.sr", "src/renderer.sr" ],
    output: "build/glib3d.qs",
    imports: ["../vulkan-silver/build/vulkan.qs", "../png-codec/build/png.qs"]
}
```

- Consumers do **two** steps (both required). Full 3D game (both libraries):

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
import * from glib;
import * from glib3d;
```

The `nativeModules` stanza is the standard `vulkan.qs` consumer rule
(`vulkan-silver/SPEC.md` S3). A glib3d-only consumer drops `glib.qs` from
`imports` and everything else stays the same.

## 5. Dependencies

| Dependency | Use | Rule |
|---|---|---|
| `vulkan.qs` (`../vulkan-silver/`) | ALL draw calls, swapchain, pipelines, buffers, texture upload | MUST reuse; MUST NOT duplicate `vk*` grants |
| `png.qs` (`../png-codec/`) | Texture decode for model textures | Decode once at load; never decode per frame |
| `glib.qs` (`../glib/`) | NONE — optional co-import by the consumer only | glib3d itself MUST NOT import it |

**Known `vulkan.qs` prerequisites (gaps glib3d needs closed first):**

- A **depth attachment** in the render pass + framebuffer and **depth-tested** textured pipeline variants (current `vulkan.qs` surface is color-only per its SPEC S6). This is a `vulkan-silver` milestone, not a glib3d one — do not fake it, coordinate.
- v1 does MVP transforms **CPU-side in Silver** (transform vertices into `vulkan.qs` staging per frame, `double` math all the way — `vulkan-silver/SPEC.md` S10.9). No new 3D SPIR-V needed for v1.

## 6. Architecture (layers — built bottom-up)

```text
Silver 3D game (consumer)
  ├─ glib.qs (optional sibling): gui, sfx, fonts, 2D assets, gameplay classes
  └─ glib3d.qs public API (S9: Vector3, Matrix4, Mesh3D, Model3D, Entity3D, Camera3D)
       └─ vulkan.qs public API (buffers, textured pipelines, texture upload)
            └─ bare vulkan1 grants → vulkan-1.dll / libvulkan.so.1
```

| Layer | Responsibility | Notes |
|---|---|---|
| `Vector3` / `Matrix4` | 3D math on `double`s | Pure data + math, no OS calls; `double[]` is the verified way to carry geometry (vulkan-silver S10.9) |
| `Mesh3D` + shape factories | Vertex/UV/index staging; the 16-factory shape family (S9 shapes subsection) | Emitters follow the `vulkan.qs` staging protocol (`floatBits` slots) |
| `Model3D` | OBJ parse + texture bind | Load once at startup; missing file → invalid object, never a crash |
| `Entity3D` | World placement (`x/y/z` doubles + yaw), model reference, `update`/`draw` hooks | Glib3d's own base class — NOT glib's `GameObject` (no cross-bundle inheritance; bridge in consumer code) |
| `Camera3D` | View + perspective projection, the five modes (S8) | Follows an `Entity3D` or free-flies |

## 7. 3D conventions (normative)

- **World axes:** right-handed — `+x` right, `+y` up, camera faces `-z` (`+z` toward the viewer). Vulkan's NDC Y-flip and depth range are handled INSIDE the projection; consumer math never sees NDC.
- **All public 3D math is `double`** (positions, angles, matrices). Integers only where they are counts/indices.
- **Angles are degrees in every public API** (`yawDegrees`, `fovDegrees`); radians stay internal.
- Coordinates are ALWAYS `x` / `y` / `z` (the one short name that is legal everywhere, per `SILVER_REASON_OF_EXISTENCE.md` S4).

## 8. Camera modes (normative)

The language has no enums (`vulkan-silver/SPEC.md` S10.2), so modes are **int
globals** declared in `src/glib3d.sr`:

| Constant | Mode | Behavior |
|---|---|---|
| `CAMERA3D_FREE` | Free camera (default) | Detached fly camera: consumer input calls `moveForward` / `moveRight` / `moveUp` + `setPitch` / `setYaw` |
| `CAMERA3D_FIRST_PERSON` | First person | Locked to the follow target's eye position, looking along its yaw |
| `CAMERA3D_THIRD_PERSON` | Third person | Behind and above the follow target, looking at it |
| `CAMERA3D_SECOND_PERSON` | Second person | In front of the follow target, turned around, looking back at its face |
| `CAMERA3D_SPECTATOR` | Spectating | Tracks/watches the follow target without controlling it; free to move while watching |

Rules:

- A target-requiring mode (`FIRST/SECOND/THIRD_PERSON`, `SPECTATOR`) with no `follow` target set degrades to FREE behavior — never a crash.
- `setMode` switches instantly, keeps position/follow state; `clearFollow` implies FREE.
- Default mode is `CAMERA3D_FREE`; default `fieldOfView` is 60 degrees.

## 9. Planned public API (v1 — names are normative, signatures use full words)

Module name is `glib3d` (`mod export glib3d;`). Every `src/*.sr` file declares
`mod export glib3d;` so consumers keep writing exactly `import * from glib3d;`.

```silver
class Vector3 {
    construct(double x, double y, double z);
    double x(); double y(); double z();
    double length();
    Vector3 normalized();
    Vector3 add(Vector3 other); Vector3 subtract(Vector3 other);
    Vector3 scale(double factor);
    double dot(Vector3 other); Vector3 cross(Vector3 other);
}
class Matrix4 {
    construct();
    void loadIdentity();
    void translate(double x, double y, double z);
    void rotateX(double angleDegrees); void rotateY(double angleDegrees); void rotateZ(double angleDegrees);
    void scale(double xScale, double yScale, double zScale);
    Matrix4 multiply(Matrix4 other);
    Vector3 transformPoint(Vector3 point);
}
Matrix4 perspective(double fieldOfViewDegrees, double aspectRatio, double nearPlane, double farPlane);
Matrix4 lookAt(Vector3 eye, Vector3 target, Vector3 up);

class Mesh3D {
    construct(double[] positions, double[] uvs, int[] indices);
    bool valid(); int vertexCount(); int indexCount();
    void destroy();
}
// shape factories (planeMesh, boxMesh, sphereMesh, ...): see the
// "3D shape factories" subsection below — 16 of them, all returning Mesh3D

class Model3D {
    construct(string modelPath);              // .obj — the ONLY v1 model format (S10)
    bool valid(); string modelPath();
    bool setTexture(string texturePath);      // PNG; returns false and keeps last texture on missing/corrupt
    bool hasTexture();
    Mesh3D mesh();
    void destroy();
}
class Entity3D {
    construct(string entityName, double x, double y, double z);
    string name(); double x(); double y(); double z();
    void setPosition(double x, double y, double z);
    double yaw(); void setYaw(double yawDegrees);
    void setModel(Model3D model);
    void update(double deltaTime);
    void draw(Camera3D camera);
    void destroy();
}
class Camera3D {
    construct(double x, double y, double z);
    int mode(); void setMode(int cameraMode);          // CAMERA3D_* constants
    double x(); double y(); double z();
    void setPosition(double x, double y, double z);
    double pitch(); double yaw();
    void setPitch(double pitchDegrees); void setYaw(double yawDegrees);
    double fieldOfView(); void setFieldOfView(double fovDegrees);
    void follow(Entity3D target); void clearFollow();
    void moveForward(double distance); void moveRight(double distance); void moveUp(double distance);
    Matrix4 view(); Matrix4 projection(double aspectRatio);
}
```

Rules (same conventions as `glib/SPEC.md` S6):

- Fallible setup returns an object that is ALWAYS non-null; check `valid()` (no union types in the language).
- Teardown (`destroy()`) is null-safe + idempotent.
- Events/handlers are `void ()`-only when input hooks land — handlers read state, they take no payload.
- Exact per-frame hook names (wiring `Entity3D.update/draw` into a glib `Game` loop or a consumer loop) are TBD in M1 — same honesty rule as `glib/SPEC.md` S7.

### 3D shape factories (`src/shapes.sr`)

Every shape is a free function returning a ready-to-draw `Mesh3D` — no vertex
lists in gameplay code. Two families: **flat** (zero-thickness surfaces lying
in the XZ plane, visible from `+y` — ground quads, decals, floors) and
**solids** (closed volumes). All dimensions are `double`; counts are `int`.

```silver
// flat family (in the XZ plane, facing +y)
Mesh3D planeMesh(double width, double depth);              // rectangle
Mesh3D squarePlaneMesh(double size);                       // square
Mesh3D discMesh(double radius, int segmentCount);          // circle
Mesh3D polygonPlaneMesh(double radius, int sideCount);     // any regular polygon (5 = pentagon)

// solid family (closed volumes)
Mesh3D boxMesh(double width, double height, double depth); // rectangular prism ("3D rectangle")
Mesh3D cubeMesh(double size);                              // all sides equal ("3D square")
Mesh3D sphereMesh(double radius, int segmentCount, int ringCount); // ball
Mesh3D cylinderMesh(double radius, double height, int segmentCount);
Mesh3D coneMesh(double radius, double height, int segmentCount);
Mesh3D capsuleMesh(double radius, double height, int segmentCount);
Mesh3D pyramidMesh(double baseWidth, double baseDepth, double height);
Mesh3D frustumMesh(double bottomWidth, double bottomDepth,
                   double topWidth, double topDepth, double height); // truncated pyramid
Mesh3D prismMesh(double radius, double height, int sideCount); // extruded regular polygon (pentagon/hexagon/octagon/...)
Mesh3D trapezoidPrismMesh(double bottomWidth, double topWidth,
                          double height, double depth);    // extruded trapezoid
Mesh3D torusMesh(double ringRadius, double tubeRadius,
                 int ringSegmentCount, int tubeSegmentCount); // ring / donut
Mesh3D wedgeMesh(double width, double height, double depth);   // right-angle ramp
```

Shape-name mapping (the everyday word → the factory):

| You call it | Flat | Solid |
|---|---|---|
| rectangle | `planeMesh` | `boxMesh` |
| square | `squarePlaneMesh` | `cubeMesh` |
| circle / ball | `discMesh` | `sphereMesh` |
| polygon (N sides) | `polygonPlaneMesh` | `prismMesh` |
| pentagon | `polygonPlaneMesh(…, 5)` | `prismMesh(…, 5)` |
| cylinder | — | `cylinderMesh` (+ `capsuleMesh` for rounded ends) |
| trapezoid | — | `trapezoidPrismMesh` (+ `frustumMesh` for a tapered one) |
| triangle | `polygonPlaneMesh(…, 3)` | `prismMesh(…, 3)` (triangular prism) |
| ring / donut | — | `torusMesh` |
| ramp / slope | — | `wedgeMesh` (+ `pyramidMesh`, `coneMesh` for peaks) |

Rules:

- **Validation, never crash:** non-positive dimensions, `sideCount`/`segmentCount` below the minimum (3), or non-finite inputs produce an INVALID `Mesh3D` (`valid()` == false). Counts are clamped to a maximum of 256 to bound memory (house clamp-in-construct rule).
- **Placement:** `boxMesh`, `cubeMesh`, `sphereMesh`, `cylinderMesh`, `coneMesh`, `capsuleMesh`, `prismMesh`, `trapezoidPrismMesh`, `torusMesh` are CENTERED on the local origin; `pyramidMesh`, `frustumMesh`, `wedgeMesh` sit with their base on the `y == 0` plane (ground-aligned by default). Flat shapes lie in the XZ plane.
- **Curved surfaces are faceted** at the given counts (flat-shaded segments/rings); smooth normals arrive with v2 lighting (S14). v1 meshes carry positions + UVs + indices ONLY — no normals.
- **UVs:** planar `0..1` per face for flat and boxed shapes, cylindrical wrap for the cylinder family, spherical wrap for `sphereMesh`, radial wrap for `discMesh`/`torusMesh`.
- **Winding is UNIFORM across every shape** (one fixed winding, decided in M1 when the depth-tested pipeline lands) so a single cull mode covers the whole family. Solids are closed volumes — no missing caps on cylinder/cone ends.
- Capsule `height` is the cylindrical mid-section (total height is `height + 2*radius`); `capsuleMesh(r, 0, n)` degenerates to a sphere, never an error.

## 10. Assets

- **OBJ:** the ONLY model format for v1 (plain text; parsed with std `fs` + whole-string checks — the same pure-Silver precedent as glib's PNG/Opus choices). Missing/corrupt file → invalid `Model3D` (`valid()` == false), never a crash. Parse once at load, off the hot path.
- **PNG:** the ONLY texture format for v1, decoded via `png.qs`. Decode once at load; per-frame work is buffer/texture handles + staging only.
- Untextured models render with a caller-set solid tint (default white) through `vulkan.qs`'s texel-times-tint pipeline (white tint reproduces the texel exactly).
- glTF / GLB, animation/skinning, multi-texture materials: out of scope for v1 (S14).

## 11. Style, naming, and testing

- Follows `SILVER_REASON_OF_EXISTENCE.md` S4 + `REQUIRED_CODE_STYLE.md`, plus glib3d-specific collision rules:
  1. Machine state is `private` + short (`px/py/pz`, `fov`, `buf`, handles). Clamp/validate in `construct` and setters.
  2. Every public signature uses full words **including param names**. Only `x`/`y`/`z` stay short everywhere.
  3. **Class names end in `3D`** (`Camera3D`, `Mesh3D`, `Model3D`, `Entity3D`) or are otherwise unique (`Vector3`, `Matrix4`) — importing glib + glib3d together MUST work, and both bundles merge flat, so `Camera3D` MUST NOT collide with glib's `Camera`, etc.
  4. Internal cross-module helpers get a `glib3d`-prefixed globally-unique bare name (`glib3dParseObjLine`, `glib3dEmitTri`) — MUST NOT collide with `glib`-prefixed, `vulkan`-prefixed, or png helpers, or each other.
  5. `for (int i = 0; i < n; i++)`, `i++`, whole-string `==` checks (OBJ parsing included).
- Layout inside `glib3d/` (mirrors `../glib/`):

```text
glib3d/
  SPEC.md                // this file (normative)
  glib3d.srp             // type: quicksilver manifest (+ imports vulkan.qs, png.qs)
  src/                   // one file per class family, every file `mod export glib3d`
    glib3d.sr            // facade: module decl + CAMERA3D_* mode constants
    math3d.sr            // Vector3 + Matrix4 + perspective/lookAt
    mesh.sr              // Mesh3D core (staging, counts, validity)
    shapes.sr            // the 16 shape factories (S9 shapes subsection)
    model.sr             // Model3D (OBJ parse + texture bind via png.qs)
    entity.sr            // Entity3D
    camera3d.sr          // Camera3D + mode logic
    renderer.sr          // Renderer3D: device/swapchain/depth/pipelines/frames (S16.4)
  examples/glib3d_test/  // headless checks (S16.5)
  build/                 // glib3d.qs ONLY (pure library; games live elsewhere)
```

- Verification: `glib3d.qs` builds; a demo game (both libraries) compiles `--os WINDOWS`, degrades gracefully on missing model/texture, and exits 0; no regressions in `../megaman` (glib) or `vulkan-silver` demos.

## 12. Roadmap (v1 definition of done)

Status as of 2026-10-22 (details and evidence in S16):

- [x] `glib3d.srp` (`type: quicksilver` + `imports: vulkan.qs/png.qs`) builds `build/glib3d.qs`.
- [x] Math core: `Vector3` / `Matrix4` round-trip against hand-computed goldens (perspective, lookAt, rotations) — `examples/glib3d_test`.
- [x] `vulkan.qs` depth prerequisite closed in `../vulkan-silver` (depth attachment + colour/depth render pass + depth-tested mesh pipeline, `vulkan-silver/src/depth.sr`).
- [x] OBJ load → textured models on screen: verified on an AMD RX 9060 XT through real swapchain frames read back as PNGs (S16.5), Vulkan validation layer clean.
- [x] 3D shape family: all 16 factories, uniform outward winding verified triangle-by-triangle.
- [x] Camera modes: all five, verified headlessly (eye position + view direction per mode).
- [x] Demo game importing BOTH `glib.qs` and `glib3d.qs` compiles `--os WINDOWS` (`../anime3d`), its headless `--sim` exits 0, and its windowed path renders and exits 0 (hidden-window runs; a visible interactive session by a human is still to come).
- [x] No regressions in `vulkan-silver` demos or the vulkan.qs games rebuilt (gangsters paradise 78/78, monsteria 29/29, vnl 213/213 + 43/43). `../megaman` does NOT build, but fails identically against the pre-milestone vulkan.qs (`unknown method "mmFontDraw"` — its manifest lists per-file sources), so that is pre-existing.

## 13. Toolchain usage

```text
silveri app.sr             // interpret: fast to run, no build step
silverc app.sr -o app.exe  // compile: native x86-64 executable
silverc -i input.srp -o file.exe  // legacy project-manifest form (equivalent)
```

`silveri` is for iteration; `silverc` always wins on raw performance. Same `.sr` source either way.

## 14. Open questions

1. Mouse-look for FREE/SPECTATOR needs pointer motion events (`vulkan-silver` M3 event grants). Until then: free camera turns via keys or consumer-fed `setPitch`/`setYaw`.
2. CPU-side MVP budget: vertex counts where per-frame CPU transform in Silver stops being fast enough; a matrix path in SPIR-V tables is the later fix.
3. Lighting model: v1 is unlit (texture × tint only); flat per-face shading is the likely v2 step.
4. One texture per model in v1; multi-material OBJs render with the first texture + tint.
5. The glib `GameObject` ↔ `Entity3D` bridge (adapter class in the demo consumer) — exact helper names TBD in M1.

## 15. References

- `../SILVER_REASON_OF_EXISTENCE.md`, `../REQUIRED_CODE_STYLE.md`
- `../glib/SPEC.md` (2D sibling — conventions shared), `../vulkan-silver/SPEC.md` (+ `references/EXPORTS.md`)
- `../png-codec/` (texture decode), `../opus-codec/` (audio — glib's side, never glib3d's)
- `../DOCS/` — esp. 222 (qs lib files), 194 (image), 225 (keyboard input), 226 (mouse input), 252 (anonymous function parameters / `void ()`-only handlers), 254 (native modules)

## 16. Implementation record (M1, 2026-10-22)

### 16.1 Methods returning `double` (silverc 0.7.9)

A method that returns `double` is read correctly ONLY when its result is
passed straight into a call argument or returned. Assigned to a local
(`double a = v.x();`), stored, or used in arithmetic, the result is
miscompiled as an `int` (the raw IEEE bits get converted: `3.0` reads as
`4.61394e+018`). Free functions returning `double` are fine everywhere, and
public `double` FIELDS read fine. Probed minimally; consequences:

- Library code never consumes a double-returning method in an expression:
  classes read their own (or a same-class instance's) private fields, and
  cross-class reads go through free functions (`glib3dEntityX(e)` etc.).
- The S9 accessors stay as specified (they work in argument position), and
  consumers wrap: `double x = readDouble(entity.x());` (`readDouble` is a
  public identity function). Bulk readers avoid the issue entirely:
  `Vector3.copyTo(double[])`, `Matrix4.copyTo(double[])`,
  `Camera3D.eyeAndDirection(double[])`, `Mesh3D.bounds(double[])`.

### 16.2 Compiled `math.*` returns 0

`math.sin/cos/tan/sqrt/atan2/floor` all return 0 in compiled code, and
`math.abs` is routed to the integer msvcrt `abs`. glib3d therefore carries
its own: `sinDegrees`, `cosDegrees`, `squareRoot`, `atan2Degrees`,
`wrapDegrees` (range-reduced Taylor / Newton / halving-atan, ~1e-9), public
because every consumer needs them too.

### 16.3 Deviation: MVP on the GPU, not per-vertex on the CPU (S5)

S5 planned CPU-side MVP with per-frame staging. `floatBits` is a loop and a
VRoid character is ~80k vertices per pose, so per-frame CPU transform +
re-packing of every visible model was not viable. Instead: one new
`vulkan.qs` grant (`vkCmdPushConstants`) and new SPIR-V (`meshVert`,
`meshFrag`, `meshBlendFrag`, glslang + spirv-val clean). Each mesh uploads
ONCE as a non-indexed triangle list (32-byte vertex: pos, normal, uv); each
draw pushes 96 bytes (column-major MVP, linear tint, model-space light +
ambient). glib3d itself still adds no grant: the grant lives in
`vulkan.qs`; glib3d imports only the std `memcpy` every vulkan.qs uploader
uses (verified to work from inside a `.qs` bundle).

### 16.4 API added beyond the S9 listing

- `Renderer3D(Instance, Surface, width, height)` — S9 left the per-frame
  hooks TBD. The consumer creates the Instance + window Surface (per-OS, and
  bundles cannot hold `#on` regions); the renderer does the rest (GPU pick,
  device, FIFO swapchain, D32 depth buffer, pipelines). Frame:
  `beginFrame(clearColor)` → `drawEntity` / `drawModel` / `drawMesh` /
  `Entity3D.draw(camera)` → `drawOverlay` / `drawOverlayText` →
  `endFrame()`. Also `prepare(model)`, `prepareMesh`, `addFont(FontAtlas)`,
  `requestScreenshot` / `screenshotState` / `screenshotPng` (S16.7),
  `setLight(x, y, z, ambient)`, `resize`, `valid/error/width/height/gpuName/
  presented/drawCount/triangleCount`, `waitIdle`, `destroy`.
- Translucency: a tint alpha < 255 queues the draw; queued draws render
  back-to-front at `endFrame` (depth test on, write off).
- 2D overlay stage: glib3d composites vulkan.qs colour / atlas-text vertex
  staging the consumer built (HUD, crosshair) with depth off. It does no 2D
  layout or font work itself (S1 stays true).
- Lighting (S14.3 "v2"): meshes carry normals (OBJ `vn` → smooth; shapes and
  normal-less meshes → flat per face, the faceted look S9 asks for), and the
  shader does a soft two-tone cel step. `Entity3D.setLit(false)` / ambient 1
  draws unlit.
- `Texture3D` + `loadTexture3D(path)`: PNG decoded once per path and shared
  (six poses of one character = one decode, one GPU image).
- `Model3D`: `problem()`, `triangleCount()`, `setMesh(Mesh3D)`, `texture()`,
  `setTint(r, g, b, a)`; `modelFromMesh(mesh)` wraps a shape as a model.
- `Mesh3D`: `setNormals`, `hasNormals`, `bounds`, `problem`, `triangleCount`,
  `packVertices` (the GPU stream).
- `Entity3D`: `setPitch/setRoll/pitch/roll`, `setScale/scale`,
  `setVisible/visible`, `setTint/tint`, `setLit/lit`, `move`, `forward`,
  `position`, `modelMatrix`.
- `Camera3D`: `effectiveMode`, `target`, `setClipPlanes`, `setEyeHeight`,
  `setPivotHeight`, `setFollowDistance/followDistance`, `eyeAndDirection`.
  THIRD_PERSON orbits on the camera's own yaw/pitch (set it to the target's
  yaw for a locked chase cam); x/y/z report the resolved eye.
- `Matrix4`: `at`, `set`, `copyTo`, `copyFrom`, `transformDirection`,
  `inverseRotateUnit`, `packColumnMajor`. `Vector3`: `distanceTo`, `copyTo`.
- `color3D(r, g, b, a)` packs the rgba int every tint parameter takes.

### 16.5 Verification record

- `examples/glib3d_test` (headless, compiled `--os WINDOWS`): **94/94** —
  trig/sqrt/atan2 goldens, vector + matrix ops, perspective (near → 0, far →
  1, +y → Vulkan top), lookAt, all 16 shapes incl. per-triangle outward
  winding (decoded from the packed GPU stream) and invalid/clamp paths, OBJ
  load of the 26,642-triangle demo heroine (58 ms) and its 2048² PNG (~0.9 s),
  texture sharing by path, all five camera modes, renderer degrade paths
  (no surface / null instance → invalid, idempotent destroy).
- `../anime3d --sim`: **55/55** (gameplay on top of glib3d + glib).
- GPU path (2026-10-22, AMD Radeon RX 9060 XT, AMD proprietary driver):
  `anime3d --hidden` creates the window but never shows or activates it, so
  the real Win32 surface, swapchain, depth buffer, pipelines and present run
  with nothing on screen. With `VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation`:
  1500- and 2000-frame bot runs and the 8-scene `--showcase` report **zero
  validation messages** after one fix (the render-finished semaphore is now
  one per swapchain image -- VUID-vkQueueSubmit-pSignalSemaphores-00067).
  Frames were read back with `requestScreenshot` and inspected: textured
  cel-shaded characters, correct depth, translucent shadows/ring/slash arc,
  HUD overlay, all five camera modes. 144 fps with vsync at 1280x720.
- One unexplained segfault in ~15 windowed runs (immediately after a
  rebuild, never reproduced in the 12 runs after it) -- recorded, not
  explained.
- Not yet done: a visible, human-driven session (on this machine windows are
  only shown with the user's go-ahead), and `silveri` (S3): silveri 0.7.9
  cannot run any vulkan.qs consumer at all (whole-module native import), so
  glib3d inherits that limit.

### 16.6 More silverc 0.7.9 findings (all probed minimally)

- `arr[i].field = v` (a field write through an indexed expression) is
  silently DROPPED; `obj.field = v` and `local = arr[i]; local.field = v`
  work. This made overlay text pile up across frames until it was routed
  through a local.
- `fs.write(path, byte[])` is a silent no-op (vnl found the same);
  `fs.writeString` works. Screenshots therefore come back as bytes
  (`Renderer3D.screenshotPng()`) and the consumer writes them with its OS
  file API.
- A `byte[]` passed to a native call arrives as one 8-byte slot per element;
  pack eight bytes per `int` slot before handing binary data to `WriteFile`.
- `in` is not used as an identifier anywhere (membership operator keyword);
  `else if` works.

### 16.7 Screenshots

`Renderer3D.requestScreenshot()` captures the next presented frame: the
swapchain is created with TRANSFER_SRC when the surface offers it
(`vulkan.qs createSwapchainUsage`), the image is copied to a host buffer
after the pass (`recordImageCapture`, one more vulkan.qs grant:
`vkCmdCopyImageToBuffer`), and after the frame fence the BGRA/RGBA pixels
are swizzled and PNG-encoded (png.qs `pngEncode`). `screenshotState()` /
`screenshotPng()` hand the file bytes back.

### 16.8 Image quality (v2 renderer, 2026-10-22)

- 4x MSAA colour + depth (sample count from `bestColorSamples(4)`),
  resolved into the swapchain; screenshots read the resolved image.
- Textures: GPU-built mip chains (`vkCmdBlitImage`) sampled trilinear with
  8x anisotropy when the device grants `samplerAnisotropy`;
  `Texture3D.setRepeat(true)` tiles (floors, walls) instead of clamping.
- Lighting per pixel (`meshVert2` / `meshFrag2`): `SHADE_SMOOTH` (wrapped
  Lambert + hemisphere ambient, scenery), `SHADE_CEL` (soft two-tone step +
  rim light, anime characters, `Entity3D.setCelShading`), `SHADE_UNLIT`.
  Normals face the viewer, so double-sided cloth/hair lights from both
  sides. `setLight` may be called between draws (per-surface ambient).
- Ink outline: `Entity3D.setOutline(width, r, g, b)` / `drawMeshShaded`
  draws an inverted hull (vertices pushed out along the normal, FRONT
  culling -- `R3D_OUTLINE_CULL`, verified on hardware); cutout texels
  (alpha < 0.5) get no outline, so hair cards stay clean.
- Push block is 112 bytes for VERTEX|FRAGMENT: MVP, tint, model-space light
  + ambient, model-space eye + shading mode.

### 16.9 Compiled Silver never frees memory (finding, probed)

There is no garbage collector in compiled code (DOCS' collector is the
interpreter's): 200k iterations of `new int[128]` grew the process to
215 MB, 200k small objects to 41 MB, 200k string concatenations to 20 MB.
And a `byte[]` spends 8 bytes per element. Consequences in glib3d:

- **Per-frame paths allocate nothing.** Matrices are reused through
  `multiplyInto`, `perspectiveInto`, `Camera3D.viewInto/projectionInto`,
  `Entity3D.modelMatrixInto`, `transformPointInto`; rotations use global
  scratch; the renderer keeps one command buffer (the pool's
  RESET_COMMAND_BUFFER flag resets it on begin) and maps every
  `HostBuffer3D` once (vulkan.qs `map()`/`reqSize()` allocate small
  out-arrays per call). The demo (`../anime3d`) runs flat: 815.6 MB for
  25 s of play (it was growing ~2 MB/s).
- **Loading is packed.** OBJ files are read with png.qs `pngReadFilePacked`
  (C `fread` straight into an `int[]`, eight bytes per slot) and parsed
  from there; textures come from png.qs's packed decode path
  (`PngImage.packedRgba()` is the upload layout itself -- no conversion,
  no second copy). The anime3d peak went from 6.5 GB to 0.88 GB.
- **Decoded-texture cache.** Pure-Silver inflate of a 4096x4096 PNG takes
  ~2.5 s, so `Texture3D` caches the decoded pixels as
  `<png>.g3dcache` (32-byte header: magic, size, the PNG's length and a
  checksum of its first 64 + last 32 bytes, then the packed RGBA). A
  matching cache loads with one fread (20 ms for 4096x4096); a changed or
  missing PNG, a short file or a read-only folder falls back to decoding.
  anime3d: 10.9 s cold load -> 1.2 s warm.
- Also found while doing this: silverc accepts `this` inside a free
  function (it compiled and segfaulted at run time), and `ref` is a
  reserved word.

### 16.10 Camera3D orbit pitch limit

`setOrbitPitchLimit(maxUpDegrees)` (THIRD_PERSON): looking up past the
limit tilts the view while the camera POSITION stops rising/sinking, so a
third-person player can aim up without the orbit swinging under the
target. Default 89 (plain orbit). anime3d uses 0: the camera never drops
below the heroine's shoulder pivot.

## 17. Skeletal animation (v3, 2026-10-22)

Added for anime3d's animated characters; everything below is in the bundle
(`src/anim.sr` + additions to mesh / model / entity / renderer).

### 17.1 Data

- **Skinned OBJ.** A `vs j0 j1 j2 j3 w0 w1 w2 w3` line after a `v` gives that
  vertex four joint indices (0..255) and weights. Plain OBJ readers ignore
  the line. `Mesh3D.setSkin(int[] joints4, double[] weights4)`,
  `isSkinned()`, `vertexSlots()` (4 static, 7 skinned).
- **`.anim3d`** (text): `anim3d 1`, `joints N`, `joint k name` lines,
  `socket name joint m00..m23`, then per clip `clip name frames fps loop`
  followed by `frames` lines `f` + N x 12 floats. Each 12-float block is a
  row-major 3x4 SKIN matrix (bind inverse already folded in): skinning is
  palette[j] * v, and a socket's model-space pose is palette[joint] *
  socketMatrix. Looping clips repeat frame 0 at the end.

### 17.2 API

- `Animation3D(path)`: `valid()`, `problem()`, `jointCount()`,
  `clipCount()`, `clipIndex(name)` / `clipName(i)`, `clipLooping(i)`,
  `clipFrameCount(i)`, `socketIndex(name)`, `socketCount()`,
  `jointIndex(name)` / `jointName(i)`; public `socketJoints`.
  `clipDuration3D(animation, clip)` (free function: double).
- `Animator3D(animation)`: `play(clip, fadeSeconds)` (no-op if already
  current), `replay(clip, fadeSeconds)` (restart), `playName`, `setSpeed`
  (0 freezes), `seek`, `update(dt)`, `clip()`, `finished()` (non-looping
  clip at its end), `palette()` (jointCount x 12 doubles),
  `socketInto(socket, Matrix4)`, `jointPointInto`. Crossfades blend the old
  and new clip's matrices linearly with a smoothstep weight (fine for the
  0.05-0.25 s fades used; a long fade between very different poses would
  shrink limbs slightly). `animatorTime3D(a)`, `animatorProgress3D(a)`.
- `Entity3D.setAnimator(animator)` / `animator()`: a skinned model on an
  entity with an animator draws posed; the consumer calls `update(dt)`.
- `Renderer3D.drawSkinnedShaded(mesh, texture, transform, camera, tint,
  shading, outlineWidth, outlineColor, palette)`; `drawMeshShaded` on a
  skinned mesh draws its bind pose.

### 17.3 Renderer

Skinned meshes upload a 56-byte vertex (7 staging slots) and draw through
three extra pipelines (opaque, translucent, outline) whose layout adds set 1
= one UNIFORM_BUFFER_DYNAMIC binding (vulkan.qs `skin.sr`). Each skinned
draw converts its palette to floats into a mapped host-visible ring
(384 KB, 256-byte aligned slots, rewound at `beginFrame`; one frame in
flight makes reuse safe) and binds the single descriptor set at that slot's
dynamic offset: no per-frame descriptor writes and no allocation. The
outline hull is skinned too. Up to 256 joints per mesh. Translucent skinned
draws keep their bone offset through the sorted queue.

### 17.4 Verification

glib3d_test 121/121 (skinned OBJ parse + 7-slot packing, `.anim3d`
parsing, sampling, loop wrap, `finished`, crossfade continuity, sockets,
bad-input degrade). anime3d `--sim` 96/96 and a hidden showcase with the
Vulkan validation layer silent; memory flat over 2400 frames.

### 17.5 Finding

`from` is reserved as a LOCAL variable name in silverc 0.7.9 ("you forgot to
put a semicolon"), although it works as a parameter name.
