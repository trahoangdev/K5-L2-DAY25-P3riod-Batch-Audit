# Báo cáo cá nhân P2 · Day 25

MSSV: 202603342 · vai trò P2. Nội dung quan sát mới hoàn thành sau hạn lock, ghi đúng thời điểm; không đại diện cho kết quả đã có trước 17:25.

## Phạm vi bàn giao sau khóa

Theo `labkit/git_gate.py:check_after_lock`, sau tag chỉ được thêm `present.pdf`, `verdict_revised.json`, báo cáo nhóm/cá nhân. Phần bổ sung ban đầu của PR là báo cáo cá nhân; theo yêu cầu khôi phục mới nhất, PR còn đưa chín tệp `ket-qua/` đã đổi sau khóa trở lại đúng tag và bảo toàn toàn văn các bản bổ sung trong [báo cáo nhóm](group_report.md). CSV/patch P2 đề xuất ở local vẫn không áp dụng vào hồ sơ khóa. Không di chuyển tag; diagnosis trở về bản khóa, bốn file fixed và toàn bộ `lot_sha256` không đổi. Các đoạn mô tả main trước khôi phục bên dưới giữ làm lịch sử; xem cập nhật cuối báo cáo cho trạng thái phục hồi.

Main tại 5029da8 đã có hai tệp thay đổi so với lock (`audit_log.csv`, `fix_log.csv`, từ cập nhật vòng 3 P3); điều này có sẵn trước PR P2 và cần P1 xử lý theo quy định mốc nộp. Không sửa mã kiểm tra để bỏ qua lỗi.

Đã đồng bộ tiếp main `01edd71`: có thêm thay đổi sau tag ở `decision.md`, `diagnosis.json`, `model_defect_report.md` và bốn ticket. **Đính chính phép đếm trong bản đầu PR #2:** đọc đủ `qc.csv` ở cả tag và main cho số lỗi chính lo2/lo3/lo4 là **0/1/4**, không phải 0/0/0. `decision.md` ghi 1/1/4, nên phần lệch số đếm hiện xác định là lo2 (QC chỉ có một E2 nhẹ). Kết quả quan sát mới P2 dưới đây là 4/10 và 6/11 lỗi chính lo3/lo4; đó là lượt soi độc lập sau khóa, không phải số đã có tại tag. Không tự sửa dữ liệu khóa để khớp quan sát mới.

## Kết quả P2 bổ sung

Hoàn thành 2026-12-11T17:40:51+07:00. Mốc `lock-d25` được giữ nguyên; đây là kết quả gửi nhóm để xem xét bổ sung, không phải chứng cứ đã có trước hạn.

## T4: năm box P1 bàn giao thêm

Đã xem CVAT bản gốc lo1/job59 và lo2/job60 cùng overlay bản fixed, BEV/side/camera gốc. Lo1 s03f49:p7 (Cyclist pp823) và s04f15:p22 (Car pp72) xác nhận E7 cùng chiều, dịch (-0,40,+0,35) cải thiện điểm 158→448 và 200→925; đáy sau dịch +0,119/+0,222 m, không đủ lý do thêm dz. Lo1 s01f29:p13 (pp46) là E6 cây, không dùng làm đối tượng xác nhận sửa hình học. Lo2 s04f12:p22 là Car thật, yaw đúng, W=2,12 m vượt cận 2,10 m của Bảng 4.3 nhẹ (E3 nhe); s03f33:p12 Cyclist thật, yaw đúng, OK. Lo2 nguồn không có pp_id, p22/p12 là chỉ số trong frame, không coi là pp_id gốc.

Đã chuẩn bị 5 dòng P2 bổ sung, giữ 4 dòng P3 mới từ main. Tổng thực tế nếu nhập phần bổ sung là 32/40; nhật ký main hiện có 27 dòng; số dòng theo lô: {'lo6': 6, 'lo5': 5, 'lo4': 2, 'lo3': 5, 'lo1': 8, 'lo2': 6}. Phụ lục kế hoạch dự kiến ghi thời điểm chuẩn bị 17:11; chưa xuất hiện trong kế hoạch đã khóa, không coi là được push đúng hạn. Giữ nguyên ý kiến P3 ở fix_log: hai mẫu vòng 3 lo1 còn nghi lệch BEV. Hai mẫu P2 cải thiện không xóa mối lo đó; không tự xác nhận lo1 đạt hoàn toàn.

Lo6 giữ nguyên dz=-0,45: P2 từng có 1 xe thật OK, 1 E6, 1 mẫu chưa rõ E2; không đổi các dòng đó thành OK. QC P4 có 2 Car khác OK với residual +0,04/+0,08 m và 0/9 E2, là bằng chứng độc lập bổ sung.

## QC P2 trên đúng nguồn frozen

Đã kiểm đủ lo3 10/10 và lo4 11/11. Phương pháp: dựng trực tiếp từ JSON final đúng `lot_sha256`, xem BEV/side/front theo mét, chiếu cuboid và hướng +yaw lên camera gốc bằng calib. Đây là đọc QC độc lập bằng hình chẩn đoán local; không mô tả nhầm task CVAT lo3/lo4 gốc là bản fixed. Không thêm vào ngân sách T4. Không đổi danh sách mẫu, class, hash hoặc file fixed. Đã chuẩn bị reviewer/code/level/note ở 21 dòng P2, giữ nguyên 39 dòng nhóm khác. **Đính chính bản đầu:** main/tag ghi vai P2 cho 21 dòng này nhưng có 14 OK và 7 dòng E2/E6, tất cả thiếu note; không phải 21 OK. Các kết luận dưới đây là quan sát sau lock, cần phân biệt với dữ liệu tại tag. Không tự sửa QC đã khóa.

