# 📊 GCC Enterprise Sales — B2B Power BI Dashboard

An interactive, two-page **Power BI** executive dashboard analysing B2B revenue performance, profitability, cash collection health, regional distribution, and top client accounts across **2025–2026**.

Built with a clean corporate design system (**Dark Navy** header, **Royal Blue `#1D4ED8`**, **Teal/Green**, **Amber**, and **Coral**) and dynamic DAX measures designed for quick executive decision-making.

---

## 🖼️ Dashboard Preview

### Page 1: Executive Overview
<img width="1440" height="810" alt="Photo 1" src="https://github.com/user-attachments/assets/3ed1bc32-82e6-4225-9ee5-b280468c2d22" />


### Page 2: Client & Regional Deep Dive
<img width="1440" height="818" alt="Photo 2" src="https://github.com/user-attachments/assets/f1707834-ad96-4b62-b3db-2f8a541f0997" />


---

## 📈 Key Highlights (2026 Snapshot)

| Metric | 2026 Value | Notes |
| :--- | :--- | :--- |
| 💰 **Net Revenue** | **$13.60M** | +5.59% YoY growth vs. 2025 ($12.88M) |
| 💵 **Total Profit** | **$7.90M** | 58.13% overall Profit Margin |
| ✅ **Paid Revenue** | **$9.00M** | 66.17% Cash Collection Rate (vs. 75% target of $10.20M) |
| 🚨 **Overdue Revenue** | **$2.72M** | Past-due invoices requiring follow-up |
| ⏳ **Pending Revenue** | **$1.88M** | Invoices still within credit terms |
| 🌍 **Top Region** | **APAC** | 14 active B2B client accounts |

---

## 💡 Key Insights

* 🚀 **Product Performance:** *AI Insight Engine* ($3.91M | 28.77% share) and *SecureVault API* ($3.21M | 23.58% share, **+21.75% YoY**) drive over half of total revenue. *Analytics Lite* declined **-17.74% YoY**.
* 🏢 **Segment Breakdown:** **Enterprise** accounts generate **$6.97M** (51.25% of revenue), followed by **Mid-Market** ($3.81M) and **SMB** ($2.82M).
* ⚠️ **Cash Flow & Risk:** While **66.17%** of 2026 revenue is collected, **$2.72M is overdue**, putting collection **$1.20M below** the 75% target ($10.20M).
* 🤝 **Client Concentration:** Top accounts are led by **Nexus Global Solutions** and **Eurologistics GmbH** ($1.25M each), followed by **Bharat Finserve** ($1.10M).

---

## 🛠️ Technical Architecture

* **Tool:** Microsoft Power BI Desktop
* **Data Model:** Star schema (`Fact sales`, `Dim client`, `Dim product`, `Dim date`, dedicated `_Measures` table)
* **Key Features:**
  * 📅 Dynamic **Year** (`2025` / `2026`) and **Segment** (`Enterprise` / `Mid-Market` / `SMB`) slicers
  * 📉 YTD Current vs. Prior Year revenue trend comparison
  * 🗺️ Interactive **Global Sales Distribution** map with live revenue hover tooltips
  * 🎯 Cash Collection Gauge with dynamic **75% Collection Target** line
  * 🚦 Conditional-colored Payment Status Funnel (`Paid` / `Overdue` / `Pending`)
  * 🏆 **Top 10 Client Accounts** dynamic `Top N` filter

---

## ▶️ How to Use
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the **Year** and **Segment** slicers in the header to explore metrics dynamically across both pages.
4. Hover over bubbles on the **Global Sales Distribution** map for exact country-level Net Revenue.

---

👨‍💻 **Author:** Dibya Ranjan Jena  
*Built as part of my Data Analytics Portfolio (Excel • SQL • Power BI).*
