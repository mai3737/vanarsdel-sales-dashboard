# visual-spec.md
## VanArsdel Sales Dashboard — Visual Specification
**Version:** 1.0  
**Created:** 2026-06-20  
**Input:** report-spec.md v1.2 · model-design.md v1.1 · kpi-catalog.md v1.0 · vanarsdel_measures.dax v1.0  
**Purpose:** Build-ready specification cho từng visual — đủ để developer implement trực tiếp vào Power BI

---

## Global Settings (áp dụng toàn report)

| Setting | Value |
|---------|-------|
| Canvas size | 1280 × 720 px (16:9) |
| Theme | Default Power BI (OQ-10 accepted — no custom brand guide) |
| Font | Segoe UI |
| Filter pane | Hidden (dùng slicer trực tiếp trên canvas) |
| Cross-filter default | Enabled (Single direction) |
| Tooltip page | Custom tooltip page nếu cần (đánh dấu [TBD]) |
| Drill-through | Enabled — Right-click → Drill through |
| Accessibility | Alt-text bắt buộc cho mọi visual; không dùng màu đơn độc để truyền thông tin |
| dim_Date | **Mark as Date Table** → column `Date` — prerequisite cho mọi Time Intelligence |
| MonthName sort | `dim_Date[MonthName]` sort by `dim_Date[MonthNo]` |
| Month sort | `dim_Date[Month]` sort by `dim_Date[MonthNo]` |

---

## Naming & Color Conventions

| Element | Convention |
|---------|-----------|
| Positive variance / Growth | Xanh lá `#217346` — kèm icon ▲ hoặc nhãn "(+)" |
| Negative variance / Decline | Đỏ `#C00000` — kèm icon ▼ hoặc nhãn "(-)" |
| Budget series | Xanh đậm `#2E4057` |
| Forecast series | Cam `#F4845F` |
| Prior Year series | Xám `#8E9AAF`, nét đứt |
| Data labels | Hiển thị khi <= 8 data points; ẩn khi nhiều hơn để tránh overlap |

---
---

# P1 — Executive Summary

**Page-level filter:** Không có filter cứng — toàn bộ kỳ dữ liệu hiển thị khi không có slicer selection.  
**Default slicer state:** All selected (toàn bộ Year, Quarter, Region, Category, Manufacturer).  
**Drill-through target fields:** `Geo[State]`, `Product[Product]` (P2 nhận các field này).

---

## VIS-01 — Total Revenue Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Total Revenue |
| **Visual Type** | KPI Card (New Card visual) |
| **Vị trí** | Banner trên cùng, vị trí 1/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Total Revenue]` |
| Trend axis | `dim_Date[Date]` (sparkline nếu bật) |

### Measures / Columns
- Primary: `[Total Revenue]` (KPI-01)
- Subtitle / Callout value: `[Revenue Delta Label]` — trả về "▲ +6.5% YoY" hoặc "▼ -5.7% YoY"
- Reference value: `[Revenue PY]` (KPI-05) — dùng để tính delta, không hiển thị trực tiếp

### Format String
`$ #,##0.00` → hiển thị dạng `$65.5M` (dùng Display Unit = Millions với 1 decimal)

### Sorting
Không áp dụng (single value card).

### Default State
Toàn bộ năm trong filter context. Khi mở report lần đầu, hiển thị tổng tất cả năm = **$65,534,436**.

### Conditional Formatting
| Rule | Condition | Color | Icon |
|------|-----------|-------|------|
| Delta dương (YoY ≥ 0) | `[Revenue YoY %] >= 0` | `#217346` (xanh) | ▲ |
| Delta âm (YoY < 0) | `[Revenue YoY %] < 0` | `#C00000` (đỏ) | ▼ |
| Delta BLANK (Year=2015) | `ISBLANK([Revenue PY])` | Xám `#8E9AAF` | — |

> ⚠️ Year=2020 sẽ hiển thị YoY -51.6% vì data 2020 chỉ là H1 — thêm tooltip cảnh báo.

### Data Labels / Legend
- Giá trị chính: font 28–32px bold
- Sub-label (delta): font 12px, màu theo CF rule trên
- Subtitle text: "vs Prior Year"

### Drill-through
Không có drill-through từ card.

### Tooltip (hover)
| Field | Hiển thị |
|-------|---------|
| `[Total Revenue]` | $X,XXX,XXX.XX (full precision) |
| `[Revenue PY]` | Prior Year: $X,XXX,XXX.XX |
| `[Revenue YoY %]` | YoY: +X.X% |
| Note | "2020 data: Jan–Jun only" nếu Year=2020 trong context |

### Accessibility Note
- Alt text: "Total Revenue KPI card showing current period revenue and year-over-year change"
- Delta direction truyền qua **cả màu VÀ icon VÀ ký hiệu +/-** — không chỉ màu
- Screen reader: đọc được cả value và delta label text

---

## VIS-02 — Total Units Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Total Units |
| **Visual Type** | KPI Card |
| **Vị trí** | Banner trên cùng, vị trí 2/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Total Units]` |

### Measures / Columns
- Primary: `[Total Units]` (KPI-02)
- Delta: `DIVIDE([Total Units] - [Total Units PY], [Total Units PY])`

### Format String
`#,##0` → Display Unit = Thousands (K), 1 decimal

### Default State
Toàn bộ filter context. Default = **675,235** (all years).

### Conditional Formatting
Tương tự VIS-01: xanh khi delta ≥ 0, đỏ khi delta < 0, icon ▲▼.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `[Total Units]` | X,XXX units |
| `[Total Units PY]` | Prior Year: X,XXX units |
| Delta % | +X.X% YoY |

### Accessibility Note
- Alt text: "Total Units sold KPI card with year-over-year comparison"
- Delta: màu + icon + ký hiệu số (▲ +8.2%)

---

## VIS-03 — Gross Margin Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Gross Margin |
| **Visual Type** | KPI Card |
| **Vị trí** | Banner trên cùng, vị trí 3/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Gross Margin]` |

### Measures / Columns
- Primary: `[Gross Margin]` (KPI-03)
- Delta: `DIVIDE([Gross Margin] - [Gross Margin PY], [Gross Margin PY])`

### Format String
`$ #,##0.00` → Display Unit = Millions

### Default State
All years = **$17,694,298**.

### Conditional Formatting
Tương tự VIS-01.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `[Gross Margin]` | $X,XXX,XXX.XX |
| `[Gross Margin PY]` | Prior Year: $X,XXX,XXX.XX |
| `[Margin %]` | Margin Rate: 27.00% |
| Delta % | +X.X% YoY |

