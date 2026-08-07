# Game Mechanics Specification

## Player Mechanics

### Movement System

**Controls:**
- Arrow Up: Move up at `playerSpeed` pixels/second
- Arrow Down: Move down at `playerSpeed` pixels/second
- Arrow Left: Move left at `playerSpeed` pixels/second
- Arrow Right: Move right at `playerSpeed` pixels/second

**Movement Rules:**
- Diagonal movement allowed (combine arrow keys)
- Movement speed is constant (no acceleration)
- Player cannot move outside game boundaries
- Boundaries: 0 to gameWidth (X), 0 to gameHeight (Y)

**Implementation Notes:**
- Use Phaser's velocity system
- Check cursor key states in update loop
- Clamp position using `Phaser.Math.Clamp()`

### Shooting System

**Fire Mechanism:**
- Press Spacebar to fire
- Projectile spawns at player position
- Projectile moves upward at fixed speed
- Fire rate limited by cooldown timer

**Fire Rate:**
- Default: 250ms between shots (4 shots/second)
- Cooldown tracked using `lastFireTime`
- Rapid Fire powerup: 100ms between shots

**Projectile Behavior:**
- Moves straight up
- Speed: 400 pixels/second
- Destroyed on enemy collision
- Destroyed when leaving screen (y < 0)

**Spread Shot Powerup:**
- Fires 3 projectiles simultaneously
- Center projectile: straight up
- Left projectile: 15° angle left
- Right projectile: 15° angle right

### Health System

**Health Points:**
- Starting health: 3 (configurable)
- Maximum health: 3
- No health regeneration

**Taking Damage:**
- Collision with enemy: -1 health
- Hit by enemy projectile: -1 health
- Brief invincibility after hit (0.5 seconds)
- Visual feedback: player sprite flashes

**Death:**
- Health reaches 0
- Player sprite destroyed
- Game over state triggered
- Final score displayed

## Enemy Mechanics

### Enemy Types

#### Type 1: Basic Enemy
**Behavior:**
- Spawns at random X position at top
- Moves straight down at constant speed
- No shooting capability
- Health: 1 hit to destroy

**Stats:**
- Speed: 100 pixels/second (base)
- Points: 10
- Spawn weight: 50%

#### Type 2: Zigzag Enemy
**Behavior:**
- Spawns at random X position at top
- Moves down while zigzagging horizontally
- Zigzag pattern: sine wave movement
- No shooting capability
- Health: 1 hit to destroy

**Stats:**
- Speed: 80 pixels/second (base)
- Zigzag amplitude: 100 pixels
- Zigzag frequency: 2 Hz
- Points: 20
- Spawn weight: 30%

#### Type 3: Shooter Enemy
**Behavior:**
- Spawns at random X position at top
- Moves straight down slowly
- Fires projectiles at player periodically
- Health: 2 hits to destroy

**Stats:**
- Speed: 60 pixels/second (base)
- Fire rate: Every 2 seconds
- Points: 30
- Spawn weight: 20%

### Enemy Spawning

**Spawn Rules:**
- Spawn at top of screen (y = 0)
- Random X position (50 to gameWidth - 50)
- Spawn interval: 2000ms (base)
- Spawn interval decreases with level

**Spawn Rate Scaling:**
```
spawnInterval = baseInterval - (level * 100)
minimumInterval = 500ms
```

**Enemy Selection:**
- Weighted random selection
- Higher levels increase chance of harder enemies
- Level 1-2: Mostly basic enemies
- Level 3-5: Mix of basic and zigzag
- Level 6+: All types including shooters

### Enemy Projectiles

**Shooter Enemy Projectiles:**
- Fired toward player's current position
- Speed: 200 pixels/second
- Destroyed on player collision
- Destroyed when leaving screen
- Visual: Red/orange projectile sprite

**Projectile Aiming:**
- Calculate angle to player at fire time
- Use `Phaser.Math.Angle.Between()`
- Apply velocity in calculated direction

## Powerup Mechanics

### Powerup Types

#### Shield Powerup
**Effect:**
- Player becomes invincible
- Cannot take damage from enemies or projectiles
- Duration: 8 seconds (configurable)

**Visual Indicator:**
- Blue shield sprite around player
- UI text: "SHIELD (Xs remaining)"
- Player sprite tint: light blue

#### Rapid Fire Powerup
**Effect:**
- Fire rate increased to 100ms (10 shots/second)
- Duration: 10 seconds (configurable)

**Visual Indicator:**
- Orange glow around player
- UI text: "RAPID FIRE (Xs remaining)"
- Projectiles have orange tint

#### Spread Shot Powerup
**Effect:**
- Fires 3 projectiles per shot
- Center, left (-15°), right (+15°)
- Duration: 12 seconds (configurable)

**Visual Indicator:**
- Purple glow around player
- UI text: "SPREAD SHOT (Xs remaining)"
- Projectiles have purple tint

### Powerup Spawning

**Spawn Conditions:**
- Random chance after enemy destruction
- Base chance: 10% per enemy killed
- Spawn at destroyed enemy's position
- Falls downward at 100 pixels/second

**Spawn Rules:**
- Only one powerup on screen at a time
- Random powerup type selection
- Destroyed if reaches bottom of screen

### Powerup Collection

**Collection:**
- Player touches powerup sprite
- Powerup immediately activated
- Previous powerup (if any) is replaced
- Play powerup collection sound

**Activation:**
- Store powerup type
- Record activation time
- Apply powerup effects
- Show UI indicator

**Expiration:**
- Check time in update loop
- When duration elapsed, remove effects
- Clear UI indicator
- Restore normal player state

