# Design Specification

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────┐
│         Browser Environment             │
│  ┌───────────────────────────────────┐  │
│  │    VerticalShooterGame (Main)     │  │
│  │  - Initialize Phaser              │  │
│  │  - Configure game settings        │  │
│  │  - Handle game lifecycle          │  │
│  └───────────────┬───────────────────┘  │
│                  │                       │
│  ┌───────────────▼───────────────────┐  │
│  │    VerticalShooterScene           │  │
│  │  - Game loop logic                │  │
│  │  - Entity management              │  │
│  │  - Collision detection            │  │
│  │  - Input handling                 │  │
│  │  - UI rendering                   │  │
│  └───────────────┬───────────────────┘  │
│                  │                       │
│  ┌───────────────▼───────────────────┐  │
│  │    Phaser 3 Engine                │  │
│  │  - Physics system                 │  │
│  │  - Sprite rendering               │  │
│  │  - Asset loading                  │  │
│  │  - Input system                   │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

## Game Loop Design

### Phaser Scene Lifecycle

1. **init()**: Initialize scene data
   - Receive configuration
   - Set up callbacks
   - Reset game state

2. **preload()**: Load assets
   - Load sprites
   - Load audio files
   - Load fonts
   - Show loading progress

3. **create()**: Set up game objects
   - Create player sprite
   - Initialize groups (enemies, projectiles, powerups)
   - Set up physics
   - Configure collisions
   - Create UI elements
   - Set up input handlers

4. **update(time, delta)**: Game loop
   - Handle player input
   - Update player position
   - Spawn enemies
   - Spawn powerups
   - Update projectiles
   - Check collisions
   - Update UI
   - Check game over conditions
   - Handle powerup timers

## State Management

### Game State

```typescript
{
  score: number;           // Current score
  level: number;           // Current level
  health: number;          // Player health
  enemiesDestroyed: number; // Total enemies killed
  activePowerup: PowerupType | null; // Current powerup
  powerupEndTime: number;  // When powerup expires
  lastFireTime: number;    // Last projectile fired
  lastEnemySpawnTime: number; // Last enemy spawned
}
```

### State Transitions

```
[Start] → [Playing] → [Game Over]
           ↓     ↑
           └─────┘
          (Level Up)
```

## Entity System

### Player Entity
- **Type**: Arcade Physics Sprite
- **Properties**:
  - Position (x, y)
  - Velocity (vx, vy)
  - Health
  - Fire rate
  - Movement speed
- **Behaviors**:
  - Move based on input
  - Fire projectiles
  - Collect powerups
  - Take damage

### Enemy Entity
- **Type**: Arcade Physics Sprite
- **Properties**:
  - Position (x, y)
  - Velocity (vx, vy)
  - Health
  - Enemy type
  - Point value
- **Behaviors**:
  - Move downward
  - Fire projectiles (some types)
  - Award points on death
  - Damage player on collision

### Projectile Entity
- **Type**: Arcade Physics Sprite
- **Properties**:
  - Position (x, y)
  - Velocity (vx, vy)
  - Owner (player/enemy)
  - Damage value
- **Behaviors**:
  - Move in direction
  - Destroy on collision
  - Destroy when off-screen

### Powerup Entity
- **Type**: Arcade Physics Sprite
- **Properties**:
  - Position (x, y)
  - Velocity (vx, vy)
  - Powerup type
  - Duration
- **Behaviors**:
  - Fall downward
  - Activate on player collision
  - Destroy when collected or off-screen

## Physics System

### Collision Groups

```
Player ←→ Enemies (damage player)
Player ←→ Enemy Projectiles (damage player)
Player ←→ Powerups (collect)
Player Projectiles ←→ Enemies (damage enemy)
```

### Physics Configuration

- **Gravity**: None (space environment)
- **Bounds**: Game screen dimensions
- **Collision Detection**: Arcade Physics (AABB)
- **Velocity**: Pixel-based movement

## Input System

### Keyboard Mapping

```
Arrow Up    → Move player up
Arrow Down  → Move player down
Arrow Left  → Move player left
Arrow Right → Move player right
Spacebar    → Fire projectile
```

### Input Handling Strategy

- Poll keyboard state in update loop
- Apply velocity to player sprite
- Enforce fire rate cooldown
- Clamp player position to bounds

## Rendering System

### Layer Order (back to front)

1. Background (if any)
2. Powerups
3. Enemy projectiles
4. Player projectiles
5. Enemies
6. Player
7. UI elements (text)

### UI Layout

