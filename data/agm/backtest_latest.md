# Projection backtest — 26 decision days 2026-10-10..2026-11-29, next 7 days

_Error = games-weighted mean squared error per game (lower is better), 44474 player-games. 'vs STD' = error relative to season-to-date (100% = same)._

_Parameters (K, beta, age) were chosen on these same days: no holdout yet. The fair comparison for what this season adds is vs 'last 3 seasons only'; vs season-to-date is flattered early in the season._

| Model | G | A | PIM | PM | PTS | PTS vs STD (gp 3+) | vs STD (gp 10+) | vs prior only (gp 3+ / 10+) |
|---|---|---|---|---|---|---|---|---|
| season-to-date only | 0.075 | 0.127 | 0.875 | 0.627 | 0.199 | 100% | 100% | 115% / 107% |
| last 3 seasons only | 0.063 | 0.108 | 0.698 | 0.513 | 0.174 | 87% | 94% | 100% / 100% |
| blend (no role, no age) | 0.062 | 0.107 | 0.705 | 0.510 | 0.169 | 85% | 91% | 98% / 97% |
| blend + role | 0.062 | 0.106 | 0.705 | 0.510 | 0.166 | 84% | 90% | 96% / 96% |
| blend + role + age | 0.061 | 0.106 | 0.705 | 0.510 | 0.166 | 84% | 90% | 96% / 96% |
| blend + role, K x0.5 | 0.062 | 0.107 | 0.724 | 0.512 | 0.168 | 84% | 91% | 97% / 97% |
| blend + role, K x2 | 0.061 | 0.105 | 0.696 | 0.510 | 0.166 | 83% | 90% | 96% / 96% |
| blend + role beta=1 | 0.062 | 0.106 | 0.705 | 0.510 | 0.166 | 84% | 90% | 96% / 96% |
| blend + role beta=0.4 | 0.062 | 0.106 | 0.705 | 0.510 | 0.167 | 84% | 90% | 96% / 96% |

# Rule backtest — top 3 available forwards each day, 2026-10-08..2026-11-30 (54 days)

_Picks that didn't play in the window count as 0 games. Points/pick = points over the 7 days per pick (what a roster spot actually returned). Picks overlap heavily day to day: unique players is the real n._

| Rule | Picks | Unique players | Points/pick (7d) | Points/GP | G | A | PIM | +/- | No-game picks |
|---|---|---|---|---|---|---|---|---|---|
| projection value (G,A,PIM,+/-) | 162 | 22 | 1.52 | 0.57 | 0.31 | 0.26 | 0.58 | -0.12 | 2 |
| projection points | 162 | 21 | 2.46 | 0.88 | 0.32 | 0.56 | 0.29 | -0.17 | 2 |
| projection points, TOI 16+ | 160 | 19 | 2.46 | 0.88 | 0.31 | 0.57 | 0.30 | -0.18 | 2 |
| season-to-date points, TOI 16+ | 160 | 29 | 1.62 | 0.57 | 0.19 | 0.38 | 0.38 | -0.46 | 5 |
| hot last 5 points, TOI 16+ | 160 | 43 | 1.99 | 0.70 | 0.26 | 0.44 | 0.43 | -0.11 | 7 |
| most ice time | 162 | 26 | 2.36 | 0.81 | 0.35 | 0.46 | 0.45 | +0.06 | 0 |
| random role player (TOI 16+) | 160 | 85 | 1.96 | 0.67 | 0.30 | 0.37 | 0.51 | -0.00 | 1 |

_projection points no-game picks: J. Tavares (injured or scratched after the decision day)_

_projection points, TOI 16+ no-game picks: J. Tavares (injured or scratched after the decision day)_

# Signal backtest — forwards, next 7 days vs base projection (no role term)

| Signal | n | Projected P/GP | Actual P/GP | Actual - projected |
|---|---|---|---|---|
| all | 8444 | 0.55 | 0.56 | +0.01 |
| ice time up 2+ min (last 3 vs before) | 971 | 0.55 | 0.63 | +0.09 |
| ice time down 2+ min | 840 | 0.55 | 0.49 | -0.05 |
| hot: last 5 >= projection + 0.5 | 564 | 0.75 | 0.76 | +0.01 |
| cold: last 5 <= projection - 0.4 | 537 | 0.73 | 0.68 | -0.05 |
| cold and ice time down 1.5+ | 110 | 0.67 | 0.57 | -0.10 |

Wrote /home/runner/work/fantasyhockey/fantasyhockey/data/agm/rules_ledger.json
