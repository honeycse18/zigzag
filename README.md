# Zigzag – 2D Arcade Game (Godot 4)
 
![Gameplay](asset/gameplay.gif)
 
A 2D arcade game where the player dodges enemies ("creeps") that come from every edge of the screen. The longer you survive, the higher your score.
 
I built this game to learn the Godot engine, starting from the official Godot tutorial *"Your First 2D Game"*. Along the way I made my own adjustments to sizes, hitboxes and the scene setup, and I documented what I learned about the maths and the engine behind the game.
 
**Engine:** Godot 4.8 · **Language:** GDScript · **Platform:** Desktop (Linux, Windows, macOS)
 
---
 
## Features
 
- Player movement in eight directions with walk and "up" animations
- Three enemy types (flying, swimming, walking), each with its own animation
- Enemies spawn at random points along the screen border and move inward at random speeds and angles
- Score that increases every second you survive
- Start screen, "Get Ready" message, Game Over screen and restart
- Background music and a game-over sound effect
- Enemies are removed automatically when they leave the screen, so the game stays fast in long sessions
 
---
 
## How it works
 
### Scene structure
 
```
Main (Node)                 main.gd – game flow: new game, spawning, score, game over
├── ColorRect               background (first child, so it is drawn behind everything)
├── Player (Area2D)         player.gd – movement, animation, hit detection
├── MobTimer                spawns an enemy every 0.5 s
├── ScoreTimer              adds 1 point every second
├── StartTimer              2 s delay before enemies start
├── StartPosition           where the player appears
├── MobPath (Path2D)        rectangle around the screen used to pick spawn points
│   └── MobSpawnLocation
├── HUD (CanvasLayer)       hud.gd – score, messages, start button
├── Music
└── DeathSound
 
Mob (RigidBody2D)           mob.gd – random animation, removes itself off-screen
```
 
### Game flow (signals)
 
The scenes talk to each other through **signals**, so each scene stays independent:
 
| Signal | From → To | What happens |
|---|---|---|
| `start_game` | HUD → Main | A new game starts: score reset, player shown, music on |
| `timeout` | StartTimer → Main | Enemies and score start after 2 seconds |
| `timeout` | MobTimer → Main | A new enemy is created on the border |
| `hit` | Player → Main | Game over: timers stop, music stops, death sound plays |
| `screen_exited` | Mob → Mob | The enemy deletes itself when it leaves the screen |
 
---
 
## What I learned
 
**Vector maths for movement**
- Keyboard input gives a direction such as `(1, 1)` for right + down. Its length is √2 ≈ 1.41, so without normalizing, diagonal movement would be about 41 % faster than straight movement.
- `velocity.normalized() * speed` keeps the speed at exactly 400 px/s in every direction.
- `position.clamp(Vector2.ZERO, screen_size)` keeps the player inside the window.
 
**Frame-rate-independent motion**
- `position += velocity * delta` uses the time since the last frame, so the player moves 400 px per second on a fast or a slow computer alike.
 
**Physics and collisions**
- Enemies are `RigidBody2D` nodes with gravity turned off, moved by the physics engine with a `linear_velocity`.
- Collision **layers and masks**: enemies do not collide with each other, but the player still detects them.
- I sized the enemy hitboxes (capsule shapes) to cover the body but not the tail, so collisions feel fair, and resized them together with the sprites.
 
**Spawning with a path**
- A random point on a `Path2D` around the screen gives the spawn position.
- The enemy direction is the path direction rotated by 90° plus a random angle of up to ±45°, so enemies always move into the screen. This only works because the path is drawn clockwise.
 
**Engine and editor**
- Draw order: nodes lower in the scene tree are drawn on top, so the background must be the first child, otherwise it covers the player.
- Signals connected in the editor are stored in the `.tscn` files. I debugged a broken start button by searching the scene files from the terminal.
- `AudioStreamPlayer` vs `AudioStreamPlayer2D`: the 2D version plays sound based on position, which is not wanted for background music.
 
---
 
## Development process
 
I developed the game step by step with Git, using a separate **feature branch** for each part and merging it into `main` with a **pull request**:
 
| Branch | Content |
|---|---|
| `feature/player` | Player scene, movement, animation, collision shape |
| `feature/mob` | Enemy scene with three animation types and collision shape |
| `feature/main` | Spawning, timers, game over |
| `feature/hud` | Score, messages, start button |
 
---
 
## How to run
 
1. Install **Godot 4** (standard version) from https://godotengine.org/download
2. Clone this repository:
   ```bash
   git clone https://github.com/honeycse18/zigzag.git
   ```
3. Open Godot → **Import** → select `project.godot` in the cloned folder
4. Press **F5** to play
 
## Controls
 
| Key | Action |
|---|---|
| Arrow keys | Move |
| Mouse click on **Start** | Start a new game |
 
---
 
## Project structure
 
```
zigzag/
├── main.tscn / main.gd      main scene and game flow
├── player.tscn / player.gd  player
├── mob.tscn / mob.gd        enemy
├── hud.tscn / hud.gd        user interface
├── art/                     sprites, music, sound effect
├── fonts/                   Xolonium font
└── asset/                   gameplay GIF for this README
```
 
---
 
## Planned improvements
 
- Save the high score between sessions
- Increase difficulty over time (faster enemies, shorter spawn interval)
- A separate hitbox for each enemy type
- Start the game with the Enter key
- A playable web version on itch.io
 
---
 
## Credits
 
- Based on the official Godot tutorial **"Your First 2D Game"** (Godot Engine documentation).
- Sprites and sound effect from the tutorial's asset pack.
- Music: *"House In a Forest Loop"* © 2012 HorrorPen, CC-BY 3.0 – https://opengameart.org/content/loop-house-in-a-forest
- Font: *Xolonium* © 2011–2016 Severin Meyer, SIL Open Font License 1.1 (see `fonts/LICENSE.txt`).
 
