# Báo cáo lỗi model · Nhóm PAT

## 1. Tóm tắt

lo6 có lỗi cả lô L-Z: mọi class cao hơn mặt đất khoảng 0,5 m (trung vị Car +0,518 m, Cyclist +0,555 m so với +0,079 / +0,116 m ở 5 lô còn lại). Nhóm hạ cả lô `--dz -0,45`, đưa Car về +0,068 m và Cyclist về +0,105 m. lo5 không có lỗi cả lô: cờ L-Z/L-SIZE đến từ 6 box Pedestrian ma trên cành cây; xóa xong lô hết cờ. Model có hai lỗi lặp ở mọi lô: (1) đặt Pedestrian/Cyclist lên cành cây (7/7 box Pedestrian/Cyclist nằm cao mà nhóm mở đều là cây), và (2) sinh Car ma nằm ngang hoặc chéo ngoài lòng đường: 24–33% Car ở lo1, lo3–lo6 lệch hơn 30° so với trục ego, trong khi nhãn người gán Day 24 chỉ 4%. Hai lỗi này là lỗi lẻ của model, không làm lô hỏng, nhóm ghi vào phiếu TK-2 và TK-3.

## 2. Lỗi theo class × khoảng cách × batch

Ô ghi `box có cờ / tổng box` trên pre-label gốc; cờ là E2/E3/E6 của `src/batch_checks.py` (`ket-qua/flags.csv`). Với Car, `ngang` là số box lệch hơn 30° so với trục ego (ứng viên Car ma, xem TK-3). Không lô nào có box ngoài 50 m trừ lo2.

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 10/29 (ngang 4) | 22/55 (ngang 9) | 24/57 (ngang 21) | flags.csv, prelabel.json |
| lo1 | Cyclist | 7/9 | 23/35 | 8/25 | flags.csv |
| lo1 | Pedestrian | 0/1 | 2/3 | 4/5 | flags.csv |
| lo2 | Car | 1/17 (ngang 0) | 3/17 (ngang 0) | 4/27 (ngang 2) | flags.csv; thêm 21 Car > 50 m, 0 cờ, 4 ngang |
| lo2 | Cyclist | 0/3 | 5/16 | 4/11 | flags.csv |
| lo2 | Pedestrian | 1/3 | 0/5 | 1/5 | flags.csv |
| lo2 | Truck / Bus | 0/3 · 0/0 | 1/3 · 0/0 | 0/2 · 1/2 | flags.csv |
| lo3 | Car | 4/31 (ngang 3) | 6/43 (ngang 13) | 23/64 (ngang 29) | flags.csv |
| lo3 | Cyclist | 4/9 | 5/15 | 6/14 | flags.csv |
| lo3 | Pedestrian | 0/0 | 1/3 | 2/4 | flags.csv |
| lo4 | Car | 17/28 (ngang 5) | 24/51 (ngang 14) | 24/56 (ngang 22) | flags.csv |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 | flags.csv |
| lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | flags.csv |
| lo5 | Car | 8/29 (ngang 4) | 17/36 (ngang 9) | 16/58 (ngang 21) | flags.csv |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 | flags.csv |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | flags.csv; audit_log dòng 4–6, 9–11: 6/6 box mở là cành cây |
| lo6 | Car | 29/32 (ngang 6) | 32/51 (ngang 16) | 32/45 (ngang 10) | flags.csv; cờ E2 do L-Z, audit_log dòng 1–3 |
| lo6 | Cyclist | 9/9 | 25/31 | 6/19 | flags.csv; audit_log dòng 8: box mở là cành cây |
| lo6 | Pedestrian | 0/0 | 2/3 | 2/2 | flags.csv |

