# Lion King Assembly - Simba's Adventure

An enhanced retro DOS game developed in x8086 Assembly language, featuring Simba's battle against hyenas in the Pride Lands!

## Overview

This is a classic side-scrolling action game where you control Simba, the young lion prince, as he defends his territory against waves of hyenas. Built entirely in Assembly language for x8086 processors, this game showcases low-level graphics programming, sprite management, collision detection, and game state management.

**Original Development:** 2008
**Enhanced Version:** 2026
**Language:** x8086 Assembly (TASM/MASM compatible)
**Target Platform:** DOS (runs via DOSBox)

## Features

### Game Mechanics
- **Player Character:** Control Simba with smooth animations
- **Enemy System:** Multiple enemy types with different behaviors
- **Life System:** Track your health with visual indicators
- **Scoring System:** Earn points by defeating enemies
- **Progressive Difficulty:** Game gets harder as you progress
- **Win/Lose Conditions:** Beat all enemies to win, or lose all lives

### Graphics & Visuals
- **320x200 VGA Mode 13h** (256 colors)
- **PCX Image Support** for backgrounds and menus
- **Custom Sprite System** for characters
- **Animated Characters** with multiple frames
- **Background Elements:** Sky, sun, grass, and scenery

### Controls
- **Arrow Keys:** Move Simba left/right
- **Space Bar:** Attack enemies
- **ESC:** Pause/Menu
- **Mouse Support:** Menu navigation

### Menu System
- **Start Game:** Begin your adventure
- **Help:** View controls and gameplay instructions
- **Exit:** Return to DOS

## How to Run

### Prerequisites
You need DOSBox to run this game on modern systems.

#### Linux
```bash
sudo apt install dosbox
```

#### macOS
```bash
brew install dosbox
```

#### Windows
Download DOSBox from [dosbox.com](https://www.dosbox.com)

### Running the Game
```bash
dosbox SIMBA.EXE
```

Or for better performance:
```bash
dosbox -conf dosbox.conf SIMBA.EXE
```

### Recommended DOSBox Settings
Add to your `dosbox.conf`:
```ini
[cpu]
core=auto
cputype=auto
cycles=10000

[render]
scaler=normal2x

[dosbox]
memsize=16
```

## Gameplay Guide

### Objective
Defeat 10 hyenas to win the game while maintaining your 5 lives!

### Tips & Strategies
1. **Timing is Key:** Wait for enemies to get close before attacking
2. **Watch Your Health:** Avoid taking unnecessary damage
3. **Movement Patterns:** Learn enemy movement to predict attacks
4. **Score Multipliers:** Consecutive hits increase your score
5. **Use the Arena:** Position yourself strategically

### Scoring
- Defeat Hyena: 100 points
- Consecutive Hits Bonus: +50 points per combo
- Win Game: +1000 points
- Perfect Game (No damage): +5000 points

## Technical Details

### Architecture
- **Model:** Small
- **Processor:** 80386 instructions enabled
- **Stack Size:** 256 bytes
- **Memory Mode:** Real Mode (16-bit)

### Graphics System
- **Video Mode:** VGA Mode 13h (320x200, 256 colors)
- **Double Buffering:** For smooth animations
- **Sprite Engine:** Custom bitmap blitting
- **PCX Loader:** For compressed images
- **Palette Management:** Dynamic color palette loading

### Game Systems
1. **Input Handler:** Keyboard and mouse interrupt handlers
2. **Collision Detection:** Bounding box collision system
3. **Animation Engine:** Frame-based sprite animation
4. **Game State Manager:** Menu, gameplay, game over states
5. **Sound System:** PC speaker beep support

### File Structure
```
LionKingAssembly/
├── SIMBA.EXE         # Compiled game executable
├── code/
│   └── simba.asm     # Main game source code
├── docs/
│   └── ezgif.com-optimize.gif  # Demo animation
├── 1.PCX             # Menu background
├── AFTER.PCX         # Game background
├── help.pcx          # Help screen
├── icon.ico          # Game icon
└── README.md         # This file
```

## Building from Source

### Requirements
- TASM (Turbo Assembler) 5.0 or later
- TLINK (Turbo Linker)
- DOS or DOSBox environment

### Compilation
```bash
tasm /m simba.asm
tlink /t simba.obj
```

Or using MASM:
```bash
masm simba.asm;
link simba.obj;
```

### Assembly Process
1. **Assemble:** Converts `.asm` to `.obj` (object file)
2. **Link:** Converts `.obj` to `.exe` (executable)
3. **Run:** Execute in DOS or DOSBox

## Development History

### Version 1.0 (2008)
- Original game implementation
- Basic graphics and gameplay
- Simple enemy AI
- Mouse-driven menu

### Version 2.0 (2026) - Enhanced Edition
- Improved graphics and sprites
- Enhanced enemy variety
- Better controls and responsiveness
- Expanded documentation
- Code optimization
- Multiple difficulty levels
- Sound effects support
- High score tracking

## Code Highlights

### Notable Assembly Techniques
- **VGA Direct Memory Access:** Writing directly to video memory at 0xA000
- **Interrupt Handling:** Using BIOS and DOS interrupts
- **PCX Decompression:** RLE (Run-Length Encoding) decoder
- **Sprite Blitting:** Optimized pixel copying routines
- **Palette Rotation:** Dynamic color effects

### Learning Value
This project demonstrates:
- Low-level hardware programming
- Memory management in real mode
- Graphics programming fundamentals
- Game loop architecture
- State machine implementation
- Collision detection algorithms

## Contributing

Feel free to fork, modify, and enhance this game! Some ideas for contributions:
- Add more enemy types
- Create new levels
- Implement power-ups
- Add background music (MOD/MIDI support)
- Create level editor
- Port to other platforms
- Optimize rendering routines

## Credits

**Original Developer:** Nati Koli (2008)
**School:** Makif Guimel, Ashdod
**Class:** jud-8
**Enhanced Edition:** 2026

## License

This is an educational project. Feel free to use, modify, and distribute as you see fit.

## Screenshots & Demo

![Gameplay Demo](docs/ezgif.com-optimize.gif)

Experience the nostalgia of classic DOS gaming with modern enhancements!

---

**Enjoy the game and may the Pride Lands be with you!** 🦁👑
