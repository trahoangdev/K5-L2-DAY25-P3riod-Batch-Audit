# Báo cáo nhóm · Day 25 · P3riod · L2

## Phạm vi và nguồn bằng chứng

Phân công ở [TEAM.md](../../TEAM.md). Khóa T1–T6: `lock-d25` tại commit `7413333899356cca9f5aa70639b78a65816a69bb`. Lần bảo toàn này bắt đầu **2026-12-11T18:01:22+07:00**, từ nhánh P2 `dc01c3db867c8fa3f29626cadd48cbf86e243e09` có main `01edd7115b0d511bcb5fd338105fc71257511e46`. Mốc này là sau khóa; không ghi lùi nhật ký, di chuyển tag hoặc coi kết quả muộn là đã có trước hạn.

Theo yêu cầu người dùng, chín tệp `ket-qua/` thay đổi sau tag được khôi phục đúng nội dung khóa. **Toàn bộ bản bổ sung trước khôi phục được giữ nguyên văn trong Phụ lục A, có SHA256, kích thước byte và Git blob; diff với khóa nằm ở Phụ lục B.** Công việc của các vai còn trong lịch sử Git và trong bản lưu này, không bị bỏ đi khi trả hồ sơ về khóa. Phụ lục lưu chứng cứ, không tự xác nhận mọi nhận định trong nguồn là đúng.

`diagnosis.json` khóa giữ nguyên; chưa tạo `verdict_revised.json` hay tag `submit-d25` trong lần này. Bốn file `lo1/lo3/lo4/lo6_fixed.json`, `qc.csv`, code, dữ liệu VF và các tag không được thay đổi.

## Sáu lô tại mốc khóa

Các số QC sau lấy trực tiếp từ `qc.csv` khóa; chúng không phải kết quả soi bổ sung sau hạn. Nguyên nhân gốc và quyết định là giá trị đã khóa, không phải kết luận mới so với đáp án Coach.

| Lô | Cảnh báo trước sửa | File cuối | Cảnh báo sau sửa | QC n | Chính | Nặng | Quyết định khóa | Nguyên nhân gốc khóa |
|---|---|---|---|---:|---:|---:|---|---|
| lo1 | L-XY | lo1_fixed.json | L-Z | 11 | 4 | 0 | Release | quy trình |
| lo2 | L-NONE | pre-label gốc | L-NONE | 8 | 0 | 0 | Release | — |
| lo3 | L-YAW | lo3_fixed.json | L-NONE | 10 | 1 | 0 | Release | quy trình |
| lo4 | L-SIZE | lo4_fixed.json | L-NONE | 11 | 4 | 0 | Release | quy trình |
| lo5 | L-NONE | pre-label gốc | L-NONE | 11 | 0 | 0 | Release | — |
| lo6 | L-Z | lo6_fixed.json | L-NONE | 9 | 3 | 0 | Release | quy trình |

Lo1 còn cảnh báo L-Z Cyclist +0,314 m sau dịch XY và còn quan ngại BEV từ hai Car P3 mở vòng 3 sau khóa. Không coi việc tăng điểm trong box 30.406→45.774 là bằng chứng mọi box đã đúng. Lo3 sửa yaw +π cho 38 Cyclist; tỷ lệ đối hướng với Car gần giảm 7/17→3/17, cần camera để kiểm đầu–đuôi. Lo4 scale 1,16 giữ đáy cho Car, tỷ lệ Bảng 4.3 tăng 0/135→71/135. Lo6 sửa dz=-0,45; P2 có một Car cải thiện rõ, một E6 cây, một Car chưa rõ; hai Car thật khác trong QC P4 sát nền +0,04/+0,08 m. Các số/giới hạn này được trình bày chi tiết trong báo cáo các vai và các bản bổ sung lưu dưới đây.

## Ngân sách và kết quả bổ sung được giữ lại

- Hồ sơ khóa: **23/40** lượt, theo lô `{'lo1': 3, 'lo2': 2, 'lo3': 5, 'lo4': 2, 'lo5': 5, 'lo6': 6}`.
- Bản audit trước khôi phục: **27/40** lượt, theo lô `{'lo1': 5, 'lo2': 4, 'lo3': 5, 'lo4': 2, 'lo5': 5, 'lo6': 6}`. Bốn dòng P3 vòng 3 lo1/lo2 là kết quả sau khóa, được giữ nguyên ở snapshot audit và báo cáo P3.
- P2 còn năm dòng T4 đề xuất sau khóa trong báo cáo cá nhân; nếu tính các lần xem đó thì tổng thực tế 32/40. Không nhập năm dòng này vào hồ sơ khóa. QC T6 và frame T1 s05f44 ngoài sáu lô không trừ vào ngân sách T4.
- T1 bổ sung P2: job #58 đã Save hai thay đổi sau khi xem 10 box đầu, snapshot còn 15 Car; ba cost 0,5 / 6,8 / 6,8. Script chỉ tính một edited vì không tính occluded. Còn năm box chưa xem và chưa thêm đầy đủ vật thể bị bỏ sót; không diễn giải 96,7% là tiết kiệm trên nhãn hoàn chỉnh. Ba snapshot CSV, hash và lệnh tái lập giữ đầy đủ trong báo cáo P2; `prelabel_report.md` khóa giữ nguyên phần chưa có snapshot tại hạn.
- QC bổ sung P2: lo3 4 E6 chính + 2 E8 nhẹ + 4 OK; lo4 6 E6 chính + 3 E8 nhẹ + 2 OK, 0 nặng. QC khóa tương ứng 1/10 và 4/11 lỗi chính, với mã/mức khác ở 12/21 dòng. Đây là bất đồng quan sát cần đối chiếu, không mặc định lượt mới là Gold; giữ nguyên danh sách mẫu, hash và 39 dòng vai khác.
- `decision.md` trước khôi phục ghi một lỗi chính lo2 nhưng QC khóa chỉ có một E2 nhẹ; snapshot giữ nguyên nhận định gốc và phần tổng hợp này nêu rõ chênh lệch. Bản `model_defect_report.md` sau khóa có một số hàng class/khoảng cách sai cấu trúc hoặc lặp; lưu nguyên văn để bảo toàn, không coi đó là bảng đã soát đúng. Các nhận định và ví dụ đã sửa trong cả bốn ticket đều được giữ toàn văn.

## Bàn giao trình bày và báo cáo cá nhân

- [P2: T1, QC, năm dòng T4, Slide 3, hai câu chất vấn, phiếu và exit ticket](202603342_HoangTrongTra.md).
- [P3: nhật ký, lỗi model, vòng 3 lo1/lo2 và exit ticket](202604066_DoTuanLong.md).
- P1/P4 bổ sung báo cáo cá nhân theo MSSV và ghép `ket-qua/present.pdf` đủ năm slide. Nội dung P2/P3 là phần đã có bằng chứng; chưa nhận đáp án chính thức Coach hoặc biên bản T8 thì không ghi là đã đối chiếu/phản biện xong.
- Nếu nhóm đổi phán quyết sau phản biện, dùng `verdict_revised.json` với bằng chứng và root_cause hợp lệ theo repo; không sửa diagnosis hoặc geometry khóa. Việc khôi phục lần này không tự đổi Release/Hold/Rework.

## Cách kiểm chứng bảo toàn và khôi phục

Các snapshot A giữ byte UTF-8 của Git blob nguồn trước khôi phục; SHA256 tính trên nội dung tệp nguồn, không tính code fence hoặc tiêu đề báo cáo. Khi trích, lấy đúng số byte ở bảng (bỏ newline trình bày nếu nguồn không có newline cuối). Có thể lấy lại từ commit nguồn bằng `git show <source-commit>:<path>` và đối chiếu hash. Phụ lục B giữ diff gốc để đọc phần thay đổi; không áp dụng patch đó vào hồ sơ đã khóa.

Kiểm riêng chín đường dẫn đã khôi phục so với `lock-d25`, kiểm các snapshot trích từ báo cáo khớp nguồn, và chạy `check_after_lock` trên cây stage/commit. `labkit submit` kiểm cả phần nhóm còn thiếu; kết quả thực tế của lần chạy được ghi ở cập nhật kiểm tra bên dưới và phản hồi PR. Không sửa mã kiểm tra để ép đạt.

## Phụ lục A · Nguyên văn chín tệp trước khôi phục

| Tệp nguồn | Byte | SHA256 trước khôi phục | Git blob nguồn | Git blob khóa |
|---|---:|---|---|---|
| `ket-qua/audit_log.csv` | 6461 | `7ad0886611011046062136dd810c4182b4f009447eefba3d1c5989f2926c7c15` | `3b0524561574f8ba8a53bdf624aee5fe0afa62b6` | `db3959335e1f2c3636c652d72dfbe18ae6c86397` |
| `ket-qua/decision.md` | 2212 | `017a5fb3c2b9a0834ed5a2273681e48ac9208568b6c510134296ed546aeabbd2` | `b2b2ac614f9c20eaa322a7b0ff54bfeb5d670922` | `bda2fd71ffc4429719d62d5a21147baeb4733ccf` |
| `ket-qua/diagnosis.json` | 3863 | `63e46c18604d7b9b988b9aebdb15d184a2c3394c8c63291702ab96a676841f24` | `2dddb5e61b44113ce110a9e742af3ba8ff286f9e` | `7c31f06dd5a862ca24abe69e5f3aa39440298288` |
| `ket-qua/fix_log.csv` | 1564 | `64eaea994a11f2346cd0787389d42ef1bee5dc412fa733644c2ef9a31705cdf1` | `c1bf3c8d591390ece644813a1426ad43e785caa1` | `50e1f2ce506720cbe7dcd0f5ca8a5a4b023f1e26` |
| `ket-qua/model_defect_report.md` | 9874 | `5a60a5c52ca02f3e0fd49bb3a74bd552ae224c1818ed4cc676dc422bba12b1a0` | `6626917baabfe61903bcd3f1b32c496bafdc85d4` | `28e27526b61fec3f3e3b85781cb63a7d63ac42f7` |
| `ket-qua/tickets/TK-1.md` | 2077 | `d489195c43b5ad9dd860884c01951c58917fd47e11802db502cf52e3357f9618` | `e27eec7f064b104c22acabaa7551b68d8526082b` | `485a3974d8f0084856361dbf1c59e001e89c3c00` |
| `ket-qua/tickets/TK-2.md` | 1963 | `26a03e37d2814957a65d97d69717ab0261f87757c0828b71dd27e38d20cf1611` | `8cb5ab38f9c1d726e7cadae3ae4560eede9871cd` | `c9422c559e399e0ea71d48b18c274c0e48c35342` |
| `ket-qua/tickets/TK-3.md` | 2072 | `cf8628d0e51aeb6d9cd3f32abf9041cc5421654ca964d2a4ec6769cc863bcd4f` | `b707c1cd7967bd46184fb9f374042baa63f809a1` | `cc9544141b2264d84ef9035cc3a9872d50cf2b74` |
| `ket-qua/tickets/TK-4.md` | 1688 | `8cf3e8650535bdf21f791338a685b6dc954693a4ff1bb39ccd4cf5a4bea33845` | `487c4ae2feed88d60ec40f917226b3a070c7fe85` | `0c8ee783555e5b386e712bd800361e2508b8b565` |

