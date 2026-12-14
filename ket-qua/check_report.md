# Kiểm định hợp nhất · 04n · Nhánh A

## Kết quả kiểm định trên 01–04

**P1 xác nhận đúng 2/2 cờ của sequence 01 trên CVAT.** Bảng dưới tính precision trên các cờ đã phân định trực tiếp bằng CVAT. Thủy đã ghi nhận 4 cờ của 03 nhưng chưa chốt. Quang đánh dấu đúng 2 cờ của 04 bằng phép chiếu cục bộ. Hai nhóm này được trình bày riêng bên dưới.

| Luật / cờ | Sequence | Cờ báo | Đã chốt trên CVAT | Đúng | Sai | Precision | Nguồn và phạm vi cần kiểm |
|---|---|---:|---:|---:|---:|---|---|
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | flags_01.csv dòng 2 · cam03, F8–19, 1,10° · P1 xem F7, F8, F19 |
| moving_only | 03 | 1 | 0 | — | — | — | flags_03.csv dòng 2 · cam05, F0–9, chênh 9,7 px |
| size_plausible | 04 | 1 | 0 | — | — | — | flags_04.csv dòng 2 · track 5, F0–19, dài 9,50 m |
| size_drift | 01, 03 | 2 | 1 | 1 | 0 | 1/1 | flags_01.csv dòng 3 · track 3, F10–19, +25% · P1 xem F9, F10. flags_03.csv dòng 3 · yaw_flip track 2, F6–9, 180° chưa rõ hướng |
| implied_speed | 03 | 2 | 0 | — | — | — | flags_03.csv dòng 4–5 · track 4 và 6, F11–12, cùng xấp xỉ 84 m/s |
| no_support | 04 | 1 | 0 | — | — | — | flags_04.csv dòng 3 · track 90, F4–11, 0 điểm sau lọc nền trong cả 8 frame |
| **Tổng** | **01–04** | **8** | **2** | **2** | **0** | **2/2** | **4 chưa chốt, 2 kiểm ngoài CVAT** |

Sáu luật sinh bảy loại cờ vì `size_drift` cũng xét đảo hướng. Mỗi luật báo ít hơn 3 cờ nên mẫu cần kiểm gồm cả 8 cờ. Hai cờ tốc độ có thể liên quan tới một lần đổi ID. Tách số cờ với số sự cố khi ra quyết định.

## Đối chiếu các nhánh trước khi khóa

