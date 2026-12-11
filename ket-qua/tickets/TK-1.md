# TK-1 · Lô lo1 bị lệch vị trí ngang (L-XY) trên toàn lô

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-XY
- **Hiện tượng:** Toàn bộ 220 box trong `lo1` bị dịch ngang hệ thống khoảng `(+0,40 m, -0,35 m)` trên mặt phẳng XY so với cụm điểm LiDAR thực tế (`Cyclist` lệch hệ thống khử hướng tâm `sys_dx = +0,217 m`, `sys_dy = -0,242 m`, `hypot = 0,325 m`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_xy`, `n_cyclist = 64`, `sys_dxy_cyclist = 0,325 m` vượt ngưỡng `0,25 m`, đồng dấu ở cả 2 phía `x+ = +0,221 / x- = +0,212` và `y+ = -0,192 / y- = -0,291`); tìm kiếm lưới trên toàn bộ điểm LiDAR cho thấy dịch `dx = -0,40, dy = +0,35` tăng tổng điểm bên trong box thêm **+50%** (`Car`: `25.086 → 36.316`, `Cyclist`: `5.164 → 8.935`, `Pedestrian`: `156 → 523`).
- **Ví dụ:** `s01f29:p3` (`Cyclist`, `dx = -0,09, dy = -0,70`), `s03f21:p19` (`Cyclist`, `dx = +0,25, dy = -0,54`), `s01f59:p22` (`Cyclist`, `dx = +0,48, dy = -0,32`).
- **Tác động:** Ảnh hưởng toàn bộ 220 box (`142 Car`, `69 Cyclist`, `9 Pedestrian`); nếu Release nguyên bản, đa số box sẽ lệch tâm `> 0,3 m` (`E7`), giảm mạnh IoU BEV và tăng công sửa thủ công.
- **Đề nghị:** Đội model/pipeline kiểm tra lại bước chuyển đổi hệ tọa độ ngang `(x, y)` hoặc offset ngoại tham chiếu khi xuất pre-label cho lô `lo1`.
- **Đã làm:** Nhóm đã áp dụng phép dịch toàn lô `--dx -0.40 --dy 0.35` vào `ket-qua/lo1_fixed.json` (220 box; `Car s03f21:p16` dịch qua ranh 50 m làm tổng box trong 50 m tăng `1.060 → 1.061`), xóa hoàn toàn cảnh báo `L-XY` trong `ket-qua/batch_report_sau_sua.json`. Tuy nhiên, sau khi dịch XY, vùng đo `ground_z` thay đổi khiến `Cyclist` xuất hiện cảnh báo `L-Z` (`median_dz_ground +0,209 → +0,314 m`, `E2 Cyclist 35 → 38`); nhóm chưa tự thêm `dz` để xóa cờ và đang chờ P2 kiểm Vòng 2 / P3 xác minh Vòng 3 trực tiếp trên CVAT.
