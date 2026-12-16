# Tetris


## Keyboard and on-screen controls

| Action | Keyboard | On-screen control |
| --- | --- | --- |
| Start over | N | New Game |
| Move sideways | Left / Right | Left / Right |
| Rotate | Up | Rotate |
| Drop the shape | Down | Down |

Both sets of controls call the same board methods in [`script.js`](script.js). The prototype uses a document-level key handler, so the arrow keys are handled by the game rather than scrolling the page.
