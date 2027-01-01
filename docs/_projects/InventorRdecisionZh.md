---
layout: page
title: "rdecision——SM01-HIV 示例修正"
description: 发现并修正联合治疗模型中的错误分母，已被 rdecision 1.3.1.9002 接受。
img: assets/img/inventor/rdecision_sm01_hiv.png
importance: 4
category: inventor_zh
lang: zh
lang_ref: /projects/InventorRdecision/
github: https://github.com/ajsims1704/rdecision
---

*Русская версия: [rdecision — исправление SM01-HIV](/projects/InventorRdecision/) · English: [rdecision — SM01-HIV correction](/projects/InventorRdecisionEn/)*

Roman Gorbenko 在独立复现 *Elementary Semi-Markov Model (Chancellor 1997)* 示例时发现，联合治疗转移矩阵中的 `pAC` 错用了状态 C 的总数 `nC` 作为分母；该转移起始于状态 A，因此应使用 `nA` 进行归一化。

```diff
-pAC <- RR * nAC / nC
+pAC <- RR * nAC / nA
```

由于两种计算得到的概率均四舍五入为 `0.034`，这个错误很难察觉，但它会改变最终的成本效果结果：ICER 从 `6264.0` 变为 `6276.9 GBP/QALY`。修正后的计算复现了 Briggs 等人（2006）习题 2.5 中的 `6276 GBP/QALY` 结果。

软件包作者 Andrew Sims 于 2026 年 12 月 29 日接受了该修正。修正已纳入 **rdecision 1.3.1.9002**，`NEWS.md` 中记录了对 `onsiteseq` 的致谢。

- [Issue #23：错误报告与复现](https://github.com/ajsims1704/rdecision/issues/23)
- [软件包作者的确认](https://github.com/ajsims1704/rdecision/issues/23#issuecomment-8188737459)
- [修正提交](https://github.com/ajsims1704/rdecision/commit/c07a0df4d3a1b2bf7a8c3ecbaebf58842da47476)
- [GitHub 上的 rdecision 软件包](https://github.com/ajsims1704/rdecision)
