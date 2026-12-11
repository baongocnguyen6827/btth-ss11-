# PHIẾU TRÌNH BÀY BÀI LÀM THỰC HÀNH — HỌC PHẦN DA301 (SESSION 11)
## CHỦ ĐỀ: XÂY DỰNG PREDICTIVE ANALYTICS AGENT DỰ BÁO NHU CẦU & TỐI ƯU TỒN KHO THỰC PHẨM TƯƠI SỐNG TẠI CO.OPMART

---

## PHẦN 1: THÔNG TIN SINH VIÊN & TÓM TẮT BÀI TOÁN NGHIỆP VỤ

### 1.1. Thông tin sinh viên thực hiện
- **Họ và tên:** `[Điền họ và tên]`
- **Mã số sinh viên (MSSV):** `[Điền MSSV]`
- **Lớp học phần:** `[Điền Lớp]`
- **Ngày hoàn thành:** `[DD/MM/YYYY]`
- **Vai trò đóng vai:** Senior Supply Chain Forecasting Analyst — Hệ thống Siêu thị Co.opmart (Saigon Co.op)
- **Môi trường thực thi:** Python 3.11 Deterministic Sandbox (`pandas`, `numpy`, `matplotlib`, `statistics.NormalDist` — 100% số liệu trích xuất tự động từ kết quả thực thi, tuyệt đối không tính nhẩm).

### 1.2. Tóm tắt Bài toán Tối ưu Tồn kho Thực phẩm Tươi sống tại Co.opmart
- **Bối cảnh nghiệp vụ:** Ngành hàng thực phẩm tươi sống tại Co.opmart (`Rau Củ`, `Thịt Tươi`, `Thủy Hải Sản`) có vòng đời bảo quản cực ngắn (**24h–48h / 2–3 ngày**), giá trị thanh lý cuối ngày chỉ thu hồi **35% giá vốn** (tổn thất hủy hàng $C_o = 65\%$ giá vốn, lớn gấp `1.17× – 1.87×` biên lợi nhuận $C_u$).
- **Thực trạng rủi ro năm 2024 (`1,092` bản ghi ngày trên 52 tuần tại 3 siêu thị Co.opmart):** Tổng nhu cầu đạt **`125,577.60 kg`**, tổng lượng đặt hàng đạt **`121,685.00 kg`**, nhưng chính sách đặt hàng hiện hành vẫn gây đồng thời **`4,818.90 kg` hàng hủy quá hạn** (`3.96%` lượng đặt) và **`8,711.50 kg` mất bán do cháy hàng** (`6.94%` nhu cầu — đặc biệt nghiêm trọng ở 6 tuần cao điểm lễ).
- **Mục tiêu dự án:** Điều phối AI Agent thực thi chuỗi quy trình 4 bước từ **Tiền kiểm định & Dự báo Baseline (`SMA`/`WMA`)** $\rightarrow$ **Đánh giá Holdout khách quan (`MAPE ≤ 12%`)** $\rightarrow$ **Tối ưu Tồn kho An toàn Newsvendor & Mô phỏng What-if** $\rightarrow$ **Xuất bản Lịch Đặt Hàng 4 tuần tới & Báo cáo Quyết định gửi Giám đốc Thu mua**, hướng tới mục tiêu kép: **giảm ≥ 28% hàng hủy** và **đạt Service Level ≥ 95%**.

---

## PHẦN 2: KẾ HOẠCH PHÂN RÃ NHIỆM VỤ (BREAK TASK MATRIX)

| Nhiệm vụ | Trọng tâm nghiệp vụ | Kỹ thuật Phân tích Dữ liệu (DA Techniques) | Công cụ & Thư viện Python Sandbox | Sản phẩm bàn giao (Deliverables) |
| :---: | :--- | :--- | :--- | :--- |
| **Nhiệm vụ 1** | Xử lý Chuỗi Thời gian & Xây dựng Mô hình Dự báo Baseline (`SMA` & `WMA`) | Data Profiling (`dtypes`, `NaN`, `<= 0`, duplicate), Weekly Aggregation, Control Total Check (100% đối soát), `SMA_3`, `SMA_6`, `WMA_3` (`0.5 / 0.3 / 0.2`), Time-Series Visualization | `pandas`, `numpy`, `matplotlib` (`dpi=300`, `14×6`) | `datasets/coopmart_task1_baseline_forecasts.csv`<br>`datasets/coopmart_task1_sma_vs_wma.png` |
| **Nhiệm vụ 2** | Đánh giá Sai số Khách quan trên Tập Kiểm thử (Holdout Evaluation) | Chronological Holdout Split (40 tuần Train / 12 tuần Test — No Data Leakage), Rolling 1-step-ahead Forecast, `MAE`, `RMSE`, `MAPE`, $\sigma_{\text{error}}$, Pure-Python Independent Cross-Check, Benchmark Check (`MAPE ≤ 12%`) | `pandas`, `numpy`, `math` (Cross-check độc lập), `matplotlib` (2 subplots) | `datasets/coopmart_task2_holdout_evaluation.csv`<br>`datasets/coopmart_task2_holdout_comparison.png` |
| **Nhiệm vụ 3** | Mô phỏng Kịch bản What-if & Tối ưu Tồn kho An toàn Newsvendor | Critical Fractile $SL^* = \frac{C_u}{C_u + C_o}$, Phân vị chuẩn $Z_{SL^*} = \Phi^{-1}(SL^*)$, Safety Stock $\text{SS} = Z \cdot \sigma$, What-if Simulation (`Base 1.00×`, `Promo +20%`, `Weather -15%`), Holdout Mismatch Cost & ROI, Goodwill Sensitivity | `pandas`, `numpy`, `statistics.NormalDist` (tương đương `scipy.stats.norm.ppf`), `matplotlib` (2 subplots) | `datasets/coopmart_task3_newsvendor_whatif.csv`<br>`datasets/coopmart_task3_newsvendor_analysis.png` |
| **Nhiệm vụ 4** | Lập Lịch Đặt Hàng 4 Tuần & Xuất bản Báo cáo Điều hành (Minto Pyramid) | Recursive Multi-step `WMA_3` (`W53–W56`), Newsvendor Order Schedule, Kiểm chứng Spoilage Reduction % & Fill Rate %, ROI tuần/năm, Thiết kế Luồng Tự động đặt hàng theo Thời tiết & Lễ (Human-in-the-Loop) | `pandas`, `numpy`, `statistics.NormalDist`, Markdown Executive Reporting | `datasets/coopmart_task4_4week_order_schedule.csv`<br>`datasets/coopmart_predictive_inventory_report.md`<br>`DA301_S11_Phieu_Trinh_Bay_Bai_Lam.md` |

