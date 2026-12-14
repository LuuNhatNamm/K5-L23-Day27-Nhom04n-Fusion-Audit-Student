# Quyết định bàn giao · Day 27 · Nhánh Quang

> Bản tổng hợp hiện tại từ các branch `LuuNam`, `duc`, `thuy` và kết quả chạy lại `sequence_04` trên branch `quang`. Các dòng Hold là trạng thái thận trọng khi chưa đủ bằng chứng; không phải kết luận dữ liệu chắc chắn có lỗi.

## Tóm tắt bằng chứng

- **Sequence 01:** P1 xác nhận 2/2 cờ trên CVAT: calibration cam03 từ F8 (1.10°) và size drift track 3 từ F10 (+25%). Hai phạm vi này cần Rework với nguyên nhân lần lượt `SNS` và `LBL`.
- **Sequence 02:** 0 cờ trên 10 track; median residual theo track 1.4–4.6 px. Chưa có lượt CVAT ghi nhận nên giữ Hold cho tới khi kiểm mẫu.
- **Sequence 03:** 4 cờ chưa xác nhận: `moving_only` cam05 F0–9 (9.7 px), `yaw_flip` track 2 F6–9, và hai `implied_speed` khoảng 84 m/s ở track 4/6 F11–12. Hai cờ tốc độ có thể là cùng một lần đổi ID; không đếm thành hai sự cố đã xác nhận.
- **Sequence 04:** Bộ kiểm tra chạy lại sinh 2 cờ, khớp với kết quả branch `duc`: `size_plausible` track 5 F0–19 (L=9.50 m) và `no_support` track 90 F4–11 (<10 điểm). Đối chiếu độc lập `labels.json` cho thấy track 5 dài 9.50 m ở cả 20 frame; đếm lại point cloud cho track 90 được 0 điểm trong cả 8 frame F4–11. Track 90 không có residual hình chiếu; hai cờ chưa xác nhận trực quan trên CVAT nên chưa gán nguyên nhân gốc.
- **Sequence 05:** Chưa có gói holdout trong workspace và chưa có `flags_holdout.csv`; giữ Hold, không dự đoán kết quả.

## Quyết định theo đơn vị nhỏ nhất

| Sequence | Camera / track / đoạn | Quyết định | Bằng chứng số | Nguyên nhân | Điều kiện / ghi chú |
|---|---|---|---|---|---|
| 01 | cam01, track 3, F10–19 | Rework | chiều dài 4.35 → 5.44 m (+25%); P1 xác nhận hộp dài thừa tại F10 | LBL | Sửa chiều dài theo thân xe/LiDAR; kiểm lại độ ôm và chạy lại luật. |
| 01 | cam03, F8–19 | Rework | calibration đổi 0.90° tại F8; cờ 1.10°; sai số trung vị thử 19.00 → 2.53 px trên 85 cặp khi dùng extrinsic F7 | SNS | Rà calibration; kiểm F7/F8/F19, yêu cầu dưới 0.5° trong ít nhất 3 frame. |
| 01 | cam05 | Hold | không có cờ camera riêng; track 3 là cuboid dùng chung và cần sửa | — | Kiểm lại hình chiếu sau khi sửa track 3 rồi mới nâng lên Release. |
| 02 | cam01 | Hold | 0 cờ; residual nhóm đỗ/chạy 1.70/2.31 px | — | Chưa có lượt CVAT; kiểm mẫu và xác nhận trước khi Release. |
| 02 | cam03 | Hold | 0 cờ; residual nhóm đỗ/chạy 1.60/3.06 px | — | Chưa có lượt CVAT; kiểm mẫu và xác nhận trước khi Release. |
| 02 | cam05 | Hold | 0 cờ; residual nhóm đỗ/chạy 2.07/2.50 px | — | Chưa có lượt CVAT; kiểm mẫu và xác nhận trước khi Release. |
| 03 | cam01 | Hold | track 2 có yaw jump 180°; track 4/6 có bước dịch tâm ~84 m/s | — | Kiểm F6–9 và F11–12; xác định đổi ID hay lỗi nhãn trước khi gán LBL/PRC. |
| 03 | cam03 | Hold | cùng các cờ nhãn/ID chưa gắn camera; chưa có lượt xem | — | Kiểm hình chiếu các track bị cờ, không nhân đôi sự cố giữa camera. |
| 03 | cam05 | Hold | xe đỗ 1.93 px, xe chạy 12.48 px ở F0–9; cờ `moving_only` báo chênh 9.7 px | — | Kiểm hướng lệch và khả năng ghép nhầm; chỉ gán SNS/PRC sau xác nhận. |
| 04 | cam01 | Hold | track 5 dài 9.50 m; track 90 dưới 10 điểm trong F4–11 | — | Kiểm track 5 trên ảnh; kiểm point cloud track 90 và ghi camera/frame quan sát. |
| 04 | cam03 | Hold | hai cờ seq04 chưa được xem; track 90 thiếu residual camera | — | Chọn camera thấy track rõ; xác nhận trước khi quyết định Rework/Release. |
| 04 | cam05 | Hold | hai cờ seq04 chưa được xem; track 90 thiếu residual camera | — | Chọn camera thấy track rõ; xác nhận trước khi quyết định Rework/Release. |
| 05 | cam01 | Hold | chưa có dữ liệu hoặc flags | — | Chỉ chạy một lần sau khi tag `lock-d27` và coach phát gói. |
| 05 | cam03 | Hold | chưa có dữ liệu hoặc flags | — | Chỉ chạy một lần sau khi tag `lock-d27` và coach phát gói. |
| 05 | cam05 | Hold | chưa có dữ liệu hoặc flags | — | Chỉ chạy một lần sau khi tag `lock-d27` và coach phát gói. |

## Trạng thái QC và việc còn lại

- Ma trận `qc6.csv` có đủ 15 cặp sequence × camera.
- Tổng 8 cờ tự động trên sequence 01–04; 2/2 cờ sequence 01 đã xác nhận đúng, 6 cờ ở sequence 03–04 còn chờ CVAT. Với seq04, kết quả kiểm tra dữ liệu số ủng hộ cả hai cờ nhưng `checked/correct` vẫn để trống cho tới khi CVAT được xem. Precision của sequence 04 hiện **chưa xác định** (0 đã xem), không ghi là 0%.
- Branch `LuuNam` ghi 5 ảnh CVAT đã xem nhưng `audit_log.csv` của branch đó mới có header. Thủy cần nhập 5 lượt này vào log chung và đối chiếu tổng lượt trước khi nộp.
- Không có kết quả holdout nên các dòng sequence 05 cố ý để Hold.
