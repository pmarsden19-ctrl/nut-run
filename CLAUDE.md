# Nut Run

A hand-drawn sliding puzzle game about a garden squirrel, built as a single `index.html` for iPad and phone.

## Roadmap

`ROADMAP.md` is the running list of ideas Paul wants to keep coming back to.

- At the start of each new chat about Nut Run, read `ROADMAP.md` and mention in one line what's marked **Next** or **In progress**.
- When an item is built, update its status there in the same commit.
- New ideas Paul likes go into it; ideas he turns down are marked **Dropped** with a short reason, not deleted.

## Where it lives

- Live site: https://pmarsden19-ctrl.github.io/nut-run/ (GitHub Pages from `main` of `pmarsden19-ctrl/nut-run`). Pushing to `main` updates it, so push only when Paul asks.
- Claude artifact: https://claude.ai/artifact/R6SfQEu6D9nEJ5VWeohuo8 (slug `c31ddc8b-d910-4c54-9b55-2a5a43e4da43`). Republish only when Paul asks.

## How the game is built

- Everything is in `index.html`: the puzzle engine (first `<script>`), then the art (SVG symbols), the map, the board and the effects.
- Sound is the `SND` block in `index.html`: Web Audio synthesis, no sound files. Effects are in `FX`; each world's tune is in `SONGS` (index 5 is the map). The mute and music settings are saved as `sound` and `music` in `nutrun.v1`.
- Levels are 7 × 9 text grids in `WORLDS`. Letters: `#` hedge, `S` squirrel, `D` stump (home), `N` nut, `M` leaf pile, `W` pond, `P` pigeon, `C` crow, `B` black squirrel, `F`/`f` fox, `T` mushroom, `H` hedgehog, `E` bird table, `e` nut hidden in the bird table.
- Every level must be solvable; `opt` is the fewest moves (three stars). Check new levels with the built-in `solve()` before adding them.
- Saved progress lives in `localStorage` under `nutrun.v1`. Changing level order needs a migration so players keep their stars.
