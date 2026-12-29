# 3d-parallax-effect-on-hover

Open [index.html](index.html) to inspect this browser exercise.

## Trace the transform origin before introducing a pivot

[main.css](main.css) leaves `transform-origin` at its default center while applying a Y rotation to the image. In a derivative, temporarily choose a left-edge origin and compare the apparent left edge in both rest and hover states; the clipping inset still resolves against the same image box, but the rotation now pivots around a different point. Recheck alignment before committing a pivot change rather than compensating with the crop variable.
