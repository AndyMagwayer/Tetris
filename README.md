# Tetris

Browser puzzle prototype. Entry: [inedx.html](inedx.html). Source: [script.js](script.js), [style.css](style.css).

## Fast descent is not an instant drop

In [script.js](script.js), `dropShape()` changes the loop interval from 1000 ms to `parseInt(1000 / 27)` (37 ms), without moving a block directly to its landing row. When the falling shape lands, `renderShapes()` restores normal timing. Test that a second piece descends normally after using Down; this control is a fast descent, not a hard drop.
