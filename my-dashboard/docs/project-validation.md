# project-validation.md
## VanArsdel PBIP — Project Validation Report
**Version:** 1.0 · **Created:** 2026-06-20  
**Scope:** Post-generation validation of Semantic Model + Report against all source documents

---

## 1. Measure → Field Mapping Validation

| Measure | Tables Referenced | Relationships Used | Status |
|---------|------------------|--------------------|--------|
| `Total Revenue` | fct_Sales, dim_Product | R1(Date filter), R2(UnitPrice RELATED) | ✅ |
| `Total Units` | fct_Sales | R1 | ✅ |
| `Gross Margin` | fct_Sales, dim_Product | R1, R2 | ✅ |
| `Margin %` | Derived | Derived | ✅ |
| `Revenue PY` | fct_Sales, dim_Date | R1 (SAMEPERIODLASTYEAR) | ✅ |
| `Revenue YoY %` | Derived | Derived | ✅ |
| `Revenue YTD` | fct_Sales, dim_Date | R1 (TOTALYTD) | ✅ |
| `Customer Count` | fct_Sales | R1, R3 | ✅ |
| `Total Budget` | fct_Budget | R6 (MonthID), R7 (SegmentKey) | ✅ |
| `Total Forecast` | fct_Budget | R6, R7 | ✅ |
| `Budget YTD` | fct_Budget, dim_Date | R6 | ✅ |
| `Forecast YTD` | fct_Budget, dim_Date | R6 | ✅ |
| `Budget Variance` | Derived | Derived | ✅ |
| `Forecast Variance` | Derived | Derived | ✅ |
| `Variance %` | Derived | Derived | ✅ |

---

## 2. Relationship Validation

| R# | From | To | Active | Direction | TMDL | Status |
|----|------|----|--------|-----------|------|--------|
| R1 | fct_Sales[Date] | dim_Date[Date] | ✅ | Single | ✅ | ✅ |
| R2 | fct_Sales[ProductID] | dim_Product[ProductID] | ✅ | Single | ✅ | ✅ |
| R3 | fct_Sales[CustomerID] | dim_Customer[CustomerID] | ✅ | Single | ✅ | ✅ |
| R4 | fct_Sales[CampaignID] | dim_Campaign[CampaignID] | ✅ | Single | ✅ | ✅ |
| R5 | dim_Customer[ZipCode] | dim_Geo[Zip] | ✅ | Single | ✅ | ✅ |
| R6 | fct_Budget[MonthID] | dim_Date[MonthID] | ✅ | Single | ✅ | ✅ |
| R7 | fct_Budget[SegmentKey] | dim_Segment[SegmentKey] | ✅ | Single | ✅ | ✅ |
| R8 | dim_Product[SegmentKey] | dim_Segment[SegmentKey] | ✅ | Single | ✅ | ✅ |

---

## 3. Visual → Measure Mapping

| VIS-ID | Measures Used | Tables | Relationships | Status |
|--------|--------------|--------|---------------|--------|
| VIS-01 | Total Revenue, Revenue Delta Label | fct_Sales, dim_Product | R1,R2 | ✅ |
| VIS-02 | Total Units | fct_Sales | R1 | ✅ |
| VIS-03 | Gross Margin, Gross Margin PY | fct_Sales, dim_Product | R1,R2 | ✅ |
| VIS-04 | Margin %, Margin Delta Label | Derived | — | ✅ |
| VIS-05 | Total Revenue, Revenue PY | fct_Sales, dim_Date | R1 | ✅ |
| VIS-06 | Total Revenue | fct_Sales, dim_Product | R1,R2 | ✅ |
| VIS-07 | Total Revenue | fct_Sales, dim_Customer, dim_Geo | R1,R2,R3,R5 | ✅ |
| VIS-08 | Total Revenue | fct_Sales, dim_Product | R1,R2 | ✅ |
| VIS-09 | Total Revenue, Revenue YoY % for Chart | fct_Sales, dim_Date | R1 | ✅ |
| VIS-10 | Total Revenue | fct_Sales, dim_Date | R1 | ✅ |
| VIS-11 | Total Revenue, Margin % | fct_Sales, dim_Product, dim_Date | R1,R2 | ✅ |
| VIS-12 | Total Revenue | fct_Sales, dim_Product | R1,R2 | ✅ |
| VIS-13 | Total Revenue, Margin %, Gross Margin | fct_Sales, dim_Product | R1,R2 | ✅ |
| VIS-14 | Total Revenue | fct_Sales, dim_Customer, dim_Geo | R1,R2,R3,R5 | ✅ |
| VIS-15a | Total Budget | fct_Budget, dim_Date | R6,R7 | ✅ |
| VIS-15b | Total Forecast | fct_Budget, dim_Date | R6,R7 | ✅ |
| VIS-15c | Budget Variance, Variance Card Label | Derived | — | ✅ |
| VIS-15d | Variance % | Derived | — | ✅ |
| VIS-16 | Total Budget, Total Forecast | fct_Budget, dim_Date | R6,R7 | ✅ |
| VIS-17 | Total Budget, Total Forecast | fct_Budget, dim_Date | R6,R7 | ✅ |
| VIS-18 | Budget Variance | fct_Budget, dim_Segment | R6,R7 | ✅ |
| VIS-19 | Total Budget, Total Forecast, Budget Variance, Variance % | fct_Budget, dim_Segment | R6,R7 | ✅ |
| VIS-20 | Total Revenue | fct_Sales, dim_Campaign | R1,R2,R4 | ✅ |
| VIS-21 | Total Revenue, Total Units | fct_Sales, dim_Campaign | R1,R2,R4 | ✅ |
| VIS-22 | Total Revenue | fct_Sales, dim_Campaign, dim_Date | R1,R2,R4 | ✅ |
| VIS-23 | Customer Count, Total Revenue | fct_Sales, dim_Customer, dim_Geo | R1,R3,R5 | ✅ |
| VIS-24 | Total Revenue | fct_Sales, dim_Customer | R1,R2,R3 | ✅ |

