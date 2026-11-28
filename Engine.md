
# Engine

`Engine` is the central coordination component described by the MiniEngine README.

## Documented Responsibilities

- Initialize SDL2
- Run the game loop
- Process events
- Manage game states
- Coordinate rendering

## Interaction with Other Systems

The engine conceptually connects input processing, entity updates, collision checks and drawing.

The precise sequence and method signatures require verification from the implementation.

## Maintenance Considerations

When reviewing the code, pay particular attention to:

- Initialization failure paths
- SDL resource cleanup
- State transitions
- Separation between update and rendering responsibilities

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
