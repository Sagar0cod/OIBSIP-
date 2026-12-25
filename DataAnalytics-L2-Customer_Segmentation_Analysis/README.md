# Customer Segmentation Analysis using K-Means Clustering

## Project Overview
This project focuses on segmenting an e-commerce company's customers into different groups based on their purchasing behaviour using the K-Means Clustering algorithm.

The main objective is to understand customer behaviour and identify different customer groups to help businesses create better targeted marketing strategies.

## Objective
- Analyze customer purchasing behaviour.
- Perform RFM (Recency, Frequency, Monetary) analysis.
- Apply K-Means clustering to segment customers.
- Identify different customer groups.
- Suggest marketing strategies for each customer segment.

## Dataset Information
- **Dataset Name:** Global E-commerce Sales
- **Total Records:** 2,000
- **Total Columns:** 15
- **Unique Customers:** 1,534
- **Missing Values:** 0
- **Duplicate Records:** 0

### Important Dataset Columns
- Order_ID
- Order_Date
- Customer_Name
- Customer_Segment
- Country
- Region
- Product_Category
- Product_Name
- Quantity
- Unit_Price
- Discount_Percent
- Total_Sales
- Shipping_Cost
- Profit
- Payment_Method

## Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Inspection
- Loaded the dataset using Pandas.
- Checked dataset shape and structure.
- Checked missing values and duplicate records.
- Inspected data types.

### 2. Descriptive Statistics
Calculated customer-level:
- Average Purchase Value
- Purchase Frequency
- Total Customer Spending

### 3. Feature Selection – RFM Analysis

Used three important behavioural features:

- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Total number of orders placed by the customer.
- **Monetary:** Total amount spent by the customer.

### 4. Data Standardisation
Applied StandardScaler to standardise the selected RFM features before clustering.

### 5. K-Means Clustering
- Applied the K-Means clustering algorithm.
- Used the Elbow Method to determine the suitable number of clusters.
- Selected 4 clusters for customer segmentation.

### 6. Data Visualisation
Created scatter plots to visualise customer groups:
- Recency vs Monetary
- Frequency vs Monetary

### 7. Cluster Profiling
Calculated the average Recency, Frequency and Monetary values for each customer cluster.

### 8. Customer Count Analysis
Created a bar chart to compare the number of customers in each cluster.

## Cluster Analysis Results

| Cluster | Customers | Customer Type |
|---|---:|---|
| Cluster 0 | 570 | Recent Customers |
| Cluster 1 | 545 | Inactive Customers |
| Cluster 2 | 341 | Regular Customers |
| Cluster 3 | 78 | High Spending Customers |

## Key Insights
- Cluster 0 contains the highest number of customers.
- Cluster 1 represents customers with a longer time since their last purchase.
- Cluster 2 represents customers with higher purchase frequency.
- Cluster 3 contains high-spending customers with the highest average monetary value.

## Marketing Recommendations

**1. Recent Customers:** Provide discount coupons and promotional offers to encourage repeat purchases.

**2. Inactive Customers:** Send reminder emails and special offers to bring inactive customers back.

**3. Regular Customers:** Introduce loyalty points and membership benefits to encourage repeat purchases.

**4. High Spending Customers:** Provide exclusive discounts, premium services and special rewards to maintain customer loyalty.

## Conclusion
Customer Segmentation Analysis helps businesses understand different types of customers based on their purchasing behaviour.

Using RFM analysis and K-Means clustering, customers were divided into four different groups. The results can help businesses improve customer retention, create targeted marketing campaigns and increase customer satisfaction.

## Author
Sagar

**Project:** OASIS INFOBYTE – Data Analytics Internship  
**Task 2:** Customer Segmentation Analysis