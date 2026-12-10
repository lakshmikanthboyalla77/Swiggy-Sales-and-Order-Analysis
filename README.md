## 🍽️ Swiggy Sales & Order Analysis
An end-to-end exploratory data analysis of 197,430 Swiggy food orders across 28 Indian states (January – August 2025). The project measures sales performance, identifies revenue drivers by geography, time and food type, and turns the findings into business recommendations.

## 📑 Table of Contents
Business Objectives
Dataset Overview
Tools & Techniques
Data Analysis Techniques
Key Performance Indicators
Business Insights
Business Recommendations
Conclusion
Project Structure

## 🎯 Business Objectives
Measure overall performance – total revenue, total orders, average order value and customer ratings.
Track sales over time – identify monthly, quarterly and day-of-week revenue patterns.
Find top-performing markets – rank states and cities by revenue contribution.
Understand customer food preferences – compare Veg vs Non-Veg revenue share.
Support decisions – convert analysis into actionable recommendations for marketing, operations and expansion.

## 📂 Dataset Overview
Attribute	Details
Records	197,430 rows × 10 columns
Period	01 Jan 2025 – 31 Aug 2025
Coverage	28 states, multiple cities and restaurants
Source file	swiggy_data.xlsx
Column	Type	Description
State	object	State where the order was placed
City	object	City of the restaurant
Order Date	datetime	Date of the order
Restaurant Name	object	Name of the restaurant
Location	object	Locality within the city
Category	object	Menu category (e.g., Snack, Momos, Recommended)
Dish Name	object	Item ordered
Price (INR)	float	Price of the dish
Rating	float	Dish/restaurant rating (1.5 – 5.0)
Rating Count	int	Number of ratings received

## 🛠️ Tools & Techniques
Tool / Library	Purpose
Python	Core programming language
Pandas	Data loading, cleaning, transformation and aggregation
NumPy	Conditional logic for feature engineering (np.where)
Matplotlib	Static charts – monthly trend line, day-wise bar chart
Seaborn	Statistical visualization support
Plotly Express	Interactive charts – donut chart, state and city bar charts
Jupyter Notebook	Interactive analysis and documentation
Excel	Raw data source

## 🔍 Data Analysis Techniques
Data Understanding – inspected structure with head(), tail(), shape, info() and dtypes.
Descriptive Statistics – used describe() to review price, rating and rating-count distributions and spot outliers (prices from ₹0.95 to ₹8,000).
Date Feature Engineering – derived YearMonth, DayName and Quarter from Order Date using dt.to_period() and dt.day_name().
Text-Based Classification – created a Food Category column (Veg / Non-Veg) by keyword matching on dish names (chicken, egg, fish, mutton, prawn, biryani, kebab, etc.).
Aggregation & Grouping – groupby() with sum(), mean(), count() and named aggregations (agg()) to build monthly, daily, quarterly, state and city summaries.
Ranking – nlargest() and sort_values() to identify top states and cities.
Data Visualization – line chart, bar charts, horizontal bar charts and donut chart for clear storytelling.

## 📊 Key Performance Indicators
KPI	Value
# 💰 Total Revenue	₹5.30 Crore (₹53,012,506)
# 🛒 Total Orders	1,97,430
# 🧾 Average Order Value	₹268.51
# ⭐ Average Rating	4.34 / 5
# 🗳️ Total Rating Count	55,91,574

## 💡 Business Insights
1. Monthly Revenue Trend
Revenue stayed stable between ₹6.3M and ₹6.8M per month.
January (~₹6.83M) was the highest month; February (~₹6.27M) was the lowest, partly because it has fewer days.
Revenue recovered strongly in May and August (~₹6.8M each), with a dip in June.
2. Day-of-Week Pattern
Revenue is evenly spread across the week (~₹7.4M – ₹7.8M per day).
Saturday is the strongest day; Tuesday is the weakest.
Thursday to Sunday together perform above the weekday average – weekend demand is slightly higher.
3. Quarterly Performance
Quarter	Total Sales (₹)	Avg Rating	Total Orders
2025 Q1	1,96,67,822	4.34	73,096
2025 Q2	1,99,02,257	4.34	74,163
2025 Q3*	1,34,42,427	4.34	50,171

*Q3 contains only July and August. Its average monthly revenue (~₹6.72M) is actually the highest of all three quarters, so the lower Q3 total reflects the shorter period, not a decline.

Ratings stayed constant at 4.34 every quarter – service quality is consistent.
4. Veg vs Non-Veg Revenue
Veg: 62.9% of revenue | Non-Veg: 37.1%.
Vegetarian dishes are the main revenue driver across the platform.
5. Revenue by State
Karnataka leads by a wide margin (~₹5.4M) – almost double the next state.
Next tier: Uttar Pradesh, Telangana, Maharashtra (~₹3.0M each), followed by Delhi, Gujarat and Punjab.
North-Eastern states such as Sikkim, Nagaland and Mizoram contribute the least.
6. Top 5 Cities by Revenue
Rank	City	Approx. Revenue
1	Bengaluru	~₹5.4M
2	Lucknow	~₹3.1M
3	Hyderabad	~₹3.0M
4	Mumbai	~₹3.0M
5	New Delhi	~₹2.8M
Bengaluru alone contributes about 10% of total revenue.
7. Ratings Engagement
Average rating is high (4.34), but the median rating count is only 2 and at least 25% of items have zero ratings – customer feedback is limited for many dishes.
## ✅ Business Recommendations
Strengthen leading markets – protect Bengaluru and Karnataka with loyalty programs, faster delivery and premium restaurant partnerships.
Grow second-tier cities – Lucknow, Hyderabad, Mumbai and New Delhi are close in revenue; targeted campaigns can push them toward Bengaluru's level.
Expand in low-revenue states – onboard more restaurants and run introductory offers in North-Eastern states and other under-performing regions.
Boost weekday demand – run Tuesday / early-week discounts and combo deals to balance the weekly revenue curve.
Plan for weekend peaks – increase delivery partner availability on Fridays, Saturdays and Sundays.
Prioritize vegetarian offerings – feature top veg dishes in recommendations, while promoting non-veg combos to grow its 37% share.
Prepare for seasonal dips – use promotions in February and June, the weaker months.
Increase customer feedback – encourage ratings through post-order prompts and small rewards, since many dishes have few or no ratings.
## 🏁 Conclusion

Swiggy generated ₹5.30 Crore from 1.97 lakh orders between January and August 2025, with a healthy average order value of ₹268.51 and a consistent 4.34 rating. Revenue is stable month-to-month and slightly stronger toward the weekend. Growth is concentrated in Karnataka (Bengaluru), and vegetarian food drives nearly two-thirds of revenue. Focusing on second-tier cities, under-served states, weekday promotions and stronger customer engagement offers the clearest path to further growth.

## 📁 Project Structure
Swiggy-Sales-Analysis/
│
├── data/
│   └── swiggy_data.xlsx            # Raw dataset
├── notebooks/
│   └── Swiggy_Sales_Analysis.ipynb # Main analysis notebook
├── images/                         # Exported charts used in this README
├── requirements.txt                # Python dependencies
├── .gitignore
└── README.md
▶️ How to Run
bash
