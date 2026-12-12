# Báo cáo cá nhân — Phạm Võ Quang Hưng

## 1. Thông tin thành viên

- Họ tên: Phạm Võ Quang Hưng
- MSSV: 2A202603259
- Email: QuangHung259@users.noreply.github.com
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11 (gối frame 7 với Ngọc, frame 11 với Bình)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`), kiểm chéo khúc 11–16 của Bình

## 2. Phần việc phụ trách

- Gán cuboid ở Phase 1 và gộp Track, điền `gid` ở Phase 2 cho khúc frame 7–11 (5 frame; gối frame 7 với Ngọc và frame 11 với Bình), lưu đủ bản gốc cá nhân tại `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json` và bản nộp tại `nop_bai/p1/3.json`, `nop_bai/p2/3.json`.
- Giữ sổ ID (`SO_ID.csv`): thống nhất cách ghi cột `mo_ta` (màu sắc, hướng, vị trí), theo dõi việc cấp `gid` của toàn nhóm (tổng 21 `gid` xuyên suốt 25 frame), tránh cấp trùng số và phối hợp cập nhật `frame_dau`, `frame_cuoi`, `nguoi_cap`.
- Kiểm chéo khúc frame 11–16 của Bùi Quốc Bình (STT 4) và đối chiếu các vật tại frame gối 11.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán độc lập frame 0 và 12 trước khi so bài với cả nhóm; đếm số vật mỗi thành viên gán để chỉ ra các vật bị thiếu và thống nhất 8 quy ước (#2–#9) trong `QUYET_DINH.md` (cụm điểm cây bên đường, xe đạp dựng không người, tách riêng từng người trong nhóm đi bộ, ngưỡng 40 m và tối thiểu 10 điểm LiDAR, đặt đáy khối theo mặt đường/vỉa hè, chỉ gán vật trong tầm camera trước). Riêng quyết định #1 về xe buýt vẫn ghi là "đề xuất, chờ nhóm biểu quyết", nên trong Phase 1 tôi vẫn tạm gán 5 khối `Truck` cho xe buýt trên frame 7–11.
- **Phase 1 (cuboid):** Hoàn thành 70 cuboid trên khúc frame 7–11 (frame 7: 14, frame 8: 16, frame 9: 14, frame 10: 13, frame 11: 13), gồm 38 `Pedestrian`, 17 `Car`, 5 `Van`, 5 `Truck` và 5 `Cyclist`. Bản gốc `nop_bai/p1/goc/3.json` được giữ nguyên vẹn giống bản nộp `nop_bai/p1/3.json`.
- **Kiểm chéo & sửa lỗi:** Rà soát khúc 11–16 của Bình (63 cuboid Phase 1 và 12 Track Phase 2) cùng hai frame gối (frame 7 với Ngọc, frame 11 với Bình). Ở Phase 1 vẫn còn 19 sai khác tại hai đầu khúc của tôi: 11 sai khác với Ngọc ở frame gối 7 và 8 sai khác với Bình ở frame gối 11 (theo `KIEM_CHEO.md` gồm 1 khối lớp `Truck` tại khoảng `(37.8, 0.3)` chỉ có ở tệp Hưng và 7 cảnh báo lệch kích thước `Pedestrian` trên 15%). Đến Phase 2, đối chiếu tự động tại frame 11 theo `gid`, lớp, kích thước và hướng không phát hiện sai khác nào.
- **Phase 2 (tracking & `gid`):** Gộp thành 15 Track và 1 Shape đơn (tại frame 7 cho `Pedestrian` `gid 6` vì vật chỉ xuất hiện ở đúng 1 frame trong khúc 7–11), lưu tại `nop_bai/p2/3.json` và giữ bản gốc `nop_bai/p2/goc/3.json`:
  - Nối tiếp đầy đủ các `gid` đã có từ khúc trước (`gid` 1–3, 5–13).
  - Cấp mới 4 `gid` cho các vật bắt đầu xuất hiện từ frame 8: `gid 14` (`Car`, Mercedes đen đỗ trái thứ 3), `gid 15` (`Car`, hatchback tối đỗ trái xa), `gid 16` (`Pedestrian`, người áo trắng đi cùng chiều bên phải), `gid 17` (`Pedestrian`, người giữa trong nhóm đi ngược chiều bên phải), đồng thời tổng hợp danh sách để gửi Bình cập nhật và commit đủ 21 `gid` của cả nhóm vào `SO_ID.csv`.
  - Xử lý trạng thái `Occluded` (`gid 16` tại frame 9) và `Outside` (`gid 7` tại frame 10; `gid 5` và `gid 15` tại frame 11). Với ca khó `gid 15` bị gián đoạn ở khúc 11–16 do thiếu điểm LiDAR (Bình đếm được 7 điểm ở frame 11, 2 điểm ở frame 12 và 0 điểm ở frame 13–16, rồi đạt lại 10 điểm ở frame 17), sổ `SO_ID.csv` giúp nhóm đối chiếu và giữ nguyên cùng `gid 15` khi xe xuất hiện lại ở khúc 16–24 của Giáp.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Việc theo dõi sổ `SO_ID.csv` với mô tả rõ ràng về vị trí và hướng di chuyển giúp cả nhóm nối `gid` xuyên suốt 25 frame mà không bị trùng số, đặc biệt xử lý nhất quán được trường hợp `gid 15` bị thiếu điểm LiDAR ở đoạn giữa rồi hiện lại ở khúc sau và giúp Phase 2 khớp hoàn toàn tại frame gối 11. Tuy nhiên, ở Phase 1 vẫn còn 19 sai khác tại hai frame gối của khúc mình (11 sai khác với Ngọc ở frame 7 và 8 sai khác với Bình ở frame 11, chủ yếu là lệch kích thước `Pedestrian` trên 15% và khác biệt ở khối `Truck` cho xe buýt) chưa kịp đồng bộ xong trước khi ghép. Bài học rút ra là cần chốt dứt điểm quyết định #1 (xe buýt) và thống nhất chặt kích thước tham chiếu cho `Pedestrian` ngay sau bước hiệu chỉnh, đồng thời chạy `tools/ghep.py` đối chiếu frame gối sớm hơn để kịp sửa trong Phase 1.
