# Implementation Guide

## Overview

This guide provides step-by-step instructions for implementing the vertical shooter game using Phaser 3 and TypeScript. Follow these steps in order for best results.

## Prerequisites

### Required Knowledge
- TypeScript basics
- ES6+ JavaScript features
- Basic understanding of game loops
- Familiarity with npm/package managers

### Development Environment
- Node.js 16+ installed
- npm or yarn package manager
- Code editor (VS Code recommended)
- Modern web browser

## Project Setup

### Step 1: Initialize Project

Create project structure:
```
vertical-shooter-game/
├── src/
├── public/
│   └── assets/
│       ├── sprites/
│       └── audio/
├── index.html          # Vite entry — must be at the project root
├── package.json
├── tsconfig.json
└── README.md
```

### Step 2: Install Dependencies

**package.json:**
```json
{
  "name": "vertical-shooter-game",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "phaser": "^3.70.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vite": "^5.0.0"
  }
}
```

Install packages:
```bash
npm install
```

### Step 3: Configure TypeScript

**tsconfig.json:**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM"],
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

### Step 4: Create HTML Entry Point

**index.html** (at project root):
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vertical Shooter</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background-color: #000;
    }
    canvas {
      display: block;
    }
  </style>
</head>
<body>
  <div id="game-container"></div>
  <script type="module" src="/src/index.ts"></script>
</body>
</html>
```

## Implementation Steps

### Phase 1: Core Structure

#### Step 1: Define Types and Interfaces

**src/types.ts:**

Define TypeScript interfaces:
- `VerticalShooterConfig` - Game configuration
- `LoadedAssets` - Asset references
- `PowerupType` - Enum for powerup types
- `EnemyType` - Enum for enemy types

Key interfaces to include:
```typescript
interface VerticalShooterConfig {
  width: number;
  height: number;
  backgroundColor: string;
  playerSpeed: number;
  playerFireRate: number;
  playerHealth: number;
  enemySpawnRate: number;
  enemySpeed: number;
  enemiesPerLevel: number;
  powerupSpawnChance: number;
  powerupDuration: number;
  levelSpeedIncrease: number;
  levelSpawnIncrease: number;
}

enum PowerupType {
  SHIELD = 'shield',
  RAPID_FIRE = 'rapid-fire',
  SPREAD_SHOT = 'spread-shot'
}

enum EnemyType {
  BASIC = 'basic',
  ZIGZAG = 'zigzag',
  SHOOTER = 'shooter'
}
```

#### Step 2: Create Configuration

**src/config.ts:**

Export default configuration:
```typescript
export const DEFAULT_CONFIG: VerticalShooterConfig = {
  width: 800,
  height: 600,
  backgroundColor: '#000033',
  playerSpeed: 300,
  playerFireRate: 250,
  playerHealth: 3,
  enemySpawnRate: 2000,
  enemySpeed: 100,
  enemiesPerLevel: 10,
  powerupSpawnChance: 0.1,
  powerupDuration: 10000,
  levelSpeedIncrease: 10,
  levelSpawnIncrease: 100
};

