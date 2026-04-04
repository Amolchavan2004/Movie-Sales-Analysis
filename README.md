# 🎬 Movie Sales Analysis Dashboard
**Power BI | IMDb Movie Analytics | Data-Driven Insights**

---

## 📌 Project Overview

This project presents a Power BI dashboard built to analyze movie performance using IMDb-based data. It offers insights into global box-office revenue, movie ratings, genre trends, and industry patterns over time.

The goal is to help stakeholders—producers, investors, and analysts—understand market trends and make data-driven decisions in film production and distribution.

---

## 🎯 Business Problem

Movie studios struggle to forecast success due to uncertain audience preferences & unpredictable industry trends.

**Objective:**
Use data analytics to identify what drives movie success based on:

- ✅ Revenue
- ✅ Genre
- ✅ Ratings
- ✅ Release patterns
- ✅ Cast & crew impact

---

## 🧠 Key Features & Insights

### 📊 Dashboard Insights

| Feature | Description |
|---|---|
| 💰 Total Revenue | Global box-office performance KPI |
| 🎟️ Top-Grossing Movies | Highest revenue films |
| 🎭 Genre Analysis | Most successful genres by revenue & average rating |
| ⭐ Ratings Distribution | Visualize IMDb rating patterns |
| 👨‍🎤 Cast/Director Influence | Top actors/directors by movie earnings |
| 📅 Release Trend Analysis | Year-wise movie releases & revenue growth |
| 🏳️ Country Analysis | Country-wise film market performance |

### 🎛️ Filters Applied

**Genre | Year | Actor | Director ** *(interactive & user-friendly slicers)*

---

## 📂 Dashboard Pages

| Page | Details |
|---|---|
| 📌 Overview Dashboard | KPIs, Revenue, Top movies |
| 🎭 Genre Analysis | Genre performance insights |
| 💹 Revenue vs Ratings | Correlation visuals & scatter charts |
| 📈 Trends & Time Analysis | Year-wise releases & revenue growth |

---

## 📊 Data Source & Preparation

### 📁 Dataset

- IMDb / Movies dataset *(placeholder dataset info)*
- Format: Excel/CSV

📎 Dataset placeholder path:

```
/data/movies_dataset.xlsx
```

### 🧼 Data Cleaning (Power Query)

- Removed nulls & duplicates
- Standardized date & numeric formats
- Cleaned genre & country fields
- Extracted year from release date

### 🧮 DAX Measures Used

**Total Revenue**
```dax
Total Revenue = SUM(Movies[Revenue])
```

**Average Rating**
```dax
Avg Rating = AVERAGE(Movies[Rating])
```

**Revenue Rank**
```dax
Revenue Rank = RANKX(ALL(Movies), [Total Revenue], , DESC, Dense)
```

**Movies Released Per Year**
```dax
Movies Count = COUNT(Movies[MovieID])
```

---

## 📁 Project Structure

```
Movie-Sales-Dashboard/
│── data/
│   └── movies_dataset.xlsx
│── pbix/
│   └── movie_sales_dashboard.pbix
│── screenshots/
│   └── dashboard_overview.png
│── README.md
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI | Dashboard & DAX |
| Power Query | Data cleaning & ETL |
| Excel / CSV | Data Source |

---

## 🚀 Installation & Usage

### 📥 Requirements

- Power BI Desktop installed
- Dataset file (provided in repo)

### ▶️ Run the Project

1. Clone/download the repo
2. Open `.pbix` file in Power BI
3. Refresh data connection if required
4. Explore dashboards & insights

---

## 🚧 Future Improvements

| Feature | Goal |
|---|---|
| 📌 Machine Learning Forecast | Predict revenue trends & hit probability |
| 📌 Advanced NLP | Analyze reviews & sentiment |
| 📌 Drill-through Pages | Actor / Director deep-dive |
| 📌 Auto-Refresh Data | Connect to live IMDb API |
| 📌 Story-telling Mode | Guided insights experience |

---

## 🏆 Key Highlights

| Skill | Demonstration |
|---|---|
| Power BI | Reports, dashboards, slicers |
| DAX | Measures, time intelligence |
| Data Modeling | Star schema, relationships |
| ETL | Power Query transformations |
| Analytics | KPI-driven business insights |

---

## 👨‍💻 Author

**Amol Chavan**
📍 Pune, Maharashtra
📧 chavanaamol04@gmail.com
🔗 LinkedIn: [https://www.linkedin.com/in/amol-chavan-002a05342/]

---

## ⭐ Support

If this project helped you, please ⭐ **Star the repository!**
