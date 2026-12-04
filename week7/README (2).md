# Students Performance Analysis

## 📌 Project Overview

This project analyzes student performance using the **Students Performance Dataset**. Python libraries are used to clean, analyze, and visualize student scores.

## 🎯 Objectives

* Analyze student academic performance
* Calculate total marks and percentage
* Check missing values
* Detect outliers
* Understand score distributions

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab / Jupyter Notebook

## 📂 Dataset

The dataset contains **1000 student records** and includes:

* Gender
* Race/Ethnicity
* Parental Level of Education
* Lunch
* Test Preparation Course
* Math Score
* Reading Score
* Writing Score

## 🔧 Data Processing

Categorical values were cleaned and standardized using Pandas.

Total marks are calculated as:

```python
df['total marks'] = (
    df['math score'] +
    df['reading score'] +
    df['writing score']
)
```

Percentage is calculated as:

```python
df['percentage'] = (df['total marks'] / 300) * 100
```

## 📊 Analysis Results

* Average Math Score: **66.09**
* Average Reading Score: **69.17**
* Average Writing Score: **68.05**
* Missing Values: **0**
* Math Score Outliers: **8**

## 🚨 Outlier Detection

The **IQR method** is used to identify outliers in Math scores.

```python
IQR = Q3 - Q1
```

8 Math score values were identified as outliers.

## 📌 Conclusion

This project demonstrates how Python can be used to perform **data cleaning, statistical analysis, percentage calculation, and outlier detection** on student performance data.
