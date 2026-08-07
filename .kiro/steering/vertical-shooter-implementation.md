# Vertical Shooter Implementation Steering

This steering document provides complete instructions for Kiro to implement a vertical scrolling shooter game using Phaser 3 and TypeScript.

## Project Context

You are building a browser-based vertical shooter game where:
- Player controls a spaceship at the bottom of the screen
- Enemies spawn at the top and move downward
- Player shoots projectiles upward to destroy enemies
- Powerups provide temporary abilities
- Difficulty increases with level progression
- Game ends when player health reaches zero

## Technology Stack

- **Phaser 3**: Game engine (version 3.70.0+)
- **TypeScript**: Type-safe development (version 5.0+)
- **Vite**: Build tool and dev server (version 5.0+)
- **HTML5 Canvas**: Rendering target

## File Structure to Create

```
vertical-shooter-game/
├── src/
│   ├── index.ts                    # Entry point, exports game
│   ├── VerticalShooterGame.ts      # Main game class
│   ├── VerticalShooterScene.ts     # Game scene with all logic
│   ├── config.ts                   # Configuration and constants
│   └── types.ts                    # TypeScript interfaces
├── public/
│   └── assets/
│       ├── sprites/                # Game sprites (see asset specs)
│       └── audio/                  # Sound effects (see asset specs)
├── index.html                      # HTML entry (at root for Vite)
├── package.json                    # Dependencies
├── tsconfig.json                   # TypeScript config
└── README.md                       # Usage instructions
```

## Implementation Order

Follow this sequence for best results:

### 1. Project Setup
- Create package.json with Phaser, TypeScript, Vite dependencies
- Create tsconfig.json with ES2020 target and strict mode
- Create index.html at the project root (NOT in public/) with game container div
  - Vite resolves its entry point from the project root; an index.html placed in
    public/ is served as a static file, so `/` returns 404 and `vite build` fails
    with "Could not resolve entry module index.html"
- Create basic README with setup instructions

### 2. Type Definitions (types.ts)
- Define `VerticalShooterConfig` interface with all game parameters
- Define `PowerupType` enum (SHIELD, RAPID_FIRE, SPREAD_SHOT)
- Define `EnemyType` enum (BASIC, ZIGZAG, SHOOTER)
- Define `LoadedAssets` interface for asset references
- Export all types

### 3. Configuration (config.ts)
- Export `DEFAULT_CONFIG` object with balanced default values
- Include: dimensions (800x600), speeds, spawn rates, health, etc.
- Re-export PowerupType and EnemyType enums
- Re-export VerticalShooterConfig type

### 4. Main Game Class (VerticalShooterGame.ts)
- Create class that initializes Phaser.Game
- Accept config, containerId, and onGameOver callback
- Configure Phaser with: type (AUTO), physics (arcade), scene
- Store game instance and expose destroy method
- Export as default

### 5. Game Scene Structure (VerticalShooterScene.ts)
- Extend Phaser.Scene
- Define all class properties (sprites, groups, state variables)
- Implement constructor with scene key
- Implement init(), preload(), create(), update() lifecycle methods

### 6. Asset Loading (preload method)
- Load player sprite
- Load enemy sprites (basic, zigzag, shooter)
- Load projectile sprites (player, enemy)
- Load powerup sprites (shield, rapid-fire, spread-shot)
- Load sound effects (shoot, explosion, hit, powerup, level-up, game-over)
- Handle missing assets gracefully

### 7. Scene Setup (create method)
- Create player sprite at bottom center with physics
- Create physics groups: enemies, playerProjectiles, enemyProjectiles, powerups
- Set up collision handlers for all interaction pairs
- Create UI text elements (score, level, health, powerup status)
- Set up keyboard input (cursors, spacebar)
- Initialize game state variables

### 8. Player System (update method + helpers)
- Handle arrow key input for movement
- Apply velocity and clamp to screen bounds
- Handle spacebar for shooting with fire rate cooldown
- Create projectiles that move upward
- Implement spread shot for powerup (3 projectiles at angles)

