# Báo cáo Day 21 · DMS — nhóm DNK(g01)

## 1. Phạm vi

- **Video:** 3 clip tổng hợp, mỗi clip 480 frame @30 fps.
  - c1: RGB, tình huống mệt mỏi.
  - c2: xám mô phỏng, tình huống mất tập trung.
  - c3: RGB, tình huống bị che khuất.
- **Ảnh landmark:** 12 ảnh, gồm 9 ảnh tổng hợp và 3 ảnh LaPa.
- Guideline dms-lab-v1.1.
- Mỗi thành viên gán trên CVAT cục bộ của mình. Nhóm chỉ chia sẻ ZIP annotations-only, đã xoá `<owner>`/`<assignee>`.
- Đo đồng thuận trên c1 và 3 ảnh tổng hợp c1, có một người gán độc lập.

## 2. Kết quả trước / sau

| | Lượt 1 (before) | Lượt 2 (after) |
|---|---|---|
| `normalize` | 1440 frame, 6 event, **592/600** điểm, 0 lỗi chuẩn hoá | 1440 frame, 4 event, **600/600** điểm, 0 lỗi chuẩn hoá |
| `check` | **31 flag** (0 blocker, 13 error, 18 review): c1 25, c1r 1, c2 4, c2r 1, c3 0 | **1 flag** (review): c1 468–479 partial, pending đúng guideline |
| Lỗi checker không bắt | 5: driver_id c2, thiếu cụm `moitrong`, `face_uid` trống, thiếu partial c1, driver_id bản `-r2` | Đã sửa hết |

**Theo luật, lượt 1:**

| Luật | Số flag | Nguyên nhân gốc |
|---|---:|---|
| EVENT_UNKNOWN / UNKNOWN_NO_REASON | 7 / 10 | c1 để 3 event ở giá trị mặc định `unknown` gần như cả clip. c2 376–399 gaze unknown nhưng không có lý do |
| EVENT_DURATION | 5 | c1 eyes_closed thiếu end+1 (đoạn thật dài 16 f). c1 ngáp chỉ 29 f. c2 phone 11 f và 29 f |
| EVENT_STATE_CONFLICT | 3 | Cùng nguyên nhân với dòng trên |
| BAD_GROUP | 5 | c1 (3 ảnh), c1r, c2r: box và các skeleton chưa được Group |
| REVIEW_FLAG | 1 | c1 140–147 có `asymmetric` nhưng chưa tick `can_review` |

`compare before→after` (`qc/before_after.json`): 3 event sai đã bị bỏ. Đó là c1 yawn 331–350 và c2 phone 20–30, 267–295, tất cả đều dưới ngưỡng. 2 event eyes_closed của c1 được kéo dài thêm 1 frame cho đúng end+1. Có 5 điểm landmark của c1r đổi trạng thái từ occluded sang outside. 544/1440 frame có thay đổi so với before. Phần lớn là do c1 đổi các event từ `unknown` sang giá trị cụ thể.

## 3. Số liệu QC theo tầng (mẫu số riêng, không cộng dồn)

| Tầng | Mẫu số | Lỗi before | Tỉ lệ before | Lỗi after | Tỉ lệ after |
|---|---:|---:|---:|---:|---:|
| A — frame state | 1440 frame | 32 | 2,2 % | 25 | 1,7 % |
| A — điểm landmark | 600 điểm | 250 | 41,7 % (hệ thống) | 0 | 0 % |
| B — event | 7 event | 6 | 85,7 % (hệ thống) | 0 | 0 % |

**Quyết định** (`qc/qc_summary.json`):

- **Before: Hold.** Lúc đó chưa có reference đã phân xử. Kể cả khi đã có, kết quả vẫn sẽ là Rework toàn lô vì tầng landmark và tầng event vượt 10 % và có lỗi hệ thống. Lỗi tập trung ở c1, do thói quen gán: không đổi event khỏi mặc định và không Group. Nguyên nhân không nằm ở guideline.
- **After: Release.** Mọi tầng đều ≤ 5 %, không còn lỗi nghiêm trọng hay lỗi hệ thống, review đã xong. Quyết định chỉ áp dụng cho mẫu đã kiểm tra.
  - 25 frame lỗi còn lại đã được ghi `confirmed` trong `review_log.csv`. Gồm 24 frame c2 376–399 (gaze, xem mục 5) và 1 frame c1 frame 16 (biên `half`).

## 4. Đồng thuận c1 và phân xử (`qc/agreement.json`)

Đo trên c1 (480 frame) và 3 ảnh tổng hợp c1 (150 điểm). Reference là bản after, bản đối chiếu là bản gán độc lập `-r2`.

| Chỉ số | Giá trị |
|---|---|
| Frame có ít nhất 1 trường lệch | 39/480 (8,1 %) |
| eye_left / eye_right / mouth | agreement 0,992 / 0,994 / 0,998; kappa 0,973 / 0,979 / 0,992 |
| head / gaze / phone_event | 1,00 |
| eyes_closed_event | agreement 0,990, kappa 0,939 |
| yawn_event | agreement 0,938 (lệch 30 frame ở cùng một đoạn) |
| Event | TP 2, FP 3, FN 0 (F1 0,57) |
| Landmark | NME 0,0146; 40/150 điểm lệch > 5 px |

**Phân xử** (reviewer Huỳnh Nhật Quang):

