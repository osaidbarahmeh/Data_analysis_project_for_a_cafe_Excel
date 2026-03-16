# Data Storytelling for Cafe Sales Analysis

## Introduction
In today’s business environment, decisions are no longer based solely on intuition; data has become a key source for understanding customer behavior and improving performance. This analysis aims to explore sales data from a cafe to identify patterns that influence customer behavior, such as the most popular products, preferred payment methods, and in-store vs. takeaway orders. By cleaning, analyzing, and visualizing the data using data analysis tools, numbers can be transformed into actionable insights to enhance customer experience and improve operational efficiency.

The project focuses on analyzing cafe sales data to understand customer behavior and uncover patterns affecting sales. The analysis was conducted using Microsoft Excel, involving data cleaning, exploratory data analysis (EDA), and building an interactive dashboard for clear presentation of results.

---

## Data Collection
The dataset was obtained from [Kaggle](https://www.kaggle.com/) and contains customer order information for in-store purchases. The dataset includes the following columns:

- `Order ID`
- `Item`
- `Quantity`
- `Price per Unit`
- `Total Spent`
- `Location`
- `Payment Method`
- `Order Date`

---

## Data Cleaning
Upon inspecting the data, several missing values were detected across multiple columns. The following steps were taken to address this issue:

1. **Reference Table for Items and Prices**: Created a lookup table linking items to their prices to fill missing values in the `Item` and `Price` columns.
2. **Mode Imputation**: Filled missing categorical values such as `Location` and `Payment Method` with the most frequent value.
3. **Mean Imputation**: Filled missing numeric values such as `Quantity` with the mean.
4. **Removing Incomplete Rows**: Deleted rows with incomplete data if they represented less than 5% of the dataset.

---

## Exploratory Data Analysis (EDA)
After cleaning the data, an exploratory analysis was conducted to uncover patterns and answer the following questions:

- Which products are the best sellers?
- What are the customers’ preferred payment methods?
- How do sales change across different months of the year?
- Do customers prefer in-store dining or takeaway orders?

---

## Data Visualization
Pivot Tables were used to calculate analytical metrics, followed by creating visualizations within an interactive dashboard. **Slicers** were implemented to filter data by month or specific time periods, enabling dynamic exploration of sales patterns.
![Cafe Dashboard](exceldashboard.png)
---

## Key Findings
The analysis revealed several important patterns:

- Some products clearly outperform others in terms of sales.
- A large portion of customers prefer electronic payments.
- Sales vary slightly across different months.
- Takeaway orders account for a significant portion of total sales.

---

## Recommendations
Based on the findings, the following recommendations are suggested:

1. Focus on maintaining stock for the best-selling products consistently.
2. Enhance electronic payment options to improve the customer experience.
3. Optimize preparation speed for takeaway orders due to high demand.
4. Introduce seasonal promotions during periods with lower sales.

---

## Data Source
The dataset was obtained from [Kaggle](https://www.kaggle.com/) and contains details of customer orders made within the cafe, including order ID, items purchased, quantity, price, payment method, location, and order date.
