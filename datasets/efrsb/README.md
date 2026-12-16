# ЕФРСБ: записи о должниках / EFRSB: Russian Debtor Records

**199 606 записей** · **11 полей** · **1998–2026** по наблюдаемому году дела (2026 неполный)  
**199,606 rows** · **11 fields** · **1998–2026** by observed case year (2026 is partial)

[CSV · 81,9 МБ](https://github.com/mtthwwrrn/book-keeper/releases/download/efrsb-v1.0.0/efrsb_all.csv) · [Parquet · 11,0 МБ](https://github.com/mtthwwrrn/book-keeper/releases/download/efrsb-v1.0.0/efrsb_all.parquet) · [Схема / Schema](datapackage.json) · [Ноутбук / Notebook](quickstart.ipynb) · [Релиз / Release](https://github.com/mtthwwrrn/book-keeper/releases/tag/efrsb-v1.0.0)

![Год дела по записям: рост до 2017 года, 2026 неполный. EFRSB rows by observed case year; 2026 is partial.](coverage.svg)

## Русский

Это самостоятельный снимок выгрузки записей о должниках из Единого федерального реестра сведений о банкротстве (ЕФРСБ). Данные **не ограничены компаниями из RFSD** и не содержат скоринговой разметки. Одна строка соответствует одной сгруппированной записи по исходному ИНН. Наличие записи **не означает**, что суд признал юрлицо банкротом.

**Покрытие.** У 185 351 строки определён год дела, у 14 255 он отсутствует. По полю обновления статуса наблюдаемый диапазон — 29.07.2002–12.11.2026. Это не период сбора, не диапазон дат судебных решений и не подтверждение полноты реестра между двумя датами. В выгрузке присутствуют 89 непустых региональных меток и 12 категорий должников, значения не нормализованы. [Число записей по годам](coverage_by_case_year.csv) · [пропуски и контрольные суммы](profile.json).

**Как получено.** Источник — [раздел должников ЕФРСБ / Федресурс](https://bankrot.fedresurs.ru/bankrupts). Неофициальная выгрузка book-keeper: записи сгруппированы по ИНН, год получен из номера дела `lastLegalCase.number`; если есть несколько наблюдаемых записей, взят минимальный известный год. Он не обязательно совпадает с первым делом в истории или годом публикации. Статус и флаг активности взяты из сведений выбранной записи; они не описывают текущее состояние компании и не гарантируют хронологически последнего судебного решения.

**Пропуски и защита данных.** Все 199 606 строк текущей выгрузки сохранены. В 1 345 строках, где не удалось уверенно подтвердить, что это сведения о юрлице, оставлены только год дела и флаг активности (если значение есть). Остальные поля пустые. Для остальных записей пропуск также может означать, что данных нет в источнике. Не пытайтесь восстановить скрытые значения.

**Подходит** для анализа покрытия выгрузки, частот категорий и региональных меток, а также сопоставления по непустому ИНН. **Не подходит сам по себе** для подсчёта подтверждённых банкротств, оценки их доли среди всех компаний или принятия решений по отдельному должнику. Для таких задач проверяйте первичные публикации и судебные акты. Разбивка на train/test здесь не предусмотрена: [готовый набор для скоринга](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) опубликован отдельно.

## English

This is a standalone snapshot of debtor records from the Unified Federal Register of Bankruptcy Information (EFRSB / Fedresurs), published as an unofficial book-keeper dataset. It is **not restricted to RFSD entities** and is not a labeled scoring dataset. Each row represents a record grouped by the original tax ID (INN). A registry entry **does not establish that a court declared the entity bankrupt**.

**Coverage.** A case year is present in 185,351 rows and missing in 14,255. Observed status-update dates span July 29, 2002 to November 12, 2026. These endpoints are not collection dates or court decision dates and do not imply continuous coverage. There are 89 non-empty source region labels and 12 debtor categories; neither was harmonized. See [annual counts](coverage_by_case_year.csv) and [missingness and checksums](profile.json).

**Construction.** Records from the [EFRSB debtor section](https://bankrot.fedresurs.ru/bankrupts) were grouped by tax ID. The earliest available year parsed from `lastLegalCase.number` was retained; this need not be the first case ever or the year of publication. Status and activity come from selected records and are not guaranteed to reflect the current state or the latest court decision.

**Missing values and privacy.** All 199,606 rows from the snapshot were retained. In 1,345 records that could not confidently be classified as legal-entity records, only the case year and source activity flag remain, if available. Other missing values may reflect omissions in the source. Do not attempt to recover masked values.

**Use for** coverage analysis, summaries of observed categories and region labels, and joins on non-null INN. **Do not use the snapshot alone** to count court-confirmed bankruptcies, estimate the bankruptcy rate across all businesses, or make decisions about individual debtors. Check primary publications and court records for those purposes. There are no training/test splits here; the [scoring dataset](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) is a separate publication.

## Словарь полей / Data dictionary

| Поле / Field | Тип в Parquet | Что означает / Meaning | Пусто / Missing |
|---|---|---|---:|
| `inn` | string | ИНН, 10 цифр / 10-digit tax ID | 1 345 |
| `ogrn` | string | ОГРН, 13 цифр / 13-digit state registration number | 1 345 |
| `name` | string | Наименование из записи / Entity name as recorded | 1 345 |
| `region` | string | Регион из источника / Source region label | 1 345 |
| `category` | string | Категория должника / Debtor category | 1 345 |
| `first_case_year` | int16 | Минимальный известный год дела / Earliest observed case year | 14 255 |
| `first_case_number` | string | Номер дела из реестровой записи / Case number in the selected record | 15 406 |
| `last_status` | string | Текст статуса из записи / Status text from the selected record | 1 990 |
| `status_update_date` | date32 | Дата обновления статуса / Status update date | 18 585 |
| `is_active` | bool | Флаг активности источника, не платёжеспособность / Source activity flag, not solvency | 0 |
| `guid` | string | Идентификатор записи / Registry record ID | 1 345 |

CSV: UTF‑8 без BOM, разделитель — запятая, пропуски — пустые ячейки; дата записана как `YYYY-MM-DDT00:00:00`. ИНН, ОГРН и GUID импортируйте как текст. В Parquet пустые ячейки становятся `null`, дата хранится как календарная дата без времени. Все 199 606 строк и 11 полей сверены после обратного преобразования из Parquet, включая 8 865 непустых ИНН с ведущим нулём.

CSV: UTF‑8 without BOM, comma-delimited, blanks represent missing values, date text uses `YYYY-MM-DDT00:00:00`. Import INN, OGRN and GUID as text. Parquet stores blanks as null and the status date as a calendar date. All 199,606 rows and 11 columns were round-trip verified, including 8,865 non-empty INNs with leading zeros.

## Быстрый старт / Quick start

```python
import pandas as pd

# Recommended: typed and compact.
df = pd.read_parquet("efrsb_all.parquet")

# CSV alternative: preserve identifiers as text and parse only empty cells as missing.
# df = pd.read_csv(
#     "efrsb_all.csv",
#     dtype={"inn": "string", "ogrn": "string", "guid": "string",
#            "first_case_year": "Int16"},
#     keep_default_na=False, na_values=[""],
# )

print(df["first_case_year"].value_counts(dropna=False).sort_index())
```

[Ноутбук / Notebook](quickstart.ipynb) читает набор локально или из Kaggle Input, сверяет покрытие и показывает распределение по годам.

## Цитирование / Citation

**book-keeper.** *EFRSB: Russian Debtor Records (1998–2026)*, v1.0.0. [Release](https://github.com/mtthwwrrn/book-keeper/releases/tag/efrsb-v1.0.0). Data source: [Fedresurs / EFRSB](https://bankrot.fedresurs.ru/bankrupts).

Карточка следует рекомендациям [Kaggle Datasets](https://www.kaggle.com/docs/datasets) и [Hugging Face Dataset Cards](https://huggingface.co/docs/hub/en/datasets-cards). [Машиночитаемые поля](datapackage.json) описаны в формате [Frictionless Table Schema](https://specs.frictionlessdata.io/table-schema/).

