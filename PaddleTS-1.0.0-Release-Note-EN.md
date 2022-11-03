# Release Highlights for PaddleTS 1.0.0

## New Features

- Support [time series model for anomaly detection][anomaly Link].
  PaddleTS provides a collection of abilities such as anomaly detection metrics, visualization analysis, third-party library integration, etc.
  Meanwhile, PaddleTS involves a set of state-of-the-art models for anomaly detection, see below **New Models** list.
- Support joint training by multiple time series datasets.
  Developers are now able to build time series models by using a list of time series datasets associated with related identifiers such as device ids.
- Support [time series ensemble model][ensemble module Link].
- Representation models is now able to solve [time series forecasting tasks][repr task Link].
- [RNN][RNN Link] now supports categorical type features and static covariates. 
- [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] now requires significant less time than before.
- More [time series analysis][analysis module Link].
    

## New Models

Time series anomaly detection is now availalbe in PaddleTS, below are newly released models:

- [AutoEncoder(AE)][AutoEncoder Link]
- [Variational AutoEncoder(VAE)][VAE Link]
- [Anomaly Transformer][Anomaly Transformer Link]


## CPU & GPU Capable Docker Images for PaddleTS 1.0.0

- registry.baidubce.com/paddlets/paddlets:1.0.0
- registry.baidubce.com/paddlets/paddlets:1.0.0-gpu-paddle2.3.0-cuda11.2-cudnn8
- registry.baidubce.com/paddlets/paddlets:1.0.0-gpu-paddle2.3.1-cuda11.2-cudnn8
- registry.baidubce.com/paddlets/paddlets:1.0.0-gpu-paddle2.3.2-cuda11.2-cudnn8


# Changelog for PaddleTS 1.0.0

Legend for changelogs:

**Feature**: new features that PaddleTS does not support previously.

**Optimization**: an existing feature now either requires less computation or memory.
 
**API Change**: some changes that require you to change your code.

**Fix**: some features that previously did not work as stated in documents, or for reasonable expectations that should now work.


## Changelog

### [paddlets.analysis][analysis module Link]

- **Feature** Add [Seasonality][Seasonality Link], [Auto-correlation Function(ACF)][ACF Link], [Correlation][Correlation Link] time series analysis.

### [paddlets.automl][automl module Link]

- **API Change** [autots.AutoTS::fit()][autots.fit Link] now allows the *train_tsdataset* and *valid_tsdataset* parameters to be either one TSDataset or a list of TSDataset instance(s) 
  to support multiple time series joint training.

### [paddlets.datasets][datasets module Link]
- **Optimization** [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] is
  25% / 95% faster than previous releases, in the case if the time index of input data is / isn't standard format, respectively.
- **API Change** [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] and [TSDataset.load_from_csv()][TSDataset.load_from_csv Link] now accept
  new *group_id* parameter to support multiple time series joint training.
- **API Change** [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] and [TSDataset.load_from_csv()][TSDataset.load_from_csv Link] delete
  the old *label_cols* parameter and add the new *label_col* parameter to limit that the TSDataset can only have one label column.

### [paddlets.models][models module Link]
- **Feature** PaddleTS introduces [AutoEncoder][AutoEncoder Link], [VAE][VAE Link], and [Anomaly Transformer][Anomaly Transformer Link] deep time series models for anomaly detection.
- **Feature** Third-party model integration module [make_ml_model][models.ml_model_wrapper::make_ml_model Link] now supports building anomaly detection models based on third-party library [pyod][pyod Link].
- **Feature** [RNN][RNN Link] now supports categorical type features. It also supports using static covariates as features.
- **API Change** [make_ml_model][models.ml_model_wrapper::make_ml_model Link] module changed from *models.forecasting.ml.ml_model_wrapper::make_ml_model* to *models.ml_model_wrapper::make_ml_model*.
- **API Change** [paddle_base_impl.PaddleBaseModelImpl::fit()][paddle_base_impl.PaddleBaseImpl::fit Link] now allows the *train_tsdataset* and *valid_tsdataset* parameters to be either one TSDataset or a list of TSDataset instance(s) 
  to support multiple time series joint training.

### [paddlets.ensemble][ensemble module Link]

- **Feature** PaddleTS now supports time series model ensemble with two types of ensemble forecaster, [StackingEnsembleForecaster][StackingEnsembleForecaster Link] and [WeightingEnsembleForecaster][WeightingEnsembleForecaster Link] proposed.

### [paddlets.pipeline][pipeline module Link]

- **API Change** [pipeline.Pipeline::fit()][pipeline.Pipeline::fit() Link] now allows the *train_tsdataset* and.*valid_tsdataset* parameters to be either one TSDataset or a list of TSDataset instance(s) 
  to support multiple time series joint training.

### [paddlets.metrics][metrics module Link]

- **Feature** PaddleTS introduces [ACC][ACC Link], [Precision][Precision Link], [Recall][Recall Link], [F1][F1 Link] metrics for time series anomaly detection.

### [paddlets.transform][transform module Link]

- **API Change** The [difference][transform.difference Link], [fill][transform.fill Link], [ksigma][transform.ksigma Link], [lag][transform.lag Link], 
  [statistical][transform.statistical Link], [time_feature][transform.time_feature Link] transformations now delete *fit* and *transform* functions, and add
  *fit_one* and *transform_one* functions to perform time series data transformation based on one TSDataset instance.

### [paddlets.utils][utils module Link]

- **Feature** [utils::plot_anoms()][plot_anoms Link] supports plotting time series anomaly features and labels.


[analysis module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/analysis
[Seasonality Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/analysis/time_domain.py#L24
[ACF Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/analysis/time_domain.py#L225
[Correlation Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/analysis/time_domain.py#L355

[automl module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/automl
[autots.fit Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/automl/autots.py#L179

[datasets module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/datasets
[TSDataset.load_from_csv Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/datasets/tsdataset.py#L769
[TSDataset.load_from_dataframe Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/datasets/tsdataset.py#L846

[ensemble module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/ensemble
[StackingEnsembleForecaster Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/ensemble/stacking_ensemble_forecaster.py
[WeightingEnsembleForecaster Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/ensemble/weighting_ensemble_forecaster.py

[metrics module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics
[ACC Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L193
[Precision Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L228
[Recall Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L263
[F1 Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L298

[models module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models
[anomaly Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly
[RNN Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/forecasting/dl/rnn.py
[AutoEncoder Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly/dl/autoencoder.py
[VAE Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly/dl/vae.py
[Anomaly Transformer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly/dl/anomaly_transformer.py
[pyod Link]: https://github.com/yzhao062/pyod
[models.ml_model_wrapper::make_ml_model Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/ml_model_wrapper.py#L881
[paddle_base_impl.PaddleBaseImpl::fit Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/forecasting/dl/paddle_base_impl.py#L324
[repr task Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/representation/task/repr_forecasting.py

[pipeline module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/pipeline
[pipeline.Pipeline::fit() Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/pipeline/pipeline.py#L70

[transform module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform
[transform.difference Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform/difference.py
[transform.fill Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform/fill.py
[transform.ksigma Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform/ksigma.py
[transform.lag Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform/lag.py
[transform.statistical Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform/statistical.py
[transform.time_feature Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform/time_feature.py

[utils module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/utils
[plot_anoms Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/utils/utils.py##L265