# SuperStore Sales Performance Dashboard

**Tools:** Power BI | [FILL IN: e.g. Excel / SQL / Python]
**Type:** Business Intelligence / Data Analysis
**Status:** [FILL IN: Completed / In Progress]

---

## Business Problem

[FILL IN: What question or challenge drove this project?

Example: "The business lacked visibility into which product categories and regions were driving profit losses. Discount strategies were applied inconsistently, and managers had no centralized view of profitability — making it difficult to prioritize sales strategy."]

---

## Dataset

[FILL IN: Describe the data you worked with.

Example: "Sample SuperStore retail dataset containing 9,994 orders across 4 years (2020–2023), spanning 3 product categories (Furniture, Office Supplies, Technology), 4 regions, and 3 customer segments (Consumer, Corporate, Home Office)."]

| Field | Detail |
|---|---|
| Source | [FILL IN: e.g. Kaggle / Sample dataset] |
| Rows | [FILL IN: e.g. 9,994 orders] |
| Time Range | [FILL IN: e.g. 2020–2023] |
| Key Dimensions | [FILL IN: e.g. Category, Region, Segment, Ship Mode] |
| Key Metrics | [FILL IN: e.g. Sales, Profit, Discount, Quantity] |

---

## Approach

### 1. Data Preparation
[FILL IN: How did you clean and transform the data?

Example: "Imported the raw CSV into Power Query. Removed duplicate rows, standardized date formats, and created columns for Year, Quarter, and Month to support time intelligence measures."]

### 2. Data Modeling
[FILL IN: How did you structure the data model?

Example: "Built a star-schema model with a central Orders fact table linked to Customers, Products, and a custom Date table. Defined DAX measures for Profit Margin %, YoY Sales Growth, and Discount Impact."]

### 3. Dashboard Design
[FILL IN: How did you design the report?

Example: "Built a 3-page report: (1) Executive Summary with high-level KPIs, (2) Regional Breakdown with map visual and drill-through, and (3) Product Category deep-dive. Used slicers for Segment and Year, and bookmarks to toggle between Sales and Profit views."]

---

## Key Insights

> [FILL IN: 1–2 sentence summary of the main story your data told.]

**1. [FILL IN: Insight title — e.g. "Furniture is a profit drain"]**
[FILL IN: Supporting detail with numbers — e.g. "Despite ranking 2nd in revenue, Furniture had a –X% profit margin. Tables and Bookcases were the main culprits, consistently generating losses across all regions."]

**2. [FILL IN: Insight title — e.g. "Central region consistently underperforms"]**
[FILL IN: Supporting detail — e.g. "The Central region had the lowest profit margin across all three customer segments and showed no trend improvement over the 4-year period."]

**3. [FILL IN: Insight title — e.g. "Discounts above 30% destroy profitability"]**
[FILL IN: Supporting detail — e.g. "Orders with discounts above 30% had an average profit of –$X, accounting for X% of all loss-making transactions."]

---

## Outcome

[FILL IN: What can a stakeholder do with this dashboard? What decisions does it enable?

Example: "The dashboard enables sales managers to identify high-discount, low-profit orders at a glance, flag underperforming regions early, and redirect resources toward high-margin product lines — all without touching raw data."]

---

## Dashboard Preview

<!-- Add a screenshot: upload image to this repo, then update the path below -->
![Dashboard Preview](images/dashboard-preview.png)

---

## Files in This Repo

| File | Description |
|---|---|
| `SuperStore.pbix` | Power BI report file |
| `data/superstore.csv` | Source dataset (if shareable) |
| `images/` | Dashboard screenshots |

---

## Tools Used

- **Power BI Desktop** — Data modeling, DAX, report design
- [FILL IN: e.g. **Power Query** — Data transformation and cleaning]
- [FILL IN: e.g. **Excel** — Initial data exploration]
