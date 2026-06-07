# Numbers → Squares → Roots

An interactive visual demonstration of **multiplication, squaring, and square
roots as geometry** — inspired by the dot-grid demo video in this folder.

The whole idea in one breath:

- A **number is a length** along a line.
- **Multiplying** two numbers sweeps one length across another → an **area**
  (a rectangle). `a × b` is a grid of `a·b` unit cells.
- **Squaring** is the special case `n × n` → a **square** of area `n²`.
- A **square root** runs the film backwards: it **collapses** a 2-D area back
  down to a single 1-D length on the axis. That side *is* `√N`.

## Run it

No build, no dependencies — just open the files in a browser:

```
open index.html          # the skill-tree hub
open squares.html        # jump straight to Squares  (2-D: n²)
open cubes.html          # jump straight to Cubes    (3-D: n³)
```

## Skill tree & unlocking

`index.html` is a **Skyrim-style constellation** — a common root that diverges
into themed branches (Geometry / Algebra / Number theory):

```
                 Number Line  (root)
                /            \
          Squares            Times Tables        (← divergent branches)
          /     \                  \
      Cubes   Pythagoras          Primes
        |
      Powers
```

Discovering *Squares* lights up **both** *Cubes* and *Pythagoras* at once.

A skill is **discovered** when you complete its lesson — finish its tutorial
(click through to "Start exploring"), or collapse a root. Discovery is saved to
`localStorage`. A **common ancestor opens several divergent paths at once**:
discovering *Squares* lights up both *Cubes* and *Pythagoras*. Newly unlocked
nodes pulse + raise a toast; locked nodes show 🔒 and aren't clickable.

Playable today: **Squares**, **Cubes**, **Pythagoras**. The remaining stars are
placeholders that show the shape of the tree. Use **reset progress** to re-lock.

## How to use

The **Tutorial** auto-plays on load (a number line draws itself, lifts into a
plane, then sweeps out 3 × 3 = 9). After that, pick a mode:

| Mode | What it shows | Controls |
|------|---------------|----------|
| **Tutorial** | Guided animation, then hands off to you | — |
| **Square n²** | `n` becomes an `n × n` square | slider, **drag the dot**, or example chips |
| **Multiply a×b** | rectangle of `a·b` cells | two sliders, **drag the dot** (x = a, y = b) |
| **Root √N** | area `N`, then **Collapse** it down to its side `√N` | slider / chips, then **Collapse ↓ / Lift ↑** |

The **Collapse ↓ / Lift ↑** button in Root mode is the key inverse demo: the
*same move* folds a square down to its root and lifts a length back up into a
square — squaring and rooting are the same thing run in opposite directions.

### Keyboard
`1` Tutorial · `2` Square · `3` Multiply · `4` Root · `space` replay tutorial /
toggle collapse.

## Files
- `index.html` — the skill-tree hub (unlock logic + decorative starfield).
- `squares.html` — Squares: multiplication / squaring / square roots in 2-D.
- `cubes.html` — Cubes: boxes / cubing / cube roots in 3-D, with an orbitable
  view (custom lightweight 3-D projection on a 2-D canvas — no libraries).
- `pythagoras.html` — Pythagoras: the windmill figure (a square on each side of
  a right triangle), plus a translation-only rearrangement proof of a²+b²=c².
- `White_dot_draws_line_grid_*.mp4` and `dot-grid/frames/` — the original
  reference video and extracted frames this was modeled on.
