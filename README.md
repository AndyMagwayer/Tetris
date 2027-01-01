# Tetris

Browser demo source: [entry page](inedx.html).

## Trace row compaction from the cleared row upward

`fallBlocks(i)` in [script.js](script.js) scans rows above the cleared row from `0` toward `i - 1` and calls `block.fall()` as it scans. A block moved down into the next iteration's row can be found and moved again. When a row is cleared, a block several rows above should descend exactly one row per clear. A future correction should traverse from `i - 1` toward row `0`, or snapshot the affected blocks before moving them.
