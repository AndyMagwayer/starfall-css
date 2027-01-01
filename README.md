# starfall-css

Open [index.html](index.html) to inspect this browser exercise.

## Distinguish the unused particle layer from the star paths

The ending `.particles` selector and `move` keyframes in [main.css](main.css) are not used by the 40 `.falling-star` elements in [index.html](index.html). A new effect based on `move` needs both matching markup and an animation assignment; changing the keyframe alone cannot change the existing scene. In a future cleanup, search the entry markup for a particle container before debugging its apparent absence.
