# Bảng xác nhận cờ · sequence 04

> **Cách kiểm tra:** CVAT job 29/17 không tải được vì lỗi `Error creating WebGL context`. Hai cờ dưới đây được đối chiếu bằng ảnh camera gốc, phép chiếu cuboid cục bộ và point cloud gốc; chưa phải xác nhận trực tiếp trong giao diện CVAT.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 04 | 0 | 0 | 0 | 0 | — | Không có cờ |
| moving_only | 04 | 0 | 0 | 0 | 0 | — | Không có cờ |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 (100%) | Track 5, F0–19; L=9.50 m, vượt khoảng Car 3–6 m |
| size_drift / yaw_flip | 04 | 0 | 0 | 0 | 0 | — | Không có cờ |
| implied_speed | 04 | 0 | 0 | 0 | 0 | — | Không có cờ |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 (100%) | Track 90, F4–11; 0 điểm trong cuboid ở cả 8 frame |
| **Tổng** | **04** | **2** | **2** | **2** | **0** | **2/2 (100%)** | **Kết quả fallback ngoài CVAT; cần đối chiếu CVAT khi WebGL hoạt động** |
