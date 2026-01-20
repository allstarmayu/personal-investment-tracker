# 📊 Personal Investment Tracker Dashboard

> **Course Project:** Information Visualization  
> **Institution:** University of Colorado Boulder  
> **Semester:** Spring 2024

An interactive Power BI dashboard for tracking and analyzing personal stock portfolio performance across Indian stock markets (NSE).

![Dashboard Preview](preview.png)

---

## 🎯 Project Overview

This dashboard was developed as an individual project for the Information Visualization course at CU Boulder. It provides real-time insights into:

- Individual stock performance and returns
- Portfolio allocation and diversification
- Historical price trends and patterns
- Key valuation metrics (P/E ratio, EPS, 52-week high/low)

---

## 🔍 Research Questions

The dashboard was designed to answer three key questions:

1. **How is each individual stock performing within my portfolio?**
   - Track returns and gain/loss percentages
   - Monitor individual stock trends

2. **How is my portfolio allocated across different stocks?**
   - Identify concentration risk
   - Analyze portfolio diversification

3. **How do stock prices and valuation metrics trend over time?**
   - Historical price movements
   - P/E ratio and EPS trends

---

## 📈 Features

- **Interactive Filtering:** Real-time stock selection and date range filtering
- **Visual Analytics:** Pie charts, line graphs, and KPI cards
- **Live Data:** Integration with NSE India and Google Finance
- **Portfolio Metrics:** Automated calculation of returns, allocation, and performance

---

## 🛠️ Technical Stack

- **Power BI Desktop** - Dashboard development and visualization
- **Power Query** - Data transformation and modeling
- **DAX** - Calculated measures and metrics
- **Google Finance API** - Stock price data
- **NSE India** - Market data source

---

## 📊 Dashboard Components

### 1. Holdings Overview (Pie Chart)
Visual representation of portfolio allocation showing concentration risk and investment distribution.

### 2. Stock Performance Chart (Line Graph)
Historical price trends with customizable date ranges showing market movements and patterns.

### 3. Key Metrics Table
Detailed stock information including:
- Current price and day's change
- 52-week high/low
- P/E ratio
- Buy price vs. current value
- Return percentage

### 4. Interactive Slicers
- Stock symbol selector
- Date range slider
- Dynamic filtering across all visuals

---

## 💡 Key Findings

### Performance Analysis
- **Tata Motors** and **HDFC Bank** showed strong returns during the period
- **INFY** and **MAHABANK** underperformed
- Overall portfolio showed mixed results with concentration risk

### Allocation Insights
- Tata Motors represented 31.98% of portfolio (overweight concentration)
- Top 3 holdings comprised 72% of total portfolio
- **Recommendation:** Diversification needed to reduce single-stock risk

### Valuation Trends
- **INFY** and **Reliance** showed strong fundamentals with healthy EPS
- Current price drops in quality stocks may present buying opportunities
- **MAHABANK** showed concerning 25% loss - potential exit candidate

---

## 📂 Repository Structure

```
personal-investment-tracker/
│
├── presentation/            # Project presentation slides
├── data/                    # Sample data (anonymized)
│   └── sample_portfolio.csv
├── README.md               # This file
└── .gitignore
```

---

## 🎓 Skills Demonstrated

- **Data Visualization** - Creating clear, informative charts and graphs
- **Financial Analysis** - Portfolio performance evaluation
- **Data Modeling** - Relationship modeling in Power BI
- **Dashboard Design** - User-centric interface design
- **Power Query/DAX** - Data transformation and calculations

---

## 🔗 Links

- **Dashboard (Power BI):** https://app.powerbi.com/groups/me/reports/746a76b9-5021-4bb5-8937-364098f66d45/6528a5c7d79c9e87967d?experience=power-bi
- **Presentation:** https://www.canva.com/design/DAGjXaoofWs/e2oPxen1Rrj_CYt90j90vg/edit?utm_content=DAGjXaoofWs&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton
- **LinkedIn:** https://www.linkedin.com/in/mayuresh-dongare/

---

## 📝 Data Sources

- **NSE (National Stock Exchange of India)** - Historical stock data
- **Angel One** - Personal portfolio holdings
- **Google Finance** - Real-time price updates

*Note: All portfolio values shown are for demonstration purposes and may not reflect actual investments.*

---

## ⚠️ Disclaimer

This project was created for educational purposes as part of a university course. It is not financial advice. All data used is either sample data or anonymized personal data.

---

## 📄 License

This project is available under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Mayuresh Dongare**  
University of Colorado Boulder  
Information Visualization - Individual Project

---

## 🙏 Acknowledgments

- Course instructor and teaching staff at CU Boulder
- NSE India for providing market data
- Power BI community for resources and best practices

> *"The greatest value of a picture is when it forces us to notice what we never expected."* - John Tukey

---

**Note:** To view the full interactive dashboard, download the `.pbix` file and open it in Power BI Desktop.
