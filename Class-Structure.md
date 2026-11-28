
# Class Structure

The README names the following classes or components:

- **`Engine`**: Coordinates the application lifecycle and main game activities.
- **`GameObject`**: Abstract base class for game entities.
- **`Player`**: Player-specific movement and drawing behavior.
- **`Enemy`**: Enemy movement, animation and drawing behavior.
- **`TextureManager`**: Texture loading, caching and release.
- **`Collision`**: AABB collision functionality.

## Relationships

The abstract `GameObject` establishes a shared entity abstraction.

The README does not specify exact inheritance declarations, public methods, fields, constructors or ownership relationships.

Those should be documented from the corresponding headers and implementation files rather than assumed.

## Design Objective

Keeping responsibilities separated makes it easier to reason about input, game rules, rendering and resource lifetime.

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
