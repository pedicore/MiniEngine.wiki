
# System Architecture

MiniEngine is organized as a small, modular C++ game rather than a reusable general-purpose engine.

Its README identifies six primary responsibilities.

| Component | Role |
|---|---|
| `Engine` | SDL2 initialization, game loop, events, game states, rendering |
| `GameObject` | Abstract base for game entities |
| `Player` | Player movement and rendering |
| `Enemy` | Enemy movement, animation and rendering |
| `TextureManager` | Texture loading, caching and cleanup |
| `Collision` | AABB collision detection |

## Conceptual Flow

```text
Input / SDL events
       |
       v
     Engine
       |
       +--> Update game entities
       +--> Evaluate collisions and game state
       +--> Render frame using SDL2
       +--> Use cached textures
```

This is a conceptual overview, not an exact call graph.

Function names and object ownership should be checked against the source before adding implementation-level diagrams.

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
