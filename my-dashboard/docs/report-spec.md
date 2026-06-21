# report-spec.md
## VanArsdel Sales Dashboard — Report Specification
**Version:** 1.2  
**Status:** Approved — Single Source of Truth  
**Created:** 2026-06-20  
**Updated:** 2026-06-20 — v1.1: OQ-DC-07 VIS-12 replaced; OQ-DC-15 P3 scoped to 2021 Budget+Forecast; OQ-DC-14 ZipCode → TEXT  
**Updated:** 2026-06-20 — v1.2: APPROVE-01 P3 Segment slicer → dim_Segment[Segment]; APPROVE-02 Device typo fixed + DeviceGroup added  
**Sources:** PDF Wireframe (4 pages) + PDF Mô tả Dashboard (5 pages) + Data Cleaning Phase  
**Data as of:** Phase 1 clean files (VanArsdel_Actuals.xlsx · VanArsdel_Budget_Forecast.xlsx)

---

## Document Conventions

| Ký hiệu | Ý nghĩa |
|---------|---------|
| `[Explicit]` | PDF nêu rõ ràng |
| `[Inferred]` | Suy luận có cơ sở từ context |
| `[TBD]` | Cần xác nhận thêm |
| `KPI-xx` | Tham chiếu KPI được định nghĩa ở Section 1 |
| `VIS-xx` | Tham chiếu Visual được định nghĩa trong mỗi Page |
| `MVP` | Must-have cho lần release đầu |
| `Phase 2` | Sau MVP, nên có |
| `Nice-to-have` | Tùy chọn, không block release |

---

## Section 1 — KPI Master List

Danh sách tất cả DAX Measures được sử dụng xuyên suốt 4 pages. Đây là nguồn định nghĩa duy nhất — không định nghĩa lại trong từng page.

| KPI ID | Tên Measure | DAX Formula | Bảng nguồn | Priority |
|--------|-------------|-------------|------------|----------|
| KPI-01 | Total Revenue | `SUMX(Sales, Sales[Units] * RELATED(Product[Unit Price]))` | fact_sales, dim_product | MVP |
| KPI-02 | Total Units | `SUM(Sales[Units])` | fact_sales | MVP |
| KPI-03 | Gross Margin | `SUMX(Sales, Sales[Units] * (RELATED(Product[Unit Price]) - RELATED(Product[Unit Cost])))` | fact_sales, dim_product | MVP |
| KPI-04 | Margin % | `DIVIDE([Gross Margin], [Total Revenue])` | derived | MVP |
| KPI-05 | Revenue YoY (PY) | `CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Date[Date]))` | dim_date | MVP |
| KPI-06 | Revenue YoY % | `DIVIDE([Total Revenue] - [Revenue YoY (PY)], [Revenue YoY (PY)])` | derived | MVP |
| KPI-07 | Total Budget | `CALCULATE(SUM(Budget_Forecast[Revenue]), Budget_Forecast[Type] = "Budget")` | fact_budget_forecast | MVP |
| KPI-08 | Total Forecast | `CALCULATE(SUM(Budget_Forecast[Revenue]), Budget_Forecast[Type] = "Forecast")` | fact_budget_forecast | MVP |
| KPI-09 | Budget Variance | `[Total Revenue] - [Total Budget]` | derived | MVP |
| KPI-10 | Forecast Variance | `[Total Revenue] - [Total Forecast]` | derived | MVP |
| KPI-11 | Revenue YTD | `TOTALYTD([Total Revenue], Date[Date])` | dim_date (Calendar Year) | MVP |
| KPI-11b | Budget YTD | `TOTALYTD([Total Budget], Date[Date])` | dim_date | MVP |
| KPI-11c | Forecast YTD | `TOTALYTD([Total Forecast], Date[Date])` | dim_date | MVP |
| KPI-12 | Customer Count | `DISTINCTCOUNT(Sales[CustomerID])` | fact_sales | MVP |
| KPI-13 | Variance % vs Budget | `DIVIDE([Budget Variance], [Total Budget])` | derived | MVP |

> **Note KPI-05:** Được gọi là `[Revenue YoY (PY)]` trong tài liệu này để phân biệt với `[Revenue YoY %]` (KPI-06).  
> **Note KPI-11:** Fiscal year = Calendar Year (Jan–Dec) — không cần tham số `year_end_date` trong `TOTALYTD`.

---

## Section 2 — Data Sources

| Nguồn | File | Bảng sau clean | Rows | Granularity |
|-------|------|----------------|------|-------------|
| Actuals | VanArsdel_Actuals.xlsx | dim_date | 2,557 | 1 row / ngày (2015–2021) |
| Actuals | VanArsdel_Actuals.xlsx | dim_campaign | 22 | 1 row / CampaignID |
| Actuals | VanArsdel_Actuals.xlsx | dim_customer | 282,597 | 1 row / CustomerID |
| Actuals | VanArsdel_Actuals.xlsx | dim_product | 212 | 1 row / ProductID |
| Actuals | VanArsdel_Actuals.xlsx | dim_geo | 39,948 | 1 row / ZipCode |
| Actuals | VanArsdel_Actuals.xlsx | fact_sales | 675,235 | 1 row / giao dịch |
| Budget/Forecast | VanArsdel_Budget_Forecast.xlsx | fact_budget_forecast | 324 | 1 row / (Type, MonthID, Category, Segment) |

**Refresh frequency:** `[TBD — cần xác nhận với stakeholder]`  
**Load method:** `[TBD — Import Mode vs DirectQuery]`

---

## Section 3 — Global Slicer Behavior

`[Inferred]` Dựa trên pattern từ PDF wireframe, áp dụng cho toàn bộ dashboard:

