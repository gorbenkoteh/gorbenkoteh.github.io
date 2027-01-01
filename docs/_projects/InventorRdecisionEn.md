---
layout: page
title: "rdecision — SM01-HIV vignette correction"
description: An incorrect denominator in the combination-therapy model was found and corrected. Accepted in rdecision 1.3.1.9002.
img: assets/img/inventor/rdecision_sm01_hiv.png
importance: 4
category: inventor_en
lang: en
lang_ref: /projects/InventorRdecisionZh/
github: https://github.com/ajsims1704/rdecision
---

*Русская версия: [rdecision — исправление SM01-HIV](/projects/InventorRdecision/) · 中文版：[rdecision——SM01-HIV 修正](/projects/InventorRdecisionZh/)*

While independently reproducing the *Elementary Semi-Markov Model (Chancellor 1997)* vignette, Roman Gorbenko found an error in the combination-therapy transition matrix: `pAC` was calculated using the state C total (`nC`), although the transition starts in state A and must be normalized by `nA`.

```diff
-pAC <- RR * nAC / nC
+pAC <- RR * nAC / nA
```

The error was nearly invisible because the probability rounded to `0.034` either way, but it affected the final cost-effectiveness result: the ICER changed from `6264.0` to `6276.9 GBP/QALY`. The corrected calculation reproduces the `6276 GBP/QALY` result from Exercise 2.5 in Briggs et al. (2006).

Package author Andrew Sims accepted the correction on 29 December 2026. It was included in **rdecision 1.3.1.9002**, with thanks to `onsiteseq` recorded in `NEWS.md`.

- [Issue #23: error report and reproduction](https://github.com/ajsims1704/rdecision/issues/23)
- [Confirmation from the package author](https://github.com/ajsims1704/rdecision/issues/23#issuecomment-8188737459)
- [Correction commit](https://github.com/ajsims1704/rdecision/commit/c07a0df4d3a1b2bf7a8c3ecbaebf58842da47476)
- [rdecision package on GitHub](https://github.com/ajsims1704/rdecision)
