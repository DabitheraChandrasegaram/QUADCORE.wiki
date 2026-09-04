# Testing

We tested every feature as we built it, on two different laptops (one fast, one slow) — which is how we caught the performance problem early.

## Feature tests

| Feature | How we tested it | Expected | Result |
|---|---|---|---|
| Enemy grid | Start the game | 3 rows of 10, a different alien type per row | Pass |
| Enemy movement | Watch the formation | Moves side to side, reverses and drops at both edges of the 1300px window | Pass (after fixing a hard-coded 1000px edge — see Problems) |
| Enemy firing | Watch for 30 seconds | Red bullets from random aliens at random times | Pass |
| Multiple bullets | Hold SPACE | Several cyan bullets on screen at once, steady rate | Pass |
| Bullet cleanup | Fire lots of shots | Off-screen bullets get removed (checked the list length with debug prints) | Pass |
| Killing aliens | Shoot each type | Alien destroyed, score goes up 10/20/30 depending on type (checked with debug prints) | Pass |
| Getting hit | Stand still and get shot on purpose | Lose a life, respawn in the centre, flash for about a second while invincible | Pass |
| Game over | Lose all 3 lives | Everything stops — enemies and bullets freeze | Pass |
| Barrier damage (own shots) | Shoot the same barrier 8 times | Darkens with each hit, gone on the 8th | Pass |
| Barrier damage (enemy shots) | Hide under a barrier | Enemy fire darkens and destroys it from above | Pass |
| Waves | Destroy exactly 10 aliens | New row appears at the top, next type in the cycle | Pass (after fixing off-screen spawning — see Problems) |
| Speed up | Clear several rows | Formation gets visibly faster each wave | Pass |
| Both laptops | Run the same build on both | Same gameplay speed | Pass after reducing per-frame drawing work |

(Screenshots of the tests to be added here — the flashing respawn and a half-destroyed barrier are the good ones to capture.)

## How we worked

- We ran the game after every change before committing, so each commit is a working state.
- We used deliberate tests like standing still to get shot, or counting kills to exactly 10 to trigger a wave.
- We temporarily put the FPS in the window title to compare performance on the two laptops.