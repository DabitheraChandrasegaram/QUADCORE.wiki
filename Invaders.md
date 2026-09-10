# Invaders (Requirement 1)
**Lead: Dabithera Chandrasegaram**

**Brief:** "The full invaders array should include the three types of aliens. These should move from side to side, and fire at the player at random. Their speed of movement should increase as the invaders are reduced in number."

## The Enemy class
Every alien is an object made from the `Enemy` class, which inherits from `pygame.sprite.Sprite`. When an enemy is created you pass in a type (1, 2 or 3) and the constructor picks the right image, size and points value — 10, 20 or 30 points. All the enemies are kept in one `pygame.sprite.Group` so we can draw and manage them together.

## The invaders array
`build_enemies()` builds the grid with a nested loop — 3 rows of 10. Each row is a different type (`enemy_type = 3 - row`), so all three aliens are always on screen. Positions come from a start position plus a gap for each column and row.

## Movement
Every frame each enemy moves by `enemy_speed * enemy_direction`, where direction is 1 or -1. When any enemy touches the left or right edge of the screen, the whole formation flips direction and drops down 15 pixels. This is the classic side-to-side march from the original game.

## Random firing
The invaders' random firing at the player is part of the shooting system, documented in [[Player and Shooting]].

## Speed increase and waves
Every time 10 aliens are destroyed (one row's worth), a fresh row spawns at the top and `enemy_speed` goes up by 0.2. The new rows cycle through the three types (1, 2, 3, 1, 2...) so all types keep appearing. This covers the brief's requirement that the invaders speed up as they are reduced, and it also makes the game endless and progressively harder.
