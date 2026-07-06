# Apex Global HR Analytics Dashboard

## 📊 Project Overview
An advanced, corporate-level Power BI HR Analytics Dashboard designed for regional managers and executive leadership at **Apex Global**. This project delivers critical data-driven insights into workforce dynamics, payroll metrics, attendance patterns, and strategic recruitment across the GCC region (including Saudi Arabia and UAE).

---

## 🛠️ Data Architecture & Modeling
The project utilizes a highly optimized Star Schema configuration to ensure maximum performance and seamless data drilling:

*   **Fact Tables:**
    *   `FactPayroll`: Tracks monthly salaries, bonuses, allowances, and deductions.
    *   `FactAttendance`: Logs employee daily presence, leave days, shifts, and overtime hours.
*   **Dimension Tables:**
    *   `DimEmployees`: Contains employee demographic profiles, tenure groups, and active/inactive status.
    *   `DimCalendar`: A comprehensive, continuous date table enabling robust Time Intelligence.
    *   `DimDepartments` & `DimLocations`: Segmenting organizational structure across operations, HR, maintenance, and sales.

---

## 🧠 Advanced DAX Measures & Technical Solutions

### 1. Attrition YTD (Year-to-Date)
To solve the complex challenge of calculating historical attrition without a dedicated operational "Exit Date" column in the master employee file, a robust contextual filtering approach was implemented:

```dax
Attrition YTD = 
TOTALYTD(
    CALCULATE(
        COUNTROWS(DimEmployees),
        DimEmployees[Status] = "Inactive",
        FactPayroll
    ),
    DimCalendar[Date]
)


Attrition Rate % = DIVIDE([Attrition YTD], [Total Employees], 0)


🛡️ Enterprise Security & Data Governance (RLS)

To maintain strict corporate confidentiality and meet localized compliance standards across the GCC, Row-Level Security (RLS) was configured dynamically within Power BI Service:

    Saudi Manager Role: Filters DimLocations to display data exclusively for operations within Saudi Arabia.

    UAE Manager Role: Filters DimLocations to isolate data strictly for UAE operations.

    HR Department Role: Uses direct filtering on the security context to isolate department-wide analytics seamlessly:
    Code snippet

    [Department ID] = 1


🚀 Deployment & Cloud Management

    Dedicated Workspace: Deployed independently into the Apex Global Analytics cloud workspace to isolate corporate data from legacy environments like Mega Forge.

    Data Automation: Configured Scheduled Refresh within Power BI Service tied to the GCC Regional Time Zone (GMT+3) to ensure executives start their business day with automated, up-to-date daily data pipelines.

    User Experience Enhancements: Built-in responsive Mobile Layouts, synchronized global slicers, dynamic cross-filtering visualizations, and unified styling tailored for strategic HR review meetings.
