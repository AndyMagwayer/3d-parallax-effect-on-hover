# 3d-parallax-effect-on-hover

## Separate the artwork crop from the hover mask

The image rule in [main.css](main.css) uses `object-fit: cover` to fill the base box, then `clip-path` to hide one edge. If an off-center subject is cut off even before hovering, adjust the object position in a reuse before changing the masks that drive the hover transition.
