# Assets Directory

This directory contains all game assets organized by type.

## Directory Structure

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

## Asset Specifications

See [Asset Specifications](../../docs/asset-specifications.md) for detailed requirements for each asset.

## Creating Assets

### Option 1: Use Placeholder Assets

The game will generate simple colored shapes as placeholders if assets are missing.

### Option 2: Create Your Own

Use tools like:
- **Sprites**: Piskel, Aseprite, GIMP
- **Audio**: Bfxr, Audacity, ChipTone

### Option 3: Use Free Resources

Download from:
- OpenGameArt.org
- Kenney.nl
- Freesound.org

## Asset Guidelines

- Keep file sizes small (<100KB per sprite)
- Use PNG format for sprites
- Use WAV or MP3 for audio
- Follow naming conventions (lowercase-with-hyphens)
- Optimize all assets before use

## License

Ensure all assets are properly licensed for your use case. Document asset sources and licenses in your project.
