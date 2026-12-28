---
layout: post
title: "用 requests + 多进程写一个二手房信息爬虫：能跑，但别把 Cookie 写进代码"
date: 2026-12-29
categories: [python, crawler]
tags: [Python, 爬虫, requests, 多进程, pandas]
---

## 背景

需求很简单：想按年份、区域、价格筛一批二手房小区信息，看建成年代和位置分布。手头有一个可直接运行的 Python 爬虫脚本（`main.py` + `get_price.py`），思路是 requests 抓列表页、正则抽字段、pandas 落 CSV，用多进程池并发抓 100 页。

脚本能跑出 `main.csv`，但代码里有几处一旦公开就会出事的地方。这篇按"它能做什么 → 怎么写的 → 哪里不能学"的顺序记一遍。

## 思路：列表页分页 + 正则抽取

目标站点的列表页 URL 是规则分页的，`pg{x}` 从 1 到 100，用列表推导生成任务：

```python
group = [(f'https://bj.ke.com/xiaoqu/pg{x}y5/') for x in range(1, 101)]
pool = Pool(5)
pool.map(get_all_page, group)
pool.close()
pool.join()
```

每页的解析完全靠正则，因为列表页结构固定，没必要上解析库：

- 小区名：`&resblock_name=(.*)" data-index`
- 小区编号：`data-id="(.*)" data-el`
- 所在区：`class="district" title="(.*)小区`
- 建成年份：`/&nbsp;(.*)年`
- 商圈：`class="bizcircle" title="(.*)"`

抽出五列放进 DataFrame，再做一次年份过滤（示例里写的是 `df['year'] == '2002'`），追加写入 `main.csv`（`utf_8_sig` 编码，方便 Excel 直接打开中文）。

## 几个能用的工程细节

**多进程池控制并发**。`Pool(5)` 同时跑 5 个请求，比串行快，又不至于把对端打挂。每个 worker 只负责一页，互不通信，是天然适合多进程的场景。

**追加写 CSV 的模式判断**。第一次写带表头，之后不带表头，避免表头重复：

```python
if not os.path.exists('main.csv'):
    df.to_csv('main.csv', mode='a', index=False, encoding='utf_8_sig')
else:
    df.to_csv('main.csv', mode='a', index=False, header=False, encoding='utf_8_sig')
```

**年份过滤放在落盘前**。列表页一次能拿一页的数据，筛完再写，CSV 体积小很多。

## 必须改掉的三个问题

**1. Cookie 硬编码在源码里。** 脚本里 `cookies = {...}` 直接贴了一整串浏览器导出的 Cookie，包括登录态 token。这是最严重的问题：一旦把代码传到 GitHub，等于把账号会话交出去。正确做法是：

- 用环境变量或本地 `.env` 读取，绝不提交；
- 最好根本不带登录 Cookie，只抓公开列表页；
- 已经泄露过的 Cookie，第一时间退出登录让服务端失效。

**2. 没有限速和重试。** `Pool(5)` 之间没有 sleep，也没有失败重试。跑量一大容易被限流或封 IP，而且某一页失败就静默丢数据。至少应该在每个请求前加随机延迟，并对异常做重试计数。

**3. 硬编码年份和固定正则。** `df['year'] == '2002'` 写死了只取 2002 年的小区；正则也强依赖当前页面结构，站点改版就全空。更稳的写法是把筛选条件做成命令行参数，解析前先检查匹配数量，为 0 时报警而不是静默写空表。

## 合规提醒

抓取前先看目标站的 robots.txt 和使用条款，控制频率、只抓公开数据、不绕过登录和验证码，也不要把抓下来的数据二次分发。这篇只记录技术思路，不提供可直接对线上站点批量运行的完整代码。

## 总结

这个脚本的价值在于把"分页 → 并发 → 正则抽取 → 过滤 → 追加 CSV"这条最短路径跑通了，适合当模板改。但离一个负责任的爬虫还差限速、重试、配置化和密钥管理四件事——尤其是 Cookie，永远不应该出现在仓库里。
