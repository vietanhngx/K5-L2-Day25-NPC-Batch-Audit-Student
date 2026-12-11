# TK-4 · lo6 Car lệch ngang khỏi thân xe

- **Mã:** TK-4
- **Batch:** lo6
- **Mức:** nhe (nhỏ)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** E7
- **Hiện tượng:** Box Car s04f47:p17 nằm lệch sang trái thân xe, trong box còn dưới 5 điểm LiDAR.
- **Bằng chứng:** `audit_log.csv` dòng 7 (mở trên task lo6 đã sửa `D25-PAT-lo6-sua`); cờ L-XY của lo6 (`median_du_car` −0,57 m) không phải lỗi cả lô vì theo trục chung lo6 Car dx −0,21, dy −0,10 m, như lo1 (−0,21 m) và lo2 (−0,46 m).
- **Ví dụ:** s04f47:p17 (pp_id 828).
- **Tác động:** 1 box Car; lỗi lẻ, không làm lô hỏng.
- **Đề nghị:** Ghi nhận cho đội model như lỗi định vị lẻ; không cần sửa cả lô.
- **Đã làm:** Giữ nguyên trong `lo6_fixed.json`, chỉ ghi phiếu.