- Slicers trong cùng một page cross-filter lẫn nhau theo mặc định.
- Slicers **không** sync across pages (mỗi page có filter set riêng biệt) — `[Inferred]` vì mỗi page có filter bar khác nhau trong wireframe.
- Filter lựa chọn mặc định khi mở report: `[TBD — cần xác nhận]` (ví dụ: Year = 2021).

---

---

# P1 — Executive Summary

## Business Objective

`[Explicit]` Cung cấp tổng quan hiệu suất kinh doanh cấp điều hành (C-level) cho VanArsdel. Page này trả lời câu hỏi "Chúng ta đang ở đâu?" — tổng doanh thu, lợi nhuận, xu hướng theo tháng, phân bổ danh mục sản phẩm, hiệu suất địa lý, và top sản phẩm bán chạy nhất, tất cả so sánh với cùng kỳ năm trước.

---

## User Questions

| Người hỏi | Câu hỏi |
|-----------|---------|
| CEO / C-level | Tổng doanh thu, đơn vị bán, biên lợi nhuận tháng/quý/năm này là bao nhiêu? |
| CEO / C-level | So với năm ngoái, chúng ta tốt hơn hay kém hơn? Bao nhiêu %? |
| Sales Director | Tháng nào trong năm doanh thu cao nhất / thấp nhất? |
| Product Manager | Danh mục nào (Urban/Mix/Accessory/Rural/Youth) đóng góp nhiều nhất? |
| Regional Manager | Bang / khu vực nào đang dẫn đầu về doanh thu? |
| Sales Director | 5 sản phẩm nào đang bán chạy nhất hiện tại? |

---

## Priority

**MVP** — Page quan trọng nhất, phải hoàn thành trước bất kỳ page nào khác.

---

## KPI Cards

| VIS ID | KPI | Tham chiếu | Hiển thị | Delta |
|--------|-----|-----------|----------|-------|
| VIS-01 | Total Revenue | KPI-01 | `$14.2M` (ví dụ mẫu từ wireframe) | ▲ +12.4% YoY (KPI-06) |
| VIS-02 | Total Units | KPI-02 | `43.8K` | ▲ +8.2% YoY |
| VIS-03 | Gross Margin | KPI-03 | `$4.1M` | ▲ +9.1% YoY |
| VIS-04 | Margin % | KPI-04 | `28.9%` | ▼ -0.8pp YoY |

> `[Explicit]` 4 KPI cards nằm ngang hàng ở trên cùng (banner row). Delta YoY hiển thị icon mũi tên màu: ▲ xanh = tăng, ▼ đỏ = giảm. Margin % delta dùng đơn vị **pp** (percentage point), không phải %. `[Inferred]` Conditional formatting: icon/màu tự động theo hướng tốt/xấu.

---

## Charts

### VIS-05 — Revenue by Month
`[Explicit]`
- **Loại:** Line Chart
- **Vị trí:** Giữa trái
- **Trục X:** `Date[Month]` (Jan → Dec)
- **Series 1:** Actual — `KPI-01` (Total Revenue) — line solid
- **Series 2:** Prior Year — `KPI-05` (Revenue YoY PY) — line dashed
- **Mục đích:** So sánh xu hướng doanh thu theo tháng với cùng kỳ năm trước, phát hiện tháng nào tốt/xấu hơn năm ngoái.
- **Legend:** `— Actual   - - Prior Year`

### VIS-06 — Revenue by Category
`[Explicit]`
- **Loại:** Donut Chart
- **Vị trí:** Giữa phải
- **Dimension:** `Product[Category]`, `Product[Segment]`
- **Measure:** `KPI-01` (Total Revenue)
- **Slices:** Urban · Mix · Accessory · Rural · Youth (5 categories)
- **Mục đích:** Thể hiện tỷ trọng doanh thu của từng danh mục sản phẩm trong tổng doanh thu.

### VIS-07 — Revenue by State (USA)
`[Explicit]`
- **Loại:** Filled Map (Choropleth — tô màu nhiệt theo doanh thu)
- **Vị trí:** Dưới trái
- **Dimension:** `Geo[State]`, `Geo[Region]`
- **Measure:** `KPI-01` (Total Revenue)
- **Mục đích:** Trực quan hóa phân bổ doanh thu theo địa lý cấp bang (USA), giúp xác định khu vực mạnh/yếu nhanh chóng.
- **Note:** `[Inferred]` Màu càng đậm = doanh thu càng cao. Tooltip hiển thị State name + Revenue.

### VIS-08 — Top 5 Products
`[Explicit]`
- **Loại:** Horizontal Bar Chart
- **Vị trí:** Dưới phải
- **Dimension:** `Product[Product]`, `Product[Category]`
- **Measure:** `KPI-01` (Total Revenue)
- **Ranking:** Top 5 sản phẩm theo Revenue (descending) — fixed N=5
- **Mẫu từ wireframe:** Maximus RP-01 · Maximus UM-01 · Maximus RS-01 · Product D · Product E
- **Mục đích:** Nhanh chóng nhận diện sản phẩm star trong portfolio.

---

## Tables

Không có table trên P1. `[Explicit]`

---

## Filters / Slicers

`[Explicit]` — Filter bar nằm ngang trên cùng, phía trên KPI cards:

| Slicer | Field | Loại |
|--------|-------|------|
| Year | `Date[Year]` | Single/Multi select |
| Quarter | `Date[Quarter]` | Single/Multi select |
| Region | `Geo[Region]` | Single/Multi select |
| Category | `Product[Category]` | Single/Multi select |
| Manufacturer | `Product[Manufacturer]` | Single/Multi select |

---

## Drill-through

| Nguồn | Đích | Field truyền qua | Mục đích |
|-------|------|-----------------|---------|
| VIS-07 (Map — State) | P2 Sales Performance | `Geo[State]` | Drill từ bang → xem chi tiết doanh số tại bang đó |
| VIS-08 (Top 5 Products — Product) | P2 Sales Performance | `Product[Product]` | Drill từ product → xem YoY trend và margin của sản phẩm đó |

