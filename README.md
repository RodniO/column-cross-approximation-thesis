# Существование и построение близких к оптимальным столбцовых и крестовых аппроксимаций матриц

**Александр Игоревич Осинский** · Докторская диссертация по вычислительной математике · ИВМ РАН

**[Скачать PDF](./Osinsky-thesis-2026.pdf?raw=true)** (393 с., 4,3 МБ) · [Читать на GitHub](./Osinsky-thesis-2026.pdf) · [Исходная версия и материалы защиты в МГУ](https://dissovet.msu.ru/dissertation/3347) · [English](#english)

## Об этой редакции

Диссертация защищена 23 апреля 2025 года в МГУ имени М. В. Ломоносова. В **исправленной и дополненной авторской редакции от декабря 2026 года** автор исправил обнаруженные ошибки и неточности, дополнил доказательства и привёл новые результаты, полученные после защиты.

В эту редакцию вошли также некоторые следствия и обобщения результатов диссертации, которые автор обсуждал с коллегами. Добавлены ссылки на новые работы, в которых удалось улучшить отдельные результаты диссертации.

### Использование искусственного интеллекта

При подготовке этой редакции автор использовал искусственный интеллект (ИИ) для вычитки текста, поиска литературы и записи математических результатов и их доказательств. Часть исправлений внесена с учётом замечаний и предложений ИИ.

Все изменения в тексте этой редакции автор вносил с помощью ИИ. Если предложенный текст не соответствовал задуманной форме изложения или выбранному автором методу доказательства, автор последовательно уточнял запрос до получения нужного варианта.

В тех случаях, когда ИИ частично или полностью предложил сам результат, пример или метод доказательства, это прямо отмечено в тексте. Так, на с. 48 описано, как ИИ улучшил оценку (2.22), а на с. 132 отмечено, что ИИ получил оценку из теоремы 2.33 и доказал её.

## О работе

Как выбрать несколько столбцов матрицы или несколько её строк и столбцов, чтобы по ним приблизить всю матрицу с точностью, близкой к наилучшей для заданного ранга? В диссертации получены верхние и нижние оценки погрешности таких приближений в норме Чебышёва, спектральной норме и норме Фробениуса. Для выбора строк и столбцов исследуются алгоритмы поиска подматриц большого объёма.

| Где искать | Страницы |
| --- | ---: |
| Определения и связь с QR- и LU-разложениями | 20–36 |
| Верхние и нижние оценки погрешности | 37–148 |
| Вероятностные оценки | 149–178 |
| Поиск подматриц и выбор ранга | 179–280 |
| Численные эксперименты | 281–290 |
| Уравнения Смолуховского, восстановление матриц и неотрицательные аппроксимации | 291–323 |
| Подробные версии алгоритмов (приложение A) | 354–369 |
| Погрешность исключения Гаусса с полным выбором ведущего элемента (приложение D) | 381–393 |

## Как цитировать эту редакцию

Осинский А. И. *Существование и построение близких к оптимальным столбцовых и крестовых аппроксимаций матриц*. Диссертация на соискание учёной степени доктора физико-математических наук. Москва, 2025. Исправленная и дополненная авторская редакция, декабрь 2026 г. 393 с. [Электронная версия](https://github.com/RodniO/column-cross-approximation-thesis).

<details>
<summary>BibTeX</summary>

```bibtex
@phdthesis{Osinsky2026ColumnCross,
  author  = {Осинский, Александр Игоревич},
  title   = {Существование и построение близких к оптимальным столбцовых и крестовых аппроксимаций матриц},
  type    = {Диссертация на соискание учёной степени доктора физико-математических наук},
  school  = {МГУ имени М. В. Ломоносова},
  address = {Москва},
  year    = {2026},
  month   = dec,
  note    = {Исправленная и дополненная авторская редакция. Дата защиты 23 апреля 2025 г.},
  url     = {https://github.com/RodniO/column-cross-approximation-thesis}
}
```

</details>

## English

**Existence and construction of near-optimal column and cross approximations of matrices**

Alexander Osinsky · Doctor of Science dissertation in numerical mathematics · [Full text in Russian](./Osinsky-thesis-2026.pdf?raw=true)

The dissertation studies how accurately a matrix can be approximated using a subset of its columns or a subset of both rows and columns. It gives upper and lower error bounds in the Chebyshev, spectral and Frobenius norms and examines algorithms for selecting large-volume submatrices.

The dissertation was [defended at Lomonosov Moscow State University](https://dissovet.msu.ru/dissertation/3347) on 23 April 2025. The revised and expanded December 2026 edition includes corrections, additional proofs and new results obtained after the defense. It also includes corollaries and generalizations that the author discussed with colleagues, along with references to recent work that improves on some of the original results.

### Use of artificial intelligence

The author used AI throughout the revision process to proofread the text, search the literature and write up mathematical results and proofs. Some corrections arose from comments and suggestions made by AI. When a draft departed from the intended presentation or proof method, the author refined the prompt until the text reflected the intended approach.

The dissertation explicitly identifies results, examples and proof methods proposed in whole or in part by AI. Examples include the improvement to bound (2.22) on p. 48 and the bound and proof in Theorem 2.33 on p. 132.
