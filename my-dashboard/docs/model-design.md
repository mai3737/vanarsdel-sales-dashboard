# model-design.md
## VanArsdel Power BI — Data Model Design
**Version:** 1.1  
**Status:** Approved — Single Source of Truth cho Semantic Model  
**Created:** 2026-06-20  
**Updated:** 2026-06-20 — v1.1: APPROVE-02 dim_Campaign thêm DeviceGroup + fix Deskop; APPROVE-03 dim_Geo thêm CityName; APPROVE-04 dim_Customer thêm CustomerDisplayName  
**Input:** dataset-contract.md v1.1 · report-spec.md v1.1 · ERD (Phase 1)  
**NOT in scope:** DAX formula chi tiết (→ Prompt 6), TMDL code (→ Prompt 7)

---

## 0. Design Principles

| # | Nguyên tắc | Áp dụng |
|---|-----------|---------|
| 1 | **Star schema first** | Mọi fact table kết nối trực tiếp với dim — minimize join depth |
| 2 | **Single fact, multiple grains** | Không nhân đôi fact table chỉ vì grain khác — xử lý tại DAX |
| 3 | **No M:M** | Mọi many-to-many phải được giải quyết bằng bridge/dim trung gian |
| 4 | **Single-direction filter** | Cross-filter = Both chỉ khi thực sự cần và không gây ambiguity |
| 5 | **Source keys = Model keys** | Không tạo surrogate key nếu natural key ổn định, numeric, không null |
| 6 | **Import Mode** | Dataset ~57MB — Import cho performance tối ưu |

---

## 1. Naming Convention

### 1.1 Table Names

| Pattern | Ví dụ | Mô tả |
|---------|-------|-------|
| `fct_<Name>` | `fct_Sales`, `fct_Budget` | Fact table |
| `dim_<Name>` | `dim_Date`, `dim_Product` | Dimension table |
| `brg_<Name>` | *(không có trong model này)* | Bridge table (M:M giải quyết) |

> **Lý do:** Prefix `fct_` / `dim_` giúp Power BI Field List tự nhóm và phân biệt rõ ràng vai trò của từng bảng.

### 1.2 Column Names

| Pattern | Ví dụ | Ghi chú |
|---------|-------|---------|
| PascalCase cho columns | `ProductID`, `UnitPrice`, `TrafficChannel` | Loại bỏ space trong tên cột |
| Suffix `Key` cho surrogate key | `SegmentKey` | Chỉ áp dụng cho SK được generate |
| Suffix `ID` cho natural key | `ProductID`, `CustomerID` | Giữ nguyên từ source |
| Không prefix table name trong column | `Name` thay vì `ProductName` | Power BI hiển thị context đầy đủ |

### 1.3 Measure Names

| Pattern | Ví dụ |
|---------|-------|
| Title Case, không prefix | `Total Revenue`, `Gross Margin` |
| Nhóm bằng Display Folder | `[Sales]`, `[Budget]`, `[Variance]` |

### 1.4 Columns ẩn khỏi Report View

Các cột sau đây sẽ được **ẩn** (Hidden = True) trong semantic model — tồn tại để join nhưng không hiển thị với end-user:

- Tất cả cột `*Key` (surrogate keys)
- Tất cả cột `*ID` là FK trong fact tables (giữ lại trong dim để filter)
- `MonthNo`, `MonthID` trong dim_Date (dùng nội bộ cho sort và join)
- `_dq_flag`, `_dq_original` (audit — không load vào semantic model)

---

## 2. Tables

### 2.1 Fact Tables

#### `fct_Sales`

| Thuộc tính | Giá trị |
|-----------|---------|
| **Grain** | 1 dòng = 1 giao dịch mua hàng: 1 khách hàng mua 1 sản phẩm qua 1 campaign vào 1 ngày cụ thể |
| **Nguồn** | `fact_sales_clean.csv` |
| **Rows** | 675,235 |
| **Thời gian** | 2015-01-01 → 2020-06-30 (daily) |

**Columns load vào model:**

| Column | Type (Power BI) | Role | Ghi chú |
|--------|----------------|------|---------|
| `Date` | Date | FK → dim_Date | Convert từ string ISO |
| `ProductID` | Integer | FK → dim_Product | |
| `CustomerID` | Integer | FK → dim_Customer | |
| `CampaignID` | Integer | FK → dim_Campaign | |
| `Units` | Integer | Measure column | Luôn = 1; keep để `SUM` dễ hơn COUNTROWS |

**Columns KHÔNG load (exclude):** `_dq_flag`, `_dq_original`

> **Revenue:** Không có cột Revenue trong source. Tính bằng DAX: `SUMX(fct_Sales, fct_Sales[Units] * RELATED(dim_Product[UnitPrice]))`. Đây là computed measure, không phải stored column.

