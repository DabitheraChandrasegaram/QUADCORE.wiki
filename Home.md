# Last Defender
**COM4008 Programming Concepts — CW1 Group Project (Team QUADCORE)**

Last Defender is our version of Space Invaders, built in Python with PyGame. You control a defender jet at the bottom of the screen and have to survive waves of alien invaders, using four barriers as cover. The barriers get destroyed by shots from both sides, so the cover doesn't last forever.



## Team

| Member | Area | Wiki page |
|---|---|---|
| Dabithera Chandrasegaram | Aliens — enemy class, grid, movement, waves | [[Invaders]] |
| Muhammad Sulaiman | Shooting — player bullets, cooldown, enemy firing | [[Player and Shooting]] |
| Tahir Iqbal | Barriers — barrier class, health, visual damage | [[Barriers]] |
| Zuhaib | Collision — all collision checks, lives and respawn | [[Collision]] |

We worked on the project together, with each member leading the area above.

## How we meet the brief

1. **Invaders** — three types of aliens in a grid, moving side to side, firing at random, getting faster as they are destroyed → [[Invaders]] and [[Player and Shooting]]
2. **Defender** — shoots multiple bullets continuously, invaders are destroyed when hit, player loses a life and respawns until out of lives → [[Player and Shooting]] and [[Collision]]
3. **Barriers** — four barriers that diminish when shot by both the invaders and the player → [[Barriers]]

## Wiki pages

- [[Design]] — how the game is put together
- [[Invaders]] — the enemy system
- [[Player and Shooting]] — movement and all bullets
- [[Barriers]] — the destructible cover
- [[Collision]] — how hits are detected
- [[Testing]] — what we tested and the results
- [[Problems and Solutions]] — bugs we ran into and how we fixed them

## How to run
pip install pygame
python main.py

Controls: arrow keys to move, SPACE to shoot.