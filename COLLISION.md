# Collision
**Lead: Zohaib**

**Brief:** "...Implement collision detection so that invaders are destroyed when successfully shot by the player, and that the player loses a life and respawns (until run out of lives) when shot by an invader." Plus the barrier part of requirement 3 — barriers must take damage from both sides.

## The approach

All collision in the game works the same way: everything gets a rectangle, and `colliderect()` tells us when two rectangles overlap. Sprites (enemies and barriers) already have a `.rect`. Bullets get a temporary rect each frame that matches their drawn size: `pygame.Rect(x - 2, y, 4, 12)`. The player's hitbox is built fresh every frame from the jet's position, and it's deliberately smaller than the jet's image (70x70 inside a 100x100 sprite) — near misses feel fairer that way.

## The four checks (every frame)

1. **Player bullets vs enemies.** A list comprehension collects every enemy a bullet overlaps. The first one hit is destroyed, its points are added to the score, the kill counts toward the next wave, and the bullet is removed so one shot can't take out two aliens.
2. **Enemy bullets vs player.** On a hit: the bullet goes, `lives` drops by 1, the jet respawns in the centre, and a 60-frame `respawn_timer` starts. While that timer is running this whole check is skipped — that's the invincibility window, and the jet flashes during it because we only draw it on alternating frames. When lives hit 0, `game_state` becomes "game_over" and all the gameplay logic stops.
3. **Player bullets vs barriers.** Bullet removed, barrier's `take_damage()` runs.
4. **Enemy bullets vs barriers.** Same thing for invader fire.

## Order matters

The enemy check runs before the barrier check, so if a bullet could somehow touch both in the same frame, the alien dies instead of the barrier soaking the shot — the outcome the player would want.

## Why bullets disappear on impact

Every check removes the bullet that hit. If we didn't, one bullet could pass through a group and damage several things over consecutive frames. Removing it makes each shot count exactly once.