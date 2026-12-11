# P2 · Lo1/lo2 vòng 2, lo6 vòng 3

Ngày 11/12/2026, GMT+7. Dựa trên dữ liệu nhóm đã pull đến `aca6c9a`. P2 đã thực hiện **8 lượt soi thật**, ghi trong `ket-qua/audit_log.csv`: 3 lo1, 2 lo2, 3 lo6 (gồm 1 lượt dự phòng đã phân bổ). Không có lượt QC trong tám dòng này.

## Cách kiểm và phiên bản

Người dùng xác nhận Coach cho phép AI trực tiếp soi ảnh trong lượt làm việc này. Nhật ký ghi rõ **P2 AI-assisted**. Đã xem box chọn trước trong CVAT, đối chiếu BEV/Side/Front với biểu đồ LiDAR có trục mét và camera. Biểu đồ giữ nguyên tọa độ, chỉ dùng màu tương phản hơn vì PCD trong CVAT hiển thị tối. Ảnh/biểu đồ/dữ liệu VF giữ trong `local/` và `data/`, không đưa lên GitHub.

Các bạn giữ CVAT local; JSON GitHub không bao gồm task. Ba task sau là **bản kiểm tra riêng trên máy P2**, không thay thế task gốc trên máy P1/P4:

| Lô | Phiên bản soi | Task/job | Box/frame/camera |
| --- | --- | --- | --- |
| lo1 | Pre-label gốc | [51/59](http://localhost:8080/tasks/51/jobs/59) | 220 / 6 / 42 |
| lo2 | Pre-label gốc | [52/60](http://localhost:8080/tasks/52/jobs/60) | 145 / 6 / 42 |
| lo6 | Fixed `dz=-0,45 m` | [53/61](http://localhost:8080/tasks/53/jobs/61) | 192 / 6 / 42 |

SHA-256 của JSON đã soi:

```text
lo1 gốc  2a14ca44bcce9710c139cb52ca71532448c592379e622dbd2a441d68f99809bc
lo2 gốc  43b25e4b9e50e8e388ac5ba7838e89a84c971988518a9e3dbfd66fec3634f9f2
lo6 fixed 3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9
```

Đã đối chiếu toàn bộ cuboid nhập: class, vị trí, yaw, kích thước, occlusion, pp_id; sai số làm tròn tối đa 0,005. Lo2 không có pp_id gốc: dùng frame/pN và ánh xạ hình học → server ID → ObjectID trong task kiểm tra; không tự tạo pp_id thành dữ liệu model.

Lưu ý trục: `calib.json.meta_info` của gói ghi KITTI-like. Đã kiểm đủ **8 frame đã soi**: BIN gói bằng đúng scan VF gốc sau đổi `x_K=-y_VF; y_K=x_VF; z_K=z_VF` (sai số float32 tối đa bằng 0). Vì vậy chiếu camera dùng trực tiếp tọa độ gói và inverse `cam_to_velo`, không xoay trục thêm. Loại vùng mà mô hình méo lens mất tính đơn điệu trước khi chọn camera. Không dùng các ảnh chiếu thử sai quy ước làm bằng chứng kết luận.

## Quan sát thực tế

| Lô, vòng | Frame:pN / pp_id | Kết quả ghi audit | Ý nghĩa |
| --- | --- | --- | --- |
| lo1, 2 | s01f29:p37 / 339 | E6, chinh | Camera cam06 và LiDAR: cây/cọc chống trên dải phân cách, không có Cyclist tại vị trí box. Không dùng residual +0,491 m để kết luận L-Z trên vật thật. |
| lo1, 2 | s05f39:p23 / 676 | E6, chinh | Camera cam05 và LiDAR: hàng bụi cây/rào, không phải Cyclist; ground proxy +1,077 m không chứng minh lỗi độ cao của Cyclist. |
| lo1, 2 | s01f59:p15 / 198 | Chưa rõ; code/level trống | Camera cam09 xác nhận Car thật. Có biên thân xe ngoài cạnh ngang box; chưa xác định được tâm thật lệch >0,3 m vì chỉ thấy mặt gần. Không ghi OK hay E7 đã xác nhận. |
| lo2, 2 | s04f12:p9 / không có | OK | Camera cam07 có Car thật; BEV/Side/Front không thấy lỗi hình học hệ thống, ground proxy +0,074 m. |
| lo2, 2 | s01f44:p16 / không có | E8, nhe | Cyclist thật trong cam08/09, phần xe/người bị hàng cây/dải phân cách che trong khi thuộc tính occluded mặc định false. Không thấy kiểu lệch hình học lặp với mẫu Car. |
| lo6, 3 | s04f47:p5 / 527 | OK | Car thật trong cam01; đáy sau sửa gần mặt đường. Ground proxy +0,490 → +0,040 m, hỗ trợ phép dịch z ở mẫu này. |
| lo6, 3 | s03f57:p23 / 152 | E6, chinh | Cam08 cho thấy bụi cây tại box Cyclist. Cờ ground +0,399 m không dùng xác minh độ cao trên vật thật. |
| lo6, 3 | s02f34:p29 / 602 | Chưa rõ; code/level trống | Car thật trong cam01; bánh/nền bị rào che. Ring ground cho +0,349 m nhưng nền sát box cao hơn ring; chưa xác định đáy sai >0,3 m. Không đổi mẫu hoặc ghi OK để đủ số đạt. |

Code trống có ghi **CHƯA RÕ** trong note, không phải lỗi dữ liệu và không có nghĩa OK. `audit_report.py` và checkpoint chấp nhận mã trống; mức lỗi chỉ điền khi đã ghi mã E.

## Chọn mẫu và ngân sách

- Lo1: hai Cyclist có nhiều điểm ở hai frame và một Car ở frame thứ ba để kiểm phạm vi phép dịch toàn lô. Sau quan sát, hai Cyclist là E6; không dùng số điểm nhiều để suy ra vật thật hay để xác nhận L-XY.
- Lo2: seed `P3riod`, một Car + một Cyclist khác frame; pool không bị che theo thuộc tính đầu vào, ≥20 điểm, 5–35 m; sắp frame rồi số pN, dùng cùng một RNG lần lượt chọn Car rồi Cyclist. Quan sát occlusion có thể khác thuộc tính đầu vào.
- Lo6: hai mẫu đầu khác cả ba box P1 đã mở. Khi Cyclist là E6, dùng đúng **1 lượt dự phòng của lo6**, ghi lý do trước khi mở: chọn Car nhiều điểm nhất ở frame còn lại chưa được P1/P2 dùng, không lọc theo residual. Car dự phòng vẫn có điểm chưa rõ; ghi nguyên kết quả.

Sau khi ghép nhật ký đến commit nền trên: **23/40 lượt**, P1=5, P2=8, P4=10; còn **17** theo log. Theo lô: lo1=3, lo2=2, lo3=5, lo4=2, lo5=5, lo6=6. Lo6 đã dùng đủ 6 lượt phân bổ. Mở thêm cần đối chiếu quỹ còn lại và ghi điều chỉnh, không mở rồi bỏ khỏi log. Số này chỉ bao gồm các dòng đã được nhóm đưa về.

## Kết luận và bàn giao

**Lo1:** vòng 2 của P2 chưa xác nhận được L-XY toàn lô: hai box ma và một Car chưa rõ, không đạt bằng chứng ≥2/3 cùng kiểu lệch. Giữ `lo1_fixed.json` là bản thử của nhóm, không xác nhận Release hoặc đổi thêm dz. Fix log bổ sung cảnh báo L-Z Cyclist sau dịch. P3 vòng 3 cần kiểm độc lập trên vật thật và đúng bản fixed trước khi quyết giữ/hoàn tác; nếu cần quay lại xác nhận giả thuyết gốc, dùng dự phòng có ghi log.

**Lo2:** hai mẫu không cho thấy lỗi hình học hàng loạt; có E8 lẻ ở Cyclist. Giữ pre-label gốc, bàn giao P3 vòng 3 và QC kiểm tiếp; hai mẫu không chứng minh mọi box đều đúng. Chưa sửa occluded hoặc tạo fixed mới.

**Lo6:** P2 đã làm vòng 3 trên ba box khác P1. Một Car đạt, một E6 thực vật, một Car chưa rõ ground; **chưa có hai vật thật xác minh rõ ràng**, nên không ghi phép sửa đã đạt hoặc chọn Release thay P4. Cột `rechecked` mô tả đủ ba kết quả và trạng thái chưa đạt; bản fixed được giữ để đối chiếu/QC, không tự thêm dz để làm mất cờ.

P3 có thể dùng ba E6 và một E8 làm ví dụ phiếu lỗi model; tránh gộp chúng vào bằng chứng lỗi cả lô. P4 cần xét kết quả QC và bất định mặt đường trước quyết định cuối. Nhật ký lo3 mới nhất ghi cả phần xác nhận trước sửa và sau sửa dưới reviewer P4/pass 3; P1/P3/P4 đối chiếu lại vai/vòng theo Timeline, không sửa tên reviewer thành người chưa thực hiện.

## Kiểm tra tính toàn vẹn

- Sau soi đã xuất metadata đọc lại: cả 557 cuboid của ba task kiểm tra vẫn khớp nguồn trong sai số 0,005; không có phép sửa geometry được giữ lại. Trong lúc dùng bộ lọc có một thao tác chạm nhầm H ở bản kiểm tra lo1; đã Undo ngay và kiểm lại toàn bộ geometry trước khi ghi kết quả. JSON nguồn không thay đổi.
- Không thay threshold/script, không xóa box, không sửa tệp fixed hoặc tạo diagnosis/QC. Các dòng nhóm có sẵn được giữ; fix log chỉ bổ sung trạng thái lo1 và kết quả vòng 3 lo6.
- Kiểm cấu trúc audit và tổng ngân sách bằng công cụ repo. Giữ bản sao CSV trước ghép ở `local/p2-t4/`; định danh, hash, biểu đồ và quan sát chi tiết ở cùng thư mục, không đưa dữ liệu VF lên fork.
