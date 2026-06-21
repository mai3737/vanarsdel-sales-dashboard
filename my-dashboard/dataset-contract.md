# dataset-contract.md
## VanArsdel Power BI Project — Data Contract
**Version:** 1.1  
**Status:** Draft — Partially resolved, ready for Semantic Modeling  
**Created:** 2026-06-20  
**Updated:** 2026-06-20 — v1.1: OQ-DC-07/14/15 closed; OQ-DC-05 accepted; ZipCode → TEXT applied
**Scope:** Input layer only — schema của dữ liệu nguồn sau Data Cleaning (Phase 1)  
**NOT in scope:** Semantic Model design, Star Schema, Relationships, DAX

> **Quy tắc đọc tài liệu này**
> - Mọi thông tin lấy **trực tiếp từ file clean CSV** — không suy luận, không giả định.
> - `[Need Confirmation]` = điểm chưa rõ, cần Business/Data Owner xác nhận.
> - `[DQ-FLAG]` = phát hiện từ Data Cleaning Phase 1, đã được ghi nhận.
> - Không có bảng Fact/Dim hay Relationship được thiết kế trong tài liệu này.

---

## 1. Dataset Overview

### 1.1 Danh sách file và bảng

| # | File nguồn | Sheet / Transform | Tên bảng (clean) | Rows | Cols | Loại |
|---|-----------|-------------------|------------------|------|------|------|
| 1 | `VanArsdel_Actuals.xlsx` | Sheet `Date` | `dim_date_clean.csv` | 2,557 | 7+2¹ | Reference |
| 2 | `VanArsdel_Actuals.xlsx` | Sheet `Campaign` | `dim_campaign_clean.csv` | 22 | 3+3¹ | Reference |
| 3 | `VanArsdel_Actuals.xlsx` | Sheet `Customer` | `dim_customer_clean.csv` | 282,597 | 3+2¹ | Reference |
| 4 | `VanArsdel_Actuals.xlsx` | Sheet `Product` | `dim_product_clean.csv` | 212 | 8 | Reference |
| 5 | `VanArsdel_Actuals.xlsx` | Sheet `Geo` | `dim_geo_clean.csv` | 39,948 | 6 | Reference |
| 6 | `VanArsdel_Actuals.xlsx` | Sheet `Sales` | `fact_sales_clean.csv` | 675,235 | 5+2¹ | Transactional |
| 7 | `VanArsdel_Budget_Forecast.xlsx` | Sheet `Sheet1` + **Unpivot** | `fact_budget_forecast_clean.csv` | 324 | 8+2¹ | Planning |

> ¹ Cột `_dq_flag` và `_dq_original` là audit columns từ Data Cleaning — không dùng trong Semantic Model.

### 1.2 Mô tả ngắn từng bảng

| Bảng | Mô tả |
|------|-------|
| `dim_date_clean` | Bảng lịch đầy đủ từ 2015-01-01 đến 2021-12-31. Granularity: 1 dòng / ngày. 365 dòng năm 2015 được generate thêm trong Phase 1 do thiếu trong file gốc. |
| `dim_campaign_clean` | Danh mục 22 chiến dịch marketing, mỗi chiến dịch xác định bởi kênh traffic và thiết bị. |
| `dim_customer_clean` | Danh sách 282,597 khách hàng độc lập. Mỗi khách hàng có 1 ZipCode (địa chỉ chính). Tên nằm trong cột `Email Name` với format phức hợp. |
| `dim_product_clean` | Danh mục 212 sản phẩm của VanArsdel, phân loại theo Category và Segment, kèm Unit Cost và Unit Price. |
| `dim_geo_clean` | Bảng tra cứu địa lý USA: 39,948 ZipCode, ánh xạ đến City, State, Region, District. |
| `fact_sales_clean` | Bảng giao dịch bán hàng thực tế, 675,235 dòng. Mỗi dòng là 1 lần 1 khách hàng mua 1 sản phẩm qua 1 campaign vào 1 ngày cụ thể. Không có cột Revenue — phải tính qua Units × Unit Price. |
| `fact_budget_forecast_clean` | Kế hoạch Budget (2020–2021) và Forecast (chỉ 2021), granularity tháng × Category × Segment. Đã unpivot từ dạng wide (9 cột Segment) sang long (1 cột Revenue). |

---

## 2. Schema

### 2.1 dim_date_clean

**Grain:** 1 dòng = 1 ngày lịch  
**PK:** `Date` (unique, không null)  
**Phạm vi:** 2015-01-01 → 2021-12-31 (2,557 ngày = 7 năm đầy đủ)

| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `Date` | STRING (ISO date `YYYY-MM-DD`) | NO | Ngày lịch. **PK** của bảng. Cần convert sang DATE khi load vào Power BI. |
| `MonthNo` | INTEGER | NO | Số thứ tự tháng trong năm (1–12). |
| `MonthName` | STRING | NO | Tên tháng viết tắt 3 ký tự: `Jan`, `Feb`, ..., `Dec`. |
| `MonthID` | INTEGER | NO | Mã tháng dạng `YYYYMM` (ví dụ: `202112`). Dùng làm join key với `fact_budget_forecast`. |
| `Month` | STRING | NO | Nhãn hiển thị tháng dạng `Mon-YY` (ví dụ: `Jan-21`). Dùng cho axis label. |
| `Quarter` | STRING | NO | Quý trong năm: `Q1`, `Q2`, `Q3`, `Q4`. |
| `Year` | INTEGER | NO | Năm 4 chữ số (2015–2021). |
| `_dq_flag` | STRING | YES | Audit: giá trị `[GENERATED:missing_2015_date]` cho 365 dòng được generate. NULL cho 2,192 dòng gốc. **Không dùng trong model.** |
| `_dq_original` | FLOAT | YES | Luôn NULL — không dùng trong model. |

> **Lưu ý quan trọng:** Cột `Month` chứa công thức Excel trong file gốc — đã được evaluate thành text sau khi đọc bằng openpyxl. Không có vấn đề khi load CSV.

---

### 2.2 dim_campaign_clean

**Grain:** 1 dòng = 1 campaign (tổ hợp TrafficChannel × Device)  
**PK:** `CampaignID` (unique, không null)

| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `CampaignID` | INTEGER | NO | Mã chiến dịch. **PK** của bảng. Range: 1–22. |
| `TrafficChannel` | STRING | NO | Kênh traffic: `Organic Search`, `SEO`, `Banner`, `Affliliate`, `SEM`, `Email`, `SMO`, `Mail`. 8 giá trị unique. |
| `Device` | STRING | NO | Thiết bị: `Desktop`, `Mobile`, `Tablet`, `Paper`. 4 giá trị unique. |
| `_dq_flag` | STRING | YES | Audit: ghi nhận các fix đã thực hiện (trailing space, typo warning). **Không dùng trong model.** |
| `_dq_original_TrafficChannel` | STRING | NO | Giá trị gốc của `TrafficChannel` trước khi clean. **Không dùng trong model.** |
| `_dq_original_Device` | STRING | NO | Giá trị gốc của `Device` trước khi clean. **Không dùng trong model.** |

> **[DQ-FLAG]** `TrafficChannel = 'Affliliate'` (3 rows): có thể là typo của `'Affiliate'` — xem Open Question OQ-DC-01.  
> **[DQ-FLAG]** `Device = 'Deskop'` (CampaignID=7): có thể là typo của `'Desktop'` — xem OQ-DC-02.  
> **[DQ-FLAG]** `Device = 'Paper'` (CampaignID=22, Channel=Mail): không phải thiết bị số — xem OQ-DC-03.

---

### 2.3 dim_customer_clean

**Grain:** 1 dòng = 1 khách hàng  
**PK:** `CustomerID` (unique, không null)

| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `CustomerID` | INTEGER | NO | Mã khách hàng. **PK** của bảng. Range: 1–282,597 (sequential, không có gap). |
| `ZipCode` | **TEXT (STRING)** | NO | Mã bưu điện US 5 ký tự, zero-padded (ví dụ: `'06010'`, `'90250'`). **[Fixed v1.1 — OQ-DC-14]** Đã chuyển từ INTEGER sang TEXT và áp dụng `zfill(5)`. 29,190 ZipCode unique. Join key với `dim_geo.Zip`. |
| `Email Name` | STRING | NO | Chuỗi phức hợp gồm email và tên, format: `(email@domain.com): LastName, FirstName`. Không có cột FirstName hay LastName riêng biệt. |
| `_dq_flag` | STRING | NO | Audit: `[FIXED:trailing_space_EmailName]` cho toàn bộ 282,597 dòng. **Không dùng trong model.** |
| `_dq_original_EmailName` | STRING | NO | Giá trị gốc `Email Name` (có trailing space). **Không dùng trong model.** |

> **[DQ-FLAG]** Tên khách hàng nằm trong cột `Email Name` dạng phức hợp. report-spec VIS-24 hiển thị `Alexander, M.` — cần DAX hoặc Power Query để extract. Xem OQ-DC-04.

---

### 2.4 dim_product_clean

**Grain:** 1 dòng = 1 sản phẩm  
**PK:** `ProductID` (unique, không null)

| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `ProductID` | INTEGER | NO | Mã sản phẩm. **PK** của bảng. Range: 392–691, **không sequential** (88 gap trong dải 392–691). |
| `Product` | STRING | NO | Tên sản phẩm (ví dụ: `Maximus RP-01`). Unique trong dataset này. |
| `Category` | STRING | NO | Danh mục cấp cao: `Accessory`, `Mix`, `Rural`, `Urban`, `Youth`. 5 giá trị. |
| `Segment` | STRING | NO | Phân khúc sản phẩm: `Accessory`, `All Season`, `Convenience`, `Extreme`, `Moderation`, `Productivity`, `Regular`, `Select`, `Youth`. 9 giá trị. |
| `ManufacturerID` | INTEGER | NO | Mã nhà sản xuất. **Chỉ có 1 giá trị duy nhất: `7`** trong toàn bộ dataset. |
| `Manufacturer` | STRING | NO | Tên nhà sản xuất. **Chỉ có 1 giá trị: `VanArsdel`** trong toàn bộ dataset. |
| `Unit Cost` | FLOAT | NO | Giá vốn đơn vị (USD). Range: 15.31–149.46. |
| `Unit Price` | FLOAT | NO | Giá bán đơn vị (USD). Range: 20.97–204.74. |

> **[DQ-FLAG]** Margin % = `(Unit Price - Unit Cost) / Unit Price` = **27.00% cố định cho tất cả 212 sản phẩm**. **[Accepted v1.1 — OQ-DC-05]** Đây là đặc điểm của dataset. VIS-13 Scatter phân biệt theo Revenue, không theo Margin %.  
> **[DQ-FLAG]** ProductID không sequential — 88 giá trị ID bị thiếu trong dải 392–691. Có thể là sản phẩm đã ngưng kinh doanh. Xem OQ-DC-06.  
> **[DQ-FLAG]** Chỉ có 1 Manufacturer (`VanArsdel`, ManufacturerID=7). **[Closed v1.1 — OQ-DC-07]** report-spec VIS-12 đã được thay bằng Treemap Revenue by Segment.  
> **[DQ-FLAG]** Segment `Rural-Productivity` có 2 sản phẩm trong dim_product nhưng **không có** trong `fact_budget_forecast`. Xem OQ-DC-08.

---

### 2.5 dim_geo_clean

**Grain:** 1 dòng = 1 ZipCode (mã bưu điện)  
**PK:** `Zip` (unique, không null)

| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `Zip` | **TEXT (STRING)** | NO | Mã bưu điện US 5 ký tự, zero-padded. **[Fixed v1.1 — OQ-DC-14]** Đã chuyển từ INTEGER sang TEXT. **PK** của bảng. 39,948 giá trị unique. |
| `City` | STRING | NO | Tên thành phố — **CHỨA embedded State và Country** trong cùng cột, format: `CityName, STATE, USA` (ví dụ: `Star Tannery, VA, USA`). Không phải tên thành phố thuần. |
| `State` | STRING | NO | Mã bang US 2 ký tự (ví dụ: `VA`, `CA`, `TX`). 49 giá trị unique. |
| `Region` | STRING | NO | Vùng địa lý. **Chỉ có 3 giá trị: `East`, `West`, `Central`**. Không có `South`. |
| `District` | STRING | NO | Mã phân khu (ví dụ: `District #07`). 39 giá trị unique. |
| `Country` | STRING | NO | Quốc gia. **Chỉ có 1 giá trị: `USA`** cho toàn bộ dataset. |

> **[DQ-FLAG]** `Region` chỉ có `East`, `West`, `Central` — không có `South`. **[Accepted v1.1]** report-spec VIS-14 Treemap đã được cập nhật chỉ hiển thị 3 Regions (East, West, Central).  
> **[DQ-FLAG]** Cột `City` chứa thông tin nhúng (`CityName, STATE, USA`). Không thể dùng làm display name trực tiếp nếu cần tên thành phố thuần. `[Need Confirmation]` xem OQ-DC-10.  
> **[DQ-FLAG]** 49 States (không phải 50): `[Need Confirmation]` bang nào bị thiếu — xem OQ-DC-11.

---

### 2.6 fact_sales_clean

**Grain:** 1 dòng = 1 giao dịch mua hàng (1 khách hàng mua 1 sản phẩm qua 1 campaign vào 1 ngày)  
**PK:** Không có PK column. **Candidate Key:** `(ProductID, Date, CustomerID, CampaignID)` — verified unique sau khi loại bỏ duplicates.

| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `ProductID` | INTEGER | NO | Mã sản phẩm. **FK** → `dim_product.ProductID`. Range: 392–691 (khớp với dim_product). |
| `Date` | STRING (ISO date) | NO | Ngày giao dịch. **FK** → `dim_date.Date`. Range: 2015-01-01 → 2020-06-30. |
| `CustomerID` | INTEGER | NO | Mã khách hàng. **FK** → `dim_customer.CustomerID`. 282,596 unique (thiếu 1 CustomerID trong 282,597 của dim). |
| `CampaignID` | INTEGER | NO | Mã chiến dịch. **FK** → `dim_campaign.CampaignID`. 22 giá trị unique (1–22). |
| `Units` | INTEGER | NO | Số lượng đơn vị bán. **Chỉ có giá trị `1` cho tất cả 675,235 dòng**. Không có multi-unit transaction. |
| `_dq_flag` | FLOAT | YES | Luôn NULL (không có fix nào được áp dụng cho các dòng còn lại). **Không dùng trong model.** |
| `_dq_original` | FLOAT | YES | Luôn NULL. **Không dùng trong model.** |

> **[DQ-FLAG] QUAN TRỌNG:** Không có cột `Revenue` hay `Amount`. Revenue phải được tính: `Units × RELATED(dim_product[Unit Price])` — đây là design của source data.  
> **[DQ-FLAG]** `Units = 1` cho **100% dòng** (675,235/675,235). Không có giao dịch nào có Units > 1. `[Need Confirmation]` xem OQ-DC-12.  
> **[DQ-FLAG]** 133 exact duplicate rows đã được xóa trong Phase 1 (từ 675,368 → 675,235).  
> **[DQ-FLAG]** `Date` chỉ đến 2020-06-30 — dữ liệu Sales chỉ có H1/2020, không có H2/2020 và không có 2021.

---

### 2.7 fact_budget_forecast_clean

**Grain:** 1 dòng = 1 (Type × Năm × Tháng × Category × Segment) — kế hoạch doanh thu theo tháng và phân khúc sản phẩm  
**PK:** Không có PK column. **Candidate Key:** `(Type, MonthID, Category, Segment)` — verified unique.

| Column | Data Type | Nullable | Description |
|--------|-----------|----------|-------------|
| `Type` | STRING | NO | Loại kế hoạch: `Budget` hoặc `Forecast`. 2 giá trị. |
| `Year` | INTEGER | NO | Năm kế hoạch: `2020` hoặc `2021`. |
| `Month` | STRING | NO | Tháng viết tắt 3 ký tự: `Jan`, ..., `Dec`. |
| `MonthNo` | INTEGER | NO | Số thứ tự tháng (1–12). Được tính từ `Month`. |
| `MonthID` | INTEGER | NO | Mã tháng dạng `YYYYMM`. Được tính từ `Year` + `MonthNo`. **Join key** → `dim_date.MonthID`. |
| `Category` | STRING | NO | Danh mục sản phẩm: `Accessory`, `Mix`, `Rural`, `Urban`, `Youth`. Khớp với `dim_product.Category`. |
| `Segment` | STRING | NO | Phân khúc sản phẩm: `Accessory`, `All Season`, `Convenience`, `Extreme`, `Moderation`, `Productivity`, `Regular`, `Select`, `Youth`. Khớp với `dim_product.Segment`. |
| `Revenue` | FLOAT | NO | Doanh thu kế hoạch (USD). Range: 148.09 → 790,160.64. Tổng toàn bảng: 33,148,330.79. |
| `_dq_flag` | STRING | NO | Audit: `[TRANSFORMED:unpivot_wide_to_long]` cho tất cả dòng. **Không dùng trong model.** |
| `_dq_original` | STRING | NO | Ghi nhận format gốc trước unpivot. **Không dùng trong model.** |

> **[DQ-FLAG]** Bảng này là kết quả **Unpivot** từ format wide (9 cột segment) sang long (1 cột Revenue). Thực hiện trong Phase 1.  
> **[DQ-FLAG]** `Budget` có dữ liệu cho cả 2020 và 2021 (216 rows). `Forecast` chỉ có 2021 (108 rows). Không có Forecast cho 2020.  
> **[DQ-FLAG]** Không có `CustomerID`, `ProductID`, hay `CampaignID` trong bảng này — kế hoạch được lập ở cấp Category×Segment, không ở cấp sản phẩm hay khách hàng.

---

## 3. Keys

### 3.1 Primary Keys (đã xác nhận unique + not null)

| Bảng | PK Column | Verified |
|------|-----------|---------|
| `dim_date_clean` | `Date` | ✅ 2,557 unique / 2,557 rows |
| `dim_campaign_clean` | `CampaignID` | ✅ 22 unique / 22 rows |
| `dim_customer_clean` | `CustomerID` | ✅ 282,597 unique / 282,597 rows |
| `dim_product_clean` | `ProductID` | ✅ 212 unique / 212 rows |
| `dim_geo_clean` | `Zip` | ✅ 39,948 unique / 39,948 rows |

