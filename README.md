# Economic inactivity: Northern Ireland vs the Republic of Ireland

Independent research project by Terry (Tianyi) Lu, Northeastern University (N.U.in at Queen's University Belfast), advised by Dr. Anh Pham.

## Key findings

![Bar chart showing the NI–Ireland inactivity gap was small before 2020 and widened after, for both men and women](charts/chart4_gap_summary.png)

Before 2020, Northern Ireland's inactivity rate was within about 1 point of Ireland's, after adjusting for age groups. After 2020 the gap widened to about 4 points: 3.2 for women and 5.9 for men.

### Inactivity over time
![Line chart of inactivity rates in NI and Ireland, 2009–2025](charts/chart1_ni_vs_ireland.png)

### By sex
![Line charts of inactivity rates for women and men, NI vs Ireland, 2013–2023](charts/chart2_by_sex.png)

### Employment, unemployment and inactivity
![Three line charts comparing employment, unemployment and inactivity rates, NI vs Ireland, 2009–2025](charts/chart3_labour_market.png)

Employment rates are now similar in both. The difference is in how people without work are classified: in NI they are more often outside the labour force than looking for work.

**Question:** Why is economic inactivity higher in Northern Ireland than in the Republic of Ireland, and is it mainly about labour supply or labour demand?

## Contents
- `notebooks/01_load_and_clean.ipynb`: loads and cleans the NISRA and OECD/FRED data
- `notebooks/02_charts.ipynb`: makes Chart 1 (NI vs Ireland, 2009–2025) and Chart 2 (by sex, 2013–2023)
- `data/raw/`: original downloaded files
- `data/clean/`: cleaned tables used for the charts
- `charts/`: chart images

## Data sources
- NISRA, Labour Force Survey tables for Local Government Districts, 2009–2025
- NISRA, Women in Northern Ireland 2023
- OECD labour force participation rates via FRED (LRAC64TTIEA156N, LRAC64FEIEA156N, LRAC64MAIEA156N), based on the CSO Labour Force Survey

## Paper (In progress)
https://docs.google.com/document/d/1KyDPFGqg7r9pFMVmzl7SftWKeOsMXbwSKj4NkO70Nqw/edit?usp=sharing 