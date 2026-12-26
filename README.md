# CodeAlpha — Data Visualization: Pakistan Mandi Prices

**CodeAlpha Data Analytics Internship, Task 3: Data Visualization**
Muhammad Hashir (Student ID: CA/DF1/457192)

## What this is
Charts from one day of official mandi (wholesale market) prices from
AMIS Pakistan (amis.pk), collected on **11 December 2026** through my own
Mandi Price Intelligence project. Most prices are Rs per 100 kg; price bars
use only those rows so every bar is comparable (the one-day
percentage-change chart uses all rows, since a percentage is comparable
across units).

## Files
- `data_visualization.ipynb` — the charts notebook
- `mandi_prices_2026-12-11.csv` — the data snapshot used, with source and
  collection date inside
- `requirements.txt` — pandas, matplotlib and seaborn
- Running the notebook also saves `linkedin_onion_chart.png`, the clean
  square chart made for my LinkedIn post

## Charts inside
1. Average price per crop (15 most expensive, min. 10 cities each)
2. Onion / tomato / potato: 5 cheapest vs 5 most expensive cities
3. Heatmap: 8 common crops x 10 busiest cities
4. Distribution of one-day price changes
5. LinkedIn chart: same onion, same day — Rs 4,750 in RajanPur vs
   Rs 9,800 in Sraialamgir per 100 kg

## Run it
Open `data_visualization.ipynb` in Jupyter or Google Colab and run all
cells. Install the dependencies first
(`pip install -r requirements.txt`). The CSV must sit next to the notebook.

Data source: AMIS Pakistan (amis.pk), collected 11 December 2026.
