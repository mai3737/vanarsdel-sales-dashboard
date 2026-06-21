# kpi-catalog.md
## VanArsdel Sales Dashboard — KPI & Measure Catalog
**Version:** 1.0  
**Created:** 2026-06-20  
**Input:** report-spec.md v1.2 · model-design.md v1.1 · PDF Mô tả Dashboard  
**Purpose:** Single Source of Truth cho tất cả DAX Measures — Business Definition, Logic, Edge Cases

---

## Quy ước tài liệu

| Ký hiệu | Ý nghĩa |
|---------|---------|
| `[Explicit]` | PDF định nghĩa rõ ràng |
| `[Inferred]` | Suy luận từ context |
| `[TBD]` | Cần Business Owner xác nhận |
| `BLANK` | Power BI không hiển thị giá trị (không phải số 0) |
| `M-xx` | Measure ID trong model-design.md |

---

## Index

| KPI ID | Tên | Folder | Page dùng |
|--------|-----|--------|-----------|
| KPI-01 | Total Revenue | Sales | P1, P2, P3*, P4 |
| KPI-02 | Total Units | Sales | P1, P4 |
| KPI-03 | Gross Margin | Sales | P1, P2 |
| KPI-04 | Margin % | Sales | P1, P2 |
| KPI-05 | Revenue PY | Sales | P1, P2 |
| KPI-06 | Revenue YoY % | Sales | P1, P2 |
| KPI-07 | Total Budget | Budget | P3 |
| KPI-08 | Total Forecast | Budget | P3 |
| KPI-09 | Budget Variance | Variance | P3 |
| KPI-10 | Forecast Variance | Variance | P3 |
| KPI-11 | Revenue YTD | Sales | P3* |
| KPI-11b | Budget YTD | Budget | P3 |
| KPI-11c | Forecast YTD | Budget | P3 |
| KPI-12 | Customer Count | Sales | P4 |
| KPI-13 | Variance % | Variance | P3 |
| M-16 | Customer Display Name | Display | P4 |
| M-17 | Revenue Rank | Display | P1, P4 |

> *KPI-01 và KPI-11 không dùng ở P3 vì không có Sales Actual 2021.

---
---

## KPI-01 — Total Revenue
**Measure ID:** M-01 · **Display Folder:** `[Sales]`

### Name
`Total Revenue`

### Business Definition
Tổng doanh thu thuần từ tất cả giao dịch bán hàng trong kỳ được chọn. Đây là thước đo tăng trưởng hàng đầu — phản ánh quy mô kinh doanh của VanArsdel trước khi trừ bất kỳ chi phí nào.

### Formula (toán học)
```
Total Revenue = Σ (Units_sold × Unit_Price)  ∀ transactions in filter context
```

### DAX Logic
```
-- Bảng: fct_Sales (join với dim_Product qua R2)
-- Lý do dùng SUMX thay vì SUM: Revenue không phải cột sẵn có trong fct_Sales
--   → phải tính từng dòng (Units × UnitPrice) rồi tổng hợp

Total Revenue =
SUMX(
    fct_Sales,
    fct_Sales[Units] * RELATED(dim_Product[UnitPrice])
)
```

**Phụ thuộc relationship:** R2 — `fct_Sales[ProductID]` → `dim_Product[ProductID]` (active, Many:1)

### Time Intelligence Variants

| Variant | Measure | DAX Pattern | Dùng tại |
|---------|---------|------------|---------|
| Current period | `Total Revenue` (base) | — | P1 VIS-01 |
| Prior Year | `Revenue PY` (KPI-05) | `SAMEPERIODLASTYEAR` | P1 VIS-01 delta, P1 VIS-05 |
| YoY % | `Revenue YoY %` (KPI-06) | `DIVIDE([Rev] - [RevPY], [RevPY])` | P1 VIS-01 delta |
| YTD | `Revenue YTD` (KPI-11) | `TOTALYTD([Total Revenue], dim_Date[Date])` | P1 KPI card |
| MTD | `Revenue MTD` (Nice-to-have) | `TOTALMTD([Total Revenue], dim_Date[Date])` | Không trong scope MVP |

### Actual Data Reference
| Năm | Revenue | Ghi chú |
|-----|---------|---------|
| 2015 | $10,594,682 | Năm đầu, không có PY để so |
| 2016 | $11,395,561 | +7.6% YoY |
| 2017 | $12,245,085 | +7.5% YoY |
| 2018 | $13,039,509 | +6.5% YoY |
| 2019 | $12,302,644 | -5.7% YoY |
| 2020 | $5,956,963 | **H1 only** (data ends 2020-06-30) — YoY -51.6% misleading |
| **All** | **$65,534,436** | Tổng 5.5 năm |

### Target / Threshold
`[TBD — cần xác nhận với Finance Team]`  
Gợi ý: So với Budget 2021 = $10,986,388 làm baseline reference khi có full-year data.

### Edge Cases

| Case | Behavior | Xử lý |
|------|---------|-------|
| Không có giao dịch trong kỳ | Trả về `BLANK` (không phải 0) | SUMX trả về BLANK khi không có dòng nào satisfy filter. Dùng `IF(ISBLANK([Total Revenue]), 0, [Total Revenue])` nếu cần hiển thị 0 thay vì BLANK trên visual |
| Filter kết hợp không có intersection | `BLANK` | Ví dụ: filter Product A AND Region X nhưng không có giao dịch nào khớp |
| Year = 2021 | `BLANK` | Không có Sales data 2021. KPI card sẽ trống — hiển thị cảnh báo nếu cần |
| `UnitPrice` = 0 | Revenue = 0 cho sản phẩm đó | Không có trong dataset hiện tại (min UnitPrice = $20.97) |
| `RELATED` fail | Không thể xảy ra | Tất cả ProductID trong fct_Sales đều tồn tại trong dim_Product (referential integrity verified) |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-01 | P1 | KPI Card chính (+ delta YoY từ KPI-06) |
| VIS-05 | P1 | Line series "Actual" |
| VIS-06 | P1 | Donut slice size |
| VIS-07 | P1 | Map choropleth intensity |
| VIS-08 | P1 | Bar chart value (Top 5 Products) |
| VIS-09 | P2 | Column bars trong Combo Chart |
| VIS-10 | P2 | Clustered Column height |
| VIS-11 | P2 | Matrix values |
| VIS-12 | P2 | Treemap tile size |
| VIS-13 | P2 | Scatter X-axis |
| VIS-14 | P2 | Treemap tile size |
| VIS-20 | P4 | Donut slice size |
| VIS-21 | P4 | Bar 1 trong Clustered Bar |
| VIS-22 | P4 | Stacked Area height |
| VIS-23 | P4 | Bubble Map color intensity |
| VIS-24 | P4 | Table value, sort key |

