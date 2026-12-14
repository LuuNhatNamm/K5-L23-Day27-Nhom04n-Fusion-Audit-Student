# Báo cáo nhóm · Day 27

**Nhóm 04n xác nhận đúng 8/8 cờ trên 41 track của sequence 01–04.** Với sequence 05, bộ luật báo thêm **3 cờ chưa xác nhận**. Nhóm giữ `Hold` cho cả ba camera của 05 đến khi kiểm tra ngoại chuẩn cam01 và danh tính hai xe ở F14–15. Kết quả 8/8 chỉ tính trên bốn sequence thực hành.

## 1. Thông tin nhóm

- Nhóm 04n thực hiện nhánh A với 6 luật có sẵn.
- Thành viên và phân công theo [TEAM.md](../../TEAM.md).
- T1 ghi nhận xe đỗ track 4 và xe chạy track 8 khớp cuboid, LiDAR và ảnh ở frame 0 trên cả 3 camera của sequence 01.

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Bốn bảng sức khỏe chứa **41 track**. Nhóm dùng ngưỡng tốc độ trung vị **1 m/s** để phân biệt xe đỗ và xe chạy trước khi so sánh độ lệch hình chiếu. Luật `moving_only` báo cờ khi độ lệch trung vị của xe chạy cao hơn xe đỗ trên 6 px trong ít nhất 3 frame liên tiếp. Các ngưỡng khác gồm 0,5° cho calibration và `size_cv = 0,05` cho biến động kích thước. Sequence 02 không phát sinh cờ. Nhóm giữ nguyên [bộ ngưỡng](../../ket-qua/thresholds.yaml) sau khi kiểm tra phân bố của 02. Bảng dưới dùng bốn tệp cờ do Đức tổng hợp tại commit `695d5b4`.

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

## 4. Quyết định bàn giao và điều kiện mở lại

Theo [phiếu QC6](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/2549d790e24382c76287ff07615fb48699e7e10c/ket-qua/qc6.csv) và [quyết định bàn giao](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/2549d790e24382c76287ff07615fb48699e7e10c/ket-qua/decision.md) của Quang tại commit `2549d79`, nhóm yêu cầu sửa **2 phạm vi ở sequence 01** và giữ **13 phạm vi chờ kiểm tra**. Chưa có camera nào được `Release`.

Số trong ngoặc là số cờ đã xác nhận đúng ở từng dòng QC6. Mỗi cờ nhãn 3D dùng chung chỉ được tính tại camera kiểm tra chính.

| Sequence | cam01 | cam03 | cam05 | Cờ đúng |
|---|---|---|---|---:|
| 01 | Rework (1) | Rework (1) | Hold (0) | 2 |
| 02 | Hold (0) | Hold (0) | Hold (0) | 0 |
| 03 | Hold (3) | Hold (0) | Hold (1) | 4 |
| 04 | Hold (2) | Hold (0) | Hold (0) | 2 |
| 05 | Hold (0) | Hold (0) | Hold (0) | 0 |

QC6 ghi nhận **8 cờ đúng, 0 cờ sai**. Sequence 02 không phát sinh cờ. Sequence 05 có ba cờ đang chờ kiểm tra nên chưa tính vào hai cột đúng và sai.

### Hai phạm vi cần sửa ở sequence 01

| Phạm vi | Bằng chứng | Điều kiện mở lại |
|---|---|---|
| cam01 · track 3, F10–19 · `LBL` | Hộp dài từ 4,35 lên 5,44 m (+25%). Khi thử chiều dài cũ, số điểm LiDAR trong hộp giữ nguyên ở 10/10 frame cuối. | Sửa chiều dài theo thân xe và cụm điểm, lấy F9 làm mốc. Kiểm tra độ ôm và chạy lại luật `size_drift` trên nhãn đã sửa của 01. |
| cam03 · F8–19 · `SNS` | Ngoại chuẩn đổi 0,90° ở F8. Khi thử ngoại chuẩn F7, sai số trung vị trên 85 cặp giảm từ 19,00 xuống 2,53 px. | Rà lại ngoại chuẩn từ F8. Kiểm tra hình chiếu ở F7, F8, F19 và xác nhận sai lệch dưới 0,5° trong ít nhất 3 frame liên tiếp. |

### Điều kiện xem xét lại 13 dòng Hold

- **01 · cam05.** Kiểm tra lại hình chiếu sau khi sửa hộp 3D dùng chung của track 3.
- **02 · cả ba camera.** Đối chiếu mẫu xe đỗ và xe chạy trên từng camera với sai lệch tâm đã đo. Nhật ký chưa ghi nhận lượt xem nào của 02.
- **03 · cam01 và cam03.** Ba cờ nhãn `LBL` thuộc cam01 gồm đảo hướng track 2 ở F6–9 và hai cờ tốc độ của track 4, 6 ở F11–12. Xác định hướng đúng của track 2, sửa liên kết ID từ F12 và kiểm tra hình chiếu trên cam03. Hai cờ tốc độ tương ứng với một lần đổi ID.
- **03 · cam05.** Chênh lệch giữa xe chạy và xe đỗ vượt 6 px trong 10/10 frame F0–9. Nhóm đã xác nhận cờ `moving_only`. Cần đối chiếu thời điểm ghi hình và cách ghép detection để xác định mã nguyên nhân `SNS` hoặc `PRC`.
- **04 · cả ba camera.** Quang xác nhận hai cờ trên cam01. Chốt nguyên nhân và cách sửa hộp dài 9,50 m của track 5. Với track 90, dùng cam03 để đối chiếu và kiểm tra che khuất trên cam05 trước khi kết luận hộp ma.
- **05 · cả ba camera.** QC6 đã ghi mốc báo cờ F12 trên cam01. So xe đỗ với xe chạy ở F11, F12 và F19. Dùng cam03 để kiểm tra ID và tâm hộp của track 3 và 8 ở F14–15, chuyển sang cam05 nếu bị che. Giữ `sync_signature=chua_kiem` và để trống nguyên nhân gốc cho đến khi đủ bằng chứng.

## 5. Slide 1 · Mốc 1 m/s tách hai nhóm xe trong 41 track

Nam đối chiếu cột `speed_ms` trong bốn bảng sức khỏe. Với [ngưỡng đã khóa `moving_speed_ms = 1.0`](../../ket-qua/thresholds.yaml#L6), nhóm xếp một track vào nhóm xe chạy khi tốc độ trung vị của track đó vượt 1 m/s.

| Nhóm xe | Số track | Tốc độ trung vị quan sát được |
|---|---:|---:|
| Xe đỗ | 25 | ≤ 0,75 m/s |
| Xe chạy | 16 | ≥ 6,77 m/s |

Không có track nào nằm giữa 0,75 và 6,77 m/s. Mốc 1 m/s nằm trong khoảng trống này và giúp tránh xếp xe đỗ vào nhóm xe chạy khi tâm hộp dao động nhẹ. Nếu đặt ngưỡng quá cao, xe chạy chậm có thể bị xếp vào nhóm xe đỗ. Khi đó, độ lệch hình chiếu của nhóm xe đỗ có thể tăng, khiến nhóm khó phát hiện lệch đồng bộ thời gian.

Đối chiếu [slide 1](../../ket-qua/present.pdf#page=1) với số liệu của [01](../../ket-qua/track_health_01.csv), [02](../../ket-qua/track_health_02.csv), [03](../../ket-qua/track_health_03.csv) và [04](../../ket-qua/track_health_04.csv). Phần phân tích kích thước hộp và ba câu Exit ticket nằm trong [báo cáo cá nhân của Nam](2A202603243_LuuNhatNam.md).
