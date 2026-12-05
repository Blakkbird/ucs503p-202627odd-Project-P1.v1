# Results

Walk-forward backtest over 2025-04-03 to 2026-12-04,
495 days. The model is refitted from scratch
before each day and only ever sees days strictly before the one
it is predicting. Every row uses the station reading from 2 days before the day being forecast, which is the freshest the feed now publishes in time. There is no shuffled train/test split
anywhere in this project; the rows are a time series and shuffling
them would let the model read its own future.

| Method | n | MAE | RMSE | Bias | Band correct |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Pawan** | 495 | **9.31** | 14.48 | -0.31 | 74% |
| Persistence (textbook) | 469 | 8.25 | 12.49 | -0.18 | 77% |
| Persistence (operational) | 495 | 10.53 | 16.14 | -0.34 | 70% |
| Climatology | 495 | 18.50 | 23.26 | +2.46 | 33% |
| Raw CAMS | 495 | 41.92 | 50.05 | +39.10 | 14% |

## By season

The targets are set per season because the two are different
problems. Calm-season air moves slowly and persistence is hard to
beat; burning season is when a forecast is worth having.

| Season | Days | Pawan MAE | Operational persistence MAE | Skill | Target |
| --- | ---: | ---: | ---: | ---: | :--- |
| Calm (Dec to Sep) | 397 | 8.00 | 9.18 | +12.9% | 10%, met |
| Burning (Oct, Nov) | 98 | 14.62 | 15.97 | +8.5% | 20%, not met |

On the **85** days whose CAMS forecast was recorded live rather than read back from an archive, Pawan's MAE is **10.90** against 10.89 for operational persistence, **-0.1%**. No archive has flattered those days, so if this figure and the totals drift apart, this is the one to believe.

## Skill

- Against operational persistence: **11.6% better** on MAE.
- Against textbook persistence: **12.8% worse** on MAE.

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
| `obs_recent_log` | +0.188 |
| `cams_log` | +0.151 |
| `rh` | -0.139 |
| `fire_log` | +0.113 |
| `temp` | -0.091 |
| `wind_speed` | -0.077 |
| `wind_u` | +0.046 |
| `burning` | +0.038 |
| `wind_v` | -0.021 |


## How old the reading is

The forecast uses the freshest station reading on file, with a
model fitted at exactly that reading's age. The lab scores the
shipped model at every age against persistence given the same
reading. An older reading is a weaker forecast on its own, so the
model's skill over it grows, while the weight the model puts on it
shrinks.

| Reading age | Days | Pawan MAE | Persistence MAE | Skill | Calm | Burning | Weight on the reading |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2 days | 491 | 9.27 | 10.52 | +11.9% | +13.2% | +8.7% | +0.187 |
| 3 days | 481 | 9.66 | 11.52 | +16.1% | +15.9% | +16.6% | +0.165 |
| 4 days | 479 | 10.03 | 12.74 | +21.2% | +21.6% | +20.4% | +0.147 |
| 5 days | 476 | 10.06 | 13.09 | +23.1% | +23.3% | +22.8% | +0.122 |
| 6 days | 473 | 10.20 | 13.52 | +24.6% | +24.6% | +24.6% | +0.106 |
| 7 days | 471 | 10.57 | 14.20 | +25.5% | +27.1% | +21.6% | +0.086 |

## Model comparison

Every candidate is scored on the same 491 days with
the same information: the reading the shipped forecast had, and
training rows only from days already published. Models that could
ship are refitted daily, as the daily job would run them; the
scikit-learn benchmarks weekly. Live MAE comes from the shadow
forecasts every model issues each morning, with the number of
scored days in brackets.

| Model | Kind | MAE | Skill | Calm | Burning | Live MAE | Verdict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| Ridge + recent error | linear | 9.09 | +13.6% | +15.4% | +9.3% | 14.48 (10) | Not clearly better in burning season |
| Ridge + smoke terms | linear | 9.10 | +13.6% | +13.4% | +13.9% | 12.81 (13) | Breaks down with 4-day-old readings |
| **Ridge regression (shipped)** | linear | **9.27** | +11.9% | +13.2% | +8.7% | 12.92 (13) | Shipped |
| Ensemble | ensemble | 9.32 | +11.4% | +13.1% | +7.5% | 12.24 (13) | Benchmark: needs scikit-learn |
| Random forest | tree | 9.71 | +7.7% | +11.3% | -0.7% | 11.88 (13) | Benchmark: needs scikit-learn |
| Analog days | analog | 10.06 | +4.4% | +8.2% | -4.7% | 11.97 (13) | Not clearly better in burning season |
| Gradient boosting | tree | 10.43 | +0.9% | +3.1% | -4.4% | 14.84 (13) | Benchmark: needs scikit-learn |
| Neural network | neural | 10.51 | +0.1% | -0.2% | +0.8% | 11.26 (13) | Benchmark: needs scikit-learn |
| Persistence | baseline | 10.52 | +0.0% | +0.0% | +0.0% | 11.60 (13) | Baseline |
| CAMS rescaled | linear | 13.98 | -32.9% | -24.2% | -53.2% | 32.09 (13) | Not clearly better in burning season |
| Climatology | baseline | 18.62 | -77.0% | -78.8% | -72.8% | 25.84 (13) | Baseline |
| Raw CAMS | baseline | 41.61 | -295.5% | -378.8% | -100.1% | 51.45 (13) | Baseline |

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
| 1 | 2 days | 495 | 9.31 | 10.53 | +11.6% | 376 of 465 |
| 2 | 3 days | 484 | 9.73 | 11.48 | +15.3% | 367 of 454 |
| 3 | 4 days | 482 | 10.13 | 12.76 | +20.6% | 370 of 452 |

## Likely range

The likely range is the middle 80% of the backtest's own errors, taken out of sample and per season, so four days in five should land inside it. Sized only from the days before it, the range held the measured value on **376 of 465** backtest days (81%), and on 72 of 98 in burning season (74%), where the first days of a season have the fewest errors to size from.

## Limitations

What the figures above do not show.

- **Burning season is a small sample.** 98 burning-season days are scored: 55 read back from archives and 43 recorded live. That is one or two seasons at most, and a dry year, a wet one or a shift in when the stubble is burnt would each move these numbers.
- **Band accuracy only means much in burning season.** On calm days almost everything falls in Good, and a method that guessed Good every time would score nearly as well.
- **Archive rows are mildly optimistic.** Rows read back from archives take CAMS and weather from series stitched out of the opening hours of successive model runs, which sit a little closer to what happened than a forecast issued a day ahead. The live-only figure, where there is one, is the check on how much that flatters the totals.
- **The feature set was chosen on calm-season data.** Every change was made for a stated reason and not only because it scored better, but the reasons and the scores were looked at together. This year's burning season, scored live as it happens, is the test nothing here was tuned against.
- **The outlook's backtest is a little kind.** The table keeps one CAMS and weather forecast per day, the day-ahead one, so days two and three are backtested with inputs better than they will have live. Their reading and fire count are moved back properly, which is the larger effect.

<small>Generated from `data/metrics.json`, `data/model.json` and
`data/leaderboard.json`.</small>
