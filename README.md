<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="DAX"/>
  <img src="https://img.shields.io/badge/Power_Query-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" alt="Power Query"/>
  <img src="https://img.shields.io/badge/Star_Schema-FF6F61?style=for-the-badge&logo=databricks&logoColor=white" alt="Star Schema"/>
</p>

<h1 align="center">🏥 Hospital Operations & Financial Analytics</h1>
<h3 align="center">An End-to-End Power BI Business Intelligence Solution</h3>

<p align="center">
  <em>Transforming raw healthcare data into actionable insights for data-driven hospital management.</em>
</p>

---

## 👤 Author

| Detail | Info |
|---|---|
| **Student Name** | Peter |
| **Course Code** | DSA 3050A |
| **Class** | SS 2026 |

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Dataset Description](#-dataset-description)
- [Tools & Technologies](#%EF%B8%8F-tools--technologies)
- [Methodology](#-methodology)
- [Data Modeling — Star Schema](#-data-modeling--star-schema)
- [Key DAX Measures](#-key-dax-measures)
- [Dashboard Pages](#-dashboard-pages)
- [Key Insights & Findings](#-key-insights--findings)
- [Challenges Encountered](#-challenges-encountered)
- [Conclusion](#-conclusion)
- [Repository Structure](#-repository-structure)
- [How to Use](#-how-to-use)

---

## 🔍 Project Overview

This repository contains an **advanced, end-to-end Business Intelligence solution** developed using **Microsoft Power BI**. The project takes a raw, flat-file healthcare dataset and transforms it through a complete analytics pipeline — from data cleaning and relational modeling to interactive dashboard design and insight generation.

The solution demonstrates the full lifecycle of a BI project:

```
Raw CSV Data → Power Query ETL → Star Schema Model → DAX Measures → Interactive Dashboards → Business Insights
```

---

## 🎯 Problem Statement

Hospital administrators face a critical challenge: they need to **identify cost drivers, monitor patient throughput, and uncover resource allocation bottlenecks** to optimize healthcare delivery. Without a unified analytics platform, decision-making relies on fragmented reports and manual analysis.

**This solution provides a consolidated, interactive platform** that empowers healthcare leaders with real-time, data-driven insights across financial performance, patient demographics, and operational efficiency.

---

## 📊 Dataset Description

| Property | Details |
|---|---|
| **Source** | [Kaggle — "Healthcare Dataset" by prasad22](https://www.kaggle.com/datasets/prasad22/healthcare-dataset) |
| **Volume** | **55,500** transactional records |
| **Format** | Single flat CSV file |
| **File** | `healthcare_dataset.csv` |

### Variables (15 Columns)

| # | Column | Description |
|---|---|---|
| 1 | `Name` | Patient full name |
| 2 | `Age` | Patient age at admission |
| 3 | `Gender` | Patient gender |
| 4 | `Blood Type` | Patient blood type (e.g., A+, B-, O+) |
| 5 | `Medical Condition` | Primary diagnosis / medical condition |
| 6 | `Date of Admission` | Hospital admission date |
| 7 | `Doctor` | Attending physician |
| 8 | `Hospital` | Treating hospital name |
| 9 | `Insurance Provider` | Patient's insurance provider |
| 10 | `Billing Amount` | Total billing amount ($) |
| 11 | `Room Number` | Assigned room number |
| 12 | `Admission Type` | Type of admission (Urgent, Emergency, Elective) |
| 13 | `Discharge Date` | Hospital discharge date |
| 14 | `Medication` | Prescribed medication |
| 15 | `Test Results` | Lab test results (Normal, Abnormal, Inconclusive) |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Report authoring, data modeling, and visualization |
| **Power Query (M)** | Data cleaning, transformation, and ETL pipeline |
| **DAX** | Business logic, KPIs, and time-intelligence calculations |
| **GitHub** | Version control and project documentation |

---

## 📐 Methodology

The project follows a structured **six-step methodology**:

### Step 1 — Data Acquisition
- Downloaded the healthcare dataset from Kaggle as a single CSV file.
- Loaded the raw data into Power BI Desktop via the **Get Data** connector.

### Step 2 — Data Cleaning & Transformation (Power Query)
- Standardized column data types (dates, currencies, text).
- Handled inconsistencies in text casing (e.g., patient names with mixed casing like `"Bobby JacksOn"`).
- Validated and removed any null or duplicate records.
- Created calculated columns such as **Length of Stay** (`Discharge Date - Date of Admission`).
- Generated **Age Group** bins for demographic analysis (e.g., Young, Adult, Senior).

### Step 3 — Data Modeling (Star Schema)
- Decomposed the flat CSV into a normalized **Star Schema** with a central Fact table and multiple Dimension tables.
- Generated **surrogate keys** in Power Query to establish proper primary-foreign key relationships.
- Built one-to-many relationships between Dimension and Fact tables.

### Step 4 — DAX Measures & Calculated Columns
- Developed a comprehensive DAX measure library covering financial KPIs and time intelligence.

### Step 5 — Dashboard Design & Visualization
- Designed a **three-page interactive dashboard** with consistent theming, navigation, and slicer integration.

### Step 6 — Analytical Insights & Recommendations
- Extracted actionable business insights and formulated strategic recommendations.

---

## ⭐ Data Modeling — Star Schema

The flat CSV file was decomposed into a **normalized relational model** following the Star Schema pattern:

```
                    ┌──────────────┐
                    │  DimPatient  │
                    │──────────────│
                    │ PatientKey   │
                    │ Name         │
                    │ Age          │
                    │ AgeGroup     │
                    │ Gender       │
                    │ Blood Type   │
                    └──────┬───────┘
                           │
┌──────────────┐    ┌──────┴───────┐    ┌──────────────┐
│  DimDoctor   │    │  FactAdmis-  │    │  DimHospital │
│──────────────│    │   sions      │    │──────────────│
│ DoctorKey    ├────┤──────────────├────┤ HospitalKey  │
│ Doctor Name  │    │ AdmissionKey │    │ Hospital Name│
└──────────────┘    │ PatientKey   │    └──────────────┘
                    │ DoctorKey    │
┌──────────────┐    │ HospitalKey  │    ┌──────────────┐
│ DimInsurance │    │ DateKey      │    │   DimDate    │
│──────────────│    │ InsuranceKey │    │──────────────│
│ InsuranceKey ├────┤ ConditionKey │────┤ DateKey      │
│ Provider     │    │ Billing Amt  │    │ Date         │
└──────────────┘    │ Room Number  │    │ Year         │
                    │ Admission    │    │ Month        │
┌──────────────┐    │  Type        │    │ Quarter      │
│DimCondition  │    │ LOS (days)   │    └──────────────┘
│──────────────├────┤ Medication   │
│ ConditionKey │    │ Test Results │
│ Condition    │    └──────────────┘
└──────────────┘
```

> **Key Design Decision:** Surrogate keys were generated in Power Query (using `Table.AddIndexColumn`) rather than relying on natural keys. This ensures referential integrity and optimizes DAX performance.

---

## 📏 Key DAX Measures

Below are the core DAX measures powering the dashboard:

### 📌 Base Measures

```dax
Total Admissions = COUNTROWS(FactAdmissions)

Total Billing = SUM(FactAdmissions[Billing Amount])

Average Billing = AVERAGE(FactAdmissions[Billing Amount])

Average LOS = AVERAGE(FactAdmissions[Length of Stay])
```

### 📌 Time Intelligence Measures

```dax
YTD Billing = TOTALYTD([Total Billing], DimDate[Date])

PY Billing = CALCULATE([Total Billing], SAMEPERIODLASTYEAR(DimDate[Date]))

YoY Growth % = 
    DIVIDE(
        [Total Billing] - [PY Billing],
        [PY Billing],
        0
    )
```

### 📌 Advanced / Conditional Measures

```dax
High Cost Admissions = 
    CALCULATE(
        [Total Admissions],
        FILTER(
            FactAdmissions,
            FactAdmissions[Billing Amount] > [Average Billing]
        )
    )
```

---

## 📊 Dashboard Pages

The report consists of **three interactive pages**, each designed for a specific analytical purpose:

---

### 📄 Page 1 — Executive Summary

> A high-level overview for hospital leadership and stakeholders.

| Visual | Purpose |
|---|---|
| **KPI Cards** | Total Admissions, Total Billing, Average Billing, Average LOS |
| **Global Slicers** | Year, Quarter, Admission Type, Medical Condition |
| **Line Chart** | Admission trends over time |
| **Clustered Bar Chart** | Billing comparison by Medical Condition |
| **Donut Chart** | Admission distribution by Gender / Admission Type |

---

### 📄 Page 2 — Detailed Analysis

> Drill-down analysis for operational managers and department heads.

| Visual | Purpose |
|---|---|
| **Matrix Visual** | Multi-level drill-down by Hospital → Doctor → Condition with conditional formatting |
| **Decomposition Tree** | Root-cause analysis of billing amounts across multiple dimensions |
| **Stacked Bar Chart** | Billing breakdown by Insurance Provider and Condition |

---

### 📄 Page 3 — Insights & Performance Monitoring

> Performance tracking with time-intelligence and ranking analysis.

| Visual | Purpose |
|---|---|
| **YoY Comparison Cards** | Current year vs. previous year billing with growth % |
| **Top N Filter** | Dynamic parameter-driven ranking of top doctors/hospitals |
| **Waterfall Chart** | Monthly billing variance analysis |
| **Gauge Chart** | Target vs. actual performance on key metrics |

---

## 💡 Key Insights & Findings

### 1. 💰 Cost Concentration
Revenue is heavily driven by a small number of **chronic conditions** (e.g., Cancer, Diabetes, Obesity). These conditions consistently generate the highest billing amounts and longest lengths of stay.

### 2. 👴 Demographic Variances
The **Senior demographic (65+)** consistently exhibits:
- The **longest average length of stay**
- The **highest average billing per admission**
- This suggests a need for targeted geriatric care programs and resource allocation.

### 3. 📅 Seasonal Admission Spikes
Recurring **admission bottlenecks** appear during specific months, indicating seasonal demand patterns. This finding supports the need for dynamic staffing models and capacity planning.

### 4. 👨‍⚕️ Personnel Reliance
Revenue generation is **heavily skewed toward a small percentage of top-performing specialists**. This concentration risk highlights the need for succession planning and workload distribution strategies.

---

## ⚠️ Challenges Encountered

| Challenge | Solution |
|---|---|
| **Flat file normalization** | Decomposed the single CSV into a Star Schema with surrogate keys generated in Power Query |
| **Mixed-case text data** | Applied `Text.Proper` transformations in Power Query to standardize names |
| **Date intelligence setup** | Created a dedicated `DimDate` calendar table using `CALENDARAUTO()` in DAX |
| **Relationship ambiguity** | Used surrogate keys instead of natural keys to eliminate many-to-many issues |

---

## ✅ Conclusion

This Power BI solution successfully transforms **raw hospital data** into an **interactive analytical platform** that supports data-driven healthcare administration. The project demonstrates a comprehensive skill set spanning:

- ✅ Data acquisition and profiling
- ✅ ETL pipeline development with Power Query
- ✅ Relational data modeling (Star Schema)
- ✅ Advanced DAX calculations and time intelligence
- ✅ Multi-page interactive dashboard design
- ✅ Business insight extraction and recommendation formulation

The solution empowers hospital administrators to make **informed decisions** about cost management, resource allocation, and operational efficiency.

---

## 📁 Repository Structure

```
📦 powerbiproj2/
├── 📄 README.md                              ← You are here
├── 📊 endsemproject.pbix                     ← Power BI report file
├── 📋 healthcare_dataset.csv                 ← Raw dataset (55,500 records)
├── 📑 documentationpdf.pdf                   ← Full project documentation
└── 📑 DSA 3050A SS 2026 End Semester Exams_BI.pdf  ← Exam paper / requirements
```

---

## 🚀 How to Use

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/powerbiproj2.git
   ```

2. **Open the Power BI file**
   - Launch **Power BI Desktop**
   - Open `endsemproject.pbix`

3. **Refresh data (if needed)**
   - Go to **Home → Refresh**
   - Ensure `healthcare_dataset.csv` is in the same directory as the `.pbix` file

4. **Explore the dashboard**
   - Use the **page tabs** at the bottom to navigate between the three report pages
   - Interact with **slicers and filters** to drill into specific segments

---

<p align="center">
  <strong>Built with 📊 Power BI | DSA 3050A — SS 2026</strong>
</p>
