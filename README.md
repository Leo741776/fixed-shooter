# 2D Shoot 'Em Up
This is a vertical shoot 'em up game where the player sprite battles waves of spawning enemies.

## How to Run
- From the root directory, run: `mvn javafx:run` (must have Maven installed)

## Overview
- **Game Loop:** The core game loop has GameManager.java drive an AnimationTimer each frame - updating difficulty, handling input, spawning enemies/power-ups, moving projectiles, and invoking CollisionManager.java which handles collision detection.
- **Player:** PizzaSprite.java moves left/right with arrow keys at the bottom of the screens, firing projectiles upward automatically based on a cooldown (default 750ms). A 1-second invincibility window and flash animation triggers on hits. Spawn rate starts at 1700ms and decreases by 100ms every 15 seconds.
- **Enemies:** Enemy.java spawns from the top on a randomized zigzag PathTransition path, fired EnemyProjectile downward every 750ms, and self-removes when it exists the screen. Spawn rate starts at 1700ms and decreases by 100ms every 15 seconds.
- **Power-ups:** Three types spawn every 20 seconds, drifting down slowly: salt - faster fire rate for 15s (45% chance), pepper - triple-shot (two pizza clones) for 15s (45% chance)
- **Collisions:** CollisionUtils.java does padded bounding-box checks. Player projectiles hitting enemies yield +5 score and spawn a 300ms explosion. Enemy/projectile hits on the player cost 1 life.
- **UI & Audio:** UIManager.java handles the start screen (pulsing prompt, logo), in-game HUD (life icons, score), and game-over overlay. SoundManager.java uses preloaded AudioClip objects (25% volume) for all effects including blaster, explosion, power-up, and game-over sounds.
- **State Flow:** GameState.java holds lives (start: 3), score, and high score. The game cycles through: Menu (press Enter) → Playing → Game Over (press Enter to restart, Esc to quit).

## Screenshots
<p align="center">
    <img src="https://github.com/user-attachments/assets/7bc92ac1-f74a-4c14-ac07-be2b6a0fae4b" width="30%"/>
    <img src="https://github.com/user-attachments/assets/d661f5de-2d32-4e5c-bfc0-cd8cf53554d6" width="30%"/>
    <img src="https://github.com/user-attachments/assets/7fac3d39-8c06-47d4-b062-4060cd0f8254" width="30%"/>
</p>