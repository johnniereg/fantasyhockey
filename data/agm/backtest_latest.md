# Projection backtest — 37 decision days 2026-10-10..2026-12-21, next 7 days

_Error = games-weighted mean squared error per game (lower is better), 62849 player-games. 'vs STD' = error relative to season-to-date (100% = same)._

_Parameters (K, beta, age) were chosen on these same days: no holdout yet. The fair comparison for what this season adds is vs 'last 3 seasons only'; vs season-to-date is flattered early in the season._

| Model | G | A | PIM | PM | PTS | PTS vs STD (gp 3+) | vs STD (gp 10+) | vs prior only (gp 3+ / 10+) |
|---|---|---|---|---|---|---|---|---|
| season-to-date only | 0.073 | 0.123 | 0.879 | 0.619 | 0.196 | 100% | 100% | 111% / 105% |
| last 3 seasons only | 0.063 | 0.108 | 0.742 | 0.526 | 0.176 | 90% | 95% | 100% / 100% |
| blend (no role, no age) | 0.062 | 0.106 | 0.745 | 0.523 | 0.171 | 87% | 92% | 97% / 97% |
| blend + role | 0.062 | 0.105 | 0.745 | 0.523 | 0.168 | 86% | 91% | 96% / 96% |
| blend + role + age | 0.062 | 0.105 | 0.745 | 0.523 | 0.168 | 86% | 91% | 96% / 96% |
| blend + role, K x0.5 | 0.063 | 0.107 | 0.761 | 0.525 | 0.170 | 87% | 92% | 97% / 97% |
| blend + role, K x2 | 0.062 | 0.105 | 0.737 | 0.523 | 0.168 | 86% | 91% | 96% / 96% |
| blend + role beta=1 | 0.062 | 0.105 | 0.745 | 0.523 | 0.168 | 86% | 91% | 96% / 96% |
| blend + role beta=0.4 | 0.062 | 0.106 | 0.745 | 0.523 | 0.169 | 86% | 91% | 96% / 96% |

# Rule backtest — top 3 available forwards each day, 2026-10-08..2026-12-21 (75 days)

_Picks that didn't play in the window count as 0 games. Points/pick = points over the 7 days per pick (what a roster spot actually returned). Picks overlap heavily day to day: unique players is the real n._

| Rule | Picks | Unique players | Points/pick (7d) | Points/GP | G | A | PIM | +/- | No-game picks |
|---|---|---|---|---|---|---|---|---|---|
| projection value (G,A,PIM,+/-) | 225 | 23 | 1.27 | 0.46 | 0.22 | 0.23 | 0.88 | -0.16 | 2 |
| projection points | 225 | 27 | 2.28 | 0.80 | 0.31 | 0.49 | 0.29 | -0.20 | 3 |
| projection points, TOI 16+ | 223 | 25 | 2.28 | 0.80 | 0.31 | 0.49 | 0.30 | -0.20 | 3 |
| season-to-date points, TOI 16+ | 223 | 32 | 1.66 | 0.58 | 0.22 | 0.36 | 0.31 | -0.32 | 7 |
| hot last 5 points, TOI 16+ | 223 | 49 | 2.02 | 0.70 | 0.29 | 0.41 | 0.43 | -0.06 | 7 |
| most ice time | 225 | 31 | 2.32 | 0.78 | 0.35 | 0.44 | 0.41 | +0.01 | 1 |
| random role player (TOI 16+) | 223 | 95 | 1.83 | 0.63 | 0.29 | 0.34 | 0.49 | -0.06 | 1 |

_projection points no-game picks: B. Horvat, J. Tavares (injured or scratched after the decision day)_

_projection points, TOI 16+ no-game picks: B. Horvat, J. Tavares (injured or scratched after the decision day)_

# Signal backtest — forwards, next 7 days vs base projection (no role term)

| Signal | n | Projected P/GP | Actual P/GP | Actual - projected |
|---|---|---|---|---|
| all | 12362 | 0.54 | 0.55 | +0.01 |
| ice time up 2+ min (last 3 vs before) | 1421 | 0.53 | 0.61 | +0.08 |
| ice time down 2+ min | 1184 | 0.57 | 0.50 | -0.06 |
| hot: last 5 >= projection + 0.5 | 833 | 0.74 | 0.78 | +0.03 |
| cold: last 5 <= projection - 0.4 | 829 | 0.75 | 0.70 | -0.05 |
| cold and ice time down 1.5+ | 190 | 0.73 | 0.64 | -0.10 |

Wrote /home/runner/work/fantasyhockey/fantasyhockey/data/agm/rules_ledger.json
