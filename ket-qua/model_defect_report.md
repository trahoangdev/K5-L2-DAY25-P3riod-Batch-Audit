# Báo cáo lỗi model · Nhóm P3riod

## 1. Tóm tắt

Trong 6 lô pre-label (`lo1`–`lo6`, 1.060 box trong bán kính 50 m trước sửa, 516 cờ trên 456 box), script cảnh báo lo1 L-XY, lo3 L-YAW, lo4 L-SIZE và lo6 L-Z. Sau sửa, lo3 Cyclist được xoay +π trên 38 box; tỉ lệ ngược hướng Car gần nhất giảm 7/17 (41,2%) xuống 3/17 (17,6%), và 2 box mới được xác minh đúng hướng. Lo4 Car được scale 1,16; tỉ lệ trong Bảng 4.3 tăng 0/135 lên 71/135, E3 giảm 48 xuống 1; P4 kiểm 2 box mới, một box đạt kích thước nhưng còn E2 lẻ, box còn lại OK. Lo6 dịch dz=-0,45 m; batch report sau sửa hết L-Z, P2 Vòng 3 có một xe thật cải thiện rõ, một box E6 trên cây và một xe thật chưa kết luận do bị che; QC P4 có 0/9 lỗi E2. Nhóm ghi Release cho lo3, lo4, lo6 trong `diagnosis.json`.

Lo1 cần nêu giới hạn bằng chứng: phép dịch (-0,40,+0,35) tăng điểm LiDAR trong box 30.406→45.774 (+50%) và báo cáo sau sửa hết L-XY, nhưng hai box Car P3 kiểm trên bản sửa (`s01f29:p33`, `s01f59:p11`) còn lệch BEV dù side view ổn. P2 Vòng 2 có hai E6 trên cây và một Car chưa đủ bằng chứng kết luận E7. Nhóm chọn Release trong `diagnosis.json`, nhưng mẫu CVAT chưa chứng minh mọi box đã được căn chỉnh.

Lo2 và lo5 là L-NONE theo script. Lo2: P2 ghi một Car OK và một Cyclist E8 nhẹ do bị che; P3 kiểm thêm Car và Cyclist đều OK. Lo5: P4 và P1 xác nhận không có lỗi lô, chỉ có lỗi lẻ E6; QC P3 chấm 11 box (9 OK, 2 E2 nhẹ). Tổng QC nhóm là 60 box, mỗi lô đạt ít nhất 8.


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
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo4 | Car | 17/28 | 24/51 | 24/56 | `flags.csv` (E2:36, E3:48, E6:9) |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 | `flags.csv` (E2:14) |
| lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | `flags.csv` (E2:2, E3:1) |
| lo5 | Car | 8/29 | 17/36 | 16/58 | `flags.csv` (E2:36, E6:10) |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 | `flags.csv` (E2:18) |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | `flags.csv` (E2:7, E3:3) |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |

**Nhận xét theo khoảng cách:**
- Ở các lô hỏng nặng (`lo6` L-Z và `lo4` L-SIZE), tỉ lệ cờ cao đồng đều ngay cả ở cự ly gần `< 15 m` (`lo6 Car`: `29/32 = 90,6%`; `lo4 Car`: `17/28 = 60,7%`), chứng tỏ đây là lỗi hệ thống chứ không phải do LiDAR thưa ở xa.
- Ở các lô sạch (`lo2`, `lo3 Car`, `lo5`), cờ tập trung nhiều hơn ở dải xa `30–50 m` (nơi điểm LiDAR thưa khiến `E6` và `E2` tăng tự nhiên).

## 3. Nguyên nhân gốc

*(Ghi chú: `lo6` đã có bằng chứng trực tiếp từ side-view CVAT; các lô còn lại hiện là giả thuyết kỹ thuật dựa trên số liệu script/LiDAR và sẽ chốt sau khi hoàn tất Vòng 2–3 CVAT.)*

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
| --- | --- | --- |
| lo1 | `quy trình` (giả thuyết lệch XY ở bước xuất; CVAT chưa thống nhất) | Grid search tăng điểm trong box +50% và batch report hết L-XY. P2 Vòng 2 có 2 E6 và 1 box Car chưa rõ; P3 Vòng 3 có 2 Car thật còn lệch BEV, side view OK. Quyết định Release có trong diagnosis, song mẫu CVAT chưa xác nhận dứt điểm phép sửa. |
| lo2 | Không có lỗi lô được xác nhận | Script L-NONE; P2 xem 2 box (Car OK, Cyclist E8 nhẹ do che khuất); P3 xem 2 box khác (Car và Cyclist OK). Không suy rộng E8 lẻ thành lỗi cả lô. |
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo4 | `quy trình` (hệ số chuẩn hóa Car khi xuất) | Car n=135, median lwh 3,54×1,49×1,27 m, in_table_4_3=0/135; sau scale 1,16 đạt 71/135. P4 xác minh hai box: một box kích thước đạt nhưng E2 lẻ còn lại; box kia OK. |
| lo5 | Không có lỗi lô được xác nhận | P4/P1 kiểm 5 lượt, xác nhận L-NONE; E6 box ma là lỗi lẻ. QC P3: 11 box, 9 OK, 2 E2 nhẹ. |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |

## 4. So với Day 24

Đối chiếu với các điểm yếu của nhóm ở **Day 24** (gán nhãn thủ công 3D trên CVAT):
1. **Lỗi box phải chỉnh:** T1 Day 24 frame s05f44 có 15 box Car: 11 giữ, 3 sửa và 1 xóa; công sửa 6,8 phút so với 19 phút vẽ mới. Tức 4/15 box pre-label cần can thiệp trong mẫu này. Day 25 lo6 có lỗi độ cao đồng hướng trên nhiều box (Car median dz_ground +0,518 m); nhóm sửa một lần toàn lô dz=-0,45 m, batch hết L-Z và QC có 0/9 E2. Day 24 không có phép đo độ cao để kết luận cùng nguyên nhân, chỉ so sánh được loại công việc cần chỉnh.
2. **Box thiếu và box ma:** T1 Day 24 có 5 box vật thật bị bỏ sót và 1 pre-label bị xóa trên frame mẫu. Day 25 cũng ghi nhận lỗi hiện diện/không hiện diện: lo5 có Pedestrian box ma E6 ở s01f40:p29; QC lo6 phát hiện E6 trên cây và E8 bị che. Đây là đối chiếu về hai kiểu lỗi, không coi các mẫu khác ngày là cùng tỉ lệ hay cùng nguyên nhân.
3. **Giới hạn bằng chứng Day 24:** T1 chỉ có số tổng giữ/sửa/xóa/thêm, không có bảng mã E hoặc breakdown theo khoảng cách. Vì vậy không thể khẳng định số lỗi yaw hay lỗi xa cụ thể ở Day 24; phần đối chiếu Day 25 dùng kết quả T1 tổng hợp và nêu rõ giới hạn này.

## 5. Chưa xem

- **Cự ly `> 50 m`:** Không đưa vào thống kê theo quy định `MAX_RANGE = 50 m` vì điểm LiDAR quá thưa, không đủ bằng chứng kết luận lỗi cả lô.
- **Class ít mẫu (`Bus: 2` và `Truck: 8` ở `lo2`; `Pedestrian: 5–13` ở các lô):** Số lượng quá ít để chạy kiểm định thống kê cấp lô (`n < 12–15`), nhóm chỉ kiểm tra chọn lọc khi chấm QC ở T6.
- **Lỗi `E5` (thiếu box), `E4` (sai class) và `E8` (che khuất):** Script không phát hiện trực tiếp được; nhóm chỉ ghi nhận trong phạm vi các box/frame đã mở ở T4 và mẫu QC T6 (≥ 60 box).
- **Độ phủ rule của script:** `rule_size` (`E3`) dùng Bảng 4.3 nới ±15% nên vẫn có box ngoài Bảng 4.3 không bị gắn cờ `E3` (ví dụ `lo4 s04f27:p7`); `flags.csv` chưa xuất ứng viên `E1` (ngược yaw) theo từng box.
- **Lượt CVAT:** `audit_log.csv` ghi 27 lượt opened=Y (lo1=5, lo2=4, lo3=5, lo4=2, lo5=5, lo6=6), dưới trần 40. QC không trừ ngân sách này.
- **Lo1 sau sửa:** Hai Car P3 kiểm còn lệch BEV; một box P2 chưa đủ bằng chứng đo lệch >0,3 m. Báo cáo script hết L-XY nhưng xác nhận CVAT còn giới hạn; nhóm vẫn ghi Release trong diagnosis.
- **Lo6 sau sửa:** Một box xe thật P2 xác nhận cải thiện; một E6 trên cây và một xe thật bị che chưa rõ. QC có 0/9 E2. Không tính box cây là bằng chứng độ cao trên vật thật.
- **Day 24:** Các điểm yếu được đối chiếu định tính với báo cáo T1; không có số đo Day 24 để khẳng định đó là thống kê định lượng.