```
┌─────────────────────────────────────┐
│ Score: 1000    Level: 3    HP: ❤❤❤ │
│                                     │
│                                     │
│              [Player]               │
│                                     │
│         [Enemy] [Enemy]             │
│                                     │
│              [Powerup]              │
│                                     │
│ Powerup: SHIELD (5s)                │
└─────────────────────────────────────┘
```

## Configuration System

### Configuration Structure

```typescript
interface VerticalShooterConfig {
  // Game settings
  width: number;
  height: number;
  backgroundColor: string;
  
  // Player settings
  playerSpeed: number;
  playerFireRate: number;
  playerHealth: number;
  
  // Enemy settings
  enemySpawnRate: number;
  enemySpeed: number;
  enemiesPerLevel: number;
  
  // Powerup settings
  powerupSpawnChance: number;
  powerupDuration: number;
  
  // Difficulty scaling
  levelSpeedIncrease: number;
  levelSpawnIncrease: number;
}
```

### Default Configuration

Provide sensible defaults that create balanced gameplay:
- Player speed: Fast enough to dodge
- Fire rate: Satisfying but not overpowered
- Enemy spawn rate: Challenging but fair
- Powerup frequency: Rare enough to be special

## Asset Management

### Asset Loading Strategy

1. Load all assets in preload phase
2. Use asset keys for reference
3. Cache loaded assets
4. Handle missing assets gracefully

### Asset Organization

Assets live under `public/` so Vite serves them at `/assets/...` in both dev and
production. Filenames below are canonical — see
[Asset Specifications](asset-specifications.md) for per-asset detail.

```
public/assets/
├── sprites/
│   ├── player.png
│   ├── enemy-basic.png
│   ├── enemy-zigzag.png
│   ├── enemy-shooter.png
│   ├── projectile-player.png
│   ├── projectile-enemy.png
│   ├── powerup-shield.png
│   ├── powerup-rapid-fire.png
│   └── powerup-spread.png
└── audio/
    ├── shoot-player.wav
    ├── shoot-enemy.wav
    ├── explosion.wav
    ├── hit-player.wav
    ├── powerup-collect.wav
    ├── level-up.wav
    └── game-over.wav
```

## Powerup System Design

### Powerup Types

1. **Shield**: Temporary invincibility
2. **Rapid Fire**: Increased fire rate
3. **Spread Shot**: Fire multiple projectiles

### Powerup Lifecycle

```
[Spawn] → [Fall] → [Collect] → [Activate] → [Expire]
            ↓
        [Off-screen]
```

### Powerup Effects

Each powerup modifies game state temporarily:
- Store original values
- Apply powerup modifications
- Restore original values on expiration

## Enemy System Design

### Enemy Types

1. **Basic**: Moves straight down
2. **Zigzag**: Moves in zigzag pattern
3. **Shooter**: Fires projectiles at player

### Enemy Spawning

- Random X position at top of screen
- Configurable spawn interval
- Spawn rate increases with level
- Random enemy type selection

### Enemy Behavior Patterns

```typescript
// Basic: Straight down
velocity.y = enemySpeed;

// Zigzag: Sine wave movement
velocity.x = Math.sin(time) * speed;
velocity.y = enemySpeed;

// Shooter: Fire at intervals
if (time - lastFireTime > fireInterval) {
  fireProjectile();
}
```

## Scoring System Design

### Point Values

- Basic enemy: 10 points
- Zigzag enemy: 20 points
- Shooter enemy: 30 points

### Score Multipliers

- Consecutive kills: +10% per kill (max 2x)
- Active powerup: +50%
- Higher levels: +level * 5 points

## Level Progression Design

### Level Advancement

- Destroy N enemies to advance (configurable)
- Display level up message
- Increase difficulty parameters
- Reset enemy counter

### Difficulty Scaling

```typescript
enemySpawnRate = baseSpawnRate - (level * spawnIncrease);
enemySpeed = baseSpeed + (level * speedIncrease);
```

## Error Handling

### Asset Loading Errors
- Log missing assets
- Use placeholder graphics
- Continue game execution

### Runtime Errors
- Catch and log errors
- Prevent game crash
- Display error message to user

## Performance Optimization

### Object Pooling
- Reuse projectile sprites
- Reuse enemy sprites
- Limit maximum active entities

### Collision Optimization
- Use Phaser's built-in collision detection
- Disable physics on destroyed objects
- Remove off-screen entities

### Rendering Optimization
- Use sprite sheets for animations
- Minimize draw calls
- Cull off-screen objects
