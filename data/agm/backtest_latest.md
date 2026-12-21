# Projection backtest — 33 decision days 2026-10-10..2026-12-13, next 7 days

_Error = games-weighted mean squared error per game (lower is better), 56737 player-games. 'vs STD' = error relative to season-to-date (100% = same)._

_Parameters (K, beta, age) were chosen on these same days: no holdout yet. The fair comparison for what this season adds is vs 'last 3 seasons only'; vs season-to-date is flattered early in the season._

| Model | G | A | PIM | PM | PTS | PTS vs STD (gp 3+) | vs STD (gp 10+) | vs prior only (gp 3+ / 10+) |
|---|---|---|---|---|---|---|---|---|
| season-to-date only | 0.073 | 0.124 | 0.864 | 0.619 | 0.197 | 100% | 100% | 112% / 106% |
| last 3 seasons only | 0.063 | 0.108 | 0.715 | 0.523 | 0.175 | 89% | 95% | 100% / 100% |
| blend (no role, no age) | 0.062 | 0.106 | 0.720 | 0.519 | 0.170 | 87% | 92% | 97% / 97% |
| blend + role | 0.061 | 0.105 | 0.720 | 0.519 | 0.168 | 85% | 91% | 96% / 96% |
| blend + role + age | 0.061 | 0.105 | 0.720 | 0.519 | 0.167 | 85% | 91% | 96% / 96% |
| blend + role, K x0.5 | 0.062 | 0.107 | 0.737 | 0.520 | 0.170 | 86% | 92% | 97% / 97% |
| blend + role, K x2 | 0.061 | 0.105 | 0.712 | 0.520 | 0.167 | 85% | 91% | 96% / 96% |
| blend + role beta=1 | 0.061 | 0.105 | 0.720 | 0.519 | 0.168 | 85% | 91% | 96% / 96% |
| blend + role beta=0.4 | 0.061 | 0.105 | 0.720 | 0.519 | 0.168 | 86% | 91% | 96% / 96% |

# Rule backtest — top 3 available forwards each day, 2026-10-08..2026-12-14 (68 days)

_Picks that didn't play in the window count as 0 games. Points/pick = points over the 7 days per pick (what a roster spot actually returned). Picks overlap heavily day to day: unique players is the real n._

| Rule | Picks | Unique players | Points/pick (7d) | Points/GP | G | A | PIM | +/- | No-game picks |
|---|---|---|---|---|---|---|---|---|---|
| projection value (G,A,PIM,+/-) | 204 | 23 | 1.36 | 0.48 | 0.24 | 0.24 | 0.73 | -0.15 | 2 |
| projection points | 204 | 25 | 2.38 | 0.83 | 0.31 | 0.52 | 0.30 | -0.20 | 2 |
| projection points, TOI 16+ | 202 | 23 | 2.38 | 0.83 | 0.30 | 0.52 | 0.30 | -0.20 | 2 |
| season-to-date points, TOI 16+ | 202 | 31 | 1.70 | 0.59 | 0.22 | 0.38 | 0.33 | -0.36 | 6 |
| hot last 5 points, TOI 16+ | 202 | 47 | 2.06 | 0.71 | 0.28 | 0.43 | 0.45 | -0.06 | 7 |
| most ice time | 204 | 31 | 2.36 | 0.78 | 0.35 | 0.44 | 0.40 | +0.03 | 0 |
| random role player (TOI 16+) | 202 | 94 | 1.89 | 0.64 | 0.30 | 0.34 | 0.51 | -0.03 | 1 |

_projection points no-game picks: J. Tavares (injured or scratched after the decision day)_

_projection points, TOI 16+ no-game picks: J. Tavares (injured or scratched after the decision day)_

# Signal backtest — forwards, next 7 days vs base projection (no role term)

| Signal | n | Projected P/GP | Actual P/GP | Actual - projected |
|---|---|---|---|---|
| all | 10997 | 0.54 | 0.56 | +0.01 |
| ice time up 2+ min (last 3 vs before) | 1264 | 0.53 | 0.61 | +0.08 |
| ice time down 2+ min | 1069 | 0.56 | 0.50 | -0.06 |
| hot: last 5 >= projection + 0.5 | 744 | 0.75 | 0.78 | +0.04 |
| cold: last 5 <= projection - 0.4 | 729 | 0.74 | 0.70 | -0.04 |
| cold and ice time down 1.5+ | 164 | 0.72 | 0.64 | -0.08 |

Wrote /home/runner/work/fantasyhockey/fantasyhockey/data/agm/rules_ledger.json
