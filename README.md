# 🚦 SPEED_EYE | Vehicle Movement & Speed Violation Analysis

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-0078D4?style=for-the-badge)
![Project Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview

SPEED_EYE is an end-to-end Data Analytics project developed entirely using Microsoft Excel to transform raw factory vehicle detection records into meaningful and actionable business insights.

The project focuses on vehicle movement monitoring, traffic pattern identification, speed violation analysis, camera detection performance, and operational reporting.

## 🖼️ Dashboard Preview

![SPEED_EYE Dashboard](Dashboard.png)

## 🎯 Project Objectives

- Analyze vehicle movement across factory locations.
- Identify peak traffic hours and daily movement patterns.
- Monitor car and truck detection activity.
- Identify vehicles and locations associated with speed violations.
- Evaluate camera detection performance.
- Develop an interactive Excel dashboard.
- Support data-driven operational decision-making.

## 💡 Why I Created This Project

Manually analyzing thousands of vehicle detection records is time-consuming and makes identifying traffic patterns, speed violations, and operational issues difficult.

I developed SPEED_EYE to simplify this process by transforming raw data into a centralized dashboard that supports traffic management, safety monitoring, operational planning, and efficient business reporting.

## 📂 Dataset Information

| Parameter | Details |
|---|---|
| Total Records | 39,106 |
| Original Data Fields | 26 |
| Helper Columns | 4 |
| Total Columns | 30 |
| Reporting Period | 8–18 November 2025 |
| Analytical Charts | 8 |
| KPI Cards | 6 |
| Slicers | 6 |
| Tool Used | Microsoft Excel |

## 📊 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Vehicle Detections | 39,106 |
| Distinct Vehicle Registrations | 6,198 |
| Vehicles Detected Exactly Once | 3,562 |
| Car Detections | 14,505 |
| Truck Detections | 24,596 |
| Unknown Vehicle Detections | 5 |
| High Speed Events | 138 |
| Over Speed Events | 19 |
| Total Speed Violations | 157 |
| Overall Speed Violation Rate | 0.40% |

## ❓ Business Questions Analyzed

1. What is the total vehicle detection count by vehicle type?
2. Which days recorded the highest and lowest vehicle activity?
3. Which hours experienced the highest vehicle movement?
4. Which factory locations recorded the highest and lowest vehicle activity?
5. Which vehicles recorded the highest speed violations?
6. Which locations recorded the highest speed violations?
7. Which cameras recorded the highest vehicle detections?
8. How do speed-status percentages compare across vehicle types?

## 🔄 End-to-End Data Analysis Workflow

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Extraction]
    B --> C[Data Understanding]
    C --> D[Data Cleaning]
    D --> E[Data Validation]
    E --> F[Helper Column Creation]
    F --> G[Data Transformation]
    G --> H[Exploratory Data Analysis]
    H --> I[PivotTable Creation]
    I --> J[KPI Calculation]
    J --> K[Dashboard Development]
    K --> L[Business Insights]
    L --> M[Final Reporting]
```

## 🧹 Data Cleaning and Preparation

- Reviewed raw vehicle detection records.
- Validated detection IDs and checked for duplicates.
- Reviewed blank, missing and NULL values.
- Checked date, time and numerical formats.
- Preserved repeated registrations representing separate detection events.
- Extracted relevant speed violation records.
- Distinguished distinct registrations from vehicles detected exactly once.
- Prepared structured data for analytical reporting.

## ⚙️ Helper Columns

| Helper Column | Purpose |
|---|---|
| DAY | Extract day from detection date |
| Hours | Extract hour from detection time |
| Camera ID | Extract short camera identifier |
| Duration Hours | Convert duration from seconds to hours |

## 🧮 Excel Functions and Techniques

- COUNTIF
- COUNTA
- TEXT
- HOUR
- IF
- IFERROR
- GETPIVOTDATA
- Percentage Calculations
- Data Filtering and Sorting
- Remove Duplicates
- Data Validation Checks
- PivotTables
- PivotCharts
- Slicers
- KPI Cards

## 📈 Dashboard Features

- Eight analytical visualizations.
- Six KPI cards.
- Six interactive slicers.
- Daily and hourly traffic analysis.
- Vehicle category distribution.
- Location-wise vehicle movement analysis.
- Camera-wise detection analysis.
- Speed violation analysis.

### Interactive Slicers

- Day
- Hour
- Vehicle Type
- Camera ID
- Speed Status
- Factory Location

## 🔍 Key Business Insights

- Trucks accounted for approximately 62.90% of total detections.
- Cars accounted for approximately 37.09% of total detections.
- The busiest hour was 08:00–08:59, recording 7,928 detections.
- Peak-hour activity represented 20.27% of total detections.
- The highest daily vehicle detection count was 5,501.
- A total of 157 speed violation events were identified.
- The overall speed violation rate was approximately 0.40%.
- The location with the highest qualifying violation count recorded 63 events.

## 🏢 Business Recommendations

- Increase traffic monitoring during peak hours.
- Review locations with high speed violation concentrations.
- Monitor repeated speed violations.
- Evaluate unusual camera detection patterns.
- Improve operational reporting through dashboard-based analysis.
- Establish periodic data quality and KPI validation checks.

## 🛠️ Tools and Technologies

- Microsoft Excel 2019
- Advanced Excel Formulas
- PivotTables and PivotCharts
- Interactive Slicers
- Data Visualization
- KPI Reporting

This project was developed entirely using Microsoft Excel without Python, SQL, Power BI or Tableau.

## 📁 Project Files

| File | Description |
|---|---|
| [Excel Workbook](speed%20eye%20veh%20movement.xlsx) | Complete Excel analysis and dashboard |
| [Project Documentation](SPEED_EYE_Project_Documentation.docx) | Detailed project documentation |
| [Dashboard Preview](Dashboard.png) | Complete dashboard screenshot |
| README.md | Project overview and methodology |

## 🚀 How to Use This Project

1. Download the Excel workbook.
2. Open it using Microsoft Excel 2019 or a compatible newer version.
3. Navigate to the DASHBOARD worksheet.
4. Explore the analytical charts and KPI cards.
5. Use slicers to explore available data categories.
6. Refer to the project documentation for detailed methodology and calculations.

## ⚠️ Data Interpretation and Limitations

- Each source record represents a detection event, not necessarily a different vehicle.
- Some speed-status values are missing.
- The overall violation rate uses all detection records as its denominator.
- Some KPI cards retain their original snapshot values when slicers are applied.
- Speed violation charts require appropriate speed-status filtering.
- The dataset represents historical activity rather than real-time monitoring.

## 🔐 Data Privacy

Confidential operational information, vehicle registrations and internal camera details must be protected before public distribution.

## 🎓 Skills Demonstrated

- Advanced Microsoft Excel
- Data Analytics
- Data Cleaning
- Data Extraction
- Data Transformation
- Exploratory Data Analysis
- Business Intelligence
- MIS Reporting
- KPI Development
- Dashboard Development
- Data Visualization
- Business Reporting
- Analytical Thinking
- Problem Solving

## 🏁 Conclusion

SPEED_EYE demonstrates how Microsoft Excel can transform large volumes of raw operational data into structured reports, interactive dashboards and actionable business insights.

This project highlights practical expertise in data preparation, analytical problem-solving, dashboard development, and data-driven decision-making.

## 👨‍💻 Author

**Harsh Dev**

Data Analytics | Advanced Excel | MIS Reporting

---

⭐ If you find this project useful, consider starring the repository.
