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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_240/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_240/frames_B.txt --config d14_240/best_config.json --gt d14_240/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
