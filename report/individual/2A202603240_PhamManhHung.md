# Báo cáo Day 14 — Phạm Mạnh Hùng — 2A202603240

- Mã học viên dùng với `--student`: 240
- `seed_tag` trong `frames_A.txt`: 393590736f

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (dự đoán tăng lên khoảng 0.3 - 0.4, hoặc kết hợp tăng `min_points=5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi quan sát ảnh BEV và trực tiếp sửa 3 frame tập A trên CVAT, tôi nhận thấy mô hình gốc sinh ra rất nhiều box thừa/box ảo do nhiễu nền và các cụm điểm thưa (tổng số lượng box ban đầu lên tới 95 box, trong khi nhãn chuẩn chỉ còn 55 box). Dù vẫn có một số box bị bỏ sót hoặc bị lệch/sai hướng, lượng box thừa áp đảo hoàn toàn. Do đó, việc nâng `score_thr` (và `min_points`) sẽ giúp tự động lọc bỏ phần lớn các box thừa này mà ít ảnh hưởng đến các xe thật ở cự ly gần, qua đó giảm chi phí và công sửa nhiều nhất.

## 2. Tập A: sửa tay và tune

### 2.1. Bảng tổng hợp công sửa trên tập A (3 frame: `s01f49`, `s02f40`, `s05f44`)

| Cấu hình | Dự đoán ($\le 50\text{ m}$) | Khớp (Match) | Xóa (Delete) | Thêm (Add) | Sửa (Edit) | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| Gốc (`score_thr=0.1, min_points=0`) | 95 | 41 | 54 | 13 | 3 | **30.7** |
| `best_config.json` (`score_thr=0.5, min_points=0`) | 41 | 33 | 8 | 21 | 2 | **24.4** |

### 2.2. Chi tiết từng frame của tập A (Cấu hình gốc vs. Cấu hình đã tune)

| Frame | GT ($\le 50\text{ m}$) | Gốc: Dự đoán / Khớp | Gốc: Xóa / Thêm / Sửa | Chi phí gốc | Tuned: Dự đoán / Khớp | Tuned: Xóa / Thêm / Sửa | Chi phí tuned | Chênh lệch |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `s01f49` | 25 | 36 / 17 | 19 / 8 / 1 | 14.2 | 14 / 12 | 2 / 13 / 0 | 13.6 | -0.6 (-4.2%) |
| `s02f40` | 8 | 34 / 8 | 26 / 0 / 0 | 7.8 | 12 / 7 | 5 / 1 / 0 | 2.5 | -5.3 (-67.9%) |
| `s05f44` | 21 | 25 / 16 | 9 / 5 / 2 | 8.7 | 15 / 14 | 1 / 7 / 2 | 8.3 | -0.4 (-4.6%) |
| **Tổng** | **54** | **95 / 41** | **54 / 13 / 3** | **30.7** | **41 / 33** | **8 / 21 / 2** | **24.4** | **-6.3 (-20.5%)** |

- **Phân tích lỗi của mô hình gốc trên tập A theo lớp**:
  - **Box thừa cần xóa (54 box)**: Gồm `Car` (33 box), `Cyclist` (19 box) và `Pedestrian` (2 box). Rất nhiều cụm điểm của bụi cây, dải phân cách, cột biển báo hoặc nhiễu mặt đường bị mô hình gốc (ở ngưỡng `score_thr=0.1`) bắt nhầm thành `Car` và `Cyclist` (đặc biệt ở frame `s02f40` có tới 26/34 box là giả dương tính).
  - **Box sót cần thêm (13 box)**: Gồm `Cyclist` (6 box), `Car` (4 box), `Truck` (2 box) và `Pedestrian` (1 box). Các xe máy/xe đạp ở xa có ít điểm phản xạ LiDAR và xe tải (`Truck`) không có trong tập nhãn KITTI bị bỏ sót.
  - **Box cần sửa (3 box)**: 1 box `Car` ở `s01f49` (BEV IoU = 0.45, lệch kích thước/tâm), 1 box `Car` ở `s05f44` (BEV IoU = 0.71, lệch hướng/kích thước) và 1 box ở `s05f44` bị dự đoán là `Car` nhưng nhãn thực tế là `Truck` (BEV IoU = 0.53, phải đổi lớp và kéo lại kích thước).

### 2.3. Kết quả quét lưới 15 cấu hình (`sweep.csv`) và đánh giá Leave-One-Out

| Hạng | `score_thr` | `min_points` | Chi phí tổng | Xóa | Thêm | Sửa | `s01f49` | `s02f40` | `s05f44` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | **0.5** | **0** | **24.40** | 8 | 21 | 2 | 13.6 | 2.5 | 8.3 |
| 2 | 0.5 | 5 | 24.40 | 8 | 21 | 2 | 13.6 | 2.5 | 8.3 |
| 3 | 0.5 | 10 | 24.40 | 8 | 21 | 2 | 13.6 | 2.5 | 8.3 |
| 4 | 0.4 | 0 | 26.30 | 26 | 17 | 3 | 12.6 | 5.2 | 8.5 |
| 5 | 0.4 | 5 | 26.30 | 26 | 17 | 3 | 12.6 | 5.2 | 8.5 |
| 6 | 0.4 | 10 | 26.30 | 26 | 17 | 3 | 12.6 | 5.2 | 8.5 |
| 7 | 0.3 | 10 | 26.80 | 41 | 13 | 3 | 13.0 | 5.7 | 8.1 |
| 8 | 0.3 | 5 | 27.70 | 44 | 13 | 3 | 13.0 | 6.3 | 8.4 |
| 9 | 0.3 | 0 | 28.30 | 46 | 13 | 3 | 13.0 | 6.6 | 8.7 |
| 10 | 0.1 | 10 | 28.90 | 48 | 13 | 3 | 14.2 | 6.6 | 8.1 |

- **Tham số đã đổi trong `best_config.json`**: `score_thr: 0.1 -> 0.5` (giữ `min_points: 0`). Nhận thấy ở mức `score_thr >= 0.4`, việc tăng `min_points` từ 0 lên 5 hoặc 10 không làm thay đổi kết quả vì các box đạt độ tự tin $\ge 0.4$ đều đã chứa từ 10 điểm LiDAR trở lên.
- **Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra)**:
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f49: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 13.6 (tốt nhất có thể 12.6)
    s02f40: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.2 (tốt nhất có thể 2.5)
    s05f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.3 (tốt nhất có thể 8.1)
  ```
- **Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó**:
  - Cấu hình đạt **độ ổn định tốt**: Khi kiểm thử chéo Leave-One-Out, ở 2/3 lượt (`s01f49` và `s05f44`), cấu hình được chọn trên 2 frame còn lại đều hội tụ về `{'score_thr': '0.5', 'min_points': '0'}` với mức chi phí sát mức tối ưu tuyệt đối (oracle): `8.3` so với `8.1` trên `s05f44` (chỉ lệch 0.2 điểm) và `13.6` so với `12.6` trên `s01f49` (lệch 1.0 điểm).
  - Ở lượt bỏ riêng `s02f40` ra, hai frame còn lại (`s01f49` + `s05f44`) có tổng chi phí tại `score_thr=0.4` là $12.6 + 8.5 = 21.1$ (thấp hơn một chút so với $13.6 + 8.3 = 21.9$ của `score_thr=0.5`), nên thuật toán chọn `score_thr=0.4`, đạt chi phí `5.2` trên `s02f40` (vẫn giảm mạnh so với `7.8` của cấu hình gốc).
  - **Lý do tôi quyết định chọn `best_config.json` (`score_thr=0.5, min_points=0`)**: Cấu hình này giảm số lượng box thừa từ 54 xuống chỉ còn 8 box trên tập A, giúp giao diện 3D của CVAT thoáng đãng, không bị rối mắt bởi hàng chục cuboid chồng chéo, đồng thời đạt tổng chi phí sửa thấp nhất (24.4).

## 3. Trước/sau (bước 8)

### 3.1. Hình ảnh trực quan hóa BEV 52m Trước (trái) và Sau khi Tune (phải)

*Chú giải màu trên ảnh BEV: **Xanh lá** = Khớp chuẩn (giữ nguyên) · **Vàng** = Khớp vị trí nhưng cần sửa (lớp/tâm/kích thước/yaw) · **Đỏ** = Box thừa (cần xóa) · **Xanh dương** = Vật thể thật bị sót (cần vẽ thêm).*

![So sánh frame s02f40](../../d14_240/compare/s02f40.jpg)
*Hình 1: Frame `s02f40` — Chi phí sửa giảm mạnh từ 7.8 xuống 2.5 (-67.9%) nhờ loại bỏ 21/26 box đỏ (box thừa).*

![So sánh frame s01f49](../../d14_240/compare/s01f49.jpg)
*Hình 2: Frame `s01f49` — Chi phí sửa giảm từ 14.2 xuống 13.6 (xóa giảm từ 19 xuống 2 box, thêm tăng từ 8 lên 13 box).*

![So sánh frame s05f44](../../d14_240/compare/s05f44.jpg)
*Hình 3: Frame `s05f44` — Chi phí sửa giảm từ 8.7 xuống 8.3 (xóa giảm từ 9 xuống 1 box, thêm tăng từ 5 lên 7 box).*

### 3.2. Phân tích kết quả đối chiếu với dự đoán ở Bước 5b

- `scripts/pp_compare.py` báo **giảm 21% công sửa trên tập A** (tổng chi phí giảm từ **30.7** xuống **24.4**, tiết kiệm **6.3 điểm chi phí**).
- **Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa**:
  - Dự đoán ở Mục 1 của tôi là **ĐÚNG** về tham số chủ đạo (`score_thr` là tham số quyết định giảm công sửa nhiều nhất) cũng như bản chất mất cân đối giữa box thừa và box sót của mô hình gốc.
  - **Giải thích định lượng bằng công thức chi phí** ($\text{Cost} = 0.3 \times \text{Xóa} + 1.0 \times \text{Thêm} + 0.5 \times \text{Sửa}$):
    - **Thao tác Xóa (Delete)**: Giảm từ **54 box** xuống **8 box** (giảm được **46 box thừa**), giúp tiết kiệm $46 \times 0.3 = \mathbf{13.8}$ điểm chi phí.
    - **Thao tác Sửa (Edit)**: Giảm từ **3 box** xuống **2 box**, tiết kiệm thêm $1 \times 0.5 = \mathbf{0.5}$ điểm chi phí.
    - **Thao tác Thêm (Add)**: Tăng từ **13 box** lên **21 box** (do nâng `score_thr` lên `0.5` làm lọc mất thêm 8 vật thể thật có điểm tự tin nằm trong khoảng $[0.1, 0.5)$), làm phát sinh thêm $8 \times 1.0 = \mathbf{8.0}$ điểm chi phí.
    - **Tổng hợp lại**: Mức tiết kiệm từ việc lọc bỏ 46 box thừa và giảm 1 box sửa ($13.8 + 0.5 = 14.3$ điểm) lớn hơn nhiều so với chi phí phát sinh do phải vẽ thêm 8 box ($8.0$ điểm), mang lại mức giảm ròng $14.3 - 8.0 = \mathbf{6.3}$ điểm chi phí (tương ứng **-20.52%**, làm tròn **21%**).
  - Điểm khác biệt nhỏ so với dự đoán ban đầu là ngưỡng tối ưu thực tế đạt ở `score_thr=0.5` (cao hơn một chút so với khoảng `0.3 - 0.4` tôi ước lượng), và khi `score_thr` đã ở mức `0.4 - 0.5` thì `min_points=5` không tạo thêm khác biệt vì mọi box có `score >= 0.4` đều đã có mật độ điểm dày ($\ge 10$ điểm).

## 4. Tập B

### 4.1. Tổng hợp số đo công sửa Tập B (12 frame)

Số đo từ `scripts/pp_prelabel.py --frames d14_240/frames_B.txt --config d14_240/best_config.json --gt d14_240/ref_B.json`:

| Tổng GT ($\le 50\text{ m}$) | Tổng dự đoán ($\le 50\text{ m}$) | Khớp (Match) | Xóa (Delete) | Thêm (Add) | Sửa (Edit) | Tổng chi phí | Trung bình / frame |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 135 | 146 | 124 | **22** | **11** | **2** | **18.6** | **1.55** |

### 4.2. Bảng chi tiết từng frame trên Tập B (12 frame từ 4 sequence)

| Frame | GT (tổng / $\le 50\text{ m}$) | Dự đoán ($\le 50\text{ m}$) | Khớp (Match) | Xóa ($0.3$) | Thêm ($1.0$) | Sửa ($0.5$) | Chi phí frame |
|---|---:|---:|---:|---:|---:|---:|---:|
| `s01f11` | 13 / 13 | 14 | 12 | 2 | 1 | 0 | 1.6 |
| `s01f30` | 12 / 12 | 11 | 11 | 0 | 1 | 0 | 1.0 |
| `s01f59` | 14 / 14 | 19 | 14 | 5 | 0 | 0 | 1.5 |
| `s02f01` | 7 / 7 | 9 | 6 | 3 | 1 | 0 | 1.9 |
| `s02f16` | 15 / 15 | 15 | 13 | 2 | 2 | 0 | 2.6 |
| `s02f31` | 9 / 9 | 10 | 8 | 2 | 1 | 1 | 2.1 |
| `s03f01` | 14 / 14 | 13 | 12 | 1 | 2 | 0 | 2.3 |
| `s03f32` | 4 / 4 | 6 | 3 | 3 | 1 | 0 | 1.9 |
| `s03f59` | 9 / 8 | 9 | 7 | 2 | 1 | 0 | 1.6 |
| `s04f03` | 16 / 16 | 15 | 15 | 0 | 1 | 1 | 1.5 |
| `s04f27` | 17 / 15 | 16 | 15 | 1 | 0 | 0 | 0.3 |
| `s04f51` | 11 / 8 | 9 | 8 | 1 | 0 | 0 | 0.3 |
| **Tổng (12 frame)** | **141 / 135** | **146** | **124** | **22** | **11** | **2** | **18.6** |

### 4.3. Phân tích loại box tốn công sửa nhất ở Tập B

- **Xét theo loại thao tác trong công thức chi phí**:
  - **Box bị sót cần vẽ thêm mới (Add — 11 box)** chiếm tỷ trọng chi phí lớn nhất: $11 \times 1.0 = \mathbf{11.0}$ điểm (chiếm **59.1%** tổng chi phí `18.6`). Trong 11 box cần thêm này gồm: **4 `Bus`**, **2 `Truck`**, **4 `Car`** và **1 `Cyclist`**.
  - **Box thừa cần xóa (Delete — 22 box)** tốn $22 \times 0.3 = \mathbf{6.6}$ điểm (chiếm **35.5%** tổng chi phí), gồm **12 box `Car`** và **10 box `Cyclist`** dự đoán thừa.
  - **Box cần tinh chỉnh (Edit — 2 box)** tốn $2 \times 0.5 = \mathbf{1.0}$ điểm (chiếm **5.4%** tổng chi phí), gồm 1 box `Car` ở `s02f31` (IoU = 0.85) và 1 box `Car` ở `s04f03` (IoU = 0.83).
- **Xét theo đặc điểm đối tượng tốn công sửa thực tế nhất trên CVAT**:
  1. **Xe cỡ lớn (`Bus` — 4 box và `Truck` — 2 box, chiếm 6/11 box thêm)**: Mô hình PointPillars huấn luyện trên KITTI không có lớp `Bus` và `Truck`. Khi gặp xe buýt hoặc xe tải dài trên đường Việt Nam, mô hình hoặc bỏ sót, hoặc chỉ dự đoán một hộp `Car` nhỏ chụp lên một phần đầu/đuôi xe. Khi sửa trên CVAT, vì hộp `Car` ngắn có BEV IoU $< 0.3$ so với toàn thân xe buýt/xe tải dài, bộ chấm tính đây là 1 thao tác xóa box `Car` sai và 1 thao tác thêm box `Bus`/`Truck` mới. Việc căn chỉnh kích thước $(l, w, h)$ và góc `yaw` cho xe lớn bị khuất điểm LiDAR ở mặt khuất tốn nhiều thời gian nhất.
  2. **Các box `Cyclist` giả dương tính (10 box xóa) và xe ở xa/bị che khuất (4 `Car`, 1 `Cyclist` thêm)**: Các cụm điểm cây xanh, biển báo hoặc người ngồi trên xe máy ở cự ly 30–50 m dễ bị mô hình nhầm với `Cyclist`, buộc người gán nhãn phải đối chiếu kỹ với 7 góc ảnh camera trước khi quyết định xóa hoặc vẽ thêm.

## 5. Giới hạn

- **1. Độ lệch miền dữ liệu (Domain Shift) giữa KITTI và VF LiDAR**:
  - Mô hình PointPillars upstream được huấn luyện trên tập dữ liệu KITTI (LiDAR Velodyne 64 tia, chỉ quét góc $90^\circ$ phía trước tại đường phố Đức với chỉ 3 lớp: `Car`, `Pedestrian`, `Cyclist`).
  - Khi áp dụng sang dữ liệu VF tại Việt Nam (phải ghép 4 lượt xoay $90^\circ$ để phủ $360^\circ$, mật độ giao thông xe máy/xe buýt/xe tải cao, chiều cao lắp đặt cảm biến và phân bố cường độ phản xạ `intensity` khác biệt), mô hình không có khả năng nhận diện trực tiếp `Truck` và `Bus`. Luật hậu xử lý dựa trên ngưỡng kích thước (`truck_l_min`, `bus_l_min`) chỉ phát huy tác dụng nếu regressor của mô hình ước lượng được hộp đủ dài, nhưng thực tế regressor của KITTI đã bị thiên lệch (bias) về kích thước xe con ($\approx 4.2\text{ m}$), dẫn đến việc cả 4 `Bus` và 2 `Truck` trong tập B đều phải can thiệp thủ công.
- **2. Kích thước tập tinh chỉnh (Tuning Set A) rất nhỏ (chỉ 3 frame)**:
  - Việc quét lưới tham số (`sweep`) chỉ dựa trên 3 frame (`s01f49`, `s02f40`, `s05f44`) chịu phương sai mẫu lớn. Ví dụ frame `s02f40` chỉ có 8 vật thể thật nhưng có tới 26 box thừa, kéo ngưỡng tối ưu chung lên mức cao (`score_thr=0.5`).
  - Dù kết quả áp dụng sang 12 frame tập B đạt hiệu quả rất khả quan (tỷ lệ khớp 124/135 box GT, chi phí trung bình chỉ 1.55/frame), trên một tập dữ liệu sản xuất quy mô hàng nghìn frame với nhiều điều kiện thời tiết/mật độ giao thông khác nhau, việc chọn ngưỡng quá cao (`0.5`) có nguy cơ làm giảm Recall đối với lớp `Pedestrian` và `Cyclist` ở xa. Ngoài ra, dùng cùng một `score_thr=0.5` chung cho cả 3 lớp chưa tối ưu bằng việc tách ngưỡng riêng (`thr_car`, `thr_cyc`, `thr_ped`) vì `Pedestrian`/`Cyclist` thường có điểm tự tin (confidence score) thấp hơn `Car`.
- **3. Khoảng cách giữa công thức chi phí lý thuyết và công sức gán nhãn thực tế**:
  - Công thức $\text{Cost} = 0.3 \cdot \text{Xóa} + 1.0 \cdot \text{Thêm} + 0.5 \cdot \text{Sửa}$ chỉ tính trong bán kính $50\text{ m}$ và coi mọi thao tác cùng loại có chi phí cố định như nhau.
  - Trên thực tế khi thao tác với CVAT 3D editor:
    - Một box được tính là "Khớp không cần sửa" (BEV IoU $\ge 0.3$, lệch tâm $\le 0.3\text{ m}$, lệch kích thước $\le 0.2\text{ m}$, lệch phương trục dài $\le 10^\circ$) vẫn cần người gán nhãn kiểm tra lại cao độ đáy hộp ($z$) sát mặt đường và hướng đầu xe (vì hai góc lệch nhau $180^\circ$ có cùng phương trục dài trong công thức chấm nhưng trên CVAT vẫn phải xoay đúng chiều mũi tên hướng di chuyển theo Guideline Day 13).
    - Thao tác kiểm tra để quyết định xóa một box ở xa (phải phóng to point cloud và nhìn sang các ảnh camera phụ để chắc chắn không phải vật thể thật) đôi khi tốn thời gian không kém việc chỉnh sửa một box ở gần. Do đó, chỉ số chi phí sửa là thước đo tương đối hữu ích để so sánh các cấu hình pre-label, chứ không được quy đổi trực tiếp thành "tiết kiệm X% giờ công thực tế".
