# Báo cáo cá nhân — Bùi Quốc Bình

## 1. Thông tin thành viên

- Họ tên: Bùi Quốc Bình
- MSSV: 2A202603260
- Email: binhbui8112004@gmail.com
- STT trong nhóm: 4
- Khúc phụ trách: Frame 11–16
- Vai trò: QC, giữ biên bản kiểm chéo

## 2. Phần việc phụ trách

Tôi phụ trách khúc frame 11–16 và kiểm chéo khúc frame 16–24 của Phan Đình Giáp. Các tệp kết quả STT 4 được lưu riêng trong thư mục Phase 1, Phase 2 và `goc/` để giữ bản gốc cá nhân.

## 3. Đóng góp cụ thể

- **Phase 1:** Tệp `nop_bai/p1/4.json` có 63 cuboid trên các frame 11–16. Bản trong `nop_bai/p1/goc/4.json` được giữ nguyên, giống byte với tệp kết quả đã cung cấp.
- **Kiểm chéo:** Dùng logic đối chiếu của `tools/ghep.py` tại frame gối 16; không phát hiện lệch lớp, kích thước hoặc hướng ở Phase 1, và không phát hiện khác `gid`, lớp, kích thước hoặc hướng ở Phase 2. Biên bản ở `KIEM_CHEO.md` ghi rõ giới hạn của lần kiểm tra.
- **Kiểm tra frame gối 11:** Đối chiếu Phase 1 giữa tệp Hưng (STT 3) và Bình (STT 4) báo 8 sai khác còn tồn tại trong dữ liệu hiện tại: một khối Truck chỉ có ở Hưng và 7 cảnh báo lệch kích thước Pedestrian. Phase 2 tại frame 11 không có sai khác tự động. Các sai khác Phase 1 cần hai chủ khúc kiểm tra và xử lý.
- **Phase 2:** Tệp `nop_bai/p2/4.json` có 12 Track, mỗi Track có `gid`; bản gốc được giữ trong `nop_bai/p2/goc/4.json`.
- **Rà khúc Giáp:** Đối chiếu tự động 13 Track của Giáp với sổ ID: các `gid` đều có trong sổ và kích thước giữ nguyên giữa các keyframe. Khúc này có thêm một Shape một frame tại frame 16, `gid 16`. Đã xem tổng quan point cloud từ góc top-down và ảnh camera; chưa xác nhận đầy đủ chiều cao, độ khít 3D và phép chiếu trong CVAT. Kiểm tra theo phạm vi guideline cho thấy `gid 18–19` ở x≈47–49 m và `gid 20–21` ở x≈42–43 m, vượt 40 m; `gid 20–21` còn có một số keyframe dưới 10 điểm trong khối. Đã ghi vào biên bản để Giáp rà và quyết định sửa.
- **Điểm cần chủ khúc xác nhận:** Một số keyframe của `gid 10`, `14`, `20`, `21` có dưới 10 điểm nằm trong khối khi đếm trực tiếp trên point cloud; cần kiểm tra lại trong CVAT để phân biệt khối lệch/kích thước chưa khít với tình huống bị che. Báo cáo nhóm trên nhánh Giáp ghi quyết định giữ `gid 15` xuyên qua đoạn vắng.

## 4. Bằng chứng

- Phase 1: `nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`
- Phase 2: `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`
- Biên bản QC: `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Đối chiếu tự động giúp phát hiện nhanh sai khác ở frame gối, kiểm tra `gid` và sự ổn định kích thước của Track. Đếm điểm trong từng khối và kiểm tra phạm vi còn giúp tìm keyframe cần rà kỹ, nhưng không đủ để tự kết luận nhãn sai. Cần chủ khúc xác nhận các điểm đã nêu và kiểm tra trong CVAT ở đủ các hình chiếu trước khi coi khúc 16–24 đã hoàn tất.
