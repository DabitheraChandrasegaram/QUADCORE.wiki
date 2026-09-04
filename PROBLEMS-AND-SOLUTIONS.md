# Problems and Solutions

The real bugs and problems we ran into while building the game, and what fixed them.

## 1. The Enemy class crashed with a missing image error

Our class had `_init_` with single underscores, so Python never actually ran the constructor and every enemy was missing its image and rect.
**Fix:** it has to be `__init__` with double underscores on each side, and the same for `super().__init__()`.

## 2. The game ran at different speeds on our two laptops

One laptop couldn't keep up with the frame rate cap, so everything on that machine moved slower than on the other one.
**Quick fix:** we lowered the cap to 30 FPS so at least the speed matched on both machines.
**Proper fix:** we cut down the drawing work per frame — the background is one pre-made image blitted once per frame, and all images are loaded a single time at startup instead of being reloaded in the loop. After that the slower laptop held 60 FPS fine, so the final game runs at 60.

## 3. Loading images inside the game loop

An early version loaded the jet picture inside the loop, which meant reading the file from disk every single frame. It worked, but it was wasteful and part of our speed problem.
**Fix:** load every image once at the top of the file, before the loop starts.

## 4. "Transparent" sprites that weren't

Some sprite images we downloaded looked transparent on the website but actually had the grey checkerboard pattern baked into the pixels, and it showed up in the game.
**Fix:** re-export them as proper transparent PNGs with the background removed, and load them with `convert_alpha()`.

## 5. New enemy rows seemed to never appear

Replacement rows spawned above the visible screen and only came into view when the formation hit an edge and dropped down — which could take ages, so it looked like the wave system was broken.
**Fix:** spawn new rows at the top of the visible screen instead, so they appear the moment the 10th alien dies.

## 6. Enemies turned around before reaching the edge

When we widened the window from 1000 to 1300 pixels, the edge-bounce check was still comparing against a hard-coded 1000, so the formation reversed 300 pixels early.
**Fix:** compare against the `SCREEN_WIDTH` constant instead of a magic number.

## 7. Damaging one barrier darkened all four

All four barriers were sharing the same image object in memory, so darkening "one" darkened the picture they all pointed to.
**Fix:** give every barrier its own image with `.copy()` after scaling.

## 8. Removing bullets while looping over them

Deleting items from a list you're currently looping over makes Python skip elements, so some bullets never got cleaned up or checked.
**Fix:** loop over a copy with `bullets[:]` and remove from the original.