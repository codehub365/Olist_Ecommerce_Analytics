
# 🛒 E-Commerce Order Fulfillment & Customer Experience Optimization (2017–2018)

![Executive Overview](Images/Executive%20Overview.png)

## 📌 Project Summary

This project focuses on analyzing the historical e-commerce data of Olist, a Brazilian e-commerce platform. I wanted to understand how the business performed in terms of order fulfillment, delivery reliability, freight charges, customer satisfaction, and seller performance.

The goal of this project is to identify operational issues and provide practical recommendations that can help improve business performance and customer experience.

## 🎯 Problem Statement

As the business receives more orders, maintaining reliable deliveries and good customer service can become more challenging.

This project focuses on four main business concerns:

- Increasing delivery delays
- Higher freight charges
- Declining customer satisfaction
- Inconsistent seller performance

Through data analysis, I aim to identify which areas the Operations and Logistics Management team should prioritize.

## 📂 Dataset Overview

The dataset was obtained from Kaggle and consists of nine related CSV files containing information about orders, customers, products, sellers, payments, customer reviews, product categories, and geolocation.

| Project Details | Description |
|---|---|
| Industry | E-Commerce & Logistics |
| Department | Operations & Logistics Management |
| Total Orders Analyzed | 99,092 |
| Analysis Period | January 2017 – August 2018 |
| Baseline Period | January – August 2017 |
| Comparison Period | January – August 2018 |
| Proposed Action Plan | September – December 2018 |

I selected the same eight months of 2017 and 2018 to ensure a fair and consistent comparison of business performance.

🔗 **Dataset Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

### 🛠️ Tools Used

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=for-the-badge&logo=dbeaver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## ⚙️ Methodology

### SQL (PostgreSQL & DBeaver)

I used SQL to understand, clean, and analyze the dataset before creating the Power BI dashboard.

| Process | Description |
|---|---|
| Data Profiling | Checked the structure, record counts, and contents of each table. |
| Data Quality Validation | Identified missing values, duplicates, and invalid records. |
| Data Cleaning | Removed duplicate geolocation records, standardized formats, and handled missing and invalid values. |
| Post-Cleaning Validation | Checked the cleaned data for accuracy and consistency. |
| Exploratory Data Analysis | Explored historical trends and business performance. |
| Business Analysis | Compared the two periods and investigated specific business concerns. |
| Dashboard Data Preparation | Created analytical tables for Power BI. |
| Dashboard Data Enhancement | Added fields needed for detailed delivery and freight analysis. |

I organized the database into three schemas to keep the original data separate from the cleaned and prepared data.

- `raw_data` — Original imported datasets
- `cleaned_data` — Cleaned and standardized datasets
- `analytics_data` — Prepared tables for analysis and visualization

### Power BI

I connected the prepared SQL tables to Power BI, established table relationships, and performed additional transformations using Power Query.

I developed five interactive dashboard pages, each focusing on a specific business concern. Key dashboard figures were also checked against the SQL query results.

## 📊 Key Analysis & Visualization

### 1. Executive Overview

![Executive Overview](Images/Executive%20Overview.png)

This page provides an overall view of the business, including order volume, delivery performance, freight charges, and customer reviews.

Order volume increased by **135.07%** between January–August 2017 and January–August 2018. However, the late delivery rate increased from **3.50% to 7.73%**, while the average customer review score decreased from **4.14 to 4.09**.

Although the business received more orders, delivery reliability and customer satisfaction still needed improvement.

---

### 2. Order Fulfillment & Delivery

![Order Fulfillment and Delivery](Images/Delivery.png)

This page focuses on delivery performance, delay severity, and customer locations with delivery issues.

February and March 2018 recorded a combined **2,254 late orders**, accounting for **55.27%** of all late deliveries from January to August 2018.

These two months stood out in the analysis and showed the need for better delivery planning and further investigation into recurring delays.

---

### 3. Freight & Logistics Analysis

![Freight and Logistics Analysis](Images/Freight.png)

