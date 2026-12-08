# Telecom Customer Churn Analysis

Customer Churn Analysis using Dashboarding. An exploratory analysis of a sample telecom dataset. The notebook compares churn across contract terms, payment methods, tenure, services, and customer charges.

## Results

The project CSV contains 7,043 customer records. Of these, 1,869 churned (26.53%). The following rates use the full CSV.

| Segment | Churn rate |
| --- | ---: |
| Month-to-month contract | 42.71% |
| One-year contract | 11.27% |
| Two-year contract | 2.83% |
| Electronic check | 45.29% |

Rates are calculated within each segment. These patterns describe associations in the sample.

## Run the analysis

Use Python 3.11 or newer. Place your authorized copy of `Customer-Churn.csv` beside the notebook. From the repository folder, run:

```bash
python -m pip install -r requirements.txt
python -m notebook churn-analysis.ipynb
```

Run all cells in order. The notebook converts total charges to numeric, excludes 11 rows with blank total charges, groups tenure, and visualizes the remaining records. The final cell exports encoded features to `tel_churn.csv`.

## Dashboard design

The supplied Vodafone-themed images are dashboard layout mockups. They show the planned KPI cards and chart positions. The dataset's original publisher and redistribution terms were not provided with the project files.

![Dashboard overview layout](dashboard-overview-layout.webp)

[Churn layout](dashboard-churn-layout.webp) · [Dashboard background](dashboard-background.webp)
