# Báo cáo nhóm · Day 27

**Trong 8 cờ, Nam xác nhận 2 cờ trên CVAT, Quang đánh dấu đúng 2 cờ sau khi kiểm tra ngoài CVAT và 4 cờ của sequence 03 chưa có kết luận.** Nhóm đã ghi nhận 14 lượt xem. Báo cáo tổng hợp các nhánh trước khi khóa ngưỡng.

## 1. Thông tin nhóm

- Nhóm 04n thực hiện nhánh A với 6 luật có sẵn.
- Thành viên và phân công theo [TEAM.md](../../TEAM.md).
- T1 ghi nhận xe đỗ track 4 và xe chạy track 8 khớp cuboid, LiDAR và ảnh ở frame 0 trên cả 3 camera của sequence 01.

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Bốn bảng sức khỏe chứa **41 track**. Kết quả trùng với cả bốn bảng trên nhánh `duc` và bảng sequence 03 trên nhánh `thuy`. Tám cờ tự động trùng với bốn tệp trên nhánh `duc` tại commit `8a57cb2`. Nhóm áp dụng ngưỡng calibration 0,5° kéo dài ít nhất 3 frame, chênh lệch xe chạy so với xe đỗ trên 6 px và tham số `size_cv = 0,05`. Sequence 02 không phát sinh cờ. Nhóm giữ nguyên [bộ ngưỡng](../../ket-qua/thresholds.yaml) sau khi kiểm tra phân bố của 02.

### Cờ và mức độ xác nhận

