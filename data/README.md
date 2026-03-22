# Data Documentation

## emisiones.csv

**Source:** U.S. Environmental Protection Agency (EPA)  
**Dataset:** USEEIO Supply Chain Emission Factors v2.0  
**URL:** https://www.epa.gov/land-research/us-environmentally-extended-input-output-useeio-technical-content  
**License:** Public domain — U.S. Government open data  

### Description
Supply chain greenhouse gas (GHG) emission factors for 1,016 U.S. commodity sectors, classified under the 2017 North American Industry Classification System (NAICS). Values are expressed in kg CO₂e per 2022 USD at purchaser price, covering all greenhouse gases combined (CO₂, CH₄, N₂O, HFCs, PFCs, SF₆).

### Columns

| Column | Type | Description |
|---|---|---|
| `2017 NAICS Code` | int | 6-digit NAICS industry code (2017 edition) |
| `2017 NAICS Title` | str | Industry name corresponding to NAICS code |
| `GHG` | str | Greenhouse gas type — `"All GHGs"` in this dataset |
| `Unit` | str | Unit of measurement — `"kg CO2e/2022 USD, purchaser price"` |
| `Supply Chain Emission Factors without Margins` | float | EF excluding retail/wholesale trade margins |
| `Margins of Supply Chain Emission Factors` | float | Emission contribution from trade margins |
| `Supply Chain Emission Factors with Margins` | float | Total supply chain EF including margins (primary target variable) |
| `Reference USEEIO Code` | str | USEEIO model commodity reference code |

### Key Statistics

| Metric | Value |
|---|---|
| Total rows | 1,016 |
| Null values | 0 |
| EF range | 0.029 – 3.924 kg CO₂e/USD |
| Mean EF (with margins) | ~0.282 kg CO₂e/USD |
| Median EF (with margins) | ~0.173 kg CO₂e/USD |

### NAICS Macro-Sectors Covered
The dataset spans 23 NAICS 2-digit macro-sectors, from Agriculture (11) through Public Administration (92), with the heaviest representation in Manufacturing (NAICS 31–33, ~35% of records).

### Usage in This Project
This dataset is used as-is from the EPA public repository. No modifications, imputation, or synthetic augmentation were applied. The data is loaded directly in each notebook via `pd.read_csv('../data/emisiones.csv')`.
