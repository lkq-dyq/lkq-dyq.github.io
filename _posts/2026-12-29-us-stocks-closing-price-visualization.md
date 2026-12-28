---
layout: post
title: "把五只美股收盘价画在一张图上：一个可视化作业的复盘"
date: 2026-12-29
categories: [data-visualization, python]
tags: [Matplotlib, Pandas, 数据可视化, 美股]
---

## 背景

数据可视化课程的一次作业：手上有五份 CSV——Google（GOOGL）、Facebook（FB）、Apple（AAPL）、Amazon（AMZN）、Microsoft（MSFT）的日线行情，每份包含 date 和 close 等字段。要求把五家公司的收盘价走势画到一张图里做对比。

任务不难，但"画出来"和"画对了"是两回事。这篇记一下代码写了什么、哪里不够严谨。

## 代码做了什么

读取五份 CSV 到五个 DataFrame，然后在一个 16×8 英寸、300 dpi 的画布上画五条 `date–close` 折线：

```python
plt.figure(figsize=(16, 8), dpi=300)
plt.plot('date', 'close', data=google, label='Google')
plt.plot('date', 'close', data=facebook, label='Facebook')
plt.plot('date', 'close', data=apple, label='Apple')
plt.plot('date', 'close', data=amazon, label='Amazon')
plt.plot('date', 'close', data=microsoft, label='Microsoft')
plt.xticks(np.arange(0, 1260, 40), rotation=70)
plt.yticks(np.arange(0, 1450, 100))
plt.title('Stock trend', fontsize=16)
plt.ylabel('Closing price in $', fontsize=14)
plt.grid()
plt.legend()
plt.show()
```

几个当时特意处理过的细节：

- `dpi=300` 加宽画布，导出后放大不糊；
- 横轴每 40 个交易日打一个刻度并旋转 70 度，否则日期标签全叠在一起；
- 纵轴固定 0 到 1450、步长 100，保证五条线在同一坐标系里可比；
- 加了网格和图例，标题、纵轴标签都设了字号。

## 回头看的四个问题

**1. 直接画原始收盘价，没做复权。** 拆股会让价格断崖式下跌，五年长周期里 AAPL、AMZN 都拆过股，未复权的 close 序列会把"拆股"画成"暴跌"，看起来像真实亏损。正确做法是用前复权/后复权价格，或者干脆画累计收益率。

**2. 五只股票价格量级差太多。** Amazon 长期在 1000 美元以上，Apple 在几十到一百多，画在同一个 0–1450 的纵轴上，低价股的五条线被压成贴在底部的细线，趋势完全看不出来。对比走势应该用**归一化**：以第一天为 1，画相对涨幅；或者用子图分面各给各的纵轴。

**3. 横轴用的是行号，不是日期。** `np.arange(0, 1260, 40)` 是整数位置，隐含假设每份 CSV 行数相同、日期完全对齐且没有缺失交易日。一旦某只股票有停牌缺行，五条线的 x 轴就错位了。应该先 `pd.to_datetime(df['date'])`，以日期作为 x 轴再画。

**4. 代码里多了一行 `plt.figure` 空画布。** 第 3 个 cell 单独建了一个 figure 却没画东西，第 4 个 cell 又直接 `plt.plot` 画到当前 axes 上，属于残留代码，提交前该删。

## 怎么改

核心思路一句话：**比走势不比价格**。把每列 close 除以各自第一个有效值得到净值曲线，横轴换成解析后的日期，再补一个 0–1450 的原始价格子图作对照，两个图并排放。这样既能看到相对表现，也不会丢掉绝对价格信息。

## 总结

五条折线 + 图例 + 网格是最基础的组合，但可视化作业真正要检查的是：数据是否可比（复权、归一化）、坐标轴是否有意义（日期对齐）、有没有残留代码。这三点比调颜色和字号重要得多。
