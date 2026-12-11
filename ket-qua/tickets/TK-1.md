# TK-1 · Lo1 có dấu hiệu lệch ngang L-XY; xác nhận sau sửa còn chưa thống nhất

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** nang
- **Trạng thái:** theo dõi sau sửa; quyết định nhóm Release
- **Kiểu:** L-XY
- **Hiện tượng:** Toàn bộ 220 box trong `lo1` bị dịch ngang hệ thống khoảng `(+0,40 m, -0,35 m)` trên mặt phẳng XY so với cụm điểm LiDAR thực tế (`Cyclist` lệch hệ thống khử hướng tâm `sys_dx = +0,217 m`, `sys_dy = -0,242 m`, `hypot = 0,325 m`).
- **Bằng chứng:** `batch_report.json` báo `sys_dxy_cyclist=0,325 m` (n=64), vượt ngưỡng 0,25 m; grid search dịch `dx=-0,40, dy=+0,35` làm tổng điểm trong box tăng 30.406→45.774 (+50%). Tuy nhiên, P2 Vòng 2 xác nhận hai box Cyclist là E6 trên cây và một Car chưa đủ bằng chứng kết luận lệch >0,3 m. P3 Vòng 3 xem hai Car thật trên bản sửa: cả hai còn lệch BEV dù side view ổn. Vì vậy kết quả mở box chưa xác nhận dứt điểm phép sửa toàn lô.
- **Ví dụ:** `s01f29:p33` (pp_id=978, Car, sau sửa còn lệch BEV; side view OK), `s01f59:p11` (pp_id=480, Car, sau sửa còn lệch BEV; side view OK); hai ví dụ trước sửa của P2 là `s01f29:p37` và `s05f39:p23` (Cyclist E6 trên cây).
- **Tác động:** Ảnh hưởng toàn bộ 220 box (`142 Car`, `69 Cyclist`, `9 Pedestrian`); nếu Release nguyên bản, đa số box sẽ lệch tâm `> 0,3 m` (`E7`), giảm mạnh IoU BEV và tăng công sửa thủ công.
- **Đề nghị:** Đội model/pipeline kiểm tra lại bước chuyển đổi hệ tọa độ ngang `(x, y)` hoặc offset ngoại tham chiếu khi xuất pre-label cho lô `lo1`.
- **Đã làm:** Áp dụng `dx=-0,40, dy=+0,35` lên 220 box; báo cáo batch sau sửa hết L-XY nhưng Cyclist có cảnh báo ground delta +0,314 m. Diagnosis nhóm chọn Release. Log CVAT sau sửa ghi hai Car P3 vẫn lệch BEV; do đó phiếu giữ ghi chú về giới hạn xác minh, không tuyên bố mọi box đã căn chuẩn.
