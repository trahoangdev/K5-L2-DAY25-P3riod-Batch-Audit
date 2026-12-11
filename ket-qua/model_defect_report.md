# Báo cáo lỗi model · Nhóm P3riod

## 1. Tóm tắt

Trong 6 lô pre-label (`lo1`–`lo6`, tổng 1.060 box trong bán kính 50 m trước sửa, 516 lượt gắn cờ trên 456 box trong `flags.csv`), phân tích script phát hiện **3 lô có dấu hiệu lỗi cả lô rõ rệt**: `lo1` lệch ngang mặt bằng `L-XY` trên toàn lô (220 box, thử sửa `--dx -0.40 --dy +0.35`), `lo4` thu nhỏ kích thước `L-SIZE` trên toàn bộ class `Car` (135 box, `in_table_4_3 = 0/135`, thử sửa `--scale-l/w/h 1.16 --keep-base`), và `lo6` bay cao khỏi mặt đất `L-Z` trên toàn lô (192 box, `Car dz_g = +0,518 m`, **đã xác nhận 3/3 box side-view trong CVAT** ở `audit_log.csv` dòng 2–4 và sửa `--dz -0.45`). Sau khi áp 3 phép sửa, tổng lượt gắn cờ giảm từ **516 → 395** (số box có ≥ 1 cờ giảm **456 → 368**; tổng box trong 50 m là `1.060 → 1.061` do `Car lo1 s03f21:p16` dịch qua ranh 50 m, không thêm annotation). Về chỉ số, `lo4` (`Car` trong Bảng 4.3 `0/135 → 71/135`, `E3: 48 → 1`) và `lo6` (`Car dz_g: +0,518 → +0,068 m`, `Cyclist: +0,555 → +0,105 m`) hết cảnh báo lô; riêng `lo1` hết `L-XY` nhưng còn cảnh báo `L-Z` trên `Cyclist` (`+0,209 → +0,314 m`, `E2: 35 → 38`) do vùng đo mặt đất đổi sau khi dịch XY (chưa tự thêm `dz`, chờ P2/P3 soi CVAT). Lô `lo3` mới có dấu hiệu `L-YAW` (`7/17 = 41,2%` Cyclist ngược Car < 8 m, cần xem camera); `lo2` và `lo5` không bị script cảnh báo (`L-NONE`) nhưng vẫn chờ mẫu kiểm CVAT theo kế hoạch trước khi kết luận cuối.

## 2. Lỗi theo class × khoảng cách × batch

Số liệu dạng `số box bị gắn cờ / tổng số box` trong bán kính ngang 50 m (nguồn: `ket-qua/flags.csv` và `data/lo<n>/prelabel.json` trước khi sửa):

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
| --- | --- | ---: | ---: | ---: | --- |
| lo1 | Car | 10/29 | 22/55 | 24/57 | `flags.csv` (E2:50, E3:1, E6:12) |
| lo1 | Cyclist | 7/9 | 23/35 | 8/25 | `flags.csv` (E2:35, E6:4) |
| lo1 | Pedestrian | 0/1 | 2/3 | 4/5 | `flags.csv` (E2:5, E3:1, E6:2) |
| lo2 | Car | 1/17 | 3/17 | 4/27 | `flags.csv` (E2:7, E3:1) |
| lo2 | Cyclist | 0/3 | 5/16 | 4/11 | `flags.csv` (E2:5, E3:8) |
| lo2 | Pedestrian | 1/3 | 0/5 | 1/5 | `flags.csv` (E2:2, E6:1) |
| lo2 | Truck | 0/3 | 1/3 | 0/2 | `flags.csv` (E2:1) |
| lo2 | Bus | 0/0 | 0/0 | 1/2 | `flags.csv` (E3:1) |
| lo3 | Car | 4/31 | 6/43 | 23/64 | `flags.csv` (E2:30, E3:1, E6:4) |
| lo3 | Cyclist | 4/9 | 5/15 | 6/14 | `flags.csv` (E2:15) |
| lo3 | Pedestrian | 0/0 | 1/3 | 2/4 | `flags.csv` (E2:2, E3:1) |
| lo4 | Car | 17/28 | 24/51 | 24/56 | `flags.csv` (E2:36, E3:48, E6:9) |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 | `flags.csv` (E2:14) |
| lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | `flags.csv` (E2:2, E3:1) |
| lo5 | Car | 8/29 | 17/36 | 16/58 | `flags.csv` (E2:36, E6:10) |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 | `flags.csv` (E2:18) |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | `flags.csv` (E2:7, E3:3) |
| lo6 | Car | 29/32 | 32/51 | 32/45 | `flags.csv` (E2:91, E6:8) |
| lo6 | Cyclist | 9/9 | 25/31 | 6/19 | `flags.csv` (E2:40) |
| lo6 | Pedestrian | 0/0 | 2/3 | 2/2 | `flags.csv` (E2:4) |

