# Đo mốc đối chiếu (T1) · Nhóm P3riod

- **Frame Day 24 đối chiếu:** `s05f44` (bản Day 24 v1 trích từ `r2_L1_K2`, 19 box; pre-label PointPillars: 15 box `Car`, task CVAT #50 / job #58 trên máy P2).

## 1. Kết quả đo `prelabel.py cost`

| So sánh | Giữ | Sửa | Xóa | Thêm | Công sửa | Vẽ mới | Tiết kiệm |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `t1_pre.csv` → `day24_v1.csv` | 11 | 3 | 1 | 5 | 6,8 | 19,0 | 64,2% |
| `t1_pre.csv` → `t1_final.csv` | *(chưa xuất snapshot job #58 trước mốc lock)* | — | — | — | — | — | — |
| `t1_final.csv` → `day24_v1.csv` | *(chưa xuất snapshot job #58 trước mốc lock)* | — | — | — | — | — | — |

## 2. Nhận xét tin / không tin pre-label

- **Tin được (11/15 box `Car` giữ nguyên):** Các xe `Car` ở cự ly gần–trung bình (< 30 m), không bị che khuất có độ khớp tốt với nhãn chuẩn Day 24 v1, giúp tiết kiệm **64,2%** công so với vẽ mới từ đầu (công 6,8 so với 19,0).
- **Không tin ngay (3 box phải sửa, 1 box xóa, 5 vật bị bỏ sót):** Cần kiểm tra kỹ các box có `pp_score` thấp (dễ là box ma `E6`), các box xa hoặc bị che khuất (dễ bỏ sót `E5` hoặc lệch đáy/kích thước `E2/E3`). Không dùng v1 thay thế bản sửa tay; giữ nguyên trạng thái trung thực tại mốc `lock-d25`.
