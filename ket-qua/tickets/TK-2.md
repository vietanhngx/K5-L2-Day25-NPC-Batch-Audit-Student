# TK-2 · Pedestrian và Cyclist ma trên cành cây

- **Mã:** TK-2
- **Batch:** lo5 (và lo6)
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở (Coach ghi: tiếp nhận / cần thêm bằng chứng / từ chối)
- **Kiểu:** E6
- **Hiện tượng:** 7/7 box Pedestrian/Cyclist nằm cao hơn mặt đất 0,45–1,06 m mà nhóm mở đều là cành cây, không có người; ở lo5 là 6/10 Pedestrian của lô.
- **Bằng chứng:** `audit_log.csv` dòng 4–6, 9–11 (lo5) và dòng 8 (lo6), mỗi box xem trên camera trong CVAT; `batch_report.json` lo5 cờ L-Z Pedestrian +0,494 m và L-SIZE (chỉ 20% Pedestrian trong Bảng 4.3) biến mất sau khi xóa 6 box (`batch_report_sau_sua.json` lo5: L-NONE).
- **Ví dụ:** lo5 s02f33:p18 (pp_id 124), s01f40:p29 (pp_id 634), s05f19:p7 (pp_id 885), s01f18:p21 (pp_id 487); lo6 s03f57:p24 (pp_id 207, Cyclist).
- **Tác động:** 6 Pedestrian lo5 + 1 Cyclist lo6 đã xác nhận; class Pedestrian ít box nên vài box ma đủ làm script báo nhầm lỗi cả lô (L-Z, L-SIZE). Nếu Release không xóa, tập huấn luyện có người ma trên cây.
- **Đề nghị:** Thêm mẫu âm cây/bụi vào tập huấn luyện Pedestrian/Cyclist; lọc box Pedestrian/Cyclist có đáy cao hơn mặt đất > 0,4 m. Day 24 (ĐX-01) đã gặp đúng kiểu này ở nhãn người.
- **Đã làm:** Xóa 6 box khỏi `lo5_fixed.json` và 1 box khỏi `lo6_fixed.json` (`fix_log.csv` dòng 2–4). Còn: 5 Pedestrian lo6 (+0,42 m) chưa mở.
