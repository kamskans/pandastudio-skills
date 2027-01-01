# Blender scenes: photoreal 3D you write in Python (PandaStudio 2.1.112+)

`motion.blender-stills` and `motion.render-blender` run a Python script you
write in Blender (Cycles) and bring back pictures or a video. Use them when
the picture must look **real and be modelled**: a temple, a ship, a machine, a
product on a table, a landscape, a cutaway of how something works.

Which 3D engine:

- **Blender**: real materials, carved detail, glass and metal, thousands of
  pieces, your own shapes. Always rendered; nothing is live in the editor.
- **`motion.render-scene`** ([scene3d.md](scene3d.md)): clay and toon worlds,
  the user's app screens with a cursor, phones and laptops, launch films. Live
  on the timeline before any render, and quicker to make. When either would
  do, use this one.

## The loop

1. `motion.blender-setup`: is Blender on this computer (`installed`), is
   Runpod set up (`runpod`). Without either, ask the user which they want:
   PandaStudio installs Blender (free, about 360 MB: `action: "install"`), or
   they add a Runpod key in Settings → Connectors. Never install unasked.
2. Collect 2 or 3 facts about the real thing first: proportions, materials,
   what makes it recognisable. For a real building or machine, look at
   photos of it (reference only) and count storeys, columns, windows.
3. Write the script and run `motion.blender-stills { script, duration, times }`.
   Look at `sheetPath`. Judge it as a photo: is it recognisable, is it lit, is
   anything cropped, floating, or plain where the real thing has detail?
   Fix and repeat; expect 3 to 6 rounds. A round takes seconds to a minute.
4. Render: `motion.render-blender { scenePath }`. Over 2 minutes on this
   computer it answers with the minutes and needs the user's yes
   (`confirm: true`): the graphics card is busy all that time and the
   computer feels slow. **Offer Runpod for anything over a few minutes.**
5. Place it: `project.add-motion-graphic { fromJob: jobId, durationMs }`, or
   `project.add-clip` when it is a scene of the film itself.
6. Changes: the same call with `scenePath` and only what changes (a new
   `script`, `samples`, `duration`). The script is saved beside it as `.py`.

## On the user's Runpod account

- `motion.render-blender { scenePath, farm: { gpus: 2 } }` rents nothing. It
  returns `quote`: the GPU, `range.minutes`, `range.cost` and `maxCost`. Tell
  the user the range, and that the render stops by itself at `maxCost`. With
  their yes: the same call with `farm: { gpus: 2, gpu: quote.gpuId, cloud:
  quote.cloud, maxPricePerHour: quote.pricePerHour, maxCost: quote.maxCost,
  confirm: true }`. The machines are always deleted afterwards; the job
  result says what it cost.
- No Blender on this computer: the test pictures run there too
  (`motion.blender-stills { ..., farm: {} }`, a few cents each round, quote
  first). Installing Blender makes the rounds free and faster.
- The scene and its assets are sent to the user's own rented machine.

## What the script gets

The scene starts empty. Units are metres, Z is up. No imports needed for:

| Helper | What it does |
|---|---|
| `t(seconds)` | seconds → frame number |
| `animate(thing, "location", [(0, a), (2.5, b)], ease="BEZIER")` | keyframes by seconds; ease `LINEAR`, `SINE`, `CUBIC`, `BACK`, `BOUNCE`, `CONSTANT`... Works on objects, `cam.data` (`"lens"`), lights (`"energy"`), any property |
| `look_at(cam_or_light, point_or_object)` | turn it to face something, once |
| `material(name, color, roughness, metallic, emission, strength, **inputs)` | a Principled material; other inputs with underscores: `transmission_weight=1, ior=1.45, coat_weight=1, subsurface_weight=0.2` |
| `load_model(name)`, `load_image(name)`, `load_font(name)` | files from `assets`, by file name. `load_model` returns the new objects (.glb, .gltf, .fbx, .obj, .stl, .ply, .usd, .svg, .blend); `load_image(name, colour=False)` for normal and roughness maps; an `.hdr` or `.exr` loads with `load_image` too |
| `set_text(obj, "words")` | the words of a text object |
| `FPS FRAMES DURATION WIDTH HEIGHT TRANSPARENT`, `Vector Euler Matrix` | constants and types |

