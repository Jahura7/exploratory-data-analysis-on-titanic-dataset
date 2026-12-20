# 🚢 Exploratory Data Analysis (EDA) on Titanic Dataset

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the famous Titanic dataset to understand passenger characteristics and identify the factors that influenced survival during the Titanic disaster.

The main objective is to explore the dataset, handle missing values, visualize distributions, and analyze relationships between passenger features and survival outcomes.

## 🎯 Project Objectives

- Load and inspect the Titanic dataset.
- Identify and handle missing values.
- Perform univariate analysis.
- Perform bivariate and multivariate analysis.
- Visualize passenger survival patterns.
- Identify the key factors associated with passenger survival.

## 📂 Dataset

**Dataset:** Titanic Dataset

**Source:** [Kaggle Titanic Dataset – Data Science Dojo](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv)

The dataset contains information about Titanic passengers, including:

| Column | Description |
|---|---|
| PassengerId | Unique passenger identification number |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger ticket class (1, 2, 3) |
| Name | Passenger name |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Passenger ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation |

## 🛠️ Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 🔍 Project Workflow

### 1. Data Loading and Initial Inspection

- Loaded the Titanic dataset using Pandas.
- Displayed the first five rows.
- Checked dataset structure and data types.
- Generated descriptive statistics.
- Identified missing values in each column.

### 2. Handling Missing Values

- **Cabin:** Calculated the percentage of missing values and dropped the column because of the high proportion of missing data.
- **Embarked:** Filled missing values using the mode.
- **Age:** Filled missing values using the median.

### 3. Univariate Analysis

Analyzed individual variables using visualizations:

- Overall passenger survival distribution.
- Passenger class distribution.
- Passenger age distribution.

### 4. Bivariate and Multivariate Analysis

Explored relationships between passenger characteristics and survival:

- Survival distribution by sex.
- Survival rate by passenger class.
- Age distribution of survivors and non-survivors.
- Survival rate by port of embarkation.

## 📊 Key Findings and Insights

1. **Survival Rate:** Approximately 38.38% of passengers survived, while 61.62% did not survive.

2. **Passenger Class:** Third-class passengers represented the largest group, with 491 passengers.

3. **Gender:** Female passengers had a significantly higher survival rate than male passengers.

4. **Passenger Class and Survival:** First-class passengers had the highest survival rate, followed by second-class and third-class passengers.

5. **Age:** Children generally had better survival chances than many adult passengers.

6. **Port of Embarkation:** Passengers embarking at Cherbourg (C) had the highest observed survival rate.

## 💡 Conclusion

The analysis indicates that gender, passenger class, and age were important factors associated with survival on the Titanic. Female passengers and first-class passengers had considerably better survival chances than male and third-class passengers. Children also showed comparatively favorable survival patterns. Overall, Sex, Pclass, and Age appear to be the strongest predictors of survival in this exploratory analysis.

## 📁 Project Structure

```text
Module-06-Titanic-EDA/
│
├── Module_06_Titanic_EDA_Assignment.ipynb
│
└── README.md
```

## 🚀 How to Run This Project

1. Clone this repository:

```bash
git clone https://github.com/Jahura7/Module-06-Titanic-EDA.git
```

2. Open the notebook using Google Colab or Jupyter Notebook.

3. Install the required libraries if necessary:

```bash
pip install pandas numpy matplotlib seaborn
```

4. Run the notebook cells sequentially.

## 📚 Learning Outcomes

Through this project, I practiced:

- Data loading and inspection using Pandas.
- Missing-value identification and imputation.
- Descriptive statistical analysis.
- Data visualization using Matplotlib and Seaborn.
- Univariate, bivariate, and multivariate analysis.
- Extracting meaningful insights from real-world datasets.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Module:** 06 – Data Science and Machine Learning  
**Author:** Jahura Begum  
**GitHub:** [Jahura7](https://github.com/Jahura7)
