# Racing and Football Prediction Models

Research notes for two objective-data prediction models: Hong Kong horse racing and European football (Champions League, Premier League, Ligue 1).

## Honest status

Neither model has proven sustainable profitability.

- Horse racing: five-season sequential walk-forward backtest showed a 23% top-pick win rate and the winner in the model top three in 49% of races, but value-bet ROI was about -31%. A later version (conditional logit blended with the market) learned a market-blend weight of zero for the model, meaning it carried no information beyond the market, and ROI by bet type remained negative.
- Football: a 1,306-match walk-forward backtest returned about +3.0% ROI at market-average odds. That is not proof of profit at any specific bookmaker, whose odds are usually lower.

These are testing/research models, not betting advice and not a claim of an edge.

## Method (shared)

1. Rate/score first without looking at odds; convert to probabilities.
2. Compare fair odds with market odds; only then judge value.
3. Allocate stakes by value, minimum unit while testing, within fixed caps.
4. Every backtest is sequential walk-forward: only pre-event data, record the prediction, then reveal the result.
5. Audit for lookahead leakage; report only completed backtests, with coverage and calibration.
6. Attach a calibration warning to every expected-value figure; a very large EV is treated as overconfidence, not opportunity.

See `horse-racing.md` and `football.md` for model details.
