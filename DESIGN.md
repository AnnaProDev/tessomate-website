# Design

World: a departures board for automation runs. The home page reads like a station concourse: ink board panels with split-flap status cells, cobalt wayfinding signs, cool off-white walls.

## Colour

| Token | Value | Use |
|---|---|---|
| ink | #14161F | Board panels, header, case and contact sections, primary text |
| board | #1B1E28 | Board surface inside ink sections |
| cell | #252935 | Split-flap cells |
| gold | #F2B84B | Flap characters for "published", primary sign (button), links on ink |
| sign | #2F4C8C | Wayfinding sign headers. Same hue as ink (about 285° LCh), near-complementary to gold; white text 8.3:1, gold text 4.6:1. Replaced teal on 2026-12-21: teal sat about 100° away from both ink and gold and read as foreign. |
| wall | #E9ECE8 | Default page ground |
| wall-2 | #F5F6F3 | Alternate light sections |
| graphite | #4E5360 | Secondary text on light |
| rule | #CDD2CC | Hairlines on light |

Status colours on flaps: done and published gold; running and scheduled white; retrying and in review #F4A37A; approved #8FD3C9; queued and drafting #9BA1AE.

## Type

- Barlow Condensed 500/600/700: headings, signs, flap characters, labels. Uppercase only for short labels and sign text.
- Barlow 400/500/600: reading text.
- Space Grotesk 700: logo wordmark only.
- All fonts self-hosted in `/fonts` (OFL). Metric-matched fallbacks in `css/site.css` keep the swap from moving text.

## Components

- Flap cell: 25×36 px (20×30 on phones), radius 4, seam line at mid-height. One character per cell. Status strings are padded to 9 cells.
- Sign (button): Barlow Condensed 600 uppercase, radius 8, min-height 50. Gold on ink for the main action, ghost outline on ink, ink on light.
- Panel: white card with a cobalt sign header.

## Logo

- Dark logo on a light background: the gold top-middle tile has a thin dark outline.
- Light logo on a dark background (header, footer, og image, favicon): plain gold tile, no outline.

## Motion

- Hero: one inquiry travels down the board as a gold tile on a faint cobalt rail; each row flips its status when the tile arrives (tile move 420 ms ease-in-out, flaps 110 ms + 130 ms, 38 ms stagger per cell). Runs once on view; "Send a test inquiry" replays it with the visitor's current time. No looping.
- How we work: the line between steps draws once (900 ms). FAQ answers fade in (220 ms).
- Buttons scale to 0.97 on press; hover only on fine pointers. Reduced motion swaps text without flipping.
