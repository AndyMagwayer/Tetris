# Tetris

Browser demo source: [entry page](inedx.html).

## Scope keyboard cancellation to game controls

The document-level `keydown` handler in [script.js](script.js) runs `e.preventDefault()` even in the default switch branch. When embedding this prototype in another page, test Tab and ordinary keyboard shortcuts outside the game. A future integration should cancel defaults only for handled game actions while the board is active.