| Nguồn QC | lo3 | lo4 |
|---|---|---|
| Tag và main hiện tại | 8 OK, 1 E2 nhẹ, 1 E6 chính | 6 OK, 2 E6 chính, 2 E2 chính, 1 E2 nhẹ |
| P2 soi bổ sung sau khóa | 4 OK, 4 E6 chính, 2 E8 nhẹ | 2 OK, 6 E6 chính, 3 E8 nhẹ |

Hai lượt khác mã/mức ở 12/21 dòng. Đây là bất đồng quan sát cần đối chiếu lại, không mặc định lượt soi sau là Gold. Bản đề xuất có note cho đủ 21 dòng; mọi danh tính/hash giữ nguyên.

| Lô | n | OK | E6 chinh | E8 nhe | nang |
|---|---:|---:|---:|---:|---:|
| lo3 | 10 | 4 | 4 | 2 | 0 |
| lo4 | 11 | 2 | 6 | 3 | 0 |

Hai Cyclist lo3 trong mẫu (s05f12:p17, s05f24:p9) có yaw sau sửa đúng hướng đầu xe trên camera. Lo4 có 6 Car nhận nhầm cây/rào/tường/nền; không đánh đồng các mẫu này với sai kích thước xe thật. E8 là thiếu thuộc tính che khuất ở các xe thật. Proxy mặt đất trên cây/rào và xe xa không đủ xác nhận E2.

`qc_sample.py summary` có thể gợi ý Rework do tỷ lệ chinh cao. Quyết định batch phải theo README, đối chiếu lỗi model ở lô khác và lỗi cả lô sau sửa. P2 gửi đủ quan sát để P1/P4 cân nhắc, không tự đổi verdict hay diagnosis đã khóa. Riêng lo1 vẫn có quan ngại vòng 3 của P3 chưa giải quyết; không gọi toàn bộ 6 lô đã được xác minh sạch.

## T1

Báo cáo T1 đầy đủ và snapshot số liệu nhãn nằm ngay dưới đây; báo cáo T1 tại tag giữ nguyên trạng thái thiếu snapshot sau sửa. 10 box được xem; 2 box sửa thao tác, script tính 1 edited vì không xét occluded. Snapshot còn 5 box chưa xem, chưa bổ sung vật thể bỏ sót toàn frame; không coi 96,7% là hiệu quả của nhãn hoàn chỉnh.

## Chi tiết 21 dòng QC đề xuất

| Lô | Frame:box | Mã | Mức | Quan sát |
|---|---|---|---|---|
| lo3 | s03f14:p21 | E8 | nhe | cam09: Car that, mot phan than bi xe phia truoc che; nhan occluded=false. BEV/side khong thay loi lo.  |
| lo3 | s03f45:p11 | E6 | chinh | cam05: box Car nam tren hang rao bui cay, khong co xe; diem chi la dai la cay. |
| lo3 | s03f45:p25 | E6 | chinh | cam07: box Car tren bai co/cay truoc hang rao, 5 diem; khong co xe tai vi tri chieu. |
| lo3 | s05f12:p10 | E8 | nhe | cam01: Car that sau dai phan cach cay; than duoi bi che, chi 36 diem; occluded=false. |
| lo3 | s05f12:p17 | OK | — | cam06: nguoi di xe that, dau xe va yaw sau sua cung huong trai; BEV/side om cum diem, base proxy -0.047m. |
| lo3 | s05f12:p26 | OK | — | cam09: Car den that, yaw chi ve dau xe; BEV/side khop, base proxy +0.126m. |
| lo3 | s05f24:p1 | E6 | chinh | cam08: nhan Car tren day xe dap do va tru cong, khong co Car. |
| lo3 | s05f24:p9 | OK | — | cam08: nguoi di scooter xanh that; yaw sau +pi huong trai dung dau xe; BEV/side khop, base proxy -0.070m. |
| lo3 | s05f24:p17 | E6 | chinh | cam06: box Car treo tren cay/dai phan cach, chi 1 diem, khong co xe trong box. |
| lo3 | s05f24:p19 | OK | — | cam01: Car that nhin tu duoi, yaw chi di xa camera dung dau xe; hinh hoc/side hop ly, base proxy +0.184m. |
| lo4 | s02f06:p19 | E6 | chinh | cam06: box Car tren tan cay/nen co, 3 diem, khong co xe. |
| lo4 | s02f06:p29 | OK | — | cam07: nguoi di xe dap that, yaw cung huong dau xe; kich thuoc/BEV hop ly; base proxy +0.267m, chua vuot 0.30m. |
| lo4 | s02f27:p21 | E6 | chinh | cam06: box Car tren cum xe dap do va bang quang cao, khong co Car. |
| lo4 | s03f52:p14 | E8 | nhe | cam06: Car that chi lo phan mai cua sau bui cay cao; occluded=false. Ring ground -0.805m bam cay khong phai mat duong, khong gan E2 tu proxy. |
| lo4 | s03f52:p41 | E6 | chinh | cam06: box Car tren bui cay, xe bus nam sau/cao hon; khong thay Car tai box; 17 diem tao dai la cay. |
| lo4 | s04f07:p2 | E6 | chinh | cam07: box Car trung hang rao vang, diem tao mat phang hang rao; khong co xe. |
| lo4 | s04f07:p3 | E8 | nhe | cam09: Car that xa 49.7m bi hang rao che phan duoi, occluded=false. Proxy +0.424m chua du de xac nhan E2 vi khong thay ro nen/banh. |
| lo4 | s04f07:p8 | E6 | chinh | cam09: box Car tren cong/tuong tru so cay xang, khong co xe; diem la mat tuong. |
| lo4 | s04f07:p18 | E6 | chinh | cam05: box Car nam tren nen duong sau hang rao, 30 diem deu gan z day, khong co cum than xe. |
| lo4 | s04f27:p1 | E8 | nhe | cam06: Car that, yaw va kich thuoc sau scale hop ly; hang rao che mot phan banh/than duoi, occluded=false; base proxy +0.092m. |
| lo4 | s05f09:p11 | OK | — | cam03: Car trang that, yaw dung dau xe; BEV/side khop, base proxy +0.031m. |