### 3.2 Candidate Keys (bảng không có explicit PK column)

| Bảng | Candidate Key | Verified |
|------|--------------|---------|
| `fact_sales_clean` | `(ProductID, Date, CustomerID, CampaignID)` | ✅ 0 duplicates sau Phase 1 clean |
| `fact_budget_forecast_clean` | `(Type, MonthID, Category, Segment)` | ✅ 0 duplicates |

### 3.3 Cột có khả năng làm Foreign Key

> **Lưu ý bắt buộc:** Phần này chỉ **liệt kê các cột tiềm năng** — không thiết kế Relationship tại bước này.

| Bảng | Cột FK tiềm năng | Trỏ đến |
|------|-----------------|---------|
| `fact_sales_clean` | `ProductID` | `dim_product_clean.ProductID` |
| `fact_sales_clean` | `Date` | `dim_date_clean.Date` |
| `fact_sales_clean` | `CustomerID` | `dim_customer_clean.CustomerID` |
| `fact_sales_clean` | `CampaignID` | `dim_campaign_clean.CampaignID` |
| `dim_customer_clean` | `ZipCode` | `dim_geo_clean.Zip` |
| `fact_budget_forecast_clean` | `MonthID` | `dim_date_clean.MonthID` |
| `fact_budget_forecast_clean` | `Category` + `Segment` | `dim_product_clean.Category` + `dim_product_clean.Segment` (composite, không phải single column) |

---

## 4. Sample Data

### 4.1 dim_date_clean (5 dòng đầu)

| Date | MonthNo | MonthName | MonthID | Month | Quarter | Year |
|------|---------|-----------|---------|-------|---------|------|
| 2015-01-01 | 1 | Jan | 201501 | Jan-15 | Q1 | 2015 |
| 2015-01-02 | 1 | Jan | 201501 | Jan-15 | Q1 | 2015 |
| 2015-01-03 | 1 | Jan | 201501 | Jan-15 | Q1 | 2015 |
| 2015-01-04 | 1 | Jan | 201501 | Jan-15 | Q1 | 2015 |
| 2015-01-05 | 1 | Jan | 201501 | Jan-15 | Q1 | 2015 |

> *(5 dòng trên đều là generated rows — năm 2015 thiếu trong file gốc)*

### 4.2 dim_campaign_clean (5 dòng đầu)

| CampaignID | TrafficChannel | Device |
|-----------|----------------|--------|
| 1 | Organic Search | Desktop |
| 2 | Organic Search | Mobile |
| 3 | Organic Search | Tablet |
| 4 | SEO | Desktop |
| 5 | SEO | Mobile |

### 4.3 dim_customer_clean (5 dòng đầu)

| CustomerID | ZipCode | Email Name |
|-----------|---------|------------|
| 1 | 90250 | (Meghan.Alexander@xyza.com): Alexander, Meghan |
| 2 | 90250 | (Leah.Kemp@xyza.com): Kemp, Leah |
| 3 | 90250 | (Tamekah.Stevens@xyza.com): Stevens, Tamekah |
| 4 | 90250 | (Dexter.Haney@xyza.com): Haney, Dexter |
| 5 | 90250 | (Jonah.Moon@xyza.com): Moon, Jonah |

### 4.4 dim_product_clean (5 dòng đầu)

| ProductID | Product | Category | Segment | ManufacturerID | Manufacturer | Unit Cost | Unit Price |
|-----------|---------|----------|---------|----------------|--------------|-----------|------------|
| 392 | Maximus RP-01 | Rural | Productivity | 7 | VanArsdel | 37.271062 | 51.05625 |
| 393 | Maximus RP-02 | Rural | Productivity | 7 | VanArsdel | 37.271062 | 51.05625 |
| 394 | Maximus RS-01 | Rural | Select | 7 | VanArsdel | 119.761792 | 164.05725 |
| 396 | Maximus UM-01 | Accessory | Accessory | 7 | VanArsdel | 66.283087 | 90.79875 |
| 397 | Maximus UM-02 | Accessory | Accessory | 7 | VanArsdel | 109.222418 | 149.61975 |

### 4.5 dim_geo_clean (5 dòng đầu)

| Zip | City | State | Region | District | Country |
|-----|------|-------|--------|----------|---------|
| 22654 | Star Tannery, VA, USA | VA | East | District #07 | USA |
| 22655 | Stephens City, VA, USA | VA | East | District #07 | USA |
| 22656 | Stephenson, VA, USA | VA | East | District #07 | USA |
| 22657 | Strasburg, VA, USA | VA | East | District #07 | USA |
| 22660 | Toms Brook, VA, USA | VA | East | District #07 | USA |

