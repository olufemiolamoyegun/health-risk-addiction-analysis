# Global Addiction Behavior & Health Risk Analysis

## Project Overview

This project analyzes global addiction behavior patterns using Microsoft Fabric, SQL, and data visualization techniques.

The objective was to identify behavioral trends related to smoking and drinking habits, evaluate data quality issues, and generate insights that support public health analysis and decision-making.

The analysis focuses on demographic patterns, lifestyle factors, addiction onset, geographic trends, and health-related indicators.

---

# Business Problem

Public health organizations require accurate and structured data to understand addiction-related behaviors and identify high-risk populations.

This project was designed to:

- Detect data quality issues
- Analyze smoking and drinking behavior patterns
- Identify demographic and lifestyle trends
- Generate actionable health insights
- Support data-driven intervention recommendations

---

# Dataset Overview

- Total Records: 3,000
- Cleaned Records Used for Analysis: 2,295
- Invalid Records Identified: 705
- Tools Used:
  - Microsoft Fabric
  - SQL Analytics Endpoint
  - T-SQL
  - Fabric Visualization Tools

---

# Data Quality Assessment

A major focus of this project was data validation and integrity checking.

## Key Validation Issue Identified

705 records contained invalid values where:

- Age Started Smoking > Current Age
- Age Started Drinking > Current Age

These records represented approximately 23.5% of the dataset.

## Resolution

A cleaned SQL analytical view was created in Microsoft Fabric to exclude invalid records and improve reporting accuracy.

---

# Key Analysis Areas

## Demographic Analysis

Behavior patterns analyzed across:
- Age groups
- Gender
- Education level
- Employment status

---

## Geographic Analysis

Identified countries and regions with higher smoking and drinking intensity.

---

## Income & Lifestyle Analysis

Analyzed relationships between:
- Income levels
- Smoking frequency
- Exercise habits
- Diet quality
- Sleep hours
- BMI

---

## Behavioral Analysis

Explored:
- Addiction onset age
- Smoking intensity
- Attempts to quit smoking
- Mental health relationships

---

# Key Insights

## 1. Early Addiction Onset

The average addiction onset age was approximately 23.6 years, indicating early adulthood as a high-risk period.

---

## 2. Alcohol Consumption Peaks in Older Age Groups

Alcohol consumption remained high among individuals aged 60+, suggesting the need for targeted support programs.

---

## 3. Geographic Clustering

Certain regions showed significantly higher smoking intensity compared to the global average.

---

## 4. Lifestyle Correlation

Higher addiction intensity strongly correlated with:
- Poor diet quality
- Reduced exercise frequency
- BMI above 25

---

## 5. Data Quality Risk

More than 700 records contained logical inconsistencies, demonstrating the importance of validation checks before analysis.

---

# Dashboards & Visualizations

The project includes:
- Data quality monitoring visuals
- Age group consumption analysis
- Geographic smoking trend analysis
- Lifestyle and BMI comparisons
- Behavioral trend dashboards

---

# Project Structure

```text
├── data/
├── sql/
├── dashboards/
├── screenshots/
├── report/
└── README.md
