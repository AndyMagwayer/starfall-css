# starfall-css

Open [index.html](index.html) to inspect this browser exercise.

## Distinguish screen coordinates from an embedded scene's bounds

[main.css](main.css) sizes `.starfall` as an absolute full-area overlay, but the indexed motions use viewport-relative `vw` and `vh` units; `anim1`, for example, ends at `88vw` and `100vh`. Moving the overlay into a small positioned card does not make these distances relative to that card. For a bounded reuse, measure the card and viewport separately and parameterize start/end offsets against the intended scene instead of tuning the apparent speed.
