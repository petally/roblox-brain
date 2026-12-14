# IDs: faces, skies, surfaces, textures, kits

Checked in Studio on 2026-12-12 unless marked. Use `rbxassetid://<image id>`.

## Classic faces

Catalog id → image id, resolved with `InsertService:LoadAsset(catalogId)` in Edit (the Decal
named `face` inside carries the image). Put the image on a `Decal` named `face` on the Head's
Front face. Roblox's own catalog faces: safe to use. Don't use internet meme images (Trollface and
the like are copyrighted and enforced); draw meme-flavoured faces in this style instead.

| Face | Catalog | Image |
|---|---|---|
| Smile (default) | 144075659 | 144080495 |
| Epic Face | 42070576 | 42070872 |
| Check It | 7074786 | 7074780 |
| Man Face | 86487700 | 83017053 |
| Woman Face | 86487766 | 83022608 |
| Chill | 7074764 | 7074749 |
| Silly Fun | 7699174 | 7699086 |
| Know-It-All Grin | 26424808 | 26424652 |
| Err... | 20418658 | 20418518 |
| Joyful Smile | 209995366 | 209713384 |
| Winning Smile | 880469676 | 1315936169 |
| The Winning Smile | 616380929 | 616395480 |
| Freckles | 12145366 | 12145059 |
| Good Intentioned | 7317793 | 7317606 |
| Super Super Happy Face | 494291269 | 494290547 |
| Stitchface | 8329679 | 8329438 |
| Skeptic | 31117267 | 31117192 |
| Shiny Teeth | 20722130 | 20722053 |
| Laughing Fun | 226217449 | 226216895 |
| Drooling Noob | 24067718 | 24067663 |
| Prankster | 20052135 | 20052028 |
| Mischievous | 9250654 | 9250081 |
| Angelic | 45084008 | 45083898 |
| Smug | 406001308 | 405706038 |
| Daring | 8329690 | 8329410 |
| Scarecrow | 26260927 | 26260786 |
| Sad | 7699177 | 7699115 |
| Uh Oh | 7074944 | 7074932 |
| Huh? | 150182466 | 150070505 |
| Disbelief | 20337343 | 20337265 |
| Retro Smiley | 10770432 | 10747911 |
| Classic Goof | 7074661 | 7046286 |
| Classic Alien Face | 159199178 | 158017769 |
| D: | 14812981 | 14812835 |
| :3 | 15432080 | 15431991 |
| :D | 16132514 | 16132434 |
| Friendly Smile | 616381207 | 616394568 |
| Fearless | 7074991 | 7074972 |
| Awkward Eyeroll | 150182378 | 150070631 |
| Awkward Grin | 150182501 | 150070305 |

The plain engine face: `rbxasset://textures/face.png`. More catalog ids: the JSON in
github.com/synpixel/roblox-classic-faces (resolve image ids the same way).

## Native surfaces (free, no texture)

`BasePart.<Face>Surface = Enum.SurfaceType.X` draws only on `Material.Plastic` (nothing on
SmoothPlastic). Sized one per stud, so they scale with the part:

| Surface | Looks like | Use it for |
|---|---|---|
| Studs | square raised studs | grass tops, LEGO-like plates (video 2's grass) |
| Inlet | square holes | undersides, ceilings, canopy bottoms |
| Universal | studs + inlets checker | tech floors, panels |
| Weld / Glue | Weld: one diagonal groove per stud, an X every 2x2, tiling into a diamond lattice | water and ice (transparent blue), metal plate, leaves |
| Hinge / Motor | a yellow hinge pin | never, except as a joke prop |

## Texture studs (any material, any colour)

Texture instances, tinted by the part colour; set `StudsPerTileU/V` to match:

Labels come from the N6mers kit, which pairs each texture with the matching `TopSurface`:

| Id | What | Tile |
|---|---|---|
| 7774123656 | classic studs (kit part with TopSurface Studs) | 2x2 |
| 7774116498 | classic inlet (TopSurface Inlet; also on Bottom) | 2x2 |
| 7774115911 | classic weld (TopSurface Weld; on all six faces) | 2x2 |
| 6112722468 | the kits' general stud texture, faint in Studio light | 2x4 (as the kits set it) |
| 2674352232 | a Decal both kits put on Left/Right of 1x2x2 parts; look at it before using | Decal |

Per-year textures (2006-2013) for era-faithful builds: the Classic Era Building Kits (below);
read the ids off its parts.

When a part is smaller than a stud, a texture's tile clips: lower StudsPerTile to the part size.

## Skyboxes

Mark Alsip's 2007 originals. These numbers are only the `SkyboxBk` face of each, from the N6mers
kit; a sky needs all six faces, so copy the whole `Sky` object from the kit instead:
Classic 15436783, Broken Sky 1010388, Cold 1327358, Alien Red 1012890, Walls of Autumn 1013852,
The Utter East 1014350, The Great West 1327340.
Rombom's re-uploads (guide, unverified here): Alien Harbor 108743092193471, Clear Grey
88473811492122, Cold w/ mountains 72443200622092, Light Blue 75260239981592, Mysterious
74651702873710, Summer Day 133154146467731, Backlit 110647969895287, Yeller 74829495982134.
Read the face ids off the `Sky` objects in `N6mers StudBuilding Kit > I - Skies,Colors,Letters >
RobloxSkyboxes` rather than retyping them: each sky has six faces.

## Kits

| Kit | Asset | What it gives |
|---|---|---|
| Official NDC Build Kit | 11886415505 | 280 untextured SmoothPlastic MeshParts from 2007-2012 hats, gears and props, the 32 original colours, letters, numbers, a reference R6 figure |
| N6mers StudBuilding Kit | 87871395044454 | stud furniture models, floor patterns, old billboards, skyboxes, classic surface textures, extra meshes, effects. No scripts (checked) |
| Classic Era Building Kits | 15708243735 | primitives with each era's surface textures (2006-2013), classic bush, plant and cloud meshes. No scripts |
| Classic Mesh Kit | 113132429067639 | classic tree (same shape as the NDC Sapling), cone pines, rock, bush, cloud, chairs, tables. 8 scripts: classic kill bricks and a hat giver, harmless, delete before use |
| Big mesh/studbuilding pack 94462990543961, studbuilding kit 17108634943 | | re-packs of the NDC kit: use the original |
| Classic Furniture Set | 115590875255353 | (guide, not inspected) |
| Classic Architects Building Kit | 108962247525754 | asset no longer available (404, 2026-12-12) |

Plugins the guides name: FormFactor plugin 82258125263222, Legacy Joint Creator 12518189074,
Classic Colors V2 13631376015, CTools 92161899127082.

## The 32 original colours (as in the NDC kit's Original_Colors)

White, Light stone grey, Medium stone grey, Dark stone grey, Black, Bright red, Medium red, Sand
red, Bright orange, Dark orange, Light orange, Br. yellowish orange, Bright yellow, Cool yellow,
Brick yellow, Nougat, Reddish brown, Brown, Bright green, Dark green, Earth green, Medium green,
Sand green, Br. yellowish green, Bright bluish green, Bright blue, Medium blue, Light blue, Sand
blue, Pastel Blue, Bright violet, Light reddish violet.
