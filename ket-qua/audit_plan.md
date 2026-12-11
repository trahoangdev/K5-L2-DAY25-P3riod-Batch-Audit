# Kế hoạch kiểm định · Nhóm P3riod

> Thống kê trước khi soi (`python check_setup.py --data data --counts`): mỗi lô có 6 frame; `lo1` (Car 142, Cyclist 69, Ped 9), `lo2` (Bus 4, Car 82, Cyclist 34, Ped 14, Truck 11), `lo3` (Car 138, Cyclist 38, Ped 7), `lo4` (Car 135, Cyclist 30, Ped 5), `lo5` (Car 123, Cyclist 49, Ped 10), `lo6` (Car 128, Cyclist 59, Ped 5).

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 (`L-Z` – sai độ cao cả lô):** Ít nhất một lô trong `lo1..lo6` bị dịch độ cao đáy box hàng loạt trên class chính (`Car`, 82–142 box/lô) hoặc toàn lô do lệch trục `z` / chuẩn mặt đường. **Bác bỏ nếu** trên mọi class có `n ≥ 10` ở cả 6 lô, trung vị `|base_z − ground_z| ≤ 0,25 m` và trung vị `|base_z − base_ref| ≤ 0,25 m` so với đáy tham chiếu VF trong README.
- **H2 (`L-SIZE` – sai kích thước cả lô):** Ít nhất một lô có một class (`Car`, `Cyclist`, hoặc `Truck` ở `lo2`) bị co giãn kích thước hệ thống (dài/rộng/cao sai đồng loạt so với Bảng 4.3 và các lô còn lại). **Bác bỏ nếu** tỉ lệ box nằm trong Bảng 4.3 của mọi class có `n ≥ 10` đều `≥ 85%` và trung vị `(l, w, h)` của từng lô không lệch quá `±10%` so với trung vị chung 6 lô.
- **H3 (`L-XY` – lệch vị trí mặt bằng cả lô):** Ít nhất một lô bị dịch ngang `(dx, dy)` hàng loạt làm tâm box lệch có hướng so với tâm cụm điểm LiDAR bên trong box (`points_in`). **Bác bỏ nếu** độ lớn vector dịch ngang trung vị `sqrt(median(dx)² + median(dy)²) ≤ 0,25 m` và tỉ lệ cảnh báo `E7` đều `< 25%` ở cả 6 lô.
- **H4 (`L-YAW` – ngược hướng cả lô):** Ít nhất một lô có class `Cyclist` (30–69 box/lô) hoặc `Car` bị xoay ngược đầu–đuôi hàng loạt (lệch yaw ≈ 180°). **Bác bỏ nếu** tỉ lệ `Cyclist` lệch yaw `> 135°` so với `Car` gần nhất trong 8 m đều `< 40%` ở cả 6 lô và khi kiểm ảnh camera trên ≥ 2 box/lô nghi ngờ đều đúng hướng đầu–đuôi.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
| --- | --- | --- | --- |
| Trung vị đáy box `z − h/2` và độ lệch `base_z − ground_z` (`ctx.ground_z`) | Car, Truck, Bus, Cyclist, Pedestrian (`n ≥ 10`) | Đáy tham chiếu VF (Car −1,74; Truck −1,65; Bus −1,73; Cyclist −1,56; Ped −1,46 m) và mặt đất quanh box | `|median(base_z − ground_z)| > 0,25 m` hoặc lệch `> 0,25 m` so với trung vị các lô khác |
| Trung vị `(l, w, h)` và tỉ lệ box nằm trong Bảng 4.3 | Car, Truck, Bus, Cyclist, Pedestrian (`n ≥ 10`) | Bảng 4.3 và trung vị kích thước 6 lô | Tỉ lệ trong Bảng 4.3 `< 85%` hoặc trung vị một cạnh lệch `> 10%` so với trung vị các lô khác |
| Độ lệch tâm ngang `(dx, dy)` giữa tâm box và tâm điểm LiDAR (`ctx.points_in`) | Car, Truck, Bus, Cyclist (`n ≥ 10`, box có đủ điểm) | Tâm điểm LiDAR bên trong box và trung vị 6 lô | `sqrt(median(dx)² + median(dy)²) > 0,25 m` hoặc lệch rõ hơn các lô khác `> 0,20 m` |
| Tỉ lệ `Cyclist` quay ngược (`|Δyaw| > 135°`) so với `Car` gần nhất trong 8 m (`ctx.neighbors`) | Cyclist (có ≥ 5 cặp lân cận) | `Car` gần nhất trong bán kính 8 m (chỉ là dấu hiệu, bắt buộc soi camera) | Tỉ lệ ngược hướng `≥ 40%` (kèm xác nhận ≥ 2 ảnh camera trong CVAT) |
| Tỉ lệ box bị gắn cờ theo từng mã `E1–E8` (`flags.csv`) | Từng class & toàn lô | So chéo giữa 6 lô của cùng model | Tỉ lệ cờ cùng mã `E*` trên class `n ≥ 10` đạt `≥ 30%` và cao gấp ≥ 2 lần trung vị 6 lô |