- [Thủy, dòng 2–4](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/a1cc02378f6939d531943e449b3da4822ece33d6/ket-qua/audit_log.csv#L2-L4) ghi F6 của 03. Track 2 chưa rõ đầu xe. Trên cam05, track 7 lệch 9,69 px và track 3 lệch 1,24 px. Trên cam03, trung vị xe chạy 2,47 px gần với xe đỗ 2,83 px. Cần kiểm lại ID trước khi kết luận đồng bộ.
- [Thủy, dòng 10–13](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/a1cc02378f6939d531943e449b3da4822ece33d6/ket-qua/audit_log.csv#L10-L13) ghi hai lượt kiểm tốc độ của 03 và hai lượt F5 của 04. Hai ảnh tại F5 thuộc hai camera khác nhau. Track 5 giữ nguyên số điểm khi thử rút hộp từ 9,50 xuống 5,00 m trong 20/20 frame. Track 90 không có điểm sau lọc nền trong F4–11.
- [Quang, dòng 2–3](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/d5905d4085bf8b3c84709e54d585eedd4d57bf78/ket-qua/audit_log.csv#L2-L3) kiểm tra 04 trên cam01 tại F10 và F7. [Bảng cờ của Quang](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/d5905d4085bf8b3c84709e54d585eedd4d57bf78/ket-qua/flags_04.csv) ghi `yes/yes` cho cả hai, tương ứng `size_plausible` 1/1 và `no_support` 1/1 ngoài CVAT. Cần xác nhận lại trên CVAT sau khi khắc phục WebGL.
- Tổng hợp theo các tệp cờ trên hai nhánh cho 4/4 cờ được đánh dấu đúng, gồm 2/2 trên CVAT và 2/2 ngoài CVAT. Bốn cờ 03 vẫn để trống. Hai nhật ký có 14 lượt khác nhau, gồm 5 lượt của 01, 5 của 03 và 4 của 04. Còn 16 lượt trong quỹ chung.

## Năm lượt của P1 trên CVAT · task 86, job 88

| Sequence | Frame | Track chính | Camera | Lý do | Quan sát của Lưu Nhật Nam |
|---|---:|---:|---|---|---|
| 01 | 7 | 4 | cam03 | So hai xe trước mốc báo cờ | Cả hai hình chiếu khớp thân xe. |
| 01 | 8 | 4 | cam03 | Tìm hướng lệch ở mốc báo cờ | Xe đỗ và xe chạy cùng lệch trái. |
| 01 | 19 | 4 | cam03 | Kiểm cuối đoạn | Cả hai hình chiếu vẫn lệch trái. |
| 01 | 9 | 3 | cam01 | Kiểm chiều dài trước bước tăng | Hộp vừa với thân xe. |
| 01 | 10 | 3 | cam01 | Kiểm bước tăng 25% | Hộp dài thừa so với thân xe. |

P1 báo 5/10 lượt của sequence 01. Track 4 dùng đủ 3/3 lượt, track 3 dùng 2/3. F0 thuộc T1 được miễn. Thủy đã ghi đủ [5 lượt của P1](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/a1cc02378f6939d531943e449b3da4822ece33d6/ket-qua/audit_log.csv#L5-L9). Khoảng F8–19 và F10–19 dựa trên dữ liệu từng frame. P1 xác nhận trực quan tại năm mốc trong bảng.

## Phân biệt lệch calibration và lệch đồng bộ

Mỗi ô là trung vị khoảng cách từ tâm hộp chiếu tới tâm detection 2D gần nhất, đơn vị px. Số trong ngoặc là số cặp track–frame ghép được trên camera đó. Tách nhóm theo tốc độ trung vị của track, xe chạy trên 1 m/s. Dùng `load_context` trong `scripts/fusion_checks_l2.py`, lọc `residuals` theo camera, frame và `moving`. Các khoảng dưới đây gồm cả hai đầu.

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
- **03 / cam05** nghi đồng bộ (SNS hoặc PRC). Ở F4, track 4 lệch 2,30 px và track 7 lệch 11,11 px. Cần kiểm hướng dịch và khả năng ghép nhầm khi các xe sát nhau. Giá trị 9,7 px của luật là trung vị của các chênh lệch tính từng frame. Hai trung vị gộp của cả đoạn trong bảng có cách tính khác.

## Kiểm tra lại bằng số liệu

Mỗi lần thử chỉ thay một thông số trong bộ nhớ, giữ cố định detection 2D mô phỏng đã ghép ban đầu. Khoảng cách tính giữa hai tâm theo cả hai trục. IoU là tỷ lệ diện tích giao trên diện tích hợp của hộp chiếu và detection. Các số dưới đây là trung vị trước và sau khi thay thử.

| Phạm vi | Thay đổi thử | Số cặp track–frame | Khoảng cách tâm (px) | IoU | Số cặp giảm sai số tâm |
|---|---|---:|---:|---:|---:|
| 01 / cam03, F8–19 | Dùng ngoại chuẩn F7 | 85 | 19,00 → 2,53 | 0,700 → 0,941 | 76/85 |
| 01 / cam01, track 3, F10–19 | Dùng chiều dài 4,35 m của F9 | 10 | 5,30 → 2,30 | 0,848 → 0,958 | 10/10 |

Trên cam03, trung vị sai số giảm ở cả 12 frame. Nếu ghép lại theo tâm gần nhất sau khi đổi ngoại chuẩn, 9/85 cặp sẽ đổi detection. Kết quả phụ thuộc cách ghép và chỉ hỗ trợ chẩn đoán vì lab không có nhãn chuẩn. Dữ liệu gốc được giữ nguyên.

**Kiểm chéo 03 cho Thủy.** Từ F11 sang F12, giữ nguyên ID thì tâm của track 4 và 6 dịch lần lượt 8,446 và 8,444 m trong 0,1 giây. Ghép chéo 4 → 6 và 6 → 4 thì khoảng cách chỉ còn 0,099 và 0,061 m. Hai cờ tốc độ có thể đến từ một lần đổi ID. Nhật ký F11 và F12 của Thủy cho thấy ID tại hai vị trí đổi chỗ. Hai xe bị che một phần nên vẫn cần xác nhận danh tính trước khi chấm từng cờ.

## Sequence không có cờ và lựa chọn ngưỡng

**02** có 10 track. Toàn bộ có CV kích thước bằng 0 và bước yaw tối đa 0°. Trung vị độ lệch theo track nằm trong 1,4–4,6 px. Bộ luật vẫn bắt được các ngoại lệ trên 01, 03 và 04. Giữ các giá trị trong mẫu sau khi đối chiếu phân bố, chưa chỉnh ngưỡng riêng cho 02. Việc không có cờ chưa đủ để kết luận Release.

## Cách kiểm lại

AI hỗ trợ tính thống kê từ dữ liệu số, kiểm mã và soạn báo cáo. Phần kiểm chéo của Nam chỉ dùng số liệu và mã nguồn. Bốn dòng 10–13 trong nhật ký Thủy có ghi “AI hỗ trợ”. Cần làm rõ phạm vi hỗ trợ theo [quy định của lab](../RULES.md) trước khi chốt. Nam đối chiếu hai cờ với năm ảnh trên CVAT. Trước khi khóa, nhóm cần đối soát số cờ đã xem với `checked`, `correct` và nhật ký do Thủy tổng hợp.
