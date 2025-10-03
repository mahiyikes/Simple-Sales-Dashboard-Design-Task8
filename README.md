\# **Task 8 – Sales Dashboard (Power BI)**



\## 📌 **Project Overview :**



This project is a simple **sales dashboard** built in Power BI.  

It analyzes sales performance by \*\*Month\*\*, \*\*Region\*\*, and \*\*Category\*\*, using the `Superstore\_Sales.csv` dataset.  



The dashboard helps track:

\- Total Sales \& Profit

\- Profit Margin %

\- Sales trends over time

\- Sales by Region

\- Sales by Category

\- Top-performing segments with slicers for interactivity



---



\## 📂 **Files Included**



\- \*\*Task8\_Sales\_Dashboard.pbix\*\* → Main Power BI dashboard file  

\- \*\*Superstore\_Sales.csv\*\* → Dataset used for analysis  

\- \*\*dashboard.pdf\*\* → Exported PDF version of the dashboard  

\- \*\*insights.txt\*\* → 3–4 short insights from the analysis  

\- \*\*README.md\*\* → This file  



---



\## ⚙️ **Steps to Reproduce**



1\. Open \*\*Power BI Desktop\*\* on your system.  

2\. Load the dataset:  

&nbsp;  - Go to \*\*Home → Get Data → Text/CSV\*\*  

&nbsp;  - Select `Superstore\_Sales.csv`  

&nbsp;  - Click \*\*Transform Data\*\* to clean the data.  



3\. Perform basic cleaning:  

&nbsp;  - Convert `Order Date` → Date type  

&nbsp;  - Convert `Sales` \& `Profit` → Decimal/Number type  

&nbsp;  - Create a new column `MonthYear = Date.ToText(\[Order Date], "MMM-yyyy")`  

&nbsp;  - Remove duplicates/nulls if any  



4\. Create a \*\*Date Table\*\* with DAX:  

&nbsp;  ```dax

&nbsp;  Date =

&nbsp;  VAR MinDate = MINX(ALL('Sales'), 'Sales'\[Order Date])

&nbsp;  VAR MaxDate = MAXX(ALL('Sales'), 'Sales'\[Order Date])

&nbsp;  RETURN

&nbsp;  ADDCOLUMNS(

&nbsp;    CALENDAR(MinDate, MaxDate),

&nbsp;    "Year", YEAR(\[Date]),

&nbsp;    "MonthNumber", MONTH(\[Date]),

&nbsp;    "MonthName", FORMAT(\[Date],"MMMM"),

&nbsp;    "MonthYear", FORMAT(\[Date],"MMM-yyyy"),

&nbsp;    "YearMonthSort", YEAR(\[Date])\*100 + MONTH(\[Date])

&nbsp;  )



5\. Sort MonthYear by YearMonthSort in Data view.

6\. Create a relationship: Date\[Date] → Sales\[Order Date].

7\. Add measures for KPIs: 

Total Sales = SUM('Sales'\[Sales])

Total Profit = SUM('Sales'\[Profit])

Profit Margin % = DIVIDE(\[Total Profit],\[Total Sales],0)



8\. Build visuals:



* Cards → Total Sales, Total Profit, Profit Margin
* Line Chart → Sales by MonthYear
* Bar Chart → Sales by Region
* Donut Chart → Sales by Category
* Slicers → Region, Category
* Table → Top 10 products/segments



9\. Export dashboard:



* File → Export → PDF
* Or use Snipping Tool for screenshot



**📊 Insights :-** 



1. The West region contributed the highest sales, ~X% of total.
2. The technology category had strong revenue but lower profit margins.
3. Sales peaked in Aug-2024 with a Y% growth vs July.
4. Overall profit margin is Z%, with some categories underperforming.