## Năm dòng T4 bổ sung đề xuất

Không ghi đè hoặc gán lại vai người khác. Các dòng dưới không nằm trong audit tại tag.

```csv
lot,frame,box_id,class,pass,reviewer,opened,code,level,scope,fixed,note
lo1,s03f49,p7,Cyclist,2,P2,Y,E7,chinh,ca_lo,Y,"P2 AI-assisted; bo sung dung danh sach P1; pp_id=823; CVAT task51/job59 ObjectID115; original sha256=2a14ca44bcce9710c139cb52ca71532448c592379e622dbd2a441d68f99809bc; CVAT goc + overlay JSON fixed trong cung luot doi chieu, khong sua annotation; cam08 co nguoi di xe dap that; cum diem nam ngoai bien box goc, fixed dx=-0.40 dy=+0.35 bao cum diem tot hon; points 158->448; day/ground +0.118->+0.119m, khong co bang chung can them dz"
lo1,s01f29,p13,Cyclist,2,P2,Y,E6,chinh,le,N,"P2 AI-assisted; bo sung dung danh sach P1; pp_id=46; CVAT task51/job59 ObjectID13; original sha256=2a14ca44bcce9710c139cb52ca71532448c592379e622dbd2a441d68f99809bc; CVAT goc + overlay JSON fixed trong cung luot doi chieu, khong sua annotation; cam07 va cam08 tai vi tri la hang bui cay/rang cay, khong Cyclist; points tang 203->428 KHONG chung minh sua dung mot vat that; loai khoi bang chung L-XY"
lo1,s04f15,p22,Car,2,P2,Y,E7,chinh,ca_lo,Y,"P2 AI-assisted; bo sung dung danh sach P1; pp_id=72; CVAT task51/job59 ObjectID174; original sha256=2a14ca44bcce9710c139cb52ca71532448c592379e622dbd2a441d68f99809bc; CVAT goc + overlay JSON fixed trong cung luot doi chieu, khong sua annotation; cam01 Car that; BEV/Side cho than xe bi cat o bien box goc; fixed bao bien tot hon; points 200->925; ground +0.221->+0.222m; cung vector voi Cyclist pp823, khong them dz"
lo2,s04f12,p22,Car,2,P2,Y,E3,nhe,le,N,"P2 AI-assisted; bo sung dung danh sach P1; pp_id goc khong co; P1 handoff ID=22, doi chieu frame/pN+hinh hoc; CVAT task52/job60 ObjectID111; original sha256=43b25e4b9e50e8e388ac5ba7838e89a84c971988518a9e3dbfd66fec3634f9f2; CVAT goc + overlay JSON fixed trong cung luot doi chieu, khong sua annotation; cam09 Car that, dau xe huong phu hop yaw ~6.276rad; box bao cum diem, ground +0.217m; w hoi vuot can tren 2.1m cua Bang4.3 nen ghi E3 nhe theo bang, khong suy ra loi ca lo va khong nham voi nguong noi 15% cua script"
lo2,s03f33,p12,Cyclist,2,P2,Y,OK,,le,N,"P2 AI-assisted; bo sung dung danh sach P1; pp_id goc khong co; P1 handoff ID=12, doi chieu frame/pN+hinh hoc; CVAT task52/job60 ObjectID89; original sha256=43b25e4b9e50e8e388ac5ba7838e89a84c971988518a9e3dbfd66fec3634f9f2; CVAT goc + overlay JSON fixed trong cung luot doi chieu, khong sua annotation; cam01 Cyclist/xe may that di cung huong +x, phu hop yaw +0.115rad; BEV/Side/Front box bao cum diem, day sat nen; ground +0.035m; khong thay loi hinh hoc hang loat"
```

---

## Báo cáo T1 sau lượt sửa của P2

Bổ sung sau `lock-d25`, hoàn thành lúc 2026-12-11T17:40:51+07:00 (GMT+7); không sửa tag hay `diagnosis.json` đã khóa. Frame **s05f44**, ngoài sáu lô nên không tiêu ngân sách T4. Task #50/job #58 trên máy P2. Day 24 v1 là `r2_L1_K2.csv`, 19 box, dùng làm mốc đối chiếu có sẵn, không coi là Gold đã phân xử.

## Quan sát và snapshot thật

Đã xem 10 box đầu theo `pp_id=0..9`: BEV/side/front theo mét và camera gốc có chiếu calib, sau đó sửa và Save trên CVAT. Snapshot sau Save có 15 Car, không track; 5 box `pp_id=10..14` giữ nguyên và **chưa kiểm trực quan trong lượt này**. Nguồn VF native của T1 dùng trực tiếp với calib native, không chuyển tọa độ lần nữa.

| pp_id / pN | Thao tác | Bằng chứng |
|---|---|---|
| 0 / p1 | Giữ | cam09 xe đỏ thật, hướng đầu đúng, 474 điểm; đáy proxy +0,095 m |
| 1 / p2 | Giữ | cam07 xe trắng thật, 173 điểm, hướng đúng; đáy +0,168 m |
| 2 / p3 | Sửa E3 | cam05 xe thật nhưng dài 3,05 m quá ngắn, còn điểm thân xe phía sau ngoài box; tăng L lên 3,85 m trên CVAT, giữ tâm/yaw. Đây là hiệu chỉnh chiều dài sơ bộ ở 44,6 m, chưa chứng nhận fit chính xác toàn bộ xe |
| 3 / p4 | Giữ | cam03 xe trắng thật, 237 điểm, BEV/side bám thân; đáy +0,161 m |
| 4 / p5 | Sửa E8 | cam03 xe đen thật bị cọc phân làn che; bật occluded=true, giữ hình học |
| 5 / p6 | Giữ có hạn chế | cam09 xe thật xa 49,2 m, 51 điểm; chưa tinh chỉnh vì thưa điểm |
| 6 / p7 | Giữ | cam09 xe bạc thật, 359 điểm; hướng đúng, đáy -0,079 m |
| 7 / p8 | Giữ có hạn chế | cam05 xe thật xa 44,6 m, 96 điểm, chưa thấy lệch rõ |
| 8 / p9 | Giữ | cam07 SUV đen thật, 118 điểm; hướng và hình học hợp lý |
| 9 / p10 | Giữ có hạn chế | cam05 xe xa 48,2 m, 57 điểm; chưa đủ để chứng nhận độ chính xác nhỏ |

