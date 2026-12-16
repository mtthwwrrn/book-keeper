# Two-year bankruptcy case risk • RFSD × EFRSB

[Русский](README.md) · **English**  |  [Download](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) · [Jupyter notebook](quickstart.ipynb) · [Data dictionary](data_dictionary.csv) · [Annual counts](annual_stats.csv)

**15,389,762 firm-years** · **4,132,596 entities** · **20 features** · **144,992 positive labels**

Can annual accounts help identify firms likely to appear in a bankruptcy case in the next two years? Each row pairs the financial indicators of one Russian legal entity in one statement year with a binary label. **A case in the registry is not a bankruptcy judgment or a loan default.**

![Positive rates: train 1.0342%, validation 0.7046%, test 0.6156%.](split.svg)

## Data files and coverage

| Download Parquet | Statements | Dec 31 cutoffs | Case years | Rows | Positives |
|:--|:--|:--|:--|--:|--:|
| [train · 804.5 MB](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/train.parquet) | 2012–2018 | 2013–2019 | 2014–2021 | 11,595,491 | 119,918 |
| [validation · 140.4 MB](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/validation.parquet) | 2020 | 2021 | 2022–2023 | 1,929,391 | 13,594 |
| [test · 136.8 MB](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/test.parquet) | 2022 | 2023 | 2024–2025 | 1,864,880 | 11,480 |

**Test example.** Assume 2022 accounts were available by Dec 31, 2023. Take the earliest case year observed for the firm's tax ID (INN) in this snapshot.

| Registry evidence | Label |
|:--|:--|
| Earliest observed case year is 2024 or 2025 | `target = 1` |
| Later case only, or no matched firm | `target = 0` |
| Case by 2023, masked record, or match with an unknown year | Exclude row |

Omitting 2019 and 2021 statements keeps outcome windows disjoint across splits. Within train a single case can label two rows. No 2011 statements passed the filing filter. Reports from 2023 onward lack a full two-year horizon after the cutoff. Partial 2026 is excluded from outcome windows.

## Quick start

For a first batch, install PyArrow and download [train.parquet](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/train.parquet) and [features.json](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/features.json). To check the panel and rerun the model, save all 11 original [release assets](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) in the same folder. GitHub's automatic source archives do not include the dataset.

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

The [notebook](quickstart.ipynb) walks through synthetic labels and streams annual checks. [SHA256SUMS](SHA256SUMS) covers the 11 original release files, including the [original release README](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/README.md), not this page.

## Features and keys

- **Inputs:** the 20 `float32` names in [features.json](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/features.json). Three signed logarithms of assets, revenue and equity, plus 17 ratios for capital structure, liquidity, profitability and turnover.
- **Not inputs:** `firm_id` for grouping, `year` for the statement year, `as_of_year` for the cutoff and `target` for supervision. Unique row key: `(firm_id, year)`.
- [Field definitions](data_dictionary.csv) include types, RFSD line numbers, calculations, clipping bounds and per-split missing percentages. For example, `roa = line_2400 / line_1600` uses year-end assets. A ratio of 0.08 means 8%.
- `signed_log(x) = sign(x) × ln(1 + abs(x))` uses RFSD values without rescaling. Missing is not zero. Dividing by an absolute denominator ≤ 0.01 produces null. Fit imputers on train only.

## Evaluation

Keep chronological splits. Tune parameters, calibration and thresholds on validation. **1,288,111 test firms (69.07%) appear in train.** To assess only previously unseen entities, exclude all test firms appearing in train or validation. This leaves 290,453 rows.

The [reference model](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/baseline.py) uses 3% of train at random (347,398 rows, 3,562 positives, seed 42). Untuned HistGradientBoosting, full holdouts. [Recorded metrics](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/baseline_metrics.json).

| Split | Positive rate | Average precision ↑ | ROC-AUC ↑ | Brier ↓ | Constant Brier ↓ |
|:--|--:|--:|--:|--:|--:|
| validation | 0.00705 | 0.04114 | 0.81849 | 0.006973 | 0.007006 |
| test | 0.00616 | 0.03977 | 0.82770 | 0.006144 | 0.006135 |

Test average precision exceeds prevalence, but the Brier score is slightly worse than predicting 3,562 / 347,398 for every firm. ROC-AUC measures ranking, not accuracy. Do not treat these scores as calibrated default probabilities.

## Selection and limits

The nine RFSD partitions contain 41,049,036 source rows. Require `filed=1`, `imputed=0`, `eligible=1`, `financial=0`, `articulated=1`, `outlier=0` and positive finite assets. Match on exact numeric INNs trimmed and left-padded from 1–10 digits to ten. Exclude firms dissolved by the cutoff and ambiguous firm-year duplicates. [Annual exclusions](annual_stats.csv) · [Audit](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/audit.json) · [Build script](https://github.com/mtthwwrrn/book-keeper/releases/download/scoring-v1.0.0/build_scoring.py).

- The earliest year parsed from `lastLegalCase.number` need not be the first case ever or the year of publication. A zero means no observed event in the window.
- Exact filing dates and historical vintages are unavailable. A one-year availability lag is assumed. Later corrections may be present. The selection excludes some firms, including financial institutions.
- `firm_id` is a keyed 16-byte BLAKE2b pseudonym. There is no public direct INN join. Unique financial values can still permit linkage. Training needs no key, but byte-identical reconstruction requires the private key and non-public input snapshot.

## Sources and citation

1. Sergey Bondarkov, Victor Ledenev, Dmitriy Skougarevskiy. [Russian Financial Statements Database, v3.1.0](https://huggingface.co/datasets/irlspbru/RFSD) · [Paper](https://doi.org/10.1038/s41597-025-05150-1) · [Zenodo](https://doi.org/10.5281/zenodo.14622208). The authors specify [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for RFSD. Changes: filtering, feature engineering, matching and labeling.
2. [EFRSB, Fedresurs](https://bankrot.fedresurs.ru/bankrupts) · [Registry extract](https://github.com/mtthwwrrn/book-keeper/releases/tag/efrsb-v1.0.0). This is an unofficial derivative. RFSD terms do not automatically apply to the registry.
3. Cite [mtthwwrrn/book-keeper, scoring-v1.0.0](https://github.com/mtthwwrrn/book-keeper/releases/tag/scoring-v1.0.0) with the statement years and both source datasets.
