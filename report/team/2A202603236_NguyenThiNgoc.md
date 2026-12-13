# Báo cáo cá nhân — NguyenThiNgoc-2A202603236

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thị Ngọc
- MSSV: 2A202603236
- Email: -
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 3–7 (gối frame 3 với Long, frame 7 với Hưng)
- Vai trò trong nhóm: Giữ guideline, kiểm chéo khúc 7–11 của Hưng

## 2. Phần việc phụ trách

- Gán cuboid ở Phase 1 và gộp Track, điền `gid` ở Phase 2 cho khúc frame 3–7; lưu bản gốc tại `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json` và bản nộp tại `nop_bai/p1/2.json`, `nop_bai/p2/2.json`.
- Giữ guideline: ghi các ca khó và cách chốt vào `QUYET_DINH.md`, đối chiếu từng khối với `GUIDELINE.md`.
- Kiểm chéo khúc 7–11 của Hưng (STT 3) tại frame gối 7, ghi kết quả vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Ghi các quy ước nhóm chốt sau buổi so frame 0 và 12 vào `QUYET_DINH.md` (9 mục): không gán xe buýt (#1, còn chờ nhóm biểu quyết); cụm điểm cao giữa dãy xe đỗ là cây, không gán (#2); xe đạp dựng không người không gán (#3); nhóm đi bộ sát nhau gán mỗi người một khối (#4, #7); vật sát ngưỡng 40 m vẫn gán và đặt `uncertain = có` (#5); không gán khi dưới 10 điểm LiDAR hoặc quá 40 m (#6); đáy khối đặt theo mặt đường/vỉa hè (#8); chỉ gán vật trong tầm camera trước (#9).
- **Phase 1 (cuboid):** 62 cuboid chế độ Shape cho frame 3–7 (13 khối ở frame 3–4, 12 khối ở frame 5–7), `gid` để trống:
  - 2 `Car` đỗ bên trái (một xe đuôi quay về xe ghi hình, một xe đầu quay về xe ghi hình);
  - 1 `Van` xanh đi ngược chiều, ở frame 3 cách ~39,5 m nên đặt `uncertain = có` theo quyết định #5;
  - 1 `Cyclist` đi ngược chiều làn trái;
  - 9 `Pedestrian`: nhóm 5 người đi cùng chiều bên phải (người ngoài cùng ra khỏi khung ảnh sau frame 4, frame 3 đặt `truncated = có`), 2 người trên vỉa hè trái sau dãy xe đỗ (`occlusion = 1`), 2 người đi ngược chiều ở xa bên phải (~34–35 m).
- **Kiểm chéo & sửa lỗi (khúc 7–11 của Hưng):** Đối chiếu bản gốc `nop_bai/p1/goc/3.json` và `nop_bai/p2/goc/3.json` với khúc của tôi tại frame gối 7 (cùng tiêu chí với `tools/ghep.py`):
  - Phase 1: 11 sai khác. 1 khối `Truck` cho xe buýt ở cả frame 7–11, trái với quyết định #1 đang áp dụng tạm; 7 khối `Pedestrian` lệch kích thước quá 15%; 1 `Car` ở xa (x ≈ 40 m) và 1 `Pedestrian` (x ≈ 34 m) chỉ Hưng gán; 1 `Pedestrian` (x ≈ 14,1, y ≈ −7,4) chỉ tôi gán. Đã ghi vào `KIEM_CHEO.md`; `nop_bai/p1/` đã khoá sau mốc `Phase 1` nên không sửa tệp.
  - Phase 2: 0 sai khác tại frame 7 (cùng `gid`, lớp, kích thước, hướng); bản Phase 2 của Hưng không còn khối `Truck`.
- **Phase 2 (tracking & `gid`):** 13 Track trên khúc 3–7, lưu tại `nop_bai/p2/2.json` (bản gốc `nop_bai/p2/goc/2.json`):
  - Nhận đủ 13 `gid` (1–13) từ Long tại frame 3, không cấp số mới vì mọi vật trong khúc đều đã có mặt ở frame 3; chuyển tiếp các `gid` này cho Hưng tại frame 7.
  - Mỗi Track giữ nguyên lớp và kích thước; `gid 4` (người ngoài cùng nhóm 5 người) đặt Outside ở frame 5 khi rời khung ảnh.
  - Ghép thử cả 5 tệp bằng `tools/ghep.py --track`: không có sai khác `gid` tại frame gối 3 và 7.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv` (`gid` 1–13 trong khúc 3–7), `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Khúc 3–7 của tôi khớp hoàn toàn với Long ở frame 3 và với cả nhóm ở Phase 2. Tuy nhiên frame gối 7 với Hưng còn 11 sai khác ở Phase 1, phần lớn đến từ hai việc tôi giữ guideline nhưng chưa chốt dứt điểm: quyết định #1 về xe buýt vẫn chỉ là "đề xuất", nên Hưng tạm gán `Truck`; và nhóm chưa có kích thước chuẩn cho `Pedestrian`, nên các khối người lệch trên 15%. Bài học: người giữ guideline cần chốt và thông báo các ca khó ngay sau buổi hiệu chỉnh, kèm kích thước tham chiếu cụ thể, và chạy `tools/ghep.py` đối chiếu frame gối sớm (trước mốc `Phase 1`) để còn thời gian sửa.
