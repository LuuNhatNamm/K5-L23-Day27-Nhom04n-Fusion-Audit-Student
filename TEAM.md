# Team · Day 27 · Kiểm định Camera–LiDAR

- Tên nhóm: 04n
- Lớp / Level: K5 · L2
- Nhánh thực hiện: A
- Repo nhóm: [K5-L23-Day27-Nhom04n-Fusion-Audit-Student](https://github.com/LuuNhatNamm/K5-L23-Day27-Nhom04n-Fusion-Audit-Student)

## Thành viên

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò | Máy CVAT |
| --: | ------ | ---- | ----- | ------- | ------- | -------- |
| 1 | Lưu Nhật Nam | 2A202603243 | lnnam.dhkl16a2hn@sv.edu.uneti.vn | P1 | Trưởng guideline, tổng hợp ngưỡng và báo cáo nhóm | seq01 |
| 2 | Lê Hoàng Đức | 2A202603334 | hoangduc290104@gmail.com | P2 | Chạy bộ kiểm tra, quản lý bản tổng hợp và Git | seq02 |
| 3 | Trần Hữu Thủy | 2A202604042 | tranhuuthuy2003@gmail.com | P3 | Trưởng nhật ký, điều phối giờ và ghép slide | seq03 |
| 4 | Nguyễn Mạnh Quang | 2A202603241 | quangkebg123@gmail.com | P4 | Trưởng QC, đối chiếu số liệu và chốt quyết định | seq04 |

Thủy là người duy nhất ghi audit_log.csv. Nam và Thủy kiểm chéo, Đức và Quang kiểm chéo. Mỗi sequence chỉ tạo task trên một máy.

## T1 · Ba nhân chứng tại frame 0, sequence 01

- Xe đỗ: track 4, tốc độ trung vị 0,36 m/s. Có 372 điểm trong hộp sau lọc nền. Sai lệch tâm chiếu so với detection 2D ở cam01, cam03, cam05 lần lượt là 1,57 / 1,27 / 2,94 px.
- Xe chạy: track 8, tốc độ trung vị 10,74 m/s. Có 376 điểm trong hộp sau lọc nền. Sai lệch theo cùng thứ tự camera là 0,34 / 1,19 / 0,87 px.
- Quan sát của Lưu Nhật Nam (P1) trên CVAT local, task 86, job 88: tại frame 0, cuboid, điểm LiDAR và ảnh của cả hai xe đều khớp trên cam01, cam03 và cam05. Chưa thấy nguồn nào bất đồng ở hai xe trong frame này. Cả 6 độ lệch đo được đều dưới 3 px.
- Lượt làm quen frame 0 của sequence 01 được miễn quỹ theo hướng dẫn T1.

## Hồ sơ cá nhân

Mỗi người lưu báo cáo và 3 câu Exit ticket trong `report/team/<MSSV>_<HoTen>.md`.
