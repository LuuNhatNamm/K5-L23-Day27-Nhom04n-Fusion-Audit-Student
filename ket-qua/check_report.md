# Kiểm định hợp nhất · 04n · Nhánh A

## Kết quả kiểm định trên 01–04

**Nhóm ghi nhận 8/8 cờ đúng trên 41 track của bốn sequence thực hành.** Cả 8 dòng đều ghi `checked=yes` và `correct=yes`. Precision tính theo cờ đúng / cờ đã xem. Ba cờ của sequence 05 chưa có kết luận nên được trình bày riêng trong [báo cáo nhóm](../report/team/group_report.md).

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

## Đối chiếu bằng chứng sau mốc khóa

[Nhật ký tổng hợp](audit_log.csv) có 5 lượt ở 01, 0 ở 02, 5 ở 03 và 4 ở 04. Mỗi bộ sequence, frame và camera xuất hiện một lần. Nhóm còn 16/30 lượt. Tại tag `lock-d27` chỉ có một lượt. Bản đối chiếu này bổ sung hồ sơ sau khóa và giữ nguyên ngưỡng.

- **03, track 2.** Thủy đã kiểm tra `yaw_flip` tại F6. Nhãn đổi từ −180° ở F5 sang 0° trong F6–9 rồi trở về −180° ở F10. Cả hai bước đều vượt ngưỡng 120°. Điều này xác nhận hiện tượng đảo hướng nhãn. Ảnh đơn lẻ ở F6 chưa đủ để chọn hướng đầu xe khi sửa hộp.
- **03, cam05.** Tại F6, trung vị độ lệch xe chạy là 9,69 px và xe đỗ là 3,41 px, chênh 6,28 px. Trên cam03 cùng frame, hai giá trị là 2,47 và 2,83 px. [Thủy ghi nhận](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/99b3e2dfbe5a1a37400977850d6d074569fe8d76/report/team/2A202604042_TranHuuThuy.md#L21-L24) cam05 vượt ngưỡng 6 px trong 10/10 frame F0–9.
- **04, track 5 và 90.** Tại F5, Thủy đếm được 375 điểm trong cả hộp dài 9,50 m và hộp thử 5,00 m của track 5. Track 90 không có điểm sau lọc nền trong F4–11. Sau lần kiểm tra cục bộ do lỗi WebGL, [Quang xác nhận đã kiểm trực tiếp trên CVAT](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/096d3afb121ba186ee7c166fdc7ccc821fae3c2d/ket-qua/audit_log.csv#L2-L3) ở F10 và F7. Hai lượt này tương ứng dòng 14–15 trong nhật ký tổng hợp.

## Năm lượt của P1 trên CVAT · task 86, job 88

| Sequence | Frame | Track chính | Camera | Lý do | Quan sát của Lưu Nhật Nam |
|---|---:|---:|---|---|---|
| 01 | 7 | 4 | cam03 | So hai xe trước mốc báo cờ | Cả hai hình chiếu khớp thân xe. |
| 01 | 8 | 4 | cam03 | Tìm hướng lệch ở mốc báo cờ | Xe đỗ và xe chạy cùng lệch trái. |
| 01 | 19 | 4 | cam03 | Kiểm cuối đoạn | Cả hai hình chiếu vẫn lệch trái. |
| 01 | 9 | 3 | cam01 | Kiểm chiều dài trước bước tăng | Hộp vừa với thân xe. |
| 01 | 10 | 3 | cam01 | Kiểm bước tăng 25% | Hộp dài thừa so với thân xe. |

P1 báo 5/10 lượt của sequence 01. Track 4 dùng đủ 3/3 lượt, track 3 dùng 2/3. F0 thuộc T1 được miễn. Thủy đã ghi đủ [5 lượt của P1](audit_log.csv#L5-L9). Khoảng F8–19 và F10–19 dựa trên dữ liệu từng frame. P1 xác nhận trực quan tại năm mốc trong bảng.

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

**Kiểm chéo 03 cho Thủy.** Từ F11 sang F12, giữ nguyên ID thì tâm của track 4 và 6 dịch lần lượt 8,446 và 8,444 m trong 0,1 giây. Ghép chéo 4 → 6 và 6 → 4 thì khoảng cách chỉ còn 0,099 và 0,061 m. Thủy đối chiếu thêm chiều dài hai xe theo vị trí từ F10 đến F13. Xe gần giữ chiều dài 4,416 m và xe xa giữ chiều dài 4,478 m khi ID đổi chỗ. Nhóm xác nhận hai cờ tốc độ cùng phản ánh một lần đổi ID tại F12.

## Sequence không có cờ và lựa chọn ngưỡng

**02** có 10 track. Toàn bộ có CV kích thước bằng 0 và bước yaw tối đa 0°. Trung vị độ lệch theo track nằm trong 1,4–4,6 px. Bộ luật vẫn bắt được các ngoại lệ trên 01, 03 và 04. Giữ các giá trị trong mẫu sau khi đối chiếu phân bố, chưa chỉnh ngưỡng riêng cho 02. Việc không có cờ chưa đủ để kết luận Release.

## Cách kiểm lại và giới hạn bằng chứng

Nam dùng AI để hỗ trợ tính thống kê từ số liệu, kiểm mã và soạn báo cáo. Nam đối chiếu hai cờ của 01 trên CVAT tại năm mốc ghi trong nhật ký.

[Thủy ghi rõ trong báo cáo cá nhân](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/99b3e2dfbe5a1a37400977850d6d074569fe8d76/report/team/2A202604042_TranHuuThuy.md#L39) đã gửi ảnh chụp F6 của 03 cho AI và AI đã đọc ảnh gốc F11–12 của 03 cùng F5 của 04. Thủy sau đó tự xem lại và tính lại yaw, sai số chiếu và khoảng cách ghép chéo. Việc dùng ảnh nằm ngoài phạm vi [quy định của lab](../RULES.md#L10). Nhóm cần báo coach để xác định cách xử lý bằng chứng này. Tỷ lệ 8/8 thể hiện kết luận của nhóm.
