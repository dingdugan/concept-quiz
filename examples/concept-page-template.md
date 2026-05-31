---
Author: Your Name
Create Time: 2026-01-15
Last Updated: 2026-05-31
Source Type: Wiki
tags:
  - ML
  - Foundations
mastery: 65
last_reviewed: 2026-05-30
---

# 一句话定义

Bias-variance tradeoff describes how a model's total error decomposes into two competing sources — and how reducing one usually increases the other.

# 核心要点

- **Bias**: error from oversimplified assumptions (underfitting)
- **Variance**: error from sensitivity to training data noise (overfitting)
- **Total error** = Bias² + Variance + irreducible noise
- Adding capacity (more parameters / features) → lower bias, higher variance
- Regularization → higher bias, lower variance
- Sweet spot is problem-dependent, not universal

# 与相关概念的关系

- 上游：[[supervised-learning]]——这个 tradeoff 主要出现在监督学习语境
- 下游：[[regularization-techniques]]——是管理 variance 的工具集
- 平行：[[overfitting]] / [[underfitting]]——是这个 tradeoff 的极端表现

# 关键问题（自测）

- Q1: A model has 99% train accuracy and 70% test accuracy. High bias or high variance? How do you fix it?
- Q2: Why does adding more training data help reduce variance but not bias?
- Q3: Give a real example where you'd intentionally tolerate higher bias to reduce variance.
- Q4: How does L1 vs L2 regularization affect this tradeoff differently?

# 个人思考

(留空 / leave blank)

---

## Sources

- [[Statistical Learning Theory - Vapnik]]
- [[ESL Ch 2 - Hastie, Tibshirani, Friedman]]
