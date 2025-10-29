# 📊 Marketing ROI Dashboard (Power BI)

### 🚀 Project Objective
To evaluate marketing campaign performance and answer:  
**“If I invest ₹1 lakh in digital ads, how much do I get back?”**

This Power BI dashboard provides insights into ad spend efficiency, revenue contribution, and channel performance to support data-driven marketing budget decisions.

---

### 🧠 Key Insights
- Achieved **5.85× ROI**, showing strong profitability across campaigns.  
- **Mobile** campaigns outperformed desktop by **2.1× ROI**, despite lower budget share.  
- Identified that ~45% of total spend was tied to **low-performing campaigns**.  
- Recommended reallocating budget, yielding an estimated **15% ROI improvement**.

---

### 🧰 Tools & Skills
**Tools:** Power BI, Excel  
**Skills:** Data Cleaning, DAX, KPI Development, Dashboard Design, Data Storytelling

---

### 📈 Key Metrics

| Metric | Formula | Description |
|---------|----------|-------------|
| **ROI** | (Revenue − Spend) ÷ Spend | Measures overall profitability |
| **Conversion Rate** | Conversions ÷ Clicks | Evaluates campaign efficiency |
| **Cost per Conversion** | Spend ÷ Conversions | Determines ad cost effectiveness |
| **Revenue per Customer** | Revenue ÷ Unique Customers | Average customer value |
| **Campaign Efficiency** | ROI × Conversion Rate | Blended metric for profitability and performance |

---

### 🧮 DAX Measures Used

#### **Core KPIs**

```DAX
Total Spend = SUM(Data[Spend])
Total Revenue = SUM(Data[Revenue])
Total Conversions = SUM(Data[Conversions])
Aggregates total spend, revenue, and conversions across all campaigns.


Performance Metrics
ROI = DIVIDE([Total Revenue] - [Total Spend], [Total Spend])
Conversion Rate = DIVIDE(SUM(Data[Conversions]), SUM(Data[Clicks]))
Cost per Conversion = DIVIDE([Total Spend], [Total Conversions])
Revenue per Customer = DIVIDE([Total Revenue], DISTINCTCOUNT(Data[Customer_ID]))


Core metrics that measure profitability, conversion effectiveness, and cost efficiency.


Efficiency Metric
Campaign Efficiency = [ROI] * [Conversion Rate]


A custom metric combining profitability (ROI) with conversion strength.


Time Intelligence
7-Day Moving Avg Clicks =
AVERAGEX(
    DATESINPERIOD(Data[Date], LASTDATE(Data[Date]), -7, DAY),
    [Total Clicks]
)


Smooths daily click data with a rolling 7-day average — highlights trends and momentum.


Ranking Logic
Top Keyword =
CALCULATE(
    SELECTEDVALUE(Data[Keyword]),
    FILTER(
        Data,
        RANKX(ALL(Data[Keyword]), [Total Conversions], , DESC) = 1
    )
)


Dynamically returns the top-performing keyword based on conversions.


🎯 Dynamic Benchmark
Average ROI =
AVERAGEX(
    VALUES(Data[Campaign_Name]),
    CALCULATE([ROI])
)

Target ROI = [Average ROI] * 1.2


The Target ROI updates automatically to 20% above the average campaign ROI, making the dashboard adaptive instead of hard-coded.


🗺 Dashboard Pages
Page 1 — Overview


KPI cards for Spend, Revenue, ROI, Conversion Rate, Cost per Conversion


ROI by Device & ROI Trend over Time


Map visualization: Revenue by Location


Spend vs Revenue by Campaign


Page 2 — Campaign Performance


Table: Spend, Revenue, ROI per Campaign


Scatter: Spend vs ROI (bubble size = Conversions)


Gauge: ROI vs Dynamic Target


Tree Map: Revenue by Campaign


Insight text box summarizing campaign ROI opportunities


Page 3 — Keyword & Device Insights


Bar: Conversions by Keyword


Pie: Revenue share by Device


Line: Clicks vs 7-Day Moving Average


Card: Top Keyword (using RANKX logic)


Page 4 — Summary & Recommendations


Highlights top 3 campaigns and devices


Lists actionable insights & ROI improvement strategies



🎨 Design & Usability Enhancements


Consistent currency display (₹ K / ₹ M)


Conditional formatting for ROI colors (green = profitable, red = underperforming)


Dynamic target indicators for smarter benchmarks


Filled Map for clearer geographic revenue insights


Page navigation buttons for “Home → Campaign → Keywords → Insights”


Clean typography hierarchy for better readability



🧩 Folder Contents
FileDescriptionMarketing ROI.pdfDashboard export (Power BI report)marketing_data.csvDataset used for analysis (if shareable)README.mdDocumentation (this file)

🧑‍💻 Author
[Your Name]
Data Analyst | Power BI Developer
📧 [your_email@example.com]
🔗 [LinkedIn profile link]
🌐 [GitHub Profile URL]

🏷 Tags
PowerBI  DataAnalytics  Marketing ROI Dashboard  DAX

📢 How to View


Clone or download this repository.


Open Marketing ROI.pdf for a static overview.


(Optional) Open the .pbix file in Power BI to interact with visuals.



💬 Sample Insight

“Mobile campaigns achieved 2.1× ROI compared to desktop, despite receiving only 40% of spend.
Redirecting budget to mobile and high-performing keywords could raise total ROI by ~15%.”



---

### ✅ Next Steps

1. Copy this entire markdown into a file named `README.md`.  
2. Place it in your GitHub project folder with the dashboard PDF.  
3. Push it using Git or upload through the GitHub web UI.  
4. Double-check the formatting on GitHub — it’ll render beautifully with the emoji icons and code blocks.

---

If you’d like, I can help you generate a **short LinkedIn post caption** to share this GitHub project professionally — something that gets attention without sounding like a résumé. Want me to do that next?