### Accessibility Note
Alt text: "Gross Margin KPI card. Note: Margin rate is fixed at 27% across all products in this dataset."

---

## VIS-04 — Margin % Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Margin % |
| **Visual Type** | KPI Card |
| **Vị trí** | Banner trên cùng, vị trí 4/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Margin %]` |

### Measures / Columns
- Primary: `[Margin %]` (KPI-04) — luôn = 27.00% với dataset này
- Sub-label: `[Margin Delta Label]` — trả về "▲ +0.0pp YoY" (fixed margin → delta = 0)

### Format String
`0.00%`

### Default State
**27.00%** bất kể filter (margin cố định trong dataset).

### Conditional Formatting
| Rule | Condition | Note |
|------|-----------|------|
| Delta pp — không áp dụng màu | Delta = 0 pp always | Icon "—" thay vì ▲▼ vì không có biến động |

> **Dataset caveat:** Margin % = 27.00% cố định cho tất cả sản phẩm. Card sẽ luôn hiển thị 27.00% và delta = 0.0pp. Đây là đặc điểm của dataset, không phải lỗi.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `[Margin %]` | 27.00% |
| `[Margin % Delta pp]` | ±0.0 pp vs Prior Year |
| Note | "Margin rate is uniform across all products" |

### Accessibility Note
Alt text: "Gross Margin percentage KPI card. Current value: 27.00%. This rate is uniform across all product categories."

---

## VIS-05 — Revenue by Month (Line Chart)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue by Month — Actual vs Prior Year |
| **Visual Type** | Line Chart |
| **Vị trí** | Giữa trái (~50% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| X Axis | `dim_Date[Month]` — sorted by `dim_Date[MonthNo]` |
| Y Axis | `[Total Revenue]` (series 1) · `[Revenue PY]` (series 2) |
| Legend | Tự động từ 2 series |
| Tooltip | Xem bên dưới |

### Measures / Columns
- Series 1 "Actual": `[Total Revenue]` (KPI-01) — line solid, màu chủ đạo
- Series 2 "Prior Year": `[Revenue PY]` (KPI-05) — line dashed, xám `#8E9AAF`

### Sorting
X axis: Jan → Dec (MonthNo ascending). Power BI auto-sort by MonthNo khi đã set Sort by Column.

### Default State
Hiển thị tất cả tháng trong filter context. Nếu Year filter = 1 năm → 12 data points. Nếu không có Year filter → aggregate theo tháng qua nhiều năm (hành vi expected: các tháng giống nhau cộng dồn).

> **Recommended default:** Set Year slicer default = năm có dữ liệu gần nhất = **2019** (full year). 2020 chỉ có H1 — tránh làm default.

### Conditional Formatting
Không có CF riêng trên line chart. Màu cố định theo legend.

### Data Labels
- Tắt (hide) data labels — quá nhiều points (12 months × 2 series) gây overlap
- Bật chỉ khi user hover (tooltip)

### Legend
- "Actual" (solid line) và "Prior Year" (dashed line)
- Vị trí legend: Top hoặc Bottom
- Đảm bảo 2 series phân biệt bằng **cả màu VÀ đường style** (solid vs dashed)

### Drill-through
Không có drill-through từ line chart.

### Tooltip (hover trên data point)
| Field | Hiển thị |
|-------|---------|
| `dim_Date[Month]` | Tháng (Jan, Feb...) |
| `[Total Revenue]` | Actual: $X,XXX,XXX |
| `[Revenue PY]` | Prior Year: $X,XXX,XXX |
| `[Revenue YoY %]` | YoY: +X.X% |

### Accessibility Note
- Alt text: "Line chart comparing monthly revenue: Actual (solid line) vs Prior Year (dashed line)"
- Hai series phân biệt bằng **màu + kiểu đường** — không chỉ màu
- Thêm nhãn series vào cuối đường (end label) để người dùng không phụ thuộc legend

---

