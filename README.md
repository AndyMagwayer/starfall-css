# starfall-css

Source: [index.html](index.html).

## Separate path easing from entry delay

The first rule in [main.css](main.css) sets `animation: anim1 4s infinite` and adds a 0.3s delay. It supplies no timing function, so the default `ease` controls progression through the keyframe intervals rather than constant linear movement. To compare speed profile, temporarily set `animation-timing-function: linear` on that one star and retain the same duration, start delay, and trajectory. The first entry time should not change.
