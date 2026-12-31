---
layout: page
title: "RefCheck: checking mutation catalogues against the references that pipelines actually use"
description: 根据流程实际使用的参考序列和注释检查突变目录，部分比较函数已在 Lean 4 中得到形式化证明。
img: assets/img/inventor/refcheck.png
importance: 2
category: inventor_zh
lang: zh
lang_ref: /projects/InventorRefCheck/
github: https://github.com/onsiteseq/refcheck
---

*Русская версия: [RefCheck](/projects/InventorRefCheck/) · English: [RefCheck](/projects/InventorRefCheckEn/)*

RefCheck 检查突变目录中的碱基、密码子、氨基酸残基和位置等断言，是否与流程实际使用的 FASTA 参考序列及 GFF 或 GenBank 注释一致。输入文件通过 SHA-256 固定，结果明确区分 `PASS`、`MISMATCH` 和 `INCOMPLETE`。部分比较函数已在 Lean 4 中得到形式化证明。

- [GitHub 上的源代码与示例](https://github.com/onsiteseq/refcheck)
- [Zenodo 上的存档与引用信息](https://doi.org/10.5281/zenodo.24834307)

仅供科研使用。RefCheck 不用于诊断、表型预测或治疗决策。

## 引用格式

> Gorbenko, R. A. (2026). *RefCheck: checking mutation catalogues against the references that pipelines actually use* (Version 0.3.1-manuscript-r1) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.24834307](https://doi.org/10.5281/zenodo.24834307)
