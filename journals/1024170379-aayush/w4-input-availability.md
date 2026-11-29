# Week 4 : Data Pipeline and Input Availability

During Week 4, I focused on understanding the reliability requirements of the data pipeline and the availability of the inputs used by Pawan.

The project combines observations and external forecast sources, and these sources do not necessarily update at the same time. This means the pipeline must account for missing or delayed information instead of assuming that every input is always available.

I reviewed how the data ingestion and feature preparation stages contribute to the forecasting process. The data needs to be collected and organized in a consistent format before the model can use it.

I also considered the importance of distinguishing between a source that temporarily has no new data and a source that is not functioning as expected. Monitoring data availability is useful for diagnosing issues in a recurring workflow.

This week helped me understand why data pipeline reliability is an important part of the system's overall correctness.
