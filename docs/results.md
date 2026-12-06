# Results

Walk-forward backtest over 2025-04-03 to 2026-12-05,
496 days. The model is refitted from scratch
before each day and only ever sees days strictly before the one
it is predicting. Every row uses the station reading from 2 days before the day being forecast, which is the freshest the feed now publishes in time. There is no shuffled train/test split
anywhere in this project; the rows are a time series and shuffling
them would let the model read its own future.

| Method | n | MAE | RMSE | Bias | Band correct |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Pawan** | 496 | **9.37** | 14.58 | -0.39 | 73% |
| Persistence (textbook) | 470 | 8.26 | 12.49 | -0.21 | 77% |
| Persistence (operational) | 496 | 10.54 | 16.14 | -0.38 | 70% |
| Climatology | 496 | 18.56 | 23.34 | +2.35 | 33% |
| Raw CAMS | 496 | 41.88 | 50.01 | +39.07 | 14% |

## By season

The targets are set per season because the two are different
problems. Calm-season air moves slowly and persistence is hard to
beat; burning season is when a forecast is worth having.

| Season | Days | Pawan MAE | Operational persistence MAE | Skill | Target |
| --- | ---: | ---: | ---: | ---: | :--- |
| Calm (Dec to Sep) | 398 | 8.07 | 9.21 | +12.3% | 10%, met |
| Burning (Oct, Nov) | 98 | 14.62 | 15.97 | +8.5% | 20%, not met |

On the **86** days whose CAMS forecast was recorded live rather than read back from an archive, Pawan's MAE is **11.23** against 10.99 for operational persistence, **-2.2%**. No archive has flattered those days, so if this figure and the totals drift apart, this is the one to believe.

## Skill

- Against operational persistence: **11.1% better** on MAE.
- Against textbook persistence: **13.5% worse** on MAE.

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
| `obs_recent_log` | +0.198 |
| `rh` | -0.171 |
| `cams_log` | +0.163 |
| `temp` | -0.115 |
| `fire_log` | +0.109 |
| `wind_speed` | -0.097 |
| `wind_u` | +0.042 |
| `burning` | +0.034 |
| `wind_v` | -0.006 |


## How old the reading is

The forecast uses the freshest station reading on file, with a
model fitted at exactly that reading's age. The lab scores the
shipped model at every age against persistence given the same
reading. An older reading is a weaker forecast on its own, so the
model's skill over it grows, while the weight the model puts on it
shrinks.

| Reading age | Days | Pawan MAE | Persistence MAE | Skill | Calm | Burning | Weight on the reading |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2 days | 496 | 9.37 | 10.54 | +11.1% | +12.3% | +8.5% | +0.198 |
| 3 days | 485 | 9.76 | 11.49 | +15.1% | +14.7% | +15.8% | +0.171 |
| 4 days | 483 | 10.12 | 12.77 | +20.8% | +21.0% | +20.3% | +0.147 |
| 5 days | 480 | 10.09 | 13.08 | +22.8% | +23.1% | +22.2% | +0.122 |
| 6 days | 478 | 10.28 | 13.52 | +24.0% | +23.9% | +24.3% | +0.094 |
| 7 days | 476 | 10.66 | 14.13 | +24.6% | +26.0% | +21.0% | +0.068 |

## Model comparison

Every candidate is scored on the same 496 days with
the same information: the reading the shipped forecast had, and
training rows only from days already published. Models that could
ship are refitted daily, as the daily job would run them; the
scikit-learn benchmarks weekly. Live MAE comes from the shadow
forecasts every model issues each morning, with the number of
scored days in brackets.

| Model | Kind | MAE | Skill | Calm | Burning | Live MAE | Verdict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| Ridge + smoke terms | linear | 9.17 | +13.0% | +12.8% | +13.6% | 14.39 (14) | Breaks down with 4-day-old readings |
| Ridge + recent error | linear | 9.20 | +12.8% | +14.3% | +9.1% | 16.92 (11) | Not clearly better in burning season |
| **Ridge regression (shipped)** | linear | **9.37** | +11.1% | +12.3% | +8.5% | 14.82 (14) | Shipped |
| Ensemble | ensemble | 9.38 | +11.0% | +12.5% | +7.7% | 13.37 (14) | Benchmark: needs scikit-learn |
| Random forest | tree | 9.76 | +7.4% | +10.5% | +0.2% | 13.04 (14) | Benchmark: needs scikit-learn |
| Analog days | analog | 10.11 | +4.1% | +7.7% | -4.3% | 12.77 (14) | Not clearly better in burning season |
| Gradient boosting | tree | 10.45 | +0.9% | +3.0% | -3.9% | 14.99 (14) | Benchmark: needs scikit-learn |
| Persistence | baseline | 10.54 | +0.0% | +0.0% | +0.0% | 12.15 (14) | Baseline |
| Neural network | neural | 10.57 | -0.2% | -0.6% | +0.6% | 12.61 (14) | Benchmark: needs scikit-learn |
| CAMS rescaled | linear | 14.23 | -35.0% | -26.3% | -55.2% | 29.86 (14) | Not clearly better in burning season |
| Climatology | baseline | 18.77 | -78.0% | -80.8% | -71.4% | 27.53 (14) | Baseline |
| Raw CAMS | baseline | 41.88 | -297.2% | -379.9% | -103.5% | 49.39 (14) | Baseline |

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
| 1 | 2 days | 496 | 9.37 | 10.54 | +11.1% | 376 of 466 |
| 2 | 3 days | 485 | 9.79 | 11.49 | +14.8% | 367 of 455 |
| 3 | 4 days | 483 | 10.20 | 12.77 | +20.2% | 370 of 453 |

## Likely range

The likely range is the middle 80% of the backtest's own errors, taken out of sample and per season, so four days in five should land inside it. Sized only from the days before it, the range held the measured value on **376 of 466** backtest days (81%), and on 72 of 98 in burning season (74%), where the first days of a season have the fewest errors to size from.

## Limitations

What the figures above do not show.

- **Burning season is a small sample.** 98 burning-season days are scored: 55 read back from archives and 43 recorded live. That is one or two seasons at most, and a dry year, a wet one or a shift in when the stubble is burnt would each move these numbers.
- **Band accuracy only means much in burning season.** On calm days almost everything falls in Good, and a method that guessed Good every time would score nearly as well.
- **Archive rows are mildly optimistic.** Rows read back from archives take CAMS and weather from series stitched out of the opening hours of successive model runs, which sit a little closer to what happened than a forecast issued a day ahead. The live-only figure, where there is one, is the check on how much that flatters the totals.
- **The feature set was chosen on calm-season data.** Every change was made for a stated reason and not only because it scored better, but the reasons and the scores were looked at together. This year's burning season, scored live as it happens, is the test nothing here was tuned against.
- **The outlook's backtest is a little kind.** The table keeps one CAMS and weather forecast per day, the day-ahead one, so days two and three are backtested with inputs better than they will have live. Their reading and fire count are moved back properly, which is the larger effect.

<small>Generated from `data/metrics.json`, `data/model.json` and
`data/leaderboard.json`.</small>
