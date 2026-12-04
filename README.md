# The Crusaders

A 2D parkour platformer built with Python and Pygame.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Demo](#demo)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Credits](#credits)

## Overview

The Crusaders is a desktop 2D platformer created as an Algorithm and Programming final project. The game challenges players to complete four stages by moving through platform layouts, collecting coins, avoiding guards and lava, and reaching the exit door. It uses Pygame for rendering, input handling, sprite animation, and sound playback.

## Key Features

- **4 playable stages** - Sequential levels (`level_1` through `level_4`) with increasing challenge.
- **2 playable characters** - Character selection screen with separate animation sets (`character1/`, `character2/`).
- **Platformer movement** - Run, jump, fall, and ground-collision behavior implemented in the `Player` class.
- **Hazards and enemies** - Lava tiles, patrolling guard enemies, and a death/retry flow.
- **Collectibles and progression** - Coin pickups and door-based stage completion.
- **Game screens** - Main menu, quit confirmation, character selection, gameplay, death screen, and game-finished screen.
- **Audio and visual assets** - Jump/death sound effects, sprite animations, background art, and Minecraftia font.

## Demo

![The Crusaders logo](gamelogo.png)

> No gameplay GIF/video is bundled in the repository. For a recorded demo, see the [Video Demo](https://drive.google.com/file/d/1-AiJmkCJfiFwPyTo5fMuyLmepKCyMCrU/view?usp=sharing).

## Getting Started

### Prerequisites

- Python 3.x
- `pip`
- A desktop environment capable of running a Pygame window

### Installation

1. Clone or download this repository.
2. Change into the project directory.
3. Install Pygame:

```bash
pip install pygame
```

### Configuration

No environment variables or external configuration files are required. Game settings are defined in `main.py`, including:

| Setting       |     Value | Location  |
| ------------- | --------: | --------- |
| Window width  |     `850` | `main.py` |
| Window height |     `500` | `main.py` |
| FPS           |      `60` | `main.py` |
| Tile size     | `30 x 30` | `main.py` |

## Usage

Run the game from the repository root:

```bash
python main.py
```

### Controls

| Input        | Action                           |
| ------------ | -------------------------------- |
| `A`          | Move left                        |
| `D`          | Move right                       |
| `W`          | Jump                             |
| Mouse click  | Select menu buttons / UI actions |
| Window close | Exit the game                    |

### Gameplay Flow

1. Launch the game and select **Play** from the main menu.
2. Choose a character.
3. Complete each stage by navigating platforms, collecting coins, avoiding hazards, and reaching the door.
4. On death, use the retry flow to replay the level.

## Project Structure

```text
.
├── main.py                         # Main game entry point and all game logic
├── README.md                       # Project documentation
├── character1/                     # Character 1 sprites
│   ├── idle/                       # Idle animation frames
│   ├── run/                        # Run animation frames
│   ├── jump/                       # Jump animation frames
│   └── fall/                       # Fall animation frames
├── character2/                     # Character 2 sprites
│   ├── idle/
│   ├── run/
│   ├── jump/
│   └── fall/
├── Report/                         # Project report and design diagrams
│   ├── ACTIVITY DIAGRAM.drawio.png
│   ├── class_diagram.png
│   ├── use_case_diagram.png
│   └── FINAL PROJECT REPORT (1).pdf
├── *.png / *.jpg                   # UI, background, tile, enemy, and object sprites
├── jump.mp3 / death.mp3            # Sound effects
└── Minecraftia-Regular.ttf         # Font used by game UI/text
```

## Testing

No automated tests or linting configuration are included in this repository.

To manually verify the project:

```bash
python main.py
```

Optional syntax check:

```bash
python -m py_compile main.py
```

## Resources

- **Report:** [Final Project Report (Google Docs)](https://docs.google.com/document/d/1vGvwiqkQlM5Pc7ATYYd96R0VpCFjec-r8LCV_66MxEk)
- **Demo:** [Video Demo (Google Drive)](https://drive.google.com/file/d/1-AiJmkCJfiFwPyTo5fMuyLmepKCyMCrU/view?usp=sharing)
