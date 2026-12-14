# Báo cáo cá nhân — Trần Hữu Thủy — 2A202604042

## 1. Thông tin thành viên

- Họ tên: Trần Hữu Thủy
- MSSV: 2A202604042
- Email: <tranhuuthuy2003@gmail.com>
- P3 · Nhóm 04n · Phụ trách sequence 03, quản lý nhật ký mở ảnh, điều phối thời gian, ghép 5 slide và trình bày slide 2.

## 2. Kiểm định sequence 03

Tôi xác nhận 4/4 cờ đã kiểm tra trên sequence 03. Hai cờ tốc độ cùng chỉ ra một lần đổi ID. Tỷ lệ này chỉ mô tả bốn cờ đã xem, chưa đo được số lỗi bị bỏ sót.

### Chọn ngưỡng

Tôi đề xuất tách xe đỗ và xe chạy ở 1 m/s. Trong 10 track, ID 1–6 có tốc độ 0,42–0,59 m/s, còn ID 7–10 đạt 10,60–12,88 m/s. Mốc 1 m/s nằm trong khoảng trống giữa hai nhóm. Với góc yaw, 9/10 track có bước nhảy lớn nhất 0°. Riêng ID 2 nhảy 180°, vượt ngưỡng 120°.

### Đối chiếu bốn cờ

| Cờ và vị trí | Bằng chứng và kết luận | Dòng trong nhật ký |
|---|---|---|
| moving_only · cam05 · F0–9 | Ở F6, ID 7 chạy lệch 9,69 px và ID 3 đỗ lệch 1,24 px. Tính trên cả nhóm, trung vị 3 xe chạy là 9,69 px và 5 xe đỗ là 3,41 px. Chênh 6,28 px vượt ngưỡng 6 px. Cả 10 frame liên tiếp đều vượt ngưỡng, dài hơn mức yêu cầu 3 frame. | 3–4 |
| yaw_flip · ID 2 · cam01 · F6 | Tốc độ chỉ 0,48 m/s. Yaw từ −180° ở F5 chuyển sang 0° suốt F6–9 và trở lại −180° tại F10. Hai bước nhảy xác nhận cờ đảo hướng. Đường bao của hộp ở một frame không đủ để xác định đầu xe thật. | 2 |
| implied_speed · ID 4 · cam01 · F11–12 | ID 4 đi 8,45 m trong 0,1 s, tương đương 84,46 m/s. Tâm ID 4 ở F11 chỉ cách ID 6 ở F12 khoảng 0,099 m. | 10–11 |
| implied_speed · ID 6 · cam01 · F11–12 | ID 6 đạt 84,44 m/s. Tâm ID 6 ở F11 chỉ cách ID 4 ở F12 khoảng 0,061 m. Cả hai tốc độ vượt ngưỡng 50 m/s. | 10–11 |

Ban đầu tôi xem hai cờ tốc độ như hai trường hợp cần kiểm riêng. Sau khi ghép chéo, tôi gộp chúng thành một sự cố đổi ID tại F12. Từ F10 đến F13, xe gần vẫn dài 4,416 m và xe xa vẫn dài 4,478 m, dù ID đổi chỗ. Tôi đề xuất rà lại tính liên tục của hai nhãn từ F12 trước khi sửa.

Để phân biệt hai lỗi cảm biến, tôi so xe đỗ với xe chạy trên cùng camera và cùng frame. Ở seq01, Nam ghi nhận cả hai nhóm cùng lệch trái trên cam03 từ F8, phù hợp với lỗi calibration. Ở seq03, trung vị chênh lệch giữa hai nhóm trên cam05 là 9,67 px trong F0–9. Dấu hiệu này phù hợp với lệch đồng bộ. Cần kiểm thêm timestamp và phép ghép detection để xác định nguyên nhân.

## 3. Nhật ký và bằng chứng

Tôi tổng hợp 14 lượt ảnh khác nhau theo sequence, frame và camera. Seq01 dùng 5 lượt, seq02 dùng 0, seq03 dùng 5 và seq04 dùng 4. Quỹ còn 16/30 lượt tại thời điểm tổng hợp. Sau khi kiểm tra bằng phép chiếu cục bộ do lỗi WebGL, Quang đã đối chiếu trực tiếp trên CVAT cả hai ảnh cam01 của sequence 04. Ở F10, hộp ID 5 dài 9,50 m và vượt thân xe. Ở F7, hộp ID 90 không có điểm LiDAR sau lọc nền. Quang đã xác nhận hai cờ trong [nhật ký P4](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student/blob/096d3af/ket-qua/audit_log.csv#L2-L3). Hai ảnh đã có trong nhật ký nên tổng số lượt giữ nguyên.

- [Bảng sức khỏe seq03](../../ket-qua/track_health_03.csv), dòng 2–11, dùng để kiểm tra phân bố tốc độ và yaw.
- [Cờ seq03](../../ket-qua/flags_03.csv), dòng 2–5, ghi kết quả checked và correct cho bốn cờ.
- [Nhật ký chung](../../ket-qua/audit_log.csv), dòng 2–4 và 10–13 do P3 kiểm tra, dòng 5–9 của Nam và dòng 14–15 của Quang.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Xe chạy đã dịch chuyển giữa hai lần ghi hình, còn xe đỗ vẫn đứng yên. Kiểm tra dấu thời gian để phân biệt lệch đồng hồ cảm biến (SNS) với ghép nhầm frame (PRC).

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Khóa ngưỡng bằng tag `lock-d27` để đánh giá độc lập trên seq05, tránh chỉnh ngưỡng theo kết quả kiểm tra.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - So quỹ đạo ID 4 và 6 ở F11–12 rồi mở một ảnh F12 thấy cả hai xe. Nếu hộp vẫn ôm xe và ghép chéo ID khôi phục quỹ đạo, nghi đổi ID. Nếu một hộp lệch khỏi xe và cụm điểm, nghi sai tâm.
