# 📊 Discount & Margin Leakage Analysis (Excel Financial & Pricing Analytics)

![Executive Dashboard](Executive_Dashboard_1.1.png)

## 1. Business Problem
High top-line sales volume frequently masks severe bottom-line margin erosion caused by unmonitored discounting. In this project, I analyzed **2,500 retail and B2B transactions** across 3 product categories, 17 sub-categories, and 4 sales regions to answer three critical commercial questions:
1. **Where is the profitability tipping point?** At what exact discount percentage do orders stop generating net profit and begin losing money?
2. **Which products are bleeding margin?** Which sub-categories generate strong gross revenue but destroy net profit due to aggressive discounting?
3. **How much profit can be recovered?** What is the financial impact of enforcing a company-wide maximum discount cap policy?

---

## 2. Executive KPIs & Key Findings
* **Total Net Sales:** `$1,308,227` (`$13,08,226.62`)
* **Total Net Profit:** `$290,643` (`$2,90,643.33` | **22.22% Net Margin**)
* **Total Discount Leakage:** `$271,697` (`$2,71,696.78` surrendered in discounts)
* **Loss-Making Transactions:** **431 out of 2,500 orders (17.2%)** resulted in negative net profit.

### Key Analytical Insights
1. **The >20% Margin Cliff:** Orders discounted at `0%` (`38.13%` margin) and `1%–20%` (`28.11%` margin) remain strongly profitable. Once discounts exceed **20%**, unit economics collapse below COGS—turning `21%–40%` (`-$21,409`) and `41%–80%` (`-$53,958`) tiers into **`-$75,366` in combined net losses**.
2. **Top Profit Bleeders:** **Machines** (`-$10,898`), **Tables** (`-$9,825`), and **Bookcases** (`-$5,553`) erode company-wide profit due to heavy `28.7%–29.9%` average discounting on high-COGS items.
3. **Policy Simulation Impact (20% Discount Cap):** Enforcing a strict **20% Maximum Discount Cap** recovers **`$103,578.24` (+35.6% lift in total net profit)** without requiring any additional sales volume.

---

## 3. Interactive What-If Policy Simulator
![What-If Simulator](What_If_Simulator.png)

---

## 4. Analytical Approach & Excel Techniques Used
* **Structured Tables & Feature Engineering (`Raw_Data`):** Reconstructed pre-discount `Gross Sales` (`=[@Sales]/(1-[@Discount])`), quantified exact `Discount Leakage ($)`, and categorized orders into 4 pricing tiers using nested `IF` logic.
* **Multi-Dimensional PivotTables & Calculated Fields (`Leakage_Analysis`):** Built weighted margin calculated fields (`=Profit/Sales`), tabular sub-category rankings, and regional/segment conditional heatmaps.
* **Dynamic Policy Modeling (`What_If_Simulator`):** Engineered a `SUMIFS`-driven scenario model allowing stakeholders to adjust a single **Max Discount Cap %** cell (`20.0%`) to recalculate simulated revenue and recovered profit across all 17 sub-categories.
* **Executive Dashboard (`Executive_Dashboard`):** Designed a 1-screen interactive report featuring live KPI cards, synchronized PivotCharts, and connected **Category** and **Ship Mode** Slicers.

---

## 5. Files in This Repository
* `Discount_Margin_Leakage_Project.xlsx` — Complete multi-tab Excel workbook (`Executive_Dashboard`, `What_If_Simulator`, `Leakage_Analysis`, `Raw_Data`).
* `Executive_Dashboard.pdf` — One-page landscape executive report export.
* `Executive_Dashboard.png` & `What_If_Simulator.png` — High-resolution dashboard visuals.
