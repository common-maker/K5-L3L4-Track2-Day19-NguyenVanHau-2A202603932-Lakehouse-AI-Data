# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyen Van Hau
- MSSV: 2A202603932
- Lớp: K5 · L3/L4 · Track2 · Day19
- Repo bài nộp: `https://github.com/common-maker/K5-L3L4-Track2-Day19-NguyenVanHau-2A202603932-Lakehouse-AI-Data`
- Commit được nộp: (cập nhật theo commit mới nhất trên nhánh `main` sau khi push)
- Python, hệ điều hành và phiên bản dependency thực tế:
  - Hệ điều hành: Windows
  - Python: `3.11.9`
  - `numpy`: `2.4.6`
  - `pytest`: `9.2.0`

## 2. Tóm tắt cách làm

Trong Lab 19, toàn bộ phần cài đặt được thực hiện trong [lab/src/template.py](../../lab/src/template.py) gồm 7 TODO cho 5 milestone core (M1–M5) và phần Stretch S1:

- **Ghim run manifest và Time Travel (M1):** `build_run_manifest` tạo JSON contract ghim `run_id`, `table_name`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. `run_time_travel_proof` nạp corpus v1 (`snap_v1 = 1001`), ghi `run_manifest.json` (bản lưu nộp ở [lab/results/run_manifest.json](../../lab/results/run_manifest.json)), cập nhật corpus v2 (`snap_v2 = 1002`), đọc lại snapshot cũ qua `table.read_rows(snapshot_id=manifest["snapshot_id"])` mà không làm thay đổi `current_snapshot_id`.
- **Direct Path vs Catalog (M2):** `DirectPathTableReader` đọc trực tiếp metadata và từ chối ghi (`PermissionError`), trong khi `LocalIcebergCatalog` cấp quyền ghi nguyên tử qua cơ chế khóa writer và `os.replace` trên `catalog.json`.
- **Xóa logic và dọn file vật lý (M3):** `logical_delete` ẩn chunk bị thu hồi khỏi snapshot mới nhưng vẫn giữ nguyên trong snapshot cũ và file `.jsonl` trên đĩa; `expire_snapshots(keep_last=1)` loại snapshot cũ khỏi metadata; `remove_orphan_files()` mới xóa file vật lý không còn được snapshot sống nào tham chiếu.
- **Nhúng tăng dần theo content hash (M4):** `reembed_incremental` dùng khóa phức hợp `(chunk_hash, model_id, int(dimension))` để chỉ gọi `DeterministicMrlEmbedder.embed` cho các chunk chưa có vector ở cấu hình tương ứng, đồng thời giữ lại toàn bộ các hàng vector cũ để song song tồn tại 64d và 128d.
- **Partition pruning (M5):** Ghi dữ liệu phân tách thành 4 file theo `(depot_id, region)` với `bucket(4, depot_id)` và `truncate(2, region)` để `explain_pruning` bỏ qua các file không khớp trước khi đọc.
- **Stretch S1 (v2 → v3):** Nâng `format-version` từ 2 lên 3, thực hiện `logical_delete` để sinh sidecar JSON mô phỏng Puffin deletion vector trong `puffin/dv-*.json` cùng `_row_id`, vẫn giữ khả năng Time Travel trên cả snapshot v2 và v3.

**Giới hạn mô phỏng:** Engine trong `lakehouse_engine.py` dùng cấu trúc JSON/JSONL cục bộ để mô phỏng khái niệm Iceberg v2/v3 và deletion vector (không tạo bảng Iceberg/Puffin nhị phân chuẩn cho DuckDB/Spark); `DeterministicMrlEmbedder` tạo vector xác định từ hash token để kiểm đếm số lần gọi, không tải model Qwen hay tạo embedding ngữ nghĩa thực.

## 3. Kết quả và bằng chứng

