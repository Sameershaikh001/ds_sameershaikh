# Trader Behavior & Market Sentiment Analysis

## 📊 Project Overview
Analysis of 211,224+ trades from Hyperliquid combined with Bitcoin Fear & Greed Index data to uncover relationships between market sentiment and trader performance in Web3 markets.

## 🎯 Objective
Explore how trading behavior (profitability, risk, volume) aligns with market sentiment (Fear vs Greed) to identify actionable trading strategies.

## 📁 File Structure

ds_samirshaikh/
├── notebook_1.ipynb # Main analysis notebook
├── csv_files/ # All data files
│ ├── fear_greed_index.csv
│ ├── historical_data.csv
│ └── merged_analysis_data.csv (generated)
├── outputs/ # Analysis visualizations
│ ├── profit_by_sentiment.png
│ ├── volume_analysis.png
│ ├── sentiment_timeline.png
│ └── risk_analysis.png
├── ds_report.pdf # Executive summary & insights
└── README.md


## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- Jupyter Notebook/JupyterLab
- Required packages: pandas, matplotlib, seaborn, plotly, fpdf

### Installation
```bash
# Install required packages
pip install pandas matplotlib seaborn plotly fpdf

# Or using conda
conda install pandas matplotlib seaborn
pip install plotly fpdf

