# Báo cáo nhóm · Day 25

- **Mã nhóm:** `PAT` · **Level / lớp:** `L2`
- **Phân công:** [TEAM.md](../../TEAM.md). P1 Trần Anh Tùng (kế hoạch, QC, quyết định; lô lo1, lo2), P2 Việt Anh (script; lô lo3, lo4), P3 Chu Thiên Phú (nhật ký, phiếu lỗi; lô lo5, lo6). Mỗi người giữ trọn lô CVAT của mình từ vòng 2 đến QC, hai người còn lại xác nhận (`audit_plan.md` thay đổi 4).
- **Bằng chứng:** [ket-qua/](../../ket-qua/): `batch_report.json`, `flags.csv`, `audit_log.csv` (23/40 lượt), `fix_log.csv`, `lo4_fixed.json`, `lo5_fixed.json`, `lo6_fixed.json`, `batch_report_sau_sua.json`, `qc.csv`, `decision.md`, `diagnosis.json`, `model_defect_report.md`, `tickets/TK-1..TK-4`.

## 1. Bảng 6 batch

| Lô | Chẩn đoán ban đầu (script) | Mở box (lượt) | Phép sửa giữ lại | Sau sửa | QC (OK / mẫu, lỗi chính) | Quyết định · nguyên nhân gốc |
|---|---|---:|---|---|---|---|
| lo1 | Cờ `L-Z` Cyclist (−1,183 so với REF −1,56) | 4 | Không (bỏ bản sửa tay job 69 vì xóa quá tay 152/220 box) | Cyclist chỉ +0,209 m so với đất, nổi theo cảnh s03 như lo3, lo4 → `L-NONE` | 5/11; 4 E2 lệch hai chiều, 2 E6 | Release · model |
| lo2 | Không luật nào bật | 0 | Không | `L-NONE`; Car +0,079 m, Car ngang 3% | 9/10; 1 E2 | Release |
| lo3 | `L-YAW` 41% Cyclist ngược | 3 | Không | 3 Cyclist bị cờ: 1 là xe (E4), 1 box ma (E6), chỉ 1 ngược thật → bác `L-YAW` | 5/10; 4 E6 Car ngang | Release · model |
| lo4 | `L-SIZE` Car 3,54 × 1,49 × 1,27 m, 0% trong Bảng 4.3 | 5 | Car `--scale 1,16 --keep-base` (135 box) | 4,11 × 1,72 × 1,48 m, 53% (5 lô kia 51–69%); 2 box xác minh OK | 6/8; 2 E6 Car ngang | Release · quy trình |
| lo5 | `L-Z` / `L-SIZE` Pedestrian +0,494 m (n=10) | 6 | Xóa 6 Pedestrian ma trên cành cây | `L-NONE` | 5/10; 5 E6 | Release · model |
| lo6 | `L-Z` mọi class: Car +0,518 m, Cyclist +0,555 m | 5 | `--dz -0,45` (192 box); xóa 1 Cyclist ma | Car +0,068 m, Cyclist +0,105 m (5 lô kia +0,079 / +0,116) | 3/11; 8 E6 | Release · quy trình |

QC: seed `PAT`, 60 box (`decision.md`). Hai lỗi cả lô thật là **lo4 `L-SIZE`** và **lo6 `L-Z`**, chỉ riêng lô đó mắc và tách hẳn khỏi 5 lô kia; cả hai đã sửa và xác minh lại trên box khác. Các cờ còn lại (lo1 `L-Z`, lo3 `L-YAW`, lo5 `L-Z`) là báo nhầm hoặc do box lẻ.

## 2. Lỗi model (T5)

Chi tiết ở `model_defect_report.md` và 4 phiếu:

- **TK-1** lo6 nâng 0,5 m cả lô (quy trình, đã sửa).
- **TK-2** Pedestrian/Cyclist ma trên cành cây: 7/7 box nằm cao mà nhóm mở đều là cây; trùng ĐX-01 của Day 24.
- **TK-3** Car ma nằm ngang ngoài lòng đường: 24–33% Car ở lo1, lo3–lo6 lệch > 30° so với trục ego, so với 4% ở nhãn người Day 24; score trung vị 0,29–0,32 so với 0,58–0,79 ở Car dọc. Đây là lỗi lặp nhiều nhất trong QC.
- **TK-4** lo6 box lệch ngang thân xe (lỗi lẻ).

## 3. Luật quyết định

Nhóm giữ bảng Release / Hold / Rework của README. `qc_sample.py summary` gợi ý Rework cho lo1, lo3, lo5, lo6 vì một mã lặp trên 30% mẫu, nhưng các mã đó (E6 Car ngang, box ma trên cây; E2 lệch hai chiều ở lo1) là lỗi lẻ của model, có ở mọi lô, không phải độ lệch cùng dấu riêng một lô. Nên cả 6 lô Release; lý do từng lô ở `decision.md`, `audit_plan.md` thay đổi 8.

## 4. Kết luận sau phản biện và điều nhóm bỏ sót

- **QC chủ yếu chấm bằng số liệu nhãn:** chỉ 4/60 box xem trực tiếp trên CVAT; tiêu chí (số điểm LiDAR, đáy so với đất, hướng so với trục ego, Bảng 4.3) ghi ở `decision.md`. Không chấm được E1, E4 khi chưa xem camera.
- **Car ma nằm ngang chưa xóa** khỏi tệp cuối vì chưa mở từng box; đây là phần lớn lỗi còn lại trong mẫu QC. Nếu được làm lại, nhóm dùng lượt còn lại (17/40) để mở 2–3 Car ngang mỗi lô rồi mới quyết định xóa theo luật.
- **lo1, lo2 thiếu nhật ký:** lo2 không có lượt mở box nào được ghi; lo1 sửa tay trên CVAT không ghi từng dòng nên bị bỏ (`audit_plan.md` thay đổi 5, 10). Kết luận hai lô này dựa vào số liệu script và so sánh chéo.
- **lo6 `L-YAW` (38,5%) chưa xem camera**, xét giống lo3 nhưng chưa có bằng chứng riêng.
- **Script không bắt được box bị thiếu (E5)**, như đã thấy ở T1.
- **Kế hoạch push trễ** (17:26 so với 15:00) và chia vòng khác bảng trong `TEAM.md`; mọi thay đổi ghi ở `audit_plan.md` mục 5.
- **MSSV:** `TEAM.md` ghi 5 số cuối vì `labkit` chỉ nhận MSSV toàn chữ số; MSSV đầy đủ có dạng `2A2026xxxxx`.
- Chưa đối chiếu với đáp án T7.