Rules (a refused script names every line at once):

- Imports: `bpy`, `bmesh`, `mathutils`, `math`, `random`, `colorsys`,
  `itertools`, `collections`. No files, no network, no `numpy`.
- Not available: `open`, `getattr` / `setattr`, `bpy.app`, `bpy.utils`,
  `bpy.ops.wm`, `.preferences`, `.filepath`, names starting with `_`. Write
  `bpy.` in full (no `ops = bpy.ops`).
- The app sets the engine (Cycles), size, samples, denoising, motion blur and
  output. The script sets the camera (`S.camera = cam`), lights, world, and
  if wanted `S.view_settings.exposure`.
- `random` is seeded: every frame builds the same scene.
- Animation is keyframes, modifiers, constraints and physics that Blender
  evaluates by frame. Several GPUs each render their own part, so anything
  simulated must be the same from any starting frame: prefer keyframes.

## What makes it look real

- **Light first.** One key light, one cooler rim from behind, a dim fill. Big
  soft lights (`size` 1 to 3) for products, small hard ones for sun and lamps.
  For carving and texture, put the light close to the wall so it *grazes* it:
  light from the camera flattens everything.
- **No perfect edges.** Bevel every hard edge (a `BEVEL` modifier, 1 to 3 % of
  the size). It is the single biggest step from "3D" to "photo".
- **No flat colour.** Noise into Base Color, Roughness and Bump, two scales
  (big stains, fine grain). Colours darker than you think: stone 0.2 to 0.45,
  nothing above 0.85.
- **Detail where the eye lands**, by repetition: build a part once and place
  its mesh hundreds of times (`bpy.data.objects.new(name, mesh)`). Linked
  meshes cost almost no memory; 5,000 `bpy.ops` calls take minutes.
- **Scale cues**: a person, a door, a lamp, a bird. A temple without one looks
  like a model on a table.
- **A real camera**: 24 to 35 mm for places, 50 to 100 mm for products; eye
  height 1.6 m for a visitor's view; depth of field only close up. Move
  slowly, on one path, ease in and out.
- **Air**: a dim blue world, a sky texture at a low sun, or a very thin volume
  give depth to anything big.
- Glass and metal need something bright to reflect: lights just out of frame.

## Time and cost

- A 1080p frame takes about 3 to 10 s on a recent Mac and 1 to 4 s on a rented
  RTX 4090 at 96 samples. 10 s of video at 30 fps is 300 frames.
- `estimate` in the stills result says it for this scene. To make it cheaper:
  `samples: 64`, `frameRate: 24`, fewer glass layers, no volume.
- Lay a `transparent: true` render over footage or a cheap background instead
  of rendering the whole world. Without a ground plane the object floats
  cleanly; `obj.is_shadow_catcher = True` on a plane keeps only its shadow.

## Common mistakes

- *Almost black*: the lights are inside or behind something, or `energy` is too
  low. Area and point lights are in watts: 100 to 500 for a table, 1,000 and up
  for a building. A `SUN` is 1 to 5.
- *Camera sees nothing*: it looks along its own -Z. Use `look_at`, or a
  `TRACK_TO` constraint for a moving camera.
- *Keyframes on a camera that also has `look_at`*: `look_at` turns it once; for
  a moving camera use the `TRACK_TO` constraint on an empty.
- *Operators work on the active object*: take `obj = bpy.context.object` right
  after creating it.
- *Smooth things look faceted*: `use_smooth` on the polygons, or
  `bpy.ops.object.shade_smooth()`.

## Example: a product shot (glass, metal, label)

`duration: 6`. A lathe makes bottles, columns, wheels and lamps from an outline.

