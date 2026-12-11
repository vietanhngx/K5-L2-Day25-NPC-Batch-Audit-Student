# Báo cáo cá nhân · Day 25

- **MSSV:** `03114` (đầy đủ `2A202603114`; `TEAM.md` ghi 5 số cuối vì `labkit` chỉ nhận MSSV toàn chữ số)
- **Họ và tên:** Chu Thiên Phú
- **Mã vai:** `P3`
- **Nhóm:** `PAT` · **Lớp:** `L2`

## 1. Phần việc đã thực hiện

- **T1 · Frame mốc `s04f19`:** đo pre-label → bản tự sửa (cost 5,4, tiết kiệm 74%), pre-label → Day 24 v1 (cost 7,6) và bản sửa → v1 (cost 4,2); đối chiếu `checks.py` (5 cờ, 3 đúng, 2 nhầm, bỏ sót E5). `ket-qua/prelabel_report.md`.
- **T4 · lo5, lo6 trọn vòng (11/40 lượt trong `ket-qua/audit_log.csv`):**
  - lo6: mở 3 Car ở vòng 2, cả 3 lơ lửng ~0,5 m → `fix_lot.py --dz -0.45` cho 192 box; vòng 3 mở 2 box: `s04f47:p17` lệch ngang (E7, ghi phiếu), `s03f57:p24` Cyclist ma trên cành cây (xóa).
  - lo5: mở 6 Pedestrian nằm cao, cả 6 là cành cây → xóa 6 box, lô hết cờ (`L-NONE`).
  - `ket-qua/fix_log.csv` dòng lo5, lo6; `lo5_fixed.json`, `lo6_fixed.json`.
- **T5:** `ket-qua/model_defect_report.md` và 4 phiếu `ket-qua/tickets/TK-1..TK-4.md` (lo6 L-Z; Pedestrian/Cyclist ma trên cây; Car ma nằm ngang ngoài đường; lo6 lệch ngang).
- **T6:** chấm QC 21 box lo5, lo6 trong `ket-qua/qc.csv`; điền quyết định lo5, lo6 trong `decision.md` và `diagnosis.json` (cả hai Release).

## 2. Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label tốt ở Car gần, sai ở box ngược đầu và box ngoài 30 m | 2 Car ngược đầu score cao (p2, p14, E1); 5/7 box Day 24 xóa là do luật bán kính 30 m | Không tin score khi xét hướng; nhắc lại ĐX-02 của Day 24 |
| Lô của tôi ở vòng 1 | lo6 nghi `L-Z` cả lô; lo5 cờ Pedestrian có thể chỉ là lỗi lẻ | lo6 Car +0,518 m, Cyclist +0,555 m so với +0,05…+0,14 ở 5 lô kia; lo5 Pedestrian 4/10 sát đất, 6/10 cao → không cùng dấu | Vòng 2 mở 3 Car lo6 và 3 Pedestrian lo5 cao nhất |
| Lô của tôi ở vòng 2 | lo6 đúng là `L-Z`; lo5 là box ma (E6), không phải lệch độ cao | lo6: 3/3 Car lơ lửng ~0,5 m, xe thật, đầu đúng; lo5: 3/3 Pedestrian là cành cây | lo6 thử dz −0,40…−0,55, chọn −0,45 khớp 5 lô kia; lo5 xóa box ma, không sửa cả lô |
| Lô của tôi ở vòng 3 | Giữ phép sửa lo6; lo5 hết cờ sau khi xóa 6 box ma | lo6 sau dz: Car +0,068 m, Cyclist +0,105 m; lo5 `L-NONE` trong `batch_report_sau_sua.json` | QC ở T6; ghi phiếu cho lỗi lẻ còn lại |
| Một cảnh báo của script mà tôi cho là nhầm | `L-XY` lo6 (`median_du_car` −0,571 m) còn sau sửa | Tính theo trục chung, lo6 Car lệch dx −0,21, dy −0,10 m, bằng lo1 (−0,21) và nhỏ hơn lo2 (−0,46) là lô sạch; LiDAR chỉ thấy mặt gần xe | Không sửa dx/dy; box `s04f47:p17` lệch là lỗi lẻ (TK-4) |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo6 `s03f57:p24` Cyclist (pp_id 207) | Sau dz đáy đã hợp lý, kích thước trong Bảng 4.3; mở ra không có người đạp xe, chỉ là cành cây | Xóa (E6); thêm vào TK-2 |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Car nằm ngang hoặc ngoài lòng đường chiếm 25–28% Car ở lo5, lo6 (nhãn người Day 24 chỉ 4%) và gần như đều là box ma, nhưng tôi chưa xóa vì chưa mở từng box (TK-3). Trong QC, 17/21 box tôi chấm bằng số liệu nhãn (số điểm LiDAR, đáy so với đất, hướng so với ego), chỉ 4 box xem trực tiếp trên CVAT; tôi còn phân vân E6 trong mẫu QC (lo5 5/10, lo6 8/11) vượt ngưỡng 30% của luật gợi ý Rework, dù nhóm chọn Release vì đây là lỗi model ở mọi lô.

## 3. Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?**
   Lỗi cả lô lặp lại cùng dấu, cùng cỡ trên mọi box của lô và tách khỏi các lô khác của cùng model; lỗi một box chỉ ở vài box và không cùng dấu. Ví dụ `L-Z` ở lo6: trung vị đáy − mặt đất Car **+0,518 m** (n=117), Cyclist +0,555 m (n=56), trong khi 5 lô kia Car +0,05…+0,14 m; mở 3 Car ở 3 frame khác nhau đều lơ lửng ~0,5 m. Ngược lại, cờ `L-Z` Pedestrian lo5 (+0,494 m) có 4/10 box sát đất và 6/10 box cao, mở ra là cành cây (E6) → lỗi từng box.
2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác?**
   Giữ khi chỉ số mục tiêu về mức của các lô sạch và box mở thêm (không phải box đã dùng để chọn phép sửa) đúng. lo6 sau `--dz -0.45`: Car **+0,518 → +0,068 m**, Cyclist +0,555 → +0,105 m, khớp 5 lô kia (+0,079 / +0,116). Xác minh ở vòng 3 trên 2 box ở frame khác (`s04f47:p17`, `s03f57:p24`): không box nào còn lơ lửng; lỗi tìm thấy (lệch ngang, box ma) không do phép sửa gây ra nên giữ phép sửa.
3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   Xem hết 7 box, chọn **Hold** và giữ đến lúc nộp; ghi `qc_shortfall` trong `ket-qua/diagnosis.json` (ví dụ `"Còn 7 box trong bán kính 50 m sau sửa"`), nêu lý do và số thực tế trong `ket-qua/decision.md`. Lệnh rút mẫu tự bù box từ lô khác cho đủ 60.
