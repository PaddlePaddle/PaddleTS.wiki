# PaddleTS 1.1.0 发布功能概览

## 新增模型

PaddleTS 在此次发布中引入了以下几个时序深度模型，支持时序异常检测、分类以及异常检测。

- [USAD(UnSupervised Anomaly Detection)][USAD Link]
- [MTAD-GAT(Multivariate Time-series Anomaly Detection via Graph Attention Network)][mtad_gat Link]
- [CNN(Convolutional Neural Network)][CNN Link]
- [SCINet(Sample Convolution and Interaction Network)][SCINet Link]
- [TFT(Temporal Fusion Transformer)][TFT Link]


## 支持CPU / GPU 的 Docker 镜像已就绪

- registry.baidubce.com/paddlets/paddlets:1.1.0
- registry.baidubce.com/paddlets/paddlets:1.1.0-gpu-cuda11.2-cudnn8

现在拉取 `latest` 标签会获取 1.1.0 版本的 PaddleTS 镜像。
- registry.baidubce.com/paddlets/paddlets:latest
- registry.baidubce.com/paddlets/paddlets:latest-gpu-cuda11.2-cudnn8


# PaddleTS 1.1.0 更新日志

更新日志的图例说明:

**Feature**: 这是一个之前版本不支持的新功能。

**Optimization**: 这是一个对存量功能在计算或内存层面的优化。
 
**API Change**: 这是一个涉及接口修改的更新，可能需要用户修改代码已使用最新接口。

**Fix**: 这是一个修复之前版本中不符合预期，或无法正常使用的功能的更新。


## 更新日志

### [paddlets.automl][automl module Link]
- **Feature** [search_space_configer.SearchSpaceConfiger::paddlets_default_search_space][search_space_configer.paddlets_default_search_space Link]现在支持基于
  [Informer][Informer Link]与[DeepAR][DeepAR Link]模型进行超参寻优。
- **Feature** [autots.AutoTS::fit][autots.fit Link]新增 *max_concurrent_trials* 参数，支持用户自定义并发度, 该参数默认值为1。


### [paddlets.ensemble][ensemble module Link]
- **Feature** Ensemble可以基于时序表征模型支持[时序聚类][ensemble.repr_cluster Link]与[时序分类][ensemble.repr_classifier Link]任务。
- **Feature** [weighting_ensemble.WeightingEnsembleAnomaly][ensemble.weighting_ensemble.WeightingEnsembleAnomaly Link]现在支持时序异常检测。
- **API Change** Ensemble删除了旧的[ensemble.ensemble_forecaster_base.py][old ensemble_forecaster_base Link], 
  [ensemble.stacking_ensemble_forecaster.py][old stacking_ensemble_forecaster Link]与 
  [ensemble.weighting_ensemble_forecaster.py][old weighting_ensemble_forecaster Link]模块，并分别替换为新的
  [ensemble.base.py][ensemble.base Link], 
  [ensemble.stacking_ensemble.py][ensemble.stacking_ensemble Link]与
  [ensemble.weighting_ensemble.py][ensemble.weighting_ensemble Link]模块。


### [paddlets.metrics][metrics module Link]
- **Optimization** 我们对[metrics.base.Metric][metrics.base.Metric Link]做了一些内部优化，使其工作更稳定。
- **API Change** [metric.metric.MetricContainer][MetricContainer Link]构造函数移除了旧的 *metric_names* 参数, 并替换为新的 *metrics* 参数。


### [paddlets.models][models module Link]
- **Feature** [Paddle Inference][Paddle Inference Link] 目前支持PaddleTS时序预测与时序异常检测。可以通过浏览[PaddleTS文档][paddle inference docs Link]获取更多细节。
- **Feature** PaddleTS新增支持[时序分类][models.classify Link]。
- **Feature** PaddleTS新增引入5个时序深度模型：
  [MTAD-GAT][mtad_gat Link]与[USAD][USAD Link]时序异常检测模型, 
  [CNN][CNN Link]时序分类模型，以及
  [SCINet][SCINet Link][TFT][TFT Link]时序预测模型。
- **Feature** [AutoEncoder][AutoEncoder Link], [VAE][VAE Link], [AnomalyTransformer][AnomalyTransformer Link],
  [MTAD-GAT][mtad_gat Link]以及[USAD][USAD Link]时序异常检测模型通过新增 *pred_adjust* 与 *pred_adjust_fn* 2个参数，支持**模型根据实际标签调整预测结果**功能。
