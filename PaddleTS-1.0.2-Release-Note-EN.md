# Release Highlights for PaddleTS 1.0.2

## New Models

PaddleTS releases new time series representation model(s):

- [Contrastive Learning of Disentangled Seasonal-trend Representations(CoST)][CoST Link]


## CPU & GPU Capable Docker Images for PaddleTS

- registry.baidubce.com/paddlets/paddlets:1.0.2
- registry.baidubce.com/paddlets/paddlets:1.0.2-gpu-cuda11.2-cudnn8

Pulling `latest` tag will get 1.0.2 release now.
- registry.baidubce.com/paddlets/paddlets:latest
- registry.baidubce.com/paddlets/paddlets:latest-gpu-cuda11.2-cudnn8


# Changelog for PaddleTS 1.0.2

Legend for changelogs:

**Feature**: new features that PaddleTS does not support previously.

**Optimization**: an existing feature now either requires less computation or memory.
 
**API Change**: some changes that require you to change your code.

**Fix**: some features that previously did not work as stated in documents, or for reasonable expectations that should now work.


## Changelog

### [paddlets.automl][automl module Link]

- **API Change** [autots.AutoTS::fit()][autots.fit Link] removes old *n_trails* parameter and replace it with new *n_trials* parameter.
- **Optimization** [automl.search_space_configer][automl.search_space_configer Link] optimizes default search space for [TCN][TCN Link] deep time series forecasting model.

### [paddlets.models][models module Link]
- **Feature** PaddleTS introduces [Contrastive Learning of Disentangled Seasonal-trend Representations(CoST)][CoST Link] deep time series representation model.
- **API Change** [models.forecasting.dl.nbeats.NBEATSModel][NBEATS Link] replace *num_blocks* parameter type from old *int* with new *Union[int, List[int]]* to support more general use case.
  Thanks [2Bear](https://github.com/2Bear) for the contribution at [#245](https://github.com/PaddlePaddle/PaddleTS/pull/245).
- **Feature** PaddleTS now supports using newly released representation model [CoST][CoST Link] to solve [time series forecasting task][repr task Link].

### [paddlets.metrics][metrics module Link]

- **Fix** Some internal issue for [metrics][metrics base Link] is now fixed. [#240](https://github.com/PaddlePaddle/PaddleTS/pull/240) by [YaoShuai](https://github.com/a10210532).


[analysis module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/analysis
[Seasonality Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/analysis/time_domain.py#L24
[ACF Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/analysis/time_domain.py#L225
[Correlation Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/analysis/time_domain.py#L355

[automl module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/automl
[autots.fit Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/automl/autots.py#L179
[automl.search_space_configer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/automl/search_space_configer.py#L348

[datasets module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/datasets
[TSDataset.load_from_csv Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/datasets/tsdataset.py#L769
[TSDataset.load_from_dataframe Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/datasets/tsdataset.py#L846

[ensemble module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/ensemble
[StackingEnsembleForecaster Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/ensemble/stacking_ensemble_forecaster.py
[WeightingEnsembleForecaster Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/ensemble/weighting_ensemble_forecaster.py

[metrics module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/metrics
[ACC Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/metrics/metrics.py#L193
[Precision Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/metrics/metrics.py#L228
[Recall Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/metrics/metrics.py#L263
[F1 Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/metrics/metrics.py#L298
[metrics base Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/metrics/base.py

[models module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models
[anomaly Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/anomaly
[RNN Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/forecasting/dl/rnn.py
[AutoEncoder Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/anomaly/dl/autoencoder.py
[VAE Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/anomaly/dl/vae.py
[Anomaly Transformer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/anomaly/dl/anomaly_transformer.py
[pyod Link]: https://github.com/yzhao062/pyod
[models.ml_model_wrapper::make_ml_model Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/ml_model_wrapper.py#L881
[paddle_base_impl.PaddleBaseImpl::fit Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/forecasting/dl/paddle_base_impl.py#L324
[repr task Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/representation/task/repr_forecasting.py
[CoST Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/representation/dl/cost.py
[NBEATS Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/forecasting/dl/nbeats.py#L505
[TCN Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/models/forecasting/dl/tcn.py

[pipeline module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/pipeline
[pipeline.Pipeline::fit() Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/pipeline/pipeline.py#L70

[transform module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/transform
[transform.difference Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/transform/difference.py
[transform.fill Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/transform/fill.py
[transform.ksigma Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/transform/ksigma.py
[transform.lag Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/transform/lag.py
[transform.statistical Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/transform/statistical.py
[transform.time_feature Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/transform/time_feature.py

[utils module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/utils
[plot_anoms Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/utils/utils.py##L265