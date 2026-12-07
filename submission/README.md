# Day 21 · Nhóm g03 · Bài nộp DMS

Phiên bản: CVAT 2.75.0 · dms_lab 1.1.0 · guideline dms-lab-v1.1 · gói đề `day21-g03`.

## Lệnh chạy lại

Chạy từ gốc repo, sau khi giải nén `day21-g03-package.zip` (tạo `data/manifests/`) và cài `requirements.txt`.

```bash
# Lần 1: 6 ZIP annotations-only (3 state + 3 landmark) export theo task
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Sau review: nhóm không sửa nhãn, exports/after giữ nguyên 6 ZIP của lần 1
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# Overlap: c1 gán độc lập (-r2)
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# Quyết định QC và phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Trước khi chạy `normalize`, thẻ `<owner>` và `<assignee>` trong `annotations.xml` của mọi ZIP đã được làm trống
(bỏ username và email). Tên task, số frame và nhãn giữ nguyên.

## Đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| Nguyễn Viết Minh| Annotator A | Gán state và landmark c1 (task `day21-g03-*-g03-c1`). |
| Cao Văn Dương | Annotator B | Gán state và landmark c2 (task `day21-g03-*-g03-c2`). |
| Phạm Quang Huy | Annotator C | Gán state và landmark c3 (task `day21-g03-*-g03-c3`). |
| Phạm Trần Anh | Annotator độc lập | Gán độc lập c1 (bản `-r2`), phân xử bất đồng với bản c1. |
| Lê Đức Thanh | Data engineer / Reviewer | Gom 6 ZIP, làm sạch owner, chạy `normalize`, `check`, `compare`, `qc`; điền `review_log.csv`, `qc_form.csv`. |