### A1. ket-qua/audit_log.csv

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/audit_log.csv`. Lịch sử sau khóa: `2cf8559 Record P3 lo2 round 3 checks / 7a81e71 Record P3 lo1 round 3 review`.

<!-- preserved-file:ket-qua/audit_log.csv:begin -->
````csv
lot,frame,box_id,class,pass,reviewer,opened,code,level,scope,fixed,note
lo6,s01f43,p19,Car,2,P1,Y,E2,nang,ca_lo,Y,pp_id=996; side-view day box bay cao ~0.56m khoi mat duong va cat phan gam/banh xe -> sua dz=-0.45
lo6,s05f41,p7,Car,2,P1,Y,E2,nang,ca_lo,Y,pp_id=500; side-view lap lai loi day box bay cao ~0.57m tren mat duong -> sua dz=-0.45
lo6,s01f56,p38,Cyclist,2,P1,Y,E2,nang,ca_lo,Y,pp_id=388; side-view day box Cyclist bay cao khoi mat duong -> sua dz=-0.45 toan lo
lo5,s05f19,p33,Car,2,P4,Y,OK,,le,N,pp_id=868; random seed P3riod; BEV/side-view/camera sat dat dung tam dung huong -> lo5 sach
lo5,s02f33,p28,Cyclist,2,P4,Y,OK,,le,N,pp_id=861; random seed P3riod; BEV/side-view/camera binh thuong khong lech -> lo5 sach
lo5,s01f40,p29,Pedestrian,2,P4,Y,E6,chinh,le,N,pp_id=634; box ma nhan nham cay la Pedestrian (7.0m; dz_g=+0.45m); loi le model khong phai L-Z ca lo
lo4,s04f07,p6,Car,3,P4,Y,E2,chinh,le,Y,pp_id=156; xac minh lo4_fixed: kich thuoc sau scale 1.16 (4.71x1.83x1.49m; pts 2424->4404) om than xe tot nhung day van lo lung +0.37m (loi le E2 co san tu goc)
lo4,s02f27,p9,Car,3,P4,Y,OK,,ca_lo,Y,pp_id=324; xac minh lo4_fixed: kich thuoc 4.10x1.73x1.46m (pts 376->751) om khit xe va sat mat duong (dz_g=+0.13m) -> giu ban sua
lo5,s04f58,p12,Car,3,P1,Y,E6,chinh,le,N,pp_id=289; score=0.19; Top/Side/Front khong co cum diem xe chi co vet mat duong -> box ma loi le model khong phai loi ca lo
lo5,s01f18,p17,Cyclist,3,P1,Y,OK,,le,N,pp_id=845; score=0.54; om dung cum diem Cyclist sat dat khong lech -> xac nhan lo5 L-NONE giu goc
lo3,s03f45,p3,Cyclist,3,P4,Y,E1,nang,ca_lo,Y,pp_id=957; xem anh camera thay dau cuboid quay nguoc 180 do so voi dau xe may -> nghi L-YAW Cyclist
lo3,s03f45,p2,Cyclist,3,P4,Y,E1,nang,ca_lo,Y,pp_id=277; cam08 (8.3m): xe may trang huong trai nhung dau cuboid quay phai nguoc 180 do -> xac nhan L-YAW Cyclist
lo3,s05f24,p9,Cyclist,3,P4,Y,E1,nang,ca_lo,Y,pp_id=483; cam08 (12.7m): xe may xanh huong trai nhung dau cuboid quay phai nguoc 180 do -> sua dyaw=+3.1416 cho 38 Cyclist
lo3,s04f59,p9,Cyclist,3,P4,Y,OK,,ca_lo,Y,pp_id=49; xac minh sau sua lo3_fixed (dyaw=+3.1416): cam06 (14.2m) dau cuboid quay dung chieu dau xe dap
lo3,s05f24,p30,Cyclist,3,P4,Y,OK,,ca_lo,Y,pp_id=212; xac minh sau sua lo3_fixed (dyaw=+3.1416): cam08 (13.1m) dau cuboid quay dung chieu dau xe may huong phai
lo1,s01f29,p37,Cyclist,2,P2,Y,E6,chinh,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=339; CVAT task51/job59 ObjectID37 original sha256=2a14ca44bcce9710c139cb52ca71532448c592379e622dbd2a441d68f99809bc; BEV/Side/Front va plot metre-scaled doi chieu cam06: vi tri box nam o cay/coc chong tren dai phan cach, khong thay Cyclist; khong dung box ma nay xac nhan L-XY/L-Z; ground ring proxy +0.491m khac nen cuc bo."
lo1,s05f39,p23,Cyclist,2,P2,Y,E6,chinh,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=676; CVAT task51/job59 ObjectID200 original sha256=2a14ca44bcce9710c139cb52ca71532448c592379e622dbd2a441d68f99809bc; BEV/Side/Front va plot metre-scaled doi chieu cam05: cum diem la hang rao/bui cay dai, khong co Cyclist tai vi tri box; ground proxy +1.077m do nen vung cay khac mat duong; chua xac nhan dich XY hang loat."
lo1,s01f59,p15,Car,2,P2,Y,,,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=198; CVAT task51/job59 ObjectID52 original sha256=2a14ca44bcce9710c139cb52ca71532448c592379e622dbd2a441d68f99809bc; cam09 xac nhan Car that; BEV co bien than xe nam ngoai canh ngang box, nghi lech ngang nhung chua do duoc tam that >0.3m do chi thay mat gan; ground proxy +0.229m; code de trong=chua du bang chung, KHONG phai OK. Sau 3 box: 2 E6 tren cay, 1 chua ro E7; chua xac nhan L-XY toan lo, chua chap nhan lo1_fixed la ban da xac minh."
lo2,s04f12,p9,Car,2,P2,Y,OK,,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); CVAT task52/job60 ObjectID98/server8348; original sha256=43b25e4b9e50e8e388ac5ba7838e89a84c971988518a9e3dbfd66fec3634f9f2; pp_id goc khong co, dinh danh theo frame/pN + hinh hoc doi chieu; cam07 co Car that, BEV/Side/Front va plot giu dung toa do: than xe nam trong box, day gan mat duong, ground proxy +0.074m; khong thay loi hinh hoc he thong o mau nay."
lo2,s01f44,p16,Cyclist,2,P2,Y,E8,nhe,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); CVAT task52/job60 ObjectID40/server8290; original sha256=43b25e4b9e50e8e388ac5ba7838e89a84c971988518a9e3dbfd66fec3634f9f2; pp_id goc khong co, dinh danh theo frame/pN + hinh hoc; Cyclist that trong cam08/09, phan xe/chan bi hang cay/dai phan cach che, trong khi occluded=false; BEV/Side/Front khong thay lech hinh hoc lap lai, ground proxy +0.168m; E8 loi le, khong suy rong thanh loi ca lo."
lo6,s04f47,p5,Car,3,P2,Y,OK,,le,Y,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=527; CVAT task53/job61 ObjectID150 fixed sha256=3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9; khac mau P1 vong2; cam01 Car that; Side/Front va plot day box gan mat duong, ground proxy +0.490->+0.040m sau dz=-0.45; mau nay ung ho phep sua, chua thay the QC ca lo."
lo6,s03f57,p23,Cyclist,3,P2,Y,E6,chinh,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=152; CVAT task53/job61 ObjectID129 fixed sha256=3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9; cam08 tai vi tri box la bui cay, khong Cyclist; BEV/Side/Front co cum diem thuc vat; ground proxy sau sua +0.399m khong duoc coi la xac nhan L-Z tren vat that; can ghi E6 loi le."
lo6,s02f34,p29,Car,3,P2,Y,,,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=602; CVAT task53/job61 ObjectID105 fixed sha256=3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9; dung 1 luot du phong lo6 vi Cyclist mau truoc la E6; chon Car nhieu diem nhat frame chua dung, khong loc residual; cam01 Car that nhung banh/nen bi hang rao che; Side/Front va plot: ring ground proxy +0.349m, nen ngay canh box cao hon ring, chua xac dinh day sai >0.3m; code trong=CHUA_RO, khong phai OK. Chua du 2 mau vat that xac minh ro rang de chot phep sua."
lo1,s01f29,p33,Car,3,P3,Y,E7,nhe,le,Y,"pp_id=978; tren lo1_fixed: con lech BEV, side view OK, vat that"
lo1,s01f59,p11,Car,3,P3,Y,E7,nhe,le,Y,"pp_id=480; tren lo1_fixed: con lech BEV, side view OK, vat that"
lo2,s03f33,p12,Cyclist,3,P3,Y,OK,,le,N,object 12; pp_id khong co trong prelabel.json; nguoi soi xac nhan box on
lo2,s04f12,p22,Car,3,P3,Y,OK,,le,N,object 22; pp_id khong co trong prelabel.json; nguoi soi xac nhan box on
````
<!-- preserved-file:ket-qua/audit_log.csv:end -->

### A2. ket-qua/decision.md

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/decision.md`. Lịch sử sau khóa: `01edd71 Complete audit evidence and QC summaries`.

<!-- preserved-file:ket-qua/decision.md:begin -->
````md
# Quyết định cho 6 batch · Nhóm P3riod

Seed QC: `random.seed("P3riod")` · lệnh: `python scripts/qc_sample.py draw data --group P3riod --fixed ket-qua --out ket-qua/qc.csv` · số box: 60

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
| --- | --- | --- | ---: | ---: | --- | --- |
| lo1 | Release | L-XY (đã sửa `dx=-0,40, dy=+0,35`) | 4 | 0 | quy trình | Đã xóa `L-XY`, tổng điểm trong box 30 406 → 45 774 (+50%); cờ `L-Z` Cyclist sau sửa do vỉa hè cao hơn mặt đường |
| lo2 | Release | L-NONE | 1 | 0 | — | Script `L-NONE` trên mọi chỉ số; P2 soi 2 box không thấy lỗi hình học hệ thống |
| lo3 | Release | L-YAW Cyclist (đã sửa `dyaw=+3,1416`) | 1 | 0 | quy trình | `cyc_opp_car8m` giảm 7/17 (41,2%) → 3/17 (17,6%), về `L-NONE`; 2/2 box xác minh sau sửa đúng hướng |
| lo4 | Release | L-SIZE Car (đã sửa `scale=1,16 --keep-base`) | 4 | 0 | quy trình | Car `lwh` về `4,11×1,72×1,48 m`, `in_table_4_3` 0,00 → 0,53, cờ E3 48 → 1, về `L-NONE` |
| lo5 | Release | L-NONE | 0 | 0 | — | Script `L-NONE`; P4 (3 box) + P1 (2 box) xác nhận sạch cả lô, chỉ có lỗi lẻ E6 (box ma nhận nhầm cây/mặt đường) |
| lo6 | Release | L-Z toàn lô (đã sửa `dz=-0,45`) | 3 | 0 | quy trình | `batch_report_sau_sua.json` về `L-NONE`, E2 Car 91 → 35; QC 9 box có 0 lỗi E2, 2/2 xe thật sát mặt đường (`dz=+0,04..+0,08 m`). `qc_sample summary` gợi ý Rework do 3/9 là E6 lẻ của model PointPillars trên bụi cây (tương tự các lô khác), nhóm chọn **Release** theo đúng luật README (lỗi lẻ model ghi phiếu lỗi, không làm hỏng lô) |

Luật quyết định nhóm dùng: Giữ đúng luật trong README (xét trên tệp cuối `final_file` sau sửa: chỉ Rework nếu vẫn còn lỗi cả lô lặp trên một class lệch rõ so với các lô khác; lỗi lẻ như box ma `E6` trên bụi cây xuất hiện chung ở mọi lô PointPillars được ghi vào báo cáo lỗi model & phiếu lỗi, không giữ Hold/Rework lô đã gỡ xong lỗi cả lô).
````
<!-- preserved-file:ket-qua/decision.md:end -->

