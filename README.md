# starfall-css

Open [index.html](index.html) to inspect the browser exercise.

## Choose a static scene when motion is reduced

The `.starfall .falling-star` rule in [main.css](main.css) draws each star as an 8px circle, and the indexed rules animate indefinitely. For a reduced-motion reuse, prefer preserving the night backdrop and hiding or deliberately positioning stationary stars rather than stopping the animations at arbitrary offscreen starting coordinates. Test with the system's reduced-motion preference and ensure the background is still visible.
