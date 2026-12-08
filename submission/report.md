# Báo cáo QC & Xử lý ca khó — Day 21 DMS (Nhóm `g03` · Đội #050)

* **Phiên bản áp dụng**: `CVAT 2.74.1`, `dms_lab 1.1.0`, `guideline dms-lab-v1.1`.
* **Phạm vi gói dữ liệu**: `driver_id=drv-g03`, 3 clip 16 giây (`30 fps`, `480` frame/clip: `g03-c1`, `g03-c2`, `g03-c3`) và 12 ảnh landmark (9 ảnh tổng hợp + 3 ảnh thật từ dataset LaPa).
* **Trạng thái tổng hợp**: Bản nháp cập nhật số liệu thực tế trên 2 clip đã nộp (`g03-c1`, `g03-c2`) và bản overlap `c1-r2`. Phần clip `g03-c3` đang chờ bổ sung để hoàn tất toàn lô 3 clip trước khi chốt tag `day21-submission`.

---

## 1. Số liệu kiểm tra Before / After (trên phần đã có: `g03-c1`, `g03-c2`)

| Chỉ số (`dms_lab check`) | Lượt 1 (`before`, `c1+c2`) | Lượt 2 (`after`, `c1+c2`) | Ghi chú |
|---|---:|---:|---|
| Số clip video / frame state | 2 / 960 | 2 / 960 | Thiếu `g03-c3` (480 frame, đang chờ) |
| Số ảnh / mặt / điểm landmark | 8 / 8 / 400 | 8 / 8 / 400 | Thiếu 4 ảnh của `c3` (200 điểm) |
| Tổng số flag (`flags_total`) | **7** | **5** | Giảm 2 flag lỗi thực |
| `blocker` | 0 | 0 | — |
| `error` | **2** | **0** | Sửa hết lỗi ở `g03-c2` |
| `review` | 5 | 5 | 1 ở `g03-c1`, 4 ở `g03-c2r` |

### Các lỗi thực đã phát hiện và xử lý từ `before` → `after`
1. **`g03-c2` (`phone_event`, frame `9..29`, `21` frame)**:
   * `EVENT_STATE_CONFLICT` (`error`): `phone_event=true` nhưng `gaze!=phone`.
   * `EVENT_DURATION` (`error`): khoảng `21` frame (`0.70 s`) thấp hơn ngưỡng sự kiện `phone` (`>= 1 s`, tức `>= 30` frame ở `30 fps`).
   * **Xử lý**: Đạt kiểm tra lại bằng chứng trên CVAT, chỉnh về không bật sự kiện dương tính giả cho đoạn ngắn hơn ngưỡng; ở bản `after`, cả 2 cờ `error` đã biến mất (`error: 2 -> 0`).

---

## 2. Đo đồng thuận Overlap (`g03-c1` Oanh vs `g03-c1-r2` Nam)

Kết quả chạy `python -m dms_lab compare --ref work/c12_after --pred work/overlap --intersect` (`submission/qc/agreement.json`):
* **State (`480` frame)**: `frame_error_rate = 0.0`, đồng thuận `1.0` trên toàn bộ các trường (`eye_left`, `eye_right`, `eye`, `mouth`, `head`, `gaze`, các `*_event`). Riêng `eye` có `24` frame `unknown` (`review_reason=asymmetric`) được loại khỏi mẫu số đánh giá hiệu lực theo quy tắc (`n = 456`).
* **Event (`eyes_closed`)**: `TP=1, FP=0, FN=0, F1=1.0` ở khoảng `18..33` (`16` frame, `tIoU=1.0`). Đoạn chạm biên `467..479` (`13` frame, `partial_end=1`) nằm ở trạng thái `pending` trên cả 2 bản nên được loại khỏi phép khớp positive.
* **Landmark (`3` ảnh tổng hợp `c1`, `150` điểm)**: `faces_matched=3`, `missing=0`, `point_errors=0`, `NME=0.0`.
* **Nhận xét phân xử**: Hiện tại cả bản `c1` của Oanh và `c1-r2` của Nam đều xuất phát từ cùng pipeline gợi ý MediaPipe local nên mức đồng thuận đạt `1.0` tuyệt đối; nhóm cần rà bổ sung các frame biên nhạy cảm (như đoạn ngáp `29` frame `126..154` ở `c1` sát ngưỡng 30 frame và trạng thái mắt bất đối xứng) để tránh phụ thuộc hoàn toàn vào pre-label tự động.

