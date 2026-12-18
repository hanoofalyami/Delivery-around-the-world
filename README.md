# 🍔 Global Food Delivery Market Analytics Dashboard (2026)

An interactive 3-page Power BI dashboard analyzing **8,000 orders** across **12 cities**, covering sales, customer satisfaction, and delivery performance.

## 📊 Dashboard Preview


### Sales View
![Sales View]([https://github.com/hanoofalyami/Delivery-around-the-world/blob/c3b1f7a70e6ea4a6ecca4c542db954755c629080/jpg/Delivery%20app_page-Sales.jpg](https://github.com/hanoofalyami/Delivery-around-the-world/blob/f4b08f709f477d63e53cb3ba086d06062b1c734d/jpg/Delivery%20app_page-Sales.jpg))

### Customer View
![Customer View]([https://github.com/hanoofalyami/Delivery-around-the-world/blob/e12006ea9216a9e0eef96c588f4f0b75c4d9e05b/jpg/Delivery%20app_page-Customers.jpg](https://github.com/hanoofalyami/Delivery-around-the-world/blob/bd002f1239e5e744d498fb3096730dded97374c2/jpg/Delivery%20app_page-Customer.jpg))

### Delivery View
![Delivery View]([https://github.com/hanoofalyami/Delivery-around-the-world/blob/e12006ea9216a9e0eef96c588f4f0b75c4d9e05b/jpg/Delivery%20app_page-Delivey.jpg](https://github.com/hanoofalyami/Delivery-around-the-world/blob/9a65c9158f0b0b991cc9bb43b70d7209119aacc6/jpg/Delivery%20app_page-Delivery.jpg))

## ❓ Business Questions

* How much do we sell, and which cuisines and cities bring in the most revenue?
* How satisfied are customers, and how does spending differ by customer tier?
* How do weather and peak hours relate to delivery time?

## 📈 Sales View

| Total Orders | Gross Revenue | Net Revenue | Total Discount | AOV |
| :---: | :---: | :---: | :---: | :---: |
| 8,000 | $289.18K | $238.85K | $26.63K | $29.86 |

* *Burgers & Fast Food* ($52K) and *Japanese & Sushi* ($46K) lead revenue by cuisine.
* *New York* ranks first in revenue and estimated restaurant net margin, followed by *Tokyo* and *London*.
* The *Online Delivery App* accounts for 66% of orders, *Dine-In* for 20%, and *Takeaway* for 15% (rounded).
* By restaurant price tier, *Moderate* brings 45% of revenue, *Premium* 32%, and *Budget* 23%.

## 👥 Customer View

| Total Orders | Avg Rating | Avg Order Value | Satisfaction Rate | Dissatisfaction Rate |
| :---: | :---: | :---: | :---: | :---: |
| 8,000 | 4.28 / 5 | $29.86 | 80.25% | 2.18% |

* Satisfaction split: *Satisfied* 50.89%, *Delighted* 29.36%, *Neutral* 17.58%, *Dissatisfied* 2.18%.
* By satisfaction driver, *Rapid-Fulfillment* has the highest average rating (4.36) and *Weather-Induced-Delay* the lowest (3.24).
* *Dine-In* (4.39) and *Takeaway* (4.37) rate higher than the *Online Delivery App* (4.23).
* Average order value by customer tier: *High-Roller-Gourmet* $91.49, *Mid-Tier-Regular* $37.88, *Occasional-Promo-Seeker* $25.86, *Budget-Saver* $14.61.

## 🚚 Delivery View

*Filtered to Online Delivery App orders (5,255).*

| Avg Delivery Time | Avg Prep Time | Avg Fulfillment Time | Avg Distance | Avg Delivery Fee |
| :---: | :---: | :---: | :---: | :---: |
| 17.16 min | 19.01 min | 36.17 min | 4.64 km | $4.51 |

* *Singapore* (17.9 min), *London* (17.9 min), and *New York* (17.5 min) have the longest delivery times; *Seoul* (15.7 min) is the fastest.
* *Heavy Rain / Storm* averages 24.1 min vs. 16.0 min in *Clear* weather (+51%).
* *Peak* hours average 20.5 min vs. 14.9 min off-peak (+38%).


## 🛠️ Tools

* Power BI(DAX)

## 📁 Data

* File: `global_food_delivery_enriched_market_2026_data_final.csv` (8,000 records)
* Source: [Global Food Delivery Restaurant Market 2026 (Kaggle)](https://www.kaggle.com/datasets/luthfimuthathohirin/global-food-delivery-restaurant-market-2026)
