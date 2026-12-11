# TK-2 · Lô lo6 bị nâng độ cao đáy box (L-Z) trên toàn lô

- **Mã:** TK-2
- **Batch:** lo6
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 192 box trong `lo6` (cả `Car`, `Cyclist`, `Pedestrian` trên cả 6 frame) đều bay cao hơn mặt đường khoảng `+0,45–0,55 m` (`Car median_dz_ground = +0,518 m`, `Cyclist = +0,555 m`, `135/192 = 70,3%` box dính cờ `E2`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_base`: `Car n=128, median_base = -1,23 m, median_dz_ground = +0,518 m`; `Cyclist n=59, median_base = -0,89 m, median_dz_ground = +0,555 m`); `ket-qua/audit_log.csv` dòng 2–4 (P1 đã mở 3/3 box trên CVAT side-view thấy rõ đáy box bay lơ lửng trên mặt đường và cắt mất phần gầm/bánh xe).
- **Ví dụ:** `s01f43:p19` (`pp_id=996`, Car, `r=6,4 m`, `dz_g = +0,56 m`), `s05f41:p7` (`pp_id=500`, Car, `r=6,3 m`, `dz_g = +0,57 m`), `s01f56:p38` (`pp_id=388`, Cyclist, `r=15,2 m`, `dz_g = +1,04 m`).
- **Tác động:** Ảnh hưởng toàn bộ 192 box (`128 Car`, `59 Cyclist`, `5 Pedestrian`); nếu Release nguyên bản, 70,3% box vi phạm `E2` (> 0,3 m), gây sai lệch cao độ nghiêm trọng cho bài toán 3D.
- **Đề nghị:** Đội model kiểm tra lại tham số độ cao cảm biến LiDAR (`z_offset`) hoặc bước ước lượng mặt phẳng đường trước khi suy luận pre-label.
- **Đã làm:** Nhóm đã áp dụng phép dịch toàn lô `--dz -0.45` vào `ket-qua/lo6_fixed.json` (192 box), đưa `Car median_base` về `-1,68 m` (`dz_g ≈ +0,068 m`), xóa hoàn toàn cảnh báo `L-Z` trong `ket-qua/batch_report_sau_sua.json`; đã bàn giao P2 xác minh Vòng 3 trên CVAT.
