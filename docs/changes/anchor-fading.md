# Anchor fading

## Changes

- `strategy/index.js`: `ANCHOR_W` 0.35 -> 0.8
- `strategy/anchor.js`: `DEPTH_BETA` 1.5 -> 0
- `strategy/joint-book.js`: `AVERSION` 38 -> 42, `REFERENCE` 55 -> 75, `WIND_DOWN` 100 -> 200
- `strategy/drift-phases.js`: `FADING` 0.0005 -> 0.003

## Results

- Public Sharpe 6.98 vs 6.70
- Gross 0.52
- Lower turnover
- 2x-cost positive
- In-sample only
