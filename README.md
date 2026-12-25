# Tetris

Browser puzzle prototype. Entry: [inedx.html](inedx.html). Source: [script.js](script.js), [style.css](style.css).


## Document current game-over trigger

The current [script.js](script.js) checks only whether a settled block occupies logical row 0, column 4. Shape spawning also begins at `(0, 4)`. Before expanding the spawn pattern, test blocked cells adjacent to that column; the game-over rule is not currently a check of every cell a new piece will occupy.
