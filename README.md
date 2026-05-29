# Maternal Risk Factors and Autism Prevalence

An exploratory data analysis project investigating the relationship between maternal health indicators and autism prevalence across countries over time.

## Research Question

Do maternal factors — such as age at birth, obesity rates, and diabetes prevalence — correlate with rising autism prevalence rates globally?

## Dataset

**File:** `global_autism.csv`

Multi-country longitudinal dataset spanning from 1970 onward, with the following features:

| Feature | Description |
|---|---|
| `Country` | USA, UK, Sweden, and others |
| `Year` | Year of observation |
| `Maternal_Age` | Average maternal age at birth |
| `Obesity_Rate` | Population obesity rate (%) |
| `Diabetes_Prevalence` | Diabetes prevalence (%) |
| `MMR_Coverage_Percent` | MMR vaccine coverage (%) |
| `Special_Ed_Enrollment` | Special education enrollment rate |
| `Autism_Prevalence_per_1000` | Autism diagnoses per 1,000 people |
| `Age_at_Diagnosis` | Average age at autism diagnosis |
| `Birth_Rate_per_1000` | Births per 1,000 population |
| `Mean_BMI` | Average population BMI |

## Analysis

### Notebooks

| Notebook | Description |
|---|---|
| `autism_analysis.ipynb` | Full EDA — correlations, trends, and visualizations |
| `autism_analysis_v1.ipynb` | Earlier exploratory version |
| `autism_claude.ipynb` | Annotated learning-friendly version with comments |

### Visualizations Produced

- Scatter plot: Maternal Age vs. Obesity Rate by country
- Scatter plot: Diabetes Prevalence vs. Obesity Rate
- Line charts: Maternal Age, Obesity Rate, and Diabetes Prevalence over time
- Correlation heatmap across all key variables
- Obesity trend heatmap by country (2015–2020)
- Box plot: Obesity distribution by country
- Histogram: Distribution of maternal age
- Normalized trend comparison (maternal age index vs. obesity index)

## Key Libraries

```
pandas
matplotlib
seaborn
```

## How to Run

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook autism_analysis.ipynb
```

## Project Files

```
Autism/
├── autism_analysis.ipynb           # Main analysis notebook
├── autism_analysis_v1.ipynb        # Earlier version
├── autism_claude.ipynb             # Annotated version
├── global_autism.csv               # Dataset
├── autism_presentation_final.pptx  # Final presentation
├── Maternal Risk Factors and Autism.zip
└── images/                         # All charts and visuals
    ├── 001.png – 009.png           # Charts from presentation
    └── slide01_img01.png – ...     # Extracted slide images
```
