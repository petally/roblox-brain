# Studied builds: what strong studbuilds do

**Not a target.** Most of these are showcases in a maximalist style, where as much detail as possible
is the goal. They are here for single ideas. The default stays simple (SKILL.md): few large shapes,
mostly smooth faces.

Looked at on 2026-12-12: DevForum screenshots and TikTok video frames, most at 4x zoom. "Seen" means
read off the images, not rebuilt or measured in Studio. Surface names are matched by eye to the
native patterns (ids.md). Use these as references; don't copy a builder's map.

## The builds

| Build | Builder | What to take from it |
|---|---|---|
| [House on a hill](https://devforum.roblox.com/t/latest-studbuild-showcase-super-duper-retroslop/4208465), 2026 | Yachemon | Walls built in layers: ribbed strips, lattice beams and posts, recessed studded-glass windows, shutters, pipes, balusters. Foundation: big grey blocks, smooth sides, studs only on top, each at its own height. Canopies: one leaf mesh overlapped like scales over a stacked-block trunk. Dark stormy sky, low sun, long shadows |
| [Wizard tower](https://devforum.roblox.com/t/wizard-tower-stud-style-feedback-needed/3667597), 2025 | Yachemon | One wall colour, all interest from relief: columns, brackets and rails stand proud of a recessed back wall, with a heavier cornice and base. Canopies: thin flat plates in 2-3 greens with ragged edges, a few apples. Ground litter of small plates. Haze fades the far trees |
| [Stud village](https://devforum.roblox.com/t/roblox-classic-style-stud-village/2939498), 2024, and [trees](https://devforum.roblox.com/t/classic-style-stud-trees/4174172), 2025 | InkBrains | Clear silhouettes: hexagonal towers, timber frames over pale panels, warm lamps. Trees: a base block rounded off by adding blocks round it, thin forked branches, slight random shades. Studs on every face, and the trees drew "retro slop" replies for it |
| [Cliff island](https://devforum.roblox.com/t/any-advice-on-this-classic-roblox-build/3408413) (post 6) | FormFactorPlugin | Cliff of tall, thin, smooth wedges leaning at different angles, small green ledges scattered down it, a studded top only. References: LEGO models and photos of real places |
| [Sinister Gale Peninsula](https://www.roblox.com/games/12694147393) and [Verdant Enigma](https://www.roblox.com/games/16723337481) | qaeic | The reference other builders name. Peninsula's thumbnail: a cliff of vertical columns of uneven depth, nearly plain tower walls with corbels, crosses and small coloured windows, narrow dark pines, violet-grey haze |
| [Fountain from Angel's Egg](https://www.tiktok.com/@mosscabbitkebab/video/7678852806299684118), 2026 | moss | Meshbuild as sculpture: cylinders, wedges and small blocks packed in one grey-blue, read only by silhouette and rim light. The facades repeat one window module. The only bright things are lamps and water |
| ["Once"](https://www.tiktok.com/@n1xx2z/video/7663156271809301781), 2026 | NixXiz | A surface per material: lattice on paths and timber, inlets on cloth. Old food meshes with their textures kept, as food on a table. Inlet-textured sphere canopies |
| [Beginner tutorial](https://www.tiktok.com/@sh1nethorns/video/7633727249086205205), 2026 | Thorns (sh1nethorns) | The build order below, on one rock mound |

## Build order (the tutorial's, and how InkBrains describes rounding a tree)

1. A base plate and one big block, untextured, in the final colour.
2. A few mid-size blocks overlapping it at different heights.
3. Small blocks along the steps and edges. The tutorial breaks up every long edge; a simple build
   needs only a few.
4. Some wedges, so it isn't all boxes.
5. Stud textures, only now.
6. Mesh decoration last: grass tufts, flowers.

## Critiques that repeat

Feedback under these and similar threads, by how often it came up:

- Studs on every surface (five threads). The fixes people offer: mix in the X surface and inlets,
  leave faces smooth, choose stud faces as you would on LEGO.
- Greens too saturated, scene too bright (three threads).
- Flat cliffs, and land that stops dead at the water: add a beach, rocks, small islands, some fog
  ([thread](https://devforum.roblox.com/t/feedback-on-my-games-environment/2945642)).
- Curved meshes (grass, trees) that don't match a blocky scene. In the house above, players who
  walked round it liked the same grass once they saw it sway.
- Modern leftovers that break the era: current leaderboard and fonts, studded UI, UGC on the
  characters ([thread](https://devforum.roblox.com/t/how-do-you-capture-an-authentic-classic-roblox-vibe-without-feeling-like-retro-slop/4997592)).

The builders split into two looks. **Era-faithful** (2006-2016) avoids colour correction, modern
studs and heavy detail. **Maximalist studbuild** (Yachemon, qaeic, moss) uses dense relief and strong
light. Ask which a project wants; without an answer, build simple.

## Cost

Verdant Enigma's own page lists 129k-145k parts and warns that low-end devices will struggle. That
density suits a showcase. For a game, two methods from
[this thread](https://devforum.roblox.com/t/how-do-you-build-like-this/3152921) (not tested here):

- **Reused modules:** model one cluster of blocks with its hidden back faces removed, import it as
  a mesh, and repeat it overlapped and recoloured (three shades at most).
- **Terrain from Blender:** Displace, then Remesh (blocks), then Decimate, cut to fit the import
  limit. Use it as the final mesh or as a guide to place parts over. Keep sizes whole numbers, and
  scale with `Model:ScaleTo` so studs stay aligned.

## The word

"Retroslop" began as an insult for avatars that mix old items with modern ones, and spread in June
2025 ([Know Your Meme](https://knowyourmeme.com/memes/retroslop)). Some builders use it about their
own work as a joke. Fine as a working name; keep it out of store text unless the joke is intended.

## Where to look next

`#studbuild` and `#studbuilding` on TikTok are active and open without an account. `#meshbuild`
there is about other games: search for the builder, or "brickbuild". On DevForum, Creations
Feedback holds the showcases; search a builder's name (`@InkBrains`, `@Yachemon`).
[Restuds](https://devforum.roblox.com/t/restuds-use-the-2006-2009-2013-2017-and-present-studs/4576560)
is a plugin with the 2006, 2009, 2013 and 2017 stud textures (not tried).