### Business Interpretation
Khi `Total Revenue` **tăng** so với kỳ trước: doanh số đang tăng trưởng — có thể do tăng số lượng khách hàng mới, tần suất mua, hoặc mix sản phẩm dịch chuyển sang cao giá hơn. Khi **giảm**: cần kiểm tra xem do mất khách hàng, giảm đơn hàng, hay data chưa đầy đủ (như năm 2020 chỉ có H1).

### Owner
Finance Team / CFO

---

## KPI-02 — Total Units
**Measure ID:** M-02 · **Display Folder:** `[Sales]`

### Name
`Total Units`

### Business Definition
Tổng số đơn vị sản phẩm đã bán trong kỳ. Phản ánh khối lượng giao dịch thuần túy — tách biệt với giá trị tiền tệ. Hữu ích để phân tích volume bán hàng khi giá có thể thay đổi.

### Formula
```
Total Units = Σ Units_sold  ∀ transactions in filter context
```

### DAX Logic
```
-- Đơn giản nhất: SUM trực tiếp trên cột Units
-- Lưu ý: Units = 1 cho 100% dòng trong dataset hiện tại
--   → Total Units = số giao dịch (row count of fct_Sales in context)
--   → Có thể thay bằng COUNTROWS(fct_Sales) — kết quả giống nhau với dataset này

Total Units =
SUM(fct_Sales[Units])
```

### Time Intelligence Variants
`Total Units PY` (dùng cho delta card VIS-02):
```
Total Units PY =
CALCULATE([Total Units], SAMEPERIODLASTYEAR(dim_Date[Date]))
```

### Target / Threshold
`[TBD — cần xác nhận với Sales Team]`

### Edge Cases

| Case | Behavior |
|------|---------|
| Units = 1 cho 100% rows | `Total Units` = `COUNTROWS(fct_Sales)` trong filter context — đây là đặc điểm dataset |
| Không có giao dịch | `BLANK` |
| Multi-unit orders | Không có trong dataset (Units luôn = 1). Nếu data source thay đổi trong tương lai, SUM vẫn hoạt động đúng |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-02 | P1 | KPI Card (+ delta YoY) |
| VIS-21 | P4 | Bar 2 trong Clustered Bar (so với Revenue) |

### Business Interpretation
Khi `Total Revenue` tăng nhưng `Total Units` không tăng tương ứng: giá bán trung bình đang tăng (positive mix shift). Khi Units tăng mạnh hơn Revenue: có thể đang bán nhiều sản phẩm rẻ hơn hoặc đang discount.

### Owner
Sales Team

---

## KPI-03 — Gross Margin
**Measure ID:** M-03 · **Display Folder:** `[Sales]`

### Name
`Gross Margin`

### Business Definition
Lợi nhuận gộp — phần doanh thu còn lại sau khi trừ giá vốn hàng bán (COGS). Đây là thước đo khả năng sinh lời của hoạt động bán hàng, trước các chi phí vận hành, marketing, và quản lý.

### Formula
```
Gross Margin = Σ Units × (Unit_Price − Unit_Cost)  ∀ transactions in filter context
             = Total Revenue − Cost of Goods Sold
```

### DAX Logic
```
-- SUMX cần thiết vì phải tính (Price - Cost) per row trước khi sum
-- Không thể tách thành: SUM(Revenue) - SUM(Cost) vì Cost là thuộc tính dim_Product
-- RELATED gọi dim_Product vì UnitCost nằm trong dim, không phải fct_Sales

Gross Margin =
SUMX(
    fct_Sales,
    fct_Sales[Units] * (
        RELATED(dim_Product[UnitPrice]) -
        RELATED(dim_Product[UnitCost])
    )
)
```

**Phụ thuộc relationship:** R2

### Actual Data Reference
- Total Gross Margin (all years): **$17,694,298**
- Margin rate: **27.00%** flat cho tất cả sản phẩm và categories (đặc điểm dataset)
- Per-transaction range: $5.66 → $55.28

### Target / Threshold
`[TBD — cần xác nhận với Finance Team]`  
Lưu ý: Với Margin % cố định 27%, `Gross Margin` biến động hoàn toàn theo `Total Revenue`.

### Edge Cases

| Case | Behavior |
|------|---------|
| Margin % = 27% cố định | Gross Margin luôn = 27% × Total Revenue trong mọi filter context. Không có sản phẩm nào có margin cao hơn hay thấp hơn |
| Không có giao dịch | `BLANK` |
| Discount / Promotion | Không có trong dataset. Nếu bổ sung sau: công thức cần điều chỉnh để trừ discount amount |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-03 | P1 | KPI Card Gross Margin $ |
| VIS-13 | P2 | Scatter Y-axis (Size of bubble — TBD) |
| VIS-11 | P2 | Không dùng trực tiếp, nhưng là input cho KPI-04 |

### Business Interpretation
Gross Margin $ phản ánh "tiền thực sự kiếm được" từ việc bán sản phẩm. Vì Margin % là hằng số 27%, mọi thay đổi Gross Margin $ đều tỷ lệ thuận với Revenue. Để cải thiện Gross Margin cần tăng Revenue hoặc thay đổi cấu trúc chi phí (không phản ánh được trong dataset hiện tại).

### Owner
Finance Team / CFO

---

## KPI-04 — Margin %
**Measure ID:** M-04 · **Display Folder:** `[Sales]`

### Name
`Margin %`

