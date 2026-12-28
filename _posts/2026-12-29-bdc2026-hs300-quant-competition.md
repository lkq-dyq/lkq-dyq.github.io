---
layout: post
title: "沪深300 量化选股比赛复盘：最后交的是一条 VWAP 回归规则"
date: 2026-12-29
categories: [quant, competition]
tags: [量化, 沪深300, 因子, Docker, 比赛复盘]
---

## 背景

BDC2026 大数据竞赛的量化赛道，赛题是围绕沪深300 成分股做 5 日收益预测与组合构建：每个调仓日从 300 只股票里选出 5 只，给出权重（和不超过 1），按 5 日后收益评估。数据是 2022—2026 年的日线行情（开高低收、成交量、成交额、换手率），要求把代码和环境打包成 Docker 提交，保证可复现。

比赛期间我写过一份完整的技术路线规划：清洗（前向填充、去极值、复权检查、截面标准化）→ 因子（动量/反转、波动率、量价交互、换手率）→ 模型（LightGBM/XGBoost 基线、LSTM/GRU/Transformer）→ 时序交叉验证 → Top-5 组合。但最后实际提交并报备的模型代码，是一条不需要训练参数的确定性规则：**VWAP 回归 + 等权**。这篇复盘规划与实际落地之间的差距。

## 报备代码里的策略：三行核心逻辑

`模型数据报备/app/code/src/featurework.py` 一共 50 行，核心就三步：

```python
latest = prices.loc[prices["date"] == prices["date"].max()].copy()
latest["vwap"] = latest["amount"] / (latest["volume"] * 100.0)
latest["vwap_gap"] = latest["close"] / latest["vwap"] - 1.0
selected = latest.nsmallest(TOP_K, "vwap_gap")[["stock_code"]].copy()
selected["weight"] = 1.0 / TOP_K
```

解释一下每一步：

1. **VWAP**：成交额 ÷（成交量 × 100）。A 股成交量单位是"手"，1 手 = 100 股，不乘 100 算出来的 VWAP 会差两个数量级——这是量价因子最常见的单位坑；
2. **vwap_gap**：收盘价相对当日成交均价的偏离。收盘价显著低于 VWAP（`vwap_gap` 为负且最小），说明当日尾盘价格被压在平均成交成本之下；
3. **选最小 5 只、等权 0.2**：赌的是短期均值回归——被压得最狠的票 5 日内有反弹倾向。这是一个经典的短期反转因子，不需要拟合任何参数。

`train.py` 不训练模型，只做数据校验并写一份 `training_manifest.json`，里面写得很直白：

```json
{
  "strategy": "standard_vwap_reversion_equal_weight",
  "top_k": 5,
  "weight_per_stock": 0.2,
  "note": "Deterministic rule; no fitted parameters are required."
}
```

`test.py` 读同一份 `hs300_daily.csv` 生成 `result.csv`。数据加载层还做了几件必要的脏活：`stock_code` 强制 zfill(6) 补零、数值列转数字、丢缺失和零成交、按 `(stock_code, date)` 去重排序、校验恰好 300 只成分股，任何一步不满足直接抛错而不是带着脏数据往下跑。

## 实际提交结果长什么样

`result.csv` 是 5 行：

| stock_id | weight |
|---|---|
| 300418 | 0.2400 |
| 688111 | 0.1933 |
| 600588 | 0.1867 |
| 002558 | 0.2067 |
| 301236 | 0.1733 |

权重和正好为 1，但不是等权 0.2——说明提交版本在选股后还加了一层权重微调（可能是按波动或得分分配）。这一点报备代码与提交结果存在差异，是赛后复盘时发现的，属于流程上的瑕疵：**报备的代码必须能精确复现提交文件**，下次要在赛中就加一条自动比对。

## 规划里的东西为什么没进最终提交

- **树模型**：规划里首选 LightGBM/XGBoost 回归 `future_5d_return`，但时间只有 4 年、股票 300 只、调仓窗口有限，严格的时序交叉验证下树模型很难稳定跑赢简单规则；而且提交环境要打包 Docker、保证一键复现，特征工程代码越多越容易出问题；
- **深度学习**：LSTM/GRU/Transformer 在这么短的日频面板上过拟合风险极高，赛程内没做；
- **时序验证**：规划里写对了——不能用随机 K 折，必须时间严格早于验证集，否则是用未来的规律预测未来。这条原则比模型本身更值钱。

换句话说，最后交规则不是偷懒，而是在"可复现、可报备、不出错"的约束下，选了一个逻辑清晰、能解释、无参数的最优解。至于这条规则在实盘能否赚钱，和比赛打分是两回事——比赛只看提交窗口内 5 日收益排名。

## 工程化部分

- `Dockerfile` + `init.sh` 一键构建环境；
- `requirements.txt` 只依赖 numpy/pandas；
- 数据、代码、manifest 分目录（`app/code`、`app/data`、`app/model`），`test.py` 输出到 `output/result.csv`；
- 本地 `流程.md` 存了完整的赛题规则、数据字段说明、因子公式和时间节点。

## 总结

三句话：VWAP 偏离是最朴素的短期反转因子，写起来只要三行，但单位（手→股）和缺失值校验必须做对；规划可以很宏大，提交要的是确定性；报备代码与提交结果必须逐字节一致，这次在权重上出现了差异，下次要用脚本自动比对。
