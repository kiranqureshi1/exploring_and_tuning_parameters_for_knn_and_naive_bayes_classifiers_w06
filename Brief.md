# Exploring and Tuning Parameters for KNN and Naïve Bayes Classifiers

This workshop gives you hands-on practice building baseline classifiers with
K-Nearest Neighbors (KNN) and Naïve Bayes (NB), then tuning key parameters to
see how they affect performance. You will load and preprocess a classification
dataset, run initial models, adjust parameters one at a time, and evaluate
results with standard metrics to develop intuition about why certain settings
help or hurt accuracy.

## Objectives

By the end of this workshop, you will be able to:

- Load & preprocess a tabular classification dataset and set up a reproducible
  train/test split.
- Train baseline models for KNN and Naïve Bayes and generate predictions.
- Tune model parameters (e.g., `n_neighbors`, weighting, distance metric for
  KNN; NB variant and smoothing) and observe their impact on accuracy,
  precision, recall, and F1-score.
- Document findings clearly with short explanations and supporting
  tables/plots (e.g., confusion matrix; optional ROC-AUC and
  cross-validation).
