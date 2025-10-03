# HR Analytics Dashboard

## 📊 Project Overview

This project is an interactive HR Analytics Dashboard built with Power BI. It is designed to provide key insights into employee attrition and workforce demographics. The dashboard allows HR managers and stakeholders to identify key factors contributing to employee turnover, understand the composition of their workforce, and make data-driven decisions to improve employee retention.

---

## 🖼️ Dashboard Preview

<img width="952" height="525" alt="image" src="https://github.com/user-attachments/assets/e2c5bc5e-8f45-4bcf-83a1-5d9494062de3" />


---

## ✨ Key Features & Insights

The dashboard provides a comprehensive view of the company's human resources data, focusing on:

* **Key Performance Indicators (KPIs):** At-a-glance metrics provide a quick summary of the most important numbers:
    * Total Employee Count
    * Total Attrition Count
    * Overall Attrition Rate
    * Average Employee Age
    * Average Years at the Company

* **Attrition Analysis:** Deep dive into the primary drivers of employee attrition, broken down by:
    * **Demographics:** Age and Gender.
    * **Compensation:** Salary brackets.
    * **Career:** Job Role, Educational Field, and Years at the Company.

* **Interactive Filtering:** The entire report can be dynamically filtered by:
    * Job Function (Human Resources, Research & Development, Sales)
    * Gender (Male, Female)

---

## 🛠️ Tools Used

* **Power BI:** For data modeling, analysis, and visualization.
* **Power Query (M Language):** For data extraction, transformation, and loading (ETL).
* **DAX (Data Analysis Expressions):** For creating custom measures and calculated columns.

---

## ⚙️ Data Transformation (ETL)

The initial dataset was processed using Power Query to ensure data quality and usability. Key transformation steps included:

* Handling missing or null values.
* Correcting data types for accurate calculations.
* Creating conditional columns to group data, such as creating Age Groups from the `Age` column.
* Merging and appending data from different sources (if applicable).

---

## 📈 DAX Measures

Several key DAX measures were created to power the visuals and KPIs. Some of the core measures include:

* **Attrition Count:** `Total Attrition = COUNTROWS(FILTER('HR_Analytics', 'HR_Analytics'[Attrition] = "Yes"))`
* **Attrition Rate:** `Attrition Rate = DIVIDE([Total Attrition], [Count of Employee], 0)`
* **Average Age:** `Average Age = AVERAGE('HR_Analytics'[Age])`

---

## 🚀 How to Use

1.  **Interact with the Slicers:** Use the buttons at the top of the report to filter the data by department or gender.
2.  **Hover for Details:** Hover over any chart element (like a bar, pie slice, or data point) to see tooltips with more specific information.
3.  **Cross-Filtering:** Clicking on a data point in one chart (e.g., a specific age group in the "Attrition by Age" chart) will filter all other visuals on the page for that selection.

---
