# Tetris

## Where to add a block shape

[`script.js`](script.js) separates shape classes from the board. Each existing shape defines its own block layout and rotations, while the board chooses what to spawn and validates moves. When adding a shape, check both its class and the board’s random selection; defining a class alone does not add it to gameplay.
