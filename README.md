# 📊 Phân tích & Dự báo GMV Thời trang TMĐT Việt Nam

> **Báo cáo thực tập tốt nghiệp** — Ứng dụng SQL Server, Python và Power BI để phân tích dữ liệu sản phẩm thời trang Tiki và dự báo GMV 3 tháng tới bằng mô hình LightGBM.

---

## 📸 Dashboard tổng quan

![Power BI Dashboard](screenshots/powerbi_dashboard.png)

![Biểu đồ dự báo](screenshots/forecast.png)

---

## 🎯 Mục tiêu dự án

Dự án trả lời 4 câu hỏi kinh doanh cốt lõi:

1. **Xu hướng GMV** của ngành thời trang Tiki thay đổi như thế nào giai đoạn 2017–2023?
2. **Segment nào** đóng góp GMV lớn nhất và có tiềm năng tăng trưởng cao?
3. **Yếu tố nào** ảnh hưởng nhiều nhất đến GMV (giá, rating, discount, chỉ số vĩ mô GSO)?
4. **Dự báo GMV** 3 tháng tới (12/2024 – 02/2025) là bao nhiêu?

---

## 🗂️ Cấu trúc dự án

```
TikiProject/
├── notebook/
│   └── tiki_analysis.ipynb        # Toàn bộ pipeline Python (43 cells)
├── export/
│   ├── panel_data_full.csv        # Panel Data sau khi JOIN SQL + GSO
│   ├── panel_data_features.csv    # Features sau Feature Engineering
│   ├── Forecast_Results.csv       # Kết quả dự báo 3 tháng (18 dòng)
│   └── Model_Metrics.csv          # Bảng so sánh hiệu năng mô hình
├── powerbi/
│   └── tiki_dashboard_final.pbix  # File Power BI Dashboard
├── screenshots/
│   ├── powerbi_dashboard.png      # Ảnh Dashboard tổng quan
│   └── forecast.png               # Biểu đồ dự báo GMV
├── Dockerfile                     # Đóng gói môi trường Python
├── requirements.txt               # Danh sách thư viện Python
├── .gitignore
└── README.md
```

---

## 🛠️ Công nghệ sử dụng

| Công cụ | Vai trò |
|---|---|
| **SQL Server + SSMS** | Data Warehouse — lưu trữ, làm sạch, tổng hợp dữ liệu |
| **Python (Pandas, Scikit-learn, LightGBM)** | EDA, Feature Engineering, Modeling, Forecasting |
| **Power BI Desktop** | Dashboard tương tác — Actual vs Forecast |
| **Docker** | Đóng gói môi trường Python để tái sử dụng |
| **GitHub** | Quản lý phiên bản và chia sẻ dự án |

---

## 📦 Dataset

| Nguồn | Nội dung | Quy mô |
|---|---|---|
| **Tiki Fashion Dataset** (Kaggle) | 6 file CSV thời trang: Backpacks, Fashion Accessories, Men Bags, Men Shoes, Women Bags, Women Shoes | **41,603 sản phẩm** |
| **GSO — Tổng cục Thống kê VN** | Tổng mức bán lẻ hàng hóa theo năm 2017–2024 | **8 năm × 12 tháng** (nội suy) |

> **Lưu ý về `date_created`:** Cột này là số nguyên = số ngày kể từ `2017-01-01`. Ví dụ: `date_created = 539` → `2018-06-24`. Được chuyển đổi bằng `DATEADD(DAY, date_created, '2017-01-01')` trong SQL.

---

## ⚙️ Pipeline xử lý dữ liệu

```
[6 CSV Tiki + GSO Excel]
        ↓
[SQL Server — Data Ingestion]
  • Import 6 bảng Raw_Tiki_*
  • Tạo bảng Raw_Macro_GSO (96 dòng)
        ↓
[T-SQL — Data Cleaning & Aggregation]
  • UNION ALL 6 bảng → Master_Raw (41,603 dòng)
  • Lọc price > 0, date_created > 0
  • Tính GMV = price × quantity_sold
  • Tách ngày/tháng/năm từ date_created
  • GROUP BY Tháng × Segment → Panel_Data
  • LEFT JOIN GSO → Panel_Data_Full
        ↓
[Python — Feature Engineering]
  • Lag Features: gmv_lag1, gmv_lag2, gmv_lag3
  • Rolling Window: gmv_roll3_mean, gmv_roll3_std
  • Encode tháng: month_sin, month_cos
  • One-hot encoding: seg_Backpacks, seg_Fashion, ...
        ↓
[Python — Modeling]
  • Train: 2017–2021 | Test: 2022+
  • So sánh: Naive Baseline vs Linear Regression vs LightGBM
  • Walk-forward validation
        ↓
[Power BI — Dashboard]
  • Line Chart: Actual GMV vs Forecast GMV
  • Bar Chart: GMV theo Segment
  • KPI Cards + Slicer tương tác
```

---

## 📊 Kết quả chính

### Hiệu năng mô hình

| Mô hình | RMSE | MAE | Xếp hạng |
|---|---|---|---|
| 🥇 **LightGBM** | **144,721,052 VNĐ** | **89,012,703 VNĐ** | **1** |
| Naive Baseline | 304,739,749 VNĐ | 152,931,400 VNĐ | 2 |
| Linear Regression | 1,859,425,000 VNĐ | 564,506,200 VNĐ | 3 |

