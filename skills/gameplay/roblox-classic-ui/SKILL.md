---
name: roblox-classic-ui
description: "Use when building, restyling or reviewing UI in the classic Roblox look (2007-2014 client and games): HUD, hotbar, player list, menus."
when_to_use: "Also for 'make the UI look like old Roblox', a retro HUD that still looks modern, mixed eras on one screen, which font or colour an era used, old CoreGui recreations, Hint and Message, ButtonStyle or FrameStyle presets, pixel text, or the topbar spoiling a retro screen."
last_reviewed: 2026-12-14
sources:
  - original
  - https://raw.githubusercontent.com/Roblox/Core-Scripts/master/README.md
  - https://raw.githubusercontent.com/MaximumADHD/Super-Nostalgia-Zone/main/README.md
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/enums/Font.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/enums/ButtonStyle.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/enums/FrameStyle.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/enums/ResamplerMode.yaml
  - https://raw.githubusercontent.com/Roblox/creator-docs/main/content/en-us/reference/engine/enums/CoreGuiType.yaml
  - https://archive.org/details/robloxoct2007meplayingrobloxpaintballing
  - https://archive.org/details/roblox-loading-screens
  - https://devforum.roblox.com/t/326052
  - https://devforum.roblox.com/t/4159631
---

# Classic Roblox UI

## Scope

Screen UI that looks like the Roblox client and its games from 2007 to 2014: what each era showed, the engine pieces that still reproduce it, and how to extend it to things the era never had. Safe areas, scaling, phones and gamepad focus stay in `roblox-ui`; classic worlds in `roblox-retroslop`.

Legend: "dated" = seen in two independent dated sources (archive.org footage, Wayback captures, the 2014-04 commit of `Roblox/Core-Scripts`); "docs" = checked in Roblox's creator-docs, 2026-12-14; "SNZ" = values in Super Nostalgia Zone's source, which match dated frames; unmarked = judgement.

## Traps

- **Looks modern despite the palette** -> rounded corners over a few px, Gotham or Builder Sans, gradients, drop shadows, circular icons, badges. None existed in the era; one of them gives it away.
- **Too big and too boxed for the era** -> 2012 games' HUDs were small and sparse: text about 11-14 px, the player list bare white names with no panel, a thin bottom bar (seen in dated 2012 frames). A modern-sized HUD in era colours still reads modern; shrink it and drop panels where text alone reads.
- **Eras mixed on one screen** -> a 2007 grey player list beside a 2013 black hotbar. Pick one era (table below) and keep every element in it.
- **Recreating from memory** -> memory blends 2008-2016 and the 2015-20 topbar. Check against a dated frame (§3); many "classic" recreations and thumbnails are 2015+ UI.
- **Arial doesn't look like Arial** -> `Enum.Font.Arial`/`ArialBold` are removed and map to Arimo (docs), which looks close to Arial (by eye, not measured). `Legacy` maps to LegacyArial, a separate face; the 2010-14 client used Arial (Core-Scripts).
- **Comic text wrong for 2007-09** -> `Enum.Font.Cartoon` (now Comic Neue Angular, docs) is the nearest built-in to the era's comic-shaped text (SNZ uses it throughout).
- **Pixel caps (the 2011-13 HEALTH label) come out blurred** -> it was an image. Make it an image too, and set `ResampleMode = Enum.ResamplerMode.Pixelated` on the ImageLabel so scaling keeps hard pixels (docs: ResamplerMode; set on an ImageLabel in Studio, 2026-12-14).
- **Building 2012-14 buttons by hand** -> `GuiButton.Style` and `Frame.Style` presets still exist: `RobloxButton` (black, grey border), `RobloxButtonDefault` (black, red border), `RobloxRoundButton`, `RobloxRound`/`RobloxSquare` frames. Roblox's own 2014 Game Menu and backpack were built from them. The docs call them legacy, not deprecated.
- **Hint and Message** -> the classes are deprecated (docs). Rebuild as TextLabels with the values in §2.
- **The topbar sits over a retro screen** -> the Roblox menu button can't be removed (unverified; every recreation shows it). Leave its space clear (`roblox-ui`) rather than fighting it; hide the default PlayerList, Health, Backpack and Chat with `StarterGui:SetCoreGuiEnabled` when replacing them.
- **Ammo, shop or stamina "from the era"** -> the engine never drew them, and no dated game shop was found. Build them in the era's vocabulary (§1, Extending).
- **Loose recreation code dropped in** -> Super Nostalgia Zone is MPL-2.0 (credit, publish changes to its files); Core-Scripts' 2014 tree has no licence file. Copy values and layout freely, code only under the licence.

## Limits

