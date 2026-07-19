# 📊 Unemployment Analysis with Python

## Project Overview
This project was developed as part of the **Oasis Infobyte Data Science Internship (Task 2)**.

This project focuses on performing **Exploratory Data Analysis (EDA)** on unemployment data in India using Python. The primary objective of the project to uncovers regional and monthly unemployment patterns across different states and over time while highlighting, with special emphasis on understanding the impact of the **COVID-19 pandemic** on unemployment rates.The project involves data preprocessing, statistical analysis, and data visualization to uncover meaningful insights regarding unemployment, employment, and labour participation across India.

---

# Dataset Description

The project uses the **Unemployment in India** dataset obtained from Kaggle.

**Dataset Name:** Unemployment in India

**Source:** Kaggle

**Description:**

The dataset contains state-wise unemployment statistics collected across India. It provides information on unemployment rate, employment, labour participation rate, and observation dates, enabling temporal and regional analysis.

### Dataset Features

| Feature | Description |
|----------|-------------|
| Region | Name of the State/Region |
| Date | Observation Date |
| Estimated Unemployment Rate (%) | Percentage of unemployed individuals |
| Estimated Employed | Number of employed individuals |
| Estimated Labour Participation Rate (%) | Labour participation percentage |
| Area | Rural/Urban classification |

### Dataset Columns

- Region
- Date
- Frequency
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Area (Rural/Urban)

---


---

# 🛠 Technologies Used

- Python 3.x
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---


---

# 📦 Installation Steps

## Step 1: Clone the Repository

```bash
git clone https://github.com/Naveensai2307/OIBSIP.git
```

## Step 2: Navigate to the Project Folder

```bash
cd Unemployment_Analysis_using_python
```

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

or

```bash
pip install pandas 
pip install numpy 
pip install matplotlib 
pip install seaborn
```

## Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

## Step 5: Open the Notebook

```
Unemployment_Analysis_using_python.ipynb
```

Run all cells sequentially.

---

# 🔄 Project Workflow

The project follows a structured data analysis workflow:

### Step 1: Import Required Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn

↓

### Step 2: Load the Dataset

- Import unemployment dataset

↓

### Step 3: Data Inspection

- Preview the first n rows
- Preview the bottom n rows
- Dataset shape
- Column names
- Data types
- Dataset Information
- Statistical summary
- Missing value analysis
- Sum of Null Values Check
- Duplicate value check
- Sum of Duplicate Values Check

↓

### Step 4: Data Cleaning

- Clean the column names by removing extra spaces 
- Remove rows with any NaN values
- Convert Date column into datetime format

↓

### Step 5: Exploratory Data Analysis (EDA)

- Average Unemployment Rates by Region
- Monthly unemployment trend
- Time Series for Major States / Regions
- Top 10 states with highest average unemployment rate
- Correlation between unemployment rate, employment rate, and labour participation rate
- Pre-COVID vs. post-COVID comparison analysis

↓

### Step 6: Data Visualization

- Line Plot
- Bar Chart
- Heatmap
- Box Plot
- Time-Series Analysis

↓

### Step 7: COVID-19 Impact Analysis

- COVID-19 cutoff date
- Calculate mean rates for each period (Pre-COVID vs. post-COVID)
- Mean unemployment rate comparison plot

↓

### Step 8: Key Insights & Conclusion

- Summarize findings
- Interpret unemployment patterns

---


---

# 📊 Results

The analysis revealed several important insights:

- Regional unemployment rates vary significantly across India.
- Certain states consistently recorded higher unemployment rates than others.
- Monthly trend analysis highlighted fluctuations in unemployment over time.
- The COVID-19 pandemic caused a noticeable increase in unemployment rates.
- Correlation analysis helped understand the relationship between unemployment, employment, and labour participation rates.

Overall, the project successfully identified regional and temporal unemployment trends using Python-based data analysis techniques.

---


---
## Conclusion

This project demonstrates the use of Python for performing comprehensive exploratory data analysis on unemployment data in India. Through preprocessing, visualization, and statistical analysis, it provides valuable insights into regional unemployment trends and highlights the significant impact of the COVID-19 pandemic on employment across the country.

---


---

# 📷 Screenshots

Include screenshots of the following outputs:

- Bar Plot_pre-COVID and post-COVID unemployment rates
- Heatmap_correlation between unemployment rate, employment rate, and labour participation rate
- Bar chart_Top 10 states with highest average unemployment rate
- Line Plot_Time Series for Major Regions
- Line Plot_Monthly trend
- Box Plot_Average Unemployment Rates by Region
- Histogram Plot_Average Unemployment Rates by Region
- Bar Plot_Average Unemployment Rates by Region

---


---

### Suggested Folder Structure

images/

Bar Plot_pre-COVID and post-COVID unemployment rates.png

Heatmap_correlation between unemployment rate, employment rate, and labour participation rate.png

Bar chart_Top 10 states with highest average unemployment rate.png

Line Plot_Time Series for Major Regions.png

Line Plot_Monthly trend.png

Box Plot_Average Unemployment Rates by Region.png

Histogram Plot_Average Unemployment Rates by Region.png

Bar Plot_Average Unemployment Rates by Region.png

---


---

# 📈 Future Improvements

Future enhancements for this project include:

- Apply predictive machine learning models for unemployment forecasting.
- Develop an interactive dashboard using Streamlit or Power BI.
- Perform state-wise clustering to identify similar unemployment patterns.
- Add forecasting using ARIMA or Prophet time-series models.
- Deploy the project as an interactive web application.
- Analyze unemployment trends using additional socio-economic indicators.

---


---
# 📁 Project Structure

Unemployment-Analysis-With-Python/

│

├── Unemployment_Analysis.ipynb

├── README.md

├── requirements.txt

├── data /

|   ├── Unemployment in India.csv

├── images/

│   ├── Bar Plot_pre-COVID and post-COVID unemployment rates.png

│   ├── Heatmap_correlation between unemployment rate, employment rate, and labour participation rate.png

│   ├── Bar chart_Top 10 states with highest average unemployment rate.png

│   ├── Line Plot_Time Series for Major Regions.png

│   ├── Line Plot_Monthly trend.png

|   ├── Box Plot_Average Unemployment Rates by Region.png

|   ├── Histogram Plot_Average Unemployment Rates by Region.png

|   ├── Bar Plot_Average Unemployment Rates by Region.png

---


---
# 🎯 Key Learning Outcomes

Through this project, I gained practical experience in:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Time-Series Analysis
- Data Visualization
- Correlation Analysis
- Trend Identification
- Python Data Analysis Libraries
- Real-world Dataset Handling

---


---

# 👨‍💻 Author Details

**Name:** Naveen Sai Kumar Aduri

**Internship:** Oasis Infobyte – Data Science Internship

**Task:** Task 2 – Unemployment Analysis with Python

**GitHub:** https://github.com/Naveensai2307/OIBSIP

**LinkedIn:** https://www.linkedin.com/in/naveen-sai-kumar-aduri-628001186/

---
