# Design

## Concept

We wanted the classic Space Invaders loop (a grid of aliens slowly descending on one defender hiding behind barriers) but with a more modern look. The background is an AI-generated space scene, the sprites are glowing alien ships, and the bullets are coloured neon cyan (player) and red (enemies) so you can always tell them apart.

## How the code is organised

Everything is in one file, `main.py`, in this order:

1. **Setup** — start pygame, create the 1300x700 window, load every image once at the start. We learned early on not to load images inside the game loop (see [[Problems and Solutions]]).
2. **Classes** — `Enemy` and `Barrier`. Both inherit from `pygame.sprite.Sprite` so they can live in sprite groups.
3. **Builder functions** — `build_enemies()` and `build_barriers()` create the starting layout. Putting the layout code in functions keeps the setup section tidy and means the grid sizes and positions only exist in one place.
4. **The game loop** — read input, update everything, check collisions, draw, repeat. Capped with `clock.tick()` so the speed is consistent.

## Decisions we made and why

- **Sprite groups for enemies and barriers** — the group draws everything in one call and makes it easy to add or remove sprites when things get destroyed.
- **Plain lists for bullets** — every bullet is just `[x, y]` inside a list. This is what lets multiple bullets exist at once, which the brief asks for.
- **Enemy type per row** — top row is type 3 and worth 30 points, middle is 20, bottom is 10, like the original game where the deeper aliens are worth more.
- **Timers counted in frames** — the shooting cooldown and the respawn invincibility are just counters that go down by 1 each frame. Simple and reliable at a fixed frame rate.
- **Frame rate cap** — `clock.tick(60)` locks the game to 60 FPS so it plays at the same speed on different machines. We had a speed mismatch between our two laptops during development; how we solved it is in [[Problems and Solutions]].