---

#### `fct_Budget`

| Thuộc tính | Giá trị |
|-----------|---------|
| **Grain** | 1 dòng = 1 tháng × 1 loại kế hoạch (Budget/Forecast) × 1 tổ hợp Category-Segment |
| **Nguồn** | `fact_budget_forecast_clean.csv` |
| **Rows** | 324 (216 Budget + 108 Forecast) |
| **Thời gian** | Budget: 2020–2021 · Forecast: 2021 only (monthly) |

**Columns load vào model:**

| Column | Type (Power BI) | Role | Ghi chú |
|--------|----------------|------|---------|
| `Type` | Text | Filter column | `"Budget"` hoặc `"Forecast"` |
| `MonthID` | Integer | FK → dim_Date[MonthID] | Join tại granularity tháng |
| `SegmentKey` | Integer | FK → dim_Segment | Bridge key đến dim_Segment |
| `Revenue` | Decimal | Measure column | Doanh thu kế hoạch USD |
| `Year` | Integer | Redundant (có trong dim_Date) | Load để filter độc lập khi dim_Date không active |

**Columns KHÔNG load:** `Month`, `MonthNo`, `Category`, `Segment` (đã qua dim_Segment), `_dq_flag`, `_dq_original`

> **Grain conflict với fct_Sales:** fct_Sales là daily grain, fct_Budget là monthly grain. Không tạo thêm fact table. Giải quyết tại DAX bằng `CALCULATE` + `DATESINPERIOD` / `TOTALYTD` — dim_Date đóng vai trò time bridge chung.

---

### 2.2 Dimension Tables

#### `dim_Date`

| Thuộc tính | Giá trị |
|-----------|---------|
| **Vai trò** | **Role-playing dimension** — phục vụ cả fct_Sales (daily) và fct_Budget (monthly) |
| **Nguồn** | `dim_date_clean.csv` |
| **PK** | `Date` (Date type) |
| **Surrogate Key** | Không cần (Date là PK ổn định và intuitive) |
| **Rows** | 2,557 (2015-01-01 → 2021-12-31) |

**Columns load vào model:**

| Column | Type | Visible | Ghi chú |
|--------|------|---------|---------|
| `Date` | Date | ✓ | **PK** — active relationship key với fct_Sales |
| `MonthID` | Integer | Hidden | Join key với fct_Budget; dùng để sort Month |
| `MonthNo` | Integer | Hidden | Sort key cho MonthName |
| `MonthName` | Text | ✓ | "Jan"..."Dec" — sort by MonthNo |
| `Month` | Text | ✓ | "Jan-21" — label đẹp cho axis |
| `Quarter` | Text | ✓ | "Q1"..."Q4" |
| `Year` | Integer | ✓ | 2015–2021 |

**Columns KHÔNG load:** `_dq_flag`, `_dq_original`

> **Role-playing:** dim_Date phục vụ 2 fact tables với 2 granularity:
> - **Active:** `dim_Date[Date]` ← `fct_Sales[Date]` (daily)
> - **Active (separate):** `dim_Date[MonthID]` ← `fct_Budget[MonthID]` (monthly)
>
> Power BI cho phép 1 bảng dim có nhiều relationship đến nhiều fact tables với các cột khác nhau — không cần tạo `dim_Date` thứ hai. Tuy nhiên, khi viết DAX cho fct_Budget, phải dùng `USERELATIONSHIP` nếu cả 2 cùng được kích hoạt trong 1 visual.
>
> **Mark as Date Table:** `dim_Date` sẽ được mark là Date Table với `Date` column — bắt buộc để Time Intelligence hoạt động đúng.

---

#### `dim_Product`

| Thuộc tính | Giá trị |
|-----------|---------|
| **Vai trò** | Conformed dimension — dùng trong fct_Sales và có attribute join đến dim_Segment |
| **Nguồn** | `dim_product_clean.csv` (đã bổ sung `SegmentKey`) |
| **PK** | `ProductID` |
| **Surrogate Key** | Không cần (ProductID integer, stable) |
| **Rows** | 212 |

**Columns load vào model:**

| Column | Type | Visible | Ghi chú |
|--------|------|---------|---------|
| `ProductID` | Integer | Hidden | **PK** — FK từ fct_Sales |
| `Product` | Text | ✓ | Tên sản phẩm hiển thị |
| `Category` | Text | ✓ | Redundant với dim_Segment nhưng giữ để filter nhanh |
| `Segment` | Text | ✓ | Redundant với dim_Segment nhưng giữ để filter nhanh |
| `SegmentKey` | Integer | Hidden | FK → dim_Segment (bridge) |
| `ManufacturerID` | Integer | Hidden | Giá trị duy nhất = 7, không useful cho filter |
| `Manufacturer` | Text | ✓ | Giá trị duy nhất = "VanArsdel"; giữ cho completeness |
| `UnitCost` | Decimal | Hidden | Dùng trong DAX Gross Margin; ẩn vì không nên filter/group |
| `UnitPrice` | Decimal | Hidden | Dùng trong DAX Revenue; ẩn vì không nên filter/group |