Code hoàn thiện tại [lab/src/template.py](../../lab/src/template.py). Các log chạy thật được lưu trong:
- [lab/results/pytest-core.txt](../../lab/results/pytest-core.txt): `8 passed, 2 deselected in 1.83s`
- [lab/results/pytest-edge.txt](../../lab/results/pytest-edge.txt): `20 passed in 5.82s`
- [lab/results/pytest-stretch.txt](../../lab/results/pytest-stretch.txt): `2 passed, 8 deselected in 0.67s`
- [lab/results/run_manifest.json](../../lab/results/run_manifest.json): manifest mẫu tạo từ M1.

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (bao gồm 2 test `test_m1_*` trong `lab/results/pytest-core.txt`).
- **Kết quả quan sát:**
  - `snap_v1 = 1001`, `snap_v2 = 1002`, `current_snapshot_after_time_travel = 1002`, `read_did_not_rollback = True`.
  - `historical_cod_text` tại `snap_v1` chứa `"1.5%"`; `latest_cod_text` tại `snap_v2` chứa `"2.0%"`; `len(historical_chunk_hashes) == 8`.
- **Giải thích:** Đọc theo `snapshot_id` ghim trong `run_manifest.json` chỉ truy vấn manifest list của snapshot cũ nên khôi phục đúng nội dung `1.5%` ở v1 mà không làm lùi con trỏ `current-snapshot-id` đang ở v2 (`2.0%`).

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `test_m2_direct_path_blocks_writes_and_catalog_commits_atomically` trong `lab/results/pytest-core.txt`.
- **Kết quả quan sát:** `direct_read_count = 8`, `direct_write_blocked = True`, `catalog_count_after_write = 9`, `catalog_snapshot_advanced = True`.
- **Giải thích:** `DirectPathTableReader` đọc trực tiếp từ file metadata nên lấy được 8 dòng nhưng ném `PermissionError` khi gọi `write_rows`. Ghi qua `LocalIcebergCatalog` thành công, nâng tổng số dòng lên 9 và tăng `snapshot_id`.

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `test_m3_logical_delete_hides_from_latest_but_keeps_prior_snapshot_and_file` và `test_m3_expire_snapshots_and_orphan_cleanup_physically_purge_recalled_file` trong `lab/results/pytest-core.txt`.
- **Kết quả quan sát:**
  - Sau `logical_delete(['CHUNK-RECALL-01'])`: `present_in_latest = False`, `present_in_prior_snapshot = True`, `physical_file_exists_after_delete = True`.
  - Sau `expire_snapshots(keep_last=1)`: `prior_snapshot_readable_after_expire = False` (ném `KeyError`), `physical_file_exists_after_expire_before_orphan = True`.
  - Sau `remove_orphan_files()`: `physical_file_exists_after_orphan_cleanup = False`, `removed_orphan_files` ghi nhận file đã xóa (ví dụ `["data/part-2cfc274f2b.jsonl"]`).
- **Giải thích:** Xóa logic chỉ bỏ tham chiếu ở snapshot mới; chỉ khi cả `expire_snapshots` (xóa metadata snapshot cũ) và `remove_orphan_files` (xóa file không còn tham chiếu) cùng chạy thì dữ liệu thu hồi mới bị xóa vật lý hoàn toàn.

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `test_m4_incremental_reembed_only_embeds_changed_content_hashes` và `test_m4_vector_coexistence_preserves_old_and_new_mrl_dimensions` trong `lab/results/pytest-core.txt`.
- **Kết quả quan sát:** `initial_embed_calls = 8`, `incremental_embed_calls = 2`, `cutover_dim128_calls = 8`, `total_embedding_rows = 18`, `has_both_dim64_and_dim128 = True`.
- **Giải thích:** Khi cập nhật v1 → v2 ở 64d, 6 chunk giữ nguyên nội dung có cùng `(chunk_hash, model_id, 64)` nên được tái sử dụng, chỉ nhúng lại 2 chunk đổi nội dung. Khi cutover sang 128d, khóa `(chunk_hash, model_id, 128)` chưa tồn tại nên nhúng 8 lần và giữ nguyên 10 hàng 64d trước đó, tổng cộng 18 hàng.

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `test_m5_partition_pruning_skips_non_matching_depot_and_region_files` trong `lab/results/pytest-core.txt`.
- **Kết quả quan sát:** `total_files = 4`, `files_scanned = 1`, `files_pruned = 3`, `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.
- **Giải thích:** Dữ liệu được tách thành 4 file theo 4 cặp `(depot_id, region)`. Khi lọc `region_prefix="HN"` và `depot_id="HN-CG"`, `explain_pruning` dựa vào `depot_buckets` và `region_prefixes` trong manifest để bỏ qua 3 file không khớp và chỉ quét 1 file duy nhất chứa `CHUNK-COD-01A`, `CHUNK-COD-01B`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` (lưu tại `lab/results/pytest-stretch.txt`).
- **Kết quả quan sát:** `format_version_after_upgrade = 3`, `v2_snapshot_count = 8`, `v3_snapshot_count = 7`, `puffin_dv_created = True`, `row_ids_present = True`.
- **Giải thích:** Bảng khởi tạo ở v2 có 8 dòng tại `snap_v2`. Sau `upgrade_to_v3()` và `logical_delete(["CHUNK-COD-01A"])`, engine ghi file sidecar JSON trong `puffin/dv-*.json` chứa `deleted_row_ids` và duy trì `_row_id` trên các dòng, cho phép đọc 8 dòng ở `snap_v2` và 7 dòng ở `snap_v3`.

