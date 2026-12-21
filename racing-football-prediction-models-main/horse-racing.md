# Hong Kong Horse Racing Model

## Scoring
- Objective data only; subjective comments and popularity indexes are excluded.
- Each runner scored from its past 12 months: body weight, going, weather, course, distance, draw, carried weight, class, rest days, sectional times, pace shape.
- Jockey ability as a multiplier estimated against expectation by rating band; trainer form and jockey-trainer combination measured the same way.
- Career starts, racing density/fatigue, rest patterns, age curve, weight trend vs winning weight, veterinary/incident records, trials/trackwork, gear changes.
- Missing fields widen uncertainty and lower the confidence label; gaps are never filled with invented values.

## Value
- Win/place probabilities computed before odds; fair odds compared with market odds.
- Place probabilities normalised to the number of places paid.
- EV figures carry a calibration warning; probabilities shrunk toward the market until calibration is proven.
- Quartet only at genuinely high confidence, minimum/half unit, hit probability stated.

## Backtest results (walk-forward)
- Five seasons: top pick won 23%, winner in model top three 49%, place rate 51%, value-bet ROI about -31%.
- Version 4.0 (conditional logit, market blend): learned model blend weight 0 (no information beyond market), ROI negative for every bet type, value ROI about -20%.
- Conclusion so far: the model shortlists genuinely but is not profitable. EV estimates are overconfident.

## Data limits
- Offline history database with known coverage gaps (some historical meetings and official ratings incomplete); methods needing ratings stay out until coverage exists.
- Proxy odds labelled as proxy where historical odds for a bet type are unavailable.
