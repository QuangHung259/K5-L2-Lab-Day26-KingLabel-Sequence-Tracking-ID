# Báo cáo cá nhân — Nguyễn Công Bảo Long

## 1. Thông tin thành viên

- Họ tên: Nguyễn Công Bảo Long
- MSSV: 2A202603297
- Email: katsu0139@gmail.com
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3 (gối frame 3 với Ngọc)
- Vai trò trong nhóm: Trưởng nhóm — quản lý repo, giữ `TEAM.md`, ghép tệp Phase 1 & Phase 2 (`tools/ghep.py`), kiểm tra hợp lệ (`tools/kiem_tra.py --so-nguoi 5`), nộp form Phase 1, kiểm chéo khúc 3–7 của Ngọc

## 2. Phần việc phụ trách

- Khởi tạo khung repo nhóm từ thư mục `mau/` (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`), cập nhật `TEAM.md` cho nhóm 5 người với đầy đủ MSSV, vai trò và phân khúc frame gối nhau (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`).
- Gán cuboid Phase 1 và nối Track, cấp `gid` đầu tiên (từ `1` đến `13`) ở Phase 2 cho khúc frame 0–3 (gối frame 3 với Nguyễn Thị Ngọc — STT 2), lưu đủ bản gốc cá nhân tại `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json` và bản nộp tại `nop_bai/p1/1.json`, `nop_bai/p2/1.json`.
- Kiểm chéo khúc 3–7 của Ngọc, đối chiếu frame gối 3, chạy `tools/ghep.py` để tạo `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`, chạy `tools/kiem_tra.py --so-nguoi 5` trước khi chốt commit `Phase 1` và nộp cuối.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán độc lập frame 0 và 12 trên CVAT ở chế độ `Shape`; canh thời gian thảo luận để cả nhóm chốt xong các quy ước trong `QUYET_DINH.md` đúng phút 40 (ngưỡng 40 m, tối thiểu 10 điểm LiDAR, chỉ gán vật trong tầm camera trước, tách riêng từng người trong nhóm đi bộ, không gán cây đường phố và xe đạp dựng không người). Sau khi chốt, xóa các khối ở frame 12 và giữ lại frame 0 thuộc khúc 0–3.
- **Phase 1 (cuboid):** Hoàn thành **49 cuboid** ở chế độ `Shape` (để trống `gid`) trên khúc frame 0–3 (frame 0: 12, frame 1: 12, frame 2: 12, frame 3: 13), gồm **8 `Car`**, **1 `Van`** (xuất hiện trong ngưỡng ≤ 40 m từ frame 3, đánh dấu `uncertain = có`), **4 `Cyclist`** và **36 `Pedestrian`**. Bản gốc `nop_bai/p1/goc/1.json` được giữ nguyên vẹn và khớp với `nop_bai/p1/1.json`.
- **Kiểm chéo & ghép Phase 1:** Kiểm tra khúc 3–7 của Ngọc và đối chiếu frame gối 3 (khớp 100%, 0 sai khác giữa `1.json` và `2.json`); Giáp kiểm chéo khúc 0–3 xác nhận khớp guideline (`KIEM_CHEO.md`). Chạy `tools/ghep.py` ghép đủ 5 tệp tạo `nop_bai/p1/nhom.json` gồm **286 cuboid** (19 sai khác trong `khac_biet_p1.csv` đều ở frame 7 và 11, frame 3 và 16 đạt 0 sai khác), kiểm tra `tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt **0 lỗi, 0 cảnh báo**, chốt commit `Phase 1` (`93c167c`).
- **Phase 2 (tracking & `gid`):** Gộp thành **12 Track** (`gid` `1–12` xuyên suốt frame 0–3) và **1 Shape đơn** tại frame 3 (`Van`, `gid 13` vì chỉ xuất hiện ở đúng 1 frame trong khúc 0–3), gửi ngay danh sách `gid` tại frame 3 cho Ngọc để nối tiếp và gửi Hưng cập nhật `SO_ID.csv`. Kiểm tra đối chiếu tại frame gối 3 giữa `nop_bai/p2/1.json` và `nop_bai/p2/2.json` khớp 100% (`gid`, lớp, tọa độ). Chạy `tools/ghep.py --track` ghép đủ 5 tệp tạo `nop_bai/p2/nhom.json` gồm **21 Track** với **0 chỗ lệch** trong `khac_biet_p2.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm & hồ sơ: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `TEAM.md`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Hoàn thành đúng vai trò trưởng nhóm và khúc 0–3 ở cả hai phase: khung repo và `TEAM.md` được dựng sớm giúp 5 thành viên phối hợp không xung đột; frame gối 3 giữa Long và Ngọc khớp 100% ở cả Phase 1 và Phase 2; bản ghép cuối Phase 2 đạt 21 Track với 0 sai khác trên toàn bộ 25 frame. Tuy nhiên, việc chốt bản ghép Phase 1 bị chậm do phải chờ đủ 5 tệp cá nhân và ở Phase 1 vẫn còn 19 sai khác tại frame 7 và 11 chưa kịp xử lý trước khi đóng Phase 1. Bài học rút ra là trưởng nhóm cần đôn đốc tiến độ sớm hơn từ mốc phút 90, chạy thử `tools/ghep.py` ngay khi có các cặp khúc kề nhau để phát hiện lệch kích thước sớm và chốt dứt điểm các ca khó ngay trong buổi hiệu chỉnh.