## Collision System

### Collision Pairs

**Player vs Enemies:**
- Player takes 1 damage
- Enemy destroyed
- Player gets brief invincibility
- Play hit sound

**Player vs Enemy Projectiles:**
- Player takes 1 damage
- Projectile destroyed
- Player gets brief invincibility
- Play hit sound

**Player vs Powerups:**
- Powerup collected
- Powerup activated
- Powerup sprite destroyed
- Play powerup sound

**Player Projectiles vs Enemies:**
- Enemy takes 1 damage
- Projectile destroyed
- If enemy health = 0, destroy enemy
- Award points to player
- Play explosion sound

### Collision Detection

**Method:**
- Use Phaser Arcade Physics
- AABB (Axis-Aligned Bounding Box) collision
- Set up in `create()` method
- Check in physics system automatically

**Collision Callbacks:**
```typescript
this.physics.add.overlap(
  player,
  enemies,
  handlePlayerEnemyCollision,
  undefined,
  this
);
```

## Scoring System

### Point Awards

**Enemy Destruction:**
- Basic enemy: 10 points
- Zigzag enemy: 20 points
- Shooter enemy: 30 points

**Combo System:**
- Consecutive kills within 2 seconds
- Combo multiplier: 1.1x, 1.2x, 1.3x (max 1.5x)
- Combo breaks after 2 seconds without kill
- Display combo counter in UI

**Level Bonus:**
- Each level adds +5 points per kill
- Level 1: Base points
- Level 2: Base + 5
- Level 3: Base + 10
- etc.

### Score Display

**Format:**
- "Score: XXXXX"
- Updated immediately on point award
- Displayed in top-left corner
- Large, readable font

## Level Progression

### Level Advancement

**Advancement Criteria:**
- Destroy 10 enemies per level (configurable)
- Counter resets on level up
- Display "LEVEL UP!" message briefly

**Level Effects:**
- Enemy spawn rate increases
- Enemy speed increases
- More difficult enemy types appear
- Score multiplier increases

### Difficulty Scaling

**Per Level Increases:**
```
enemySpawnRate = baseRate - (level * 100ms)
enemySpeed = baseSpeed + (level * 10 pixels/s)
shooterChance = baseChance + (level * 5%)
```

**Scaling Caps:**
- Minimum spawn rate: 500ms
- Maximum enemy speed: 300 pixels/s
- Maximum shooter chance: 50%

## UI Elements

### HUD (Heads-Up Display)

**Top Bar:**
- Score (left): "Score: 1000"
- Level (center): "Level: 3"
- Health (right): "HP: ❤❤❤"

**Bottom Bar:**
- Active powerup (if any): "SHIELD (5s)"
- Combo counter (if active): "Combo: 3x"

**Text Style:**
- Font: Bold, sans-serif
- Size: 24px
- Color: White with black outline
- Always visible above game objects

### Game Over Screen

**Display:**
- "GAME OVER" message (large, centered)
- Final score: "Score: 1000"
- Final level: "Level: 3"
- "Press SPACE to restart" instruction

**Functionality:**
- Pause game physics
- Stop all sounds
- Wait for spacebar press
- Restart game on press

## Audio System

### Sound Effects

**Player Actions:**
- Shoot: Short laser sound
- Hit: Impact/damage sound
- Powerup collect: Positive chime

**Enemy Actions:**
- Enemy destroyed: Explosion sound
- Enemy shoot: Enemy laser sound

**Game Events:**
- Level up: Success fanfare
- Game over: Defeat sound

### Audio Implementation

**Loading:**
- Load all sounds in preload
- Use audio sprite for efficiency
- Fallback if audio unavailable

**Playback:**
- Play on event trigger
- Volume: 0.5 (configurable)
- No music (optional to add)

## Game States

### Playing State

**Active Elements:**
- Player can move and shoot
- Enemies spawn and move
- Collisions detected
- Score updates
- UI displays current stats

### Paused State (Optional)

**Behavior:**
- Physics paused
- Input disabled
- Display "PAUSED" message
- Resume on key press

### Game Over State

**Behavior:**
- Physics stopped
- Input disabled (except restart)
- Display final stats
- Wait for restart input

## Performance Considerations

### Entity Limits

**Maximum Active Entities:**
- Enemies: 20 on screen
- Player projectiles: 30 on screen
- Enemy projectiles: 20 on screen
- Powerups: 1 on screen

**Cleanup:**
- Destroy off-screen entities
- Reuse sprites when possible
- Clear destroyed entities from groups

### Optimization Techniques

**Object Pooling:**
- Reuse projectile sprites
- Reuse enemy sprites
- Reduce garbage collection

**Collision Optimization:**
- Only check active entities
- Disable physics on destroyed objects
- Use spatial partitioning (Phaser handles this)

## Balancing Guidelines

### Difficulty Curve

**Early Game (Levels 1-3):**
- Slow enemy spawns
- Mostly basic enemies
- Frequent powerups
- Easy to survive

**Mid Game (Levels 4-7):**
- Moderate spawn rate
- Mix of enemy types
- Balanced powerup frequency
- Requires skill to survive

**Late Game (Levels 8+):**
- Fast spawn rate
- Many shooter enemies
- Rare powerups
- Very challenging

### Tuning Parameters

**If too easy:**
- Decrease spawn interval
- Increase enemy speed
- Reduce powerup spawn chance
- Reduce powerup duration

**If too hard:**
- Increase spawn interval
- Decrease enemy speed
- Increase powerup spawn chance
- Increase player health
