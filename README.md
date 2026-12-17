# The Archive of Lost Hours

*A small game about attention.*

Compare two illustrated moments in three quiet rooms. Find seven changes in each scene, using clues only when you need them. An original browser-game prototype, submitted as an observatory-themed spot-the-difference project.

## Play locally

From the repository root, with Python 3 installed:

```sh
python3 -m http.server 8000 --directory game
```

Open [http://localhost:8000](http://localhost:8000). No browser package installation or API key is required. To stop the server, press Ctrl+C.

## Inside the archive

| Room | Setting |
| --- | --- |
| The Astronomer | An observatory at dusk |
| The Botanist | A glasshouse |
| The Cartographer | A room of maps and candlelight |

- Three scenes, seven differences per scene.
- Limited clues, visible progress, restart and optional synthesized feedback sounds.
- Responsive two-panel layout; narrower displays stack the scenes.
- Reduced-motion CSS and labeled clickable details.

## Implementation

`game/index.html` — UI, layout, and narrative introduction.

`game/game.js` — scene generation, interactive targets, hints, progress and optional Web Audio feedback.

`main.ts` — competition packaging entry point; this is separate from playing the game in a browser.

`vendor/` — competition support code.

The scenes are constructed in SVG by JavaScript. The prototype uses three variations of a shared visual structure rather than three completely independent illustrated environments.

## Project status

AI-assisted interactive experiment. The features above are documented from the current source; no fresh browser compatibility, accessibility audit, performance benchmark, competition placement, or player count is claimed here.

See [LICENSE](LICENSE) for the repository's existing license notice.