Không xóa/thêm box trong lượt kiểm 10 box này. Camera cam07 còn thấy xe tải xanh không có nhãn Truck trong tập pre-label chỉ có Car: dấu hiệu bỏ sót E5; chưa kiểm/vẽ hết vật thể cả frame. So với v1, phép ghép trả về 5 box cần thêm, không đồng nhất số đó với số thiếu đã tự tay xác minh. Vì phạm vi sửa chỉ 10/15, snapshot mang tên `t1_final.csv` là **bản sau lượt sửa T1**, chưa phải nhãn hoàn chỉnh toàn frame.

Xuất từ metadata/geometry đã lưu trong container CVAT bằng đọc ORM, dùng đúng ánh xạ `points[0:9]`, tên frame, class, yaw và occluded của `quality_3d.py fetch-job`; không ghi database. Đã kiểm chỉ pp_id=2 đổi L và pp_id=4 đổi occluded; 13 box khác giữ hình học trong sai số import 0,005 m/rad. Dữ liệu nhãn và hash được chép ở cuối báo cáo để nhóm tái lập; ảnh/PCD giữ local.

## Ba phép đo bằng script của repo

```powershell
python scripts/prelabel.py cost local/t1/t1_pre.csv local/t1/t1_final.csv --frame s05f44
python scripts/prelabel.py cost local/t1/t1_pre.csv local/t1/day24_v1.csv --frame s05f44
python scripts/prelabel.py cost local/t1/t1_final.csv local/t1/day24_v1.csv --frame s05f44
```

| So sánh | Giữ | Sửa | Xóa | Thêm | Công sửa | Vẽ mới | Tiết kiệm theo script |
|---|---:|---:|---:|---:|---:|---:|---:|
| pre-label → bản sau sửa T1 | 14 | 1 | 0 | 0 | 0,5 | 15 | 96,7% |
| pre-label → Day 24 v1 | 11 | 3 | 1 | 5 | 6,8 | 19 | 64,2% |
| bản sau sửa T1 → Day 24 v1 | 11 | 3 | 1 | 5 | 6,8 | 19 | 64,2% |

Chi phí = 0,3·xóa + 1·thêm + 0,5·sửa; ghép BEV IoU ≥0,5 trong 50 m. Có **2 box thao tác sửa tay** nhưng script chỉ tính **1 edited** vì `needs_edit` không xét occluded. 96,7% chỉ mô tả chi phí trên snapshot sửa một phần, không chứng minh tiết kiệm cho nhãn hoàn chỉnh toàn frame. Chênh lệch còn lại với v1 vẫn 6,8; không diễn giải việc tăng L là đã cải thiện độ khớp với v1.

`checks.py` bắt được **E3 p3**, dài 3,05 m ngoài Bảng 4.3 (flag `l`). Nó bỏ sót **E8 p5**, che bởi cọc nhưng occluded=false; cũng không thể phát hiện E5 từ box không tồn tại. Proxy mặt đất chỉ hỗ trợ xem side, không thay quan sát nền thật.

## 3 box tôi tin

| Frame | box_id / pp_id | Class | pp_score | Vì sao tin |
|---|---|---|---:|---|
| s05f44 | p1 / 0 | Car | 0,9431 | cam09 xe đỏ thật, 474 điểm tạo thân xe, hướng và đáy hợp lý |
| s05f44 | p4 / 3 | Car | 0,9120 | cam03 xe trắng thật, 237 điểm bám thân, hướng đúng |
| s05f44 | p7 / 6 | Car | 0,8711 | cam09 xe bạc thật, 359 điểm, hình học và hướng nhất quán |

## 3 box tôi không tin ngay

| Frame | box_id / pp_id | Class | pp_score | Vì sao phải kiểm thêm |
|---|---|---|---:|---|
| s05f44 | p3 / 2 | Car | 0,9329 | Score cao vẫn thiếu chiều dài; đã sửa sơ bộ, xa 44,6 m |
| s05f44 | p6 / 5 | Car | 0,8836 | Xa 49,2 m, chỉ 51 điểm; score không bảo đảm kích thước chính xác |
| s05f44 | p10 / 9 | Car | 0,7854 | Xa 48,2 m, chỉ 57 điểm; cần thận trọng với đáy và đầu–đuôi |

Tôi tin model hơn ở Car gần–trung bình khi cụm điểm, camera, hướng và nền cùng nhất quán; không dùng score hoặc cost thay kiểm tra ảnh. Lượt này chỉ đủ chứng minh hiệu quả thao tác trên 10 box được chọn, chưa đánh giá đầy đủ recall hay nhãn cuối toàn frame.

## Snapshot nhãn để tái lập T1

Chép mỗi khối vào tệp được nêu dưới `local/t1/` (thư mục không commit). Đây là số liệu nhãn; không có ảnh, BIN/PCD hay thông tin đăng nhập. Đầu vào pre-label là PointPillars s05f44; nguồn v1 là Day24 `ket-qua/snapshots/r2_L1_K2.csv`, SHA256 tệp nguồn `7a79048e6772542ddb1fcbcf8a28c3a6f6e3fdd8a5e385fdcbde02022e5db9f3`.

### t1_pre.csv

SHA256: `5de539022fa092c2bde344bb1164528c8bfd6e49f135976350826e9248f2133f`