## VIS-06 — Revenue by Category (Donut Chart)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue by Category |
| **Visual Type** | Donut Chart |
| **Vị trí** | Giữa phải (~35% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Legend | `dim_Product[Category]` |
| Values | `[Total Revenue]` |
| Tooltip | Xem bên dưới |

### Measures / Columns
- `[Total Revenue]` (KPI-01)
- 5 slices: Urban · Accessory · Mix · Youth · Rural

### Sorting
By Value (Revenue) descending — Urban luôn là slice lớn nhất.

### Default State
Toàn bộ dữ liệu. Urban chiếm **83.0%** ($54.4M), Accessory 9.1%, Mix 5.9%, Youth 1.9%, Rural <0.1%.

### Conditional Formatting
Không có CF rule — màu cố định per slice theo theme.

### Data Labels
- Bật % label trên mỗi slice: "Urban\n83.0%"
- Tắt absolute value label (quá dài)
- Min label size: đủ để đọc — ẩn label Rural vì slice quá nhỏ

### Legend
- Hiển thị bên phải donut
- 5 categories với màu phân biệt rõ ràng

### Center Label (donut hole)
- Text: "Total Revenue"
- Value: `[Total Revenue]` formatted as $M

### Drill-through
Không có drill-through từ donut.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Product[Category]` | Tên Category |
| `[Total Revenue]` | $X,XXX,XXX |
| % of Total | XX.X% |

### Accessibility Note
- Alt text: "Donut chart showing revenue distribution across 5 product categories. Urban dominates at 83%."
- Màu slice + tên label trên slice + legend text — 3 lớp thông tin, không chỉ màu
- Rural (<0.1%) có thể không hiển thị label — luôn có trong legend và tooltip

---

## VIS-07 — Revenue by State / USA Map (Filled Map)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue by State |
| **Visual Type** | Filled Map (Choropleth) |
| **Vị trí** | Dưới trái (~50% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Location | `dim_Geo[State]` (2-char code: "TX", "CA"...) |
| Color saturation | `[Total Revenue]` |
| Tooltip | Xem bên dưới |

> **Geocoding:** Power BI cần biết đây là US States. Set `Data Category = State or Province` cho `dim_Geo[State]`. Thêm `dim_Geo[Country]` (= "USA") vào Location nếu cần disambiguate.

### Measures / Columns
- Color intensity: `[Total Revenue]` (KPI-01) — màu đậm hơn = doanh thu cao hơn

### Sorting
Không áp dụng (map không sort).

### Default State
Toàn bộ 49 states có trong data. Texas ($5.83M), Florida ($4.48M), California ($4.42M) là top 3. Maine và Hawaii không có data → để trắng/xám.

### Conditional Formatting (Map Color Scale)
| Threshold | Color | Mô tả |
|-----------|-------|-------|
| Min (= $0 hoặc BLANK) | `#F0F4F8` (xám rất nhạt) | Bang không có data |
| Mid | `#6BA3BE` (xanh trung) | — |
| Max (Texas ~$5.83M) | `#1A3A5C` (xanh đậm) | Bang cao nhất |

> Dùng Sequential color scale (1 màu, gradient). Không dùng Diverging vì không có negative values.

### Data Labels
Không hiển thị data label trên map — quá nhỏ. Thông tin qua tooltip.

### Legend
Color legend bar phía dưới hoặc bên phải map: $0 → $5.8M+

### Drill-through
| Nguồn | Đích | Field |
|-------|------|-------|
| Click / Right-click State | P2 Sales Performance | `dim_Geo[State]` truyền sang P2 drill-through filter |

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Geo[State]` | Tên bang (TX, CA...) |
| `dim_Geo[Region]` | Region (East/West/Central) |
| `[Total Revenue]` | $X,XXX,XXX |
| % of Total | XX.X% |

### Accessibility Note
- Alt text: "Choropleth map of USA showing revenue by state. Darker shading indicates higher revenue. Texas, Florida, and California lead."
- **Color không phải thông tin duy nhất:** Tooltip cung cấp exact value; drill-through cho phép interact không qua màu
- 2 bang thiếu (ME, HI): ghi rõ trong report footnote hoặc alt text

---

## VIS-08 — Top 5 Products (Horizontal Bar)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Top 5 Products by Revenue |
| **Visual Type** | Clustered Bar Chart (Horizontal) |
| **Vị trí** | Dưới phải (~35% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Y Axis | `dim_Product[Product]` |
| X Axis | `[Total Revenue]` |
| Legend | `dim_Product[Category]` (optional — color by Category) |
| Tooltip | Xem bên dưới |

### Measures / Columns
- `[Total Revenue]` (KPI-01)
- Filter: Visual-level TopN = 5, by `[Total Revenue]`

### Sorting
Descending by `[Total Revenue]` — top product ở trên cùng.

### Default State
Top 5 sản phẩm toàn bộ dataset:
1. Maximus UM-11 (Urban) — $7.3M
2. Maximus UM-54 (Urban) — $6.5M
3. Maximus UM-12 (Accessory) — $4.1M
4. Maximus UM-43 (Urban) — $2.9M
5. Maximus UM-92 (Urban) — $2.7M

### Conditional Formatting
- Bar màu theo Category (nếu dùng Legend) — 5 màu cho 5 Category
- Hoặc: đơn sắc, bar 1 màu, đơn giản hơn

### Data Labels
- Bật data label ở cuối bar: "$7.3M"
- Font 10px

### Drill-through
| Nguồn | Đích | Field |
|-------|------|-------|
| Right-click Product bar | P2 Sales Performance | `dim_Product[Product]` |

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Product[Product]` | Tên sản phẩm |
| `dim_Product[Category]` | Category |
| `dim_Product[Segment]` | Segment |
| `[Total Revenue]` | $X,XXX,XXX |
| `[Total Units]` | X,XXX units |
| `[Margin %]` | 27.00% |

### Accessibility Note
- Alt text: "Horizontal bar chart showing top 5 products by revenue. Maximus UM-11 leads with $7.3M."
- Bar length + data label text + tooltip — thông tin đa dạng không chỉ màu
- Đảm bảo contrast ratio label text trên bar ≥ 4.5:1

---
---

# P2 — Sales Performance

**Page-level filter:** Không có filter cứng.  
**Drill-through setup:** P2 là destination page — cần thêm `dim_Geo[State]` và `dim_Product[Product]` vào Drill-through field well của P2.

---

## VIS-09 — Revenue YoY Trend (Combo Chart)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue YoY Trend |
| **Visual Type** | Line and Clustered Column Chart (Combo) |
| **Vị trí** | Trên trái (~60% width × ~25% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| X Axis (Shared) | `dim_Date[Month]` — sorted by MonthNo |
| Column Y Axis (Primary) | `[Total Revenue]` |
| Line Y Axis (Secondary) | `[Revenue YoY % for Chart]` |
| Tooltips | Xem bên dưới |

> **Lý do dùng `[Revenue YoY % for Chart]` thay vì `[Revenue YoY %]`:** Version for Chart trả về 0 thay vì BLANK khi không có Prior Year data (Year=2015) — giữ đường line liên tục thay vì break.

### Measures / Columns
- Columns: `[Total Revenue]` (KPI-01) — Primary Y, màu xanh đậm
- Line: `[Revenue YoY % for Chart]` — Secondary Y, màu cam/đỏ
- Reference line Y=0 trên Secondary axis: đường ngang để dễ đọc tăng/giảm

### Sorting
X axis: MonthNo ascending (Jan → Dec).

### Default State
Theo Year filter. Recommended default Year = 2019 (full year, có cả PY data từ 2018).

### Conditional Formatting
- Line: màu cố định (không CF)
- **Reference line Y=0** trên Secondary axis — nét đứt xám, để phân biệt growth/decline

### Data Labels
- Columns: tắt (12 bars đã đủ) — trừ khi ≤ 6 months filtered
- Line: tắt — giá trị qua tooltip

### Legend
- "Revenue" (columns)
- "YoY %" (line)
- Vị trí: Top

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Date[Month]` | Tháng |
| `dim_Date[Year]` | Năm |
| `[Total Revenue]` | Revenue: $X,XXX,XXX |
| `[Revenue PY]` | Prior Year: $X,XXX,XXX |
| `[Revenue YoY %]` | YoY: +X.X% (dùng KPI gốc, không for Chart) |

### Accessibility Note
- Alt text: "Combo chart: columns show monthly revenue (left axis), line shows year-over-year growth rate (right axis)"
- Hai series phân biệt bằng **loại mark** (column vs line) và **màu** — không chỉ màu
- Reference line Y=0 có nhãn "0% growth" hoặc tooltip

---

## VIS-10 — Revenue by Quarter (Clustered Column)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue by Quarter |
| **Visual Type** | Clustered Column Chart |
| **Vị trí** | Trên phải (~35% width × ~25% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| X Axis | `dim_Date[Quarter]` |
| Y Axis | `[Total Revenue]` |
| Legend | `dim_Date[Year]` |
| Tooltip | Xem bên dưới |

### Measures / Columns
- `[Total Revenue]` (KPI-01)
- Legend by Year — 2 màu cho 2 năm liền kề (flexible theo filter)

### Sorting
Quarter: Q1 → Q4 (string sort theo alphabet thực ra đúng vì "Q1" < "Q2"...).

### Default State
Filter 2 năm liền kề (ví dụ: 2018 và 2019). Mặc định: Year slicer multi-select 2 năm gần nhất.

### Data Labels
- Bật: "$X.XM" trên đỉnh mỗi column
- Bật khi ≤ 8 columns tổng

### Legend
Hiển thị năm: "■ 2019   ■ 2018" — phân biệt bằng màu khác nhau.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Date[Quarter]` | Q1/Q2/Q3/Q4 |
| `dim_Date[Year]` | Năm |
| `[Total Revenue]` | $X,XXX,XXX |

### Accessibility Note
- Alt text: "Clustered column chart comparing quarterly revenue between years"
- 2 năm phân biệt bằng **màu + year label** trong tooltip và legend
- Color contrast giữa 2 màu columns ≥ 3:1

---

## VIS-11 — Product Revenue Matrix (Matrix Table)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Product Revenue by Category & Segment |
| **Visual Type** | Matrix |
| **Vị trí** | Giữa trái (~55% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Rows | `dim_Product[Category]` → `dim_Product[Segment]` (hierarchy) |
| Columns | `dim_Date[Year]` |
| Values | `[Total Revenue]` · `[Margin %]` |

### Measures / Columns
- `[Total Revenue]` (KPI-01) — format `$ #,##0`
- `[Margin %]` (KPI-04) — format `0.00%` — sẽ luôn = 27.00%

### Sorting
Rows: `[Total Revenue]` descending (Urban-Moderation trên cùng).  
Columns: Year ascending (2015 → 2020).

### Default State
Collapsed về Category level. User expand để xem Segment. Year columns = toàn bộ Year filter context.

> ⚠️ **Margin % cảnh báo:** Tất cả cells trong cột Margin % sẽ hiển thị 27.00% — đây là đặc điểm dataset, không phải lỗi. Cân nhắc ẩn cột này nếu gây nhầm lẫn.

### Conditional Formatting
| Column | Rule | Color |
|--------|------|-------|
| `[Total Revenue]` | Data bars (in-cell bar chart) | Background bars xanh nhạt |
| `[Total Revenue]` — Total row | Không có CF riêng | Bold font |
| `[Margin %]` | Không CF (flat 27%) | — |

### Data Labels / Legend
- Subtotals: Bật cho Rows (Category subtotal)
- Grand Total: Bật (Total row cuối)
- Column headers: Year numbers, bold

### Drill-through
Matrix có drilldown implicit (Category → Segment) bằng cách click "+" icon trên row header.  
Không có drill-through sang page khác.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Product[Category]` | Category |
| `dim_Product[Segment]` | Segment (khi expanded) |
| `dim_Date[Year]` | Năm |
| `[Total Revenue]` | $X,XXX,XXX |
| `[Gross Margin]` | $X,XXX,XXX |
| `[Margin %]` | 27.00% |

### Accessibility Note
- Alt text: "Matrix showing revenue and margin by product category and segment across years. Expand rows to see segment detail."
- Data bars bổ sung thông tin visual — không thay thế numbers
- Tab-navigable rows và columns

---

## VIS-12 — Revenue by Segment (Treemap)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue by Category & Segment |
| **Visual Type** | Treemap |
| **Vị trí** | Giữa phải (~40% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Category (Group) | `dim_Product[Category]` |
| Details (Child) | `dim_Product[Segment]` |
| Values | `[Total Revenue]` |
| Tooltip | Xem bên dưới |

### Measures / Columns
- `[Total Revenue]` (KPI-01) — tile area

### Sorting
Descending by Revenue (largest tile top-left). Urban-Moderation chiếm 61.9%.

### Default State
Hiển thị toàn bộ hierarchy — 5 Category groups, 10 Segment tiles. Urban group chiếm phần lớn canvas.

### Conditional Formatting
- Màu by Category (5 màu cho 5 Category groups)
- Saturation theo Revenue within same Category — tile lớn hơn = màu đậm hơn (optional)

### Data Labels
- Bật: Segment name + Revenue value
- Ẩn label khi tile quá nhỏ (Rural-Select, Rural-Productivity, Urban-Regular)

### Drill-through
Treemap hỗ trợ drill-through khi right-click tile.  
Không có explicit drill-through destination defined.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Product[Category]` | Category |
| `dim_Product[Segment]` | Segment |
| `[Total Revenue]` | $XX,XXX,XXX |
| % of Total | XX.X% |

### Accessibility Note
- Alt text: "Treemap of revenue by product segment. Urban-Moderation is the largest segment at 61.9% of total revenue."
- Tile size + label text + tooltip — không chỉ màu
- Cung cấp bảng text backup (VIS-11 Matrix) cho cùng thông tin

---

## VIS-13 — Margin by Category (Scatter Chart)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue vs Margin by Category |
| **Visual Type** | Scatter Chart |
| **Vị trí** | Dưới trái (~40% width × ~25% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| X Axis | `[Total Revenue]` |
| Y Axis | `[Margin %]` |
| Size | `[Gross Margin]` (KPI-03) — bubble size |
| Play Axis | Không dùng |
| Legend / Details | `dim_Product[Category]` — 1 dot per Category |
| Tooltip | Xem bên dưới |

### Measures / Columns
- X: `[Total Revenue]` (KPI-01) — format `$ #,##0`
- Y: `[Margin %]` (KPI-04) — format `0.00%`
- Size: `[Gross Margin]` (KPI-03)

### Sorting
Không áp dụng (scatter không sort).

### Default State
5 dots, 1 per Category. Y-axis sẽ hiển thị range nhỏ (26%–28%) vì tất cả = 27%.

> ⚠️ **Dataset caveat:** Y-axis = flat line tại 27% — tất cả 5 dots nằm cùng chiều cao. Chỉ X (Revenue) phân biệt các dots. Urban dot ở ngoài cùng bên phải ($54.4M), Rural dot gần gốc ($6.5K).

### Conditional Formatting
Không có CF — màu dot theo legend Category.

### Data Labels
- Bật label tên Category trên mỗi dot: "Urban", "Accessory"...
- Font 10px

### Reference Lines
- Horizontal: `[Margin %]` = 27% — "Avg Margin" reference line — nhãn "27% (Fixed)"
- Vertical: `[Total Revenue]` = `[Total Revenue] / 5` (average per category) — optional

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Product[Category]` | Category name |
| `[Total Revenue]` | $XX,XXX,XXX |
| `[Gross Margin]` | $XX,XXX,XXX |
| `[Margin %]` | 27.00% |
| Note | "Margin rate is uniform across all categories" |

### Accessibility Note
- Alt text: "Scatter plot of Revenue vs Margin % by product category. Note: Margin rate is fixed at 27% for all categories, so only Revenue differentiates the dots. Urban has the highest revenue at $54.4M."
- **Critical:** Y-axis thông tin = 0 (flat) — thông tin chính từ X-axis và bubble size
- Dot label text redundant với legend — giữ cả hai cho accessibility

---

## VIS-14 — Revenue by State (Treemap)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue by Region & State |
| **Visual Type** | Treemap |
| **Vị trí** | Dưới phải (~55% width × ~25% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Category (Group) | `dim_Geo[Region]` |
| Details (Child) | `dim_Geo[State]` |
| Values | `[Total Revenue]` |
| Tooltip | Xem bên dưới |

### Measures / Columns
- `[Total Revenue]` (KPI-01)
- 3 Region groups: East, West, Central (không có South)

### Default State
Collapsed tại Region level. Click Region để xem State tiles.

### Conditional Formatting
- Màu by Region (3 màu cho 3 groups)
- Tile size = Revenue

### Data Labels
- State label + Revenue khi tiles đủ lớn
- Ẩn label cho small states

### Drill-through
Right-click Region tile → Drill through → P2 filtered by Region. `[TBD — destination cần xác nhận]`

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Geo[Region]` | Region |
| `dim_Geo[State]` | State code |
| `[Total Revenue]` | $X,XXX,XXX |
| % of Total | XX.X% |

### Accessibility Note
- Alt text: "Treemap showing revenue by geographic region and state. Three regions: East, West, Central."
- Tile size + label + tooltip
- Note: South region absent from data — ghi rõ trong report footnote

---
---

# P3 — Budget vs Forecast 2021

**Page-level filter bắt buộc:** `dim_Date[Year] = 2021` — set as Page filter (not slicer) để lock năm.  
**Slicer Segment:** Dùng `dim_Segment[Segment]` — KHÔNG dùng `dim_Product[Segment]` (APPROVE-01).

---

## VIS-15a — Total Budget 2021 Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Total Budget 2021 |
| **Visual Type** | KPI Card |
| **Vị trí** | Banner P3, vị trí 1/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Total Budget]` |

### Measures / Columns
- `[Total Budget]` (KPI-07) — filtered by Type="Budget" internally

### Format String
`$ #,##0.00` → Display Unit = Millions

### Default State
**$10,986,388** (Total Budget 2021, no Segment filter).

### Conditional Formatting
Không có CF (reference value, không có comparison).

### Sub-label
Text: "Full Year Budget 2021"

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `[Total Budget]` | $10,986,388.31 |
| Note | "Planned revenue approved for FY2021" |

### Accessibility Note
Alt text: "Total Budget 2021 KPI card. Value: $10.99 million. This is the full-year approved budget."

---

## VIS-15b — Total Forecast 2021 Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Total Forecast 2021 |
| **Visual Type** | KPI Card |
| **Vị trí** | Banner P3, vị trí 2/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Total Forecast]` |

### Measures / Columns
- `[Total Forecast]` (KPI-08)

### Default State
**$10,991,884** (Total Forecast 2021).

### Sub-label
Text: "Full Year Forecast 2021"

### Accessibility Note
Alt text: "Total Forecast 2021 KPI card. Value: $10.99 million."

---

## VIS-15c — Budget Variance $ Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Forecast vs Budget Variance |
| **Visual Type** | KPI Card |
| **Vị trí** | Banner P3, vị trí 3/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Budget Variance]` |
| Sub-label | `[Variance Card Label]` |

### Measures / Columns
- `[Budget Variance]` (KPI-09) = Forecast − Budget = **+$5,495**

### Format String
`+$ #,##0;-$ #,##0;$ 0`

### Conditional Formatting
| Condition | Background Color | Font Color | Icon |
|-----------|-----------------|-----------|------|
| `[Budget Variance] > 0` | `#E8F5E9` (xanh nhạt) | `#217346` | ▲ |
| `[Budget Variance] < 0` | `#FFEBEE` (đỏ nhạt) | `#C00000` | ▼ |
| `[Budget Variance] = 0` | Trắng | Đen | — |
| BLANK | Xám nhạt | Xám | — |

> **Dataset note:** Variance = +$5,495 (+0.05%) — số rất nhỏ. Card sẽ hiển thị màu xanh nhạt với "+$5,495".

### Sub-label
`[Variance Card Label]` → "+$5,495 (+0.05% vs Budget)"

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `[Total Forecast]` | Forecast: $10,991,884 |
| `[Total Budget]` | Budget: $10,986,388 |
| `[Budget Variance]` | Variance: +$5,495 |
| `[Variance %]` | +0.05% |

### Accessibility Note
- Alt text: "Budget Variance card. Forecast exceeds Budget by $5,495 (0.05%). Green background indicates positive variance."
- Thông tin truyền qua: màu nền + icon ▲▼ + text "+/-" trong số — 3 kênh

---

## VIS-15d — Variance % Card

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Variance % |
| **Visual Type** | KPI Card |
| **Vị trí** | Banner P3, vị trí 4/4 |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Value | `[Variance %]` |

### Measures / Columns
- `[Variance %]` (KPI-13) = +0.05%

### Format String
`+0.00%;-0.00%;"0.00%"`

### Conditional Formatting
Tương tự VIS-15c (xanh khi dương, đỏ khi âm).

### Accessibility Note
Alt text: "Variance percentage card. Forecast is 0.05% above Budget."

---

## VIS-16 — Budget vs Forecast by Month (Clustered Column)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Budget vs Forecast by Month |
| **Visual Type** | Clustered Column Chart |
| **Vị trí** | Giữa trái (~60% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| X Axis | `dim_Date[Month]` — sorted by MonthNo |
| Y Axis | `[Total Budget]` · `[Total Forecast]` |
| Legend | Auto từ 2 series |
| Tooltip | Xem bên dưới |

### Measures / Columns
- Series 1 "Budget": `[Total Budget]` (KPI-07) — màu xanh đậm `#2E4057`
- Series 2 "Forecast": `[Total Forecast]` (KPI-08) — màu cam `#F4845F`

### Sorting
X: MonthNo ascending. Vì fct_Budget join dim_Date qua MonthID (R6), Month axis hiển thị đúng 12 tháng.

### Default State
12 tháng 2021, 2 columns per month. Page-level Year=2021 filter đảm bảo chỉ hiện 2021.

### Conditional Formatting
Không có CF trên columns (màu cố định theo series).  
Optional: **Reference line** tại `[Total Budget]` average để dễ so sánh.

### Data Labels
- Tắt (24 bars = quá nhiều label)
- Bật khi user filter chỉ 1–3 tháng

### Legend
"■ Budget   ■ Forecast" — vị trí Top  
Phân biệt bằng **màu + tên** trong legend

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Date[Month]` | Tháng |
| `[Total Budget]` | Budget: $XXX,XXX |
| `[Total Forecast]` | Forecast: $XXX,XXX |
| `[Budget Variance]` | Variance: ±$X,XXX |
| `[Variance %]` | ±X.XX% |

### Accessibility Note
- Alt text: "Clustered column chart comparing monthly Budget vs Forecast for 2021. Blue columns = Budget, Orange columns = Forecast."
- 2 series phân biệt bằng **màu + legend label** — bổ sung pattern fill nếu cần print/colorblind mode
- Tooltip cung cấp exact numbers

---

## VIS-17 — Budget vs Forecast Trend (Line Chart)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Budget vs Forecast Monthly Trend |
| **Visual Type** | Line Chart |
| **Vị trí** | Giữa phải (~35% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| X Axis | `dim_Date[Month]` — sorted by MonthNo |
| Y Axis | `[Total Budget]` · `[Total Forecast]` |
| Legend | Auto |

### Measures / Columns
- "Budget": `[Total Budget]` — solid line, xanh đậm `#2E4057`
- "Forecast": `[Total Forecast]` — dashed line, cam `#F4845F`

### Default State
12 tháng 2021 (locked by page filter).

### Data Labels
Tắt — dùng tooltip.

### Legend
"— Budget   -- Forecast"  
Phân biệt: màu + line style (solid vs dashed)

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Date[Month]` | Tháng |
| `[Total Budget]` | $XXX,XXX |
| `[Total Forecast]` | $XXX,XXX |
| `[Budget Variance]` | ±$X,XXX |

### Accessibility Note
- Alt text: "Line chart showing Budget and Forecast monthly trends for 2021. Lines are nearly identical, indicating Forecast closely aligns with Budget."
- 2 lines phân biệt bằng **màu + line style** (solid vs dashed)

---

## VIS-18 — Variance by Segment (Waterfall Chart)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Forecast vs Budget Variance by Segment |
| **Visual Type** | Waterfall Chart |
| **Vị trí** | Dưới trái (~55% width × ~25% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Category | `dim_Segment[Segment]` |
| Y Axis | `[Budget Variance]` |
| Breakdown | `dim_Segment[Segment]` |
| Tooltip | Xem bên dưới |

> **Filter path:** `dim_Segment[Segment]` → R7 → `fct_Budget` — đúng sau APPROVE-01.

### Measures / Columns
- `[Budget Variance]` (KPI-09) = Forecast − Budget

### Sorting
Default: Segment alphabetical. Alternative: by Variance $ (largest absolute variance first).

### Default State
9 Segment bars + Total bar. Giá trị thực 2021:
- Convenience: +$67,027 (xanh ▲)
- Productivity: +$13,796 (xanh ▲)
- Moderation: -$61,767 (đỏ ▼)
- All Season: -$6,706 (đỏ ▼)
- Total: +$5,495 (xanh ▲ nhỏ)
- Rural-Productivity: **BLANK** (không có row trong fct_Budget)

### Conditional Formatting
| Condition | Color | Label |
|-----------|-------|-------|
| Variance > 0 | `#217346` (xanh) | "+$XX,XXX" |
| Variance < 0 | `#C00000` (đỏ) | "-$XX,XXX" |
| Total bar | `#2E4057` (xanh đậm) — màu riêng cho Total | Bold |
| Variance = BLANK (Rural-Productivity) | Không hiển thị bar | — |

**Reference line:** Y = 0 — nét đứt đen, label "0"

### Data Labels
- Bật: `±$XX,XXX` trên mỗi bar
- Font 10px, màu tương phản với bar

### Legend
Waterfall chart tự động legend: Green = Increase, Red = Decrease, Blue = Total.  
Thêm text label "(Forecast > Budget)" và "(Forecast < Budget)" trong legend.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Segment[Segment]` | Segment name |
| `[Total Budget]` | Budget: $XXX,XXX |
| `[Total Forecast]` | Forecast: $XXX,XXX |
| `[Budget Variance]` | Variance: ±$XX,XXX |
| `[Variance %]` | ±X.XX% |

### Accessibility Note
- Alt text: "Waterfall chart showing Forecast vs Budget variance by product segment. Convenience and Productivity show positive variance; Moderation shows the largest negative variance."
- Màu + data label text + tooltip — 3 kênh thông tin
- Reference line Y=0 có text label "Break-even"

---

## VIS-19 — 2021 Planning Summary (Matrix Table)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | 2021 Budget vs Forecast Summary |
| **Visual Type** | Matrix |
| **Vị trí** | Dưới phải (~40% width × ~25% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Rows | `dim_Segment[Segment]` |
| Columns | *(không có — measures as columns)* |
| Values | `[Total Budget]` · `[Total Forecast]` · `[Budget Variance]` · `[Variance %]` |

### Measures / Columns
| Column | Measure | Format |
|--------|---------|--------|
| Budget | `[Total Budget]` | `$ #,##0` |
| Forecast | `[Total Forecast]` | `$ #,##0` |
| Variance $ | `[Budget Variance]` | `+$ #,##0;-$ #,##0` |
| Var% | `[Variance %]` | `+0.00%;-0.00%` |

### Sorting
Rows: Descending by `[Total Budget]` (Moderation first, largest budget segment).

### Default State
9 Segment rows + Grand Total. Actual 2021 values (từ data).

### Conditional Formatting
| Column | Rule | Format |
|--------|------|--------|
| Variance $ | > 0 → xanh `#217346`; < 0 → đỏ `#C00000` | Font color |
| Var% | > 0 → xanh; < 0 → đỏ | Font color |
| Rural-Productivity | BLANK → không hiển thị | Hiển thị "—" |

### Grand Total Row
- Budget Total: $10,986,388
- Forecast Total: $10,991,884
- Variance $: +$5,495
- Var%: +0.05%
- **Bold, border top**

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Segment[Segment]` | Segment |
| `dim_Segment[Category]` | Category |
| 4 measures | Full precision values |

### Accessibility Note
- Alt text: "Matrix table summarizing 2021 Budget vs Forecast by segment. Green values indicate Forecast exceeds Budget; red indicates Forecast below Budget."
- Màu font + sign (+/-) + column headers — thông tin đầy đủ không chỉ màu
- Tab-navigable cells

---
---

# P4 — Customer & Channel Analysis

---

## VIS-20 — Revenue by Channel (Donut)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue by Traffic Channel |
| **Visual Type** | Donut Chart |
| **Vị trí** | Trên trái (~35% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Legend | `dim_Campaign[TrafficChannel]` |
| Values | `[Total Revenue]` |

### Measures / Columns
- 8 slices: Organic Search (21.1%) · SMO (16.1%) · SEM (16.1%) · SEO (13.4%) · Email (13.1%) · Affliliate (8.3%) · Mail (6.1%) · Banner (5.8%)

### Default State
Toàn bộ kênh, không filter. Organic Search là slice lớn nhất.

### Sorting
By Value descending.

### Data Labels
- Bật: "Organic Search\n21.1%"
- Ẩn label cho slices < 5% nếu overlap (Banner ~5.8% — borderline)

### Center Label
"Total Revenue" + `[Total Revenue]` value

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Campaign[TrafficChannel]` | Channel name |
| `[Total Revenue]` | $XX,XXX,XXX |
| % of Total | XX.X% |
| `[Total Units]` | XXX,XXX units |

### Accessibility Note
- Alt text: "Donut chart: 8 traffic channels by revenue. Organic Search leads at 21.1%, followed by SMO and SEM at 16.1% each."
- 8 slices cần 8 màu phân biệt — dùng palette đủ contrast
- Label text trên slice + legend + tooltip — 3 kênh

---

## VIS-21 — Revenue by Device (Clustered Bar)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Revenue & Units by Device |
| **Visual Type** | Clustered Bar Chart (Horizontal) |
| **Vị trí** | Trên phải (~40% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Y Axis | `dim_Campaign[DeviceGroup]` |
| X Axis (Values) | `[Total Revenue]` · `[Total Units]` |
| Legend | Auto (2 series) |

> **Dùng `[DeviceGroup]` thay vì `[Device]`** — đã gộp Paper → "Non-digital" (APPROVE-02).

### Measures / Columns
- Series 1 "Revenue": `[Total Revenue]` — màu xanh `#2E4057`
- Series 2 "Units": `[Total Units]` — màu xanh nhạt `#6BA3BE`
- 4 DeviceGroup rows: Desktop · Mobile · Tablet · Non-digital

### Sorting
By `[Total Revenue]` descending (Desktop first — $22.2M).

### Default State
| DeviceGroup | Revenue | Units |
|------------|---------|-------|
| Desktop | $22.2M | 229,404 |
| Tablet | $20.1M | 207,326 |
| Mobile | $19.2M | 197,981 |
| Non-digital | $4.0M | 40,524 |

### Dual Axis
Revenue và Units có scale rất khác nhau → dùng **shared normalized axis** hoặc **2 separate axis** rõ ràng.  
Option recommended: Dual axis với label rõ "Revenue ($)" và "Units (#)".

### Data Labels
- Bật: "$22.2M" và "229K" cuối mỗi bar

### Legend
"■ Revenue ($)   ■ Units (#)" — Top

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Campaign[DeviceGroup]` | Device Group |
| `[Total Revenue]` | Revenue: $XX,XXX,XXX |
| `[Total Units]` | Units: XXX,XXX |
| Revenue per Unit | $XX.XX (computed in tooltip) |

### Accessibility Note
- Alt text: "Horizontal bar chart: Revenue and Units by device group. Desktop leads in revenue at $22.2M."
- 2 metrics phân biệt bằng **màu + data label suffix ($/$K vs units)** — không chỉ màu
- "Non-digital" label giải thích Mail/Paper channel

---

## VIS-22 — Channel Revenue Trend (Stacked Area)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Channel Revenue Trend by Month |
| **Visual Type** | Area Chart (Stacked) |
| **Vị trí** | Giữa full width (100% width × ~25% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| X Axis | `dim_Date[Month]` — sorted by MonthNo |
| Y Axis | `[Total Revenue]` |
| Legend | `dim_Campaign[TrafficChannel]` |

### Measures / Columns
- `[Total Revenue]` (KPI-01) stacked by 8 channels

### Sorting
X: MonthNo ascending. Legend: by Revenue descending (Organic Search trên cùng stack).

### Default State
12 tháng, 8 channel layers. Toàn bộ Year filter context.

### Conditional Formatting
Không có CF — màu cố định per channel (8 màu phân biệt).

### Data Labels
- Tắt (quá nhiều overlap với 8 layers)
- Tooltip cung cấp detail

### Legend
8 channel names với màu tương ứng — vị trí Bottom hoặc Right.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Date[Month]` | Tháng |
| `dim_Campaign[TrafficChannel]` | Channel |
| `[Total Revenue]` | Revenue: $X,XXX,XXX |
| % of Month Total | XX.X% |

### Accessibility Note
- Alt text: "Stacked area chart showing monthly revenue trend for 8 traffic channels. Overall trend and individual channel contributions visible."
- 8 màu cần contrast đủ — đảm bảo palette colorblind-friendly (tránh red-green combinations)
- Legend rõ ràng với text label không chỉ màu

---

## VIS-23 — Customer Distribution Map (Bubble Map)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Customer Distribution by City |
| **Visual Type** | Azure Map / Bubble Map |
| **Vị trí** | Dưới trái (~55% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Location | `dim_Geo[CityName]` + `dim_Geo[State]` + `dim_Geo[Country]` |
| Bubble Size | `[Customer Count]` (KPI-12) |
| Bubble Color | `[Total Revenue]` |
| Tooltip | Xem bên dưới |

> **Dùng `dim_Geo[CityName]`** (extracted) thay vì `dim_Geo[City]` gốc để geocoding chính xác (APPROVE-03).  
> Country = "USA" luôn — thêm vào Location để avoid geocoding ambiguity.

### Measures / Columns
- Bubble size: `[Customer Count]` (KPI-12)
- Color intensity: `[Total Revenue]` (KPI-01)

### Sorting
Không áp dụng (map).

### Default State
Toàn bộ 39,948 zip codes (nhóm lại theo City/State). Phân bổ theo dân số US.

### Map Settings
- Map style: Light (Bing Maps / Azure Maps light theme)
- Zoom: Fit USA
- Pan: Enabled

### Conditional Formatting (Bubble Color)
Sequential scale: nhạt → đậm theo Revenue. Xanh lam gradient.

### Data Labels
Tắt — quá nhiều bubbles.

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Geo[CityName]` | City |
| `dim_Geo[State]` | State |
| `dim_Geo[Region]` | Region |
| `[Customer Count]` | Customers: X,XXX |
| `[Total Revenue]` | Revenue: $X,XXX,XXX |

### Accessibility Note
- Alt text: "Bubble map of USA showing customer distribution. Bubble size indicates customer count; color intensity indicates revenue. Larger bubbles in Texas, Florida, and California."
- Bubble size (Customer Count) + color (Revenue) = 2 metrics — legend giải thích cả 2
- Tooltip cung cấp exact numbers
- **Không dùng màu đơn độc** — bubble size là primary encoding

---

## VIS-24 — Top 10 Customers (Table)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Visual Name** | Top 10 Customers by Revenue |
| **Visual Type** | Table (với Data Bars inline) |
| **Vị trí** | Dưới phải (~40% width × ~30% height) |

### Field Wells
| Well | Field / Measure |
|------|----------------|
| Columns | `dim_Customer[CustomerDisplayName]` · `[Total Revenue]` |
| Visual filter | TopN = 10 by `[Total Revenue]` |

> **Dùng `dim_Customer[CustomerDisplayName]`** (Power Query extracted) = "LastName, F." format (APPROVE-04).

### Measures / Columns
- Column 1: `dim_Customer[CustomerDisplayName]` — text
- Column 2: `[Total Revenue]` — format `$ #,##0`

### Sorting
Descending by `[Total Revenue]`.

### Default State
Top 10 customers, toàn bộ filter context. Actual data:
1. Haney, C. — $599
2. Cross, P. — $588
...10. Montgomery, D. — $559

> **Note:** Revenue per customer rất nhỏ ($559–$599) vì đây là mass-market retail với hàng trăm ngàn khách hàng. Không có "whale" customers.

### Visual-Level Filter
TopN = 10, by `[Total Revenue]` (descending). **Fixed N=10.**

### Conditional Formatting
| Column | Rule | Format |
|--------|------|--------|
| `[Total Revenue]` | Data bars (background) | Gradient xanh — bar dài = revenue cao |
| Row 1 | Highlight | Bold font cho top customer |

### Data Labels
- Revenue column: số hiển thị trực tiếp trong cell — không cần thêm label

### Drill-through
Không có drill-through destination defined. `[TBD]`

### Tooltip
| Field | Hiển thị |
|-------|---------|
| `dim_Customer[CustomerDisplayName]` | Full display name |
| `[Total Revenue]` | $XXX.XX |
| `[Total Units]` | X units |
| `[Customer Count]` | = 1 (single customer context) |

### Accessibility Note
- Alt text: "Table showing top 10 customers by total revenue. Data bars provide visual comparison within the table."
- Data bars + number text trong cell — 2 kênh thông tin
- Tên khách hàng "LastName, F." format — giữ privacy (không hiển thị full name)
- Tab-navigable rows

---

## Appendix A — Slicer Spec Summary

### P1 Slicers
| Slicer | Field | Type | Default |
|--------|-------|------|---------|
| Year | `dim_Date[Year]` | Dropdown / Multi | All |
| Quarter | `dim_Date[Quarter]` | Dropdown | All |
| Region | `dim_Geo[Region]` | List | All |
| Category | `dim_Product[Category]` | List | All |
| Manufacturer | `dim_Product[Manufacturer]` | List (1 value) | All |

### P2 Slicers
| Slicer | Field | Type | Default |
|--------|-------|------|---------|
| Year | `dim_Date[Year]` | Dropdown / Multi | All |
| Segment | `dim_Product[Segment]` | List | All |
| Category | `dim_Product[Category]` | List | All |
| Region | `dim_Geo[Region]` | List | All |

### P3 Slicers
| Slicer | Field | Type | Default |
|--------|-------|------|---------|
| Month | `dim_Date[Month]` | Dropdown | All |
| Segment | **`dim_Segment[Segment]`** | List | All |
| Type | `fct_Budget[Type]` | Toggle/Radio | Both |

> ⚠️ P3 Year filter = 2021 set as **Page-level filter** (not slicer).

### P4 Slicers
| Slicer | Field | Type | Default |
|--------|-------|------|---------|
| Year | `dim_Date[Year]` | Dropdown | All |
| Channel | `dim_Campaign[TrafficChannel]` | List | All |
| Device | `dim_Campaign[DeviceGroup]` | List | All |
| Region | `dim_Geo[Region]` | List | All |

---

## Appendix B — Drill-through Configuration

| Drill Source | Source Field | Target Page | Target Filter Field | Setup |
|-------------|-------------|-------------|--------------------|----|
| VIS-07 State (P1) | `dim_Geo[State]` | P2 Sales Performance | `dim_Geo[State]` | P2: add State to Drill-through fields |
| VIS-08 Product (P1) | `dim_Product[Product]` | P2 Sales Performance | `dim_Product[Product]` | P2: add Product to Drill-through fields |
| VIS-14 Region (P2) | `dim_Geo[Region]` | `[TBD]` | — | Destination cần xác nhận |

---

## Appendix C — Accessibility Checklist

| Requirement | Coverage |
|------------|---------|
| Alt text trên mọi visual | ✅ Defined cho tất cả 24 VIS |
| Không dùng màu đơn độc | ✅ Mọi màu encoding có companion (icon/text/shape/size) |
| Color contrast ≥ 4.5:1 (text) | `[TBD]` — kiểm tra khi chọn theme cuối |
| Tab navigation | ✅ Table/Matrix — native Power BI support |
| Screen reader | ✅ Alt text + tooltip text |
| Colorblind palette | `[TBD]` — dùng tool https://davidmathlogic.com/colorblind/ để verify |

---

*End of visual-spec.md — Version 1.0*  
*Next: Prompt 10 — PBIP Project Generation (TMDL + PBIR scaffold)*
