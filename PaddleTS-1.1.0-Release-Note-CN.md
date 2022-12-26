# PaddleTS 1.1.0 发布功能概览

## 新增模型

PaddleTS 在此次发布中引入了以下几个时序深度模型，支持时序异常检测、分类以及异常检测。

- [UnSupervised Anomaly Detection (USAD) 时序异常检测模型][USAD Link]
- [Convolutional Neural Network (CNN) 时序分类模型][CNN Link]
- [Sample Convolution and Interaction Network (SCINet) 时序预测模型][SCINet Link]
- [Temporal Fusion Transformer (TFT) 时序预测模型][TFT Link]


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


