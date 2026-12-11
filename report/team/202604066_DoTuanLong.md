# Báo cáo cá nhân · Đỗ Tuần Long · P3

- MSSV: **202604066** · nhóm **P3riod** · lớp **L2**.
- Hồ sơ T1–T6 tại tag `lock-d25`: `7413333899356cca9f5aa70639b78a65816a69bb`.
- Báo cáo này hoàn thiện sau khóa. Kết quả bổ sung được ghi rõ bên dưới và lưu trong [báo cáo nhóm](group_report.md); không coi là bằng chứng đã có trước hạn.
- Đã soạn nội dung Slide 1–2, lời trình bày và hai câu chất vấn. Chưa có đáp án chính thức Coach hoặc biên bản T8 trong nguồn hiện có; phần đối chiếu đáp án và chất vấn thực tế chưa thể ghi là hoàn thành.

## 1. Phần việc và kết quả

| Phần | Đóng góp / tình trạng có bằng chứng |
| --- | --- |
| T0 | Chuẩn bị dữ liệu local và task lo5 để kiểm định. |
| T1 | Được phân công phối hợp P4 ghi 10 box đầu. Sử dụng kết quả tổng hợp T1 của nhóm; chưa có nhật ký riêng chứng minh tôi đã ghi đủ 10 box trước khóa. Báo cáo T1 khóa còn thiếu hai phép so sánh với snapshot sửa tay. |
| T2 | Đề xuất phân bổ 40 lượt: lo1–lo4 mỗi lô 7; lo5–lo6 mỗi lô 6. Kế hoạch tại `ket-qua/audit_plan.md`. |
| T3 | Đọc thống kê sáu lô và flags, chọn các ứng viên cần xác nhận; phân biệt cờ script với lỗi thật. |
| T4 | Đọc lo5 ở Vòng 1. Được phân công Vòng 2 lo3/lo4; bằng chứng xác nhận và sửa hai lô này trong log khóa do P4 ghi. Sau khóa, tôi xem hai Car lo1 còn lệch BEV và hai box lo2 ổn; chi tiết ở mục 3. |
| T5 | Tổng hợp báo cáo model, rà bốn phiếu TK. Bản chỉnh sau khóa được lưu trong phụ lục báo cáo nhóm; các tệp T5 hiện hành đã trở về đúng bản khóa. |
| T6 | QC lo5 có 11 dòng mang reviewer P3: 9 OK, 2 E2 nhẹ. Không có mẫu bù riêng mang P3 trong QC khóa. |
| T7–T8 | Đã chuẩn bị Slide 1–2, lời nói, hai câu chất vấn và ba câu Exit Ticket. Chưa có bằng chứng đã trình bày, nhận đáp án Coach hoặc nộp LMS. |

## 2. Phiếu cá nhân và đối chiếu bằng chứng

Bảng này được tổng hợp sau khóa từ nguồn hiện có, không phải phiếu đã ghi trước khi công bố đáp án.

| Phần | Kết luận / quan sát | Bằng chứng | Cần xem thêm / giới hạn |
| --- | --- | --- | --- |
| T1 | Mẫu có box cần sửa, xóa và vật bị bỏ sót | Frame s05f44: 11 giữ, 3 sửa, 1 xóa, 5 thêm khi so pre-label với Day 24 v1; công 6,8 so với 19,0, tiết kiệm 64,2% | Không coi v1 là snapshot sửa tay. Hai phép cost còn thiếu tại khóa; chưa có mã lỗi riêng cho từng box Day 24. |
| Vòng 1 · lo5 | Script L-NONE không bảo đảm mọi box đều đúng | P4/P1 kiểm 5 lượt: 3 OK, 2 E6; QC lo5 có 2 E2 nhẹ | Các lượt xem ban đầu của tôi từng nhận ba Car là box ma chỉ là quan sát riêng, chưa có trong audit khóa; không cộng vào bộ đếm khóa. |
| Vòng 2 · lo3/lo4 | Kết quả nhóm hỗ trợ sửa yaw Cyclist lo3 và scale Car lo4 | P4 xác nhận camera lo3 và kiểm hai box sau sửa; hai box lo4 kiểm kích thước cải thiện, một box còn E2 lẻ | Không nhận các lượt P4 là lượt P3; số liệu script chưa chứng minh từng box của cả class sai. |
| Vòng 3 · lo1/lo2 | Hai Car lo1 còn lệch BEV, side view ổn; Car và Cyclist lo2 ổn | Bốn quan sát sau khóa ở mục 3 | Chưa có số đo độ lệch lo1 trước/sau trên cùng vật; không suy ra phép dịch làm xấu hơn chỉ từ việc còn lệch. |
| Cảnh báo có thể nhầm | E2 trên box ma không chứng minh độ cao của vật thật | Lo5 có E6 nhận nhầm cây/mặt đường; P2 lo1 có hai Cyclist E6 trên cây | Phải xem camera để xác nhận vật thật trước khi dùng đáy box suy luận L-Z. |
| Box xem kỹ cần đổi đánh giá | Tôi không giữ đánh giá “ổn” cho hai Car lo1 sau khi thấy lệch BEV | s01f29:p33 và s01f59:p11 | Quan sát này bổ sung sau khóa; chưa đủ số đo để xác nhận mức E7 nhẹ/chính/nặng. |