- **Feature** [AutoEncoder][AutoEncoder Link]时序异常检测模型通过在构造函数新增 *embedding_size* 与 *pooling* 2个参数，支持分类型特征。
- **Optimization** 对[样本构建逻辑][adapter Link]做了一些内部优化，以统一时序模型的样本构建逻辑。
- **Optimization** 对[models.utils::check_tsdataset][models.check_tsdataset Link]函数，以及[RNN][RNN Link]、[AutoEncoder][AutoEncoder Link]2个时序模型做了一些内部优化，使其工作更稳定。
- **API Change** [models.anomaly.dl.utils::smooth_l1_loss_vae][smooth_l1_loss_vae Link]移除了 *y_true* 参数。


### [paddlets.pipeline][pipeline module Link]
- **Optimization** 对[pipeline.Pipeline::recursive_predict][pipeline recursive_predict Link]与 
  [pipeline.Pipeline::recursive_predict_proba][pipeline recursive_predict_proba Link]做了一些内部优化, 使其工作更稳定。


### [paddlets.xai][xai module Link]
- **Feature** PaddleTS新增[模型可解释性][xai module Link]能力，它包括模型无关的可解释性与模型相关的可解释性。具体来说，
  [模型无关的可解释性][xai.shap_explainer Link]可以解释预测结果如何生成。
  [模型相关的可解释性][xai.ante_hoc Link]提供了对时间序列模型的可解释结果的可视化能力，
  其[ante_hoc.tft_exp][xai.tft_exp Link]模块是基于最新发布的[TFT 时序预测模型][TFT Link]实现的。


[automl module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/automl
[search_space_configer.paddlets_default_search_space Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/automl/search_space_configer.py#L211
[autots.fit Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/automl/autots.py#L179


[datasets module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/datasets


[ensemble module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/ensemble
[ensemble.weighting_ensemble.WeightingEnsembleAnomaly Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/ensemble/weighting_ensemble.py#L220
[ensemble.base Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/ensemble/base.py
[ensemble.stacking_ensemble Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/ensemble/stacking_ensemble.py
[ensemble.weighting_ensemble Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/ensemble/weighting_ensemble.py
[old ensemble_forecaster_base Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/ensemble/ensemble_forecaster_base.py
[old stacking_ensemble_forecaster Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/ensemble/stacking_ensemble_forecaster.py
[old weighting_ensemble_forecaster Link]: https://github.com/PaddlePaddle/PaddleTS/blob/1.0.2/paddlets/ensemble/weighting_ensemble_forecaster.py


[metrics module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/metrics
[metrics.base.Metric Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/metrics/base.py#L16
[MetricContainer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/metrics/metrics.py#L353

[models module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models
[models.classify Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/classify
[anomaly dl models Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/anomaly/dl
[adapter Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/data_adapter.py
[models.check_tsdataset Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/utils.py#L46
[smooth_l1_loss_vae Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/anomaly/dl/utils.py#L259
[ensemble.repr_cluster Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/representation/task/repr_cluster.py
[ensemble.repr_classifier Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/representation/task/repr_classifier.py
[AutoEncoder Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/anomaly/dl/autoencoder.py
[AnomalyTransformer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/anomaly/dl/anomaly_transformer.py
[VAE Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/anomaly/dl/vae.py
[mtad_gat Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/anomaly/dl/mtad_gat.py
[USAD Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/anomaly/dl/usad.py
[CNN Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/classify/dl/cnn.py
[RNN Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/forecasting/dl/rnn.py
[SCINet Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/forecasting/dl/scinet.py
[TFT Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/forecasting/dl/tft.py
[Informer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/forecasting/dl/informer.py
[DeepAR Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/forecasting/dl/deepar.py


[pipeline module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/pipeline
[pipeline recursive_predict Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/pipeline/pipeline.py#L264
[pipeline recursive_predict_proba Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/pipeline/pipeline.py#L284


[transform module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/transform


[utils module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/utils


[xai module Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/xai
[xai.shap_explainer Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/xai/post_hoc/shap_explainer.py
[xai.ante_hoc Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/xai/ante_hoc
[xai.tft_exp Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/xai/ante_hoc/tft_exp.py


[Paddle Inference Link]: https://www.paddlepaddle.org.cn/paddle/paddleinference
[paddle inference docs Link]: https://paddlets.readthedocs.io/en/latest/source/modules/models/paddle_inference.html