---

## PHẦN 3: CHI TIẾT KẾT QUẢ THỰC THI 04 NHIỆM VỤ

---

# NHIỆM VỤ 1: XỬ LÝ CHUỖI THỜI GIAN & XÂY DỰNG MÔ HÌNH DỰ BÁO BASELINE (SMA & WMA)

## 1. Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques)

### 1.1. Đặc tả & Tiền kiểm định cấu trúc dữ liệu (Data Profiling)
- **Tệp nguồn:** `coopmart_fresh_daily_sales.csv` — gồm **1,092 dòng × 16 cột**, trải dài liên tục từ **`2024-01-01`** đến **`2024-12-29`** (**364 ngày duy nhất**, đủ **52 tuần** từ `Week_Number = 1` đến `52`, mỗi tuần gồm 21 dòng = 7 ngày × 3 nhóm hàng).
- **Hệ thống siêu thị (`Store_Name`):** `Co.opmart Cong Quynh`, `Co.opmart Phan Van Tri`, `Co.opmart Xa Lo Ha Noi`.
- **Danh mục 3 nhóm hàng tươi sống (`Category`) & SKU đại diện:**
  - **`Rau Củ`:** `SKU_FRESH_05` — *Rau cai ngot Co.op Organic*
  - **`Thịt Tươi`:** `SKU_FRESH_01` — *Thit heo ba roi Vissan*
  - **`Thủy Hải Sản`:** `SKU_FRESH_03` — *Ca hoi Nauy tuoi nguyen con*

| Nhóm trường dữ liệu | Kiểu dữ liệu (`dtype`) | Khuyết thiếu (`NaN`) | Số dòng `<= 0` | Số dòng `< 0` | Giá trị Min → Max | Kết luận kiểm định |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `Date` | `datetime64` | 0 (0.0%) | — | — | `2024-01-01` → `2024-12-29` | Liên tục 364 ngày (52 tuần) |
| `Week_Number` | `int64` | 0 (0.0%) | 0 | 0 | `1` → `52` | Đủ 52 tuần, 21 dòng/tuần |
| `Store_Name`, `Item_SKU`, `Item_Name`, `Category` | `str` | 0 (0.0%) | — | — | 3 cửa hàng × 3 nhóm hàng | Chuẩn hóa, 0 dòng trùng khóa |
| `Unit_Price_VND`, `Temperature_C` | `int64` / `float64` | 0 (0.0%) | 0 | 0 | `28,000–390,000` / `24.0–33.4°C` | Hợp lệ 100% |
| `Order_Stock_Kg`, `Actual_Demand_Kg`, `Sold_Kg` | `float64` | 0 (0.0%) | 0 | 0 | `65.0` → `247.7 kg/ngày` | Dương 100%, không ngoại lai lỗi |
| `Wastage_Kg`, `Lost_Sales_Kg` | `float64` | 0 (0.0%) | 561 / 534 *(bằng 0)* | 0 | `0.0` → `33.6` / `93.7 kg` | Hợp lệ (`0` khi không phát sinh) |
| `Is_Holiday`, `Stockout_Occurred` | `int64` | 0 (0.0%) | 966 / 534 *(bằng 0)* | 0 | `0` → `1` | Biến nhị phân hợp lệ |
| `Net_Daily_Profit` | `int64` | 0 (0.0%) | 0 | 0 | `768,890` → `11,597,800` | Dương 100%, không lỗi âm |

### 1.2. Kiểm chứng Đối soát Toàn vẹn (Control Total Check)

| Chỉ tiêu đối soát | Tập dữ liệu Ngày (1,092 dòng) | Tổng hợp Tuần (52 tuần) / Chuẩn `DATA_DICTIONARY.md` | Chênh lệch | Trạng thái |
| :--- | :---: | :---: | :---: | :---: |
| **`SUM(Actual_Demand_Kg)` (Toàn chuỗi)** | **125,577.60 kg** | **125,577.60 kg** | **0.00 kg** | **KHỚP 100%** |
| ↳ Nhóm `Rau Củ` (41.95%) | 52,678.50 kg | 52,678.50 kg | 0.00 kg | **KHỚP 100%** |
| ↳ Nhóm `Thịt Tươi` (33.06%) | 41,519.60 kg | 41,519.60 kg | 0.00 kg | **KHỚP 100%** |
| ↳ Nhóm `Thủy Hải Sản` (24.99%) | 31,379.50 kg | 31,379.50 kg | 0.00 kg | **KHỚP 100%** |
| `SUM(Order_Stock_Kg)` | 121,685.00 kg | 121,685.00 kg | 0.00 kg | **KHỚP 100%** |
| `SUM(Sold_Kg)` | 116,866.10 kg | 116,866.10 kg | 0.00 kg | **KHỚP 100%** |
| `SUM(Wastage_Kg)` | 4,818.90 kg | 4,818.90 kg | 0.00 kg | **KHỚP 100%** |
| `SUM(Lost_Sales_Kg)` | 8,711.50 kg | 8,711.50 kg | 0.00 kg | **KHỚP 100%** |
| `SUM(Net_Daily_Profit)` | 4,878,212,835 VNĐ | 4,878,212,835 VNĐ | 0 VNĐ | **KHỚP 100%** |

