# book-keeper · Open insolvency datasets

[На русском →](README.ru.md)

Two different research datasets. Pick the one that matches your task:

| Dataset | What's inside | Time coverage | Start here |
| --- | --- | --- | --- |
| **EFRSB registry snapshot** | 199,606 rows, 11 fields. Observed insolvency-registry records; not a list of court declarations. | First observed cases **1998–2026**; status dates through **12 Nov 2026**. The latest year is partial. | [Data card](datasets/efrsb/) · [Files and versions](https://github.com/mtthwwrrn/book-keeper/releases/tag/efrsb-v1.0.0) |
| **RFSD scoring dataset** | 15,389,762 entity-years, 20 features and a two-year registry-event target. Separate train, validation and test files. | Financial statements **2012–2022** (selected years); final outcome window **2024–2025**. | [Data card](datasets/scoring/) · [Files and versions](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) |

Both cards include file descriptions, provenance, coverage, limitations and a quick start. Download data from the release **Assets** section. GitHub's automatic **Source code** archives contain repository files, not the CSV or Parquet datasets.

Sources: [EFRSB (Fedresurs)](https://bankrot.fedresurs.ru/bankrupts) and [RFSD v3.1.0](https://huggingface.co/datasets/irlspbru/RFSD) ([paper](https://doi.org/10.1038/s41597-025-05150-1)). Source-specific reuse information is in each card.
