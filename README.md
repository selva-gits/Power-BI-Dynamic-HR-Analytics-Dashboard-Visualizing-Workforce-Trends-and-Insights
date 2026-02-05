# 📊 Power-BI-Dynamic-HR-Analytics-Dashboard-Visualizing-Workforce-Trends-and-Insights

## 🧾 Project Description
The **Power BI HR Analysis Dashboard** is a beginner-friendly, real-time business intelligence project designed to transform raw employee data into meaningful insights.  
This dashboard enables HR teams and management to analyze **workforce composition, hiring trends, attrition, and employee demographics** through interactive and visually rich reports.

The project demonstrates a complete **end-to-end BI workflow**, starting from data connection and transformation to dashboard publishing and sharing using Power BI Service.

---

## 🎯 Project Objectives
- Analyze employee headcount and attrition trends
- Understand workforce distribution by gender, age, department, and location
- Enable dynamic filtering and drill-down analysis
- Provide a clean, interactive, and user-friendly HR dashboard
- Demonstrate practical usage of Power BI, DAX, and Power Query

---

## 📂 Dataset Information
The project uses an Excel file named **Employee Sample Data** containing the following fields:

- Employee ID  
- Full Name  
- Job Title  
- Department  
- Business Unit  
- Gender  
- Age  
- Hire Date  
- End Date  
- Salary  
- Bonus Percentage  
- Country  
- City  

📌 *Note: End Date is blank for active employees and populated for resigned employees.*

---

## 🛠️ Tools & Technologies
- **Microsoft Power BI Desktop**
- **Power BI Service**
- **Microsoft Excel (Data Source)**
- **DAX (Data Analysis Expressions)**
- **Power Query Editor**

---

## 🔄 Project Workflow

### 1️⃣ Data Connection & Preparation
- Loaded Excel data using **Get Data → Excel Workbook**
- Renamed the report page to **HR Analysis**
- Applied a custom background using Canvas Background settings
- Verified data types and cleaned data using Power Query

---

### 2️⃣ Dashboard Visualizations
The dashboard includes the following visuals:

- **Card Visual**
  - Total Employee Headcount
- **Line Chart**
  - Year-on-Year Hiring Trend
  - Attrition Trend using Secondary Axis
- **Donut Chart**
  - Gender Distribution
- **Clustered Bar Chart**
  - Age Group Distribution
  - Job Title-wise Headcount
- **Decomposition Tree**
  - Employee Count by Country
  - Employee Count by Business Unit

---

### 3️⃣ DAX Measures Implemented
The following DAX measures were created to support dynamic analysis:

```DAX
Total_Count = COUNTA(EmployeeData[Gender])

Total Male Head Count =
COUNTAX(
    FILTER(EmployeeData, EmployeeData[Gender] = "Male"),
    EmployeeData[Employee ID]
)

Total Female Head Count =
COUNTAX(
    FILTER(EmployeeData, EmployeeData[Gender] = "Female"),
    EmployeeData[Employee ID]
)

Male Percentage =
DIVIDE([Total Male Head Count], [Total_Count])

Female Percentage =
DIVIDE([Total Female Head Count], [Total_Count])
```

---

### 4️⃣ Interactivity & User Experience
Slicers added for:
- Business Unit
- Country
- Job Title (Dropdown)
- Date slicer using Hire Date with Between option

Additional features:
- Reset Filters button implemented using Bookmarks
- Clean UI with consistent formatting and alignment

---

### 5️⃣ Last Refresh Date
Created using Power Query with:
```M
DateTime.LocalNow()
```
- Displayed on the dashboard using a Card visual
- Indicates the most recent data refresh time

---

### 6️⃣ Summary Page
A separate Summary Page provides:
- Project overview
- Data source information
- Navigation button to the main HR dashboard

---

### 7️⃣ Data Refresh & Publishing
- Updating the Excel source file and clicking **Refresh** updates all visuals automatically
- Dashboard is published to **Power BI Service**
- Dashboard can be securely shared with users via email

---

## ⭐ Key Features
- Interactive HR analytics dashboard
- Dynamic slicers and drill-down visuals
- Real-time refresh capability
- DAX-based calculated measures
- Beginner-friendly and industry-relevant design

---

## 📚 Learning Outcomes
- Practical understanding of Power BI dashboard development
- Hands-on experience with DAX and Power Query
- Real-world HR analytics implementation
- End-to-end business intelligence project deployment

---

## 📸 Screenshots
| Overview | Detail | Insights |
| --- | --- | --- |
| ![HR Dashboard Overview](Picture1.png) | ![Department & Gender View](Picture2.png) | ![Attrition & Hiring Trends](Picture3.png) |

> Tip: Click the image thumbnails in GitHub to view each screenshot at full resolution.

---

## 🚀 Future Enhancements
- Integration with SQL Server database for real-time data
- Python/R integration for advanced analytics
- Predictive analytics for attrition forecasting
- Mobile-optimized dashboard layout
- Automated email reports using Power Automate

---

## 📜 License
This project is intended for educational purposes and is free to modify and distribute.

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

---

**⭐ If you find this project helpful, please consider giving it a star!**
