# NGO Beneficiary Analysis System

## Project Overview

The NGO Beneficiary Analysis System is a Data Analytics project designed to analyze beneficiary applications and identify applicants who may require the highest level of support.

The project demonstrates the complete data analytics workflow, including data cleaning, exploratory data analysis (EDA), data visualization, and beneficiary prioritization.

---

## Objectives

* Clean and preprocess beneficiary data
* Identify patterns and trends in applications
* Analyze income, education, employment, and district information
* Create a Beneficiary Priority Score System
* Support data-driven NGO decision-making

---

## Dataset Information

The dataset contains 1000 beneficiary records with the following attributes:

* Applicant ID
* Name
* Age
* Gender
* District
* Income
* Family Size
* Disability Status
* Orphan Status
* Employment Status
* Education Level
* Requested Amount
* Priority Score

---

## Data Cleaning Performed

* Handled missing values
* Removed duplicate records
* Standardized categorical values
* Corrected invalid entries
* Processed income, age, and family size inconsistencies

---

## Exploratory Data Analysis

The following analyses were performed:

* Income Distribution
* Age Distribution
* Family Size Distribution
* Gender Distribution
* District-wise Analysis
* Education Level Analysis
* Employment Status Analysis
* Income vs Requested Amount Analysis

---

## Beneficiary Priority Score System

A custom scoring system was developed to prioritize applicants based on vulnerability factors such as:

* Orphan Status
* Disability Status
* Employment Status
* Income Level
* Family Size

Higher scores indicate higher priority for assistance.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Structure

NGO-Beneficiary-Analysis-System/

├── data/

│   └── ngo_final_data.csv

├── notebook/

│   └── ngo_analysis.ipynb

├── README.md

└── requirements.txt

---

## Key Outcomes

* Successfully cleaned and analyzed NGO beneficiary data
* Generated meaningful insights from applicant records
* Developed a beneficiary prioritization framework
* Created a final analytics-ready dataset

---

## Future Improvements

* SQL Database Integration
* Power BI Dashboard
* Machine Learning-based Priority Prediction
* Interactive NGO Management Dashboard
