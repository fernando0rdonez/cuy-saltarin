# Cuy Saltarín

## [▶ Jugar ahora](https://fernando0rdonez.github.io/cuy-saltarin/)

A one-tap rhythm runner for kids. A guinea pig in a woolly hat runs by itself; tap to jump, hold to keep jumping. The interface is in Spanish.

## Play

Play it at https://fernando0rdonez.github.io/cuy-saltarin/, or open `index.html` in any modern browser. There is no build step and nothing to install. Everything is in that one file; only the fonts load from Google Fonts.

| Input | Action |
| --- | --- |
| Tap, click, Space, Up, or OK on a TV remote | Jump |
| Hold | Keep jumping, or climb while flying |
| Tap in the air inside a ring | Second jump |
| Esc, P, Down, or Back on a TV remote | Pause |
| Arrows and OK | Move around the menus and choose |

## Modes

- **Peque** (`gentle`): slow, no rivers, and a crash becomes a bounce. The endless level has five lives.
- **Tranqui** (`easy`): slower than normal, with checkpoints.
- **Reto** (`hard`): full speed, always from the start.

## How it works

- Physics is measured in distance, not time. One jump covers four units, which is one music beat, so changing the speed never changes whether a level can be finished.
- Levels are strings in `LEVELS`. Each character is a piece handled by `buildLevel`, such as `s` for a plant, `g` for a gap or `|` for a checkpoint.
- Player profiles are in `PLAYERS`. Progress is saved in `localStorage`, separately for each profile, on that device only.
- Rendering resolution drops by itself when frames run slow, which keeps the game playable on weak TV boxes.
