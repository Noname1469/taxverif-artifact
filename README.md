# TaxVerif Artifact

Anonymous artifact template for the paper:

**TaxVerif: Verification-Oriented COBOL Tax-Code Migration via Invariant Extraction and Semantic Validation**

This repository contains the reproducibility scaffold for the TaxVerif experiments. The notebooks should be added to `notebooks/` and executed sequentially.

## Repository layout

```text
taxverif-artifact/
├── data/                  # downloaded/generated data; large files are not committed
├── notebooks/             # experiment notebooks 01–09
├── src/                   # reusable Python modules
├── configs/               # experiment settings
├── scripts/               # command-line helpers
├── results/               # generated tables, figures, and logs
└── docs/                  # artifact documentation
```

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Alternatively, with Conda:

```bash
conda env create -f environment.yml
conda activate taxverif
```

## Execution order

Place the experiment notebooks into `notebooks/` and run them in order:

```text
01_download_datasets.ipynb
02_generate_synthetic.ipynb
03_extract_invariants.ipynb
04_translate_java.ipynb
05_mutation_generation.ipynb
06_baseline.ipynb
07_real_features.ipynb
08_training.ipynb
09_visualization.ipynb
```

Expected outputs are written to:

```text
results/tables/
results/figures/
results/logs/
```

## Anonymity

This artifact template intentionally contains no author names, personal paths, institutional credentials, private repository URLs, or non-anonymous metadata.