> **Tại sao giữ Category và Segment trong dim_Product dù đã có dim_Segment?** Để filter trực tiếp từ dim_Product trong các visual liên quan đến fct_Sales mà không cần đi qua dim_Segment. dim_Segment chủ yếu phục vụ join với fct_Budget.

---

#### `dim_Customer`

| Thuộc tính | Giá trị |
|-----------|---------|
| **Vai trò** | Standard dimension |
| **Nguồn** | `dim_customer_clean.csv` |
| **PK** | `CustomerID` |
| **Surrogate Key** | Không cần |
| **Rows** | 282,597 |

**Columns load vào model:**

| Column | Type | Visible | Ghi chú |
|--------|------|---------|---------|
| `CustomerID` | Integer | Hidden | **PK** — FK từ fct_Sales |
| `ZipCode` | Text | Hidden | FK → dim_Geo[Zip]; ẩn vì dùng Geo để filter địa lý |
| `EmailName` | Text | Hidden | Rename từ "Email Name". Format raw: `(email): LastName, FirstName`. Ẩn — dùng `CustomerDisplayName` để hiển thị |
| `CustomerDisplayName` | Text | ✓ | **[New v1.1 — APPROVE-04]** Extracted từ `EmailName` trong Power Query: `"LastName, F."` (ví dụ: `"Alexander, M."`). Dùng cho VIS-24 Top 10 Customers. |

**Columns KHÔNG load:** `_dq_flag`, `_dq_original_EmailName`

> **Column rename:** `Email Name` (có space) → `EmailName` (PascalCase) trong Power Query.  
> **[New v1.1]** `CustomerDisplayName` được tạo bằng Power Query: `Text.AfterDelimiter([EmailName], "): ")` → split tại `", "` → ghép `LastName & ", " & Text.Start(FirstName, 1) & "."`

---

#### `dim_Geo`

| Thuộc tính | Giá trị |
|-----------|---------|
| **Vai trò** | Snowflake arm — kết nối qua dim_Customer (không kết nối trực tiếp với fact) |
| **Nguồn** | `dim_geo_clean.csv` |
| **PK** | `Zip` |
| **Surrogate Key** | Không cần |
| **Rows** | 39,948 |

**Columns load vào model:**

| Column | Type | Visible | Ghi chú |
|--------|------|---------|---------|
| `Zip` | Text | Hidden | **PK** — FK từ dim_Customer; ẩn vì user filter theo City/State/Region |
| `City` | Text | Hidden | Format gốc `CityName, STATE, USA` — ẩn, chỉ dùng cho reference. Thay bằng `CityName` để hiển thị |
| `CityName` | Text | ✓ | **[New v1.1 — APPROVE-03]** Extracted từ `City` trong Power Query: `Text.BeforeDelimiter([City], ",")` → tên thành phố thuần (ví dụ: `"Star Tannery"`). Dùng cho VIS-23 Bubble Map geocoding |
| `State` | Text | ✓ | 2-char code: "CA", "TX"... Dùng cho filled map và treemap |
| `Region` | Text | ✓ | "East", "West", "Central" — 3 values |
| `District` | Text | ✓ | "District #07"... |
| `Country` | Text | Hidden | Luôn = "USA"; dùng nội bộ cho geocoding, ẩn khỏi field list |

> **Snowflake arm:** `fct_Sales → dim_Customer → dim_Geo` — đây là snowflake, không phải pure star. Chấp nhận vì:
> 1. Denormalizing 39,948 Geo rows vào 282,597 Customer rows → tăng gấp 7× dữ liệu địa lý không cần thiết
> 2. Power BI xử lý snowflake tốt với Import Mode
> 3. Filter propagation: dim_Date → fct_Sales → dim_Customer → dim_Geo (single direction chain)

---

#### `dim_Campaign`

| Thuộc tính | Giá trị |
|-----------|---------|
| **Vai trò** | Standard dimension |
| **Nguồn** | `dim_campaign_clean.csv` |
| **PK** | `CampaignID` |
| **Surrogate Key** | Không cần |
| **Rows** | 22 |

**Columns load vào model:**

