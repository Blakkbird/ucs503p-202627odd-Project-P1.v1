# Results

Walk-forward backtest over 2025-04-03 to 2026-12-30,
506 days. The model is refitted from scratch
before each day and only ever sees days strictly before the one
it is predicting. Every row uses the station reading from 2 days before the day being forecast, which is the freshest the feed now publishes in time. There is no shuffled train/test split
anywhere in this project; the rows are a time series and shuffling
them would let the model read its own future.

| Method | n | MAE | RMSE | Bias | Band correct |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Pawan** | 506 | **9.30** | 14.47 | -0.39 | 74% |
| Persistence (textbook) | 477 | 8.30 | 12.49 | -0.23 | 77% |
| Persistence (operational) | 506 | 10.65 | 16.27 | -0.28 | 70% |
| Climatology | 506 | 18.37 | 23.17 | +2.30 | 34% |
| Raw CAMS | 506 | 41.82 | 49.88 | +39.06 | 14% |

## By season

The targets are set per season because the two are different
problems. Calm-season air moves slowly and persistence is hard to
beat; burning season is when a forecast is worth having.

| Season | Days | Pawan MAE | Operational persistence MAE | Skill | Target |
| --- | ---: | ---: | ---: | ---: | :--- |
| Calm (Dec to Sep) | 408 | 8.02 | 9.37 | +14.4% | 10%, met |
| Burning (Oct, Nov) | 98 | 14.62 | 15.97 | +8.5% | 20%, not met |

On the **96** days whose CAMS forecast was recorded live rather than read back from an archive, Pawan's MAE is **10.67** against 11.48 for operational persistence, **+7.1%**. No archive has flattered those days, so if this figure and the totals drift apart, this is the one to believe.

## Skill

- Against operational persistence: **12.7% better** on MAE.
- Against textbook persistence: **12.1% worse** on MAE.

The two baselines are both persistence, and the difference
between them is the whole argument.

**Operational persistence** repeats the freshest reading the CPCB
feed had published when the forecast went out, two days old at the
reference age. That is the same information Pawan has, so it is a
fair comparison, and it is what the forecast is worth to somebody
deciding whether to run outside tomorrow.

**Textbook persistence** uses yesterday's reading. Nobody has
yesterday's reading when the forecast goes out. It is reported
because it is the figure quoted in the proposal, and because it
marks the ceiling: the gap between the two baselines is the cost
of the publication lag, and closing it needs a faster feed rather
than a better model.

## What the model weighs

Fitted on 40+ rows, in log space,
with the penalty chosen inside each fit on a held-out tail.
Weights are on standardised inputs, so their sizes can be
compared with each other but not read as physics.

| Feature | Weight |
| --- | ---: |
| `rh` | -0.187 |
| `cams_log` | +0.175 |
| `obs_recent_log` | +0.148 |
| `fire_log` | +0.131 |
| `temp` | -0.130 |
| `wind_speed` | -0.107 |
| `wind_u` | +0.052 |
| `burning` | +0.035 |
| `wind_v` | +0.000 |


## How old the reading is

The forecast uses the freshest station reading on file, with a
model fitted at exactly that reading's age. The lab scores the
shipped model at every age against persistence given the same
reading. An older reading is a weaker forecast on its own, so the
model's skill over it grows, while the weight the model puts on it
shrinks.

| Reading age | Days | Pawan MAE | Persistence MAE | Skill | Calm | Burning | Weight on the reading |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2 days | 504 | 9.30 | 10.62 | +12.4% | +14.1% | +8.5% | +0.196 |
| 3 days | 493 | 9.69 | 11.59 | +16.4% | +16.6% | +15.8% | +0.169 |
| 4 days | 491 | 10.02 | 12.87 | +22.2% | +22.9% | +20.3% | +0.147 |
| 5 days | 489 | 10.02 | 13.31 | +24.7% | +25.7% | +22.2% | +0.111 |
| 6 days | 488 | 10.18 | 13.78 | +26.1% | +26.8% | +24.3% | +0.093 |
| 7 days | 485 | 10.58 | 14.33 | +26.2% | +28.1% | +21.0% | +0.067 |

## Model comparison

