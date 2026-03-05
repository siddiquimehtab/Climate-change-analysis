# 🌍 Climate Change Analysis

## 📌 Project Overview

Climate change poses a major threat to ecosystems, human health, and the global economy. This project explores climate trends using **data-driven methods** to identify patterns and make predictive analyses. Using the **Global Weather Repository dataset** from Kaggle, we perform **Exploratory Data Analysis (EDA)** and predictive modeling to study key meteorological variables such as temperature, humidity, and UV index.  

The project demonstrates how machine learning models can forecast climate trends, aiding in mitigation and adaptation strategies.  

---

## 🛠️ Dataset

- **Source:** Global Weather Repository (Kaggle)  
- **Rows:** 12,379  
- **Columns:** 41 variables (temperature, humidity, pressure, wind speed, UV index, etc.)  
- **Description:** Each row represents a weather observation for a specific location and time.  

### Key Features Used:

- `temperature` – Observed temperature (°C)  
- `humidity` – Relative humidity (%)  
- `pressure` – Atmospheric pressure  
- `UV index` – Ultraviolet index  
- `wind` – Wind speed  
- `condition` – Weather description (Sunny, Cloudy, etc.)  

---

## ⚙️ Data Preprocessing

1. **Unit Standardization:** Standardized temperature, wind, and other measurements.  
2. **Feature Selection:** Dropped irrelevant features like `latitude`, `longitude`, `temperature_fahrenheit`, `wind_mph`.  
3. **Recursive Feature Elimination (RFE):** Selected most relevant variables for modeling.  

---

## 📊 Exploratory Data Analysis (EDA)

- **Temperature Distribution:** Mostly 22–32°C with a roughly normal distribution.  
- **UV Index vs Temperature:** Positive correlation; higher UV index corresponds with higher temperatures.  
- **Pressure vs Precipitation:** Higher precipitation occurs at lower pressure levels.  
- **Humidity vs Temperature:** Inverse relationship observed as expected.  
- **Correlation Matrix:** Reveals strong relationships among temperature, pressure, humidity, and UV index.  
- **Word Cloud:** Most common weather conditions were “Sunny”, “Cloudy”, and “Partly Cloudy”.  

---

## 🤖 Predictive Modeling

Three machine learning models were used to forecast temperature trends:

| Model                 | Cross-Validation MSE | Test MSE | R² Score |
|-----------------------|-------------------|----------|----------|
| Linear Regression     | 26.24             | N/A      | 0.50     |
| Decision Tree         | 15.36             | 14.38    | 0.73     |
| Random Forest         | 7.95              | 7.67     | 0.85     |

**Observations:**

- **Linear Regression:** Limited performance due to non-linear relationships.  
- **Decision Tree:** Captures non-linear interactions; moderate fit.  
- **Random Forest:** Best performance; models complex patterns effectively and reduces overfitting.  

---

## 🔮 Future Scope

- Extend analysis to larger datasets over multiple years.  
- Advanced feature engineering to create meaningful climatic indicators.  
- Anomaly detection to identify extreme weather events.  
- Integration with climate-financing and policy-making tools for actionable insights.  

---

## 📝 Conclusion

This project demonstrates how **data science and machine learning** can be applied to understand and predict climate trends. Random Forest modeling effectively captures complex interactions between temperature, pressure, humidity, and UV index. The insights can support mitigation strategies and inform policy decisions on climate change.