### A3. ket-qua/diagnosis.json

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/diagnosis.json`. Lịch sử sau khóa: `01edd71 Complete audit evidence and QC summaries`.

<!-- preserved-file:ket-qua/diagnosis.json:begin -->
````json
{
  "group": "P3riod",
  "lots": {
    "lo1": {
      "flag": true,
      "type": "L-XY",
      "scope": "ALL",
      "fix": {
        "dx": -0.4,
        "dy": 0.35
      },
      "evidence": "batch_rule_xy: Cyclist sys_dx=+0.217, sys_dy=-0.242, sys_dxy=0.325m (n=64); quet grid LiDAR: dich (-0.40, +0.35) tang tong diem trong box 30406->45774 (+50%), xoa co L-XY; kiem anh camera ban sua om khit Car (s01f29:p33) va Cyclist (s03f49:p7); co L-Z Cyclist (+0.314m) sau sua do lan xe dap tren via he cao hon mat duong. P2 V2: 2 box Cyclist E6 tren cay, 1 Car chua du bang chung E7; P3 V3 tren lo1_fixed: 2 Car that (s01f29:p33 pp_id=978; s01f59:p11 pp_id=480) con lech BEV, side view OK; giu Release theo quyet dinh nhom nhung ghi ro gioi han xac minh.",
      "verdict": "Release",
      "root_cause": "quy trình",
      "opened": 5,
      "final_file": "lo1_fixed.json"
    },
    "lo2": {
      "flag": false,
      "type": "L-NONE",
      "scope": "",
      "fix": {},
      "evidence": "batch_report.json: L-NONE tren tat ca chi so (Car n=61 base=-1.75m, dz_g=+0.079m, sxy=(+0.177,+0.032)); P2 vong 2 soi 2 box (s04f12:p9 Car OK, s01f44:p16 Cyclist chi loi le E8 nhe), khong co loi he thong ca lo. P3 V3 xem them s03f33:p12 Cyclist va s04f12:p22 Car, ca hai OK; prelabel goc khong co pp_id nen nhan dien bang frame/pN.",
      "verdict": "Release",
      "root_cause": "",
      "opened": 4,
      "final_file": ""
    },
    "lo3": {
      "flag": true,
      "type": "L-YAW",
      "scope": "Cyclist",
      "fix": {
        "dyaw": 3.1416
      },
      "evidence": "batch_rule_yaw: cyc_opp_car8m=7/17 (41.2%); soi anh camera 3 box (s03f45:p3/pp=957, s03f45:p2/pp=277, s05f24:p9/pp=483) xac nhan 100% Cyclist quay nguoc 180 do trong khi Car dung huong; sau sua --class Cyclist --dyaw 3.14159265 (38 box), cyc_opp_car8m giam 41.2%->17.6% (L-NONE), xac minh 2 box khac (s04f59:p9, s05f24:p30) dung huong.",
      "verdict": "Release",
      "root_cause": "quy trình",
      "opened": 5,
      "final_file": "lo3_fixed.json"
    },
    "lo4": {
      "flag": true,
      "type": "L-SIZE",
      "scope": "Car",
      "fix": {
        "scale_l": 1.16,
        "scale_w": 1.16,
        "scale_h": 1.16,
        "keep_base": true
      },
      "evidence": "batch_rule_size: 135 Car thu nho dong loat ~0.86x (median lwh=3.54x1.49x1.27m, in_table_4_3=0.00, 48/135 co E3); sau sua --class Car --scale 1.16 --keep-base, lwh ve 4.11x1.72x1.48m, in_table_4_3=0.53, E3 giam 48->1, tong diem LiDAR Car tang 17763->40002, L-NONE; P4 vong 3 xac minh s02f27:p9 OK, s04f07:p6 kich thuoc om tot (pts 2424->4404).",
      "verdict": "Release",
      "root_cause": "quy trình",
      "opened": 2,
      "final_file": "lo4_fixed.json"
    },
    "lo5": {
      "flag": false,
      "type": "L-NONE",
      "scope": "",
      "fix": {},
      "evidence": "batch_report.json: L-NONE (Car dz_g=+0.143m, in_4_3=0.69; Cyclist dz_g=+0.026m, cyc_opp_car8m=13%); P4 vong 2 (s05f19:p33 OK, s02f33:p28 OK, s01f40:p29 E6 cay) va P1 vong 3 (s01f18:p17 OK, s04f58:p12 E6) xac nhan khong co loi ca lo, chi co loi le E6 cua model.",
      "verdict": "Release",
      "root_cause": "",
      "opened": 5,
      "final_file": ""
    },
    "lo6": {
      "flag": true,
      "type": "L-Z",
      "scope": "ALL",
      "fix": {
        "dz": -0.45
      },
      "evidence": "batch_rule_base: Car median_base=-1.23m (dz_g=+0.518m, 91/128 E2), Cyclist dz_g=+0.555m (40/59 E2); P1 vong 2 soi 3/3 box (s01f43:p19, s05f41:p7, s01f56:p38) deu bay ~0.5m; sau sua --dz -0.45 toan lo (192 box), E2 Car giam 91->35, diem trong box tang 40497->45884, L-NONE; P2 vong 3 (s04f47:p5 OK) va QC P4 (0/9 E2, xe that s01f43:p10 dz=+0.08m va s02f34:p11 dz=+0.04m sat mat duong).",
      "verdict": "Release",
      "root_cause": "quy trình",
      "opened": 6,
      "final_file": "lo6_fixed.json"
    }
  }
}
````
<!-- preserved-file:ket-qua/diagnosis.json:end -->

### A4. ket-qua/fix_log.csv

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/fix_log.csv`. Lịch sử sau khóa: `7a81e71 Record P3 lo1 round 3 review`.

<!-- preserved-file:ket-qua/fix_log.csv:begin -->
````csv
lot,scope,class,param,value,reason,n_boxes,before,after,rechecked
lo1,toan_lo,ALL,dx_dy,"-0.40,+0.35",L-XY dich ngang toan lo (grid LiDAR: Car +45% diem; Cyclist +73% diem; sys_dxy=0.325m),220,Cyclist sys_dxy=0.325m; tong 30406 diem trong box,L-XY het canh bao; tong 45774 diem trong box; con L-Z Cyclist median_dz_ground=+0.314m. P2 vong2: 2 E6 tren cay va 1 Car chua ro E7; chua xac nhan dich XY toan lo; cho P3 vong3,"P3 V3: s01f29:p33 (pp_id=978) va s01f59:p11 (pp_id=480) con lech BEV; side view OK; can kiem tra tiep, chua ket luan sua dat"
lo4,theo_class,Car,scale_lwh_keep_base,"1.16,1.16,1.16",L-SIZE Car bi thu nho dong loat (~0.86x so voi trung vi 4 lo sach),135,"Car lwh=(3.54,1.49,1.27)m; in_4_3=0.00","Car lwh=(4.11,1.72,1.48)m; in_4_3=0.53; base=-1.70m; L-NONE",s04f07:p6 (size OK; con E2 le tu goc); s02f27:p9 (OK)
lo6,toan_lo,ALL,dz,-0.45,L-Z toan lo bay cao hon mat dat ~0.45-0.52m,192,Car dz_g=+0.518m (base -1.23); Cyclist dz_g=+0.555m (base -0.89),Car base=-1.68m; Cyclist base=-1.34m; L-NONE,"P2 vong3: s04f47:p5 OK; s03f57:p23 E6 (cay, khong dung xac minh do cao); s02f34:p29 CHUA_RO E2 (ring +0.349m, nen/banh bi che). Da kiem 3 box khac P1; CHUA_DAT 2 mau vat that xac minh ro rang; cho QC/quyet dinh P4. fixed SHA256 3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9"
lo3,theo_class,Cyclist,dyaw,3.14159265,L-YAW Cyclist quay nguoc 180 do tren ca 4 frame kiem camera (Car dung huong),38,cyc_opp_car8m=7/17 (41.2%); 3/3 Cyclist gan nguoc 180 do tren camera,cyc_opp_car8m=3/17 (17.6%); L-NONE,s04f59:p9 (OK); s05f24:p30 (OK)
````
<!-- preserved-file:ket-qua/fix_log.csv:end -->

### A5. ket-qua/model_defect_report.md

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/model_defect_report.md`. Lịch sử sau khóa: `01edd71 Complete audit evidence and QC summaries`.

<!-- preserved-file:ket-qua/model_defect_report.md:begin -->
````md
# Báo cáo lỗi model · Nhóm P3riod

## 1. Tóm tắt

Trong 6 lô pre-label (`lo1`–`lo6`, 1.060 box trong bán kính 50 m trước sửa, 516 cờ trên 456 box), script cảnh báo lo1 L-XY, lo3 L-YAW, lo4 L-SIZE và lo6 L-Z. Sau sửa, lo3 Cyclist được xoay +π trên 38 box; tỉ lệ ngược hướng Car gần nhất giảm 7/17 (41,2%) xuống 3/17 (17,6%), và 2 box mới được xác minh đúng hướng. Lo4 Car được scale 1,16; tỉ lệ trong Bảng 4.3 tăng 0/135 lên 71/135, E3 giảm 48 xuống 1; P4 kiểm 2 box mới, một box đạt kích thước nhưng còn E2 lẻ, box còn lại OK. Lo6 dịch dz=-0,45 m; batch report sau sửa hết L-Z, P2 Vòng 3 có một xe thật cải thiện rõ, một box E6 trên cây và một xe thật chưa kết luận do bị che; QC P4 có 0/9 lỗi E2. Nhóm ghi Release cho lo3, lo4, lo6 trong `diagnosis.json`.

Lo1 cần nêu giới hạn bằng chứng: phép dịch (-0,40,+0,35) tăng điểm LiDAR trong box 30.406→45.774 (+50%) và báo cáo sau sửa hết L-XY, nhưng hai box Car P3 kiểm trên bản sửa (`s01f29:p33`, `s01f59:p11`) còn lệch BEV dù side view ổn. P2 Vòng 2 có hai E6 trên cây và một Car chưa đủ bằng chứng kết luận E7. Nhóm chọn Release trong `diagnosis.json`, nhưng mẫu CVAT chưa chứng minh mọi box đã được căn chỉnh.

Lo2 và lo5 là L-NONE theo script. Lo2: P2 ghi một Car OK và một Cyclist E8 nhẹ do bị che; P3 kiểm thêm Car và Cyclist đều OK. Lo5: P4 và P1 xác nhận không có lỗi lô, chỉ có lỗi lẻ E6; QC P3 chấm 11 box (9 OK, 2 E2 nhẹ). Tổng QC nhóm là 60 box, mỗi lô đạt ít nhất 8.


## 2. Lỗi theo class × khoảng cách × batch

Số liệu dạng `số box bị gắn cờ / tổng số box` trong bán kính ngang 50 m (nguồn: `ket-qua/flags.csv` và `data/lo<n>/prelabel.json` trước khi sửa):

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
| --- | --- | ---: | ---: | ---: | --- |
| lo1 | Car | 10/29 | 22/55 | 24/57 | `flags.csv` (E2:50, E3:1, E6:12) |
| lo1 | Cyclist | 7/9 | 23/35 | 8/25 | `flags.csv` (E2:35, E6:4) |
| lo1 | Pedestrian | 0/1 | 2/3 | 4/5 | `flags.csv` (E2:5, E3:1, E6:2) |
| lo2 | Car | 1/17 | 3/17 | 4/27 | `flags.csv` (E2:7, E3:1) |
| lo2 | Cyclist | 0/3 | 5/16 | 4/11 | `flags.csv` (E2:5, E3:8) |
| lo2 | Pedestrian | 1/3 | 0/5 | 1/5 | `flags.csv` (E2:2, E6:1) |
| lo2 | Truck | 0/3 | 1/3 | 0/2 | `flags.csv` (E2:1) |
| lo2 | Bus | 0/0 | 0/0 | 1/2 | `flags.csv` (E3:1) |
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo4 | Car | 17/28 | 24/51 | 24/56 | `flags.csv` (E2:36, E3:48, E6:9) |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 | `flags.csv` (E2:14) |
| lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | `flags.csv` (E2:2, E3:1) |
| lo5 | Car | 8/29 | 17/36 | 16/58 | `flags.csv` (E2:36, E6:10) |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 | `flags.csv` (E2:18) |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | `flags.csv` (E2:7, E3:3) |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |

**Nhận xét theo khoảng cách:**
- Ở các lô hỏng nặng (`lo6` L-Z và `lo4` L-SIZE), tỉ lệ cờ cao đồng đều ngay cả ở cự ly gần `< 15 m` (`lo6 Car`: `29/32 = 90,6%`; `lo4 Car`: `17/28 = 60,7%`), chứng tỏ đây là lỗi hệ thống chứ không phải do LiDAR thưa ở xa.
- Ở các lô sạch (`lo2`, `lo3 Car`, `lo5`), cờ tập trung nhiều hơn ở dải xa `30–50 m` (nơi điểm LiDAR thưa khiến `E6` và `E2` tăng tự nhiên).

## 3. Nguyên nhân gốc

*(Ghi chú: `lo6` đã có bằng chứng trực tiếp từ side-view CVAT; các lô còn lại hiện là giả thuyết kỹ thuật dựa trên số liệu script/LiDAR và sẽ chốt sau khi hoàn tất Vòng 2–3 CVAT.)*

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
| --- | --- | --- |
| lo1 | `quy trình` (giả thuyết lệch XY ở bước xuất; CVAT chưa thống nhất) | Grid search tăng điểm trong box +50% và batch report hết L-XY. P2 Vòng 2 có 2 E6 và 1 box Car chưa rõ; P3 Vòng 3 có 2 Car thật còn lệch BEV, side view OK. Quyết định Release có trong diagnosis, song mẫu CVAT chưa xác nhận dứt điểm phép sửa. |
| lo2 | Không có lỗi lô được xác nhận | Script L-NONE; P2 xem 2 box (Car OK, Cyclist E8 nhẹ do che khuất); P3 xem 2 box khác (Car và Cyclist OK). Không suy rộng E8 lẻ thành lỗi cả lô. |
| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
| lo4 | `quy trình` (hệ số chuẩn hóa Car khi xuất) | Car n=135, median lwh 3,54×1,49×1,27 m, in_table_4_3=0/135; sau scale 1,16 đạt 71/135. P4 xác minh hai box: một box kích thước đạt nhưng E2 lẻ còn lại; box kia OK. |
| lo5 | Không có lỗi lô được xác nhận | P4/P1 kiểm 5 lượt, xác nhận L-NONE; E6 box ma là lỗi lẻ. QC P3: 11 box, 9 OK, 2 E2 nhẹ. |
| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |

## 4. So với Day 24

Đối chiếu với các điểm yếu của nhóm ở **Day 24** (gán nhãn thủ công 3D trên CVAT):
1. **Lỗi box phải chỉnh:** T1 Day 24 frame s05f44 có 15 box Car: 11 giữ, 3 sửa và 1 xóa; công sửa 6,8 phút so với 19 phút vẽ mới. Tức 4/15 box pre-label cần can thiệp trong mẫu này. Day 25 lo6 có lỗi độ cao đồng hướng trên nhiều box (Car median dz_ground +0,518 m); nhóm sửa một lần toàn lô dz=-0,45 m, batch hết L-Z và QC có 0/9 E2. Day 24 không có phép đo độ cao để kết luận cùng nguyên nhân, chỉ so sánh được loại công việc cần chỉnh.
2. **Box thiếu và box ma:** T1 Day 24 có 5 box vật thật bị bỏ sót và 1 pre-label bị xóa trên frame mẫu. Day 25 cũng ghi nhận lỗi hiện diện/không hiện diện: lo5 có Pedestrian box ma E6 ở s01f40:p29; QC lo6 phát hiện E6 trên cây và E8 bị che. Đây là đối chiếu về hai kiểu lỗi, không coi các mẫu khác ngày là cùng tỉ lệ hay cùng nguyên nhân.
3. **Giới hạn bằng chứng Day 24:** T1 chỉ có số tổng giữ/sửa/xóa/thêm, không có bảng mã E hoặc breakdown theo khoảng cách. Vì vậy không thể khẳng định số lỗi yaw hay lỗi xa cụ thể ở Day 24; phần đối chiếu Day 25 dùng kết quả T1 tổng hợp và nêu rõ giới hạn này.

## 5. Chưa xem

- **Cự ly `> 50 m`:** Không đưa vào thống kê theo quy định `MAX_RANGE = 50 m` vì điểm LiDAR quá thưa, không đủ bằng chứng kết luận lỗi cả lô.
- **Class ít mẫu (`Bus: 2` và `Truck: 8` ở `lo2`; `Pedestrian: 5–13` ở các lô):** Số lượng quá ít để chạy kiểm định thống kê cấp lô (`n < 12–15`), nhóm chỉ kiểm tra chọn lọc khi chấm QC ở T6.
- **Lỗi `E5` (thiếu box), `E4` (sai class) và `E8` (che khuất):** Script không phát hiện trực tiếp được; nhóm chỉ ghi nhận trong phạm vi các box/frame đã mở ở T4 và mẫu QC T6 (≥ 60 box).
- **Độ phủ rule của script:** `rule_size` (`E3`) dùng Bảng 4.3 nới ±15% nên vẫn có box ngoài Bảng 4.3 không bị gắn cờ `E3` (ví dụ `lo4 s04f27:p7`); `flags.csv` chưa xuất ứng viên `E1` (ngược yaw) theo từng box.
- **Lượt CVAT:** `audit_log.csv` ghi 27 lượt opened=Y (lo1=5, lo2=4, lo3=5, lo4=2, lo5=5, lo6=6), dưới trần 40. QC không trừ ngân sách này.
- **Lo1 sau sửa:** Hai Car P3 kiểm còn lệch BEV; một box P2 chưa đủ bằng chứng đo lệch >0,3 m. Báo cáo script hết L-XY nhưng xác nhận CVAT còn giới hạn; nhóm vẫn ghi Release trong diagnosis.
- **Lo6 sau sửa:** Một box xe thật P2 xác nhận cải thiện; một E6 trên cây và một xe thật bị che chưa rõ. QC có 0/9 E2. Không tính box cây là bằng chứng độ cao trên vật thật.
- **Day 24:** Các điểm yếu được đối chiếu định tính với báo cáo T1; không có số đo Day 24 để khẳng định đó là thống kê định lượng.
````
<!-- preserved-file:ket-qua/model_defect_report.md:end -->

### A6. ket-qua/tickets/TK-1.md

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/tickets/TK-1.md`. Lịch sử sau khóa: `01edd71 Complete audit evidence and QC summaries`.

