# 🛍️ Retail Customer Analytics & Segmentation Dashboard

### End-to-End Customer Segmentation using RFM Analysis & Plotly Dash

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas" />
  <img src="https://img.shields.io/badge/Plotly-Visualization-3F4F75?style=for-the-badge&logo=plotly" />
  <img src="https://img.shields.io/badge/Dash-Interactive%20Dashboard-008DE4?style=for-the-badge&logo=plotly" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

---

## 📖 Project Overview

Retail businesses generate large volumes of transactional data every day. However, transforming raw transaction records into meaningful customer insights and actionable business strategies can be challenging.

This project presents an **end-to-end Retail Customer Analytics solution** using **RFM (Recency, Frequency, Monetary) Analysis** to understand customer purchasing behaviour and identify valuable customer segments.

The solution transforms raw retail transaction data into customer-level analytical insights through data cleaning, exploratory data analysis, feature engineering, and rule-based customer segmentation.

An interactive **Plotly Dash dashboard** is developed to visualize customer behaviour, purchasing patterns, revenue distribution, and segment-level performance.

**Project Goal:** Turn retail transaction data into actionable customer insights that support data-driven marketing and customer retention strategies.

---

# 🚀 Dashboard Preview

### 🏠 Dashboard Home

![Dashboard Home](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/dashboard_images/dashboard-1st-page.png)

### 📊 Customer Behaviour Analysis

![Customer Behaviour Analysis](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/dashboard_images/dashboard-2nd-page.png)

### 📈 Customer Value & Correlation Analysis

![Customer Value Analysis](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/dashboard_images/dashboard-3rd-page.png)

---

## 🎯 Project Objectives

- Clean and preprocess raw retail transaction data.
- Perform Exploratory Data Analysis (EDA).
- Analyze customer purchasing behaviour.
- Calculate customer-level Recency, Frequency, and Monetary metrics.
- Engineer RFM scores and perform customer segmentation.
- Identify high-value, loyal, and inactive customers.
- Visualize customer and revenue patterns through interactive charts.
- Generate actionable business insights and recommendations.
- Develop an interactive analytics dashboard using Plotly Dash.

---

## 🧹 Data Cleaning & Preprocessing

The following preprocessing steps were performed before customer analysis:

- Removed cancelled invoices.
- Handled missing Customer IDs.
- Removed duplicate transaction records.
- Converted Invoice Date into datetime format.
- Created a new `Total Sales` feature.
- Aggregated transaction-level records into customer-level data.

### Feature Engineering

A new feature was created to calculate the total sales value of each transaction:

```python
Total Sales = Quantity * UnitPrice
```

This feature was subsequently used to calculate customer-level monetary value.

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand transaction patterns, customer purchasing behaviour, and revenue distribution.

The analysis includes:

- Average Monetary Value by Customer Segment.
- Average Purchase Frequency.
- Average Recency.
- Customer Segment Distribution.
- Top Spending Customers.
- Customer Spending Patterns.
- Relationships between RFM metrics.

### EDA Visualizations

**1. Average Monetary Value by Segment**

![Average Monetary Value](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/notebook_images/average-monetary-value-by-segment.png)

**2. Average Purchase Frequency**

![Average Purchase Frequency](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/notebook_images/average-purchase-frequency.png)

**3. Average Recency**

![Average Recency](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/notebook_images/average-recency-days-since-last-purchase.png)

**4. Customer Segment Treemap**

![Customer Segment Treemap](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/notebook_images/customer-segment-treemap.png)

**5. Top 10 Spenders**

