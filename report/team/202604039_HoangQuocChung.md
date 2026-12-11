# Báo cáo cá nhân · Day 25 · Hoàng Quốc Chung · P4

- **MSSV:** `202604039` · **Mã vai:** `P4` · **Nhóm:** `P3riod` · **Lớp:** `L2`
- **Hồ sơ T1–T6 tại mốc khóa `lock-d25`:** commit `7413333899356cca9f5aa70639b78a65816a69bb`
- **Tài liệu liên quan:** [TEAM.md](../../TEAM.md) · [Báo cáo nhóm](group_report.md) · [Báo cáo P2](202603342_HoangTrongTra.md) · [Báo cáo P3](202604066_DoTuanLong.md) · [Slide nhóm](../../ket-qua/present.pdf)

---

## 1. Phần việc đã thực hiện và bằng chứng

| Chặng | Lô / Hạng mục | Việc P4 thực hiện & Bằng chứng |
| --- | --- | --- |
| T0 | Môi trường & task `lo6` | Giải mã gói `d25-lots.enc` vào `data/`, kiểm tra `check_setup.py --cvat-url http://localhost:8080` PASS; tạo task CVAT gốc `D25-P3RIOD-lo6` (192 cuboid) và task bản sửa `D25-P3RIOD-lo6-FIXED`. |
| T1 | Đo mốc đối chiếu (`s05f44`) | Được phân công xử lý 10 box đầu trên CVAT, nhưng task/job #58 nằm trên CVAT local máy P2 (`localhost:8080`) nên không truy cập từ xa được trước hạn 17:25. P2 đã hoàn thiện lượt sửa 10 box, lưu snapshot thật (`t1_final.csv`) và 3 phép đo `cost` (`0,5 / 6,8 / 6,8`) sau khóa, giữ nguyên `ket-qua/prelabel_report.md` tại mốc khóa và lưu đầy đủ trong [báo cáo P2](202603342_HoangTrongTra.md). |
| T2–T3 | Rà soát kế hoạch & script | Rà soát điều kiện dừng/kết luận trong `ket-qua/audit_plan.md` và đối chiếu số liệu `ket-qua/batch_report.json`, `ket-qua/flags.csv` trên cả 6 lô. |
| T4 · Vòng 1 | `lo6` (đọc script) | Phân tích `batch_report.json` và `flags.csv`: phát hiện `lo6` bị `L-Z` trên cả 6 frame và cả 3 class (`Car` $n=128$: `median_base = -1,230 m`, `dz_ground = +0,518 m`, `91/128` cờ `E2`; `Cyclist` $n=59$: `dz_ground = +0,555 m`, `40/59` cờ `E2`; `Pedestrian` $n=5$: `dz_ground = +0,873 m`). Quét LiDAR xác định tối ưu `dz = -0,45 m` (điểm trong box tăng `40 497 → 45 884`, `E2` Car giảm `91 → 35`). Chọn 3 box đại diện (`s01f43:p19`, `s05f41:p7`, `s01f56:p38`) bàn giao P1 mở xác nhận Vòng 2. |
| T4 · Vòng 2 | `lo5` (mở & kiểm định) | Mở 3 box trên CVAT và ghi `ket-qua/audit_log.csv` (`pass=2`, `reviewer=P4`): `s05f19:p33` (`Car`, `pp_id=868`) `OK`, `s02f33:p28` (`Cyclist`, `pp_id=861`) `OK`, `s01f40:p29` (`Pedestrian`, `pp_id=634`) là box ma `E6` nhận nhầm cây thành người đi bộ (giải thích cờ `E2` ở Pedestrian). Kết luận `lo5` là `L-NONE`, giữ pre-label gốc. |
| T4 · Vòng 3 | `lo4` & `lo3` (xác minh & sửa) | **Xác minh `lo4_fixed.json` (`--class Car --scale 1.16 --keep-base`):** soi 2 box mới (`s02f27:p9` `OK`, điểm `376 → 751`, `dz_g = +0,13 m`; `s04f07:p6` kích thước ôm thân xe tốt, điểm `2 424 → 4 404`, còn `E2` lẻ `+0,37 m` có sẵn từ bản gốc) → giữ bản sửa. **Xác nhận & sửa `lo3` (`L-YAW`):** đối chiếu ảnh camera xác nhận 3/3 `Cyclist` (`s03f45:p3`, `s03f45:p2`, `s05f24:p9`) quay ngược 180° trong khi `Car` đúng hướng; áp `fix_lot.py --class Cyclist --dyaw 3.14159265` xuất `ket-qua/lo3_fixed.json` (38 box), kéo `cyc_opp_car8m` từ `7/17 (41,2%) → 3/17 (17,6%)` (`L-NONE`), và xác minh 2 box khác (`s04f59:p9`, `s05f24:p30`) đúng hướng. Ghi tổng cộng **10/23 lượt** trong `audit_log.csv` khóa. |
| T6 | QC `lo6`, `decision.md`, `diagnosis.json` | Chấm đủ **9/9 box** QC `lo6` trên đúng bản khóa `lo6_fixed.json`: **0/9 lỗi `E2`**, 2/2 xe thật (`s01f43:p10` `dz=+0,08 m`, `s02f34:p11` `dz=+0,04 m`) sát mặt đường; 3 lỗi `chinh` đều là `E6` box ma trên bụi cây/thân cây và 4 lỗi `nhe` (`3 E6`, `1 E8`). Soạn `ket-qua/diagnosis.json` và `ket-qua/decision.md` (`random.seed("P3riod")`) đúng hạn `lock-d25`. |
| T7–T8 | Slide & báo cáo cá nhân | Tổng hợp nội dung từ P1, P2, P3 và hồ sơ khóa để ghép, xuất **`ket-qua/present.pdf`** đủ 5 slide (chỉ bảng, biểu đồ, sơ đồ; không ảnh VF/CVAT/BEV) và hoàn thiện báo cáo cá nhân này. |

