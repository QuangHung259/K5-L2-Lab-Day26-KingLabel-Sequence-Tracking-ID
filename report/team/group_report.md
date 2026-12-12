# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: KingLabel
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Tóm tắt kết quả buổi hiệu chỉnh frame 0 và frame 12 (số điểm bất đồng ban đầu, các quy ước nhóm đã chốt trong `QUYET_DINH.md`).

`QUYET_DINH.md` hiện có 9 quyết định (do Ngọc ghi), gồm: không gán xe buýt vì ngoài 5 lớp; cụm điểm cao rải rác là cây, không gán; xe đạp dựng không người không gán; nhóm đi bộ gán từng người một khối Pedestrian; vật sát ngưỡng 40 m vẫn gán và đặt `uncertain = có`; không gán khi dưới 10 điểm LiDAR hoặc quá 40 m; đáy khối đặt theo mặt đường hoặc vỉa hè; chỉ gán vật trong tầm camera trước (khoảng ±40°). Quyết định số 1 (xe buýt) vẫn ghi là "đề xuất, chờ nhóm biểu quyết".

Sau buổi hiệu chỉnh, cả nhóm thống nhất số vật và tên lớp ở frame 0 và 12 trước khi tách ra làm Phase 1.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 19 (thử ghép đủ 5 tệp, chưa sửa) | Chưa xử lý xong: theo `KIEM_CHEO.md`, frame 11 còn 8 sai khác (1 Truck, 7 Pedestrian lệch kích thước) chờ Hưng và Bình đối chiếu | Kích thước lệch quá 15% (15/19 dòng, chủ yếu Pedestrian), chỉ một người gán (4/19) |
| Phase 2 (`khac_biet_p2.csv`) | Chưa ghép `--track` (thiếu `nop_bai/p2/nhom.json`); đối chiếu tự động của Bình không thấy sai khác `gid` tại frame 11 và 16 | Chưa ghép chính thức | Thiếu hoặc khác `gid` tại frame gối |

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. Frame 3–7, xe buýt trắng-đỏ cách ~26–28 m: không thuộc 5 lớp. Có ý kiến gán Truck với `uncertain = có`, có ý kiến không gán vì lớp Truck chỉ gồm xe tải và đầu kéo. Nhóm theo guideline, không gán (quyết định #1 trong `QUYET_DINH.md`); xe buýt ở frame 3–7 nên không gán để tránh sai lớp.
2. `gid` 15 (Car): có ở frame 8–10 (khúc Hưng), vắng ở khúc Bình (11–16), xuất hiện lại từ frame 17 (khúc Giáp). Có thể cấp ID mới cho xe hiện lại, hoặc giữ ID cũ. Nhóm giữ `gid` 15 vì là cùng một xe (Bình ghi nhận ở `KIEM_CHEO.md` đoạn vắng 11–16 có thể do xe ở ~40 m và ít điểm LiDAR), để không tách một xe thành hai ID.
3. Frame 16–24, nhóm người đi bộ bị che nhiều (21 khối `occlusion = 2`, 4 `gid` mới 18–21 xuất hiện từ frame 17–18): cụm điểm dính nhau, khó tách từng người. Nhóm theo quyết định #4: mỗi người một khối Pedestrian, người bị che đặt `occlusion` tương ứng và giữ `gid` riêng.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

15/19 dòng bất đồng Phase 1 là lệch kích thước quá 15% ở Pedestrian tại frame 7 và 11, nên có thể thêm quy ước kích thước chuẩn cho Pedestrian vào `GUIDELINE.md`.
