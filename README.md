
# Data Science Assignment Submission

## Candidate
Akshith

## Directory Structure
- `notebook_1.ipynb`: Main Google Colab notebook containing all analysis code.
- `csv_files/`:
  - `cleaned_fear_greed.csv`: Cleaned Fear & Greed Index data.
  - `cleaned_trader_data.csv`: Cleaned Historical Trader Data.
  - `merged_data.csv`: Merged dataset of trader and sentiment data.
  - `daily_metrics.csv`: Daily aggregated metrics per trader.
  - `avg_pnl_by_sentiment.csv`: Average PnL by sentiment.
- `outputs/`:
  - `pnl_by_sentiment.png`: Boxplot of PnL distribution by sentiment.
  - `trade_volume_by_sentiment.png`: Barplot of total trade volume by sentiment.
  - `trades_over_time.html`: Interactive plot of trades over time.
- `ds_report.pdf`: Final report summarizing findings.

## Setup Instructions
1. Open the provided Google Colab notebook (`notebook_1.ipynb`) with 'Anyone with the link can view' access.
2. Ensure the datasets (`fear_greed_index.csv` and `historical_data.csv`) are uploaded to the Colab environment.
3. Run the notebook cells sequentially to reproduce the analysis, visualizations, and report.
4. Required packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `nbconvert`, and LaTeX (`texlive-latex-base`, `texlive-fonts-recommended`, `texlive-fonts-extra`).

## Notes
- The analysis focuses on the coin `FARTCOIN` and aggregates metrics across all traders.
- Timestamps in the trader data were converted from IST to UTC to align with the Fear & Greed Index.
- The interactive plot (`trades_over_time.html`) can be viewed in a browser for dynamic exploration.
- The most significant finding is that traders achieve the highest average profits during Extreme Fear periods (average PnL: $6963.21), likely due to buying at market lows.
- The LaTeX report requires `pdflatex` to compile; ensure it is installed in the Colab environment.
