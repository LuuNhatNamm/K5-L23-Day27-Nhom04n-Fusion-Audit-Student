# Quyết định bàn giao · Day 27 · Nhánh Quang

> Bản tổng hợp hiện tại từ các branch `LuuNam`, `duc`, `thuy` và kết quả chạy lại `sequence_04` trên branch `quang`. Các dòng Hold là trạng thái thận trọng khi chưa đủ bằng chứng; không phải kết luận dữ liệu chắc chắn có lỗi.

## Tóm tắt bằng chứng

- **Sequence 01:** P1 xác nhận 2/2 cờ trên CVAT: calibration cam03 từ F8 (1.10°) và size drift track 3 từ F10 (+25%). Hai phạm vi này cần Rework với nguyên nhân lần lượt `SNS` và `LBL`.
- **Sequence 02:** 0 cờ trên 10 track; median residual theo track 1.4–4.6 px. Chưa có lượt CVAT ghi nhận nên giữ Hold cho tới khi kiểm mẫu.
- **Sequence 03:** Theo tổng hợp nhánh `LuuNam`, cả 4/4 cờ được xác nhận: `moving_only` cam05 F0–9 (chênh chạy–đỗ trung vị 9.67 px), `yaw_flip` track 2 F6–9 và hai `implied_speed` tracks 4/6 F11–12 (84.46/84.44 m/s). Hai cờ tốc độ cùng chỉ một lần đổi ID ở F12; tính riêng khi đánh giá luật nhưng là một sự cố sửa nhãn.
- **Sequence 04:** Có 2 cờ: `size_plausible` track 5 F0–19 (L=9.50 m) và `no_support` track 90 F4–11 (0 điểm trong 8/8 frame). Theo xác nhận của P4 và tổng hợp nhánh `LuuNam`, cả hai đã được xem trực tiếp trên CVAT tại cam01 và đúng. Track 5 có residual trung vị 8.5 px; track 90 không có residual camera. Giữ Hold đến khi chốt nguyên nhân gốc và cách sửa.
- **Sequence 05:** Nhánh `duc` có `flags_holdout.csv` gồm 3 cờ sau mốc khóa: `calib_step` cam01 F12–19 (0.75°), `implied_speed` track 3 F14–15 (95 m/s) và track 8 F14–15 (91 m/s). Nhánh `LuuNam` đề xuất ba dòng QC theo camera; các cờ vẫn chưa được kiểm tra (`checked`/`correct` trống), nên giữ Hold và không tính precision.

## Quyết định theo đơn vị nhỏ nhất