| Column | Type | Visible | Ghi chú |
|--------|------|---------|---------|
| `CampaignID` | Integer | Hidden | **PK** — FK từ fct_Sales |
| `TrafficChannel` | Text | ✓ | 8 values. "Affliliate" giữ nguyên tên gốc (OQ-DC-01 còn open) |
| `Device` | Text | Hidden | 4 values sau fix: Desktop, Mobile, Tablet, Paper. Typo `Deskop` → `Desktop` **[Fixed v1.1 — APPROVE-02]**. Ẩn — dùng `DeviceGroup` để hiển thị |
| `DeviceGroup` | Text | ✓ | **[New v1.1 — APPROVE-02]** Nhóm device cho VIS-21: `Desktop`, `Mobile`, `Tablet`, `Non-digital` (Paper/Mail được gộp vào "Non-digital"). Tạo bằng Power Query conditional column. |

**Columns KHÔNG load:** `_dq_flag`, `_dq_original_TrafficChannel`, `_dq_original_Device`

---

#### `dim_Segment` *(New — generated)*

| Thuộc tính | Giá trị |
|-----------|---------|
| **Vai trò** | **Conformed dimension** — kết nối cả dim_Product và fct_Budget qua SegmentKey. Giải quyết vấn đề composite key (Category+Segment) bằng surrogate key đơn. |
| **Nguồn** | Generated từ union của `dim_product_clean.Category+Segment` ∪ `fact_budget_forecast_clean.Category+Segment` |
| **PK** | `SegmentKey` (surrogate, integer 1–10) |
| **Rows** | 10 |

**Columns:**

| Column | Type | Visible | Ghi chú |
|--------|------|---------|---------|
| `SegmentKey` | Integer | Hidden | **PK** — surrogate key. FK từ dim_Product và fct_Budget |
| `Category` | Text | ✓ | "Accessory", "Mix", "Rural", "Urban", "Youth" |
| `Segment` | Text | ✓ | 9 values (Accessory, All Season, Convenience...) |

**Data:**

| SegmentKey | Category | Segment |
|-----------|---------|---------|
| 1 | Accessory | Accessory |
| 2 | Mix | All Season |
| 3 | Mix | Productivity |
| 4 | Rural | Productivity |
| 5 | Rural | Select |
| 6 | Urban | Convenience |
| 7 | Urban | Extreme |
| 8 | Urban | Moderation |
| 9 | Urban | Regular |
| 10 | Youth | Youth |

> **Tại sao cần dim_Segment?**
> `fct_Budget` không có `ProductID` — kế hoạch được lập ở cấp Category-Segment, không phải cấp sản phẩm. Nếu join trực tiếp `fct_Budget.Category = dim_Product.Category AND fct_Budget.Segment = dim_Product.Segment`, Power BI sẽ tạo **many-to-many** (nhiều products cùng Category-Segment ↔ 1 budget row). dim_Segment loại bỏ M:M này bằng cách cung cấp 1 PK duy nhất cho mỗi tổ hợp Category-Segment, sau đó cả dim_Product và fct_Budget đều join đến dim_Segment.

---

## 3. Relationships

### 3.1 Relationship Map

| # | Từ (Many side) | Đến (One side) | Cardinality | Filter Direction | Active | Lý do |
|---|---------------|----------------|-------------|-----------------|--------|-------|
| R1 | `fct_Sales[Date]` | `dim_Date[Date]` | Many : 1 | Single (→ fact) | ✅ Active | Time Intelligence cần active relationship với Date Table |
| R2 | `fct_Sales[ProductID]` | `dim_Product[ProductID]` | Many : 1 | Single (→ fact) | ✅ Active | Standard FK lookup |
| R3 | `fct_Sales[CustomerID]` | `dim_Customer[CustomerID]` | Many : 1 | Single (→ fact) | ✅ Active | Standard FK lookup |
| R4 | `fct_Sales[CampaignID]` | `dim_Campaign[CampaignID]` | Many : 1 | Single (→ fact) | ✅ Active | Standard FK lookup |
| R5 | `dim_Customer[ZipCode]` | `dim_Geo[Zip]` | Many : 1 | Single (→ Geo) | ✅ Active | Snowflake arm; filter từ Geo propagate qua Customer → Sales |
| R6 | `fct_Budget[MonthID]` | `dim_Date[MonthID]` | Many : 1 | Single (→ fact) | ✅ Active | Budget là monthly, join qua MonthID column — khác với R1 dùng Date |
| R7 | `fct_Budget[SegmentKey]` | `dim_Segment[SegmentKey]` | Many : 1 | Single (→ fact) | ✅ Active | Giải quyết M:M giữa Budget và Product |
| R8 | `dim_Product[SegmentKey]` | `dim_Segment[SegmentKey]` | Many : 1 | Single (→ Segment) | ✅ Active | Cho phép filter từ dim_Segment propagate đến fct_Sales qua dim_Product |

### 3.2 Giải thích chi tiết các quyết định