```csv
frame,id,class,x,y,z,l,w,h,yaw,occluded
s05f44,p1,Car,4.7211,18.8193,-1.0065,4.1101,1.8445,1.5086,4.8492,0
s05f44,p2,Car,-27.4114,-10.0947,-0.6502,4.3402,1.8226,1.5135,0.1547,0
s05f44,p3,Car,40.1778,19.449,-1.5122,3.0525,1.9277,1.4618,3.2414,0
s05f44,p4,Car,12.7967,-25.1614,-0.9982,4.4816,1.8792,1.6136,1.5367,0
s05f44,p5,Car,6.9717,-28.6735,-0.9216,4.679,1.9132,1.6505,1.5059,0
s05f44,p6,Car,-5.1706,48.9435,-0.6569,4.4511,1.8207,1.5862,4.6301,0
s05f44,p7,Car,-10.0105,24.619,-0.9439,4.6463,1.8526,1.5313,4.0573,0
s05f44,p8,Car,41.4254,16.561,-1.3124,4.417,1.8406,1.7683,3.2708,0
s05f44,p9,Car,-32.6885,-4.7155,-0.4249,4.6053,1.9569,1.7626,0.2182,0
s05f44,p10,Car,40.945,25.4524,-1.7219,4.5022,1.9548,1.4987,3.4697,0
s05f44,p11,Car,3.3342,34.3586,-0.8689,4.1736,1.722,1.6531,4.7403,0
s05f44,p12,Car,-34.3327,-11.2621,-0.4622,4.5373,1.8192,1.7216,0.1357,0
s05f44,p13,Car,3.125,44.2767,-1.0503,4.479,1.8435,1.7625,4.7991,0
s05f44,p14,Car,-30.4058,-0.9146,-0.1413,4.7167,1.8155,1.7521,3.3867,0
s05f44,p15,Car,39.5236,29.3937,-1.1259,4.2901,1.7807,1.4555,0.4224,0
```

### t1_final.csv

SHA256: `f3252212e4a1850c222164da660dc4f61e6d88ac5f20140f39bdd640b1ead64a`

```csv
frame,id,class,x,y,z,l,w,h,yaw,occluded
s05f44,8016,Car,4.72,18.82,-1.01,4.11,1.84,1.51,4.85,0
s05f44,8017,Car,-27.41,-10.09,-0.65,4.34,1.82,1.51,0.15,0
s05f44,8018,Car,40.18,19.45,-1.51,3.85,1.93,1.46,3.24,0
s05f44,8019,Car,12.8,-25.16,-1.0,4.48,1.88,1.61,1.54,0
s05f44,8020,Car,6.97,-28.67,-0.92,4.68,1.91,1.65,1.51,1
s05f44,8021,Car,-5.17,48.94,-0.66,4.45,1.82,1.59,4.63,0
s05f44,8022,Car,-10.01,24.62,-0.94,4.65,1.85,1.53,4.06,0
s05f44,8023,Car,41.43,16.56,-1.31,4.42,1.84,1.77,3.27,0
s05f44,8024,Car,-32.69,-4.72,-0.42,4.61,1.96,1.76,0.22,0
s05f44,8025,Car,40.94,25.45,-1.72,4.5,1.95,1.5,3.47,0
s05f44,8026,Car,3.33,34.36,-0.87,4.17,1.72,1.65,4.74,0
s05f44,8027,Car,-34.33,-11.26,-0.46,4.54,1.82,1.72,0.14,0
s05f44,8028,Car,3.12,44.28,-1.05,4.48,1.84,1.76,4.8,0
s05f44,8029,Car,-30.41,-0.91,-0.14,4.72,1.82,1.75,3.39,0
s05f44,8030,Car,39.52,29.39,-1.13,4.29,1.78,1.46,0.42,0
```

### day24_v1.csv

SHA256: `12da9faba0c927bedd2f1c5d27bfcce4735b09fb0ea9a4faa50a9763d69a28d6`

```csv
frame,id,class,x,y,z,l,w,h,yaw,occluded
s05f44,7635,Car,4.72,18.82,-1.01,4.11,1.84,1.51,4.85,0
s05f44,7636,Car,-27.41,-10.09,-0.65,4.34,1.82,1.51,0.15,0
s05f44,7637,Car,40.03,19.44,-1.51,3.55,1.85,1.46,3.24,0
s05f44,7638,Car,12.8,-25.16,-1.0,4.48,1.88,1.61,1.54,0
s05f44,7639,Car,6.97,-28.67,-0.92,4.68,1.91,1.65,1.51,0
s05f44,7640,Car,-5.17,48.94,-0.66,4.45,1.82,1.59,4.63,0
s05f44,7641,Car,-10.01,24.62,-0.94,4.65,1.85,1.53,4.06,0
s05f44,7642,Car,41.43,16.56,-1.31,4.42,1.84,1.77,3.27,0
s05f44,7643,Car,-32.69,-4.72,-0.42,4.61,1.96,1.76,0.22,0
s05f44,7644,Car,40.94,25.45,-1.72,4.5,1.95,1.5,3.47,0
s05f44,7645,Car,3.65,34.36,-0.95,4.2,1.78,1.58,4.74,1
s05f44,7646,Car,-34.33,-11.26,-0.46,4.54,1.82,1.72,0.14,1
s05f44,7647,Car,3.12,44.28,-1.05,4.48,1.84,1.76,4.8,1
s05f44,7648,Truck,-31.48,-1.21,0.16,6.9,2.25,3.25,0.2478,0
s05f44,7658,Truck,-3.72,-14.65,-0.58,4.75,2.0,2.26,4.7124,0
s05f44,7659,Truck,3.72,26.74,-0.71,5.08,1.96,2.2,4.7124,0
s05f44,7660,Truck,16.59,-32.21,-0.29,10.2,2.77,3.38,1.5708,1
s05f44,7661,Cyclist,-28.34,-17.37,-0.9,1.65,0.8,1.52,0.1745,1
s05f44,7662,Cyclist,-28.9,-18.69,-0.9,1.65,0.77,1.5,0.1745,1
```