export { PowerupType, EnemyType };
export type { VerticalShooterConfig };
```

#### Step 3: Create Main Game Class

**src/VerticalShooterGame.ts:**

Implement Phaser game initialization:
- Extend or configure Phaser.Game
- Accept configuration and callbacks
- Register VerticalShooterScene
- Handle game lifecycle

Key responsibilities:
- Initialize Phaser with config
- Set up game container
- Register scenes
- Handle game over callback

#### Step 4: Create Game Scene

**src/VerticalShooterScene.ts:**

Implement Phaser.Scene with lifecycle methods:

**Constructor:**
- Call super() with scene key
- Initialize class properties

**init(data):**
- Receive config and callbacks
- Reset game state variables
- Store configuration

**preload():**
- Load all sprite assets
- Load all audio assets
- Show loading progress (optional)

**create():**
- Set up physics world
- Create player sprite
- Initialize groups (enemies, projectiles, powerups)
- Set up collision handlers
- Create UI text elements
- Set up input handlers
- Initialize game state

**update(time, delta):**
- Handle player input
- Update player position
- Spawn enemies based on timer
- Spawn powerups randomly
- Update projectiles
- Check powerup expiration
- Update UI elements
- Check game over condition

### Phase 2: Player Implementation

#### Step 5: Player Setup

In `create()` method:
- Create player sprite at bottom center
- Enable physics on player
- Set collision bounds
- Configure player properties

#### Step 6: Player Movement

In `update()` method:
- Check cursor key states
- Apply velocity based on input
- Clamp player position to bounds
- Handle diagonal movement

#### Step 7: Player Shooting

In `update()` method:
- Check spacebar state
- Check fire rate cooldown
- Create projectile sprite
- Set projectile velocity
- Play shoot sound

### Phase 3: Enemy Implementation

#### Step 8: Enemy Spawning

In `update()` method:
- Check spawn timer
- Select random enemy type
- Create enemy sprite at top
- Set enemy velocity based on type
- Add to enemies group

#### Step 9: Enemy Behaviors

Implement movement patterns:
- **Basic**: Straight down movement
- **Zigzag**: Sine wave horizontal movement
- **Shooter**: Fire projectiles periodically

#### Step 10: Enemy Projectiles

For shooter enemies:
- Calculate angle to player
- Create projectile sprite
- Set velocity toward player
- Add to enemy projectiles group

### Phase 4: Collision System

#### Step 11: Set Up Collisions

In `create()` method:
- Player vs Enemies
- Player vs Enemy Projectiles
- Player vs Powerups
- Player Projectiles vs Enemies

#### Step 12: Collision Handlers

Implement callback functions:
- **handlePlayerEnemyCollision**: Damage player, destroy enemy
- **handlePlayerProjectileCollision**: Damage player, destroy projectile
- **handlePowerupCollection**: Activate powerup, destroy powerup sprite
- **handleProjectileEnemyCollision**: Damage enemy, destroy projectile, award points

### Phase 5: Powerup System

#### Step 13: Powerup Spawning

In enemy destruction handler:
- Random chance to spawn powerup
- Create powerup sprite at enemy position
- Set downward velocity
- Add to powerups group

#### Step 14: Powerup Activation

In powerup collection handler:
- Store powerup type
- Record activation time
- Apply powerup effects
- Update UI indicator

#### Step 15: Powerup Effects

Implement each powerup:
- **Shield**: Set invincibility flag, add visual effect
- **Rapid Fire**: Reduce fire rate cooldown
- **Spread Shot**: Modify shooting to fire 3 projectiles

#### Step 16: Powerup Expiration

In `update()` method:
- Check if powerup active
- Compare current time to end time
- Remove effects when expired
- Clear UI indicator

### Phase 6: UI and Feedback

#### Step 17: Create UI Elements

In `create()` method:
- Score text (top-left)
- Level text (top-center)
- Health text (top-right)
- Powerup status text (bottom)

#### Step 18: Update UI

In `update()` method:
- Update score display
- Update level display
- Update health display (hearts or numbers)
- Update powerup timer

#### Step 19: Visual Feedback

Add effects for:
- Player hit: Flash sprite, play sound
- Enemy destroyed: Explosion effect, play sound
- Powerup collected: Play sound, show effect
- Level up: Display message, play sound

### Phase 7: Game States

#### Step 20: Level Progression

In enemy destruction handler:
- Increment enemies destroyed counter
- Check if level threshold reached
- Increase level
- Scale difficulty parameters
- Display level up message

#### Step 21: Game Over

When health reaches zero:
- Stop physics
- Display game over screen
- Show final score and level
- Call onGameOver callback
- Wait for restart input

#### Step 22: Game Restart

On restart input:
- Reset all game state
- Clear all sprites
- Restart scene
- Begin new game

### Phase 8: Audio Integration

#### Step 23: Load Audio

In `preload()` method:
- Load all sound effects
- Load background music (optional)

#### Step 24: Play Sounds

Add sound playback to:
- Player shooting
- Enemy shooting
- Explosions
- Player hit
- Powerup collection
- Level up
- Game over

### Phase 9: Polish and Optimization

#### Step 25: Object Pooling

Optimize sprite creation:
- Reuse projectile sprites
- Reuse enemy sprites
- Reduce garbage collection

#### Step 26: Performance Optimization

- Limit maximum active entities
- Destroy off-screen objects
- Disable physics on destroyed objects
- Use sprite sheets for animations

#### Step 27: Visual Polish

Add enhancements:
- Particle effects for explosions
- Screen shake on player hit
- Smooth camera movements
- Background stars (optional)

### Phase 10: Testing and Balancing

#### Step 28: Playtest

Test all features:
- Player movement and shooting
- Enemy spawning and behavior
- Collision detection
- Powerup system
- Level progression
- Game over and restart

#### Step 29: Balance Tuning

Adjust parameters:
- Enemy spawn rates
- Enemy speeds
- Powerup frequency
- Difficulty scaling
- Score values

#### Step 30: Bug Fixes

Address issues:
- Collision edge cases
- UI display bugs
- Audio playback issues
- Performance problems

## Entry Point

### Step 31: Create Index File

**src/index.ts:**

Export game class and start game:
```typescript
import VerticalShooterGame from './VerticalShooterGame';
import { DEFAULT_CONFIG } from './config';

