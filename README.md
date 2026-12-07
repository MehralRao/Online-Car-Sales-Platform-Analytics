# Vehicle Sales & Inventory Analytics

**Business intelligence · Exploratory data analysis · Power BI**

An academic data analytics project that transforms a vehicle dataset into an interactive business intelligence report. The project combines Python-based data preparation, feature engineering and Power BI visualization to explore vehicle pricing, mileage, model availability and estimated inventory value.

## Project overview

The objective is to demonstrate how structured vehicle data can support inventory planning and exploratory analysis for an online car sales platform. The original Power BI report is included in this repository and can be opened in Power BI Desktop.

[Open the original Power BI report (Dashboard.pbix)](Dashboard.pbix)

## Dataset at a glance

| Metric | Value |
| --- | ---: |
| Vehicle records | 2,000 |
| Brands | 5 |
| Distinct models | 68 |
| Locations | 10 |
| Simulated units available | 6,077 |
| Estimated inventory value (dataset price units) | 119,497,000 |

The figures above were calculated from the published final CSV. Inventory quantities were generated randomly during preprocessing to simulate available stock. Estimated inventory value is not actual sales revenue, and the dataset does not establish historical sales transactions.

## Analytical workflow

```mermaid
flowchart LR
    A[Initial vehicle dataset] --> B[Data profiling and quality checks]
    B --> C[Feature engineering]
    C --> D[Aggregated inventory analysis]
    D --> E[Final dataset]
    E --> F[Interactive Power BI report]
```

### Data preparation

- Inspect missing values, duplicate records, data types and descriptive statistics using Pandas.
- Examine categorical distributions across brands, models, years and colors.
- Generate simulated stock quantities between one and five units per record.
- Calculate inventory value as vehicle price multiplied by available units.
- Create mileage and price categories for comparative analysis.
- Export the enriched dataset for Power BI visualization.

### Engineered features

| Feature | Definition |
| --- | --- |
| Units Available | Simulated stock count of 1–5 per record |
| Inventory Value | Price × Units Available |
| Mileage Category | Low: below 30,000; Medium: 30,000 to below 60,000; High: 60,000 and above |
| Price Category | Low: below 15,000; Medium: 15,000 to below 25,000; High: 25,000 and above |

## Business intelligence report

The original report provides an interactive environment for exploring vehicle characteristics and inventory patterns. Analysis focuses on stock availability, brand and model comparisons, price and mileage segments, and geographic distribution.

The report is provided as a native Power BI Desktop file rather than a recreated dashboard image. Open [Dashboard.pbix](Dashboard.pbix) to inspect the original visuals and interact with the report.

## Technology stack

| Area | Tools |
| --- | --- |
| Data preparation | Python, Pandas, NumPy |
| Exploratory visualization | Matplotlib, Seaborn |
| Business intelligence | Microsoft Power BI Desktop |
| Data storage | CSV |
| Development environment | Jupyter Notebook |

## Repository contents

| File | Purpose |
| --- | --- |
| [Preprocessing.ipynb](Preprocessing.ipynb) | Original data exploration and feature engineering notebook |
| [Initial Car Data.csv](Initial%20Car%20Data.csv) | Initial vehicle dataset |
| [Final Car Data.csv](Final%20Car%20Data.csv) | Enriched dataset used for analysis |
| [Dashboard.pbix](Dashboard.pbix) | Original interactive Power BI report |

## Reproduce the analysis

1. Clone or download this repository.
2. Install Python, Jupyter, Pandas, NumPy, Matplotlib and Seaborn to inspect the preprocessing notebook.
3. The original notebook reads `Car Data.csv`; adjust that path to `Initial Car Data.csv` when rerunning it.
4. Open `Dashboard.pbix` in Power BI Desktop. If a refresh requires a local data path, update the data source to point to `Final Car Data.csv`.

The original notebook uses random stock generation without a fixed seed, so regenerated inventory quantities can differ from the published CSV. Use the committed final dataset to retain the original inventory figures.

## Limitations and future scope

The project demonstrates data analytics and dashboard development rather than a deployed transactional car sales system. Simulated inventory does not represent verified stock, and the data does not support actual revenue, sales forecasting or customer behavior claims. Future extensions could incorporate transaction records, time-based sales metrics and reproducible inventory simulations.

## Author

**Mehral Arif Rao** — BS Artificial Intelligence

[GitHub profile](https://github.com/MehralRao) · [LinkedIn](https://www.linkedin.com/in/mehralrao/)

## License

See the [MIT License](LICENSE) for repository code licensing. Third-party dataset rights may be governed by separate terms.
