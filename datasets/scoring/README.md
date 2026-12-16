# Риск дела о банкротстве • RFSD × ЕФРСБ

**Русский** · [English](English.md)  |  [Скачать данные](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) · [Пример в Jupyter](quickstart.ipynb) · [Словарь 24 полей](data_dictionary.csv) · [Статистика по годам](annual_stats.csv)

**15 389 762 строки** · **4 132 596 юрлиц** · **20 признаков** · **144 992 положительные метки**

Можно ли по годовой отчётности компании предсказать появление дела в ближайшие два года? В каждой строке собраны финансовые показатели одного российского юрлица за один год и готовая бинарная метка. **Метка означает наличие дела в выгрузке, а не признание компании банкротом или дефолт по кредиту.**

![Доли положительных меток: обучение 1,0342%, проверка 0,7046%, тест 0,6156%.](split.svg)

## Файлы и даты

| Скачать Parquet | Год отчёта | Срез на 31 декабря | Годы дел | Строк | Метка 1 |
|:--|:--|:--|:--|--:|--:|
| [train · 804,5 МБ](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/train.parquet) | 2012–2018 | 2013–2019 | 2014–2021 | 11 595 491 | 119 918 |
| [validation · 140,4 МБ](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/validation.parquet) | 2020 | 2021 | 2022–2023 | 1 929 391 | 13 594 |
| [test · 136,8 МБ](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/test.parquet) | 2022 | 2023 | 2024–2025 | 1 864 880 | 11 480 |

**Пример для теста.** Считаем, что отчёт за 2022 год доступен к 31.12.2023. Из номеров дел по ИНН берём самый ранний год, который удалось установить в этой выгрузке.

| Что известно на этапе разметки | Результат |
|:--|:--|
| Самый ранний известный год дела: 2024 или 2025 | `target = 1` |
| Только более позднее дело либо ИНН не найден в реестре | `target = 0` |
| Дело не позднее 2023 года, год неизвестен при совпадении или запись скрыта | Исключаем строку |

Отчёты за 2019 и 2021 годы пропущены, чтобы окна наблюдения между выборками не пересекались. Внутри train одно дело может дать две положительные строки. В 2011 году нет поданных отчётов по фильтру RFSD. Для отчётов с 2023 года ещё нет двух полных лет наблюдения после среза. Неполный 2026 год не используется как целевой.

## С чего начать

Для примера нужны [train.parquet](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/train.parquet), [features.json](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/features.json) и PyArrow. Чтобы проверить все файлы и повторить обучение, скачайте 11 файлов **из раздела Assets** [релиза](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) в одну папку. Архивы GitHub `Source code` не содержат датасет.

```python
import json
from pathlib import Path
import pyarrow.parquet as pq

features = json.loads(Path("features.json").read_text(encoding="utf-8"))
train = pq.ParquetFile("train.parquet")
batch = next(train.iter_batches(batch_size=4096, columns=features + ["target"]))
X, y = batch.select(features), batch["target"]
print(X.shape, len(y))  # (4096, 20) 4096
```

```sh
python -m pip install -r requirements.txt
python verify.py
python baseline.py
```

[Ноутбук](quickstart.ipynb) показывает расчёт метки на вымышленных примерах и проверяет все годы по частям. [SHA256SUMS](SHA256SUMS) относится к исходным 11 файлам релиза. В частности, `README.md` в списке означает [документацию из релиза](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/README.md), а не эту страницу.

## Какие поля использовать

- **В модель:** ровно 20 полей `float32` из [features.json](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/features.json). Это размеры активов, выручки и капитала в логарифмах и 17 коэффициентов структуры баланса, ликвидности, рентабельности и оборачиваемости.
- **Вне модели:** `firm_id` для группировки, `year` для года отчёта, `as_of_year` для года среза, `target` для проверки прогноза. Уникальный ключ строки: `(firm_id, year)`.
- [Словарь полей](data_dictionary.csv) содержит типы, номера строк RFSD, формулы, границы обрезки и доли пропусков в процентах по каждой выборке. Например, `roa = line_2400 / line_1600`: чистая прибыль, делённая на активы на конец года. Результат 0,08 означает 8%.
- `signed_log(x) = sign(x) × ln(1 + abs(x))` применяется к исходной величине RFSD без пересчёта масштаба. Пропуски не равны нулю. Деление при `abs(знаменатель) ≤ 0,01` даёт пропуск. Если нужна замена пропусков, рассчитывайте параметры только на train.