### Kết quả script nguyên bản

```json
{
  "pre_final": {
    "frames": 1,
    "prelabel": 15,
    "final": 15,
    "kept": 14,
    "edited": 1,
    "deleted": 0,
    "added": 0,
    "chi_phi_sua": 0.5,
    "chi_phi_ve_tu_dau": 15,
    "tiet_kiem": 0.967
  },
  "pre_v1": {
    "frames": 1,
    "prelabel": 15,
    "final": 19,
    "kept": 11,
    "edited": 3,
    "deleted": 1,
    "added": 5,
    "chi_phi_sua": 6.8,
    "chi_phi_ve_tu_dau": 19,
    "tiet_kiem": 0.642
  },
  "final_v1": {
    "frames": 1,
    "prelabel": 15,
    "final": 19,
    "kept": 11,
    "edited": 3,
    "deleted": 1,
    "added": 5,
    "chi_phi_sua": 6.8,
    "chi_phi_ve_tu_dau": 19,
    "tiet_kiem": 0.642
  }
}
```

## Bài học kiểm tra

Score cao vẫn có box thiếu chiều dài; số điểm tăng không chứng minh vật thể có thật. Hướng yaw phải so đầu–đuôi camera, không chỉ PCA. QC phải xem đúng JSON final và hash; E6 lẻ/model không tự động đồng nghĩa lỗi cả lô. T1 cost không tính occluded và một snapshot mới sửa 10 box chưa chứng minh recall hoặc chi phí nhãn hoàn chỉnh. Các ca chưa rõ giữ nguyên trạng thái, không điền OK để đủ số lượng.

## Đối chiếu phần việc P2 và giới hạn hoàn thành

Bổ sung ngày 11/12/2026 (GMT+7), sau khi pull main `01edd71`. PR #2 vẫn mở tại lần kiểm tra này, chưa được gộp. Các mục mới dưới đây là báo cáo sau khóa; không dựng lại một phiếu được điền trước T7 và không nhận là đã đối chiếu đáp án Coach khi chưa có đáp án chính thức trong đầu vào.

| Phần | Việc P2 đã có bằng chứng | Trạng thái và bàn giao |
|---|---|---|
| T1 | Frame s05f44, kiểm 10 box đầu, Save job #58, xuất snapshot thật và chạy ba cost | Có số liệu và ba CSV trong báo cáo này; `prelabel_report.md` tại tag vẫn thiếu hai phép đo sau sửa, không tự ghi đè |
| T2–T3 | Đọc/đối chiếu script và báo cáo sáu lô, phân biệt cờ với quan sát; bản script/ngưỡng nhóm đã khóa giữ nguyên | Nêu số đo và giới hạn ở nội dung Slide 3 bên dưới; các thử nghiệm P2 local không được gọi là mã đã khóa của nhóm |
| T4 vòng 1 | Phân tích lo3 L-YAW, lo4 L-SIZE và chuẩn bị ứng viên cho P3 | Việc mở/sửa/xác minh do các vai ghi trong audit; không đổi người thực hiện thành P2 |
| T4 vòng 2 | Năm quan sát ban đầu lo1/lo2; năm mẫu bổ sung của P1 được nêu riêng | Cộng ba quan sát vòng 3 lo6 thì P2 có 8 dòng trên main, 13 nếu tính đề xuất bổ sung. Tổng nhóm tương ứng main 27/40, đề xuất 32/40, tag lock 23/40. Hai ca lo1 vòng 3 của P3 còn nghi lệch BEV |
| T4 vòng 3 | Lo6: một Car cải thiện, một E6 cây, một Car chưa rõ E2; đối chiếu QC P4 | Giữ nguyên lịch sử chưa rõ; không nói P2 tự xác minh được hai xe thật đạt |
| T5–T6 | Bàn giao số liệu/cờ, kiểm nguồn và hash; xem 21 box QC lo3/lo4 | Quan sát thực có bảng chi tiết; khác một số dòng OK trên QC khóa. Không nhập ngược vào QC đã khóa |
| T7–T8 | Phiếu tự đối chiếu, nội dung Slide 3, hai câu chất vấn và ba câu exit ticket | Sẵn sàng bàn giao P1/P4; chưa có đáp án Coach hoặc biên bản hỏi–đáp để tuyên bố hoàn tất đối chiếu chính thức. Slide chung `present.pdf` do P4 ghép; P2 cung cấp nội dung, không nhận là đã xuất PDF |

Các chỉnh sửa code local chưa commit (`scripts/prelabel.py`, `tests/test_cvat_io.py`) không thuộc phần bổ sung sau khóa này. Không đưa chúng vào PR, không sửa gate, không tạo hoặc di chuyển tag nộp thay P1.

