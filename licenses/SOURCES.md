# Asset sources and licenses

Every SVG in `assets/` is self-contained: fonts, icons and photos are embedded, and nothing is loaded from the network.

## Fonts (embedded as base64 WOFF2, subset to the characters used)

| Font | Use | License | Source |
| --- | --- | --- | --- |
| Space Grotesk Bold | Display type | SIL Open Font License 1.1 (`OFL-SpaceGrotesk.txt`) | https://github.com/floriankarsten/space-grotesk, via the `@fontsource/space-grotesk` npm package |
| JetBrains Mono Regular and Bold | Mono type | SIL Open Font License 1.1 (`OFL-JetBrainsMono.txt`) | https://github.com/JetBrains/JetBrainsMono, via the `@fontsource/jetbrains-mono` npm package |

Subsetting to Basic Latin plus a few symbols is permitted by the OFL; the fonts keep their original names inside the files.

## Icons

- Technology and LinkedIn marks: Simple Icons 13.21.0 (CC0 1.0, `SimpleIcons-CC0.txt`), https://simpleicons.org. The brand marks themselves remain trademarks of their owners and are used here only to name the technology or link.
- Drawn for this project (no third-party source): globe, location pin, briefcase, football, film clapper, gamepad, the `</>` mark and the lanyard clasp.

## Photographs

`id.png` and `right_pointing.png` are the owner's own images, embedded unchanged apart from downscaling, with their original transparency.

## Data shown in `id-dashboard.svg`

- Public repository count, stars and language counts: GitHub REST API, queried 14 Dec 2026.
- Sundarban, GridPilot figures: the owner's CV and project repositories, with the month shown on the card.