> **Lưu ý về MAPE:** MAPE bị khuếch đại lên ~1,595% do nhiều tháng có GMV thực tế gần 0 (đặc biệt giai đoạn 2022–2023 khi Tiki thu hẹp mảng thời trang). **RMSE và RMSLE là chỉ số ưu tiên** để đánh giá mô hình này. LightGBM có RMSE thấp hơn Naive Baseline **2.1 lần**.

---

### Dự báo GMV 3 tháng tới

| Tháng | GMV Dự báo | Tăng so với tháng trước |
|---|---|---|
| 12/2024 | **0.34 tỷ VNĐ** | — |
| 01/2025 | **0.74 tỷ VNĐ** | +116% |
| 02/2025 | **1.49 tỷ VNĐ** | +101% |
| **Tổng 3 tháng** | **2.57 tỷ VNĐ** | |

**Top segment dự báo tăng mạnh nhất:**
- 🥇 **WomenBags**: 1.37 tỷ VNĐ (tăng đột biến trong 02/2025 — 0.95 tỷ)
- 🥈 **Backpacks**: 0.84 tỷ VNĐ (tăng đều qua 3 tháng)

---

### Tổng quan dữ liệu thực tế

| Chỉ số | Giá trị |
|---|---|
| Tổng GMV thực tế (2017–2023) | **86.17 tỷ VNĐ** |
| Đỉnh GMV | **2019** (24.16 tỷ/năm) |
| Số segment phân tích | **6 segments** |
| Tổng sản phẩm | **41,603 sản phẩm** |
| Tổng sản phẩm đã bán | **105,550 đơn vị** |
| Giá trung bình | **32,029,603 VNĐ** |

---

## 💡 Business Insight

**1. Xu hướng suy giảm từ 2021:**
GMV đạt đỉnh năm 2019 (24.16 tỷ/năm) và giảm mạnh từ 2021, phản ánh sự cạnh tranh từ Shopee và TikTok Shop. Doanh nghiệp cần đa dạng hóa kênh bán thay vì phụ thuộc hoàn toàn vào Tiki.

**2. Backpacks dẫn đầu lịch sử, WomenBags bứt phá:**
Backpacks là segment có GMV lịch sử cao nhất và ổn định. Tuy nhiên mô hình dự báo WomenBags tăng đột biến trong 02/2025 — đây là segment đáng đầu tư ngân sách marketing trong ngắn hạn.

**3. GMV có quán tính cao:**
Feature Importance cho thấy `gmv_lag1` (GMV tháng trước) là yếu tố ảnh hưởng lớn nhất — xu hướng ngắn hạn quan trọng hơn các yếu tố vĩ mô như chỉ số GSO. Doanh nghiệp nên theo dõi sát kết quả tháng hiện tại để điều chỉnh kế hoạch tháng sau.

**4. Tháng 11–12 là giai đoạn biến động cao:**
Dữ liệu lịch sử cho thấy GMV dao động mạnh trong quý 4 (11/11, Black Friday, Tết). Cần chuẩn bị tồn kho sớm từ tháng 10.

---

## 🚀 Cách chạy lại dự án

### Yêu cầu hệ thống
- Python 3.10+
- SQL Server 2019+ (hoặc SQL Server Express)
- Power BI Desktop (miễn phí)

### Cài đặt môi trường Python

```bash
git clone https://github.com/USERNAME/tiki-fashion-analysis.git
cd tiki-fashion-analysis
pip install -r requirements.txt
```

### Chạy bằng Docker (không cần cài Python thủ công)

```bash
# Build image
docker build -t tiki-analysis .

# Chạy Jupyter Notebook
docker run -p 8888:8888 -v $(pwd)/export:/app/export tiki-analysis

# Truy cập: http://localhost:8888
```

### Thứ tự chạy

```
1. SQL Server: Chạy các script tạo bảng và import dữ liệu
2. Python: Mở notebook/tiki_analysis.ipynb → Run All
3. Power BI: Mở powerbi/tiki_dashboard_final.pbix → Refresh
```

---

## 📁 Mô tả các file output

| File | Mô tả | Số dòng |
|---|---|---|
| `panel_data_full.csv` | Panel Data theo Tháng × Segment sau JOIN GSO | ~100 dòng |
| `panel_data_features.csv` | Panel Data + Lag/Rolling features cho model | ~82 dòng |
| `Forecast_Results.csv` | Dự báo GMV 3 tháng cho 6 segments | 18 dòng |
| `Model_Metrics.csv` | RMSE, MAE, MAPE của mô hình LightGBM | 1 dòng |

---

## 📚 Tài liệu tham khảo

- Hyndman, R.J. & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts. [otexts.com/fpp3](https://otexts.com/fpp3)
- Ke, G. et al. (2017). *LightGBM: A Highly Efficient Gradient Boosting Decision Tree*. NeurIPS.
- Kimball, R. & Ross, M. (2013). *The Data Warehouse Toolkit* (3rd ed.). Wiley.
- VECOM (2023). *Báo cáo Thương mại Điện tử Việt Nam 2023*. Bộ Công Thương.
- Tổng cục Thống kê Việt Nam (2024). *Tổng mức bán lẻ hàng hóa 2017–2024*. [gso.gov.vn](https://gso.gov.vn)

---

## 👤 Tác giả

> Sinh viên năm cuối — Báo cáo thực tập tốt nghiệp  
> Chuyên ngành: Khoa học Máy tính / Công nghệ Thông tin  

---

*Dự án được thực hiện trong khuôn khổ thực tập tốt nghiệp. Dữ liệu Tiki Fashion được thu thập từ Kaggle phục vụ mục đích học thuật.*