## 3. Bốn lượt P3 bổ sung sau khóa

Các dòng dưới được lưu trong snapshot audit ở phụ lục báo cáo nhóm. `audit_log.csv` hiện hành giữ 23 dòng tại khóa, không chứa bốn dòng này.

| Lô | Frame:box_id | Nhận diện | Kết quả người soi báo |
| --- | --- | --- | --- |
| lo1 | s01f29:p33 | Car, pp_id=978 | Vật thật; còn lệch BEV, side view ổn; đã ghi trong bản bổ sung là trên lo1_fixed. |
| lo1 | s01f59:p11 | Car, pp_id=480 | Vật thật; còn lệch BEV, side view ổn; đã ghi trong bản bổ sung là trên lo1_fixed. |
| lo2 | s03f33:p12 | Cyclist; nguồn không có pp_id | Ổn theo người soi. |
| lo2 | s04f12:p22 | Car; nguồn không có pp_id | Ổn theo người soi. |

Lo2 nhận diện bằng frame và thứ tự pN trong prelabel gốc. Số Object ID của CVAT ở instance khác có thể khác pN; khi đối chiếu phải kiểm thêm class và hình học. Hai mẫu lo2 trên khác hai mẫu P2 đã xem tại khóa.

Lo1 có chỉ số script cải thiện nhưng còn quan ngại từ quan sát trực tiếp. Tôi giữ nhận định “chưa xác nhận dứt điểm phép sửa”, không khẳng định lỗi cả lô đã được loại bỏ hoàn toàn. Quyết định khóa vẫn là Release của nhóm; báo cáo cá nhân không tự thay quyết định đó.

## 4. Ngân sách và QC

| Lô | Lượt tại khóa | Bổ sung P3 | Khóa + P3 | QC khóa | Kết quả QC chính / nặng |
| --- | ---: | ---: | ---: | ---: | --- |
| lo1 | 3 | 2 | 5 | 11 | 4 / 0 |
| lo2 | 2 | 2 | 4 | 8 | 0 / 0 |
| lo3 | 5 | 0 | 5 | 10 | 1 / 0 |
| lo4 | 2 | 0 | 2 | 11 | 4 / 0 |
| lo5 | 5 | 0 | 5 | 11 | 0 / 0 |
| lo6 | 6 | 0 | 6 | 9 | 3 / 0 |
| **Tổng** | **23** | **4** | **27** | **60** | **13 / 0** |

- **Hồ sơ tại khóa: 23/40**, chưa dùng 17 lượt tại mốc đó. Khớp Sheet và `audit_log.csv` hiện hành.
- **Khóa + bốn lượt P3: 27/40**; đây là bản audit trước khôi phục được lưu ở báo cáo nhóm.
- P2 còn ghi năm lượt bổ sung sau khóa trong báo cáo cá nhân. **Nếu tính đủ các lượt bổ sung P2: 32/40**, theo lô 8, 6, 5, 2, 5, 6; còn 8 lượt theo tổng này. Không nhập các lượt muộn vào hồ sơ khóa.
- QC T6 không trừ ngân sách mở box T4. Cả sáu lô QC đủ ít nhất 8 box, không cần bù chỉ để đạt ngưỡng. Dự kiến P3 14–15 box trong Sheet là phân bổ sơ bộ; mẫu cuối giao P3 11 box lo5.
- QC lo5: s01f18:p14 và s01f40:p9 là E2 nhẹ; chín box còn lại OK. Không thêm lượt QC chưa thực hiện.

Nguồn: `ket-qua/audit_log.csv`, `ket-qua/qc.csv`; [báo cáo nhóm](group_report.md), mục ngân sách/phụ lục; [báo cáo P2](202603342_HoangTrongTra.md). Bất đồng QC P2 sau khóa ở lo3/lo4 chưa được coi là Gold; Slide 1–2 dùng QC khóa.

## 5. Slide 1 · Lô hỏng và số liệu

