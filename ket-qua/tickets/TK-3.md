# TK-3 · Car ma nằm ngang, ngoài lòng đường

- **Mã:** TK-3
- **Batch:** lo5, lo6 (cùng kiểu ở lo1, lo3, lo4)
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** E6
- **Hiện tượng:** 28% Car lo5 (34/123) và 25% Car lo6 (32/128) lệch hơn 30° so với trục ego, so với 4% (4/107) ở nhãn người gán Day 24 v1 trên cùng dữ liệu VF; Car thật trong lô đều cùng chiều hoặc ngược chiều ego.
- **Bằng chứng:** Thống kê từ `prelabel.json`: Car ngang có score trung vị 0,29 (lo5) / 0,32 (lo6) so với 0,79 / 0,58 ở Car dọc; 30/34 (lo5) và 26/32 (lo6) Car ngang cách trục ego > 8 m, tức ngoài lòng đường. Quan sát của P3 khi xem các frame trong CVAT: mọi Car quay ngang/dọc hoặc không nằm trên đường đều là box ma. Bảng ở `model_defect_report.md` mục 2: số Car ngang tăng theo khoảng cách (lo5: 4 → 9 → 21).
- **Ví dụ:** lo5 s04f13:p6 (pp_id 625, lệch trục 87°, cách 9,6 m), lo5 s01f40:p11 (pp_id 574, 85°); lo6 s03f57:p5 (pp_id 615, 72°), lo6 s01f56:p34 (pp_id 107, 78°).
- **Tác động:** 66 Car ngang ở lo5 + lo6 là ứng viên Car ma (24–33% Car mỗi lô ở lo1, lo3–lo6). Lỗi lẻ của model nên không làm lô hỏng, nhưng nếu Release thì tập huấn luyện có 1/4 Car là vật không có thật.
- **Đề nghị:** Đội model lọc Car có hướng lệch > 30° so với làn đường và score < 0,5, hoặc thêm mẫu âm (cây, tường, hàng rào ven đường) cho Car.
- **Đã làm:** Chưa xóa khỏi `lo5_fixed.json`, `lo6_fixed.json`: các box này chưa mở từng box có ghi nhật ký, nên chỉ báo cho đội model.
