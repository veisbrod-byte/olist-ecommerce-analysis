# Brazilian E-commerce Data Analysis | Olist
[Open the analysis notebook](./olist_eda.ipynb)

## Project Overview

This project explores the Brazilian e-commerce marketplace Olist using Python and exploratory data analysis (EDA). The analysis focuses on order dynamics, product sales, delivery performance, regional differences, and customer satisfaction.

## Business Objectives

- Identify patterns in customer purchasing activity.
- Analyze product sales and category performance.
- Evaluate delivery efficiency and reliability.
- Identify regions with poor delivery performance.
- Explore the relationship between delivery performance and customer satisfaction.

## Dataset

The project uses the publicly available [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

The dataset contains information about orders, customers, products, sellers, payments, delivery timestamps, and customer reviews.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Kaggle

## Analysis Overview

- Data exploration, cleaning, and validation
- Order dynamics and purchasing patterns
- Product category and sales concentration analysis
- Delivery performance analysis
- Regional delivery performance and delivery stage decomposition
- Customer review analysis

## Key Findings

- **93.2% of delivered orders arrived on time.**
- Rio de Janeiro (RJ) has a late delivery rate of **12.1%**, highlighting regional differences in delivery reliability.
- RJ demonstrates higher transit time variability than states with comparable average transit times, with a P95 of **33.9 days**.
- **17 product categories account for approximately 80% of product sales value.**
- **62.4% of reviews for late deliveries had a score of 1 or 2, compared with 9.3% for on-time deliveries.**

## Business Recommendations

- Prioritize improvements in delivery reliability in RJ.
- Investigate the factors contributing to exceptionally long transit times.
- Monitor delivery time variability and upper percentiles alongside average delivery times.
- Consider sales concentration when planning product assortment and commercial activities.
- Monitor delivery performance alongside customer satisfaction metrics.

## Data Quality & Limitations

- Orders with missing or negative delivery stage durations were excluded from the delivery stage analysis (1.44% of records).
- Some orders have multiple reviews; therefore, customer review analysis was conducted at the review level.
- The analysis identifies observed relationships but does not establish causality.
- Product sales value does not represent marketplace revenue.

## Repository Structure

- `olist_eda.ipynb` — exploratory data analysis notebook.
- `images/` — selected visualizations.
- `README.md` — project documentation.

