# 🍔 Swiggy Restaurant Data — EDA & Delivery Time Prediction

An end-to-end analysis of 8,680 Swiggy restaurant listings across 9 Indian cities: data cleaning (including detecting a placeholder-rating issue), 15 business questions answered with charts and statistical tests, and a model that predicts delivery time.

**Tech stack:** Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Scikit-learn · Google Colab

---

## 📌 Project Overview

Food delivery performance and customer perception vary a lot by city, price level and restaurant type. This project explores how restaurants differ across cities, cuisines and price segments, what drives ratings and delivery speed, and whether delivery time can be predicted from restaurant attributes.

**Objectives**
- Clean and validate the listing data and identify unreliable values
- Answer 15 analytical questions with visualizations and statistical tests (Kruskal-Wallis, Mann-Whitney U, Spearman)
- Engineer features such as price bands, chain flag and number of cuisines
- Predict delivery time and compare models against a baseline

---

## 📂 Dataset

- **File:** `swiggy.csv`, 8,680 rows, 10 columns, no missing values or duplicates

| Column | Description |
|---|---|
| `ID` | Unique restaurant ID |
| `Area` / `City` | Location (833 areas, 9 cities) |
| `Restaurant` | Restaurant name |
| `Price` | Average price |
| `Avg ratings` | Average customer rating |
| `Total ratings` | Number of ratings (bucketed: 20, 50, 80, 100, 500, 1000, 5000, 10000) |
| `Food type` | Comma-separated cuisines (600 distinct) |
| `Address` | Street or locality |
| `Delivery time` | Delivery time in minutes |

---

## 🧹 Data Cleaning & Feature Engineering

1. **Found a placeholder rating issue:** all 3,273 listings with `Total ratings = 80` have a rating of exactly 2.9 (zero variance), and no other group behaves this way. This is very likely a default value, not real feedback, so these listings (37.7%) were flagged and **excluded from rating analysis**, leaving 5,407 genuinely rated listings. This is an inference from the pattern, not something the dataset states.
2. **Fixed invalid prices:** 5 restaurants priced at 0 were replaced with their city's median price
3. **Cleaned text fields** and standardized column names
4. **Engineered features:** number of cuisines, chain flag (same name 3+ times, 705 listings), price bands, rating bands, delivery-time bands, slow-delivery flag (over 60 min)
5. **Cuisine analysis:** the cuisine column was split so each restaurant counts once per cuisine it offers

---

## 🔍 Key Findings

| # | Question | Finding |
|---|---|---|
| 1 | Restaurants by city | Kolkata 1,346 (15.5%), Mumbai 1,277, Chennai 1,106; Surat smallest with 512 |
| 2 | Delivery time by city | Kolkata slowest (67.8 min), Ahmedabad fastest (44.7 min), differences significant |
| 3 | Price by city | Mumbai (394) and Bangalore (383) highest; Surat (271) lowest |
| 4 | Rating distribution | 37.7% of listings have no genuine rating; among rated, mean 4.11 and 74.1% score 4.0+ |
| 5 | Price vs rating | Premium (500+) rated highest (4.23) vs mid-range (4.07); weak positive link (r = 0.10) |
| 6 | Delivery speed vs rating | Almost no relationship (r = -0.03); ratings stay near 4.1 for all delivery bands |
| 7 | Top cuisines | Chinese (2,588), North Indian (1,921), Indian (1,772), Fast Food (1,550) |
| 8 | Cuisine comparison | Desserts (4.18) and Continental (4.17) top the rated list; Biryani lowest (4.00); Continental is priciest (539) |
| 9 | Popularity vs rating | Restaurants with more ratings score slightly higher (r = 0.15) |
| 10 | Areas | Rohini (257), Chembur (208), Kothrud (149) have most restaurants; Jadavpur (84.6 min) and Dumdum (79.8 min) slowest |
| 11 | Chain vs independent | Chains deliver faster (46.6 vs 54.6 min) and rate slightly higher (4.19 vs 4.10) |
| 12 | Delivery distribution | Mean 54 min; 30.9% of deliveries take over 60 min (Kolkata 70%, Mumbai 5%) |
| 13 | Price segment vs delivery | Premium slowest (56.1 min) vs budget (51.7 min) |
| 14 | Number of cuisines vs rating | No relationship once placeholders are removed (r = -0.04) |
| 15 | Correlations | All pairwise correlations are weak; chain status has the strongest link to delivery time (-0.16) |

