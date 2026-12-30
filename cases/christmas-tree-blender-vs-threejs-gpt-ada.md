# Christmas Tree Growing Through a Living Room Floor

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/christmas-tree-blender-vs-threejs-gpt-ada

A Christmas tree breaks through the floorboards, ornaments fly in, and the lights come on, shown as a Blender render beside a three.js version.

| | |
|---|---|
| Model | [GPT-Ada](../README.md) |
| Category | [Animation & video](https://www.evalcases.com/categories/animation-music) |
| Tags | Blender, Three.js |
| Author | [@athensxbt](https://x.com/athensxbt) |
| Original post | 9.6k views · 63 likes · 13 reposts · 102 bookmarks · 10 replies (as of 2026-12-30) |

## Prompt

````text
BRIEF: cinematic three.js scene, one self-contained ES module (three r160)

SCENE "THE TREE" (14 s, vertical 720x1280, night, one continuous shot)
An empty old living room at night. Floorboards crack, a real Christmas tree grows out of the floor, ornaments fly in and hang themselves, then the lights come on. It must be spectacular AND believable: a real room, real needles, real glass, filmed on a cinema camera.

UNITS: metres. Below, x = right, h = up, d = depth away from the camera. Tree base at (0,0,0). Room 5.4 wide (x -2.7..2.7), back wall at d = 2.2, ceiling h = 3.5, camera side open.

ROOM: worn oak herringbone floor with satin varnish, dark green panelled wall, a tall window on the left of the back wall with blue moonlight and slow snow outside, frost in the corners, heavy linen curtains. Fireplace on the right with a carved wooden mantel, dying embers, two knitted stockings, brass candlesticks. A worn leather armchair edge at the far left, a folded wool blanket, a few books. Lived in, slightly uneven, nothing perfectly straight.

THE TREE (most of the effort)
- Nordmann fir, final height 2.75, widest radius 1.05 near the bottom, slightly irregular, real gaps. Tapered bark trunk, 9-11 whorls of 5-7 main branches, each with side twigs, each twig covered in individual flat needles (instanced, at least 250,000 needles in all, dark green top, paler underside, lighter fresh tips). Branches droop at the bottom, point up at the top. Never cones, never flat cards that read as cards, never a green blob.
- It grows, it does not scale up: trunk pushes up and thickens, whorls unfold from bottom to top like an opening umbrella with overshoot and spring, twigs extend, needles pop out along each twig from base to tip in a travelling wave. Shed needles and dust fall.

ORNAMENTS (about 90)
- Glass baubles in deep red, antique gold, bottle green, and clear glass; matte and mirror finishes; some with engraved snowflakes or stripes; brass caps with a wire hook. Plus 10 wooden stars, 8 small brass bells, 8 candy canes, 6 felt birds, one wide red velvet ribbon spiralling down the tree, one faceted gold star, 42 cm, for the top.
- Each has a fixed hanging point under an outer twig. No ornament intersects another or floats beside its twig.

LIGHTS: a garland cable spiralling 9 turns with 260 small warm white bulbs (2400 K), each a tiny glass bulb with a visible glow, plus 40 slightly bigger amber ones.

TIMELINE (t in seconds, both versions must match it exactly)
- 0.0-1.0 Quiet dark room, moonlight and embers only. At 0.5 the floorboards at the centre tremble, gold light leaks through the gaps between them.
- 1.0-1.6 Boards crack and lift outward in a star, splinters and dust jump, gold light shoots up in thin shafts. A green shoot punches through.
- 1.6-5.0 The tree grows to full height with force, fastest at 1.8-3.4. It reaches full height at 4.6 and settles with a small sway to 5.0. The boards settle around the trunk.
- 5.0-9.0 Ornaments stream in from both sides, some passing right next to the lens, and swirl round the tree in a fast double helix, reflecting the fire. One by one from bottom to top each peels off, flies a curved path and hooks on its twig with a small bounce and swing. The ribbon unrolls downward in a spiral at 6.8-8.2.
- 7.2-8.4 Camera is close: a red mirror bauble hooks on a twig 35 cm from the lens and swings, the whole room and tree reflected in it.
- 9.0-9.7 The gold star drops from above, spins, lands on top. Everything holds its breath: embers dim, the room goes almost black at 9.7.
- 9.8-11.2 The garland switches on: light races from the bottom up the spiral, bulb by bulb, faster and faster, and hits the star at 11.2. The star flares, a soft ring of gold dust rolls out through the room.
- 11.2-14.0 Full glory. Warm light on walls, floor and glass, every bauble full of tiny reflections, the fire roars back, wrapped presents lie under the tree (they pop in with a bounce at 11.3-11.9), gold dust hangs in the air, bulbs twinkle gently.

CAMERA (same numbers in both versions, smooth interpolation, no shake)
 t     position (x, h, d)      look at (x, h, d)    vertical fov
 0.0   ( 0.00, 0.55, -3.6)     (0.00, 0.25, 0)      40
 1.6   ( 0.10, 0.60, -3.3)     (0.00, 0.60, 0)      42
 4.6   ( 0.55, 1.10, -4.9)     (0.00, 1.45, 0)      44
 6.4   (-0.70, 1.30, -4.2)     (0.00, 1.45, 0)      42
 7.4   (-0.95, 1.25, -1.65)    (-0.55, 1.28, -0.75) 34
 8.3   (-0.80, 1.30, -1.70)    (-0.50, 1.32, -0.75) 34
 9.4   ( 0.00, 1.75, -4.4)     (0.00, 1.85, 0)      42
 11.2  ( 0.20, 1.35, -5.0)     (0.00, 1.50, 0)      42
 14.0  (-0.45, 1.25, -4.5)     (0.00, 1.45, 0)      41
The hero bauble hangs at (-0.55, 1.28, -0.75), radius 0.055. Whole tree with star fits the frame at 4.6, 9.4 and from 11.2 on.

LOOK: the most beautiful real-time Christmas scene ever made. Rich, luminous, magical, still physically believable. Use what real-time does best: thousands of glowing particles, light trails behind each ornament, volumetric light shafts, glints on glass, layered bloom. Highlights must keep colour, never a white blown-out blob. The tree must stay readable at every moment.

THE MODULE
- Rendered offline frame by frame in headless Chrome, up to 1.5 s per frame is fine, so quality beats speed. 1400-2400 lines, complete, no placeholders.
- three is Y up and the camera looks toward -Z: map (x, h, d) to (x, h, -d).
- API: export function buildScene(THREE, renderer) { return { root, camera, update }; }
  THREE is passed in, import nothing. root is a THREE. Group with everything including lights. camera is your PerspectiveCamera (aspect 720/1280) following the camera table. update(t) is a PURE function of t, any call order.
  Return also post(t) giving { bloom: [strength, radius, threshold], exposure, vignette, focus, aperture }. The host does bloom, depth of field, ACES tone mapping and sRGB output. Custom shaders output linear HDR and do not tone map.
- Room reflections: build a small procedural room environment with PMREMGenerator from the passed renderer for the glass. The hero bauble uses its own CubeCamera (512) updated only for t in 6.8-8.8; give update access to the scene by letting the host pass it once: buildScene(...).attach(scene).
- Needles: InstancedMesh with real thin needle geometry, growth done in the vertex shader from a per-instance birth time. MeshPhysicalMaterial for glass (clearcoat, envMap, no transmission property). At most 12 real lights, 2 with shadows (2048). Garland light on the room is faked well with those lights plus emissive.
- Deterministic: seeded PRNG only, never Math.random or Date. No external files. document.createElement('canvas') is allowed for textures.

WORK LIKE THIS: run it headless, look at frames at t = 0.8, 1.4, 2.6, 4.8, 6.0, 7.9, 9.5, 10.6 and 12.8, write down what looks fake or messy, fix, repeat at least three times. No shader errors, no NaN.

OUTPUT: exactly one ```js code block with the whole module and nothing else.
````

## Output

[![Christmas Tree Growing Through a Living Room Floor — watch on EvalCases](https://files.evalcases.com/cases/christmas-tree-blender-vs-threejs-gpt-ada/x-poster-4b1386eb6d54.jpg)](https://www.evalcases.com/cases/christmas-tree-blender-vs-threejs-gpt-ada)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/christmas-tree-blender-vs-threejs-gpt-ada)

**Note:** Via @athensxbt on X. Same GPT-Ada scene rendered in Blender on the left and three.js on the right.

---
[Original post](https://x.com/athensxbt/status/2136116082091987014) by @athensxbt · added to EvalCases on 2026-12-27 · [View on evalcases.com](https://www.evalcases.com/cases/christmas-tree-blender-vs-threejs-gpt-ada)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-ada-cases/issues/new)._
