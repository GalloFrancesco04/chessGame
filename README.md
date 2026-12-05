# Chess Game (C++)

This project is a didactic chess game developed in C++17 using the SFML graphics library. I created it as a personal exercise to practice object-oriented programming, modern C++ patterns, and to learn how to structure a medium-sized graphical application from scratch.

## Features

- Full chessboard with piece sprites and coordinate labels
- Mouse-based piece selection and movement
- Turn management and move highlighting
- Complete move validation for all chess pieces
- Modular code

## Project Structure

- `src/` — Implementation files (game loop, rendering, move validation)
- `include/` — Header files (Board, Game, enums, Square, moveValidator)
- `assets/` — Spritesheet and font (copied automatically to build directory)
- `CMakeLists.txt` — Build configuration (uses FetchContent for SFML)

## Build & Run

### Prerequisites

- C++17 compiler (Visual Studio 2022 or later on Windows, GCC or Clang)
- CMake ≥ 3.14
- Git (CMake uses it to download SFML)
- Internet connection
- Linux only: the [SFML dependencies](https://www.sfml-dev.org/tutorials/2.6/compile-with-cmake.php) (X11, Xrandr, Xcursor, udev, OpenGL, FreeType development packages)

### Build

From the project folder:

```bash
mkdir build
cd build
cmake ..
cmake --build . --config Release
```

### Run

From the `build` folder (the game loads `assets/` from the current directory):

```bash
./chess
```

On Windows: `.\chess.exe`.

**Note:** CMake automatically handles SFML download, DLL copying (Windows), and asset deployment.

## How It Works

- **Game Loop:**
  The `Game` class manages the main loop, event handling, and rendering.
- **Board Representation:**
  The `Board` class holds an 8×8 array of `Square` structs, each with a `Piece` and `Color`.
- **Move Validation:**
  The `moveValidator` class checks if a move is legal.
- **User Interaction:**
  Click to select a piece, then click a destination square. Only valid moves are allowed.

## What I Learned / Next Steps

- How to structure a C++ project with clear module boundaries
- How to use SFML for 2D graphics and input
- How to use CMake and FetchContent for dependencies

**TODO:**

- Add: castling, en passant, promotion
- Improve UI/UX (move hints, animations, score, resolution)
- Add AI or multiplayer

## License

This project is for educational and personal use only.
