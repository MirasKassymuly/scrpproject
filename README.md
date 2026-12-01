# CoinMarketCap Cryptocurrency Market Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MirasKassymuly/scrpproject/blob/main/coinmarketcap_eda.ipynb)

End-to-end data collection, cleaning, and exploratory data analysis (EDA) of cryptocurrency listings from the [CoinMarketCap Pro API](https://coinmarketcap.com/api/).

## Overview

This project collects up to 12,000 cryptocurrency listings using multi-threaded API requests, cleans and normalizes the raw dataset, engineers liquidity and log-scale features, and explores market structure through statistical summaries and visualizations.

### Pipeline Structure

1. **Data Collection (`CoinMarketCap API`)**
   - Concurrent paginated fetching (`ThreadPoolExecutor`) of `/v1/cryptocurrency/listings/latest`.
   - Extracts market metrics (`price_usd`, `market_cap`, `volume_24h`, `percent_change_*`, supply figures) and category tags into `coinmarketcap_full.csv`.
2. **Data Cleaning & Feature Engineering**
   - Column normalization, numeric type coercion, text/tag standardization.
   - Missing value handling, duplicate removal, and filtering of logically invalid records.
   - Feature engineering: `liquidity_ratio` (`volume_24h / market_cap`) and log-transformed metrics (`price_log`, `market_cap_log`, `volume_log`).
3. **Exploratory Data Analysis (EDA)**
   - **Q1–Q2:** Most expensive and cheapest cryptocurrencies.
   - **Q3:** Dominant cryptocurrency categories/tags.
   - **Q4:** Categories with the highest average liquidity ratio.
   - **Q5–Q6:** Correlations between price, liquidity, market cap, and 24h trading volume.
   - **Q7:** Potentially overpriced categories (high average price, low liquidity).
4. **Visualizations**
   - Log-scale price distribution histogram with KDE.
   - Top 10 cryptocurrencies by market capitalization.
   - Log-log scatter plots for Price vs. Market Cap and Market Cap vs. 24h Volume.
   - Top 10 categories by average liquidity and Price vs. Liquidity scatter analysis.
   - Interactive Plotly scatter chart for Price vs. Market Cap colored by liquidity.

## Project Structure

```text
.
├── coinmarketcap_eda.ipynb   # Main notebook (collection, cleaning, EDA, plots)
├── requirements.txt          # Python dependencies
├── .env.example              # Environment variable template for API key
├── .gitignore                # Ignored files (datasets, secrets, checkpoints)
└── README.md                 # Project documentation
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/MirasKassymuly/scrpproject.git
cd scrpproject
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure your API key

Create a CoinMarketCap API key at [pro.coinmarketcap.com](https://pro.coinmarketcap.com/), copy `.env.example` to `.env`, or export the variable in your shell:

```bash
export CMC_API_KEY="your_coinmarketcap_api_key_here"
```

### 4. Run the notebook

```bash
jupyter notebook coinmarketcap_eda.ipynb
```

Or open it directly in Google Colab using the badge at the top of this README.

## Tech Stack

- **Python 3**
- **Data Collection:** `requests`, `concurrent.futures`
- **Data Processing:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`, `plotly`
