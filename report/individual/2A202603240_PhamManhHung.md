# Báo cáo Day 14 — Phạm Mạnh Hùng — 2A202603240

- Mã học viên dùng với `--student`: 240
- `seed_tag` trong `frames_A.txt`: 393590736f

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (dự đoán tăng lên khoảng 0.3 - 0.4, hoặc kết hợp tăng `min_points=5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi quan sát ảnh BEV và trực tiếp sửa 3 frame tập A trên CVAT, tôi nhận thấy mô hình gốc sinh ra rất nhiều box thừa/box ảo do nhiễu nền và các cụm điểm thưa (tổng số lượng box ban đầu lên tới 95 box, trong khi nhãn chuẩn chỉ còn 55 box). Dù vẫn có một số box bị bỏ sót hoặc bị lệch/sai hướng, lượng box thừa áp đảo hoàn toàn. Do đó, việc nâng `score_thr` (và `min_points`) sẽ giúp tự động lọc bỏ phần lớn các box thừa này mà ít ảnh hưởng đến các xe thật ở cự ly gần, qua đó giảm chi phí và công sửa nhiều nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 54 | 13 | 3 | 30.7 |
| `best_config.json` | 8 | 21 | 2 | 24.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5`
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s01f49: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 13.6 (tốt nhất có thể 12.6)
  s02f40: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.2 (tốt nhất có thể 2.5)
  s05f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.3 (tốt nhất có thể 8.1)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình khá ổn định khi 2/3 frame đều chọn `score_thr=0.5`, frame còn lại (s02f40) chọn `score_thr=0.4` cũng tiệm cận 0.5. Sự chênh lệch chi phí so với oracle (tốt nhất có thể) trên từng frame là nhỏ. Tôi chọn cấu hình này vì nó giúp giải quyết đúng vấn đề nhức nhối nhất là box thừa, giảm số thao tác xóa từ 54 xuống 8 box.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_240/compare/s02f40.jpg)

- `scripts/pp_compare.py` báo giảm 21% công sửa trên tập A (từ 30.7 xuống 24.4).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 là ĐÚNG. Tham số `score_thr` tăng lên 0.5 đã giúp giảm mạnh số hộp cần xóa từ 54 hộp xuống còn 8 hộp (giảm 46 lần xóa box thừa). Dù số box cần thêm tăng từ 13 lên 21 (do lọc bớt một số vật thể biên bị phạt 1.0 điểm/hộp), mức tiết kiệm từ việc không phải xóa 46 box rác đã bù đắp hoàn toàn, giúp tổng công sửa giảm 21%.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_240/frames_B.txt --config d14_240/best_config.json --gt d14_240/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 22 | 11 | 2 | 18.6 |

- Loại box tốn công sửa nhất ở tập B: Các box bị mô hình bỏ sót cần vẽ thêm bằng tay (11 box thêm tốn 11.0 điểm chi phí, chiếm tới gần 60% tổng chi phí sửa 18.6, do trọng số của thao tác thêm là 1.0/hộp so với xóa 0.3/hộp và sửa 0.5/hộp). Các đối tượng cần thêm chủ yếu là người đi bộ, người đi xe máy/xe đạp hoặc xe bị che khuất một phần ở xa mà mô hình sau khi nâng ngưỡng score_thr=0.5 đã lọc mất.

## 5. Giới hạn

- **Độ lệch miền dữ liệu và lớp đối tượng**: Mô hình PointPillars được pre-train trên KITTI (LiDAR 64 tia chỉ quét phía trước và chỉ có 3 lớp: Car, Cyclist, Pedestrian). Khi áp dụng sang xe VF với cấu hình LiDAR và cảm biến khác, mô hình không tự nhận diện được Truck/Bus (phải dựa vào luật kích thước hậu xử lý) và dễ bỏ sót người đi bộ, người đi xe máy/xe đạp ở cự ly xa hoặc bị che khuất.
- **Kích thước tập tinh chỉnh (Tune Set) nhỏ**: Tập A chỉ gồm 3 frame nên việc quét lưới tham số (sweep) rất dễ dẫn đến hiện tượng quá khớp (overfit) vào đặc thù của 3 frame này, chưa thể đại diện hoàn toàn cho độ đa dạng của toàn bộ các sequence ngoài thực tế.
- **Công thức chi phí mang tính xấp xỉ**: Công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` là trọng số ước lượng thực nghiệm, chưa phản ánh đúng 100% thời gian thực tế khi thao tác trên CVAT 3D (ví dụ việc căn chỉnh chuẩn góc quay yaw và kích thước dài/rộng/cao của một cuboid phức tạp có thể mất nhiều thời gian hơn việc xóa hoặc vẽ một hộp đơn giản).