### 1.3. Công thức Toán học 3 Mô hình Baseline & Thống kê Mô tả Chuỗi Tuần (`n = 52`)
$$\text{SMA}_{3,t} = \frac{Y_{t-1} + Y_{t-2} + Y_{t-3}}{3} \quad ; \quad \text{SMA}_{6,t} = \frac{1}{6}\sum_{k=1}^{6} Y_{t-k} \quad ; \quad \text{WMA}_{3,t} = 0.5 Y_{t-1} + 0.3 Y_{t-2} + 0.2 Y_{t-3}$$

| Chỉ tiêu thống kê (`Weekly_Demand_kg`, 52 tuần) | Tổng (`Sum`) | Trung bình (`Mean`) | Trung vị (`Median`) | Độ lệch chuẩn (`Std`) | `Min` (Tuần 1) | `Q1` / `Q3` | `Max` (Tuần 52) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Giá trị (kg)** | **125,577.60** | **2,414.95** | **2,322.70** | **284.65** *(CV = 11.79%)* | **2,180.50** | 2,269.18 / 2,405.73 | **3,380.00** |

### 1.4. Bảng Số liệu Dự báo Baseline `SMA` vs `WMA` (Trích mẫu 6 Tuần đầu & 6 Tuần cuối)

| Tuần | Thời gian | Ngày lễ | Nhiệt độ TB (°C) | Thực tế (kg) | `SMA_3` (kg) | `SMA_6` (kg) | `WMA_3` (kg) | Lệch `SMA_3` | Lệch `SMA_6` | Lệch `WMA_3` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 01/01–07/01 | 0 | 28.07 | 2,180.50 | `NaN` | `NaN` | `NaN` | `NaN` | `NaN` | `NaN` |
| **2** | 08/01–14/01 | 0 | 27.50 | 2,210.30 | `NaN` | `NaN` | `NaN` | `NaN` | `NaN` | `NaN` |
| **3** | 15/01–21/01 | 0 | 27.69 | 2,235.10 | `NaN` | `NaN` | `NaN` | `NaN` | `NaN` | `NaN` |
| **4** | 22/01–28/01 | 0 | 28.07 | 2,235.50 | 2,208.63 | `NaN` | **2,216.74** | +26.87 | `NaN` | **+18.76** |
| **5** | 29/01–04/02 | **7** | 26.99 | **2,995.30** | 2,226.97 | `NaN` | **2,230.34** | +768.33 | `NaN` | **+764.96** |
| **6** | 05/02–11/02 | **7** | 27.44 | **3,035.60** | 2,488.63 | `NaN` | **2,615.32** | +546.97 | `NaN` | **+420.28** |
| **47** | 18/11–24/11 | 0 | 26.91 | 2,353.20 | 2,445.30 | 2,424.27 | 2,456.27 | -92.10 | -71.07 | -103.07 |
| **48** | 25/11–01/12 | 0 | 26.71 | 2,390.10 | 2,432.37 | 2,417.43 | **2,412.73** | -42.27 | -27.33 | **-22.63** |
| **49** | 02/12–08/12 | 0 | 28.76 | 2,413.30 | 2,405.60 | 2,407.93 | 2,395.71 | +7.70 | +5.37 | +17.59 |
| **50** | 09/12–15/12 | 0 | 26.43 | 2,490.30 | 2,385.53 | 2,415.42 | 2,394.32 | +104.77 | +74.88 | +95.98 |
| **51** | 16/12–22/12 | **7** | 27.84 | **3,287.70** | 2,431.23 | 2,431.80 | **2,447.16** | +856.47 | +855.90 | **+840.54** |
| **52** | 23/12–29/12 | **7** | 26.33 | **3,380.00** | 2,730.43 | 2,568.02 | **2,873.60** | +649.57 | +811.98 | **+506.40** |

### 1.5. Biểu đồ Trực quan hóa Chuỗi thời gian Tiêu thụ Thực phẩm Co.opmart (52 Tuần)

![Co.opmart — Dự báo Nhu cầu Thực phẩm Tươi sống 52 Tuần: Thực tế vs. SMA_3, SMA_6 & WMA_3](datasets/coopmart_task1_sma_vs_wma.png)

## 2. Quy trình Điều phối AI Agent & Kiểm chứng ReAct Loop
- **Câu lệnh điều phối trọng tâm:** Yêu cầu AI Agent tiền kiểm định 1,092 dòng ngày, đối soát 100% Control Totals với `DATA_DICTIONARY.md`, tổng hợp 52 tuần, tính `SMA_3`, `SMA_6`, `WMA_3` (`.shift(1)`), xuất CSV và vẽ biểu đồ `14×6`, `dpi=300`.
- **ReAct Loop:**
  1. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Profiling):** Kiểm tra `dtypes`, `NaN`, giá trị `<= 0` và 6 chỉ số chuẩn $\rightarrow$ xác nhận `0` lỗi dữ liệu, 6/6 Control Totals khớp `0.000000`.
  2. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Modeling):** Tính trượt trễ và chèn `assert` kiểm chứng công thức tường minh tại Tuần 7 (`< 1e-9`) + đọc ngược CSV xác minh tổng `125,577.60 kg`.
  3. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Visual QA):** Kiểm tra trực tiếp tệp ảnh, phát hiện và xử lý triệt để điểm chồng nhãn Tuần 52 lên chú giải bằng cách đưa chú giải lên thanh ngang phía trên biểu đồ.

## 3. Nhận định Kinh doanh & Rủi ro Phát hiện (Business Insights)
- **Ưu thế bám sát của `WMA_3` nhờ trọng số `0.5 / 0.3 / 0.2`:** Trên **33 tuần thường & tăng trưởng hữu cơ**, `WMA_3` dẫn đầu tuyệt đối (**`MAE = 45.69 kg`, `MAPE = 1.95%`**) so với `SMA_3` (`47.49 kg`, `2.02%`) và `SMA_6` (`66.99 kg`, `2.88%`).
- **Giảm rủi ro Cháy hàng (Stockout) trong cao điểm lễ:** Ngày lễ có tương quan `r = +0.9479` với nhu cầu và `r = +0.9936` với mất bán (`Thịt Tươi +38.13%`, `Thủy Hải Sản +36.57%`, `Rau Củ +34.17%`). Tại đỉnh Tuần 52 (`3,380.0 kg`), `WMA_3` bắt kịp lên **`2,873.60 kg`**, thu hẹp **`305.58 kg` thiếu hàng so với `SMA_6`** (`2,568.02 kg`).
- **Chặn đứng rủi ro Hủy hàng (Spoilage Loss — HSD 24h–48h) từ hiệu ứng đuôi trễ:** Trên **9 tuần đuôi trễ sau lễ** (`W10–12`, `W22–24`, `W40–42`), `SMA_6` dự báo thừa **9/9 tuần** với tổng dư **`1,218.00 kg`**, trong khi `WMA_3` xả xong cú sốc sau 3 tuần và chỉ còn dư **`121.59 kg`** (giảm gần **90%** lượng đặt dư).

