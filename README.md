# LAB 4: Forecasting & Predictive Analytics cho dữ liệu IoT

> **Dataset:** UCI Appliances Energy Prediction · **Best model:** Linear Regression (MAE = 27.42 Wh, RMSE = 58.13 Wh) · **API:** FastAPI `/forecast` → `predicted_value` + `risk_level` + `recommendation`

## 1. Lab này khác Lab 3 ở đâu?

- **Lab 3 = Event Pipeline**: hỏi *hệ thống có đang bất thường không?* Output chính là `anomaly_score`, `severity`, `anomaly_event_log.csv`, API `/detect-anomaly`.
- **Lab 4 = Forecasting Pipeline**: hỏi *giá trị sắp tới có thể là bao nhiêu và rủi ro vận hành là gì?* Output chính là `predicted_value`, `forecast_error`, `risk_level`, `recommendation`, `forecast_log.csv`, API `/forecast`.

Luồng chính của project:

```text
UCI Appliances telemetry
→ time-series feature engineering
→ lag / rolling features
→ chronological train/test split
→ baseline forecasting
→ machine-learning forecasting
→ advanced boosting model demo
→ forecast_value
→ risk_level
→ recommendation
→ forecast_log.csv
→ API /forecast
```

## 2. Dataset

Bài mẫu dùng **UCI Appliances Energy Prediction**.

- Dataset page: https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction
- Target chính: `Appliances`, năng lượng tiêu thụ của thiết bị gia dụng theo Wh.
- Chu kỳ đo: 10 phút/lần.
- Schema có timestamp, năng lượng, đèn, nhiệt độ/độ ẩm các phòng và dữ liệu thời tiết.

Nếu máy có Internet, chạy `python src/download_data.py` để tải file UCI `energydata_complete.csv`.
Nếu không có Internet, project dùng `data/sample_energydata_complete.csv` để sinh viên vẫn chạy được toàn bộ pipeline. File sample này chỉ dùng cho kiểm thử lớp học, không phải dữ liệu UCI gốc.

## 3. Cấu trúc project

```text
lab4_aiot_forecasting_predictive_analytics_uci_appliances/
├─ data/
│  └─ sample_energydata_complete.csv        # fallback để chạy offline
├─ notebooks/
│  └─ 01_forecasting_predictive_analytics.ipynb
├─ src/
│  ├─ download_data.py                      # tải UCI dataset hoặc dùng fallback
│  ├─ train_forecast.py                     # train baseline + ML + advanced model
│  ├─ plot_results.py                       # vẽ forecast vs actual và metric chart
│  ├─ app.py                                # FastAPI deploy endpoint /forecast
│  ├─ test_api.py                           # test API khi uvicorn đang chạy
│  ├─ test_api_local.py                     # test logic API không cần mở port
│  └─ utils.py                              # hàm dùng chung
├─ models/                                  # model bundle .joblib
├─ outputs/                                 # metrics, prediction, forecast_log, api_test_result
├─ figures/                                 # biểu đồ kết quả
├─ diagrams/                                # hình minh họa pipeline
└─ requirements.txt
```

## 4. Cài môi trường

