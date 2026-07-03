# sokoban-generator

A difficulty-parametrized **Sokoban level generator** with a built-in
**push-optimal solver** and a **playable HTML export**. It never emits an
unsolvable level — solvability is guaranteed by construction and re-proved by a
forward A\* solver before any level is returned.

Two identical implementations are provided:

- **Dart** — [`bin/sokoban_generator.dart`](bin/sokoban_generator.dart)
- **Python** — [`python/sokoban_generator.py`](python/sokoban_generator.py)

Same algorithm, same CLI, same difficulty bands and scoring. (The two use
different RNGs, so a given seed produces different — but equally valid —
levels in each; every emitted level is self-verified regardless.)

## Example

```
$ dart run bin/sokoban_generator.dart -d 3 --seed 42 --solution
; difficulty 3  pushes 16  moves 51  box-changes 3  counter 1  nodes 148  score 41.4
#######
#.    ####
# $   #@ ##
####  #$$ #
##   .    #
#  .  ##  #
##   #### #
 #####  ###
; solution: rDrdLLLLuuulllldRRurrddlUruLLLdrrdDrdLurrrruulDrdLL
```

Glyphs (standard Sokoban ASCII):

| `#` | `.` | `$` | `*` | `@` | `+` | (space) |
|-----|-----|-----|-----|-----|-----|---------|
| wall | goal | box | box on goal | player | player on goal | floor |

The solution is an **LURD** string (`l`/`u`/`r`/`d` = move; **uppercase** = a
push).

## How it works — and why levels are always solvable and non-trivial

1. **Room synthesis.** The map is assembled from 3×3 wall templates
   (Taylor & Parberry style) and validated: the floor must be a single
   connected component, of moderate density, with no large open area (big open
   rooms make puzzles trivial).
2. **Reverse generation.** Boxes start *on* the goals (the solved state) and are
   scrambled by **pulling** them backwards via a beam search over pull-moves.
   Every state reachable by pulls is solvable by construction (the reversed
   pull sequence is a valid push solution), so the generator can **never** emit
   an unsolvable level. The most-scrambled states become candidate starts.
3. **Forward A\* solver.** Each candidate is solved with a push-optimizing A\*
   (dead-square pruning, 2×2 freeze-deadlock pruning, player position
   normalized to its reachable region). This re-proves solvability and yields
   the difficulty metrics.
4. **Difficulty scoring.**
   `score = pushes + 3·box_changes + 2·counter_pushes + 2·log2(nodes+1)`
   where *box changes* = how often the solver switches between boxes (planning
   depth), *counter pushes* = pushes that move a box away from the goals
   (counter-intuitive detours), and *nodes* = A\* states expanded (a proxy for
   how hard it is for a human too).
5. **Generate-and-test.** Rooms and goal sets are sampled until a level lands in
   the requested difficulty band (within a time budget; the best level found so
   far is returned otherwise, flagged `(best effort)`).

Difficulty runs **1–10**: higher difficulties use larger rooms, more boxes, and
stricter acceptance bands.

## Usage

### Dart

Requires the [Dart SDK](https://dart.dev/get-dart) (≥ 3.0).

```bash
dart pub get

dart run bin/sokoban_generator.dart -d 6                 # one level, difficulty 6
dart run bin/sokoban_generator.dart -d 9 -n 3 --seed 7   # three seeded levels
dart run bin/sokoban_generator.dart -d 4 --solution      # also print the LURD solution
dart run bin/sokoban_generator.dart -d 5 -n 8 --html pack.html   # N levels -> playable HTML
dart run bin/sokoban_generator.dart --demo pack.html     # one level per difficulty 1..10 -> HTML
```

As a library:

```dart
import 'bin/sokoban_generator.dart';

final level = generate(7, seed: 123);
print(level.ascii());     // the ASCII grid
print(level.solution);    // LURD string
print(level.stats);       // pushes, box_changes, counter_pushes, nodes, score, ...
print(level.verify());    // true — replays the solution to confirm it solves
```

### Python

Requires Python 3 (standard library only).

```bash
python3 python/sokoban_generator.py -d 6
python3 python/sokoban_generator.py -d 9 -n 3 --seed 7
python3 python/sokoban_generator.py -d 4 --solution
python3 python/sokoban_generator.py --demo pack.html
```

```python
from sokoban_generator import generate
level = generate(difficulty=7, seed=123)
print(level.ascii())
print(level.stats)
print(level.solution)
```

### CLI options (both implementations)

| Flag | Meaning |
|------|---------|
| `-d, --difficulty N` | difficulty 1..10 (default 5) |
| `-n, --count N` | number of levels (default 1) |
| `--seed N` | RNG seed (reproducible) |
| `--solution` | also print the LURD solution |
| `--html FILE` | write the generated levels into a playable HTML file |
| `--demo FILE` | generate one level per difficulty 1..10 into a playable HTML file |
| `-v, --verbose` | log per-attempt metrics to stderr |

## Playable HTML

### ▶ Live demo: https://crispstrobe.github.io/sokoban-generator/

Play a generated pack (difficulties 1–10) right in your browser — no install.

`--html` / `--demo` write a **self-contained** HTML page (no external assets —
works offline) that plays the levels in a browser: arrow keys / WASD to move,
**U** to undo, **R** to restart, buttons to switch levels, and a "Solved!"
message when every box is on a goal.

> Note: GitHub shows `.html` files as source in the repo view — open the
> [live demo](https://crispstrobe.github.io/sokoban-generator/) (served via
> GitHub Pages) to actually play, or download
> [`examples/sokoban_pack.html`](examples/sokoban_pack.html) and open it
> locally.

## Tests

The Dart implementation ships an invariant test suite — every generated level is
independently re-solved and its solution replayed, plus unit tests for the pure
helpers (pull-metric, deadlock detection, connectivity, template synthesis):

```bash
dart test
```

## License

Copyright (C) 2026 CrispStrobe

This program is free software: you can redistribute it and/or modify it under
the terms of the **GNU Affero General Public License** as published by the Free
Software Foundation, either version 3 of the License, or (at your option) any
later version. It is distributed in the hope that it will be useful, but WITHOUT
ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE. See the [LICENSE](LICENSE) file, or
<https://www.gnu.org/licenses/>, for the full text.
