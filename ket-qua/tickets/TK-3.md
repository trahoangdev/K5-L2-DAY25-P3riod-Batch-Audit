# TK-3 · Lô lo4 bị thu nhỏ kích thước (L-SIZE) trên toàn bộ class Car

- **Mã:** TK-3
- **Batch:** lo4
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Toàn bộ 135 box `Car` trong `lo4` bị thu nhỏ đồng loạt khoảng `0,86×` ở cả 3 chiều so với các lô còn lại và Bảng 4.3 (`median l × w × h = 3,54 × 1,49 × 1,27 m`, tỉ lệ nằm trong Bảng 4.3 bằng **0,00**).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_size`: `Car n=135`, `median_lwh_car = [3.54, 1.486, 1.274]`, `in_table_4_3_car = 0.0`, trong khi 4 lô sạch `lo1, lo3, lo5, lo6` có trung vị `Car` là `4,05 × 1,73 × 1,49 m` và `in_table_4_3 = 0,53–0,69`); `ket-qua/flags.csv` ghi nhận `48/135` box `Car` vượt quá biên ±15% (`E3`). Riêng `Cyclist` (`in_table_4_3 = 0,97`) và độ cao đáy `Car` (`base = -1,70 m`) bình thường.
- **Ví dụ:** `s04f27:p7` (`Car`, `r=6,5 m`, `lwh = 3,92 × 1,57 × 1,23 m`), `s03f52:p31` (`Car`, `r=6,7 m`, `lwh = 3,73 × 1,63 × 1,23 m`), `s05f09:p5` (`Car`, `r=7,7 m`, `lwh = 4,00 × 1,52 × 1,24 m`).
- **Tác động:** Ảnh hưởng 135/170 box của lô (79,4% toàn lô); nếu Release nguyên bản, 100% box `Car` bị nhỏ hơn thân xe thực tế trên 0,2 m ở mỗi cạnh, khiến mọi box đều bị tính là phải sửa.
- **Đề nghị:** Đội model kiểm tra lại hệ số scale/anchor kích thước riêng cho class `Car` trong cấu hình hậu xử lý khi xuất pre-label `lo4`.
- **Đã làm:** Nhóm đã áp dụng phép co giãn `--class Car --scale-l 1.16 --scale-w 1.16 --scale-h 1.16 --keep-base` vào `ket-qua/lo4_fixed.json` (135 box), đưa trung vị `Car` về `4,11 × 1,72 × 1,48 m`, `in_table_4_3` tăng `0,00 → 0,53`, giữ nguyên `base = -1,70 m`, xóa hoàn toàn cảnh báo `L-SIZE` trong `ket-qua/batch_report_sau_sua.json`.
