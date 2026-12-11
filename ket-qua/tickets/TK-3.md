# TK-3 · Lô lo4 bị thu nhỏ kích thước (L-SIZE) trên toàn bộ class Car

- **Mã:** TK-3
- **Batch:** lo4
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Toàn bộ 135 box `Car` trong `lo4` bị thu nhỏ đồng loạt khoảng `0,86×` ở cả 3 chiều so với các lô còn lại và Bảng 4.3 (`median l × w × h = 3,54 × 1,49 × 1,27 m`, tỉ lệ nằm trong Bảng 4.3 bằng **0,00**).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_size`: `Car n=135`, `median_lwh_car = [3.54, 1.486, 1.274]`, `in_table_4_3_car = 0.0`, trong khi 4 lô sạch `lo1, lo3, lo5, lo6` có trung vị `Car` là `4,05 × 1,73 × 1,49 m` và `in_table_4_3 = 0,53–0,69`); `ket-qua/flags.csv` ghi nhận `48/135` box `Car` vượt quá biên ±15% (`E3`). Riêng `Cyclist` (`in_table_4_3 = 0,97`) và độ cao đáy `Car` (`base = -1,70 m`) bình thường.
- **Ví dụ:** `s04f27:p7` (`Car`, `r=6,5 m`, `lwh = 3,92 × 1,57 × 1,23 m`), `s03f52:p31` (`Car`, `r=6,7 m`, `lwh = 3,73 × 1,63 × 1,23 m`), `s05f09:p5` (`Car`, `r=7,7 m`, `lwh = 4,00 × 1,52 × 1,24 m`).
- **Tác động:** Ảnh hưởng 135/170 box của lô (79,4% toàn lô); nếu Release nguyên bản, 100% box `Car` (135/135) rơi ngoài Bảng 4.3 (`in_table_4_3 = 0,00`, `48/135` vượt biên ±15% `E3`), trung vị nhỏ hơn ~0,51 m chiều dài và ~0,22–0,25 m chiều rộng/cao so với trung vị `Car` của 4 lô còn lại (chưa có nhãn Gold độc lập nên cần xác minh trực tiếp trên CVAT).
- **Đề nghị:** Đội model kiểm tra lại hệ số scale/anchor kích thước riêng cho class `Car` trong cấu hình hậu xử lý khi xuất pre-label `lo4`.
- **Đã làm:** Nhóm đã áp dụng phép co giãn `--class Car --scale-l 1.16 --scale-w 1.16 --scale-h 1.16 --keep-base` vào `ket-qua/lo4_fixed.json` (135 box), đưa trung vị `Car` về `4,11 × 1,72 × 1,48 m`, tỉ lệ trong Bảng 4.3 tăng `0/135 → 71/135` (`0,53`), cờ `E3` giảm `48 → 1`, giữ nguyên `base = -1,70 m`, xóa hoàn toàn cảnh báo `L-SIZE` trong `ket-qua/batch_report_sau_sua.json`; đang chờ P3 kiểm Vòng 2 và P4 xác minh Vòng 3 trên CVAT.
