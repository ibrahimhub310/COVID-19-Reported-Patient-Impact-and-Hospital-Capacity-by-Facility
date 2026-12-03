
# 🏥 U.S. Hospital Capacity & Pandemic Readiness Analysis

## 💡 Project Idea
This end-to-end healthcare data analysis project evaluates the capacity, operational strain, and emergency readiness of U.S. hospitals across all 50 states using weekly facility-level data from the U.S. Department of Health and Human Services (HHS). 

Analyzing a stratified cluster sample of **1,542 hospitals (105,976 weekly records)** from August 2020 to April 2024, the project addresses one core strategic question:
> **"If another pandemic strikes, can hospitals across all 50 U.S. states withstand the surge? Which states require immediate federal support, and what exact ICU resources are needed for emergency preparedness?"**

---

## 👥 Team Members
* **Ibrahim Mahmoud**
* **Mustafa Tuhami**
* **Ahmed Said**
* **Shaymaa Abu Zzied**
* **Khadija Ahmed

---

## 🛠️ Roles & Responsibilities
To benchmark capabilities, calculation accuracy, and visualization workflows across different BI and data tools, the team divided execution across the analytical stack as follows:

| Team Member(s) | Assigned Tools & Responsibilities |
| :--- | :--- |
| **Ibrahim Mahmoud, Ahmed Said & Khadija Ahmed & Mustafa Tuhami | **Microsoft Excel & Power BI:** Power Query data cleaning, weighted KPI modeling, risk tier classification, and interactive executive dashboards. |
| **Shaymaa Abu Zzied** | **SQL, Python & Tableau:** Relational querying, statistical analysis, custom resilience modeling, time-series forecasting, and Tableau visual storytelling. |
| **Mustafa Tuhami** | **Project Integration, Documentation & Analytics Support:** Cross-tool validation, methodology documentation, and final presentation deliverables. |

---

## 🗺️ Work Plan
Every tool follows the exact same standardized 6-stage analytical pipeline to ensure consistency and comparability:

1. **Data Processing:** Ingesting the stratified cluster sample (30% of hospitals per state, minimum 10 hospitals per state) with `sample_weight` for unbiased state-level estimates.
2. **Data Cleaning:** Handling privacy-suppressed values (`-999,999` imputed with the interval median `2`), standardizing weekly coverage metrics, and isolating missing reporting weeks (such as the November 2021 – March 2022 Omicron gap).
3. **Querying:** Aggregating facility-level weekly metrics into weighted state-level and regional summaries.
4. **Modeling:** Constructing the weighted **Hospital Resilience Score** (with sensitivity testing) and classifying states into **Red / Yellow / Green** risk tiers.
5. **Statistics & Forecasting:** Analyzing demographic/pediatric impacts, evaluating vaccination-to-ICU-strain correlations, and building an early-warning forecast on the longest continuous window (**August 2020 – March 2021**).
6. **Visualization & Insights:** Delivering interactive dashboards and actionable emergency preparedness recommendations.

---

## 📊 Key Performance Indicators (KPIs)
* **Weighted Inpatient & ICU Occupancy Rate (%):** Overall hospital and ICU bed utilization across states and peak surge periods.
* **COVID-19 Bed & ICU Burden (%):** Proportion of occupied inpatient and ICU beds specifically attributed to confirmed or suspected COVID-19 patients.
* **Hospital Resilience Score:** A composite weighted healthcare resilience index evaluating each state's ability to absorb sudden patient surges.
* **State Risk Tier (RAG Classification):** Categorization of all 50 states into **Red (High Risk)**, **Yellow (Moderate Risk)**, and **Green (Low Risk)** priority tiers.
* **Peak ICU Bed Deficit:** The exact number of additional staffed ICU beds required per state under peak surge scenarios.
* **Demographic & Epidemiological Split:** Hospitalization ratios across adult age brackets, pediatric vs. adult admissions, and influenza vs. COVID-19 cases.
* **Vaccination Impact Correlation:** Statistical relationship between vaccination coverage and reduced ICU strain.
* **Early Surge Forecast Metrics:** Projected weekly hospitalization and ICU demand trends during continuous surge windows.

---

## 🎓 Instructor
* **Eng. Amal Mahmoud

---

## 📁 Project Files
*(To be updated upon final file uploads)*
```text
├── Dataset link/          # HHS HealthData.gov source dataset link
├── Excel/                 # Power Query cleaned dataset, KPIs & Excel Dashboard
├── SQL/                   # Data cleaning and analytical SQL scripts
├── Python/                # Jupyter Notebooks (EDA, Resilience Model, Forecasting)
├── Power_BI/              # Power BI interactive report (.pbix)
├── Tableau/               # Tableau workbook (.twbx)
└── README.md              # Project documentation