### Business Definition
Tỷ suất lợi nhuận gộp — phần trăm mỗi đồng doanh thu trở thành lợi nhuận gộp. Đây là thước đo hiệu quả định giá và quản lý chi phí của sản phẩm.

### Formula
```
Margin % = Gross Margin / Total Revenue × 100%
         = (Total Revenue − COGS) / Total Revenue
```

### DAX Logic
```
-- DIVIDE luôn được ưa dùng hơn "/" để xử lý division-by-zero an toàn
-- Tham số thứ 3 của DIVIDE là giá trị thay thế khi mẫu = 0 (default = BLANK)

Margin % =
DIVIDE(
    [Gross Margin],
    [Total Revenue]
)
-- Trả về BLANK (không phải 0 hay error) khi Total Revenue = 0

-- Cho KPI Card delta (pp — percentage point, không phải %):
Margin % Delta pp =
[Margin %] - CALCULATE([Margin %], SAMEPERIODLASTYEAR(dim_Date[Date]))
```

> ⚠️ **Delta Margin % phải tính theo pp (percentage point), không dùng DIVIDE.** Ví dụ: Margin % tăng từ 26% → 27% = +1pp, không phải +3.85%.

### Time Intelligence Variants
| Variant | Measure | Ghi chú |
|---------|---------|---------|
| Current | `Margin %` | Tỷ lệ trong filter context |
| Delta YoY (pp) | `Margin % Delta pp` | Hiệu số percentage point, ký hiệu ▼▲ |

### Actual Data Reference
- **27.00%** cố định cho tất cả 212 sản phẩm, mọi Category, mọi năm  
- Đây là đặc điểm của dataset — xem OQ-DC-05 (Accepted)  
- Card VIS-04 sẽ luôn hiển thị 27.00% bất kể filter nào được áp dụng  
- Delta pp YoY sẽ luôn = **0 pp**

### Target / Threshold
`[TBD — cần xác nhận với Finance Team]`  
Lưu ý thực tế: Do Margin % cố định 27%, threshold này không phân biệt được hiệu suất giữa các Period hay Category.

### Edge Cases

| Case | Behavior |
|------|---------|
| `Total Revenue = 0` (mẫu số = 0) | `DIVIDE` trả về `BLANK` — không xảy ra lỗi |
| Filter không có giao dịch | Cả tử và mẫu = BLANK → Margin % = BLANK |
| Matrix Total row | Phải tính `DIVIDE(SUM Gross Margin, SUM Revenue)` — **không phải AVERAGE** của các Margin % từng dòng. DAX measure tự động xử lý đúng khi dùng công thức trên |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-04 | P1 | KPI Card Margin % (+ delta pp YoY) |
| VIS-11 | P2 | Matrix column (27% flat cho tất cả rows) |
| VIS-13 | P2 | Scatter Y-axis (5 dots đều ở Y=27%) |

### Business Interpretation
27% Margin % có nghĩa là mỗi $1 doanh thu, VanArsdel giữ được $0.27 lợi nhuận gộp. Vì tỷ lệ này cố định, mọi biến động P&L đều đến từ Revenue volume, không phải pricing power hay cost efficiency.

### Owner
Finance Team / CFO

---

## KPI-05 — Revenue PY
**Measure ID:** M-05 · **Display Folder:** `[Sales]`

### Name
`Revenue PY` *(Prior Year)*

### Business Definition
Doanh thu của cùng kỳ năm trước. Dùng làm baseline để tính tăng trưởng YoY. Ví dụ: nếu đang xem tháng 3/2019, Revenue PY = doanh thu tháng 3/2018.

### Formula
```
Revenue PY = Total Revenue tại [same period - 1 year]
```

### DAX Logic
```
-- SAMEPERIODLASTYEAR yêu cầu:
-- 1. dim_Date phải được Mark as Date Table
-- 2. Có active relationship giữa fct_Sales[Date] và dim_Date[Date] (R1)
-- 3. Filter context phải chứa Date column (không dùng trên Month text label)

Revenue PY =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(dim_Date[Date])
)
```

**Phụ thuộc:** dim_Date marked as Date Table · R1 active

### Time Intelligence Variants
Measure này chính là variant Time Intelligence của KPI-01. Không có sub-variant.

### Actual Data Reference
| Khi filter... | Revenue PY trả về... |
|--------------|---------------------|
| Year = 2016 | Revenue 2015 = $10,594,682 |
| Year = 2017 | Revenue 2016 = $11,395,561 |
| Year = 2019 | Revenue 2018 = $13,039,509 |
| Year = 2020 | Revenue 2019 = $12,302,644 |
| **Year = 2015** | **BLANK** (không có 2014 data) |
| **Year = 2021** | Revenue 2020 H1 only = $5,956,963 ⚠️ |

### Target / Threshold
Không áp dụng — đây là reference measure, không có threshold.

### Edge Cases

| Case | Behavior | Xử lý |
|------|---------|-------|
| Year = 2015 (earliest) | `BLANK` — không có 2014 data | KPI card delta = BLANK (không hiển thị ▲/▼). VIS-05 Line chart: đường Prior Year trống |
| Year = 2021 | Trả về 2020 Revenue (H1 only = $5.96M) ⚠️ | **MISLEADING:** So sánh 2021 Budget ($10.99M) với 2020 H1 Actual sẽ cho YoY % không chính xác. P3 không dùng KPI-05, nhưng nếu P1 filter Year=2021 thì Revenue PY = H1/2020 — cần note cho user |
| Partial year filter (e.g., Jan-Jun) | Trả về Jan-Jun của năm trước | Behavior đúng, consistent |
| dim_Date không Mark as Date Table | `SAMEPERIODLASTYEAR` error hoặc kết quả sai | **Critical setup requirement** |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-01 | P1 | Tính delta YoY cho KPI card (Revenue PY là input cho KPI-06) |
| VIS-02 | P1 | Tính delta YoY Units (dùng tương tự cho Total Units PY) |
| VIS-03 | P1 | Tính delta YoY Gross Margin |
| VIS-05 | P1 | Line series "Prior Year" (đường nét đứt) |

