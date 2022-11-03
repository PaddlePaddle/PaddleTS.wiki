# Release Highlights for PaddleTS 1.0.0

## New Features

- Support [time series model for anomaly detection](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly).
  PaddleTS provides a collection of abilities such as anomaly detection metrics, visualization analysis, third-party machine learning outlier detect library integration
  Also, PaddleTS involves a set of state-of-the-art models for anomaly detection, see below *New Models* list.
- Support joint training by multiple time series datasets.
  Developers are now able to build time series models by using a list of time series datasets associated with related identifiers such as device ids.
- Support [time series ensemble model](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/ensemble).
- Representation models is now able to solve [time series forecasting tasks] 
  (https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/representation/task/repr_forecasting.py).
- [RNN][RNN Link] now supports categorical type features and static covariates. 
- [TSdataset.load_from_dataframe](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/datasets/tsdataset.py) now requires significant less time than before.
- Support more [time series analyais][time series analysis Link].
    

## New Models

Time series anomaly detection is now availalbe in PaddleTS, refers to the below list:

- [AutoEncoder][AutoEncoder Link]
- [VAE][VAE Link]
- [Anomaly Transformer][Anomaly Transformer Link]


## New Docker Image for PaddleTS 1.0.0 is Ready

registry.baidubce.com/paddlets/paddlets:1.0.0


# Changelog for PaddleTS 1.0.0

Legend for changelogs:

**Feature**: new features that PaddleTS does not support previously.

**Optimization**: an existing feature now either requires less computation or memory.
 
**API Change**: some changes that require you to change your code.

**Fix**: some features that previously did not work as stated in documents, or for reasonable expectations that should now work.

## Changed Models

- [RNN][RNN Link] now supports categorical type features. It also supports using static covariates as features.


## New Models

- [AutoEncoder][AutoEncoder Link]
- [VAE][VAE Link]
- [Anomaly Transformer][Anomaly Transformer Link]

## Changelog

### [paddlets.analysis](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/analysis)

- **Feature** Add []

### [paddlets.datasets](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/datasets)
- **Optimization** [TSDataset.load_from_dataframe][TSDataset.load_from_dataframe Link] is
  25% / 95% faster than previous releases, in the case if the time index of input data is / isn't standard format, respectively.
- **API Change** [TSDataset.load_from_dataframe][TSDataset.load_from_dataframe Link] and [TSDataset.load_from_csv][TSDataset.load_from_csv Link] now accept
  new *group_id* paramter to support multiple time series joint training.
- **API Change** [TSDataset.load_from_dataframe][TSDataset.load_from_dataframe Link] and [TSDataset.load_from_csv][TSDataset.load_from_csv Link] delete
  the old *label_cols* paramter and add the new *label_col* parameter to limit that the TSDataset can only have one label column.

### [paddlets.models](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models)
- **Feature** PaddleTS introduces [AutoEncoder][AutoEncoder Link], [VAE][VAE Link], and [Anomaly Transformer][Anomaly Transformer Link] deep time series models for anomaly detection.
- **Feature** Third-party model integration module [make_ml_model][models.ml_model_wrapper::make_ml_model Link] now supports building anomaly detection models based on third-party library [pyod][pyod Link].
- **API Change** [make_ml_model][models.ml_model_wrapper::make_ml_model Link] module changed from *models.forecasting.ml.ml_model_wrapper::make_ml_model* to *models.ml_model_wrapper::make_ml_model*.
- **API Change** [paddle_base_impl.PaddleBaseModelImpl::fit()][paddle_base_impl Link] now allows the *train_tsdataset* and *valid_tsdataset* parameters to be either one TSDataset or a list of TSDataset instance(s) 
  to support multiple time series joint training.

### [paddlets.pipeline](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/pipeline)

- **API Change** [pipeline.Pipeline::fit()][pipeline Link] now allows the *train_tsdataset* and.*valid_tsdataset* parameters to be either one TSDataset or a list of TSDataset instance(s) 
  to support multiple time series joint training.

### [paddlets.metrics](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics)

- **Feature** PaddleTS introduces [ACC][ACC Link], [Precision][Precision Link], [Recall][Recall Link], [F1][F1 Link] metrics for time series anomaly detection.

### [paddlets.transform](https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/transform)

- **API Change** The [difference][transform.difference Link], [fill][transform.fill Link], [ksigma][transform.ksigma Link], [lag][transform.lag Link], 
  [statistical][transform.statistical Link], [time_feature][transform.time_feature Link] transformations now delete *fit* and *transform* functions, and add
  *fit_one* and *transform_one* functions to perform time series data transformation based on one TSDataset instance.
  


[RNN Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/forecasting/dl/rnn.py
[AutoEncoder Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly/dl/autoencoder.py
[VAE Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly/dl/vae.py
[Anomaly Transformer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/models/anomaly/dl/transformer.py

[ACC Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L193
[Precision Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L228
[Recall Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L263
[F1 Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.0/paddlets/metrics/metrics.py#L298

[TSDataset.load_from_csv Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/datasets/tsdataset.py#L721
[TSDataset.load_from_dataframe Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/datasets/tsdataset.py#L793
[pipeline Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/pipeline/pipeline.py
[models.ml_model_wrapper::make_ml_model Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/ml_model_wrapper.py#L79
[paddle_base_impl Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/forecasting/dl/paddle_base_impl.py
[lgbm Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/forecasting/ml/lgbm.py
[transform.difference Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/transform/difference.py
[transform.fill Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/transform/fill.py
[transform.ksigma Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/transform/ksigma.py
[transform.lag Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/transform/lag.py
[transform.statistical Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/transform/statistical.py
[transform.time_feature Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/transform/time_feature.py
[time series analysis Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/analysis/time_domain.py

[pyod Link]: https://github.com/yzhao062/pyod