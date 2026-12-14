# Báo cáo nhóm · Day 27

**Nhóm 04n xác nhận đúng 8/8 cờ trên 41 track của sequence 01–04.** Với sequence 05, bộ luật báo thêm **3 cờ chưa xác nhận**. Nhóm đề xuất giữ `Hold` cho 05 đến khi kiểm tra ngoại chuẩn cam01 và danh tính hai xe ở F14–15. Kết quả 8/8 chỉ tính trên bốn sequence thực hành.

## 1. Thông tin nhóm

- Nhóm 04n thực hiện nhánh A với 6 luật có sẵn.
- Thành viên và phân công theo [TEAM.md](../../TEAM.md).
- T1 ghi nhận xe đỗ track 4 và xe chạy track 8 khớp cuboid, LiDAR và ảnh ở frame 0 trên cả 3 camera của sequence 01.

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Bốn bảng sức khỏe chứa **41 track**. Kết quả trùng với cả bốn bảng trên nhánh `duc` và bảng sequence 03 trên nhánh `thuy`. Bảng dưới dùng bốn tệp cờ do Đức tổng hợp tại commit `695d5b4`. Nhóm áp dụng ngưỡng calibration 0,5° kéo dài ít nhất 3 frame, chênh lệch xe chạy so với xe đỗ trên 6 px và tham số `size_cv = 0,05`. Sequence 02 không phát sinh cờ. Nhóm giữ nguyên [bộ ngưỡng](../../ket-qua/thresholds.yaml) sau khi kiểm tra phân bố của 02.

### Kết quả theo sequence

| Sequence | Cờ báo | Lượt ảnh | Đúng / đã xem | Kết luận |
|---|---:|---:|---:|---|
| [01](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/695d5b417293f09f668f23a17b1de178253627dd/ket-qua/flags_01.csv) | 2 | 5 | 2/2 | Nam xác nhận lệch ngoại chuẩn cam03 và hộp dài thừa ở track 3. |
| [02](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/695d5b417293f09f668f23a17b1de178253627dd/ket-qua/flags_02.csv) | 0 | 0 | — | Không có cờ để tính precision. |
| [03](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/695d5b417293f09f668f23a17b1de178253627dd/ket-qua/flags_03.csv) | 4 | 5 | 4/4 | Thủy xác nhận lệch giữa xe chạy và xe đỗ, đảo hướng hộp và hai cờ tốc độ. |
| [04](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/695d5b417293f09f668f23a17b1de178253627dd/ket-qua/flags_04.csv) | 2 | 4 | 2/2 | Quang xác nhận hộp quá dài ở track 5 và hộp thiếu điểm hỗ trợ ở track 90. |
| **Tổng** | **8** | **14** | **8/8** | **Cả tám dòng đều ghi `checked=yes` và `correct=yes`.** |

Theo sáu luật, `calib_step`, `moving_only`, `size_plausible` và `no_support` mỗi luật đạt 1/1. Luật `size_drift` đạt 2/2 khi tính cả `yaw_flip`. Luật `implied_speed` đạt 2/2.

### Quỹ xem ảnh

[Nhật ký tổng hợp](../../ket-qua/audit_log.csv) có **14/30 lượt** khác nhau theo bộ `seq, frame, cam`. Mỗi sequence dùng tối đa 5/10 lượt. Track 4 của 01 đã dùng đủ 3/3 lượt. F0 của T1 được miễn. Nhóm còn 16 lượt, trong đó tối đa 10 lượt cho 05. Nhật ký hiện chưa ghi lượt nào của 05.