**R1 vs R6 — dim_Date phục vụ 2 fact tables:**
`dim_Date` có 2 columns được dùng làm join key với 2 fact tables:
- `Date` (DATE type) → `fct_Sales[Date]` — active, daily grain
- `MonthID` (INTEGER) → `fct_Budget[MonthID]` — active, monthly grain

Power BI cho phép 1 dim table có nhiều active relationships với nhiều fact tables khác nhau, miễn là các relationship đó không tạo ambiguous path. Hai fact tables này độc lập nhau nên không có ambiguity.

**R5 — Snowflake arm (dim_Customer → dim_Geo):**
Filter chain: `dim_Geo[Region] → [dim_Geo filter] → dim_Customer → fct_Sales`. Hoạt động đúng vì tất cả là single-direction. Khi user filter Region trên P1 map, filter đi: Geo → Customer → Sales.

**R7 + R8 — dim_Segment giải quyết M:M:**
Không có relationship trực tiếp giữa `fct_Budget` và `dim_Product`. Thay vào đó:
- `fct_Budget[SegmentKey]` → `dim_Segment[SegmentKey]` (R7)
- `dim_Product[SegmentKey]` → `dim_Segment[SegmentKey]` (R8)

Điều này cho phép: khi filter một Category trong dim_Segment, filter sẽ lan sang cả fct_Budget (qua R7) VÀ dim_Product → fct_Sales (qua R8). Đây là pattern **conformed dimension** chuẩn.

**Không dùng Both-direction filter:**
Tất cả relationships dùng Single direction. Both-direction filter chỉ cần khi có M:M thật sự — đã giải quyết qua dim_Segment nên không cần.

### 3.3 Relationship Diagram (Mermaid ERD)

```mermaid
erDiagram
    dim_Date {
        date Date PK
        int MonthID UK
        int MonthNo
        string MonthName
        string Month
        string Quarter
        int Year
    }
    dim_Product {
        int ProductID PK
        string Product
        string Category
        string Segment
        int SegmentKey FK
        string Manufacturer
        decimal UnitCost
        decimal UnitPrice
    }
    dim_Customer {
        int CustomerID PK
        string ZipCode FK
        string EmailName
    }
    dim_Campaign {
        int CampaignID PK
        string TrafficChannel
        string Device
    }
    dim_Geo {
        string Zip PK
        string City
        string State
        string Region
        string District
        string Country
    }
    dim_Segment {
        int SegmentKey PK
        string Category
        string Segment
    }
    fct_Sales {
        date Date FK
        int ProductID FK
        int CustomerID FK
        int CampaignID FK
        int Units
    }
    fct_Budget {
        int MonthID FK
        int SegmentKey FK
        string Type
        int Year
        decimal Revenue
    }

    dim_Date ||--o{ fct_Sales : "R1 Date→Date (daily)"
    dim_Product ||--o{ fct_Sales : "R2 ProductID"
    dim_Customer ||--o{ fct_Sales : "R3 CustomerID"
    dim_Campaign ||--o{ fct_Sales : "R4 CampaignID"
    dim_Geo ||--o{ dim_Customer : "R5 Zip→ZipCode"
    dim_Date ||--o{ fct_Budget : "R6 MonthID (monthly)"
    dim_Segment ||--o{ fct_Budget : "R7 SegmentKey"
    dim_Segment ||--o{ dim_Product : "R8 SegmentKey"
```

---

## 4. Grain Conflict Resolution

### 4.1 fct_Sales (daily) vs fct_Budget (monthly)

**Vấn đề:** report-spec yêu cầu P3 so sánh Budget vs Forecast theo tháng trong 1 visual. fct_Budget chỉ có monthly grain. fct_Sales có daily grain nhưng **không có Actual 2021** (data kết thúc 2020-06-30).

**Quyết định (đã xác nhận ở Phase 2):** P3 chỉ dùng `fct_Budget` — không có fct_Sales trong P3.

**Khi cần aggregate Sales lên monthly cho visual khác (P1 VIS-05, P2 VIS-09):**

Sử dụng dim_Date để group:
```
// DAX — Revenue by Month (aggregates daily Sales to month)
Revenue by Month = 
CALCULATE([Total Revenue], ALLEXCEPT(dim_Date, dim_Date[MonthID]))
```
Power BI tự động aggregate khi visual axis = Month — không cần fact table monthly riêng.

**Không tạo `fct_Sales_Monthly`** vì:
1. Tạo thêm bảng = thêm complexity, maintenance
2. Power BI aggregate on-the-fly từ daily → monthly hiệu quả với Import Mode
3. Mọi Time Intelligence function (`TOTALYTD`, `SAMEPERIODLASTYEAR`) đều hoạt động trên daily grain

