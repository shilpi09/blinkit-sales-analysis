<div align="center">



\# 🛒 Blinkit Sales Analysis Dashboard



<img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black" alt="Power BI">

<img src="https://img.shields.io/badge/Excel-Data%20Source-217346?style=for-the-badge\&logo=microsoftexcel\&logoColor=white" alt="Excel">

<img src="https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge" alt="DAX">

<img src="https://img.shields.io/badge/Status-Completed-28A745?style=for-the-badge" alt="Status">

<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License">



<br><br>



<a href="img/01\_dashboard\_overview.png">

&#x20; <img src="img/01\_dashboard\_overview.png" alt="Blinkit Sales Dashboard" width="95%">

</a>



<em>📊 Blinkit — India's Last Minute App | Sales Performance Dashboard</em>



<br><br>



<strong>An end-to-end Power BI sales analysis of Blinkit's retail operations across 17 outlets</strong>



<em>Item performance • Outlet insights • Customer ratings • Fat content analysis • Establishment trends</em>



</div>



\---



\## 📑 Table of Contents



\- \[About This Project](#about-this-project)

\- \[Problem Statement](#problem-statement)

\- \[Dataset Description](#dataset-description)

\- \[KPIs \& DAX Measures](#kpis--dax-measures)

\- \[Dashboard Components](#dashboard-components)

\- \[Key Insights](#key-insights)

\- \[Project Structure](#project-structure)

\- \[Technical Stack](#technical-stack)

\- \[How to Use](#how-to-use)

\- \[Screenshots Gallery](#screenshots-gallery)

\- \[Author](#author)

\- \[License](#license)



\---



\## 🎯 About This Project



This project is a \*\*comprehensive Power BI sales analysis\*\* of \*\*Blinkit\*\* — India's last-minute grocery delivery app. The dashboard visualizes item-level and outlet-level performance across \*\*17 outlets\*\*, \*\*16 item types\*\*, and \*\*3 outlet size categories\*\* (Small, Medium, High).



The analysis delivers:

\- 💰 \*\*KPI cards\*\* — Total Sales, Avg Sales, Total Items, Avg Rating

\- 📦 \*\*Item Type analysis\*\* — which categories drive revenue

\- 🏬 \*\*Outlet analysis\*\* — size, location, type, and establishment trends

\- 🥗 \*\*Fat content comparison\*\* — Low Fat vs Regular sales

\- 🎛️ \*\*Interactive filter panel\*\* — dynamic drill-downs



> 💡 This dashboard helps stakeholders identify top-selling categories, understand outlet performance by tier, and optimize inventory allocation across store sizes.



\---



\## ❓ Problem Statement



This project answers six core business questions for Blinkit:



| # | Question |

|---|----------|

| 1 | \*\*What is the total revenue, average sales, and product count across all outlets?\*\* |

| 2 | \*\*Which item types (Fruits \& Veg, Snack Foods, Household, etc.) generate the most sales?\*\* |

| 3 | \*\*How do outlet sizes (Small, Medium, High) and location tiers (Tier 1/2/3) affect sales?\*\* |

| 4 | \*\*Which outlet type (Grocery Store vs Supermarket Type 1/2/3) performs best?\*\* |

| 5 | \*\*Do Low Fat or Regular items have higher sales volume?\*\* |

| 6 | \*\*What is the sales trend across outlet establishment years (2012–2022)?\*\* |



\---



\## 📊 Dataset Description



\*\*File:\*\* `Blinkit\_Data.xlsx`  

\*\*Sheet:\*\* Blinkit Sales Data (raw + processed)



\### 🗂️ Column Dictionary



| Column | Type | Description |

|--------|------|-------------|

| `Item Fat Content` | Text | Low Fat / Regular |

| `Item Identifier` | Text | Unique SKU ID (e.g., FDS13, FDK51) |

| `Item Type` | Text | 16 types (Fruits \& Veg, Snack Foods, etc.) |

| `Item Visibility` | Decimal | Shelf visibility score (0–1) |

| `Item Weight` | Decimal | Product weight (kg) |

| `Sales` | Decimal | Total sales per item-outlet combo |

| `Rating` | Integer | Customer rating (1–5) |

| `Outlet Identifier` | Text | Unique outlet ID (e.g., OUT017, OUT010) |

| `Outlet Location Type` | Text | Tier 1 / Tier 2 / Tier 3 |

| `Outlet Size` | Text | Small / Medium / High |

| `Outlet Type` | Text | Grocery Store / Supermarket Type1/2/3 |

| `Outlet Establishment Year` | Integer | Year outlet opened (2012–2022) |



\### 📈 Data Characteristics



| Metric | Value |

|--------|-------|

| \*\*Total Outlets\*\* | 17 |

| \*\*Item Types\*\* | 16 |

| \*\*Outlet Sizes\*\* | 3 (Small, Medium, High) |

| \*\*Outlet Tiers\*\* | 3 (Tier 1, 2, 3) |

| \*\*Outlet Types\*\* | 4 (Grocery, Supermarket T1/T2/T3) |

| \*\*Total Sales\*\* | 1.20M |

| \*\*Total Items\*\* | 8.52K |

| \*\*Avg Rating\*\* | 3.92 |



\---



\## 📐 KPIs \& DAX Measures



<div align="center">

&#x20; <img src="img/02\_kpi\_cards.png" alt="KPI Cards" width="80%">

&#x20; <br>

&#x20; <em>🎯 Executive KPI Cards — Total Sales, Avg Sales, Total Items, Avg Rating</em>

</div>



\### 📊 Core KPIs



| KPI | Value | Definition |

|-----|-------|-----------|

| \*\*Total Sales\*\* | 1.20M | Sum of all sales across outlets |

| \*\*Avg Sales\*\* | 140.99 | Mean sales per item-outlet combo |

| \*\*Total Items\*\* | 8.52K | Count of distinct item identifiers |

| \*\*Avg Rating\*\* | 3.92 | Mean customer rating (out of 5) |



\### 🧮 DAX Measures



```dax

\-- Total Sales

Total Sales = SUM(Blinkit\[Sales])



\-- Average Sales

Avg Sales = AVERAGE(Blinkit\[Sales])



\-- Total Items

Total Items = COUNTROWS(Blinkit)



\-- Average Rating

Avg Rating = AVERAGE(Blinkit\[Rating])



\-- Total Outlets

Total Outlets = DISTINCTCOUNT(Blinkit\[Outlet Identifier])

```



\---



\## 📱 Dashboard Components



\### 🏠 Page 1 — Main Dashboard Overview



<div align="center">

&#x20; <img src="img/01\_dashboard\_overview.png" alt="Dashboard Overview" width="95%">

&#x20; <br>

&#x20; <em>📊 Full Dashboard Overview (Page 1)</em>

</div>



\*\*Layout includes:\*\*

\- 🎯 \*\*KPI Cards\*\* (top left)

\- 🥧 \*\*Outlet Size donut\*\* — Small, Medium, High split

\- 📊 \*\*Outlet Location bar\*\* — Tier 1 / 2 / 3 breakdown

\- 📦 \*\*Item Type chart\*\* — 16 categories ranked by sales

\- 🥗 \*\*Fat Content donut\*\* — Low Fat vs Regular

\- 📈 \*\*Outlet Establishment line\*\* — 2012 to 2022 trend

\- 📋 \*\*Outlet Type matrix\*\* — Grocery vs Supermarket T1/T2/T3



\### 🎛️ Filter Panel



<div align="center">

&#x20; <img src="img/09\_filter\_panel.png" alt="Filter Panel" width="30%">

&#x20; <br>

&#x20; <em>🎛️ Interactive Filter Panel</em>

</div>



\- \*\*Outlet Location Type\*\* — All / Tier 1 / Tier 2 / Tier 3

\- \*\*Item Type\*\* — All / 16 categories

\- \*\*Outlet Size\*\* — All / Small / Medium / High



\### 📈 Establishment Trend \& Outlet Types



<div align="center">

&#x20; <img src="img/06\_outlet\_establishment.png" alt="Outlet Establishment" width="85%">

&#x20; <br>

&#x20; <em>📈 Sales by Outlet Establishment Year (2012–2022)</em>

</div>



<br>



<div align="center">

&#x20; <img src="img/08\_outlet\_type\_table.png" alt="Outlet Type Table" width="85%">

&#x20; <br>

&#x20; <em>📋 Outlet Type Comparison — Sales, Items, Avg Sales, Rating</em>

</div>



\### 📦 Item Type \& Fat Content



<div align="center">

&#x20; <img src="img/03\_item\_type\_analysis.png" alt="Item Type" width="85%">

&#x20; <br>

&#x20; <em>📊 Top-Selling Item Categories</em>

</div>



<br>



<div align="center">

&#x20; <img src="img/07\_fat\_content\_analysis.png" alt="Fat Content" width="60%">

&#x20; <br>

&#x20; <em>🥗 Low Fat vs Regular Item Sales</em>

</div>



\---



\## 💡 Key Insights



\### 🛒 Item Category Performance

\- \*\*Fruits \& Vegetables\*\* dominate sales — consumers buy fresh produce most frequently.

\- \*\*Snack Foods\*\* and \*\*Household\*\* follow as strong second and third categories.

\- \*\*Seafood\*\* and \*\*Breakfast\*\* are the lowest-performing categories.



\### 🏪 Outlet Size Matters

\- \*\*Small outlets\*\* generate the \*\*highest sales\*\* (42.3%) — likely due to density in urban areas.

\- \*\*High-sized outlets\*\* contribute only \*\*20.72%\*\* — despite larger floor area.

\- \*\*Medium outlets\*\* fall in between at 37%.



\### 🌍 Location Tier Analysis

\- \*\*Tier 3 locations\*\* (smaller cities) generate the \*\*highest sales\*\* (472K, \~39%).

\- \*\*Tier 1 locations\*\* (metros) contribute the \*\*lowest\*\* (336K, \~28%).

\- This suggests Blinkit's strong presence in tier 2/3 cities.



\### 🏬 Outlet Type Dominance

\- \*\*Supermarket Type1\*\* is the \*\*clear leader\*\* — 65.6% of total sales (787.55K).

\- \*\*Grocery Store\*\*, \*\*Supermarket Type2\*\*, and \*\*Type3\*\* each contribute 11–13%.

\- \*\*Grocery Store\*\* has the highest \*\*Avg Rating (3.93)\*\* despite lowest sales.



\### 🥗 Fat Content Preference

\- \*\*Regular items\*\* sell \*\*nearly 2× more\*\* than Low Fat (776.3K vs 425.36K).

\- Suggests customers prioritize taste/price over health for everyday items.



\### 📈 Establishment Trends

\- \*\*2018 was the peak year\*\* — new outlets established that year generated \*\*205K\*\* sales.

\- \*\*2012\*\* (earliest outlets) had lowest sales — possibly smaller initial footprint.



\---



\## 🗂️ Project Structure



```

blinkit-sales-analysis/

├── README.md

├── Blinkit\_Data.xlsx

├── Blinkit\_Sales\_Dashboard.pbix

├── Blinkit\_Sales\_Dashboard.pdf

├── LICENSE

├── .gitignore

└── img/

&#x20;   ├── 01\_dashboard\_overview.png

&#x20;   ├── 02\_kpi\_cards.png

&#x20;   ├── 03\_item\_type\_analysis.png

&#x20;   ├── 04\_outlet\_size\_analysis.png

&#x20;   ├── 05\_outlet\_location\_analysis.png

&#x20;   ├── 06\_outlet\_establishment.png

&#x20;   ├── 07\_fat\_content\_analysis.png

&#x20;   ├── 08\_outlet\_type\_table.png

&#x20;   ├── 09\_filter\_panel.png

&#x20;   └── 10\_data\_model.png

```



\---



\## 🛠️ Technical Stack



| Tool | Purpose |

|------|---------|

| \*\*Microsoft Excel\*\* | Raw data storage \& prep |

| \*\*Power BI Desktop\*\* | Dashboard creation \& visualization |

| \*\*Power Query\*\* | Data transformation |

| \*\*DAX\*\* | Custom KPI measures |



\---



\## 🚀 How to Use



\### ✅ Prerequisites

\- \[Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)

\- Microsoft Excel (for raw data)



\### 📥 Steps



1\. \*\*Download the repository\*\*

&#x20;  - On this GitHub page → click \*\*`<> Code`\*\* button (top right)

&#x20;  - Select \*\*`Download ZIP`\*\*

&#x20;  - Extract the ZIP to a folder



2\. \*\*Open the dataset\*\*

&#x20;  - `Blinkit\_Data.xlsx` — review raw data



3\. \*\*Open the dashboard\*\*

&#x20;  - Launch `Blinkit\_Sales\_Dashboard.pbix` in Power BI Desktop

&#x20;  - If prompted: \*\*`Transform Data`\*\* → \*\*`Data Source Settings`\*\* → update path



4\. \*\*Refresh visuals\*\*

&#x20;  - Click \*\*`Refresh`\*\* in Power BI



5\. \*\*Interact with the dashboard\*\*

&#x20;  - Use \*\*filter panel\*\* (left side) for dynamic views

&#x20;  - Hover on charts for detailed tooltips



6\. \*\*Export or share\*\*

&#x20;  - \*\*`File`\*\* → \*\*`Export`\*\* → PDF / PowerPoint



\---



\## 🖼️ Screenshots Gallery



<div align="center">



\### 📊 Full Dashboard Overview

<img src="img/01\_dashboard\_overview.png" alt="Dashboard Overview" width="95%">

<br><br>



\### 🎯 KPI Cards Close-up

<img src="img/02\_kpi\_cards.png" alt="KPI Cards" width="85%">

<br><br>



\### 📦 Item Type Analysis

<img src="img/03\_item\_type\_analysis.png" alt="Item Type Analysis" width="85%">

<br><br>



\### 🥧 Outlet Size Distribution

<img src="img/04\_outlet\_size\_analysis.png" alt="Outlet Size" width="85%">

<br><br>



\### 🌍 Outlet Location Tiers

<img src="img/05\_outlet\_location\_analysis.png" alt="Outlet Location" width="85%">

<br><br>



\### 📈 Outlet Establishment Trend

<img src="img/06\_outlet\_establishment.png" alt="Outlet Establishment" width="90%">

<br><br>



\### 🥗 Fat Content Analysis

<img src="img/07\_fat\_content\_analysis.png" alt="Fat Content" width="70%">

<br><br>



\### 📋 Outlet Type Performance

<img src="img/08\_outlet\_type\_table.png" alt="Outlet Type Table" width="95%">

<br><br>



\### 🎛️ Filter Panel

<img src="img/09\_filter\_panel.png" alt="Filter Panel" width="40%">



</div>



\---



\## 👩‍💻 Author



<div align="center">



\*\*Your Name\*\*



<a href="https://github.com/shilpi09">

&#x20; <img src="https://img.shields.io/badge/GitHub-shilpi09-181717?style=for-the-badge\&logo=github" alt="GitHub">

</a>

<a href="https://linkedin.com/in/your-profile">

&#x20; <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge\&logo=linkedin" alt="LinkedIn">

</a>



</div>



\---



\## 📄 License



This project is licensed under the \*\*MIT License\*\*. See the \[LICENSE](LICENSE) file for details.



\---



<div align="center">



\### ⭐ If you found this project useful, please leave a star!



<a href="https://github.com/shilpi09/blinkit-sales-analysis/stargazers">

&#x20; <img src="https://img.shields.io/github/stars/shilpi09/blinkit-sales-analysis?style=social" alt="GitHub stars">

</a>



<br><br>



<em>Built with ❤️ and a lot of ☕</em>



</div>

