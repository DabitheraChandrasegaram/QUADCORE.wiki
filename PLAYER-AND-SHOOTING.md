# Player and Shooting
**Lead: Muhammad Sulaiman**

This page covers all the shooting in the game — the defender's continuous fire (requirement 2) and the invaders firing back at random (part of requirement 1).

**Brief:** "The defender (player) should be able to shoot multiple bullets continuously..."

## Player movement

The jet's position is stored in `jet_x` and `jet_y`. We read the arrow keys with `pygame.key.get_pressed()`, which tells you which keys are being held right now — this gives smooth movement, unlike KEYDOWN events which only fire once per press. The position is clamped with `max(0, min(SCREEN_WIDTH - 100, jet_x))` so the jet can't go off the screen.

## Multiple bullets at once

Each bullet is a little `[x, y]` list, and all of them sit inside one `bullets` list. Because it's a list, there's no limit — pressing space just appends another bullet, which spawns at the top-middle of the jet. This is what makes "multiple bullets continuously" work.

## The cooldown

Without a limit, holding space would create a bullet every single frame — basically a laser. So firing sets `shoot_cooldown = 10`, the counter drops by 1 each frame, and you can only fire again when it reaches 0. Holding space gives a steady stream of shots instead of a flood.

## Enemy random firing

The invaders use the same idea in reverse. Each frame there's a 1 in 40 chance that an alien fires: `random.choice()` picks a random enemy from the group and a red bullet appears at its bottom-centre. At 60 FPS that works out to a shot roughly every 0.7 seconds, from a different alien each time — the brief's "fire at the player at random". Enemy bullets move down the screen and player bullets move up. We keep them in two separate lists so collisions can treat them differently and they can be drawn in different colours.

## Cleaning up bullets

Bullets that leave the screen are removed, otherwise the lists would grow forever. One catch: you can't remove items from a list while looping over that same list, because Python skips elements. We loop over a copy instead — `for bullet in bullets[:]` — and remove from the original. We found this the hard way (see [[Problems and Solutions]]).

## Development notes

- Our first version loaded the jet image inside the game loop, which read the file from disk 60 times a second. It worked, but it was wasteful — images are now loaded once at startup.
- The bullet spawn point was tuned so shots come out of the jet's nose rather than the corner of its image.