| Chỗ lệch | Quyết định | Căn cứ |
|---|---|---|
| Ngáp: after 331–359, `-r2` 331–360 | **after đúng** → 29 f, `yawn_event = false` | Frame 360 miệng đã khép |
| eyes_closed 193–195 (`-r2` bật event) | **after đúng** → event false | Chớp mắt 3 f, dưới ngưỡng 16 f |
| Frame 196 (after `half`, `-r2` `closed`) | **after đúng** | Mắt đang mở dần |
| Frame 479 (after partial true, `-r2` false) | **after đúng** | Mắt nhắm tới hết clip, nên đánh partial |
| Frame 147 mắt trái (after closed, `-r2` open) | **after đúng** | Mắt trái nhắm, mắt phải mở (asymmetric) |
| Frame 249 (after open, `-r2` half) | **after đúng** | Mắt đã mở như frame 250 |
| **Frame 16 (after open, `-r2` half)** | **`-r2` đúng** → lỗi còn lại của after | Mắt khép một phần như frame 17 |
| eyes_closed_event 140–147 (unknown / false) | Chấp nhận cả hai | Một mắt mở rõ nên không có sự kiện nhắm mắt |
| Landmark lệch 6–10 px | **Giữ bản after**. Đây là khác quy ước, không phải đặt sai | Lông mày: after đặt ở giữa nét, `-r2` đặt ở mép trên và đầu mút vượt ra ngoài nét. Đỉnh và chóp mũi chọn điểm khác nhau. Khoé môi trong 42/46: after đặt ở đầu khe môi, `-r2` đặt sát khoé ngoài |

Trước khi đo, bản `-r2` có `driver_id = drv-c1r`. Lỗi định danh này làm compare báo lệch 100 % frame, dù từng trường vẫn khớp khoảng 99 %. Nhóm chỉ sửa định danh thành `drv-g01`, **không sửa nhãn** trước khi đo.

## 5. Ca khó

| Ca | Quyết định | Căn cứ |
|---|---|---|
| c1 nhắm mắt 18–33 = **16 f** | `eyes_closed_event = true` 18–33, false ở 34 | "Hơn 0,5 s" tức là ≥ 16 f |
| c3 nhắm mắt 15–29 = **15 f** | event false | 15 f là đúng 0,5 s, chưa "hơn" |
| c1 ngáp 331–359 = **29 f**; c3 ngáp 282–311 = **30 f** | c1 false, c3 true | Ngưỡng ≥ 30 f (≥ 1 s) |
| c2 nhìn điện thoại 267–295 = **29 f** | gaze `phone` giữ nguyên, event false | Ngưỡng ≥ 30 f |
| c2 20–30 cầm điện thoại nhưng mắt nhìn đường | gaze `road`, không bật event | Event dựa trên gaze, không dựa trên việc có điện thoại trong khung hình |
| **c2 376–399** đầu nhìn thẳng, đồng tử liếc xuống | Người gán sửa thành `road`. **Reviewer không đồng ý**: đề xuất `cluster` (hoặc `unknown` + `ambiguous_target`) | Đồng tử ở frame 376–399 thấp rõ so với frame 375 và 400. Còn 24 frame lỗi, ghi `confirmed` |
| Nhắm mắt khi đầu nhìn thẳng | gaze giữ `road`, không đổi sang `unknown` | Theo fixture sạch và demo của bộ đề |
| Khẩu trang / kính râm / tay che (c3) | `occluded` + `occlusion` + tick `can_review`. Event của bộ phận bị che để `unknown`. Landmark đặt `outside` + `visibility_reason` | Guideline 4.1–4.3. Không nối event qua đoạn bị che |
| c1 nhắm mắt 468–479 chạm cuối clip | true + `partial_event` → pending | Guideline 4.2 |

## 6. Ghi chú xử lý dữ liệu

- **Export theo job.** Hai ZIP c2 của lượt after được export theo job (job 79, 80) chứ không theo task, nên công cụ không nhận ra và bỏ cả clip c2. Người gán c2 không có mặt để export lại. Data engineer đã đổi phần header `<job>` thành `<task>` với id 84/85 và tên task, lấy từ bản export task trước của chính người gán. Đồng thời sửa `face_uid` của 3 ảnh tổng hợp c2 từ `g01-c2r-drv` thành `g01-c2-drv`. Không sửa điểm, box hay thuộc tính trạng thái nào. Chi tiết ở dòng `MANUAL_EXPORT_HEADER` trong review log.
- **Export lại c1.** Bản after đầu tiên của c1 cũng là export theo job. Người gán c1 đã export lại đúng cách bằng `dms_lab export`.

## 7. Hạn chế

- Không có gold. Vị trí landmark chỉ được đối chiếu ở c1 (với bản `-r2`). Với c2, c3 và 3 ảnh LaPa, nhóm chỉ kiểm cấu trúc (group, ID, đủ điểm, trạng thái), nên phiếu QC ghi A7 là `n/a`.
- Guideline chưa quy định mép đặt điểm lông mày, điểm đầu và cuối sống mũi, và khoé môi trong khi miệng khép. Hai người gán đã chọn khác nhau, làm 40/150 điểm lệch > 5 px. Nhóm đề xuất bổ sung các quy định này vào guideline.
- Một số lỗi định danh (driver_id, face_uid, thiếu cụm) checker không báo. Nhóm phát hiện bằng cách đối chiếu CSV.
- Quyết định Release chỉ áp dụng cho mẫu đã kiểm tra, không phải tuyên bố về sản phẩm.
