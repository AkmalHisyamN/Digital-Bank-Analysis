# Digital-Bank-Analysis

A collection of **data analysis case studies** built on the **Sakumaya** digital banking dataset (NgulikData Dataset Pack, CC BY 4.0). Covering product usage, transaction trends, customer segmentation, credit risk, and executive reporting.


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
| 02 | [**Channel Distribution**](#2-channel-distribution) | Transaction volume, share & average amount per channel, success vs. all transactions & uptime priority |

### **1. Merchant Category Spending**
#### Transaction Frequency
![Total Transaction for Each Category](images/01_total_transaction.png)
* `Transfer` dominates transaction volume: Accounting for 4.103 transactions (41,9%), `transfer` is nearly four times higher than the second place category, indiicating that moving funds between accounts is a core daily activity.
* Groceries and retail sit in the upper-middle tier: `groceries` (1.072 transactions / 10,9%) and `shopping` (1.071 transactions / 10,9%) follow closely behind, reflecting regular spending on everyday essentials and retail.
* Bills, transport, and entertainment form a balanced middle tier: `bills` (791 transactions / 8,1%), `transport` (748 transactions / 7,6%), and `entertainment` (725 transactions / 7,4%) show fairly even volume across routine and leisure needs.
* Health, food delivery, and education have the lowest volume: `health` (444 transctions / 4,5%), `food_delivery` (423 transactions / 4,3%), and `education` (423 transactions / 4,3%) sit at the bottom of the ranking.

### Transaction Value
![Total Value for Each Category](images/01_total_value.png)
* `Transfer` accounts for the vast majority of transaction value: Generating IDR 71.019 billion (87,2%) of total transaction value, `transfer` dwarfs all other categories combined, showing a significantly higher average size than everyday merchant payments.
* `Shopping` (IDR 3.772 billion / 4,6%) and `groceries` (IDR 3.588 billion / 4,4%) rank second and third, together representing 9% of total volume and the bulk of merchant related spending.
* Routine and specialty categories each contributes under 1%: `bills` (IDR 641 million / 0,8%), `transport` (IDR 598 million / 0,7%), `entertainment` (IDR 577 million / 0,7%), `food_delivery` (IDR 431 million / 0,5%), `health` (IDR 431 million / 0,5%) and `education` (IDR 428 million / 0,5%) make up smaller, relatively even shares of total value.

### Highest 3 Category Value
![Highest 3 Category Value](images/01_highest_3_value.png)
* Transfer: Accounts for IDR 67.777 billion, far exceeding `Salary` at IDR 3.241 billion, indicating that general fund transfers drive the bulk of transaction value in this category.
* Shopping: Spending is fairly balanced across major online and apparel merchants, led by `Uniqlo` (IDR 716 million) and `Tokopedia` (IDR 673 million) followed closely by `Blibli` (IDR 641 million), `Shopee` (IDR 628 million), `Lazada` (IDR 611 million), and `Zalora` (IDR 503 million).
* Groceries: `Indomaret` (IDR 678 million) ranks highest, followed by `Lotte Mart` (IDR 619 million), `Hypermart` (IDR 607 million), `Superindo` (IDR 595 million), `Transmart` (IDR 575 million), and `Alfamart` (IDR 515 million), showing steady distribution across convenience and supermarket formats.

### Key Insights & Business Reconmmendations 
- **Core Utility vs. Consumer Spending:** `Transfer` serves as the primary driver of platform activity, accounting for 41,9% of transaction volume and 87,2% of total value. Because this represents fund movement rather than consumer retail spending, separating `transfer` from merchant categories is essential to evaluate true purchasing behavior.
- **High Ticket and High Frequency Transaction:** Excluding `transfer`, **`shopping`** (IDR 3,772B across 1.071 transactions) and **`groceries`** (IDR 3,588B across 1.072 transactions) lead non-transfer activity in both volume and total value, accounting for over half of all merchant spending. Both categories carry significantly higher average ticket size (~IDR 3,3M - 3,5M per transaction) compared to routine categories like `bills`, `transport`, and `entertainment` (~IDR 800K per transaction).
- **Strategic Recommendations:**
  - **Maintain daily transfer habits:** Avoid general transfer fee increases that may drive customers away, instead, keep everyday transfer low-frictions while exploring tiered perks or value-added features for high volume users.
  - **Target `groceries` & `shopping` for promotional ROI:** Focus cashback or minimum-spend voucher campaigns on top performing merchants (`Indomaret`, `Lotte Mart`, `Uniqlo`, `Tokopedia`) to reinforce existing high frequency and high ticket spending habits.
 
### **2. Channel Distribution**
#### Total Transaction
![Total Transaction](images/02_total_trx.png)

#### Transaction Value
![Average_Median](images/02_avg_median.png)
![Percentage_Lost](images/02_fail_pct_value_lost.png)