| Sequence | Cờ báo | Lượt ảnh | Đúng / đã phân định | Căn cứ |
|---|---:|---:|---:|---|
| 01 | 2 | 5 | 2/2 | Nam xác nhận trên CVAT ở Job 88 |
| 02 | 0 | 0 | — | Không có cờ để tính precision |
| 03 | 4 | 5 | — | Thủy đã ghi quan sát cho cả bốn cờ. Hai cột kết luận trong [flags_03.csv](../../ket-qua/flags_03.csv) còn trống |
| 04 | 2 | 4 | 2/2 tạm thời | [Quang đánh dấu đúng](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/d5905d4085bf8b3c84709e54d585eedd4d57bf78/ket-qua/flags_04.csv#L2-L3) sau khi kiểm tra cục bộ do CVAT lỗi WebGL |
| **Tổng** | **8** | **14** | **4/4 theo các tệp cờ** | **Chỉ 2/2 cờ của 01 đã được xác nhận trực tiếp trên CVAT** |

Tỷ lệ 4/4 chỉ mô tả bốn cờ có kết luận trên hai nhánh. Bốn cờ còn lại chưa được tính vào mẫu số. [Báo cáo kiểm định](../../ket-qua/check_report.md) tách riêng phần xác nhận bằng CVAT.

### Quỹ xem ảnh

[Nhật ký của Thủy](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/a1cc02378f6939d531943e449b3da4822ece33d6/ket-qua/audit_log.csv#L2-L13) có 12 lượt, gồm 5 lượt của Nam tại dòng 5–9, 5 lượt của Thủy trên 03 và 2 lượt của Thủy trên 04. [Nhật ký của Quang](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/d5905d4085bf8b3c84709e54d585eedd4d57bf78/ket-qua/audit_log.csv#L2-L3) bổ sung 2 lượt trên 04 tại F10 và F7. Đối chiếu theo bộ `seq, frame, cam` cho **14/30 lượt khác nhau**, còn **16 lượt**. Mỗi sequence đã dùng tối đa 5/10 lượt. Track 4 của 01 đã dùng đủ 3/3 lượt. F0 của T1 được miễn.

Thủy cần ghép hai lượt của Quang vào bản chung, giữ nguyên năm lượt của Nam đã có. Tổng 14 lượt là số đối chiếu từ hai nhánh trước khi ghép.

### Kiểm chéo dấu hiệu cảm biến và lỗi nhãn

Trên cam03 của sequence 01, trước F8, trung vị độ lệch của xe đỗ và xe chạy lần lượt là **1,37 và 2,89 px**. Từ F8 đến F19, hai giá trị tăng lên **18,71 và 20,53 px**. Nam thấy cả hai xe cùng lệch trái ở F8 và F19. Ngoại chuẩn đổi góc ngay ở F8, phù hợp với lỗi calibration. Trên cam05 của sequence 03 ở F0–9, xe đỗ có trung vị **1,93 px**, xe chạy **12,48 px**. Tại F6, chênh lệch giữa hai nhóm trên cam05 là 6,28 px, trong khi cam03 cùng frame chỉ là −0,36 px. Dấu hiệu nghiêng về lệch đồng bộ trên cam05. Thủy chưa phân biệt chắc ID trên ảnh thu nhỏ.

- **03, track 2, F6–9.** Nhãn yaw đổi 180° tại F6 và trở lại tại F10. Ảnh F6 chưa cho thấy rõ đầu xe nên chưa chốt hướng đúng.
- **03, track 4 và 6, F11–12.** Thủy ghi nhận ID ở hai vị trí gần 23 m và 31,5 m đổi chỗ. Nam tính lại khoảng dịch tâm theo cùng ID được khoảng 8,44 m cho mỗi xe. Ghép chéo thì chỉ còn 0,099 và 0,061 m. Hai cờ tốc độ có thể cùng phản ánh một lần đổi ID. Cần đối chiếu hai xe bị che một phần trước khi chốt.
- **04, track 5 và 90.** Ở F5, Thủy đếm được 375 điểm với cả hộp dài 9,50 m lẫn hộp thử 5,00 m của track 5. Quang thấy hộp dài thừa tại F10. Track 90 không có điểm sau lọc nền trong 8/8 frame F4–11. Tại F7, Quang đo khoảng cách tới tâm detection gần nhất là 158 px. Cả hai cờ cần được đối chiếu lại trên CVAT.

## 3. Kết quả sequence kiểm tra (sequence 05)

Chờ nhóm chốt T3 và đẩy tag `lock-d27`. Sau lần chạy duy nhất trên 05, Đức bàn giao số cờ theo luật, camera, track và frame từ `ket-qua/flags_holdout.csv`.

## 4. Quyết định bàn giao và điều kiện

[Phiếu QC6 của Quang](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/d5905d4085bf8b3c84709e54d585eedd4d57bf78/ket-qua/qc6.csv) có 15 dòng, gồm **2 Rework và 13 Hold**. Hai phạm vi cần sửa đều thuộc 01. Track 3 được đếm một lần tại cam01. Các điều kiện dưới đây tổng hợp theo [bản quyết định](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/d5905d4085bf8b3c84709e54d585eedd4d57bf78/ket-qua/decision.md) và số liệu kiểm chéo.

| Phạm vi | Bằng chứng | Đề xuất và điều kiện mở lại |
|---|---|---|
| Cam03, F8–19 | Ngoại chuẩn nhảy 0,90° ở F8. Thử dùng ngoại chuẩn F7 làm sai số trung vị trên 85 cặp giảm từ 19,00 còn 2,53 px. | `Rework` · `SNS`. Rà ngoại chuẩn, chiếu kiểm F7, F8, F19. Hai nhóm xe phải hết lệch trái đồng loạt và hết đoạn vượt 0,5° trong ít nhất 3 frame liên tiếp. |
| Track 3, F10–19 | Hộp dài thêm 25%. P1 thấy hộp dài thừa ở F10. Thử chiều dài 4,35 m giữ nguyên số điểm trong 10/10 frame cuối. | `Rework` · `LBL`. Sửa chiều dài theo thân xe và LiDAR, lấy F9 làm mốc. Kiểm lại độ ôm và chạy lại luật trên nhãn đã sửa. |

Quang giữ `Hold` cho cam05 của 01 đến khi kiểm lại hình chiếu sau khi sửa track 3 dùng chung. Các sequence 02–05 đều đang `Hold` trên ba camera mỗi sequence.

| Sequence | Điều kiện xem xét lại |
|---|---|
| 02 | Kiểm mẫu xe đỗ và xe chạy trên từng camera, đối chiếu sai số tâm. |
| 03 | Xác minh hướng track 2, danh tính hai xe 4 và 6 cùng dấu hiệu lệch đồng bộ cam05. Đức cập nhật kết quả từng cờ sau khi có bằng chứng. |
| 04 | Kiểm lại hai cờ trên CVAT. Quang cần đồng bộ QC6 đang ghi 0 cờ xác nhận với hai dòng đã đánh dấu đúng trong bảng cờ. |
| 05 | Sau khi có tag khóa, đối chiếu ngưỡng và dùng kết quả chạy duy nhất của Đức để lập ba dòng QC. |

## 5. Nội dung slide 1 do Nam chuẩn bị

**Vì sao chọn `size_cv = 0,05`.** Trong 41 track, 40 track có CV kích thước ≤ 0,0210. Track 3 của sequence 01 có CV 0,1111. Luật so kích thước từng frame với trung vị 3 quan sát đầu và báo cờ khi tỷ lệ lệch vượt 10%. Ở frame 10, cuboid của track 3 dài thêm 25%. [Ngưỡng](../../ket-qua/thresholds.yaml) · [Số đo track](../../ket-qua/track_health_01.csv) · [Cờ sequence 01](../../ket-qua/flags_01.csv)

Nếu nới ngưỡng báo lên 30%, nhóm sẽ bỏ sót lỗi này. [Báo cáo của Nam và ba câu Exit ticket](2A202603243_LuuNhatNam.md)