Bản tổng hợp giữ nguyên 14 lượt do [Thủy ghi nhận](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/99b3e2dfbe5a1a37400977850d6d074569fe8d76/ket-qua/audit_log.csv#L2-L15) và cập nhật hai nhận xét ở dòng 14–15 theo [xác nhận trực tiếp của Quang trên CVAT](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/096d3afb121ba186ee7c166fdc7ccc821fae3c2d/ket-qua/audit_log.csv#L2-L3). Việc xem lại hai ảnh ở F10 và F7 của 04 không phát sinh lượt mới.

**Giới hạn bằng chứng.** [Thủy ghi nhận đã dùng AI với ảnh của 03 và 04 rồi tự kiểm lại](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/99b3e2dfbe5a1a37400977850d6d074569fe8d76/report/team/2A202604042_TranHuuThuy.md#L39). [Quy định lab](../../RULES.md#L10) chỉ cho dùng AI với số liệu và mã nguồn khi coach cho phép. Nhóm cần báo coach về các lượt liên quan. [Báo cáo kiểm định](../../ket-qua/check_report.md) dẫn từng cờ về dòng nhật ký tương ứng.

### Kiểm chéo dấu hiệu cảm biến và lỗi nhãn

Trên cam03 của sequence 01, trước F8, trung vị độ lệch của xe đỗ và xe chạy lần lượt là **1,37 và 2,89 px**. Từ F8 đến F19, hai giá trị tăng lên **18,71 và 20,53 px**. Nam thấy cả hai xe cùng lệch trái ở F8 và F19. Ngoại chuẩn đổi góc ngay ở F8, phù hợp với lỗi calibration. Trên cam05 của sequence 03 ở F0–9, xe đỗ có trung vị **1,93 px**, xe chạy **12,48 px**. Tại F6, chênh lệch giữa hai nhóm trên cam05 là 6,28 px, trong khi cam03 cùng frame chỉ là −0,36 px. Dấu hiệu nghiêng về lệch đồng bộ trên cam05. [Thủy xác nhận](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/99b3e2dfbe5a1a37400977850d6d074569fe8d76/report/team/2A202604042_TranHuuThuy.md#L11-L25) chênh lệch vượt 6 px trong cả 10 frame. Cần kiểm timestamp để chốt nguyên nhân.

- **03, track 2, F6–9.** Nhãn yaw đổi 180° tại F6 và trở lại tại F10. Hai bước nhảy xác nhận cờ đảo hướng. Riêng ảnh F6 chưa đủ để xác định hướng đầu xe khi sửa nhãn.
- **03, track 4 và 6, F11–12.** Thủy ghi nhận ID ở hai vị trí gần 23 m và 31,5 m đổi chỗ. Nam tính lại khoảng dịch tâm theo cùng ID được khoảng 8,44 m cho mỗi xe. Ghép chéo thì chỉ còn 0,099 và 0,061 m. Thủy kết luận hai cờ tốc độ phản ánh một lần đổi ID tại F12. Nhóm tính hai cờ khi đo precision và một sự cố khi sửa nhãn.
- **04, track 5 và 90.** Ở F5, Thủy đếm được 375 điểm với cả hộp dài 9,50 m lẫn hộp thử 5,00 m của track 5. Quang thấy hộp dài thừa tại F10. Track 90 không có điểm sau lọc nền trong 8/8 frame F4–11. Tại F7, Quang đo khoảng cách tới tâm detection gần nhất là 158 px. Quang đã đối chiếu cả hai cờ trên CVAT.

## 3. Sequence 05 có ba cờ cần kiểm tra

> **Ghi chú về mốc khóa `lock-d27`**
>
> Khi khóa ngưỡng tại commit `bee4de4`, nhóm chưa tổng hợp đầy đủ nhật ký kiểm tra. [Nhật ký tại mốc khóa](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/bee4de472cf24763dba309b6142f36133ecd0ac0/ket-qua/audit_log.csv) chỉ ghi 1 lượt. Sau đó, nhóm đã tổng hợp đủ [14 lượt kiểm tra của các thành viên](../../ket-qua/audit_log.csv). Nhóm giữ nguyên tag và toàn bộ [ngưỡng đã khóa](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/bee4de472cf24763dba309b6142f36133ecd0ac0/ket-qua/thresholds.yaml).

Đức công bố [kết quả sequence 05](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/695d5b417293f09f668f23a17b1de178253627dd/ket-qua/flags_holdout.csv#L2-L4) tại commit `695d5b4`. Tệp `thresholds.yaml` ở commit này trùng khớp với bản tại `bee4de4`.

| Dòng CSV | Luật và phạm vi | Giá trị báo cờ | Đối chiếu ngưỡng đã khóa |
|---|---|---:|---|
| 2 | `calib_step` · cam01, F12–19 | 0,75° | Đoạn 8 frame liên tiếp vượt 0,5°, dài hơn mức tối thiểu 3 frame. |
| 3 | `implied_speed` · track 3, F14–15 | 95 m/s | Vượt ngưỡng 50 m/s khoảng 45 m/s. |
| 4 | `implied_speed` · track 8, F14–15 | 91 m/s | Vượt ngưỡng 50 m/s khoảng 41 m/s. |

Cả ba dòng đều để trống `checked` và `correct`. Nhóm chưa tính precision cho 05. Hai cờ tốc độ thuộc nhãn 3D dùng chung và không gắn với camera cụ thể.

**Kiểm cam01.** Giá trị 0,75° là góc quy đổi từ sai lệch hình chiếu. So sánh xe đỗ với xe chạy tại F11, F12 và F19 để xác định thời điểm bắt đầu và độ kéo dài của sai lệch. Nếu cả hai nhóm cùng lệch từ F12, ưu tiên kiểm ngoại chuẩn. Nếu chủ yếu xe chạy lệch, kiểm thêm đồng bộ thời gian và phép ghép detection.

**Kiểm track 3 và 8.** Hai tâm hộp cùng nhảy ở bước F14 → F15 nên có thể hai xe đã đổi ID. Cần so vị trí, kích thước và cụm điểm của từng xe trước và sau bước nhảy. Nếu ghép chéo hai ID làm cả hai quỹ đạo liên tục và khớp thân xe, xem xét một sự cố đổi ID. Nếu chỉ một hộp rời cụm điểm, kiểm lại vị trí hộp đó. Giữ riêng hai dòng cờ trong kết quả gốc.

## 4. Quyết định bàn giao và điều kiện

[Phiếu QC6 của Quang](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/096d3afb121ba186ee7c166fdc7ccc821fae3c2d/ket-qua/qc6.csv) có 15 dòng, gồm **2 Rework và 13 Hold**. Hai phạm vi cần sửa đều thuộc 01. Track 3 được đếm một lần tại cam01. Các điều kiện dưới đây tổng hợp theo [bản quyết định](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/096d3afb121ba186ee7c166fdc7ccc821fae3c2d/ket-qua/decision.md) và số liệu kiểm chéo.

| Phạm vi | Bằng chứng | Đề xuất và điều kiện mở lại |
|---|---|---|
| Cam03, F8–19 | Ngoại chuẩn nhảy 0,90° ở F8. Thử dùng ngoại chuẩn F7 làm sai số trung vị trên 85 cặp giảm từ 19,00 còn 2,53 px. | `Rework` · `SNS`. Rà ngoại chuẩn, chiếu kiểm F7, F8, F19. Hai nhóm xe phải hết lệch trái đồng loạt và hết đoạn vượt 0,5° trong ít nhất 3 frame liên tiếp. |
| Track 3, F10–19 | Hộp dài thêm 25%. P1 thấy hộp dài thừa ở F10. Thử chiều dài 4,35 m giữ nguyên số điểm trong 10/10 frame cuối. | `Rework` · `LBL`. Sửa chiều dài theo thân xe và LiDAR, lấy F9 làm mốc. Kiểm lại độ ôm và chạy lại luật trên nhãn đã sửa. |

Quang giữ `Hold` cho cam05 của 01 đến khi kiểm lại hình chiếu sau khi sửa track 3 dùng chung. Các sequence 02–05 đều đang `Hold` trên ba camera mỗi sequence.

| Sequence | Điều kiện xem xét lại |
|---|---|
| 02 | Kiểm mẫu xe đỗ và xe chạy trên từng camera, đối chiếu sai số tâm. |
| 03 | Cập nhật QC6 theo bốn cờ đã xác nhận. Kiểm tra hướng thật của track 2, sửa liên kết ID 4 và 6 từ F12, đối chiếu timestamp cam05. |
| 04 | QC6 ghi hai cờ xác nhận tại cam01. Chốt nguyên nhân và phương án sửa track 5, kiểm tra che khuất trước khi xử lý track 90. |
| 05 | Kiểm tra cam01 ở F12–19 và nhãn 3D của track 3, 8 ở F14–15 theo mục 3. |

### Ba dòng QC cho Quang

[Đề xuất QC6 của Nam cho sequence 05](../../ket-qua/qc6_seq05.csv) thay ba dòng 05 trong phiếu của Quang theo khóa `seq, cam`, giữ tổng 15 dòng. Cả ba camera tạm giữ `Hold`, với `sync_signature=chua_kiem` và nguyên nhân gốc để trống. Hai cột đếm cờ đúng và sai đều bằng 0 vì chưa có kết luận.

- **cam01** ghi F12 là mốc bộ luật báo cờ. Mở lại sau khi loại trừ lệch ngoại chuẩn hoặc sửa và kiểm lại hình chiếu xe đỗ cùng xe chạy.
- **cam03 và cam05** không có cờ riêng. Hai góc nhìn hỗ trợ kiểm tra ID khi xe bị che khuất. Cần xác minh nhãn dùng chung và hình chiếu trước khi mở lại. Mỗi cờ tốc độ chỉ được đếm một lần khi có kết luận.

## 5. Nội dung slide 1 do Nam chuẩn bị

**Vì sao chọn `size_cv = 0,05`.** Trong 41 track, 40 track có CV kích thước ≤ 0,0210. Track 3 của sequence 01 có CV 0,1111. Luật so kích thước từng frame với trung vị 3 quan sát đầu và báo cờ khi tỷ lệ lệch vượt 10%. Ở frame 10, cuboid của track 3 dài thêm 25%. [Ngưỡng](../../ket-qua/thresholds.yaml) · [Số đo track](../../ket-qua/track_health_01.csv) · [Cờ sequence 01](../../ket-qua/flags_01.csv)

Nếu nới ngưỡng báo lên 30%, nhóm sẽ bỏ sót lỗi này. [Báo cáo của Nam và ba câu Exit ticket](2A202603243_LuuNhatNam.md)
