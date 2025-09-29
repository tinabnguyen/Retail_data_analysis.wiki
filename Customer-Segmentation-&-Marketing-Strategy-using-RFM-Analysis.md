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