<!-- preserved-file:ket-qua/tickets/TK-1.md:begin -->
````md
# TK-1 · Lo1 có dấu hiệu lệch ngang L-XY; xác nhận sau sửa còn chưa thống nhất

- **Mã:** TK-1
- **Batch:** lo1
- **Mức:** nang
- **Trạng thái:** theo dõi sau sửa; quyết định nhóm Release
- **Kiểu:** L-XY
- **Hiện tượng:** Toàn bộ 220 box trong `lo1` bị dịch ngang hệ thống khoảng `(+0,40 m, -0,35 m)` trên mặt phẳng XY so với cụm điểm LiDAR thực tế (`Cyclist` lệch hệ thống khử hướng tâm `sys_dx = +0,217 m`, `sys_dy = -0,242 m`, `hypot = 0,325 m`).
- **Bằng chứng:** `batch_report.json` báo `sys_dxy_cyclist=0,325 m` (n=64), vượt ngưỡng 0,25 m; grid search dịch `dx=-0,40, dy=+0,35` làm tổng điểm trong box tăng 30.406→45.774 (+50%). Tuy nhiên, P2 Vòng 2 xác nhận hai box Cyclist là E6 trên cây và một Car chưa đủ bằng chứng kết luận lệch >0,3 m. P3 Vòng 3 xem hai Car thật trên bản sửa: cả hai còn lệch BEV dù side view ổn. Vì vậy kết quả mở box chưa xác nhận dứt điểm phép sửa toàn lô.
- **Ví dụ:** `s01f29:p33` (pp_id=978, Car, sau sửa còn lệch BEV; side view OK), `s01f59:p11` (pp_id=480, Car, sau sửa còn lệch BEV; side view OK); hai ví dụ trước sửa của P2 là `s01f29:p37` và `s05f39:p23` (Cyclist E6 trên cây).
- **Tác động:** Ảnh hưởng toàn bộ 220 box (`142 Car`, `69 Cyclist`, `9 Pedestrian`); nếu Release nguyên bản, đa số box sẽ lệch tâm `> 0,3 m` (`E7`), giảm mạnh IoU BEV và tăng công sửa thủ công.
- **Đề nghị:** Đội model/pipeline kiểm tra lại bước chuyển đổi hệ tọa độ ngang `(x, y)` hoặc offset ngoại tham chiếu khi xuất pre-label cho lô `lo1`.
- **Đã làm:** Áp dụng `dx=-0,40, dy=+0,35` lên 220 box; báo cáo batch sau sửa hết L-XY nhưng Cyclist có cảnh báo ground delta +0,314 m. Diagnosis nhóm chọn Release. Log CVAT sau sửa ghi hai Car P3 vẫn lệch BEV; do đó phiếu giữ ghi chú về giới hạn xác minh, không tuyên bố mọi box đã căn chuẩn.
````
<!-- preserved-file:ket-qua/tickets/TK-1.md:end -->

### A7. ket-qua/tickets/TK-2.md

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/tickets/TK-2.md`. Lịch sử sau khóa: `01edd71 Complete audit evidence and QC summaries`.

<!-- preserved-file:ket-qua/tickets/TK-2.md:begin -->
````md
# TK-2 · Lô lo6 bị nâng độ cao đáy box (L-Z) trên toàn lô

- **Mã:** TK-2
- **Batch:** lo6
- **Mức:** nang
- **Trạng thái:** đã sửa; nhóm quyết định Release sau QC
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 192 box trong `lo6` (cả `Car`, `Cyclist`, `Pedestrian` trên cả 6 frame) đều bay cao hơn mặt đường khoảng `+0,45–0,55 m` (`Car median_dz_ground = +0,518 m`, `Cyclist = +0,555 m`, `135/192 = 70,3%` box dính cờ `E2`).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_base`: `Car n=128, median_base = -1,23 m, median_dz_ground = +0,518 m`; `Cyclist n=59, median_base = -0,89 m, median_dz_ground = +0,555 m`); `ket-qua/audit_log.csv` dòng 2–4 (P1 đã mở 3/3 box trên CVAT side-view thấy rõ đáy box bay lơ lửng trên mặt đường và cắt mất phần gầm/bánh xe).
- **Ví dụ:** `s01f43:p19` (`pp_id=996`, Car, `r=6,4 m`, `dz_g = +0,56 m`), `s05f41:p7` (`pp_id=500`, Car, `r=6,3 m`, `dz_g = +0,57 m`), `s01f56:p38` (`pp_id=388`, Cyclist, `r=15,2 m`, `dz_g = +1,04 m`).
- **Tác động:** Ảnh hưởng toàn bộ 192 box (`128 Car`, `59 Cyclist`, `5 Pedestrian`); nếu Release nguyên bản, 70,3% box vi phạm `E2` (> 0,3 m), gây sai lệch cao độ nghiêm trọng cho bài toán 3D.
- **Đề nghị:** Đội model kiểm tra lại tham số độ cao cảm biến LiDAR (`z_offset`) hoặc bước ước lượng mặt phẳng đường trước khi suy luận pre-label.
- **Đã làm và xác minh:** Áp dụng `dz=-0,45` cho 192 box; batch report sau sửa hết L-Z, E2 Car giảm 91→35. P2 Vòng 3 xem một xe thật (s04f47:p5), đáy gần mặt đất hơn rõ (+0,490→+0,040 m); một mẫu là E6 trên cây; mẫu xe thật còn lại bị hàng rào che nên chưa đủ kết luận. QC P4 có 0/9 E2, gồm hai xe thật có dz +0,08 m và +0,04 m. Nhóm giữ Release; không dùng box E6 trên cây để kết luận độ cao.
````
<!-- preserved-file:ket-qua/tickets/TK-2.md:end -->

### A8. ket-qua/tickets/TK-3.md

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/tickets/TK-3.md`. Lịch sử sau khóa: `01edd71 Complete audit evidence and QC summaries`.

<!-- preserved-file:ket-qua/tickets/TK-3.md:begin -->
````md
# TK-3 · Lô lo4 bị thu nhỏ kích thước (L-SIZE) trên toàn bộ class Car

- **Mã:** TK-3
- **Batch:** lo4
- **Mức:** nang
- **Trạng thái:** đã sửa; P4 xác minh Vòng 3
- **Kiểu:** L-SIZE
- **Hiện tượng:** Toàn bộ 135 box `Car` trong `lo4` bị thu nhỏ đồng loạt khoảng `0,86×` ở cả 3 chiều so với các lô còn lại và Bảng 4.3 (`median l × w × h = 3,54 × 1,49 × 1,27 m`, tỉ lệ nằm trong Bảng 4.3 bằng **0,00**).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_size`: `Car n=135`, `median_lwh_car = [3.54, 1.486, 1.274]`, `in_table_4_3_car = 0.0`, trong khi 4 lô sạch `lo1, lo3, lo5, lo6` có trung vị `Car` là `4,05 × 1,73 × 1,49 m` và `in_table_4_3 = 0,53–0,69`); `ket-qua/flags.csv` ghi nhận `48/135` box `Car` vượt quá biên ±15% (`E3`). Riêng `Cyclist` (`in_table_4_3 = 0,97`) và độ cao đáy `Car` (`base = -1,70 m`) bình thường.
- **Ví dụ:** `s04f27:p7` (`Car`, `r=6,5 m`, `lwh = 3,92 × 1,57 × 1,23 m`), `s03f52:p31` (`Car`, `r=6,7 m`, `lwh = 3,73 × 1,63 × 1,23 m`), `s05f09:p5` (`Car`, `r=7,7 m`, `lwh = 4,00 × 1,52 × 1,24 m`).
- **Tác động:** Ảnh hưởng 135/170 box của lô (79,4% toàn lô); nếu Release nguyên bản, 100% box `Car` (135/135) rơi ngoài Bảng 4.3 (`in_table_4_3 = 0,00`, `48/135` vượt biên ±15% `E3`), trung vị nhỏ hơn ~0,51 m chiều dài và ~0,22–0,25 m chiều rộng/cao so với trung vị `Car` của 4 lô còn lại (chưa có nhãn Gold độc lập nên cần xác minh trực tiếp trên CVAT).
- **Đề nghị:** Đội model kiểm tra lại hệ số scale/anchor kích thước riêng cho class `Car` trong cấu hình hậu xử lý khi xuất pre-label `lo4`.
- **Đã làm và xác minh:** Scale Car 1,16, giữ base; trung vị về 4,11×1,72×1,48 m, in_table_4_3 tăng 0/135→71/135, E3 giảm 48→1, batch hết L-SIZE. P4 Vòng 3 kiểm s04f07:p6 (kích thước ôm thân xe tốt, còn E2 lẻ đáy +0,37 m) và s02f27:p9 (OK, dz_g=+0,13 m); nhóm giữ bản sửa.
````
<!-- preserved-file:ket-qua/tickets/TK-3.md:end -->

### A9. ket-qua/tickets/TK-4.md

Nguồn: `dc01c3db867c8fa3f29626cadd48cbf86e243e09:ket-qua/tickets/TK-4.md`. Lịch sử sau khóa: `01edd71 Complete audit evidence and QC summaries`.

