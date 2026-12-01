# Results

Walk-forward backtest over 2025-04-03 to 2026-11-29,
492 days. The model is refitted from scratch
before each day and only ever sees days strictly before the one
it is predicting. Every row uses the station reading from 2 days before the day being forecast, which is the freshest the feed now publishes in time. There is no shuffled train/test split
anywhere in this project; the rows are a time series and shuffling
them would let the model read its own future.

| Method | n | MAE | RMSE | Bias | Band correct |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Pawan** | 492 | **9.30** | 14.50 | -0.25 | 74% |
| Persistence (textbook) | 467 | 8.27 | 12.51 | -0.17 | 77% |
| Persistence (operational) | 492 | 10.54 | 16.17 | -0.30 | 70% |
| Climatology | 492 | 18.41 | 23.18 | +2.67 | 34% |
| Raw CAMS | 492 | 41.73 | 49.85 | +38.89 | 14% |

## By season

The targets are set per season because the two are different
problems. Calm-season air moves slowly and persistence is hard to
beat; burning season is when a forecast is worth having.

| Season | Days | Pawan MAE | Operational persistence MAE | Skill | Target |
| --- | ---: | ---: | ---: | ---: | :--- |
| Calm (Dec to Sep) | 394 | 7.98 | 9.19 | +13.2% | 10%, met |
| Burning (Oct, Nov) | 98 | 14.62 | 15.97 | +8.5% | 20%, not met |

On the **82** days whose CAMS forecast was recorded live rather than read back from an archive, Pawan's MAE is **10.92** against 11.01 for operational persistence, **+0.9%**. No archive has flattered those days, so if this figure and the totals drift apart, this is the one to believe.

## Skill

- Against operational persistence: **11.8% better** on MAE.
- Against textbook persistence: **12.5% worse** on MAE.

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
| `cams_log` | +0.160 |
| `rh` | -0.151 |
| `obs_recent_log` | +0.147 |
| `fire_log` | +0.131 |
| `temp` | -0.096 |
| `wind_speed` | -0.086 |
| `wind_u` | +0.055 |
| `burning` | +0.040 |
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
| Ridge + recent error | linear | 9.09 | +13.6% | +15.4% | +9.3% | 15.25 (7) | Not clearly better in burning season |
| Ridge + smoke terms | linear | 9.10 | +13.6% | +13.4% | +13.9% | 14.02 (10) | Breaks down with 4-day-old readings |
| **Ridge regression (shipped)** | linear | **9.27** | +11.9% | +13.2% | +8.7% | 13.19 (10) | Shipped |
| Ensemble | ensemble | 9.32 | +11.4% | +13.1% | +7.5% | 12.25 (10) | Benchmark: needs scikit-learn |
| Random forest | tree | 9.71 | +7.7% | +11.3% | -0.7% | 11.11 (10) | Benchmark: needs scikit-learn |
| Analog days | analog | 10.06 | +4.4% | +8.2% | -4.7% | 12.00 (10) | Not clearly better in burning season |
| Gradient boosting | tree | 10.43 | +0.9% | +3.1% | -4.4% | 14.72 (10) | Benchmark: needs scikit-learn |
| Neural network | neural | 10.51 | +0.1% | -0.2% | +0.8% | 12.54 (10) | Benchmark: needs scikit-learn |
| Persistence | baseline | 10.52 | +0.0% | +0.0% | +0.0% | 11.39 (10) | Baseline |
| CAMS rescaled | linear | 13.98 | -32.9% | -24.2% | -53.2% | 29.42 (10) | Not clearly better in burning season |
| Climatology | baseline | 18.62 | -77.0% | -78.8% | -72.8% | 23.68 (10) | Baseline |
| Raw CAMS | baseline | 41.61 | -295.5% | -378.8% | -100.1% | 44.92 (10) | Baseline |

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
| 1 | 4 days | 480 | 10.06 | 12.77 | +21.2% | 369 of 450 |
| 2 | 5 days | 477 | 9.82 | 13.09 | +25.0% | 366 of 447 |
| 3 | 6 days | 474 | 10.09 | 13.51 | +25.3% | 365 of 444 |

## Likely range

The likely range is the middle 80% of the backtest's own errors, taken out of sample and per season, so four days in five should land inside it. Sized only from the days before it, the range held the measured value on **369 of 450** backtest days (82%), and on 65 of 93 in burning season (70%), where the first days of a season have the fewest errors to size from.

## Limitations

What the figures above do not show.

- **Burning season is a small sample.** 98 burning-season days are scored: 55 read back from archives and 43 recorded live. That is one or two seasons at most, and a dry year, a wet one or a shift in when the stubble is burnt would each move these numbers.
- **Band accuracy only means much in burning season.** On calm days almost everything falls in Good, and a method that guessed Good every time would score nearly as well.
- **Archive rows are mildly optimistic.** Rows read back from archives take CAMS and weather from series stitched out of the opening hours of successive model runs, which sit a little closer to what happened than a forecast issued a day ahead. The live-only figure, where there is one, is the check on how much that flatters the totals.
- **The feature set was chosen on calm-season data.** Every change was made for a stated reason and not only because it scored better, but the reasons and the scores were looked at together. This year's burning season, scored live as it happens, is the test nothing here was tuned against.
- **The outlook's backtest is a little kind.** The table keeps one CAMS and weather forecast per day, the day-ahead one, so days two and three are backtested with inputs better than they will have live. Their reading and fire count are moved back properly, which is the larger effect.

<small>Generated from `data/metrics.json`, `data/model.json` and
`data/leaderboard.json`.</small>
