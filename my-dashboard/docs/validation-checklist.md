# Validation Checklist — Pre-Commit to GitHub
## VanArsdel Sales Dashboard — PBIP Project

**Checklist version:** 1.0 · **Created:** 2026-06-20  
Thực hiện checklist này TRƯỚC MỖI LẦN `git commit` lên branch `dev` hoặc `main`.

---

## BLOCK A — File Structure

- [ ] **A-01** `my-dashboard.pbip` tồn tại và là valid JSON
- [ ] **A-02** `my-dashboard.SemanticModel/.platform` tồn tại, `type = "SemanticModel"`
- [ ] **A-03** `my-dashboard.Report/.platform` tồn tại, `type = "Report"`
- [ ] **A-04** `my-dashboard.Report/definition/report.json` tồn tại, `datasetReference.byPath.path` trỏ đúng đến `../my-dashboard.SemanticModel`
- [ ] **A-05** Không có file `*.xlsx`, `*.csv`, `*.pbix` trong git staging area
  ```bash
  git diff --cached --name-only | grep -E "\.(xlsx|csv|pbix|pbit|env|key|pem)$"
  # Expected: no output
  ```
- [ ] **A-06** `model.bim` KHÔNG nằm trong staging area (must be in .gitignore)
  ```bash
  git diff --cached --name-only | grep "model.bim"
  # Expected: no output
  ```
- [ ] **A-07** `docs/` chứa đủ 6 files: `report-spec.md`, `model-design.md`, `kpi-catalog.md`, `visual-spec.md`, `dataset-contract.md` (root), `vanarsdel_measures.dax`

---

## BLOCK B — Semantic Model (TMDL)

- [ ] **B-01** Đủ 9 TMDL files trong `definition/tables/`:
  `fct_Sales.tmdl`, `fct_Budget.tmdl`, `dim_Date.tmdl`, `dim_Product.tmdl`,
  `dim_Customer.tmdl`, `dim_Geo.tmdl`, `dim_Campaign.tmdl`, `dim_Segment.tmdl`, `_Measures.tmdl`
- [ ] **B-02** `dim_Date.tmdl` có dòng `isDateTable: true` (Mark as Date Table)
- [ ] **B-03** `_Measures.tmdl` chứa đủ **29 measures** (đếm số dòng `measure` keyword)
- [ ] **B-04** `relationships/relationships.tmdl` chứa đủ **8 relationships** (R1–R8)
- [ ] **B-05** Không có `connectionString` hay `credentials` hardcoded trong bất kỳ .tmdl nào
  ```bash
  grep -r "connectionString\|password\|credential" my-dashboard.SemanticModel/
  # Expected: no output
  ```
- [ ] **B-06** Column rename đã được áp dụng: `UnitCost`, `UnitPrice` (không có `Unit Cost`, `Unit Price` với space trong TMDL)
- [ ] **B-07** `dim_Customer` có column `CustomerDisplayName`
- [ ] **B-08** `dim_Geo` có column `CityName`
- [ ] **B-09** `dim_Campaign` có column `DeviceGroup` (không có giá trị `Deskop`)
- [ ] **B-10** `dim_Segment` có 10 rows (SegmentKey 1–10)

---

## BLOCK C — DAX Measures

- [ ] **C-01** `[Total Revenue]` (no filter, all years) = **$65,534,435.54**
  > Test trong Power BI: Card visual, no filter, check value
- [ ] **C-02** `[Total Budget]` (Year=2021) = **$10,986,388.31**
- [ ] **C-03** `[Total Forecast]` (Year=2021) = **$10,991,883.69**
- [ ] **C-04** `[Budget Variance]` (Year=2021) = **+$5,495.38**
- [ ] **C-05** `[Variance %]` (Year=2021) = **+0.05%**
- [ ] **C-06** `[Customer Count]` (no filter) = **282,596**
- [ ] **C-07** `[Gross Margin]` (no filter) = **$17,694,297.60**
- [ ] **C-08** `[Margin %]` (no filter) = **27.00%** (luôn cố định)
- [ ] **C-09** `[Revenue YoY %]` (Year=2015) = **BLANK** (không có 2014 data)
- [ ] **C-10** `[Revenue PY]` (Year=2021) = **$5,956,963.02** (⚠ = H1/2020 only)
- [ ] **C-11** DQ check: `[Sales Row Count]` (no filter) = **675,235**
- [ ] **C-12** DQ check: `[Budget Row Count]` (no filter) = **324**
- [ ] **C-13** DQ check: `[Orphan Sales Rows]` = **0**
- [ ] **C-14** `[Budget Variance]` (Segment=Rural-Productivity) = **BLANK** (không phải negative value)

---

## BLOCK D — Relationships

- [ ] **D-01** R1 active: `fct_Sales[Date]` → `dim_Date[Date]` — kiểm tra trong Model View
- [ ] **D-02** R2 active: `fct_Sales[ProductID]` → `dim_Product[ProductID]`
- [ ] **D-03** R3 active: `fct_Sales[CustomerID]` → `dim_Customer[CustomerID]`
- [ ] **D-04** R4 active: `fct_Sales[CampaignID]` → `dim_Campaign[CampaignID]`
- [ ] **D-05** R5 active: `dim_Customer[ZipCode]` → `dim_Geo[Zip]`
- [ ] **D-06** R6 active: `fct_Budget[MonthID]` → `dim_Date[MonthID]`
- [ ] **D-07** R7 active: `fct_Budget[SegmentKey]` → `dim_Segment[SegmentKey]`
- [ ] **D-08** R8 active: `dim_Product[SegmentKey]` → `dim_Segment[SegmentKey]`
- [ ] **D-09** Tất cả 8 relationships = **Single filter direction** (không có Both)
- [ ] **D-10** Không có inactive relationships ẩn (không cần USERELATIONSHIP)

