# Ghi chú script · Nhóm PAT

1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào:
   - `batch_rule_base` (`L-Z`, ngưỡng `|median_base - REF_BASE| > 0.25 m` hoặc `|median_ground_delta| > 0.25 m` với `n >= 5`): bắt được `lo6` lệch cao toàn lô (`median_ground_delta_car = +0.518 m`, `cyclist = +0.555 m`, `pedestrian = +0.873 m`), ngoài ra cảnh báo `lo1` (`Cyclist -1.183 m`, `Pedestrian -1.14 m`), `lo3` (`Pedestrian -1.73 m`), `lo4` (`Cyclist -1.139 m`), `lo5` (`Pedestrian` lệch mặt đất `+0.494 m`).
   - `batch_rule_size` (`L-SIZE`, ngưỡng `inside_4_3 < 0.30` và trung vị `(l, w, h)` nằm ngoài Bảng 4.3 với `n >= 5`): bắt được `lo4` (`Car`: `135` box, trung vị `3.54 × 1.49 × 1.27 m`, `inside_4_3 = 0.0`) và `lo5` (`Pedestrian`: `10` box, trung vị `0.98 × 0.72 × 1.76 m`, `inside_4_3 = 0.2`).
   - `batch_rule_center_offset` (`L-XY`, ngưỡng `|median_du| > 0.55 m` hoặc `|median_dv| > 0.35 m` trên `ctx.points_in`): bắt được `lo6` (`Car`: `median_du = -0.62 m`).
   - `batch_rule_cyclist_yaw` (`L-YAW`, ngưỡng `reversed_rate > 0.30` khi so với `Car` gần nhất trong 8 m với `n_pairs >= 5`): bắt được `lo3` (`7/17 = 41.2%`) và `lo6` (`10/27 = 37.0%`).
   - `batch_rule_box_flags` (`L-OTHER`, ngưỡng `rate_e6 > 0.45`): tổng hợp tỉ lệ cờ `E2/E3/E6` từng box; chưa lô nào vượt ngưỡng `0.45` (tổng 516 cờ box trên 6 lô trong `flags.csv`).

2. Cảnh báo nhầm đã thấy (batch nào, vì sao):
   - Khi thử đặt ngưỡng `median_dxy > 0.50 m` cho `batch_rule_center_offset`, cả 6 lô đều bị gắn cờ `L-XY` giả (`median_dxy_car` từ `0.877 m` đến `1.234 m`) vì tia LiDAR chỉ quét mặt ngoài/mặt gần của xe `Car` dài ~4 m khiến tâm cụm điểm lệch tự nhiên về phía cảm biến. Đã bỏ điều kiện `median_dxy` và chỉ giữ `|median_du| > 0.55 m` hoặc `|median_dv| > 0.35 m`.
   - `lo2` không bị cờ lô nào (`L-NONE`), nhưng ở `lo1` (`Pedestrian n=9`) và `lo3` (`Pedestrian n=7`) số mẫu nhỏ nên `REF_BASE` dễ nhạy với vài box đứng trên lề/dốc (`median_ground_delta` vẫn nhỏ: `+0.125 m` ở `lo1` và `+0.005 m` ở `lo3`).
   - `L-YAW` ở `lo3` và `lo6` mới là dấu hiệu hình học (có thể có xe đỗ ngược chiều hoặc người đi xe đạp đi ngược làn), cần mở camera xác nhận tối thiểu 2 lần trước khi kết luận.

3. Thứ script không bắt được và cách nhóm bù bằng cách mở box:
   - Script không nhìn được ảnh camera nên không phân biệt được: (a) `Cyclist` thực sự quay ngược đầu hay `Car` bên cạnh đang đỗ ngược chiều, (b) box rỗng/ít điểm (`E6`) là vật bị che khuất thật hay box ảo (`FP`), (c) nhãn sai class (`Car` ↔ `Truck` hoặc `Cyclist` ↔ `Pedestrian`) khi kích thước nằm vùng giao nhau.
   - Nhóm bù bằng cách dùng ngân sách 40 lượt mở box ở T4: ưu tiên mở các box đại diện bị cờ `L-YAW` (`lo3`, `lo6`), `L-SIZE` (`lo4`), `L-Z` (`lo6`), cộng thêm mẫu ngẫu nhiên ở lô sạch (`lo2`) để tránh bỏ sót.