### 4.6 fact_sales_clean (5 dòng đầu)

| ProductID | Date | CustomerID | CampaignID | Units |
|-----------|------|-----------|-----------|-------|
| 676 | 2015-09-25 | 70283 | 22 | 1 |
| 449 | 2015-09-25 | 195385 | 22 | 1 |
| 615 | 2016-05-14 | 212645 | 22 | 1 |
| 615 | 2016-05-14 | 70666 | 22 | 1 |
| 615 | 2016-05-14 | 114459 | 22 | 1 |

### 4.7 fact_budget_forecast_clean (5 dòng đầu)

| Type | Year | Month | MonthNo | MonthID | Category | Segment | Revenue |
|------|------|-------|---------|---------|----------|---------|---------|
| Budget | 2020 | Jan | 1 | 202001 | Accessory | Accessory | 52,269.27 |
| Budget | 2020 | Jan | 1 | 202001 | Mix | All Season | 12,227.37 |
| Budget | 2020 | Jan | 1 | 202001 | Mix | Productivity | 19,160.37 |
| Budget | 2020 | Jan | 1 | 202001 | Rural | Select | 334.68 |
| Budget | 2020 | Jan | 1 | 202001 | Urban | Convenience | 129,397.14 |

---

## 5. Business Rules & Data Quality

### 5.1 Missing Values

| Bảng | Cột | Null Count | Tỷ lệ | Đánh giá |
|------|-----|-----------|-------|---------|
| `dim_date_clean` | `_dq_original` | 2,557 / 2,557 | 100% | ✅ Bình thường — audit column không có giá trị |
| `dim_date_clean` | `_dq_flag` | 2,192 / 2,557 | 85.7% | ✅ Bình thường — chỉ 365 dòng generated có flag |
| `dim_campaign_clean` | `_dq_flag` | 15 / 22 | 68.2% | ✅ Bình thường — chỉ 7 rows có fix |
| `fact_sales_clean` | `_dq_flag` | 675,235 / 675,235 | 100% | ✅ Bình thường — không có row nào được sửa |
| Tất cả bảng | Cột business | 0 | 0% | ✅ Không có null trong cột dữ liệu thực |

> **Kết luận:** Không có missing value trong bất kỳ cột business nào. Các null chỉ xuất hiện ở audit columns `_dq_flag` / `_dq_original`.

### 5.2 Duplicate Records

| Bảng | Loại check | Kết quả | Action đã thực hiện |
|------|-----------|---------|-------------------|
| `dim_date_clean` | PK duplicate | 0 | — |
| `dim_campaign_clean` | PK duplicate | 0 | — |
| `dim_customer_clean` | PK duplicate | 0 | — |
| `dim_product_clean` | PK duplicate | 0 | — |
| `dim_geo_clean` | PK duplicate | 0 | — |
| `fact_sales_clean` | Exact duplicate (all cols) | **133 đã xóa** | Phase 1: xóa bản sao, giữ 1. 675,368 → 675,235 rows. |
| `fact_budget_forecast_clean` | Candidate key duplicate | 0 | — |

### 5.3 Blank PK / FK

| Bảng | Cột FK | Blank/Null | Orphan records |
|------|--------|-----------|----------------|
| `fact_sales_clean` | `ProductID` | 0 | 0 — tất cả ProductID tồn tại trong dim_product |
| `fact_sales_clean` | `Date` | 0 | 0 — sau khi generate 2015 vào dim_date |
| `fact_sales_clean` | `CustomerID` | 0 | 1 CustomerID không có trong dim_customer (282,596 unique trong fact vs 282,597 trong dim — chênh lệch 1) — xem OQ-DC-13 |
| `fact_sales_clean` | `CampaignID` | 0 | 0 — tất cả CampaignID 1–22 tồn tại trong dim_campaign |
| `dim_customer_clean` | `ZipCode` | 0 | 0 — tất cả ZipCode tồn tại trong dim_geo |

### 5.4 Kiểu dữ liệu bất thường

