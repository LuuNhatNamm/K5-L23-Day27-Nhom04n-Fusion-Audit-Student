# Kiểm định hợp nhất · 04n · Nhánh A

## Kết quả tự động trên 01–04

**Bản làm việc trước kiểm tra bằng mắt.** Có 8 cờ trên 41 track thuộc 4 sequence. Chưa xác nhận cờ nào trên CVAT. Dấu “—” là chưa đánh giá. Khi xác nhận, cập nhật bảng theo hai cột `checked`, `correct` và dẫn dòng nhật ký. Precision được tính bằng số cờ đúng chia cho số cờ đã xem.

| Luật / cờ | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision | Nguồn và phạm vi cần kiểm |
|---|---|---:|---:|---:|---:|---|---|
| calib_step | 01 | 1 | 0 | — | — | — | flags_01.csv dòng 2 · cam03, F8–19, 1,10° |
| moving_only | 03 | 1 | 0 | — | — | — | flags_03.csv dòng 2 · cam05, F0–9, chênh 9,7 px |
| size_plausible | 04 | 1 | 0 | — | — | — | flags_04.csv dòng 2 · track 5, F0–19, dài 9,50 m |
| size_drift | 01 | 1 | 0 | — | — | — | flags_01.csv dòng 3 · track 3, F10–19, dài từ 4,35 lên 5,44 m (+25%) |
| yaw_flip (thuộc size_drift) | 03 | 1 | 0 | — | — | — | flags_03.csv dòng 3 · track 2, F6–9, bước yaw 180° |
| implied_speed | 03 | 2 | 0 | — | — | — | flags_03.csv dòng 4–5 · track 4 và 6, F11–12, cùng xấp xỉ 84 m/s |
| no_support | 04 | 1 | 0 | — | — | — | flags_04.csv dòng 3 · track 90, F4–11, 0 điểm sau lọc nền trong cả 8 frame |

Sáu luật sinh bảy loại cờ vì `size_drift` cũng xét đảo hướng. Mỗi luật báo ít hơn 3 cờ nên mẫu cần kiểm gồm cả 8 cờ. Hai cờ tốc độ có thể liên quan tới một lần đổi ID. Tách số cờ với số sự cố khi ra quyết định.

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

- **01 / cam03** nghi calibration (SNS). Từ F7 sang F8, track đỗ 4 tăng từ 1,19 lên 18,97 px, track chạy 8 tăng từ 3,84 lên 18,30 px. Cả hai nhóm cùng lệch kéo dài, cần xem hộp so với điểm và thân xe.
- **03 / cam05** nghi đồng bộ (SNS hoặc PRC). Ở F4, track 4 lệch 2,30 px và track 7 lệch 11,11 px. Cần kiểm hướng dịch và khả năng ghép nhầm khi các xe sát nhau. Giá trị 9,7 px của luật là trung vị của các chênh lệch tính từng frame. Hai trung vị gộp của cả đoạn trong bảng có cách tính khác.

## Sequence không có cờ và lựa chọn ngưỡng

**02** có 10 track. Toàn bộ có CV kích thước bằng 0 và bước yaw tối đa 0°. Trung vị độ lệch theo track nằm trong 1,4–4,6 px. Bộ luật vẫn bắt được các ngoại lệ trên 01, 03 và 04. Giữ các giá trị trong mẫu sau khi đối chiếu phân bố, chưa chỉnh ngưỡng riêng cho 02. Việc không có cờ chưa đủ để kết luận Release.

## Cách kiểm lại

AI hỗ trợ soạn mã tính thống kê và tổng hợp số liệu. Không cung cấp ảnh cho AI. Đối chiếu các dòng cờ với CSV, kiểm phép tính theo frame và bổ sung kết quả kiểm bằng mắt của nhóm trong `audit_log.csv` trước khi chốt.