> `[Inferred]` PDF không nêu tường minh drill-through target. Suy luận dựa trên mục đích tự nhiên của P2 là drill-down page cho P1.

---

## Interactions

| Interaction | Mô tả |
|-------------|-------|
| Cross-filter mặc định | Khi click vào một slice của VIS-06 (Donut), các visual khác (VIS-05, VIS-07, VIS-08) tự động lọc theo Category đó |
| VIS-07 Map → các visual | Click vào một bang trên map lọc toàn bộ page theo bang đó |
| VIS-08 Bar → các visual | Click vào một product bar lọc toàn bộ page theo product đó |
| Slicer sync | `[TBD]` — Xác nhận Year slicer có sync với P2 không |

---

## Acceptance Criteria

1. **AC-P1-01:** Khi không có filter nào được chọn, 4 KPI cards hiển thị giá trị tổng toàn bộ dataset với delta YoY đúng chiều (▲/▼) và đúng đơn vị (pp cho Margin %).
2. **AC-P1-02:** VIS-05 Line Chart hiển thị đúng 2 series (Actual và Prior Year) với nhãn tháng đủ Jan–Dec; khi filter Year, Prior Year tự động lùi đúng 1 năm.
3. **AC-P1-03:** VIS-06 Donut tổng 5 slices bằng đúng KPI-01 Total Revenue; phần trăm mỗi slice chính xác đến 1 chữ số thập phân.
4. **AC-P1-04:** VIS-07 Map tô màu đúng 50 bang USA; bang không có doanh thu hiển thị màu trắng/xám (không bị lỗi trắng trống).
5. **AC-P1-05:** VIS-08 luôn hiển thị đúng Top 5 products theo KPI-01; thứ hạng thay đổi đúng khi người dùng thay đổi Year filter.

---

## Data Source & Refresh

- **Bảng sử dụng:** `fact_sales`, `dim_product`, `dim_date`, `dim_geo`
- **Không dùng:** `fact_budget_forecast` (chỉ dùng ở P3)
- **Refresh frequency:** `[TBD — cần xác nhận]`

---

---

# P2 — Sales Performance

## Business Objective

`[Explicit]` Cung cấp phân tích sâu (drill-down) về hiệu suất doanh số theo nhiều chiều: xu hướng YoY theo tháng và quý, ma trận doanh thu Category × Segment × Year, phân tích doanh thu theo phân khúc sản phẩm, biên lợi nhuận theo Category, và phân bổ địa lý cấp bang dạng treemap. Page này phục vụ Sales Manager và Product Manager cần hiểu chi tiết hơn sau khi đã xem tổng quan ở P1.

---

## User Questions

| Người hỏi | Câu hỏi |
|-----------|---------|
| Sales Manager | Tốc độ tăng trưởng YoY từng tháng là bao nhiêu %? Tháng nào tăng mạnh nhất? |
| Sales Manager | Doanh thu theo quý năm nay so với năm ngoái khác nhau thế nào? |
| Product Manager | Category và Segment nào có doanh thu cao nhất qua các năm? |
| Product Manager | Trong từng Category, Segment nào đóng góp doanh thu lớn nhất? |
| CFO | Category nào có Gross Margin và Margin % cao nhất? |
| Regional Manager | Doanh thu tập trung ở Region/State nào? Tỷ lệ so với tổng thế nào? |

---

## Priority

**MVP** — Page cốt lõi cho Sales team.

---

## KPI Cards

Không có KPI card riêng trên P2. `[Explicit]` Giá trị KPI được thể hiện qua các chart (axes, tooltips, data labels).

---

## Charts

### VIS-09 — Revenue YoY Trend
`[Explicit]`
- **Loại:** Line + Column Combo Chart
- **Vị trí:** Trên trái (rộng — chiếm ~60% chiều ngang)
- **Trục X:** `Date[Month]` (Jan → Dec)
- **Series Cột (Primary Y):** `KPI-01` Total Revenue — Column bars
- **Series Đường (Secondary Y):** `KPI-06` Revenue YoY % — Line
- **Mục đích:** Đồng thời thấy doanh thu tuyệt đối (cột) và tốc độ tăng trưởng (đường) theo tháng, phát hiện tháng có volume cao nhưng growth chậm và ngược lại.

### VIS-10 — Revenue by Quarter
`[Explicit]`
- **Loại:** Clustered Column Chart
- **Vị trí:** Trên phải
- **Trục X:** `Date[Quarter]` (Q1, Q2, Q3, Q4)
- **Groups:** `Date[Year]` — 2 màu cho 2 năm (ví dụ: 2020 và 2021)
- **Measure:** `KPI-01` Total Revenue
- **Mục đích:** So sánh hiệu suất theo quý giữa 2 năm liền kề, nhận diện quý nào cải thiện/suy giảm.
- **Legend:** ■ 2021   ■ 2020

### VIS-11 — Product Revenue Matrix
`[Explicit]`
- **Loại:** Matrix Table (Power BI Matrix visual)
- **Vị trí:** Giữa trái
- **Rows:** `Product[Category]` → `Product[Segment]` (implicit hierarchy, hỗ trợ drilldown)
- **Columns:** `Date[Year]` (flexible theo filter — không hardcode năm)
- **Values:** `KPI-01` Total Revenue, `KPI-04` Margin %
- **Mục đích:** Cho phép xem đồng thời doanh thu và biên lợi nhuận của từng Category/Segment qua nhiều năm trong một bảng compact.
- **Note:** `[Explicit]` Matrix uses implicit hierarchy drilldown (từ Category → Segment).

