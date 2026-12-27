# Tetris

Browser demo source: [inedx.html](inedx.html).

## Make square rotation an explicit no-op

In [script.js](script.js), `Square` inherits the default `Shape.rotatePositions()`, which returns no value. The board's `rotate()` method passes that result to `arePositonsWithinBoard()` as an iterable. Press Rotate while a square is active to check for an exception. A future update should explicitly skip rotation for the square or return a valid unchanged position array, rather than passing `undefined` into the validator.
