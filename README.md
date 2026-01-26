# AbPKPrediction

**Ensemble Machine Learning with Protein Language Model Embeddings for Antibody Pharmacokinetic Prediction**

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This repository contains the code and data for predicting pharmacokinetic (PK) parameters of monoclonal antibodies using only amino acid sequences. We developed a Stacking ensemble model combining ESM-2 protein language model embeddings with five base classifiers.

### Key Features

- **Sequence-based prediction**: Uses only heavy and light chain sequences as input
- **Multi-parameter prediction**: Simultaneously predicts F (Bioavailability), CL (Clearance), and Vd (Volume of Distribution)
- **Large-scale dataset**: 482 FDA/EMA-approved monoclonal antibodies
- **State-of-the-art embeddings**: ESM-2 (650M parameters) protein language model
- **Optimized ensemble**: Stacking with Optuna hyperparameter tuning

## Performance

| Endpoint | N | Threshold | Best Individual | Stacking Ensemble |
|----------|---|-----------|-----------------|-------------------|
| F (Bioavailability) | 164 | >70% | 0.893 (GB) | **0.925** |
| CL (Clearance) | 243 | >0.462 L/day | 0.889 (KNN) | **0.894** |
| Vd (Volume of Distribution) | 260 | >5.099 L | 0.934 (SVC) | **0.934** |

*All values are Test AUROC with 95% confidence intervals calculated via 1,000 bootstrap resamplings.*

## Repository Structure

```
AbPKPrediction/
├── README.md                              # This file
├── LICENSE                                # MIT License
├── requirements.txt                       # Python dependencies
├── data/
│   └── fda_ema_mab_pk_dataset.csv        # Input dataset
├── notebooks/
│   └── AbPKPrediction.ipynb              # Main analysis notebook
└── results/
    └── figures/                           # Generated figures
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/AbPKPrediction.git
cd AbPKPrediction
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. GPU Support (Optional but recommended)

For faster ESM-2 embedding generation, install PyTorch with CUDA:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cu118
```

## Reproducibility

### Tested Environment

The results reported in this repository were obtained using the following environment:

| Component | Specification |
|-----------|---------------|
| Platform | Google Colab |
| GPU | NVIDIA Tesla T4 (16GB VRAM) |
| CUDA | 11.8 |
| Python | 3.10 |
| PyTorch | 2.0+ |

### Important Note on GPU Reproducibility

**Results may vary slightly across different GPU architectures** (e.g., T4 vs A100 vs V100) due to:

- Non-deterministic cuDNN algorithms optimized for performance
- Different Tensor Core implementations across GPU generations
- Floating-point accumulation differences in matrix operations

This is expected behavior in deep learning frameworks and does not indicate a flaw in the code. The code includes all standard reproducibility measures:

- Fixed random seeds (`random_state=42`) for all models and data splits
- Seeded Optuna TPE sampler
- NumPy random seed initialization

**To ensure exact reproducibility**, run the code on the same GPU architecture (T4).

## Usage

### Running the Notebook

```bash
jupyter notebook notebooks/AbPKPrediction.ipynb
```

Or use Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/AbPKPrediction/blob/main/notebooks/AbPKPrediction.ipynb)

### Quick Start

```python
# Load the dataset
import pandas as pd
df = pd.read_csv('data/fda_ema_mab_pk_dataset.csv')

# The notebook will guide you through:
# 1. Data exploration and preprocessing
# 2. ESM-2 sequence embedding extraction
# 3. Model training with Optuna optimization
# 4. Stacking ensemble construction
# 5. Performance evaluation with bootstrap CI
```

## Dataset Description

The dataset contains PK information from 482 FDA/EMA-approved monoclonal antibodies:

| Column | Description |
|--------|-------------|
| `product_name` | Brand name of the product |
| `substance_name` | Active substance (INN) |
| `route` | Administration route (IV, SC, IM) |
| `biological_F_percent` | Bioavailability (%) |
| `biological_CL_L_per_day` | Clearance (L/day) |
| `biological_Vd_L` | Volume of distribution (L) |
| `HeavySequence` | Heavy chain amino acid sequence |
| `LightSequence` | Light chain amino acid sequence |
| `source` | Regulatory agency (FDA/EMA) |

## Methods

### Feature Engineering

1. **ESM-2 Embedding**: Extract 1,280-dimensional embeddings for heavy and light chains separately using `esm2_t33_650M_UR50D`
2. **Concatenation**: Combine to form 2,560-dimensional feature vectors
3. **Preprocessing Pipeline**: StandardScaler → SelectKBest → PCA (model-specific)

### Model Architecture

**Base Classifiers:**
- Support Vector Classifier (SVC) - Kernel-based
- K-Nearest Neighbors (KNN) - Distance-based
- Logistic Regression - Linear
- Random Forest - Bagging ensemble
- Gradient Boosting - Boosting ensemble

**Ensemble Strategy:**
- 2-level Stacking with Logistic Regression meta-learner
- Out-of-Fold predictions to prevent data leakage
- Model-specific preprocessing pipelines

### Hyperparameter Optimization

- Framework: Optuna with TPE sampler
- Trials: 30 per model
- Objective: Maximize validation AUROC

## Citation

If you use this code or dataset in your research, please cite:

```bibtex
@article{choi2025ensemble,
  title={Ensemble Machine Learning with Protein Language Model Embeddings for Antibody Pharmacokinetic Prediction},
  author={Choi, Hyeonggyu and Lee, Gyuseong and Kim, Hyoyoung and Park, Daekeun},
  journal={Bioinformatics},
  year={2025},
  doi={10.1093/bioinformatics/xxxxx}
}
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [ESM-2](https://github.com/facebookresearch/esm) by Meta AI for protein language models
- [Thera-SAbDab](https://opig.stats.ox.ac.uk/webapps/therasabdab/) for antibody sequence data
- FDA and EMA for regulatory approval documents

## Contact

- **Daekeun Park** - dkpark@cha.ac.kr
- Department of AI Healthcare Convergence, CHA University

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
