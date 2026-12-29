---
layout: post
title: "生物信息课程资料整理：LASSO、SVM-RFE、随机森林与决策树筛基因的 R 脚本笔记"
date: 2026-12-29
categories: [bioinformatics, r]
tags: [R, LASSO, SVM-RFE, 随机森林, 决策树, 基因筛选, 课程笔记]
---

> 说明：这是一份**课程资料包的阅读整理**，不是自己的测序分析成果。资料包（2025 年 3 月下载）里有 5 个 R 脚本、示例表达矩阵 `diffGeneExp.txt`、以及转录因子/共因子 FASTA 文件；本地没有保留运行输出，以下按脚本逻辑逐份梳理，并记下读代码时发现的几处问题。

## 数据长什么样

`diffGeneExp.txt` 是行=样本、列=基因的表达矩阵，第一列是样本名。样本名形如 `GSMxxxx-平台-组织-分组`，脚本用正则取最后一段作为标签：

```r
group = gsub("(.*)\\-(.*)\\-(.*)\\-(.*)\\-(.*)", "\\5", row.names(data))
```

这决定了一件事：**后续所有脚本都假设样本名用 `-` 分隔、最后一段是 con/treat 之类的分组名**。如果换一批数据命名规则不同，第一件事是改这行正则。

## 1. LASSO 筛选（`lasso.R`）

- `glmnet(x, y, family="binomial", alpha=1)`：二分类 L1 逻辑回归；
- `cv.glmnet(..., nfolds=10, type.measure="deviance")` 做 10 折交叉验证，取 `lambda.min`；
- 在该 lambda 下取系数非零的基因（去掉截距），写出 `LASSO.gene.txt` 和只保留这些基因的表达矩阵 `LASSO.geneExp.txt`；
- 同时输出 `lambda.pdf`（系数路径图）和 `cvfit.pdf`（交叉验证曲线）。

要点：glmnet 的输入 `x` 需要是矩阵、样本在行；先 `t()` 转置，再做 `as.matrix`。正则化强度由 CV 选，不是拍脑袋定的。

## 2. SVM-RFE 筛选（`SVM.R`）

用 `caret::rfe` 做递归特征消除，基学习器是径向基核 SVM（`svmRadial`），候选特征数从 `c(2,4,6,8,10,13,...,40)` 里按交叉验证 RMSE 选最优：

```r
Profile = rfe(x=data, y=as.numeric(as.factor(group)),
              sizes=c(2,4,6,8,seq(10,40,by=3)),
              rfeControl=rfeControl(functions=caretFuncs, method="cv"),
              methods="svmRadial")
```

`Profile$optVariables` 即最终保留的基因，写进 `SVM-RFE.gene.txt`；同时画 RMSE 随变量数的变化曲线，并标出最优点。

**读代码时发现的一个 bug**：脚本最后几行写的是 `svmexp=rt1[lassoGene,,drop=F]` 和 `write.table(lassoexp, ...)`——`lassoGene` 和 `lassoexp` 在这份脚本里根本没有定义（是从 LASSO 脚本复制过来的残留），直接跑会报"找不到对象"。应改成 `featureGenes` 和 `svmexp`。

## 3. 随机森林筛选（`随机森林筛选基因.R`）

两步建森林：

1. 先 `randomForest(as.factor(group)~., data, ntree=1000)`，看 `rf$err.rate[,1]` 找到 OOB 误差最小的树数 `optionTrees`；
2. 用该树数重建模型，再 `importance()` 取 `MeanDecreaseGini`，按重要性降序选 **Gini 下降大于 2** 的基因（另一行注释掉的方案是取前 30 个），写出 `随机森林Genes.txt` 和对应表达矩阵 `imGeneExp.txt`，并输出森林误差图和 `varImpPlot`。

阈值 2 是经验值，换数据集需要重新看重要性分布再定；另外随机森林对特征共线性不敏感但重要性会被相关基因分摊，这点和 LASSO 的"多选一"行为刚好互补。

## 4. 神经网络建模（`机器学习建模.R`）

这份不是筛基因，而是用筛出来的基因做分类：

- `limma::avereps` 合并重复基因名；
- 读差异分析结果 `diff.txt`，按 logFC 正负把基因分成上/下调两组；
- 按每个基因的中位数把表达量二值化：上调基因 `>median → 1`，下调基因 `>median → 0`，拼成 0/1 特征矩阵；
- `neuralnet(con+treat~., data, hidden=5)` 建单隐层 5 节点的神经网络，用 `compute()` 预测，按最大值取类别，输出混淆矩阵和 `Con accuracy / Treat accuracy`，并用 `plotnet()` 画网络结构。

这份脚本的输入写死为 `LASSO.geneExp.txt`，也就是说流程是"LASSO 筛完 → 直接进神经网络"。二值化丢掉了表达量大小信息，只在样本内做中位数切分，跨数据集泛化时要重新考虑。

## 5. 决策树（`决策树.R`）

- `rpart(as.factor(group)~., data, method="class", cp=1e-6)` 先建一棵很深的树；
- `plotcp()` 看交叉验证误差随 cp 的变化，再把 cp 调到 `0.00028` 重建；
- `varImp()` 看变量重要性，`visTree()` 画交互式决策树；
- 脚本开头有一行注释写得很诚实：**"本代码未设置验证集"**——在训练集上建树、在训练集上评估，容易过拟合，真要报告性能得划分训练/验证或做交叉验证。

另外这份脚本用 `gsub("(.*)_(.*)", "\\2", ...)` 从 `_` 后取分组，和前面几份用 `-` 的约定不一致，混用时要注意。

## 转录因子文件

资料包里还有 `Homo_sapiens_TF_protein.fasta`、`Homo_sapiens_TF_Cofactor_protein.fasta` 及对应的 `_TF.txt`、`_TF_cofactors.txt`，用于把筛出的基因和转录因子/共因子注释对应起来——常见用法是看关键基因里有没有富集到调控它的 TF。这批文件只是数据附件，脚本里没用到。

## 总结

这五个脚本连起来是一条标准的"多方法筛特征基因 → 建模验证"课程流水线：LASSO（L1 稀疏）、SVM-RFE（递归消除）、随机森林（Gini 重要性）、决策树（规则可解释），最后用神经网络收尾。作为资料整理，三个提醒值得记住：样本名正则决定分组解析；复制粘贴的变量名会导致脚本直接报错；没有验证集的模型结果只能当演示。
