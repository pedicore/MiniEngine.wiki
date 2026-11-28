
# Collision System

MiniEngine documents **Axis-Aligned Bounding Box (AABB)** collision detection.

## AABB Basics

An AABB is a rectangle aligned with the coordinate axes.

Two such rectangles overlap when their horizontal and vertical intervals overlap.

For rectangles `A` and `B`, the usual overlap concept is:

```text
A.left < B.right  && A.right > B.left
A.top  < B.bottom && A.bottom > B.top
```

This is an illustrative mathematical rule, **not** a verified copy of the project's implementation.

Whether touching edges counts as collision depends on the chosen comparisons.

## Scope

AABB is well suited to simple 2D arcade interactions.

The project does not claim advanced physics or pixel-perfect collision.

## Source Verification

Check which entities are tested, when tests run, and what happens after a hit.

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
