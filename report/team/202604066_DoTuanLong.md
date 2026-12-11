# Báo cáo cá nhân · Đỗ Tuần Long · P3

## Phần việc và kết quả

- **T1:** Phối hợp P4 ghi nhận 10 box đầu của frame Day 24. Báo cáo tổng hợp chi phí và chất lượng T1 nằm trong \`ket-qua/prelabel_report.md\`.
- **T2:** Đề xuất phân bổ ngân sách 40 lượt mở box; kế hoạch khóa tại \`ket-qua/audit_plan.md\`.
- **T3:** Đọc \`batch_report.json\` và \`flags.csv\`, ưu tiên kiểm tra lo3 L-YAW, lo4 L-SIZE và lo6 L-Z; phân biệt cờ script với lỗi đã xác nhận.
- **T4:** Đọc lo5 ở Vòng 1; được phân công Vòng 2 lo3/lo4; Vòng 3 lo1/lo2. Trong log P3 ghi hai Car lo1 còn lệch BEV dù side view ổn và hai box lo2 ổn. Kết quả xác nhận/sửa lo3 và lo4 được ghi bởi người soi Vòng 3.
- **T5:** Chủ trì báo cáo lỗi model và rà các phiếu TK-1 đến TK-4. Phân biệt chẩn đoán theo số liệu lô, xác nhận CVAT và lỗi lẻ.
- **T6:** Chấm QC lo5: 11/11 box trong mẫu, 9 OK và 2 lỗi E2 nhẹ. Kết quả được ghi trong \`ket-qua/qc.csv\`.
- **T7–T8:** Soạn nội dung Slide 1–2 về lỗi model và ngân sách; ghi phản hồi, điều bỏ sót và trả lời phần nhật ký/ngân sách.

## Chẩn đoán và bằng chứng

Trên sáu lô, T3 gắn 516 cờ trên 456 box trong 1.060 box ở phạm vi 50 m. Đây là danh sách ưu tiên xem, không phải số lỗi đã xác nhận. T3 cảnh báo lo1 L-XY, lo3 L-YAW, lo4 L-SIZE, lo6 L-Z; lo2 và lo5 là L-NONE.

Nhóm xác nhận và sửa lo3 bằng yaw +π cho 38 Cyclist: tỉ lệ Cyclist ngược Car gần nhất giảm từ 7/17 (41,2%) xuống 3/17 (17,6%); P4 xác minh hai box mới đúng hướng. Lo4 Car được scale 1,16, tỉ lệ nằm trong Bảng 4.3 tăng 0/135 lên 71/135; P4 kiểm hai box mới, một box kích thước OK và còn E2 lẻ, box còn lại OK. Lo6 được dịch dz=-0,45 m; P1 đã xác nhận ba box lỗi trước sửa. P2 Vòng 3 ghi một box xe thật cải thiện rõ, một box E6 trên cây và một box xe thật chưa rõ do bị che; QC P4 thấy 0/9 lỗi E2. Quyết định cuối của nhóm cho cả ba lô là Release theo \`diagnosis.json\` và \`decision.md\`.

Ở lo1, phép dịch XY tăng tổng điểm LiDAR trong box 30.406 lên 45.774 (+50%) và bỏ cảnh báo L-XY ở báo cáo script sau sửa. Tuy nhiên, P2 Vòng 2 gặp hai box ma E6 và một Car chưa đủ bằng chứng kết luận E7; P3 Vòng 3 ghi hai Car thật còn lệch BEV, side view ổn. Vì vậy bằng chứng mở box chưa chứng minh mọi box đã được sửa tốt, dù quyết định nhóm trong \`diagnosis.json\` là Release. Đây là điểm cần nêu minh bạch khi phản biện.

Ở lo2, T3 chẩn đoán L-NONE. P2 mở hai box Vòng 2: một Car OK, một Cyclist có lỗi E8 nhẹ do bị che. P3 Vòng 3 kiểm thêm một Cyclist và một Car, cả hai ổn. Dữ liệu pre-label lo2 không có pp_id; nhật ký nhận diện bằng frame và thứ tự box.

P4 và P1 xác nhận lo5 không có lỗi cả lô; có box ma E6 lẻ của model. QC P3 chấm 11 box lo5: 9 OK, 2 E2 nhẹ. Theo luật nhóm, các lỗi lẻ không làm đổi quyết định Release.

## Ngân sách và nhật ký

Nhật ký hiện có **27/40 lượt opened=Y**, còn 13 lượt. Theo lô: lo1=5, lo2=4, lo3=5, lo4=2, lo5=5, lo6=6. Nhật ký chi tiết ở \`ket-qua/audit_log.csv\`; phép sửa và kết quả xác minh ở \`ket-qua/fix_log.csv\`. QC không trừ ngân sách mở box.

## Nội dung Slide 1–2

- **Slide 1 · Các lỗi lô và xử lý:** lo3 L-YAW Cyclist, sửa +π, 7/17 → 3/17; lo4 L-SIZE Car, scale 1,16, 0/135 → 71/135 trong Bảng 4.3; lo6 L-Z, dz=-0,45 m, báo cáo sau sửa về L-NONE. Lo1 có kết quả script cải thiện nhưng mẫu CVAT còn ghi nhận hai Car lệch BEV; trình bày quyết định Release cùng giới hạn bằng chứng này.
- **Slide 2 · Ngân sách:** 27/40 lượt đã mở, còn 13; breakdown lo1–lo6 lần lượt 5, 4, 5, 2, 5, 6. QC 60 box không tính vào ngân sách. Dẫn chi tiết theo lô từ \`audit_report.py\` khi trình chiếu.

## Điều tôi bỏ sót

Ban đầu tôi xem ba box bị cờ E2 ở lo5 và cả ba là box ma E6, nên mẫu đó không đại diện tốt cho lỗi của toàn lô. P4 sau đó tìm được hai box bình thường và một box ma Pedestrian, còn QC lo5 có hai E2 nhẹ. Tôi đã bổ sung lấy mẫu ngẫu nhiên, ghi rõ lỗi lẻ và không suy rộng ba box đầu thành kết luận cấp lô.

## Exit ticket

1. **Phân biệt lỗi một box và lỗi cả lô:** lỗi cấp lô cần số liệu cùng class lệch có hệ thống và nhiều box mở xác nhận. Ví dụ lo6 có Car median dz_ground +0,518 m, Cyclist +0,555 m; P1 thấy 3/3 box bay cao khoảng 0,5 m. Ngược lại, E6 trên cây ở lo5 là lỗi lẻ, không đủ để gọi cả lô hỏng.
2. **Giữ hay hoàn tác phép sửa:** so chỉ số trước/sau và mở các box mới không dùng để chọn tham số. Lo3 sau yaw +π giảm đối hướng từ 7/17 xuống 3/17; hai box Vòng 3 đúng hướng nên nhóm giữ bản sửa. Nếu box mới xấu hơn hoặc cảnh báo lô tăng, hoàn tác và ghi lại lý do.
3. **Lô thiếu 8 box QC:** xem hết số box đủ điều kiện, ghi số thực tế và \`qc_shortfall\` trong \`diagnosis.json\`, rồi chọn Hold theo quy định. Không đủ mẫu thì không kết luận Release chỉ từ số box đã xem.