**Nhận xét theo khoảng cách:**
- Ở các lô hỏng nặng (`lo6` L-Z và `lo4` L-SIZE), tỉ lệ cờ cao đồng đều ngay cả ở cự ly gần `< 15 m` (`lo6 Car`: `29/32 = 90,6%`; `lo4 Car`: `17/28 = 60,7%`), chứng tỏ đây là lỗi hệ thống chứ không phải do LiDAR thưa ở xa.
- Ở các lô sạch (`lo2`, `lo3 Car`, `lo5`), cờ tập trung nhiều hơn ở dải xa `30–50 m` (nơi điểm LiDAR thưa khiến `E6` và `E2` tăng tự nhiên).

## 3. Nguyên nhân gốc

*(Ghi chú: `lo6` đã có bằng chứng trực tiếp từ side-view CVAT; các lô còn lại hiện là giả thuyết kỹ thuật dựa trên số liệu script/LiDAR và sẽ chốt sau khi hoàn tất Vòng 2–3 CVAT.)*

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
| --- | --- | --- |
| lo1 | *Giả thuyết:* `quy trình` (hoặc `cảm biến` – lệch offset xy khi xuất pre-label) | Cả 3 class dịch cùng một vector `(dx ≈ +0,40 m, dy ≈ -0,35 m)`; dịch ngược `--dx -0.40 --dy +0.35` làm tổng điểm LiDAR trong box tăng +50% (`30.406 → 45.774`). Chờ P2 mở Vòng 2 xác nhận. |
| lo2 | *Giả thuyết:* `model` (chỉ có lỗi lẻ tự nhiên) | Không có cảnh báo trong `batch_report.json` (`L-NONE`); tỉ lệ cờ thấp nhất 6 lô (`18/114` box). Chờ mở mẫu ngẫu nhiên Vòng 2. |
| lo3 | `quy trình` / `model` (sai quy ước góc `yaw` ±π riêng cho class `Cyclist`) | `Cyclist` ngược hướng `Car` (< 8 m) `7/17 = 41,2%`; **P4 đã xác nhận trực tiếp ảnh camera 3/3 `Cyclist` ngược 180°** (`Car` đúng hướng). Sau `--class Cyclist --dyaw 3.14159265` (`lo3_fixed.json`, 38 box), tỉ lệ giảm còn `3/17 (17,6%)`, `L-NONE`, và Vòng 3 (`s04f59:p9`, `s05f24:p30`) xác minh OK. |
| lo4 | *Giả thuyết:* `quy trình` (sai hệ số chuẩn hóa kích thước class `Car` khi hậu xử lý/xuất) | Chỉ riêng `Car` (`n=135`) bị thu nhỏ đồng đều ~0,86× (`lwh = 3,54 × 1,49 × 1,27 m`, `in_table_4_3 = 0/135`, `E3 = 48`), trong khi `Cyclist` (`in_table_4_3 = 0,97`) và `base_z` (`-1,70 m`) bình thường. Chờ P3 mở Vòng 2 xác nhận. |
| lo5 | *Giả thuyết:* `model` (chỉ có lỗi lẻ tự nhiên) | Không chạm ngưỡng lỗi cả lô (`L-NONE`); cờ chủ yếu là `E2` nhẹ ở vỉa hè/dốc và `E6` ở `30–50 m`. Chờ P4 mở mẫu ngẫu nhiên Vòng 2. |
| lo6 | `cảm biến` / `quy trình` (lệch cao độ `z` toàn lô khi chuyển hệ trục hoặc ước lượng mặt đất) | Toàn bộ 3 class bay cao ~0,45–0,55 m (`Car dz_g = +0,518 m`, `Cyclist = +0,555 m`, `E2 = 135/192 = 70,3%`); **đã xác nhận 3/3 box trên side-view CVAT** (`audit_log.csv` dòng 2–4); chờ P2 xác minh Vòng 3. |

