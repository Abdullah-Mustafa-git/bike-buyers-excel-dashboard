<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F3864,50:2F5597,100:5B9BD5&height=160&section=header&text=Bike%20Buyers%20Dashboard&fontColor=ffffff&fontSize=40&fontAlignY=40&desc=Excel%20Data%20Analysis%20Project%20%C2%B7%20Pivot%20Tables%20%26%20Slicers&descSize=16&descAlignY=62" width="100%" />

![Excel](https://img.shields.io/badge/Excel-2F5597?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Pivot Tables](https://img.shields.io/badge/Pivot%20Tables-4472C4?style=for-the-badge)
![Slicers](https://img.shields.io/badge/Slicers-5B9BD5?style=for-the-badge)

[![Download](https://img.shields.io/badge/⬇️%20Download%20the%20Dashboard-ED7D31?style=for-the-badge)](dashboard/bike_buyers_dashboard.xlsx)

</div>

---

## 🎯 The question

**Who buys a bike? And how do age, income, and commute distance relate to buying one?**

I cleaned a customer dataset of **1,000 people**, summarized it with pivot tables, and built an interactive Excel dashboard with slicers so anyone can filter the results by marital status, gender, home ownership, region, number of cars, and purchase.

---

## 🔄 Process

```
 raw data    ──►   clean   ──►   pivot tables   ──►   charts   ──►   dashboard
 1,026 rows        remove         3 pivot tables      3 charts       6 slicers
                   duplicates,    (income, commute,   linked to      to filter
                   spell out      age range)          the pivots     everything
                   codes, add
                   Age Range
```

| Step | What I did |
|---|---|
| **Raw data** | Started with 1,026 customer records in the `bike_buyers` sheet |
| **Cleaning** | Removed **26 duplicate rows** (1,026 → 1,000), replaced short codes with readable labels (`M`/`S` → Married/Single, `F`/`M` → Female/Male), and checked for missing values (none found) |
| **New column** | Added **Age Range** (20–39, 40–59, 60+) with a formula, so customers can be grouped by age |
| **Pivot tables** | Built three: average income by gender, customers by commute distance, customers by age range, each split by whether they bought a bike |
| **Charts** | Turned each pivot table into a chart |
| **Dashboard** | Placed the charts on one sheet and added six slicers to filter all of them at once |

---

## 🔍 Key findings

Out of 1,000 customers, **481 (48.1%) bought a bike.**

| | Finding |
|---|---|
| 🎂 **Younger customers buy more** | 55.7% of customers aged 20–39 bought a bike, compared with 45.9% of those aged 40–59 and 32.2% of those aged 60+ |
| 🚲 **Short commutes lead** | The 0–1 mile group has the most buyers (200 of 366, or 54.6%). Buying drops sharply beyond 5 miles, and only 29.7% of the 10+ mile group bought |
| 💰 **Buyers earn a bit more** | Average income is **$57,963** for buyers vs **$54,875** for non-buyers. Men who bought average $60,124 and women who bought average $55,774 |

**Also visible with the slicers:**

| | Finding |
|---|---|
| 🌎 **Region** | Pacific has the highest purchase rate (58.9%), ahead of Europe (49.3%) and North America (43.3%) |
| 🚗 **Cars** | Customers with 0 or 1 car buy more often (about 57–61%) than those with 2 or more (about 36–39%) |
| 💍 **Marital status** | Single customers buy more often (54.1%) than married ones (42.9%) |
| ⚖️ **Gender** | Almost no difference in purchase rate: 48.9% for women, 47.4% for men |

### What it suggests

- **Focus marketing on adults under 40**, the group most likely to buy
- **Target customers who live close to work or have few cars**, where a bike is most useful
- **Look closer at the Pacific region**, where purchase rates are highest

> These are patterns in one sample of 1,000 customers, so they show associations, not proof of cause.

---

## 📊 Dashboard

**[Download the Excel file](dashboard/bike_buyers_dashboard.xlsx)** and open it in desktop Excel to use the slicers. GitHub can only preview the spreadsheet, not the interactive controls.

![Bike Sales Dashboard](dashboard/bike_sales_dashboard.png)

**How to use it:** click any slicer button (for example *Region: Pacific*) and all three charts update together. Hold **Ctrl** to select several buttons.

---

## 📈 The charts

<p align="center">
  <img src="visuals/customers_by_age_range.png" width="48%" alt="Customers by age range" />
  <img src="visuals/buyers_by_commute_distance.png" width="48%" alt="Customers by commute distance" />
</p>
<p align="center">
  <img src="visuals/avg_income_by_gender.png" width="48%" alt="Average income by gender and bike purchase" />
</p>

---

## 🗂️ The data

14 columns after cleaning. **Age Range** is the one I added.

| Column | Meaning |
|---|---|
| `ID` | Customer ID |
| `Marital Status` | Married or Single |
| `Gender` | Female or Male |
| `Income` | Annual income ($10,000 to $170,000) |
| `Children` | Number of children |
| `Education` | Highest education level |
| `Occupation` | Job category |
| `Home Owner` | Yes or No |
| `Cars` | Number of cars owned |
| `Commute Distance` | Distance to work, in five bands |
| `Region` | Europe, North America, or Pacific |
| `Age` | Age in years (25 to 89) |
| `Age Range` | **Added:** 20–39, 40–59, 60+ |
| `Purchased Bike` | Yes or No |

---

## 📁 Repository structure

```
bike-buyers-excel-dashboard/
├── data/          raw and cleaned data (CSV)
├── dashboard/     the Excel workbook with pivot tables, charts and slicers
│                  and a screenshot of the dashboard
└── visuals/       the three charts as images
```

---

## 📚 Data source

The dataset comes from [Alex the Analyst's Excel-Tutorial repository](https://github.com/AlexTheAnalyst/Excel-Tutorial/blob/main/Excel%20Project%20Dataset.xlsx), which provides it for Excel practice. It has 1,026 raw customer records, 1,000 after removing duplicates. The cleaning, pivot tables, charts, and dashboard were built by me in Excel.

<div align="center">

**Abdullah Mustafa** · Data Analyst · Cairo, Egypt

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5B9BD5,50:2F5597,100:1F3864&height=80&section=footer" width="100%" />

</div>
