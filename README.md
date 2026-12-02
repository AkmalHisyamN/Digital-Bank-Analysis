# Digital-Bank-Analysis

A collection of **9 data analysis case studies** built on the **Sakumaya** digital banking dataset (NgulikData Dataset Pack, CC BY 4.0), covering product usage, transaction trends, customer segmentation, credit risk, and executive reporting.

## Tech Stack 
* **Language:** Python 3
* **Data Manipulation & Analysis:** `pandas`, `numpy`
* **Data Visualitzation:** `matplotlib`

## Dataset 
* **Dataset Name:** `Sakumaya: Bank Digital (FinTech)`
* **Source :** [NgulikData](https://ngulikdata.com/datasets)

## Case Studies Overview 
| # | Case Study | Core Focus |
| :--- | :---- | :--- |
| 01 | [**Merchant Category Spending**](#1-merchant-category-spending) | Transaction count & `amount_idr` (`status == 'success'`), top categories & promo recommendation |
| 02 |  |  |
| 03 |  |  |
| 04 |  |  |
| 05 |  |  |
| 06 |  |  |
| 07 |  |  |
| 08 |  |  |
| 09 |  |  |

### **1. Merchant Category Spending**
#### Transaction Frequency
![Total Transaction for Each Category](images/total_transaction.png)
* `Transfer` dominates transaction volume: Accounting for 4.103 transactions (41,9%), `transfer` is nearly four times higher than the second place category, indiicating that moving funds between accounts is a core daily activity.
* Groceries and retail sit in the upper-middle tier: `groceries` (1.072 transactions / 10,9%) and `shopping` (1.071 transactions / 10,9%) follow closely behind, reflecting regular spending on everyday essentials and retail.
* Bills, transport, and entertainment form a balanced middle tier: `bills` (791 transactions / 8,1%), `transport` (748 transactions / 7,6%), and `entertainment` (725 transactions / 7,4%) show fairly even volume across routine and leisure needs.
* Health, food delivery, and education have the lowest volume: `health` (444 transctions / 4,5%), `food_delivery` (423 transactions / 4,3%), and `education` (423 transactions / 4,3%) sit at the bottom of the ranking.

### Transaction Value
![Total Value for Each Category](images/total_value.png)