**Nội dung để đưa lên slide:**

**Sáu lô: cảnh báo script và bằng chứng xác minh**

| Lô | Cảnh báo gốc | Sửa / chỉ số chính | Xác minh và giới hạn |
| --- | --- | --- | --- |
| lo1 | L-XY | dx −0,40; dy +0,35 m; điểm trong box +50% | Sau sửa còn L-Z Cyclist +0,314 m; 2 Car P3 xem sau khóa còn lệch BEV. |
| lo2 | L-NONE | Giữ bản gốc | P2: 1 OK, 1 E8 nhẹ; P3 sau khóa: 2 OK. |
| lo3 | L-YAW | Cyclist +π; đối hướng 7/17 → 3/17 | Camera xác nhận 3 mẫu sai; 2 mẫu khác sau sửa đúng hướng. |
| lo4 | L-SIZE | Car ×1,16; trong Bảng 4.3: 0/135 → 71/135 | 2 mẫu kích thước cải thiện; 1 mẫu còn E2 lẻ. |
| lo5 | L-NONE | Giữ bản gốc | QC P3: 9 OK + 2 E2 nhẹ / 11 box. |
| lo6 | L-Z | dz −0,45 m; Car dz_ground +0,518 → +0,068 m | QC khóa 0/9 E2; V3 P2: 1 OK, 1 E6 cây, 1 chưa rõ. |

**Chân slide:** 516 cờ trên 456/1.060 box trước sửa; cờ script chưa phải lỗi đã xác nhận. Đây là chẩn đoán của nhóm, chưa phải đáp án Coach. Nguồn: batch_report trước/sau sửa, audit và QC tại khóa; bốn quan sát P3 muộn được ghi nhãn sau khóa.

**Lời trình bày khoảng 40 giây:**

“Script cảnh báo bốn lô: lo1 lệch ngang, lo3 ngược yaw, lo4 co kích thước và lo6 lệch độ cao. Lo3 sau xoay π giảm tỷ lệ đối hướng từ bảy trên mười bảy xuống ba trên mười bảy, kèm hai mẫu camera đúng hướng. Lo4 tăng tỷ lệ kích thước trong bảng từ không lên bảy mươi mốt trên một trăm ba mươi lăm. Lo6 hết cảnh báo batch và QC không có E2. Riêng lo1, chỉ số tăng điểm tốt hơn nhưng hai Car tôi xem bổ sung vẫn lệch BEV; vì vậy tôi chưa coi phép sửa là đã được xác minh dứt điểm.”

**Ghi chú bàn giao P4:** dùng bảng và số liệu, không dùng ảnh VF/CVAT/BEV. “Release” là quyết định khóa của nhóm, không phải chứng nhận mọi box sạch; phần quyết định chi tiết đặt ở Slide 4.

## 6. Slide 2 · Ngân sách đã dùng

**Nội dung để đưa lên slide:**

**23/40 lượt tại khóa · 60 box QC riêng**

| Lô | lo1 | lo2 | lo3 | lo4 | lo5 | lo6 | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Kế hoạch | 7 | 7 | 7 | 7 | 6 | 6 | 40 |
| Đã ghi tại khóa | 3 | 2 | 5 | 2 | 5 | 6 | **23** |
| QC tại khóa | 11 | 8 | 10 | 11 | 11 | 9 | **60** |

- Khóa: **23/40** lượt (57,5%); 17 lượt chưa dùng tại mốc khóa.
- Sau khóa: **+4 P3 = 27**; nếu tính thêm **+5 P2 = 32/40** (80%), còn 8 lượt theo tổng bổ sung này.
- QC không trừ ngân sách T4. Không gộp lượt sau hạn vào log khóa.

**Chân slide:** nguồn `audit_log.csv`/`qc.csv` tại lock-d25; các bổ sung P3/P2 nằm trong báo cáo nhóm và báo cáo cá nhân.

**Lời trình bày khoảng 25 giây:**

“Tại mốc khóa, nhóm ghi hai mươi ba trên bốn mươi lượt, khớp bảng theo dõi. QC sáu mươi box được tính riêng. Sau khóa, tôi xem thêm bốn box lo1 và lo2, đưa tổng gồm phần tôi bổ sung lên hai mươi bảy. P2 có thêm năm lượt trong báo cáo, nên nếu tính toàn bộ phần bổ sung thì tổng là ba mươi hai, vẫn dưới bốn mươi. Log khóa giữ nguyên để phân biệt kết quả đúng hạn với kết quả muộn.”

## 7. Hai câu chất vấn chuẩn bị cho T8

