# Báo cáo cá nhân — Nguyễn Mạnh Quang · 2A202603241

## 1. Thông tin thành viên

- Họ tên: Nguyễn Mạnh Quang
- MSSV: 2A202603241
- Email: quangkebg123@gmail.com
- Bí danh & vai trò: P4 — Trưởng QC, đối chiếu số liệu và chốt quyết định.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đề xuất/đóng góp:** Trong phần QC, tôi đưa bộ ngưỡng nhóm vào [`ket-qua/thresholds.yaml`](../../ket-qua/thresholds.yaml): `calib_deg = 0.5°` trong ít nhất 3 frame; `moving_px = 6 px` và chỉ tính xe chạy từ `1 m/s`; `size_cv = 0.05`; `yaw_jump_deg = 120°`; `v_max_car_ms = 50 m/s`; và `no_support_frames = 3` với `min_points = 10`. Đây là bộ ngưỡng chung dựa trên phân bố 41 track, không phải các ngưỡng độc lập chỉ áp dụng cho một sequence. Cơ sở lựa chọn được ghi ngay trong tệp ngưỡng.
- **Cờ đã kiểm tra:** Seq04, track 5, F10, cam01 — `size_plausible` đúng: chiều dài 9.50 m vượt khoảng xe 3–6 m. Track 90, F7, cam01 — `no_support`: 0 điểm LiDAR trong cuboid ở F4–F11. Tôi xác nhận đã đối chiếu trực tiếp cả hai cờ trên CVAT; phép chiếu cục bộ và point cloud là bằng chứng số bổ sung. Phiên CVAT được chia sẻ hiện vẫn báo lỗi WebGL, nên lần xem trực tiếp không thể tái hiện trong phiên hiện tại.
- **Điều chỉnh kết luận:** Sau khi xác nhận đã kiểm tra trực tiếp trên CVAT, QC6 ghi nhận 2 cờ đúng và 0 cờ sai ở seq04/cam01. Quyết định vẫn Hold vì nguyên nhân gốc và hành động sửa chưa được chốt.
- **Phân biệt calibration và đồng bộ:** Nếu xe đỗ và xe chạy cùng lệch gần như nhau, nghi calibration; nếu xe đỗ khớp còn xe chạy lệch tăng theo tốc độ, nghi đồng bộ thời gian.

## 3. Bằng chứng

- Hai lượt kiểm tra của P4 được ghi trong [`ket-qua/audit_log.csv`](../../ket-qua/audit_log.csv): seq04, track 5/F10/cam01 và track 90/F7/cam01; ghi chú nêu rõ xác nhận trực tiếp CVAT theo người kiểm tra.
- [`ket-qua/flags_04.csv`](../../ket-qua/flags_04.csv) có 2 cờ đúng. [`ket-qua/qc6.csv`](../../ket-qua/qc6.csv) ghi nhận 2 cờ xác nhận, 0 cờ sai ở seq04/cam01; quyết định vẫn Hold trong khi chờ chốt nguyên nhân gốc.
- [`ket-qua/track_health_04.csv`](../../ket-qua/track_health_04.csv) ghi track 5 dài trung bình 9.50 m, residual trung vị 8.5 px; track 90 có 8 frame và không có residual camera.
- **Sequence 05 (holdout):** Theo kết quả `flags_holdout.csv` trên nhánh `duc`, được tổng hợp trong [`ket-qua/decision.md`](../../ket-qua/decision.md), bộ kiểm tra báo 3 cờ sau mốc khóa ngưỡng: `calib_step` cam01 F12–19 = 0.75°, `implied_speed` track 3 F14–15 = 95 m/s và track 8 F14–15 = 91 m/s. QC theo camera trên nhánh `LuuNam` đề xuất giữ cả ba camera ở Hold. Các cờ này chưa được xác nhận bằng lượt xem CVAT, nên chưa ghi là đúng/sai và chưa kết luận nguyên nhân gốc; hai cờ tốc độ có thể liên quan cùng một lần đổi ID, cần kiểm tra track 3/8 quanh F14–15.

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nghi đồng bộ thời gian vì xe đỗ không bị ảnh hưởng còn sai lệch xuất hiện ở xe chuyển động; mã nguyên nhân `SNS`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là holdout độc lập, tránh điều chỉnh ngưỡng theo kết quả holdout và giữ phép đánh giá công bằng, có thể lặp lại.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể nhầm ID giữa hai xe hoặc nhãn/tâm cuboid bị nhảy vị trí. Mở CVAT ở frame bị cờ, xem frame trước–sau cùng các xe lân cận để kiểm tra tính liên tục của ID và vị trí cuboid.
