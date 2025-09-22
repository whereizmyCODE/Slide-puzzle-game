# Slide Puzzle Game

A classic 15-puzzle sliding puzzle game built with Python and Pygame. Challenge yourself to arrange the numbered tiles in order by sliding them into the empty space!

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Pygame](https://img.shields.io/badge/Pygame-2.x-green.svg)

## Game Features

- **Classic 15-Puzzle**: 4×4 grid with numbered tiles (1-15) and one blank space
- **Smooth Animations**: Fluid sliding animations for better visual experience
- **Multiple Controls**: 
  - Mouse clicks on adjacent tiles
  - Arrow keys (↑↓←→)
  - WASD keys for movement
- **Game Controls**:
  - **Reset**: Undo all moves and return to current puzzle state
  - **New Game**: Generate a new randomized puzzle
  - **Solve**: Automatically solve the current puzzle
- **Visual Feedback**: Clear game state indicators and messages

## Quick Start

### Prerequisites

- Python 3.x
- Pygame library

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/whereizmyCODE/Slide-puzzle-game.git
   cd Slide-puzzle-game
   ```

2. **Install Pygame**
   ```bash
   pip install pygame
   ```

3. **Run the game**
   ```bash
   python "puzzle game.py"
   ```

## How to Play

1. **Objective**: Arrange the numbered tiles in order from 1 to 15, with the empty space in the bottom-right corner.

2. **Moving Tiles**: 
   - Click on any tile adjacent to the empty space to slide it
   - Use arrow keys or WASD to move tiles
   - Only tiles next to the empty space can be moved

3. **Game Controls**:
   - **ESC**: Exit the game
   - **Reset**: Undo all your moves
   - **New Game**: Start with a new randomized puzzle
   - **Solve**: Watch the puzzle solve itself automatically

## Technical Details

### Architecture
- **Language**: Python 3.x
- **Graphics**: Pygame
- **Game Logic**: Object-oriented design with modular functions
- **Animation**: Frame-based sliding animations

### Key Components
- `main()`: Main game loop and event handling
- `start_playing()`: Initialize solved board state
- `generateNewPuzzle()`: Create randomized puzzle
- `sliding_animation()`: Handle smooth tile movements
- `drawBoard()`: Render game graphics and UI

### File Structure
```
puzzle-game/
├── puzzle game.py    # Main game file
├── README.md         # This file
└── requirements.txt  # Dependencies (to be added)
```

## Controls Reference

| Action | Mouse | Keyboard |
|--------|-------|----------|
| Move Up | Click tile below empty space | ↑ or W |
| Move Down | Click tile above empty space | ↓ or S |
| Move Left | Click tile right of empty space | ← or A |
| Move Right | Click tile left of empty space | → or D |
| Reset | Click Reset button | - |
| New Game | Click New Game button | - |
| Solve | Click Solve button | - |
| Exit | - | ESC |

## Development

### Running from Source
```bash
# Install development dependencies
pip install pygame

# Run the game
python "puzzle game.py"
```

### Code Structure
The game is built with a modular approach:
- **Game State Management**: Board representation and move validation
- **User Interface**: Pygame-based graphics and input handling
- **Animation System**: Smooth sliding effects
- **Game Logic**: Puzzle generation and solving algorithms

## Known Issues

- Font loading may fail on some systems (uses `freesansbold.ttf`)
- Color definitions have some naming inconsistencies
- Global variables could be better organized

## Future Enhancements

- [ ] Add move counter and timer
- [ ] Implement different difficulty levels (3×3, 5×5)
- [ ] Add sound effects
- [ ] High score tracking
- [ ] Better color scheme and themes
- [ ] Mobile-friendly version
- [ ] Multiplayer mode

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Author

**whereizmyCODE**
- GitHub: [whereizmyCODE](https://github.com/whereizmyCODE)

## Acknowledgments

- Built with [Pygame](https://www.pygame.org/)
- Inspired by the classic 15-puzzle game
- Thanks to the Python community for excellent documentation

## 📊 Project Status

![GitHub last commit](https://img.shields.io/github/last-commit/whereizmyCODE/Slide-puzzle-game)
![GitHub issues](https://img.shields.io/github/issues/whereizmyCODE/Slide-puzzle-game)
![GitHub pull requests](https://img.shields.io/github/issues-pr/whereizmyCODE/Slide-puzzle-game)

---
 **Star this repository if you found it helpful!**

 **Enjoy playing the Slide Puzzle Game!**
