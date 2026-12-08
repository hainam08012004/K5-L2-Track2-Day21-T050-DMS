# Day 21 · DMS — Bài nộp Nhóm `g03` (Đội #050 · Con sói đầu đàn)

* **Gói đề**: `day21-g03` (`driver_id=drv-g03`, 3 clip `g03-c1`, `g03-c2`, `g03-c3` + 12 ảnh landmark gồm 9 ảnh tổng hợp và 3 ảnh thật LaPa).
* **Phiên bản môi trường & công cụ**: `CVAT 2.74.1, dms_lab 1.1.0, guideline dms-lab-v1.1` (Python `3.12.10`).
* **Trạng thái hoàn tất**: Đã gom đủ 6 ZIP `before`, 6 ZIP `after`, 2 ZIP `overlap` (đã làm sạch `<owner>`/`<assignee>`), chạy kiểm tra gộp đủ 3 clip (`1.440` frame state, `600` điểm landmark, `12` mặt) với kết quả **`0 blocker, 0 error`** và quyết định QC sau sửa là **`Release`**.

---

## Phân công & Đóng góp thành viên

| Mã SV | Thành viên | Vai trò | Nhánh Git | Đóng góp |
|---|---|---|---|---|
| `2A202604034` | **Đỗ Thị Kim Oanh** | Annotator A (`c1`) & Reviewer State/Event | `oanh` | Tạo task & gán nhãn `g03-c1` (`fatigue` + 4 ảnh landmark gồm LaPa `g03-c1r`); xuất sạch XML lên nhánh `oanh`; đối chiếu rà soát trạng thái mắt/sự kiện chạm biên (`467..479`) và sự kiện `c2`. |
| `2A202603258` | **Nguyễn Thành Đạt** | Annotator B (`c2`) & Data Engineer | `dat` | Tạo task & gán nhãn `g03-c2` (`distraction`, `simulated_gray` + 4 ảnh landmark gồm LaPa `g03-c2r`); gán 26 điểm `occluded` dưới kính râm trên `g03-c2r`; sửa 2 lỗi `phone_event` (`EVENT_STATE_CONFLICT`, `EVENT_DURATION`) từ `before` → `after`; xuất sạch XML lên nhánh `dat` & PR #1. |
| `2A202603315` | **Đặng Thị Vân Ly** | Annotator C (`c3`) & Reviewer Landmark / Ca khó | `ly` | Tạo task & gán nhãn `g03-c3` (`occlusion` + 4 ảnh landmark gồm LaPa `g03-c3r`, sự kiện `yawn` `55..84` 30 frame); xuất sạch XML lên nhánh `ly`; rà soát `VISIBILITY_MIN` vùng che khuất `g03-c2r` và phân tích ca khó. |
| `2A202603309` | **Nguyễn Hải Nam** *(Nhóm trưởng)* | Annotator độc lập (`c1 -r2`), Adjudicator & Tổng hợp QC | `nam`, `main` | Setup môi trường chung (`prepare`, `preflight`, CVAT local + MediaPipe pre-label local), gán bản overlap `c1 -r2`, làm sạch manifest/XML, chạy pipeline gộp `normalize` → `check` → `compare --intersect` (`agreement.json`), lập `review_log.csv`, `qc_form.csv`, `qc_summary.json`, hoàn thiện `README.md`, `report.md` và chốt tag `day21-submission`. |

*(Ghi chú danh sách Squad #050: thành viên Đỗ Thị Huyền — `2A202604048` có trong đội hình đăng ký nhưng không tham gia phân công đợt bài lab này.)*

---

## Lệnh chạy lại quy trình (`dms_lab 1.1.0`)

```powershell
# 1. Chuẩn bị dữ liệu & kiểm tra môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 2. Tạo task theo từng thành viên
python -m dms_lab create-tasks --clips c1 --apply              # Oanh
python -m dms_lab create-tasks --clips c2 --apply              # Đạt
python -m dms_lab create-tasks --clips c3 --apply              # Ly
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # Nam (overlap)

# 3. Xuất nhãn annotations-only từ CVAT
python -m dms_lab export --out exports/before
python -m dms_lab export --out exports/after
python -m dms_lab export --replica 2 --out exports/overlap

# 4. Chuẩn hóa & chạy luật QC nền (trên đủ 3 clip đã làm sạch PII trong XML)
python -m dms_lab normalize --input submission/exports/before --out work/final_before
python -m dms_lab check --input work/final_before --out reports/final_before

python -m dms_lab normalize --input submission/exports/after --out work/final_after
python -m dms_lab check --input work/final_after --out reports/final_after

# 5. Đo đồng thuận overlap & quyết định QC
python -m dms_lab compare --ref work/final_after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```
