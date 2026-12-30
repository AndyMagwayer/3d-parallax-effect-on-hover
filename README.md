# 3d-parallax-effect-on-hover

Source: [index.html](index.html).

## Check pointer hit testing at the moving mask

The `clip-path: inset(...)` in [main.css](main.css) clips the image's hit region as well as its painted pixels. The hover rule moves the clipping from one side to the other; near the moving boundary the trigger region can therefore shift. In an interactive derivative, attach the hover/focus state to a stable wrapper and animate only its image child. Compare edge hover and center hover instead of using the moving clip as the sole trigger.
