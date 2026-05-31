# Association Rules Recommender System

A market basket recommendation system built using the Apriori algorithm and association rule mining on retail transaction data.

## Overview

This project demonstrates how association rule mining can be used to generate product recommendations based on customer purchasing behavior. Using the Online Retail II dataset, I identify products that are frequently purchased together and use these patterns to recommend additional items that may be relevant to a customer.

Unlike collaborative filtering approaches, association rules do not require user profiles or historical user preferences. Recommendations are generated directly from transactional co-occurrence patterns, making this approach useful in cold-start scenarios and anonymous shopping sessions.

---

## Dataset

**Online Retail II Dataset**

Source: UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/502/online+retail+ii

The dataset contains approximately 500,000 online retail transactions collected between 2009 and 2011.

### Features

* Invoice Number
* Product Code
* Product Description
* Quantity
* Invoice Date
* Unit Price
* Customer ID
* Country

---

## Data Preparation

The following preprocessing steps were applied:

* Removed cancelled invoices
* Removed rows with missing Customer IDs
* Removed transactions with non-positive quantities
* Removed transactions with non-positive prices
* Filtered transactions to the United Kingdom
* Grouped products into transaction baskets by invoice
* Removed baskets containing fewer than two items

### Final Dataset

| Metric              | Value  |
| ------------------- | ------ |
| Transactions        | 16,080 |
| Products            | 4,415  |
| Customers           | 3,969  |
| Average Basket Size | 21.06  |

---

## Methodology

### 1. Exploratory Data Analysis

The dataset was explored to understand:

* Transaction volume
* Product frequency
* Basket size distribution
* Most frequently purchased products

### 2. Transaction Encoding

Transaction baskets were converted into a binary item-basket matrix using:

* TransactionEncoder
* Pandas DataFrames

### 3. Frequent Itemset Mining

The Apriori algorithm was applied with:

* Minimum Support = 0.02

Results:

* Frequent Itemsets Found: 250

### 4. Association Rule Generation

Association rules were generated using:

* Minimum Confidence = 0.50

Results:

* Association Rules Generated: 16

Rules were ranked using Lift to identify the strongest product relationships.

---

## Example Rules

| Antecedent                        | Consequent                 | Lift  |
| --------------------------------- | -------------------------- | ----- |
| TOILET METAL SIGN                 | BATHROOM METAL SIGN        | 23.42 |
| WOODEN PICTURE FRAME WHITE FINISH | WOODEN FRAME ANTIQUE WHITE | 11.32 |
| HEART OF WICKER SMALL             | HEART OF WICKER LARGE      | 9.36  |

These rules indicate strong purchasing relationships between complementary products.

---

## Recommendation Engine

The recommendation engine:

* Accepts products currently in a shopping cart
* Finds matching association rules
* Excludes products already present in the cart
* Ranks recommendations by lift and confidence

### Example

Input:

```python
['TOILET METAL SIGN']
```

Output:

```text
BATHROOM METAL SIGN
```

---

## Evaluation

### Hit Rate@5

A hold-out evaluation was performed on a random sample of 200 transactions.

Result:

```text
0.02
```

### Coverage

Coverage measures the percentage of products that can be recommended by the rule set.

Result:

```text
0.34%
```

### Parameter Sensitivity Analysis

| Min Support | Frequent Itemsets | Rules |
| ----------- | ----------------- | ----- |
| 0.01        | 984               | 217   |
| 0.02        | 250               | 16    |
| 0.05        | 23                | 0     |

The results show the trade-off between recommendation coverage and computational complexity. Lower support thresholds generate more rules but may introduce weaker associations.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Mlxtend
* Jupyter Notebook

---

## Key Learnings

This project provided practical experience with:

* Market Basket Analysis
* Association Rule Mining
* Apriori Algorithm
* Recommendation Systems
* Evaluation Metrics
* Business Interpretation of Customer Behavior

It also highlighted the strengths and limitations of rule-based recommendation systems compared with collaborative filtering approaches.

---

## Future Improvements

Potential extensions include:

* FP-Growth implementation for faster frequent itemset mining
* Time-aware association rules using invoice dates
* Hybrid recommendation systems combining association rules and collaborative filtering
* Interactive recommendation API deployment



---

## Author

**Davidson Uzowuru**

