# Week 4 : Feature Preparation and Data Quality Checks

During Week 4, I focused on how the project prepares its input data for forecasting and the importance of keeping the different sources aligned.

Pawan uses station observations, CAMS forecast values, meteorological information, and fire-detection data. Since these sources may have different reporting schedules and formats, the feature preparation stage needs to handle missing values and timing carefully.

I reviewed how features are assembled for a forecast and why the information available at the forecast issue time must be distinguished from data that becomes available later. This is particularly important for observations and satellite fire detections, which can have publication delays.

I also considered how data-quality checks can help identify incomplete or unreliable inputs before they are used by the forecasting model. Such checks are important because errors in the input dataset can directly affect the prediction.

This week helped me understand the feature-preparation stage as a key part of the forecasting pipeline, rather than treating modelling as an isolated task.
