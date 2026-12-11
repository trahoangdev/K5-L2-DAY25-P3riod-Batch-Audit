# Báo cáo cá nhân · Day 25

- **Họ và tên:** Dương Quốc Anh
- **MSSV:** 202603286
- **Mã vai:** P1 (Phụ trách hướng dẫn, kế hoạch, điều phối Git & Slide)
- **Nhóm / Lớp:** P3riod · L2

---

## 1. Phần việc cá nhân đã thực hiện

- **T0 · Chuẩn bị & Khởi tạo:** Cài môi trường `.venv` (`cvat-sdk 2.83.0`, `scipy`, `numpy`), kiểm tra `check_setup.py --data data --counts --cvat-url http://localhost:8080`, điền `TEAM.md` và tạo 2 task CVAT `D25-P3riod-lo1`, `D25-P3riod-lo2`.
- **T2 · Kế hoạch & Ngân sách:** Chủ trì soạn và push `ket-qua/audit_plan.md` (4 giả thuyết bác bỏ được bằng số, 5 nhóm chỉ số script, phân bổ 40 lượt soi, quy tắc dừng/kết luận), chạy `labkit --checkpoint plan` PASS; ghi nhận dòng `thay đổi 15:29` khi tinh chỉnh ngưỡng script.
- **T3 · Script đo cả lô:** Phối hợp cùng P2 hoàn thiện 4 hàm `batch_rule_*` (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`) trong `src/batch_checks.py`, xuất `ket-qua/batch_report.json`, `ket-qua/flags.csv`, `ket-qua/script_note.md`, chạy `labkit --checkpoint script` PASS.
- **T4 · Xoay vòng 3 vòng:**
  - *Vòng 1 (`lo1`, `lo2`):* Đọc báo cáo script, phát hiện `lo1` lệch ngang `L-XY` toàn lô (`--dx -0.40 --dy +0.35`, tổng điểm LiDAR trong box tăng +50% từ `30.406 → 45.774`), lập danh sách 5 box ưu tiên (`lo1`: `s03f49:p7`, `s01f29:p13`, `s04f15:p22`; `lo2`: `s04f12:p22`, `s03f33:p12`) bàn giao P2.
  - *Vòng 2 (`lo6`):* Mở 3 box trên CVAT side-view (`s01f43:p19`, `s05f41:p7`, `s01f56:p38`), xác nhận 3/3 box bay cao ~0,5 m khỏi mặt đường (`E2` / `L-Z`), áp dụng `scripts/fix_lot.py --dz -0.45` ra `ket-qua/lo6_fixed.json` và ghi 3 dòng `audit_log.csv`.
  - *Vòng 3 (`lo5`):* Mở xác minh 2 box khác 3 box P4 đã mở (`s04f58:p12` Car `pp_score=0.19` là box ma `E6` lỗi lẻ; `s01f18:p17` Cyclist `pp_score=0.54` OK), chốt xác nhận `lo5` là `L-NONE` giữ bản gốc và ghi 2 dòng `audit_log.csv`.
- **T5 · Báo cáo lỗi model & Phiếu:** Viết phiếu `ket-qua/tickets/TK-2.md` (`lo6` `L-Z`), phối hợp tổng hợp bảng `class × khoảng cách × batch` trong `ket-qua/model_defect_report.md` và rà soát toàn bộ góp ý review của P2.
- **T6–T8 · Điều phối Git, QC & Slide:** Rút mẫu 60 box QC (`seed="P3riod"`, commit `ff7d1e8`), chấm 19 box QC cho `lo1, lo2` (cùng 11 box `lo5` đối chiếu LiDAR), hoàn thiện `ket-qua/prelabel_report.md` theo số liệu thật `s05f44` (`pre → v1`: tiết kiệm 64,2%), chạy `labkit --checkpoint lock` PASS và đẩy tag `lock-d25` lúc 17:24:23 (commit `7413333`); hoàn thiện báo cáo cá nhân + 3 câu Exit Ticket và chạy `labkit --checkpoint submit`.

---

## 2. Phiếu cá nhân (ghi trước T7)

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label giảm công vẽ khung ban đầu nhưng vẫn cần lọc box ma điểm thấp và chỉnh độ cao/kích thước | Sai số lặp trên một số box xa và box có `pp_score` thấp | Đối chiếu đầy đủ với 3 lệnh `prelabel.py cost` trong `prelabel_report.md` |
| Lô của tôi ở vòng 1 (`lo1`, `lo2`) | `lo1`: nghi `L-XY` toàn lô; `lo2`: `L-NONE` (sạch) | `lo1 Cyclist` lệch khử hướng tâm `sys_dxy = 0,325 m` (đồng dấu `x+/x-`, `y+/y-`), dịch `(-0.40, +0.35)` tăng điểm LiDAR +50%; `lo2` không chạm ngưỡng nào | Bàn giao P2 mở 3 box `lo1` + 2 box `lo2` trên CVAT; theo dõi cảnh báo `L-Z Cyclist` phát sinh sau dịch XY |
| Lô của tôi ở vòng 2 (`lo6`) | Xác nhận chắc chắn `L-Z` toàn lô (`E2`), đã sửa `--dz -0.45` | Trên side-view CVAT cả 3/3 box (`s01f43:p19`, `s05f41:p7`, `s01f56:p38`) đáy box bay lơ lửng ~0,5 m khỏi mặt đường, cắt phần gầm/bánh xe | Bàn giao `lo6_fixed.json` cho P2 mở ≥ 2 box khác ở Vòng 3 |
| Lô của tôi ở vòng 3 (`lo5`) | Xác nhận `L-NONE`, giữ nguyên pre-label gốc | `s01f18:p17` (Cyclist, `score=0.54`) ôm đúng cụm điểm sát đất (OK); `s04f58:p12` (Car, `score=0.19`) chỉ là box ma `E6` trên mặt đường trống (lỗi lẻ model) | Giữ nguyên bản gốc, đưa vào rút mẫu QC T6 |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo `L-Z` của starter trên `lo1/lo4 Cyclist` và cảnh báo `L-XY` ngây thơ trên `lo2 Car` | So với `REF_BASE` cố định bị ảnh hưởng bởi độ dốc/cao độ mặt đường thực tế; còn `median(box.x - pts.x)` trên `lo2 Car` bị lệch ngược dấu (`+1,55` vs `-1,19 m`) do LiDAR chỉ quét mặt gần xe | Đã sửa `batch_checks.py` dùng `ctx.ground_z` và trung bình 2 nửa `x+/x-`, `y+/y-`, ghi nhận trong `script_note.md` |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa / đánh lỗi | `lo5 s04f58:p12` (`pp_id=289`, Car) | Chỉ số hình học `(3,84 × 1,70 × 1,47 m, dz_g = +0,15 m)` hoàn toàn bình thường trên script, nhưng khi mở Top/Side/Front trong CVAT mới thấy bên trong không có cụm điểm xe (box ma `E6`, `pp_score=0.19`) | Ghi nhận lỗi lẻ `E6` vào `audit_log.csv` (không kết luận lỗi cả lô) |

**Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:**
- **Phân vân / giới hạn đã tự đối chiếu sau mốc `lock-d25` (`7413333`):** (1) **Phối hợp chốt T1 trước 17:25:** do job #58 nằm trên máy cục bộ P2 nên bản `ket-qua/prelabel_report.md` tại mốc khóa mới ghi đủ hàng `pre → v1` (`tiết kiệm 64,2%`), phần snapshot sau sửa của P2 được bổ sung trung thực trong báo cáo sau khóa; (2) **Giới hạn xác minh `lo1_fixed.json`:** dù phép dịch `(-0,40, +0,35)` tăng điểm LiDAR +50% và xóa cờ `L-XY`, vẫn còn cờ `L-Z` Cyclist `+0,314 m` (vỉa hè) và 2 `Car` P3 xem sau khóa còn nghi lệch BEV; (3) **Nhất quán QC giữa các thành viên:** giữ nguyên toàn bộ tệp đã khóa ở `lock-d25`, không sửa `qc.csv`/`diagnosis.json` và trình bày minh bạch các giới hạn trên trong Slide 4 & `group_report.md`.

---

## 3. Exit ticket

### Câu 1: Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

- **Khác biệt:** **Lỗi một box** (lỗi lẻ, như `E1–E8` rời rạc) chỉ xuất hiện rải rác trên từng box riêng lẻ do nhiễu tự nhiên của model hoặc vật bị che khuất (ví dụ `lo5 s04f58:p12`, `pp_score = 0,19` là box ma `E6` không có xe) — không làm hỏng cả lô và không sửa bằng phép biến đổi chung. Ngược lại, **lỗi cả lô** là cùng một kiểu sai lệch lặp lại đồng nhất (cùng hướng/cùng tỷ lệ) trên cả một class hoặc toàn bộ các box trong lô, lệch rõ so với mặt đất/Bảng 4.3 và các lô còn lại, thường có thể khắc phục hàng loạt bằng một phép dịch, xoay hoặc co giãn trong `scripts/fix_lot.py`.
- **Ví dụ có thể xác minh (`L-Z` trên `lo6`):** Trong `ket-qua/batch_report.json`, `lo6` có `Car (n=128)` với trung vị đáy `median_base = -1,23 m` và độ lệch so với mặt đất quanh box `median_dz_ground = +0,518 m` (`91/128 = 71,1%` box dính cờ `E2`), `Cyclist (n=59)` có `median_dz_ground = +0,555 m` (trong khi 5 lô còn lại có `Car median_dz_ground` chỉ `+0,049` đến `+0,143 m`). Người khác có thể chạy lại `python src/batch_checks.py data` và mở side-view 3 box `s01f43:p19`, `s05f41:p7`, `s01f56:p38` trong `lo6` để thấy rõ đáy box bay cao hơn mặt đường ~0,5 m.

### Câu 2: Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

- **Bằng chứng giữ hay hoàn tác:** Chỉ **giữ** `lo<n>_fixed.json` khi đồng thời thỏa mãn 2 bằng chứng: **(1)** chạy lại `batch_checks.py --fixed ket-qua` cho thấy chỉ số lỗi giảm rõ rệt, cảnh báo lỗi cả lô biến mất và không làm xấu các tiêu chí khác; **(2)** mở trực tiếp trong CVAT ở Vòng 3 trên **ít nhất 2 box khác** (chưa từng mở ở Vòng 2, tốt nhất do thành viên khác kiểm độc lập) xác nhận box ôm sát vật thể và mặt đất hơn bản gốc. Nếu chỉ số tệ hơn hoặc box xác minh xấu đi (ví dụ lệch tâm/bay cao hơn gốc), phải **hoàn tác ngay**, bỏ file thử ra khỏi `ket-qua/` và ghi rõ vào `fix_log.csv`.
- **Ví dụ chỉ số trước/sau và cách xác minh (`lo6`, sửa `--dz -0.45`):**
  - *Trước sửa:* `Car median_base = -1,23 m`, `median_dz_ground = +0,518 m`, `E2 Car = 91/128`; `Cyclist median_dz_ground = +0,555 m` (`batch_report.json` cảnh báo `L-Z`).
  - *Sau sửa (`lo6_fixed.json`):* `Car median_base = -1,68 m`, `median_dz_ground = +0,068 m`, `E2 Car` giảm còn `35/128`; `Cyclist median_dz_ground = +0,105 m` (`batch_report_sau_sua.json` chuyển về `L-NONE`).
  - *Cách xác minh trên box khác:* Nạp `lo6_fixed.json` lên task CVAT kiểm chứng và để thành viên Vòng 3 (P2) mở độc lập **2 box khác hoàn toàn** 3 box Vòng 2 của P1 (ví dụ `s04f47:p5` Car `pp_id=527` và `s03f57:p23` Cyclist `pp_id=152`), kiểm tra trực tiếp góc nhìn bên (side view) xem đáy box đã chạm đúng mặt đường và ôm trọn bánh xe hay chưa trước khi chốt giữ file sửa.

### Câu 3: Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

- Nhóm xem hết toàn bộ **7 box** đủ điều kiện của lô đó (lệnh `qc_sample.py draw` tự lấy hết 7 box và bù từ các lô khác cho đủ 60 box), chọn quyết định **`Hold`** và **giữ nguyên `Hold` cho tới lúc nộp cuối (`submit-d25`)**.
- Ghi rõ lý do thiếu mẫu vào trường **`qc_shortfall`** (ví dụ `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`) kèm nguyên nhân gốc **`root_cause`** (`nhãn`, `model`, `cảm biến` hoặc `quy trình`) trong tệp **`ket-qua/diagnosis.json`**, đồng thời ghi số box thực tế đã kiểm và lý do giữ `Hold` vào **`ket-qua/decision.md`**.