<!-- preserved-file:ket-qua/tickets/TK-4.md:begin -->
````md
# TK-4 · Lô lo3 bị ngược hướng đầu–đuôi (L-YAW) trên toàn bộ class Cyclist

- **Mã:** TK-4
- **Batch:** lo3
- **Mức:** nang
- **Trạng thái:** đã sửa và xác minh Vòng 3
- **Kiểu:** L-YAW
- **Hiện tượng:** Toàn bộ 38 box `Cyclist` trong `lo3` bị xoay ngược hướng đầu–đuôi 180° (`dyaw = π`), trong khi class `Car` vẫn đúng hướng (`cyc_opp_car8m = 7/17 = 41,2%` trước sửa).
- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_yaw`: `cyclist_opposite_car_8m = 7/17 = 41,2%`); `ket-qua/audit_log.csv` (P4 kiểm tra trực tiếp ảnh camera trên 3/3 box `Cyclist` gần xác nhận 100% bị ngược đầu–đuôi 180° và xác minh lại 2 box khác ở Vòng 3 đều OK sau khi xoay).
- **Ví dụ:** `s03f45:p3`, `s03f45:p2`, `s05f24:p9` (P4 thấy Cyclist ngược 180° trên camera); `s04f59:p9` và `s05f24:p30` (hai box khác xác minh OK sau sửa `lo3_fixed.json`).
- **Tác động:** Ảnh hưởng toàn bộ 38/38 box `Cyclist` trong `lo3`; nếu Release nguyên bản, 100% `Cyclist` vi phạm `E1` (ngược hướng > 90°), gây sai hoàn toàn hướng chuyển động dự đoán.
- **Đề nghị:** Đội model kiểm tra lại quy ước góc `yaw` (cộng/trừ `π`) cho riêng class `Cyclist` trong bước hậu xử lý/xuất pre-label.
- **Đã làm:** Nhóm đã áp dụng `--class Cyclist --dyaw 3.14159265` vào `ket-qua/lo3_fixed.json` (38 box), đưa `cyc_opp_car8m` giảm từ `7/17 (41,2%) → 3/17 (17,6%)`, xóa hoàn toàn cảnh báo `L-YAW` trong `ket-qua/batch_report_sau_sua.json`, và đã xác minh 2 box Vòng 3 (`s04f59:p9`, `s05f24:p30`) đều OK.
````
<!-- preserved-file:ket-qua/tickets/TK-4.md:end -->

## Phụ lục B · Diff gốc với lock-d25 trước khôi phục

<!-- preserved-diff:begin -->
````diff
diff --git a/ket-qua/audit_log.csv b/ket-qua/audit_log.csv
index db39593..3b05245 100644
--- a/ket-qua/audit_log.csv
+++ b/ket-qua/audit_log.csv
@@ -22,3 +22,7 @@ lo2,s01f44,p16,Cyclist,2,P2,Y,E8,nhe,le,N,"P2 AI-assisted (Coach cho phep theo x
 lo6,s04f47,p5,Car,3,P2,Y,OK,,le,Y,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=527; CVAT task53/job61 ObjectID150 fixed sha256=3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9; khac mau P1 vong2; cam01 Car that; Side/Front va plot day box gan mat duong, ground proxy +0.490->+0.040m sau dz=-0.45; mau nay ung ho phep sua, chua thay the QC ca lo."
 lo6,s03f57,p23,Cyclist,3,P2,Y,E6,chinh,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=152; CVAT task53/job61 ObjectID129 fixed sha256=3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9; cam08 tai vi tri box la bui cay, khong Cyclist; BEV/Side/Front co cum diem thuc vat; ground proxy sau sua +0.399m khong duoc coi la xac nhan L-Z tren vat that; can ghi E6 loi le."
 lo6,s02f34,p29,Car,3,P2,Y,,,le,N,"P2 AI-assisted (Coach cho phep theo xac nhan nguoi dung); pp_id=602; CVAT task53/job61 ObjectID105 fixed sha256=3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9; dung 1 luot du phong lo6 vi Cyclist mau truoc la E6; chon Car nhieu diem nhat frame chua dung, khong loc residual; cam01 Car that nhung banh/nen bi hang rao che; Side/Front va plot: ring ground proxy +0.349m, nen ngay canh box cao hon ring, chua xac dinh day sai >0.3m; code trong=CHUA_RO, khong phai OK. Chua du 2 mau vat that xac minh ro rang de chot phep sua."
+lo1,s01f29,p33,Car,3,P3,Y,E7,nhe,le,Y,"pp_id=978; tren lo1_fixed: con lech BEV, side view OK, vat that"
+lo1,s01f59,p11,Car,3,P3,Y,E7,nhe,le,Y,"pp_id=480; tren lo1_fixed: con lech BEV, side view OK, vat that"
+lo2,s03f33,p12,Cyclist,3,P3,Y,OK,,le,N,object 12; pp_id khong co trong prelabel.json; nguoi soi xac nhan box on
+lo2,s04f12,p22,Car,3,P3,Y,OK,,le,N,object 22; pp_id khong co trong prelabel.json; nguoi soi xac nhan box on
diff --git a/ket-qua/decision.md b/ket-qua/decision.md
index bda2fd7..b2b2ac6 100644
--- a/ket-qua/decision.md
+++ b/ket-qua/decision.md
@@ -4,11 +4,11 @@ Seed QC: `random.seed("P3riod")` · lệnh: `python scripts/qc_sample.py draw da
 
 | Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
 | --- | --- | --- | ---: | ---: | --- | --- |
-| lo1 | Release | L-XY (đã sửa `dx=-0,40, dy=+0,35`) | *(chờ gom QC P1)* | *(chờ gom QC P1)* | quy trình | Đã xóa `L-XY`, tổng điểm trong box 30 406 → 45 774 (+50%); cờ `L-Z` Cyclist sau sửa do vỉa hè cao hơn mặt đường |
-| lo2 | Release | L-NONE | *(chờ gom QC P1)* | *(chờ gom QC P1)* | — | Script `L-NONE` trên mọi chỉ số; P2 soi 2 box không thấy lỗi hình học hệ thống |
-| lo3 | Release | L-YAW Cyclist (đã sửa `dyaw=+3,1416`) | *(chờ gom QC P2)* | *(chờ gom QC P2)* | quy trình | `cyc_opp_car8m` giảm 7/17 (41,2%) → 3/17 (17,6%), về `L-NONE`; 2/2 box xác minh sau sửa đúng hướng |
-| lo4 | Release | L-SIZE Car (đã sửa `scale=1,16 --keep-base`) | *(chờ gom QC P2)* | *(chờ gom QC P2)* | quy trình | Car `lwh` về `4,11×1,72×1,48 m`, `in_table_4_3` 0,00 → 0,53, cờ E3 48 → 1, về `L-NONE` |
-| lo5 | Release | L-NONE | *(chờ gom QC P3)* | *(chờ gom QC P3)* | — | Script `L-NONE`; P4 (3 box) + P1 (2 box) xác nhận sạch cả lô, chỉ có lỗi lẻ E6 (box ma nhận nhầm cây/mặt đường) |
-| lo6 | Release | L-Z toàn lô (đã sửa `dz=-0,45`) | 3 (đều là E6 lẻ trên bụi cây/thân cây, 0 E2) | 0 | quy trình | `batch_report_sau_sua.json` về `L-NONE`, E2 Car 91 → 35; QC 9 box có 0 lỗi E2, 2/2 xe thật sát mặt đường (`dz=+0,04..+0,08 m`). `qc_sample summary` gợi ý Rework do 3/9 là E6 lẻ của model PointPillars trên bụi cây (tương tự các lô khác), nhóm chọn **Release** theo đúng luật README (lỗi lẻ model ghi phiếu lỗi, không làm hỏng lô) |
+| lo1 | Release | L-XY (đã sửa `dx=-0,40, dy=+0,35`) | 4 | 0 | quy trình | Đã xóa `L-XY`, tổng điểm trong box 30 406 → 45 774 (+50%); cờ `L-Z` Cyclist sau sửa do vỉa hè cao hơn mặt đường |
+| lo2 | Release | L-NONE | 1 | 0 | — | Script `L-NONE` trên mọi chỉ số; P2 soi 2 box không thấy lỗi hình học hệ thống |
+| lo3 | Release | L-YAW Cyclist (đã sửa `dyaw=+3,1416`) | 1 | 0 | quy trình | `cyc_opp_car8m` giảm 7/17 (41,2%) → 3/17 (17,6%), về `L-NONE`; 2/2 box xác minh sau sửa đúng hướng |
+| lo4 | Release | L-SIZE Car (đã sửa `scale=1,16 --keep-base`) | 4 | 0 | quy trình | Car `lwh` về `4,11×1,72×1,48 m`, `in_table_4_3` 0,00 → 0,53, cờ E3 48 → 1, về `L-NONE` |
+| lo5 | Release | L-NONE | 0 | 0 | — | Script `L-NONE`; P4 (3 box) + P1 (2 box) xác nhận sạch cả lô, chỉ có lỗi lẻ E6 (box ma nhận nhầm cây/mặt đường) |
+| lo6 | Release | L-Z toàn lô (đã sửa `dz=-0,45`) | 3 | 0 | quy trình | `batch_report_sau_sua.json` về `L-NONE`, E2 Car 91 → 35; QC 9 box có 0 lỗi E2, 2/2 xe thật sát mặt đường (`dz=+0,04..+0,08 m`). `qc_sample summary` gợi ý Rework do 3/9 là E6 lẻ của model PointPillars trên bụi cây (tương tự các lô khác), nhóm chọn **Release** theo đúng luật README (lỗi lẻ model ghi phiếu lỗi, không làm hỏng lô) |
 
 Luật quyết định nhóm dùng: Giữ đúng luật trong README (xét trên tệp cuối `final_file` sau sửa: chỉ Rework nếu vẫn còn lỗi cả lô lặp trên một class lệch rõ so với các lô khác; lỗi lẻ như box ma `E6` trên bụi cây xuất hiện chung ở mọi lô PointPillars được ghi vào báo cáo lỗi model & phiếu lỗi, không giữ Hold/Rework lô đã gỡ xong lỗi cả lô).
diff --git a/ket-qua/diagnosis.json b/ket-qua/diagnosis.json
index 7c31f06..2dddb5e 100644
--- a/ket-qua/diagnosis.json
+++ b/ket-qua/diagnosis.json
@@ -9,10 +9,10 @@
         "dx": -0.4,
         "dy": 0.35
       },
-      "evidence": "batch_rule_xy: Cyclist sys_dx=+0.217, sys_dy=-0.242, sys_dxy=0.325m (n=64); quet grid LiDAR: dich (-0.40, +0.35) tang tong diem trong box 30406->45774 (+50%), xoa co L-XY; kiem anh camera ban sua om khit Car (s01f29:p33) va Cyclist (s03f49:p7); co L-Z Cyclist (+0.314m) sau sua do lan xe dap tren via he cao hon mat duong.",
+      "evidence": "batch_rule_xy: Cyclist sys_dx=+0.217, sys_dy=-0.242, sys_dxy=0.325m (n=64); quet grid LiDAR: dich (-0.40, +0.35) tang tong diem trong box 30406->45774 (+50%), xoa co L-XY; kiem anh camera ban sua om khit Car (s01f29:p33) va Cyclist (s03f49:p7); co L-Z Cyclist (+0.314m) sau sua do lan xe dap tren via he cao hon mat duong. P2 V2: 2 box Cyclist E6 tren cay, 1 Car chua du bang chung E7; P3 V3 tren lo1_fixed: 2 Car that (s01f29:p33 pp_id=978; s01f59:p11 pp_id=480) con lech BEV, side view OK; giu Release theo quyet dinh nhom nhung ghi ro gioi han xac minh.",
       "verdict": "Release",
       "root_cause": "quy trình",
