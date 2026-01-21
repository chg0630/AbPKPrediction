# Dataset Description

## fda_ema_mab_pk_dataset.csv

This dataset contains pharmacokinetic (PK) information from FDA and EMA approved monoclonal antibodies.

### Dataset Statistics

| Metric | Value |
|--------|-------|
| Total records | 482 |
| FDA records | 202 (41.9%) |
| EMA records | 280 (58.1%) |
| Unique antibodies (INN) | 153 |
| Valid sequences | 418 |

### Administration Routes

| Route | Count | Percentage |
|-------|-------|------------|
| IV (Intravenous) | 249 | 51.7% |
| SC (Subcutaneous) | 155 | 32.2% |
| IM (Intramuscular) | 52 | 10.8% |
| Others | 26 | 5.3% |

### Key Columns

#### Identification
- `product_name`: Brand name of the product
- `substance_name`: Active substance name
- `INN_norm`: Normalized International Nonproprietary Name
- `source`: Regulatory agency (FDA/EMA)

#### Administration
- `route`: Administration route (IV, SC, IM, etc.)

#### Pharmacokinetic Parameters
- `biological_F_percent`: Bioavailability (%)
- `biological_CL_L_per_day`: Clearance (L/day)
- `biological_Vd_L`: Volume of distribution (L)
- `biological_half_life_days`: Half-life (days)
- `biological_Tmax_days`: Time to maximum concentration (days)
- `biological_Cmax_mg_per_L`: Maximum concentration (mg/L)
- `biological_AUC_mg_day_per_L`: Area under the curve (mg·day/L)

#### Sequence Data
- `HeavySequence`: Heavy chain amino acid sequence
- `LightSequence`: Light chain amino acid sequence
- `HeavySequence(ifbispec)`: Heavy chain sequence for bispecific antibodies
- `LightSequence(ifbispec)`: Light chain sequence for bispecific antibodies

#### Formulation Properties
- `physical_form`: Physical form (solution, lyophilized powder)
- `API_concentration_mg_ml`: API concentration (mg/mL)
- `pH_min`, `pH_max`: pH range
- `container_volume_ml`: Container volume (mL)

### Data Quality Notes

1. **Sequence availability**: 418 out of 482 records (86.7%) have valid heavy and light chain sequences
2. **PK parameter availability**:
   - F (Bioavailability): 164 records (34.0%)
   - CL (Clearance): 243 records (50.4%)
   - Vd (Volume of Distribution): 260 records (53.9%)

### Data Sources

- FDA: Drug approval packages and labels from FDA.gov
- EMA: European public assessment reports (EPARs) from EMA.europa.eu
- Sequences: Thera-SAbDab database (https://opig.stats.ox.ac.uk/webapps/therasabdab/)

### Citation

If you use this dataset, please cite:

```bibtex
@article{choi2025ensemble,
  title={Ensemble Machine Learning with Protein Language Model Embeddings for Antibody Pharmacokinetic Prediction},
  author={Choi, Hyeonggyu and Lee, Gyuseong and Kim, Hyoyoung and Park, Daekeun},
  journal={Bioinformatics},
  year={2025}
}
```
