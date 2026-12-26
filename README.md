# 3d-parallax-effect-on-hover

Open [index.html](index.html) to inspect this browser exercise.

## Keep the samples at a common height when comparing depth

[main.css](main.css) uses a common 250px width but computes `aspect-ratio` as `1 + var(--f)`. The three factors in [index.html](index.html) are .10, .12 and .08, so their pre-transform heights are about 227px, 223px and 231px. Compare the layout box dimensions before interpreting a different top edge as a camera effect; varying the factor changes dimensions as well as apparent depth.
