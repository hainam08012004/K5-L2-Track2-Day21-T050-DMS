# Báo cáo QC & Xử lý ca khó — Day 21 DMS (Nhóm `g03` · Đội #050)

* **Phiên bản áp dụng**: `CVAT 2.74.1`, `dms_lab 1.1.0`, `guideline dms-lab-v1.1`.
* **Phạm vi gói dữ liệu**: `driver_id=drv-g03`, trọn bộ 3 clip 16 giây (`30 fps`, `480` frame/clip: `g03-c1`, `g03-c2`, `g03-c3`) và 12 ảnh landmark (9 ảnh tổng hợp + 3 ảnh thật từ dataset LaPa).

---

## 1. Số liệu kiểm tra Before / After (toàn lô 3 clip, 12 ảnh)

| Chỉ số (`dms_lab check`) | Lượt 1 (`before`) | Lượt 2 (`after`) | Biến động |
|---|---:|---:|---|
| Số clip video / frame state | 3 / 1.440 | 3 / 1.440 | Đủ 100% coverage (`issues=0`) |
| Số ảnh / mặt / điểm landmark | 12 / 12 / 600 | 12 / 12 / 600 | Đủ 100% coverage |
| Sự kiện (`events.csv`) | 5 (`3` confirmed, `1` pending, `1` error) | 4 (`3` confirmed, `1` pending) | Đã bỏ 1 event sai ngưỡng ở `c2` |
| Tổng số flag (`flags_total`) | **7** | **5** | Giảm 2 flag lỗi thực |
| `blocker` | **0** | **0** | Không có blocker |
| `error` | **2** | **0** | Đã xử lý triệt để (`2 -> 0`) |
| `review` | 5 | 5 | Đã rà soát đủ 5/5 vào `review_log.csv` |

### Các lỗi thực đã phát hiện, xác nhận và xử lý từ `before` → `after`
1. **`g03-c2` (`phone_event`, frame `9..29`, `21` frame)**:
   * `EVENT_STATE_CONFLICT-a78d443f42` (`error`): `phone_event=true` ở `9..29` trong khi `gaze=road` (`gaze!=phone`).
   * `EVENT_DURATION-0da2a00ab2` (`error`): độ dài `21` frame (`0.70 s`) nhỏ hơn ngưỡng sự kiện `phone` (`>= 1 s`, tức `>= 30` frame ở `30 fps`).
   * **Xử lý**: Đối chiếu lại trên CVAT xác nhận không có bằng chứng nhìn điện thoại ở `9..29` (sự kiện thật nằm ở `99..128` dài `30` frame). Đạt sửa `phone_event=false` cho `9..29` ở bản `after`, xóa sạch cả 2 lỗi (`error: 2 -> 0`).

---

## 2. Đo đồng thuận Overlap (`g03-c1` Oanh vs `g03-c1-r2` Nam)

Kết quả chạy `python -m dms_lab compare --ref work/final_after --pred work/overlap --intersect` (`submission/qc/agreement.json`):
* **State (`480` frame)**: `frame_error_rate = 0.0`, đồng thuận `1.0` trên toàn bộ 9 trường (`eye_left`, `eye_right`, `eye`, `mouth`, `head`, `gaze`, `yawn_event`, `eyes_closed_event`, `phone_event`). Riêng `eye` và `eyes_closed_event` có `24` frame `unknown` (`review_reason=asymmetric`) được tách khỏi mẫu số đánh giá hiệu lực (`n = 456`) theo quy tắc lab.
* **Event (`eyes_closed`)**: `TP=1, FP=0, FN=0, F1=1.0` ở khoảng `18..33` (`16` frame, `tIoU=1.0`). Đoạn chạm biên `467..479` (`13` frame, `partial_end=1`) ở trạng thái `pending` trên cả hai bản nên được loại khỏi tập positive.
* **Landmark (`3` ảnh tổng hợp `c1`, `150` điểm)**: `faces_matched=3`, `missing=0`, `point_errors=0`, `NME=0.0`.
* **Phân xử & ghi chú minh bạch**: Cả bản `c1` của Oanh và `c1-r2` của Nam cùng xuất phát từ pipeline gợi ý MediaPipe FaceMesh chạy local nên đạt đồng thuận `1.0`; nhóm đã rà soát các điểm biên nhạy cảm như ngáp `29` frame `126..154` (dưới ngưỡng 30 frame nên giữ `yawn_event=false`), mắt bất đối xứng và đoạn chạm biên `467..479`.