![Top 10 Spenders](https://raw.githubusercontent.com/ankush-kumar-singh/Retail-Customer-Segmentation/main/images/notebook_images/top-10-spenders.png)

---

## 🧠 RFM Analysis

RFM Analysis is a customer segmentation technique that evaluates customers using three important purchasing behaviour metrics.

| Metric | Description | Business Interpretation |
|---|---|---|
| **Recency (R)** | Days since the customer's last purchase | How recently a customer purchased |
| **Frequency (F)** | Number of unique purchases | How frequently a customer purchases |
| **Monetary (M)** | Total amount spent by a customer | How much a customer spends |

### RFM Scoring Methodology

The project follows a scoring-based RFM approach:

1. **Recency Scoring:** Customers are evaluated based on how recently they made a purchase. More recent purchases receive better scores.
2. **Frequency Scoring:** Customers are evaluated based on purchase frequency. More frequent purchases indicate stronger engagement.
3. **Monetary Scoring:** Customers are evaluated based on total spending. Higher spending indicates greater customer value.
4. **Combined RFM Score:** Individual RFM scores are combined to understand overall customer purchasing behaviour.
5. **Customer Segmentation:** Customers are assigned to business-oriented segments using rule-based classification.

---

## 👥 Customer Segmentation

Based on RFM scores, customers are classified into eight business segments.

| Segment | Business Interpretation |
|---|---|
| 🏆 **Champions** | Recent, frequent, and high-value customers |
| 💙 **Loyal Customers** | Customers demonstrating consistent purchasing behaviour |
| ⭐ **Potential Loyalists** | Customers with potential to become loyal buyers |
| 👤 **Regular Customers** | Customers with moderate purchasing engagement |
| 🆕 **New Customers** | Customers with recent purchasing activity |
| ⚠️ **At Risk** | Previously valuable customers showing declining engagement |
| 😴 **Hibernating** | Customers with low recent purchasing activity |
| ❌ **Lost Customers** | Customers who have not purchased for a long period |

This segmentation helps businesses understand customer engagement levels and identify opportunities for improving retention.

---

## 📈 Business Insights

The analysis explores several important customer behaviour patterns:

- Champions represent an important high-value customer group.
- Lost and Hibernating customers highlight opportunities for customer re-engagement.
- Frequency and Monetary metrics help understand the relationship between purchase activity and customer spending.
- RFM scores help distinguish highly engaged customers from inactive customers.
- Segment-level analysis provides a foundation for targeted marketing and retention strategies.

### 💡 Business Recommendations

| Customer Segment | Recommended Strategy |
|---|---|
| Champions | VIP rewards, exclusive offers, and loyalty benefits |
| Loyal Customers | Upselling, cross-selling, and loyalty programmes |
| Potential Loyalists | Personalized offers and repeat-purchase incentives |
| Regular Customers | Targeted promotions to increase purchase frequency |
| New Customers | Onboarding and first-repeat-purchase incentives |
| At Risk | Customer retention and win-back campaigns |
| Hibernating | Re-engagement offers and personalized communication |
| Lost Customers | Cost-effective reactivation campaigns |

---

## 🎛️ Interactive Dashboard Features

The dashboard provides an interactive interface for exploring customer segments and business performance.

### 📌 Key Performance Indicators

- Total Customers
- Total Revenue
- Average Customer Value
- Champions Count

### 🎚️ Interactive Filters

- Customer Segment Filter
- Dynamic Dashboard Updates
- Segment-based Data Exploration

### 📊 Interactive Visualizations

- Customer Segment Distribution
- Segment Percentage (Donut Chart)
- RFM Bubble Analysis
- Monetary Value Distribution
- Top Spending Customers
- RFM Correlation Heatmap

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Plotly, Plotly Express |
| Dashboard Development | Dash, Dash Bootstrap Components |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
Retail-Customer-Segmentation/
│
├── dashboard/
│   ├── app.py
│   ├── callbacks.py
│   ├── charts.py
│   ├── components.py
│   ├── data.py
│   └── theme.py
│
├── datasets/
│   ├── rfm_main.csv
│   ├── rfm.csv
│   ├── online_retail_rfm_working_data.csv
│   └── ...
│
├── images/
│   ├── dashboard_images/
│   │   ├── dashboard-1st-page.png
│   │   ├── dashboard-2nd-page.png
│   │   └── dashboard-3rd-page.png
│   │
│   └── notebook_images/
│       ├── average-monetary-value-by-segment.png
│       ├── average-purchase-frequency.png
│       ├── average-recency-days-since-last-purchase.png
│       ├── customer-segment-treemap.png
│       ├── top-10-spenders.png
│       └── ...
│
├── notebooks/
│
├── requirements.txt
├── Procfile
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.11
- pip
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/ankush-kumar-singh/Retail-Customer-Segmentation.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Retail-Customer-Segmentation
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Dashboard

```bash
python dashboard/app.py
```

Open the local URL displayed in your terminal to access the interactive dashboard.

**Note:** Ensure the required processed dataset files are available in the locations expected by the dashboard. The original dataset may need to be obtained separately if it is not included in the repository.

---

## 🔮 Future Improvements

- Machine Learning-based Customer Segmentation using clustering algorithms.
- Customer Churn Prediction.
- Customer Lifetime Value (CLV) Estimation.
- Personalized Product Recommendation System.
- SQL Database Integration.
- Automated PDF Business Reports.
- Cloud Deployment.

---

## 👨‍💻 Author

**Ankush Kumar Singh**

🎓 B.Tech – Computer Science & Engineering (Data Science)

💼 Data Analytics | Machine Learning | Business Intelligence

### Connect With Me

- **GitHub:** [ankush-kumar-singh](https://github.com/ankush-kumar-singh)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/ankush-kumar-singh-asr/)

---

<p align="center">
  ⭐ If you find this project useful, consider giving the repository a Star!
</p>

<p align="center">
  <b>Turning Retail Transaction Data into Actionable Customer Insights.</b>
</p>