*(Các class ít mẫu như `Bus: 4` ở `lo2` hoặc `Pedestrian: 5–14` chỉ ghi nhận theo dõi, không tự động kết luận lỗi cả lô nếu không có xác nhận CVAT.)*

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: |
| lo1 | 0 | 3 | 2 | 2 | 7 |
| lo2 | 0 | 3 | 2 | 2 | 7 |
| lo3 | 0 | 3 | 2 | 2 | 7 |
| lo4 | 0 | 3 | 2 | 2 | 7 |
| lo5 | 0 | 3 | 2 | 1 | 6 |
| lo6 | 0 | 3 | 2 | 1 | 6 |
| **Cộng** | **0** | **18** | **12** | **10** | **40** |

Cách rút box:
- **Lô bị script cảnh báo:** Vòng 2 mở tối đa **3 box** nằm trong nhóm bị gắn cờ nặng nhất (ưu tiên các frame khác nhau, gần ≤ 35 m để thấy rõ mặt đường và ảnh camera). Sau khi sửa cả lô bằng `scripts/fix_lot.py`, Vòng 3 mở ít nhất **2 box khác** (chưa từng mở ở Vòng 2) để xác minh.
- **Lô script không cảnh báo:** Vòng 2 mở ngẫu nhiên **2 box** (chọn theo `random.seed("P3riod")`, ưu tiên 1 `Car` + 1 `Cyclist` ở 2 frame khác nhau) để phòng trường hợp script bỏ sót (như `L-YAW` trên `Car` hoặc lỗi không chạm ngưỡng).
- **Quỹ dự phòng (10 lượt):** Dùng khi cần kiểm tra thêm ảnh camera cho `L-YAW`, kiểm chứng lại lô nghi ngờ có 2 lỗi chồng nhau, hoặc xác minh lại sau khi hoàn tác phép sửa. Mọi lần mở đều ghi `opened=Y` kèm mã vai `P1..P4` vào `ket-qua/audit_log.csv`.

## 4. Khi nào dừng, khi nào kết luận

- **Script cảnh báo một batch:** Mở tối đa **3 box**, kiểm tra đầy đủ góc nhìn trên xuống (BEV), góc nhìn bên (side view) và ảnh camera để xác nhận nguyên nhân và ước lượng tham số trước khi sửa cả batch. Nếu 3/3 box đều bình thường (cảnh báo nhầm), dừng mở thêm và ghi vào `script_note.md`.
- **Coi batch không có lỗi hàng loạt (`L-NONE`) khi:** Script không cảnh báo trên mọi class có `n ≥ 10`, mọi chỉ số không lệch bất thường so với các lô còn lại, và **2 box mở ngẫu nhiên** đều không mang lỗi hệ thống lặp lại (chỉ có lỗi lẻ nếu có).
- **Kết luận là lỗi hàng loạt (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`, `L-OTHER`) khi:** Có đồng thời **(1)** số liệu script lệch rõ so với mặt đất/Bảng 4.3 và so với các lô khác trên một class đủ mẫu, **và (2)** ít nhất **2/3 box mở trực tiếp trong CVAT** (kèm ảnh camera nếu là `L-YAW`) xác nhận cùng một kiểu lệch cùng chiều.
- **Dừng và giữ/hoàn tác sửa:** Chỉ giữ `lo<n>_fixed.json` khi `batch_report_sau_sua.json` hết cảnh báo và ≥ 2 box xác minh ở Vòng 3 đều cải thiện rõ; nếu xấu đi thì hoàn tác ngay.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- thay đổi 15:29: tinh chỉnh ngưỡng trong `src/batch_checks.py` (`L-Z` dùng `|median(base_z - ground_z)| > 0,25 m` với `n >= 12`; `L-SIZE` dùng `n >= 15` và `in_table_4_3 < 0,25` hoặc trung vị lệch ngoài Bảng 4.3 `> 5%`; `L-XY` tách nửa `x>=0/x<0` và `y>=0/y<0` để khử lệch hướng tâm LiDAR) vì chạy thử trên 6 lô cho thấy dùng `REF_BASE` gây báo nhầm `lo1/lo4`, tỉ lệ `Car` trong Bảng 4.3 tự nhiên của model là `0,51–0,69`, và tự che khuất LiDAR gây báo nhầm `lo2 Car`.