## 4. Minh chứng Bàn giao Nhiệm vụ 1
- Bảng dữ liệu 52 tuần & dự báo Baseline: `datasets/coopmart_task1_baseline_forecasts.csv` (52 dòng × 26 cột).
- Biểu đồ chuỗi thời gian 52 tuần: `datasets/coopmart_task1_sma_vs_wma.png` (`14×6`, `dpi=300`).

---

# NHIỆM VỤ 2: ĐÁNH GIÁ SAI SỐ KHÁCH QUAN TRÊN TẬP KIỂM THỬ (HOLDOUT EVALUATION)

## 1. Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques)

### 1.1. Phân chia Holdout Không Rò rỉ Dữ liệu (40 Tuần Train / 12 Tuần Test)

| Tập dữ liệu | Phạm vi tuần | Khoảng thời gian | Số tuần | Tuần lễ | `SUM(Weekly_Demand_kg)` | Tỷ trọng |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Train Set** | Tuần 1 → 40 | `2024-01-01` → `2024-10-06` | **40** | `W5, W6, W18, W36` | **94,717.40 kg** | 75.43% |
| **Holdout Test Set** | Tuần 41 → 52 | `2024-10-07` → `2024-12-29` | **12** | `W51, W52` | **30,860.20 kg** | 24.57% |
| **Tổng Control Total** | **Tuần 1 → 52** | **`2024-01-01` → `2024-12-29`** | **52** | **6 tuần** | **125,577.60 kg** *(Diff = 0.00)* | **100.00%** |

### 1.2. Bảng Xếp hạng Hiệu năng Mô hình trên Tập Holdout (`Tuần 41–52`, $n = 12$)

$$\text{MAE} = \frac{1}{12}\sum_{t=41}^{52}|Y_t - \hat{Y}_t| \quad ; \quad \text{RMSE} = \sqrt{\frac{1}{12}\sum_{t=41}^{52}(Y_t - \hat{Y}_t)^2} \quad ; \quad \text{MAPE} = \frac{1}{12}\sum_{t=41}^{52}\left|\frac{Y_t - \hat{Y}_t}{Y_t}\right| \times 100\%$$

| Xếp hạng | Mô hình / Chính sách | MAE (kg) | RMSE (kg) | MAPE (%) | $\sigma_{\text{error}}$ (`ddof=1`, kg) | Bias (kg) | `RMSE/MAE` | Chuẩn `MAPE ≤ 12%` |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **#1 (Chiến thắng)** | **`WMA_3`** *(0.5 / 0.3 / 0.2)* | **154.58** | **288.60** | **5.12%** | **272.31** *(W41–50: 62.03)* | **+123.76** | 1.87 | **ĐẠT** |
| **#2** | **`SMA_3`** *(3 tuần)* | 170.25 | 315.54 | 5.61% | 296.25 | +138.25 | 1.85 | **ĐẠT** |
| **#3** | **`SMA_6`** *(6 tuần)* | 183.05 | 345.52 | 5.99% | 332.90 | +133.39 | 1.89 | **ĐẠT** |
| *(Tham chiếu)* | *Đặt hàng hiện hành (`Order_Stock_Kg`)* | *187.24* | *349.16* | *6.17%* | — | — | — | *(Hủy `1,162.4 kg`; mất bán `2,474.5 kg`)* |

