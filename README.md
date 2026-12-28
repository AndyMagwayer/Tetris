# Tetris

Browser demo source: [entry page](inedx.html).

## Keep block geometry aligned to the logical grid

[style.css](style.css) sets both `.block` and `.empty` to 28×28px; the board measures 280×448px, i.e. 10×16 cells. [script.js](script.js) positions each block using its own inner width and height. When adapting the tile size, update the coordinate-to-pixel scale and board dimensions together; compare the first and last rows for drift.
