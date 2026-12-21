# Football Model

Competitions: Champions League, Premier League, Ligue 1 only.

## Rating
- Elo with opponent strength; attack/defence strength blended with expected goals where available; recent form; home/away splits; rest days and schedule density.
- Dixon-Coles low-score correction with time decay; pi-rating with separate home/away ratings; market consensus comparison; market-efficiency findings raise the value threshold and keep correct score as reference only.
- Missing inputs (xG, injuries, lineups) labelled missing, never silently neutral.

## Value
- Home/draw/away, totals and handicap probabilities computed before odds.
- Minimum acceptable odds stated for every pick (EV threshold 8%), rounded up to two decimals; below it, no bet.
- Quarter lines account for pushes and half win/loss in the minimum-odds calculation.
- At most one pick per match. EV above 25% is a calibration warning and blocked from following.
- Odds source named on every recommendation and backtest; single-bookmaker odds are not a market consensus.

## Backtest results (walk-forward)
- 1,306 matches: ROI about +3.0% at market-average odds.
- This is not proof of profitability at a specific bookmaker with lower odds; live screen odds come from a single bookmaker feed and must be rechecked against the bookmaker actually used.
