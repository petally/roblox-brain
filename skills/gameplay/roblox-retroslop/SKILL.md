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

Modelling in the 2007-2012 Roblox look: bricks and plates, the classic palette, native stud surfaces, and meshbuilding (any old hat, gear, food or weapon mesh used as a shape). Lighting engine and post effects: `roblox-building`; budgets: `roblox-performance`; Studio tools: `roblox-studio-mcp`.

This file is engine facts and a method, with no per-prop recipes on purpose: your own eye on the real meshes beats a recipe. "Verified" = checked in Studio, 2026-12-12. "Bake-off" = a tree, a bench, a streetlight and a stop sign, each built three ways and judged blind by the owner: small evidence, so treat it as a lean. Everything unmarked is judgement: break it when the build looks better for it.

## Traps

- **Studs don't show** -> `SurfaceType` Studs/Inlet/Universal/Weld/Glue draw only on `Material.Plastic`, never `SmoothPlastic` (verified). Kit meshes are SmoothPlastic.
- **Studs where you didn't want them** -> `Instance.new("Part")` starts with Studs on top and Inlet below, so a cylinder pole gets a studded stripe. Set both to Smooth, then stud only what should have them (verified).
- **Half studs at an edge** -> a studded face not sized in whole studs cuts studs off along its sides: reads as careless at once (owner's note, 2026-12-14). Size studded faces in whole studs; never rescale a stud texture (`StudsPerTile`, a mesh's texture) to fit. A piece standing on or sunk into a studded face off its grid cuts studs the same way. Fix the part, or take the studs off that face. Check a close-up capture.
- **Colour comes out grey** -> `BrickColor.new` with a misspelt name silently returns Medium stone grey (verified). Classic names are abbreviated: `Br. yellowish green`.
- **Cash-grab look** -> one stud texture on every face of flat boxes: the critique DevForum repeats most. Studs on tops, Inlet on undersides, the rest mostly smooth.
- **Too bright or oversaturated** -> greens above all; White and Light stone grey bloom on large areas. Lower the colour before touching the lighting.
- **A mesh reads as what it was** -> its identifying end shows (a crossguard, a handle, a crust). Bury it or swap the mesh; stretching doesn't hide it (verified).
- **Gaps** -> pieces placed side by side. Overlap them, and check from below.
- **Transparent meshbuild looks broken** -> inner geometry shows. Keep it opaque; use Neon or colour for glow.
- **First capture misses meshes or SurfaceGui text** -> still loading: wait a few seconds and capture again, closer, before "fixing" anything (seen).
- **Wrong scale** -> classic figures are 5 studs tall: keep one in frame.
- **Store "stud tree" models** -> mostly re-uploads from throwaway accounts: untrusted, read every script (`roblox-building`).
- **Meme faces** -> Trollface and the like are copyrighted and enforced. Use Roblox's catalog faces.

## Limits

| Thing | Value |
|---|---|
| Classic part steps | Brick 1 x 1.2 x 1, Plate Y 0.4, X/Z whole studs |
| Native surface pattern | one stud per stud of face; scales with the part |
| `Weld`/`Glue` surface | Weld: one diagonal groove per stud, so its X is 2x2 studs: a whole-stud face cuts no groove, but an odd side ends in half an X (verified); prefer whole tiles, so even sides (owner's note, 2026-12-14); tiles into a lattice: reads as water or ice on transparent blue Plastic |
| Draw calls | copies sharing a `MeshContent` and material (no texture) batch; colour is free. Repeating one mesh is cheaper than mixing many |
| R6 figure | head 2x1x1, torso 2x2x1, limbs 1x2x1 |
| Faces | a catalog face id is not an image id: resolve with `InsertService:LoadAsset` |
| `Lighting.LightingStyle` | `Soft` (flat retro) or `Realistic`; script-writable in Studio (verified). Era-faithful grading: `ColorGradingEffect.TonemapperPreset = Retro` |

Scenes: a small shared palette with one accent, terrain from stacked bricks, low sun and some haze. Don't change a project's lighting to flatter one prop.

## 1. Method, for any prop

1. **Look before choosing.** Clone 10-20 candidate meshes into a row beside an R6 figure, capture once, choose by eye. Names and sizes don't show what a mesh looks like. (Bake-off: the best tree started this way; the worst went straight to a mesh named in a recipe.)
2. **Prefer a mesh that already carries the detail.** If the kit has one that reads as the thing or its texture (leaves, bark, rock), use it big. Abstract kitbashing is for shapes the kit doesn't have.
3. **Match the character.** Curved, soft meshes for living and round things; flat, hard ones for built and sharp things. Built things are mostly plain Parts, with a mesh only where a curve or taper needs one (bake-off: the best bench and stop sign used none, the best streetlight 4 in 10 pieces). Flat slices fanned into a round crown read as sharp, blocky and childish (bake-off).
4. **Silhouette first, few large pieces.** Get the outline right at play distance, with clear big masses. Fill gaps with one larger, darker piece behind, not with more small ones. A piece that doesn't change the outline or the read from play distance goes. (Bake-off: 8 pieces beat 16 and 38; the 16 looked good but over-detailed for a prop.)
5. **Separate masses by shade,** not by more geometry: a lighter top over a darker underside is often enough.
6. **Adjust in place,** one thing at a time, and look again from play distance, up close, behind and below. Judge detail zoomed in about 4x on a capture (the owner's practice): a play-distance frame hides gaps, misaligned pieces and flat spots that the zoom shows. Stop when it reads.

A showcase asks for more detail than a game prop; build simple unless told otherwise.

## 2. Meshes and IDs

Main library: the Official NDC Build Kit, asset 11886415505 (280 untextured SmoothPlastic meshes, no scripts, verified). Clone, never move, the originals.

Open [references/ids.md](references/ids.md) only to look up an ID: faces, stud textures, skies, other kits, the 32 classic colours. [references/builds.md](references/builds.md) collects builders and showcases for when the user wants references; it isn't needed to build.

## 3. Save finished pieces

Look in the project's library first (default `ServerStorage.RetroslopLibrary` and `assets/retroslop/`) and reuse a piece that fits. Its recipes record how one piece was made; they aren't templates for the next.

- Pivot at the base centre; attributes `Recipe`, `Kit`, `Built`.
- Cheapest record: a short Luau build script with each mesh id, size, CFrame and colour. It rebuilds without the kit (verified):

```luau
local part = AssetService:CreateMeshPartAsync(Content.fromUri("rbxassetid://" .. meshId))
```

- An `.rbxm` through MCP (`SerializationService:SerializeInstancesAsync`, then `EncodingService:Base64Encode`) sends the whole file through the conversation: about 30 KB for 8 meshes. Do it only if a file is needed, or have the user save it from the Explorer.
