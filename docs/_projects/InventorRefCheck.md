---
layout: page
title: "RefCheck: checking mutation catalogues against the references that pipelines actually use"
description: Проверка каталогов мутаций по референсам и аннотациям, которые фактически использует пайплайн. Ядро сравнений доказано на Lean 4.
img: assets/img/inventor/refcheck.png
importance: 2
category: inventor
lang: ru
lang_ref: /projects/InventorRefCheckEn/
github: https://github.com/onsiteseq/refcheck
---

*English: [RefCheck](/projects/InventorRefCheckEn/) · 中文版：[RefCheck](/projects/InventorRefCheckZh/)*

RefCheck проверяет, что утверждения каталога мутаций — основание, кодон, аминокислотный остаток и позиция — согласуются с референсными FASTA и аннотацией GFF или GenBank, которые фактически использует пайплайн. Входные файлы фиксируются по SHA-256, а результат явно различает `PASS`, `MISMATCH` и `INCOMPLETE`. Отдельные функции сравнения формально доказаны на Lean 4.

- [Исходный код и примеры на GitHub](https://github.com/onsiteseq/refcheck)
- [Архив и цитата на Zenodo](https://doi.org/10.5281/zenodo.24834307)

Только для научных исследований. RefCheck не предназначен для диагностики, прогнозирования фенотипа или выбора лечения.

## Как цитировать

> Gorbenko, R. A. (2026). *RefCheck: checking mutation catalogues against the references that pipelines actually use* (Version 0.3.1-manuscript-r1) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.24834307](https://doi.org/10.5281/zenodo.24834307)