### 4.2 Phạm vi thời gian chênh lệch

| Bảng | Thời gian | Overlap |
|------|----------|---------|
| fct_Sales | 2015–2020-06 | — |
| fct_Budget | 2020–2021 (Budget) · 2021 only (Forecast) | — |
| dim_Date | 2015–2021 | Bao phủ cả 2 fact |

**Xử lý trong DAX:** Measure sẽ trả về BLANK cho khoảng thời gian không có data — đây là hành vi đúng. Visual không hiển thị bar/line khi BLANK.

---

## 5. Surrogate Keys

| Table | Surrogate Key | Lý do tạo | Lý do không tạo |
|-------|--------------|-----------|-----------------|
| `dim_Date` | — | — | Date (DATE type) là PK tự nhiên, stable, intuitive |
| `dim_Product` | — | — | ProductID (integer) stable từ source |
| `dim_Customer` | — | — | CustomerID (integer 1–282,597 sequential) |
| `dim_Campaign` | — | — | CampaignID (integer 1–22) |
| `dim_Geo` | — | — | Zip (TEXT, 5-char) là standard, stable |
| **`dim_Segment`** | **`SegmentKey` (1–10)** | **Giải quyết composite key (Category+Segment) để tạo FK đơn cho fct_Budget** | *(đã tạo)* |

> **Quyết định thiết kế:** Minimalist surrogate key — chỉ tạo khi thực sự cần để giải quyết vấn đề cụ thể. Tất cả natural keys của source tables đều ổn định và phù hợp làm PK.

---

## 6. Storage Mode

### 6.1 Quyết định: **Import Mode cho tất cả bảng**

| Bảng | Rows | Est. Size | Import Mode |
|------|------|-----------|-------------|
| `fct_Sales` | 675,235 | ~19 MB | ✅ |
| `dim_Customer` | 282,597 | ~36 MB | ✅ |
| `dim_Geo` | 39,948 | ~2.1 MB | ✅ |
| `dim_Date` | 2,557 | ~0.1 MB | ✅ |
| `dim_Product` | 212 | ~0.01 MB | ✅ |
| `dim_Campaign` | 22 | ~0.001 MB | ✅ |
| `dim_Segment` | 10 | ~0.001 MB | ✅ |
| `fct_Budget` | 324 | ~0.005 MB | ✅ |
| **TOTAL** | **~1,000,905** | **~57 MB** | ✅ |

### 6.2 Lý do chọn Import Mode

| Tiêu chí | Import | DirectQuery | Đánh giá |
|---------|--------|-------------|---------|
| Dataset size | ≤1GB → phù hợp | Lớn hơn | ✅ 57MB << 1GB |
| Query performance | Sub-second (VertiPaq in-memory) | Phụ thuộc nguồn | ✅ Import nhanh hơn |
| Time Intelligence DAX | Đầy đủ | Bị giới hạn | ✅ Cần SAMEPERIODLASTYEAR, TOTALYTD |
| Data freshness | Sau mỗi refresh | Real-time | Excel file → refresh là đủ |
| Source = Excel files | Import là lựa chọn duy nhất tối ưu | Excel DQ = chậm | ✅ |
| Calculated columns | Được phép | Không được | ✅ Cần cho SegmentKey, display name |

**DirectQuery** và **Direct Lake (Fabric)** không phù hợp vì:
- Nguồn là Excel files (không phải SQL/Lakehouse)
- Cần Time Intelligence đầy đủ
- Dataset size cho phép Import hoàn toàn

---

## 7. Star Schema Diagram (Text)