Các câu dưới đã soạn, chưa có biên bản chứng minh đã hỏi. Khi hỏi nhóm khác, đối chiếu với số của nhóm đó; không gán số P3riod cho họ.

**Câu 1 — chỉ số cải thiện có đủ chứng minh sửa đúng không?**

“Ở nhóm chúng tôi, lo1 tăng số điểm LiDAR trong box từ 30.406 lên 45.774, khoảng 50%, nhưng báo cáo sau sửa còn L-Z Cyclist +0,314 m; hai Car P3 xem sau khóa còn lệch BEV. Nhóm bạn dùng tiêu chí nào để quyết định giữ hay hoàn tác khi script tốt hơn nhưng quan sát box chưa thống nhất? Hãy chỉ rõ ít nhất hai box mới, bản nhãn đã xem và số đo trước/sau của nhóm bạn.”

Nguồn số: batch_report_sau_sua.json, diagnosis khóa; quan sát P3 tại mục 3. Ý cần nghe: phân biệt cờ với vật thật, xác minh bằng mẫu mới và đúng phiên bản, không kết luận chỉ từ số điểm tăng. Nếu bị hỏi lại: nhóm P3riod khóa Release; các mẫu muộn còn quan ngại, chưa đủ số đo để tự đổi quyết định.

**Câu 2 — ngân sách và QC được đếm, truy vết thế nào?**

“Nhóm chúng tôi có 23 lượt mở ghi tại khóa và 60 box QC; bốn lượt P3 bổ sung làm tổng lên 27, còn nếu tính thêm năm lượt P2 thì là 32. Nhóm bạn có thể dẫn số dòng opened=Y theo từng lô tại khóa, chỉ ra các lượt sau hạn và giải thích cách tránh đếm QC vào ngân sách 40 không?”

Nguồn số: audit_log.csv, qc.csv và phụ lục báo cáo nhóm. Ý cần nghe: tổng khớp log, reviewer/vòng truy vết được, lượt sau hạn ghi rõ và QC tính riêng. Nếu bị hỏi lại: P3riod khóa có các lượt lo1–lo6 lần lượt 3, 2, 5, 2, 5, 6; lượt bổ sung không được ghi lùi vào log khóa.

## 8. Điều tôi bỏ sót và phản hồi còn chờ

Tôi ban đầu dùng mẫu Car lo5 bị cờ E2, nhưng người soi nhận đó là box ma E6. Điều này khiến mẫu không đủ để nói về độ cao trên vật thật. Tôi rút ra cần xác nhận vật thật bằng camera, dùng box ngẫu nhiên ở lô L-NONE và không suy rộng vài box bị cờ thành lỗi cả lô.

Một điều tôi còn phân vân: hai Car lo1 còn lệch BEV dù script cải thiện. Tôi giữ nhận định này trong phần sau khóa, không coi việc có file fixed là xác nhận đã sửa đạt. Chưa đo độ lệch trên cùng xe trước/sau nên chưa kết luận phép dịch gây xấu hơn.

**Chưa có đầu vào để hoàn tất thực tế:** đáp án Coach cho sáu lô, câu hỏi/đáp của phiên T8 và xác nhận trình bày. Khi có, bổ sung mã lỗi thật, chỗ nhóm đúng/nhầm/bỏ sót và lý do giữ/đổi bằng số. Chưa ghi là đã nộp LMS.

## 9. Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?** Lỗi cả lô cần chỉ số lệch có hệ thống và nhiều box thật xác nhận cùng chiều. Lo6 có Car median dz_ground +0,518 m và Cyclist +0,555 m; P1 mở ba box trước sửa thấy bay cao. Ngược lại, E6 ở box cây lo5 là lỗi lẻ, không đủ kết luận cả lô L-Z.
2. **Sau sửa, giữ hay hoàn tác dựa vào đâu?** So chỉ số trước/sau và mở ít nhất hai box khác với mẫu chọn tham số. Lo3 sau xoay Cyclist +π có tỷ lệ đối hướng 7/17→3/17; s04f59:p9 và s05f24:p30 được xác nhận đúng hướng sau sửa nên nhóm giữ. Nếu các box mới xấu đi thì hoàn tác; nếu chưa đủ rõ thì ghi chưa kiểm đủ, không ép kết luận. Lo1 là ví dụ còn bất đồng giữa script và quan sát bổ sung.
3. **Chỉ có 7 box đủ điều kiện QC?** Xem đủ cả 7, chọn Hold, ghi số thực tế và `qc_shortfall` trong diagnosis cùng lý do ở decision theo quy định. Nếu đổi phán quyết sau khóa, dùng `verdict_revised.json` với bằng chứng và root_cause; không sửa diagnosis khóa.
