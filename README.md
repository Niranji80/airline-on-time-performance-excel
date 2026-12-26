# ✈️ Airline On-Time Performance & Delay Analysis (Excel)

![Dashboard Preview](dashboard_preview.JPG)

## 📌 Project Overview
Flight delays drive significant operational costs, missed passenger connections, and brand dissatisfaction across commercial aviation. Using **100,000 flight records** from the U.S. Bureau of Transportation Statistics (BTS), this project analyzes airline reliability, departure-window bottlenecks, and the primary operational drivers of arrival delays.

## 🎯 Key Business Questions
1. Which carriers maintain the highest On-Time Performance (arriving within 15 minutes of schedule)?
2. How do delays propagate across different departure windows throughout the day?
3. What operational factors account for the greatest share of total delay minutes?

## 🔍 Key Findings
* **Overall Reliability:** Across **100,000 flights**, **79.3%** arrived on time, **18.0%** were delayed (15+ minutes), and **2.7%** were cancelled, with an average arrival delay of **12.8 minutes**.
* **Carrier Performance Gap:** Southwest Airlines (`83.8%` on-time) and Spirit Air Lines (`83.8%` on-time) led carrier reliability, whereas JetBlue Airways experienced significantly higher delay rates (`54.7%` on-time).
* **Afternoon & Evening Bottlenecks:** Morning departures (`6am–12pm`) averaged **~9.5 minutes** of delay, while Afternoon (`12pm–6pm`) and Evening (`6pm–12am`) flights surged above **15 minutes** as early-day delays cascaded through aircraft rotations.
* **Primary Delay Drivers:** **Late Aircraft** (`460k+` mins) and **Carrier-controlled issues** (`350k+` mins) accounted for the majority of total delay minutes—far outweighing extreme weather (`~92k` mins).

## 💡 Actionable Recommendations
1. **Add Turnaround Buffers on Afternoon Hub Rotations:** Increase scheduled ground turnaround times by 10–15 minutes for aircraft operating back-to-back afternoon legs to absorb cascading late-aircraft delays.
2. **Prioritize Morning On-Time Departures:** Focus maintenance and gate-readiness resources on first-wave morning flights (`6am–9am`), as preventing initial delays stops downstream ripple effects across the network.
3. **Audit Carrier-Controlled Ground Operations:** Target gate turnaround, crew scheduling, and baggage loading workflows—the second-largest source of delay minutes—especially on underperforming routes.

## 🛠️ Tools & Excel Techniques Used
* **Data Cleaning & Lookup:** `INDEX/MATCH` (to map 2-letter IATA carrier codes to full airline names), `IF`, `ISBLANK`, `MAX`, and `CHOOSE`.
* **Feature Engineering:** Created standardized FAA On-Time status flags, non-negative arrival delay metrics, departure time-of-day shifts, and weekday labels.
* **Analysis & Visualization:** Multi-table Pivot Tables, dynamic KPI cards, Pivot Charts, and cross-connected interactive Slicers (`Day_Name`, `Airline_Name`).
