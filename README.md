# 🌎 U.S. Supply Chain GHG Emission Factors Analysis
### EPA USEEIO Dataset | INDA LLC — EnerVision Lite Market Research Series

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green)
![Data](https://img.shields.io/badge/Data-EPA%20USEEIO%20Public-lightgrey)
![INDA LLC](https://img.shields.io/badge/INDA%20LLC-EnerVision%20Lite-1A6B3C)

---

## 📌 English

### Overview
This repository contains a comprehensive data analysis of **U.S. Supply Chain GHG Emission Factors** across 1,016 commodity sectors, based on the publicly available **EPA USEEIO v2.0 dataset**. The analysis serves as market research for **EnerVision Lite** — an AI-powered SaaS platform being developed by **INDA LLC** to help industrial clients identify and quantify energy-saving opportunities.

### Research Questions
- Which U.S. industrial sectors have the highest GHG emission intensity per dollar of output?
- What natural emission profiles (clusters) exist across the supply chain?
- Can emission factors be predicted accurately from NAICS code and cost structure?
- What are the priority market segments for EnerVision Lite in the Houston/Texas energy corridor?

### Notebook Structure

| Notebook | Description | Key Techniques |
|---|---|---|
| `01_data_exploration.ipynb` | EDA, distributions, outlier detection, sector overview | Pandas, Matplotlib, Seaborn |
| `02_correlation_analysis.ipynb` | Pearson/Spearman correlation, VIF, log-transform effects | SciPy, Sklearn |
| `03_sector_ranking.ipynb` | Emission intensity tiers, full sector ranking, priority matrix | Advanced visualization |
| `04_clustering_analysis.ipynb` | K-Means, PCA, hierarchical clustering, segmentation | Sklearn, SciPy |
| `05_predictive_model.ipynb` | Linear Regression, Random Forest, XGBoost — model comparison | Sklearn, XGBoost |
| `06_enervision_insights.ipynb` | Market intelligence, Houston deep-dive, reduction opportunity | Business analytics |

### Key Results

| Metric | Value |
|---|---|
| Dataset | 1,016 U.S. commodity sectors |
| Highest emitter | Cement Manufacturing (3.924 kg CO₂e/USD) |
| Energy-relevant sectors in top 10 | Pipeline Transportation of Crude Oil/Gas |
| Best model R² | ~0.99 (XGBoost) |
| EnerVision Lite addressable market | ~490 products (~48% of dataset) |

### Data Source
- **Dataset:** EPA USEEIO Supply Chain Emission Factors v2.0 (2017 NAICS, 2022 USD)  
- **Source:** [U.S. Environmental Protection Agency](https://www.epa.gov/land-research/us-environmentally-extended-input-output-useeio-technical-content)  
- **Unit:** kg CO₂e / 2022 USD (purchaser price) — All GHGs combined  
- **License:** Public domain / U.S. Government data

### Setup

```bash
git clone https://github.com/YOUR_USERNAME/ghg-emission-analysis.git
cd ghg-emission-analysis
pip install -r requirements.txt
jupyter notebook notebooks/
```

---

## 📌 Español

### Descripción
Este repositorio contiene un análisis completo de los **Factores de Emisión de GEI de la Cadena de Suministro de EE.UU.** para 1,016 sectores industriales, basado en el dataset público **EPA USEEIO v2.0**. El análisis funciona como investigación de mercado para **EnerVision Lite** — una plataforma SaaS con IA desarrollada por **INDA LLC** para ayudar a clientes industriales a identificar y cuantificar oportunidades de ahorro energético.

### Estructura de Notebooks

| Notebook | Descripción |
|---|---|
| `01_data_exploration.ipynb` | EDA completo, distribuciones, outliers, panorama sectorial |
| `02_correlation_analysis.ipynb` | Correlación Pearson/Spearman, VIF, efecto de transformaciones log |
| `03_sector_ranking.ipynb` | Niveles de intensidad de emisión, ranking completo de sectores |
| `04_clustering_analysis.ipynb` | K-Means, PCA, clustering jerárquico, segmentación de mercado |
| `05_predictive_model.ipynb` | Regresión Lineal, Random Forest, XGBoost — comparación de modelos |
| `06_enervision_insights.ipynb` | Inteligencia de mercado, análisis corredor Houston/Texas |

### Resultados Clave
- **Mayor emisor:** Fabricación de Cemento (3.924 kg CO₂e/USD)
- **Sectores energéticos en Top 10:** Transporte por ductos de petróleo crudo y gas natural
- **Mejor modelo:** XGBoost con R² ≈ 0.99
- **Mercado objetivo EnerVision Lite:** ~490 productos / ~48% del dataset

### Instalación

```bash
git clone https://github.com/anthoadc-AI/ghg-emission-analysis.git
cd ghg-emission-analysis
pip install -r requirements.txt
jupyter notebook notebooks/
```

---

## 📁 Repository Structure

```
ghg-emission-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── emisiones.csv          ← EPA USEEIO public dataset
│   └── README.md              ← Data documentation
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_correlation_analysis.ipynb
│   ├── 03_sector_ranking.ipynb
│   ├── 04_clustering_analysis.ipynb
│   ├── 05_predictive_model.ipynb
│   └── 06_enervision_insights.ipynb
└── assets/                    ← Generated figures (auto-created on execution)
```

---

## 🏢 About INDA LLC

**INDA LLC** is an engineering and data intelligence firm developing **EnerVision Lite** — an AI-powered platform that analyzes industrial electricity bills and generates actionable energy-saving recommendations, targeting the Houston, TX energy sector.

**Author:** Anthony Davila | Mechanical Engineer & Data Engineer  
**Education:** MIT xPRO — Professional Certificate in Data Engineering  
**LinkedIn:** [www.linkedin.com/in/anthony-dávila-034b921ba](www.linkedin.com/in/anthony-dávila-034b921ba)  
**GitHub:** [github.com/your-username](https://github.com/anthoadc-AI)

---

*All data used in this project is publicly available from the U.S. Environmental Protection Agency. No proprietary or confidential data is included.*