---

## BLOCK E — Report Pages

- [ ] **E-01** Đủ 4 pages: P1, P2, P3, P4 — tên đúng theo report-spec.md
- [ ] **E-02** P3 có page-level filter `dim_Date[Year] = 2021`
- [ ] **E-03** P3 Segment slicer dùng `dim_Segment[Segment]` — **KHÔNG phải** `dim_Product[Segment]`
- [ ] **E-04** P4 VIS-21 dùng `dim_Campaign[DeviceGroup]` — **KHÔNG phải** `dim_Campaign[Device]`
- [ ] **E-05** P4 VIS-23 dùng `dim_Geo[CityName]` — **KHÔNG phải** `dim_Geo[City]`
- [ ] **E-06** P4 VIS-24 dùng `dim_Customer[CustomerDisplayName]`
- [ ] **E-07** VIS-08 TopN filter = **5** (không phải 10)
- [ ] **E-08** VIS-24 TopN filter = **10**
- [ ] **E-09** P2 là drill-through target: Drill-through fields bao gồm `dim_Geo[State]` và `dim_Product[Product]`

---

## BLOCK F — Visual Accuracy (Smoke Test)

Chạy smoke test trên P1 với **no filter**:

- [ ] **F-01** VIS-01 Total Revenue card = ~$65.5M
- [ ] **F-02** VIS-02 Total Units card = ~675K
- [ ] **F-03** VIS-03 Gross Margin card = ~$17.7M
- [ ] **F-04** VIS-04 Margin % card = 27.00%
- [ ] **F-05** VIS-06 Donut: Urban slice = ~83% (dominant)
- [ ] **F-06** VIS-07 Map: Texas hiển thị màu đậm nhất (top revenue state)
- [ ] **F-07** VIS-08 Top product = "Maximus UM-11" — $7.3M

Chạy smoke test trên P3 với **Year=2021 (page filter)**:

- [ ] **F-08** VIS-15a Total Budget = $10,986,388
- [ ] **F-09** VIS-15b Total Forecast = $10,991,884
- [ ] **F-10** VIS-15c Budget Variance = +$5,495 (màu xanh lá)
- [ ] **F-11** VIS-18 Waterfall: Moderation bar = -$61,767 (đỏ), Convenience = +$67,027 (xanh)

---

## BLOCK G — Accessibility

- [ ] **G-01** Alt text được set cho tất cả 24 visuals (kiểm tra Format pane → General → Alt text)
- [ ] **G-02** VIS-05 Line chart: 2 series phân biệt bằng **cả màu VÀ line style** (solid vs dashed)
- [ ] **G-03** VIS-15c/15d KPI cards: variance dùng **màu + icon ▲▼ + ký hiệu +/-** — không chỉ màu
- [ ] **G-04** VIS-18 Waterfall: bars dùng **màu + data label text** — không chỉ màu
- [ ] **G-05** Tab navigation hoạt động trên VIS-11, VIS-19, VIS-24 (Matrix và Table)

---

## BLOCK H — Git Hygiene

```bash
# Chạy các lệnh sau trước khi commit:

# 1. Check không có file nhạy cảm
git diff --cached --name-only | grep -E "\.(xlsx|csv|env|key|pem|pbix)$"

# 2. Check model.bim không bị staged
git diff --cached --name-only | grep "model.bim"

# 3. Xem toàn bộ files sẽ commit
git diff --cached --name-only

# 4. Ensure on correct branch (never commit directly to main)
git branch --show-current
# Expected: feature/* hoặc dev (KHÔNG PHẢI main)

# 5. Commit với message đúng format
git commit -m "feat(scope): description"
```

- [ ] **H-01** Không có file data (xlsx, csv) trong staging
- [ ] **H-02** Không có `model.bim` trong staging
- [ ] **H-03** Đang ở branch `feature/*` hoặc `dev` — **không phải** `main`
- [ ] **H-04** Commit message theo convention `feat/fix/docs/refactor/chore(scope): description`
- [ ] **H-05** PR được tạo trước khi merge vào `dev`
- [ ] **H-06** Ít nhất 1 reviewer approve trước khi merge vào `main`

---

## Summary Score

| Block | Items | Passed | Status |
|-------|-------|--------|--------|
| A — File Structure | 7 | — | ☐ |
| B — Semantic Model (TMDL) | 10 | — | ☐ |
| C — DAX Measures | 14 | — | ☐ |
| D — Relationships | 10 | — | ☐ |
| E — Report Pages | 9 | — | ☐ |
| F — Visual Smoke Test | 11 | — | ☐ |
| G — Accessibility | 5 | — | ☐ |
| H — Git Hygiene | 6 | — | ☐ |
| **TOTAL** | **72** | — | ☐ |

> **Policy:** Tất cả 72 items phải PASS trước khi merge vào `main`.  
> Block C (DAX) và Block D (Relationships) là CRITICAL — không thể skip.

---

*validation-checklist.md — Version 1.0*  
*Update checklist này khi có thay đổi schema, model, hoặc report structure.*
