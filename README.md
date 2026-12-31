# starfall-css

Open [index.html](index.html) to inspect the browser exercise.

## Suppress backdrop tiling when a single photograph is intended

[main.css](main.css) sets the desktop `background-size` to `100%` and centers the backdrop, but leaves the repeat behavior at its initial value. A tall window can expose repeated portions of a width-fitted landscape photograph. Test a wide versus tall window with the stars paused and inspect the repeated edges. For a single photographic stage, choose `background-repeat: no-repeat` and an explicit sizing strategy, rather than changing the paths to conceal the seam.
