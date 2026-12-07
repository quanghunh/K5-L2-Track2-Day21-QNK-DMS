# Day 21 · DMS — bài nộp nhóm DNK(g01)

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | version 2.83.1 |
| Toolkit `dms_lab` | 1.1.0 |
| Guideline | dms-lab-v1.1 (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`) |
| Gói dữ liệu | `day21-g01-package`, `clips.csv` sha12 `68483fe04394` |

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của gói nhóm (giữ nguyên) |
| `exports/before/` | 6 ZIP annotations-only lượt 1 (3 state + 3 landmark) |
| `exports/after/` | 6 ZIP sau khi sửa |
| `exports/overlap/` | 2 ZIP gán độc lập c1 (`-r2`: state c1 + 3 ảnh tổng hợp c1) |
| `normalized/` | Đầu ra `normalize` từ `exports/after/` (1440 frame, 4 event, 600 điểm, 12 face) |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của từng lượt (31 flag → 1 flag review) |
| `qc/review_log.csv` | 41 dòng: 31 flag lượt 1, lỗi phát hiện thủ công (`MANUAL_*`), flag lượt 2, phân xử đồng thuận (`ADJ_*`) |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` | Mẫu số và số lỗi xác nhận theo tầng, mỗi lượt |
| `qc/qc_summary.json` | Quyết định QC: before **Hold** → after **Release** |
| `qc/agreement.json` | `compare --intersect` bản after với bản gán độc lập c1 |
| `qc/before_after.json` | `compare` before → after |
| `qc/qc_form.csv` | Phiếu QC A1–A8, B1–B7 theo clip (44 pass, 2 fail, 8 n/a) |
| `report.md` | Báo cáo: số liệu trước/sau, ca khó, phân xử, hạn chế |

Tất cả ZIP đã xoá `<owner>`/`<assignee>`. Không có ảnh, video hay nhãn gốc LaPa trong bài nộp.

## Lệnh chạy lại (từ gốc repo, đã giải nén gói nhóm)

```bash
python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21

# Lượt 1 (before): mỗi annotator export task của mình, data engineer gom 6 ZIP và xoá <owner>/<assignee>
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Lượt 2 (after)
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab compare --ref work/before --pred work/after --out qc/before_after.json

# Đồng thuận trên phần chung c1
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# Quyết định QC và phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Chạy lại chỉ từ thư mục này:
`python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out <thư mục>`
cho ra lại `normalized/` (states=1440, issues=0).

## Đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| A (Võ Khắc Xuân Nguyên) | Annotator c1 | Gán state + landmark c1 và ảnh LaPa c1r; sửa theo flag lượt 1 (event, Group, face_uid, cụm thiếu) và export lại bản after. |
| B (Nguyễn Xuân Khánh) | Annotator c2 và Gán độc lập c1 | Gán state + landmark c2 và ảnh LaPa c2r; sửa theo flag lượt 1 (driver_id, phone_event, Group ảnh c2r). Gán lại c1 và 3 ảnh tổng hợp c1 (`-r2`), giữ độc lập tới khi đo đồng thuận. |
| C (Huỳnh Nhật Quang) | Annotator c3, data engineer, reviewer | Gán c3 và c3r; gom và làm sạch ZIP, chạy normalize/check/compare; review 41 dòng trong `qc/review_log.csv`; phân xử bất đồng c1; số liệu và quyết định QC; phiếu QC; báo cáo. |