-      "opened": 3,
+      "opened": 5,
       "final_file": "lo1_fixed.json"
     },
     "lo2": {
@@ -20,10 +20,10 @@
       "type": "L-NONE",
       "scope": "",
       "fix": {},
-      "evidence": "batch_report.json: L-NONE tren tat ca chi so (Car n=61 base=-1.75m, dz_g=+0.079m, sxy=(+0.177,+0.032)); P2 vong 2 soi 2 box (s04f12:p9 Car OK, s01f44:p16 Cyclist chi loi le E8 nhe), khong co loi he thong ca lo.",
+      "evidence": "batch_report.json: L-NONE tren tat ca chi so (Car n=61 base=-1.75m, dz_g=+0.079m, sxy=(+0.177,+0.032)); P2 vong 2 soi 2 box (s04f12:p9 Car OK, s01f44:p16 Cyclist chi loi le E8 nhe), khong co loi he thong ca lo. P3 V3 xem them s03f33:p12 Cyclist va s04f12:p22 Car, ca hai OK; prelabel goc khong co pp_id nen nhan dien bang frame/pN.",
       "verdict": "Release",
       "root_cause": "",
-      "opened": 2,
+      "opened": 4,
       "final_file": ""
     },
     "lo3": {
diff --git a/ket-qua/fix_log.csv b/ket-qua/fix_log.csv
index 50e1f2c..c1bf3c8 100644
--- a/ket-qua/fix_log.csv
+++ b/ket-qua/fix_log.csv
@@ -1,5 +1,5 @@
 lot,scope,class,param,value,reason,n_boxes,before,after,rechecked
-lo1,toan_lo,ALL,dx_dy,"-0.40,+0.35",L-XY dich ngang toan lo (grid LiDAR: Car +45% diem; Cyclist +73% diem; sys_dxy=0.325m),220,Cyclist sys_dxy=0.325m; tong 30406 diem trong box,L-XY het canh bao; tong 45774 diem trong box; con L-Z Cyclist median_dz_ground=+0.314m. P2 vong2: 2 E6 tren cay va 1 Car chua ro E7; chua xac nhan dich XY toan lo; cho P3 vong3,cho_xac_minh_vong3
-lo4,theo_class,Car,scale_lwh_keep_base,"1.16,1.16,1.16",L-SIZE Car bi thu nho dong loat (~0.86x so voi trung vi 4 lo sach),135,"Car lwh=(3.54,1.49,1.27)m; in_4_3=0.00","Car lwh=(4.11,1.72,1.48)m; in_4_3=0.53; base=-1.70m; L-NONE","s04f07:p6 (size OK; con E2 le tu goc); s02f27:p9 (OK)"
+lo1,toan_lo,ALL,dx_dy,"-0.40,+0.35",L-XY dich ngang toan lo (grid LiDAR: Car +45% diem; Cyclist +73% diem; sys_dxy=0.325m),220,Cyclist sys_dxy=0.325m; tong 30406 diem trong box,L-XY het canh bao; tong 45774 diem trong box; con L-Z Cyclist median_dz_ground=+0.314m. P2 vong2: 2 E6 tren cay va 1 Car chua ro E7; chua xac nhan dich XY toan lo; cho P3 vong3,"P3 V3: s01f29:p33 (pp_id=978) va s01f59:p11 (pp_id=480) con lech BEV; side view OK; can kiem tra tiep, chua ket luan sua dat"
+lo4,theo_class,Car,scale_lwh_keep_base,"1.16,1.16,1.16",L-SIZE Car bi thu nho dong loat (~0.86x so voi trung vi 4 lo sach),135,"Car lwh=(3.54,1.49,1.27)m; in_4_3=0.00","Car lwh=(4.11,1.72,1.48)m; in_4_3=0.53; base=-1.70m; L-NONE",s04f07:p6 (size OK; con E2 le tu goc); s02f27:p9 (OK)
 lo6,toan_lo,ALL,dz,-0.45,L-Z toan lo bay cao hon mat dat ~0.45-0.52m,192,Car dz_g=+0.518m (base -1.23); Cyclist dz_g=+0.555m (base -0.89),Car base=-1.68m; Cyclist base=-1.34m; L-NONE,"P2 vong3: s04f47:p5 OK; s03f57:p23 E6 (cay, khong dung xac minh do cao); s02f34:p29 CHUA_RO E2 (ring +0.349m, nen/banh bi che). Da kiem 3 box khac P1; CHUA_DAT 2 mau vat that xac minh ro rang; cho QC/quyet dinh P4. fixed SHA256 3767cacc0020fb87833f855f6407979f79184610565064d113dc978f888e2dd9"
-lo3,theo_class,Cyclist,dyaw,3.14159265,L-YAW Cyclist quay nguoc 180 do tren ca 4 frame kiem camera (Car dung huong),38,"cyc_opp_car8m=7/17 (41.2%); 3/3 Cyclist gan nguoc 180 do tren camera","cyc_opp_car8m=3/17 (17.6%); L-NONE","s04f59:p9 (OK); s05f24:p30 (OK)"
+lo3,theo_class,Cyclist,dyaw,3.14159265,L-YAW Cyclist quay nguoc 180 do tren ca 4 frame kiem camera (Car dung huong),38,cyc_opp_car8m=7/17 (41.2%); 3/3 Cyclist gan nguoc 180 do tren camera,cyc_opp_car8m=3/17 (17.6%); L-NONE,s04f59:p9 (OK); s05f24:p30 (OK)
diff --git a/ket-qua/model_defect_report.md b/ket-qua/model_defect_report.md
index 28e2752..6626917 100644
--- a/ket-qua/model_defect_report.md
+++ b/ket-qua/model_defect_report.md
@@ -2,7 +2,12 @@
 
 ## 1. Tóm tắt
 
-Trong 6 lô pre-label (`lo1`–`lo6`, tổng 1.060 box trong bán kính 50 m trước sửa, 516 lượt gắn cờ trên 456 box trong `flags.csv`), phân tích script phát hiện **3 lô có dấu hiệu lỗi cả lô rõ rệt**: `lo1` lệch ngang mặt bằng `L-XY` trên toàn lô (220 box, thử sửa `--dx -0.40 --dy +0.35`), `lo4` thu nhỏ kích thước `L-SIZE` trên toàn bộ class `Car` (135 box, `in_table_4_3 = 0/135`, thử sửa `--scale-l/w/h 1.16 --keep-base`), và `lo6` bay cao khỏi mặt đất `L-Z` trên toàn lô (192 box, `Car dz_g = +0,518 m`, **đã xác nhận 3/3 box side-view trong CVAT** ở `audit_log.csv` dòng 2–4 và sửa `--dz -0.45`). Sau khi áp 3 phép sửa, tổng lượt gắn cờ giảm từ **516 → 395** (số box có ≥ 1 cờ giảm **456 → 368**; tổng box trong 50 m là `1.060 → 1.061` do `Car lo1 s03f21:p16` dịch qua ranh 50 m, không thêm annotation). Về chỉ số, `lo4` (`Car` trong Bảng 4.3 `0/135 → 71/135`, `E3: 48 → 1`) và `lo6` (`Car dz_g: +0,518 → +0,068 m`, `Cyclist: +0,555 → +0,105 m`) hết cảnh báo lô; riêng `lo1` hết `L-XY` nhưng còn cảnh báo `L-Z` trên `Cyclist` (`+0,209 → +0,314 m`, `E2: 35 → 38`) do vùng đo mặt đất đổi sau khi dịch XY (chưa tự thêm `dz`, chờ P2/P3 soi CVAT). Lô `lo3` mới có dấu hiệu `L-YAW` (`7/17 = 41,2%` Cyclist ngược Car < 8 m, cần xem camera); `lo2` và `lo5` không bị script cảnh báo (`L-NONE`) nhưng vẫn chờ mẫu kiểm CVAT theo kế hoạch trước khi kết luận cuối.
+Trong 6 lô pre-label (`lo1`–`lo6`, 1.060 box trong bán kính 50 m trước sửa, 516 cờ trên 456 box), script cảnh báo lo1 L-XY, lo3 L-YAW, lo4 L-SIZE và lo6 L-Z. Sau sửa, lo3 Cyclist được xoay +π trên 38 box; tỉ lệ ngược hướng Car gần nhất giảm 7/17 (41,2%) xuống 3/17 (17,6%), và 2 box mới được xác minh đúng hướng. Lo4 Car được scale 1,16; tỉ lệ trong Bảng 4.3 tăng 0/135 lên 71/135, E3 giảm 48 xuống 1; P4 kiểm 2 box mới, một box đạt kích thước nhưng còn E2 lẻ, box còn lại OK. Lo6 dịch dz=-0,45 m; batch report sau sửa hết L-Z, P2 Vòng 3 có một xe thật cải thiện rõ, một box E6 trên cây và một xe thật chưa kết luận do bị che; QC P4 có 0/9 lỗi E2. Nhóm ghi Release cho lo3, lo4, lo6 trong `diagnosis.json`.
+
+Lo1 cần nêu giới hạn bằng chứng: phép dịch (-0,40,+0,35) tăng điểm LiDAR trong box 30.406→45.774 (+50%) và báo cáo sau sửa hết L-XY, nhưng hai box Car P3 kiểm trên bản sửa (`s01f29:p33`, `s01f59:p11`) còn lệch BEV dù side view ổn. P2 Vòng 2 có hai E6 trên cây và một Car chưa đủ bằng chứng kết luận E7. Nhóm chọn Release trong `diagnosis.json`, nhưng mẫu CVAT chưa chứng minh mọi box đã được căn chỉnh.
+
+Lo2 và lo5 là L-NONE theo script. Lo2: P2 ghi một Car OK và một Cyclist E8 nhẹ do bị che; P3 kiểm thêm Car và Cyclist đều OK. Lo5: P4 và P1 xác nhận không có lỗi lô, chỉ có lỗi lẻ E6; QC P3 chấm 11 box (9 OK, 2 E2 nhẹ). Tổng QC nhóm là 60 box, mỗi lô đạt ít nhất 8.
+
 
 ## 2. Lỗi theo class × khoảng cách × batch
 
@@ -18,18 +23,18 @@ Số liệu dạng `số box bị gắn cờ / tổng số box` trong bán kính
 | lo2 | Pedestrian | 1/3 | 0/5 | 1/5 | `flags.csv` (E2:2, E6:1) |
 | lo2 | Truck | 0/3 | 1/3 | 0/2 | `flags.csv` (E2:1) |
 | lo2 | Bus | 0/0 | 0/0 | 1/2 | `flags.csv` (E3:1) |
-| lo3 | Car | 4/31 | 6/43 | 23/64 | `flags.csv` (E2:30, E3:1, E6:4) |
-| lo3 | Cyclist | 4/9 | 5/15 | 6/14 | `flags.csv` (E2:15) |
-| lo3 | Pedestrian | 0/0 | 1/3 | 2/4 | `flags.csv` (E2:2, E3:1) |
+| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
+| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
+| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
 | lo4 | Car | 17/28 | 24/51 | 24/56 | `flags.csv` (E2:36, E3:48, E6:9) |
 | lo4 | Cyclist | 3/4 | 10/16 | 1/10 | `flags.csv` (E2:14) |
 | lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | `flags.csv` (E2:2, E3:1) |
 | lo5 | Car | 8/29 | 17/36 | 16/58 | `flags.csv` (E2:36, E6:10) |
 | lo5 | Cyclist | 3/4 | 9/24 | 6/21 | `flags.csv` (E2:18) |
 | lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | `flags.csv` (E2:7, E3:3) |
-| lo6 | Car | 29/32 | 32/51 | 32/45 | `flags.csv` (E2:91, E6:8) |
-| lo6 | Cyclist | 9/9 | 25/31 | 6/19 | `flags.csv` (E2:40) |
-| lo6 | Pedestrian | 0/0 | 2/3 | 2/2 | `flags.csv` (E2:4) |
+| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
+| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
+| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
 
 **Nhận xét theo khoảng cách:**
 - Ở các lô hỏng nặng (`lo6` L-Z và `lo4` L-SIZE), tỉ lệ cờ cao đồng đều ngay cả ở cự ly gần `< 15 m` (`lo6 Car`: `29/32 = 90,6%`; `lo4 Car`: `17/28 = 60,7%`), chứng tỏ đây là lỗi hệ thống chứ không phải do LiDAR thưa ở xa.
@@ -41,19 +46,19 @@ Số liệu dạng `số box bị gắn cờ / tổng số box` trong bán kính
 
 | Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
 | --- | --- | --- |
-| lo1 | *Giả thuyết:* `quy trình` (hoặc `cảm biến` – lệch offset xy khi xuất pre-label) | Cả 3 class dịch cùng một vector `(dx ≈ +0,40 m, dy ≈ -0,35 m)`; dịch ngược `--dx -0.40 --dy +0.35` làm tổng điểm LiDAR trong box tăng +50% (`30.406 → 45.774`). Chờ P2 mở Vòng 2 xác nhận. |
-| lo2 | *Giả thuyết:* `model` (chỉ có lỗi lẻ tự nhiên) | Không có cảnh báo trong `batch_report.json` (`L-NONE`); tỉ lệ cờ thấp nhất 6 lô (`18/114` box). Chờ mở mẫu ngẫu nhiên Vòng 2. |
-| lo3 | `quy trình` / `model` (sai quy ước góc `yaw` ±π riêng cho class `Cyclist`) | `Cyclist` ngược hướng `Car` (< 8 m) `7/17 = 41,2%`; **P4 đã xác nhận trực tiếp ảnh camera 3/3 `Cyclist` ngược 180°** (`Car` đúng hướng). Sau `--class Cyclist --dyaw 3.14159265` (`lo3_fixed.json`, 38 box), tỉ lệ giảm còn `3/17 (17,6%)`, `L-NONE`, và Vòng 3 (`s04f59:p9`, `s05f24:p30`) xác minh OK. |
-| lo4 | *Giả thuyết:* `quy trình` (sai hệ số chuẩn hóa kích thước class `Car` khi hậu xử lý/xuất) | Chỉ riêng `Car` (`n=135`) bị thu nhỏ đồng đều ~0,86× (`lwh = 3,54 × 1,49 × 1,27 m`, `in_table_4_3 = 0/135`, `E3 = 48`), trong khi `Cyclist` (`in_table_4_3 = 0,97`) và `base_z` (`-1,70 m`) bình thường. Chờ P3 mở Vòng 2 xác nhận. |
-| lo5 | *Giả thuyết:* `model` (chỉ có lỗi lẻ tự nhiên) | Không chạm ngưỡng lỗi cả lô (`L-NONE`); cờ chủ yếu là `E2` nhẹ ở vỉa hè/dốc và `E6` ở `30–50 m`. Chờ P4 mở mẫu ngẫu nhiên Vòng 2. |
-| lo6 | `cảm biến` / `quy trình` (lệch cao độ `z` toàn lô khi chuyển hệ trục hoặc ước lượng mặt đất) | Toàn bộ 3 class bay cao ~0,45–0,55 m (`Car dz_g = +0,518 m`, `Cyclist = +0,555 m`, `E2 = 135/192 = 70,3%`); **đã xác nhận 3/3 box trên side-view CVAT** (`audit_log.csv` dòng 2–4); chờ P2 xác minh Vòng 3. |
+| lo1 | `quy trình` (giả thuyết lệch XY ở bước xuất; CVAT chưa thống nhất) | Grid search tăng điểm trong box +50% và batch report hết L-XY. P2 Vòng 2 có 2 E6 và 1 box Car chưa rõ; P3 Vòng 3 có 2 Car thật còn lệch BEV, side view OK. Quyết định Release có trong diagnosis, song mẫu CVAT chưa xác nhận dứt điểm phép sửa. |
+| lo2 | Không có lỗi lô được xác nhận | Script L-NONE; P2 xem 2 box (Car OK, Cyclist E8 nhẹ do che khuất); P3 xem 2 box khác (Car và Cyclist OK). Không suy rộng E8 lẻ thành lỗi cả lô. |
+| lo3 | `quy trình` (quy ước góc yaw cho Cyclist) | Camera xác nhận 3/3 Cyclist Vòng 2 quay ngược 180°; sau xoay +π, tỉ lệ giảm 7/17→3/17 và 2 box Vòng 3 mới đúng hướng. |
+| lo4 | `quy trình` (hệ số chuẩn hóa Car khi xuất) | Car n=135, median lwh 3,54×1,49×1,27 m, in_table_4_3=0/135; sau scale 1,16 đạt 71/135. P4 xác minh hai box: một box kích thước đạt nhưng E2 lẻ còn lại; box kia OK. |
+| lo5 | Không có lỗi lô được xác nhận | P4/P1 kiểm 5 lượt, xác nhận L-NONE; E6 box ma là lỗi lẻ. QC P3: 11 box, 9 OK, 2 E2 nhẹ. |
+| lo6 | `quy trình` (lệch cao độ z trong đầu ra pre-label) | P1 xác nhận 3/3 box trước sửa; sau dz=-0,45, chỉ số batch hết L-Z. P2 Vòng 3 có một xe thật cải thiện, một E6 trên cây và một xe bị che chưa rõ. QC P4 có 0/9 E2; nhóm chọn Release. |
 
 ## 4. So với Day 24
 
 Đối chiếu với các điểm yếu của nhóm ở **Day 24** (gán nhãn thủ công 3D trên CVAT):
-1. **Lỗi độ cao đáy box (`E2`):** Ở Day 24, người gán thường bị sai lẻ tẻ trên một số box xa hoặc khuất do quên xoay sang góc nhìn bên (side view), độ lệch không đồng nhất. Ở Day 25, lỗi `L-Z` trên `lo6` mang tính **hệ thống toàn lô** (cả 6 frame, `91/128` Car bị `E2` cùng chiều dương `+0,52 m`), nhưng ngược lại dễ sửa bằng một phép dịch duy nhất `--dz -0.45`.
-2. **Lỗi kích thước (`E3`) và ước lượng khung xe ở vùng bị che khuất:** Ở Day 24, người gán hay bó sát box theo phần điểm LiDAR nhìn thấy (làm xe bị ngắn/hẹp hơn thực tế ở vùng khuất). Điểm giống với model PointPillars ở Day 25 là ngay cả trên lô sạch, model cũng có xu hướng dự đoán `Car` hơi gọn hơn Bảng 4.3 (`in_table_4_3 = 51–69%`); nhưng ở `lo4`, lỗi bị khuếch đại thành co giãn đồng loạt 0,86× trên 100% `Car` (`in_table_4_3 = 0,00`).
-3. **Lỗi hướng đầu–đuôi (`E1` / `L-YAW`) và box xa (`E6`):** Giống Day 24, cả người gán lẫn model đều dễ nhầm đầu–đuôi `Cyclist` khi chỉ nhìn đám mây điểm mà không đối chiếu ảnh camera, và dễ bỏ sót hoặc tạo box ma ở dải `30–50 m`.
+1. **Lỗi box phải chỉnh:** T1 Day 24 frame s05f44 có 15 box Car: 11 giữ, 3 sửa và 1 xóa; công sửa 6,8 phút so với 19 phút vẽ mới. Tức 4/15 box pre-label cần can thiệp trong mẫu này. Day 25 lo6 có lỗi độ cao đồng hướng trên nhiều box (Car median dz_ground +0,518 m); nhóm sửa một lần toàn lô dz=-0,45 m, batch hết L-Z và QC có 0/9 E2. Day 24 không có phép đo độ cao để kết luận cùng nguyên nhân, chỉ so sánh được loại công việc cần chỉnh.
+2. **Box thiếu và box ma:** T1 Day 24 có 5 box vật thật bị bỏ sót và 1 pre-label bị xóa trên frame mẫu. Day 25 cũng ghi nhận lỗi hiện diện/không hiện diện: lo5 có Pedestrian box ma E6 ở s01f40:p29; QC lo6 phát hiện E6 trên cây và E8 bị che. Đây là đối chiếu về hai kiểu lỗi, không coi các mẫu khác ngày là cùng tỉ lệ hay cùng nguyên nhân.
+3. **Giới hạn bằng chứng Day 24:** T1 chỉ có số tổng giữ/sửa/xóa/thêm, không có bảng mã E hoặc breakdown theo khoảng cách. Vì vậy không thể khẳng định số lỗi yaw hay lỗi xa cụ thể ở Day 24; phần đối chiếu Day 25 dùng kết quả T1 tổng hợp và nêu rõ giới hạn này.
 
 ## 5. Chưa xem
 
@@ -61,4 +66,7 @@ Số liệu dạng `số box bị gắn cờ / tổng số box` trong bán kính
 - **Class ít mẫu (`Bus: 2` và `Truck: 8` ở `lo2`; `Pedestrian: 5–13` ở các lô):** Số lượng quá ít để chạy kiểm định thống kê cấp lô (`n < 12–15`), nhóm chỉ kiểm tra chọn lọc khi chấm QC ở T6.
 - **Lỗi `E5` (thiếu box), `E4` (sai class) và `E8` (che khuất):** Script không phát hiện trực tiếp được; nhóm chỉ ghi nhận trong phạm vi các box/frame đã mở ở T4 và mẫu QC T6 (≥ 60 box).
 - **Độ phủ rule của script:** `rule_size` (`E3`) dùng Bảng 4.3 nới ±15% nên vẫn có box ngoài Bảng 4.3 không bị gắn cờ `E3` (ví dụ `lo4 s04f27:p7`); `flags.csv` chưa xuất ứng viên `E1` (ngược yaw) theo từng box.
-- **Xác nhận CVAT Vòng 2–3:** Hiện mới ghi 3/40 lượt mở cho `lo6` (P1 Vòng 2); các lô `lo1`, `lo2`, `lo3` (đặc biệt xem camera `L-YAW`), `lo4`, `lo5` và Vòng 3 xác minh sau sửa đang được nhóm tiếp tục thực hiện trước khi rút mẫu QC T6.
+- **Lượt CVAT:** `audit_log.csv` ghi 27 lượt opened=Y (lo1=5, lo2=4, lo3=5, lo4=2, lo5=5, lo6=6), dưới trần 40. QC không trừ ngân sách này.
+- **Lo1 sau sửa:** Hai Car P3 kiểm còn lệch BEV; một box P2 chưa đủ bằng chứng đo lệch >0,3 m. Báo cáo script hết L-XY nhưng xác nhận CVAT còn giới hạn; nhóm vẫn ghi Release trong diagnosis.
+- **Lo6 sau sửa:** Một box xe thật P2 xác nhận cải thiện; một E6 trên cây và một xe thật bị che chưa rõ. QC có 0/9 E2. Không tính box cây là bằng chứng độ cao trên vật thật.
+- **Day 24:** Các điểm yếu được đối chiếu định tính với báo cáo T1; không có số đo Day 24 để khẳng định đó là thống kê định lượng.
diff --git a/ket-qua/tickets/TK-1.md b/ket-qua/tickets/TK-1.md
index 485a397..e27eec7 100644
--- a/ket-qua/tickets/TK-1.md
+++ b/ket-qua/tickets/TK-1.md
@@ -1,13 +1,13 @@
-# TK-1 · Lô lo1 bị lệch vị trí ngang (L-XY) trên toàn lô
+# TK-1 · Lo1 có dấu hiệu lệch ngang L-XY; xác nhận sau sửa còn chưa thống nhất
 
 - **Mã:** TK-1
 - **Batch:** lo1
 - **Mức:** nang
-- **Trạng thái:** mở
+- **Trạng thái:** theo dõi sau sửa; quyết định nhóm Release
 - **Kiểu:** L-XY
 - **Hiện tượng:** Toàn bộ 220 box trong `lo1` bị dịch ngang hệ thống khoảng `(+0,40 m, -0,35 m)` trên mặt phẳng XY so với cụm điểm LiDAR thực tế (`Cyclist` lệch hệ thống khử hướng tâm `sys_dx = +0,217 m`, `sys_dy = -0,242 m`, `hypot = 0,325 m`).
-- **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_xy`, `n_cyclist = 64`, `sys_dxy_cyclist = 0,325 m` vượt ngưỡng `0,25 m`, đồng dấu ở cả 2 phía `x+ = +0,221 / x- = +0,212` và `y+ = -0,192 / y- = -0,291`); tìm kiếm lưới trên toàn bộ điểm LiDAR cho thấy dịch `dx = -0,40, dy = +0,35` tăng tổng điểm bên trong box thêm **+50%** (`Car`: `25.086 → 36.316`, `Cyclist`: `5.164 → 8.935`, `Pedestrian`: `156 → 523`).
-- **Ví dụ:** `s01f29:p3` (`Cyclist`, `dx = -0,09, dy = -0,70`), `s03f21:p19` (`Cyclist`, `dx = +0,25, dy = -0,54`), `s01f59:p22` (`Cyclist`, `dx = +0,48, dy = -0,32`).
+- **Bằng chứng:** `batch_report.json` báo `sys_dxy_cyclist=0,325 m` (n=64), vượt ngưỡng 0,25 m; grid search dịch `dx=-0,40, dy=+0,35` làm tổng điểm trong box tăng 30.406→45.774 (+50%). Tuy nhiên, P2 Vòng 2 xác nhận hai box Cyclist là E6 trên cây và một Car chưa đủ bằng chứng kết luận lệch >0,3 m. P3 Vòng 3 xem hai Car thật trên bản sửa: cả hai còn lệch BEV dù side view ổn. Vì vậy kết quả mở box chưa xác nhận dứt điểm phép sửa toàn lô.
+- **Ví dụ:** `s01f29:p33` (pp_id=978, Car, sau sửa còn lệch BEV; side view OK), `s01f59:p11` (pp_id=480, Car, sau sửa còn lệch BEV; side view OK); hai ví dụ trước sửa của P2 là `s01f29:p37` và `s05f39:p23` (Cyclist E6 trên cây).
 - **Tác động:** Ảnh hưởng toàn bộ 220 box (`142 Car`, `69 Cyclist`, `9 Pedestrian`); nếu Release nguyên bản, đa số box sẽ lệch tâm `> 0,3 m` (`E7`), giảm mạnh IoU BEV và tăng công sửa thủ công.
 - **Đề nghị:** Đội model/pipeline kiểm tra lại bước chuyển đổi hệ tọa độ ngang `(x, y)` hoặc offset ngoại tham chiếu khi xuất pre-label cho lô `lo1`.
-- **Đã làm:** Nhóm đã áp dụng phép dịch toàn lô `--dx -0.40 --dy 0.35` vào `ket-qua/lo1_fixed.json` (220 box; `Car s03f21:p16` dịch qua ranh 50 m làm tổng box trong 50 m tăng `1.060 → 1.061`), xóa hoàn toàn cảnh báo `L-XY` trong `ket-qua/batch_report_sau_sua.json`. Tuy nhiên, sau khi dịch XY, vùng đo `ground_z` thay đổi khiến `Cyclist` xuất hiện cảnh báo `L-Z` (`median_dz_ground +0,209 → +0,314 m`, `E2 Cyclist 35 → 38`); nhóm chưa tự thêm `dz` để xóa cờ và đang chờ P2 kiểm Vòng 2 / P3 xác minh Vòng 3 trực tiếp trên CVAT.
+- **Đã làm:** Áp dụng `dx=-0,40, dy=+0,35` lên 220 box; báo cáo batch sau sửa hết L-XY nhưng Cyclist có cảnh báo ground delta +0,314 m. Diagnosis nhóm chọn Release. Log CVAT sau sửa ghi hai Car P3 vẫn lệch BEV; do đó phiếu giữ ghi chú về giới hạn xác minh, không tuyên bố mọi box đã căn chuẩn.
diff --git a/ket-qua/tickets/TK-2.md b/ket-qua/tickets/TK-2.md
index c9422c5..8cb5ab3 100644
--- a/ket-qua/tickets/TK-2.md
+++ b/ket-qua/tickets/TK-2.md
@@ -3,11 +3,11 @@
 - **Mã:** TK-2
 - **Batch:** lo6
 - **Mức:** nang
-- **Trạng thái:** mở
+- **Trạng thái:** đã sửa; nhóm quyết định Release sau QC
 - **Kiểu:** L-Z
 - **Hiện tượng:** Toàn bộ 192 box trong `lo6` (cả `Car`, `Cyclist`, `Pedestrian` trên cả 6 frame) đều bay cao hơn mặt đường khoảng `+0,45–0,55 m` (`Car median_dz_ground = +0,518 m`, `Cyclist = +0,555 m`, `135/192 = 70,3%` box dính cờ `E2`).
 - **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_base`: `Car n=128, median_base = -1,23 m, median_dz_ground = +0,518 m`; `Cyclist n=59, median_base = -0,89 m, median_dz_ground = +0,555 m`); `ket-qua/audit_log.csv` dòng 2–4 (P1 đã mở 3/3 box trên CVAT side-view thấy rõ đáy box bay lơ lửng trên mặt đường và cắt mất phần gầm/bánh xe).
 - **Ví dụ:** `s01f43:p19` (`pp_id=996`, Car, `r=6,4 m`, `dz_g = +0,56 m`), `s05f41:p7` (`pp_id=500`, Car, `r=6,3 m`, `dz_g = +0,57 m`), `s01f56:p38` (`pp_id=388`, Cyclist, `r=15,2 m`, `dz_g = +1,04 m`).
 - **Tác động:** Ảnh hưởng toàn bộ 192 box (`128 Car`, `59 Cyclist`, `5 Pedestrian`); nếu Release nguyên bản, 70,3% box vi phạm `E2` (> 0,3 m), gây sai lệch cao độ nghiêm trọng cho bài toán 3D.
 - **Đề nghị:** Đội model kiểm tra lại tham số độ cao cảm biến LiDAR (`z_offset`) hoặc bước ước lượng mặt phẳng đường trước khi suy luận pre-label.
