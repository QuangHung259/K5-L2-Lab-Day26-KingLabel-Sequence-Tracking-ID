# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 3–7, xe buýt trắng-đỏ chạy phía trước (cách ~26–28 m) | Xe buýt không có trong 5 lớp, có gán Truck không? | **Đề xuất, chờ nhóm biểu quyết:** không gán, vì lớp Truck trong guideline chỉ gồm "xe tải, đầu kéo". Nếu nhóm chọn gán thì dùng Truck với `uncertain = có`, áp dụng cho cả chuỗi. | Ngọc |
| 2 | Frame 3–7, các cụm điểm xen giữa xe đỗ bên trái (x ≈ 11, 19,7, 27) | Cụm điểm cao, rải rác, cỡ một chiếc xe: là xe hay cây? | Là cây đường phố (điểm nằm cao, không có dạng chữ L của thân xe, ảnh camera thấy thân cây), không gán. | Ngọc |
| 3 | Frame 3–7, xe đạp dựng cạnh gốc cây bên phải | Xe đạp không có người ngồi có gán Cyclist không? | Không gán, theo guideline (xe đạp dựng không người). | Ngọc |
| 4 | Frame 3–7, nhóm 5 người đi hàng ngang bên phải | Các cụm điểm dính nhau, gán một khối hay từng người? | Mỗi người một khối Pedestrian (0,6 × 0,6 m). Người bị ra khỏi khung ảnh thì bỏ khối từ frame đó; người bị cắt ở mép ảnh đặt `truncated = có`. | Ngọc |
| 5 | Frame 3, van xanh đi ngược chiều (cách ~39,6 m) | Vật sát ngưỡng 40 m có gán không? | Gán, đo khoảng cách theo tâm khối; đặt `uncertain = có` ở frame còn sát ngưỡng. | Ngọc |
| 6 | Xe đỗ ở xa (x ≥ 28 m); người ở nền xa sau nhóm đi bộ | Thấy trong ảnh nhưng LiDAR chỉ có vài điểm hoặc cách quá 40 m, có gán không? | Không gán khi dưới 10 điểm LiDAR hoặc cách quá 40 m, theo guideline. | Ngọc |
| 7 | Frame 3–7, 2 người đi cùng chiều trên vỉa hè trái (giữa dãy xe đỗ và hàng rào) | Cụm điểm dính nhau, chân bị xe đỗ che: gán thế nào? | Mỗi người một khối Pedestrian, `occlusion = 1`. Đáy đặt trên mặt vỉa hè, không theo điểm thấp nhất của cụm, vì chân bị xe che. | Ngọc |
| 8 | Mọi khúc, độ cao đáy khối | Cạnh xe đỗ, hàng rào, vật ở xa: điểm thấp nhất không phải mặt đất | Đáy khối đặt theo mặt đường hoặc vỉa hè quanh vật, soi ở hình chiếu Side/Front; không để khối lơ lửng. | Ngọc |
| 9 | Mọi khúc, vật phía sau và hai bên hông xe ghi hình | Point cloud có vật ở mọi phía (360°), có gán hết không? | Chỉ gán vật nằm trong tầm camera trước (khoảng ±40° quanh hướng xe chạy) và thấy được trong ảnh; vật phía sau hoặc ngoài góc camera thì không gán. | Ngọc |
