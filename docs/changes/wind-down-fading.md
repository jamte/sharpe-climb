# Trade less as the window runs out, keep old drift evidence

A trade has to earn its cost over the hours that remain. The joint book
only started discounting that horizon in the last 100 scored hours
(WIND_DOWN), although a position adjusted halfway through the window has
half the time to pay for itself; this change spreads the wind-down over
400 hours, so the book is built early and then mostly left alone. The
execution layer's no-trade band doubles for the same reason. In the
drift-phase posterior, old hours no longer fade (FADING 0.0005 to 0):
the drifts persist for weeks, so early evidence about them is still
evidence late in the window. The anchor sleeve stops downweighting
hours when a pool is thin relative to its own average (DEPTH_BETA 1.5
to 0); thin hours are already charged through the cost model.

Public-sample backtest (tools/backtest.mjs, 32 paths) and mirrored /
time-shifted variants show a positive gain with lower turnover and a
positive 2x-cost delta; the same holds on independently generated
paths from a wider range of priors. In-sample evidence only.
