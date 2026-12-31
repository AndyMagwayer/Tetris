# Tetris

Browser demo source: [entry page](inedx.html).

## Restart while a row-clear animation is running

In [script.js](script.js), `renderBlocks()` removes a complete row from the logical collection immediately, but waits for a 500 ms flash animation before removing its elements, moving blocks and adding 10 points. `newGame()` resets the score and collection without tracking those pending callbacks. For a restart regression test, begin a new game during the flash; an adaptation should cancel stale callbacks or guard them with a game-generation token, so an earlier row clear cannot modify a fresh game.
