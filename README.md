<div align="center">

# 👥 Accenture India HR Workforce Analytics Dashboard

### 📊 Workforce Overview • Attrition & Retention • Compensation • Performance & Promotion • Executive Summary

<img src="https://img.shields.io/badge/POWER_BI-Interactive_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
<img src="https://img.shields.io/badge/HR-Analytics-A100FF?style=for-the-badge">
<img src="https://img.shields.io/badge/REPORT-5_Pages-460073?style=for-the-badge">
<img src="https://img.shields.io/badge/DATA_MODEL-11_Tables-287A68?style=for-the-badge">

**👨‍💼 HR Data → 📈 Workforce KPIs → 🧩 People Insights → 💡 Smarter Talent Decisions**

</div>

---

## 📑 Table of Contents

- [✨ Project Overview](#-project-overview)
- [🎯 Business Objectives](#-business-objectives)
- [🖼️ Dashboard Preview](#️-dashboard-preview)
- [📌 Key Metrics & Measures](#-key-metrics--measures)
- [🔍 Analysis Highlights](#-analysis-highlights)
- [🗃️ Data Model](#️-data-model)
- [🎛️ Filters & Interactivity](#️-filters--interactivity)
- [🎨 Dashboard Design](#-dashboard-design)
- [🛠️ Tools & Technologies](#️-tools--technologies)
- [▶️ How to Use](#️-how-to-use)
- [📁 Project Structure](#-project-structure)
- [🧠 Skills Demonstrated](#-skills-demonstrated)
- [🚀 Future Improvements](#-future-improvements)
- [👩‍💻 Author](#-author)

---

## ✨ Project Overview

The **Accenture India HR Workforce Dashboard** is a five-page Power BI report built to explore workforce, attrition, compensation, performance, and promotion data in one place. It turns raw HR tables into an interactive, easy-to-scan report so that HR teams and business leaders can understand who works in the organisation, why people leave, how people are paid, and how talent grows.

The report is built on a star-schema data model with **11 tables** (dimension and fact tables) and is organised into five pages:

| # | Page | Focus |
|---|---|---|
| 1 | 👥 **Workforce Overview** | Headcount, gender ratio, department and location distribution, workforce trend |
| 2 | 🚪 **Attrition & Retention** | Attrition rate, exit tenure, retention, attrition by department and level |
| 3 | 💰 **Compensation Analytics** | Payroll, average / median / highest salary, salary by grade and department |
| 4 | ⭐ **Performance & Promotion** | Performance ratings, high performers, promotion rate, training completion |
| 5 | 🏆 **Executive Summary** | Leadership-level snapshot combining the most important KPIs |

> 💡 **Main Power BI File:** `Accenture_dashboard.pbix`

---

## 🎯 Business Objectives

The dashboard is designed to help answer questions such as:

- 👥 How many employees do we have, and how are they spread across departments, job levels, and cities?
- ⚖️ What is the gender ratio across the workforce and across levels?
- 🚪 How many people have left, what is the attrition rate, and which groups are most affected?
- ⏳ What is the average tenure at the time of exit?
- 💰 What is the total payroll, and how do average, median, and highest salaries compare across grades and departments?
- ⭐ Who are the high performers, and how does performance relate to experience and pay?
- 📈 What is the promotion rate, and how many employees are covered by training programmes?
- 🏆 What does the overall people picture look like at executive level?

---

## 🖼️ Dashboard Preview

### 👥 Page 1: Workforce Overview

<p align="center">
<img src="Output/1.%20WORKFORCE%20OVERVIEW.png" alt="Workforce Overview Dashboard" width="100%">
</p>

This page gives a complete picture of the current workforce through KPI cards and interactive visuals.

**Key elements:**
- 🔢 KPI cards such as **Total Employees**, **Active Employees**, and **Gender Ratio (M:F)**
- 🏢 Column chart for headcount by department
- 🗺️ Map showing the geographic spread of employees by city
- 📈 Line chart showing workforce trend over time
- 🍩 Donut chart for workforce composition
- 📋 Detail table (matrix) for department-wise numbers
- 🎛️ Slicers for Department, City, Gender, Job Level, and more

### 🚪 Page 2: Attrition & Retention

<p align="center">
<img src="Output/2.%20ATTRITION%20%26%20RETENTION.png" alt="Attrition and Retention Dashboard" width="100%">
</p>

This page focuses on employee exits and retention.

**Key elements:**
- 🔢 KPI cards: **Total Attrition**, **Attrition Rate %**, **Retention Rate**, **Avg Exit Tenure**
- 📊 Column and bar charts comparing attrition across departments and levels
- 📉 Line chart for attrition trend over time
- 🧩 Treemap showing which groups contribute most to attrition
- 🍩 Donut chart for attrition breakdown
- 🗺️ Map for city-wise attrition
- 📋 Detail table for exit-level data
- 🎛️ Slicers for Department, Gender, Job Level, City, and more

### 💰 Page 3: Compensation Analytics

<p align="center">
<img src="Output/3.%20COMPENSATION%20ANALYTICS.png" alt="Compensation Analytics Dashboard" width="100%">
</p>

This page analyses payroll and salary distribution.

**Key elements:**
- 🔢 KPI cards: **Total Payroll**, **Avg Salary (LPA)**, **Median Salary (LPA)**, **Highest Salary (LPA)**
- 📊 Column and bar charts for salary by department, grade, and job level
- 🔵 Scatter chart comparing experience with salary
- 🍩 Donut chart for payroll or salary-band share
- 🗺️ Map for city-wise compensation
- 📋 Detail table for salary breakdown
- 🎛️ Slicers for Department, Gender, Job Level, and City

### ⭐ Page 4: Performance & Promotion

<p align="center">
<img src="Output/4.%20PERFORMANCE%20%26%20PROMOTION.png" alt="Performance and Promotion Dashboard" width="100%">
</p>

This page shows how performance, training, and career growth connect.

**Key elements:**
- 🔢 KPI cards: **Avg Performance Rating**, **High Performers**, **Promotion Rate %**, **Training Completion %**
- 📊 Column and bar charts for ratings and promotions by department and level
- 🍩 Donut chart for rating distribution
- 🗺️ Map for city-wise performance
- 📋 Detail table for employee-level performance data
- 🎛️ Slicers for Department, Gender, Job Level, and City

### 🏆 Page 5: Executive Summary

<p align="center">
<img src="Output/5.%20EXECUTIVE%20SUMMARY.png" alt="Executive Summary Dashboard" width="100%">
</p>

This page brings the most important numbers together for senior stakeholders.

**Key elements:**
- 🔢 Five headline KPI cards covering workforce, attrition, pay, and performance
- 🔻 Funnel chart showing the recruitment / hiring stages
- 🧩 Treemap for composition by department or business unit
- 🔵 Scatter chart linking key people metrics
- 🗺️ Map showing the national footprint
- 📋 Summary table for quick reference

---

## 📌 Key Metrics & Measures

| Measure | What it shows |
|---|---|
| 👥 **Total Employees** | Total number of employees in the current filter context |
| ✅ **Active Employees** | Employees currently working in the organisation |
| ⚖️ **Gender Ratio (M:F)** | Ratio of male to female employees |
| 🚪 **Total Attrition** | Number of employees who have left |
| 📉 **Attrition Rate %** | Share of employees who have left |
| 🔒 **Retention Rate** | Share of employees retained |
| ⏳ **Avg Exit Tenure** | Average years of service at the time of exit |
| 💰 **Total Payroll** | Total salary cost of the workforce |
| 💵 **Avg Salary (LPA)** | Average annual salary in lakhs per annum |
| 📊 **Median Salary (LPA)** | Middle salary value, less affected by outliers |
| 🏅 **Highest Salary (LPA)** | Top salary in the selected group |
| ⭐ **Avg Performance Rating** | Average rating across employees |
| 🌟 **High Performers** | Count of employees with top performance ratings |
| 📈 **Promotion Rate %** | Share of employees promoted |
| 🎓 **Training Completion %** | Share of assigned training that was completed |
| 🧑‍💼 **New Hires** | Number of employees recently joined |

---

## 🔍 Analysis Highlights

These are the kinds of insights the report is built to surface. Exact values update with the data and with the filters selected.

- 🏢 **Department mix:** Compare headcount across departments and spot the largest teams.
- 🗺️ **Location spread:** See which cities hold the biggest share of the workforce, attrition, and payroll.
- 🚪 **Where attrition is highest:** Identify departments, job levels, and tenure groups with the highest exit rates.
- ⏳ **Exit tenure:** Understand how long employees stay before leaving.
- 💰 **Pay structure:** Compare average, median, and highest salaries to see how pay is distributed across grades.
- 🔵 **Experience vs. salary:** Check whether pay grows with years of experience.
- ⭐ **Performance and promotion:** Link high performers with promotion rate and training completion.
- 🔻 **Hiring funnel:** Follow candidates through each recruitment stage on the Executive Summary.

---

## 🗃️ Data Model

The report uses a **star schema** built from 11 CSV files.

### 📐 Dimension Tables

| Table | Description |
|---|---|
| `DimDate` | Calendar table for time-based analysis |
| `DimDepartment` | Departments and business units |
| `DimEmployee` | Employee details such as gender and experience |
| `DimJobLevel` | Job levels and grades |
| `DimLocation` | Cities and locations |

### 📊 Fact Tables

| Table | Description |
|---|---|
| `FactWorkforce` | Employee headcount and status records |
| `FactAttrition` | Employee exits and exit tenure |
| `FactCompensation` | Salary and payroll data |
| `FactPerformance` | Ratings, high performers, and promotions |
| `FactRecruitment` | Candidates and hiring stages |
| `FactTraining` | Training assignment and completion |

### 🔗 Relationships

Dimension tables connect to fact tables through key columns (for example date, employee, department, job level, and location) in **one-to-many** relationships, so filters from slicers flow from the dimensions to every fact table.

---

## 🎛️ Filters & Interactivity

The report includes slicers and navigation to explore the data from many angles:

- 🏢 **Department** and **Business Unit**
- 🏙️ **City / Location**
- ⚧ **Gender**
- 🪜 **Job Level** and **Grade**
- 📅 **Financial Year**, **Quarter**, and **Month**
- ⏳ **Tenure Group** and **Salary Band**

Other interactive features:

- 🧭 **Page navigator** on the left sidebar to switch between the five pages
- 🔄 **Cross-filtering:** selecting a bar, slice, or map point updates the other visuals on the page
- 📋 **Detail tables** that respond to the current filter context

---

## 🎨 Dashboard Design

The report follows a consistent corporate style inspired by Accenture's brand:

- 🟣 Dark purple sidebar with navigation icons
- 🟪 Purple accent colours for headers, selected items, and highlights
- ⬜ Clean white visual containers on a light background
- 🔢 KPI cards with icons for quick scanning
- 🎛️ Slicers grouped neatly for convenient filtering
- 🗺️ Map visuals for geographic insight
- 🧭 Identical layout across all pages for a smooth user experience

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Report design and data visualisation |
| **Power Query** | Data import, cleaning, and transformation |
| **DAX** | Measures and analytical calculations |
| **CSV Dataset Files** | Source data (11 files) |
| **Image Assets** | Sidebar icons, KPI icons, and logo used in the layout |

---

## ▶️ How to Use

### 💻 Requirements

- Microsoft Power BI Desktop (latest version recommended)
- `Accenture_dashboard.pbix`

### 🚀 Steps

1. Download or clone this repository.
2. Open `Accenture_dashboard.pbix` in **Power BI Desktop**.
3. If prompted, refresh the data or update the source path to the `Dataset` folder.
4. Start on **Workforce Overview** to understand the current workforce.
5. Use the sidebar navigator to move to **Attrition & Retention**, **Compensation Analytics**, **Performance & Promotion**, and **Executive Summary**.
6. Apply slicers to focus on a department, city, gender, or job level.
7. Click on chart elements to cross-filter the other visuals.
8. Clear the slicers to return to the overall view.

---

## 📁 Project Structure

```text
📦 Accenture_dashboard
│
├── 📊 Accenture_dashboard.pbix
├── 📄 README.md
│
├── 📁 Assets                      # Icons, logo, and design images
│
├── 📁 Dataset                     # 11 source CSV files
│   ├── DimDate.csv
│   ├── DimDepartment.csv
│   ├── DimEmployee.csv
│   ├── DimJobLevel.csv
│   ├── DimLocation.csv
│   ├── FactAttrition.csv
│   ├── FactCompensation.csv
│   ├── FactPerformance.csv
│   ├── FactRecruitment.csv
│   ├── FactTraining.csv
│   └── FactWorkforce.csv
│
└── 📁 Output                      # Dashboard screenshots
    ├── 1. WORKFORCE OVERVIEW.png
    ├── 2. ATTRITION & RETENTION.png
    ├── 3. COMPENSATION ANALYTICS.png
    ├── 4. PERFORMANCE & PROMOTION.png
    └── 5. EXECUTIVE SUMMARY.png
```

---

## 🧠 Skills Demonstrated

- 📊 Multi-page Power BI dashboard development
- 🧹 Data cleaning and transformation with Power Query
- 🗃️ Star-schema data modelling and relationships
- 🧮 DAX measures for KPIs, rates, and ratios
- 👥 HR and workforce analytics
- 🚪 Attrition and retention analysis
- 💰 Compensation and payroll analysis
- ⭐ Performance and promotion analysis
- 🔻 Recruitment funnel analysis
- 🗺️ Geographic analysis with map visuals
- 🎛️ Slicers, cross-filtering, and page navigation
- 🎨 Dashboard layout and corporate-style design
- 💡 Communicating insights through business visuals

---

## 🚀 Future Improvements

- 🔮 Add attrition prediction using Python / machine learning
- 📱 Create a mobile-optimised layout
- 🔐 Add row-level security for department heads
- 🔔 Add alerts for attrition or payroll thresholds
- 📅 Connect to a live HR data source for automatic refresh

---

## 👩‍💻 Author

<div align="center">

### 🌟 Aastha Chodvadiya

**Aspiring Data Analyst | Power BI Developer 📊**

`📊 Power BI` · `📈 Data Analytics` · `📗 Excel` · `🧮 DAX`

**Project File:** `Accenture_dashboard.pbix`

</div>

---

<div align="center">

### 👥 Turn HR data into meaningful people insights. 🚀

**📊 Workforce • 🚪 Attrition • 💰 Compensation • ⭐ Performance • 🏆 Executive View**

</div>
