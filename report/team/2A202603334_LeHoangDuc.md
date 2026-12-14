# Báo cáo cá nhân · Lab 27 · Kiểm định Camera–LiDAR

- Họ tên: Lê Hoàng Đức · MSSV: 2A202603334
- Email: 26ai.duclh2@vinuni.edu.vn
- Nhóm: 04n 
- Vai trò: P2 · seq02 · chạy lệnh và quản lý Git

## Đóng góp
- Nâng CVAT local từ 2.83 lên 2.84, tạo task seq02 và kiểm tra cuboid chiếu lên ảnh cam01/03/05.
- Tạo 4 bảng track_health (01–04) và chia cho từng người.
- Đọc bảng seq02, gửi Nam đề xuất ngưỡng kèm số.
- Chạy bộ luật tạo flags_01..04 bằng thresholds.yaml của Nam.
- khóa tag lock-d27, chạy seq05 một lần, push bản nộp, **tuy nhiên khi khóa tag log k để ý đã up bản audit_log trước khi save nên bị lỗi, đã up lại ở nhánh của mình**

## Ngưỡng đã đề xuất (kèm số)
Bảng health seq02 có 10 track, đủ 20 frame. speed_ms tách hai nhóm: 6 track 0,41–0,57 m/s
(ID 1–6, xe đỗ) và 4 track 8,64–13,06 m/s (ID 7–10, xe chạy). Đề xuất moving_speed_ms
nằm trong khoảng 0,57–8,64 vì không track nào rơi vào khoảng đó.
Với size_cv và max_yaw_jump_deg, cả 10 track đều 0,0 nên seq02 không đủ căn cứ để
đặt ngưỡng, tôi chờ Nam so cả bốn sequence.
median_residual_px nằm trong 1,4–4,6 px, dưới mức 9 px tương ứng 0,5° ở tâm ảnh.

## Cờ đã tận mắt xem
Seq02 có 0 cờ. 

## Một lần đổi ý vì số mới
Chưa có

## Phân biệt hai lỗi cảm biến
Lệch calibration làm xe đỗ và xe chạy lệch như nhau trên cùng camera, từ một frame F
trở đi và giữ nguyên. Lệch đồng bộ thì xe đỗ vẫn khớp, chỉ xe chạy lệch, và càng nhanh
càng lệch. Dấu hiệu dùng: chênh trung vị px giữa xe chạy và xe đỗ cùng camera, cùng frame.

## Exit ticket
1. Xe đỗ khớp nhưng xe chạy lệch 10 px: nghi lệch đồng bộ thời gian (nhóm SNS). Lệch
   calibration sẽ dịch cả xe đỗ lẫn xe chạy như nhau. Xe đỗ không di chuyển nên sai lệch
   thời gian không ảnh hưởng, còn xe chạy đã đi thêm một đoạn trong khoảng lệch đó.
2. Phải khóa ngưỡng trước seq05 vì seq05 là tập giữ lại để kiểm tra ngưỡng có tổng quát
   hóa không. Nếu chỉnh ngưỡng sau khi thấy kết quả 05 thì precision không còn đáng tin,
   và tag lock-d27 là bằng chứng ngưỡng không đổi.
3. implied_speed 80 m/s ở xe con có hai giả thuyết: (a) nhầm ID, tức hai xe khác nhau bị
   gán chung track_id nên tâm nhảy (lỗi nhãn, LBL); (b) hộp nhảy hoặc lỗi mốc thời gian
   (nhóm SNS). Dùng một lượt mở ảnh ở frame ngay tại chỗ nhảy, đúng camera thấy rõ xe:
   nếu hộp mang ID đó nằm trên một xe khác so với frame trước thì là nhầm ID, nếu vẫn là
   cùng một xe mà hộp lệch khỏi thân xe thì nghi hộp nhảy hoặc đồng bộ.