```python
import bpy, math

S = bpy.context.scene

# World: a soft dark studio, so metal has something to reflect.
world = bpy.data.worlds.new("studio")
S.world = world
world.use_nodes = True
world.node_tree.nodes["Background"].inputs["Color"].default_value = (0.012, 0.014, 0.02, 1)

glass = material("amber glass", (0.62, 0.20, 0.03), roughness=0.04, transmission_weight=1.0, ior=1.47)
black = material("cap", (0.015, 0.015, 0.017), roughness=0.32, coat_weight=0.6)
gold = material("gold", (0.95, 0.66, 0.28), roughness=0.18, metallic=1.0)
paper = material("label", (0.86, 0.82, 0.74), roughness=0.75)
floor = material("floor", (0.07, 0.06, 0.058), roughness=0.3)


def lathe(name, profile, mat, steps=128):
    """A turned shape from (radius, height) points: bottles, columns, wheels, lamps."""
    verts, faces = [], []
    for i in range(steps):
        a = i / steps * math.tau
        verts += [(r * math.cos(a), r * math.sin(a), z) for r, z in profile]
    n = len(profile)
    for i in range(steps):
        j = (i + 1) % steps
        faces += [(i * n + k, j * n + k, j * n + k + 1, i * n + k + 1) for k in range(n - 1)]
    mesh = bpy.data.meshes.new(name)
    mesh.from_pydata(verts, [], faces)
    mesh.materials.append(mat)
    obj = bpy.data.objects.new(name, mesh)
    S.collection.objects.link(obj)
    for p in mesh.polygons:
        p.use_smooth = True
    bevel = obj.modifiers.new("bevel", "BEVEL")
    bevel.width, bevel.segments, bevel.limit_method = 0.012, 3, "ANGLE"
    return obj


bottle = lathe("bottle", [(0, 0), (0.5, 0), (0.5, 1.12), (0.485, 1.2), (0.44, 1.28), (0.36, 1.35),
                          (0.27, 1.4), (0.215, 1.44), (0.2, 1.5), (0.2, 1.6),
                          (0.16, 1.6), (0.16, 1.46), (0.24, 1.36), (0.4, 1.25), (0.45, 1.12), (0.45, 0.06), (0, 0.06)], glass)
label = lathe("label", [(0.503, 0.3), (0.503, 0.9)], paper)
ring = lathe("ring", [(0.205, 1.5), (0.235, 1.5), (0.235, 1.56), (0.205, 1.56)], gold)
cap = lathe("cap", [(0, 1.56), (0.23, 1.56), (0.23, 1.98), (0, 1.98)], black)

bpy.ops.object.text_add(location=(0, -0.52, 0.62), rotation=(math.pi / 2, 0, 0))
name = bpy.context.object
set_text(name, "SOLA")
name.data.align_x, name.data.align_y = "CENTER", "CENTER"
name.data.size, name.data.extrude = 0.2, 0.004
name.data.materials.append(gold)

# A sweep: the floor curves up into the wall, so there is no horizon line.
curve = [(-14, 0), (4, 0)] + [(4 + 4 * math.sin(a), 4 - 4 * math.cos(a)) for a in (0.2, 0.5, 0.8, 1.1, 1.4, 1.57)] + [(8, 20)]
sweep = bpy.data.meshes.new("sweep")
sweep.from_pydata([(x, y, z) for y, z in curve for x in (-25, 25)], [],
                  [(2 * i, 2 * i + 1, 2 * i + 3, 2 * i + 2) for i in range(len(curve) - 1)])
sweep.materials.append(floor)
for p in sweep.polygons:
    p.use_smooth = True
S.collection.objects.link(bpy.data.objects.new("sweep", sweep))


def softbox(location, target, energy, size, color=(1, 1, 1)):
    bpy.ops.object.light_add(type="AREA", location=location)
    lamp = bpy.context.object
    lamp.data.energy, lamp.data.size, lamp.data.color = energy, size, color
    look_at(lamp, target)
    return lamp


softbox((-2.6, -1.6, 2.6), (0, 0, 1), 160, 1.6, (1, 0.92, 0.82))   # key
softbox((2.4, 1.8, 1.8), (0, 0, 1), 260, 1.2, (0.62, 0.76, 1))     # rim, cool
softbox((-0.4, 3.2, 1.9), (0, 0, 0.8), 45, 1.6, (1, 0.62, 0.35))   # a glow through the glass

bpy.ops.object.empty_add(location=(0, 0, 0.98))
aim = bpy.context.object
bpy.ops.object.camera_add(location=(2.2, -7.4, 2.1))
cam = bpy.context.object
S.camera = cam
cam.data.lens = 70
cam.data.dof.use_dof = True
cam.data.dof.focus_object = aim
cam.data.dof.aperture_fstop = 2.0
follow = cam.constraints.new("TRACK_TO")
follow.target, follow.track_axis, follow.up_axis = aim, "TRACK_NEGATIVE_Z", "UP_Y"
animate(cam, "location", [(0, (2.2, -7.4, 2.1)), (DURATION, (-0.9, -7.2, 1.3))], ease="SINE")
```

