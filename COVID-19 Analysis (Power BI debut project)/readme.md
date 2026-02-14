# 🦠 COVID-19 Global Pandemic Analysis

## 📌 Project Overview
A comprehensive data analysis project exploring the global spread, response measures, and mortality impacts of the COVID-19 pandemic. Using data from **Our World In Data**, this project investigates how factors like healthcare capacity, population density, government stringency, and GDP per capita influenced the trajectory of the virus across different continents.

This was my debut Power BI project, focusing heavily on robust data modeling, data transformation via DAX, and correlation analysis using scatter plots and trend lines.

## 📂 File Structure
* **`COVID_19_Analysis.pbix`**: The interactive Power BI report containing the full data model and visuals.
* **`COVID_19_Analysis_Report.pdf`**: A detailed 15-page presentation of the research questions, insights, and strategic recommendations.
* **`Assets/`**: High-resolution screenshots of the data model and analytical charts.
* **`Images/`**: High-resolution screenshots of the Power Bi dashboards.

## 🛠️ Tools & Technologies
* **Analysis & Visualization:** Microsoft Power BI
* **Data Modeling:** Hybrid Star/Snowflake Schema [cite: 297]
* **Data Transformation:** DAX, Power Query

## ⚙️ Data Engineering & Modeling
### 1. The Data Model
The dataset was structured using a hybrid of the Star and Snowflake Schema models. The architecture centers around a main `COVID Fact Table` supported by three dimension tables:
* `Location Demographics Dimension`
* `Location Dimension` (Snowflaked for deeper regional hierarchy)
* `Date Dimension`

### 2. Data Cleaning & Transformation
* **Standardization:** Replaced commas with periods to standardize decimal formats and accurately managed null values by using '0' for numerical gaps.
* **DAX Categorization:** Engineered new analytical columns using DAX to group continuous data into categorical tiers (e.g., GDP Tier, Elderly Population Tier, and Population Density Tier).
* **Time Intelligence:** Expanded the Date Dimension to analyze trends across days, months, quarters, and years.

## 📊 Key Analytical Insights

### The "GDP Paradox"
Analysis revealed a counter-intuitive positive correlation between GDP per capita and COVID-19 deaths per million. Further demographic breakdowns explained this:
* High-GDP nations have significantly higher population densities.
* High-GDP nations have much larger elderly populations (Age 65+), which is the demographic most vulnerable to the virus.

### Healthcare Capacity vs. Mortality
Countries with limited healthcare capacity experienced a much steeper increase in deaths during the early months of the outbreak compared to nations with greater healthcare infrastructure.

### The Impact of Vaccinations
The adoption of vaccines was rapid; the number of fully vaccinated individuals peaked in just about a year (early 2022). Crucially, this timeline directly aligns with the moment the trend of total global deaths noticeably began to flatline.

## 💡 Strategic Recommendations
1. **Targeted Health Resources:** Increase healthcare capacity (e.g., hospital beds) in vulnerable regions to improve pandemic resilience.
2. **Vaccination Prioritization:** Focus vaccination drives in low-GDP areas to rapidly improve immunity rates and reduce mortality.
3. **Responsive Policy Design:** Implement adaptable lockdown measures that align with localized spread patterns and healthcare limits.

## 📸 Data Model Preview
![Data Model Schema](Assets/data_model.png)

---
*Created by Moses Noah*