```
                        ┌─────────────────────────────────┐
                        │           dim_Date              │
                        │  PK: Date (DATE)                │
                        │  MonthID (join fct_Budget) [H]  │
                        │  MonthName, Month               │
                        │  Quarter, Year                  │
                        └──────────┬──────────────────────┘
                    R1 (Date) ▲    │ R6 (MonthID) ▲
                              │    │
              ┌───────────────┘    └──────────────────┐
              │                                       │
    ┌─────────┴──────────┐               ┌────────────┴────────────┐
    │      fct_Sales     │               │       fct_Budget        │
    │  ─────────────────│               │  ───────────────────────│
    │  Date          FK ├─── R1 ──►    │  MonthID            FK  ├─ R6 ──►
    │  ProductID     FK ├─── R2 ──►    │  SegmentKey         FK  ├─ R7 ──►
    │  CustomerID    FK ├─── R3 ──►    │  Type (Budget/Fcst)     │
    │  CampaignID    FK ├─── R4 ──►    │  Year                   │
    │  Units (=1)       │               │  Revenue (measure)      │
    └───────────────────┘               └─────────────────────────┘
           │ R2 ▼                                  │ R7 ▼
    ┌──────┴──────────────┐         ┌──────────────┴────────────┐
    │     dim_Product     │         │        dim_Segment         │
    │  PK: ProductID   [H]│         │  PK: SegmentKey [H]       │
    │  Product            │    R8   │  Category                 │
    │  Category           ├── ──► ──┤  Segment                  │
    │  Segment            │         └───────────────────────────┘
    │  SegmentKey      FK ├─── R8 ──►
    │  Manufacturer       │
    │  UnitCost       [H] │
    │  UnitPrice      [H] │
    └─────────────────────┘
           │ R3 ▼
    ┌──────┴──────────────┐
    │    dim_Customer     │
    │  PK: CustomerID  [H]│
    │  ZipCode        [H] ├─── R5 ──►  ┌──────────────────────┐
    │  EmailName          │              │       dim_Geo         │
    └─────────────────────┘              │  PK: Zip          [H] │
                                         │  City                 │
           │ R4 ▼                        │  State                │
    ┌──────┴──────────────┐              │  Region               │
    │    dim_Campaign     │              │  District             │
    │  PK: CampaignID  [H]│              └──────────────────────┘
    │  TrafficChannel     │
    │  Device             │
    └─────────────────────┘

[H] = Hidden (không hiển thị trong Report View)
▲   = Filter direction (từ Dim → Fact / từ One → Many)
R1–R8 = Relationship IDs (xem Section 3.1)
```

---

## 8. Danh sách Measure Cốt Lõi

*(Tên và nhóm — DAX formula chi tiết viết ở Prompt 6)*

### Display Folder: `[Sales]`

| Measure ID | Tên Measure | KPI ID | Mô tả ngắn |
|-----------|------------|--------|------------|
| M-01 | `Total Revenue` | KPI-01 | SUMX(fct_Sales, Units × UnitPrice) |
| M-02 | `Total Units` | KPI-02 | SUM(fct_Sales[Units]) |
| M-03 | `Gross Margin` | KPI-03 | SUMX(fct_Sales, Units × (Price − Cost)) |
| M-04 | `Margin %` | KPI-04 | DIVIDE([Gross Margin], [Total Revenue]) |
| M-05 | `Revenue PY` | KPI-05 | CALCULATE([Total Revenue], SAMEPERIODLASTYEAR) |
| M-06 | `Revenue YoY %` | KPI-06 | DIVIDE([Total Revenue] − [Revenue PY], [Revenue PY]) |
| M-07 | `Revenue YTD` | KPI-11 | TOTALYTD([Total Revenue], dim_Date[Date]) |
| M-08 | `Customer Count` | KPI-12 | DISTINCTCOUNT(fct_Sales[CustomerID]) |

### Display Folder: `[Budget]`

| Measure ID | Tên Measure | KPI ID | Mô tả ngắn |
|-----------|------------|--------|------------|
| M-09 | `Total Budget` | KPI-07 | CALCULATE(SUM(Revenue), Type="Budget") |
| M-10 | `Total Forecast` | KPI-08 | CALCULATE(SUM(Revenue), Type="Forecast") |
| M-11 | `Budget YTD` | KPI-11b | TOTALYTD([Total Budget], dim_Date[Date]) |
| M-12 | `Forecast YTD` | KPI-11c | TOTALYTD([Total Forecast], dim_Date[Date]) |

### Display Folder: `[Variance]`

| Measure ID | Tên Measure | KPI ID | Mô tả ngắn |
|-----------|------------|--------|------------|
| M-13 | `Budget Variance` | KPI-09 | [Total Budget] − [Total Forecast] *(P3 scope: Forecast − Budget)* |
| M-14 | `Forecast Variance` | KPI-10 | [Total Forecast] − [Total Budget] |
| M-15 | `Variance %` | KPI-13 | DIVIDE([Budget Variance], [Total Budget]) |

### Display Folder: `[Display]` *(utility measures)*

| Measure ID | Tên Measure | Mô tả ngắn |
|-----------|------------|------------|
| M-16 | `Customer Display Name` | Extract "LastName, F." từ EmailName — DAX text parse |
| M-17 | `Revenue Rank` | RANKX cho Top N visuals (VIS-08 Top 5, VIS-24 Top 10) |

**Tổng cộng: 17 measures** cho MVP — DAX formula chi tiết ở Prompt 6 (kpi-catalog.md).

---

## 9. Data Gaps — Đối chiếu với model-design

