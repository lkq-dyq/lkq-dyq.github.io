---
layout: post
title: "数据科学上机笔记合集：手写 KNN、Pandas 时间序列与集成学习"
date: 2026-12-29
categories: [data-science, python]
tags: [Pandas, NumPy, scikit-learn, KNN, 集成学习, 课堂笔记]
---

## 背景

整理硬盘时翻出了数据挖掘课和统计课的一批上机 notebook——从 Python 基础语法、NumPy/Pandas 操作，到 KNN、朴素贝叶斯、逻辑回归、集成学习，再加上两个课堂练习。单个都不算项目，但连起来正好是一条"从写代码到跑模型"的学习轨迹，挑里面值得记的部分汇总一下。

## Python 与 NumPy：打底的部分

`数据挖掘` 目录下的前几个 notebook 是语法和数据结构练习：数据类型与运算符、列表/元组/字典、程序控制结构、函数与推导式，以及三次课后作业（列表统计、字符串计数、因式分解、随机矩阵）。

NumPy 上机两份：`上机一` 和 `五 numpy的操作`，覆盖 `arange`/`reshape`、切片与布尔索引、广播、拼接拆分、统计函数。这部分没什么技巧，但后面所有 Pandas 操作都靠它，索引维度搞错时能直接定位。

## Pandas：Series、DataFrame 与时间序列

Pandas 的练习是最多的：

- `series练习`、`dataframe实操练习`、`Pandas DataFrame 上机练习`：用字典构造 DataFrame、按学号/姓名索引、增删列、排序、分组聚合、缺失值处理；
- `Pandas时间序列分析与数据处理`、`pandas时间时序分析`、`timeserise`：构造 `DatetimeIndex`、`pd.date_range`、重采样（resample）、`pandas.tseries.offsets` 做日期偏移、时区处理。

时间序列里两个最常忘的点：日期字符串格式不统一（`"2025年5月10日"`、`"2025/06/15"`、`"07-20-2025"` 混在一起）必须统一交给 `pd.to_datetime(..., format=...)` 解析；重采样前必须把日期设为索引并排序，否则结果对不上。

`Matplotlib 数据可视化` 和 `课堂练习1/2` 是画图：`genfromtxt` 读 `normal_distribution.csv` 做直方图、`world_population.csv`、`movie_scores.csv`、`water_usage.csv` 做折线/柱状/散点图，涉及中文乱码（`font_manager` 设字体）和 3D 图（`mpl_toolkits.mplot3d`）。

## 手写 KNN：先手写，再用 sklearn

`KNN上机.ipynb` 是最有意思的一份。前半段不依赖 sklearn，用纯 Python 实现 KNN：

```python
from collections import Counter
# 对每个测试样本：算到所有训练样本的欧氏距离 → 排序取前 k 个 → Counter 多数投票
```

后半段再用 `sklearn.neighbors.KNeighborsClassifier` 跑同一份数据（`sklearn.datasets` 生成），对比准确率、训练和预测耗时。手写版的收获不是"实现一个分类器"，而是直观看到 KNN 的两个特性：

- 没有真正的训练过程，开销全在预测时的距离计算，所以叫"惰性学习"；
- k 值、距离度量、特征量纲（必须先标准化）都会明显影响结果。

同样思路的还有 `朴素贝叶斯.ipynb` 和 `逻辑回归上机课.ipynb`：前者用 `sklearn.naive_bayes` 做分类并对比评估，后者从 `StandardScaler` 到 `LogisticRegression` 再到 `predict_proba` 和混淆矩阵，把"预处理 → 拟合 → 预测 → 评估"的固定流程走顺。

## 回归与集成学习

`回归.ipynb` 是线性回归的完整流程：`make_regression` 造数据、标准化、训练、MSE/R² 评估、画拟合直线。

`机器学习实践上机练习` 和 `机器学习集成学习` 两份进入了模型对比：

- 用 `make_classification` 造不平衡数据，配合 `imblearn` 的过采样（SMOTE）处理类别不平衡；
- 同一份数据上跑决策树、随机森林、逻辑回归，比 Accuracy/F1；
- 集成学习那份引入 XGBoost 和 LightGBM，记录每个模型的训练耗时和指标，直观看到 GBDT 系在表格数据上训练快、效果好，但需要调参防过拟合。

## 总结

这一批上机没什么惊艳的成果，但有三个体会值得写下来：手写一遍 KNN 比直接调包更能理解距离类模型的本质；Pandas 时间序列的坑八成在索引和日期格式；树模型和集成模型在同一份数据上对比一次，才知道"默认参数"能差多少。后面做课设和比赛时，这些上机代码就是现成的模板。
