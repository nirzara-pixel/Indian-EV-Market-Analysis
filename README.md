# Indian Electric Vehicle Market Analysis Dashboard

## Project Overview
An interactive 6-page Power BI dashboard designed to analyse India's Electric Vehicle (EV) market, manufacturer-wise sales, state-wise EV adoption, and public charging infrastructure.

The project uses publicly available datasets and Power BI to transform raw data into meaningful visual insights.

## Objectives
- Analyse yearly EV registration trends.
- Explore manufacturer-wise EV sales and performance.
- Compare EV adoption across Indian states.
- Analyse operational public charging infrastructure.
- Present detailed records through interactive tables and slicers.

## Dashboard Pages

1. **EV Market Overview** – Key performance indicators, registration trends, vehicle categories and state comparisons.
2. **EV Sales Analysis** – Manufacturer-wise trends, rankings and yearly performance.
3. **Manufacturer Analysis** – Manufacturer contribution and vehicle category distribution.
4. **State-wise EV Adoption** – State-level EV distribution and adoption rates.
5. **Charging Infrastructure Analysis** – Operational charging stations across states.
6. **Detailed Data Explorer** – Detailed tables, filters and dataset notes.

## Tools and Technologies
- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV and PDF datasets

## Key Features
- Interactive slicers and filters.
- KPI cards and data visualisations.
- Manufacturer and state comparisons.
- Page navigation buttons.
- Detailed data tables.
- Data cleaning and transformation using Power Query.

## Data Sources
- data.gov.in – EV registration, state-wise vehicle and FAME-II category datasets.
- Bureau of Energy Efficiency (BEE) – Public charging station information.
- Manufacturer-wise EV dataset and charging station data used in the analysis.

## Important Data Limitations
- EV registration data for 2023 is partial (up to 15 March 2023).
- State-wise vehicle data is a snapshot dated 3 August 2023.
- FAME-II category data represents vehicles claimed under the scheme as of 31 January 2024, not total national EV registrations.
- Charging station figures represent the available dataset snapshot, not necessarily live counts.
- Manufacturer-wise dataset definitions and provenance should be verified before interpreting its figures as total national sales.

## Project Structure
```text
Indian_EV_Market_Analysis/
├── Dataset/
│   ├── Raw_Data/
│   └── Cleaned_Data/
├── PowerBI/
│   └── Indian_EV_Market_Analysis.pbix
├── Documentation/
├── Screenshots/
└── README.md
```

## Author
Developed as a data analytics portfolio project using Microsoft Power BI.
---

## Dashboard Preview

### 1. EV Market Overview
![EV Market Overview](Screenshots/01_EV_Market_Overview.png)

### 2. EV Sales Analysis
![EV Sales Analysis](Screenshots/02_EV_Sales_Analysis.png)

### 3. Manufacturer Analysis
![Manufacturer Analysis](Screenshots/03_Manufacturer_Analysis.png)

### 4. State-wise EV Adoption
![State-wise EV Adoption](Screenshots/04_State_EV_Adoption.png)

### 5. Charging Infrastructure Analysis
![Charging Infrastructure Analysis](Screenshots/05_Charging_Infrastructure.png)

### 6. Detailed Data Explorer
![Detailed Data Explorer](Screenshots/06_Detailed_Data_Explorer.png)
