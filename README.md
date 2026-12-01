# Telecommunications Customer Segmentation Using Machine Learning

## Project Overview

This project was completed as part of the **GCI World Final Assignment (Matsuo-Iwasawa Laboratory, The University of Tokyo)**.

The project explores how machine learning can support customer segmentation and business decision-making in the telecommunications industry. Using historical customer account, billing and usage data from approximately 100,000 customers, the analysis applies **K-Means clustering** to identify distinct customer groups based on their behavioural and financial characteristics.

The main objective is to understand differences in customer usage patterns, spending behaviour, customer tenure and equipment lifecycle, and investigate how these insights could support more targeted marketing, customer engagement and retention strategies.

## Methodology

The project follows a data analysis and machine learning workflow:

1. **Data Integration:** Combined customer account and usage datasets using customer identifiers.
2. **Exploratory Data Analysis:** Examined dataset structure, missing values, numerical distributions, outliers and correlations.
3. **Data Preprocessing:** Applied median imputation, percentile-based outlier capping and feature standardisation.
4. **Feature Selection:** Selected six numerical features representing revenue, monthly usage, recurring charges, usage changes, customer tenure and equipment age.
5. **Model Development:** Applied K-Means clustering and evaluated different cluster configurations using the Elbow Method and Silhouette Score.
6. **Cluster Interpretation:** Analysed customer characteristics and compared churn rates across the resulting segments.
7. **Business Recommendations:** Developed targeted customer engagement, marketing and retention strategies based on the findings.

## Key Findings

The analysis identified four customer segments:

- **High-value, Growing Users:** Customers with relatively high revenue and increasing usage.
- **Moderate-use Mainstream Customers:** The largest customer segment, characterised by moderate usage and spending.
- **High-value, Declining Users:** Customers with relatively high revenue and usage but substantial declines in usage.
- **Long-tenure, At-risk Customers:** Customers with relatively low usage, older equipment and the highest observed churn rate.

The four-cluster solution achieved a Silhouette Score of **0.2527**, indicating modest separation between customer groups.

The analysis also identified a churn rate of **54.74%** in the fourth segment, highlighting an opportunity for further investigation and targeted customer retention initiatives.

## Technologies and Tools

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab
- K-Means Clustering
- Principal Component Analysis (PCA)

## Business Implications

Based on the segmentation results, the project proposes different strategies for each customer group, including loyalty programmes, personalised service packages, proactive customer engagement and targeted retention initiatives.

A hypothetical scenario analysis further explored the potential impact of reducing churn within the highest-risk segment. These scenarios are illustrative estimates rather than measured campaign outcomes.

## Limitations

The clustering results indicate some overlap between customer groups. Furthermore, the observed relationships between customer characteristics and churn do not establish causality. Additional validation and pilot retention campaigns would be necessary to evaluate the effectiveness of the proposed business strategies.

## Project Context

**Programme:** GCI World – September Cohort  
**Institution:** Matsuo-Iwasawa Laboratory, The University of Tokyo  
**Project:** Final Assignment  
**Approach:** Unsupervised Machine Learning and Business Analytics

P.S. Dataset availability: The original datasets were provided as part of the GCI World September 2026 programme. They are not included in this repository. Please refer to the programme's official materials for information about dataset access.
