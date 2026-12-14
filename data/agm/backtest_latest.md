# Projection backtest — 30 decision days 2026-10-10..2026-12-07, next 7 days

_Error = games-weighted mean squared error per game (lower is better), 51494 player-games. 'vs STD' = error relative to season-to-date (100% = same)._

_Parameters (K, beta, age) were chosen on these same days: no holdout yet. The fair comparison for what this season adds is vs 'last 3 seasons only'; vs season-to-date is flattered early in the season._

| Model | G | A | PIM | PM | PTS | PTS vs STD (gp 3+) | vs STD (gp 10+) | vs prior only (gp 3+ / 10+) |
|---|---|---|---|---|---|---|---|---|
| season-to-date only | 0.074 | 0.126 | 0.861 | 0.625 | 0.200 | 100% | 100% | 113% / 106% |
| last 3 seasons only | 0.063 | 0.109 | 0.699 | 0.524 | 0.177 | 88% | 95% | 100% / 100% |
| blend (no role, no age) | 0.063 | 0.107 | 0.706 | 0.520 | 0.172 | 86% | 92% | 97% / 97% |
| blend + role | 0.062 | 0.106 | 0.706 | 0.520 | 0.170 | 85% | 91% | 96% / 96% |
| blend + role + age | 0.062 | 0.106 | 0.706 | 0.520 | 0.170 | 85% | 91% | 96% / 96% |
| blend + role, K x0.5 | 0.063 | 0.108 | 0.724 | 0.521 | 0.172 | 86% | 92% | 97% / 97% |
| blend + role, K x2 | 0.062 | 0.106 | 0.697 | 0.521 | 0.170 | 85% | 91% | 96% / 96% |
| blend + role beta=1 | 0.062 | 0.106 | 0.706 | 0.520 | 0.170 | 85% | 91% | 96% / 96% |
| blend + role beta=0.4 | 0.062 | 0.106 | 0.706 | 0.520 | 0.170 | 85% | 91% | 96% / 96% |

# Rule backtest — top 3 available forwards each day, 2026-10-08..2026-12-07 (61 days)

_Picks that didn't play in the window count as 0 games. Points/pick = points over the 7 days per pick (what a roster spot actually returned). Picks overlap heavily day to day: unique players is the real n._

| Rule | Picks | Unique players | Points/pick (7d) | Points/GP | G | A | PIM | +/- | No-game picks |
|---|---|---|---|---|---|---|---|---|---|
| projection value (G,A,PIM,+/-) | 183 | 22 | 1.47 | 0.54 | 0.28 | 0.26 | 0.67 | -0.13 | 2 |
| projection points | 183 | 23 | 2.37 | 0.84 | 0.31 | 0.54 | 0.28 | -0.21 | 2 |
| projection points, TOI 16+ | 181 | 21 | 2.37 | 0.84 | 0.31 | 0.54 | 0.29 | -0.21 | 2 |
| season-to-date points, TOI 16+ | 181 | 30 | 1.70 | 0.60 | 0.22 | 0.38 | 0.34 | -0.42 | 6 |
| hot last 5 points, TOI 16+ | 181 | 45 | 2.12 | 0.74 | 0.29 | 0.45 | 0.42 | -0.05 | 7 |
| most ice time | 183 | 31 | 2.39 | 0.81 | 0.36 | 0.45 | 0.42 | +0.06 | 0 |
| random role player (TOI 16+) | 181 | 86 | 1.90 | 0.65 | 0.30 | 0.35 | 0.53 | -0.03 | 1 |

_projection points no-game picks: J. Tavares (injured or scratched after the decision day)_

_projection points, TOI 16+ no-game picks: J. Tavares (injured or scratched after the decision day)_

# Signal backtest — forwards, next 7 days vs base projection (no role term)

| Signal | n | Projected P/GP | Actual P/GP | Actual - projected |
|---|---|---|---|---|
| all | 9911 | 0.54 | 0.56 | +0.02 |
| ice time up 2+ min (last 3 vs before) | 1161 | 0.54 | 0.62 | +0.08 |
| ice time down 2+ min | 966 | 0.55 | 0.49 | -0.06 |
| hot: last 5 >= projection + 0.5 | 657 | 0.75 | 0.77 | +0.03 |
| cold: last 5 <= projection - 0.4 | 647 | 0.74 | 0.69 | -0.05 |
| cold and ice time down 1.5+ | 141 | 0.70 | 0.62 | -0.09 |

Wrote /home/runner/work/fantasyhockey/fantasyhockey/data/agm/rules_ledger.json
