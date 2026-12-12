# Báo cáo cá nhân — Phan Đình Giáp - 2A202603252

## 1. Thông tin thành viên

- Họ tên: Phan Đình Giáp
- MSSV: 2A202603252
- Email: vug10032004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 5
- Khúc phụ trách (frame): 16–24 (gối frame 16 với Bình)
- Vai trò trong nhóm: Kiểm hướng, kích thước và viết báo cáo

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 và gán Track + `gid` Phase 2 cho toàn bộ khúc frame 16–24, đây là khúc dài nhất của nhóm (9 frame).
- Rà lệch kích thước và hướng tại các frame gối và trong `khac_biet*.csv`.
- Tổng hợp `report/team/group_report.md`.
- Kiểm chéo khúc 0–3 của Long (xem mục 3).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tôi gán độc lập frame 0 và 12, đặt cạnh bài của các bạn để so số vật, lớp, kích thước và hướng, rồi cùng chốt các ca khó vào `QUYET_DINH.md` (xe buýt, cụm cây, xe đạp dựng, nhóm đi bộ, ngưỡng 40 m, độ cao đáy khối).
- **Phase 1 (cuboid):** 90 cuboid trong frame 16–24: 64 Pedestrian, 18 Car, 8 Van, không có Cyclist hay Truck. Phần lớn khối là người đi bộ. Có 21 khối đặt `occlusion = 2`, 15 khối `occlusion = 1`, 54 khối `occlusion = 0`; 10 khối `truncated = có`. Bản gốc `goc/5.json` và bản nộp `5.json` giống hệt nhau, nghĩa là chưa sửa gì sau kiểm chéo.
- **Kiểm chéo & sửa lỗi:** Frame gối 16 giữa tôi và Bình không có dòng bất đồng nào trong `khac_biet_p1.csv` khi chạy `tools/ghep.py` thử với đủ 5 tệp. Các chỗ nối còn lệch nằm ở frame 7 (Ngọc–Hưng) và frame 11 (Hưng–Bình), không phải khúc của tôi. Khi kiểm chéo khúc 0–3 của Long (49 khối: 36 Pedestrian, 8 Car, 4 Cyclist, 1 Van), tôi đối chiếu kích thước và lớp với `GUIDELINE.md`: Pedestrian đều 0,6 × 0,6 m, Car 3,9 × 1,75–1,89 m, Cyclist 1,8 × 0,7 m, Van 4,8 × 2,0 m, không có khối sai lớp hay kích thước bất thường. Frame gối 3 khớp với khúc của Ngọc, không có dòng bất đồng nào. Long đặt `uncertain = có` cho 3 khối (2 Pedestrian ở frame 0, 1 Van ở frame 3), phù hợp quy ước vật sát ngưỡng 40 m. Kết quả đã ghi vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** 13 Track và 1 khối lẻ trong khúc 16–24:
  - Nối tiếp `gid` có sẵn từ các khúc trước: `gid` 2 (Car, frame 16–20), 9, 10, 11, 12, 17 (Pedestrian), 13 (Van, 16–23), 14 (Car, 16–24).
  - `gid` 15 (Car, 17–24) đã xuất hiện ở frame 8–10 trong khúc của Hưng nhưng không có trong khúc của Bình, rồi xuất hiện lại ở khúc của tôi. Tôi giữ nguyên `gid` 15.
  - Cấp mới `gid` 18, 19, 20, 21 (4 Pedestrian xuất hiện từ frame 17–18). Bốn `gid` này đã được ghi vào `SO_ID.csv`.
  - Khối lẻ ở frame 16 mang `gid` 16 (`truncated = có`). Đây là frame gối với Bình, nơi Track `gid` 16 của Bình kết thúc.

- **Việc còn mở theo QC của Bình (`KIEM_CHEO.md`):** `gid` 18–21 có x ≈ 42–49 m, vượt ngưỡng 40 m, và `gid` 20–21 có keyframe dưới 10 điểm LiDAR; `gid` 10 có 7 điểm ở frame 19 và 0 ở frame 20. Tôi sẽ rà lại trên CVAT và quyết định giữ hay bỏ; chưa sửa trong bản nộp này.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác (nếu có): `report/team/group_report.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Khúc 16–24 của tôi có nhiều người đi bộ bị che (21 khối `occlusion = 2`), nên khó nhất là giữ đúng `gid` khi người đó bị che rồi lộ ra lại. `gid` 15 vắng mặt ở khúc của Bình rồi xuất hiện lại ở khúc của tôi, là ca dễ cấp nhầm ID mới nhất; tôi chọn giữ nguyên `gid` 15 và đối chiếu với `SO_ID.csv`. Bài học là phải đọc sổ ID trước khi nối Track, và kiểm Color by → Instance ở frame gối. Nếu làm lại, tôi sẽ chốt kích thước chuẩn cho Pedestrian ngay từ buổi hiệu chỉnh để giảm số dòng lệch kích thước ở các frame gối.
