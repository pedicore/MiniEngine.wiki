
# Game Loop & Delta Time

MiniEngine's README documents a real-time game loop and delta-time-based movement.

## Core Concept

A real-time game repeatedly handles events, updates game state, and draws a frame.

Delta time represents the elapsed time between updates and helps keep movement independent of rendering speed.

```text
Handle input -> Update game state -> Render -> Repeat
```

## Why Delta Time Matters

A movement calculation can conceptually use:

`distance = speed * deltaTime`

provided units are consistent.

This equation explains the technique; it is not a quotation of MiniEngine source code.

## What to Verify in Code

- Where elapsed time is measured
- How delta time is passed to moving entities
- Whether large time steps are limited
- How restart and terminal game states interact with updates

These details are not established by the README alone.

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
