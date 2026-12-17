# Tetris

## Line clearing and scoring

[`script.js`](script.js) recognizes a full row when it contains ten blocks. It removes those blocks from the board state, flashes them, and then drops the blocks above that row. Scoring happens in that callback: one cleared row adds ten points.
