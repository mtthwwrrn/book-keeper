# book-keeper: corporate bankruptcy risk data

[Русская версия](README.ru.md)

Two datasets, published separately:

1. **[RFSD scoring dataset](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0):** financial-statement features and future observed EFRSB cases, with three chronological splits.
2. **[Standalone EFRSB snapshot](https://github.com/mtthwwrrn/book-keeper/releases/tag/efrsb-v1.0.0):** 199,606 rows, one row per source entity in the original compilation. No filter based on RFSD membership.

## EFRSB snapshot

Earliest observed case years: **1998–2026** (14,255 missing). Recorded status-update dates: **2002-07-29 to 2026-11-12** (18,585 missing). These ranges describe values in the snapshot, not complete registry coverage; 2026 is partial.

The UTF-8 CSV contains 11 columns and retains all rows from the compiled snapshot. For 1,345 records with uncertain organizational identity, only `first_case_year` and `is_active` are retained; other fields are blank. This is not a list of confirmed court declarations of bankruptcy, and missing data does not establish that a company is solvent.

| Fields | Meaning |
| --- | --- |
| `inn`, `ogrn` | Corporate identifiers where retained. Read them as text. |
| `name`, `region`, `category` | Registry name, region and legal-debtor category. |
| `first_case_year`, `first_case_number` | Earliest observed case year and corresponding case number in the compilation. |
| `last_status`, `status_update_date` | Status and update date retained by the compilation; not a current status certification. |
| `is_active`, `guid` | Registry activity flag and source record identifier. |

Source: [Unified Federal Register of Bankruptcy Information (Fedresurs)](https://bankrot.fedresurs.ru/bankrupts). [Article 28(2) of Federal Law No. 127-FZ](https://www.consultant.ru/document/cons_doc_LAW_39331/1729ce292fc60c57f9e677f2ab0679ccb50772b2/) provides for redistribution of registry information. This is an independently compiled snapshot, not an official publication by the registry operator.

## RFSD attribution

Bondarkov, Ledenev and Skougarevskiy. [RFSD source files and dataset card](https://huggingface.co/datasets/irlspbru/RFSD) · [Data DOI](https://doi.org/10.5281/zenodo.14622208) · [Paper](https://doi.org/10.1038/s41597-025-05150-1). The RFSD source data are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