---

## 2. Phiếu cá nhân & tự đối chiếu

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì / giới hạn |
| --- | --- | --- | --- |
| T1 · Frame `s05f44` | Pre-label giảm thao tác ban đầu nhưng bản khóa chưa có snapshot sau sửa | Bản bổ sung sau khóa của P2: sửa 2/10 box đầu (`pp2` thiếu chiều dài `3,05 → 3,85 m`, `pp4` thiếu `occluded`), `cost` so với `day24_v1` còn `6,8` (11 giữ, 3 sửa, 1 xóa, 5 thêm) | Còn 5 box chưa xem và chưa vẽ đủ vật bị bỏ sót (vd. xe tải xanh trên `cam07`); không coi `96,7%` là tiết kiệm trên nhãn hoàn chỉnh. |
| Vòng 1 · `lo6` | Nghi lỗi **`L-Z`** toàn lô bay cao `~0,45–0,52 m` | `Car` `dz_ground = +0,518 m` (`91/128` cờ `E2`), `Cyclist` `+0,555 m` (`40/59` `E2`); quét LiDAR tối ưu tại `dz = -0,45 m` | Cần xác nhận bằng side-view CVAT và ảnh camera `Cyclist` (do `cyc_opp_car8m = 37%` sát ngưỡng `40%`). |
| Vòng 2 · `lo5` | **`L-NONE`** (sạch lỗi cả lô, giữ gốc) | `s05f19:p33` (`Car`) và `s02f33:p28` (`Cyclist`) `OK`; `s01f40:p29` (`Pedestrian`) là box ma `E6` nhận nhầm cây | Không dùng cờ `E2` trên box ma thực vật để kết luận `L-Z`; P1 xác minh thêm Vòng 3 (1 OK, 1 E6 lẻ) và QC P3 `9 OK + 2 E2 nhe`. |
| Vòng 3 · `lo4`, `lo3` | Giữ `lo4_fixed.json` (`L-SIZE` Car) và `lo3_fixed.json` (`L-YAW` Cyclist) | `lo4`: `in_table_4_3` `0/135 → 71/135`, `E3` `48 → 1`, `s02f27:p9` OK. `lo3`: `3/3` Cyclist camera ngược 180°, sau `+π` `cyc_opp_car8m` `7/17 → 3/17`, `2/2` box mới đúng hướng | Cả hai lô vẫn còn lỗi lẻ `E6` trên cây/rào và `E2` lẻ (`s04f07:p6`); không đồng nhất `L-NONE` sau sửa với sạch 100% mọi box. |
| Cảnh báo script cho là nhầm | Cờ `L-Z` Cyclist trên `lo1_fixed` (`+0,314 m`) và `E2` Pedestrian `lo5` (`+0,494 m`) | Ở `lo1`, làn xe đạp nằm trên vỉa hè cao hơn mặt đường (vòng `ground_z` bám mặt đường thấp hơn); ở `lo5`, `s01f40:p29` là box ma `E6` trên thân cây | Luôn kiểm tra vật thật và cao độ nền cục bộ trước khi kết luận `L-Z`. |
| Quyết định tôi đã đổi sau khi mở box / camera | Đổi từ phân vân sang chốt **`lo3` bị `L-YAW` trên `Cyclist`** | Ban đầu chỉ mới có tỷ lệ `7/17` và 2 box chưa thống nhất (`802` vs `957`); sau khi kiểm trực tiếp ảnh camera các `Cyclist` gần (`8,3–14,3 m`), 100% đầu cuboid chỉ ngược ra đuôi xe trong khi `Car` đúng hướng | Cần ưu tiên chọn box gần (`≤ 15 m`) có ảnh camera rõ khi xác nhận hướng đầu–đuôi. |

