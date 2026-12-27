# starfall-css

Open [index.html](index.html) to inspect the browser exercise.

## Keep the star layer decorative when embedding it

In [main.css](main.css), `.starfall` is an absolutely positioned viewport-sized overlay with no `pointer-events` rule. The ancestor can still capture clicks in empty regions where no tiny star is visible. In an embedded background variant put the decorative layer behind interactive content or give it `pointer-events: none`; test a button placed within the overlay's rectangle instead of assuming that transparent space passes clicks through.
