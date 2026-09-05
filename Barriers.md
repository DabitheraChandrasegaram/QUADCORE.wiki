 Barriers (Requirement 3)
*Lead: Tahir Iqbal*

*Brief:* "The four green barriers should diminish every time they are shot by both the invaders and the defender/player."

## The Barrier class

Each of the four barriers is a single Barrier sprite with 8 health. The constructor takes an image, and build_barriers() alternates between our two barrier designs (1, 2, 1, 2 across the screen) using enumerate() and a modulo check. All four sit in a sprite group and get drawn with one call.

## Why every barrier needs .copy()

The barrier image is scaled to 110x65 and then .copy()-ed. This matters: without the copy, all four barriers would share the same image object in memory, and damaging one barrier would darken all of them at once. We actually hit this bug during development — it's written up in [[Problems and Solutions]].

## Diminishing — take_damage()

When any bullet hits a barrier (the actual collision checks are on the [[Collision]] page), the barrier's take_damage() method runs:

- health goes down by 1
- while it still has health, the image gets darker: self.image.fill((30,30,30), special_flags=pygame.BLEND_RGB_SUB) subtracts 30 from every pixel's colour values, so you can see at a glance how damaged a barrier is
- at 0 health, self.kill() removes it from the group and it's gone for the rest of the game

## The player damaging their own cover

Yes — your own bullets destroy your own barriers. This is deliberate and it's exactly what the brief asks for ("shot by both the invaders and the defender/player"). It's also how the original Space Invaders works: you either step out from behind your cover to shoot, or you slowly chew through it yourself.