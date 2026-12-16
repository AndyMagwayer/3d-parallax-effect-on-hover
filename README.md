# 3d-parallax-effect-on-hover

## How the slide and rotation are coupled

[main.css](main.css) derives both the crop width and the rotation angle from `--f`. At rest it clips the right edge and uses a positive Y rotation; on hover it clips the left edge, translates the image left and reverses the rotation. Change the crop/translation pair together when adapting the effect, or the edges can jump during the transition.
