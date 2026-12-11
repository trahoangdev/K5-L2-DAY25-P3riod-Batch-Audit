# Quyết định cho 6 batch · Nhóm P3riod

Seed QC: `random.seed("P3riod")` · lệnh: `python scripts/qc_sample.py draw data --group P3riod --fixed ket-qua --out ket-qua/qc.csv` · số box: 60

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
| --- | --- | --- | ---: | ---: | --- | --- |
| lo1 | Release | L-XY (đã sửa `dx=-0,40, dy=+0,35`) | *(chờ gom QC P1)* | *(chờ gom QC P1)* | quy trình | Đã xóa `L-XY`, tổng điểm trong box 30 406 → 45 774 (+50%); cờ `L-Z` Cyclist sau sửa do vỉa hè cao hơn mặt đường |
| lo2 | Release | L-NONE | *(chờ gom QC P1)* | *(chờ gom QC P1)* | — | Script `L-NONE` trên mọi chỉ số; P2 soi 2 box không thấy lỗi hình học hệ thống |
| lo3 | Release | L-YAW Cyclist (đã sửa `dyaw=+3,1416`) | *(chờ gom QC P2)* | *(chờ gom QC P2)* | quy trình | `cyc_opp_car8m` giảm 7/17 (41,2%) → 3/17 (17,6%), về `L-NONE`; 2/2 box xác minh sau sửa đúng hướng |
| lo4 | Release | L-SIZE Car (đã sửa `scale=1,16 --keep-base`) | *(chờ gom QC P2)* | *(chờ gom QC P2)* | quy trình | Car `lwh` về `4,11×1,72×1,48 m`, `in_table_4_3` 0,00 → 0,53, cờ E3 48 → 1, về `L-NONE` |
| lo5 | Release | L-NONE | *(chờ gom QC P3)* | *(chờ gom QC P3)* | — | Script `L-NONE`; P4 (3 box) + P1 (2 box) xác nhận sạch cả lô, chỉ có lỗi lẻ E6 (box ma nhận nhầm cây/mặt đường) |
| lo6 | Release | L-Z toàn lô (đã sửa `dz=-0,45`) | 3 (đều là E6 lẻ trên bụi cây/thân cây, 0 E2) | 0 | quy trình | `batch_report_sau_sua.json` về `L-NONE`, E2 Car 91 → 35; QC 9 box có 0 lỗi E2, 2/2 xe thật sát mặt đường (`dz=+0,04..+0,08 m`). `qc_sample summary` gợi ý Rework do 3/9 là E6 lẻ của model PointPillars trên bụi cây (tương tự các lô khác), nhóm chọn **Release** theo đúng luật README (lỗi lẻ model ghi phiếu lỗi, không làm hỏng lô) |

Luật quyết định nhóm dùng: Giữ đúng luật trong README (xét trên tệp cuối `final_file` sau sửa: chỉ Rework nếu vẫn còn lỗi cả lô lặp trên một class lệch rõ so với các lô khác; lỗi lẻ như box ma `E6` trên bụi cây xuất hiện chung ở mọi lô PointPillars được ghi vào báo cáo lỗi model & phiếu lỗi, không giữ Hold/Rework lô đã gỡ xong lỗi cả lô).
