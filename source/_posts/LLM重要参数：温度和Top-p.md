---
title: LLM重要参数：温度和Top-p
date: 2026-12-01
updated: 2026-12-01
mathjax: true
categories:
  - AI
description: 简要分析LLM两大参数（温度和Top-p）影响LLM输出的原理
---
温度和Top-p都是决定大模型输出效果的重要参数，下文主要记录这两个参数起作用的简要原理。

# 大模型生成输出的过程
- 生成分数：根据模型函数由输入计算出每个词的原始分数（logits），分数越大，表示可能性越大
- 转换概率：把分数转化为输出概率（受Temperature影响）
- 加权采样：用随机数选定最终输出的词（Top-p影响）

# Temperature（温度）
- 概率的确定使用Softmax函数，其中 $T$ 是温度，$z_i$ 是第 $i$ 个词的分数（logits）：
  $$\text{Softmax}(z_i) = \frac{e^{z_i/T}}{\sum_{j=1}^{K} e^{z_j/T}}$$
  - $T < 1$: 分数差异放大，高分数的词占有更高的概率
  - $T = 1$: 维持原始分数分布，不做缩放
  - $T > 1$: 分数差异减小，高分数的词占有的概率降低，低分数的词占有的概率上升
- 较低温度不等于严格确定性
- 某些模型模式会忽略 temperature
- 可能存在其他影响输出的因素，如下面这个Top-p

# Top-p
- 最高累加概率（Top-p）：Top Cumulative Probability
- 消除长尾词的影响：概率低的词汇，但仍然可能被选中，导致回答出现较大偏差
- 把Top-p后的词舍弃，然后按照比例重新计算现存候选词的概率（下图二），从中选词

> 注意，对于当前Deepseek API：
> - 非思考模式会忽略传入的 top_p
> - 思考模式只在 0.95～1.0 范围内生效


# 总结

| 分类 | 参数 | 调整方向 | 效果 | 适用场景 |
| --- | --- | --- | --- | --- |
| 输出稳定 | Temperature | 调低 | 拉大词概率差距 | 确定性任务（数学题等） |
| 输出稳定 | Top-p | 调低 | 去掉更多长尾词 | 确定性任务（数学题等） |
| 输出多样（不稳定） | Temperature | 调高 | 缩小词概率差距 | 创意发散任务（写小说等） |
| 输出多样（不稳定） | Top-p | 调高 | 留下更多长尾词 | 创意发散任务（写小说等） |

# 参考
- [Temperature & Top-p：掌控大模型的创造力开关](https://www.bilibili.com/video/BV1taSFBNEG4/?share_source=copy_web&vd_source=07265b72c55f94099e1cb8f0dbc99768)

