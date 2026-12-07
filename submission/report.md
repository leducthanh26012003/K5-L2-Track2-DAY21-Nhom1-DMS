# Báo cáo QC · Day 21 · Nhóm g03

## 1. Dữ liệu và quy trình

3 clip tổng hợp (c1, c2, c3; 30 fps, 480 frame mỗi clip) và 12 ảnh landmark (9 ảnh tổng hợp, 3 ảnh thật LaPa c1r, c2r, c3r).
Mỗi clip có 1 task state (CVAT for video 1.1) và 1 task landmark (CVAT for images 1.1), export annotations-only theo task.
`normalize` trên 6 ZIP: 1 440 frame state, 6 event, 600 điểm landmark, 10 face box, 0 issue; không còn clip hay ảnh thiếu.

## 2. Kết quả `check` (trước và sau)

| Rule | Mức | Số flag | Clip, frame |
|---|---|---:|---|
| BAD_GROUP | error | 8 | c2 f120, f216, f261, c2r; c3 f178, f233, f319, c3r |
| EYE_AGGREGATE_MISMATCH | error | 2 | c1 f191–193; c3 f124–140 |
| UNKNOWN_NO_REASON | review | 2 | c3 f180, f296 |
| EVENT_DURATION | review | 2 | c1 f0–4, f466–479 |
| **Tổng** | | **14** | 0 blocker, 10 error, 4 review |

Bản after giữ nguyên export của lần 1 (nhóm không sửa nhãn), nên `reports/after/issues.csv` trùng `reports/before/issues.csv`.

## 3. Ca khó và review (`qc/review_log.csv`)

14/14 flag đã review: 13 `confirmed`, 1 `false_positive`.

- **Landmark không group (BAD_GROUP, lỗi hệ thống).** Cả 8 ảnh của c2 và c3 có face box và 7 skeleton không chung `group_id`;
  c1 và c1r đúng (`group_id=1`). Ảnh c2 f261 và c2r còn thiếu face box `role=driver`.
- **Tổng hợp mắt sai (§4.1).** c1 f191–193: trái `closed`, phải `open` nhưng `eye=half` (đúng: `unknown` + `asymmetric`).
  c3 f124–140: hai mắt `half` nhưng `eye=open` (đúng: `half`).
- **Thiếu `review_reason`.** c3 f180 (mắt occluded) và f296 (miệng occluded) có `review_reason=none`, hở 1 frame giữa đoạn `occlusion`.
- **Event chạm biên clip (§4.2).** c1 f0–4 (5 frame) thiếu `partial_event` → confirmed. c1 f466–479 (14 frame) đã có
  `partial_event`, công cụ để `pending` → false_positive.

## 4. Đồng thuận với bản gán độc lập c1 (`qc/agreement.json`)

| Tầng | Chỉ số | Giá trị |
|---|---|---|
| State (480 frame) | frame có ≥ 1 trường lệch | 43 / 480 = 8,96 % |
| | kappa `eye_left` / `eye_right` / `eye` | 0,90 / 0,90 / 0,72 |
| | kappa `mouth` · `eyes_closed_event` | 0,95 · 0,91 |
| Event | TP / FP / FN · F1 | 2 / 0 / 0 · 1,0; lệch biên ≤ 1 frame |
| Landmark (200 điểm) | điểm lỗi · NME | 67 (50 thiếu do bản r2 ghép 3/4 face) · 0,0102 |

Bất đồng lớn nhất là `eye`: 22 frame bản c1 ghi `half`, bản r2 ghi `open`. Nhóm đã phân xử bất đồng giữa hai bản
trước khi đặt `reference_ok: true`.

## 5. Quyết định QC (`qc/qc_summary.json`)

| Tầng | Mẫu | Lỗi đã xác nhận | Tỉ lệ |
|---|---:|---:|---:|
| A_state_frames | 1 440 frame | 27 | 1,9 % |
| A_landmark_points | 600 điểm | 400 (8 ảnh × 50) | 66,7 %, systemic |
| B_events | 6 event | 0 | 0 % |

Trước và sau: **Rework (batch)** — lỗi hệ thống ở tầng landmark. Phiếu `qc/qc_form.csv`: 54 dòng, 44 pass, 10 fail.
Tầng state và event dưới ngưỡng Release 5 %; gộp face box và 7 skeleton thành một group ở c2, c3 và thêm face box
c2 f261, c2r là đủ để chạy lại QC.

## 6. Hạn chế

- Không sửa nhãn giữa hai lượt, nên số liệu after trùng before và không đo được hiệu quả sửa.
- Bản `-r2` chỉ có cho c1; B3, B4 của c2, c3 và A2, A3, A7, A8 dựa trên reviewer xem CVAT, không có bản đối chiếu.
- 400 điểm lỗi landmark được đếm theo điểm thuộc skeleton chưa group; đếm theo ảnh hay theo skeleton cho tỉ lệ khác
  nhưng không đổi quyết định vì lỗi mang tính hệ thống.