---

## 3. Phân tích ca khó & Ảnh thật LaPa

1. **Ảnh thật bị che khuất (`g03-c2r_lapa_11895262983_1.jpg`)**:
   * Phát sinh **4 flag `VISIBILITY_MIN` (`review`)** ở `longmaytrai` (`0 < min 3`), `longmayphai` (`0 < min 3`), `mattrai` (`0 < min 4`), `matphai` (`0 < min 4`).
   * Thực tế nhãn: ảnh có `24` điểm `visible` và `26` điểm `occluded` với `visibility_reason` là `sunglasses` và `blur`. Các cụm mắt/lông mày bị kính râm che nhưng vẫn còn căn cứ ước lượng hình dạng nên đặt `occluded` là hợp lệ theo guideline v1.1; 4 flag này được phân loại `false_positive` trong `qc/review_log.csv` kèm bằng chứng cụ thể.
2. **Sự kiện chạm biên cuối clip (`g03-c1`, frame `467..479`)**:
   * Phát sinh **1 flag `EVENT_DURATION` (`review`)** cho `eyes_closed` (`13` frame, `partial_end=1`). Đúng quy tắc chạm biên: giữ `eyes_closed_event=true` với `review_reason=partial_event`, chuẩn hóa thành `pending` (không tính positive), đánh dấu `false_positive` / `accepted_pending`.
3. **Ca ngáp đủ ngưỡng ở clip che khuất (`g03-c3`) & ảnh mặt nghiêng/biểu cảm (`g03-c1r`, `g03-c3r`)**:
   * `g03-c3` ghi nhận sự kiện `yawn` ở frame `55..84` (`30` frame = `1.00 s`, `confirmed`), cùng `32` frame `eye=half` và `448` frame `eye=open`.
   * Các ảnh LaPa `g03-c1r` (quay nghiêng tâm `(740, 800)`), `g03-c3r` (biểu cảm mạnh tâm `(296, 393)`) đều đủ `face` box (`role=driver`, `face_uid=<clip_id>-drv`), đủ 7 cụm 50 điểm chung `group_id=1`, `0` lỗi topology/ID.

---

## 4. Quyết định QC theo tầng & Hạn chế

Theo `submission/qc/qc_summary.json` (mẫu số tách riêng từng tầng, không cộng dồn):

| Tầng kiểm tra | Mẫu số (`n`) | Lỗi xác nhận Before (`tỉ lệ`) | Lỗi xác nhận After (`tỉ lệ`) |
|---|---:|---:|---:|
| `A_state_frames` | 1.440 | 21 (`1,46%`) | **0 (`0,00%`)** |
| `A_landmark_points` | 600 | 0 (`0,00%`) | **0 (`0,00%`)** |
| `B_events` | 5 (before) / 4 (after) | 1 (`20,00%`) | **0 (`0,00%`)** |
| **Quyết định (`dms_lab qc`)** | — | **`Rework (batch)`** *(B_events > 10%)* | **`Release`** *(mọi tầng ≤ 5%, đã review đủ)* |

*Lưu ý quyết định*: `Release` chỉ áp dụng trên mẫu đã kiểm tra trong gói `day21-g03`; không phải khẳng định đạt chuẩn sản phẩm hay Euro NCAP.

### Hạn chế đã ghi nhận
1. Pre-label tự động bằng MediaPipe FaceMesh (chạy local) giúp tăng tốc dựng khung và 50 điểm ban đầu nhưng mặc định gắn `visible` cả ở vùng bị che khuất, đòi hỏi con người rà tay để chuyển sang `occluded`/`outside` và nhận diện `gaze=phone`/`mirror`.
2. Clip ngắn `16 s` chỉ đủ kiểm chứng trạng thái và sự kiện ngắn (`> 0,5 s` / `>= 1 s`), không suy diễn được chỉ số mệt mỏi dài hạn như PERCLOS 60s.
3. Bộ kiểm tra `dms_lab check` chỉ đánh giá tính hợp lệ cấu trúc, nhất quán trạng thái–sự kiện và phát cờ `review`, không đo độ chính xác tuyệt đối (`accuracy: not_evaluated`) do nhóm không có gold ẩn.
