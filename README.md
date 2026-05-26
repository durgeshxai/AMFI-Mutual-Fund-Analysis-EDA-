# AMFI Mutual Fund Analysis using Python

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on AMFI Mutual Fund performance data using Python. The analysis helps identify top-performing mutual funds, compare direct and regular plans, analyze Assets Under Management (AUM), and visualize returns across multiple investment periods.

The project uses Pandas, Matplotlib, and data analysis techniques to generate meaningful insights from mutual fund datasets.

---

# Objective of the Project

The main objectives of this project are:

* Analyze mutual fund performance data
* Compare direct and regular mutual fund plans
* Identify top-performing schemes
* Analyze returns over different investment periods
* Find schemes with highest Assets Under Management (AUM)
* Visualize mutual fund trends using graphs and charts

---

# Technologies Used

* Python
* Jupyter Notebook
* Pandas
* Matplotlib
* NumPy

---

# Dataset Information

## Dataset Used

The dataset contains detailed information about mutual fund schemes including:

* Scheme Name
* Benchmark
* Riskometer Scheme
* Daily AUM (Cr.)
* NAV Regular
* NAV Direct
* 1-Year Returns
* 3-Year Returns
* 5-Year Returns

### Dataset File

```bash
fund-performance-09-Jan-2025--0048.csv
```

---

# Project Workflow

## Step 1: Importing Required Libraries

In the first step, all necessary Python libraries are imported.

### Libraries Used

* Pandas → Data manipulation and analysis
* NumPy → Numerical operations
* Matplotlib → Data visualization

### Screenshot to Add

* Screenshot of imported libraries section

---

## Step 2: Loading the Dataset

The mutual fund dataset is loaded using Pandas.

### Operations Performed

* Read CSV dataset
* Store dataset in DataFrame
* Display dataset records

### Functions Used

```python
pd.read_csv()
head()
```

### Screenshot to Add

* Dataset loading output
* First 5 rows of dataset

---

## Step 3: Data Understanding and Exploration

Basic data exploration is performed to understand dataset structure.

### Analysis Performed

* Checking column names
* Checking missing values
* Understanding dataset structure
* Validating required columns

### Functions Used

```python
columns
isnull()
info()
```

### Screenshot to Add

* Dataset columns output
* Missing values output
* Dataset info output

---

## Step 4: Data Cleaning

Data cleaning is performed to prepare the dataset for analysis.

### Cleaning Operations

* Removed extra spaces from column names
* Checked missing columns
* Validated dataset columns

### Functions Used

```python
str.strip()
validate_columns()
```

### Screenshot to Add

* Cleaned dataset output
* Column validation output

---

# Exploratory Data Analysis (EDA)

## 1. Comparing Mutual Fund Performance

The project compares the performance of different mutual fund schemes across multiple investment periods.

### Analysis Performed

* 1-Year Returns Analysis
* 3-Year Returns Analysis
* 5-Year Returns Analysis

### Screenshot to Add

* Performance comparison graphs
* Return comparison tables

---

## 2. Highest and Lowest Return Schemes

The project identifies schemes with:

* Highest returns
* Lowest returns
* Best-performing funds
* Worst-performing funds

### Screenshot to Add

* Top return schemes output
* Lowest return schemes output

---

## 3. Direct vs Regular Plan Comparison

The project compares returns between Direct Plans and Regular Plans.

### Analysis Performed

* Direct return comparison
* Regular return comparison
* Difference between both investment types

### Screenshot to Add

* Direct vs Regular comparison graph
* Return difference visualization

---

## 4. Assets Under Management (AUM) Analysis

The project analyzes the Daily Assets Under Management (AUM) for different mutual fund schemes.

### Analysis Performed

* Top 10 schemes by AUM
* Largest mutual funds
* AUM comparison chart

### Screenshot to Add

* Top 10 AUM graph
* AUM comparison visualization

---

## 5. Average Return Analysis

The project calculates average returns across different investment periods.

### Analysis Performed

* Average 1-Year Return
* Average 3-Year Return
* Average 5-Year Return

### Screenshot to Add

* Average return graph
* Average return table

---

## 6. NAV Analysis

The project compares NAV values between:

* NAV Regular Plans
* NAV Direct Plans

### Screenshot to Add

* NAV comparison graph
* NAV analysis visualization

---

# Data Visualizations Included

The project contains multiple visualizations for better understanding of the data.

## Visualizations Used

* Bar Charts
* Performance Comparison Graphs
* Return Analysis Charts
* AUM Analysis Graphs
* NAV Comparison Charts

### Screenshot to Add

* All generated graphs and charts

---

# Key Insights from the Project

Some important insights identified from the analysis:

* Top-performing mutual fund schemes
* Best funds based on returns
* Mutual funds with highest AUM
* Difference between Direct and Regular plans
* Long-term investment performance trends

---

# Folder Structure

```bash
AMFI-Mutual-Fund-EDA/
│
├── dataset/
│   └── fund-performance-09-Jan-2025--0048.csv
│
├── screenshots/
│   ├── top_aum_analysis.png
│   ├── direct_vs_regular.png
│   ├── average_returns.png
│   ├── nav_analysis.png
│   └── performance_comparison.png
│
├── AMFI Analysis(EDA).ipynb
├── README.md
└── requirements.txt
```

---

# How to Run the Project

## Step 1: Clone the Repository

```bash
git clone <your-github-repository-link>
```

---

## Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib
```

---

## Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

---

## Step 4: Run the Notebook

Open the notebook file and run all cells step by step.

```bash
AMFI Analysis(EDA).ipynb
```

---

# Future Improvements

Future enhancements that can be added:

* Build an interactive dashboard using Power BI or Tableau
* Add predictive analytics for fund performance
* Create Streamlit web application
* Add advanced financial analysis metrics
* Integrate real-time mutual fund APIs

---

# Conclusion

This project successfully demonstrates Exploratory Data Analysis (EDA) on AMFI mutual fund data using Python. The analysis provides insights into:

* Mutual fund performance
* Return analysis
* Direct vs Regular plans
* Assets Under Management (AUM)
* Long-term investment trends

The project highlights practical skills in:

* Data Cleaning
* Data Analysis
* Data Visualization
* Python Programming
* Financial Data Analytics

---

# Author

## Durgesh Mitha

* MSc in Big Data Analytics
* Data Science Enthusiast
* Python & Machine Learning Learner
* Aspiring Data Scientist

