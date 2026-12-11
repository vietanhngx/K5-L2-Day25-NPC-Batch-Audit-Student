# TK-1 · lo6 cả lô cao hơn mặt đất ~0,5 m

- **Mã:** TK-1
- **Batch:** lo6
- **Mức:** nang (nặng)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** L-Z
- **Hiện tượng:** Trung vị đáy box − mặt đất ở lo6 là Car +0,518 m (n=117), Cyclist +0,555 m (n=56), Pedestrian +0,873 m (n=5), trong khi 5 lô còn lại chỉ +0,049…+0,143 m (Car) và +0,026…+0,213 m (Cyclist).
- **Bằng chứng:** `batch_report.json` (lo6, `batch_rule_base`); `audit_log.csv` dòng 1–3: 3/3 Car mở ở 3 frame đều lơ lửng ~0,5 m trên mặt đường, xe thật, đầu xe đúng; `fix_log.csv` dòng 1.
- **Ví dụ:** s01f43:p10 (pp_id 185, +0,53 m), s02f34:p7 (pp_id 253, +0,52 m), s05f41:p5 (pp_id 311, +1,51 m).
- **Tác động:** 192/192 box của lo6 (mọi class). Nếu Release bản gốc, mọi box sai E2 (> 0,3 m) với trung vị 0,5 m; model huấn luyện trên lô này sẽ học sai độ cao.
- **Đề nghị:** Kiểm tham số độ cao (ví dụ `delta_z`, mốc mặt đất) của lần chạy pre-label lo6; các lô khác cùng model không lệch nên đây là lỗi quy trình chạy, không phải trọng số model.
- **Đã làm:** `lo6_fixed.json` hạ cả lô `--dz -0,45` (thử −0,40/−0,45/−0,50/−0,55, chọn mức đưa Car/Cyclist về +0,068 / +0,105 m như 5 lô kia). Còn: 5 Pedestrian vẫn +0,42 m, chưa mở.
