# Tetris

## Separate board layout from tile presentation

The board logic and element updates are in [script.js](script.js), while [style.css](style.css) styles the buttons and tiles. When restyling only the game controls, retain the existing IDs in [inedx.html](inedx.html), because the click handlers bind to those IDs rather than the icon classes.
