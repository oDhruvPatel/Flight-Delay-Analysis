# ✈️ Flight Delay Analysis

A data pipeline and analytics project that processes over 3 million flight records to uncover delay patterns, identify root causes, and surface operational insights through an interactive Power BI dashboard.

## 🔍 Problem

Flight delays cost airlines and passengers billions annually. Understanding the root causes — whether carrier-specific, route-based, seasonal, or time-of-day related — is critical for operational improvement. Raw flight data is large, messy, and difficult to interpret without proper processing and visualization.

## 💡 Solution

Built an end-to-end ETL pipeline to clean and transform 3M+ flight records, loaded the data into MySQL for structured querying, and developed a Power BI dashboard to visualize delay trends and surface actionable insights for operational decision-making.

## ⚙️ Tech Stack

| Layer | Technology |
|-------|------------|
| Data Processing | Python, Pandas |
| ETL Pipeline | Python |
| Database | MySQL |
| Analysis | SQL, Excel |
| Visualization | Power BI |

## 🚀 Features

- ETL pipeline handling 3M+ records with cleaning, transformation, and loading
- SQL queries to extract delay patterns by carrier, route, and time
- Power BI dashboard with interactive filters and drill-down capability
- Root cause analysis across multiple delay categories
- Identification of high-delay routes and peak delay periods

## 📊 Key Insights

- Identified top carriers with consistently high delay rates
- Pinpointed high-risk routes with recurring delay patterns
- Revealed peak delay windows by time of day and season
- Uncovered correlation between departure delays and arrival delay propagation

## 🛠️ Getting Started

### Prerequisites
- Python 3.8+
- MySQL
- Power BI Desktop
- Excel

### Installation

```bash
# Clone the repository
git clone https://github.com/oDhruvPatel/Flight-Delay-Analysis

# Install dependencies
pip install -r requirements.txt

# Run the ETL pipeline
python etl_pipeline.py

# Connect Power BI to MySQL database
# Open FlightDelayDashboard.pbix in Power BI Desktop
```


## 📈 Dashboard Preview

The Power BI dashboard includes:
- **Delay Trends** — monthly and seasonal delay patterns
- **Carrier Performance** — on-time performance by airline
- **Route Analysis** — highest delay routes by origin/destination
- **Root Cause Breakdown** — delay categories (weather, carrier, NAS, security)
- **KPI Summary** — average delay time, total delays, cancellation rates

## 🔮 Future Improvements

- Predictive delay model using machine learning
- Real-time data integration via API
- Automated reporting pipeline

## 📄 License

MIT License
