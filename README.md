# starfall-css

Open [index.html](index.html) to inspect this browser exercise.

## Count the supported star paths before extending the scene

[index.html](index.html) contains exactly 40 `.falling-star` nodes and [main.css](main.css) supplies indexed paths through `:nth-child(40)`. A 41st element would receive the common 8px star styling but no matching indexed animation. If expanding the effect, add a corresponding path and delay or refactor the per-star parameters; simply duplicating the markup does not create a new moving trajectory.
