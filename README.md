# 3d-parallax-effect-on-hover

Open [index.html](index.html) to inspect the browser exercise.

## Use a zero-factor control sample

[main.css](main.css) computes the inset and rotation from `--f`. Set `--f: 0` temporarily on one sample in [index.html](index.html): the inset and translation both become zero, the aspect ratio becomes 1, and the Y rotation becomes zero. Hovering this control image should leave its geometry unchanged. Compare against an adjacent unmodified sample to distinguish clipping or transform issues from image-loading problems.
