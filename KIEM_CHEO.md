# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Bình → Giáp | 16 | Các cuboid ở frame gối 4–5 | Đối chiếu theo logic `tools/ghep.py`: không phát hiện lệch lớp, kích thước hoặc hướng tại frame 16. Chưa đối chiếu trực quan cuboid Phase 1 với point cloud. | Không có sửa đổi từ kết quả máy |
| 2 | Bình → Giáp | 16–24 | Track khúc 16–24 và frame gối 16 | Đối chiếu tự động: 13 Track có `gid` trong sổ ID, kích thước giữ nguyên giữa các keyframe; có thêm Shape một frame `gid 16` tại frame 16. Rà tổng quan camera và chồng khối trên point cloud từ góc nhìn top-down, chưa kiểm tra đủ chiều cao/góc nhìn trong CVAT. | Không thấy sai khác tự động tại frame gối; chưa xác nhận QC 3D đầy đủ |
| 2 | Bình → Giáp | 19–24 | `gid 10`, `20`, `21` | Đếm điểm trong khối từ point cloud thấy một số keyframe dưới 10 điểm (ví dụ `gid 10` frame 20: 0; `gid 20` frame 18–20: 8/7/9; `gid 21` frame 18–24: 5–9). Đây là cảnh báo để rà lại vị trí/kích thước/occlusion trong CVAT, chưa kết luận nhãn sai. | Chưa sửa; cần chủ khúc xác nhận |
| 2 | Bình → Hưng/Giáp | 11–17 | `gid 15` ở đoạn nối | Hưng đặt Outside tại frame 11; Bình không có Track `gid 15` trong 11–16; Giáp có lại từ frame 17. Đếm sơ bộ theo khối lân cận cho thấy số điểm thấp ở frame 11–16 và 10 điểm tại frame 17, có thể phù hợp ngưỡng gán; cần xác nhận đây là cùng vật khi vật xuất hiện lại. | Chưa kết luận; cần nhóm xác nhận ID xuyên đoạn |