### Business Interpretation
Revenue PY tự nó không có ý nghĩa độc lập — giá trị chỉ có nghĩa khi so sánh với kỳ hiện tại để tính KPI-06 (YoY %).

### Owner
Finance Team / Sales Analytics Team

---

## KPI-06 — Revenue YoY %
**Measure ID:** M-06 · **Display Folder:** `[Sales]`

### Name
`Revenue YoY %`

### Business Definition
Tỷ lệ tăng trưởng doanh thu so với cùng kỳ năm trước, biểu thị bằng %. Dương (+) = tăng trưởng. Âm (−) = sụt giảm. Đây là chỉ số cốt lõi để đánh giá tốc độ tăng trưởng của doanh nghiệp.

### Formula
```
Revenue YoY % = (Revenue Current − Revenue PY) / Revenue PY
              = (Revenue Current / Revenue PY) − 1
```

### DAX Logic
```
-- DIVIDE với Revenue PY làm mẫu số
-- Nếu Revenue PY = BLANK (năm đầu) → kết quả = BLANK (không phải error)

Revenue YoY % =
DIVIDE(
    [Total Revenue] - [Revenue PY],
    [Revenue PY]
)
-- Format: Percentage (0.00%)
```

### Time Intelligence Variants
Không có sub-variant (đây đã là time intelligence measure).  
Rolling 12-month YoY (`[Nice-to-have]`): dùng `DATESINPERIOD` thay vì filter context.

### Actual Data Reference
| Năm | YoY % | Ghi chú |
|-----|--------|---------|
| 2016 | **+7.6%** | Tăng trưởng ổn định |
| 2017 | **+7.5%** | Tăng trưởng ổn định |
| 2018 | **+6.5%** | Tăng trưởng chậm lại nhẹ |
| 2019 | **-5.7%** | Lần đầu sụt giảm |
| 2020 | **-51.6%** ⚠️ | **MISLEADING** — H1/2020 vs Full 2019 |

### Target / Threshold
`[TBD — cần xác nhận với Sales Team]`  
Gợi ý: ≥ 0% = growth (icon ▲ xanh), < 0% = decline (icon ▼ đỏ)

### Edge Cases

| Case | Behavior | Xử lý |
|------|---------|-------|
| Revenue PY = BLANK (Year=2015) | `DIVIDE` trả về BLANK | KPI card hiển thị "—" thay vì delta. Cần viết note hoặc tooltip |
| Year = 2020 | -51.6% ⚠️ | **DATA CAVEAT:** 2020 chỉ có H1 — con số này không phải YoY thực. Cần tooltip cảnh báo "2020 data: Jan-Jun only" |
| Year = 2021 | BLANK (không có 2021 Sales) | — |
| Month-level filter | Tính đúng cho tháng đó năm nay vs tháng đó năm trước | OK |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-01 | P1 | Delta text dưới KPI card (+12.4% YoY theo wireframe) |
| VIS-09 | P2 | Line series trên Secondary Y-axis (combo chart) |

### Business Interpretation
YoY % dương liên tục (2016–2018) cho thấy tăng trưởng bền vững. Sụt giảm 2019 (-5.7%) cần điều tra nguyên nhân — có thể do thị trường, sản phẩm, hay kênh bán. Con số -51.6% năm 2020 là artifact của dữ liệu không đầy đủ, không phải thực tế kinh doanh.

### Owner
Sales Analytics Team / CEO Office

---

## KPI-07 — Total Budget
**Measure ID:** M-09 · **Display Folder:** `[Budget]`

### Name
`Total Budget`

### Business Definition
Tổng doanh thu đã được lập kế hoạch (Budget) theo tháng và phân khúc sản phẩm. Budget là cam kết tài chính được duyệt cho năm kế hoạch — đây là baseline để đánh giá hiệu suất thực tế (Actual) và so sánh với dự báo (Forecast).

### Formula
```
Total Budget = Σ Revenue  where Type = "Budget" ∀ rows in fct_Budget in filter context
```

### DAX Logic
```
-- fct_Budget chứa cả Budget và Forecast — phân biệt bằng cột Type
-- CALCULATE với explicit filter đảm bảo không bị ảnh hưởng bởi slicer Type từ visual

Total Budget =
CALCULATE(
    SUM(fct_Budget[Revenue]),
    fct_Budget[Type] = "Budget"
)

-- Phụ thuộc:
-- R6: fct_Budget[MonthID] → dim_Date[MonthID]  (for Month axis filter)
-- R7: fct_Budget[SegmentKey] → dim_Segment[SegmentKey]  (for Segment filter)
```

### Time Intelligence Variants
| Variant | Measure | DAX Pattern |
|---------|---------|------------|
| Full year | `Total Budget` (base) | Khi không có Month filter |
| YTD | `Budget YTD` (KPI-11b) | `TOTALYTD([Total Budget], dim_Date[Date])` qua R6 |

### Actual Data Reference
| Năm | Type | Total |
|-----|------|-------|
| 2020 | Budget | $11,069,057 |
| 2021 | Budget | **$10,986,388** |
| 2020 | Forecast | *(không có)* |
| 2021 | Forecast | $10,991,884 |

### Target / Threshold
Budget chính là target — không có threshold trên Budget itself.  
Khi so với Actual: Actual ≥ Budget = đạt kế hoạch (icon ▲ xanh).

### Edge Cases

| Case | Behavior | Xử lý |
|------|---------|-------|
| Filter Year = 2020 với Month slicer | Trả về Budget 2020 cho tháng đó | OK |
| Segment = `Rural-Productivity` | **BLANK** — không có Budget row cho segment này | Accepted (OQ-DC-08). VIS-18/19 sẽ hiển thị BLANK cho Rural-Productivity |
| Khi filter dim_Segment (P3 slicer) | Filter đi qua R7 → dim_Segment → fct_Budget | OK sau APPROVE-01 |
| Khi filter dim_Product[Segment] | **Không filter fct_Budget** (không có relationship) | ❌ Bug nếu dùng sai slicer — đã fix bằng APPROVE-01 |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-15b | P3 | KPI Card "Total Budget 2021" |
| VIS-16 | P3 | Column bars Series 1 |
| VIS-17 | P3 | Line 1 (Budget line) |
| VIS-18 | P3 | Baseline cho Waterfall variance |
| VIS-19 | P3 | Matrix column "Budget" |

