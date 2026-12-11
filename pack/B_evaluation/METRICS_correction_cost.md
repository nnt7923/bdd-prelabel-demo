# Metric: công sửa nhãn ước tính (correction cost)

Tài liệu cho cả nhóm. Code: `evaluate_fseries.py` (stage `cost`). Tham số: `correction_cost.yaml`.

## 1. Câu hỏi metric trả lời

> Nếu người gán nhãn **bắt đầu từ pre-label của model** (các box có confidence ≥ τ) thay vì ảnh trống, cần bao nhiêu giây để sửa thành đúng GT? Tiết kiệm bao nhiêu so với **vẽ tất cả từ đầu**?

mAP đo chất lượng xếp hạng trên mọi ngưỡng. Metric này đo **công lao động** ở **một ngưỡng hiển thị τ**: đúng tình huống pre-label trong CVAT. Hai metric bổ sung cho nhau, không thay thế nhau.

Đây là **ước tính**: đếm số thao tác sửa rồi nhân với thời gian mỗi thao tác. Nó **không** phải số đo từ phiên gán nhãn thật.

## 2. Phân loại từng box (mỗi ảnh, thuật toán ghép cặp tham lam, kết quả xác định)

Đầu vào mỗi ảnh: pre-label có conf ≥ τ (box + lớp) và GT (box + lớp, kèm vùng ignore/crowd nếu có).

| Bước | Điều kiện ghép (box chưa được ghép) | Loại | Người gán nhãn phải làm |
|---|---|---|---|
| 1 | Cùng lớp, IoU ≥ 0,75 | **giữ** (`accept`) | nhìn, xác nhận |
| 1 | Cùng lớp, 0,5 ≤ IoU < 0,75 | **box lệch** (`adjust`) | kéo cạnh box |
| 2 | Khác lớp, IoU ≥ 0,75 | **sai lớp** (`reclass`) | đổi lớp |
| 2 | Khác lớp, 0,5 ≤ IoU < 0,75 | **sai lớp + lệch** (`reclass_adjust`) | đổi lớp và kéo cạnh |
| 3 | Bất kỳ lớp, 0,1 ≤ IoU < 0,5 | **box sai** (`redraw`) | xoá box sai, vẽ lại box đúng |
| 4 | Pre-label còn thừa, nằm ≥ 50 % trong vùng ignore/crowd | `ignored_pred` | chỉ nhìn (không tính là lỗi) |
| 4 | Pre-label còn thừa, còn lại | **box thừa** (`delete_fp`) | xoá |
| 5 | GT còn lại không có pre-label nào | **box thiếu** (`missing`) | vẽ mới |

Trong mỗi bước, các cặp được ghép theo IoU giảm dần. Mỗi box chỉ được ghép một lần. Bước 1 (cùng lớp) chạy trước bước 2, nên một box đúng lớp luôn được ưu tiên hơn một box khác lớp có IoU cao hơn.

Kiểm tra nhanh: `giữ + lệch + sai lớp + sai lớp&lệch + box sai + box thiếu = số box GT` (mọi GT được xử lý đúng một lần).

## 3. Công thức

Với thời gian mỗi thao tác (giây): t_xem, t_sửa, t_đổi, t_xoá, t_vẽ, t_ảnh:

```
Công_sửa(τ) =   t_xem  × giữ
              + t_sửa  × lệch
              + t_đổi  × sai_lớp
              + (t_đổi + t_sửa) × sai_lớp_và_lệch
              + (t_xoá + t_vẽ)  × box_sai
              + t_xoá  × box_thừa
              + t_xem  × ignored_pred
              + t_vẽ   × box_thiếu
              + t_ảnh  × số_ảnh

Công_vẽ_từ_đầu = t_vẽ × số_box_GT + t_ảnh × số_ảnh

Tiết_kiệm(τ)   = 1 − Công_sửa(τ) / Công_vẽ_từ_đầu
```

Viết gọn theo đề xuất ban đầu:

```
Công_sửa ≈ t_sửa × (box lệch) + (t_xoá + t_vẽ) × (box sai phải đánh lại) + t_vẽ × (box thiếu)
         + t_xoá × (box thừa) + t_đổi × (sai lớp) + t_xem × (box đúng)      ← phần "etc."
```

Tiết kiệm **âm** nghĩa là pre-label làm chậm hơn vẽ từ đầu: quá nhiều box thừa hoặc box sai.

## 4. Thời gian mỗi thao tác (`correction_cost.yaml`)

| Profile | t_xem | t_sửa | t_đổi | t_xoá | t_vẽ | t_ảnh |
|---|---:|---:|---:|---:|---:|---:|
| fast | 1,0 | 2,0 | 1,5 | 0,8 | 7,0 | 0 |
| **default** (bảng chính) | 1,6 | 3,5 | 2,0 | 1,0 | 7,0 | 0 |
| slow | 3,0 | 7,0 | 3,0 | 2,0 | 25,5 | 0 |

