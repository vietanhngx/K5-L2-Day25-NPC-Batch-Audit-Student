# Quyết định cho 6 batch · Nhóm PAT

Seed QC: `random.seed("PAT")` · lệnh: `python scripts/qc_sample.py draw data --group PAT --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (lo1 11, lo2 10, lo3 10, lo4 8 do P1 chấm; lo5 10, lo6 11 do P3 chấm)

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | Release | L-NONE (cờ L-Z do Cyclist bị che, theo cảnh) | 2 | 4 | model (lỗi lẻ E2, E6) | Cyclist -1,183 so với REF -1,56 nhưng chỉ +0,209 m so với đất; cảnh s03 ở lo3 (+0,36) và lo4 (+0,41) cũng nổi như vậy; Car +0,068 m (n=141). QC 11 box: 5 OK, 4 E2 lệch hai chiều (-0,46 đến +1,72 m), 2 E6 (1 Car ngang, 1 box đè xe ego) |
| lo2 | Release | L-NONE | 1 | 0 | – | Không luật lô nào bật; Car +0,079 m (n=61); Car ngang 2/61 (3%). QC 10 box: 9 OK, 1 E2 |
| lo3 | Release | L-NONE (L-YAW 41% như lo6 38,5%) | 4 | 1 | model (lỗi lẻ E6) | L-YAW 7/17 gần bằng lo6, còn lo1 26%, nên không riêng lô; L-Z chỉ do 7 Pedestrian (+0,005 m so với đất). QC 10 box: 5 OK, 4 E6 Car ngang (TK-3), 1 E2 Cyclist +0,63 m |
| lo4 | Rework | L-SIZE (Car), không sửa | 2 | 0 | quy trình | Car 3,54 × 1,49 × 1,27 m, 0% trong Bảng 4.3 (n=135), 5 lô kia 51–69%; chỉ Car co khoảng 15%, Cyclist và Pedestrian bình thường. Báo cáo sau sửa vẫn L-SIZE. QC 8 box: 6 OK, 2 E6 |
| lo5 | Release | L-NONE | 4 | 1 | model (lỗi lẻ E6) | Sau sửa `batch_report_sau_sua.json` lo5: L-NONE. QC 10 box: 5 OK, 5 E6 (2 Car ngang ngoài đường, 1 Car + 1 Cyclist trên cành cây, 1 Car đè lên xe ego) |
| lo6 | Release | L-Z, đã sửa `--dz -0,45` | 8 | 0 | quy trình (L-Z); model (lỗi lẻ E6) | Car +0,518 → +0,068 m, Cyclist +0,555 → +0,105 m (5 lô kia +0,079 / +0,116). QC 11 box: 3 OK, 8 E6 (4 Car ngang ngoài đường, 2 Car gần như không có điểm LiDAR, 2 Pedestrian/Cyclist trên cành cây) |

Luật quyết định nhóm dùng: giữ luật trong README. `qc_sample.py summary` gợi ý Rework cho lo5 (E6 5/10) và lo6 (E6 8/11) vì một mã lặp trên 30% mẫu; nhóm chọn Release vì:

- E6 trong mẫu không phải lỗi riêng của lô mà là hai lỗi model ở mọi lô cùng model (`model_defect_report.md`, TK-2, TK-3): Car nằm ngang ngoài lòng đường chiếm 24–33% Car ở lo1, lo3, lo4, lo5, lo6 (nhãn người Day 24: 4%), và 7/7 Pedestrian/Cyclist nằm cao mà nhóm mở trong T4 là cành cây. README: "Các lô khác của cùng model cũng lệch y như vậy → lỗi của model, lô vẫn Release".
- Không còn lỗi cả lô sau sửa. lo5: L-NONE. lo6: Car và Cyclist đã về mức 5 lô kia; cờ L-Z còn lại chỉ do 5 Pedestrian (QC xác nhận pp_id 578 là cành cây, tức E6, không phải lệch độ cao); L-XY theo trục chung lo6 Car dx −0,21, dy −0,10 m như lo1 (−0,21) và lo2 (−0,46) nên là báo nhầm; L-YAW 38,5% thấp hơn lo3 (41%).
- lo5 và lo6 đã sửa đúng phần có bằng chứng mở box: hạ lo6 0,45 m, xóa 7 box ma đã mở (`fix_log.csv`). Car ngang chưa mở từng box nên không xóa, chỉ ghi TK-3.

Ghi chú QC: 4/21 box lo5, lo6 (pp_id 3, 58, 578, 716) P3 xem trực tiếp trên CVAT; 17 box còn lại chấm bằng số liệu nhãn (số điểm LiDAR trong box, đáy so với mặt đất, hướng so với trục ego, Bảng 4.3), ghi rõ trong cột `note` của `qc.csv`. Mẫu QC rút khi lo1–lo4 chưa có tệp sửa; nếu tệp sửa của lo1–lo4 xóa box, nhóm rút lại và chấm bù các box mới của lo5, lo6.

Quyết định lo1–lo4 (P1):

- lo1, lo3: `qc_sample.py summary` gợi ý Rework (lo1 E2 4/11, lo3 E6 4/10). Nhóm chọn Release theo cùng lý do như lo5, lo6. Ở lo1, 4 box E2 lệch hai chiều, từ -0,46 đến +1,72 m, nên không phải một phép dịch chung; Car toàn lô chỉ +0,068 m so với đất. Ở lo3, cả 4 box E6 là Car ngang ngoài đường, lỗi model ở mọi lô (TK-3). L-YAW lo3 41% xét giống L-YAW lo6 38,5%: chưa xem camera, không riêng lô.
- lo4: lỗi cả lô L-SIZE rõ ràng và chỉ lô này mắc. Nhóm chưa sửa: không có `lo4_fixed.json` và báo cáo sau sửa vẫn cảnh báo L-SIZE trên 135 Car. Theo README, lô còn lỗi cả lô thì chọn Rework. Nguyên nhân gốc là `quy trình`, cùng cách nhóm xét lo6: các lô khác của cùng model có Car đúng cỡ, nên đây là một hệ số co hằng số ở khâu chạy hoặc xuất pre-label của lô này. Phép sửa đề xuất cho đội model: `--class Car --scale-l 1,14 --scale-w 1,17 --scale-h 1,17 --keep-base` (thử trên bản nháp: 54% Car vào Bảng 4.3).
- QC lo1–lo4 chấm bằng số liệu nhãn với cùng tiêu chí P3 dùng cho lo5, lo6, ghi ở cột `note`:
  - E6 khi box đè lên xe ego, hoặc có < 5 điểm trong 40 m (0 điểm ở mọi khoảng cách), hoặc Car lệch > 30° so với trục ego và cách trục > 8 m.
  - E2 khi đáy lệch mặt đất > 0,6 m, hoặc lệch > 0,3 m so với cả mặt đất và REF.
  - E3 khi kích thước ra ngoài Bảng 4.3 ±15%.

  Chưa xem camera nên không chấm E1 và E4. lo2 không có `pp_id` trong pre-label.
