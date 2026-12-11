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

Ghi chú: kế hoạch được push lúc 17:26, trễ so với hạn 15:00. Các mục 1–4 phía trên là bản gốc lúc push; mọi thay đổi ghi bên dưới, kèm giờ (theo commit) và lý do.

- **Thay đổi 1 (16:47 · ngưỡng L-XY, P2):** script không dùng ngưỡng "khoảng cách tâm box → tâm điểm > 0,30 m" ở H3 mà dùng `|median_du| > 0,55 m` hoặc `|median_dv| > 0,35 m` theo trục box. Lý do: Car ở cả 6 lô đều có `median_dxy` 0,88–1,23 m, vì LiDAR chỉ quét mặt gần của xe. Ngưỡng 0,30 m sẽ gắn cờ L-XY cho cả 6 lô (`script_note.md` mục 2).
- **Thay đổi 2 (16:47 · ngưỡng L-SIZE, P2):** script chỉ gắn cờ khi `inside_4_3 < 0,30` **và** trung vị nằm ngoài Bảng 4.3, thay cho "một chiều lệch > 15% hoặc < 70% box trong bảng". Lý do: tỉ lệ Car trong Bảng 4.3 ở các lô không lỗi chỉ 51–69%, nên ngưỡng 70% gắn cờ mọi lô. lo4 (0%) vẫn bị bắt.
- **Thay đổi 3 (16:47 · thêm luật, P2):** thêm `batch_rule_box_flags` (L-OTHER khi tỉ lệ E6 > 45%). Luật này không có trong bảng thống kê ở mục 2. Không lô nào vượt ngưỡng.
- **Thay đổi 4 (19:11–21:18 · chia vòng T4):** nhóm không đổi lô theo bảng chia vòng trong `TEAM.md`; mỗi người làm lô CVAT mình giữ. P3 mở và xác minh lo5, lo6 ở vòng 2–3 (thay P1 ở vòng 2, P2 ở vòng 3). P2 mở lo3, lo4 ở vòng 2 và xác minh lo4 ở vòng 3 (thay P3 ở vòng 2, P1 ở vòng 3). Hệ quả: lo1, lo2 không có ai mở box ở vòng 2–3 (xem thay đổi 5).
- **Thay đổi 5 (22:05 · ngân sách theo lô):** nhật ký ghi 23/40 lượt thay cho phân bổ ở mục 3: lo1 4/7, lo2 0/7, lo3 3/7, lo4 5/7, lo5 6/6, lo6 5/6. lo2 không có lượt mở box nào được ghi nhật ký; kết luận cho lo2 dựa vào số liệu script và so sánh với các lô khác (`diagnosis.json`). lo5 dùng hết 6 lượt vì cờ L-Z/L-SIZE Pedestrian phải mở từng box mới thấy là box ma trên cây.
- **Thay đổi 6 (19:11 · lo5 sửa bằng xóa box, P3):** cảnh báo ở lo5 không phải lỗi cả lô mà do 6 box Pedestrian ma trên cành cây (mở 6/6 xác nhận). Nhóm xóa từng box bằng `--drop` thay vì một phép dịch cả lô; sau khi xóa, lô hết cờ.
- **Thay đổi 7 (19:44–21:20 · cách chấm QC):** phần lớn box QC chấm bằng số liệu nhãn (số điểm LiDAR, đáy so với mặt đất, hướng so với trục ego, Bảng 4.3) thay vì mở CVAT từng box; chỉ 4/60 box xem trực tiếp trên CVAT. Thêm tiêu chí E6 "Car ngang": Car lệch > 30° so với trục ego và cách trục > 8 m. Lý do: Car ngang chiếm 24–33% Car ở lo1, lo3–lo6, so với 4% ở nhãn người gán Day 24 (TK-3). Tiêu chí ghi ở `decision.md`.
- **Thay đổi 8 (19:44–21:20 · luật quyết định với QC):** `qc_sample.py summary` gợi ý Rework cho lo1 (E2 4/11), lo3 (E6 4/10), lo5 (E6 5/10) và lo6 (E6 8/11), vì một mã lặp trên 30% mẫu, giống ngưỡng H5. Nhóm vẫn chọn Release theo bảng của README. Lý do: các mã lặp này là lỗi lẻ của model, xuất hiện ở mọi lô (Car ngang, box ma trên cây), không phải độ lệch cùng dấu trên cả một class và lệch rõ so với các lô khác (`decision.md`).
- **Thay đổi 9 (21:18 · lo3 L-YAW, P2):** theo H4, P2 xem camera 3 Cyclist bị cờ ngược hướng ở 3 frame (dự kiến ≥ 2). Kết quả: 1 là xe (E4), 1 là box ma (E6), 1 ngược thật (E1). Nhóm bác bỏ L-YAW cả lô cho lo3 và không sửa yaw. L-YAW ở lo6 (38,5%) chưa xem camera; nhóm xét giống lo3.
- **Thay đổi 10 (19:54 · lo1 sửa tay trên CVAT, P1):** P1 không mở box theo từng lượt như mục 3 mà sửa tay cả lô lo1 trong CVAT job 69: xoay 180° 4 Car, dịch khoảng 0,5 m 46 Car, xóa 152/220 box (86 Car, 62/69 Cyclist, 4 Pedestrian). Các box này không được ghi từng dòng khi làm. Bản xuất job (19:54) cho thấy đã xóa quá tay, vì xóa gần hết Cyclist không có bằng chứng camera từng box, nên nhóm bỏ job này và giữ pre-label gốc cho lo1. Nhật ký chỉ ghi lại 4 box xoay 180°, vì đó là 4 sửa đổi có kết luận rõ trong bản xuất. Số box P1 thực sự đã xem ở lo1 nhiều hơn 4. lo2 P1 cũng đã sửa trên CVAT nhưng không xuất job, nên không có bản ghi.