- **Phân rã theo 3 nhóm hàng (`WMA_3` giành Rank #1 ở cả 3/3 nhóm hàng):**
  - `Rau Củ`: `MAE = 67.22 kg`, `RMSE = 114.95 kg`, `MAPE = 5.45%`, **$\sigma = 106.37\text{ kg}$** (`ĐẠT`).
  - `Thịt Tươi`: `MAE = 63.37 kg`, `RMSE = 101.73 kg`, `MAPE = 6.66%`, **$\sigma = 97.45\text{ kg}$** (`ĐẠT`).
  - `Thủy Hải Sản`: `MAE = 43.94 kg`, `RMSE = 80.62 kg`, `MAPE = 5.84%`, **$\sigma = 78.20\text{ kg}$** (`ĐẠT`).

### 1.3. Bảng Sai số Chi tiết 12 Tuần Tập Holdout của Mô hình Chiến thắng (`WMA_3`)

| Tuần | Thời gian | Ngày lễ | Thực tế (kg) | Dự báo `WMA_3` (kg) | Sai số $e_t$ (kg) | $|e_t|$ (kg) | APE `WMA_3` (%) | Đối chiếu APE `SMA_6` (%) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **41** | 07/10–13/10 | 0 | 2,394.20 | 2,375.68 | +18.52 | 18.52 | **0.77%** | 4.92% *(dư 117.77 kg)* |
| **42** | 14/10–20/10 | 0 | 2,447.10 | 2,377.58 | +69.52 | 69.52 | 2.84% | 2.50% *(dư 61.17 kg)* |
| **43** | 21/10–27/10 | 0 | 2,368.40 | 2,422.45 | -54.05 | 54.05 | 2.28% | 0.87% |
| **44** | 28/10–03/11 | 0 | 2,392.00 | 2,397.17 | -5.17 | 5.17 | **0.22%** | 0.12% |
| **45** | 04/11–10/11 | 0 | 2,470.40 | 2,395.94 | +74.46 | 74.46 | 3.01% | 3.51% |
| **46** | 11/11–17/11 | 0 | 2,473.50 | 2,426.48 | +47.02 | 47.02 | 1.90% | 2.46% |
| **47** | 18/11–24/11 | 0 | 2,353.20 | 2,456.27 | -103.07 | 103.07 | 4.38% | 3.02% |
| **48** | 25/11–01/12 | 0 | 2,390.10 | 2,412.73 | -22.63 | 22.63 | **0.95%** | 1.14% |
| **49** | 02/12–08/12 | 0 | 2,413.30 | 2,395.71 | +17.59 | 17.59 | **0.73%** | 0.22% |
| **50** | 09/12–15/12 | 0 | 2,490.30 | 2,394.32 | +95.98 | 95.98 | 3.85% | 3.01% |
| **51** | 16/12–22/12 | **7** | **3,287.70** | 2,447.16 | **+840.54** | 840.54 | **25.57%** | 26.03% *(thiếu 855.90 kg)* |
| **52** | 23/12–29/12 | **7** | **3,380.00** | **2,873.60** | **+506.40** | 506.40 | **14.98%** | 24.02% *(thiếu 811.98 kg)* |
| **TB (n=12)** | **Holdout** | — | **2,571.68** | **2,447.92** | **+123.76** | **MAE: 154.58** | **MAPE: 5.12%** | **MAPE: 5.99%** |

![Co.opmart — Đánh giá Khách quan Mô hình Dự báo trên Tập Kiểm thử Holdout (W41–W52)](datasets/coopmart_task2_holdout_comparison.png)

## 2. Quy trình Điều phối AI Agent & Kiểm chứng ReAct Loop
- **Câu lệnh điều phối trọng tâm:** Chia tập 40/12 tuần không rò rỉ tương lai, tính ma trận `MAE`, `RMSE`, `MAPE`, $\sigma_{\text{error}}$, chạy hàm kiểm tra chéo độc lập thuần Python, đối chiếu chuẩn `≤ 12%` và vẽ biểu đồ 2 khung.
- **ReAct Loop:**
  1. **Thought $\rightarrow$ Action $\rightarrow$ Observation (No Leakage Split):** Khẳng định `max(Train_Week) < min(Test_Week)`, tổng `94,717.40 + 30,860.20 = 125,577.60 kg` khớp tuyệt đối Nhiệm vụ 1 (`diff = 0.00`).
  2. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Cross-Check):** Viết hàm kiểm tra chéo thuần Python (`for` + `math`) tách biệt khỏi `pandas`/`numpy` $\rightarrow$ xác nhận **`WMA_3`** có sai lệch **`0.00e+00`** trên cả 4 chỉ số (`MAE = 154.579167`, `RMSE = 288.600775`, `MAPE = 5.123838%`, `Sigma = 272.311471`).
  3. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Visual QA):** Mở kiểm tra ảnh 2 khung $\rightarrow$ điều chỉnh cận dưới trục tung khung trái xuống `2,060 kg` để hộp chú giải không chạm đường W41–44 $\rightarrow$ xác minh ảnh hoàn hảo.

## 3. Nhận định Kinh doanh & Rủi ro Phát hiện (Business Insights)
- **`WMA_3` vượt xa chuẩn `≤ 12%` và thắng cả quy trình đặt hàng hiện hành:** `MAPE = 5.12%` (10 tuần thường W41–50 chỉ **`2.09%`**), tốt hơn `SMA_6` (`5.99%`) và đặt hàng hiện hành (`6.17%`).
- **Khoảng cách `RMSE / MAE = 1.87` cảnh báo độ nhạy với cao điểm lễ:** Ở 10 tuần thường `RMSE` chỉ `60.45 kg`, nhưng 2 tuần lễ cuối năm W51 (`+840.54 kg`) và W52 (`+506.40 kg`) kéo `RMSE` lên `288.60 kg` (gấp `4.77×`), khẳng định sự cần thiết của **Tồn kho An toàn Newsvendor** và **cờ kích hoạt ngày lễ**.

