# Báo cáo cá nhân — Lưu Nhật Nam · 2A202603243



## 1. Thông tin thành viên

- Họ tên: Lưu Nhật Nam
- MSSV: 2A202603243
- Email: lnnam.dhkl16a2hn@sv.edu.uneti.vn
- Bí danh & vai trò trong nhóm: P1 · Phụ trách sequence 01, tổng hợp ngưỡng và báo cáo nhóm.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Đề xuất để nhóm đối chiếu: giữ `size_cv: 0.05`. Trong 41 track của 01–04, 40 track có CV tối đa 0,0210 và track 3 của sequence 01 đạt 0,1111. Luật dùng 2 × 0,05 = 10% so với trung vị 3 quan sát đầu. Chiều dài của track 3 tăng từ 4,35 m lên 5,44 m ở frame 10 (+25%), vượt ngưỡng. Cần kiểm với điểm LiDAR và ảnh trước khi kết luận.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): ...
- Một lần đổi ý khi thấy số liệu mới: ...
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: ...

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`): ...

- Số liệu đối chiếu cho seq01 nằm trong `ket-qua/track_health_01.csv` dòng 4 và `ket-qua/flags_01.csv` dòng 2–3. Xem bảng xe đỗ và xe chạy trong `ket-qua/check_report.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: ...
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: ...
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: ...
