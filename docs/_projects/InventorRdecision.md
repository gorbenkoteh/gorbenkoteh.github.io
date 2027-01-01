---
layout: page
title: "rdecision — исправление SM01-HIV"
description: Обнаружен неверный знаменатель в модели комбинированной терапии. Исправление принято в rdecision 1.3.1.9002.
img: assets/img/inventor/rdecision_sm01_hiv.png
importance: 4
category: inventor
lang: ru
lang_ref: /projects/InventorRdecisionEn/
github: https://github.com/ajsims1704/rdecision
---

*English: [rdecision — SM01-HIV correction](/projects/InventorRdecisionEn/) · 中文版：[rdecision——SM01-HIV 修正](/projects/InventorRdecisionZh/)*

При независимом воспроизведении виньетки *Elementary Semi-Markov Model (Chancellor 1997)* Роман Горбенко обнаружил ошибку в матрице переходов комбинированной терапии: вероятность `pAC` вычислялась через итог состояния C (`nC`), хотя переход исходит из состояния A и должен нормироваться на `nA`.

```diff
-pAC <- RR * nAC / nC
+pAC <- RR * nAC / nA
```

Ошибка была почти незаметна из-за округления вероятности до `0.034`, но влияла на итоговый показатель cost-effectiveness: ICER менялся с `6264,0` на `6276,9 GBP/QALY`. Исправленный расчёт воспроизводит результат `6276 GBP/QALY` из упражнения 2.5 книги Briggs et al. (2006).

Автор пакета Andrew Sims принял исправление 29 декабря 2026 года. Оно вошло в версию **rdecision 1.3.1.9002**, а в `NEWS.md` отмечена благодарность `onsiteseq`.

- [Issue #23: описание ошибки и воспроизведение](https://github.com/ajsims1704/rdecision/issues/23)
- [Подтверждение автора пакета](https://github.com/ajsims1704/rdecision/issues/23#issuecomment-8188737459)
- [Коммит с исправлением](https://github.com/ajsims1704/rdecision/commit/c07a0df4d3a1b2bf7a8c3ecbaebf58842da47476)
- [Пакет rdecision на GitHub](https://github.com/ajsims1704/rdecision)
