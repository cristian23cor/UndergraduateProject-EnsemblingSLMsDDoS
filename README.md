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
notebooks/     Training and evaluation notebooks, one per module and baseline
src/           Data engineering pipeline, serialization, and cascade inference
models/        Fine-tuned checkpoints (see Releases)
artifacts/     Confusion matrices and per-class reports
```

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

CIC-DDoS2019, produced by the Canadian Institute for Cybersecurity. This work uses the preprocessed version V3 available on Kaggle, which corrects missing and infinite values, duplicate records, and an attack-to-benign ratio of ~4,000:1 (reduced to 9:1).

```bash
kaggle datasets download -d dhoogla/cicddos2019
```

Seven classes are retained as targets — the only ones shared by both the training and test partitions — and Syn and UDPLag are consolidated into `Other`.

---

## Reproducing the results

1. Download the dataset and place it under `data/`.
2. Run the base preprocessing pipeline (feature cleaning, median imputation, feature selection, text serialization).
3. Fine-tune each specialist, or download the checkpoints from Releases.
4. Run cascade inference over the held-out test partition.

All runs use a fixed random seed with deterministic cuDNN kernels. Inference latency is measured at batch size 1, preceded by a discarded warm-up pass over 200 records and timed between CUDA synchronization barriers.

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