| Sequence | Camera / track / đoạn | Quyết định | Bằng chứng số | Nguyên nhân | Điều kiện / ghi chú |
|---|---|---|---|---|---|
| 01 | cam01, track 3, F10–19 | Rework | chiều dài 4.35 → 5.44 m (+25%); P1 xác nhận hộp dài thừa tại F10 | LBL | Sửa chiều dài theo thân xe/LiDAR; kiểm lại độ ôm và chạy lại luật. |
| 01 | cam03, F8–19 | Rework | calibration đổi 0.90° tại F8; cờ 1.10°; sai số trung vị thử 19.00 → 2.53 px trên 85 cặp khi dùng extrinsic F7 | SNS | Rà calibration; kiểm F7/F8/F19, yêu cầu dưới 0.5° trong ít nhất 3 frame. |
| 01 | cam05 | Hold | không có cờ camera riêng; track 3 là cuboid dùng chung và cần sửa | — | Kiểm lại hình chiếu sau khi sửa track 3 rồi mới nâng lên Release. |
| 02 | cam01 | Hold | 0 cờ; residual nhóm đỗ/chạy 1.70/2.31 px | — | Chưa có lượt CVAT; kiểm mẫu và xác nhận trước khi Release. |
| 02 | cam03 | Hold | 0 cờ; residual nhóm đỗ/chạy 1.60/3.06 px | — | Chưa có lượt CVAT; kiểm mẫu và xác nhận trước khi Release. |
| 02 | cam05 | Hold | 0 cờ; residual nhóm đỗ/chạy 2.07/2.50 px | — | Chưa có lượt CVAT; kiểm mẫu và xác nhận trước khi Release. |
| 03 | cam01 | Hold | xác nhận yaw_flip track 2; tracks 4/6 nhảy 8.45/8.44 m trong 0.1 s; ghép chéo lệch 0.099/0.061 m | LBL | Chốt hướng đúng của track 2; sửa liên kết ID 4/6 từ F12. Hai cờ tốc độ là một sự cố đổi ID. |
| 03 | cam03 | Hold | không có cờ riêng cho cam03; dùng làm góc đối chiếu cho nhãn 3D dùng chung | — | Kiểm hình chiếu sau khi sửa nhãn; không đếm lại cờ tracks 2/4/6. |
| 03 | cam05 | Hold | `moving_only` xác nhận; F0–9 chênh chạy–đỗ trung vị 9.67 px, vượt ngưỡng 6 px ở 10/10 frame | — | Đối chiếu timestamp và phép ghép detection trước khi chốt SNS hay PRC. |
| 04 | cam01 | Hold | P4 xác nhận trực tiếp trên CVAT 2/2 cờ đúng; track 5 dài 9.50 m, track 90 có 0 điểm F4–11 | — | Chốt nguyên nhân và hành động sửa track 5; đánh giá che khuất/nhãn ma trước khi xử lý track 90. |
| 04 | cam03 | Hold | không có xác nhận cờ riêng; track 90 thiếu residual camera | — | Dùng làm góc đối chiếu nếu cần, không nhân đôi hai cờ đã xác nhận ở cam01. |
| 04 | cam05 | Hold | không có xác nhận cờ riêng; vùng chiếu track 90 bị che một phần theo audit P3 | — | Kiểm tra che khuất trước khi kết luận về track 90. |
| 05 | cam01 | Hold | `calib_step` F12–19 = 0.75°; chưa xem trực quan | — | So xe đỗ/chạy ở F11, F12, F19; phân biệt ngoại chuẩn với đồng bộ trước khi gán SNS/PRC. |
| 05 | cam03 | Hold | không có cờ riêng; hai cờ tốc độ track 3/8 chưa xác nhận | — | Đối chiếu hai xe ở F14–15, xác minh ID và tâm hộp liên tục. |
| 05 | cam05 | Hold | không có cờ riêng; hai cờ tốc độ track 3/8 chưa xác nhận | — | Dùng góc nhìn thay thế nếu cam03 bị che; xác minh nhãn 3D/hình chiếu trước khi quyết định. |

## Trạng thái QC và việc còn lại

- Ma trận `qc6.csv` có đủ 15 cặp sequence × camera.
- Theo tổng hợp nhánh `LuuNam`, sequence 01–04 có 8/8 cờ đúng; sequence 05 có thêm 3 cờ holdout chưa xác nhận. Trong `qc6.csv`, các cờ nhãn dùng chung của sequence 03 được quy về cam01 theo lượt kiểm tra chính; `moving_only` thuộc cam05. Không đếm lặp cờ nhãn ở cam03.
- Seq04 có 2/2 cờ đã xác nhận trực tiếp trên CVAT theo P4; QC6 ghi 2 đúng, 0 sai ở cam01. Quyết định vẫn Hold vì chưa chốt hành động sửa và nguyên nhân gốc.
- Nhánh `LuuNam` báo audit tổng hợp có 14 lượt, nhưng cần bảo đảm các dòng đó đã được đưa vào `ket-qua/audit_log.csv` của nhánh Quang trước khi nộp. Báo cáo nhánh cũng ghi nhận ảnh seq03/04 đã được dùng với AI, trái với giới hạn dữ liệu của lab; báo coach để xác định cách xử lý bằng chứng này.
- Ba cờ seq05 được chạy sau khóa ngưỡng theo kết quả trên nhánh `duc`; chưa có lượt xem trong audit. Giữ Hold, không gán đúng/sai hoặc nguyên nhân gốc cho đến khi kiểm tra.
