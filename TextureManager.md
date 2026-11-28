
# TextureManager

The `TextureManager` component is documented as responsible for **loading, caching and releasing textures**.

## Why Texture Caching Matters

Loading the same image repeatedly can waste work and resources.

A cache allows a game to reuse previously loaded texture data.

## Project Context

MiniEngine uses simple BMP graphics and sprite-sheet animation.

The README confirms texture caching and resource management but does not expose the cache key type, ownership strategy, public API or failure handling.

## Source Review Checklist

- How textures are loaded and identified
- Whether repeated requests reuse an existing texture
- How cleanup is triggered
- How missing assets are handled

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