Nguồn:
- t_xem 1,6 s: xác minh một box (Papadopoulos et al., CVPR 2016).
- t_vẽ 7,0 s: vẽ box bằng *extreme clicking* (Papadopoulos et al., ICCV 2017).
- t_vẽ 25,5 s: vẽ kiểu truyền thống, có kiểm tra chất lượng (Su et al., 2012).
- **Các giá trị còn lại là giả định của nhóm.** Kiểm tra lại trích dẫn trước khi đưa vào báo cáo.

Ba profile dùng để kiểm tra độ nhạy. Kết luận chỉ đáng tin khi **thứ hạng giữa các model giữ nguyên ở cả ba profile**.

## 5. Chọn τ (ngưỡng hiển thị pre-label)

- Lưới τ = 0,05; 0,10; …; 0,90.
- Với **từng model** và **từng profile**, chọn τ cho Công_sửa nhỏ nhất **trên A500**, rồi dùng nguyên τ đó trên V.
- **V không bao giờ được dùng để chọn τ** (QĐ-003: dữ liệu đánh giá chỉ để chấm).
- τ là **ngưỡng inference**, không phải ngưỡng lọc nhãn lúc train. Đổi τ của F0 không biến F0 thành F1/F2/F3.

## 6. Ví dụ

**Một ảnh** (profile default), 10 box GT; pre-label cho: 5 giữ, 2 lệch, 1 sai lớp, 1 box sai, 2 box thừa; còn 1 GT bị thiếu.

```
Công_sửa = 1,6×5 + 3,5×2 + 2,0×1 + (1,0+7,0)×1 + 1,0×2 + 7,0×1
         = 8 + 7 + 2 + 8 + 2 + 7 = 34 s
Vẽ từ đầu = 7,0 × 10 = 70 s          → Tiết kiệm = 1 − 34/70 = 51,4 %
Kiểm tra: 5 + 2 + 1 + 0 + 1 + 1 = 10 = số GT ✓
```

**Kết quả thật: F2 trên V** (10.000 ảnh, 185.526 box GT, τ = 0,15 chọn trên A500, profile default), lấy từ `cost.json`:

| Loại | Số lượng | × giây | = giây |
|---|---:|---:|---:|
| giữ | 59.865 | 1,6 | 95.784 |
| lệch | 46.277 | 3,5 | 161.969,5 |
| sai lớp | 1.447 | 2,0 | 2.894 |
| sai lớp + lệch | 1.455 | 5,5 | 8.002,5 |
| box sai (xoá + vẽ) | 20.787 | 8,0 | 166.296 |
| box thừa | 39.120 | 1,0 | 39.120 |
| ignored_pred | 0 | 1,6 | 0 |
| box thiếu | 55.695 | 7,0 | 389.865 |
| **Tổng** | | | **863.931 s = 240,0 h** |

Vẽ từ đầu: 7,0 × 185.526 = 1.298.682 s = 360,7 h → **tiết kiệm 33,5 %**. Kiểm tra: 59.865 + 46.277 + 1.447 + 1.455 + 20.787 + 55.695 = 185.526 ✓.

Đọc bảng: 45 % chi phí còn lại là **vẽ box thiếu** (recall), 19 % là **sửa box lệch** (độ chính xác vị trí). Muốn giảm công sửa, ưu tiên tăng recall của student.

## 7. Giới hạn

- Thời gian cố định cho mọi box. Thực tế box nhỏ hoặc bị che khuất tốn công hơn, và người gán nhãn nhanh dần theo thời gian.
- Chưa tính thời gian **tìm** vật thể bị thiếu ngoài t_vẽ (t_ảnh = 0).
- Ngưỡng IoU (0,75 / 0,5 / 0,1) là quy ước của nhóm.
- GT của A500 không có vùng ignore, nên `ignored_pred` luôn bằng 0 trên A500. Trên V (file nhãn BDD 2018) cũng bằng 0, vì file này không có lớp ignore.
- **Hiệu chỉnh:** 2–3 người sửa khoảng 50 ảnh trong CVAT, bấm giờ từng loại thao tác, rồi thay số trong `correction_cost.yaml`. Sau đó chạy lại `--stage cost` và `--stage report`; không cần suy luận lại.

## 8. Chạy lại

```powershell
# đổi thời gian hoặc ngưỡng IoU trong correction_cost.yaml, rồi:
prelabel-YOLO/.venv/Scripts/python.exe source-tool/f-series/evaluate_fseries.py --stage cost   --runs-dir "prelabel-YOLO/Pseudo label/f_series_results_t1/runs" --out prelabel-YOLO/artifacts/f-series/eval_t1
prelabel-YOLO/.venv/Scripts/python.exe source-tool/f-series/evaluate_fseries.py --stage report --runs-dir "prelabel-YOLO/Pseudo label/f_series_results_t1/runs" --out prelabel-YOLO/artifacts/f-series/eval_t1
```