**Điều tôi bỏ sót & còn phân vân (tự đối chiếu trước khi nhận đáp án chính thức Coach):**
1. **Phối hợp chốt T1 trước mốc khóa:** Việc để job #58 trên máy cục bộ P2 mà không đồng bộ sớm khiến `ket-qua/prelabel_report.md` tại mốc `lock-d25` thiếu snapshot sau sửa (dù P2 đã tái lập đầy đủ sau khóa trong báo cáo cá nhân).
2. **Bằng chứng xác minh `lo1_fixed` và `lo6_fixed` chưa đồng nhất 100%:** Ở `lo1`, dù điểm LiDAR tăng `30 406 → 45 774 (+50%)` và hết cờ `L-XY`, vẫn còn cờ `L-Z` Cyclist `+0,314 m` và 2 `Car` P3 xem sau khóa còn nghi lệch BEV. Ở `lo6`, vòng 3 của P2 mới có 1 xe thật đạt rõ ràng (`+0,490 → +0,040 m`), 1 `E6` cây và 1 xe bị rào che, cần kết hợp thêm 2 xe thật `OK` trong QC P4 (`+0,04/+0,08 m`, `0/9 E2`) mới đủ cơ sở giữ **Release**.
3. **Bất đồng quan sát QC sau khóa:** Ở `lo3/lo4`, bản QC khóa ghi `1/10` và `4/11` lỗi `chinh`, trong khi lượt soi bổ sung sau khóa của P2 ghi `4/10` và `6/11` `E6 chinh` (khác 12/21 dòng). Nhóm giữ nguyên `qc.csv` và `diagnosis.json` đã khóa (không tạo `verdict_revised.json` khi chưa có đáp án Coach / biên bản phản biện T8) và trình bày minh bạch giới hạn này trên Slide 4.

---