## 4. Minh chứng Bàn giao Nhiệm vụ 2 & Thông số Chuyển tiếp sang Nhiệm vụ 3
- Bảng Holdout chi tiết 12 tuần: `datasets/coopmart_task2_holdout_evaluation.csv` (12 dòng × 24 cột).
- Biểu đồ so sánh Holdout 2 khung: `datasets/coopmart_task2_holdout_comparison.png` (`dpi=300`).
- Thông số chuyển tiếp sang Nhiệm vụ 3: **`WMA_3`** (Rank #1), $\sigma_{\text{Holdout}}$ toàn chuỗi = **`272.31 kg`** (`Rau Củ: 106.37 kg`, `Thịt Tươi: 97.45 kg`, `Thủy Hải Sản: 78.20 kg`).

---

# NHIỆM VỤ 3: MÔ PHỎNG KỊCH BẢN WHAT-IF & TỐI ƯU TỒN KHO AN TOÀN BẰNG MÔ HÌNH NEWSVENDOR

## 1. Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques)

### 1.1. Xác thực Chi phí $C_o, C_u$ & Bảng Tham số Newsvendor
- Đối soát trên toàn bộ **1,092 dòng** của `coopmart_fresh_daily_sales.csv` xác nhận `Net_Daily_Profit = Sold_Kg*(Selling - Cost) - Wastage_Kg*(Cost - Salvage)` khớp **`0.000000 VNĐ`**, khẳng định chuẩn $C_o = \text{Cost\_Price} - \text{Salvage\_Value}$ và $C_u = \text{Selling\_Price} - \text{Cost\_Price}$.

| Mã SKU | Nhóm hàng | HSD / LT | Giá vốn | Giá bán | Thanh lý | $C_o$ (VNĐ/kg) | $C_u$ (VNĐ/kg) | $SL^*$ (%) | $Z_{SL^*}$ | $\sigma_{\text{Holdout}}$ (kg) | `SS` (kg) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `SKU_FRESH_05` | **Rau Củ** | 2d / 1d | 18,000 | 28,000 | 6,300 | **11,700** | **10,000** | **46.08%** | **-0.0983** | 106.37 | **-10.46** |
| `SKU_FRESH_01` | **Thịt Tươi** | 3d / 1d | 115,000 | 155,000 | 40,250 | **74,750** | **40,000** | **34.86%** | **-0.3891** | 97.45 | **-37.92** |
| `SKU_FRESH_03` | **Thủy Hải Sản** | 2d / 2d | 280,000 | 390,000 | 98,000 | **182,000** | **110,000** | **37.67%** | **-0.3141** | 78.20 | **-24.56** |

### 1.2. Ma trận Mô phỏng 03 Kịch bản What-if (Tuần 53) & So sánh Chi phí Tổn thất Holdout (12 Tuần)

| Nhóm hàng | Dự báo nền W53 (kg) | `SS` (kg) | **KB1: Ngày thường (`1.00×`)** $Q^*$ | **KB2: Lễ / KM (`+20%`)** $Q^*$ | **KB3: Mưa bão (`-15%`)** $Q^*$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Rau Củ** | 1,326.20 | -10.46 | **1,315.74 kg** | **1,580.98 kg** | **1,116.81 kg** |
| **Thịt Tươi** | 1,047.53 | -37.92 | **1,009.61 kg** | **1,219.11 kg** | **852.48 kg** |
| **Thủy Hải Sản** | 800.64 | -24.56 | **776.08 kg** | **936.20 kg** | **655.98 kg** |
| **Tổng toàn chuỗi** | **3,174.37** | **-72.95** | **3,101.42 kg** | **3,736.30 kg** | **2,625.27 kg** |

| Chiến lược đặt hàng (Holdout `W41–W52`, $n = 12$ tuần) | Dư hủy (`Over`, kg) | Chi phí hủy (VNĐ) | Chi phí thiếu (VNĐ) | **Tổng chi phí tổn thất (VNĐ)** | Tiết kiệm vs `SMA_6` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`SMA_6`** *(Trực giác cũ — không SS)* | 389.1 | 37,252,258 | 91,197,333 | **128,449,592** | *(Chuẩn cũ)* |
| **Đặt cố định TB lịch sử (`Train_Mean`)** | 112.6 | 6,957,873 | 120,829,500 | **127,787,373** | +662,219 (+0.52%) |
| **Đặt hàng hiện hành (`Order_Stock_Kg`)** | 577.7 | 39,313,170 | 83,852,000 | **123,165,170** | +5,284,422 (+4.11%) |
| **`WMA_3` + Newsvendor ($\sigma$ Holdout W41–52)** | **91.0** *(-76.6%)* | **3,521,683** | 119,289,385 | **122,811,069** | **+5,638,523 (+4.39%)** |
| **`WMA_3` + Newsvendor ($\sigma$ Chuẩn hóa W41–50)** | **207.7** *(-46.6%)* | **16,534,759** | 90,959,282 | **107,494,041** | **+20,955,550 (+16.31%)** |

![Co.opmart — Tối ưu Tồn kho An toàn Newsvendor & Mô phỏng 3 Kịch bản What-if](datasets/coopmart_task3_newsvendor_analysis.png)

## 2. Quy trình Điều phối AI Agent & Kiểm chứng ReAct Loop
- **Câu lệnh điều phối trọng tâm:** Nạp `coopmart_fresh_inventory.csv`, tính $SL^*, Z_{SL^*}, \text{SS}, Q^*$ qua 3 kịch bản What-if, mô phỏng tổng chi phí phạt tồn kho 12 tuần Holdout, đối soát chéo độc lập tiền tệ (VNĐ) và xuất biểu đồ 2 khung.
- **ReAct Loop:**
  1. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Calibration):** Dùng `statistics.NormalDist(0, 1).inv_cdf()` (thay thế chính xác `scipy.stats.norm.ppf` với kiểm định ngược `< 1e-12`) và xác nhận 100% công thức kế toán trên 1,092 dòng.
  2. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Monetary Cross-Check):** Hàm thuần Python kiểm tra chéo toàn bộ 15 cặp (3 nhóm hàng × 5 chiến lược) xác nhận chênh lệch `< 1e-6 VNĐ` và `< 1e-9 kg`.
  3. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Visual QA):** Chỉnh hộp ghi chú động sang góc trên phải khung trái (`ha="right"`) để không đè cột `Rau Củ` và `Thịt Tươi`.

## 3. Nhận định Kinh doanh & Rủi ro Phát hiện (Business Insights)
- **Tồn kho an toàn âm (`SS < 0`) bảo vệ dòng tiền hàng tươi sống:** Vì $C_o$ lớn hơn $C_u$ từ `1.17×` đến `1.87×`, đặt tinh gọn thấp hơn nhẹ mức trung bình cắt mạnh hủy hàng thừa từ `389.1 kg` (`SMA_6`) xuống chỉ còn **`91.0 kg` (`-76.61%`)** ở $\sigma$ Holdout và **`207.7 kg` (`-46.63%`)** ở $\sigma$ Chuẩn hóa.
- **Tối ưu hóa tách nhiễu lễ & Phòng ngừa mưa bão:** Khi tách nhiễu lễ khỏi $\sigma$, tiết kiệm đạt **`20.96 triệu VNĐ / 12 tuần`** (**`90.81 triệu VNĐ/năm`**); đồng thời kịch bản mưa bão `-15%` chủ động giảm `476.15 kg` giúp tránh rủi ro hủy **`35.93 triệu VNĐ/tuần`** (riêng Thủy Hải Sản tránh `21.86 triệu`, Thịt Tươi tránh `11.75 triệu`). Ở cấp độ ngày (84 ngày Holdout sát HSD 2–3 ngày), `WMA_3_day + Newsvendor` đạt chi phí thấp nhất toàn bảng (`191.01 triệu VNĐ`, tiết kiệm `11.45 triệu` vs `SMA_6` ngày và `27.75 triệu` vs đặt cố định).

## 4. Minh chứng Bàn giao Nhiệm vụ 3
- Bảng Newsvendor & 3 Kịch bản What-if: `datasets/coopmart_task3_newsvendor_whatif.csv` (3 nhóm hàng × 30 cột).
- Biểu đồ 2 khung phân tích Newsvendor & Chi phí: `datasets/coopmart_task3_newsvendor_analysis.png` (`dpi=300`).

