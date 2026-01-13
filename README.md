# Dengue-Forecasting-LSTM
# Dengue Case Forecasting Using LSTM

## Overview
Dengue fever is a recurring public health challenge in many tropical and developing regions,
including Bangladesh. Timely forecasting of dengue cases can support early preparedness
and better allocation of healthcare resources.

This project explores the use of a Long Short-Term Memory (LSTM) neural network
to model and forecast dengue case trends from historical time-series data.

## Dataset
- Publicly available dengue surveillance dataset
- Time-series case counts (weekly/monthly)
- Data preprocessing included normalization and sequence generation

## Methodology
- Exploratory data analysis of dengue trends
- Time-series framing for supervised learning
- LSTM-based neural network implementation
- Model evaluation using prediction error metrics

## Results
The model demonstrates the ability to capture temporal patterns and seasonal trends
in dengue case data, highlighting the potential of deep learning approaches
for public health forecasting tasks.

## Challenges
- Limited dataset size and regional variability
- Risk of overfitting in time-series neural networks
- Selection of appropriate sequence length

## User Interface (Optional Layer)
To improve interpretability for non-technical users, a lightweight user interface
was implemented to visualize:
- Historical dengue case trends
- Model predictions over time
- Actual vs predicted comparisons

The UI was designed to support understanding of model outputs rather than model performance.

## Future Work
- Incorporating climate and environmental variables
- Extending the model to multi-region forecasting
- Improving UI for real-time monitoring and deployment

## Key Takeaway
This project represents an effort to bridge machine learning techniques with
real-world public health applications, emphasizing both technical modeling
and practical interpretability.
