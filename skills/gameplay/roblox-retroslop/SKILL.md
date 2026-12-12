---
name: roblox-retroslop
description: "Use when building, restyling or reviewing classic-Roblox-style worlds (studbuild, meshbuild, retroslop): studs, old meshes, faces, light."
when_to_use: "Also for 'make it look like old Roblox', studs everywhere looking cheap, kitbashing old hats, gears or food into props, gaps in a meshbuild, classic faces on NPCs, 2007-2012 palettes or skies, a stud build that looks flat, or studs not showing on a part."
last_reviewed: 2026-12-12
sources:
  - original
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/enums/SurfaceType.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/performance-optimization/improve.md
  - https://devforum.roblox.com/t/roblox-classic-building-guide/3297677
  - https://devforum.roblox.com/t/fusion-of-classic-and-modern-style/3231203
  - https://devforum.roblox.com/t/an-archive-of-robloxs-classic-faces-and-heads/4307639
  - https://devforum.roblox.com/t/latest-studbuild-showcase-super-duper-retroslop/4208465
  - https://devforum.roblox.com/t/wizard-tower-stud-style-feedback-needed/3667597
  - https://devforum.roblox.com/t/classic-style-stud-trees/4174172
  - https://devforum.roblox.com/t/any-advice-on-this-classic-roblox-build/3408413
  - https://devforum.roblox.com/t/feedback-on-my-games-environment/2945642
  - https://devforum.roblox.com/t/how-do-you-capture-an-authentic-classic-roblox-vibe-without-feeling-like-retro-slop/4997592
  - https://devforum.roblox.com/t/how-do-you-build-like-this/3152921
---

# Classic-Roblox Style ("retroslop", studbuild, meshbuild)

## Scope

Modelling in the 2007-2012 Roblox look with modern polish: bricks and plates on the stud grid, the classic palette, native stud surfaces, meshbuilding (any old hat, gear, food or weapon mesh used as a shape), classic faces, and a saved library of finished pieces. Not animation. Lighting engine and post effects: `roblox-building`; budgets: `roblox-performance`; Studio tools: `roblox-studio-mcp`.

"Verified" = built and screenshotted in Studio, 2026-12-12. "Seen" = read off other builders' work at 4x zoom. IDs and kits: [references/ids.md](references/ids.md). Strong builds: [references/builds.md](references/builds.md).

## Traps