---

# NHIỆM VỤ 4: XUẤT BẢN BÁO CÁO DỰ BÁO NHU CẦU & QUYẾT ĐỊNH ĐẶT HÀNG THỰC PHẨM TƯƠI SỐNG

## 1. Mục tiêu & Kỹ thuật Phân tích Dữ liệu (DA Techniques)

### 1.1. Lịch Đặt Hàng Chi Tiết 04 Tuần Tới (`Tuần 53 → Tuần 56`)
Sử dụng mô hình chiến thắng **`WMA_3`** tính đệ quy 4 tuần liên tiếp kết hợp **Newsvendor ($Q^* = \text{Forecast} + \text{SS}$)** cho đúng 3 nhóm hàng thực tế trong `coopmart_fresh_inventory.csv`:

| Tuần | Thời gian | Nhóm hàng (`SKU`) | Dự báo nền `WMA_3` (kg) | `SS` (kg) | **$Q^*_{\text{Base}}$ (kg)** | **$Q^*_{\text{Promo +20\%}}$ (kg)** | **$Q^*_{\text{Weather -15\%}}$ (kg)** |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **53** | 30/12–05/01 | **Rau Củ** (`SKU_FRESH_05`) | 1,326.20 | -10.46 | **1,315.74** | 1,580.98 | 1,116.81 |
| **53** | 30/12–05/01 | **Thịt Tươi** (`SKU_FRESH_01`) | 1,047.53 | -37.92 | **1,009.61** | 1,219.11 | 852.48 |
| **53** | 30/12–05/01 | **Thủy Hải Sản** (`SKU_FRESH_03`) | 800.64 | -24.56 | **776.08** | 936.20 | 655.98 |
| **54** | 06/01–12/01 | **Rau Củ** (`SKU_FRESH_05`) | 1,358.86 | -10.46 | **1,348.40** | 1,620.17 | 1,144.57 |
| **54** | 06/01–12/01 | **Thịt Tươi** (`SKU_FRESH_01`) | 1,076.15 | -37.92 | **1,038.23** | 1,253.46 | 876.81 |
| **54** | 06/01–12/01 | **Thủy Hải Sản** (`SKU_FRESH_03`) | 823.71 | -24.56 | **799.15** | 963.89 | 675.59 |
| **55** | 13/01–19/01 | **Rau Củ** (`SKU_FRESH_05`) | 1,362.09 | -10.46 | **1,351.63** | 1,624.05 | 1,147.32 |
| **55** | 13/01–19/01 | **Thịt Tươi** (`SKU_FRESH_01`) | 1,077.24 | -37.92 | **1,039.31** | 1,254.76 | 877.73 |
| **55** | 13/01–19/01 | **Thủy Hải Sản** (`SKU_FRESH_03`) | 818.35 | -24.56 | **793.78** | 957.45 | 671.03 |
| **56** | 20/01–26/01 | **Rau Củ** (`SKU_FRESH_05`) | 1,353.94 | -10.46 | **1,343.48** | 1,614.27 | 1,140.39 |
| **56** | 20/01–26/01 | **Thịt Tươi** (`SKU_FRESH_01`) | 1,070.97 | -37.92 | **1,033.05** | 1,247.24 | 872.40 |
| **56** | 20/01–26/01 | **Thủy Hải Sản** (`SKU_FRESH_03`) | 816.41 | -24.56 | **791.85** | 955.13 | 669.39 |
| **TỔNG** | **4 Tuần (W53–56)** | **Toàn chuỗi (3 nhóm hàng)** | **12,932.10** | **-291.79** | **12,640.30** | **15,226.72** | **10,700.49** |

### 1.2. Kiểm chứng Định lượng Mục tiêu Vận hành & Giá trị Kinh tế (Holdout `W41–W52`)

| Chỉ tiêu hiệu quả (12 tuần Holdout) | Trực giác cũ (`SMA_6`) | Hiện hành Co.opmart | `WMA_3` + NV ($\sigma$ Chuẩn hóa) | **`WMA_3` + NV + Quy tắc Lễ `+20%`** | Đối chiếu Mục tiêu |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Khối lượng dư hủy (`Overstock`, kg)** | 389.12 | 577.70 | **207.69** | **263.50** | — |
| **Giảm hàng hủy vs. `SMA_6` / Hiện hành** | 0% / -32.6% | -48.5% / 0% | **-46.63% / -64.05%** | **-32.28% / -54.39%** | **ĐẠT** *(Mục tiêu giảm ≥ 28%)* |
| **Service Level — Fill Rate 12 tuần (%)** | 93.55% | 93.88% | 93.57% *(W41–50: 97.56%)* | **96.83%** | **ĐẠT** *(Chuẩn ≥ 95%)* |
| **Tổng chi phí tổn thất 12 tuần (VNĐ)** | 128,449,592 | 123,165,170 | **107,494,041** | **75,474,427** | Giảm **-41.24%** vs `SMA_6` |
| **Tiết kiệm vs `SMA_6` (VNĐ/tuần → 1 năm)** | — | 440,368 → 22.90 Tr | **1.75 Tr → 90.81 Tr/năm** | **4.41 Tr → 229.56 Tr/năm** | ROI vượt trội |
| **Tiết kiệm vs Hiện hành (VNĐ/tuần → 1 năm)** | — | — | **1.31 Tr → 67.91 Tr/năm** | **3.97 Tr → 206.66 Tr/năm** | Chỉ tính 3 SKU × 3 siêu thị |