### 9. Enemy System (update method + helpers)
- Spawn enemies at intervals (decreasing with level)
- Random X position at top of screen
- Implement three enemy types:
  - **Basic**: Straight down movement
  - **Zigzag**: Sine wave horizontal movement while descending
  - **Shooter**: Slower movement, fires projectiles at player
- Destroy enemies when off-screen
- Weighted random selection (more basic at low levels)

### 10. Collision Handling
- **Player vs Enemy**: Damage player, destroy enemy, brief invincibility
- **Player vs Enemy Projectile**: Damage player, destroy projectile
- **Player vs Powerup**: Activate powerup, destroy powerup sprite
- **Player Projectile vs Enemy**: Damage enemy, destroy projectile, award points
- Play appropriate sounds for each collision type

### 11. Powerup System
- Random spawn chance when enemy destroyed (10% default)
- Powerup falls downward from spawn position
- Collection activates powerup and stores type + end time
- Implement three powerup effects:
  - **Shield**: Invincibility for duration
  - **Rapid Fire**: Reduced fire rate cooldown
  - **Spread Shot**: Fire 3 projectiles instead of 1
- Check expiration in update loop and remove effects
- Display active powerup and remaining time in UI

### 12. Scoring and Progression
- Award points based on enemy type (10/20/30)
- Track enemies destroyed
- Advance level every N enemies (10 default)
- Scale difficulty with level:
  - Decrease spawn interval
  - Increase enemy speed
  - Increase shooter enemy chance
- Display level up message briefly

### 13. Health and Game Over
- Start with 3 health (configurable)
- Decrease health on collision (if not shielded)
- Display health as hearts or number
- When health = 0:
  - Stop physics
  - Display game over screen with final stats
  - Call onGameOver callback
  - Wait for SPACE key, then call `this.scene.restart()`

### 14. UI Updates
- Update score text every frame
- Update level text on level change
- Update health text on damage
- Update powerup text with type and remaining seconds
- Use clear, readable font (24px, white with black outline)

### 15. Audio Integration
- Play shoot sound when firing
- Play explosion sound when enemy destroyed
- Play hit sound when player damaged
- Play powerup sound when collected
- Play level-up sound on level advance
- Play game-over sound on death
- Set volume to 0.5 by default

### 16. Entry Point (index.ts)
- Import VerticalShooterGame and DEFAULT_CONFIG
- Create game instance with config and callbacks
- Export game class, config, and types for external use
- Keep minimal - just initialization

## Key Implementation Details

### Phaser Scene Lifecycle

```typescript
class VerticalShooterScene extends Phaser.Scene {
  init(data: any) {
    // Receive config and callbacks
    // Reset game state
  }
  
  preload() {
    // Load all assets
  }
  
  create() {
    // Set up game objects
    // Configure physics and collisions
    // Create UI
  }
  
  update(time: number, delta: number) {
    // Game loop logic
    // Handle input
    // Spawn entities
    // Update UI
    // Check game over
  }
}
```

### Player Movement Pattern

```typescript
// In update method
if (this.cursors.left.isDown) {
  this.player.setVelocityX(-this.config.playerSpeed);
} else if (this.cursors.right.isDown) {
  this.player.setVelocityX(this.config.playerSpeed);
} else {
  this.player.setVelocityX(0);
}

// Similar for Y axis
// Clamp position to bounds
this.player.x = Phaser.Math.Clamp(this.player.x, 0, this.config.width);
```

### Shooting Pattern

```typescript
// In update method
if (this.spaceKey.isDown && time > this.lastFireTime + this.config.playerFireRate) {
  this.fireProjectile();
  this.lastFireTime = time;
}

fireProjectile() {
  const projectile = this.playerProjectiles.create(
    this.player.x,
    this.player.y,
    'projectile-player'
  );
  projectile.setVelocityY(-400);
  this.sound.play('shoot-player');
}
```

### Enemy Spawning Pattern

