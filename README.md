# starfall-css

## Troubleshoot a missing night backdrop

The individual star paths are CSS, but the backdrop image in [main.css](main.css) is loaded from Unsplash. If the stars still move on a plain background, check the network request for that image before editing the `anim1`–`anim24` keyframes.
