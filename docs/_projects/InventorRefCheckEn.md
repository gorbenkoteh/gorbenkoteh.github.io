---
layout: page
title: "RefCheck: checking mutation catalogues against the references that pipelines actually use"
description: Checks mutation catalogues against the references and annotations actually used by a pipeline. Selected comparison functions are proved in Lean 4.
img: assets/img/inventor/refcheck.png
importance: 2
category: inventor_en
lang: en
lang_ref: /projects/InventorRefCheckZh/
github: https://github.com/onsiteseq/refcheck
---

*Русская версия: [RefCheck](/projects/InventorRefCheck/) · 中文版：[RefCheck](/projects/InventorRefCheckZh/)*

RefCheck checks that mutation catalogue assertions — a base, codon, residue and position — agree with the FASTA reference and GFF or GenBank annotation actually supplied to a pipeline. Input files are pinned by SHA-256, and the result explicitly distinguishes `PASS`, `MISMATCH` and `INCOMPLETE`. Selected comparison functions are formally proved in Lean 4.

- [Source code and examples on GitHub](https://github.com/onsiteseq/refcheck)
- [Archive and citation on Zenodo](https://doi.org/10.5281/zenodo.24834307)

Research use only. RefCheck does not diagnose, predict phenotype or inform treatment.

## How to cite

> Gorbenko, R. A. (2026). *RefCheck: checking mutation catalogues against the references that pipelines actually use* (Version 0.3.1-manuscript-r1) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.24834307](https://doi.org/10.5281/zenodo.24834307)
