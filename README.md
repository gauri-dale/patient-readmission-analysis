# 🏥 Patient Readmission Analysis

This project analyzes hospital patient data to uncover factors that contribute to **patient readmissions**.  
The goal is to understand patient demographics, diagnoses, and medical factors influencing whether patients are likely to be readmitted after discharge.

---

## 🎯 Objective

Hospital readmissions are a major concern for both patient health outcomes and healthcare system efficiency.  
This project aims to:
- Explore and clean hospital readmission data
- Identify relationships between patient demographics, diagnoses, and readmission likelihood
- Derive insights that could help reduce unnecessary readmissions

---

## 🧾 Dataset

The analysis uses **`hospital_readmissions.csv`**, which contains patient records including:
- Age and medical specialty  
- Primary and secondary diagnoses  
- Glucose and HbA1c test results  
- Medication changes and diabetes treatment  
- Readmission status  

---

## 🔍 Data Preparation

Key preprocessing steps include:
- **Renaming columns** for better clarity (e.g., `diag_1 → primary_diagnosis`, `A1Ctest → HbA1ctest`)
- **Categorizing age groups** (e.g., `senior-old`, `middle-age`, `centenarians`)
- **Converting categorical variables** to the correct data type
- **Removing duplicates** and ensuring consistent values across the dataset

---

## 📊 Exploratory Data Analysis (EDA)

The notebook explores:
- Distribution of patients across age and diagnosis categories  
- Frequency of readmissions by different features  
- Visual insights using **Matplotlib** and **Seaborn**  
- Summary statistics for both numerical and categorical columns  

Sample analyses include:
- Which age group has the highest readmission rate  
- Impact of medication changes and diabetes medication on readmissions  
- Common diagnoses among readmitted patients  

---

## 🧠 Tools & Libraries Used

- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **Jupyter Notebook**

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/patient-readmission-analysis.git

---

## 📈 Insights

- Certain age categories and diagnoses are strongly associated with higher readmission rates.

- Medication changes and diabetes-related variables play a significant role in predicting readmissions.

- The analysis offers potential areas for intervention to reduce hospital readmissions and improve patient outcomes.
