# Asset Specifications

## Overview

This document specifies all visual and audio assets required for the vertical shooter game. Assets should be optimized for web delivery and follow the specifications below.

## Sprite Specifications

### General Sprite Guidelines

- **Format**: PNG with transparency
- **Color Mode**: RGBA
- **Optimization**: Use tools like TinyPNG or ImageOptim
- **Naming**: lowercase-with-hyphens.png
- **Total Size Target**: <2MB for all sprites

### Player Sprite

**Filename**: `player.png`

**Specifications:**
- Dimensions: 32x32 pixels
- Style: Top-down view of spaceship
- Color scheme: Blue/cyan primary colors
- Features: Clearly visible cockpit/front
- Orientation: Facing upward

**Visual Requirements:**
- Distinct from enemy sprites
- High contrast against dark background
- Recognizable at small size
- Optional: Subtle engine glow at bottom

**Placeholder Creation:**
```
Simple geometric shape:
- Triangle pointing up (player ship)
- Blue fill (#00AAFF)
- White outline (2px)
- Small circle at bottom (engine)
```

### Enemy Sprites

#### Enemy Type 1: Basic

**Filename**: `enemy-basic.png`

**Specifications:**
- Dimensions: 32x32 pixels
- Style: Simple enemy ship
- Color scheme: Red/orange
- Orientation: Facing downward

**Visual Requirements:**
- Clearly hostile appearance
- Different shape from player
- Recognizable as "basic" enemy

**Placeholder:**
```
- Inverted triangle (pointing down)
- Red fill (#FF3333)
- Dark outline
```

#### Enemy Type 2: Zigzag

**Filename**: `enemy-zigzag.png`

**Specifications:**
- Dimensions: 32x32 pixels
- Style: Sleeker enemy ship
- Color scheme: Purple/magenta
- Orientation: Facing downward

**Visual Requirements:**
- Distinct from basic enemy
- Suggests agility/movement
- Wing-like features

**Placeholder:**
```
- Diamond shape
- Purple fill (#AA33FF)
- Wing extensions on sides
```

#### Enemy Type 3: Shooter

**Filename**: `enemy-shooter.png`

**Specifications:**
- Dimensions: 40x40 pixels (larger)
- Style: Heavier enemy ship
- Color scheme: Dark red/brown
- Orientation: Facing downward

**Visual Requirements:**
- Looks more dangerous
- Visible weapon ports
- Bulkier appearance

**Placeholder:**
```
- Pentagon shape
- Dark red fill (#AA0000)
- Two small circles (weapon ports)
```

### Projectile Sprites

#### Player Projectile

**Filename**: `projectile-player.png`

**Specifications:**
- Dimensions: 8x16 pixels
- Style: Energy bolt/laser
- Color scheme: Bright cyan/white
- Orientation: Vertical

**Visual Requirements:**
- Clearly visible
- Distinct from enemy projectiles
- Suggests forward motion

**Placeholder:**
```
- Vertical ellipse
- Cyan fill (#00FFFF)
- White glow effect
```

#### Enemy Projectile

**Filename**: `projectile-enemy.png`

**Specifications:**
- Dimensions: 8x16 pixels
- Style: Energy bolt/laser
- Color scheme: Red/orange
- Orientation: Vertical

**Visual Requirements:**
- Clearly hostile
- Different color from player projectile
- Visible against background

**Placeholder:**
```
- Vertical ellipse
- Red fill (#FF0000)
- Orange glow effect
```

### Powerup Sprites

#### Shield Powerup

**Filename**: `powerup-shield.png`

**Specifications:**
- Dimensions: 24x24 pixels
- Style: Shield icon
- Color scheme: Blue/cyan
- Features: Recognizable shield symbol

**Visual Requirements:**
- Clearly collectible
- Suggests protection
- Distinct from enemies

**Placeholder:**
```
- Hexagon shape
- Blue fill (#0088FF)
- White border
- Small shield icon inside
```

#### Rapid Fire Powerup

**Filename**: `powerup-rapid-fire.png`

**Specifications:**
- Dimensions: 24x24 pixels
- Style: Speed/fire icon
- Color scheme: Orange/yellow
- Features: Suggests rapid action

**Visual Requirements:**
- Clearly collectible
- Suggests speed/power
- Distinct from other powerups

**Placeholder:**
```
- Circle shape
- Orange fill (#FF8800)
- Three small lines (motion)
```

#### Spread Shot Powerup

**Filename**: `powerup-spread.png`

**Specifications:**
- Dimensions: 24x24 pixels
- Style: Multi-directional icon
- Color scheme: Purple/pink
- Features: Suggests multiple shots