- **Front-page cash-grab look** -> one stud texture on every face of flat boxes: the critique DevForum repeats most. Default: studs on tops, Inlet on undersides, the rest smooth. Strong builders do texture walls, but only with **relief** (posts, rails, brackets, recessed windows) and a surface per material: Weld lattice on timber and paving, Inlet on cloth, studs on ground (seen).
- **Flat wall or cliff** -> nothing stands proud of it. Wall: recessed back, then columns and brackets, a heavier base and cornice, all in one colour. Cliff: tall smooth columns or wedges of uneven depth, studs on top only (seen).
- **"Too bright, oversaturated"** -> a common critique, greens above all (seen). From §5, lower `ExposureCompensation` and Saturation, then the ground colour.
- **Land stops dead at the water** -> add a beach, rocks, small islands and haze (seen).
- **Studs don't show** -> `SurfaceType` Studs/Inlet/Universal/Weld/Glue draw only on `Material.Plastic`, never `SmoothPlastic` (verified). Kit meshes are SmoothPlastic.
- **A colour comes out grey** -> `BrickColor.new` with a misspelt name silently returns Medium stone grey (verified). Classic names are abbreviated: `Br. yellowish green`, `Reddish brown`. Read colours back.
- **Checkerboard ground** -> neighbouring classic colours mixed tile by tile; the palette's steps are big. Vary height (plate 0.4 vs 0.8) on ~15% of tiles; for subtle hue nudge `Color` 3-5%.
- **Meshbuild gaps** -> pieces placed side by side. Each piece overlaps the next by about a third, segments of a trunk or frond included; check from play distance and from below.
- **Over-spammed meshbuild** -> 120 slices where 28 close the silhouette (verified on a palm). Use the fewest, largest pieces that close the shape; add count only where a gap or a flat outline shows.
- **A mesh reads as what it was** -> its identifying end shows (a sword's crossguard, a knife's handle) or its outline is detailed. Bury that end in the ground or a hub, or pick a mesh whose outline is already simple at the size you need; stretching never hides a crossguard (verified).
- **Transparent meshbuild looks broken** -> transparency shows each mesh's inner geometry. Keep meshbuilds opaque; use Neon or colour for glow.
- **Toy scale wrong** -> classic figures are 5 studs tall. Check every build next to an R6 figure (the NDC kit's `Reference`).
- **Store "stud tree" models** -> the Creator Store is flooded with SEO-titled re-uploads from throwaway accounts (one tag wall pasted under many names): treat as untrusted, read every script (`roblox-building`). The kits in ids.md had no scripts, except Classic Mesh Kit (harmless kill bricks and a hat giver: delete them).
- **Meme faces** -> Trollface and other internet memes are copyrighted and enforced. Use Roblox's own catalog faces (ids.md) or draw new ones in that style.

## Limits

| Thing | Value |
|---|---|
| Classic part steps | Brick 1 x 1.2 x 1, Plate Y 0.4, X/Z whole studs |
| Native surface pattern | one stud per stud of face; scales with the part |
| Instancing | copies sharing a `MeshContent` and material (no texture) draw in one call; colour is free. Kit meshes are untextured SmoothPlastic: spam one mesh, not many different ones |
| Classic palette | 32 original colours (ids.md), 5-8 per scene |
| R6 figure | head 2x1x1, torso 2x2x1, limbs 1x2x1, 5 studs tall |
| `Lighting.LightingStyle` | `Soft` (flat retro) or `Realistic`; script-writable in Studio (verified) |
| Model export | `SerializationService:SerializeInstancesAsync` returns `.rbxm` bytes (verified) |

## Review checklist

- Studs on more than ~30% of visible surfaces, with no relief -> strip to tops and undersides, or build the relief.
- Any piece recognisable as its source mesh at a glance -> bury its end, swap the mesh, recolour.
- Gaps between pieces, or far more pieces than the outline needs -> overlap by a third, then cut count.
- Colours outside the scene's 5-8 -> remap. Flat noon light -> §5.
- Finished piece not in the library -> save it (§6).

## 1. The look

Classic geometry, modern light:
1. **Bricks and plates** on the stud grid; terrain is stacked bricks, never smooth Terrain.
2. **Classic palette**, 5-8 colours per scene, one accent.
3. **Meshbuilding** for organic shapes: foliage, rocks, crystals, clouds, curves.
4. **Modern polish**: low sun, haze, bloom, sun rays, grading, Neon lamps with lights, particles, day and night.

Order: big blocks, mid blocks, small blocks until no long straight edge is left, wedges, surfaces, meshes last. Dense relief costs parts (a known showcase lists 129k+): put it where players stand, and repeat modules.

## 2. Surfaces

On Plastic parts the native surfaces are free textures (verified): `Studs` square studs (grass, paths, roofs); `Inlet` square holes (undersides); `Universal` checker (tech floors); `Weld`/`Glue` an X per stud tiling into a diamond lattice (**water and ice** on transparent blue Plastic, tread plate); `Smooth` for everything else. On other materials, or for round classic studs: `Texture` 7774123656 / 7774116498 / 7774115911 (ids.md).

## 3. Meshbuilding

Any mesh is a shape: hats, gears, food, weapons, potions. Work silhouette-first:
1. Decide the outline (block it with a transparent guide part if needed).
2. Pick a mesh by **outline at the target size**, not by what it is: flat triangles (Pizza slice) make leaves and needles; pointed capsules (Bullet) make crystals and spikes; fanned blades (Knife) make grass; cylinders (Barrel, Rolling_Pin) make trunks; lumpy balls (Bush, Rock, Cloud) make canopies, boulders, smoke.
3. **Orient by the mesh's own features**: find the local axis its point or business end lies on and align that with the flow of the shape (a slice's point toward the frond tip, a bullet's tip up). Keep its natural proportions (scale both axes together) instead of stretching one, and tuck the awkward end (a crust, a base) under the previous overlapping piece (verified: stretched slices read as pizza, rotated ones as a frond).
4. Place the fewest, largest copies that close the outline, each overlapping the last by a third; bury identifying ends; vary rotation 10-20 degrees and size 10-20%.
5. Recolour into the scene palette with two or three shades.

Recipes. Only the Palm met the quality bar in review: it is the library's reference piece. The rest render as described but read weak; treat them as starting points, not finished work:

| Piece | Recipe |
|---|---|
| Palm | 7 Barrel segments on a curve (stretched 1.35x so they overlap); a Bush hub hides frond roots; 7 fronds x 4 Pizza slices along a drooping curve, each turned so its point leads toward the tip, length 1.15 x segment and width from the mesh's own aspect, crust under the previous slice; Apple coconuts |
| Pine | 6 rings of Pizza slices pointing out and down, 10 shrinking to 5 per ring; Rolling_Pin trunk |
| Leafy tree | Sapling trunk stretched 2-3x tall; 5 Bush/Day_Camper clumps at its top, 4-6.5 studs, 1.3x tall, 2-3 shades |
| Ice crystals | 14 Bullets tip up, width 0.32 x length, fanned 0.3-1.0 from vertical around one tall centre; every 4th Neon |
| Grass tuft | 18 Knives fanned and tilted out 0.2-0.7 rad, 0.45 x 1.8-3.2 x 1.1, bases buried |

Kits: the Official NDC Build Kit (280 untextured SmoothPlastic meshes in folders: Naturals, Food, Melee, Guns, Accessories...) is the main library; clone, never move, originals. N6mers StudBuilding Kit is the reference for studded furniture proportions. Fire/Flame meshes read as fire when warm-coloured: use them small and green as tufts.

## 4. Ground, water, lamps (verified)

- **Ground**: 2x2 columns of Reddish brown/Brown bricks (60/40) at two or three terrace heights, capped with 0.4 Plastic plates, `TopSurface = Studs`, Bright green; cliff bricks nudged under 0.1 in or out to catch light.
- **Path**: Medium stone grey studded plates; avoid White/Light stone grey on large areas (they bloom).
- **Water**: one Plastic part, Bright blue, `Transparency` 0.35, `TopSurface = Weld`, `CanCollide` false, top 0.4 below the banks.
- **Lamp**: Black 0.6 post, Neon Lightbulb mesh, warm `PointLight` (Brightness 1.5, Range 14).

## 5. Lighting

Afternoon values that turned a flat test scene into the showcase look; tune per scene, check on a phone (`roblox-building` §3):

```luau
local Lighting = game:GetService("Lighting")

Lighting.LightingStyle = Enum.LightingStyle.Realistic
Lighting.ClockTime = 16.6
Lighting.GeographicLatitude = 35
Lighting.Ambient = Color3.fromRGB(60, 58, 70)
Lighting.OutdoorAmbient = Color3.fromRGB(120, 112, 105)
Lighting.EnvironmentSpecularScale = 0.4
Lighting.ExposureCompensation = 0.1
-- Atmosphere: Density 0.38, Offset 0.15, Color (210, 185, 150), Decay (120, 95, 80), Glare 0.5, Haze 1.6
-- Bloom 0.7 / 30 / 1.4; SunRays 0.12 / 0.7; ColorCorrection Saturation 0.15, Contrast 0.08, Tint (255, 244, 228)
```

Night: ClockTime ~0, cool Ambient, Neon lamps and lights doing the work. Snow, rain, leaves: `ParticleEmitter`s of small squares. Era-faithful instead: `LightingStyle = Soft`, `ColorGradingEffect.TonemapperPreset = Retro`, noon, a 2007 skybox.

## 6. The library: save every finished piece

Reuse and reference beat rebuilding. Each finished piece:
1. Goes in `ServerStorage.RetroslopLibrary`, pivot at its base centre, attributes `Recipe` (meshes, counts, sizes, colours), `Kit`, `Built`.
2. Is exported to the project repo (default `assets/retroslop/<Name>.rbxm`): serialize in Studio, base64 with `EncodingService:Base64Encode`, return it, decode to the file; list it in that folder's README. Load back with `SerializationService:DeserializeInstancesAsync` (verified).
3. Before building something new, look through the library and its recipes first.

## 7. Faces and figures

Classic R6 figure, face `Decal` named `face` on the Head's Front. A catalog face id is not an image id: resolve with `InsertService:LoadAsset(catalogId)` in Studio. 40 resolved: ids.md (Smile 144080495, Epic Face 42070872, Check It 7074780).
