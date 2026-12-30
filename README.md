<h1 align="center">MUSS: Multi-Attribute Unlearning for Safe and Scalable Drug Recommendation</h1>

<p align="center">
  <img src="https://img.shields.io/badge/AAAI-2027-0078D4" alt="AAAI 2027">
  <a href="https://arxiv.org/abs/2612.09419"><img src="https://img.shields.io/badge/arXiv-2612.09419-b31b1b" alt="arXiv 2612.09419"></a>
  <a href="https://pytorch.org/"><img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&amp;logoColor=white" alt="PyTorch"></a>
</p>

<p align="center">
  Qingxiong Yi, Yuyuan Li, Xiaohua Feng, Bowen Li, Junlin Liu, Xuyang Teng, Yanchao Tan, Qiang Zhao
</p>

This repository contains the official PyTorch implementation of **MUSS**, accepted at **AAAI 2027**. [Paper](https://arxiv.org/abs/2612.09419) · [PDF](https://arxiv.org/pdf/2612.09419)

## Overview

MUSS makes it harder to infer multiple sensitive attributes, such as gender and ethnicity, from patient embeddings while preserving drug recommendation performance.

[![MUSS framework showing representation decomposition, joint defense, and recovery of patient embeddings](assets/overview.png)](assets/overview.png)

1. **Representation Decomposition** separates each patient embedding into a component that contributes to recommendation scores and an orthogonal residual. MUSS updates only the residual to limit changes in the scores.
2. **Joint Defense** uses a multi-attribute variant of the Hilbert-Schmidt Independence Criterion (HSIC) to reduce the dependence between patient embeddings and several sensitive attributes in a single step.

## Requirements

We recommend Python 3.9 or later. Install [PyTorch](https://pytorch.org/get-started/locally/) for your CPU or CUDA environment, then install the remaining dependencies.

```bash
pip install -r requirements.txt
```

## Data Preparation

Request access to [MIMIC-III](https://physionet.org/content/mimiciii/) or [MIMIC-IV](https://physionet.org/content/mimiciv/) through PhysioNet. The repository does not include the raw data or auxiliary files.

Place the files for your chosen dataset in the corresponding directory.

```text
data/datasets/
├── mimic-iii/preprocess/
└── mimic-iv/preprocess/
```

<details>
<summary>Required files for each dataset</summary>

| MIMIC-III | MIMIC-IV |
| --- | --- |
| `PRESCRIPTIONS.csv` | `prescriptions.csv` |
| `DIAGNOSES_ICD.csv` | `diagnoses_icd.csv` |
| `PROCEDURES_ICD.csv` | `procedures_icd.csv` |
| `D_ICD_DIAGNOSES.csv` | `d_icd_diagnoses.csv` |
| `D_ICD_PROCEDURES.csv` | `d_icd_procedures.csv` |
| `PATIENTS.csv` | `patients.csv` |
| `ADMISSIONS.csv` | `admissions.csv` |

Both datasets also require these auxiliary files in the same `preprocess/` directory.

```text
ndc2RXCUI.txt
ndc2atc_level4.csv
drug-atc.csv
drug-DDI.csv
idx2SMILES.pkl
```

For examples of how to prepare drug mappings and interaction data, see [GAMENet](https://github.com/sjy1203/GAMENet) and [SafeDrug](https://github.com/ycq091044/SafeDrug). For SMILES representations, see [MoleRec](https://github.com/yangnianzu0515/MoleRec).

</details>

Run the command for your dataset from the repository root.

```bash
# MIMIC-III
python data/datasets/process.py --dataset mimic-iii

# MIMIC-IV
python data/datasets/process.py --dataset mimic-iv
```

Preprocessing saves the output to `data/datasets/<dataset>/ready/`.

## Usage

The example below trains an LR model on MIMIC-III, unlearns gender and ethnicity together, and evaluates how well an attacker can still infer them. Update only the fields shown in each step. For CPU runs, set `"device": "cpu"` in both configuration files.

### 1. Train the target model

In `config/exp_config.json`, set the dataset, model, training method, and device.

```json
{
  "dataset": "mimic-iii",
  "model": "LR",
  "method": "original",
  "device": "cuda:0"
}
```

```bash
python main.py
```

### 2. Unlearn sensitive attributes

Keep the same dataset and model in `config/exp_config.json`. Use the checkpoint from step 1 and specify the attributes to unlearn.

```json
{
  "method": "muss",
  "target_model": "final_model.pth",
  "sensitive_attribute": "(gender-ethnicity)"
}
```

```bash
python main.py
```

To unlearn a single attribute, use `"(gender)"`. To run either baseline, change `method` to `"d2d"` or `"lego"`.

### 3. Evaluate attribute inference attacks

In `config/attack.json`, select the model variant and attributes to evaluate.

```json
{
  "method": "muss",
  "sensitive_attribute": "(gender-ethnicity)"
}
```

```bash
python attack.py
```

The script evaluates MLP and XGBoost classifiers on patient embeddings using cross-validation. To compare against the original model, rerun the evaluation with `"method": "original"`.

Checkpoints and logs are saved under `exp_results/<model>/<dataset>/<method>/`.

## Citation

If you use MUSS in your research, please cite our paper.

```bibtex
@inproceedings{yi2027muss,
  title     = {{MUSS}: Multi-Attribute Unlearning for Safe and Scalable Drug Recommendation},
  author    = {Yi, Qingxiong and Li, Yuyuan and Feng, Xiaohua and Li, Bowen and
               Liu, Junlin and Teng, Xuyang and Tan, Yanchao and Zhao, Qiang},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
