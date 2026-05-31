# Instagram-influencer-analysis
Built an Instagram influencer analysis project to evaluate follower growth, engagement rates, and content performance.

## 🔍 The Question

> *"More followers = more engagement, right?"*

That assumption drives billion-dollar influencer marketing decisions. This project tests it with real data — and the answer might surprise you.


## Key Findings
| 📉 Followers vs engagement correlation --  **-0.10** (negative!) 
| 📊 Median engagement rate (200 influencers) --  **0.01%** 
| 🏆 Highest engagement rate in dataset --  **25%** — from a 51.7M follower account 
| 🌍 Country with most mega-influencers --  **United States (65/200)** 
| 🥇 Highest avg engagement by country -- **Canada (0.03%)** 

### The big insight
**Raw follower count is a vanity metric.** The influencer with 51.7M followers outperformed accounts with 10× their audience size. The data shows a weak *negative* relationship — as follower counts climb into the hundreds of millions, engagement often drops.


## 🛠️ Notebooks Breakdown

### `01_data_cleaning.ipynb`
- Parsed follower counts from messy string formats (`1.2M`, `450K`, `1B`) into integers
- Cleaned 60-day engagement rate column (removed `%` symbols, converted to float)
- Handled 63 missing country values (filled as `Unknown`)
- Removed duplicate rows
- Engineered `influencer_tier` column (Nano → Mega classification)

### `02_eda_insights.ipynb`
- Overall statistics: mean, median, max across followers and engagement rate
- Engagement rate by influencer tier
- Top 10 countries by influencer count and average engagement rate
- Pearson correlation: followers vs engagement rate = **-0.1074**
- Top 10 most engaging influencers by 60-day engagement rate

### `03_visualization.ipynb`
- 5 publication-ready charts built with Matplotlib + Seaborn
- Consistent purple/pink palette across all visuals
- Annotated with medians, trend lines, and data labels

##  Dataset

- **Source:** Kaggle — Top Instagram Influencers dataset
- **Size:** 200 rows × 10 columns
- **Scope:** Mega-influencers only (10M+ followers)
- **Key columns:** `Followers`, `60-Day Eng Rate`, `Avg. Likes`, `Country Or Region`, `Influence Score`

## 🧰 Tech Stack

pandas-- Data loading, cleaning, aggregation 
numpy -- Numerical operations, type conversion 
matplotlib -- Base plotting layer 
seaborn -- Statistical visualisations 
jupyter --  Interactive notebook environment 