| Gap ID | Vấn đề | Bảng ảnh hưởng | Visual ảnh hưởng | Workaround |
|--------|--------|---------------|-----------------|-----------|
| DG-01 | Không có Actual 2021 — Sales data kết thúc 2020-06-30 | fct_Sales | P3 tất cả | ✅ P3 dùng fct_Budget only (Budget vs Forecast) |
| DG-02 | fct_Budget không có granularity ProductID — chỉ có Category+Segment | fct_Budget | P3 VIS-18/19 Segment | ✅ dim_Segment bridge giải quyết join |
| DG-03 | Margin % đồng nhất 27% — không phân tích margin differentiation | dim_Product | P2 VIS-13 Scatter | Accepted — VIS-13 thực chất là scatter by Revenue only |
| DG-04 | Customer Name không có column riêng — nằm trong `EmailName` phức hợp | dim_Customer | P4 VIS-24 | ✅ **Closed v1.1 — APPROVE-04:** `CustomerDisplayName` column added (Power Query) |
| DG-05 | `Rural-Productivity` có 2 products + sales nhưng không có budget | dim_Segment (row 4) | P3 VIS-18/19 | Segment row tồn tại trong dim_Segment; budget = BLANK |
| DG-06 | dim_Geo chỉ có 3 Regions (không có South) | dim_Geo | P2 VIS-14 Treemap | Treemap hiển thị 3 regions — accepted |
| DG-07 | `Device = 'Deskop'` (typo, CampaignID=7) + `Device = 'Paper'` | dim_Campaign | P4 VIS-21 | ✅ **Closed v1.1 — APPROVE-02:** `Deskop` → `Desktop` fixed; `DeviceGroup` column added |

---

## 10. Power Query Transform Summary

Tóm tắt các transform cần thực hiện trong Power Query trước khi load vào Semantic Model:

| Bảng | Transform | Lý do | Status |
|------|-----------|-------|--------|
| Tất cả | Xóa cột `_dq_flag`, `_dq_original*` | Audit columns — không cần trong model | Required |
| `dim_Date` | Convert `Date` column: Text → Date type | FK join với fct_Sales cần đúng type | Required |
| `dim_Date` | **Mark as Date Table** với `Date` column | Bắt buộc cho Time Intelligence | Required |
| `dim_Customer` | Rename `Email Name` → `EmailName` | Loại bỏ space trong column name | Required |
| `dim_Customer` | `ZipCode` đã là TEXT với zero-padding ✓ | Done in Phase 1 | Done |
| `dim_Customer` | **[New v1.1]** Thêm cột `CustomerDisplayName` = `Text.AfterDelimiter([EmailName], "): ")` → split `", "` → `LastName & ", " & Text.Start(FirstName,1) & "."` | VIS-24 display name | Done in CSV |
| `dim_Geo` | `Zip` đã là TEXT với zero-padding ✓ | Done in Phase 1 | Done |
| `dim_Geo` | **[New v1.1]** Thêm cột `CityName` = `Text.BeforeDelimiter([City], ",")` | VIS-23 Bubble Map geocoding | Done in CSV |
| `dim_Geo` | Ẩn cột `City` gốc (Hidden = True) | Dùng `CityName` để hiển thị | Required |
| `dim_Product` | Rename `Unit Cost` → `UnitCost`, `Unit Price` → `UnitPrice` | PascalCase, loại space | Required |
| `dim_Product` | `SegmentKey` đã được thêm ✓ | Done in Phase 1 | Done |
| `dim_Campaign` | **[New v1.1]** Fix `Deskop` → `Desktop` (CampaignID=7) | Typo fix (APPROVE-02) | Done in CSV |
| `dim_Campaign` | **[New v1.1]** Thêm cột `DeviceGroup`: `if [Device]="Paper" then "Non-digital" else [Device]` | VIS-21 device grouping | Done in CSV |
| `fct_Sales` | Convert `Date` column: Text → Date type | FK join type | Required |
| `fct_Budget` | `SegmentKey` đã được thêm ✓ | Done in Phase 1 | Done |
| `fct_Budget` | Xóa `Month`, `MonthNo`, `Category`, `Segment` | Redundant — đã qua dim_Segment và dim_Date | Required |
| `dim_Segment` | Load từ `dim_segment.csv` — generated | New table | Done |

> **Note "Done in CSV"**: Các transform đã được áp dụng trực tiếp vào file CSV clean trong Phase 1 và Phase 3. Khi load vào Power BI, file CSV đã có sẵn cột mới — không cần viết lại M code, chỉ cần `Table.RenameColumns` / `Table.SelectColumns` nếu cần.  
> **Note "Required"**: Cần thực hiện trong Power BI Power Query Editor hoặc trong TMDL (expression partitions).

---

*End of model-design.md — Version 1.1*  
*v1.0→v1.1: dim_Campaign DeviceGroup + Deskop fix · dim_Geo CityName · dim_Customer CustomerDisplayName · Power Query table updated*  
*Next: Prompt 7 — kpi-catalog.md (DAX Measures chi tiết) → Prompt 8 — TMDL Generation*
