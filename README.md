# Coffee Shop Sales Analysis & Interactive Excel Dashboard

An end-to-end exploratory data analysis and interactive reporting project built in Microsoft Excel to track and visualize retail performance across three New York City coffee shop locations (`Astoria`, `Hell's Kitchen`, and `Lower Manhattan`) from **January 2023 to June 2023**.

---

## 📊 Key Metrics & Highlights

* **Total Revenue:** $698,812.33
* **Total Transactions:** 149,116 orders
* **Total Units Sold:** 214,470 items
* **Average Order Value (AOV):** $4.69
* **Top Performing Store:** Hell's Kitchen ($236,511.17 across 50,735 orders)
* **Top Product Categories:** Coffee ($269,952.45), Tea ($196,405.95), and Bakery ($82,315.64)
* **Peak Sales Month:** June 2023 ($166,485.88 — more than double February's $76,145.19)

---

## 🗂️ Repository Structure

* **`coffee shop sales.xlsx`** — Main workbook containing:
  * `Sheet1`: Cleaned transactional dataset (149,116 rows × 18 columns) enriched with calculated fields (`Total_bill`, `Month Name`, `Day Name`, `Hour`, `Day of Week`, `Month`).
  * `Pivot`: Multi-dimensional pivot tables summarizing revenue, order counts, and quantities across time, day of week, product categories, and product types.
  * `Dashboard`: Interactive visual dashboard with dynamic charts and slicers for filtering by store location, month, and product category.
* **`Dashboard Report (PDF)`** — Exported 3-page visual snapshot of the dashboard views across store locations.

---

## 🛠️ Tools & Techniques Used

* **Data Cleaning & Feature Engineering:** Extracted date/time components (`Hour`, `Day Name`, `Month Name`) and calculated transaction totals (`unit_price × transaction_qty`).
* **Pivot Tables & Slicers:** Aggregated sales trends by hour of day, day of week, month, and product hierarchy with cross-sheet interactive filtering.
* **Data Visualization:** Built dynamic bar, line, and column charts to highlight peak operating hours, monthly growth trajectories, and top-selling product lines.

---

## 🚀 How to Use

1. Download and open `coffee shop sales.xlsx` in Microsoft Excel (2016 or later recommended for full slicer support).
2. Navigate to the **`Dashboard`** tab.
3. Use the interactive slicers to filter metrics dynamically by **Store Location**, **Month**, or **Product Category**.
