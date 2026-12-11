# Báo cáo cá nhân · Day 25

- **MSSV:** `2A202603095`
- **Họ và tên:** Việt Anh
- **Mã vai:** `P2`
- **Nhóm:** `PAT` · **Lớp:** `L2`

## 1. Phần việc đã thực hiện

- **T3 · Script đo cả 6 lô:** Bổ sung các hàm `batch_rule_*` (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`, `L-OTHER`) trong `src/batch_checks.py`; chạy xuất `ket-qua/batch_report.json`, `ket-qua/flags.csv` (`516` cờ box ban đầu) và viết `ket-qua/script_note.md`.
- **T4 · Mở box, sửa và xác minh (`8/40` lượt trong `ket-qua/audit_log.csv`):**
  - `lo3` (Vòng 2, 3 lượt): `s01f33:p23` (`E4` sai class), `s03f14:p17` (`E1` lệch `177,07°`), `s03f45:p3` (`E6` box ma) → lỗi hỗn hợp, không sửa hàng loạt.
  - `lo4` (Vòng 2, 3 lượt): `s03f52:p6` (`E6` Cyclist ma), `s02f06:p18` (`E6` Car ma `3,24×1,4×1,23 m`), `s02f27:p17` (`E3` Car `1,61×1,25 m`) → chạy `fix_lot.py --class Car --scale-l 1.16 --scale-w 1.16 --scale-h 1.16 --keep-base` trên `135` box `Car`, xuất `ket-qua/lo4_fixed.json` và `ket-qua/batch_report_sau_sua.json`.
  - `lo4` (Vòng 3, 2 lượt xác minh sau sửa): `s04f07:p16` (`OK`) và `s04f27:p5` (`OK`), cập nhật `rechecked` trong `ket-qua/fix_log.csv`.

## 2. Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Do P3 thực hiện trên `s04f19` | `ket-qua/prelabel_report.md` | Đối chiếu kết quả với Tùng, Phú |
| Lô của tôi ở vòng 1 | `lo3` có dấu hiệu `L-YAW` (`41,2%`); `lo4` bị `L-SIZE` trên `Car` (`0%` lọt Bảng 4.3) | `batch_report.json` | Mở tối đa 3 box/lô ở Vòng 2 để xác nhận trên camera/LiDAR |
| Lô của tôi ở vòng 2 | `lo3` là lỗi hỗn hợp (`E4`, `E1`, `E6`); `lo4` bị co nhỏ `Car` đồng loạt | `s01f33:p23` chỉ có xe không người; `s02f27:p17` Car `1,61×1,25 m` | Giữ `lo3` không xoay; sửa `lo4` `Car` bằng `fix_lot.py` (`scale 1.16`) |
| Lô của tôi ở vòng 3 | Phép sửa `lo4` đưa kích thước `Car` về chuẩn | `s04f07:p16` và `s04f27:p5` ôm vừa cụm điểm xe (`OK`) | Chốt QC ở T6 |
| Một cảnh báo của script mà tôi cho là nhầm | `median_dxy_car` (`0,88–1,23 m`) gây cờ `L-XY` giả trên cả 6 lô | Tia LiDAR chỉ quét mặt gần của xe dài ~4 m | Bỏ `median_dxy`, chỉ dùng `median_du` / `median_dv` trong `batch_checks.py` |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | `lo3` `s01f33:p23` (`Cyclist`) | Script chỉ báo lệch yaw `153,63°`, nhưng mở camera thấy chỉ là xe không người lái (`E4`) | Không xử lý bằng xoay yaw; ghi nhận lỗi sai class |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Không phải cảnh báo `L-YAW` nào cũng sửa được bằng `--dyaw`; ở `lo3` có cả `E4` và `E6` nên cần chốt `Hold`/`Rework` thay vì sửa đồng loạt.

## 3. Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào?**
   Lỗi cả lô lặp lại cùng hướng/cùng dấu trên đa số box của một class hoặc toàn lô (ví dụ `lo4` có **`L-SIZE`**: `135` box `Car` đều bị co nhỏ với trung vị `3,54 × 1,49 × 1,27 m` và `0%` lọt Bảng 4.3), còn lỗi một box chỉ xuất hiện cục bộ như `s02f06:p18` (`E6` box ma).
2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác?**
   Giữ phép sửa khi chỉ số mục tiêu về trong ngưỡng mà không làm tăng cờ khác, đồng thời 2 box mới xác minh đều tốt hơn: ở `lo4`, sau `scale 1.16 --keep-base`, trung vị `Car` tăng từ `3,54 × 1,49 × 1,27 m` (`0%` Bảng 4.3) lên **`4,11 × 1,72 × 1,48 m`** (`53%` Bảng 4.3), tổng cờ toàn bộ giảm từ `516` xuống `466`, và 2 box xác minh `s04f07:p16`, `s04f27:p5` đều `OK`.
3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   Chọn **`Hold`** (giữ nguyên đến lúc nộp) và ghi trường **`qc_shortfall`** trong **`ket-qua/diagnosis.json`** (cũng như nêu lý do trong `ket-qua/decision.md`).