Every candidate is scored on the same 504 days with
the same information: the reading the shipped forecast had, and
training rows only from days already published. Models that could
ship are refitted daily, as the daily job would run them; the
scikit-learn benchmarks weekly. Live MAE comes from the shadow
forecasts every model issues each morning, with the number of
scored days in brackets.

| Model | Kind | MAE | Skill | Calm | Burning | Live MAE | Verdict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| Ridge + smoke terms | linear | 9.10 | +14.3% | +14.6% | +13.6% | 10.82 (29) | Breaks down with 4-day-old readings |
| Ridge + recent error | linear | 9.14 | +13.9% | +15.9% | +9.1% | 11.93 (26) | Not clearly better in burning season |
| **Ridge regression (shipped)** | linear | **9.30** | +12.4% | +14.1% | +8.5% | 11.29 (29) | Shipped |
| Ensemble | ensemble | 9.31 | +12.3% | +14.2% | +7.7% | 10.38 (29) | Benchmark: needs scikit-learn |
| Random forest | tree | 9.71 | +8.6% | +12.0% | +0.2% | 10.96 (29) | Benchmark: needs scikit-learn |
| Analog days | analog | 10.04 | +5.4% | +9.4% | -4.3% | 10.01 (29) | Not clearly better in burning season |
| Gradient boosting | tree | 10.41 | +1.9% | +4.4% | -3.9% | 11.76 (29) | Benchmark: needs scikit-learn |
| Neural network | neural | 10.47 | +1.4% | +1.7% | +0.6% | 9.38 (29) | Benchmark: needs scikit-learn |
| Persistence | baseline | 10.62 | +0.0% | +0.0% | +0.0% | 15.76 (29) | Baseline |
| CAMS rescaled | linear | 14.32 | -34.9% | -26.5% | -55.2% | 26.09 (29) | Not clearly better in burning season |
| Climatology | baseline | 18.62 | -75.4% | -77.1% | -71.4% | 18.75 (29) | Baseline |
| Raw CAMS | baseline | 41.81 | -293.8% | -372.5% | -103.5% | 46.73 (29) | Baseline |

A challenger replaces the shipped model only when it is at least
3 points of skill better in
burning season, no more than 2
points worse in calm season, within
5% of the shipped model's error
at every reading age from two to five days, and no worse over
20 live days. The first two thresholds were
written down in week 7, before any candidate was scored against
them. The age test was added when the smoke terms passed at two
days and broke down at four.

## Three-day outlook

Days two and three come from the same reading as tomorrow, so it is
a day or two older relative to them, and each horizon has its own
model fitted at that age.

| Days ahead | Reading age | Days | Pawan MAE | Persistence MAE | Skill | Range held |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 4 days | 492 | 10.04 | 12.87 | +22.0% | 379 of 462 |
| 2 | 5 days | 491 | 9.79 | 13.38 | +26.8% | 378 of 461 |
| 3 | 6 days | 490 | 10.08 | 13.87 | +27.3% | 380 of 460 |

## Likely range

The likely range is the middle 80% of the backtest's own errors, taken out of sample and per season, so four days in five should land inside it. Sized only from the days before it, the range held the measured value on **379 of 462** backtest days (82%), and on 65 of 93 in burning season (70%), where the first days of a season have the fewest errors to size from.

## Limitations

What the figures above do not show.

- **Burning season is a small sample.** 98 burning-season days are scored: 55 read back from archives and 43 recorded live. That is one or two seasons at most, and a dry year, a wet one or a shift in when the stubble is burnt would each move these numbers.
- **Band accuracy only means much in burning season.** On calm days almost everything falls in Good, and a method that guessed Good every time would score nearly as well.
- **Archive rows are mildly optimistic.** Rows read back from archives take CAMS and weather from series stitched out of the opening hours of successive model runs, which sit a little closer to what happened than a forecast issued a day ahead. The live-only figure, where there is one, is the check on how much that flatters the totals.
- **The feature set was chosen on calm-season data.** Every change was made for a stated reason and not only because it scored better, but the reasons and the scores were looked at together. This year's burning season, scored live as it happens, is the test nothing here was tuned against.
- **The outlook's backtest is a little kind.** The table keeps one CAMS and weather forecast per day, the day-ahead one, so days two and three are backtested with inputs better than they will have live. Their reading and fire count are moved back properly, which is the larger effect.

<small>Generated from `data/metrics.json`, `data/model.json` and
`data/leaderboard.json`.</small>
