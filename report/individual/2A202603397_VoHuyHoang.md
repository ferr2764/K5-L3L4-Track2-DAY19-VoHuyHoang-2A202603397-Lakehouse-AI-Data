# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Võ Huy Hoàng
- MSSV: 2A202603397
- Lớp: L3 - Track 2 - H201
- Repo bài nộp: https://github.com/ferr2764/K5-L3L4-Track2-DAY19-VoHuyHoang-2A202603397-Lakehouse-AI-Data
- Commit được nộp: fd627a228ffe85638bcdce9e796e758afc7776d6
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.10, Windows (win32), pytest-8.4.2, numpy-2.0.2

## 2. Tóm tắt cách làm

Hoàn thiện 5 Core Milestones (M1-M5) trong `/lab/src/template.py`:
- **M1:** Tạo `run_manifest.json` ghim `snapshot_id` cùng `model_id`, `dimension`, `prompt_version`, `index_version`, và dùng Time Travel đọc lại dữ liệu v1 (1.5%) sau khi bảng đã cập nhật lên v2 (2.0%) mà không rollback bảng.
- **M2:** Đối chiếu `DirectPathTableReader` (chỉ đọc, chặn ghi bằng `PermissionError`) với `LocalIcebergCatalog` (ghi atomic tạo snapshot mới).
- **M3:** Thực nghiệm vòng đời xóa dữ liệu: `logical_delete` chỉ ẩn chunk khỏi snapshot mới nhất; `expire_snapshots(keep_last=1)` xóa khả năng đọc snapshot cũ nhưng file vật lý vẫn còn; chỉ khi chạy `remove_orphan_files()` thì file vật lý mới bị xóa khỏi đĩa.
- **M4:** Cài đặt `reembed_incremental` với khóa tổ hợp `(chunk_hash, model_id, dimension)`, chỉ tính lại embedding cho chunk thay đổi và giữ song song vector 64d và 128d khi cutover.
- **M5:** Tổ chức bảng phân vùng `bucket(4, depot_id)` và `truncate(2, region)` để manifest pruning bỏ qua các file không khớp điều kiện lọc.

**Giới hạn mô phỏng:** Engine dùng JSON/JSONL mô phỏng một số khái niệm Iceberg v2/v3 (không phải bảng Iceberg/Parquet/Puffin chuẩn để DuckDB/Spark mở trực tiếp), và embedder là test double bằng hash chứ không phải model Qwen thực tế.

## 3. Kết quả và bằng chứng

- Code bài làm: `/lab/src/template.py`
- Kiểm tra file khóa: `python lab/tools/check_frozen.py` -> `FROZEN OK: 17/17 protected files match.`
- Log core: `../../lab/results/pytest-core.txt` (`8 passed, 2 deselected in 1.15s`)
- Log edge & frozen: `../../lab/results/pytest-edge.txt` (`20 passed in 3.68s`)
![Log](log_result.png)

### M1 — Time Travel và Run Manifest
- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m1" -v` -> **2/2 PASSED**.
- Kết quả: Đọc được `1.5%` ở snapshot v1 thông qua `run_manifest.json` và `2.0%` ở `latest` (`snap_v2`); `current_snapshot_id` vẫn là `snap_v2` (không bị rollback).

### M2 — Direct Path và Catalog
- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m2" -v` -> **1/1 PASSED**.
- Kết quả: `DirectPathTableReader` đọc được 8 dòng và ném `PermissionError` khi ghi; `LocalIcebergCatalog` ghi thêm được dòng thứ 9 và tạo snapshot mới.

### M3 — Delete-But-Still-There
- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m3" -v` -> **2/2 PASSED**.
- Kết quả: Sau `logical_delete`, `CHUNK-RECALL-01` biến mất khỏi `latest` nhưng vẫn đọc được ở `snap_before_delete` và file vật lý vẫn tồn tại. Sau `expire_snapshots(keep_last=1)`, đọc `snap_before_delete` trả `KeyError` nhưng file vẫn còn. Sau `remove_orphan_files()`, file vật lý mới bị xóa.

### M4 — Hash-Keyed Incremental Re-Embed
- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m4" -v` -> **2/2 PASSED**.
- Kết quả: Chỉ embed lại đúng 2 chunk thay đổi nội dung (8 -> 2 -> 8 lần gọi embedder), tổng cộng 18 bản ghi vector với cả `dimension=64` và `dimension=128` cùng tồn tại.

### M5 — Partition Pruning
- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m5" -v` -> **1/1 PASSED**.
- Kết quả: Bảng gồm 4 data files theo `depot_id`; `explain_pruning(region_prefix="HN", depot_id="HN-CG")` cắt tỉa được các file không khớp và trả về đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`.

### Stretch S1: v2->v3 (tùy chọn, +5)
- Bỏ qua phần Stretch S1 (chỉ tập trung hoàn thành 100% phần Core M1-M5).

## 4. Quyết định kỹ thuật

- **Giữ nguyên `existing_embeddings` khi cutover (M4):** Trong `reembed_incremental`, khởi tạo `output = list(existing_embeddings)` và dùng khóa `(chunk_hash, model_id, dimension)` thay vì ghi đè danh sách mới. Đánh đổi là dung lượng lưu trữ vector tăng lên trong giai đoạn chuyển tiếp, nhưng đổi lại hệ thống có thể phục vụ song song cả 64d và 128d và rollback ngay lập tức nếu model/dimension mới gặp sự cố.

## 5. Khó khăn và cách xử lý

- **Lỗi `KeyError: 'matched_chunk_ids'` ở M5:** Khi gọi `table.explain_pruning(...)`, ban đầu truy cập `plan["matched_chunk_ids"]` và gặp `KeyError`. Kiểm tra lại `lakehouse_engine.py` thấy hàm trả về dict `plan["matched_rows"]`, nên đã sửa thành `sorted(r["chunk_id"] for r in plan["matched_rows"])` và test M5 đã pass.

## 6. Tự đánh giá và sử dụng AI

- **Tự đánh giá:** Đã hoàn thành toàn bộ 5 Core Milestones (M1-M5), `check_frozen.py` đạt 17/17, `pytest-core` đạt 8/8 (bỏ qua 2 test stretch), `pytest-edge` đạt 20/20.
- **Sử dụng AI:** Có sử dụng trợ lý AI để giải thích yêu cầu từng milestone, gợi ý cấu trúc code và debug lỗi `KeyError` ở M5. Toàn bộ code và kết quả đều được tự chạy lại và kiểm chứng trực tiếp bằng `pytest` trên máy cá nhân.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn trong repo: `docs/student_guide.md`, `docs/RULES.md`, `docs/SUBMISSION.md`.
