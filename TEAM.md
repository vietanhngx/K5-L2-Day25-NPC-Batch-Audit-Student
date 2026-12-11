# TEAM · Day 25

- Mã nhóm: PAT
- Lớp: L2

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 2A202603280 | Trần Anh Tùng | P1 | Hướng dẫn + QC: `audit_plan.md`, luật quyết định, nguyên nhân gốc, `qc.csv`, `decision.md`, `diagnosis.json`; giữ máy chung (đủ 6 lô); CVAT task lo1, lo2 |
| 2A202603095 | Việt Anh | P2 | Script: `batch_checks.py`, `batch_report.json`, `script_note.md`, chạy `fix_lot.py`, `lo<n>_fixed.json`, `batch_report_sau_sua.json`; CVAT task lo3, lo4 |
| 2A202603114 | Chu Thiên Phú | P3 | Nhật ký: `prelabel_report.md`, `audit_log.csv`, `fix_log.csv`, đếm ngân sách 40 lượt, `model_defect_report.md`, ≥ 3 phiếu `TK-*.md`; nhắc giờ, slide; CVAT task lo5, lo6 |

## Chia vòng

**Nhóm 3 người**

| Vòng | P1 | P2 | P3 |
| --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5, lo6 |
| 2 · Mở box và sửa | lo5, lo6 | lo1, lo2 | lo3, lo4 |
| 3 · Xác minh sau sửa | lo3, lo4 | lo5, lo6 | lo1, lo2 |

**Nhóm 4 người**

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

**Nhóm 5 người**

| Vòng | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

| Vai trò | Thành viên |
| --- | --- |
| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | P1 |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | P2 |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | P3 |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` | P1 |
| Thành viên thứ 5: nhắc giờ, đổi vòng, tên tệp, slide | P3 (nhóm 3 người, không có P5) |

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
