# Trade less, charge trades more honestly

One theme: the book was paying too much to stay close to the reference
book and to chase small edges late in the window.

- `joint-book.js`: `WIND_DOWN 100 -> 400` so a trade must earn its cost
  over the hours that remain for most of the window, not just the last
  100 scored hours; `REFERENCE 55 -> 40` so the joint book is pulled
  less hard toward the reference book.
- `execution.js`: `BAND 1.4 -> 2.8` widens the no-trade band, and
  `GAMMA 26.5 -> 35` makes execution more reluctant to move for small
  expected gains.
- `index.js`: `COST_MULT 0.11 -> 0.16` charges each trade a higher
  internal cost when sleeves are blended, so marginal trades are skipped.
- `drift-phases.js`: `FADING 0.0005 -> 0`; drifts persist for weeks, so
  old hours keep their say in the drift posterior.
- `anchor.js`: `DEPTH_BETA 1.5 -> 0`; thin-pool hours are already
  charged through trading costs, so the anchor sleeve stops downweighting
  them a second time.

Local checks (public samples, transforms, and an independent synthetic
generator across wide priors) show lower turnover than head and a
positive delta at double costs in every set tried.
