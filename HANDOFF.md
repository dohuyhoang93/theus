# HANDOFF — Theus Session Handoff Log

> [!IMPORTANT]
> **Quy tắc bàn giao giữa các phiên làm việc của AI:**
> 1. File này là điểm tiếp nhận và chuyển giao trực tiếp công việc giữa các phiên / các tác nhân AI.
> 2. Phải phân biệt rõ ràng 3 trạng thái: **`Completed`** (đã viết code/test), **`Verified`** (đã chạy kiểm thử & đối chiếu bằng chứng thực tế), và **`Approved`** (đã được con người/chính sách phê duyệt).
> 3. Tuyệt đối không tự ý quyết định các vấn đề nằm trong danh mục `Restrictions`.

---

## Session Metadata
- **Date**: 2026-11-13
- **Last Agent**: Antigravity (Gemini 3.8 Flash)
- **Previous Session Goal**: Redesign AI Operating Policy & Handoff Protocol for Theus
- **Session Status**: DONE — Áp dụng AI Development Protocol chuẩn vào Theus

---

## Current Task
`TASK-INC-030-LEVER2-3` (Giải quyết O(N²) Sequential Write Latency trong `deep_merge_cow` & `_sync_registry_from_core`)

## Approved Scope
Tối ưu hóa hiệu năng commit path theo chỉ đạo của INC-030:
1. **Lever 2**: Tối ưu `_sync_registry_from_core()` trong `theus/engine.py` chỉ duyệt các keys trong delta.
2. **Lever 3**: Tối ưu `deep_merge_cow()` trong `src/structures.rs` (Rust) tránh `target_dict.copy()` toàn phần.
3. Không thay đổi Public API hoặc State semantics.

## References
- **Requirement**: `REQ-CORE-PERF-001`
- **Specification**: `SPEC-STATE-UPDATE-O1`
- **ADR**: `ADR-014-IMMUTABLE-COW-OPTIMIZATION`
- **Incident**: [INC-030](Documents/Incidents/by-area/core/INC-030_CommitCoW_Sequential_Write_Quadratic_Latency.md)
- **Approval ID**: `APR-INC-030-FIX`

---

## Completed (Đã viết/thực hiện)
- [x] Tạo protocol quản lý AI Agent & chống gian lận test: `AGENTS.md` (chính sách), `PROJECT_STATE.yaml` (trạng thái máy đọc), `HANDOFF.md` (bàn giao).
- [x] Tạo bộ Templates chuẩn: Task Manifest, Test Case 4 classes, Verification Report.
- [x] INC-032 (Missing AI Session Handoff Protocol) -> Resolved.

## Verified (Đã kiểm chứng độc lập với bằng chứng đo lường)
- [x] Phân tích Root Cause của INC-030 đã được đối chiếu qua profiling `tests/perf/burst_write_benchmark.py`.

## Approved (Đã được phê duyệt bởi Human Architect)
- [x] Kiến trúc Delta Return Pattern cho Process.
- [x] Kế hoạch sửa đổi Lever 2 và Lever 3 của INC-030.

---

## Pending (Chưa thực hiện / Đang chờ)
- [ ] Thực thi code sửa đổi Lever 2 (`theus/engine.py`).
- [ ] Thực thi code sửa đổi Lever 3 (`src/structures.rs`).
- [ ] Chạy pipeline xác minh hiệu năng: `python scripts/Local_CI.py perf` (Target: `< 100 µs/op` ở K=5000, `< 1.0s` cho Scenario 6b N=1000).
- [ ] Tạo independent verification report `VERIFY-INC-030-FIX.md`.
- [ ] Fix pre-existing test failures: `test_schema_gatekeeper` và `test_silent_loss_comprehensive`.

## Known Risks
- Sửa đổi `deep_merge_cow` ở tầng Rust FFI có thể ảnh hưởng đến ngữ nghĩa mượn/sở hữu (PyObject ownership) nếu GIL không được giải phóng hoặc acquire đúng cách.
- Rủi ro concurrency: Single-interpreter OCC đã verify, nhưng subinterpreters / multi-thread locks cần thận trọng.

## Restrictions (Phiên tiếp theo TUYỆT ĐỐI KHÔNG tự ý quyết định)
- **KHÔNG** tự ý thay đổi Public API của `theus.engine` hay `theus.contracts`.
- **KHÔNG** tái cấu trúc kiến trúc State sang mutable in-place mà không qua ADR mới.
- **KHÔNG** tự đánh dấu Pass hoặc Resolved cho INC-030 nếu chưa có log chạy `Local_CI.py perf` đạt chuẩn benchmark.
- **KHÔNG** xóa bỏ các pre-existing failing test để làm xanh CI.

---

## Next Action
1. Đọc kỹ file [AGENTS.md](AGENTS.md) và [PROJECT_STATE.yaml](PROJECT_STATE.yaml).
2. Mở `theus/engine.py` và triển khai Lever 2: chỉ duyệt delta keys trong `_sync_registry_from_core()`.
3. Mở `src/structures.rs` và triển khai Lever 3: tránh clone full dictionary trong `deep_merge_cow()`.
4. Viết Test Case theo mẫu `Documents/Templates/TEST_CASE_TEMPLATE.yaml` bao phủ 4 classes (Happy, Related, Edge, Conflict).

