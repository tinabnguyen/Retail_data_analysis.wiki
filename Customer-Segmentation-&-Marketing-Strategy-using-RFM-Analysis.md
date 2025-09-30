# Introduction

Customer retention is one of the biggest challenges in retail. Understanding customer purchasing behavior is vital because it allows for specific marketing strategies to be applied depending on the condition of the customer, which will in turn, help increase customer retention.

The goal of this project is to:
* Segment customers using RFM Analysis (Recency, Frequency, Monetary)
* Visualize and understand customer behaviors/patterns
* Recommend targeted marketing strategies to improve customer retention

The dataset used for this project is from Kaggle: https://www.kaggle.com/datasets/bhavikjikadara/retail-transactional-dataset


***

# Data Cleaning

### Dataset
The original dataset had 30 columns, however, only 7 were kept:
* `Customer_ID`
* `Age` 
* `Gender`
* `Date` - latest transaction date
* `Total_Purchases` - total number of purchases
* `Amount` - most recent transaction amount
* `Total_Amount` - cumulative spend

### Cleaning
* `Date` was converted from string data type to datetime data type
* Dropped all rows that had null values
* After cleaning, the dataset is now left with 7 columns and 181,777 entries.

***

# RFM Analysis 
* Recency: How recently a customer has made a purchase
* Frequency: How often a customer makes a purchase
* Monetary value: How much money a customer spends on purchases

### Calculating Recency
Recency is calculated by taking difference between the reference date and the date that the customer last made a purchase. The reference date is the most recent date out of the dataset, because this dataset is not up to date.

### Calculating Frequency and Monetary
Frequency and Monetary didn't have to be calculated since they were already part of the original dataset.
> Frequency is `Total_Purchases`. Monetary is `Total_Amount`

### RFM Scoring Method
* Each metric is scored on a scale from 1 (lowest) to 5 (highest). The higher the score, the better the metric.
> For example, if the recency value is low, then the Recency score is high. If the frequency value is high, then the Frequency score is high. If the monetary value is high, then the Monetary score is high.
* The final RFM score is calculated by summing R + F + M. The range of scores is 3 to 15.

***

# Customer Segmentation
* Using KMeans Clustering with k = 4, customers were grouped into 4 distinct personas: Loyal Customer, Potential Loyalist, At Risk, and Inactive.

| Cluster | Persona | Avg. Recency | Avg. Frequency | Avg. Monetary | Description |
| -------- | -------- | -------- | -------- | -------- | -------- |
| 0 | Inactive | 279 | 6.3 | 1,270 | Used to be active, but hasn't been back in a long time. |
| 1 | At Risk | 183 | 2.1 | 456 | Spending is low and hasn't shopped in a while. |
| 2 | Loyal Customer | 174 | 8.7 | 3,237 | High spenders, shops frequently and recently. |
| 3 | Potential Loyalist | 72 | 6.0 | 1,204 | Recently active. |


***

# Dashboard Visualization and Insights

![Tableau Dashboard](https://github.com/tinabnguyen/Retail_data_analysis/blob/main/Retail_Tableau.png)

### Insights - Personas

Loyal Customer:
* Smallest group but have the highest contribution to revenue.
* Highly frequent and high spending shopper.

Potential Loyalists
* Recently active, could grow into Loyal Customers.
* Increasing frequency and spending.
* Metrics are reaching what Inactive customers have, because Inactive Customers used to be Loyal.

Inactive
* Used to be valuable, need reactivation.
* Decreasing trend for frequency and spending.

At Risk
* Lowest spend and frequency, costly to retain.

### Demographics 
* 18-24 age group contribute to the most revenue, then age group 25-34.
* 18-24 age group have the highest number of Loyal Customers but also the highest number of Inactive customers.
* There are more male customers that are Loyal Customers and Potential Loyalists.


***


# Marketing Strategy Recommendations

| Persona | KPI Focus | Marketing Strategy |
| --------| --------- | ------------------ |
| Loyal Customer | Loyalty & Upsell | VIP perks, early access, referral rewards, cross-sell bundles |
| Potential Loyalist | Frequency | Personalized offers, loyalty point multipliers, exclusive promos | 
| Inactive | Recency | Win-back campaigns, seasonal discounts, reminders about past purchases | 
| At Risk | ROI Evaluation | Low-cost discounts, surveys, or reallocate spend elsewhere |

> Focus investment on Loyal and Potential Loyalists (highest ROI). Re-engage Inactive customers with win-back campaigns. Minimize spend on At Risk customers where ROI is low.


***
# Future Improvements
* Churn Prediction Model - ranked list of customers with churn risk so that win-back campaigns can be used on the top x%.
* Customer Lifetime Value Forecasting - estimate future value of a customer in order to know how much recourses to spend on retaining them.