## 4. Quyết định kỹ thuật

Trong `reembed_incremental`, quyết định dùng tập khóa `(chunk_hash, model_id, int(dimension))` trên bản sao của `existing_embeddings` thay vì ghi đè theo `chunk_id`:
- **Đầu vào / Đầu ra:** Nhận danh sách chunk hiện tại, danh sách vector đã có, `embedder`, `model_id`, `dimension`; trả về danh sách hợp nhất chứa cả vector cũ và vector mới phát sinh.
- **Đánh đổi:** Tốn thêm bộ nhớ/lưu trữ do giữ lại cả vector cũ của các chunk đã sửa hoặc ở dimension cũ (18 hàng thay vì 8 hàng), đổi lại đảm bảo phục vụ song song hai index (64d và 128d) trong giai đoạn cutover và tái lập được truy vấn lịch sử.
- **Khác biệt production vs mô phỏng:** Trong production (ví dụ Iceberg + Qwen3-Embedding + vector DB), vector được lưu ở bảng/index chuyên dụng theo định dạng Parquet/hnsw; ở đây toàn bộ lưu trong list dict JSON và vector sinh bằng hash token xác định.

## 5. Khó khăn và cách xử lý

- Khi chạy `pytest`, `pytest_asyncio` phát sinh cảnh báo `PytestDeprecationWarning` do chưa đặt `asyncio_default_fixture_loop_scope`; không ảnh hưởng đến logic test của Lab 19 và giữ nguyên `lab/config/pytest.ini` để không vi phạm danh sách file khóa `FROZEN.sha256`.
- Đảm bảo không chỉnh sửa bất kỳ file nào trong `lab/config/FROZEN.sha256`, kiểm tra lại bằng `python lab/tools/check_frozen.py` (`FROZEN OK: 17/17 protected files match.`).

## 6. Tự đánh giá và sử dụng AI

- **Đối chiếu [docs/RUBRIC.md](../../docs/RUBRIC.md):**
  - CP1 / M1 (25/25): Đạt đủ test và tạo `lab/results/run_manifest.json`.
  - CP2 / M2 (10/10): Đạt đủ test.
  - CP3 / M3 (25/25): Đạt đủ test.
  - CP4 / M4 (25/25): Đạt đủ test.
  - CP5 / M5 (15/15): Đạt đủ test.
  - Stretch S1 (+5): Đạt cả 2 test stretch.
  - Tổng tự đánh giá: 100/100 điểm core + 5/5 điểm bonus stretch.
- **Sử dụng AI:** Dùng trợ lý AI để hỗ trợ triển khai các hàm TODO trong `lab/src/template.py`, chạy kiểm thử thực tế trên máy cục bộ và tổng hợp số liệu thật từ log vào báo cáo. Mọi kết quả đều đã được kiểm chứng trực tiếp bằng `check_frozen.py` và `pytest`.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn nội bộ trong repo: `README.md`, `docs/exercises.md`, `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/RULES.md`, `docs/SUBMISSION.md`.
