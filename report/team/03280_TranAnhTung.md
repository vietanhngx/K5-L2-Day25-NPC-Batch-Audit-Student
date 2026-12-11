# Báo cáo cá nhân · Day 25 · P1 · Trần Anh Tùng (2A202603280)

- Nhóm: PAT · Lớp: L2 · Mã vai: P1 (phụ trách hướng dẫn + QC, giữ máy chung)
- Phần việc: `audit_plan.md` (kế hoạch, luật quyết định, mục 5 "Thay đổi" gồm 10 thay đổi so với kế hoạch); QC 39 box lo1–lo4 trong `qc.csv` (seed `PAT`; lo5, lo6 do P3); quyết định, nguyên nhân gốc và `diagnosis.json` cho lo1–lo4, ghép với lo5, lo6 của P3 thành `decision.md`; sửa tay lo1 trong CVAT job 69 và ghi 4 lượt vào `audit_log.csv`; ghép phần của P2, P3 vào `main`; CVAT task lo1, lo2.

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label tiết kiệm công nhưng không tin được hướng xe | s04f19: 2 Car ngược đầu dù score ≥ 0,86 (p2, p14) | Xem `prelabel_report.md` |
| Lô của tôi ở vòng 1 (lo1, lo2) | lo1: cảnh báo L-Z không phải lỗi riêng của lô; lo2 sạch | lo1 Cyclist base -1,183 nhưng ground_delta +0,209; trên CVAT phần dưới bị che, box ôm theo phần trên. Trong CVAT job 69 tôi xoay 180° 4 Car ngược đầu (4/141, lỗi lẻ) | Tôi đã xóa quá tay ở job 69 (152/220 box, có 62/69 Cyclist) nên bỏ job, giữ pre-label; lần sau phải mở từng box và ghi nhật ký trước khi xóa |
| Lô của tôi ở vòng 2 (lo5, lo6) | P3 làm thay: lo6 L-Z sửa dz -0,45; lo5 xóa 6 Pedestrian ma trên cây | lo6 Car +0,518 → +0,068 m so với đất | Tôi dùng cùng tiêu chí E6 của P3 khi chấm QC lo1–lo4 |
| Lô của tôi ở vòng 3 (lo3, lo4) | lo4 L-SIZE Car, P2 đã sửa 1,16 lần → Release; lo3 Release | lo4 Car trong Bảng 4.3: 0% → 53%; lo3: trong 3 Cyclist bị cờ ngược mà P2 xem camera, 1 là xe, 1 là box ma, chỉ 1 ngược thật | QC lo4 chấm lại trên `lo4_fixed.json` |
| Một cảnh báo của script mà tôi cho là nhầm | L-Z ở lo3 | Chỉ do Pedestrian n=7, base -1,73 nhưng ground_delta +0,005 | – |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo1 s05f39:p20 (Cyclist) | Lệch REF chỉ +0,26 m nên suýt chấm OK, nhưng cao hơn mặt đất 0,92 m (E2 nang) | Ghi phiếu lỗi |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: <điền sau T7>

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?** Lỗi một box chỉ xảy ra ở vài box lẻ, khác dấu hoặc khác kiểu. Lỗi cả lô thì cùng một kiểu lệch lặp lại trên gần hết một class có nhiều box, và lệch rõ so với các lô khác. Ví dụ `L-Z` ở lo6: trung vị đáy Car so với mặt đất +0,518 m (n=117), trong khi 5 lô còn lại chỉ +0,05 đến +0,14 m. Ai chạy `python src/batch_checks.py data` cũng ra cùng số này.
2. **Sau một phép sửa, bằng chứng nào cho giữ hay hoàn tác?** Giữ phép sửa khi chỉ số mục tiêu về mức các lô khác mà không làm tăng cờ khác. Ví dụ lo6 sau `--dz -0,45`: Car từ +0,518 m xuống +0,068 m so với đất, Cyclist từ +0,555 m xuống +0,105 m (5 lô kia +0,079 / +0,116 m). Để xác minh trên box khác, mở box chưa dùng khi ước lượng phép sửa ở frame khác (vòng 3, `audit_log.csv` dòng 7–8), cùng các box QC rút ngẫu nhiên từ `lo6_fixed.json`. Nếu chỉ số vượt sang phía bên kia, ví dụ âm rõ so với đất, thì hoàn tác.
3. **Lô sau sửa chỉ còn 7 box đủ điều kiện QC?** Xem hết cả 7 box và chọn **Hold**. Ghi `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"` vào mục của lô đó trong `ket-qua/diagnosis.json`, giữ Hold đến lúc nộp, và lệnh rút mẫu sẽ bù số box còn thiếu từ các lô khác cho đủ 60.
