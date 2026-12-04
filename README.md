# Indian Airlines Analysis Dashboard

## Overview
This end-to-end data analytics project analyzes operational performance, passenger traffic, financial metrics, customer ratings, and environmental efficiency across major Indian airlines from 2023 to 2026. Using Python for data preparation, MySQL Server for structured querying, and Power BI for interactive visualization, the project delivers actionable insights into airline market share, profitability, and seasonal travel trends.

## Dataset
* **Total Coverage:** 40K flights and 6M passengers across 5 major carriers (**IndiGo**, **Air India**, **SpiceJet**, **Akasa Air**, and **Star Air**) spanning **2023–2026**.
* **Key Attributes:** Airline carrier details, flight schedules (`Month`, `Year`, `Flight Duration`), capacity & traffic (`Seat Capacity`, `Passengers`), financial metrics (`Revenue`, `Operating Cost`, `Estimated Profit`), customer feedback (`Customer Rating`), and sustainability indicators (`Fuel Efficiency`, `CO2 Per Passenger`).

## Tools & Technologies
* **MySQL Server & MySQL Workbench:** Relational database storage and SQL querying to aggregate carrier-level KPIs, financial splits, and monthly trends.
* **Power BI Desktop:** Interactive dashboard design, custom DAX measures, KPI cards, and multi-dimensional slicers.

## Project Steps
1. **Data Loading & Exploratory Data Analysis (EDA):** Loaded the raw aviation dataset in Python to inspect schemas, summary distributions, seasonal patterns, and carrier-level anomalies.
2. **Data Cleaning & Preprocessing:** Standardized date fields (`Month` and `Year`), handled missing or inconsistent values, and validated financial and operational columns prior to database ingestion.
3. **SQL Analysis in MySQL Server:** Imported the cleaned dataset into a MySQL database and executed analytical SQL queries—using aggregations, grouping, and comparisons—to evaluate flight distribution, profitability, ratings, and fuel efficiency.
4. **Interactive Power BI Dashboard:** Connected Power BI to MySQL Server, created custom DAX measures (`Total Flight`, `Seat Capacity`, `Total Passenger`, `Average Flight Duration`, `Fuel Efficiency`, `CO2 Per Passenger`), and built an executive dashboard with interactive slicers.
5. **Project Reporting:** Documented key analytical insights and strategic airline recommendations in a comprehensive project report.

## Dashboard
The interactive **Indian Airlines Analysis Dashboard** provides executive-level visibility into airline performance, passengers, revenue, and ratings:
* **KPI Summary Cards:**
  * **Total Flights:** `40K`
  * **Seat Capacity:** `7M`
  * **Total Passengers:** `6M`
  * **Average Flight Duration:** `182.24`
  * **Fuel Efficiency:** `2.66`
  * **CO2 Per Passenger:** `68.43`
* **Visual Breakdowns:**
  * *Flight Distribution By Airlines* (Donut Chart)
  * *Average of Customer Rating by Airline* (Horizontal Bar Chart)
  * *Revenue, Operating Cost & Profit by Airline* (Clustered Column Chart)
  * *Monthly Passenger Trend* (Line Chart)
* **Interactive Slicers:** Filter dynamically by **Month** (`Jan`–`Dec`), **Year** (`2023`–`2026`), and **Airline** (`Air India`, `Akasa Air`, `IndiGo`, `SpiceJet`, `Star Air`).

<img width="1380" height="780" alt="Screenshot 2026-12-04 215608" src="https://github.com/user-attachments/assets/9cea23ef-90b7-40ec-95a7-bd9834cd8804" />


## Results
* **Flight Market Share:** Across **40K** total flights, **IndiGo** leads with **40.19%** of flight volume, followed by **Air India** (**23.03%**), **SpiceJet** (**17.81%**), **Akasa Air** (**12.04%**), and **Star Air** (**6.94%**).
* **Financial Performance:** **Air India** leads in revenue (**15bn**) and estimated profit (**12bn**) against **3bn** in operating cost, followed by **IndiGo** (**10bn** revenue, **4bn** estimated profit, **6bn** operating cost). **SpiceJet** (**4bn** revenue, **1bn** profit, **3bn** operating cost) and **Akasa Air** (**3bn** revenue, **2bn** profit, **2bn** operating cost) show tighter margins, while **Star Air** records **1bn** revenue, **1bn** operating cost, and **-1bn** estimated profit.
* **Customer Satisfaction:** **Air India** holds the highest average customer rating (**4.15**), followed closely by **IndiGo** (**4.07**), **Akasa Air** (**3.96**), **Star Air** (**3.84**), and **SpiceJet** (**3.62**).
* **Seasonality & Passenger Traffic:** Total passenger volume reached **6M** out of **7M** seat capacity, peaking in **May** (**0.67M**) and **April** (**0.66M**) before tapering to a low in **November** (**0.32M**).

## Business Recommendations
* **Optimize Off-Peak Capacity:** Adjust flight frequency and introduce promotional fares during low-demand months (such as **September** at `0.35M` and **November** at `0.32M`) to improve load factors against the **7M** seat capacity.
* **Address Cost Structure & Profitability Gaps:** Review operating expenses for carriers with tighter or negative margins—specifically **Star Air** (`-1bn` estimated profit) and **SpiceJet** (`3bn` operating cost on `4bn` revenue)—to improve route-level profitability.
* **Elevate Customer Experience on Lower-Rated Carriers:** Focus on service reliability and on-time performance for **SpiceJet** (`3.62`) and **Star Air** (`3.84`) to close the satisfaction gap with **Air India** (`4.15`) and **IndiGo** (`4.07`).
* **Scale Peak-Season Operations:** Allocate additional fleet capacity and dynamic pricing strategies ahead of the **March–May** travel surge (`0.56M` to `0.67M` monthly passengers) to capture peak demand.

## Skills Demonstrated
* Data Modeling & DAX Measure Creation (Power BI)
* Multi-Metric KPI & Financial Visualization
* Aviation Performance Analysis & Data Storytelling

## Author
**Abhisek Singh**
```[cite: 14]
