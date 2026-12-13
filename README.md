# STARS Clusters: Clustering Variable Stars in Gaia DR3

AI331 Machine Learning course project · Taibah University
Supervised by Dr. Rasha Elagamy

**Team:** Raghad Yahya Alsobhi (4554326) · Hadeel Alredaini (4450210) · Layan Musa Alghamdi (4556006)

## Overview
We group 4,499 variable stars from Gaia DR3 using only how their brightness changes over time, plus colour and absolute magnitude, with no class labels. We compare three clustering models and check the clusters afterwards against Gaia's own variability classes.

The project follows Ranaivomanana et al. (2025), *Unsupervised learning for variability detection with Gaia DR3 photometry: The main sequence–white dwarf valley* (arXiv:2510.23776).

## Method
- **Data:** Gaia DR3 (`gaia_source`, `vari_summary`, `vari_classifier_result`), cleaned from 18,085 to 4,499 stars (RUWE < 1.4, G < 19, more than 24 observations per band).
- **Features:** 26 variability, colour and magnitude features (signed-log transform, correlation filter, standardisation).
- **Models:** K-Means (baseline), Gaussian Mixture Model, HDBSCAN.
- **Evaluation:** Silhouette, Davies-Bouldin, Calinski-Harabasz, ARI, NMI, homogeneity, completeness, seed stability, bootstrap confidence intervals, and two reference checks (random labels, and colour and magnitude only).
- **Model selection:** NMI × stability.

## Results
| Model | Clusters | Coverage | Silhouette | ARI | NMI | Stability |
|---|---|---|---|---|---|---|
| **K-Means (selected)** | 7 | 100% | 0.185 | 0.461 | 0.525 | 0.992 |
| GMM | 7 | 100% | 0.107 | 0.563 | 0.592 | 0.719 |
| HDBSCAN | 4 | 53.3% | 0.336* | 0.229 | 0.352 | – |

\*HDBSCAN's internal metrics use only its non-noise stars (46.7% of stars were noise).

K-Means scored higher than GMM on NMI × stability (0.521 vs 0.426). The full results table is in `results_final.csv`. Reported results come from that saved run; a fresh Gaia download may give slightly different numbers.

## Files
| File | Description |
|---|---|
| `StarSplit(1).ipynb` | Complete implementation with outputs |
| `gaia_valley_sample.csv` | The Gaia sample used for all results (18,085 stars before cleaning) |
| `results_final.csv` | Final evaluation results the report is based on |
| `report/` | Project report (PDF) |
| `slides/` | Presentation |
| `poster/` | Project poster |

## How to run
1. Open `StarSplit.ipynb` in Google Colab.
2. Upload `gaia_valley_sample.csv` to the Colab session files.
3. Run all cells.

The notebook includes a first Gradio prototype and the final Streamlit interface for exploring the clusters.

## Limitations
Gaia labels come from Gaia's own classifier and are a reference, not ground truth. K = 7 was chosen partly because it matches the 7 Gaia classes. HDBSCAN leaves 46.7% of stars as noise.
