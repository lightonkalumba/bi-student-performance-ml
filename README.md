# BI Student Performance Analysis

## Overview

This project analyzes the **Walsoft Computer Institute’s Business Intelligence (BI) training program** student dataset. The goal is to explore factors influencing student performance and build a predictive model for Python exam scores.

## Dataset

- **Source:** Walsoft Computer Institute — internal BI program student data
- **Features include:**
  - `Age`, `gender`, `country`, `residence`
  - `entryEXAM` score
  - `prevEducation` level
  - `studyHOURS` logged
  - Final exam scores (`Python`, `Database Systems`)

## Objectives

1. Clean and preprocess the dataset
2. Perform exploratory data analysis (EDA) to identify patterns and trends
3. Build a predictive model for Python exam performance
4. Visualize model performance and provide actionable insights

## Key Insights

- Students with higher **entry exam scores** and **more study hours** tend to perform better
- Gender and country have minor effects compared to study habits
- The predictive model (Linear Regression) explains a significant portion of the variance in Python scores

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/lightonkalumba/bi-student-performance-ml