### Business Interpretation
Budget thể hiện kỳ vọng doanh thu đã được ban lãnh đạo phê duyệt. Tổng Budget 2021 = $10.99M phân bổ chủ yếu vào Urban-Moderation ($6.2M, 56%) và Urban-Convenience ($2.8M, 25%). Khi Forecast gần bằng Budget (chênh lệch chỉ $5,495), điều này cho thấy dự báo rất nhất quán với kế hoạch ban đầu.

### Owner
Finance Team / FP&A

---

## KPI-08 — Total Forecast
**Measure ID:** M-10 · **Display Folder:** `[Budget]`

### Name
`Total Forecast`

### Business Definition
Tổng doanh thu dự báo (Forecast) — là ước tính cập nhật về kết quả tài chính dự kiến, thường được điều chỉnh định kỳ dựa trên thực tế kinh doanh. Forecast phản ánh kỳ vọng mới nhất, trong khi Budget là kế hoạch ban đầu được khóa cứng từ đầu năm.

### Formula
```
Total Forecast = Σ Revenue  where Type = "Forecast" ∀ rows in fct_Budget in filter context
```

### DAX Logic
```
Total Forecast =
CALCULATE(
    SUM(fct_Budget[Revenue]),
    fct_Budget[Type] = "Forecast"
)
```

**Lưu ý:** Chỉ có Forecast 2021 (không có Forecast 2020) trong dataset.

### Time Intelligence Variants
| Variant | Measure | Ghi chú |
|---------|---------|---------|
| Full year | `Total Forecast` (base) | — |
| YTD | `Forecast YTD` (KPI-11c) | `TOTALYTD([Total Forecast], dim_Date[Date])` |

### Actual Data Reference
- Total Forecast 2021: **$10,991,884**
- By Segment (top 3): Moderation $6,146,055 · Convenience $2,822,563 · Productivity $486,709

### Target / Threshold
Không có threshold riêng. Được so với Budget (KPI-07) qua KPI-09.

### Edge Cases

| Case | Behavior |
|------|---------|
| Filter Year = 2020 | `BLANK` — không có Forecast 2020 |
| Segment = `Rural-Productivity` | `BLANK` — không có Forecast row |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-15b | P3 | KPI Card "Total Forecast 2021" |
| VIS-16 | P3 | Column bars Series 2 |
| VIS-17 | P3 | Line 2 (Forecast line, dashed) |
| VIS-18 | P3 | Điểm so sánh trong Waterfall |
| VIS-19 | P3 | Matrix column "Forecast" |

### Business Interpretation
Khi Forecast > Budget: đội ngũ kỳ vọng vượt kế hoạch. Khi Forecast < Budget: cần hành động can thiệp. Trong dataset 2021, Forecast gần như bằng Budget (+$5,495, +0.05%) — cho thấy tình hình kinh doanh dự kiến diễn ra đúng kế hoạch với rất ít điều chỉnh.

### Owner
Finance Team / FP&A

---

## KPI-09 — Budget Variance $
**Measure ID:** M-13 · **Display Folder:** `[Variance]`

### Name
`Budget Variance`

### Business Definition
Chênh lệch giữa Forecast và Budget (trong phạm vi P3 — không có Actual 2021). Giá trị dương (+) = Forecast cao hơn Budget (kỳ vọng lạc quan hơn). Giá trị âm (−) = Forecast thấp hơn Budget (kỳ vọng thận trọng hơn).

### Formula
```
Budget Variance = Total Forecast − Total Budget
               = KPI-08 − KPI-07
```

> **[Revised v1.1]** Công thức ban đầu trong report-spec là `Actual − Budget`, nhưng P3 đã được scope lại thành Budget vs Forecast 2021 (không có Actual). Do đó: `Budget Variance = Forecast − Budget`.

### DAX Logic
```
Budget Variance =
[Total Forecast] - [Total Budget]

-- Kết quả theo Segment 2021 (từ data thực):
-- Convenience: +$67,027 (+2.4%)  ← Forecast lạc quan hơn
-- Productivity: +$13,796 (+2.9%)  ← Forecast lạc quan hơn
-- Moderation:  -$61,767 (-1.0%)  ← Forecast thận trọng hơn
-- All Season:   -$6,705 (-2.3%)  ← Forecast thận trọng hơn
-- Total:         +$5,495 (+0.05%) ← Gần như bằng nhau
```

### Time Intelligence Variants
Không có — Variance là point-in-time comparison, không có YoY variant.

### Actual Data Reference
| Segment | Budget 2021 | Forecast 2021 | Variance $ | Variance % |
|---------|------------|--------------|-----------|-----------|
| Moderation | $6,207,821 | $6,146,055 | **-$61,767** | -1.0% |
| Convenience | $2,755,536 | $2,822,563 | **+$67,027** | +2.4% |
| Productivity | $472,912 | $486,709 | **+$13,796** | +2.9% |
| Accessory | $897,093 | $893,244 | -$3,849 | -0.4% |
| All Season | $296,898 | $290,193 | -$6,706 | -2.3% |
| Extreme | $252,751 | $251,651 | -$1,100 | -0.4% |
| Youth | $89,570 | $87,494 | -$2,076 | -2.3% |
| Regular | $9,980 | $10,035 | +$56 | +0.6% |
| Select | $3,828 | $3,941 | +$113 | +3.0% |
| **Total** | **$10,986,388** | **$10,991,884** | **+$5,495** | **+0.05%** |

### Target / Threshold
- Variance = 0: Forecast hoàn toàn bằng Budget  
- Variance > 0: Forecast lạc quan hơn (xanh lá trong Waterfall)  
- Variance < 0: Forecast thận trọng hơn (đỏ trong Waterfall)  
`[TBD]` Ngưỡng "đáng lo ngại": ≥ ±10% variance per Segment?

### Edge Cases

