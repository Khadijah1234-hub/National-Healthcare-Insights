# National Healthcare Insights

  ## Executive Summary
This document provides comprehensive documentation for the National Healthcare Insights Power BI dashboard, a sophisticated analytics solution designed to track and analyze healthcare admissions, demographic patterns, and billing trends across multiple hospital facilities. The dashboard serves as a centralized platform for healthcare administrators and decision-makers to gain actionable insights from complex healthcare data.
  ## Project Overview
The National Healthcare Insights dashboard analyzes data from 55,500 patient admissions across 5 major hospital groups, processing over $25 million in billing transactions. The solution provides real-time visibility into key performance indicators including patient demographics, admission patterns, medical conditions, length of stay metrics, and financial performance by insurance provider

  ## Key Features & Capabilities
* Interactive demographic analysis with year-over-year comparisons
* Multi-dimensional filtering by medical conditions, hospitals, and time periods
*	Comprehensive billing analytics segmented by insurance providers
*	Patient flow analysis across admission types and test result categories
*	Trend analysis for weekly, monthly, and yearly patterns
  
  ## Dashboard Overview & Screenshots
  ### Page 1: Demographic Overview
The Demographic Overview page provides a comprehensive view of patient population characteristics, admission patterns by age group and blood type, and gender distribution. Key performance indicators at the top track average patient age, medical staff capacity, average length of stay, total bed capacity, and average billing amounts with year-over-year comparisons

<img width="1177" height="659" alt="Screenshot 2026-02-06 175333" src="https://github.com/user-attachments/assets/e31e4d13-22ec-49a8-96c8-a52dc4c22105" />

## Key Metrics
*	Average Age: 51.54 years (down 51.57 years from previous year)
*	Medical Staff: 40,000 (up 19.2% year-over-year)
*	Average Length of Stay: 15.52 days (down 97.9% from previous year)
*	Total Bed/Space: 400 (no change year-over-year)
*	Average Billing Amount: $25,540 (up 0.1% year-over-year)
 ## Visualizations
*	Patient Admitted by Age Group: Distribution showing highest admissions in 66+ age group (8K patients)
*	Patient Admitted by Blood Type: Can be toggled to view distribution across different blood types
*	Total Patients: 55,500 with gender breakdown (49.96% Female, 50.04% Male)
*	Patients Admitted Over Year: Trend visualization from 2020 to 2024
*	Patient Admitted By Medical Condition: Bar chart showing distribution across Arthritis, Diabetes, Hypertension, Obesity, Cancer, and Asthma
*	Medical Condition By Hospital: Heat map showing patient counts across different hospitals for various conditions

  ### Page 2: Key Trends & Patient Flow
The Key Trends page analyzes patient admission patterns by test results, admission types, length of stay by medical condition, and weekly/monthly trends. This view helps identify operational patterns and patient flow dynamics across different hospital facilities.

<img width="1173" height="659" alt="Screenshot 2026-02-06 214126" src="https://github.com/user-attachments/assets/3386a9ec-d0db-4d66-bad9-f7787eee2cf4" />

## Key Insights
*	Patient By Test Results: Balanced distribution between Abnormal (33.07%), Normal (33.36%), and Inconclusive (33.56%)
*	Patient By Admission Type: Sankey diagram showing patient flow through Elective, Urgent, and Emergency admission types
*	LOS By Medical Condition: Consistent length of stay across all conditions (approximately 15.4-15.7 days)
*	Monthly/Weekly Trends: Patient admission patterns showing variations across different days and months
### Page 3: Billing Analytics
The Billing page provides detailed financial analytics including average billing trends over time, billing amounts by insurance provider, hospital-level billing performance, and medical condition-specific billing patterns

<img width="1156" height="644" alt="Screenshot 2026-02-07 090447" src="https://github.com/user-attachments/assets/9fe98c48-43b9-467c-92b9-884f4f89e2a5" />

## Financial Metrics
*	Avg Billing Amount by Year: Line chart showing trends from 2019 to 2024 ($25,200 to $25,800)
*	Billing Amount By Insurance: Medicare ($28.87K), UnitedHealthcare ($26.35K), Blue Cross ($25.89K), Cigna ($24.09K), Aetna ($23.89K)
*	Avg Billing Amount By Hospital: Detailed performance across 5 hospital groups
*	Total: 55,500 patients with $25,539.32 average billing amount

  ## Data Model & Architecture
  Dataset Overview: 
  
<img width="1239" height="304" alt="Screenshot 2026-02-07 122755" src="https://github.com/user-attachments/assets/029d978a-66fb-415b-919b-3f4ce0829f4a" />

## Primary Data Tables
*	Patient Demographics: Contains patient age, gender, blood type, and unique identifiers
*	Admission Records: Tracks admission dates, discharge dates, admission types, and medical staff assignments
*	Medical Conditions: Links patients to diagnosed conditions with associated test results
*	Billing Transactions: Stores billing amounts, insurance provider information, and payment status
*	Hospital Facilities: Contains hospital names, locations, bed capacity, and medical staff counts
*	Date Dimension: Calendar table enabling time-based analysis with year, month, week, and day granularity

  ## Key Calculated Measures
*	Average Length of Stay (LOS): AVERAGE([Discharge Date] - [Admission Date])
*	Year-over-Year Variance: ([Current Period Value] - [Previous Year Value]) / [Previous Year Value]
*	Total Patients: DISTINCTCOUNT([Patient ID])
*	Average Billing Amount: AVERAGE([Billing Amount])
*	Gender Distribution %: DIVIDE(COUNTROWS(FILTER([Gender] = "Value")), [Total Patients])

|    |
|----|
Measure Name	DAX Formula
Total Patients	Total Patients = DISTINCTCOUNT(Admissions[Patient ID])
Average Age	Avg Age = AVERAGE(Demographics[Age])
Average LOS	Avg LOS = AVERAGE(Admissions[Length of Stay])
Avg Billing Amount	Avg Billing = AVERAGE(Billing[Billing Amount])
YoY % Change	YoY % = DIVIDE([Current Value] - [Previous Year], [Previous Year])

### Conclusion
The National Healthcare Insights dashboard represents a comprehensive business intelligence solution that transforms raw healthcare data into actionable insights. By implementing industry best practices in data modeling, visualization design, and performance optimization, this project demonstrates the ability to deliver enterprise-grade analytics solutions that drive informed decision-making.

### Donwload files here:
files: [https://drive.google.com/drive/u/0/folders/1e8ur-V-FwSVJ_v5oujbFkhmpApcO14kJ]