## 4. So với Day 24

Đối chiếu với các điểm yếu của nhóm ở **Day 24** (gán nhãn thủ công 3D trên CVAT):
1. **Lỗi độ cao đáy box (`E2`):** Ở Day 24, người gán thường bị sai lẻ tẻ trên một số box xa hoặc khuất do quên xoay sang góc nhìn bên (side view), độ lệch không đồng nhất. Ở Day 25, lỗi `L-Z` trên `lo6` mang tính **hệ thống toàn lô** (cả 6 frame, `91/128` Car bị `E2` cùng chiều dương `+0,52 m`), nhưng ngược lại dễ sửa bằng một phép dịch duy nhất `--dz -0.45`.
2. **Lỗi kích thước (`E3`) và ước lượng khung xe ở vùng bị che khuất:** Ở Day 24, người gán hay bó sát box theo phần điểm LiDAR nhìn thấy (làm xe bị ngắn/hẹp hơn thực tế ở vùng khuất). Điểm giống với model PointPillars ở Day 25 là ngay cả trên lô sạch, model cũng có xu hướng dự đoán `Car` hơi gọn hơn Bảng 4.3 (`in_table_4_3 = 51–69%`); nhưng ở `lo4`, lỗi bị khuếch đại thành co giãn đồng loạt 0,86× trên 100% `Car` (`in_table_4_3 = 0,00`).
3. **Lỗi hướng đầu–đuôi (`E1` / `L-YAW`) và box xa (`E6`):** Giống Day 24, cả người gán lẫn model đều dễ nhầm đầu–đuôi `Cyclist` khi chỉ nhìn đám mây điểm mà không đối chiếu ảnh camera, và dễ bỏ sót hoặc tạo box ma ở dải `30–50 m`.

## 5. Chưa xem

- **Cự ly `> 50 m`:** Không đưa vào thống kê theo quy định `MAX_RANGE = 50 m` vì điểm LiDAR quá thưa, không đủ bằng chứng kết luận lỗi cả lô.
- **Class ít mẫu (`Bus: 2` và `Truck: 8` ở `lo2`; `Pedestrian: 5–13` ở các lô):** Số lượng quá ít để chạy kiểm định thống kê cấp lô (`n < 12–15`), nhóm chỉ kiểm tra chọn lọc khi chấm QC ở T6.
- **Lỗi `E5` (thiếu box), `E4` (sai class) và `E8` (che khuất):** Script không phát hiện trực tiếp được; nhóm chỉ ghi nhận trong phạm vi các box/frame đã mở ở T4 và mẫu QC T6 (≥ 60 box).
- **Độ phủ rule của script:** `rule_size` (`E3`) dùng Bảng 4.3 nới ±15% nên vẫn có box ngoài Bảng 4.3 không bị gắn cờ `E3` (ví dụ `lo4 s04f27:p7`); `flags.csv` chưa xuất ứng viên `E1` (ngược yaw) theo từng box.
- **Xác nhận CVAT Vòng 2–3:** Hiện mới ghi 3/40 lượt mở cho `lo6` (P1 Vòng 2); các lô `lo1`, `lo2`, `lo3` (đặc biệt xem camera `L-YAW`), `lo4`, `lo5` và Vòng 3 xác minh sau sửa đang được nhóm tiếp tục thực hiện trước khi rút mẫu QC T6.
