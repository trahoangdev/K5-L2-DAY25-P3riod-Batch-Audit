# TK-4 · Lô lo3 bị ngược hướng đầu–đuôi (L-YAW) trên toàn bộ class Cyclist

- **Mã:** TK-4
- **Batch:** lo3
- **Mức:** nang
- **Trạng thái:** đã sửa và xác minh Vòng 3
- **Kiểu:** L-YAW
- **Hiện tượng:** Toàn bộ 38 box `Cyclist` trong `lo3` bị xoay ngược hướng đầu–đuôi 180° (`dyaw = π`), trong khi class `Car` vẫn đúng hướng (`cyc_opp_car8m = 7/17 = 41,2%` trước sửa).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_yaw`: `cyclist_opposite_car_8m = 7/17 = 41,2%`); `ket-qua/audit_log.csv` (P4 kiểm tra trực tiếp ảnh camera trên 3/3 box `Cyclist` gần xác nhận 100% bị ngược đầu–đuôi 180° và xác minh lại 2 box khác ở Vòng 3 đều OK sau khi xoay).
- **Ví dụ:** `s03f45:p3`, `s03f45:p2`, `s05f24:p9` (P4 thấy Cyclist ngược 180° trên camera); `s04f59:p9` và `s05f24:p30` (hai box khác xác minh OK sau sửa `lo3_fixed.json`).
- **Tác động:** Ảnh hưởng toàn bộ 38/38 box `Cyclist` trong `lo3`; nếu Release nguyên bản, 100% `Cyclist` vi phạm `E1` (ngược hướng > 90°), gây sai hoàn toàn hướng chuyển động dự đoán.
- **Đề nghị:** Đội model kiểm tra lại quy ước góc `yaw` (cộng/trừ `π`) cho riêng class `Cyclist` trong bước hậu xử lý/xuất pre-label.
- **Đã làm:** Nhóm đã áp dụng `--class Cyclist --dyaw 3.14159265` vào `ket-qua/lo3_fixed.json` (38 box), đưa `cyc_opp_car8m` giảm từ `7/17 (41,2%) → 3/17 (17,6%)`, xóa hoàn toàn cảnh báo `L-YAW` trong `ket-qua/batch_report_sau_sua.json`, và đã xác minh 2 box Vòng 3 (`s04f59:p9`, `s05f24:p30`) đều OK.
