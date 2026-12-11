# TEAM · Day 25

- Mã nhóm: P3riod
- Lớp: L2

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 202603286 | Dương Quốc Anh | P1 | Phụ trách hướng dẫn, kế hoạch, Git & Slide; giữ task CVAT lo1, lo2 |
| 202603342 | Hoàng Trọng Trà | P2 | Phụ trách script (`batch_checks.py`, `fix_lot.py`), máy chung 6 lô; giữ task CVAT lo3, lo4 |
| 202604066 | Đỗ Tuần Long | P3 | Phụ trách nhật ký, ngân sách, báo cáo lỗi model & phiếu lỗi; giữ task CVAT lo5 |
| 202604039 | Hoàng Quốc Chung | P4 | Phụ trách T1 CVAT, QC ≥ 60 box, quyết định & ghép `present.pdf`; giữ task CVAT lo6 |

## Chia vòng

**Nhóm 3 người**

| Vòng | P1 | P2 | P3 |
| --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5, lo6 |
| 2 · Mở box và sửa | lo5, lo6 | lo1, lo2 | lo3, lo4 |
| 3 · Xác minh sau sửa | lo3, lo4 | lo5, lo6 | lo1, lo2 |

**Nhóm 4 người**

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

**Nhóm 5 người**

| Vòng | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

| Vai trò | Thành viên |
| --- | --- |
| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | P1 · Dương Quốc Anh |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | P2 · Hoàng Trọng Trà |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | P3 · Đỗ Tuần Long |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` | P4 · Hoàng Quốc Chung |
| Thành viên thứ 5: nhắc giờ, đổi vòng, tên tệp, slide | P1 · Dương Quốc Anh (kiêm nhiệm) |

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
