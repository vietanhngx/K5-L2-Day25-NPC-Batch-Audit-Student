# Quyết định cho 6 batch · Nhóm PAT

Seed QC: `random.seed("PAT")` · lệnh: `python scripts/qc_sample.py draw data --group PAT --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (lo5: 10, lo6: 11 do P3 chấm; lo1–lo4 do người giữ lô điền)

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | | | | | | |
| lo2 | | | | | | |
| lo3 | | | | | | |
| lo4 | | | | | | |
| lo5 | Release | L-NONE | 4 | 1 | model (lỗi lẻ E6) | Sau sửa `batch_report_sau_sua.json` lo5: L-NONE. QC 10 box: 5 OK, 5 E6 (2 Car ngang ngoài đường, 1 Car + 1 Cyclist trên cành cây, 1 Car đè lên xe ego) |
| lo6 | Release | L-Z, đã sửa `--dz -0,45` | 8 | 0 | quy trình (L-Z); model (lỗi lẻ E6) | Car +0,518 → +0,068 m, Cyclist +0,555 → +0,105 m (5 lô kia +0,079 / +0,116). QC 11 box: 3 OK, 8 E6 (4 Car ngang ngoài đường, 2 Car gần như không có điểm LiDAR, 2 Pedestrian/Cyclist trên cành cây) |

Luật quyết định nhóm dùng: giữ luật trong README. `qc_sample.py summary` gợi ý Rework cho lo5 (E6 5/10) và lo6 (E6 8/11) vì một mã lặp trên 30% mẫu; nhóm chọn Release vì:

- E6 trong mẫu không phải lỗi riêng của lô mà là hai lỗi model ở mọi lô cùng model (`model_defect_report.md`, TK-2, TK-3): Car nằm ngang ngoài lòng đường chiếm 24–33% Car ở lo1, lo3, lo4, lo5, lo6 (nhãn người Day 24: 4%), và 7/7 Pedestrian/Cyclist nằm cao mà nhóm mở trong T4 là cành cây. README: "Các lô khác của cùng model cũng lệch y như vậy → lỗi của model, lô vẫn Release".
- Không còn lỗi cả lô sau sửa. lo5: L-NONE. lo6: Car và Cyclist đã về mức 5 lô kia; cờ L-Z còn lại chỉ do 5 Pedestrian (QC xác nhận pp_id 578 là cành cây, tức E6, không phải lệch độ cao); L-XY theo trục chung lo6 Car dx −0,21, dy −0,10 m như lo1 (−0,21) và lo2 (−0,46) nên là báo nhầm; L-YAW 38,5% thấp hơn lo3 (41%).
- lo5 và lo6 đã sửa đúng phần có bằng chứng mở box: hạ lo6 0,45 m, xóa 7 box ma đã mở (`fix_log.csv`). Car ngang chưa mở từng box nên không xóa, chỉ ghi TK-3.

Ghi chú QC: 4/21 box lo5, lo6 (pp_id 3, 58, 578, 716) P3 xem trực tiếp trên CVAT; 17 box còn lại chấm bằng số liệu nhãn (số điểm LiDAR trong box, đáy so với mặt đất, hướng so với trục ego, Bảng 4.3), ghi rõ trong cột `note` của `qc.csv`. Mẫu QC rút khi lo1–lo4 chưa có tệp sửa; nếu tệp sửa của lo1–lo4 xóa box, nhóm rút lại và chấm bù các box mới của lo5, lo6.
