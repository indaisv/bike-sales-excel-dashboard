# Bike Sales Dashboard — Excel

An interactive Excel dashboard built to analyze bike purchase behavior across customer demographics, commute patterns, and regional segments.

---

## Dashboard Preview

![Bike Sales Dashboard](Bike_Sales_Dashboard.png)

---

## Project Structure

| Sheet | Description |
|---|---|
| `bike_buyers` | Raw dataset — 1,026 records, 13 columns |
| `Working Sheet` | Cleaned data — expanded abbreviations, added Age Bracket column |
| `Pivot Table` | Aggregations powering the dashboard charts |
| `Dashboard` | Interactive dashboard with slicers and charts |

---

## Dataset

- **Source:** [Kaggle](https://www.kaggle.com/)
- **Records:** 1,026 customers
- **Target Variable:** `Purchased Bike` (Yes / No)

**Features included:**

`Marital Status`, `Gender`, `Income`, `Children`, `Education`, `Occupation`, `Home Owner`, `Cars`, `Commute Distance`, `Region`, `Age`

---

## Data Cleaning (Working Sheet)

- Expanded shorthand values: `M` → `Married`, `S` → `Single`, `M` → `Male`, `F` → `Female`
- Created `Age Bracket` column using nested IF formula:

```excel
=IF(L2>55,"Old",IF(L2>=31,"Middle Age",IF(L2<31,"Adolescent","Invalid")))
```

---

## Dashboard Features

**3 Interactive Slicers:**
- Marital Status
- Education
- Region

**3 Charts:**

| Chart | Type | Key Finding |
|---|---|---|
| Avg Income Per Purchase | Bar Chart | Male buyers earn more on average; higher income correlates with purchase |
| Customer Age Bracket | Line Chart | Middle-age customers (31–55) are the largest buyer segment |
| Customer Commute | Line Chart | Buyers drop sharply beyond 1-mile commute distance |

---

## Key Insights

- **Commute distance is the strongest visual predictor** — customers living 0–1 miles away are the most likely buyers; purchase intent drops sharply beyond that
- **Middle-age customers (31–55)** form the dominant buyer group across all regions
- **Higher income = higher purchase likelihood** — visible across both genders
- **North America** accounts for the largest share of the dataset (508 of 1,026 records)

---

## Tools Used

- Microsoft Excel — Pivot Tables, Slicers, Bar & Line Charts

---

## Author

**Viraj Indais**
- indaisviraj@gmail.com
- [LinkedIn](https://linkedin.com/in/viraj-indais)
- [GitHub](https://github.com/indaisv)
