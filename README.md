# Power BI Advanced Enterprise Solution — Nile Supply Co. (2023–2025)

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Modeling-DAX%20%26%20Calc%20Groups-118DFF?style=for-the-badge)
![ETL](https://img.shields.io/badge/ETL-Power%20Query-0078D4?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-Dynamic%20RLS-107C10?style=for-the-badge)

End-to-end enterprise Business Intelligence solution for **Nile Supply Co.** covering supply chain performance, inventory health, supplier scorecards, calculation groups, performance tuning, and dynamic Row-Level Security (RLS).

> **Prepared by:** Mohamed Hossam  
> **Coverage Period:** 2023–2025  
> **Scope:** 4 Regional Warehouses • 12 Suppliers • 60 Customers • ~14K Model Rows

---

## Executive Summary

This project transforms raw supply chain records into a governed, high-performance Power BI semantic model and multi-page executive reporting suite—moving beyond basic visuals to cover **Query Folding**, **Star Schema modeling**, **semi-additive inventory DAX**, **Calculation Groups**, and **workspace deployment strategy**.

## Report Pages (6 Core Views)

1. **Executive Overview:** High-level KPIs, target variance, and top-performing products.
2. **Supply Chain & OTD %:** On-Time Delivery rates segmented by supplier and shipping mode.
3. **Inventory & Stock Analysis:** Stock on hand vs. reorder level alerts and risk monitoring.
4. **Product Details (Drillthrough):** Deep-dive product scorecard and metrics.
5. **Supplier Scorecard:** Supplier ratings and lead-time tracking.
6. **Interactive Tooltip Page:** Hover micro-cards for rapid contextual breakdowns.

## Data Architecture & Model

* **Model Pattern:** Star Schema (7 clean tables, single-direction filter flow).
* **Fact Tables:**
  * `Fact_Orders` (9,000 rows) — Quantity, discount percentage, order/delivery/promised dates.
  * `Fact_Inventory` (5,040 rows) — Snapshot stock on hand.
  * `Fact_Targets` (144 rows) — Unpivoted monthly targets linked dynamically via `TREATAS`.
* **Dimension Tables:** `Dim_Product`, `Dim_Customer`, `Dim_Supplier`, `Dim_Warehouse`, and `Dim_Date` (2023-01-01 to 2025-12-31 with fiscal attributes).

## ETL & Power Query Highlights

* Strict data types (`Decimal`, `Currency`, `Int`, `Date`), null removal, and SKU whitespace cleanup.
* Merged supplier attributes into `Dim_Product` and added conditional late-shipping tags.
* Unpivoted wide monthly targets into structured fact rows and generated surrogate keys.
* Query Folding optimization to push transformations upstream and reduce refresh memory pressure.

## Core DAX Formulas

```dax
Net Sales =
SUMX(
    Fact_Orders,
    Fact_Orders[Quantity] *
    RELATED(Dim_Product[UnitPrice]) *
    (1 - Fact_Orders[DiscountPct])
)

OTD % =
DIVIDE(
    CALCULATE(
        COUNT(Fact_Orders[OrderID]),
        Fact_Orders[DeliveryDate] <= Fact_Orders[PromisedDate]
    ),
    COUNT(Fact_Orders[OrderID])
)

Closing Stock =
CALCULATE(
    SUM(Fact_Inventory[StockOnHand]),
    LASTDATE(Dim_Date[Date])
)
```

* **Calculation Groups:** `Current | YTD | PY | YoY Δ | YoY % | R3M` to avoid measure sprawl.
* **Key Supply Chain KPIs:** OTD %, Out-of-Stock Risk Rate (`StockOnHand < ReorderLevel`), and Inventory Turnover.

## Security & Enterprise Publishing

* **Dynamic RLS:** Filters `Dim_Warehouse` automatically using `USERPRINCIPALNAME()` against `ManagerEmail`, alongside static regional roles and unrestricted executive access.
* **UX & Performance:** Drillthrough pages, bookmarks (chart/table toggle & reset filters), disabled Auto Date/Time, and Performance Analyzer tuning.
* **Deployment Strategy:** Separate Dev / Staging / Production workspaces, Active Directory role mapping, and scheduled refresh via On-Premises Data Gateway.

