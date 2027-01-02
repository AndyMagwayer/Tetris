# Tetris

Browser puzzle prototype: [entry page](inedx.html), [game loop](script.js), [styles](style.css).

## Keep row clearing atomic with the next falling piece

`gameLoop()` calls `renderShapes()`, `renderBlocks()` and then `spawnShapes()` in the same tick. The full-row path removes blocks from the collision collection immediately, but its flash animation defers the collapse of rows above the gap. A new piece can therefore be present while the board layout is still being settled, especially if the player accelerates that piece during the flash. In an adaptation, complete the logical row shift before spawning or accepting moves for the next piece; keep the visual flash independent of collision state. Regression scenario: clear a row, immediately accelerate the new piece, and check that settled cells never move through the active shape. Source inspection only.