## 3. Exit Ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - **Lỗi một box (lỗi lẻ `E1–E8`)** xuất hiện rải rác trên từng box riêng biệt do sai số tự nhiên của model (ví dụ `lo5 s01f40:p29` nhận nhầm cây thành `Pedestrian` — mã `E6`, hoặc `lo4 s04f07:p6` còn `E2` lẻ `+0,37 m` có sẵn từ gốc); chúng cần ghi vào phiếu lỗi model nhưng không làm hỏng cả lô.
   - **Lỗi cả lô (`L-*`)** là sai lệch hệ thống lặp lại cùng kiểu, cùng chiều trên phần lớn hoặc toàn bộ một class (hoặc cả lô), lệch rõ so với các lô còn lại của cùng model và thường sửa được bằng một phép biến đổi chung (`scripts/fix_lot.py`).
   - **Ví dụ minh họa (`L-Z` ở `lo6`):** Trong `ket-qua/batch_report.json` (`batch_rule_base`), `lo6` có `Car` ($n=128$) đạt `median_base = -1,230 m` (chuẩn VF `-1,74 m`), `median_dz_ground = +0,518 m`, `91/128` box dính cờ `E2` (`71,1%`); `Cyclist` ($n=59$) đạt `median_dz_ground = +0,555 m` (`40/59` cờ `E2`), cao hơn hẳn 5 lô còn lại (`Car dz_ground` chỉ `+0,049` đến `+0,143 m`). Người khác chỉ cần chạy `python src/batch_checks.py data` và kiểm tra side-view 3 box (`s01f43:p19`, `s05f41:p7`, `s01f56:p38`) là xác minh được ngay.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - **Tiêu chí giữ hay hoàn tác:** Chỉ giữ `lo<n>_fixed.json` khi có đồng thời: **(i)** chỉ số trong `batch_report_sau_sua.json` hết cảnh báo `L-*` và cải thiện rõ (giảm cờ `E*`, tăng độ khớp cụm điểm LiDAR), **và (ii)** khi mở trực tiếp ít nhất **2 box vật thật khác** (không trùng các box đã mở để chẩn đoán ở vòng trước) trên đúng phiên bản đã sửa, cả hai đều xác nhận cải thiện thật và không phát sinh lệch mới. Nếu chỉ số tệ hơn hoặc box xác minh xấu đi thì phải **hoàn tác ngay** (bỏ khỏi `ket-qua/`). Trường hợp chưa đủ bằng chứng hoặc đã qua mốc khóa `lock-d25`, giữ nguyên bản khóa và chỉ cập nhật phán quyết qua `verdict_revised.json` nếu có đủ số liệu phản biện.
   - **Ví dụ trước và sau sửa (`lo3` · `L-YAW` trên `Cyclist`):**
     - *Trước sửa:* `cyc_opp_car8m = 7/17 (41,2%)` trong `batch_report.json`; 3 box soi ảnh camera (`s03f45:p3`, `s03f45:p2`, `s05f24:p9`) đều quay ngược đầu–đuôi 180°.
     - *Sau sửa (`--class Cyclist --dyaw 3.14159265` trên 38 `Cyclist`):* `cyc_opp_car8m` giảm xuống **`3/17 (17,6%)`**, `batch_report_sau_sua.json` chuyển về `L-NONE`.
     - *Xác minh trên 2 box khác:* mở `s04f59:p9` (`pp_id=49`, `cam06`) và `s05f24:p30` (`pp_id=212`, `cam08`) — chưa từng mở lúc chẩn đoán — đều cho thấy đầu cuboid quay đúng hướng đầu xe đạp/xe máy trên ảnh camera (đồng thời 2 `Cyclist` độc lập trong mẫu QC của P2 là `s05f12:p17` và `s05f24:p9` cũng xác nhận đúng hướng).

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Kiểm hết toàn bộ **7 box** đủ điều kiện của lô đó (bù thêm từ các lô khác cho đủ tổng 60 box trong `ket-qua/qc.csv`, tuyệt đối không nhân bản dòng để ép đủ 8).
   - Chọn quyết định **`Hold`** và giữ nguyên `Hold` đến khi nộp cuối `submit-d25` (không đổi trong `verdict_revised.json`).
   - Ghi rõ lý do thiếu mẫu vào trường **`"qc_shortfall"`** của lô đó trong **`ket-qua/diagnosis.json`** (ví dụ `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`) kèm `"root_cause"` hợp lệ (`nhãn`, `model`, `cảm biến` hoặc `quy trình`), đồng thời ghi seed QC, số box thực tế và lý do chọn `Hold` trong **`ket-qua/decision.md`**.