Car ngang tăng theo khoảng cách ở mọi lô có lỗi (lo1: 4 → 9 → 21; lo3: 3 → 13 → 29; lo5: 4 → 9 → 21). lo2 gần như không có (2/61 Car trong 50 m) và để trống `pp_score`.

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo6 (L-Z) | quy trình | Chỉ lo6 lệch, cả 3 class cùng dấu và cùng cỡ (+0,52 / +0,56 / +0,87 m) trong khi 5 lô khác của cùng model ≤ +0,21 m; điểm LiDAR và mặt đất bình thường, chỉ box bị nâng → lệch một hằng số z khi chạy/xuất pre-label lô này (ví dụ sai `delta_z`), không phải model học sai. Một phép `--dz -0,45` sửa hết Car/Cyclist. |
| lo5 (Pedestrian) | model | 6/6 box Pedestrian nằm cao 0,45–1,06 m là cành cây; cùng kiểu xuất hiện ở lo6 (Cyclist pp_id 207). Đây là lỗi model ở mọi lô, không riêng lo5. |
| Mọi lô (Car ngang) | model | Car lệch > 30° chiếm 24–33% ở lo1, lo3–lo6 so với 4% ở nhãn người Day 24; score trung vị Car ngang 0,29–0,43 so với 0,58–0,79 ở Car dọc; 81–90% Car ngang nằm cách trục ego hơn 8 m (ngoài lòng đường). |
| lo6 (L-XY, L-YAW) | không kết luận | L-XY: theo trục chung lo6 Car dx −0,21, dy −0,10 m, như lo1 (−0,21) và lo2 (−0,46) → báo nhầm của chỉ số theo trục box. L-YAW 38,5% thấp hơn lo3 (41%) → không riêng lo6; chưa xem camera. |

## 4. So với Day 24

Hai điểm yếu của nhóm ở Day 24 trùng với lỗi model hôm nay:

- **Box ma trên cây (Day 24 ĐX-01).** Day 24 lát L1 có 27/42 dòng vòng 2 là E6, 25/27 là Cyclist/Pedestrian trên cây, bụi, hàng rào; người kiểm giữ lại vì không mở camera. Hôm nay model sinh đúng kiểu này: 7/7 Pedestrian/Cyclist nằm cao mà nhóm mở đều là cành cây. Khác biệt: ở Day 24 người gán giữ nhầm từng box; hôm nay model sinh hàng loạt, nhưng vẫn là lỗi lẻ theo từng box chứ không phải một phép dịch cả lô.
- **Ngược đầu (Day 24 ĐX-02).** Day 24 có 6 lỗi E1 nặng (lệch 101°–180°), một xe tải giữ nguyên từ pre-label. Ở T1 hôm nay pre-label còn 2 Car ngược 177–178° dù score ≥ 0,86 (p2, p14, frame s04f19), và script báo Cyclist ngược hướng Car lân cận 41% ở lo3, 38,5% ở lo6.
- **Khác nhau.** Lỗi Day 24 do người gán, rải rác và phụ thuộc người kiểm. Lỗi hôm nay có hai loại: lệch hằng số cả lô do quy trình (lo6 L-Z, sửa được bằng một phép biến đổi) và lỗi lặp của model theo ngữ cảnh (cây, ngoài lòng đường) mà không phép biến đổi nào sửa được.

## 5. Chưa xem

- lo1–lo4: nhóm chia mỗi người tự làm lô của mình; báo cáo này chỉ có số script cho các lô đó, chưa mở box.
- L-YAW Cyclist (lo3 41%, lo6 38,5%): chưa mở camera; cần ít nhất 2 box mỗi lô theo kế hoạch.
- lo6: 5 box Pedestrian còn cao +0,42 m sau sửa, chưa mở (còn 1 lượt dự phòng); có thể cũng là cành cây.
- Car ngang (TK-3): kết luận dựa trên thống kê và quan sát trong CVAT, chưa mở từng box có ghi nhật ký; chưa xóa khỏi tệp sửa.
- E5 (thiếu box): script không bắt được; ở T1 model bỏ sót 2/2 Cyclist của frame s04f19, nhưng chưa đo trên 6 lô.
- lo2 > 50 m (21 Car, 4 Bus/Truck): ngoài các khoảng của bảng, chưa xem.
