# Week 5 : Backtesting and Fair Model Evaluation

During Week 5, I focused on how the forecasting system is evaluated and why the evaluation process needs to represent the real forecasting situation.

Since Pawan predicts a future day, the evaluation must avoid using information that would not have been available when the forecast was issued. A time-aware evaluation process is therefore more suitable than randomly splitting the observations.

I reviewed the purpose of rolling-origin backtesting, in which forecasts are assessed at different points in time using only the information available before each prediction. This provides a more realistic estimate of how the system could perform in operation.

The persistence baseline is also important for interpreting the results. The correction model should be compared with a baseline that uses the same information constraints, so that the comparison is fair.

This week strengthened my understanding of how evaluation design affects the credibility of a forecasting system.
