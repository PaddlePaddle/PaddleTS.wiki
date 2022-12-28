# Release Highlights for PaddleTS 1.1.0

## New Models

PaddleTS releases the following new models for time series classification, anomaly detection, and forecasting:

- [USAD(UnSupervised Anomaly Detection)][USAD Link]
- [Inception Time][Inception Time Link]
- [MTAD-GAT(Multivariate Time-series Anomaly Detection via Graph Attention Network)][mtad_gat Link]
- [CNN(Convolutional Neural Network)][CNN Link]
- [SCINet(Sample Convolution and Interaction Network)][SCINet Link]
- [TFT(Temporal Fusion Transformer)][TFT Link]


## CPU & GPU Capable Docker Images for PaddleTS

- registry.baidubce.com/paddlets/paddlets:1.1.0
- registry.baidubce.com/paddlets/paddlets:1.1.0-gpu-cuda11.2-cudnn8

Pulling `latest` tag will get 1.1.0 release now.
- registry.baidubce.com/paddlets/paddlets:latest
- registry.baidubce.com/paddlets/paddlets:latest-gpu-cuda11.2-cudnn8


# Changelog for PaddleTS 1.1.0

Legend for changelogs:

**Feature**: new features that PaddleTS does not support previously.

**Optimization**: an existing feature now either requires less computation or memory.
 
**API Change**: some changes that require you to change your code.

**Fix**: some features that previously did not work as stated in documents, or for reasonable expectations that should now work.


## Changelog

### [paddlets.automl][automl module Link]
- **Feature** [search_space_configer.SearchSpaceConfiger::paddlets_default_search_space][search_space_configer.paddlets_default_search_space Link] now supports 
  hyperparameter optimization for [Informer][Informer Link] and [DeepAR][DeepAR Link] models.
- **Feature** [autots.AutoTS::fit][autots.fit Link] now supports customized maximum concurrency by adding *max_concurrent_trials* parameter, defaults to 1.


### [paddlets.ensemble][ensemble module Link]
- **Feature** [weighting_ensemble.WeightingEnsembleAnomaly][ensemble.weighting_ensemble.WeightingEnsembleAnomaly Link] now supports anomaly detection.
- **API Change** Ensemble removes old [ensemble.ensemble_forecaster_base.py][old ensemble_forecaster_base Link], 
  [ensemble.stacking_ensemble_forecaster.py][old stacking_ensemble_forecaster Link] and 
  [ensemble.weighting_ensemble_forecaster.py][old weighting_ensemble_forecaster Link] modules, replaces with new 
  [ensemble.base.py][ensemble.base Link], 
  [ensemble.stacking_ensemble.py][ensemble.stacking_ensemble Link] and
  [ensemble.weighting_ensemble.py][ensemble.weighting_ensemble Link] modules, respectively.


### [paddlets.metrics][metrics module Link]
- **Optimization** We made internal optimization regarding [metrics.base.Metric][metrics.base.Metric Link], now it works more stable.
- **API Change** [metric.metric.MetricContainer][MetricContainer Link] construct method removes old *metric_names* parameter, replaces with new *metrics* parameter.


### [paddlets.models][models module Link]
- **Feature** [Paddle Inference][Paddle Inference Link] is now available for PaddleTS time series forecasting and anomaly detection. See [documentation][paddle inference docs Link] to get more details.
- **Feature** PaddleTS now supports [time series classification][models.classify Link].
- **Feature** PaddleTS releases 6 deep time series models. 
  [USAD][USAD Link] and [MTAD-GAT][mtad_gat Link] for time series anomaly detection,
  [CNN][CNN Link] and [Inception Time][Inception Time Link] for time series classification, 
  [SCINet][SCINet Link] and [TFT][TFT Link] for time series forecasting.
- **Feature** PaddleTS now supports representation-based time series [cluster][ensemble.repr_cluster Link] and [classification][ensemble.repr_classifier Link].
- **Feature** [AutoEncoder][AutoEncoder Link], [VAE][VAE Link], [AnomalyTransformer][AnomalyTransformer Link],
  [MTAD-GAT][mtad_gat Link] and [USAD][USAD Link]
  anomaly detection models now support adjusting predict results according to ground truth label 
  by adding *pred_adjust* and *pred_adjust_fn* parameters in construct method.
- **Feature** [AutoEncoder][AutoEncoder Link] anomaly detection model now supports categorical features by adding *embedding_size* and *pooling* parameters in construct method.
- **Optimization** We made internal optimization regarding [sample building][adapter Link] to unify sample building logic.
- **Optimization** We made internal optimization regarding [models.utils::check_tsdataset][models.check_tsdataset Link] and 
  time series models [RNN][RNN Link], [AutoEncoder][AutoEncoder Link], now they work more stable.
- **API Change** [models.anomaly.dl.utils::smooth_l1_loss_vae][smooth_l1_loss_vae Link] removes *y_true* parameter.


### [paddlets.pipeline][pipeline module Link]
- **Optimization** We made internal optimization regarding [pipeline.Pipeline::recursive_predict][pipeline recursive_predict Link] and 
  [pipeline.Pipeline::recursive_predict_proba][pipeline recursive_predict_proba Link], now they work more stable. 


### [paddlets.xai][xai module Link]
<!-- - **Feature** PaddleTS now supports [model explanation][xai module Link]. More specifically,
  [model-agnostic explanation][xai.shap_explainer Link] provides the ability of explaining how a prediction is generated.
  [model-specific explanation][xai.ante_hoc Link] provides visualization of explainable results of time series models, 
  in this release, model-specific explanation module uses newly-released [TFT][TFT Link] model to implement [ante_hoc.tft_exp][xai.tft_exp 
  Link].
-->
- **Feature** PaddleTS now supports [model explanation][xai module Link]. More specifically,
  [post hoc explanation][xai.shap_explainer Link] provides a variety of "model independent" explanation frameworks,
  which can be used to explain any PaddleTS model or pipeline;
  [ante hoc explanation][xai.ante_hoc Link] is based on a special model design,
  which can simultaneously output the prediction results and model explanation. 
  In this release, model-specific explanation module uses newly-released [TFT][TFT Link] model to implement [ante_hoc.tft_exp][xai.tft_exp 
  Link].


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
[Inception Time Link]: https://github.com/PaddlePaddle/PaddleTS/blob/main/paddlets/models/classify/dl/inception_time.py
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