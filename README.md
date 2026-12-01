# Deloitte Australia - Data Analytics Job Simulation (Forage)

## 📌 Project Overview
This repository contains my completed work for the Deloitte Australia Data Analytics Job Simulation hosted on Forage. The simulation was designed to mimic real-world client challenges, focusing on data analysis, visualization, and forensic technology. 

I successfully completed the program, scoring **80%** on the final assessment, and gained hands-on experience with real-world business problems.

## 🛠️ Tools Used
- **Tableau:** For data visualization and building an interactive dashboard.
- **Microsoft Excel:** For data classification, logical formulas, and business analysis.

---

## 📊 Task 1: Data Analysis & Telemetry Dashboard (Tableau)
**The Client:** Daikibo (a manufacturing company with factories in Tokyo, Osaka, Berlin, and Shenzhen).
**The Goal:** Analyze one month of machine telemetry data to identify where machines were breaking down the most, and which specific machines were the culprits.

### How I Did It:
1. Imported and flattened a nested JSON telemetry file into Tableau.
2. Created a calculated field called **"Unhealthy"** (assigning a value of 10 for every unhealthy status, representing 10 minutes of downtime).
3. Built a **"Down Time per Factory"** bar chart.
4. Built a **"Down Time per Device Type"** bar chart.
5. Combined them into an interactive dashboard where clicking a factory bar filters the device type chart to show only that location's data.

### 📈 Achievements & Insights:
By building this interactive dashboard, I discovered that the **Seiko factory (Osaka)** experienced the highest total down time. Furthermore, the **Laser Welders** and **Laser Cutters** were the machines breaking most frequently at that specific location.

### 🖼️ Dashboard Screenshot
Here is the final interactive dashboard I built (showing the filter applied to the Seiko factory):

![Deloitte Tableau Dashboard](https://raw.githubusercontent.com/jerry-221/deloitte-data-analytics-forage/main/Screenshot%202026-12-01%20235138.png)

### 📁 Project Files (Task 1)
- [Click here to view/download the Tableau Workbook (.twb)](https://github.com/jerry-221/deloitte-data-analytics-forage/blob/main/deloitte-data-analytics-forage.twb)

---

## ⚖️ Task 2: Forensic Technology - Pay Equality (Excel)
**The Goal:** Investigate potential unfair pay practices across different job roles and factory locations using compensation data.

### How I Did It:
I analyzed an Excel file containing "Equality Scores" (ranging from -100 to +100, where 0 is perfectly equal). I used a nested IF statement to create a new column that classifies the scores into three categories based on strict business rules:
- **Fair:** Score between -10 and 10.
- **Unfair:** Score between -20 and -10, OR 10 and 20.
- **Highly Discriminative:** Score less than -20 OR greater than 20.

**The Excel Formula I Used:**
`=IF(AND(C2>=-10, C2<=10), "Fair", IF(OR(C2<-20, C2>20), "Highly Discriminative", "Unfair"))`

### 🏆 Achievements & Insights:
This classification system allowed me to instantly flag specific job roles and factory locations that require immediate HR intervention for pay equity issues.

### 📁 Project Files (Task 2)
- [Click here to view/download the Classified Equality Table (.xlsx)](https://github.com/jerry-221/deloitte-data-analytics-forage/blob/main/Task%205%20Equality%20Table.xlsx)

---

## 🎓 Certification
I successfully completed this simulation and earned a certificate and resume snippet from Forage. 

> *"I recently participated in Deloitte's job simulation on the Forage platform, and it was incredibly useful to understand what it might be like to be part of the team at Deloitte. I was able to analyse data and create a dashboard. I practised using Tableau and Excel and built my data analysis skills in a real-world context. Doing this program confirmed that I really enjoy working on technology problems for clients and I'm excited to apply these skills on a team at a company like Deloitte."*
