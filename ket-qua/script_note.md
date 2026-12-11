# Ghi chú script · Nhóm P3riod

1. **Quy tắc đo cả batch bắt được gì, với ngưỡng nào:**
   - `batch_rule_base` (`L-Z`, ngưỡng `|median(base_z − ground_z)| > 0,25 m` với `n ≥ 12` và `≥ 8` box đo được `ctx.ground_z`): bắt **`lo6`** (`Car`: `n=128`, `median_base = -1,23 m`, `median_dz_ground = +0,518 m`; `Cyclist`: `n=59`, `median_base = -0,89 m`, `median_dz_ground = +0,555 m`).
   - `batch_rule_size` (`L-SIZE`, ngưỡng `n ≥ 15` và tỉ lệ trong Bảng 4.3 `< 0,25` hoặc trung vị một cạnh lệch ngoài Bảng 4.3 `> 5%`): bắt **`lo4`** (`Car`: `n=135`, `median_lwh = (3,54; 1,486; 1,274) m`, `in_table_4_3 = 0,00`).
   - `batch_rule_xy` (`L-XY`, khử lệch hướng tâm do LiDAR chỉ quét mặt gần bằng cách lấy trung bình hai nửa `x ≥ 0 / x < 0` và `y ≥ 0 / y < 0`, ngưỡng `hypot(sys_dx, sys_dy) > 0,25 m` với `n ≥ 15`): bắt **`lo1`** (`Cyclist`: `n=64`, `sys_dx = +0,217 m`, `sys_dy = -0,242 m`, `sys_dxy = 0,325 m`).
   - `batch_rule_yaw` (`L-YAW`, ngưỡng tỉ lệ `Cyclist` lệch yaw `> 135°` so với `Car` gần nhất trong 8 m `≥ 0,40` với `≥ 5` cặp): cảnh báo sơ bộ **`lo3`** (`7/17 = 41,2%`) — chỉ là dấu hiệu, bắt buộc soi ảnh camera trong CVAT ở T4 để xác nhận.
   - Hai lô **`lo2`** và **`lo5`** không chạm ngưỡng nào (`L-NONE`).

2. **Cảnh báo nhầm đã thấy (batch nào, vì sao) và cách xử lý:**
   - **Độ cao theo `REF_BASE` (`lo1`, `lo4`):** Nếu chỉ so `median(base)` với `REF_BASE` như starter, `Cyclist` của `lo1` (`-1,18 m`) và `lo4` (`-1,14 m`) bị báo nhầm `L-Z` do cao độ mặt đường thực tế cao hơn `-1,56 m`. Đổi sang so với `ctx.ground_z` (`+0,209 m` và `+0,213 m`, đều `≤ 0,25 m`) đã loại bỏ cảnh báo nhầm này.
   - **Lệch tâm ngang do tự che khuất LiDAR (`lo2`):** Nếu lấy trực tiếp `median(box.x − pts.x)` cho `Car`, `lo2` cho `dx = +0,554 m` (dễ báo nhầm `L-XY`), nhưng tách hai nửa cho thấy `x ≥ 0` lệch `+1,545 m` còn `x < 0` lệch `-1,191 m` (ngược dấu — chỉ là hiệu ứng LiDAR quét mặt gần xe). Khử thành phần hướng tâm giúp `lo2` về `0,18 m` (hết báo nhầm) và giữ đúng `lo1` (`x+ = +0,221`, `x- = +0,212`, cùng dấu).
   - **Tỉ lệ Bảng 4.3 của `Car` (cả 6 lô) và mẫu nhỏ `Pedestrian` (`lo5`):** PointPillars tự nhiên chỉ đạt `51–69%` `Car` nằm gọn trong Bảng 4.3, và `lo5 Pedestrian` chỉ có `n = 10` (`l = 0,98 m`). Giữ ngưỡng `n ≥ 15` và kiểm tra độ lệch trung vị ngoài Bảng 4.3 `> 5%` tránh báo nhầm toàn bộ 6 lô. (Cần ghi nhận dòng thay đổi ngưỡng vào mục 5 của `audit_plan.md` trước khi khóa nếu đối chiếu nghiêm ngặt.)
   - **Tín hiệu `L-YAW` (`lo3`, và `lo6` gần ngưỡng `10/27 = 37,0%`):** Đường hai chiều tự nhiên cũng làm `Cyclist` ngược chiều `Car` gần nhất, nên cảnh báo `L-YAW` của `lo3` vẫn có nguy cơ báo nhầm cho tới khi xem ảnh camera.

3. **Thứ script không bắt được và cách nhóm bù bằng cách mở box:**
   - **Ngược hướng `L-YAW` trên `Car`** (nếu cả lô `Car` xoay 180° thì các `Car` vẫn song song nhau) hoặc ngược hướng `Cyclist` ở nơi ít `Car` lân cận: bù bằng cách mở **≥ 2 box có ảnh camera rõ** ở `lo3` (xác nhận cảnh báo) và mở ngẫu nhiên **2 box** (`Car` + `Cyclist`, seed `P3riod`) ở mỗi lô sạch (`lo2`, `lo5`).
   - **Lỗi lẻ `E5` (thiếu box), `E4` (sai class), `E8` (che khuất) và `E6` thật vs xe xa/bị che** (`rule_points < 5` dễ lẫn xe xa): bù bằng kiểm tra trực tiếp trong CVAT ở T4 (kết hợp ảnh camera) và chấm QC ≥ 60 box ở T6.
   - **Class ít mẫu** (`Bus: 2`, `Truck: 8` ở `lo2`; `Pedestrian: 5–13` ở các lô): không đủ mẫu để kết luận lỗi cả lô bằng script, nhóm kiểm tra chọn lọc khi soi CVAT và ghi nhận vào phiếu lỗi nếu là lỗi lẻ của model.
