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
- **Phase 2:** Tệp `nop_bai/p2/4.json` có 12 Track, mỗi Track có `gid`; bản gốc được giữ trong `nop_bai/p2/goc/4.json`.
- **Rà khúc Giáp:** Đối chiếu tự động 13 Track của Giáp với sổ ID: các `gid` đều có trong sổ và kích thước giữ nguyên giữa các keyframe. Khúc này có thêm một Shape một frame tại frame 16, `gid 16`. Đã xem tổng quan point cloud từ góc top-down và ảnh camera; chưa xác nhận đầy đủ chiều cao, độ khít 3D và phép chiếu trong CVAT.
- **Điểm cần chủ khúc xác nhận:** Một số keyframe của `gid 10`, `20`, `21` có dưới 10 điểm nằm trong khối khi đếm trực tiếp trên point cloud; cần kiểm tra lại trong CVAT để phân biệt khối lệch/kích thước chưa khít với tình huống bị che. `gid 15` rời ở frame 11 và xuất hiện lại frame 17; số điểm thấp trong đoạn giữa có thể giải thích việc không gán, nhưng nhóm cần xác nhận cùng ID.

## 4. Bằng chứng

- Phase 1: `nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`
- Phase 2: `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`
- Biên bản QC: `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Đối chiếu tự động giúp phát hiện nhanh sai khác ở frame gối, kiểm tra `gid` và sự ổn định kích thước của Track. Đếm điểm trong từng khối còn giúp tìm keyframe cần rà kỹ, nhưng không đủ để tự kết luận nhãn sai. Cần xem point cloud trong CVAT ở đủ các hình chiếu và chủ khúc xác nhận các điểm đã nêu trước khi coi khúc 16–24 đã hoàn tất.
