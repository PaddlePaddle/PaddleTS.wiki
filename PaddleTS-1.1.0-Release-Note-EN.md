# Release Highlights for PaddleTS 1.1.0

## New Models

PaddleTS releases below new models for time series anomaly detection, classification and forecasting:

- [UnSupervised Anomaly Detection (USAD)][USAD Link]
- [Convolutional Neural Network (CNN) for time series classification][CNN Link]
- [Sample Convolution and Interaction Network (SCINet) for time series forecasting][SCINet Link]
- [Temporal Fusion Transformer (TFT) for time series forecasting][TFT Link]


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