This page examines freight charges based on product weight, shipping routes, customer states, and monthly trends.

The average freight charge per delivered order increased from **R$21.79 to R$23.37**.

Shipments between different states also had a higher average freight charge per item (**R$24.83**) compared to shipments within the same state (**R$13.44**).

Reviewing existing shipping arrangements may help the business manage freight charges more effectively.

---

### 4. Customer Experience

![Customer Experience](Images/Customers.png)

This page explores customer reviews and how customer satisfaction is related to delivery performance.

Customers who received their orders on time gave an average review score of **4.30**, compared to **2.24** for customers with late deliveries.

The negative review rate was also higher for late deliveries at **62.94%**, compared to **9.28%** for on-time deliveries.

These results show a strong relationship between delivery reliability and customer satisfaction.

---

### 5. Seller Performance

![Seller Performance](Images/Sellers.png)

This page evaluates sellers based on delivered orders, delivery reliability, and customer review scores.

Among sellers with at least 100 valid deliveries, the highest late delivery rate reached **19.05%**.

I included a seller performance scorecard to help management identify sellers who may need additional monitoring, support, and corrective actions.

## 💡 Recommendations

Based on the results of my analysis, I recommend the following actions:

### 📦 Improve Delivery Reliability

- Monitor orders that are at risk of being delivered late.
- Improve delivery planning during periods with high order volumes.
- Give additional attention to locations with recurring delivery delays.

### 🚚 Manage Freight Charges

- Review existing shipping arrangements.
- Evaluate freight charges for interstate shipments.
- Explore more efficient shipping and fulfillment options.

### ⭐ Improve Customer Experience

- Notify customers in advance about possible delivery delays.
- Provide additional support to customers with delayed orders.
- Regularly monitor negative customer feedback.

### 🏪 Strengthen Seller Performance

- Use seller performance scorecards to monitor delivery reliability.
- Conduct regular seller performance reviews.
- Work with underperforming sellers to address recurring issues.

### 🎯 Proposed KPI Targets

To measure potential improvements, I proposed the following targets for September–December 2018.

| Key Performance Indicator | Jan–Aug 2018 | Proposed Target |
|---|---:|---:|
| On-Time Delivery Rate | 92.27% | 96.00% |
| Late Delivery Rate | 7.73% | 4.00% |
| Average Freight per Delivered Order | R$23.37 | R$22.00 |
| Average Customer Review Score | 4.09 | 4.20 |
| Negative Review Rate | 14.76% | 12.00% |

### 📅 Proposed Action Plan

| Timeline | Recommended Action |
|---|---|
| September 2018 | Identify high-risk sellers, locations, and delivery periods. |
| October 2018 | Implement corrective actions and review shipping arrangements. |
| November 2018 | Prepare for peak demand and closely monitor delivery performance. |
| December 2018 | Evaluate performance against the proposed targets. |

### 📋 Performance Monitoring

| Performance Area | Responsible Team | Frequency |
|---|---|---|
| Delivery Reliability | Logistics Operations | Weekly |
| Freight Charges | Logistics & Finance | Monthly |
| Customer Satisfaction | Customer Experience | Weekly |
| Seller Performance | Seller Management | Monthly |

Regular monitoring can help management determine whether the recommended actions are improving business performance or need further adjustments.

## 📝 Project Notes

- This project is a historical case study completed for learning and portfolio purposes.
- The Executive Overview covers January 2017 to August 2018, while the remaining dashboard pages focus on January to August 2018.
- The proposed KPI targets are recommendations, not actual achieved results.
- Freight values represent recorded freight charges, not actual carrier operating costs.
- The analysis identifies patterns and relationships but does not establish their exact causes.
- Some state-level dashboard rankings include states with relatively few orders.

## 👩‍💻 About the Author

**Trisha Mae C. Agbayani**

Aspiring Junior Data Analyst

I worked on this project to improve my SQL and Power BI skills while learning how businesses use data to identify problems, understand their performance, and make better decisions. It also helped me gain a better understanding of how data analysis can be applied to real-world business situations.
