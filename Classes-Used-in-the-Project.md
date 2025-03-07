### Custom Classes (Scripts)
1. **Player** (`scripts/player.gd`)
   - Extends: `Area2D`
   - Purpose: Controls the player character, handles movement, animations, and collision detection

2. **Main** (`scripts/main.gd`)
   - Extends: `Node`
   - Purpose: Main game controller that manages game flow, spawns enemies, and tracks score

3. **Mob** (`scripts/mob.gd`)
   - Extends: `RigidBody2D`
   - Purpose: Enemy character that moves across the screen with random animations

4. **HUD** (`scripts/hud.gd`)
   - Extends: `CanvasLayer`
   - Purpose: Manages the user interface, including score display, messages, and game control buttons

### Godot Engine Classes Used
1. **Node**
   - Base class for the Main script

2. **Area2D**
   - Base class for the Player script
   - Used for collision detection with physics bodies

3. **RigidBody2D**
   - Base class for the Mob script
   - Provides physics-based movement for enemies

4. **CanvasLayer**
   - Base class for the HUD script
   - Used to display UI elements that stay fixed on screen

5. **AnimatedSprite2D**
   - Used in both Player and Mob scenes for character animations

6. **CollisionShape2D**
   - Used to define collision areas for the Player and Mob

7. **Label**
   - Used in the HUD for displaying score and messages

8. **Button**
   - Used in the HUD for the start button

9. **Timer**
   - Used in the Main scene for controlling game timing (ScoreTimer, MobTimer)

10. **Path2D** and **PathFollow2D**
    - Used for mob spawning along a defined path

11. **AudioStreamPlayer**
    - Used for music and sound effects (Music, DeathSound)

12. **Vector2**
    - Used for position and velocity calculations

13. **PackedScene**
    - Used to instance the mob scene

This project follows a typical Godot game structure with separate scenes for different game elements (player, enemies, UI) and corresponding scripts to control their behavior. The game appears to be a 2D dodge game where the player avoids enemies while accumulating points over time.