| Case | Behavior |
|------|---------|
| Budget = BLANK, Forecast = BLANK | Variance = BLANK |
| Budget có nhưng Forecast = BLANK (Rural-Productivity) | Variance = 0 − Budget = âm Budget ⚠️ Misleading | Cần xử lý: `IF(ISBLANK([Total Forecast]), BLANK(), [Total Forecast] - [Total Budget])` |
| Variance tổng gần = 0 ($5,495 trên $11M) | Waterfall bars rất nhỏ | Acceptable — phản ánh đúng reality |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-15c | P3 | KPI Card "Forecast vs Budget Variance $" |
| VIS-18 | P3 | Waterfall bar height cho từng Segment |
| VIS-19 | P3 | Matrix column "Variance $" |

### Business Interpretation
Variance nhỏ (+$5,495 / +0.05%) cho thấy FP&A team đang dự báo rất conservative — Forecast gần như chụp lại Budget. Nhìn theo Segment: Convenience và Productivity được kỳ vọng tốt hơn plan, trong khi Moderation (segment lớn nhất) được điều chỉnh giảm nhẹ.

### Owner
Finance Team / FP&A

---

## KPI-10 — Forecast Variance $
**Measure ID:** M-14 · **Display Folder:** `[Variance]`

### Name
`Forecast Variance`

### Business Definition
Trong scope P3 (Budget vs Forecast 2021), đây là measure đối xứng với KPI-09 — thể hiện góc nhìn ngược lại: Budget so với Forecast.

### Formula
```
Forecast Variance = Total Budget − Total Forecast
```

### DAX Logic
```
-- Symmetric với KPI-09, đổi chiều
-- Dương (+): Budget cao hơn Forecast (plan ambitious hơn dự báo)
-- Âm (-):   Forecast cao hơn Budget (dự báo lạc quan hơn plan)

Forecast Variance =
[Total Budget] - [Total Forecast]

-- Với dataset 2021: = $10,986,388 - $10,991,884 = -$5,495
-- (Forecast cao hơn Budget một chút)
```

### Target / Threshold
Tương tự KPI-09, nhưng ngược dấu.

### Edge Cases
Tương tự KPI-09.

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-15d | P3 | KPI Card "Forecast Variance" |

### Business Interpretation
Dùng khi muốn nhấn mạnh góc nhìn "Budget có đang conservative không?" thay vì "Forecast có đang lạc quan không?".

### Owner
Finance Team / FP&A

---

## KPI-11 — Revenue YTD
**Measure ID:** M-07 · **Display Folder:** `[Sales]`

### Name
`Revenue YTD`

### Business Definition
Doanh thu lũy kế từ đầu năm đến ngày hiện tại (hoặc ngày cuối cùng trong filter context). Cho phép so sánh tiến độ đạt kế hoạch trong năm với Budget/Forecast YTD.

### Formula
```
Revenue YTD = Σ Total Revenue  from Jan 1 [current year] to [current date in context]
```

### DAX Logic
```
-- Fiscal year = Calendar Year (Jan 1 - Dec 31)
-- Không cần tham số year_end_date

Revenue YTD =
TOTALYTD(
    [Total Revenue],
    dim_Date[Date]
)

-- Equivalent to:
-- CALCULATE([Total Revenue],
--     DATESYTD(dim_Date[Date]))

-- Phụ thuộc: dim_Date marked as Date Table
```

### Time Intelligence Variants
| Variant | DAX | Ghi chú |
|---------|-----|---------|
| YTD Current | `Revenue YTD` (base) | — |
| YTD Prior Year | `CALCULATE([Revenue YTD], SAMEPERIODLASTYEAR(...))` | Cho YoY YTD comparison |
| MTD | `TOTALMTD([Total Revenue], dim_Date[Date])` | Nice-to-have |
| QTD | `TOTALQTD([Total Revenue], dim_Date[Date])` | Nice-to-have |

### Actual Data Reference
| Context | Revenue YTD |
|---------|------------|
| Year=2019 (full) | $12,302,644 |
| Year=2020 | $5,956,963 (**H1 only — Jan–Jun**) |
| Year=2021 | **BLANK** (no Sales data) |
| Year=2018, filter Q1 | $2,899,628 (Q1 only) |

### Target / Threshold
`[TBD]` — thường so với Budget YTD (KPI-11b) để tính variance.

### Edge Cases

| Case | Behavior | Ghi chú |
|------|---------|---------|
| Year = 2020 | Trả về H1 only ($5.96M) ⚠️ | **Partial year data** — hiển thị cảnh báo trong tooltip |
| Year = 2021 | **BLANK** | Không có Sales 2021. Tooltip: "No actuals available for 2021" |
| Month filter Jan only | Revenue Jan của năm đó | YTD = MTD khi chỉ filter tháng 1 |
| dim_Date không Mark as Date Table | `TOTALYTD` sẽ không hoạt động đúng | Critical setup |

### Visual Usage
Không có visual riêng cho Revenue YTD trong P1–P4 (vì không có Actual 2021 cho P3). Được dùng gián tiếp qua KPI card VIS-15a nếu trong tương lai có Actual.

### Owner
Finance Team

---

## KPI-11b — Budget YTD
**Measure ID:** M-11 · **Display Folder:** `[Budget]`

### Name
`Budget YTD`

### Business Definition
Ngân sách lũy kế từ đầu năm đến tháng đang xem. Cho phép so sánh tiến độ ngân sách đang giải ngân so với kế hoạch đầu năm.

### Formula
```
Budget YTD = Σ Budget Revenue  from Jan [year] to [current month in context]
```

### DAX Logic
```
-- fct_Budget là monthly grain, không phải daily
-- TOTALYTD hoạt động qua R6 (fct_Budget[MonthID] → dim_Date[MonthID])
-- dim_Date làm bridge từ daily context sang monthly grain

Budget YTD =
TOTALYTD(
    [Total Budget],
    dim_Date[Date]
)
```

### Actual Data Reference
Budget 2021 cumulative (tháng):

| Tháng | Budget YTD |
|-------|-----------|
| Jan | $529,371 |
| Apr | $3,758,241 |
| Jun | $6,039,618 |
| Sep | $9,244,676 |
| Dec | $10,986,388 |

### Edge Cases