```typescript
// In update method
if (time > this.lastEnemySpawnTime + this.currentSpawnRate) {
  this.spawnEnemy();
  this.lastEnemySpawnTime = time;
}

spawnEnemy() {
  const x = Phaser.Math.Between(50, this.config.width - 50);
  const type = this.selectEnemyType();
  const enemy = this.enemies.create(x, 0, `enemy-${type}`);
  enemy.setData('type', type);
  enemy.setData('health', type === 'shooter' ? 2 : 1);
  this.applyEnemyBehavior(enemy, type);
}
```

### Collision Setup Pattern

```typescript
// In create method
this.physics.add.overlap(
  this.player,
  this.enemies,
  this.handlePlayerEnemyCollision,
  undefined,
  this
);

handlePlayerEnemyCollision(player: any, enemy: any) {
  if (!this.isInvincible) {
    this.health--;
    this.isInvincible = true;
    // Use Phaser's clock, not setTimeout: it respects scene pause and is
    // cleaned up automatically on scene shutdown.
    this.time.delayedCall(500, () => { this.isInvincible = false; });
    this.sound.play('hit-player');
  }
  enemy.destroy();
  this.checkGameOver();
}
```

### Powerup Activation Pattern

```typescript
handlePowerupCollection(player: any, powerup: any) {
  const type = powerup.getData('type');
  this.activePowerup = type;
  this.powerupEndTime = this.time.now + this.config.powerupDuration;
  
  switch(type) {
    case PowerupType.SHIELD:
      this.isInvincible = true;
      break;
    case PowerupType.RAPID_FIRE:
      this.currentFireRate = 100;
      break;
    case PowerupType.SPREAD_SHOT:
      this.spreadShotActive = true;
      break;
  }
  
  powerup.destroy();
  this.sound.play('powerup-collect');
}
```

## Configuration Guidelines

### Default Values (Balanced Gameplay)

```typescript
{
  width: 800,
  height: 600,
  backgroundColor: '#000033',
  playerSpeed: 300,              // Fast enough to dodge
  playerFireRate: 250,            // 4 shots per second
  playerHealth: 3,                // 3 hits to die
  enemySpawnRate: 2000,           // Enemy every 2 seconds
  enemySpeed: 100,                // Moderate speed
  enemiesPerLevel: 10,            // 10 kills to level up
  powerupSpawnChance: 0.1,        // 10% chance per kill
  powerupDuration: 10000,         // 10 seconds
  levelSpeedIncrease: 10,         // +10 pixels/s per level
  levelSpawnIncrease: 100         // -100ms spawn time per level
}
```

### Difficulty Scaling Formula

```typescript
// Per level increases
currentSpawnRate = baseSpawnRate - (level * levelSpawnIncrease);
currentEnemySpeed = baseSpeed + (level * levelSpeedIncrease);

// Caps
currentSpawnRate = Math.max(currentSpawnRate, 500);
currentEnemySpeed = Math.min(currentEnemySpeed, 300);
```

## Asset Handling

### Placeholder Assets

If assets are missing, create programmatic placeholders. Texture generation must
happen at the **top of `create()`** — `preload()` has not finished loading yet,
and every sprite created later in `create()` needs its texture to already exist.

```typescript
// Call at the TOP of create(), before creating any sprites
private ensureTexture(key: string, color: number, w = 32, h = 32) {
  if (this.textures.exists(key)) return;   // real asset loaded fine
  const graphics = this.add.graphics();
  graphics.fillStyle(color, 1);
  graphics.fillRect(0, 0, w, h);
  graphics.generateTexture(key, w, h);
  graphics.destroy();
}

// In create(), before any this.add.sprite()/group.create() calls
create() {
  this.ensureTexture('player', 0x00AAFF);
  this.ensureTexture('enemy-basic', 0xFF4444);
  this.ensureTexture('projectile-player', 0xFFFF00, 4, 12);
  // ...then build the scene
}
```

### Asset Loading Error Handling

```typescript
// In preload method — log failures; ensureTexture() in create() covers them
this.load.on('loaderror', (file: any) => {
  console.warn(`Failed to load: ${file.key}`);
});
```

## Common Pitfalls to Avoid