| Bảng | Cột | Vấn đề | Ghi chú |
|------|-----|--------|---------|
| `dim_date_clean` | `Date` | String `YYYY-MM-DD`, chưa phải DATE type | Cần cast khi load vào Power BI |
| `fact_sales_clean` | `Date` | String `YYYY-MM-DD`, chưa phải DATE type | Cần cast khi load vào Power BI |
| `dim_customer_clean` | `ZipCode` | **[Fixed v1.1 — OQ-DC-14]** Đã chuyển sang TEXT với `zfill(5)`. 13,548 ZipCodes có leading zero đã được bảo toàn. Join với dim_geo verified: 0 unmatched. |
| `dim_geo_clean` | `Zip` | **[Fixed v1.1 — OQ-DC-14]** Đã chuyển sang TEXT với `zfill(5)`. 1,921 Zips có leading zero đã được bảo toàn. |
| `dim_customer_clean` | `Email Name` | String phức hợp chứa cả email + tên | Không thể dùng trực tiếp làm display name |

### 5.5 Quy tắc dữ liệu phát hiện được

| # | Quy tắc | Nguồn phát hiện | Xác nhận |
|---|---------|----------------|---------|
| BR-01 | `fact_sales.Units` luôn = 1. Không có multi-unit transaction. | Phân tích thực tế | `[Need Confirmation]` — xem OQ-DC-12 |
| BR-02 | `dim_product.Margin %` = 27.00% cố định cho tất cả 212 sản phẩm. | Tính toán: `(Price-Cost)/Price` | ✅ **Accepted v1.1 — OQ-DC-05** |
| BR-03 | Mỗi customer chỉ có 1 ZipCode (địa chỉ chính, không có lịch sử địa chỉ). | Schema: 1 ZipCode / CustomerID | Accepted |
| BR-04 | `fact_sales` không có cột Revenue — phải tính `Units × Unit Price`. | Schema analysis | Accepted |
| BR-05 | `fact_budget_forecast` không có PK tự nhiên — Candidate Key là `(Type, MonthID, Category, Segment)`. | Verification | Accepted |
| BR-06 | Budget cover 2020+2021; Forecast chỉ cover 2021; Actual chỉ cover 2015–2020. | Date range check | Accepted |
| BR-07 | `dim_campaign` là bảng nhỏ (22 rows) — mỗi row là 1 tổ hợp Channel × Device duy nhất. | Schema | Accepted |
| BR-08 | Tất cả giao dịch trong fact_sales đều có `CampaignID` — không có giao dịch "không rõ kênh". | Null check | Accepted |
| BR-09 | `dim_geo.Country` chỉ có `USA` — dataset thuần US, không có quốc tế. | Unique check | Accepted |
| BR-10 | `dim_product.Manufacturer` chỉ có `VanArsdel` — dataset thuần 1 hãng. | Unique check | ✅ **Accepted v1.1 — OQ-DC-07** · VIS-12 đã đổi visual |

---

## 6. Data Gaps — Đối chiếu với report-spec.md

| Gap ID | Mô tả | Severity | Ảnh hưởng đến Visual | Status |
|--------|-------|---------|----------------------|--------|
| GAP-01 | **Sales data kết thúc 2020-06-30** — không có 2021 Actual. | ~~🔴 CRITICAL~~ | P3 | ✅ **Closed v1.1** — P3 scoped to Budget vs Forecast 2021 only |
| GAP-02 | **dim_product chỉ có 1 Manufacturer (VanArsdel)** — thiếu 4 hãng khác. | ~~🔴 CRITICAL~~ | P2 VIS-12 | ✅ **Closed v1.1** — VIS-12 đổi thành Treemap by Segment |
| GAP-03 | **dim_geo không có Region='South'** — chỉ có East, West, Central. | 🟡 WARNING | P2 VIS-14 | ✅ **Accepted v1.1** — VIS-14 hiển thị 3 regions |
| GAP-04 | **Không có cột Customer Name** — `Email Name` là chuỗi phức hợp. | 🟡 WARNING | P4 VIS-24 | 🔵 Open — cần DAX/PQ expression để extract |
| GAP-05 | **Segment `Rural-Productivity` không có trong Budget/Forecast**. | 🔵 INFO | P3 VIS-18/19 | 🔵 Open — accepted as-is (2 products, negligible revenue) |
| GAP-06 | **Margin % đồng nhất 27%** — không thể phân tích margin khác biệt. | ~~🔴 CRITICAL~~ | P2 VIS-13 | ✅ **Closed v1.1 — OQ-DC-05** — Accepted as-is |
| GAP-07 | **Không có Revenue pre-calculated** trong fact_sales. | 🔵 INFO | Toàn bộ KPI-01 | ✅ Accepted — compute via DAX SUMX |
| GAP-08 | **Năm 2015 thiếu trong Date dim gốc** — đã generate 365 ngày. | 🔵 INFO | P1/P2 | ✅ Resolved trong Phase 1 |
| GAP-09 | **`Device='Paper'`** trong dim_campaign (CampaignID=22). | 🔵 INFO | P4 VIS-21 | 🔵 Open — xem OQ-DC-03 |
| GAP-10 | **Budget overlap với Actual chỉ có H1/2020**. | ~~🟡 WARNING~~ | P3 | ✅ **Closed v1.1** — P3 không dùng Actual |