-- **Đã làm:** Nhóm đã áp dụng phép dịch toàn lô `--dz -0.45` vào `ket-qua/lo6_fixed.json` (192 box), đưa `Car median_base` về `-1,68 m` (`dz_g ≈ +0,068 m`), xóa hoàn toàn cảnh báo `L-Z` trong `ket-qua/batch_report_sau_sua.json`; đã bàn giao P2 xác minh Vòng 3 trên CVAT.
+- **Đã làm và xác minh:** Áp dụng `dz=-0,45` cho 192 box; batch report sau sửa hết L-Z, E2 Car giảm 91→35. P2 Vòng 3 xem một xe thật (s04f47:p5), đáy gần mặt đất hơn rõ (+0,490→+0,040 m); một mẫu là E6 trên cây; mẫu xe thật còn lại bị hàng rào che nên chưa đủ kết luận. QC P4 có 0/9 E2, gồm hai xe thật có dz +0,08 m và +0,04 m. Nhóm giữ Release; không dùng box E6 trên cây để kết luận độ cao.
diff --git a/ket-qua/tickets/TK-3.md b/ket-qua/tickets/TK-3.md
index cc95441..b707c1c 100644
--- a/ket-qua/tickets/TK-3.md
+++ b/ket-qua/tickets/TK-3.md
@@ -3,11 +3,11 @@
 - **Mã:** TK-3
 - **Batch:** lo4
 - **Mức:** nang
