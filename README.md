# Fine-Grained Semantic Classification of Disaster-Related Social Media Text

This repository contains the public code, evaluation data, and result artifacts for the paper:

> Fine-Grained Semantic Classification of Disaster-Related Social Media Text for Emergency Management

The study evaluates six actionable semantic categories for disaster-related social media posts: `casualty`, `infrastructure_damage`, `request_for_help`, `rescue_or_aid`, `shelter_or_supply`, and `situation_update`.

## Repository Contents

```text
configs/                 Label definitions
data/                    Small public evaluation files and sample format
docs/                    Data and reproducibility notes
figures/                 Paper figures
results/metrics/         Machine-readable metrics
results/tables/          Paper result tables
src/                     Data conversion, training, evaluation, and figure scripts
```

Large model checkpoints, raw third-party datasets, local caches, and credentials are intentionally excluded.

## Data

The main English experiments use public third-party datasets that should be downloaded from their original sources:

- CrisisSense-LLM: https://github.com/KaiYin97/CrsisLLM
- HumAID: https://crisisnlp.qcri.org/

This repository includes:

- `data/sample/example_format.csv`: expected CSV format.
- `data/chinese_gold_177_reviewed.csv`: manually reviewed Chinese evaluation set used for boundary testing. It contains 160 informative examples with at least one semantic label and 17 non-informative examples with no positive semantic label.
- `data/chinese_gold_177_translated.csv`: the same Chinese evaluation set with English translations used in the translation-bridge experiment.

See `docs/DATA_STATEMENT.md` for field definitions and reuse notes.

## Main Results

| Method | Subset Acc | Macro-F1 | Micro-F1 |
|---|---:|---:|---:|
| TF-IDF + Logistic Regression | 0.6641 | 0.6133 | 0.7784 |
| BERT-base | 0.9076 | 0.8824 | 0.9157 |
| BART-MNLI Zero-shot | 0.0570 | 0.3581 | 0.3623 |

External validation on HumAID gives `Macro-F1 = 0.8132`.

Chinese boundary-test results:

| Setting | Chinese Subset Acc | Chinese Macro-F1 | Chinese Micro-F1 |
|---|---:|---:|---:|
| English BERT-base, direct Chinese input | 0.0960 | 0.0522 | 0.0965 |
| mBERT, English training then Chinese transfer | 0.1921 | 0.2684 | 0.3632 |
| Chinese-to-English translation + English BERT-base | 0.2090 | 0.3603 | 0.4784 |

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Install the GPU-enabled PyTorch build separately if needed.

## Reproduction Workflow

1. Download CrisisSense-LLM and place `dialog.json` under `data/external/CrisisSense_LLM/data/`.
2. Download HumAID event files and place them under `data/external/humaid_hf_events/`.
3. Convert the source datasets.
4. Train baselines and Transformer models.
5. Run external validation, cross-lingual evaluation, translation-bridge evaluation, and selective adjudication.

Detailed commands are provided in `docs/REPRODUCIBILITY.md`.

## Citation

This repository is provided as validation material during manuscript review. Formal citation information will be added after the paper is accepted.

## License

Code is released under the MIT License. Third-party datasets remain under their original licenses and terms of use.
