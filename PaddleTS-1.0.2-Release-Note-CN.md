# PaddleTS 1.0.2 发布功能概览

## 新增模型

PaddleTS 新增以下时序表征模型

- [Contrastive Learning of Disentangled Seasonal-trend Representations(CoST)][CoST Link]

## 支持CPU / GPU 的 Docker 镜像已就绪

- registry.baidubce.com/paddlets/paddlets:1.0.2
- registry.baidubce.com/paddlets/paddlets:1.0.2-gpu-cuda11.2-cudnn8

现在拉取 `latest` 标签会获取 1.0.2 版本的 PaddleTS 镜像。
- registry.baidubce.com/paddlets/paddlets:latest
- registry.baidubce.com/paddlets/paddlets:latest-gpu-cuda11.2-cudnn8


# PaddleTS 1.0.2 更新日志

更新日志的图例说明:

**Feature**: 这是一个之前版本不支持的新功能。

**Optimization**: 这是一个对存量功能在计算或内存层面的优化。
 
**API Change**: 这是一个涉及接口修改的更新，可能需要用户修改代码已使用最新接口。

**Fix**: 这是一个修复之前版本中不符合预期，或无法正常使用的功能的更新。


## 更新日志

### [paddlets.automl][automl module Link]

- **API Change** [autots.AutoTS::fit()][autots.fit Link] 移除了旧 *n_trails* 参数，并新增 *n_trials* 参数作为替换。
- **Optimization** [automl.search_space_configer][automl.search_space_configer Link] 优化了深度时序预测模型 [TCN][TCN Link] 的默认检索空间。


### [paddlets.models][models module Link]

- **Feature** PaddleTS 新引入了深度时序表征模型 [Contrastive Learning of Disentangled Seasonal-trend Representations(CoST)][CoST Link]。
- **API Change** [models.forecasting.dl.nbeats.NBEATSModel][NBEATS Link] 将参数 *num_blocks* 的可接收类型从旧的 *int* 优化为新的 *Union[int, List[int]]* 以支持更通用的场景。
  感谢 [2Bear][https://github.com/2Bear] 在 [#245][https://github.com/PaddlePaddle/PaddleTS/pull/245] 贡献的代码。
- **Feature** PaddleTS 支持使用新引入的 [CoST][CoST Link] 时序表征模型解决[时序预测任务][repr task Link]。

### [paddlets.metrics][metrics module Link]

- **Fix** [metrics][metrics base Link] 修复已知的内部问题。在 [#240](https://github.com/PaddlePaddle/PaddleTS/pull/240) 中由 [YaoShuai](https://github.com/a10210532) 修复。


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
