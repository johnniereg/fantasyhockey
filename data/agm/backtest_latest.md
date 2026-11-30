# Projection backtest — 23 decision days 2026-10-10..2026-11-23, next 7 days

_Error = games-weighted mean squared error per game (lower is better), 38593 player-games. 'vs STD' = error relative to season-to-date (100% = same)._

_Parameters (K, beta, age) were chosen on these same days: no holdout yet. The fair comparison for what this season adds is vs 'last 3 seasons only'; vs season-to-date is flattered early in the season._

| Model | G | A | PIM | PM | PTS | PTS vs STD (gp 3+) | vs STD (gp 10+) | vs prior only (gp 3+ / 10+) |
|---|---|---|---|---|---|---|---|---|
| season-to-date only | 0.077 | 0.132 | 0.920 | 0.652 | 0.206 | 100% | 100% | 116% / 107% |
| last 3 seasons only | 0.064 | 0.112 | 0.726 | 0.528 | 0.178 | 86% | 94% | 100% / 100% |
| blend (no role, no age) | 0.064 | 0.110 | 0.734 | 0.526 | 0.174 | 84% | 91% | 98% / 97% |
| blend + role | 0.063 | 0.109 | 0.734 | 0.526 | 0.171 | 83% | 90% | 96% / 96% |
| blend + role + age | 0.063 | 0.109 | 0.734 | 0.526 | 0.171 | 83% | 90% | 96% / 96% |
| blend + role, K x0.5 | 0.064 | 0.110 | 0.755 | 0.528 | 0.172 | 84% | 91% | 97% / 97% |
| blend + role, K x2 | 0.063 | 0.109 | 0.725 | 0.526 | 0.171 | 83% | 90% | 96% / 96% |
| blend + role beta=1 | 0.063 | 0.109 | 0.734 | 0.526 | 0.171 | 83% | 90% | 96% / 96% |
| blend + role beta=0.4 | 0.063 | 0.109 | 0.734 | 0.526 | 0.171 | 83% | 90% | 96% / 96% |

# Rule backtest — top 3 available forwards each day, 2026-10-08..2026-11-23 (47 days)

_Picks that didn't play in the window count as 0 games. Points/pick = points over the 7 days per pick (what a roster spot actually returned). Picks overlap heavily day to day: unique players is the real n._

| Rule | Picks | Unique players | Points/pick (7d) | Points/GP | G | A | PIM | +/- | No-game picks |
|---|---|---|---|---|---|---|---|---|---|
| projection value (G,A,PIM,+/-) | 141 | 20 | 1.45 | 0.55 | 0.33 | 0.22 | 0.44 | -0.20 | 2 |
| projection points | 141 | 19 | 2.51 | 0.91 | 0.33 | 0.58 | 0.32 | -0.17 | 2 |
| projection points, TOI 16+ | 139 | 17 | 2.51 | 0.91 | 0.32 | 0.59 | 0.32 | -0.18 | 2 |
| season-to-date points, TOI 16+ | 139 | 25 | 1.68 | 0.59 | 0.20 | 0.39 | 0.40 | -0.50 | 2 |
| hot last 5 points, TOI 16+ | 139 | 38 | 1.99 | 0.69 | 0.26 | 0.44 | 0.45 | -0.17 | 3 |
| most ice time | 141 | 25 | 2.38 | 0.82 | 0.36 | 0.45 | 0.43 | +0.07 | 0 |
| random role player (TOI 16+) | 139 | 78 | 1.92 | 0.66 | 0.28 | 0.38 | 0.49 | +0.01 | 0 |

_projection points no-game picks: J. Tavares (injured or scratched after the decision day)_

_projection points, TOI 16+ no-game picks: J. Tavares (injured or scratched after the decision day)_

# Signal backtest — forwards, next 7 days vs base projection (no role term)

| Signal | n | Projected P/GP | Actual P/GP | Actual - projected |
|---|---|---|---|---|
| all | 7340 | 0.55 | 0.57 | +0.02 |
| ice time up 2+ min (last 3 vs before) | 839 | 0.54 | 0.63 | +0.09 |
| ice time down 2+ min | 693 | 0.55 | 0.51 | -0.04 |
| hot: last 5 >= projection + 0.5 | 484 | 0.76 | 0.78 | +0.02 |
| cold: last 5 <= projection - 0.4 | 454 | 0.72 | 0.67 | -0.05 |
| cold and ice time down 1.5+ | 94 | 0.67 | 0.56 | -0.11 |

Wrote /home/runner/work/fantasyhockey/fantasyhockey/data/agm/rules_ledger.json
