# Life Insurance Customer Analysis & Premium Calculator using Excel

## Project Overview

This project analyzes an insurance dataset and develops a premium calculator in Microsoft Excel.

The objective is to understand how customer characteristics such as age, BMI, and smoking status affect insurance costs and then use these insights to estimate insurance premiums.

---

## Dataset

Source: Kaggle Insurance Dataset

Dataset contains:

- Age
- Gender
- BMI
- Number of Children
- Smoker Status
- Region
- Insurance Charges

Total Records: 1338

---

## Data Quality Checks

The dataset was checked for:

- Missing Values
- Duplicate Records
- Data Consistency

Results:

- Missing Values: 0
- Duplicate Records: 0

---

## Analysis Performed

### Average Customer Age

39.21 Years

### Average Insurance Charges

13,270.42

### Customer Distribution

- Male Customers: 676
- Female Customers: 662

### Smoking Analysis

- Smokers: 274
- Non-Smokers: 1064

### Average Charges by Smoking Status

| Category | Average Charges |
|-----------|---------------|
| Smoker | 32,050.23 |
| Non-Smoker | 8,434.27 |

### Average Charges by Gender

| Gender | Average Charges |
|----------|---------------|
| Male | 13,956.75 |
| Female | 12,569.58 |

---

## Key Findings

- Smokers incur significantly higher insurance costs than non-smokers.
- Insurance charges generally increase with risk factors.
- BMI and smoking status have a noticeable impact on insurance expenses.
- Male and female average charges are relatively similar.

---

## Premium Calculator

A premium calculator was developed in Excel using:

### Inputs

- Age
- BMI
- Smoker Status
- Coverage Amount

### Pricing Logic

The calculator estimates premiums using:

- Age-based premium rates
- BMI risk loading
- Smoker risk loading

### Output

- Premium Rate
- Base Premium
- BMI Loading
- Smoker Loading
- Final Premium

---

## Skills Demonstrated

- Microsoft Excel
- Data Cleaning
- Data Analysis
- Insurance Analytics
- Risk-Based Pricing
- Financial Modeling

---

## Future Improvements

- Use mortality tables
- Implement actuarial pricing methods
- Add dynamic dashboards
- Develop a Python version of the calculator