## Phiếu cá nhân · tự đối chiếu sau khóa

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 · s05f44 | Pre-label giúp thao tác nhanh nhưng lần sửa này mới phủ 10/15 box | pp2 score 0,9329 vẫn thiếu chiều dài; pp4 cần occluded; cost 0,5, đối chiếu v1 còn 6,8 | Chưa kiểm 5 box còn lại và chưa vẽ đủ vật thể bị bỏ sót toàn frame; không dùng 96,7% làm hiệu quả nhãn hoàn chỉnh |
| Vòng 1 · lo3, lo4 | Có dấu hiệu L-YAW Cyclist và L-SIZE Car cần người xem xác nhận | lo3 ngược Car gần 7/17; lo4 Car trung vị 3,54×1,486×1,274 m và 0/135 nằm trong Bảng 4.3 | Cần camera cho đầu–đuôi, side/BEV cho kích thước; số liệu một mình chưa xác nhận lỗi thật |
| Vòng 2 · lo1, lo2 | Lo1 có hai vật thật hỗ trợ dịch XY nhưng chưa đủ chứng minh toàn lô đã tốt; lo2 chưa thấy lệch hệ thống ở các mẫu P2 | pp823 và pp72 tăng điểm trong box 158→448, 200→925 sau dịch; pp46 là E6. Lo2 p22 Car yaw đúng, W=2,12 m là E3 nhẹ; p12 Cyclist OK | Giữ quan ngại hai Car lo1 của P3; không dùng E6 hoặc số điểm tăng để chứng nhận phép sửa |
| Vòng 3 · lo6 | Một mẫu P2 rõ ràng ủng hộ dz=-0,45; hai mẫu khác không đủ làm hai lần pass | s04f47:p5 đáy proxy +0,490→+0,040 m; s03f57:p23 là cây; s02f34:p29 bị che, proxy +0,349 m chưa xác định lỗi thật | Đối chiếu hai Car thật trong QC P4 (+0,04/+0,08 m, 0/9 E2); không viết lại mẫu chưa rõ thành OK |
| Cảnh báo script tôi cho là nhầm khi diễn giải thành lỗi của vật thật | E2 trên một box Cyclist cây không phải bằng chứng người/xe bay cao | lo6 s03f57:p23 có residual +0,399 m sau sửa nhưng cam08 là bụi cây; lỗi chính cần ghi là E6 | Phải xác nhận đối tượng có thật và nền cục bộ trước khi gọi L-Z; giữ cờ máy riêng với kết luận quan sát |
| Box định giữ nhưng xem kỹ phải sửa | T1 pp4 có hình học hợp lý nhưng sai thuộc tính che khuất | Camera cam03 thấy cọc phân làn che xe, occluded ban đầu false; đã Save true | Cost không tính thuộc tính này, nên 2 box thao tác sửa chỉ thành 1 edited trong script |

Điều tôi còn phân vân sau tự đối chiếu: lo1 đã tăng tổng điểm 30.406→45.774 nhưng vẫn còn cờ L-Z Cyclist +0,314 m và hai Car vòng 3 của P3 nghi lệch BEV. Đây là bất đồng bằng chứng cần trình bày, chưa phải lỗi nhầm đã được Coach phân xử. Tôi không thêm dz hoặc thay bản fixed để làm hết cờ sau khi dữ liệu đã khóa.

## Nội dung P2 bàn giao cho Slide 3

**Thông điệp:** cờ cấp box, cảnh báo cấp lô và lỗi đã xác nhận là ba kết quả khác nhau. Các số dưới lấy từ `batch_report.json`, `batch_report_sau_sua.json`, `script_note.md`, `fix_log.csv` và quan sát ghi trong báo cáo này; không phải đáp án cài lỗi của Coach.

| Quy tắc / dấu hiệu | Số liệu cụ thể | Kết luận được phép và giới hạn |
|---|---|---|
| L-XY lo1 | Cyclist sys_dxy=0,325 m; dịch (-0,40,+0,35) làm tổng điểm 30.406→45.774 | Cảnh báo L-XY được gỡ, hai mẫu P2 cải thiện; chưa chứng minh mọi xe đúng. Cờ L-Z sau sửa vẫn còn +0,314 m, P3 còn nghi hai Car lệch BEV |
| L-YAW lo3 | Cyclist ngược Car gần: 7/17→3/17 sau +π cho 38 box; hai Cyclist QC P2 đúng đầu–đuôi | Hỗ trợ giữ phép sửa yaw trên mẫu đã xem. Xe hai chiều tự nhiên có thể ngược Car gần, cần camera; không coi giảm tỷ lệ là tự chứng minh cả lô đúng |
| L-SIZE lo4 | Car trung vị trước sửa 3,54×1,486×1,274 m; scale 1,16 giữ đáy; tỷ lệ trong Bảng 4.3 từ 0/135 lên 71/135 | Script sau sửa L-NONE không đồng nghĩa 135/135 đạt kích thước. `rule_size` dùng cận Bảng 4.3 nới 15%, còn tỷ lệ `in_table` dùng cận gốc |
| L-Z lo6 | Trung vị residual gốc Car +0,518 m, Cyclist +0,555 m; P1 thấy 3/3 box bay cao; sửa dz=-0,45 | Một Car P2 +0,490→+0,040 m và hai Car QC P4 độc lập sát đường. Box cây và nền bị che không được tính như mẫu xe thật xác minh |
| Dấu hiệu dễ báo nhầm | Lo2 Car median offset thô +0,554 m; hai nửa x+ / x- là +1,545 / -1,191 m | Theo `script_note.md`, tự che khuất LiDAR làm offset hai phía ngược dấu; dùng khử hướng tâm, không chỉ một median thô |
| Script bỏ sót | T1 pp4 E8; pre-label T1 chỉ có Car trong khi camera còn xe tải; score pp2=0,9329 vẫn phải sửa | Script không kiểm occluded hoặc vật thể chưa có box; không lấy score cao thay quan sát |

Gợi ý lời nói khi trình bày: “QC P2 sau hạn có 4/10 và 6/11 E6 chính ở lo3/lo4. Đây là box nhận nhầm cây/rào/tường/nền, cần phân biệt với lỗi yaw hoặc scale cả lô. Tôi giữ nguyên số liệu khóa và nêu kết quả kiểm thêm trong báo cáo; chưa có đáp án Coach để gọi tỷ lệ phát hiện đúng.”

## Hai câu chất vấn có số · chuẩn bị cho T8

Đây là câu hỏi chuẩn bị, chưa phải biên bản một cuộc phản biện đã diễn ra.

