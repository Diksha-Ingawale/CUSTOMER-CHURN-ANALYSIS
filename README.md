# Customer Churn Analysis

## Project Overview

This project explores customer churn patterns using the Telco Customer
Churn dataset. The goal is to understand which customer groups and
service-related factors are associated with customers leaving the
company.

I used Python to perform Exploratory Data Analysis (EDA), compare churn
rates across customer groups, and identify patterns that may help a
business improve customer retention.

## Dataset

-   **Records:** 7,043 customers
-   **Columns:** 21
-   **Target column:** `Churn`
-   **Main information:** Customer demographics, tenure, subscribed
    services, contract type, payment method, monthly charges, total
    charges, and churn status.

The dataset file used in the notebook is named `Customer Churn.csv`.

## Tools and Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Jupyter Notebook

## Project Workflow

1.  Imported the required Python libraries.
2.  Loaded and inspected the dataset.
3.  Checked data types, missing values, duplicate records, and summary
    statistics.
4.  Performed Exploratory Data Analysis (EDA) using charts and
    visualizations.
5.  Compared churn percentages across contract types, senior-citizen
    groups, and payment methods.
6.  Compared monthly charges for customers who stayed and customers who
    churned.
7.  Summarized key findings and prepared business recommendations.

## Key Findings

-   Approximately **26.54%** of customers in the dataset have churned.
-   Month-to-month contract customers have the highest churn rate
    (**42.71%**), while two-year contract customers have the lowest
    (**2.83%**).
-   Senior citizens have a higher churn rate (**41.68%**) than
    non-senior citizens (**23.61%**).
-   Customers using electronic checks have the highest churn rate
    (**45.29%**) among the payment methods examined.
-   The tenure analysis suggests that newer customers are an important
    group to consider in retention efforts.
-   Monthly charges were compared between customers who stayed and those
    who churned to explore possible differences.

These findings show associations in this dataset. They do not prove that
any single factor causes customer churn.

## Business Recommendations

1.  **Support New Customers:** Provide proper guidance and support to
    new customers to build trust and improve their experience.
2.  **Promote Long-Term Contracts:** Encourage customers to choose
    one-year or two-year contracts by offering attractive discounts and
    benefits.
3.  **Improve Payment Experience:** Make payment processes easier and
    encourage customers to use convenient payment methods, especially
    those with lower churn rates.
4.  **Provide Better Support for Senior Citizens:** Offer helpful
    customer support and simple billing information to improve their
    experience.
5.  **Improve Customer Value:** Review monthly charges and provide
    suitable offers or discounts to improve customer satisfaction.
6.  **Monitor Customer Churn:** Regularly check churn rates to identify
    customers who may leave and take steps to retain them.

## Repository Structure

``` text
Customer-Churn-Analysis/
│
├── Customer_Churn_Analysis.ipynb
├── Customer Churn.csv
└── README.md
```

## How to Run the Project

1.  Clone or download this repository.

2.  Make sure Python and Jupyter Notebook are installed.

3.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn jupyter
    ```

4.  Keep `Customer Churn.csv` in the same folder as the notebook, or
    update the file path in the loading cell.

5.  Open and run `Customer_Churn_Analysis.ipynb` in Jupyter Notebook.

## Conclusion

This project helped me practice using Python for Exploratory Data
Analysis, data visualization, and identifying patterns in customer
churn. It also helped me understand how data insights can support
business decisions and customer-retention strategies.

## Author

**Diksha Ingawale**

-   GitHub: https://github.com/Diksha-Ingawale
