# Báo cáo nhóm · Day 27

**Nhóm 04n đã xác nhận 2/2 cờ của sequence 01.** Sáu cờ của sequence 03 và 04 còn chờ đối chiếu trên CVAT. Bản này ghi kết quả trước khi khóa ngưỡng.

## 1. Thông tin nhóm

- Nhóm 04n thực hiện nhánh A với 6 luật có sẵn.
- Thành viên và phân công theo [TEAM.md](../../TEAM.md).
- T1 ghi nhận xe đỗ track 4 và xe chạy track 8 khớp cuboid, LiDAR và ảnh ở frame 0 trên cả 3 camera của sequence 01.

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Bốn bảng sức khỏe chứa **41 track**. Kết quả trùng với cả bốn bảng trên nhánh `duc` và bảng sequence 03 trên nhánh `thuy`. Tám cờ tự động trùng với bốn tệp trên nhánh `duc` tại commit `8a57cb2`. Nhóm áp dụng ngưỡng calibration 0,5° kéo dài ít nhất 3 frame, chênh lệch xe chạy so với xe đỗ trên 6 px và tham số `size_cv = 0,05`. Sequence 02 không phát sinh cờ. Nhóm giữ nguyên [bộ ngưỡng](../../ket-qua/thresholds.yaml) sau khi kiểm tra phân bố của 02.

| Sequence | Số cờ | Đã xem | Đúng / đã xem | Tình trạng |
|---|---:|---:|---:|---|
| 01 | 2 | 2 | 2/2 | P1 xác nhận lệch calibration và hộp dài thừa |
| 02 | 0 | 0 | — | Không có cờ để tính precision |
| 03 | 4 | 0 | — | Chờ kiểm đồng bộ, hướng hộp và hai cờ tốc độ |
| 04 | 2 | 0 | — | Chờ kiểm kích thước track 5 và điểm hỗ trợ track 90 |
| **Tổng** | **8** | **2** | **2/2** | **Còn 6 cờ** |

Nam đã dùng **5 lượt T3** trên Job 88. Ba lượt cam03 tại F7, F8 và F19 dùng track chính 4. Hai lượt cam01 tại F9 và F10 dùng track 3. T1 ở F0 được miễn. Năm lượt này chờ Thủy nhập vào [nhật ký chung](../../ket-qua/audit_log.csv). Quỹ 30 lượt được tính theo ảnh mới, còn precision tính theo cờ. [Bảng cờ và từng quan sát](../../ket-qua/check_report.md)

Trên cam03 của sequence 01, trước F8, trung vị độ lệch của xe đỗ và xe chạy lần lượt là **1,37 và 2,89 px**. Từ F8 đến F19, hai giá trị tăng lên **18,71 và 20,53 px**. Nam thấy cả hai xe cùng lệch trái ở F8 và F19. Ngoại chuẩn đổi góc ngay ở F8, phù hợp với lỗi calibration. Trên cam05 của sequence 03 ở F0–9, xe đỗ có trung vị **1,93 px**, xe chạy **12,48 px**. Đây là dấu hiệu nghi lệch đồng bộ cần Thủy xác nhận.

## 3. Kết quả sequence kiểm tra (sequence 05)

Chờ nhóm chốt T3 và đẩy tag `lock-d27`. Sau lần chạy duy nhất trên 05, Đức bàn giao số cờ theo luật, camera, track và frame từ `ket-qua/flags_holdout.csv`.

## 4. Quyết định bàn giao và điều kiện

Nam đề xuất Quang xử lý hai phạm vi của sequence 01. Cờ của track 3 được đếm một lần ở cam01, nơi P1 xác nhận lỗi của nhãn 3D.

| Phạm vi | Bằng chứng | Đề xuất và điều kiện mở lại |
|---|---|---|
| Cam03, F8–19 | Ngoại chuẩn nhảy 0,90° ở F8. Thử dùng ngoại chuẩn F7 làm sai số trung vị trên 85 cặp giảm từ 19,00 còn 2,53 px. | `Rework` · `SNS`. Rà ngoại chuẩn, chiếu kiểm F7, F8, F19. Hai nhóm xe phải hết lệch trái đồng loạt và hết đoạn vượt 0,5° trong ít nhất 3 frame liên tiếp. |
| Track 3, F10–19 | Hộp dài thêm 25%. P1 thấy hộp dài thừa ở F10. Thử chiều dài 4,35 m giữ nguyên số điểm trong 10/10 frame cuối. | `Rework` · `LBL`. Sửa chiều dài theo thân xe và LiDAR, lấy F9 làm mốc. Kiểm lại độ ôm và chạy lại luật trên nhãn đã sửa. |

Cam05 không có cờ riêng. Nam đề xuất `Release` phần camera này, vẫn áp dụng yêu cầu sửa track 3 cho nhãn 3D dùng chung. Quang chốt các quyết định trong phiếu QC 6.

## 5. Nội dung slide 1 do Nam chuẩn bị

**Vì sao chọn `size_cv = 0,05`.** Trong 41 track, 40 track có CV kích thước ≤ 0,0210. Track 3 của sequence 01 có CV 0,1111. Luật so kích thước từng frame với trung vị 3 quan sát đầu và báo cờ khi tỷ lệ lệch vượt 10%. Ở frame 10, cuboid của track 3 dài thêm 25%. [Ngưỡng](../../ket-qua/thresholds.yaml) · [Số đo track](../../ket-qua/track_health_01.csv) · [Cờ sequence 01](../../ket-qua/flags_01.csv)

Nếu nới ngưỡng báo lên 30%, nhóm sẽ bỏ sót lỗi này. [Báo cáo của Nam và ba câu Exit ticket](2A202603243_LuuNhatNam.md)
