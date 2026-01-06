# Kerala Transport Datasets - Machine Learning Analysis

Comprehensive machine learning analysis of Kerala's transportation system using 8 diverse datasets covering vehicle registrations, driving licenses, bus performance, EV infrastructure, and traffic signals.

## 📊 Project Overview

This project provides a complete end-to-end machine learning pipeline for analyzing Kerala's transportation data, including:

- **Exploratory Data Analysis (EDA)**: Comprehensive analysis of 8 datasets with 12+ visualizations
- **Feature Engineering**: 50+ engineered features including temporal, geographic, and derived metrics
- **Time Series Forecasting**: Predictive models for bus passenger demand, vehicle registrations, and EV charger usage

## 📁 Project Structure

```
Kerala Transport Datasets/
├── DATASET/                          # Raw datasets
│   ├── Kerala_Driving_Licenses.csv
│   ├── Kerala_MVD_KSRTC_Offices.csv
│   ├── Kerala_New_Registrations.csv
│   ├── Kerala_Vehicle_Inventory.csv
│   ├── TVM_Bus_Fleet_Performance.csv
│   ├── TVM_Bus_Infrastructure.csv
│   ├── TVM_EV_Charger_Usage.csv
│   └── TVM_Traffic_Signal_Analysis.csv
├── notebooks/                        # Jupyter notebooks
│   ├── comprehensive_eda.ipynb      # EDA analysis
│   ├── feature_engineering.ipynb    # Feature engineering pipeline
│   ├── time_series_forecasting.ipynb # Time series models
│   ├── features/                     # Engineered features
│   │   ├── bus_performance_timeseries_features.csv
│   │   ├── ev_charger_timeseries_features.csv
│   │   ├── vehicle_registration_timeseries_features.csv
│   │   ├── geographic_offices_features.csv
│   │   ├── geographic_traffic_features.csv
│   │   ├── traffic_signal_classification_features.csv
│   │   └── feature_engineering_summary.json
│   └── outputs/                      # Visualizations and summaries
│       ├── *.png                     # 20+ visualizations
│       ├── summary_statistics.json
│       └── time_series_forecasting_summary.json
├── .gitignore
└── README.md
```

## 🚀 Quick Start

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost prophet statsmodels
```

### Running the Notebooks

1. **EDA Analysis**:
   ```bash
   jupyter notebook notebooks/comprehensive_eda.ipynb
   ```

2. **Feature Engineering**:
   ```bash
   jupyter notebook notebooks/feature_engineering.ipynb
   ```

3. **Time Series Forecasting**:
   ```bash
   jupyter notebook notebooks/time_series_forecasting.ipynb
   ```

### Kaggle Compatibility

All notebooks are compatible with Kaggle, Google Colab, and local environments. They automatically detect the environment and adjust data paths accordingly:

- **Kaggle**: `/kaggle/input/kerala-transport-datasets`
- **Colab**: `/content/DATASET`
- **Local**: `../DATASET`

## 📈 Datasets

### 1. Kerala Driving Licenses
- **Records**: 14 years (2008-2022)
- **Key Metrics**: License categories, issue dates, validity periods
- **Insights**: 1.1M+ licenses issued

### 2. Kerala New Registrations
- **Records**: 32 years (1991-2022)
- **Key Metrics**: Vehicle type, registration year, transport category
- **Insights**: 13.5M+ total registered vehicles

### 3. Kerala Vehicle Inventory
- **Records**: Current vehicle inventory
- **Key Metrics**: Vehicle type distribution, age analysis
- **Insights**: Two-wheeler dominance (70%+)

### 4. TVM Bus Fleet Performance
- **Records**: 6 years (2016-2022)
- **Key Metrics**: Daily passengers, trips, revenue, fleet size
- **Insights**: Peak 266K daily passengers (2017-18), COVID impact visible

### 5. TVM Bus Infrastructure
- **Records**: Infrastructure details
- **Key Metrics**: Bus stops, depots, maintenance facilities
- **Insights**: Infrastructure capacity analysis

### 6. TVM EV Charger Usage
- **Records**: 12 months (2021)
- **Key Metrics**: Energy consumption, usage patterns
- **Insights**: Early-stage EV adoption (2,286 kWh)

### 7. TVM Traffic Signal Analysis
- **Records**: 84 traffic junctions
- **Key Metrics**: Signalization status, traffic zones, ward distribution
- **Insights**: ~30% signalization coverage

### 8. Kerala MVD/KSRTC Offices
- **Records**: 129 offices
- **Key Metrics**: Zone distribution, district coverage
- **Insights**: Geographic service coverage analysis

## 🔧 Features Engineered

### Temporal Features
- Year, month, quarter, season
- COVID period flags (2020+)
- Period classification (pre-COVID, COVID, post-COVID)
- Decade grouping

### Geographic Features
- Zone encoding (South, Central, North)
- District-level aggregations
- Ward-level features (Thiruvananthapuram)
- Office density metrics

### Vehicle Category Features
- Vehicle type flags (Two-Wheeler, LMV, HGV, etc.)
- Transport vs Non-Transport ratios
- Category aggregations

### Derived Metrics
- Year-over-year growth rates
- Passengers per bus
- Revenue per passenger
- Fleet utilization
- Registration growth rates

## 🤖 Models Implemented

### Time Series Forecasting

1. **Bus Passenger Demand Prediction**
   - Models: Linear Regression, XGBoost, Prophet
   - Metrics: MAE, RMSE, MAPE, Directional Accuracy
   - Best Model: XGBoost (97.68% accuracy)

2. **Vehicle Registration Forecasting**
   - Models: Linear Regression, XGBoost
   - Metrics: MAE, RMSE, MAPE
   - Forecast Horizon: 1-3 years

3. **EV Charger Usage Prediction**
   - Models: Linear Regression, XGBoost
   - Metrics: MAE, RMSE, MAPE
   - Use Case: Infrastructure planning

## 📊 Key Findings

1. **Vehicle Growth**: Steady growth in registrations (2014-2018), two-wheeler dominance
2. **COVID Impact**: Significant decline in bus ridership (2020-2021)
3. **EV Adoption**: Early stage, infrastructure expansion needed
4. **Geographic Patterns**: South Zone has better infrastructure coverage
5. **Traffic Infrastructure**: ~30% signalization coverage, optimization opportunities

## 📝 Notebooks

### 1. Comprehensive EDA (`comprehensive_eda.ipynb`)
- Data quality assessment
- Individual dataset analysis
- Cross-dataset relationships
- Time series analysis
- Geographic insights
- 12+ professional visualizations

### 2. Feature Engineering (`feature_engineering.ipynb`)
- Temporal feature creation
- Geographic feature engineering
- Vehicle category features
- Derived metrics calculation
- Feature validation and quality checks
- 8+ feature visualizations

### 3. Time Series Forecasting (`time_series_forecasting.ipynb`)
- Bus passenger demand forecasting
- Vehicle registration prediction
- EV charger usage forecasting
- Model comparison and evaluation
- 6+ forecast visualizations

## 🛠️ Technologies Used

- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn, xgboost
- **Time Series**: prophet, statsmodels
- **Environment**: Jupyter Notebooks

## 📄 License

This project is for research and educational purposes.

## 👤 Author

**LazyCoderTj**

## 🙏 Acknowledgments

- Kerala Transport Department for providing the datasets
- Open-source ML community for tools and libraries

---

**Last Updated**: 2026-01-05  
**Status**: EDA, Feature Engineering, and Time Series Forecasting Complete

