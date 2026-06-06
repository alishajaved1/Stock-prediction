 📈 **AI Stock Market Prediction - Microsoft (MSFT)**

A machine learning project that predicts Microsoft stock prices using neural networks and advanced ML models.

🎯**Project Overview**

This project analyzes Microsoft's historical stock data and predicts future prices using artificial intelligence. It uses three powerful approaches to make predictions:

Models Used:

1. **LSTM Neural Network** - Deep Learning Model
   - Analyzes long-term patterns in stock prices
   - Captures complex relationships in data
   - Most accurate for stock predictions
   - Works like a brain that learns from history

2. **Linear Regression** - Simple Statistical Model
   - Finds a straight line trend
   - Fast and simple predictions
   - Good for basic trend analysis
   - Works well with consistent patterns

3. **Polynomial Regression** - Curved Trend Model
   - Finds curved patterns instead of straight lines
   - Better than linear for real stock movements
   - Balances simplicity and accuracy
   - Works for up and down trends

 **Extra Features:**
- Time series analysis (monthly & yearly breakdown)
- Data normalization (scaling 0-1)
- Beautiful visualizations and charts
- Excel export with detailed results
- Historical data analysis (37+ years)

 
🛠️ **Installation & Setup**

 **Requirements:**
- Python 3.7+
- Jupyter Notebook / Google Colab
- Libraries listed in requirements.txt

 **Step 1: Install Dependencies**

```bash
pip install pandas numpy matplotlib scikit-learn tensorflow keras
pip install prophet xgboost openpyxl yfinance
```

 **Step 2: Clone Repository**

```bash
git clone https://github.com/YOUR_USERNAME/stock-prediction.git
cd stock-prediction
```

 **Step 3: Run the Notebook**

- **For Google Colab:**
  1. Open notebook on Google Colab
  2. Upload your CSV file when prompted
  3. Run cells one by one

- **For Local Machine:**
  1. Open Jupyter Notebook
  2. Load `AI_PROJECT_STOCK_PREDICTION.ipynb`
  3. Run cells sequentially

## 💾 Input Data Requirements

**CSV File Format (Required):**
```
Date,Close,Open,High,Low,Volume
2024-01-01,100.50,99.80,101.20,99.50,1000000
2024-01-02,101.30,100.60,102.10,100.50,1100000
```

**Columns Needed:**
- Date column (auto-detected: Date, Time, Period, etc.)
- Close price (auto-detected: Close, Adj Close, Price)
- Other OHLCV data (optional but recommended)

## 📊 Output Files

After running the notebook, you'll get:

1. **predictions_output.xlsx** - Excel file with:
   - Historical prices by month and year
   - LSTM predictions
   - Linear regression results
   - Polynomial regression results

2. **Charts** - PNG/HTML visualizations:
   - Price trends over time
   - Prediction comparisons
   - Model accuracy graphs

3. **Console Output** - Detailed yearly analysis:
   - Average, min, max prices
   - Monthly breakdown
   - Year-over-year changes

## 🚀 How to Use

### **For Google Colab (Recommended):**

1. Open Google Colab: [colab.research.google.com](https://colab.research.google.com)
2. Click "File" → "Open notebook" → "GitHub" → Paste this repo link
3. Upload your CSV file in the notebook
4. Run each cell from top to bottom
5. Download Excel and chart files

### **For Local Jupyter:**

```bash
jupyter notebook AI_PROJECT_STOCK_PREDICTION.ipynb
```

Then:
- Upload CSV when prompted
- Run all cells
- Output files will be created locally

## 📈 Model Performance Comparison

| Model | Speed | Accuracy | Use Case |
|-------|-------|----------|----------|
| Linear Regression | ⚡ Very Fast | Medium | Quick predictions |
| Polynomial Regression | ⚡ Fast | Good | Curved trends |
| LSTM Neural Network | 🔄 Slower | Very High | Complex patterns |

## 🔍 Key Features

✅ **Automatic Column Detection** - Finds Date and Price columns automatically  
✅ **Data Visualization** - Beautiful matplotlib charts  
✅ **Time Series Analysis** - Monthly and yearly breakdowns  
✅ **Multiple Models** - Compare different prediction methods  
✅ **Excel Export** - Results saved in spreadsheet format  
✅ **Google Colab Compatible** - Works without local setup  

## 📌 Data Source

Stock data is downloaded using **yfinance** library from Yahoo Finance. 
- Historical data: 2015-2026
- Updated daily
- Free and reliable

## 🎯 Future Improvements

- [ ] Add ARIMA model
- [ ] Include sentiment analysis
- [ ] Real-time predictions
- [ ] Web dashboard
- [ ] Mobile app
- [ ] More stock symbols
- [ ] Risk analysis

## 📝 Notes

- This project is for **educational purposes only**
- Stock market predictions are **not financial advice**
- Past performance does not guarantee future results
- Always do your own research before investing

  
 📁 **What's In This Project?**

stock-prediction/

├── AI_PROJECT_STOCK_PREDICTION.ipynb    
├── MSFT_full_data.csv                   
├── predictions_output.xlsx               
└── README.md           



 
