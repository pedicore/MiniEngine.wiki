
# Game State Management

MiniEngine includes **win**, **game over**, and **restart** functionality, as documented in its README.

The `Engine` component is responsible for game-state management.

## State-Related Behavior

- Gameplay tracks score and lives.
- The player encounters wave-based enemies.
- Win and game-over conditions are supported.
- Pressing **R** restarts the game.

## Implementation Questions

The README does not define an enum, a transition table, or the exact conditions for winning and losing.

Before adding a state diagram, inspect the `Engine` source and verify which states exist and how transitions occur.

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