1. **Forgetting to enable physics** on sprites
2. **Not destroying off-screen entities** (memory leak)
3. **Collision callbacks without proper context** (use arrow functions or bind)
4. **Not clamping player position** (can move off-screen)
5. **Fire rate not enforced** (can spam projectiles)
6. **Powerup not expiring** (infinite powerup)
7. **Not checking game over condition** (game continues after death)
8. **Collision groups not properly configured**
9. **Sounds playing too loud** (set volume to 0.5)
10. **Not handling missing assets** (game crashes)

## Testing Checklist

After implementation, verify:
- [ ] Player moves in all directions
- [ ] Player cannot move off-screen
- [ ] Player fires projectiles at correct rate
- [ ] Enemies spawn at intervals
- [ ] All three enemy types work correctly
- [ ] Shooter enemies fire projectiles
- [ ] Collisions damage player correctly
- [ ] Collisions destroy enemies correctly
- [ ] Powerups spawn and fall
- [ ] All three powerups work correctly
- [ ] Powerups expire after duration
- [ ] Score increases on enemy kill
- [ ] Level advances after N kills
- [ ] Difficulty increases with level
- [ ] Health decreases on hit
- [ ] Game over triggers at 0 health
- [ ] All sounds play correctly
- [ ] UI displays all information
- [ ] Game can be restarted

## Performance Optimization

### Object Pooling

Instead of creating/destroying sprites constantly:

```typescript
// Create pool in create method
this.projectilePool = this.physics.add.group({
  classType: Phaser.Physics.Arcade.Sprite,
  maxSize: 30,
  runChildUpdate: true
});

// Get from pool
const projectile = this.projectilePool.get(x, y, 'projectile-player');
if (projectile) {
  projectile.setActive(true);
  projectile.setVisible(true);
  projectile.setVelocityY(-400);
}
```

### Entity Limits

```typescript
// In spawn methods
if (this.enemies.getLength() >= 20) return;
if (this.playerProjectiles.getLength() >= 30) return;
```

### Cleanup

```typescript
// In update method
this.playerProjectiles.children.each((projectile: any) => {
  if (projectile.y < 0) {
    projectile.destroy();
  }
});
```

## Extension Examples

### Adding a New Enemy Type

1. Add to EnemyType enum: `BOSS = 'boss'`
2. Create sprite: `enemy-boss.png`
3. Load in preload: `this.load.image('enemy-boss', 'assets/sprites/enemy-boss.png')`
4. Add behavior in spawn: 
```typescript
case EnemyType.BOSS:
  enemy.setData('health', 10);
  enemy.setVelocityY(50);
  // Custom boss behavior
  break;
```

### Adding a New Powerup

1. Add to PowerupType enum: `LASER = 'laser'`
2. Create sprite: `powerup-laser.png`
3. Load in preload
4. Add effect in activation:
```typescript
case PowerupType.LASER:
  this.laserActive = true;
  break;
```
5. Implement laser behavior in update

## Customization via Prompt

Users can customize by providing prompts like:

- "Change player health to 5"
- "Add a boss enemy that appears every 5 levels"
- "Make powerups last 15 seconds instead of 10"
- "Add a new 'slow motion' powerup"
- "Increase enemy spawn rate by 50%"

When receiving such prompts:
1. Identify the relevant config parameter or code section
2. Make the requested modification
3. Ensure balance is maintained
4. Test the change

## Documentation to Generate

After implementation, create:

1. **README.md**: Setup, running, controls, features
2. **GAMEPLAY.md**: How to play, tips, strategies
3. **CUSTOMIZATION.md**: How to modify config, add features
4. **API.md**: Public API for embedding game

## Final Notes

- Keep code modular and well-commented
- Use TypeScript types throughout
- Follow Phaser best practices
- Optimize for 60 FPS gameplay
- Test on multiple browsers
- Provide clear error messages
- Make configuration easy to modify
- Document all public APIs

This specification should enable complete implementation of a fully functional vertical shooter game. Follow the implementation order, use the provided patterns, and refer to the detailed documentation for specifics.
