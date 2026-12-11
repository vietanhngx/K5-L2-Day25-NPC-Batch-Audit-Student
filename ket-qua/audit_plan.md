# Kế hoạch kiểm định · Nhóm PAT

## 1. Giả thuyết

- **H1 · L-Z:** một lô có thể bị dịch đồng loạt theo trục z trên ít nhất một class. Bác bỏ nếu class có `n >= 5` đồng thời có độ lệch giữa trung vị đáy box và `ctx.ground_z` không quá 0,15 m, độ lệch so với đáy tham chiếu không quá 0,25 m và không quá 30% box mang cờ E2.
- **H2 · L-SIZE:** một lô có thể bị co hoặc phóng kích thước đồng loạt. Bác bỏ nếu trung vị cả ba tỉ số dài/rộng/cao so với trung vị các lô còn lại nằm trong `[0,90; 1,10]`, ít nhất 70% box nằm trong Bảng 4.3 và không quá 30% box mang cờ E3.
- **H3 · L-XY:** tâm box của một lô có thể bị dịch trên mặt phẳng. Bác bỏ nếu với class có `n >= 5`, trung vị khoảng cách giữa tâm box và tâm các điểm LiDAR bên trong không quá 0,30 m và không có một hướng dịch chung xuất hiện ở quá 50% box.
- **H4 · L-YAW:** Cyclist có thể bị quay ngược đầu–đuôi. Bác bỏ nếu tỉ lệ Cyclist lệch yaw trên 135° so với Car gần nhất trong 8 m không quá 30%; nếu vượt ngưỡng vẫn phải xem camera ở ít nhất 2 box khác frame trước khi kết luận.
- **H5 · L-NONE:** cảnh báo từ vài box lẻ không phải lỗi cả lô. Bác bỏ H5 chỉ khi một mã lỗi lặp trên quá 30% mẫu xác minh của cùng class, có ít nhất 5 box, xuất hiện ở ít nhất 2 frame và lệch rõ so với các lô còn lại.

## 2. Thống kê script sẽ tính

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo ban đầu |
|---|---|---|---|
| Trung vị dài, rộng, cao và tỉ lệ nằm trong Bảng 4.3 | Tất cả class có box | Bảng 4.3 và trung vị cùng class ở 5 lô còn lại | Một chiều lệch trên 15% hoặc dưới 70% box trong bảng |
| Trung vị đáy box `z - h/2` | Class có `n >= 5` | `REF_BASE` trong README | Lệch trên 0,25 m |
| Trung vị `base - ground_z` | Class có `n >= 5` và đủ điểm đất | Mặt đất quanh chính box | Trị tuyệt đối trên 0,30 m |
| Trung vị vector và khoảng cách tâm box → tâm điểm trong box | Class có `n >= 5` | Điểm LiDAR trong box và 5 lô còn lại | Khoảng cách trên 0,30 m, cùng hướng ở trên 50% box |
| Tỉ lệ Cyclist ngược hướng Car gần nhất trong 8 m | Cyclist | Yaw Car lân cận và camera | Lệch trên 135° ở trên 30%; xác nhận camera ≥ 2 box |
| Tỉ lệ cờ E1–E8 | Từng class, từng lô | Cùng mã ở các lô còn lại | Trên 30% và ít nhất 5 box ở ít nhất 2 frame |

Ngưỡng là ngưỡng sàng lọc, không tự động trở thành kết luận. Mọi cảnh báo phải có so sánh chéo và lượt soi xác nhận.

## 3. Ngân sách 40 lần mở box

T1 dùng frame Day 24, không mở box thuộc 6 lô hôm nay nên tính 0 lượt vào ngân sách này.

| Lô | T1 đã mở | Vòng 2: xác nhận | Vòng 3: sau sửa | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 3 | 2 | 2 | 7 |
| lo2 | 0 | 3 | 2 | 2 | 7 |
| lo3 | 0 | 3 | 2 | 2 | 7 |
| lo4 | 0 | 3 | 2 | 2 | 7 |
| lo5 | 0 | 3 | 2 | 1 | 6 |
| lo6 | 0 | 3 | 2 | 1 | 6 |
| **Cộng** | **0** | **18** | **12** | **10** | **40** |

Cách chọn box:

1. Vòng 2 chọn tối đa 3 box mỗi lô: box có độ lệch lớn nhất, box gần trung vị cảnh báo và box cùng class ở frame khác. Với L-YAW, ưu tiên Cyclist có Car trong 8 m và xem camera.
2. Vòng 3 chọn 2 box khác các box đã dùng để ước lượng phép sửa, ở hai frame khác nhau; một box gần trung vị và một box sát ngưỡng.
3. Dự phòng chỉ dùng để phân biệt cảnh báo hàng loạt với lỗi lẻ hoặc kiểm tra phép sửa có nguy cơ làm lô xấu hơn. Mỗi lượt đều ghi ngay vào `audit_log.csv` với `opened=Y` và reviewer `P1`–`P3`.
4. Nếu cần chọn ngẫu nhiên để phá thiên lệch, dùng `random.seed("PAT")` và ghi rõ lý do trong nhật ký.

## 4. Khi nào dừng, khi nào kết luận

- Một cảnh báo script được mở tối đa 3 box ở vòng xác nhận. Dừng sớm nếu 3 box ở ít nhất 2 frame đều cho cùng dấu và cùng kiểu lệch; chưa đủ thì dùng lượt dự phòng, không tự kết luận.
- Chỉ kết luận lỗi cả lô khi chỉ số vượt ngưỡng ở một class có ít nhất 5 box, mã lỗi lặp trên 30%, có bằng chứng ở ít nhất 2 frame và lệch rõ so với các lô khác hoặc Bảng 4.3.
- Coi là chưa có lỗi cả lô nếu cảnh báo chỉ xuất hiện ở vài box, không nhất quán về dấu/hướng, hoặc các lô khác của cùng model lệch tương tự. Lỗi lẻ được ghi vào ticket.
- Chỉ giữ phép sửa nếu báo cáo sau sửa đưa chỉ số mục tiêu về trong ngưỡng, không làm tăng đáng kể cờ khác và 2 box mới kiểm tra đều tốt hơn. Nếu xấu hơn thì hoàn tác.
- Sau sửa: `Release` nếu không còn lỗi cả lô; `Rework` nếu vẫn còn lỗi cả lô; `Hold` nếu bằng chứng mơ hồ hoặc không đủ mẫu. Hold/Rework phải ghi `root_cause`.

## 5. Thay đổi sau khóa

- Chưa có thay đổi.
