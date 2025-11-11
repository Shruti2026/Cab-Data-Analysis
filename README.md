# Cab Data Analysis

## 🔗 Links  
- 🎯 [View Dashboard on Tableau Public](https://public.tableau.com/app/profile/shruti.gupta3422/viz/CabDataAnalysis_17628179606910/Dashboard1?publish=yes)  

---

## Overview
This project presents a comprehensive Exploratory Data Analysis (EDA) of the cab company transaction and trip data. The primary objective is to gain an in-depth understanding of the competitive landscape, customer behavior, and core operational metrics to drive more effective business strategies.

### Key Focus Areas:
- **Competitive Analysis:** A detailed examination of market share and performance differences between the two main operators, Yellow Cab and Pink Cab.

- **Customer Profiling:** Analysis of customer demographics (age, gender, income) to create a clear profile of the target audience.

- **Operational & Financial Metrics:** Calculation of essential Key Performance Indicators (KPIs), including average profit margins, profitability per kilometer, and payment mode distribution.

- **Geographic Performance:** Identifying high-volume and high-profit cities to optimize resource allocation and market focus.

---

## Dashboard Preview   
  
![HR Analytics Dashboard](./Cab_Dashboard.png)

---

 ## 📊 Exploratory Data Analysis (EDA)
1. Market Dominance: The Yellow Cab company holds a significant majority of the market share, accounting for 274,681 transactions (approximately 76%).
2. Top Market City: New York, NY is the highest volume city, responsible for 99,885 transactions.
3. Customer Demographics:

    - The customer base is primarily Male (205,912 transactions).

    - The average customer age is about 35.34 years.

    - The average customer monthly income is approximately $15,049.

---

## 🎯 Key Performance Indicators (KPIs)
The notebook explores and visualizes:
1. **Average Profit Margin:** The overall average profit margin across all trips is 32.41%.

2. **Average Fare per Kilometer (Km):** The average fare charged to customers is ₹18.76 per Km.

3. **Average Profit per Kilometer (Km):** The average profit earned is ₹6.08 per Km.

4. **Payment Mode Distribution:** The majority of customers prefer digital payment, with Card transactions making up 59.96% of all trips, compared to Cash at 40.04%.

5. **Average Trip Distance:** The average distance traveled per trip is approximately 22.57 km.

---

## 💼 Business Insights
From the analysis, several useful insights can be derived:
1. **Yellow Cab's Market Leadership:** The market is heavily skewed towards Yellow Cab, which holds approximately 76% of all recorded transactions, suggesting significant brand recognition and operational scale that Pink Cab must address.

2. **Digital Payment Trend:** The clear preference for Card payments (nearly 60%) highlights the need for seamless, secure digital transaction processing to enhance customer experience.

3. **Geographic Focus:** New York, NY is the single most critical market for transaction volume and should be a priority for resource allocation and marketing strategies.

4. **Profitability per Distance:** A steady average profit of ₹6.08 per Km provides a reliable benchmark for evaluating the financial success of individual trip segments and pricing models.

5. **Target Audience Profile:** Marketing and service improvements should consider the typical customer profile: a working-age male (around 35 years old) with a solid average monthly income.
---

## 🛠️ Tech Stack
- **Visualization Tool:** Tableau
- **Language:** Python  
- **Libraries:**  
  - `pandas` — data manipulation  
  - `numpy` — numerical computation  
  - `matplotlib` — data visualization 
  - `seaborn` — data visualization 

---

## 🚀 How to Run the Notebook
1. Clone or download this project folder.  
2. Ensure you have Python (≥3.8) installed.  
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
5. Open Analysis.ipynb and run all cells sequentially.
---