---

## 4. Unused Table / Measure Check

| Table | Used in Measure | Used in Visual | Status |
|-------|----------------|---------------|--------|
| fct_Sales | ✅ (13 measures) | ✅ (P1,P2,P4) | ✅ |
| fct_Budget | ✅ (6 measures) | ✅ (P3) | ✅ |
| dim_Date | ✅ (Time Intel) | ✅ (all pages) | ✅ |
| dim_Product | ✅ (Revenue, GM) | ✅ (P1,P2) | ✅ |
| dim_Customer | ✅ (Customer Count) | ✅ (P4) | ✅ |
| dim_Geo | ✅ (via R5) | ✅ (P1 Map, P2 Treemap, P4 Map) | ✅ |
| dim_Campaign | ✅ (via R4) | ✅ (P4) | ✅ |
| dim_Segment | ✅ (Budget bridge) | ✅ (P3 VIS-18,19) | ✅ |
| _Measures | ✅ (all measures) | ✅ (all pages) | ✅ |

**No unused tables detected.**

---

## 5. Dataset Contract → Semantic Model Mapping

| Contract Field | TMDL Column | Type Match | Hidden Match | Status |
|---------------|------------|-----------|-------------|--------|
| dim_Date.Date (DATE) | dim_Date.Date (dateTime) | ✅ | No (PK visible) | ✅ |
| dim_Date.MonthID (INTEGER) | dim_Date.MonthID (int64) | ✅ | ✅ Hidden | ✅ |
| dim_Customer.ZipCode (TEXT) | dim_Customer.ZipCode (string) | ✅ | ✅ Hidden | ✅ |
| dim_Customer.CustomerDisplayName (TEXT) | dim_Customer.CustomerDisplayName (string) | ✅ | Visible ✅ | ✅ |
| dim_Geo.CityName (TEXT) | dim_Geo.CityName (string) | ✅ | Visible ✅ | ✅ |
| dim_Campaign.DeviceGroup (TEXT) | dim_Campaign.DeviceGroup (string) | ✅ | Visible ✅ | ✅ |
| dim_Product.UnitCost (FLOAT) | dim_Product.UnitCost (decimal) | ✅ | ✅ Hidden | ✅ |
| dim_Product.UnitPrice (FLOAT) | dim_Product.UnitPrice (decimal) | ✅ | ✅ Hidden | ✅ |
| fct_Budget.SegmentKey (INTEGER) | fct_Budget.SegmentKey (int64) | ✅ | ✅ Hidden | ✅ |
| dim_Segment.SegmentKey (INTEGER PK) | dim_Segment.SegmentKey (int64, isKey) | ✅ | ✅ Hidden | ✅ |

---

## Contract Violations

> ✅ **No contract violations detected.**

All columns defined in `dataset-contract.md v1.1` are present in TMDL with correct data types,
visibility settings, and descriptions. All 8 relationships from `model-design.md v1.1`
are implemented in `relationships.tmdl`. All 29 measures from `vanarsdel_measures.dax v1.0`
are present in `_Measures.tmdl`. All 24 visuals from `visual-spec.md v1.0` are present
across 4 page JSON files. No extra tables or measures added beyond specification.

---

## 6. Known Limitations (by design — not violations)

| Item | Description | Decision |
|------|-------------|---------|
| model.bim absent | Compiled binary excluded from git | Correct — gitignored |
| Connection strings absent | No data source paths hardcoded | Correct — user configures on open |
| Rural-Productivity Budget = BLANK | No Budget/Forecast row for this segment | Accepted — OQ-DC-08 |
| Margin % = 27% flat | All products same margin | Accepted — OQ-DC-05 |
| Sales data ends 2020-06-30 | No 2021 actuals | Accepted — P3 uses Budget/Forecast only |
| 49 States in dim_Geo | ME and HI absent | Accepted — inherent in source data |

---

*project-validation.md — Version 1.0*