| Era (dated) | Panels | Text | Health | Tools | Menu |
|---|---|---|---|---|---|
| 2007 to at least Jan 2010 | translucent mid-grey (~0.5), no border, square corners | comic-shaped (`Cartoon`), white or player colour | vertical green bar at the right edge, "Health" under it in blue | bottom-left grey slots, number tab in each corner, green outline when equipped | top-left text strip: Help..., Fullscreen, Exit; camera buttons bottom-right |
| By Feb 2011 to 2012 | near-black translucent bottom bar, chamfered ends, 1 px grey/blue-grey outlines | Arial | horizontal glossy green bar, "HEALTH" in pixel caps, right-aligned | centred dark slots, small radius, big number top-left, red outline equipped | Leave, Backpack, camera on the bar; 2012: Menu (house icon) bottom-left |
| By late 2012 to 2014 | black translucent, small radii | Arial, 12-24 px | black 170x18 frame bottom centre, green -> red at 1/4 | centred strip with a trapezoid chevron tab that opens the backpack | Game Menu: dark rounded panel of `RobloxButton`s, `RobloxButtonDefault` (red border) on Resume |

Colour in every era comes from teams and players (names, team rows, rules in the team's colour), not from a UI theme. The exact switch dates are unknown: the old blog has no post on either change.

## Review checklist

- One era named, and each element checked against that column?
- Any modern tell (rounded > 4 px, modern font, gradient beyond the health gloss, shadow, circular icon)?
- Text in the era's font at the era's size (14-18 px in 2007, 12-24 px in 2012-14)?
- Default CoreGui elements disabled where replaced, so no duplicate health bar or list?
- Image text set to Pixelated?
- New elements (ammo, timers, objectives) in the same panel, border and font as the era's own?
- Still within `roblox-ui`'s rules: safe areas, touch and gamepad, scaling?

## 1. Method

1. **Choose the era by what the game wants to recall:** 2007-09 is the playful grey-and-comic look; 2011-14 the darker black-and-Arial one, closer to a shooter HUD.
2. **Start from dated values** (§2), not from a recreation or memory.
3. **Extending:** a modern game needs screens the era never had. Make them out of the era's own parts: the same panel, border, font and colour rules, the same placement habits (2007: things hug the edges; 2011-14: things sit on a bottom bar or at bottom centre). Something Evil Will Happen does this well with one element: its stamina bar copies the 2011-13 HEALTH bar's gloss and pixel caps in another colour.
4. **Compare side by side** with a dated frame at the same scale, zoomed in about 4x on a capture, before calling it faithful.

## 2. Values

From Super Nostalgia Zone's source (2008; matches dated frames at 4x):

| Element | Values |
|---|---|
| Health | Frame 12x112, red behind, gauge `(129,197,22)`, BorderSizePixel 0; label "Health", `Cartoon`, `(0,0,255)` |
| Top strip | `Cartoon` 14, background `(177,177,177)` at 0.5; text `(77,77,77)` active, `(156,156,156)` disabled |
| Player list | backdrop `(153,153,153)` at 0.4; `Cartoon`; a rule under each team in its colour |
| Tool slot | `(180,180,180)` at 0.5, index tab `(170,170,170)`, white `Cartoon` digit |
| Chat | one strip per line at 0.6 transparency, `Cartoon` 16, name in player colour then ":" |
| Hint | black bar across the top, text `(225,225,225)`, 16 |
| Message | `(153,153,153)` at 0.5 over the screen, white text, 18 |
| Borders | BorderColor3 `(27,42,53)` everywhere (mostly hidden by BorderSizePixel 0) |

From Roblox's 2014-04 Core-Scripts (commit 2797b16): HealthScript's 170x18 black frame with a green bar image switching to red at a quarter and a "Health" label in SourceSansBold 14, white with a black stroke; Settings.lua's Game Menu and "Leave this game?" dialog from the presets above, Arial Size18 and Size24; BackpackBuilder in Arial and ArialBold on `RobloxSquare`.

Seen in dated frames, not in source: 2011-13 equipped slot outline red; 2014 loading box: a centred dark rectangle, small white bold text "Loading... Instances: N Bricks: N Connectors: N", then "Waiting for character"; games' own 2012 buttons as black `RobloxButton`s, "Open Shop" with a red border.

## 3. Where to check

- **Dated footage:** archive.org items of 2007-2013 play (search "roblox 2007", "roblox 2010"); the old Roblox Wiki through the Wayback Machine (wiki.roblox.com, images under `/images/`), each image dated by its first capture.
- **Source:** `Roblox/Core-Scripts` at its first commits (2014-04) for the 2013-14 client; nothing earlier was published. The 2013 toolbar script was never found (DevForum 326052).
- **Recreations, inside Roblox:** Super Nostalgia Zone (2008, the closest match, Rojo project, `UI/` folder); Rosthetic (DevForum 4159631, patched 2012-2016 CoreScripts, a client per year; its 2013-14 frames match); lakecritters' per-year clients (DevForum 2870798, 3218478); RetroStudio (2013-14, closed source). Read them for values; verify against a dated frame before trusting one.
- **Out of era, often mistaken for classic:** the 2015-20 topbar, the 2015-20 playerlist, the c2016 chat, the 2017-22 loading screen.
