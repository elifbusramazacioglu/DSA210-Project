# The Cost of Going Outside - DSA210 Project

## Project Overview

In this project, I will analyze the correlation between daily temperature, my step count, and my personal spending habits. By combining my personal health and financial data with temperature data, I aim to understand whether I spend more money on days when I walk more and whether temperature is associated with my spending behavior.

I will also explore the relationship between temperature and physical activity. Since I have lived in different countries and traveled frequently during the selected period, I would like to investigate how my spending and activity patterns differ across different locations.

The project will cover the period from December 1, 2025, to October 31, 2026.

---
## Motivation

This project interests me because I am trying to manage my spending habits better. Through this research, I hope to understand how my daily activities and weather conditions relate to my spending behavior.

1. **Personal Interest:** I am curious about whether I spend more money on days when I walk more and whether temperature is related to my spending habits.

2. **Travel and Lifestyle:** Since I have lived in different countries and traveled frequently, I want to explore how my daily activity and spending patterns differ across locations.

3. **Data Analysis Skills:** I want to improve my data analysis skills by combining different datasets and applying the methods we have learned in class to real-life data.

4. **Financial Awareness:** I hope that the findings of this project will help me make more informed financial decisions in the future.

---

## Research Question

How are daily temperature and step count associated with my personal spending behavior?

---

## Hypotheses

### 1. Step Count and Personal Spending

- H0: There is no positive correlation between my daily step count and daily spending.
- H1: There is a significant positive correlation between my daily step count and daily spending.

### 2. Temperature and Personal Spending

- H0: There is no correlation between daily temperature and my daily spending.
- H1: There is a correlation between daily temperature and my daily spending.

### 3. Temperature and Step Count

- H0: There is no correlation between daily temperature and my daily step count.
- H1: There is a correlation between daily temperature and my daily step count.

---

## Dataset

The project will combine three types of data covering the period from December 1, 2025, to October 31, 2026.

### 1. Physical Activity Data (Apple Health)

My personal physical activity data was exported from the Apple Health application. The original XML file was converted into CSV format to obtain my daily step counts.

- Date
- Daily Step Count

### 2. Financial Data (Credit Card and Revolut)

My personal financial data consists of credit card statements and transaction records from my Revolut account. I mainly used my credit card while living in Türkiye and my Revolut account during my Erasmus period in Europe.

Both datasets will be combined to analyze my spending habits throughout the selected period.

- Transaction Date
- Transaction Description
- Transaction Amount
- Currency

During data preprocessing, different currencies will be converted into a common currency, and the following variables will be calculated:

- Daily Total Spending
- Daily Transaction Count

### 3. Temperature Data

Daily average temperature data will be collected according to the dates and cities where I was located during the selected period.
- Date
- City
- Country
- Daily Average Temperature (°C)

All datasets will be cleaned and merged based on their dates to create a daily dataset for the analysis.

