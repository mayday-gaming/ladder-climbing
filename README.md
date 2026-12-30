<div align="center">

<a href="https://mayday-gaming.github.io/ladder-climbing/"><img src="docs/cover.jpg" alt="The BIG COMPANY title screen with the heroes in front of the headquarters" width="860"></a>

# BIG COMPANY — Ladder Climbing

**A 2D arcade platformer set in the headquarters of the Big Company. Climb seven floors, beat seven bosses.**

[![Play in your browser](https://img.shields.io/badge/▶_play-in_your_browser-1f5fbf?style=for-the-badge)](https://mayday-gaming.github.io/ladder-climbing/)

![version: 1.2.0](https://img.shields.io/badge/version-1.2.0-3f8f88) ![platform: phone + desktop](https://img.shields.io/badge/platform-phone_+_desktop-555) ![language: Italian](https://img.shields.io/badge/language-Italian-555) [![licence: MIT](https://img.shields.io/badge/licence-MIT-34476e)](LICENSE)

</div>

Pick your hero, cross seven long and twisting floors, defeat seven bosses, survive the surprise calls between one boss and the next, and climb up to the roof under the company sign.

High-definition vector graphics drawn entirely in code, articulated animations, interpolated movement for 60, 90 and 120 Hz screens and generated chiptune music.

## Features

- Seven heroes, each with a weapon, a Synergy, an ability, a comic flaw and an ally: Bolt, August the fox, Angry Man, Martina the project manager, Ops the sysadmin, Sora Rita the receptionist and the Interns
- Call your ally for 10 meal vouchers, but two times out of five your boss shows up instead; the consultants Tiberio and Luigi turn up at random
- Seven floors with level-themed enemies: traffic cones with legs, pigeon bombers, server-room bugs, office chairs that charge, a touchy ficus
- Bosses: Ubaldo, Camomillo, Tornello, Asdrubale, Melissa the Queen of CC, the Count of the Budget and Geraldo
- Surprise survival levels: an unexpected call, a server-room emergency, an all-hands mail storm, a deadline moved to yesterday, a surprise audit
- Company events: a rain of meal vouchers, a fire drill, an endless meeting, Friday at 6pm, lunch-break disco, reorganisation, a bug in production
- Stomp enemies by jumping on them, the Synergy bar, a coffee-break pause menu, combos up to x8 and a saved high score

## Controls

| Key | Action |
| --- | --- |
| `←` `→` / `A` `D` | Move |
| `Z` / `Space` / `↑` | Jump (press again in the air for the double jump, once unlocked) |
| `X` / `J` | Shoot |
| `B` / `Q` | Throw an incident ticket (bomb) |
| `C` / `K` / `Shift` | Synergy (when the bar is full) |
| `V` / `T` | Call your ally (10 meal vouchers) |
| `F` / `E` | Interns: swap Gian Daniele and Giammario |
| `P` / `Esc` | Pause |
| `M` | Music on/off |

On phones there are on-screen buttons; landscape works best.

## Run it locally

`index.html` is already built and self-contained: open it in a browser. To work on the sources in `src/`:

```bash
npm ci             # development tools (esbuild, eslint, prettier, playwright-core)
npm run dev        # rebuild on every change
npm run build      # src/ → index.html
npm test           # unit tests + headless playthrough with every hero
npm run test:e2e   # playthrough in a real Chromium
npm run check      # everything, like CI
```

## Built with

- Plain JavaScript as ES modules, bundled by [esbuild](https://esbuild.github.io) into one HTML file
- Canvas vector graphics and generated chiptune audio
- Unit, integration and Playwright end-to-end tests

## Project layout

```
src/
  engine/   config, maths, canvas vector primitives, audio, input
  data/     pure content: heroes, allies, levels, bosses, events
  game/     logic: shared state G, player, enemies, bosses, allies, events, 60 Hz loop
  render/   drawing: scenery, characters, HUD, screens
assets/fonts/        woff2 fonts embedded at build time
scripts/build.mjs    esbuild → minified bundle → single HTML
tests/               unit, integration (headless) and e2e
```

## Changelog and authors

- What changed in each version: [CHANGELOG.md](CHANGELOG.md)
- Who made what, and the work by others it uses: [AUTHORS.md](AUTHORS.md)

## Licence

Released under the MIT licence: see [LICENSE](LICENSE).

---

<div align="center">

<sub>Part of <a href="https://mayday-gaming.github.io/"><b>Mayday Gaming</b></a>, hand-made games that run in the browser · made by <a href="https://github.com/its-me-mayday">Luca Maggio</a></sub>

</div>
