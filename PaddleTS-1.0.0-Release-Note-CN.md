# PaddleTS 1.0.0 发布功能概览

## 新增功能

- 支持[时序异常检测][anomaly Link]。
  PaddleTS 提供了包括多个模型指标、可视化分析、第三方机器学习模型集成等功能。同时，PaddleTS也新增了一组业界领先的时序异常检测模型，详见下文 **新增模型** 列表。
- 支持基于多时序数据的组合训练。开发者可以使用一组通过某种标志符（比如 设备ID）关联起来的时序数据集进行时序建模。
- 支持[时序集成学习][ensemble module Link]。
- 时序表征模型现在可以用于[解决时序预测类型的任务][repr task Link]。
- [RNN][RNN Link] 现在支持分类型特征和静态协变量。
- [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] 函数进行了性能优化，加载数据时间相比之前版本有明显降低。
- 更多[时序分析算子][analysis module Link]。
    

## 新增模型

PaddleTS 目前已支持时序异常检测，下方列表是新引入的时序异常检测模型：

- [AutoEncoder（AE）][AutoEncoder Link]
- [Variational AutoEncoder（VAE）][VAE Link]
- [Anomaly Transformer][Anomaly Transformer Link]


## PaddleTS 1.0.0 支持CPU / GPU 的 Docker 镜像已就绪

- registry.baidubce.com/paddlets/paddlets:1.0.0
- registry.baidubce.com/paddlets/paddlets:1.0.0-gpu-paddle2.3.0-cuda11.2-cudnn8
- registry.baidubce.com/paddlets/paddlets:1.0.0-gpu-paddle2.3.1-cuda11.2-cudnn8
- registry.baidubce.com/paddlets/paddlets:1.0.0-gpu-paddle2.3.2-cuda11.2-cudnn8


# PaddleTS 1.0.0 更新日志

更新日志的图例说明:

**Feature**: 这是一个之前版本不支持的新功能。

**Optimization**: 这是一个对存量功能在计算或内存层面的优化。
 
**API Change**: 这是一个涉及接口修改的更新，可能需要用户修改代码已使用最新接口。

**Fix**: 这是一个修复之前版本中不符合预期，或无法正常使用的功能的更新。


## 更新日志

### [paddlets.analysis][analysis module Link]

- **Feature** 新增 [Seasonality][Seasonality Link], [Auto-correlation Function(ACF)][ACF Link], [Correlation][Correlation Link] 时序分析算子.

### [paddlets.automl][automl module Link]

- **API Change** [autots.AutoTS::fit()][autots.fit Link] 现在允许输入的 *train_tsdataset* 和 *valid_tsdataset* 参数为单个TSDataset数据集或者多个TSDataset数据集组成的列表，用于支持基于多时序数据的组合训练。

### [paddlets.datasets][datasets module Link]
- **Optimization** [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] 对于输入数据的时间索引是标准格式、不是标准格式两种场景，数据加载速度分别提升了 25% 和 95%。
- **API Change** [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] 和 [TSDataset.load_from_csv()][TSDataset.load_from_csv Link] 现在支持接受新的 
  *group_id* 参数，用于支持基于多时序数据的组合训练。
- **API Change** [TSDataset.load_from_dataframe()][TSDataset.load_from_dataframe Link] 和 [TSDataset.load_from_csv()][TSDataset.load_from_csv Link] 删除了旧 *label_cols* 参数，并新增了 *label_col* 参数，
  用于限制 TSDataset 数据集中最多允许有一列作为标签。

### [paddlets.models][models module Link]
- **Feature** PaddleTS 引入了 [AutoEncoder（AE）][AutoEncoder Link], [Variational AutoEncoder（VAE）][VAE Link], [Anomaly Transformer][Anomaly Transformer Link] 深度时序异常检测模型。
- **Feature** 第三方模型自动集成模块 [make_ml_model][models.ml_model_wrapper::make_ml_model Link] 现在支持使用第三方库 [pyod][pyod Link] 来高效构建时序异常检测模型。
- [RNN][RNN Link] 现在支持基于分类型特征建模。同时，它也支持使用静态协变量作为特征。
- **API Change** [make_ml_model][models.ml_model_wrapper::make_ml_model Link] 模块的目录从 *models.forecasting.ml.ml_model_wrapper::make_ml_model* 更新为 
  *models.ml_model_wrapper::make_ml_model*。
- **API Change** [paddle_base_impl.PaddleBaseModelImpl::fit()][paddle_base_impl.PaddleBaseImpl::fit Link] 现在允许输入的 *train_tsdataset* 和 *valid_tsdataset* 参数为单个TSDataset数据集或者多个TSDataset数据集组成的列表，用于支持基于多时序数据的组合训练。

### [paddlets.ensemble][ensemble module Link]

- **Feature** 新增时序模型集成Ensemble功能。目前发布版本支持[StackingEnsembleForecaster][StackingEnsembleForecaster Link] 和 [WeightingEnsembleForecaster][WeightingEnsembleForecaster Link]2种时序预测集成学习方法。

### [paddlets.pipeline][pipeline module Link]

- **API Change** [pipeline.Pipeline::fit()][pipeline.Pipeline::fit() Link] 现在允许输入的 *train_tsdataset* and.*valid_tsdataset* 参数为单个TSDataset数据集或者多个TSDataset数据集组成的列表，用于支持基于多时序数据的组合训练。

### [paddlets.metrics][metrics module Link]

- **Feature** PaddleTS 引入了 [ACC][ACC Link], [Precision][Precision Link], [Recall][Recall Link], [F1][F1 Link] 等多种模型指标模块，用于时序异常检测模型。

### [paddlets.transform][transform module Link]

- **API Change** 从 [difference][transform.difference Link], [fill][transform.fill Link], [ksigma][transform.ksigma Link], [lag][transform.lag Link], 
  [statistical][transform.statistical Link], [time_feature][transform.time_feature Link] 这些时序数据转换模块删除了 *fit* and *transform* 接口, 同时新增了
  *fit_one* and *transform_one* 接口，用于对单个TSDataset数据集进行转换。

### [paddlets.utils][utils module Link]

- **Feature** [utils::plot_anoms()][plot_anoms Link] 支持对时序异常检测特征及标签的画图功能。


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
