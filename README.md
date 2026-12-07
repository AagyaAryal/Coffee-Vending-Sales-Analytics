# Brewing Insights: Coffee Vending Sales Analytics

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AagyaAryal/Coffee-Vending-Sales-Analytics/blob/master/Coffeeshopanalysis_final%20%281%29.ipynb)

## Project Overview

This project analyzes coffee vending machine transactions to understand sales patterns, product demand, repeat purchasing behavior, and demand predictability.

Using Python, exploratory data analysis, statistical analysis, and predictive modeling, the project transforms transactional data into actionable business insights that support inventory planning, product selection, and operational decision-making.

## Project Objectives

- Identify hourly, daily, weekly, and monthly sales patterns.
- Analyze seasonal variations in product demand.
- Identify best-selling and least-selling products.
- Investigate repeat customer purchasing behavior.
- Evaluate predictive models for daily sales demand.
- Develop data-driven recommendations for vending machine operations.

## Technologies and Tools

- Python
- Pandas
- NumPy
- Data Visualization
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Predictive Modeling
- Google Colab
- Jupyter Notebook

## Dataset

The project uses the Coffee Sales dataset available on Kaggle, containing transaction-level information from a coffee vending machine.

The analysis incorporates:

- Transaction dates and times
- Product names
- Transaction amounts
- Payment methods
- Anonymized customer card identifiers

## Methodology

### 1. Data Preprocessing

- Data cleaning and validation
- Date and time conversion
- Feature engineering
- Transaction categorization
- Customer identification using anonymized card identifiers

### 2. Exploratory Data Analysis

Sales data was analyzed across multiple dimensions to identify:

- Peak purchasing hours
- Weekly and monthly sales trends
- Product popularity
- Seasonal demand variations
- Customer purchasing patterns

### 3. Customer Behavior Analysis

Anonymized card identifiers were used to distinguish repeat customers from one-time customers and evaluate their contribution to overall card-based sales.

### 4. Predictive Modeling

Daily sales forecasting approaches were evaluated to determine whether calendar-based features and historical sales patterns could improve demand predictions.

Model performance was assessed using Mean Absolute Error (MAE) and compared against baseline predictions.

## Key Findings

| Metric | Result |
|---|---:|
| Unique customer card identifiers | 1,316 |
| Repeat customers | 545 |
| Repeat customer percentage | 41.4% |
| Repeat customer share of card-based sales | Approximately 78% |
| Cash transactions | 89 |
| Peak purchasing hour | 10 AM |

### Sales Patterns

- Sales activity peaks around 10 AM, highlighting the importance of morning product availability.
- Product demand varies across different periods of the year.
- Chocolate-based product demand increases during the colder months, particularly from October through February.

### Customer Purchasing Behavior

- Repeat customers represent approximately 41.4% of unique card identifiers.
- Repeat customers contribute approximately 78% of card-based sales.
- Customer retention plays an important role in maintaining consistent sales.

### Demand Forecasting

- Weekday-based predictions provided limited improvement over the baseline model.
- Recent historical sales patterns were more informative for demand forecasting than weekday information alone.

## Practical Business Applications

The analytical findings provide actionable recommendations for vending machine operators:

- **Inventory Planning:** Ensure sufficient product availability before the 10 AM purchasing peak.
- **Seasonal Demand Management:** Increase the availability of chocolate-based products during colder months.
- **Customer Retention:** Develop strategies that encourage repeat purchases.
- **Product Optimization:** Adjust product availability according to observed purchasing preferences.
- **Demand Forecasting:** Incorporate recent historical sales into inventory and replenishment decisions.
- **Operational Efficiency:** Use observed sales patterns to reduce stock shortages and unnecessary inventory.

## Skills Demonstrated

- Python Programming
- Data Cleaning and Validation
- Feature Engineering
- Exploratory Data Analysis
- Data Visualization
- Time-Based Sales Analysis
- Customer Behavior Analysis
- Predictive Modeling
- Model Performance Evaluation
- Business Intelligence
- Data-Driven Decision-Making

## Limitations

- The dataset represents transactions from a specific vending machine, limiting generalizability.
- Cash transactions cannot be reliably associated with individual customers.
- Card identifiers serve as proxies for customers rather than verified individual identities.
- External factors such as weather, holidays, and promotional campaigns are not explicitly incorporated into the analysis.

## Future Improvements

- Incorporate weather and holiday information into demand forecasting.
- Explore advanced time-series forecasting models.
- Analyze customer purchasing frequency and product preferences.
- Develop an interactive business intelligence dashboard.
- Extend the analysis to multiple vending machine locations.
- Explore automated inventory replenishment recommendations.

## Conclusion

This project demonstrates how transactional data can be transformed into meaningful business insights through Python-based analytics and predictive modeling.

The findings highlight the importance of understanding temporal sales patterns, seasonal product demand, repeat purchasing behavior, and recent historical sales when making operational decisions.

The project illustrates the practical application of data science in improving retail operations and supporting evidence-based business strategies.

## Dataset Reference

Isaienkov, Y. (2024). *Coffee sales* (Version 21). Kaggle.

## Project Contributors

- Agya Aryal
- Kareena Goyal
- Emily Zhu

## Academic Information

**Kennesaw State University**  
Master of Science in Data Science and Analytics  
DS 7140 — Programming for Data Science  
Fall 2026

## Author's Contributions

Agya Aryal contributed to the collaborative project, including the interpretation of analytical findings, development of practical business recommendations, and preparation of project conclusions and documentation.
