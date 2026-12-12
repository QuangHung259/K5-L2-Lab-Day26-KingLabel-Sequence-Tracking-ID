# Báo cáo cá nhân — NguyenThiNgoc-2A202603236

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thị Ngọc
- MSSV: 2A202603236
- Email: -
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 3–7 (gối frame 3 với Long, frame 7 với Hưng)
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Gán cuboid và nối Track cho mọi vật trong khúc frame 3–7.
- Giữ guideline: chủ trì phần so khi hiệu chỉnh frame 0 và 12, chốt các ca khó và ghi vào `QUYET_DINH.md`.
- Kiểm chéo khúc 7–11 của Hưng.
- Phase 2: nhận `gid` của các vật ở frame 3 từ Long, gửi `gid` của các vật ở frame 7 cho Hưng; kiểm các vật bị che rồi hiện lại trên bản ghép `nhom_p2.zip` (Occluded `Q`, Outside `O`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** _(Ngọc tự ghi: số vật mỗi người gán, các điểm khác nhau đã chốt)_
- **Phase 1 (cuboid):** 62 cuboid ở chế độ Shape cho frame 3–7 (13 khối ở frame 3–4, 12 khối ở frame 5–7). Gồm 2 Car đỗ bên phải, 1 Van và 1 Cyclist đi ngược chiều, 9 Pedestrian (nhóm 5 người bên trái cách khoảng 12–14 m, 2 người bên phải, 2 người ở xa khoảng 34 m). Người đi bộ ở mép trái ảnh ra khỏi khung sau frame 4 nên chỉ gán ở frame 3–4. Trước khi xuất đã xóa 5 khối thừa lơ lửng ở frame 3. Ghi 9 ca khó vào `QUYET_DINH.md` (xe buýt, cây, xe đạp dựng, nhóm người đi sát nhau, vật sát ngưỡng 40 m, đáy khối, phạm vi camera…).
- **Kiểm chéo & sửa lỗi:** _(chưa thực hiện: chờ Hưng đẩy `nop_bai/p1/3.json`)_
- **Phase 2 (tracking & `gid`):** Nối 62 khối thành 13 Track trên task `P2`. Mỗi Track giữ nguyên lớp và kích thước theo keyframe đầu. Track người đi bộ rời khung được đặt Outside ở frame 5. _(Còn lại: điền `gid` theo `SO_ID.csv` sau khi nhận số ở frame 3 từ Long.)_
- **Công cụ AI:** Theo cho phép của Coach, có dùng AI (Claude) hỗ trợ xuất backup, dọn khối thừa và gợi ý nối Track (ghép theo lớp và vị trí dự đoán giữa hai frame liên tiếp). Kết quả được tự rà lại trên CVAT bằng **Color by → Instance**.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

_(Ngọc tự viết)_