// Create game instance
const game = new VerticalShooterGame({
  config: DEFAULT_CONFIG,
  containerId: 'game-container',
  onGameOver: (score: number, level: number) => {
    console.log(`Game Over! Score: ${score}, Level: ${level}`);
  }
});

// Export for external use
export default VerticalShooterGame;
export { DEFAULT_CONFIG, PowerupType } from './config';
export type { VerticalShooterConfig } from './config';
```

## Running the Game

### Development Mode

```bash
npm run dev
```

Opens development server at http://localhost:5173

### Production Build

```bash
npm run build
```

Creates optimized build in `dist/` directory

### Preview Production Build

```bash
npm run preview
```

## Common Patterns

### Creating Sprites

```typescript
const sprite = this.physics.add.sprite(x, y, 'sprite-key');
sprite.setCollideWorldBounds(true);
```

### Creating Groups

```typescript
this.enemies = this.physics.add.group();
```

### Setting Up Collisions

```typescript
this.physics.add.overlap(
  groupA,
  groupB,
  callbackFunction,
  undefined,
  this
);
```

### Playing Sounds

```typescript
this.sound.play('sound-key', { volume: 0.5 });
```

### Creating Text

```typescript
this.scoreText = this.add.text(16, 16, 'Score: 0', {
  fontSize: '24px',
  color: '#ffffff',
  fontFamily: 'Arial'
});
```

## Debugging Tips

### Enable Debug Mode

```typescript
physics: {
  default: 'arcade',
  arcade: {
    debug: true // Shows collision bounds
  }
}
```

### Console Logging

Add strategic console.logs:
- Enemy spawn events
- Collision events
- Score updates
- Level changes

### Browser DevTools

Use browser tools:
- Console for errors
- Network tab for asset loading
- Performance tab for FPS

## Extension Points

### Adding New Enemy Types

1. Add to EnemyType enum
2. Create sprite asset
3. Implement behavior in update loop
4. Add to spawn selection logic

### Adding New Powerups

1. Add to PowerupType enum
2. Create sprite asset
3. Implement effect in activation handler
4. Add expiration logic

### Adding Boss Battles

1. Create boss sprite and behavior
2. Trigger at specific levels
3. Implement boss health system
4. Add boss-specific attacks

### Adding Difficulty Modes

1. Create difficulty config presets
2. Add difficulty selection UI
3. Scale parameters based on mode
4. Store difficulty in game state

## Best Practices

### Code Organization

- Keep scene methods focused
- Extract complex logic to helper functions
- Use constants for magic numbers
- Comment non-obvious code

### Performance

- Limit active entities
- Use object pooling
- Destroy off-screen objects
- Optimize collision checks

### Maintainability

- Use TypeScript types
- Follow consistent naming
- Keep configuration separate
- Document public APIs

### User Experience

- Provide clear feedback
- Balance difficulty curve
- Test on target browsers
- Optimize asset loading

## Troubleshooting

### Assets Not Loading

- Check file paths
- Verify asset files exist
- Check browser console for errors
- Ensure correct file extensions

### Physics Not Working

- Verify physics enabled on sprites
- Check collision group setup
- Ensure world bounds set
- Debug collision bounds visually

### Performance Issues

- Reduce active entities
- Optimize sprite creation
- Check for memory leaks
- Profile with browser tools

### Input Not Responding

- Verify keyboard setup in create()
- Check input polling in update()
- Ensure scene is active
- Test in different browsers

## Next Steps

After basic implementation:
1. Add more enemy types
2. Implement boss battles
3. Add particle effects
4. Create multiple levels
5. Add high score system
6. Implement difficulty modes
7. Add achievements
8. Create tutorial mode
