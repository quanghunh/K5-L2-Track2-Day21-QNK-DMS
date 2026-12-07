# Day 21 · DMS — bài nộp nhóm g01

> **NHÁP** — các chỗ `TODO` điền sau khi có lượt after và đo đồng thuận.

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | TODO (xem `http://localhost:8080/api/server/about`) |
| Toolkit `dms_lab` | 1.1.0 |
| Guideline | dms-lab-v1.1 (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`) |
| Gói dữ liệu | `day21-g01-package`, `clips.csv` sha12 `68483fe04394` |

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` từ gói nhóm (giữ nguyên) |
| `exports/before/` | 6 ZIP annotations-only lượt 1 (3 state + 3 landmark), đã xoá `<owner>`/`<assignee>` |
| `exports/after/` | TODO: 6 ZIP sau khi sửa |
| `exports/overlap/` | TODO: 2 ZIP c1 gán độc lập (`-r2`) |
| `normalized/` | TODO: đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của từng lượt (after: TODO) |
| `qc/review_log.csv` | 31 flag + 5 lỗi phát hiện thủ công, có status / decision / evidence_ref |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` | Số liệu QC theo tầng (after: TODO) |
| `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json` | TODO |
| `report.md` | Báo cáo ca khó, số liệu trước/sau, phân xử, hạn chế |

Không có ảnh, video hay nhãn gốc LaPa trong bài nộp.

## Lệnh chạy lại (từ gốc repo, đã giải nén gói nhóm)

```bash
python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21

# Lượt 1 (before): mỗi annotator export trên CVAT của mình, data engineer gom 6 ZIP
python -m dms_lab export --out exports/before
#   (xoá <owner>/<assignee> trong annotations.xml của từng ZIP trước khi chuẩn hoá)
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

Từ các file trong `submission/`: `normalize --input submission/exports/after --manifest submission/manifest --out ...`
cho lại `normalized/`.

## Đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| A (TODO tên) | Annotator c1 | Gán state + landmark c1 và ảnh LaPa c1r; sửa theo flag lượt 1. |
| B (TODO tên) | Annotator c2 | Gán state + landmark c2 và ảnh LaPa c2r; sửa theo flag lượt 1. |
| C (Huỳnh Nhật Quang) | Annotator c3, data engineer, reviewer | Gán c3 và c3r; viết `scripts/autolabel_mediapipe.py` (pre-label cục bộ); gom và làm sạch ZIP, chạy normalize/check; review 36 flag/lỗi trong `qc/review_log.csv`, lập số liệu QC; phân xử bất đồng c1. |
| D (TODO tên) | Gán độc lập c1 | Gán lại c1 và 3 ảnh tổng hợp của c1 (`-r2`). |
