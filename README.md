# COVID-19 Data Analysis and Forecasting

## 📌 Project Overview

This project focuses on analyzing COVID-19 data to understand the impact and trends of the pandemic across the world and in India. It uses Python libraries for data cleaning, analysis, interactive visualization, and time-series forecasting.

The project analyzes confirmed cases, deaths, recovered patients, and active cases. It also uses Facebook Prophet to predict COVID-19 cases for the next 7 days based on historical trends.

## 🎯 Project Objectives

- Analyze worldwide and India-specific COVID-19 data.
- Clean and preprocess the dataset using Pandas.
- Calculate daily new cases, infection growth rate, recovery rate, and death rate.
- Visualize COVID-19 trends using interactive Plotly charts.
- Identify the top 10 countries based on confirmed cases.
- Build time-series forecasting models using Facebook Prophet.
- Predict confirmed, recovered, and death cases for the next 7 days.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and analysis |
| NumPy | Numerical operations |
| Plotly | Interactive data visualization |
| Facebook Prophet | Time-series forecasting |
| Google Colab | Development environment |

## 📂 Project Structure

```text
COVID-19-Data-Analysis-and-Forecasting/
│
├── COVID-19-Analysis.ipynb
├── covid_19_clean_complete.csv
├── requirements.txt
└── README.md
```

## 📊 Dataset Description

The project uses the `covid_19_clean_complete.csv` dataset.

**Dataset Information:**
- Total Records: 49,068
- Total Columns: 10
- Countries/Regions: 187
- Starting Date: 22 January 2020
- Ending Date: 27 July 2020

**Important Dataset Columns:**
- Country/Region
- Province/State
- Date
- Confirmed
- Deaths
- Recovered
- Active
- WHO Region
- Latitude
- Longitude

## 📈 Project Workflow

### 1. Data Loading
Load the COVID-19 dataset using Pandas and inspect its structure.

### 2. Data Preprocessing
Handle missing values, remove duplicate records, and convert dates into datetime format.

### 3. Data Aggregation
Aggregate COVID-19 cases by date to analyze worldwide and India-specific trends.

### 4. Exploratory Data Analysis
Analyze confirmed cases, deaths, recovered patients, and active cases.

### 5. Rate Analysis
Calculate daily new cases, infection growth rate, recovery rate, and death rate.

### 6. Data Visualization
Create interactive Plotly visualizations to understand COVID-19 trends.

### 7. Country-wise Analysis
Identify the top 10 countries with the highest confirmed COVID-19 cases.

### 8. Time-Series Forecasting
Train Facebook Prophet models using historical COVID-19 data.

### 9. Future Prediction
Predict confirmed, recovered, and death cases for the next 7 days for worldwide and India-specific data.

## 📉 Visualizations

The project includes the following interactive visualizations:

- Worldwide COVID-19 Cases Trend
- India COVID-19 Cases Trend
- Daily New Confirmed Cases
- Daily Recovered Cases
- Infection Growth Rate
- Recovery Rate Analysis
- Death Rate Analysis
- Top 10 Countries by Confirmed Cases
- Actual vs Predicted COVID-19 Cases

## 🔮 Forecasting

Facebook Prophet is used to develop separate forecasting models for:

**Worldwide:**
- Confirmed Cases
- Recovered Cases
- Death Cases

**India:**
- Confirmed Cases
- Recovered Cases
- Death Cases

Each model generates predictions for the next 7 days along with upper and lower prediction intervals.

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/VIS030/COVID-19-Data-Analysis-and-Forecasting.git
```

### Step 2: Navigate to the Project Directory

```bash
cd COVID-19-Data-Analysis-and-Forecasting
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Notebook

Open the notebook using Jupyter Notebook or upload it to Google Colab.

Run all cells sequentially to perform data analysis, visualization, and forecasting.

## 📦 Requirements

The project requires the following Python libraries:

```text
pandas
numpy
plotly
prophet
openpyxl
```

## 📋 Results and Insights

The project provides insights into the historical spread of COVID-19 across different countries and India.

It visualizes changes in confirmed cases, deaths, recoveries, and infection growth rates. The forecasting models generate seven-day predictions based on historical trends.

## ⚠️ Limitations

- The dataset contains historical information ending on 27 July 2020.
- Predictions are based on historical patterns and do not represent current COVID-19 conditions.
- Forecasts are estimates and are not guaranteed future outcomes.

## 👨‍💻 Author

**Vishav Rana**

GitHub: [VIS030](https://github.com/VIS030)

## 📄 License

This project is created for educational and learning purposes.