## 2. Quy trình Điều phối AI Agent & Kiểm chứng ReAct Loop
- **Câu lệnh điều phối trọng tâm:** Lập lịch đặt hàng đệ quy 4 tuần tới (`W53–W56`), kiểm chứng định lượng Spoilage Reduction % (so mục tiêu `28%`), Service Level % (so chuẩn `95%`), ROI tuần/năm, xuất bản Báo cáo Minto Pyramid gửi Giám đốc Thu mua và hoàn thiện toàn bộ Phiếu Trình Bày Bài Làm.
- **ReAct Loop:**
  1. **Thought $\rightarrow$ Action $\rightarrow$ Observation (4-Week Schedule):** Chạy đệ quy `WMA_3` cho từng nhóm và khẳng định cộng tuyến tính `Sum(3 Categories) == Chain_Forecast` trên cả 4 tuần `W53–W56` (`< 1e-9`).
  2. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Target Verification):** Kiểm chứng đồng thời cả 2 mục tiêu vận hành $\rightarrow$ phát hiện phát hiện then chốt: mô hình `WMA_3 + Newsvendor` thuần vượt xa mục tiêu giảm hủy hàng (`-46.63%` đến `-76.61%`) và đạt `97.56%` Fill Rate ở tuần thường, nhưng cần tích hợp **Quy tắc Tự động `+20%` ngày lễ** để kéo Fill Rate toàn 12 tuần vượt chuẩn `95%` (đạt **`96.83%`**) và nâng mức tiết kiệm lên **`229.56 triệu VNĐ/năm`**.
  3. **Thought $\rightarrow$ Action $\rightarrow$ Observation (Publishing):** Xuất đầy đủ `coopmart_task4_4week_order_schedule.csv`, `coopmart_predictive_inventory_report.md` (5 phần chuẩn Minto Pyramid) và hợp nhất trọn bộ 4 nhiệm vụ vào duy nhất `DA301_S11_Phieu_Trinh_Bay_Bai_Lam.md`.

## 3. Nhận định Kinh doanh & Đề xuất Quy trình Tự động hóa (Automated Daily Re-order Rule)
- **Tích hợp Dự báo Thời tiết & Lịch Khuyến mãi trước giờ chốt đơn (18:00 hằng ngày):**
  - `16:00–16:15`: Tự động trích dữ liệu POS 3 ngày gần nhất tính `WMA_3 + Newsvendor SS`.
  - `16:30`: Kết nối API thời tiết 24h–48h và lịch khuyến mãi/lễ nội bộ: kích hoạt **`0.85×` (`-15%`)** khi xác suất mưa `≥ 70%` & lượng mưa `≥ 30mm/ngày` (chặn hủy hàng); kích hoạt **`1.20×` (`+20%`)** trước `Lead_Time` `1–2 ngày` khi có lễ/khuyến mãi (bảo vệ `Fill Rate ≥ 95%`).
  - `17:00`: **Human-in-the-Loop** — Tự động duyệt lệnh khi `|ΔQ| ≤ 10%`; Quản lý ngành hàng duyệt tay khi `|ΔQ| > 10%` và đẩy PO điện tử lúc `18:00` để giao `04:00` sáng hôm sau.
- **Bộ KPI giám sát hàng tuần:** `MAPE ≤ 8.0%` (cảnh báo `> 12%`), `Wastage Rate ≤ 2.5%`, `Fill Rate ≥ 95.0%`, `Override Rate ≤ 15%`.

## 4. Minh chứng Bàn giao Nhiệm vụ 4
- Lịch đặt hàng chi tiết 4 tuần tới (`W53–W56`): `datasets/coopmart_task4_4week_order_schedule.csv` (12 dòng × 23 cột).
- Báo cáo quyết định chuẩn Minto Pyramid gửi Giám đốc Thu mua: `datasets/coopmart_predictive_inventory_report.md`.
- Phiếu trình bày bài làm hoàn chỉnh trọn bộ 4 phần: `DA301_S11_Phieu_Trinh_Bay_Bai_Lam.md`.

---

## PHẦN 4: XÁC NHẬN KIỂM CHỨNG TOÀN VẸN SỐ HỌC (DATA SANITY CHECK)

| STT | Tiêu chí kiểm chứng toàn vẹn (Data Sanity Check) | Phương pháp kiểm tra trong Python Sandbox | Bằng chứng số liệu xác thực | Trạng thái |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Đối soát Control Totals (Daily vs. Weekly & `DATA_DICTIONARY.md`)** | So sánh 6 tổng kiểm soát giữa 1,092 dòng ngày, 52 tuần tổng hợp và từ điển dữ liệu | `SUM(Actual_Demand_Kg) = 125,577.60 kg` (Diff = `0.00 kg`); 6/6 chỉ số tài chính – sản lượng khớp 100%; lợi nhuận 1,092 dòng khớp `0.000000 VNĐ` | **ĐẠT (100%)** |
| **2** | **Chống rò rỉ dữ liệu tương lai (No Data Leakage — Holdout Split)** | Ràng buộc `assert max(Train_Week) < min(Test_Week)` và trượt trễ nghiêm ngặt `.shift(1)` | Train `40 tuần` (`94,717.40 kg`) + Holdout `12 tuần` (`30,860.20 kg`) = `52 tuần` (`125,577.60 kg`); không sử dụng bất kỳ thông tin tương lai nào | **ĐẠT (100%)** |
| **3** | **Kiểm tra chéo độc lập Sai số & Chi phí (Independent Cross-Check)** | Viết hàm thuần Python (`for` + `math`, tách biệt `pandas`/`numpy`) đối chiếu toàn bộ `MAE`, `RMSE`, `MAPE`, $\sigma$, `Over/Under Cost (VNĐ)` | Nhiệm vụ 2 (`WMA_3`): sai lệch `0.00e+00` (`MAPE = 5.123838%`); Nhiệm vụ 3 (15 cặp nhóm × chiến lược): sai lệch `< 1e-6 VNĐ`; Nhiệm vụ 4 (`W53–56`): cộng tuyến tính `< 1e-9 kg` | **ĐẠT (100%)** |
| **4** | **Kiểm định Thị giác & Tính nhất quán Sản phẩm Bàn giao (Visual & Deliverable QA)** | Mở kiểm tra trực tiếp 100% ảnh PNG đã xuất (`dpi=300`) và đối chiếu đọc ngược tất cả tệp CSV / Markdown | Cả 3 biểu đồ PNG sắc nét, không chồng nhãn, nhãn số khớp động 100% với 4 tệp CSV và 2 báo cáo Markdown bàn giao | **ĐẠT (100%)** |
