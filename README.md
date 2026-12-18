# 🎮 Agentic Arcade Game Starter

AI-assisted game development specifications for building browser-based arcade games using [Kiro](https://kiro.dev/) and Phaser 3. This repository provides complete specifications that enable Kiro to generate fully functional games from simple natural language prompts.

**Related**: [AI-assisted game production: From static concept to interactive prototype](https://aws.amazon.com/blogs/gametech/ai-assisted-game-production-from-static-concept-to-interactive-prototype/) - Learn about the Agentic Arcade experience at AWS re:Invent 2025.

## About Kiro

[Kiro](https://kiro.dev/) is an agentic IDE that helps you build software through natural conversation with AI. This repository uses Kiro's **steering** feature to guide AI in generating complete game implementations from simple prompts.

### Prerequisites

- [Download and install Kiro](https://kiro.dev/)
- Kiro is available as both an IDE and CLI tool

### What is Steering?

Steering documents (in `.kiro/steering/`) provide structured specifications that guide Kiro's AI to generate consistent, high-quality code. This template includes a complete vertical shooter game specification and optional end-to-end Amazon GameLift Streams deployment steering.

## 🚀 Currently Available: Vertical Shooter

A complete specification for building a vertical scrolling shooter game using Phaser 3 and TypeScript.

**🎯 More game templates coming soon!**

### Optional Amazon GameLift Streams deployment

The additive [GameLift Streams deployment steering](.kiro/steering/agentic-arcade-gamelift-streams-deployment.md) guides Kiro through secure Windows x64 Electron packaging and end-to-end deployment. It first asks whether to reuse or provision the S3 bucket, application, and stream group, then validates, uploads, deploys, and runs a streamed Windows acceptance test. It preserves the original game implementation steering and performs no packaging or AWS writes until you request and confirm them.

## 🎮 What This Creates

A browser-based vertical shooter game featuring:
- 🚀 Player-controlled spaceship with smooth movement
- 👾 Multiple enemy types with varied behaviors
- ⚡ Powerup system (shields, rapid fire, spread shot)
- 📈 Progressive difficulty with level system
- 🏆 Score tracking and health management
- 🎯 Responsive controls and collision detection

## How to Use This Specification

### Setup

1. **Open this folder as a workspace in Kiro**
   - File → Open Folder → Select `sample-agentic-arcade-game-starter`
   - This loads the steering documents automatically

2. **Or reference it explicitly from another workspace**
   - Use `#sample-agentic-arcade-game-starter` in your prompt
   - Example: "Using #sample-agentic-arcade-game-starter create a game"

### One-Shot Prompt Examples

Once the workspace is open, use prompts like:

```
"Create a vertical shooter game with 3 enemy types and shield powerup"
```

```
"Build a vertical shooter with boss battles every 5 levels and spread shot powerup"
```

```
"Make a bullet-hell style vertical shooter with slow-motion powerup and 5 enemy patterns"
```

The steering documents in `.kiro/steering/` will guide Kiro to generate the game and keep the optional deployment path available.

### Customization Prompts

```
"Add a new laser beam powerup that shoots continuous damage"
```

```
"Modify enemy spawn rate to increase every 10 seconds"
```

```
"Change the player ship to have 5 health instead of 3"
```

## Prerequisites

- Node.js 16+ and npm
- Basic understanding of TypeScript
- Web browser with HTML5 Canvas support
- Text editor or IDE

## Project Structure

The specification will guide Kiro to create:

```
vertical-shooter-game/
├── src/
│   ├── index.ts              # Entry point
│   ├── VerticalShooterGame.ts # Main game class
│   ├── VerticalShooterScene.ts # Game scene logic
│   ├── config.ts             # Game configuration
│   └── types.ts              # TypeScript interfaces
├── public/
│   └── assets/
│       ├── sprites/          # Game sprites
│       └── audio/            # Sound effects
├── index.html                # HTML entry (at root for Vite)
├── package.json
├── tsconfig.json
└── README.md
```

## Documentation

- [Requirements](docs/requirements.md) - Functional and non-functional requirements
- [Design](docs/design.md) - Game design and architecture
- [Game Mechanics](docs/game-mechanics.md) - Detailed gameplay mechanics
- [Asset Specifications](docs/asset-specifications.md) - Asset requirements and formats
- [Implementation Guide](docs/implementation-guide.md) - Step-by-step implementation

## Quick Start After Generation

```bash
npm install
npm run dev
```

## Features

### Core Gameplay
- Smooth 60 FPS gameplay
- Keyboard controls (Arrow keys + Spacebar)
- Collision detection and physics
- Score and level progression
- Health system with visual feedback

### Enemy System
- Multiple enemy types with unique behaviors
- Configurable spawn rates and patterns
- Enemy projectiles
- Increasing difficulty

### Powerup System
- Temporary ability enhancements
- Visual indicators for active powerups
- Configurable duration and effects
- Random spawn mechanics

### UI Elements
- Score display
- Level indicator
- Health counter
- Active powerup status
- Game over screen

## Technology Stack

- **Phaser 3**: Game engine
- **TypeScript**: Type-safe development
- **Vite**: Build tool and dev server
- **HTML5 Canvas**: Rendering

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Build Your Own Game

Want to create your own vertical shooter game? The complete specification in this repository enables you to generate a fully functional game using Kiro CLI. Simply open this workspace in Kiro and use natural language prompts to customize and generate your game. The AI-driven workflow demonstrated at Agentic Arcade is available for you to use today—transforming game concepts into playable prototypes in minutes.

See the [blog post](https://aws.amazon.com/blogs/gametech/ai-assisted-game-production-from-static-concept-to-interactive-prototype/) to learn more about how AI can accelerate your game development workflow.

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This library is licensed under the MIT-0 License. See the LICENSE file.
