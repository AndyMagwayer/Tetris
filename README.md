# Tetris

Source: [entry page](inedx.html).

## Boundary checks permit rows above the visible board

`arePositonsWithinBoard()` in [script.js](script.js) rejects row values of 16 or more and columns outside 0–9, but has no minimum row check. This permits shape coordinates above the visible top edge. If modifying spawn or rotation logic, define whether negative rows are intentionally allowed before changing that validator, and test rotating a new piece near the top.
