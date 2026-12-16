# book-keeper: RFSD and EFRSB

This release contains three separate datasets, not one merged financial table:

1. **RFSD, 2011–2025.** The original financial statement panel, one Parquet file per year. The year is in the file name. These are unchanged copies of the source partitions.
2. **RFSD × EFRSB by INN.** Exact overlap between the two sources, keyed by corporate taxpayer identifier. Read INN as text.
3. **Standalone EFRSB.** The compiled registry snapshot, independent of the overlap filter.

## Sources and interpretation

RFSD: Bondarkov, Ledenev and Skougarevskiy. [Original files and license](https://huggingface.co/datasets/irlspbru/RFSD) · [Data DOI](https://doi.org/10.5281/zenodo.14622208) · [Paper](https://doi.org/10.1038/s41597-025-05150-1). RFSD files are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

EFRSB: [Unified Federal Register of Bankruptcy Information (Fedresurs)](https://bankrot.fedresurs.ru/bankrupts), compiled as an independent snapshot; [Federal Law No. 127-FZ, Article 28(2)](https://www.consultant.ru/document/cons_doc_LAW_39331/1729ce292fc60c57f9e677f2ab0679ccb50772b2/) provides for redistribution of registry information. A match indicates the entity was observed in the registry, not necessarily that a court declared it bankrupt. A non-match is not proof of solvency. See release notes for exact coverage, field definitions and privacy handling.
