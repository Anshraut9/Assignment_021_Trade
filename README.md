# NSE Security Categorization & Risk Analysis Tool

This project automates the categorization of NSE (National Stock Exchange) securities for margin funding or risk management purposes. It processes daily market data (Bhavcopy), security master lists, and volatility reports to classify stocks into **5x**, **3x**, or **Only Delivery** categories based on liquidity, volatility, and F&O status.

## 📋 Table of Contents
- [Overview](#overview)
- [Logic & Categorization Rules](#logic--categorization-rules)
- [Prerequisites](#prerequisites)
- [Input File Requirements](#input-file-requirements)
- [Installation & Usage](#installation--usage)
- [Output](#output)

## 📖 Overview
The script ingests raw data files from the NSE, cleanses the data, and calculates:
1.  **3-Day Average Traded Value:** To assess liquidity.
2.  **Price Band Percentage:** To determine volatility constraints.
3.  **F&O Eligibility:** Checks if the stock is a derivative underlying.
4.  **VAR (Value at Risk):** Uses variance files to assess risk for F&O stocks.

## ⚙️ Logic & Categorization Rules
The script applies the following precedence to categorize stocks (Highest priority first):

### 1. 5x Category (High Leverage)
* **Non-F&O Stocks:** Avg Traded Value > ₹50,00,000 **AND** Price Band > 5%.
* **F&O Stocks:** Variance (VAR) ≤ 20%.

### 2. 3x Category (Medium Leverage)
* **Non-F&O Stocks:** Avg Traded Value > ₹20,00,000 **AND** Price Band > 5%.
* **F&O Stocks:** Variance (VAR) ≤ 33.33% (and not eligible for 5x).

### 3. Only Delivery (No Leverage)
* Any stock that does not meet the criteria above.
* Stocks with Series other than EQ, BE, or BZ are excluded or defaulted.

## 🛠 Prerequisites
* **Python 3.7+**
* **Jupyter Notebook** or Google Colab

### Required Libraries
```bash
pip install pandas numpy