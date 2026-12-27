# 3d-parallax-effect-on-hover

Open [index.html](index.html) to inspect the browser exercise.

## Test camera depth independently of the crop

[main.css](main.css) uses `perspective(400px)` in the transform on each image, so each image has its own projection rather than sharing a parent camera. To compare camera distance, temporarily change only 400px to 800px; leave `--f` and the two clipping masks unchanged. Expect less perspective distortion, not a change in layout size or the amount of the clipped edge.