1. **Lo1:** tổng điểm trong box tăng 30.406→45.774 sau dịch XY, nhưng `batch_report_sau_sua.json` còn L-Z Cyclist +0,314 m, và `fix_log.csv` ghi P3 thấy hai Car vòng 3 còn lệch BEV. Bằng chứng nào đủ cho quyết định Release; đã có hai vật thật mới xác minh cải thiện rõ chưa? Phần P2 trả lời được: pp823/pp72 cải thiện, pp46 là cây; chưa giải quyết hai quan ngại của P3, không thêm dz chỉ để hết cờ.
2. **Lo4:** tỷ lệ Car nằm trong Bảng 4.3 tăng 0/135→71/135, còn 64/135 ngoài cận gốc, trong khi script sau sửa L-NONE. Vì sao hai số này không mâu thuẫn, và dùng QC nào để phân biệt size cả lô với E6 model? Phần P2 trả lời được: trung vị/tỷ lệ là tiêu chí cấp lô, `rule_size` còn có dung sai 15%; QC sau khóa P2 có 6/11 E6, không phải sáu xe thật sai size. Không kết luận L-NONE nghĩa là không còn lỗi lẻ.

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?** Một E6 như lo6 s03f57:p23 chỉ cho biết nhãn người/xe tại bụi cây sai. L-Z cấp lô cần cùng class đủ mẫu lệch độ cao có hệ thống và được kiểm trên vật thật. Ví dụ dữ liệu gốc lo6 có Car n=128, trung vị đáy trừ ground +0,518 m; Cyclist n=59, +0,555 m, vượt ngưỡng batch 0,25 m với n≥12. P1 ghi 3/3 box bay cao khoảng 0,5 m. Số đo cộng với quan sát hỗ trợ L-Z; một residual trên cây hoặc nền sai không đủ.

2. **Sau sửa, bằng chứng nào để giữ hay hoàn tác?** So chỉ số trước/sau cùng phạm vi và xem box mới không dùng để ước lượng tham số. Lo6 dz=-0,45 làm Car P2 s04f47:p5 từ +0,490 xuống +0,040 m; hai Car khác trong QC P4 sát nền +0,04/+0,08 m, QC P4 0/9 E2. Đó là bằng chứng ủng hộ giữ, có giới hạn mẫu; Cyclist cây và Car P2 bị che không thành hai pass. Nếu chỉ số hoặc hình học trên vật thật mới xấu hơn, khi còn ở giai đoạn sửa phải hoàn tác và ghi lý do. Sau lock, giữ geometry/tag; nếu cần đổi quyết định thì bàn giao bằng chứng cho nhóm ghi `verdict_revised.json`, có `root_cause` hợp lệ cho Hold/Rework, không sửa diagnosis đã khóa.

3. **Nếu sau sửa chỉ còn 7 box đủ điều kiện QC?** Kiểm hết 7 box thật, không nhân bản để đủ 8; chọn **Hold**. Ghi `qc_shortfall` giải thích chỉ có 7 box đủ điều kiện vào mục lô trong `diagnosis.json`, kèm `root_cause` theo bằng chứng, trước mốc lock; `qc.csv` ghi đúng bảy lần xem. `decision.md` ghi seed, số mẫu và lý do Hold. Mục tiêu QC toàn nhóm vẫn áp dụng theo số box đủ điều kiện; thiếu của một lô không được che bằng tám dòng trùng. Lô cấu trúc thiếu mẫu đã khóa phải giữ Hold, không đổi thành Release trong revision; nếu phát hiện thiếu thông tin sau lock thì báo P1/Coach, không tự sửa lại tệp/tag đã khóa.

## Tự kiểm cách dùng AI và phần chưa thể xác nhận

AI hỗ trợ đọc repo, tính số đo và kiểm ảnh theo ngoại lệ Coach cho phép do người dùng xác nhận trong chat. Các con số được đối chiếu với CSV/JSON nguồn, hash và lệnh cost của script đã commit; ảnh/PCD, dữ liệu đăng nhập và patch thử nghiệm giữ local. Tỷ lệ QC là kết quả mẫu đã xem, không biến thành tỷ lệ toàn bộ lô hoặc tỷ lệ đúng so với Gold. Chưa có bằng chứng người khác kiểm lại toàn bộ 21 quan sát QC P2, đáp án chính thức T7 hay kết quả chất vấn T8; báo cáo này giữ rõ giới hạn đó.

## Cập nhật bảo toàn hồ sơ sau khóa · 2026-12-11T18:01:22+07:00

Theo yêu cầu người dùng, PR mở rộng từ báo cáo P2 sang khôi phục chín tệp `ket-qua/` đã bị sửa sau `lock-d25`. Toàn văn của cả chín bản trước khôi phục, SHA256, blob nguồn và diff được lưu ở [báo cáo nhóm](group_report.md#phụ-lục-a--nguyên-văn-chín-tệp-trước-khôi-phục), đã trích lại kiểm hash trước khi restore. Không xóa kết quả P3 hoặc ticket sửa sau khóa; các tệp làm bằng chứng T1–T6 trở lại đúng tag, báo cáo giữ các cập nhật muộn.

Các mô tả main `01edd71` có 27 dòng audit và chín tệp lệch khóa ở phần trên là trạng thái trước lần khôi phục này. Trên nhánh khôi phục, audit trở lại **23/40** đúng tag; 4 dòng P3 bổ sung vẫn trong snapshot audit 27 dòng và báo cáo P3. Năm dòng P2 đề xuất và 21 quan sát QC bổ sung vẫn trong báo cáo P2. Bốn JSON fixed, QC, code, tag và các sửa code local không bị thay đổi. Không tạo hoặc di chuyển tag nộp, không tự đổi phán quyết.

Kiểm tra sau phục hồi lúc 2026-12-11T18:06:17+07:00: gate sau khóa PASS; `labkit lock` PASS; `labkit submit` còn thiếu báo cáo MSSV P1/P4 (202603286, 202604039). Kiểm riêng chưa có `present.pdf`. Chi tiết lệnh và bản lưu đầy đủ ở báo cáo nhóm. Chưa tạo tag submit và chưa ghi nhận main đã nhận phục hồi khi PR còn mở.
