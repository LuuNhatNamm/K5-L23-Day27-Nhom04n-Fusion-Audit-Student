# Báo cáo cá nhân · Lưu Nhật Nam · 2A202603243

## 1. Thông tin thành viên

- Họ tên: Lưu Nhật Nam
- MSSV: 2A202603243
- Email: lnnam.dhkl16a2hn@sv.edu.uneti.vn
- Bí danh & vai trò trong nhóm: P1 · Phụ trách sequence 01, tổng hợp ngưỡng và báo cáo nhóm.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Tôi đề xuất giữ `size_cv = 0,05`. Trong 41 track của 01–04, 40 track có hệ số biến thiên kích thước tối đa 0,0210 và riêng track 3 của sequence 01 đạt 0,1111. Luật báo khi một chiều lệch quá 2 × 0,05 = 10% so với trung vị ba quan sát đầu. Nếu nới lên 30%, luật sẽ bỏ sót bước tăng 25% của track 3.
- Ở frame 0 của Job 88, tôi đã đối chiếu xe đỗ track 4 và xe chạy track 8. Cuboid, điểm LiDAR và ảnh khớp trên cả ba camera. Lượt làm quen này được miễn quỹ.
- Trên cam03 của sequence 01, tôi thấy hai hình chiếu khớp xe ở F7, cùng lệch trái ở F8 và vẫn lệch ở F19. Cờ `calib_step` đúng. Tôi đề xuất rà lại ngoại chuẩn cam03 trong F8–19, mã `SNS`.
- Trên cam01, hộp của track 3 vừa xe ở F9 nhưng dài thừa ở F10. Chiều dài tăng từ 4,35 lên 5,44 m. Khi thử chiều dài cũ, cả 10 frame F10–19 đều giữ nguyên số điểm LiDAR trong hộp sau lọc nền. Cờ `size_drift` đúng. Tôi đề xuất sửa chiều dài riêng track 3 ở F10–19, mã `LBL`.
- Khi chỉ xét xe chạy lệch trái 18,29 px ở F8, tôi còn cân nhắc lệch đồng bộ. Sau khi đối chiếu xe đỗ cũng lệch trái 18,88 px và ngoại chuẩn thay đổi 0,90° ngay giữa F7 và F8, tôi chọn nguyên nhân calibration. Dấu hiệu tôi tin nhất là hai nhóm xe cùng lệch theo một hướng từ cùng một mốc. Lệch thời gian thường ảnh hưởng rõ hơn tới xe chạy.
- Kiểm chéo số liệu của Thủy ở sequence 03 cho thấy hai track 4 và 6 cùng nhảy khoảng 8,44 m trong 0,1 giây. Khi thử ghép chéo hai ID ở F12, cả hai khoảng cách đều dưới 0,10 m. [Quan sát F11–12 của Thủy](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/a1cc02378f6939d531943e449b3da4822ece33d6/ket-qua/audit_log.csv#L10-L11) cho thấy hai ID đổi vị trí. Hai xe bị che một phần nên cần xác nhận lại trên CVAT.

## 3. Bằng chứng

- [TEAM.md](../../TEAM.md) ghi nhận T1 của Nam trên Job 88.
- [track_health_01.csv](../../ket-qua/track_health_01.csv) dòng 4 ghi CV của track 3. [thresholds.yaml](../../ket-qua/thresholds.yaml) ghi cách chọn `size_cv` và ngưỡng cần thiết cho 6 luật.
- [flags_01.csv](../../ket-qua/flags_01.csv) dòng 2–3 ghi hai cờ đúng. [check_report.md](../../ket-qua/check_report.md) ghi năm lượt T3 của P1 cùng các số đo trước và sau khi thử thay từng thông số. Thủy đã ghi đủ [năm lượt của P1](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/a1cc02378f6939d531943e449b3da4822ece33d6/ket-qua/audit_log.csv#L5-L9). Tôi đối chiếu hai nhật ký theo sequence, frame và camera, ghi 14 lượt khác nhau cùng điều kiện mở lại từng phạm vi trong [báo cáo nhóm](group_report.md).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Tôi nghi lệch đồng bộ thời gian giữa ảnh và LiDAR, mã `SNS`. Xe đỗ ít đổi vị trí trong khoảng lệch thời gian, còn xe chạy đã dịch chuyển. Tôi sẽ kiểm hướng và độ lớn của độ lệch trên nhiều xe trong cùng camera, rồi đối chiếu timestamp để loại khả năng ghép nhầm hoặc calibration.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Khóa ngưỡng bằng tag giúp giữ nguyên quyết định rút ra từ sequence 01–04. Khi chạy 05 đúng một lần với cấu hình đó, nhóm kiểm tra bộ luật trên một chuỗi chưa dùng để chọn ngưỡng. Nếu đổi ngưỡng sau khi xem 05, đánh giá sẽ bị thiên lệch.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Hai khả năng là hai xe bị đổi ID hoặc tâm cuboid của một xe bị nhảy do gán sai vị trí. Tôi so vị trí và ID ở hai frame bằng bảng nhãn và LiDAR, rồi dùng một lượt mở camera nhìn rõ cả hai xe ở frame sau bước nhảy. Nếu ID đi sang một xe khác, tôi nghi đổi ID. Nếu cuboid rời khỏi cụm điểm và thân xe trong khi ID lân cận ổn định, tôi nghi lỗi đặt hộp. Nếu cảnh bị che, tôi giữ cờ ở trạng thái chưa xác nhận.