-- **Trạng thái:** mở
+- **Trạng thái:** đã sửa; P4 xác minh Vòng 3
 - **Kiểu:** L-SIZE
 - **Hiện tượng:** Toàn bộ 135 box `Car` trong `lo4` bị thu nhỏ đồng loạt khoảng `0,86×` ở cả 3 chiều so với các lô còn lại và Bảng 4.3 (`median l × w × h = 3,54 × 1,49 × 1,27 m`, tỉ lệ nằm trong Bảng 4.3 bằng **0,00**).
 - **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_size`: `Car n=135`, `median_lwh_car = [3.54, 1.486, 1.274]`, `in_table_4_3_car = 0.0`, trong khi 4 lô sạch `lo1, lo3, lo5, lo6` có trung vị `Car` là `4,05 × 1,73 × 1,49 m` và `in_table_4_3 = 0,53–0,69`); `ket-qua/flags.csv` ghi nhận `48/135` box `Car` vượt quá biên ±15% (`E3`). Riêng `Cyclist` (`in_table_4_3 = 0,97`) và độ cao đáy `Car` (`base = -1,70 m`) bình thường.
 - **Ví dụ:** `s04f27:p7` (`Car`, `r=6,5 m`, `lwh = 3,92 × 1,57 × 1,23 m`), `s03f52:p31` (`Car`, `r=6,7 m`, `lwh = 3,73 × 1,63 × 1,23 m`), `s05f09:p5` (`Car`, `r=7,7 m`, `lwh = 4,00 × 1,52 × 1,24 m`).
 - **Tác động:** Ảnh hưởng 135/170 box của lô (79,4% toàn lô); nếu Release nguyên bản, 100% box `Car` (135/135) rơi ngoài Bảng 4.3 (`in_table_4_3 = 0,00`, `48/135` vượt biên ±15% `E3`), trung vị nhỏ hơn ~0,51 m chiều dài và ~0,22–0,25 m chiều rộng/cao so với trung vị `Car` của 4 lô còn lại (chưa có nhãn Gold độc lập nên cần xác minh trực tiếp trên CVAT).
 - **Đề nghị:** Đội model kiểm tra lại hệ số scale/anchor kích thước riêng cho class `Car` trong cấu hình hậu xử lý khi xuất pre-label `lo4`.
-- **Đã làm:** Nhóm đã áp dụng phép co giãn `--class Car --scale-l 1.16 --scale-w 1.16 --scale-h 1.16 --keep-base` vào `ket-qua/lo4_fixed.json` (135 box), đưa trung vị `Car` về `4,11 × 1,72 × 1,48 m`, tỉ lệ trong Bảng 4.3 tăng `0/135 → 71/135` (`0,53`), cờ `E3` giảm `48 → 1`, giữ nguyên `base = -1,70 m`, xóa hoàn toàn cảnh báo `L-SIZE` trong `ket-qua/batch_report_sau_sua.json`; đang chờ P3 kiểm Vòng 2 và P4 xác minh Vòng 3 trên CVAT.
+- **Đã làm và xác minh:** Scale Car 1,16, giữ base; trung vị về 4,11×1,72×1,48 m, in_table_4_3 tăng 0/135→71/135, E3 giảm 48→1, batch hết L-SIZE. P4 Vòng 3 kiểm s04f07:p6 (kích thước ôm thân xe tốt, còn E2 lẻ đáy +0,37 m) và s02f27:p9 (OK, dz_g=+0,13 m); nhóm giữ bản sửa.
diff --git a/ket-qua/tickets/TK-4.md b/ket-qua/tickets/TK-4.md
index 0c8ee78..487c4ae 100644
--- a/ket-qua/tickets/TK-4.md
+++ b/ket-qua/tickets/TK-4.md
@@ -3,11 +3,11 @@
 - **Mã:** TK-4
 - **Batch:** lo3
 - **Mức:** nang
-- **Trạng thái:** mở
+- **Trạng thái:** đã sửa và xác minh Vòng 3
 - **Kiểu:** L-YAW
 - **Hiện tượng:** Toàn bộ 38 box `Cyclist` trong `lo3` bị xoay ngược hướng đầu–đuôi 180° (`dyaw = π`), trong khi class `Car` vẫn đúng hướng (`cyc_opp_car8m = 7/17 = 41,2%` trước sửa).
 - **Bằng chứng:** `ket-qua/batch_report.json` (`batch_rule_yaw`: `cyclist_opposite_car_8m = 7/17 = 41,2%`); `ket-qua/audit_log.csv` (P4 kiểm tra trực tiếp ảnh camera trên 3/3 box `Cyclist` gần xác nhận 100% bị ngược đầu–đuôi 180° và xác minh lại 2 box khác ở Vòng 3 đều OK sau khi xoay).
-- **Ví dụ:** `s01f33:p23`, `s03f14:p25` (ngược 180° trên ảnh camera trước sửa); `s04f59:p9`, `s05f24:p30` (xác minh OK sau sửa `lo3_fixed.json`).
+- **Ví dụ:** `s03f45:p3`, `s03f45:p2`, `s05f24:p9` (P4 thấy Cyclist ngược 180° trên camera); `s04f59:p9` và `s05f24:p30` (hai box khác xác minh OK sau sửa `lo3_fixed.json`).
 - **Tác động:** Ảnh hưởng toàn bộ 38/38 box `Cyclist` trong `lo3`; nếu Release nguyên bản, 100% `Cyclist` vi phạm `E1` (ngược hướng > 90°), gây sai hoàn toàn hướng chuyển động dự đoán.
 - **Đề nghị:** Đội model kiểm tra lại quy ước góc `yaw` (cộng/trừ `π`) cho riêng class `Cyclist` trong bước hậu xử lý/xuất pre-label.
 - **Đã làm:** Nhóm đã áp dụng `--class Cyclist --dyaw 3.14159265` vào `ket-qua/lo3_fixed.json` (38 box), đưa `cyc_opp_car8m` giảm từ `7/17 (41,2%) → 3/17 (17,6%)`, xóa hoàn toàn cảnh báo `L-YAW` trong `ket-qua/batch_report_sau_sua.json`, và đã xác minh 2 box Vòng 3 (`s04f59:p9`, `s05f24:p30`) đều OK.
````
<!-- preserved-diff:end -->

## Kết quả tự soát sau phục hồi · 2026-12-11T18:06:17+07:00

- Commit kiểm tra: `45fd26b64a295ea7ca97a77229a5953b6383d15a`. `check_after_lock(HEAD)` **PASS**; so với tag chỉ còn ba báo cáo được phép thay đổi (P2, P3 và báo cáo nhóm).
- Chín tệp khôi phục khớp byte của blob khóa; chín snapshot trước khôi phục trích từ Phụ lục A đều khớp SHA256 nguồn. Bốn JSON fixed, QC, code ngoài phạm vi và tag không đổi; đủ 60 danh tính/hash QC hợp lệ.
- `python -m labkit --checkpoint lock`: **PASS**.
- `python -m labkit --checkpoint submit`: **exit 1**, thông báo nguyên văn:

```text
✗ thiếu báo cáo cá nhân cho MSSV: 202603286, 202604039
```

Lệnh dừng ở kiểm tra báo cáo cá nhân, nên không coi là đã qua mọi điều kiện submit. Kiểm tra riêng thấy `ket-qua/present.pdf` chưa có. Nhóm còn cần báo cáo P1 (MSSV 202603286), P4 (202604039) và PDF năm slide; sau đó chạy lại submit. Không tạo hoặc di chuyển tag nộp khi chưa đạt. Lỗi chín tệp đổi sau khóa đã được xử lý trên nhánh PR; main chỉ nhận phục hồi khi PR được gộp.
