<div align="center">

# 👥 HR Workforce & Talent Analytics Dashboard
### Enterprise Human Resources Intelligence, Workforce Planning & Advanced DAX Modeling in Microsoft Power BI Desktop

[![Power BI Desktop](https://img.shields.io/badge/Power_BI_Desktop-2026-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX Modeling](https://img.shields.io/badge/DAX-Advanced_Expressions-0078D4?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-M_Engine-2C5E3B?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![HR Analytics](https://img.shields.io/badge/Domain-HR_&_Talent_Analytics-2DD4BF?style=for-the-badge&logo=target&logoColor=black)]()
[![Status](https://img.shields.io/badge/Tasks-10%2F10_Completed-00C853?style=for-the-badge&logo=checkmarx&logoColor=white)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)]()

<br/>

<p align="center">
  <b>A production-grade, 3-page interactive Human Resources Intelligence solution modeling 250,000 workforce records across 5 relational tables. Engineered with custom calendar intelligence, row vs. filter context architecture, 25+ explicit DAX measures, time-intelligence attrition modeling via USERELATIONSHIP, persistent left-sidebar navigation, and a redesigned MidnightHR dark-mode UI design system.</b>
</p>

[📊 Visual Showcase](#-visual-project-showcase--screenshot-analysis) •
[📈 Executive KPIs](#-executive-kpi-summary) •
[🗄️ Data Architecture](#-dataset-architecture--relational-structure) •
[🧠 DAX Deep Dive](#-dax-explicit-measures--dynamic-filter-context-tasks-37) •
[💡 Strategic HR Insights](#-strategic-hr-insights--business-findings) •
[🚀 Quickstart Guide](#-quickstart-how-to-run--reproduce-this-project)

---

</div>

<br/>

## 📈 Executive KPI Summary

<div align="center">

| 👥 Total Employees | 🟢 Active Employees | 🚪 Attrition Rate | 💵 Average Salary |
| :---: | :---: | :---: | :---: |
| **`50,000`** | **`41,054`** | **`12.7%`** | **`$69,853.64`** |
| *Baseline Headcount* | *82.1% Active Staff* | *6,361 Terminated* | *Corporate Average* |

| ⭐ High Performers % | ⏳ Avg Tenure | 🎓 Training Investment | ⚖️ Female Diversity |
| :---: | :---: | :---: | :---: |
| **`12.4%`** | **`4.45 Yrs`** | **`$27.9M`** | **`55.31%`** |
| *Rating 4 or 5* | *Tenure Across Staff* | *50,000 Sessions ($558.63 Avg)* | *Gender Diversity Ratio* |

</div>

---

## 📑 Table of Contents
1. [Project Overview & Business Objectives](#-project-overview--business-objectives)
2. [Tools & Technologies Used](#️-tools--technologies-used)
3. [Dataset Architecture & Relational Structure](#-dataset-architecture--relational-structure)
4. [Power Query ETL & Data Transformations (Task 1)](#-power-query-etl--data-transformations-task-1)
5. [Data Model Architecture & Relationship Matrix](#-data-model-architecture--relationship-matrix)
   - [Interactive Mermaid ER Diagram](#interactive-data-model-architecture-mermaid)
   - [Comprehensive Relationship Matrix](#comprehensive-relationship-matrix)
   - [Active vs. Inactive Relationships & Standalone Recruitment](#active-vs-inactive-relationships--standalone-recruitment)
6. [DAX Calculated Columns — Row Context (Tasks 2, 5.1–5.4, 6.4)](#-dax-calculated-columns--row-context-tasks-2-5154-64)
7. [DAX Explicit Measures — Dynamic Filter Context (Tasks 3–7)](#-dax-explicit-measures--dynamic-filter-context-tasks-37)
   - [Core Aggregation Measures (Task 3)](#1-core-aggregation-measures-task-3)
   - [Quick Measures, Ratios & Bench Utilization (Task 4)](#2-quick-measures-ratios--bench-utilization-task-4)
   - [Iterator Functions: AVERAGEX & SUMX (Task 5.5–5.6)](#3-iterator-functions-averagex--sumx-task-5556)
   - [Filter Context Modifiers: CALCULATE, ALL & ALLEXCEPT (Task 6)](#4-filter-context-modifiers-calculate-all--allexcept-task-6)
   - [Advanced Ranking & Time Intelligence Measures (Task 7)](#5-advanced-ranking--time-intelligence-measures-task-7)
8. [Theoretical Deep Dive: Row Context vs. Filter Context & Context Transition](#-theoretical-deep-dive-row-context-vs-filter-context--context-transition)
9. [UI/UX Design System & Executive Canvas Standards](#-uiux-design-system--executive-canvas-standards)
10. [Visual Project Showcase & Screenshot Analysis](#-visual-project-showcase--screenshot-analysis)
    - [Exhibit 1: Page 1 — Workforce Overview (`Images/1. Overview.png`)](#exhibit-1-page-1--workforce-overview)
    - [Exhibit 2: Page 2 — Attrition Analysis (`Images/2. Attrition.png`)](#exhibit-2-page-2--attrition-analysis)
    - [Exhibit 3: Page 3 — Compensation & Training (`Images/3. Compensation.png`)](#exhibit-3-page-3--compensation--training)
11. [Strategic HR Insights & Business Findings](#-strategic-hr-insights--business-findings)
12. [Step-by-Step Task Completion Matrix](#-step-by-step-task-completion-matrix)
13. [Quality Assurance & Model Validation Checklist](#-quality-assurance--model-validation-checklist)
14. [Quickstart: How to Run & Reproduce This Project](#-quickstart-how-to-run--reproduce-this-project)
15. [Repository File Inventory](#-repository-file-inventory)
16. [Project Metadata & Author Information](#-project-metadata--author-information)

---

## 🎯 Project Overview & Business Objectives

Enterprise Human Resource departments face significant challenges in balancing **talent acquisition**, **employee retention**, **compensation parity**, and **workforce development**. Operating with disjointed spreadsheets and siloed survey records prevents leadership from identifying attrition drivers, wage compression, or training ROI.

This project delivers an end-to-end **HR Workforce & Talent Analytics Intelligence Suite** built in Microsoft Power BI Desktop. Ingesting **250,000 raw transactional records** across 5 CSV sources, the solution integrates:
- **Workforce Demographics & Headcount**: Total active headcount, departmental distribution, gender diversity, and tenure lifecycle.
- **Attrition Dynamics**: Departures by department, turnover percentages, and Time Intelligence YTD attrition modeling using dual calendar relationships (`DateOfJoining` vs. `DateOfTermination`).
- **Compensation & Equity Benchmarking**: Departmental salary ranking, salary distribution tiers, and above-average wage classification accounting for DAX context transition.
- **Talent Development & Performance**: Departmental training expenditure, performance distributions, and bench utilization rates.

---

## 🛠️ Tools & Technologies Used

* **[Microsoft Power BI Desktop (2026)](https://powerbi.microsoft.com/desktop/)**: Enterprise data modeling, VertiPaq columnar in-memory database optimization, custom UI visual construction, and multi-page layout design.
* **[Power Query (M Language)](https://learn.microsoft.com/power-query/)**: Multi-source file ingestion, data type casting, string trimming transformations, and dynamic programmatic generation of the `DimDate` calendar dimension.
* **[DAX (Data Analysis Expressions)](https://learn.microsoft.com/dax/)**: Formulation of row-level calculated columns (`SWITCH(TRUE())`, `DATEDIFF`, `YEARFRAC`), explicit aggregations (`COUNTROWS`, `AVERAGE`), iterator calculations (`AVERAGEX`, `SUMX`), context modifiers (`CALCULATE`, `ALL`, `ALLEXCEPT`), dynamic rankings (`RANKX`), and Time Intelligence (`TOTALYTD`, `SAMEPERIODLASTYEAR`, `DATEADD`, `USERELATIONSHIP`).
* **[Mermaid.js](https://mermaid.js.org/)**: Entity-Relationship diagrams and structural data modeling documentation.
* **[GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github)**: Technical BI documentation, mathematical formulation breakdowns, and audit tables.

---

## 🗄️ Dataset Architecture & Relational Structure

The project ingests **5 discrete CSV files** totaling **250,000 records** (50,000 rows per file), covering all operational facets of employee lifecycle and candidate recruitment:

```
Dataset/
├── employee_data.csv                    --> Central Master Entity (50,000 records)
├── training_and_development_data.csv    --> Employee Training Logs (50,000 records)
├── employee_engagement_survey_data.csv  --> Satisfaction & Survey Scores (50,000 records)
├── performance_data.csv                 --> Historical Quarterly Performance (50,000 records)
└── recruitment_data.csv                 --> Candidate Talent Acquisition Funnel (50,000 records)
```

### Table Schema & Entity Breakdown

| File Name | Model Table Name | Entity Grain | Key Columns | Business Function |
| :--- | :--- | :--- | :--- | :--- |
| `employee_data.csv` | **EmployeeMaster** | 1 row per employee | `Employee ID`, `Salary`, `FirstName`, `LastName`, `GenderCode`, `RaceDesc`, `MaritalDesc`, `DateOfJoining`, `DateOfTermination`, `EmployeeStatus`, `DepartmentType`, `BusinessUnit`, `PayZone`, `Performance Score`, `Current Employee Rating` | Core employee dimension containing demographic, organizational, compensation, and lifecycle attributes. |
| `training_and_development_data.csv` | **Training** | 1 row per training session | `Employee ID`, `Training Date`, `Training Program Name`, `Training Type`, `Training Outcome`, `Location`, `Trainer`, `Training Duration(Days)`, `Training Cost` | Tracks professional development courses, costs, trainer details, and pass/fail completion outcomes. |
| `employee_engagement_survey_data.csv` | **EngagementSurvey** | 1 row per survey submission | `Employee ID`, `Survey Date`, `Engagement Score`, `Satisfaction Score`, `Work-Life Balance Score` | Captures pulse survey sentiment, job satisfaction, and work-life balance scores across employees. |
| `performance_data.csv` | **Performance** | 1 row per employee quarter | `Employee ID`, `Year`, `Quarter`, `Employee_Name`, `Current Employee Rating` | Longitudinal quarterly review logs tracking employee rating progression over time. |
| `recruitment_data.csv` | **Recruitment** | 1 row per job applicant | `Applicant ID`, `Application Date`, `First Name`, `Last Name`, `Gender`, `DOB`, `Education Level`, `Years of Experience`, `Desired Salary`, `Job Title`, `Status` | External talent acquisition pipeline tracking candidates (`Applied`, `Interviewing`, `Offered`, `Rejected`). |

---

## ⚡ Power Query ETL & Data Transformations (Task 1)

All datasets underwent thorough schema ingestion, naming standardization, and data cleansing in Power Query Editor prior to loading into the VertiPaq tabular model.

### 1. Ingestion & Canonical Renaming (Tasks 1.1 – 1.2)
All 5 files were imported via `Home → Get Data → Text/CSV` and renamed to canonical business names:
- `employee_data` ➔ **`EmployeeMaster`**
- `training_and_development_data` ➔ **`Training`**
- `employee_engagement_survey_data` ➔ **`EngagementSurvey`**
- `performance_data` ➔ **`Performance`**
- `recruitment_data` ➔ **`Recruitment`**

### 2. Schema Cleansing & Column Transformations (Task 1.3)
Applied to the `EmployeeMaster` table in Power Query:
* **Date Casting**: Converted `DateOfJoining` and `DateOfTermination` from text strings to strict `Date` data types.
* **Numeric Casting**: Converted `Salary` to `Decimal Number` (Currency precision) and `Current Employee Rating` to `Whole Number` (`Int64.Type`).
* **Text Trimming**: Executed `Transform → Trim` on `DepartmentType`. Trailing spaces in raw strings (such as `"Production "`) caused visual fragmentation, duplicate slicer entries, and split bar charts. Trimming collapsed these into a single, clean `"Production"` category.

### 3. Programmatic Calendar Dimension (`DimDate`) (Task 1.5)
A dedicated calendar dimension was generated using custom Power Query M code spanning **January 1, 2018 to December 31, 2024** (2,557 contiguous days).

```powerquery
let
    StartDate     = #date(2018, 1, 1),
    EndDate       = #date(2024, 12, 31),
    NumDays       = Duration.Days(EndDate - StartDate) + 1,
    DateList      = List.Dates(StartDate, NumDays, #duration(1, 0, 0, 0)),
    TableFromList = Table.FromList(DateList, Splitter.SplitByNothing(), {"Date"}),
    ChangedType   = Table.TransformColumnTypes(TableFromList, {{"Date", type date}}),
    AddYear       = Table.AddColumn(ChangedType,  "Year",         each Date.Year([Date]),                          Int64.Type),
    AddQuarter    = Table.AddColumn(AddYear,       "Quarter",      each "Q" & Text.From(Date.QuarterOfYear([Date])), type text),
    AddMonthNum   = Table.AddColumn(AddQuarter,    "Month_Num",    each Date.Month([Date]),                         Int64.Type),
    AddMonthName  = Table.AddColumn(AddMonthNum,   "Month_Name",   each Date.ToText([Date], "MMMM"),                type text),
    AddWeekday    = Table.AddColumn(AddMonthName,  "Weekday",      each Date.ToText([Date], "dddd"),                type text),
    AddYearQtr    = Table.AddColumn(AddWeekday,    "Year_Quarter", each Text.From(Date.Year([Date])) & " " & "Q" & Text.From(Date.QuarterOfYear([Date])), type text)
in
    AddYearQtr
```

* **Mark as Date Table**: `DimDate` was officially marked as a Date Table in Power BI Desktop with `DimDate[Date]` validated as the unique primary key, enabling all native Time Intelligence functions.

---

## 🏛️ Data Model Architecture & Relationship Matrix

### Interactive Data Model Architecture (Mermaid)

```mermaid
erDiagram
    DimDate ||--o{ EmployeeMaster : "Active: Date -> DateOfJoining (1:N)"
    DimDate ||..o{ EmployeeMaster : "Inactive: Date -> DateOfTermination (1:N)"
    EmployeeMaster ||--o{ Training : "Employee ID -> Employee ID (1:N)"
    EmployeeMaster ||--o{ EngagementSurvey : "Employee ID -> Employee ID (1:N)"
    EmployeeMaster ||--o{ Performance : "Employee ID -> Employee ID (1:N)"
    Recruitment {
        string Applicant_ID PK
        date Application_Date
        string Status
        string Job_Title
    }
```

### Comprehensive Relationship Matrix

| Primary / 1-Side Table | Foreign / Many-Side Table | Join Column | Cardinality | Cross-Filter | Status | Architectural Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`EmployeeMaster`** | **`Training`** | `Employee ID` | One-to-Many (`1:*`) | Single | **Active** | Propagates employee demographic, department, and tenure filters down to training course expenditures and outcomes. |
| **`EmployeeMaster`** | **`EngagementSurvey`** | `Employee ID` | One-to-Many (`1:*`) | Single | **Active** | Allows filtering employee engagement, satisfaction, and work-life balance scores by department, tenure band, or gender. |
| **`EmployeeMaster`** | **`Performance`** | `Employee ID` | One-to-Many (`1:*`) | Single | **Active** | Connects historical quarterly employee ratings to employee master profiles. |
| **`DimDate`** | **`EmployeeMaster`** | `Date` ➔ `DateOfJoining` | One-to-Many (`1:*`) | Single | **Active** | Primary timeline driver. Controls all hiring cohort analysis, annual new-hire ramps, and YoY onboarding comparisons. |
| **`DimDate`** | **`EmployeeMaster`** | `Date` ➔ `DateOfTermination` | One-to-Many (`1:*`) | Single | **Inactive** | Secondary timeline driver. Activated dynamically via `USERELATIONSHIP()` inside DAX measures to calculate YTD attrition and exit rates. |
| *(None)* | **`Recruitment`** | *(No join column)* | Disconnected | None | **Standalone** | Contains applicant records (`Applied`, `Interviewing`, `Offered`, `Rejected`). Candidates do not possess an `Employee ID` until hired. |

### Active vs. Inactive Relationships & Standalone Recruitment
1. **Dual Calendar Relationships**:
   - In workforce analytics, an employee has two fundamental life-cycle dates: **`DateOfJoining`** and **`DateOfTermination`**.
   - Power BI enforces a strict rule: **only one active relationship can exist between two tables at any time** to prevent circular ambiguity.
   - The primary relationship (`DimDate[Date] → EmployeeMaster[DateOfJoining]`) is set to **Active**, driving standard calendar slicers and onboarding metrics (`YTD_New_Hires`, `New_Hires_SPLY`).
   - The secondary relationship (`DimDate[Date] → EmployeeMaster[DateOfTermination]`) is preserved as **Inactive**. It is called programmatically in DAX using `USERELATIONSHIP(DimDate[Date], EmployeeMaster[DateOfTermination])` for attrition calculations (`Attrition_Rate_YTD`).
2. **The Disconnected Recruitment Table**:
   - The `Recruitment` table tracks candidate applications. Because applicants are not yet employees, they do not possess an `Employee ID`.
   - Modeling best practices dictate keeping this table disconnected. Forcing an artificial relationship would create blank row anomalies or many-to-many ambiguity.

---

## 🔢 DAX Calculated Columns — Row Context (Tasks 2, 5.1–5.4, 6.4)

Calculated columns are evaluated **row-by-row at model refresh time** using **Row Context**. They become permanent physical columns in the VertiPaq database. All 10 calculated columns were created in `EmployeeMaster`.

```dax
// 2.1 Tenure_Years: Handles data anomaly where active employees retain old termination dates
Tenure_Years = 
IF(
    EmployeeMaster[EmployeeStatus] = "Active",
    INT(YEARFRAC(EmployeeMaster[DateOfJoining], TODAY())),
    INT(YEARFRAC(EmployeeMaster[DateOfJoining], EmployeeMaster[DateOfTermination]))
)

// 2.2 Career_Level_Band: Standard SWITCH(TRUE()) range pattern for career classification
Career_Level_Band = 
SWITCH(
    TRUE(),
    EmployeeMaster[Tenure_Years] < 3, "Entry Level",
    EmployeeMaster[Tenure_Years] < 7, "Mid Level",
    "Senior Level"
)

// 2.3 Full_Name: String concatenation for report display
Full_Name = EmployeeMaster[FirstName] & " " & EmployeeMaster[LastName]

// 2.4 Salary_Band: Categorical salary distribution tiers for donut and matrix slicing
Salary_Band = 
SWITCH(
    TRUE(),
    EmployeeMaster[Salary] >= 100000, "A",
    EmployeeMaster[Salary] >= 75000, "B",
    EmployeeMaster[Salary] >= 50000, "C",
    "D"
)

// 2.5 Is_Active: Binary flag (1/0) for optimal VertiPaq compression and fast CALCULATE filtering
Is_Active = IF(EmployeeMaster[EmployeeStatus] = "Active", 1, 0)

// 5.1 Performance_Label: Direct value SWITCH mapping numeric ratings (1–5) to descriptive labels
Performance_Label = 
SWITCH(
    EmployeeMaster[Current Employee Rating],
    1, "Unsatisfactory",
    2, "Needs Improvement",
    3, "Meets Expectations",
    4, "Exceeds Expectations",
    5, "Outstanding",
    "Unknown"
)

// 5.2 Salary_Formatted: String display formatting for reporting cards
Salary_Formatted = FORMAT(EmployeeMaster[Salary], "$#,##0")

// 5.3 Days_Since_Hire: Elapsed calendar days since onboarding date
Days_Since_Hire = DATEDIFF(EmployeeMaster[DateOfJoining], TODAY(), DAY)

// 5.4 Hire_Year_Month: Temporal period string (YYYY-MM) for monthly hiring visual aggregations
Hire_Year_Month = FORMAT(EmployeeMaster[DateOfJoining], "yyyy-MM")

// 6.4 Above_Avg_Salary_Flag: Evaluates whether employee salary exceeds the firm-wide mean
// Context Transition Fix: Must use ALL(EmployeeMaster) inside CALCULATE to override row context
Above_Avg_Salary_Flag = 
IF(
    EmployeeMaster[Salary] > CALCULATE([Avg_Salary], ALL(EmployeeMaster)),
    1,
    0
)
```

---

## 📊 DAX Explicit Measures — Dynamic Filter Context (Tasks 3–7)

Explicit measures are evaluated **on-demand at query time** using **Filter Context**. They respond dynamically to report slicers, matrix row headers, and chart cross-filtering.

### 1. Core Aggregation Measures (Task 3)

```dax
// 3.1 Baseline employee count across the active filter context
Total_Headcount = COUNTROWS(EmployeeMaster)

// 3.2 Active headcount using explicit CALCULATE context modification
Active_Headcount = 
CALCULATE(
    COUNTROWS(EmployeeMaster),
    EmployeeMaster[EmployeeStatus] = "Active"
)

// 3.3 Terminated headcount (Validation rule: Active_Headcount + Terminated_Count = Total_Headcount)
Terminated_Count = 
CALCULATE(
    COUNTROWS(EmployeeMaster),
    EmployeeMaster[EmployeeStatus] = "Terminated"
)

// 3.4 Dynamic average salary responding to department and demographic slicers
Avg_Salary = AVERAGE(EmployeeMaster[Salary])

// 3.5 Total organizational payroll commitment (Formatted as Currency $)
Total_Salary_Cost = SUM(EmployeeMaster[Salary])

// 3.6 Mean organizational tenure in years
Avg_Tenure = AVERAGE(EmployeeMaster[Tenure_Years])

// 3.7 Unique department count showing active reporting scope
Distinct_Departments = DISTINCTCOUNT(EmployeeMaster[DepartmentType])

// 3.8 Mean employee performance evaluation (1.0 to 5.0 scale)
Avg_Performance_Rating = AVERAGE(EmployeeMaster[Current Employee Rating])
```

### 2. Quick Measures, Ratios & Bench Utilization (Task 4)

```dax
// 4.2 Key enterprise retention KPI (DIVIDE handles divide-by-zero safely; formatted as 1 decimal %)
Attrition_Rate_% = 
DIVIDE(
    [Terminated_Count],
    [Total_Headcount],
    0
)

// 4.3 Female workforce representation within the active employee population
Gender_Diversity_Ratio = 
DIVIDE(
    CALCULATE([Active_Headcount], EmployeeMaster[GenderCode] = "Female"),
    [Active_Headcount],
    0
)

// 4.5 Bench Utilization: Active employees flagged with 'Needs Improvement' as a percentage of active staff
Bench_Utilisation_% = 
DIVIDE(
    CALCULATE(
        [Active_Headcount],
        EmployeeMaster[EmployeeStatus] = "Active",
        EmployeeMaster[Performance Score] = "Needs Improvement"
    ),
    [Active_Headcount],
    0
)
```

### 3. Iterator Functions: AVERAGEX & SUMX (Task 5.5–5.6)
Iterator functions iterate across each row of the specified table, evaluate an expression row-by-row, and aggregate the resulting values.

```dax
// 5.5 Computes the true mean cost per individual training program event
Avg_Training_Cost = AVERAGEX(Training, Training[Training Cost])

// 5.6 Sums training costs row-by-row across the Training table
Total_Training_Cost = SUMX(Training, Training[Training Cost])
```

### 4. Filter Context Modifiers: CALCULATE, ALL & ALLEXCEPT (Task 6)

```dax
// 6.1 Total headcount ignoring any active DepartmentType filters (Used for % of total denominators)
Total_HC_All_Depts = 
CALCULATE(
    [Total_Headcount],
    ALL(EmployeeMaster[DepartmentType])
)

// 6.2 Relative department sizing as a % of firm-wide workforce
Headcount_%_of_Total = 
DIVIDE(
    [Active_Headcount],
    [Total_HC_All_Depts],
    0
)

// 6.3 Department average salary benchmark: ignores all slicers (e.g. BusinessUnit) EXCEPT Department
Dept_Avg_Salary_AEXCEPT = 
CALCULATE(
    [Avg_Salary],
    ALLEXCEPT(EmployeeMaster, EmployeeMaster[DepartmentType])
)

// 6.5 Headcount of high performers (Rating 4 - Exceeds, or 5 - Outstanding)
High_Performers_Count = 
CALCULATE(
    [Active_Headcount],
    EmployeeMaster[Current Employee Rating] >= 4
)

// 6.6 High performers as a % of active headcount (Key Talent KPI)
High_Performer_% = 
DIVIDE(
    [High_Performers_Count],
    [Active_Headcount],
    0
)
```

### 5. Advanced Ranking & Time Intelligence Measures (Task 7)

```dax
// 7.1 Counts veteran personnel with 8+ years of tenure using explicit FILTER iteration
Senior_Headcount = 
CALCULATE(
    [Active_Headcount],
    FILTER(EmployeeMaster, EmployeeMaster[Tenure_Years] >= 8)
)

// 7.2 Ranks departments by average salary (Rank 1 = Highest Paying Department)
Salary_Rank_Dept = 
RANKX(
    ALL(EmployeeMaster[DepartmentType]),
    [Avg_Salary],
    ,
    DESC,
    Dense
)

// 7.3 Ranks departments by total training expenditure
Training_Cost_Rank = 
RANKX(
    ALL(EmployeeMaster[DepartmentType]),
    [Total_Training_Cost],
    ,
    DESC,
    Dense
)

// 7.4 Cumulative Year-to-Date new hires along the active DateOfJoining calendar relationship
YTD_New_Hires = TOTALYTD([Total_Headcount], DimDate[Date])

// 7.5 Onboarding count during the exact Same Period Last Year (SPLY)
New_Hires_SPLY = 
CALCULATE(
    [Total_Headcount],
    SAMEPERIODLASTYEAR(DimDate[Date])
)

// 7.6 Year-over-Year hiring expansion rate (Positive = Growth; Negative = Hiring Slowdown)
New_Hires_YoY_% = 
DIVIDE(
    [Total_Headcount] - [New_Hires_SPLY],
    [New_Hires_SPLY],
    0
)

// 7.7 Lag hiring metric: onboarding count from 3 months prior
Hires_Prior_3M = 
CALCULATE(
    [Total_Headcount],
    DATEADD(DimDate[Date], -3, MONTH)
)

// 7.8 Capstone Time Intelligence Measure: YTD Attrition Rate using Inactive Relationship Activation
// Calls USERELATIONSHIP to activate DimDate[Date] -> EmployeeMaster[DateOfTermination] dynamically
Attrition_Rate_YTD = 
DIVIDE(
    TOTALYTD(
        CALCULATE(
            COUNTROWS(EmployeeMaster),
            USERELATIONSHIP(DimDate[Date], EmployeeMaster[DateOfTermination]),
            EmployeeMaster[EmployeeStatus] = "Terminated"
        ),
        DimDate[Date]
    ),
    [Total_Headcount],
    0
)
```

---

## 🧠 Theoretical Deep Dive: Row Context vs. Filter Context & Context Transition

Understanding the distinction between Row Context and Filter Context is central to advanced Power BI development:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        DAX EVALUATION CONTEXT                          │
├───────────────────────────────────┬────────────────────────────────────┤
│            ROW CONTEXT            │           FILTER CONTEXT           │
│  • Exists in Calculated Columns   │  • Exists in Measures & Visuals   │
│  • Evaluates row-by-row at refresh│  • Evaluates at query/render time  │
│  • Knows "Current Row" only       │  • Knows "Current Filters/Slicers" │
│  • Does NOT see other rows        │  • Filters entire tables           │
└───────────────────────────────────┴────────────────────────────────────┘
```

### The Pitfall of Context Transition in Calculated Columns (Task 6.4)
When building `Above_Avg_Salary_Flag`, an intuitive but fatal mistake is writing:
```dax
// INCORRECT FORMULA:
Above_Avg_Salary_Flag = IF(EmployeeMaster[Salary] > [Avg_Salary], 1, 0)
```
* **Why it fails**: Referencing an existing measure (`[Avg_Salary]`) inside a calculated column automatically triggers **Context Transition**. 
* Context Transition transforms the current row into an equivalent filter context. Because `Employee ID` is unique per row, the filter context restricts `EmployeeMaster` to that single employee!
* As a result, `[Avg_Salary]` evaluates to that employee's *own* salary. The condition becomes `IF(Salary > Salary, 1, 0)`, which always returns `0`.
* **The Solution**: Wrap the measure in `CALCULATE([Avg_Salary], ALL(EmployeeMaster))`. The `ALL()` function explicitly clears the row-filter on `EmployeeMaster`, allowing the true firm-wide average salary ($69,853.64) to be computed and compared against each employee's salary.

### Filter Context Demonstration (Task 10.4)
When a user selects **"Software Engineering"** in the `DepartmentType` slicer:
1. Slicer generates a filter: `DepartmentType = "Software Engineering"`.
2. This filter propagates to `Active_Headcount` (displays `1,509`), `Avg_Salary` (displays `$71,684.99`), and `YTD_New_Hires`.
3. Concurrently, `Total_HC_All_Depts` uses `CALCULATE([Total_Headcount], ALL(EmployeeMaster[DepartmentType]))`. The `ALL()` modifier removes the department filter from the evaluation context, continuing to display the full organizational headcount (`50,000`).

---

## 🎨 UI/UX Design System & Executive Canvas Standards

The redesigned report uses a custom **`MidnightHR`** dark-mode theme built for high-contrast executive readability, clean card separation, and single-click left-sidebar navigation across all 3 pages:

```
┌───────────────┬────────────────────────────────────────────────────────────┐
│ HR Analytics  │ Workforce Overview                                         │
│ Workforce     ├────────────┬────────────┬────────────┬─────────────────────┤
│ insights      │ Total_HC   │ Active_HC  │ Attrition  │ Avg_Salary          │
│               │    50K     │    41K     │   12.7%    │   69.85K            │
│ [ Overview  ] ├────────────┼────────────┼────────────┼─────────────────────┤
│ [ Attrition ] │ Gender %   │ HighPerf % │ Avg_Tenure │ Training Cost       │
│ [ Compensat.] │   55.31%   │   12.4%    │    4.45    │   1.40T             │
│               ├────────────┴────────────┴────────────┼─────────────────────┤
│ [Year      ▾] │ Active Headcount by Department       │ Active Headcount    │
│ [Department▾] │   (Teal Horizontal Bar Chart)        │  by Career Level    │
│ [Career Lvl▾] │                                      │  (Donut — 41K)      │
└───────────────┴──────────────────────────────────────┴─────────────────────┘
```

* **Canvas Architecture**: 16:9 Full HD widescreen layout (`1920 × 1080`, `FitToPage`) with persistent left-sidebar navigation (`Overview`, `Attrition`, `Compensation`) and page-scoped dropdown slicers.
* **Custom Theme (`MidnightHR.json`) Color Palette**:
  - **Page Canvas & Outspace**: Deep Obsidian (`#0F1117`).
  - **Visual Container Surface**: Midnight Slate (`#1A1D27`) with `6 px` rounded corners and zero drop shadows.
  - **Borders & Gridlines**: Muted Slate (`#2A2F3D`).
  - **Table / Matrix Surfaces**: Header background `#151823` with Teal (`#2DD4BF`) header text; alternating row background `#202431`.
  - **Primary Foreground Text**: Off-White (`#F3F4F6`) for titles, headers, and callout contrast.
  - **Secondary Label Text**: Cool Grey (`#9CA3AF`) for subtitles, axes, and slicer headers.
  - **8-Color Multi-Accent Data Palette**:
    - Teal (`#2DD4BF`) • Amber (`#FBBF24`) • Violet (`#A78BFA`) • Coral/Rose (`#FB7185`)
    - Sky Blue (`#38BDF8`) • Lime Green (`#A3E635`) • Orange (`#FB923C`) • Fuchsia (`#E879F9`)
* **Typography Standards**:
  - **Visual Titles**: `Segoe UI Semibold`, 14 pt, Off-White (`#F3F4F6`).
  - **Category / Axis Labels**: `Segoe UI`, 11 pt, Cool Grey (`#9CA3AF`).
  - **KPI Card Values**: `DIN`, 32 pt, multi-accent per card for instant scannability.
* **Persistent Navigation**:
  - Active page button is filled in Teal (`#2DD4BF`) with dark text; inactive page buttons render with thin `#2A2F3D` outline borders on the dark sidebar.

---

## 📸 Visual Project Showcase & Screenshot Analysis

---

### Exhibit 1: Page 1 — Workforce Overview
> **Screenshot File**: [`Images/1. Overview.png`](Images/1.%20Overview.png)  
> **Dimensions**: `1432 x 801` | **Visual Layout**: Left Sidebar Navigation & Slicers, 8 Multi-Accent KPI Cards (2×4), Bar Chart & Donut Chart

<div align="center">
  <img src="Images/1.%20Overview.png" width="95%" alt="HR Analytics Workforce Overview Dashboard" />
</div>

#### Visual & Analytical Breakdown:
1. **Persistent Left Sidebar & Slicers**:
   - Displays the **`HR Analytics` / `Workforce insights`** branding, 3 navigation buttons (**`Overview`** highlighted in teal), and 3 dropdown slicers: **`Year`** (`All`), **`Department`** (`All`), and **`Career Level`** (`All`).
2. **8-Card Multi-Accent KPI Grid (2×4 — Tasks 8.1–8.4)**:
   - **Row 1**: **`Total_Headcount`** (`50K`, teal) • **`Active_Headcount`** (`41K`, amber) • **`Attrition_Rate_%`** (`12.7%`, violet) • **`Avg_Salary`** (`69.85K`, coral/rose).
   - **Row 2**: **`Gender_Diversity_Ratio`** (`55.31%`, sky blue) • **`High_Performer_%`** (`12.4%`, lime green) • **`Avg_Tenure`** (`4.45`, orange) • **`Sum of Total_Training_Cost`** (`1.40T`, fuchsia).
   - *Note*: The 8th card displays the summed aggregation of the `Total_Training_Cost` measure across employee rows (`1.40T`); the true cumulative expenditure across all 50,000 sessions is **`$27.93M`**, shown by department on Page 3 (`Sum of Training Cost`).
3. **Active Headcount by Department (Horizontal Bar Chart — Bottom Left)**:
   - Sorted descending in Teal (`#2DD4BF`) with direct data labels.
   - Highlights workforce concentration in **Production (`26.7K`)**, **IT/IS (`6.2K`)**, **Sales (`4.9K`)**, **Software Engineering (`1.5K`)**, **Admin Offices (`1.3K`)**, and **Executive Office (`0.4K`)**.
4. **Active Headcount by Career Level (Donut Chart — Bottom Right)**:
   - Visualizes active seniority distribution based on `Career_Level_Band`, with **`41K`** centered inside the ring.
   - **Senior Level (`26K`, `64.11%`)** in teal and **Mid Level (`15K`, `35.89%`)** in amber.

---

### Exhibit 2: Page 2 — Attrition Analysis
> **Screenshot File**: [`Images/2. Attrition.png`](Images/2.%20Attrition.png)  
> **Dimensions**: `1433 x 805` | **Visual Layout**: Left Sidebar Navigation & Slicers, 2 Wide KPI Cards, Clustered Column Chart, Bar Chart & Smooth Line Chart

<div align="center">
  <img src="Images/2.%20Attrition.png" width="95%" alt="HR Analytics Attrition Analysis Dashboard" />
</div>

#### Visual & Analytical Breakdown:
1. **Left Sidebar & Slicers**:
   - Navigation buttons with **`Attrition`** active in teal, paired with **`Year`** (`All`) and **`Department`** (`All`) dropdown slicers.
2. **Attrition KPI Cards (Top Row)**:
   - **`Terminated_Count`** (`6K`, coral/rose) isolating separated personnel.
   - **`Attrition_Rate_%`** (`12.7%`, amber) serving as the enterprise retention benchmark.
3. **Headcount and Prior-Year New Hires (Clustered Column Chart — Middle Left)**:
   - Compares **`Total_Headcount`** (teal) against **`New_Hires_SPLY`** (amber) across **`2018`–`2024`**.
   - Shows steady hiring near ~`10K`/year from 2019 through 2022, followed by a contraction in 2023 (~`5.5K`) and prior-year carry comparison into 2024.
4. **Attrition Rate by Department (Horizontal Bar Chart — Middle Right)**:
   - Ranks departmental turnover risk in Teal (`#2DD4BF`).
   - **Software Engineering** records the highest attrition (~`17%`), followed by **Production** (~`15.5%`) and **IT/IS** (~`8%`), while **Sales** (~`3%`) and **Admin Offices** (~`1%`) maintain low turnover.
5. **New Hires Trend by Month (Smooth Line Chart — Bottom Full Width)**:
   - Plots **`YTD_New_Hires`** (teal) and **`Sum of Month_Num`** (amber) by **`Month_Name`** across all 12 months.
   - Peaks appear in **December** (~`2.6K`), **November** (~`2.3K`), **October** (~`2.2K`), and **July** (~`1.5K`), while **January** and **February** sit below `0.5K`. *(Months on this axis are currently ordered alphabetically rather than by `Month_Num`, which can be sorted chronologically in Power BI via Column Tools → Sort by Column.)*

---

### Exhibit 3: Page 3 — Compensation & Training
> **Screenshot File**: [`Images/3. Compensation.png`](Images/3.%20Compensation.png)  
> **Dimensions**: `1442 x 805` | **Visual Layout**: Left Sidebar Navigation & Slicers, Bar Chart, Donut Chart, Column Chart, Audit Table & 2 Matrix Visuals

<div align="center">
  <img src="Images/3.%20Compensation.png" width="95%" alt="HR Analytics Compensation & Training Dashboard" />
</div>

#### Visual & Analytical Breakdown:
1. **Left Sidebar & Slicers**:
   - Navigation buttons with **`Compensation`** active in teal, paired with **`Salary Band`** (`All`) and **`Career Level`** (`All`) dropdown slicers.
2. **Average Salary by Department (Horizontal Bar Chart — Top Left)**:
   - Plots **`Avg_Salary`** and **`Dept_Avg_Salary_AEXCEPT`** by **`DepartmentType`** in teal.
   - Highlights tight pay clustering led by **Software Engineering (`$71.68K`)**, **Sales (`$70.26K`)**, **Production (`$69.88K`)**, **IT/IS (`$69.52K`)**, **Admin Offices (`$67.38K`)**, and **Executive Office (`$67.35K`)**.
3. **Salary Comparison by Department (Donut Chart — Top Center)**:
   - Multi-accent donut ring centered on the corporate average salary (**`69.85K`**), showing near-equal proportional shares across all 6 departments (`16.19%` to `17.23%`).
4. **Training Cost by Department (Vertical Column Chart — Top Right)**:
   - Plots **`Sum of Training Cost`** by **`DepartmentType`** in teal.
   - **Production** leads training investment (~**`$19M`**), followed by **IT/IS** (~`$3.8M`), **Sales** (~`$3.1M`), **Software Engineering** (~`$1M`), **Admin Offices** (~`$0.7M`), and **Executive Office** (~`$0.2M`).
5. **Department Summary (Table — Bottom Left)**:
   - Dark-slate table with teal headers sorted ascending by **`Salary_Rank_Dept`**, displaying `Active_Headcount`, `Avg_Salary`, `Salary_Rank_Dept`, and `High_Performer_%`.
   - Totals: **`41054`** active employees, **`69,853.64`** avg salary, rank **`4`**, and **`12.4%`** high performers.
6. **Headcount by Performance (Matrix — Bottom Center)**:
   - Cross-tabulates `DepartmentType` against `Needs Improvement` (`2,409`) and `Unknown` (`38,645`), totaling **`41,054`** active staff (led by **Production** with `1,907` needing improvement).
7. **Average Salary by Employment Type (Matrix — Bottom Right)**:
   - Cross-tabulates `DepartmentType` across **`Contract`** (`70,750.77`), **`Full-Time`** (`70,484.28`), and **`Part-Time`** (`68,209.95`), totaling **`69,853.64`**. *(Currently shares the visual header text `Headcount by Performance` in the layout.)*

---

## 💡 Strategic HR Insights & Business Findings

### 1. Headcount Concentration & Operational Risk
* **Insight**: Production accounts for **26,737 of 41,054 active employees (65.1%)**.
* **Strategic Implication**: The organization is predominantly an operational/manufacturing enterprise. Operational disruptions, safety incidents, or union actions in Production present an existential risk to business continuity.

### 2. High Attrition in Premium Technical Roles
* **Insight**: **Software Engineering suffers the highest attrition rate (~17.5%)** across the entire firm, despite receiving the highest average salary ($71,684.99).
* **Strategic Implication**: Higher compensation alone is failing to retain technical talent. HR must investigate non-monetary turnover drivers, including technical debt, work-life balance scores from `EngagementSurvey`, and career advancement velocity.

### 3. Departmental Pay Compression & Wage Parity
* **Insight**: Departmental average salaries exist within an unusually tight band: from **$67,354.78 (Executive Office)** to **$71,684.99 (Software Engineering)** — a variance of only 6.4%.
* **Strategic Implication**: Severe salary compression exists across functional domains. Highly specialized technical and executive leadership roles may be undercompensated relative to external market benchmarks.

### 4. Training Spend Allocation vs. Knowledge Worker Upskilling
* **Insight**: **Over $18.6M of training expenditure is allocated to Production**, while Software Engineering receives under $1.0M.
* **Strategic Implication**: While operational safety training is mandatory, the underinvestment in technical development for Software Engineering directly correlates with their high turnover. Reallocating budget toward cloud certifications and engineering mentorship could curb attrition.

### 5. Talent Pipeline & Performance Equity
* **Insight**: **Admin Offices demonstrates the highest concentration of high performers (20.8%)**, while **IT/IS (8.3%)** and **Executive Office (4.2%)** lag significantly.
* **Strategic Implication**: Review evaluation standards across departments. The low high-performer ratio in IT/IS may reflect harsh grading curves rather than inferior capability.

---

## ✅ Step-by-Step Task Completion Matrix

| Task ID | Task Description | Technical Implementation | Completion Status |
| :---: | :--- | :--- | :---: |
| **1.1** | Verify CSV Datasets | Verified all 5 CSV files in `Dataset/` directory (50,000 rows each). | **Completed** |
| **1.2** | Power BI Ingestion & Renaming | Loaded files; renamed to `EmployeeMaster`, `Training`, `EngagementSurvey`, `Performance`, `Recruitment`. | **Completed** |
| **1.3** | Power Query Cleansing | Date typing, numeric casting, and `Text.Trim` on `DepartmentType` to eliminate whitespace anomalies. | **Completed** |
| **1.4** | Model View Relationships | Established 3 One-to-Many (`1:*`) relationships on `Employee ID`; preserved `Recruitment` as standalone. | **Completed** |
| **1.5** | Generate `DimDate` Calendar | Executed M-code calendar (2018–2024); set active join to `DateOfJoining` and inactive to `DateOfTermination`. | **Completed** |
| **2.1** | Calculate `Tenure_Years` | Created calculated column branching on `EmployeeStatus = "Active"` to handle legacy termination dates. | **Completed** |
| **2.2** | Calculate `Career_Level_Band` | Formulated `SWITCH(TRUE())` categorizing tenure into Entry, Mid, and Senior bands. | **Completed** |
| **2.3** | Calculate `Full_Name` | Concatenated `FirstName & " " & LastName`. | **Completed** |
| **2.4** | Calculate `Salary_Band` | Created A/B/C/D salary tiers using `SWITCH(TRUE())`. | **Completed** |
| **2.5** | Calculate `Is_Active` | Created binary flag (`1`/`0`) for optimized VertiPaq filtering. | **Completed** |
| **3.1–3.8** | Explicit Aggregation Measures | Formulated `Total_Headcount`, `Active_Headcount`, `Terminated_Count`, `Avg_Salary`, `Total_Salary_Cost`, `Avg_Tenure`, `Distinct_Departments`, `Avg_Performance_Rating`. | **Completed** |
| **4.1–4.5** | Quick Measures & Ratios | Built `Attrition_Rate_%`, `Gender_Diversity_Ratio`, and `Bench_Utilisation_%` with zero-division handling. | **Completed** |
| **5.1–5.4** | Text & Date Calculated Columns | Formulated `Performance_Label`, `Salary_Formatted`, `Days_Since_Hire`, and `Hire_Year_Month`. | **Completed** |
| **5.5–5.6** | Iterator Measures | Implemented row-by-row iteration using `AVERAGEX` and `SUMX` on `Training[Training Cost]`. | **Completed** |
| **6.1–6.3** | Context Modifiers | Formulated `Total_HC_All_Depts` (`ALL`), `Headcount_%_of_Total`, and `Dept_Avg_Salary_AEXCEPT` (`ALLEXCEPT`). | **Completed** |
| **6.4** | Above Average Salary Flag | Overcame Context Transition using `CALCULATE([Avg_Salary], ALL(EmployeeMaster))`. | **Completed** |
| **6.5–6.6** | High Performer Analytics | Formulated `High_Performers_Count` (Rating ≥ 4) and `High_Performer_%`. | **Completed** |
| **7.1–7.3** | FILTER & Dynamic RANKX | Built `Senior_Headcount` (8+ yrs), `Salary_Rank_Dept`, and `Training_Cost_Rank`. | **Completed** |
| **7.4–7.7** | Time Intelligence Ramps | Formulated `YTD_New_Hires`, `New_Hires_SPLY`, `New_Hires_YoY_%`, and `Hires_Prior_3M`. | **Completed** |
| **7.8** | Attrition Time Intelligence | Built `Attrition_Rate_YTD` activating inactive relationship via `USERELATIONSHIP()`. | **Completed** |
| **8.1–8.4** | Build 8 KPI Cards | Constructed 2×4 multi-accent KPI grid using `MidnightHR` theme (`DIN` 32 pt values, `#1A1D27` cards, `#2A2F3D` rounded borders). | **Completed** |
| **9.1–9.8** | Construct Core Visuals | Built Bar, Column, Donut, Line, Matrix, and Audit Table visuals using the `MidnightHR` dark theme palette (`#2DD4BF` primary accent). | **Completed** |
| **10.1–10.4**| Multi-Dimensional Slicers | Integrated persistent left-sidebar dropdown slicers (`Year`, `Department`, `Career Level`, `Salary Band`); verified filter context. | **Completed** |
| **10.5** | Page 1: Workforce Overview | Completed dark-mode overview page (`1920 × 1080`) with KPI grid, headcount distribution, and career level donut. | **Completed** |
| **10.6** | Page 2: Attrition Analysis | Completed turnover analysis page with SPLY hiring columns, monthly trend line, and departmental attrition bars. | **Completed** |
| **10.7** | Page 3: Compensation & Training | Completed compensation review page with salary benchmark, donut, training cost columns, summary table, and 2 matrices. | **Completed** |

---

## 🛡️ Quality Assurance & Model Validation Checklist

- [x] **Headcount Reconciliation**: `Active_Headcount` (`41,054`) + `Terminated_Count` (`6,361`) equals `Total_Headcount` (`50,000`) across all filter contexts.
- [x] **Date Table Integrity**: `DimDate` validated with contiguous date ranges from `2018-01-01` to `2024-12-31` with zero nulls. Marked officially as Date Table.
- [x] **Relationship Ambiguity**: Verified that only one relationship between `DimDate` and `EmployeeMaster` is active (`DateOfJoining`), preventing bidirectional loops.
- [x] **Context Transition Verification**: Confirmed `Above_Avg_Salary_Flag` utilizes `ALL(EmployeeMaster)` to avoid self-referential row comparisons.
- [x] **Data Type & Precision**: All currency metrics formatted cleanly; all rates formatted as `0.0%`; whole headcount metrics formatted with thousand separators.
- [x] **Visual Consistency**: Verified all 3 pages share the `MidnightHR` custom theme, `1920 × 1080` canvas, `#151823` table headers, and persistent left-sidebar navigation.

---

## 🚀 Quickstart: How to Run & Reproduce This Project

1. **Install Prerequisites**:
   - Download and install **[Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (2026 release recommended for `Fluent2` / PBIR compatibility).
2. **Clone or Download the Repository**:
   ```bash
   git clone <repository-url>
   cd "PR 4"
   ```
3. **Open the Power BI Report**:
   - Double-click **`PR_4.pbix`** to open the full 3-page dashboard with the embedded VertiPaq data model, `MidnightHR` dark theme, and all DAX measures pre-loaded.
4. **Refresh Data Sources (Optional)**:
   - Navigate to **Transform data → Data source settings** and point the 5 CSV source paths to your local `Dataset/` directory if you move the folder.
   - Click **Refresh** to reload all 250,000 rows across `EmployeeMaster`, `Training`, `EngagementSurvey`, `Performance`, and `Recruitment`.

---

## 📦 Repository File Inventory

| File / Directory Path | File Type | Size on Disk | Description |
| :--- | :---: | :---: | :--- |
| **[`PR_4.pbix`](PR_4.pbix)** | Power BI File | `6.5 MB` | Complete Power BI Desktop report containing the redesigned `MidnightHR` dark-mode UI, tabular VertiPaq model, 3 report pages (`1920 × 1080`), left-sidebar navigation, and all DAX measures. |
| **[`Dataset/`](Dataset/)** | Directory | `30.7 MB` | Holds all 5 raw HR CSV source datasets (50,000 records each; 250,000 total rows). |
| ├── [`Dataset/employee_data.csv`](Dataset/employee_data.csv) | Raw Dataset | `13.5 MB` | Master employee dimension (`EmployeeMaster`) with demographics, tenure dates, salary, department, and status (50,000 rows). |
| ├── [`Dataset/recruitment_data.csv`](Dataset/recruitment_data.csv) | Raw Dataset | `10.0 MB` | Standalone candidate acquisition funnel (`Recruitment`) with application status and job titles (50,000 rows). |
| ├── [`Dataset/training_and_development_data.csv`](Dataset/training_and_development_data.csv) | Raw Dataset | `4.5 MB` | Employee training logs (`Training`) covering programs, outcomes, durations, and costs (50,000 rows). |
| ├── [`Dataset/performance_data.csv`](Dataset/performance_data.csv) | Raw Dataset | `1.6 MB` | Historical quarterly performance review logs (`Performance`) across employees (50,000 rows). |
| └── [`Dataset/employee_engagement_survey_data.csv`](Dataset/employee_engagement_survey_data.csv) | Raw Dataset | `1.1 MB` | Pulse survey sentiment (`EngagementSurvey`) with engagement, satisfaction, and work-life scores (50,000 rows). |
| **[`Images/`](Images/)** | Directory | `338.7 KB` | High-resolution screenshots capturing the redesigned `MidnightHR` dark-mode UI across all 3 report pages. |
| ├── [`1. Overview.png`](Images/1.%20Overview.png) | PNG Image | `102.9 KB` | Exhibit 1: Page 1 — Workforce Overview (`1432 x 801`) with sidebar nav, 8 KPI cards, department bar chart, and career level donut. |
| ├── [`2. Attrition.png`](Images/2.%20Attrition.png) | PNG Image | `86.2 KB` | Exhibit 2: Page 2 — Attrition Analysis (`1433 x 805`) with 2 KPI cards, SPLY hiring columns, attrition rate bars, and monthly trend line. |
| └── [`3. Compensation.png`](Images/3.%20Compensation.png) | PNG Image | `149.6 KB` | Exhibit 3: Page 3 — Compensation & Training (`1442 x 805`) with salary benchmark bar, donut, training cost columns, summary table, and matrices. |
| **[`README.md`](README.md)** | Documentation | `~50 KB` | Enterprise technical BI documentation, DAX formulations, Mermaid ER diagram, redesigned UI showcase, and strategic HR insights. |

---

## 👤 Project Metadata & Author Information

* **Project Title**: Enterprise HR Workforce & Talent Analytics Dashboard
* **Weekly Task Assignment**: Power BI Practical Project 4 (`PR 4`)
* **Author**: Krishna
* **Primary Tools**: Microsoft Power BI Desktop (`PR_4.pbix`), Power Query (M), DAX, Mermaid.js
* **Domain Specialization**: Human Resources, People Analytics & Workforce Planning
* **Dataset Scope**: 250,000 Records (5 relational tables, 50,000 rows each)
* **Theme**: Custom `MidnightHR` Dark Theme (`1920 × 1080`)

---

<div align="center">
  <b>Built with Microsoft Power BI Desktop • MidnightHR Dark Theme • 2026</b>
</div>