---

## 3. Phân tích ca khó & Ảnh thật LaPa

1. **Ảnh thật bị che khuất (`g03-c2r_lapa_11895262983_1.jpg`)**:
   * Phát sinh **4 flag `VISIBILITY_MIN` (`review`)** ở các cụm `longmaytrai` (`0 < min 3`), `longmayphai` (`0 < min 3`), `mattrai` (`0 < min 4`), `matphai` (`0 < min 4`).
   * Nguyên nhân: vùng mắt và lông mày bị che khiến số điểm `visible` thấp hơn ngưỡng tối thiểu. Nếu không có căn cứ ước lượng thì phải đặt cả cụm ở `outside` kèm `visibility_reason` phù hợp (ví dụ `sunglasses` / `hand` / `hair`); nếu vẫn ước lượng được hình dáng mắt/lông mày thì dùng `occluded` và ghi nhận quyết định review hợp lệ.
2. **Sự kiện chạm biên clip (`g03-c1`, frame `467..479`)**:
   * Phát sinh **1 flag `EVENT_DURATION` (`review`)** cho `eyes_closed` (`13` frame, `partial_end=1`). Theo guideline v1.1, đoạn chạm biên clip ngắn hơn ngưỡng `16` frame giữ `eyes_closed_event=true` nhưng trạng thái chuẩn hóa là `pending`, không tính là positive và đánh dấu `partial_event`.
3. **Các ca khó cần hoàn tất khi nhận `c3`**:
   * `g03-c1r_lapa_8604096936_0.jpg` (mặt quay nghiêng quanh tâm `(740, 800)`): cần kiểm tra lại các điểm bên má khuất để gán `occluded`/`outside` + `visibility_reason`.
   * `g03-c3` (`occlusion`) và `g03-c3r_lapa_6590115311_3.jpg` (biểu cảm mạnh): sẽ cập nhật chi tiết sau khi Ly đẩy bản xuất `c3`.

---

## 4. Quyết định QC hiện tại & Hạn chế

* **Quyết định QC hiện tại**: **HOLD (tạm giữ)** — lý do: chưa đủ 100% phạm vi gói `g03` (còn thiếu `g03-c3` và 4 ảnh landmark của Ly, dẫn tới thiếu coverage nếu chạy bản gộp toàn lô), đồng thời cần hoàn tất `qc/review_log.csv`, `qc/qc_form.csv` và `qc/qc_summary.json` sau khi nhận đủ 3 clip.
* **Hạn chế đã ghi nhận**:
  1. MediaPipe FaceMesh chạy local giúp tạo khung và 50 điểm ban đầu rất nhanh nhưng mặc định gán `visible` cả ở vùng bị che, dễ bỏ sót `occluded`/`outside` nếu người gán không rà tay lại.
  2. Các clip `16 s` chỉ đủ kiểm tra hành vi ngắn và cấu trúc sự kiện theo ngưỡng lab (`> 0.5 s` / `>= 1 s`), không dùng để suy diễn chỉ số mệt mỏi dài hạn như PERCLOS 60s.
  3. Bộ kiểm tra `dms_lab check` chỉ kiểm tra tính hợp lệ cấu trúc, nhất quán trạng thái–sự kiện và phát cờ `review`, không đánh giá `accuracy` (`accuracy: not_evaluated`) vì nhóm không có gold ẩn.
