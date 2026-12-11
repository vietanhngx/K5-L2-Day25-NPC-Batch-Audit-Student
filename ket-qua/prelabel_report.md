# Pre-label có tiết kiệm công không · Nhóm PAT

Frame Day 24 đã đo: s04f19 (lát L3 của Day 24, không thuộc 6 lô hôm nay) · bản CSV sau khi sửa: `local/t1_final.csv` · bản Day 24 v1: `local/day24_v1.csv` (gộp `r2_L1_K2.csv`, `r2_L2_K2.csv`, `r2_L3_K2.csv` theo SUBMISSION Day 24) · lệnh: `python scripts/prelabel.py cost … --frame s04f19`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | 15 | 3 | 3 | 3 | 5,4 |
| pre-label → Day 24 v1 | 11 | 3 | 7 | 4 | 7,6 |
| bản bạn sửa → Day 24 v1 | 13 | 4 | 4 | 1 | 4,2 |

Vẽ mới toàn bộ tốn 1 × số box. Sửa pre-label tiết kiệm được: bản tôi sửa có 21 box, vẽ mới tốn 21 công, sửa tốn 5,4 công, tiết kiệm 74%. Tôi xóa p12, p20, p21, hạ p17 (cao −0,41 m, đáy −0,32 m), xoay 180° hai box ngược đầu p2, p14 và thêm 2 Car, 1 Cyclist. Bản sửa còn cách v1 4,2 công, phần lớn là 4 box ngoài 30 m mà v1 bỏ theo phạm vi (1,2 công) và 1 Cyclist ở 24,4 m tôi bỏ sót (1,0 công); 4 box còn khác v1 trên ngưỡng sửa, lớn nhất là Car tôi thêm ở 19,6 m dài hơn v1 1,0 m. So với bản v1, vẽ mới tốn 18 công, sửa pre-label tốn 7,6 công, tiết kiệm 57,8%. Công lớn nhất đến từ 4 box phải thêm (4,0), rồi tới 3 box phải sửa (1,5) và 7 box phải xóa (2,1). Lưu ý: 5/7 box bị xóa nằm ngoài 30 m (30,1–41,9 m), bị bỏ vì guideline v1 Day 24 chỉ gán nhãn trong 30 m, không phải box ma; chỉ p20 (28,7 m) và p21 (27,8 m) bị xóa trong phạm vi.

Một lỗi `checks.py` bắt được: p2 (Car, score 0,95, cách 12,9 m) ngược đầu, lệch yaw 178° so với v1, cờ `E1/R_NGUOC_DAU`. Script cũng bắt đúng p14 (E1, lệch 177°) và p17 (E2, đáy cao hơn v1 0,38 m). Có 2 cờ sai: p6 và p16 bị gắn `E1/R_HUONG_TRUC` nhưng yaw khớp v1 (lệch 0°), nên 3/5 cờ đúng. · Một lỗi nó bỏ sót: cả 4 box thiếu (E5) mà v1 phải thêm, trong đó có 2 Cyclist (cách 12,3 m và 24,4 m). `checks.py` chỉ soát box đã có nên không thể bắt E5. Script chỉ soát 16/21 box vì bỏ qua box ngoài 30 m (`RANGE_M = 30`), và cũng không cờ p20, p21 là hai box v1 xóa trong phạm vi.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s04f19 | p1 | Car | 0,96 | Gần (8,5 m), v1 giữ nguyên: tâm lệch 0,10 m, yaw lệch 0°, đáy lệch 0,06 m |
| s04f19 | p4 | Car | 0,94 | 13,3 m, khớp v1 tuyệt đối (tâm, kích thước, yaw lệch 0) |
| s04f19 | p13 | Car | 0,88 | 18,7 m, khớp v1 tuyệt đối, không có cờ nào |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s04f19 | p2 | Car | 0,95 | Score cao nhưng ngược đầu 178° (E1): score không bảo đảm hướng |
| s04f19 | p17 | Car | 0,77 | Đáy cao hơn v1 0,38 m (E2, vượt ngưỡng 0,3 m) và chiều cao lệch 17% (E3) |
| s04f19 | p21 | Car | 0,60 | Score thấp nhất, cách 27,8 m (trong phạm vi 30 m) nhưng v1 xóa |

Tôi tin model ở Car trong khoảng 25 m về vị trí và kích thước: 12 box Car trong 25 m không box nào bị xóa, 9 giữ nguyên, không box nào lệch tâm quá 0,3 m (lớn nhất 0,26 m), chỉ p17 sai kích thước (cao lệch 17%, vượt ngưỡng E3 15%); 3 box phải sửa đều do hướng hoặc độ cao. Tôi không tin model về hướng xe (2 box ngược đầu dù score ≥ 0,86) và về Cyclist (model bỏ sót cả 2 Cyclist của frame).
