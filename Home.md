<html>
<body>
<!--StartFragment--><h1><span>MiniEngine — Technical Documentation</span></h1><p><strong><span>A 2D Space Shooter Built with Modern C++ and SDL2</span></strong></p><p><span>Welcome to the official technical wiki for MiniEngine, a small, playable 2D arcade game developed with C++17, SDL2, and CMake.</span></p><p><span>MiniEngine is an educational software development project focused on object-oriented programming, game architecture, resource management, and real-time application development.</span></p><h2><span>Project Overview</span></h2><p><span>MiniEngine implements a classic space shooter with keyboard-controlled player movement, enemy waves, shooting mechanics, collision detection, and game-state management.</span></p><p><span>The project demonstrates how individual software components can work together within a real-time C++ application.</span></p><p><strong><span>Project status:</span></strong><span> Playable educational project, tested on Windows.</span></p><h2><span>Core Features</span></h2><ul><li><p><span>Keyboard-controlled player movement</span></p></li><li><p><span>Enemy spawning and sprite-sheet animation</span></p></li><li><p><span>Player shooting mechanics</span></p></li><li><p><span>Axis-Aligned Bounding Box (AABB) collision detection</span></p></li><li><p><span>Score and lives tracking</span></p></li><li><p><span>Wave-based gameplay</span></p></li><li><p><span>Win and game-over states</span></p></li><li><p><span>Restart functionality</span></p></li><li><p><span>Delta-time-based movement</span></p></li><li><p><span>Texture caching and resource management</span></p></li></ul><h2><span>Technology Stack</span></h2>
Technology | Purpose
-- | --
C++17 | Core programming language
SDL2 | Windowing, input, and 2D rendering
CMake | Build configuration
MinGW-w64 / MSYS2 | Windows development toolchain
Git / GitHub | Version control and source hosting

<h2><span>Technical Learning Objectives</span></h2><p><span>The project provides practical experience with:</span></p><ul><li><p><span>Object-oriented design in C++</span></p></li><li><p><span>Game loops and real-time update cycles</span></p></li><li><p><span>Smart pointers and resource ownership</span></p></li><li><p><span>Texture management</span></p></li><li><p><span>Basic collision detection</span></p></li><li><p><span>Frame-independent movement using delta time</span></p></li><li><p><span>Debugging and project organization</span></p></li><li><p><span>CMake-based development</span></p></li></ul><h2><span>Current Limitations</span></h2><p><span>MiniEngine is intended as an educational game rather than a reusable, general-purpose game engine.</span></p><p><span>The current implementation uses simple BMP graphics and basic collision detection. It does not include an audio system or advanced physics simulation.</span></p><h2><span>Future Documentation</span></h2><p><span>Additional wiki pages may cover:</span></p><ul><li><p><span>Game loop and delta-time handling</span></p></li><li><p><span>Class responsibilities and architecture</span></p></li><li><p><span>Entity management</span></p></li><li><p><span>Collision detection</span></p></li><li><p><span>Texture ownership and caching</span></p></li><li><p><span>Build configuration and troubleshooting</span></p></li><li><p><span>Development decisions and lessons learned</span></p></li></ul><h2><span>Source Code</span></h2><p><a href="https://github.com/pedicore/MiniEngine"><span>MiniEngine GitHub Repository</span></a></p><div><hr></div><p><strong><span>MiniEngine — Learning C++ through practical game development.</span></strong></p><p><span>Maintained by Pedram Ramin.</span></p><!--EndFragment-->
</body>
</html># MiniEngine — Technical Documentation

**A 2D Space Shooter Built with Modern C++ and SDL2**

Welcome to the official technical wiki for MiniEngine, a small, playable 2D arcade game developed with C++17, SDL2, and CMake.

MiniEngine is an educational software development project focused on object-oriented programming, game architecture, resource management, and real-time application development.

## Project Overview

MiniEngine implements a classic space shooter with keyboard-controlled player movement, enemy waves, shooting mechanics, collision detection, and game-state management.

The project demonstrates how individual software components can work together within a real-time C++ application.

**Project status:** Playable educational project, tested on Windows.

## Core Features

- Keyboard-controlled player movement
- Enemy spawning and sprite-sheet animation
- Player shooting mechanics
- Axis-Aligned Bounding Box (AABB) collision detection
- Score and lives tracking
- Wave-based gameplay
- Win and game-over states
- Restart functionality
- Delta-time-based movement
- Texture caching and resource management

## Technology Stack

| Technology | Purpose |
|---|---|
| C++17 | Core programming language |
| SDL2 | Windowing, input, and 2D rendering |
| CMake | Build configuration |
| MinGW-w64 / MSYS2 | Windows development toolchain |
| Git / GitHub | Version control and source hosting |

## Architecture Overview

MiniEngine follows a modular, object-oriented design with separate responsibilities for its core components.

| Component | Responsibility |
|---|---|
| `Engine` | SDL initialization, game loop, event processing, game states, and rendering |
| `GameObject` | Abstract base class for game entities |
| `Player` | Player movement and rendering |
| `Enemy` | Enemy movement, animation, and rendering |
| `TextureManager` | Texture loading, caching, and cleanup |
| `Collision` | AABB collision detection |

This separation helps organize gameplay behavior and makes individual components easier to understand and maintain.

## Building the Project

### Requirements

- C++17-compatible compiler
- CMake
- SDL2 development libraries
- MSYS2 UCRT64 / MinGW-w64 on Windows

### Build Commands

```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

Run the application from Windows:

```powershell
.\build\MiniEngine.exe
```

Ensure the compiler and SDL2 libraries are correctly installed and available to CMake.

## Game Controls

| Key | Action |
|---|---|
| Arrow keys | Move the player |
| Space | Shoot |
| R | Restart |
| Esc | Exit |

## Technical Learning Objectives

The project provides practical experience with:

- Object-oriented design in C++
- Game loops and real-time update cycles
- Smart pointers and resource ownership
- Texture management
- Basic collision detection
- Frame-independent movement using delta time
- Debugging and project organization
- CMake-based development

## Current Limitations

MiniEngine is intended as an educational game rather than a reusable, general-purpose game engine.

The current implementation uses simple BMP graphics and basic collision detection. It does not include an audio system or advanced physics simulation.

## Future Documentation

Additional wiki pages may cover:

- Game loop and delta-time handling
- Class responsibilities and architecture
- Entity management
- Collision detection
- Texture ownership and caching
- Build configuration and troubleshooting
- Development decisions and lessons learned

## Source Code

[[MiniEngine GitHub Repository](https://github.com/pedicore/MiniEngine)](https://github.com/pedicore/MiniEngine)

---

**MiniEngine — Learning C++ through practical game development.**

Maintained by Pedram Ramin.