| Case | Behavior |
|------|---------|
| Year = 2020, Month > Jun | Budget YTD có data đủ 12 tháng | OK |
| Year = 2022+ | BLANK (ngoài phạm vi data) | — |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-19 | P3 | Matrix column (input to Variance) |

### Owner
Finance Team / FP&A

---

## KPI-11c — Forecast YTD
**Measure ID:** M-12 · **Display Folder:** `[Budget]`

### Name
`Forecast YTD`

### Business Definition
Dự báo doanh thu lũy kế từ đầu năm đến tháng đang xem.

### Formula
```
Forecast YTD = Σ Forecast Revenue  from Jan [year] to [current month in context]
```

### DAX Logic
```
Forecast YTD =
TOTALYTD(
    [Total Forecast],
    dim_Date[Date]
)
```

### Edge Cases
Tương tự KPI-11b. Chỉ có Forecast 2021 — filter Year=2020 → BLANK.

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-19 | P3 | Matrix column (input to Variance) |

### Owner
Finance Team / FP&A

---

## KPI-12 — Customer Count
**Measure ID:** M-08 · **Display Folder:** `[Sales]`

### Name
`Customer Count`

### Business Definition
Số lượng khách hàng duy nhất đã thực hiện ít nhất một giao dịch mua hàng trong kỳ được chọn. Là thước đo độ rộng của tệp khách hàng — phân biệt với `Total Units` (thước đo khối lượng giao dịch).

### Formula
```
Customer Count = COUNT DISTINCT(CustomerID)  ∀ transactions in filter context
```

### DAX Logic
```
-- DISTINCTCOUNT đếm số CustomerID unique trong fct_Sales theo filter context
-- Không đếm customers trong dim_Customer chưa có giao dịch

Customer Count =
DISTINCTCOUNT(fct_Sales[CustomerID])

-- Lưu ý: nếu cần đếm tất cả customers kể cả chưa mua (dim_Customer):
-- Customer Count All = COUNTROWS(dim_Customer)  → 282,597
```

### Time Intelligence Variants
| Variant | DAX | Ghi chú |
|---------|-----|---------|
| Current | `Customer Count` (base) | Customers với giao dịch trong filter |
| New customers | `[TBD]` | Cần history so sánh — Nice-to-have |
| Returning customers | `[TBD]` | Nice-to-have |

### Actual Data Reference
| Scope | Customer Count |
|-------|---------------|
| All years total | **282,596** unique |
| 2015 | 112,081 |
| 2016 | 116,280 |
| 2017 | 124,275 |
| 2018 | 129,551 |
| 2019 | 126,434 |
| 2020 (H1) | 64,197 |
| Customers in dim but NO sales | **1** (dim_Customer has 282,597 rows) |
| Avg transactions per customer | **2.39** (max = 3) |

### Target / Threshold
`[TBD — cần xác nhận với Marketing Team]`

### Edge Cases

| Case | Behavior |
|------|---------|
| Không có giao dịch trong kỳ | **BLANK** (không phải 0) |
| 1 customer mua nhiều lần | Đếm 1 lần (DISTINCTCOUNT) |
| Filter theo Region | Đếm customers có địa chỉ trong Region đó (qua R3→R5 chain) |
| Customer mua nhiều Categories | Xuất hiện ở tất cả các Category slice |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-23 | P4 | Bubble size trong Bubble Map |

### Business Interpretation
282,596 customers đã mua ít nhất một lần trong 5.5 năm. Hầu hết mua 2–3 lần (max = 3). Customer concentration thấp — top 10 customers chỉ chiếm revenue rất nhỏ (~$600/customer so với total $65.5M). Dataset này là mass-market, không phải B2B với few large accounts.

### Owner
Marketing Team / Customer Success Team

---

## KPI-13 — Variance %
**Measure ID:** M-15 · **Display Folder:** `[Variance]`

### Name
`Variance %`

### Business Definition
Tỷ lệ chênh lệch giữa Forecast và Budget, biểu thị bằng %. Cho phép so sánh variance tương đối giữa các Segment có quy mô khác nhau (Moderation $6.2M vs Regular $10K).

### Formula
```
Variance % = (Total Forecast − Total Budget) / Total Budget × 100%
           = Budget Variance / Total Budget
```

### DAX Logic
```
Variance % =
DIVIDE(
    [Budget Variance],    -- KPI-09: Forecast - Budget
    [Total Budget]        -- KPI-07
)
-- Format: Percentage (0.00%)
-- Trả về BLANK khi Total Budget = BLANK hoặc = 0
```

### Actual Data Reference
| Segment | Variance % |
|---------|-----------|
| Select | +3.0% |
| Productivity | +2.9% |
| Convenience | +2.4% |
| Regular | +0.6% |
| **Total** | **+0.05%** |
| Extreme | -0.4% |
| Accessory | -0.4% |
| Moderation | -1.0% |
| Youth | -2.3% |
| All Season | -2.3% |

### Target / Threshold
- `[TBD]` Ngưỡng acceptable variance: ±5%?  
- > +10%: Forecast có thể không thực tế  
- < -10%: Budget có thể quá aggressive

### Edge Cases

| Case | Behavior |
|------|---------|
| Budget = 0 hoặc BLANK | `DIVIDE` → BLANK |
| Rural-Productivity (Budget=BLANK) | Variance % = BLANK | Xử lý: `IF(ISBLANK([Total Budget]), BLANK(), [Budget Variance] / [Total Budget])` |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-15d | P3 | KPI Card sub-label (Variance %) |
| VIS-19 | P3 | Matrix column cuối "Var%" |

### Business Interpretation
Variance % giúp xác định Segment nào FP&A "tự tin" hơn (variance nhỏ) và Segment nào có sự bất đồng nhiều nhất giữa Budget và Forecast. Với total variance chỉ +0.05%, Forecast 2021 là bản sao gần như giống hệt Budget.

### Owner
Finance Team / FP&A

---

## M-16 — Customer Display Name
**Measure ID:** M-16 · **Display Folder:** `[Display]`

### Name
`Customer Display Name`

