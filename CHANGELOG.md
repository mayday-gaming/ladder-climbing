# Changelog

All notable changes to this game are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-11-18

### Added

- Three new heroes: **Martina** the project manager, **Ops** the sysadmin and **Sora Rita** the receptionist, each with a weapon, Synergy, ability, comic flaw and ally.
- The interns' prologue in three acts, with the final boss **Dott. Cavillo** of the Contracts Office.
- A new **coffee-break** pause menu: resume, restart the level, music on/off and back to the main menu; back to the menu from game over too.

### Changed

- Hero select redesigned for seven heroes: a strip of portraits and a detail panel; on touch, the first tap selects and the second starts.

### Removed

- **Anzu** is no longer playable.

## [1.1.0] - 2026-11-16

### Added

- June becomes **August**, a fox, with pointed ears, a muzzle, white cheeks and a long animated tail.
- An animated **How to play** screen after hero select, with a mini-animation for every move.
- A scene-aware HUD with the floor's tint, a live hero portrait and auto-fade.
- An esbuild pipeline: sources in `src/`, `index.html` generated as a single file.
- Unit, data integrity, headless playthrough and e2e tests; ESLint, Prettier, EditorConfig and CI.

### Changed

- The game is split into ES modules instead of one script, with explicit shared state in `G`, `V` and `edges`, and fonts embedded at build time.

### Removed

- Dead code.

## [1.0.0] - 2026-11-14

First complete version: five heroes, seven levels, bosses, allies, consultants and the interns' panels.

[1.2.0]: https://github.com/mayday-gaming/ladder-climbing/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/mayday-gaming/ladder-climbing/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/mayday-gaming/ladder-climbing/releases/tag/1.0.0
