# 🛒 E-Commerce Customer Churn Analysis

<div align="center">

![Churn Analysis](https://img.shields.io/badge/Churn_Rate-70.7%25-red)
![Customer Base](https://img.shields.io/badge/Customers-93,358-blue)
![Orders Analyzed](https://img.shields.io/badge/Orders-99,441-green)
![Model Accuracy](https://img.shields.io/badge/Model_Accuracy-70.78%25_vs_70.7%25_baseline-lightgrey)

*Transforming customer data into actionable retention strategies using advanced analytics*

</div>

---

## 📊 Project Highlights

This project analyzes **2 years of e-commerce transaction data** from a Brazilian marketplace to uncover critical insights about customer behavior and churn patterns. Using **RFM segmentation** and **predictive modeling**, I analyzed churn and drafted data-driven retention strategies.

### 🎯 Key Baseline Metrics

| Metric | Current |
|--------|---------|
| **Churn Rate** | 70.7% (no purchase in 180+ days) |
| **Repeat Purchase Rate** | 3.0% (2,801 of 93,358 customers) |

---

## 🔍 What Makes This Analysis Unique?

✅ **Real-world dataset**: 99,441 actual transactions from Brazilian e-commerce  
✅ **Actionable insights**: Specific retention strategies with an illustrative revenue scenario  
✅ **Customer segmentation**: RFM analysis identifying 5 distinct customer groups  
✅ **Predictive modeling**: Logistic regression for churn, compared with a majority-class baseline  
✅ **Business recommendations**: 3-tier strategy (immediate, medium-term, long-term)

---

## 💡 Key Findings

### The Retention Crisis
- **70.7% churn rate** - 65,963 of 93,358 customers have not purchased in 180+ days
- **97.0% are one-time buyers** - only 3.0% placed more than one delivered order
- **Champions spend about 7x more** than lost customers (average total spend per customer: R$334 vs R$48)

### High-Impact Opportunities
- **12,298 "At Risk" customers** identified for immediate re-engagement
- **Illustrative scenario (not a measured result):** if 10% of At Risk customers (about 1,230) moved up to Loyal-level spend (R$215 vs R$69 average), that is roughly R$180K in revenue. Assumes a 10% conversion rate and Loyal-level spend after conversion: 1,230 × (215 − 69) = R$179,580

### Model Performance
- Logistic regression **accuracy 70.78% vs 70.7% for predicting everyone churns**, so the model adds almost nothing over that baseline
- Features: total orders, total spent, average order value and customer lifetime days. Recency, which defines churn, is not a feature

### Customer Segments Discovered
1. 🏆 **Champions** (8,011) - 27.5% churn, R$334 avg spending
2. 💎 **Loyal Customers** (31,473) - 56.7% churn, R$215 avg spending
3. 🎯 **Potential Loyalists** (38,408) - 80.1% churn, R$130 avg spending
4. ⚠️ **At Risk** (12,298) - 97.4% churn, R$69 avg spending
5. ❌ **Lost** (3,168) - 100% churn, R$48 avg spending

*Avg spending is the average total payment per customer across their delivered orders.*

---

## 🛠️ Technical Skills Demonstrated

<div align="center">

| **Data Analysis** | **Machine Learning** | **Business Strategy** |
|:-----------------:|:-------------------:|:--------------------:|
| R Programming | Logistic Regression | RFM Segmentation |
| Data Cleaning | Predictive Modeling | Retention Strategy |
| Statistical Analysis | Feature Engineering | |
| Data Visualization | Model Evaluation | |

</div>

---

## 📁 Project Structure
```
📦 ecommerce-churn-analysis
├── 📄 ecommerce_churn_report.Rmd          # Main analysis (R Markdown)
├── 📄 ecommerce_churn_report.html         # Interactive HTML report
├── 📜 01_data_exploration.R               # Loads packages, lists the data files
├── 📜 02_visualizations.R                 # Empty file
├── 📊 customer_summary_rfm.csv            # RFM metrics dataset
├── 📊 customer_summary_with_segments.csv  # Segmented customers
├── 📈 plot1_churn_distribution.png        # Churn visualization
├── 📈 plot2_recency_vs_spending.png       # Recency analysis
├── 📈 plot3_customer_segments.png         # Segment distribution
├── 📈 plot4_spending_by_segment.png       # Value by segment
└── 📂 olist_*_dataset.csv                 # Source data files
```

---

## 🚀 Business Recommendations Delivered

### 1️⃣ Immediate Actions (30 days)
- **Re-engagement campaign** targeting 12,298 at-risk customers
- **Illustrative scenario** (an assumption, not a forecast): if 10% of them (about 1,230) moved up to Loyal-level spend, that is roughly R$180K in revenue
- **Win-back strategy** for recently churned customers

### 2️⃣ Medium-term Programs (3-6 months)
- **Loyalty program** with tiered rewards system
- **Post-purchase engagement** sequence (Days 3, 14, 30, 60)
- Focus on converting one-time buyers to repeat customers

### 3️⃣ Long-term Strategy (6-12 months)
- **Predictive churn prevention** with automated interventions, once the model beats the baseline
- **Customer experience improvements** (delivery, quality)
- **Segment-specific strategies** for each customer group

---

## 📊 Sample Visualizations

### Churn Distribution
![Churn Distribution](plot1_churn_distribution.png)

### Customer Segments
![Customer Segments](plot3_customer_segments.png)

### Spending by Segment
![Spending Analysis](plot4_spending_by_segment.png)

---

## 🎓 Methodology

**Data Source**: Olist Brazilian E-Commerce Dataset (Kaggle)  
**Time Period**: September 2016 - October 2018  
**Sample Size**: 93,358 customers analyzed, those with a delivered order, out of 96,096 unique customers and 99,441 orders in the raw data  

**Analysis Techniques**:
- RFM (Recency, Frequency, Monetary) Segmentation
- Logistic Regression for churn prediction
- Average total spend per customer by segment

**Tools**: R (4.5.1), tidyverse, ggplot2, caret

---

## 💼 Why This Project Matters

This analysis demonstrates my ability to:
- ✅ Transform raw data into actionable business insights
- ✅ Apply statistical modeling to solve real business problems
- ✅ Communicate complex findings to non-technical stakeholders
- ✅ Design data-driven retention strategies
- ✅ Work with large, messy real-world datasets

---

## 👨‍💻 About Me

**Snehan**

📫 **Connect with me**: [LinkedIn](https://www.linkedin.com/in/snehan-snehan)

---

## 📝 License

This project uses the Olist Brazilian E-Commerce Dataset, available publicly on Kaggle.

---

## ⚠️ Limitations

- **Segment assignment is not stable**: one-order customers are spread across frequency scores 1-5 by row order. In one test shuffle of the rows, 46,724 of 93,358 customers moved to another segment, although segment counts stayed similar.
- **Segment churn rates are partly circular**: the RFM score includes recency, which also defines churn, so Lost's 100% churn follows largely from the definitions.
- **The model does not separate churners from active customers**: the logistic regression (four order-history features) reaches 70.78% accuracy vs 70.66% for always predicting "churned", with 99.7% sensitivity and 1.2% specificity.

---

<div align="center">

**⭐ If you find this project interesting, please star this repository! ⭐**

*Last Updated: November 2026*

</div>