### Business Definition
Tên hiển thị của khách hàng dưới dạng "Họ, Tên đệm viết tắt." (ví dụ: "Alexander, M."). Được dùng trong bảng Top 10 Customers thay vì chuỗi email phức tạp.

### Formula
```
Display Name = LastName & ", " & FirstInitial & "."
Extracted from: "(email@domain): LastName, FirstName"
```

### DAX Logic
```
-- Đây KHÔNG phải DAX measure — đã được implement làm Power Query column
-- trong dim_Customer[CustomerDisplayName]

-- Power Query M code (đã áp dụng):
-- afterColon = Text.AfterDelimiter([EmailName], "): ")
-- lastName   = Text.BeforeDelimiter(afterColon, ", ")
-- firstName  = Text.AfterDelimiter(afterColon, ", ")
-- result     = lastName & ", " & Text.Start(firstName, 1) & "."

-- Trong DAX, VIS-24 chỉ cần reference column:
-- dim_Customer[CustomerDisplayName]
-- Không cần DAX formula.
```

### Edge Cases

| Case | Behavior |
|------|---------|
| Email Name không đúng format | Extract fail → hiển thị raw string. Chưa có case này trong data |
| Duplicate display names | Có thể xảy ra ("Smith, J." cho nhiều người). VIS-24 dùng TopN by Revenue → sẽ hiện đúng người |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-24 | P4 | Table column hiển thị tên customer |

### Owner
Marketing Team / Customer Success Team

---

## M-17 — Revenue Rank
**Measure ID:** M-17 · **Display Folder:** `[Display]`

### Name
`Revenue Rank`

### Business Definition
Thứ hạng của một entity (Product hoặc Customer) theo doanh thu, từ cao nhất (1) đến thấp nhất. Hữu ích khi cần hiển thị số thứ hạng trong bảng.

### Formula
```
Rank = Position of [entity] sorted by Total Revenue descending
```

### DAX Logic
```
-- Dùng RANKX — phức tạp hơn visual-level TopN filter
-- Chỉ cần nếu muốn hiện CỘT SỐ THỨ HẠNG trong table

-- Ví dụ cho Product ranking (VIS-08):
Product Revenue Rank =
RANKX(
    ALL(dim_Product[Product]),  -- Rank against all products
    [Total Revenue],             -- Sort by Revenue
    ,                            -- Descending by default
    DESC,
    DENSE                        -- No gaps in ranking
)

-- Ví dụ cho Customer ranking (VIS-24):
Customer Revenue Rank =
RANKX(
    ALL(dim_Customer[CustomerDisplayName]),
    [Total Revenue],
    ,
    DESC,
    DENSE
)
```

### Priority
**Nice-to-have** — VIS-08 và VIS-24 dùng visual-level TopN filter, không cần rank column. Chỉ tạo M-17 nếu stakeholder yêu cầu hiển thị số thứ hạng (1, 2, 3...) như một cột riêng trong table.

### Edge Cases

| Case | Behavior |
|------|---------|
| Tie in Revenue | `DENSE` → cùng rank, không skip số tiếp theo |
| Filter thay đổi | RANKX tính lại động — thứ hạng thay đổi khi filter |
| ALL() context | Phải dùng `ALL()` để rank không bị ảnh hưởng bởi filter visual |

### Visual Usage
| VIS-ID | Page | Vai trò |
|--------|------|---------|
| VIS-08 | P1 | Optional — thứ hạng 1–5 |
| VIS-24 | P4 | Optional — thứ hạng 1–10 |

### Owner
Sales Analytics Team

---

## Tổng kết

### Summary Dashboard

| KPI ID | Tên | Folder | Dependency | Time Intel | Edge Case chính |
|--------|-----|--------|-----------|-----------|----------------|
| KPI-01 | Total Revenue | Sales | R1, R2 | YTD, YoY | BLANK khi không có data; 2020 = H1 only |
| KPI-02 | Total Units | Sales | R1 | YoY | Units luôn = 1 |
| KPI-03 | Gross Margin | Sales | R1, R2 | YoY | Margin 27% fixed |
| KPI-04 | Margin % | Sales | Derived | Delta pp | DIVIDE chia 0 |
| KPI-05 | Revenue PY | Sales | R1 + Date Table | — | BLANK ở 2015; 2020 misleading |
| KPI-06 | Revenue YoY % | Sales | Derived | — | -51.6% 2020 misleading |
| KPI-07 | Total Budget | Budget | R6, R7 | YTD | BLANK khi filter dim_Product sai |
| KPI-08 | Total Forecast | Budget | R6, R7 | YTD | BLANK khi Year≠2021 |
| KPI-09 | Budget Variance | Variance | Derived | — | Rural-Productivity = BLANK |
| KPI-10 | Forecast Variance | Variance | Derived | — | Symmetric với KPI-09 |
| KPI-11 | Revenue YTD | Sales | R1 + Date Table | — | BLANK khi Year=2021 |
| KPI-11b | Budget YTD | Budget | R6 + Date Table | — | Chỉ 2020–2021 |
| KPI-11c | Forecast YTD | Budget | R6 + Date Table | — | Chỉ 2021 |
| KPI-12 | Customer Count | Sales | R3 | — | 1 customer không có sale |
| KPI-13 | Variance % | Variance | Derived | — | DIVIDE chia 0 |
| M-16 | Customer Display Name | Display | PQ column | — | Duplicate name |
| M-17 | Revenue Rank | Display | RANKX | — | Nice-to-have only |

### Critical Setup Requirements
1. **dim_Date phải được Mark as Date Table** (Date column) — ảnh hưởng KPI-05, 06, 07, 08, 11, 11b, 11c
2. **dim_Date[MonthName] sort by dim_Date[MonthNo]** — ảnh hưởng tất cả axis tháng
3. **R6 relationship (fct_Budget[MonthID] → dim_Date[MonthID]) phải active** — ảnh hưởng P3
4. **P3 Segment slicer phải dùng dim_Segment[Segment]** (không phải dim_Product) — APPROVE-01

---

*End of kpi-catalog.md — Version 1.0*  
*Next: DAX code đầy đủ sẽ được generate trong TMDL ở Prompt 8*