---

## 📊 Visualizations

### 1. Restaurants by city
![Restaurants by city](images/q01_restaurants_by_city.png)

### 2. Delivery time by city
![Delivery time by city](images/q02_delivery_by_city.png)

### 3. Price by city
![Price by city](images/q03_price_by_city.png)

### 4. Rating distribution
![Rating distribution](images/q04_rating_distribution.png)

### 5. Price distribution and rating by price band
![Price vs rating](images/q05_price_vs_rating.png)

### 6. Delivery time vs rating
![Delivery vs rating](images/q06_delivery_vs_rating.png)

### 7. Top cuisines
![Top cuisines](images/q07_top_cuisines.png)

### 8. Cuisine comparison
![Cuisine comparison](images/q08_cuisine_comparison.png)

### 9. Popularity vs rating
![Popularity vs rating](images/q09_popularity_vs_rating.png)

### 10. Areas: most restaurants, fastest and slowest delivery
![Areas](images/q10_areas.png)

### 11. Chain vs independent
![Chain vs independent](images/q11_chain_vs_independent.png)

### 12. Delivery time distribution
![Delivery distribution](images/q12_delivery_distribution.png)

### 13. Price segment vs delivery time
![Price band vs delivery](images/q13_price_band_delivery.png)

### 14. Number of cuisines vs rating
![Cuisine count vs rating](images/q14_cuisine_count_rating.png)

### 15. Correlation heatmap
![Correlation heatmap](images/q15_correlation_heatmap.png)

---

## 🤖 Delivery Time Prediction

- **Target:** `Delivery_Time` (minutes)
- **Features:** city, price, rating, placeholder flag, popularity bucket, number of cuisines, chain flag, and the 15 most common cuisines
- **Split:** 80/20 (6,944 train / 1,736 test) with 5-fold cross-validation
- **Baseline:** a model that always predicts the average delivery time

| Model | CV R² | CV MAE (min) | Test R² | Test MAE (min) | Test RMSE |
|---|---|---|---|---|---|
| Baseline (mean) | -0.001 | 11.61 | -0.000 | 11.81 | 14.46 |
| Ridge Regression | 0.300 | 9.65 | 0.308 | 9.84 | 12.03 |
| Random Forest | 0.283 | 9.67 | 0.306 | 9.73 | 12.04 |
| **Gradient Boosting** | **0.315** | **9.56** | **0.329** | **9.67** | **11.84** |

![Model comparison](images/model_comparison.png)

![Actual vs predicted](images/actual_vs_predicted.png)

![Feature importance](images/feature_importance.png)

**Takeaways**
- Gradient Boosting performed best, with a typical error of about 9.7 minutes versus 11.8 for the baseline.
- City is the strongest predictor, especially Kolkata, followed by price and rating.
- The model explains only about a third of the variation. Real delivery time depends on distance, traffic and demand, which are not in this dataset, so predictions are rough estimates.

---

## ⚠️ Limitations

- Snapshot data: no order-level details, distance, time of day or weather
- `Total ratings` is bucketed, not an exact count
- The chain flag is an approximation based on repeated names
- Area names have inconsistent spellings (for example "Himayatnagar" and "Himayath Nagar"), so area-level results are approximate
- The 2.9 placeholder interpretation is inferred from the data pattern

---

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/Subhansubose03/Swiggy-Data-Analysis.git
   cd Swiggy-Data-Analysis
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
   ```
3. Keep `swiggy.csv` in the same folder as the notebook
4. Open and run `Swiggy_EDA_and_Delivery_Prediction.ipynb`

**On Google Colab:** upload the notebook, then upload `swiggy.csv` using the folder icon in the left sidebar before running all cells.

---

## 📁 Repository Structure

```
├── Swiggy_EDA_and_Delivery_Prediction.ipynb   # Full analysis notebook
├── swiggy.csv                                 # Dataset
├── images/                                    # Charts used in this README
└── README.md
```

---

## 👤 Author

**Subhansu Bose**
Data Analyst | Python · SQL · Power BI · Excel

- 💼 LinkedIn: [subhansu-bose](https://www.linkedin.com/in/subhansu-bose-576872246/)
- 🐙 GitHub: [Subhansubose03](https://github.com/Subhansubose03)
