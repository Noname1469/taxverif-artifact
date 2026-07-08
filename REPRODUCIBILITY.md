# Reproducibility Instructions

## Step 1: Environment

Create the Python environment:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Step 2: Data

Run `notebooks/01_download_datasets.ipynb` to download public COBOL repositories.
No private COBOL code is included in this artifact.

## Step 3: Synthetic benchmark

Run notebooks `02` through `06` to generate synthetic COBOL programs, extract invariants, translate to Java-like code, generate mutations, and evaluate baselines.

## Step 4: Strict generalization

Run `08_training.ipynb` to reproduce repeated strict train-test splits by program identifier and held-out mutation type.

## Step 5: Real-code experiment

Run `07_real_features.ipynb` and `09_visualization.ipynb` to extract lexical, syntactic, and graph-style features from public COBOL files and generate figures.

## Expected outputs

Tables:

```text
results/tables/*.csv
```

Figures:

```text
results/figures/*.pdf
results/figures/*.png
```

Logs:

```text
results/logs/*.log
```
