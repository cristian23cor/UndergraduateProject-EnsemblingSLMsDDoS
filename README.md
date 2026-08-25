# CasSLM

**A Cascade Ensemble of Task-Specific Small Language Models for Multiclass DDoS Classification**

Official implementation of the paper *CasSLM: A Cascade Ensemble of Task-Specific Small Language Models for Multiclass DDoS Classification*.

CasSLM decomposes multiclass DDoS classification on CIC-DDoS2019 into three well-scoped subtasks, each assigned to a dedicated fine-tuned encoder-only SLM, and consolidates the partial decisions through a fixed-rule aggregation stage. No single model bears the complexity of the full imbalanced label space, and the decision most likely to release a minority-class record is subject to review by a later stage.

---

## Results

Evaluated on the held-out CIC-DDoS2019 test partition (79,479 records, natural class distribution) against eight single-model baselines fine-tuned directly on the full six-class problem.

| System | Accuracy | F1-macro | F1-weighted | Latency (ms/sample) |
|---|---|---|---|---|
| **CasSLM** | **0.9280** | **0.8732** | **0.9254** | 20.36 |
| XLNet (best baseline) | 0.8896 | 0.7950 | 0.8583 | 22.01 |
| CasSLM w/o Stage 2A | 0.9021 | 0.8198 | 0.8780 | — |

The margin is widest in F1-macro (+7.82 points over the best baseline). The ablation attributes 2.48 points to the cascade decomposition itself and 5.34 to the Benign Validator.

---

## Architecture

```
                        ┌─────────────────┐
                        │  Flow record    │
                        │ (key-value text)│
                        └────────┬────────┘
                                 │
                    ┌────────────▼────────────┐
                    │ Stage 1: Attack Detector│
                    │      MiniLM-L6          │
                    └───────┬─────────┬───────┘
                  P < θ₁    │         │    P ≥ θ₁
              ┌─────────────┘         └─────────────┐
              ▼                                     ▼
   ┌──────────────────────┐            ┌────────────────────────┐
   │ Stage 2A:            │            │ Stage 2B:              │
   │ Benign Validator     │            │ Multiclass Classifier  │
   │ RoBERTa-base         │            │ DistilBERT-base        │
   └──────────┬───────────┘            └───────────┬────────────┘
              │                                    │
              └──────────────┬─────────────────────┘
                             ▼
                  ┌────────────────────┐
                  │ Stage 3: Output    │
                  │ Aggregation        │
                  └────────────────────┘
```

**Output classes:** Benign, LDAP, MSSQL, NetBIOS, UDP, Other (Syn + UDPLag).

| Stage | Model | Subtask | Selection criterion |
|---|---|---|---|
| 1 — Attack Detector | MiniLM-L6 | Binary {Benign, Attack} over all records | F1 vs. inference latency |
| 2A — Benign Validator | RoBERTa-base | Binary {Benign, Other}, few-sample regime (240 training records) | Ability to learn under data scarcity |
| 2B — Multiclass Attack Classifier | DistilBERT-base | Five-class attack typing | Discriminative capacity |
| 3 — Output Aggregation | — | Fixed rule, no trainable parameters | — |

Routing threshold θ₁ = 0.5, decision threshold θ₂ = 0.85.

---

## Repository structure

```
ben_vs_attck_spec/   Stage 1 — Attack Detector: candidate architectures
ben_vs_oth_spec/     Stage 2A — Benign Validator: candidate architectures
attck_spec/          Stage 2B — Multiclass Attack Classifier: candidate architectures
ensemble/            End-to-end cascade inference and evaluation
baselines/           Eight single-model baselines on the full six-class problem
```

Each specialist folder contains the notebooks for the candidate architectures evaluated for that stage, under the selection criterion described in the paper.

---

## Checkpoints

The three selected specialists are published under [Releases](../../releases).

| File | Model | Stage | Size |
|---|---|---|---|
| `minilm_l6_binary.zip` | MiniLM-L6 | 1 — Attack Detector | 71 MB |
| `roberta_specialist.zip` | RoBERTa-base | 2A — Benign Validator | 411 MB |
| `distilbert_attacks.zip` | DistilBERT-base | 2B — Multiclass Attack Classifier | 241 MB |

`distilbert_attacks.zip` also contains the preprocessing artifacts computed over the full class set: `train_medians.pkl` (per-feature medians from the training partition) and `drop_cols.pkl` (columns removed by the feature selection procedure). Their Benign Validator counterparts, `train_medians_spec.pkl` and `drop_cols_spec.pkl`, are recomputed over the three-class subset and are included in the repository.

Unzip all three archives into `models/` before running the ensemble notebook. Alternatively, retrain every specialist from scratch with the notebooks in the folders listed above.

---

## Requirements

Experiments were run on Google Colab Pro with an NVIDIA A100-SXM4-40GB (CUDA 12.8).

```
python 3.12.13
torch 2.10.0
transformers 5.0.0
datasets 4.0.0
scikit-learn 1.6.1
numpy 2.0.2
pandas 2.2.2
kaggle 2.0.2
```

---

## Dataset

CIC-DDoS2019, produced by the Canadian Institute for Cybersecurity. This work uses the preprocessed version V3 available on Kaggle, which retains the original feature set and class structure while correcting missing and infinite values, duplicate records, and an attack-to-benign ratio of ~4,000:1 (reduced to 9:1).

Seven classes are retained as targets (the only ones shared by both the training and test partitions) and Syn and UDPLag are consolidated into `Other`.

---

## Reproducing the results

**With the released checkpoints (recommended).** Download the three archives from
[Releases](../../releases), unzip them into `models/`, and run the notebook in
`ensemble/`. It loads the CIC-DDoS2019 test partition, applies the per-module
preprocessing, and reproduces the metrics reported above.

**From scratch.** Each specialist folder contains one notebook per candidate
architecture; the selected models are MiniLM-L6 (`ben_vs_attck_spec/`),
RoBERTa-base (`ben_vs_oth_spec/`), and DistilBERT-base (`attck_spec/`). Every
notebook is self-contained: it downloads the dataset, applies the data
engineering pipeline for its subtask, and fine-tunes the model. Run the three
selected notebooks, then the ensemble notebook.

All runs use a fixed random seed. Inference latency is measured at batch size 1, 
preceded by a discarded warm-up pass over 200 records and timed between CUDA
synchronization barriers. Peak GPU memory is reported as the maximum across the
three stages rather than their sum, since they execute sequentially.
---

## Citation

```bibtex
@article{casslm2026,
  author  = {Avirama Valencia, Jose Julian and Cordoba, Cristian D.},
  title   = {{CasSLM}: A Cascade Ensemble of Task-Specific Small Language Models
             for Multiclass {DDoS} Classification},
  year    = {2026}
}
```

---
