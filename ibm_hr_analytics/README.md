# IBM HR Analytics & Employee Attrition Dashboard

## Business Problem Statement
Employee turnover creates high replacement costs and disrupts team productivity. This project analyzes workforce demographics, compensation, job roles, overtime workload, and survey satisfaction scores across 1,470 employees to identify the primary drivers of attrition and highlight high-risk employee segments where targeted retention interventions will have the highest impact.

## Dataset Description & Source
* **Source:** IBM HR Analytics Employee Attrition & Performance dataset (Kaggle)
* **Size & Grain:** 1,470 rows × 35 columns (1 row per employee snapshot)
* **Key Fields:** `EmployeeNumber`, `Attrition`, `Department`, `JobRole`, `JobLevel`, `MonthlyIncome`, `OverTime`, `YearsAtCompany`, `YearsSinceLastPromotion`, `JobSatisfaction`, `WorkLifeBalance`, `Age`, `Gender`, `MaritalStatus`, and `DistanceFromHome`

## Skills Demonstrated
* **SQL (Oracle SQL Developer):** Data profiling, business-rule validation, dimensional attrition slicing, Excess Leavers & Early Attrition Share calculations, and Power BI visual reconciliation
* **Power Query (M):** Data cleaning, constant column removal, custom derived flags (`AttritionFlag`, `TenureBand`), and dimensional table shaping
* **Data Modeling:** Star Schema architecture (`FactEmployee` linked via `1:*` single-direction relationships to `DimDepartment`, `DimDemographics`, and `DimJobProfile`)
* **DAX & Power BI:** Custom KPI measures (`DIVIDE`, `CALCULATE`, `REMOVEFILTERS`), conditional formatting, and interactive 3-page executive reporting

## Key Findings & Insights
* **Overall Workforce & Attrition:** Out of **1,470** total employees, **237** left the company, representing a **16.12%** overall attrition rate and an average monthly income of **$6,503**.
* **Overtime Impact:** Overtime is the strongest attrition warning signal—employees working overtime leave at nearly **3× the rate** of non-overtime staff.
* **High-Risk Job Roles:** **Sales Representatives** experience the highest attrition rate (**~39.8%**), while **Laboratory Technicians** and **Sales Executives** contribute the largest volume of leavers.
* **Early Tenure & Satisfaction:** **43.04%** of all leavers depart within their first 2 years (`0–2 yrs` tenure band), and employees with the lowest job satisfaction (`Score = 1`) and work-life balance (`Score = 1`) show the sharpest turnover spikes.

## How to Run or View the Project
1. **SQL Analysis:** Load the raw CSV into your SQL database as `hr_employee_attrition` and run scripts `01` through `05` in sequence inside `ibm_hr_analytics/SQL/`.
2. **Power BI Report:** Open `ibm_hr_analytics/powerbi/IBM_HR_Dashboard.pbix` in **Power BI Desktop** to explore the Star Schema model and interact with all 3 report pages using the top slicer bar (`Department`, `Gender`, `OverTime`).

## Dashboard & Data Model Screenshots

### Star Schema Data Model
![Star Schema Data Model](ibm_hr_analytics/images/data_model.png)

### Page 1: Executive Overview
![Executive Overview](ibm_hr_analytics/images/01_executive_overview%20(2).png)

### Page 2: Compensation & Drivers
![Compensation & Drivers](ibm_hr_analytics/images/02_compensation_drivers.png)

### Page 3: Satisfaction & Retention Deep Dive
![Satisfaction & Retention Deep Dive](ibm_hr_analytics/images/03_satisfaction_and_retension_drive.png)
