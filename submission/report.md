# Báo cáo Day 21 · DMS — nhóm g01

> **NHÁP** — phần before đã có số liệu; các mục `TODO` điền sau lượt after và đo đồng thuận.

## 1. Phạm vi

3 clip tổng hợp (c1, c3 RGB; c2 xám mô phỏng), mỗi clip 480 frame @30 fps, và 12 ảnh landmark (9 ảnh tổng hợp +
3 ảnh LaPa). Guideline dms-lab-v1.1. Mỗi thành viên gán trên CVAT cục bộ; chỉ ZIP annotations-only được chia sẻ, đã xoá
`<owner>`/`<assignee>` trước khi chuẩn hoá.

## 2. Lượt 1 (before)

`normalize`: 1440 frame state, 6 event, 12 face, **592/600 điểm** landmark, 0 lỗi chuẩn hoá.
`check`: **31 flag** (0 blocker, 13 error, 18 review). Theo clip: c1 25, c1r 1, c2 4, c2r 1, **c3 0**.

| Luật | Số flag | Nguyên nhân gốc (đã xác nhận trong `qc/review_log.csv`) |
|---|---:|---|
| EVENT_UNKNOWN / UNKNOWN_NO_REASON | 7 / 10 | c1 để 3 event ở giá trị mặc định `unknown` gần như cả clip; c2 376–399 gaze unknown không lý do |
| EVENT_DURATION | 5 | c1 eyes_closed 18–32, 278–292 (thiếu end+1, đoạn thật 16 f); c1 yawn 331–350 (đoạn thật 29 f < 30); c2 phone 20–30, 267–295 |
| EVENT_STATE_CONFLICT | 3 | cùng nguyên nhân với các dòng trên |
| BAD_GROUP | 5 | c1 (3 ảnh), c1r, c2r: face box và skeleton không Group |
| REVIEW_FLAG | 1 | c1 140–147 `asymmetric` nhưng chưa tick `can_review` |

Lỗi **checker không bắt**, phát hiện khi đối chiếu CSV và xem video (thêm vào review log dạng `MANUAL_*`):
driver_id c2 ghi `g01-c2-drv` (phải `drv-g01`); thiếu cụm `moitrong` ở `g01-c1_f00292.png`; `face_uid` trống ở 5 ảnh;
c1 nhắm mắt 468–479 chạm cuối clip nhưng không đánh `partial_event`; bản `-r2` ghi driver_id `drv-c1r`.

### Số liệu QC lượt 1 (mẫu số riêng từng tầng)

| Tầng | Mẫu số | Lỗi xác nhận | Tỉ lệ |
|---|---:|---:|---:|
| A — frame state | 1440 frame | 32 | 2,2 % |
| A — điểm landmark | 600 điểm | 250 | 41,7 % (systemic) |
| B — event | 7 event | 6 | 85,7 % (systemic) |

Quyết định công cụ: **Hold** — chưa có reference đã phân xử (chưa đo đồng thuận c1). Kể cả khi có reference, tầng
landmark và event > 10 % và có lỗi hệ thống nên sẽ là **Rework toàn lô**. Lỗi tập trung ở c1 (thói quen gán: không đổi
event mặc định, không Group), không phải ở guideline.

## 3. Ca khó và cách phân xử

| Ca | Quyết định | Căn cứ |
|---|---|---|
| c1 ngáp 331–359 = **29 f** | state `yawn` giữ, `yawn_event=false` | ngưỡng ≥ 30 f (≥ 1 s) |
| c1 nhắm mắt 18–33 = **16 f** | `eyes_closed_event=true` 18–33, false ở 34 | > 0,5 s ⇔ ≥ 16 f |
| c3 nhắm mắt 15–29 = **15 f** | event false | 15 f = đúng 0,5 s, chưa "hơn" |
| c3 ngáp 282–311 = **30 f** | event true | vừa đủ 1 s |
| c2 phone 267–295 = **29 f** | gaze `phone` giữ, `phone_event=false` | ngưỡng ≥ 30 f |
| c2 20–30 cầm điện thoại nhưng mắt nhìn đường | gaze `road`, không event | event dựa trên gaze, không dựa trên việc có điện thoại |
| c2 376–399 đầu thẳng, đồng tử liếc xuống | gaze `unknown` + `ambiguous_target` (TODO: nhóm chốt hay `cluster`) | không đủ căn cứ phân biệt đồng hồ / vật khác |
| Nhắm mắt khi đầu thẳng | gaze giữ `road`, không `unknown` | theo fixture sạch và demo của bộ đề |
| Khẩu trang / kính râm / tay che (c3) | `occluded` + `occlusion` + `can_review`; event bộ phận đó `unknown`; landmark `outside` + visibility_reason | guideline 4.1–4.3; không nối event qua đoạn unknown |

## 4. Lượt 2 (after) — TODO

- `check` after: TODO flag (blocker / error / review); `compare before→after`: resolved / new / remaining TODO.
- Bảng tầng after (`qc/qc_input_after.yaml`) và quyết định cuối trong `qc/qc_summary.json`: TODO.

## 5. Đồng thuận c1 — TODO

`qc/agreement.json` (`compare --ref work/after --pred work/overlap --intersect`): TODO.
Ghi chú: trước khi sửa driver_id của bản `-r2`, compare cho frame_error_rate = 100 % dù agreement từng trường cao
(eye_left ≈ 0,99, kappa ≈ 0,97) — lỗi định danh làm sai lệch chỉ số; đã sửa định danh, không sửa nhãn trước khi đo.
Phân xử các bất đồng: TODO.

## 6. Hạn chế

- Không có gold nên tầng landmark chỉ đếm lỗi cấu trúc (group/ID/thiếu điểm), chưa đo lệch vị trí.
- Một số lỗi (driver_id, face_uid, thiếu cụm) checker không báo; nhóm phát hiện bằng đối chiếu thủ công.
- TODO: nếu c3 dùng pre-label `scripts/autolabel_mediapipe.py` thì ghi rõ: model chạy cục bộ, mọi đoạn đã soát tay;
  không có thực nghiệm so sánh tay / có gợi ý nên không nhận bonus E.