```bash
cd lab4_aiot_forecasting_predictive_analytics_uci_appliances
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Cài thư viện:

```bash
pip install -r requirements.txt
```

## 5. Chạy bài mẫu bằng script

Tải dataset public hoặc dùng fallback sample:

```bash
python src/download_data.py
```

Train, test, đánh giá model:

```bash
python src/train_forecast.py
```

Vẽ biểu đồ:

```bash
python src/plot_results.py
```

Test API logic không cần mở port:

```bash
python src/test_api_local.py
```

Kết quả cần thấy:

```text
models/forecast_model_bundle_v1.joblib
outputs/forecast_metrics.json
outputs/forecast_test_predictions.csv
outputs/forecast_log.csv
outputs/api_test_result.json
figures/forecast_vs_actual.png
figures/forecast_error_over_time.png
figures/model_comparison_mae.png
```

## 6. Chạy notebook

```bash
jupyter notebook notebooks/01_forecasting_predictive_analytics.ipynb
```

Chạy từng cell từ trên xuống. Sau mỗi phần, đọc kỹ câu hỏi phân tích.


## 7. Deploy model bằng FastAPI

Sau khi train model xong:

```bash
uvicorn src.app:app --reload
```

Mở trình duyệt:

```text
http://127.0.0.1:8000/docs
```

Test API bằng script ở terminal khác:

```bash
python src/test_api.py
```

Nếu máy không mở được local port, test logic API bằng:

```bash
python src/test_api_local.py
```

## 8. Kiểm tra hoàn thành

Bạn hoàn thành bài mẫu khi có đủ:

- Notebook chạy hết không lỗi.
- Có `forecast_metrics.json` và đọc được MAE/RMSE/MAPE.
- Có `forecast_log.csv` với `actual_value`, `predicted_value`, `forecast_error`, `risk_level`, `recommendation`.
- Có ít nhất 3 biểu đồ trong `figures/`.
- API `/health` trả `model_loaded: true`.
- API `/forecast` trả `predicted_value`, `risk_level`, `recommendation`, `safety_note`.
- Bạn giải thích được vì sao Lab 4 không dùng Precision/Recall/F1 như Lab 3.
- Bạn giải thích được vì sao dự báo cao chưa được phép tự động cắt/bật thiết bị.

---

## 9. Kết quả thực nghiệm

### Dataset

| Thông tin | Giá trị |
|---|---|
| Số bản ghi gốc | 19,735 rows × 29 columns |
| Chu kỳ đo | 10 phút/bản ghi |
| Sau feature engineering | 19,710 rows, 49 features |
| Train set (75%) | 14,782 rows — 11/01/2016 → 23/04/2016 |
| Test set (25%) | 4,928 rows — 23/04/2016 → 27/05/2016 |

### So sánh mô hình

| Mô hình | MAE (Wh) | RMSE (Wh) | MAPE (%) | Bias |
|---|---|---|---|---|
| Last Value Baseline | 25.78 | 64.49 | 21.84 | −0.07 |
| Moving Average 6 Baseline | 33.70 | 74.05 | 29.50 | −0.08 |
| **Linear Regression ✅ best** | **27.42** | **58.13** | 27.29 | +2.57 |
| Random Forest | 40.15 | 71.70 | 41.62 | +22.46 |
| Gradient Boosting | 39.47 | 66.35 | 45.87 | +21.35 |

> **Linear Regression** đạt RMSE thấp nhất nhờ tính tuyến tính cao của dữ liệu năng lượng. Ensemble models bị overfitting trên tập train.

### API `/forecast` – Kết quả thực tế

```json
{
  "model_output": {
    "predicted_value": 329.14,
    "unit": "Wh per 10-minute interval",
    "model_version": "linear_regression_v1"
  },
  "decision": {
    "risk_level": "HIGH",
    "recommendation": "REDUCE_NON_CRITICAL_LOAD_OR_CHECK_HVAC",
    "reason": "Predicted appliance energy is 329.14 Wh; warning/high/critical thresholds are 90.00/210.00/400.00 Wh."
  },
  "api_check": {
    "latency_ms": 428.84,
    "input_points": 36
  }
}
```

### Biểu đồ kết quả

| Biểu đồ | Mô tả |
|---|---|
| `figures/forecast_vs_actual.png` | Dự báo vs thực tế theo thời gian |
| `figures/forecast_error_over_time.png` | Sai số dự báo theo thời gian |
| `figures/model_comparison_mae.png` | So sánh MAE các mô hình |

### Risk Thresholds

| Risk Level | Ngưỡng (Wh) | Recommendation |
|---|---|---|
| NORMAL | < 90 | `CONTINUE_MONITORING` |
| WARNING | 90 – 210 | `MONITOR_AND_PREPARE_ENERGY_SAVING_ACTION` |
| HIGH | 210 – 400 | `REDUCE_NON_CRITICAL_LOAD_OR_CHECK_HVAC` |
| CRITICAL | ≥ 400 | `HUMAN_CHECK_BEFORE_ACTUATOR_CONTROL` |

---

## 10. Lưu ý quan trọng

- **Không dùng random split** cho chuỗi thời gian — phải dùng chronological split để tránh data leakage.
- **Không dùng Precision/Recall/F1** — đây là bài toán regression, metrics phù hợp là MAE/RMSE/MAPE.
- **Forecast ≠ lệnh điều khiển** — kết quả dự báo phải qua risk rule và human/safety confirmation trước khi tác động thiết bị.