### VIS-12 — Revenue by Segment
`[Revised v1.1 — OQ-DC-07]` Visual gốc là "Revenue by Manufacturer" nhưng dataset chỉ có 1 Manufacturer (VanArsdel) → thay bằng **Treemap Revenue by Category × Segment** để cung cấp thêm một chiều phân tích portfolio ý nghĩa hơn.
- **Loại:** Treemap
- **Vị trí:** Giữa phải
- **Hierarchy:** `Product[Category]` → `Product[Segment]`
- **Measure (diện tích):** `KPI-01` Total Revenue
- **Mục đích:** Trực quan hóa tỷ trọng doanh thu của từng Segment trong mỗi Category; ô càng lớn = đóng góp càng cao. Bổ sung góc nhìn chi tiết portfolio so với VIS-11 Matrix.
- **Data insight:** Urban-Moderation ($40.6M) và Urban-Convenience ($13.5M) chiếm tỷ trọng lớn nhất; Rural-Productivity cực nhỏ ($0.1M).

### VIS-13 — Margin by Category (Scatter)
`[Explicit]`
- **Loại:** Scatter Chart
- **Vị trí:** Dưới trái
- **Trục X:** `KPI-01` Total Revenue
- **Trục Y:** `KPI-04` Margin %
- **Dimension (dots):** `Product[Category]`
- **Mục đích:** Phát hiện Category nào có cả Revenue cao VÀ Margin % cao (top-right quadrant) vs. high-volume low-margin và ngược lại.
- **Note:** `[Inferred]` Mỗi dot là 1 Category; size có thể encode `KPI-03` Gross Margin. `[TBD — cần xác nhận với stakeholder]`

### VIS-14 — Revenue by State (Treemap)
`[Explicit]`
- **Loại:** Treemap
- **Vị trí:** Dưới phải
- **Hierarchy:** `Geo[Region]` → `Geo[State]`
- **Measure (diện tích):** `KPI-01` Total Revenue
- **Mục đích:** Thấy ngay Region nào chiếm tỷ trọng lớn nhất; click vào Region để drill xuống State.
- **Regions có trong data:** East · West · Central *(không có South — dim_geo chỉ có 3 regions)*

---

## Tables

VIS-11 Matrix Table (đã mô tả ở trên).

---

## Filters / Slicers

`[Explicit]` — Filter bar nằm ngang trên cùng:

| Slicer | Field | Loại |
|--------|-------|------|
| Year | `Date[Year]` | Single/Multi select |
| Segment | `Product[Segment]` | Single/Multi select |
| Category | `Product[Category]` | Single/Multi select |
| Region | `Geo[Region]` | Single/Multi select |

> `[Revised v1.1]` Đã xóa slicer `Manufacturer` — dataset chỉ có 1 giá trị (VanArsdel), slicer không có ý nghĩa lọc.

---

## Drill-through

| Nguồn | Đích | Field truyền qua | Mục đích |
|-------|------|-----------------|---------|
| P1 VIS-07 (Map) | P2 (target page) | `Geo[State]` | Từ P1 map, right-click bang → drill to P2 filtered theo bang |
| P1 VIS-08 (Top 5) | P2 (target page) | `Product[Product]` | Từ P1 bar, right-click product → drill to P2 filtered theo product |
| VIS-14 Treemap (Region) | `[TBD]` | `Geo[Region]` | `[TBD — cần xác nhận drill destination]` |

---

## Interactions

| Interaction | Mô tả |
|-------------|-------|
| Cross-filter mặc định | Click vào một ô trong VIS-12 Treemap (Category/Segment) lọc VIS-11 Matrix và VIS-13 Scatter |
| VIS-11 Matrix drilldown | Click header Category → expand xuống Segment level |
| VIS-13 Scatter → filter | Click một Category dot lọc toàn page theo Category đó |
| VIS-14 Treemap → filter | Click Region → highlight các visual khác theo Region |

---

## Acceptance Criteria

1. **AC-P2-01:** VIS-09 Combo chart hiển thị đúng 2 series (cột Revenue + đường YoY%); khi không có Prior Year data (ví dụ filter Year = earliest year trong data), đường YoY% hiển thị trống hoặc thông báo phù hợp.
2. **AC-P2-02:** VIS-10 Clustered Column luôn hiển thị đúng 4 nhóm Q1–Q4 với 2 màu cho 2 năm; khi filter 1 năm duy nhất thì chỉ hiện 1 màu.
3. **AC-P2-03:** VIS-11 Matrix Total row phải bằng tổng KPI-01 của toàn bộ rows; Margin % tổng được tính đúng là `[Gross Margin] / [Total Revenue]` (không phải average của Margin % từng dòng).
4. **AC-P2-04:** VIS-13 Scatter mỗi Category là 1 dot duy nhất (không duplicate); tooltip hiển thị đủ Category name, Revenue, Margin %.
5. **AC-P2-05:** Drill-through từ P1 đúng filter — khi drill từ State "California" ở P1, P2 phải hiển thị toàn bộ visual được filter theo California.

---

## Data Source & Refresh

- **Bảng sử dụng:** `fact_sales`, `dim_product`, `dim_date`, `dim_geo`
- **Không dùng:** `fact_budget_forecast`
- **Refresh frequency:** `[TBD]`

---

---

# P3 — Budget vs Actual vs Forecast

## Business Objective

`[Revised v1.1 — OQ-DC-15]` Phân tích variance giữa Budget (kế hoạch) và Forecast (dự báo) cho năm **2021**. Không có Actual 2021 trong dataset (fact_sales kết thúc 2020-06-30), do đó page này tập trung vào **Budget vs Forecast 2021** — so sánh 2 kịch bản kế hoạch với nhau và trình bày cơ cấu phân bổ ngân sách theo Segment. Dashboard năm 2021 dùng Budget làm baseline và Forecast làm kịch bản điều chỉnh.