**Visual Requirements:**
- Clearly collectible
- Suggests spread pattern
- Distinct from other powerups

**Placeholder:**
```
- Circle shape
- Purple fill (#AA00FF)
- Three arrows pointing outward
```

### Effect Sprites (Optional)

#### Explosion Animation

**Filename**: `explosion-sheet.png`

**Specifications:**
- Dimensions: 128x32 pixels (4 frames of 32x32)
- Style: Explosion sequence
- Color scheme: Orange/yellow/red
- Frames: 4-frame animation

**Visual Requirements:**
- Clear explosion effect
- Smooth animation
- Visible but not overwhelming

#### Shield Effect

**Filename**: `shield-effect.png`

**Specifications:**
- Dimensions: 48x48 pixels
- Style: Transparent shield bubble
- Color scheme: Blue with transparency
- Features: Surrounds player

**Visual Requirements:**
- Semi-transparent
- Clearly indicates protection
- Doesn't obscure player

## Audio Specifications

### General Audio Guidelines

- **Format**: WAV or MP3
- **Sample Rate**: 44.1kHz
- **Bit Depth**: 16-bit
- **Channels**: Mono (stereo for music)
- **Duration**: <2 seconds for SFX
- **Total Size Target**: <1MB for all audio

### Sound Effects

#### Player Shoot

**Filename**: `shoot-player.wav`

**Specifications:**
- Duration: 0.1-0.3 seconds
- Style: Laser/energy weapon
- Pitch: Medium-high
- Volume: Moderate

**Characteristics:**
- Sharp attack
- Quick decay
- Satisfying "pew" sound
- Not harsh or grating

**Placeholder:**
- Use synthesized tone (440Hz)
- Quick fade out
- Slight pitch bend down

#### Enemy Shoot

**Filename**: `shoot-enemy.wav`

**Specifications:**
- Duration: 0.1-0.3 seconds
- Style: Laser/energy weapon
- Pitch: Lower than player
- Volume: Moderate

**Characteristics:**
- Distinct from player shoot
- Slightly menacing
- Clear audio cue

**Placeholder:**
- Use synthesized tone (220Hz)
- Quick fade out
- Slight distortion

#### Explosion

**Filename**: `explosion.wav`

**Specifications:**
- Duration: 0.3-0.5 seconds
- Style: Impact/explosion
- Pitch: Low to mid
- Volume: Loud but not clipping

**Characteristics:**
- Satisfying impact
- Clear destruction sound
- Not too harsh

**Placeholder:**
- White noise burst
- Quick fade out
- Low-pass filter

#### Player Hit

**Filename**: `hit-player.wav`

**Specifications:**
- Duration: 0.2-0.4 seconds
- Style: Impact/damage
- Pitch: Mid
- Volume: Noticeable

**Characteristics:**
- Negative feedback
- Distinct from explosion
- Alerts player to damage

**Placeholder:**
- Descending tone
- Slight distortion
- Quick fade

#### Powerup Collect

**Filename**: `powerup-collect.wav`

**Specifications:**
- Duration: 0.3-0.5 seconds
- Style: Positive chime
- Pitch: High
- Volume: Moderate

**Characteristics:**
- Positive feedback
- Pleasant sound
- Distinct from other SFX

**Placeholder:**
- Ascending arpeggio
- Clean tone
- Gentle fade

#### Level Up

**Filename**: `level-up.wav`

**Specifications:**
- Duration: 0.5-1.0 seconds
- Style: Success fanfare
- Pitch: Rising
- Volume: Moderate

**Characteristics:**
- Celebratory
- Distinct achievement sound
- Not too long

**Placeholder:**
- Major chord arpeggio
- Rising pitch
- Reverb tail

#### Game Over

**Filename**: `game-over.wav`

**Specifications:**
- Duration: 1.0-2.0 seconds
- Style: Defeat sound
- Pitch: Descending
- Volume: Moderate

**Characteristics:**
- Negative but not harsh
- Clear end-of-game signal
- Appropriate length

**Placeholder:**
- Descending minor scale
- Slow tempo
- Fade to silence

### Background Music (Optional)

**Filename**: `background-music.mp3`

**Specifications:**
- Duration: 1-2 minutes (loopable)
- Style: Upbeat electronic/chiptune
- Tempo: 120-140 BPM
- Volume: Quiet (0.3 default)

**Characteristics:**
- Loopable without obvious seam
- Energetic but not distracting
- Retro arcade feel
- Doesn't clash with SFX

## Font Specifications

### Game Font

**Filename**: `game-font.ttf` or use web-safe font

