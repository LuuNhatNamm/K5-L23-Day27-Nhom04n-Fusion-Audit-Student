# Kiểm định hợp nhất · 04n · Nhánh A

## Kết quả kiểm định trên 01–04

**Nhóm xác nhận đúng 8/8 cờ trên 41 track của sequence 01–04 sau 14 lượt xem ảnh.** Precision là số cờ đúng chia cho số cờ đã xem. Kết quả này chưa cho biết bộ luật bỏ sót bao nhiêu lỗi. Ba cờ của sequence 05 chưa được xác nhận nên được tính riêng.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision | Bằng chứng và dòng trong nhật ký |
|---|---|---:|---:|---:|---:|---|---|
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | [01, dòng 2](flags_01.csv#L2) · cam03, F8–19, 1,10° · [lượt F7, F8, F19](audit_log.csv#L5-L7) |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | [03, dòng 2](flags_03.csv#L2) · cam05, F0–9, chênh 9,7 px · [đối chiếu hai camera tại F6](audit_log.csv#L3-L4) |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | [04, dòng 2](flags_04.csv#L2) · track 5, F0–19, dài 9,50 m · [F5](audit_log.csv#L12) và [F10](audit_log.csv#L14) |
| size_drift | 01, 03 | 2 | 2 | 2 | 0 | 2/2 | [01, dòng 3](flags_01.csv#L3) · track 3 dài thêm 25% tại F10–19, [F9–10](audit_log.csv#L8-L9). [03, dòng 3](flags_03.csv#L3) · track 2 đảo hướng 180° tại F6–9, [F6](audit_log.csv#L2) |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | [03, dòng 4–5](flags_03.csv#L4-L5) · track 4 và 6 cùng vượt 84 m/s · [F11–12](audit_log.csv#L10-L11) |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | [04, dòng 3](flags_04.csv#L3) · track 90, 0 điểm trong 8 frame F4–11 · [F5](audit_log.csv#L13) và [F7](audit_log.csv#L15) |
| **Tổng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** | **14 lượt ảnh khác nhau** |

Sáu luật sinh bảy loại cờ vì `size_drift` cũng kiểm tra `yaw_flip`. Nhóm tính hai cờ tốc độ riêng khi đánh giá bộ luật và gộp thành một sự cố đổi ID khi đề xuất sửa nhãn.

## Nhật ký và ngưỡng đã khóa

[Nhật ký tổng hợp](audit_log.csv) ghi 5 lượt ở 01, 0 ở 02, 5 ở 03 và 4 ở 04. Mỗi tổ hợp sequence, frame và camera xuất hiện một lần. Nhóm đã dùng **14/30 lượt**, còn 16 lượt. Số lượt cao nhất là 3 trên một track và 5 trên một sequence.

Tại mốc [`lock-d27` · `bee4de4`](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/bee4de472cf24763dba309b6142f36133ecd0ac0/ket-qua/audit_log.csv), nhật ký mới có 1 lượt. Nhóm bổ sung nhật ký sau mốc khóa. [Tệp ngưỡng hiện tại](thresholds.yaml) và bản dùng khi Đức công bố kết quả 05 tại `695d5b4` đều trùng với bản khóa.

## Bằng chứng theo sequence

### 01 · Hai cờ trên CVAT, task 86, job 88

| Sequence | Frame | Track chính | Camera | Lý do | Quan sát của Lưu Nhật Nam |
|---|---:|---:|---|---|---|
| 01 | 7 | 4 | cam03 | So hai xe trước mốc báo cờ | Cả hai hình chiếu khớp thân xe. |
| 01 | 8 | 4 | cam03 | Tìm hướng lệch ở mốc báo cờ | Xe đỗ và xe chạy cùng lệch trái. |
| 01 | 19 | 4 | cam03 | Kiểm cuối đoạn | Cả hai hình chiếu vẫn lệch trái. |
| 01 | 9 | 3 | cam01 | Kiểm chiều dài trước bước tăng | Hộp vừa với thân xe. |
| 01 | 10 | 3 | cam01 | Kiểm bước tăng 25% | Hộp dài thừa so với thân xe. |

P1 báo 5/10 lượt của sequence 01. Track 4 dùng đủ 3/3 lượt, track 3 dùng 2/3. F0 thuộc T1 được miễn. Thủy đã ghi đủ [5 lượt của P1](audit_log.csv#L5-L9). Khoảng F8–19 và F10–19 dựa trên dữ liệu từng frame. P1 xác nhận trực quan tại năm mốc trong bảng.

### 02 · Không phát sinh cờ

[Bảng sức khỏe 02](track_health_02.csv) có 10 track. Cả 10 đều có CV kích thước bằng 0 và bước yaw tối đa 0°. Trung vị sai số tâm theo track nằm trong khoảng 1,4–4,6 px. [Đức ghi nhận](../report/team/2A202603334_LeHoangDuc.md) 6 xe đỗ có tốc độ 0,41–0,57 m/s và 4 xe chạy đạt 8,64–13,06 m/s. Ngưỡng 1 m/s tách được hai nhóm nên nhóm giữ nguyên cấu hình. Nhật ký chưa có lượt kiểm mẫu của 02 nên cả ba camera vẫn ở trạng thái `Hold`.

### 03 · Bốn cờ, trong đó hai cờ tốc độ cùng phản ánh một lần đổi ID

- **cam05, F0–9.** Tại F6, trung vị độ lệch xe chạy là 9,69 px và xe đỗ là 3,41 px, chênh 6,28 px. Trên cam03 cùng frame, hai giá trị là 2,47 và 2,83 px. [Thủy xác nhận](../report/team/2A202604042_TranHuuThuy.md#L22-L25) chênh lệch trên cam05 vượt 6 px trong cả 10 frame liên tiếp.
- **Track 2, F6–9.** Nhãn yaw đổi từ −180° ở F5 sang 0° trong F6–9 rồi trở về −180° ở F10. Cả hai bước 180° đều vượt ngưỡng 120°. Nhóm xác nhận cờ đảo hướng. Để sửa nhãn, cần xác định hướng đầu xe từ nhiều frame vì ảnh F6 riêng lẻ chưa đủ căn cứ.
- **Track 4 và 6, F11–12.** Tốc độ suy ra lần lượt là 84,46 và 84,44 m/s, vượt ngưỡng 50 m/s. [Hai lượt kiểm tra](audit_log.csv#L10-L11) cho thấy hai ID đổi chỗ tại F12. Phép ghép chéo ở phần kiểm tra số liệu bên dưới giúp xác định đây là một sự cố.

### 04 · Hai cờ đã được đối chiếu trực tiếp trên cam01

[Thủy kiểm tra tại F5](audit_log.csv#L12-L13) và [Quang xác nhận trên CVAT tại F10 và F7](../report/team/2A202603241_NguyenManhQuang.md#L13-L14). Hai lượt của Quang đã có trong nhật ký nên không cộng thêm khi xem lại.

- **Track 5, F0–19.** Hộp dài 9,50 m, vượt giới hạn 6 m của lớp xe con. Tại F5, hộp gốc và hộp thử dài 5,00 m đều chứa 375 điểm sau lọc nền. Tại F10, Quang thấy hộp dài thừa so với thân xe.
- **Track 90, F4–11.** Hộp không có điểm sau lọc nền trong cả 8 frame. Tại F7, khoảng cách đến tâm detection gần nhất là 158 px. Nhóm xác nhận cờ `no_support` và cần kiểm tra che khuất trước khi kết luận hộp ma.

## Phân biệt lệch calibration và lệch đồng bộ

Mỗi ô là trung vị khoảng cách từ tâm hộp chiếu tới tâm detection 2D gần nhất, đơn vị px. Số trong ngoặc là số cặp track–frame ghép được trên camera đó. Theo [ngưỡng 1 m/s](thresholds.yaml#L6) trên [slide 1](present.pdf#page=1), 25 track thuộc nhóm xe đỗ có tốc độ trung vị tối đa 0,75 m/s và 16 track thuộc nhóm xe chạy có tốc độ trung vị từ 6,77 m/s. Dùng `load_context` trong `scripts/fusion_checks_l2.py`, lọc `residuals` theo camera, frame và `moving`. Các khoảng dưới đây gồm cả hai đầu.

| Seq | Camera | Frame | Đỗ · px (n) | Chạy · px (n) |
|---|---|---|---:|---:|
| 01 | cam01 | 0–19 | 2,41 (120) | 2,01 (69) |
| 01 | cam03 | 0–7 | 1,37 (32) | 2,89 (32) |
| 01 | cam03 | 8–19 | 18,71 (48) | 20,53 (37) |
| 01 | cam05 | 0–19 | 2,44 (100) | 2,15 (60) |
| 02 | cam01 | 0–19 | 1,70 (100) | 2,31 (70) |
| 02 | cam03 | 0–19 | 1,60 (60) | 3,06 (71) |
| 02 | cam05 | 0–19 | 2,07 (80) | 2,50 (60) |
| 03 | cam01 | 0–19 | 2,19 (120) | 1,71 (69) |
| 03 | cam03 | 0–19 | 2,05 (80) | 2,23 (69) |
| 03 | cam05 | 0–9 | 1,93 (50) | 12,48 (35) |
| 03 | cam05 | 10–19 | 2,13 (50) | 4,98 (26) |
| 04 | cam01 | 0–19 | 2,58 (120) | 2,09 (76) |
| 04 | cam03 | 0–19 | 1,79 (60) | 2,92 (76) |
| 04 | cam05 | 0–19 | 3,08 (80) | 2,31 (63) |

- **01 / cam03 · calibration (SNS).** Từ F7 sang F8, ngoại chuẩn của cam03 đổi góc **0,90°**, giữ nguyên tịnh tiến và duy trì góc mới đến F19. Ma trận của cam01 và cam05 giữ nguyên trong 20 frame. Ma trận trong gói CVAT tại F7, F8 và F19 khớp với log calibration. Giá trị **1,10°** trong cờ là góc quy đổi từ độ lệch hình chiếu. Tại F8, tâm hộp chiếu của xe đỗ 4 và xe chạy 8 nằm về trái tâm detection lần lượt 18,88 và 18,29 px. Tại F19, xe đỗ 4 và xe chạy 7 vẫn lệch trái 18,56 và 22,45 px. Hướng lệch khớp với quan sát của P1. Xe đỗ cũng lệch mạnh ngay từ F8 nên giả thuyết chỉ lệch thời gian ít phù hợp.
- **01 / track 3 · cuboid dài thừa (LBL).** Chiều dài tăng từ 4,35 m ở F9 lên 5,44 m tại F10 và giữ đến F19. P1 xác nhận hộp vừa xe ở F9 và dài thừa ở F10 trên cam01. Giữ nguyên tâm, yaw, rộng và cao của từng frame rồi tính lại với chiều dài 4,35 m. Cả **10/10 frame F10–19** cho cùng số điểm với hộp dài sau lọc nền, gồm **352** tại F10 và **377** tại F19. Phần dài thêm khoảng **0,54 m ở mỗi đầu** không bao thêm điểm theo phép đếm của lab.
- **03 / cam05 · đã xác nhận cờ `moving_only`.** Luật tính chênh lệch giữa hai nhóm ở từng frame rồi lấy trung vị của 10 chênh lệch, được 9,67 px, làm tròn thành 9,7 px trong tệp cờ. Bảng trên gộp các quan sát của từng nhóm trên cả đoạn. Cần kiểm tra thời điểm ghi hình và cách ghép detection trước khi chốt nguyên nhân `SNS` hoặc `PRC`.

## Kiểm tra lại bằng số liệu

Mỗi lần thử chỉ thay một thông số trong bộ nhớ, giữ cố định detection 2D mô phỏng đã ghép ban đầu. Khoảng cách tính giữa hai tâm theo cả hai trục. IoU là tỷ lệ diện tích giao trên diện tích hợp của hộp chiếu và detection. Các số dưới đây là trung vị trước và sau khi thay thử.

| Phạm vi | Thay đổi thử | Số cặp track–frame | Khoảng cách tâm (px) | IoU | Số cặp giảm sai số tâm |
|---|---|---:|---:|---:|---:|
| 01 / cam03, F8–19 | Dùng ngoại chuẩn F7 | 85 | 19,00 → 2,53 | 0,700 → 0,941 | 76/85 |
| 01 / cam01, track 3, F10–19 | Dùng chiều dài 4,35 m của F9 | 10 | 5,30 → 2,30 | 0,848 → 0,958 | 10/10 |

Trên cam03, trung vị sai số giảm ở cả 12 frame. Nếu ghép lại theo tâm gần nhất sau khi đổi ngoại chuẩn, 9/85 cặp sẽ đổi detection. Kết quả phụ thuộc cách ghép và chỉ hỗ trợ chẩn đoán vì lab không có nhãn chuẩn. Dữ liệu gốc được giữ nguyên.

**Kiểm chéo 03 cho Thủy.** Từ F11 sang F12, giữ nguyên ID thì tâm của track 4 và 6 dịch lần lượt 8,446 và 8,444 m trong 0,1 giây. Ghép chéo 4 → 6 và 6 → 4 thì khoảng cách chỉ còn 0,099 và 0,061 m. Thủy đối chiếu thêm chiều dài hai xe theo vị trí từ F10 đến F13. Xe gần giữ chiều dài 4,416 m và xe xa giữ chiều dài 4,478 m khi ID đổi chỗ. Nhóm xác nhận hai cờ tốc độ cùng phản ánh một lần đổi ID tại F12.

## Sequence 05 · Ba cờ chờ xác minh

[Kết quả holdout của Đức](flags_holdout.csv#L2-L4) có ba dòng với `checked` và `correct` để trống. Chưa có lượt xem 05 trong nhật ký nên nhóm chưa tính precision cho sequence này.

| Phạm vi | Cờ và giá trị | Cách kiểm tra |
|---|---|---|
| cam01, F12–19 | `calib_step` · 0,75° trong đoạn 8 frame, ngưỡng 0,5° | So xe đỗ và xe chạy tại F11, F12 và F19 để phân biệt lệch ngoại chuẩn với lệch thời gian. |
| Track 3, F14–15 | `implied_speed` · 95 m/s, ngưỡng 50 m/s | Kiểm tra vị trí, kích thước và ID của hai xe trên cam03. |
| Track 8, F14–15 | `implied_speed` · 91 m/s, ngưỡng 50 m/s | So quỹ đạo khi ghép chéo ID 3 và 8. Dùng cam05 nếu xe bị che trên cam03. |

Hai cờ tốc độ cùng xuất hiện ở bước F14 → F15. Đổi ID là một giả thuyết cần xác minh. Cả hai cờ thuộc nhãn 3D dùng chung nên không đếm lặp theo camera.

## Kết luận QC và giới hạn bằng chứng

[Phiếu QC6](qc6.csv) và [quyết định bàn giao](decision.md) thống nhất trên **15 cặp sequence và camera**. Nhóm yêu cầu `Rework` hai phạm vi của 01 và giữ `Hold` cho 13 cặp còn lại. Chưa có cặp nào được `Release`.

| Phạm vi | Quyết định | Điều kiện đánh giá lại |
|---|---|---|
| 01, cam01 · track 3, F10–19 | Rework · LBL | Sửa chiều dài theo thân xe và LiDAR. Kiểm tra độ ôm và chạy lại luật `size_drift` trên nhãn đã sửa của 01. |
| 01, cam03 · F8–19 | Rework · SNS | Rà ngoại chuẩn từ F8, kiểm F7, F8, F19 và xác nhận độ lệch dưới 0,5° trong ít nhất 3 frame liên tiếp. |
| 01, cam05 và ba camera của 02 | Hold · 4 cặp | Kiểm lại hình chiếu track 3 trên cam05 của 01 và kiểm mẫu xe đỗ, xe chạy trên từng camera của 02. |
| 03, cả ba camera | Hold · 3 cặp | Chốt hướng track 2, sửa liên kết ID 4 và 6 từ F12, đối chiếu thời điểm ghi hình trên cam05. |
| 04, cả ba camera | Hold · 3 cặp | Chốt cách sửa track 5 và đánh giá che khuất của track 90 trên các góc nhìn còn lại. |
| 05, cả ba camera | Hold · 3 cặp | Xác minh ba cờ trong bảng holdout trước khi kết luận nguyên nhân. |

Nhóm đối chiếu kết quả tự động với nhật ký, số đo theo frame và quan sát của từng thành viên. [Báo cáo nhóm](../report/team/group_report.md#L33) ghi nhận việc sử dụng AI với ảnh của 03 và 04, cách kiểm lại và nội dung cần trao đổi với coach theo [quy định của lab](../RULES.md#L10). Kết quả 8/8 là đánh giá của nhóm trên các cờ đã xem. Chưa có nhãn chuẩn để tính số lỗi bị bỏ sót.