## Как оценивать результат

Не перемешивайте годы. Параметры, калибровку и порог выбирайте на validation. Это проверка на будущих периодах, а не на полностью новых компаниях: **1 288 111 юрлиц из test (69,07%) встречались в train**. Для отдельной оценки на новых компаниях исключите из test юрлица, встречавшиеся в train или validation. Останется 290 453 строки.

[Базовая модель](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/baseline.py) обучена на случайных 3% train: 347 398 строк, 3 562 единицы, seed 42. HistGradientBoosting без настройки, контрольные выборки целиком. [Полные метрики](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/baseline_metrics.json).

| Выборка | Доля единиц | Average precision ↑ | ROC-AUC ↑ | Brier ↓ | Brier постоянного прогноза ↓ |
|:--|--:|--:|--:|--:|--:|
| validation | 0,00705 | 0,04114 | 0,81849 | 0,006973 | 0,007006 |
| test | 0,00616 | 0,03977 | 0,82770 | 0,006144 | 0,006135 |

Модель полезна для ранжирования: на тесте средняя точность (AP) выше доли единиц. Но ошибка вероятностей по Brier чуть **выше**, чем если всем дать одно значение 3 562 / 347 398. ROC-AUC не равен доле правильных ответов. Не считайте выход модели готовой вероятностью дефолта.

## Отбор и ограничения

В девяти отчётных годах было 41 049 036 исходных строк. Условия: `filed=1`, `imputed=0`, `eligible=1`, `financial=0`, `articulated=1`, `outlier=0`, конечные положительные активы. Сопоставление по точному ИНН из 1–10 цифр после дополнения слева нулями до 10 знаков. Исключены юрлица, прекратившие деятельность к дате среза, и неоднозначные дубли. [Разбор отбора по годам](annual_stats.csv) · [Аудит](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/audit.json) · [Код сборки](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/build_scoring.py).

- Год из `lastLegalCase.number` может не совпадать с годом первого дела в истории или с датой публикации. Ноль означает лишь отсутствие наблюдаемого события в окне.
- Точных дат подачи отчётности и её исторических версий нет. Лаг в год условный, в данных возможны поздние исправления. Отбор исключает часть компаний, в том числе финансовые организации.
- `firm_id` представляет собой 16-байтовый псевдоним BLAKE2b с закрытым ключом. Объединить его с реестром по ИНН напрямую нельзя. Редкие сочетания показателей не гарантируют анонимности. Для обучения ключ не нужен, но без него и непубличной исходной выгрузки не получится побайтно воспроизвести файлы.

## Источники и цитирование

1. Sergey Bondarkov, Victor Ledenev, Dmitriy Skougarevskiy. [Russian Financial Statements Database, v3.1.0](https://huggingface.co/datasets/irlspbru/RFSD) · [Публикация](https://doi.org/10.1038/s41597-025-05150-1) · [Zenodo](https://doi.org/10.5281/zenodo.14622208). Авторы указывают [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) для RFSD. Изменения: отбор отчётов, расчёт признаков, сопоставление и разметка.
2. [ЕФРСБ, Федресурс](https://bankrot.fedresurs.ru/bankrupts) · [Отдельная выгрузка реестра](https://github.com/mtthwwrrn/book-keeper/releases/tag/efrsb-v1.0.0). Это неофициальная производная выборка. Условия RFSD не определяют автоматически режим использования всего реестра.
3. Для воспроизводимости укажите [mtthwwrrn/book-keeper, scoring-v1.0.0](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0), используемые годы и обе исходные базы.
