# Flight Route Demand Forecasting & Scheduling (Real Data)

## Overview
This project fetches real flight passenger demand data from the U.S. Bureau of Transportation Statistics (BTS) API, 
applies time-series forecasting (SARIMA & Prophet), and performs profitability-based scheduling analysis.

## Data Source
- Bureau of Transportation Statistics (BTS) T-100 Market Data
- API Docs: https://www.transtats.bts.gov/DL_SelectFields.asp?Table_ID=293

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Add your BTS API Key (free registration) to an environment variable:
   ```bash
   export BTS_API_KEY=your_key_here
   ```

3. Run the Jupyter notebook in `notebooks/forecasting_and_scheduling.ipynb`.