## Example: architecture (a carved stone tower at dusk)

`duration: 6`. Parts are made once and placed about 1,000 times; lamps on the
ledges graze the stone.

```python
import bpy, math

S = bpy.context.scene

world = bpy.data.worlds.new("dusk")
S.world = world
world.use_nodes = True
nodes, links = world.node_tree.nodes, world.node_tree.links
sky = nodes.new("ShaderNodeTexSky")
sky.sun_elevation = math.radians(2.5)
sky.sun_rotation = math.radians(250)
sky.sun_disc = False
links.new(sky.outputs[0], nodes["Background"].inputs["Color"])
nodes["Background"].inputs["Strength"].default_value = 0.035


def stone(name, color, scale):
    """Granite: patches of colour, dirt in the hollows, a rough surface."""
    m = material(name, color, roughness=0.88)
    n, l = m.node_tree.nodes, m.node_tree.links
    b = n["Principled BSDF"]
    where = n.new("ShaderNodeTexCoord")
    noise = n.new("ShaderNodeTexNoise")
    noise.inputs["Scale"].default_value, noise.inputs["Detail"].default_value = scale, 12
    l.new(where.outputs["Object"], noise.inputs["Vector"])
    ramp = n.new("ShaderNodeValToRGB")
    ramp.color_ramp.elements[0].color = (*[c * 0.45 for c in color], 1)
    ramp.color_ramp.elements[1].color = (*[min(1, c * 1.35) for c in color], 1)
    ramp.color_ramp.elements[0].position, ramp.color_ramp.elements[1].position = 0.35, 0.68
    l.new(noise.outputs[0], ramp.inputs[0])
    l.new(ramp.outputs[0], b.inputs["Base Color"])
    bump = n.new("ShaderNodeBump")
    bump.inputs["Strength"].default_value, bump.inputs["Distance"].default_value = 0.6, 0.05
    l.new(noise.outputs[0], bump.inputs["Height"])
    l.new(bump.outputs[0], b.inputs["Normal"])
    return m


granite = stone("granite", (0.42, 0.31, 0.21), 3.0)
ground = stone("ground", (0.24, 0.17, 0.11), 1.2)
flame = material("flame", (1, 0.5, 0.15), emission=(1, 0.42, 0.1), strength=40)

# One mesh per part, placed many times: thousands of pieces stay cheap.
library = {}


def piece(kind, size, at, turn=0.0):
    key = (kind, tuple(round(v, 2) for v in size))
    if key not in library:
        if kind == "box":
            bpy.ops.mesh.primitive_cube_add(size=1)
        elif kind == "post":
            bpy.ops.mesh.primitive_cylinder_add(radius=0.5, depth=1, vertices=12)
        else:
            bpy.ops.mesh.primitive_uv_sphere_add(radius=0.5, segments=16, ring_count=8)
        first = bpy.context.object
        first.scale = size
        bpy.ops.object.transform_apply(location=False, rotation=False, scale=True)
        if kind == "box":
            bevel = first.modifiers.new("bevel", "BEVEL")
            bevel.width, bevel.segments = min(size) * 0.08, 2
            bpy.ops.object.modifier_apply(modifier="bevel")
        first.data.materials.append(granite)
        library[key] = first.data
        bpy.data.objects.remove(first)
    obj = bpy.data.objects.new(kind, library[key])
    obj.location, obj.rotation_euler.z = at, turn
    S.collection.objects.link(obj)
    return obj


# The tower: storeys that shrink as they rise, each a ledge, posts and small shrines.
z = 0.0
for storey in range(11):
    w = 9.0 * (1 - storey / 13.5)
    h = 1.35 * (1 - storey / 26)
    piece("box", (w, w, h), (0, 0, z + h / 2))
    piece("box", (w + 0.5, w + 0.5, 0.16), (0, 0, z + h))
    piece("box", (w + 0.3, w + 0.3, 0.1), (0, 0, z + h - 0.2))
    count = max(3, int(w / 0.95))
    for side in range(4):
        turn = side * math.pi / 2
        for i in range(count + 1):
            along = -w / 2 + i * w / count
            out = w / 2 + 0.08
            x, y = along * math.cos(turn) + out * math.sin(turn), along * math.sin(turn) - out * math.cos(turn)
            piece("post", (0.16, 0.16, h * 0.82), (x, y, z + h * 0.42))
            if i < count:
                mid = along + w / count / 2
                x, y = mid * math.cos(turn) + out * math.sin(turn), mid * math.sin(turn) - out * math.cos(turn)
                piece("box", (0.42, 0.2, h * 0.56), (x, y, z + h * 0.3), turn)
                piece("ball", (0.44, 0.24, 0.32), (x, y, z + h * 0.62), turn)
                piece("ball", (0.2, 0.2, 0.34), (x, y, z + h + 0.22), turn)
    z += h + 0.06
piece("ball", (4.0, 4.0, 2.6), (0, 0, z + 0.7))
piece("ball", (0.8, 0.8, 1.3), (0, 0, z + 2.3))

bpy.ops.mesh.primitive_plane_add(size=300)
bpy.context.object.data.materials.append(ground)

# Lamps at the foot, close to the wall: grazing light is what shows carving.
for side in range(4):
    for i in (-1, 0, 1):
        turn = side * math.pi / 2
        x, y = i * 3.2 * math.cos(turn) + 6.2 * math.sin(turn), i * 3.2 * math.sin(turn) - 6.2 * math.cos(turn)
        bpy.ops.object.light_add(type="POINT", location=(x, y, 0.5))
        lamp = bpy.context.object
        lamp.data.energy, lamp.data.color, lamp.data.shadow_soft_size = 420, (1, 0.55, 0.22), 0.12
        bpy.ops.mesh.primitive_uv_sphere_add(radius=0.07, location=(x, y, 0.5))
        bpy.context.object.data.materials.append(flame)

# Small lamps on every second ledge carry the light up the tower.
for storey in range(1, 11, 2):
    w = 9.0 * (1 - storey / 13.5)
    ledge = sum(1.35 * (1 - s / 26) + 0.06 for s in range(storey))
    for side in range(4):
        turn = side * math.pi / 2
        bpy.ops.object.light_add(type="POINT", location=((w / 2 + 0.75) * math.sin(turn), -(w / 2 + 0.75) * math.cos(turn), ledge + 0.25))
        lamp = bpy.context.object
        lamp.data.energy, lamp.data.color, lamp.data.shadow_soft_size = 28 * w, (1, 0.55, 0.22), 0.08

bpy.ops.object.empty_add(location=(0, 0, 6))
aim = bpy.context.object
bpy.ops.object.camera_add(location=(15, -23, 1.7))
cam = bpy.context.object
S.camera = cam
cam.data.lens = 30
follow = cam.constraints.new("TRACK_TO")
follow.target, follow.track_axis, follow.up_axis = aim, "TRACK_NEGATIVE_Z", "UP_Y"
animate(cam, "location", [(0, (15, -23, 1.7)), (DURATION, (9, -20, 2.4))], ease="LINEAR")
animate(aim, "location", [(0, (0, 0, 6.5)), (DURATION, (0, 0, 7.4))], ease="LINEAR")
```