**Specifications:**
- Style: Bold, sans-serif
- Readability: High contrast, clear at small sizes
- Fallback: Arial, Helvetica, sans-serif

**Recommended Fonts:**
- Press Start 2P (retro pixel font)
- Orbitron (futuristic)
- Rajdhani (modern, readable)

**Web Font Loading:**
```css
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');
```

## Asset Organization

### Directory Structure

```
assets/
├── sprites/
│   ├── player.png
│   ├── enemy-basic.png
│   ├── enemy-zigzag.png
│   ├── enemy-shooter.png
│   ├── projectile-player.png
│   ├── projectile-enemy.png
│   ├── powerup-shield.png
│   ├── powerup-rapid-fire.png
│   ├── powerup-spread.png
│   ├── explosion-sheet.png (optional)
│   └── shield-effect.png (optional)
├── audio/
│   ├── shoot-player.wav
│   ├── shoot-enemy.wav
│   ├── explosion.wav
│   ├── hit-player.wav
│   ├── powerup-collect.wav
│   ├── level-up.wav
│   ├── game-over.wav
│   └── background-music.mp3 (optional)
└── fonts/
    └── game-font.ttf (if using custom font)
```

## Asset Loading in Code

### Preload Phase

```typescript
preload() {
  // Sprites
  this.load.image('player', 'assets/sprites/player.png');
  this.load.image('enemy-basic', 'assets/sprites/enemy-basic.png');
  this.load.image('enemy-zigzag', 'assets/sprites/enemy-zigzag.png');
  this.load.image('enemy-shooter', 'assets/sprites/enemy-shooter.png');
  this.load.image('projectile-player', 'assets/sprites/projectile-player.png');
  this.load.image('projectile-enemy', 'assets/sprites/projectile-enemy.png');
  this.load.image('powerup-shield', 'assets/sprites/powerup-shield.png');
  this.load.image('powerup-rapid-fire', 'assets/sprites/powerup-rapid-fire.png');
  this.load.image('powerup-spread', 'assets/sprites/powerup-spread.png');
  
  // Audio
  this.load.audio('shoot-player', 'assets/audio/shoot-player.wav');
  this.load.audio('shoot-enemy', 'assets/audio/shoot-enemy.wav');
  this.load.audio('explosion', 'assets/audio/explosion.wav');
  this.load.audio('hit-player', 'assets/audio/hit-player.wav');
  this.load.audio('powerup-collect', 'assets/audio/powerup-collect.wav');
  this.load.audio('level-up', 'assets/audio/level-up.wav');
  this.load.audio('game-over', 'assets/audio/game-over.wav');
}
```

## Creating Placeholder Assets

### Using Canvas API (Programmatic)

For quick prototyping, generate sprites programmatically:

```typescript
// Create colored rectangle as placeholder
const graphics = this.add.graphics();
graphics.fillStyle(0x00AAFF, 1);
graphics.fillRect(0, 0, 32, 32);
graphics.generateTexture('player', 32, 32);
graphics.destroy();
```

### Using Online Tools

**Sprite Creation:**
- Piskel (piskelapp.com) - Pixel art editor
- Aseprite - Professional pixel art tool
- GIMP - Free image editor

**Audio Creation:**
- Bfxr (bfxr.net) - Retro sound effect generator
- Audacity - Audio editing
- ChipTone - Chiptune sound generator

**Font Resources:**
- Google Fonts (fonts.google.com)
- DaFont (dafont.com)
- FontSquirrel (fontsquirrel.com)

## Asset Optimization

### Image Optimization

**Tools:**
- TinyPNG (tinypng.com)
- ImageOptim (imageoptim.com)
- Squoosh (squoosh.app)

**Target:**
- Reduce file size by 50-70%
- Maintain visual quality
- Use appropriate compression

### Audio Optimization

**Tools:**
- Audacity (normalize, compress)
- Online audio converters
- FFmpeg (command line)

**Target:**
- Mono for SFX (stereo for music)
- 44.1kHz sample rate
- Appropriate bit rate (128kbps for MP3)

## Licensing Considerations

### Asset Sources

**Free Resources:**
- OpenGameArt.org
- Kenney.nl (CC0 assets)
- Freesound.org (audio)
- Google Fonts (fonts)

**License Requirements:**
- Ensure commercial use allowed
- Check attribution requirements
- Document asset sources
- Include licenses in project

### Creating Original Assets

**Benefits:**
- No licensing concerns
- Perfect fit for game style
- Unique visual identity
- Full control over modifications

**Considerations:**
- Time investment
- Skill requirements
- Consistency across assets
- Professional quality