---

## User Questions

| Người hỏi | Câu hỏi |
|-----------|---------|
| CFO | Budget và Forecast năm 2021 chênh lệch nhau bao nhiêu? |
| CFO | Tháng nào Forecast cao hơn Budget? Tháng nào thấp hơn? |
| Finance Manager | Segment nào có Budget cao nhất? Forecast điều chỉnh lên hay xuống so với Budget? |
| Sales Director | Forecast theo từng tháng có xu hướng gì so với Budget — tăng dần hay giảm dần cuối năm? |
| CEO | Tổng ngân sách năm 2021 là bao nhiêu? Forecast có sát với Budget không? |

---

## Priority

**MVP** — Critical cho Finance và leadership team.

---

## KPI Cards

`[Revised v1.1]` — 4 KPI cards dạng banner nằm ngang ở trên cùng. Không có Actual 2021 nên cards phản ánh 2 kịch bản kế hoạch:

| VIS ID | Tên Card | Measure | Giá trị tham khảo | Sub-label |
|--------|----------|---------|-------------------|-----------|
| VIS-15a | Total Budget 2021 | KPI-07 (Total Budget, Year=2021) | ~$10.99M | Full Year Budget |
| VIS-15b | Total Forecast 2021 | KPI-08 (Total Forecast, Year=2021) | ~$10.99M | Full Year Forecast |
| VIS-15c | Budget vs Forecast Variance | `KPI-08 - KPI-07` | delta $ | Forecast − Budget |
| VIS-15d | Variance % | `DIVIDE(KPI-08 - KPI-07, KPI-07)` | delta % | Forecast vs Budget % |

> `[Revised v1.1]` Màu variance: xanh lá = Forecast > Budget (optimistic), đỏ = Forecast < Budget (conservative).

---

## Charts

### VIS-16 — Budget vs Forecast by Month
`[Revised v1.1 — OQ-DC-15]` Không có Actual 2021 — visual chuyển sang so sánh Budget và Forecast theo tháng.
- **Loại:** Clustered Column Chart
- **Vị trí:** Giữa trái (rộng — ~60% chiều ngang)
- **Trục X:** `Date[Month]` (Jan → Dec 2021)
- **Series 1:** Budget — `KPI-07` — Column màu 1 (solid)
- **Series 2:** Forecast — `KPI-08` — Column màu 2 (solid)
- **Mục đích:** So sánh Budget vs Forecast theo từng tháng trong 2021; thấy tháng nào Forecast điều chỉnh lên/xuống so với Budget ban đầu.

### VIS-17 — Budget vs Forecast Trend
`[Revised v1.1]` Không có Actual 2021 — visual hiển thị 2 đường thay vì 3.
- **Loại:** Line Chart (2 lines)
- **Vị trí:** Giữa phải
- **Trục X:** `Date[Month]` (Jan → Dec 2021)
- **Series:** 2 lines — `KPI-07` Budget (solid) · `KPI-08` Forecast (dashed)
- **Mục đích:** Thấy xu hướng Budget và Forecast theo từng tháng; Forecast bám sát Budget hay có sự điều chỉnh đáng kể theo mùa vụ?
- **Legend:** `— Budget   -- Forecast`

### VIS-18 — Forecast vs Budget Variance by Segment (Waterfall)
`[Revised v1.1]` Variance = Forecast − Budget (không có Actual).
- **Loại:** Waterfall Chart
- **Vị trí:** Dưới trái
- **Dimension:** `Product[Segment]` (Accessory · All Season · Convenience · Extreme · Moderation · Productivity · Regular · Select · Youth) + Total bar
- **Measure:** `KPI-08 - KPI-07` (Forecast Variance vs Budget)
- **Color encoding:** Xanh lá = Forecast > Budget (tăng kỳ vọng) · Đỏ = Forecast < Budget (giảm kỳ vọng)
- **Reference line:** Zero line hiển thị rõ ràng
- **Mục đích:** Trực quan hóa Segment nào được Forecast điều chỉnh lên/xuống so với Budget ban đầu — phát hiện nơi có sự dịch chuyển kỳ vọng doanh thu.

### VIS-19 — 2021 Planning Summary Table
`[Revised v1.1]` Không có Actual 2021 — bảng hiển thị Budget và Forecast theo Segment với variance giữa 2 kịch bản.
- **Loại:** Matrix Table
- **Vị trí:** Dưới phải
- **Rows:** `Product[Segment]` (9 segments) + Total
- **Columns (measures):** Budget (`KPI-07`) · Forecast (`KPI-08`) · Variance $ (`KPI-08 - KPI-07`) · Variance % (`KPI-13`)
- **Mẫu tham khảo (2021 Budget total ~$10.99M):**

| Segment | Budget | Forecast | Variance $ | Variance % |
|---------|--------|----------|------------|------------|
| Moderation | $X.XM | $X.XM | ±$X | ±X% |
| Convenience | $X.XM | $X.XM | ±$X | ±X% |
| ... | ... | ... | ... | ... |
| **Total** | **$10.99M** | **$10.99M** | **±$X** | **±X%** |

- **Mục đích:** Bảng tóm tắt kế hoạch 2021 theo Segment để leadership so sánh 2 kịch bản nhanh.

---

## Tables

VIS-19 Matrix Table (đã mô tả ở trên).

---

## Filters / Slicers

`[Explicit]` — Filter bar nằm ngang trên cùng:

| Slicer | Field | Loại | Ghi chú |
|--------|-------|------|---------|
| Month | `Date[Month]` | Single/Multi select | Lọc theo tháng cụ thể trong năm |
| Segment | `dim_Segment[Segment]` | Single/Multi select | **[Fixed v1.2 — APPROVE-01]** Đổi từ `Product[Segment]` → `dim_Segment[Segment]`. `dim_Product` không có relationship trực tiếp đến `fct_Budget` nên slicer cũ không filter được Budget visuals. `dim_Segment[Segment]` filter qua R7 → `fct_Budget` và qua R8 → `dim_Product` → `fct_Sales` |
| Type | `fct_Budget[Type]` | Toggle: Budget / Forecast | Chọn xem Budget hay Forecast |

> **[Fixed v1.2]** `Budget_Forecast[Type]` → `fct_Budget[Type]` cho đúng tên bảng trong model.

---

## Drill-through

Không có drill-through được nêu trong PDF cho P3. `[Inferred]` P3 là destination page cho Finance, không cần drill tiếp. `[TBD — xác nhận]`

---

## Interactions

| Interaction | Mô tả |
|-------------|-------|
| Type toggle (Budget/Forecast) | Khi chọn "Budget", VIS-16 và VIS-18 hiển thị Budget comparison; khi chọn "Forecast", chuyển sang Forecast comparison `[Inferred]` |
| VIS-18 Waterfall → filter | Click vào một Segment bar trong waterfall lọc VIS-19 Matrix theo Segment đó `[Inferred]` |
| Month slicer → VIS-16 | Filter chart chỉ hiện tháng được chọn `[Inferred]` |
| Cross-filter VIS-16 ↔ VIS-17 | Click tháng ở VIS-16 highlight tháng tương ứng ở VIS-17 `[Inferred]` |

---

## Acceptance Criteria

1. **AC-P3-01:** 4 KPI cards hiển thị đúng — Total Actual = YTD Revenue; Total Budget = full-year Budget sum; Budget Variance = Actual − Budget với sign đúng (+ = over, − = under); màu variance đúng chiều (xanh/đỏ).
2. **AC-P3-02:** VIS-16 Clustered Column: tổng cột Actual khớp với KPI-01 filtered theo cùng Month selection; tổng cột Budget khớp với KPI-07.
3. **AC-P3-03:** VIS-17 Line Chart: 3 lines không chồng chéo label; khi Month filter = toàn năm, 3 đường hiển thị đủ 12 điểm.
4. **AC-P3-04:** VIS-18 Waterfall: tổng của tất cả Segment bars = Total bar = KPI-09 Budget Variance; màu xanh/đỏ đúng dấu của variance từng Segment.
5. **AC-P3-05:** VIS-19 Total row: Actual = sum của 5 Segment rows; Var% Total được tính đúng là `DIVIDE(sum Variance, sum Budget)` — không phải average của các Var% dòng.

---

## Data Source & Refresh

- **Bảng sử dụng:** `fact_budget_forecast` (Type=Budget, Year=2021 + Type=Forecast, Year=2021), `dim_date` (filter Year=2021), `dim_product` (Category, Segment lookup)
- **Không dùng:** `fact_sales` (không có Actual 2021), `dim_customer`, `dim_geo`, `dim_campaign`
- **Join key Budget ↔ Date:** `Budget_Forecast[MonthID]` → `Date[MonthID]`
- **Join key Budget ↔ Product:** `Budget_Forecast[Category]` + `Budget_Forecast[Segment]` → `Product[Category]` + `Product[Segment]`
- **Year scope:** `[Revised v1.1]` Chỉ 2021 — Budget (108 rows) + Forecast (108 rows). Không có Actual.
- **Refresh frequency:** `[TBD]`

---

---

# P4 — Customer & Channel Analysis

## Business Objective

`[Explicit]` Phân tích hành vi và phân bổ của khách hàng theo kênh traffic, thiết bị, xu hướng theo tháng, vị trí địa lý, và xếp hạng top customers. Page này phục vụ Marketing team và Customer Success team cần hiểu "ai mua hàng, qua kênh nào, ở đâu, và ai là khách hàng giá trị nhất".

---

## User Questions

| Người hỏi | Câu hỏi |
|-----------|---------|
| Marketing Manager | Kênh traffic nào (Organic Search, SEO, Banner...) mang lại doanh thu cao nhất? |
| Digital Marketer | Người dùng Desktop, Mobile hay Tablet mua hàng nhiều hơn? Revenue và Units khác nhau thế nào? |
| Marketing Manager | Xu hướng doanh thu theo kênh thay đổi thế nào qua 12 tháng? |
| Regional Sales | Khách hàng tập trung ở những thành phố/bang nào? |
| Account Manager | Top 10 khách hàng có doanh thu cao nhất là ai? |

---

## Priority

- **VIS-20, VIS-21, VIS-22, VIS-23:** MVP
- **VIS-24 Top 10 Customers:** MVP

---

## KPI Cards

Không có KPI card riêng trên P4. `[Explicit]` Giá trị thể hiện qua charts và tables.

> `[Inferred]` Có thể thêm Customer Count card (KPI-12) ở Phase 2 nếu stakeholder yêu cầu. Hiện tại không có trong PDF.

---

## Charts

### VIS-20 — Revenue by Channel
`[Explicit]`
- **Loại:** Donut Chart
- **Vị trí:** Trên trái
- **Dimension:** `Campaign[TrafficChannel]`
- **Measure:** `KPI-01` Total Revenue
- **Slices (8 channels):** Organic Search · SEO · Banner · Affliliate · SEM · Email · SMO · Mail
- **Mục đích:** Thấy ngay tỷ trọng doanh thu đến từ mỗi kênh marketing.
- **Note:** `[Explicit]` Hiển thị đầy đủ 8 kênh — không gộp "Other". Affliliate giữ nguyên tên gốc trong data (không tự sửa typo trong visual label khi chưa được xác nhận — xem OQ-04 Phase 1).