---

## 7. Open Questions

Các điểm còn mở — cần Business Owner hoặc Data Owner xác nhận trước khi bắt đầu thiết kế Semantic Model.

| OQ ID | Bảng liên quan | Câu hỏi | Priority | Status |
|-------|---------------|---------|---------|--------|
| OQ-DC-01 | `dim_campaign` | `TrafficChannel = 'Affliliate'` (3 rows) — typo của `'Affiliate'`? Sửa ở source hay DAX? | 🟡 HIGH | Open |
| OQ-DC-02 | `dim_campaign` | `Device = 'Deskop'` (CampaignID=7) — typo của `'Desktop'`? | 🟡 HIGH | Open |
| OQ-DC-03 | `dim_campaign` | `Device = 'Paper'` (CampaignID=22) — VIS-21 có nên hiển thị Paper cùng digital devices không? | 🟡 HIGH | Open |
| OQ-DC-04 | `dim_customer` | `Email Name` format phức hợp — xử lý extract tên ở Power Query hay DAX? | 🟡 HIGH | Open |
| ~~OQ-DC-05~~ | `dim_product` | ~~Margin % 27% đồng nhất~~ | ~~🔴 CRITICAL~~ | ✅ **Closed v1.1 — Accepted as-is** |
| OQ-DC-06 | `dim_product` | 88 ProductID gap trong dải 392–691 — sản phẩm ngưng kinh doanh hay lỗi extract? | 🔵 MEDIUM | Open |
| ~~OQ-DC-07~~ | `dim_product` | ~~Chỉ có 1 Manufacturer~~ | ~~🔴 CRITICAL~~ | ✅ **Closed v1.1 — VIS-12 đổi thành Treemap by Segment** |
| OQ-DC-08 | `dim_product` + budget | `Rural-Productivity` không có trong Budget — cố ý hay thiếu? | 🔵 MEDIUM | Open |
| OQ-DC-09 | `dim_geo` | Region chỉ có 3 giá trị (không có South) | ~~🔴 CRITICAL~~ | ✅ **Closed v1.1 — Accepted, VIS-14 cập nhật** |
| OQ-DC-10 | `dim_geo` | `City` embed format — cần split tên thành phố thuần không? | 🔵 MEDIUM | Open |
| OQ-DC-11 | `dim_geo` | 49 States (thiếu 1) — bang nào bị thiếu? | 🔵 MEDIUM | Open |
| OQ-DC-12 | `fact_sales` | `Units = 1` cho 100% rows — business rule hay data truncation? | 🟡 HIGH | Open |
| OQ-DC-13 | `fact_sales` | 1 CustomerID trong fact_sales không có trong dim_customer — xử lý thế nào? | 🔵 MEDIUM | Open |
| ~~OQ-DC-14~~ | `dim_customer` + `dim_geo` | ~~ZipCode INTEGER → TEXT~~ | ~~🟡 HIGH~~ | ✅ **Closed v1.1 — Fixed: TEXT zero-padded, join verified 0 unmatched** |
| ~~OQ-DC-15~~ | `fact_sales` + budget | ~~Sales Actual 2021 thiếu~~ | ~~🔴 CRITICAL~~ | ✅ **Closed v1.1 — P3 scoped to Budget vs Forecast 2021** |

---

## Appendix — Data Volume Summary

| Bảng | Rows | Est. Size (CSV) | Ghi chú |
|------|------|----------------|---------|
| `dim_date_clean` | 2,557 | ~114 KB | 7 năm × 365 ngày |
| `dim_campaign_clean` | 22 | ~1.2 KB | 8 channels × vài devices |
| `dim_customer_clean` | 282,597 | ~36 MB | Large reference table |
| `dim_product_clean` | 212 | ~14 KB | 212 SKUs |
| `dim_geo_clean` | 39,948 | ~2.1 MB | US ZIP codes |
| `fact_sales_clean` | 675,235 | ~19 MB | 5.5 năm giao dịch |
| `fact_budget_forecast_clean` | 324 | ~4.6 KB | 2 năm × 2 types × 9 segments × 12 tháng |
| **TOTAL** | **~1,000,895** | **~57 MB** | Import Mode: phù hợp |

---

*End of dataset-contract.md — Version 1.1*  
*4 Critical OQs đã closed (OQ-DC-05/07/14/15). Còn 10 OQs mở nhưng không block Semantic Modeling. Ready for Phase 3.*