### VIS-21 — Revenue by Device
`[Explicit]` `[Updated v1.2 — APPROVE-02]`
- **Loại:** Clustered Bar Chart (horizontal)
- **Vị trí:** Trên phải
- **Dimension (rows):** `dim_Campaign[DeviceGroup]` — **[Fixed v1.2]** Dùng cột `DeviceGroup` thay vì `Device` gốc. `DeviceGroup` có 4 values: `Desktop`, `Mobile`, `Tablet`, `Non-digital` (Paper/Mail đã được gộp vào "Non-digital")
- **Series 1:** `KPI-01` Total Revenue — màu 1
- **Series 2:** `KPI-02` Total Units — màu 2
- **Mục đích:** So sánh đồng thời Revenue và Units giữa các loại thiết bị — phát hiện device có conversion value cao. "Non-digital" (Mail) hiển thị riêng để tách biệt kênh vật lý khỏi digital.
- **Note:** Typo `Deskop` (CampaignID=7) đã được fix thành `Desktop` trong dim_Campaign. `DeviceGroup` gộp `Paper` → `Non-digital`, chiếm **6.1% Revenue ($3.99M)**.
- **Legend:** ■ Revenue   ■ Units

### VIS-22 — Channel Revenue Trend by Month
`[Explicit]`
- **Loại:** Stacked Area Chart
- **Vị trí:** Giữa (full width — 100% chiều ngang)
- **Trục X:** `Date[Month]` (Jan → Dec)
- **Stack layers:** `Campaign[TrafficChannel]` — 8 channels, mỗi channel 1 màu
- **Measure:** `KPI-01` Total Revenue
- **Mục đích:** Thấy tổng Revenue theo tháng đồng thời với cơ cấu kênh; phát hiện tháng nào một kênh cụ thể tăng/giảm đột biến.
- **Legend:** ■ Organic Search   ■ SEO   ■ Banner   ■ Affliliate   ■ SEM   ■ Email   ■ SMO   ■ Mail

### VIS-23 — Customer Distribution Map
`[Explicit]`
- **Loại:** Bubble Map (overlay trên Filled Map USA)
- **Vị trí:** Dưới trái
- **Dimension:** `Geo[City]`, `Geo[State]`
- **Bubble size:** `KPI-12` Customer Count (DISTINCTCOUNT CustomerID)
- **Bubble color:** `KPI-01` Total Revenue (intensity — màu đậm hơn = Revenue cao hơn)
- **Background:** Filled Map USA (Revenue by State — choropleth)
- **Mục đích:** Kết hợp 2 lớp thông tin — số lượng khách hàng (bubble) và doanh thu (màu nền) theo địa lý.

---

## Tables

### VIS-24 — Top 10 Customers
`[Explicit]`
- **Loại:** Table / Bar (kết hợp)
- **Vị trí:** Dưới phải
- **Dimension:** `Customer[Email Name]`
- **Measure:** `KPI-01` Total Revenue
- **Filter:** TopN visual-level filter = 10 (fixed)
- **Sort:** Descending by Revenue
- **Mẫu từ wireframe:**

| Rank | Customer | Revenue |
|------|----------|---------|
| 1 | Alexander, M. | $12.8K |
| 2 | Kemp, L. | $10.2K |
| 3 | Stevens, T. | $9.5K |
| 4 | Haney, D. | $8.9K |
| 5 | Johnson, R. | $8.2K |
| 6 | Williams, S. | $7.6K |
| 7 | Brown, K. | $7.0K |
| 8 | Jones, P. | $6.5K |
| 9 | Davis, C. | $6.1K |
| 10 | Miller, A. | $5.8K |

- **Mục đích:** Nhanh chóng nhận diện top 10 khách hàng có giá trị cao nhất để Account Manager ưu tiên chăm sóc.
- **Note:** TopN = 10 (fixed). `[Explicit]`

---

## Filters / Slicers

`[Explicit]` — Filter bar nằm ngang trên cùng:

| Slicer | Field | Loại |
|--------|-------|------|
| Year | `Date[Year]` | Single/Multi select |
| Channel | `Campaign[TrafficChannel]` | Single/Multi select |
| Device | `Campaign[Device]` | Single/Multi select |
| Region | `Geo[Region]` | Single/Multi select |

---

## Drill-through

| Nguồn | Đích | Field truyền qua | Mục đích |
|-------|------|-----------------|---------|
| VIS-24 (Customer row) | `[TBD]` | `Customer[CustomerID]` | `[TBD — xác nhận có customer detail page không]` |
| VIS-23 (Map — State) | P2 Sales Performance | `Geo[State]` | `[Inferred]` Từ map khách hàng drill sang xem sales performance tại bang đó |

---

## Interactions

| Interaction | Mô tả |
|-------------|-------|
| VIS-20 Donut → filter | Click vào một channel slice lọc VIS-21, VIS-22, VIS-23, VIS-24 theo channel đó |
| VIS-21 Bar → filter | Click vào Device bar lọc toàn page theo device |
| VIS-22 Area → filter | Click vào một vùng tháng/channel lọc các visual còn lại |
| VIS-23 Map → filter | Click bang lọc VIS-24 Top 10 Customers theo bang |
| Channel slicer ↔ VIS-20/22 sync | `[Inferred]` Channel slicer và VIS-20 Donut tác động lẫn nhau |

---

## Acceptance Criteria

1. **AC-P4-01:** VIS-20 Donut hiển thị đúng 8 channels; tổng Revenue của 8 slices = KPI-01 Total Revenue khi không có filter.
2. **AC-P4-02:** VIS-21 Clustered Bar mỗi Device hiển thị 2 bars (Revenue + Units) không bị overlap nhãn; tỷ lệ scale 2 trục không gây hiểu nhầm (Revenue unit khác Units unit).
3. **AC-P4-03:** VIS-22 Stacked Area: tổng chiều cao của tất cả layers tại mỗi tháng = KPI-01 Total Revenue của tháng đó; 8 layers phân biệt màu rõ ràng.
4. **AC-P4-04:** VIS-23 Map: bubble size tỷ lệ đúng với Customer Count; bubble xuất hiện ở đúng vị trí địa lý (không bị misplace do tên city ambiguous).
5. **AC-P4-05:** VIS-24 luôn hiển thị đúng 10 khách hàng có Revenue cao nhất ở thời điểm filter hiện tại; khi thay đổi Year filter, danh sách cập nhật đúng.

---

## Data Source & Refresh

- **Bảng sử dụng:** `fact_sales`, `dim_campaign`, `dim_customer`, `dim_geo`, `dim_date`
- **Không dùng:** `fact_budget_forecast`, `dim_product` (trừ tooltip nếu cần)
- **Refresh frequency:** `[TBD]`

---

---

# Appendix A — Visual Summary Index

| VIS ID | Page | Tên Visual | Loại Chart | KPI chính | Priority |
|--------|------|-----------|-----------|-----------|----------|
| VIS-01 | P1 | Total Revenue Card | KPI Card | KPI-01, KPI-06 | MVP |
| VIS-02 | P1 | Total Units Card | KPI Card | KPI-02 | MVP |
| VIS-03 | P1 | Gross Margin Card | KPI Card | KPI-03 | MVP |
| VIS-04 | P1 | Margin % Card | KPI Card | KPI-04 | MVP |
| VIS-05 | P1 | Revenue by Month | Line Chart | KPI-01, KPI-05 | MVP |
| VIS-06 | P1 | Revenue by Category | Donut Chart | KPI-01 | MVP |
| VIS-07 | P1 | Revenue by State | Filled Map | KPI-01 | MVP |
| VIS-08 | P1 | Top 5 Products | Horizontal Bar | KPI-01 | MVP |
| VIS-09 | P2 | Revenue YoY Trend | Combo Chart | KPI-01, KPI-06 | MVP |
| VIS-10 | P2 | Revenue by Quarter | Clustered Column | KPI-01 | MVP |
| VIS-11 | P2 | Product Revenue Matrix | Matrix Table | KPI-01, KPI-04 | MVP |
| VIS-12 | P2 | Revenue by Segment | Treemap | KPI-01 | MVP |
| VIS-13 | P2 | Margin by Category | Scatter Chart | KPI-03, KPI-04 | MVP |
| VIS-14 | P2 | Revenue by State | Treemap | KPI-01 | MVP |
| VIS-15 | P3 | Budget/Forecast KPI Cards (×4) | KPI Card | KPI-07 to KPI-11 | MVP |
| VIS-16 | P3 | Actual vs Budget by Month | Clustered Column | KPI-01, KPI-07 | MVP |
| VIS-17 | P3 | Actual vs Forecast Trend | Line Chart | KPI-01, KPI-07, KPI-08 | MVP |
| VIS-18 | P3 | Variance by Segment | Waterfall Chart | KPI-09 | MVP |
| VIS-19 | P3 | YTD Summary Table | Matrix Table | KPI-11, KPI-11b, KPI-11c, KPI-13 | MVP |
| VIS-20 | P4 | Revenue by Channel | Donut Chart | KPI-01 | MVP |
| VIS-21 | P4 | Revenue by Device | Clustered Bar | KPI-01, KPI-02 | MVP |
| VIS-22 | P4 | Channel Revenue Trend | Stacked Area | KPI-01 | MVP |
| VIS-23 | P4 | Customer Distribution Map | Bubble Map | KPI-12, KPI-01 | MVP |
| VIS-24 | P4 | Top 10 Customers | Table | KPI-01 | MVP |

**Total:** 24 Visuals · 15 KPI Measures · 4 Pages · All MVP

---

# Appendix B — Open Items Log

| ID | Mô tả | Owner | Status |
|----|-------|-------|--------|
| TBD-01 | Refresh frequency của cả 2 Excel files | Data Engineer | Open |
| TBD-02 | Load mode: Import vs DirectQuery | Architect | Open |
| TBD-03 | Default filter khi mở report: Year = 2021 (P3), Year = 2020 (P1/P2)? | Stakeholder | Open |
| TBD-04 | Year slicer có sync across pages không | UX Lead | Open |
| TBD-05 | VIS-13 Scatter: bubble size encode Gross Margin hay fixed size? | Product Owner | Open |
| TBD-06 | Drill-through từ VIS-24 có customer detail page không? | Product Owner | Open |
| TBD-07 | Drill-through P3 → có page nào không? | Product Owner | Open |
| TBD-08 | Tên hiển thị "Affliliate" trong VIS-20/22 — giữ nguyên hay sửa thành "Affiliate"? | Data Steward | Open |
| ~~OQ-DC-07~~ | ~~Manufacturer thiếu~~ | — | ✅ **Closed** — VIS-12 đổi thành Treemap by Segment |
| ~~OQ-DC-15~~ | ~~Sales Actual 2021 thiếu~~ | — | ✅ **Closed** — P3 scope = Budget vs Forecast 2021 |
| ~~OQ-DC-14~~ | ~~ZipCode Integer~~ | — | ✅ **Closed** — ZipCode → TEXT zero-padded (Phase 1 fix) |
| ~~OQ-DC-05~~ | ~~Margin % đồng nhất 27%~~ | — | ✅ **Closed** — Accepted as-is |

---

*End of report-spec.md — Version 1.2*  
*v1.0→v1.1: VIS-12 replaced · P3 scoped to Budget+Forecast 2021 · ZipCode TEXT*  
*v1.1→v1.2: P3 Segment slicer → dim_Segment · VIS-21 DeviceGroup · Deskop typo fixed*
