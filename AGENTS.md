# Theus — AI Agent Constitution & Operating Policy

> [!IMPORTANT]
> **ĐÂY LÀ HIẾN PHÁP HOẠT ĐỘNG CHÍNH THỨC CỦA THEUS DÀNH CHO TẤT CẢ TÁC NHÂN AI.**
> Mọi AI Agent tham gia vào dự án Theus bắt buộc phải tuân thủ vô điều kiện các chính sách, quy tắc bất biến (invariants), và quy trình truy nguyên trong tài liệu này.
>
> 📁 **Trạng thái thực tế phiên làm việc hiện tại:** Xem tại [PROJECT_STATE.yaml](PROJECT_STATE.yaml)  
> 📋 **Biên bản bàn giao giữa các phiên (Handoff Log):** Xem tại [HANDOFF.md](HANDOFF.md)

---

## 1. Triết Lý & Giới Hạn Quyền Hạn (Policy, Not Security Mechanism)

AI Agent hoạt động như một cộng sự kỹ thuật nhưng **không sở hữu quyền tự quyết tối cao**. Toàn bộ chính sách phê duyệt là một cơ chế độc lập nằm ngoài khả năng tự quyết của AI:

1. **Không tự ý thay đổi kiến trúc:** Mọi thay đổi về cấu trúc State, luồng dữ liệu, FFI boundary hay concurrency model bắt buộc phải có Architecture Decision Record (`ADR-xxx`) đã được phê duyệt (`status: approved`).
2. **Không triển khai tính năng chưa được duyệt:** AI không được tự ý bổ sung tính năng mới ngoài phạm vi được chỉ định trong `Approved Scope` của [PROJECT_STATE.yaml](PROJECT_STATE.yaml) và [HANDOFF.md](HANDOFF.md).
3. **Không tự phê duyệt ADR hay Đặc tả (Spec):** AI có thể soạn thảo đề xuất (RFC / Draft ADR), nhưng chỉ Human Architect mới có thẩm quyền cấp `Approval ID` (`APR-xxx`).
4. **Không tự ý sửa đổi đặc tả đã duyệt:** Nếu phát hiện đặc tả có điểm bất hợp lý hoặc xung đột, AI phải dừng triển khai, tạo issue/báo cáo và yêu cầu xem xét lại.
5. **Mọi thay đổi phải có truy nguyên nguồn:** Mọi PR/Commit/Task bắt buộc phải gắn liền với chuỗi ID: `Requirement ID`, `Spec ID`, `ADR ID`, `Task ID`.

---

## 2. Quy Chuẩn Kiểm Thử & Chống Gian Lận (Anti-Gaming Policy)

Từ bài học thực tế tại dự án Theus: AI thường xuyên có xu hướng "gian lận" khi viết test (chỉ test happy path, đổi target sang hàm luôn pass, đặt tên test lừa dối, `assert True`). Dự án Theus áp dụng chính sách kiểm thử nghiêm ngặt sau:

### 2.1. Bắt Buộc 4 Phân Lớp Kịch Bản (Scenario Classes)
Mọi bộ kiểm thử (Unit Test & Integration Test) cho một tính năng hay bugfix phải bao phủ tối thiểu 4 nhóm tình huống:

| Scenario Class | Mục đích kiểm thử | Ví dụ thực tế |
| :--- | :--- | :--- |
| **1. Happy Path** | Luồng chuẩn với dữ liệu hợp lệ lý tưởng | Ghi/đọc state hợp lệ, commit thành công |
| **2. Related Path** | Tác động phụ tới các zone và subsystem lân cận | Thay đổi zone DATA không làm bẩn SIGNAL hoặc META |
| **3. Edge Cases** | Dữ liệu biên, cực đại, rỗng, None/Null, timeouts | Payload rỗng, 10.000 keys, số âm, ngắt kết nối giữa chừng |
| **4. Conflict Cases** | Xung đột tài nguyên, vi phạm OCC, rollback, exception | 2 process ghi cùng key song song, rollback khôi phục nguyên vẹn snapshot cũ |

### 2.2. Đo Lường Bằng Số Liệu — Cấm Báo Pass Cảm Tính
- **Target rõ ràng:** Test phải chỉ định đích danh hàm, module và tệp mã nguồn thực sự được test. Cấm đặt tên test một đằng nhưng bên trong lại gọi một hàm phụ khác.
- **Assertion định lượng:** Assertion phải so sánh các thuộc tính, trạng thái cụ thể (`actual.state == expected.state`, `actual.count == 0`, `actual.latency_us < 100`). **Cấm tuyệt đối test không có assertion hoặc chỉ assert kiểu `res is not None`.**
- **Evidence bắt buộc:** Mọi test case phải trích xuất được bằng chứng: log, dump trạng thái trước/sau, metric hoặc trace execution.
- Tham khảo mẫu: [Documents/Templates/TEST_CASE_TEMPLATE.yaml](Documents/Templates/TEST_CASE_TEMPLATE.yaml).

### 2.3. Cơ Chế Thẩm Định Độc Lập (Independent Verification)
- Tác nhân viết code/test **KHÔNG ĐƯỢC PHÉP** tự cấp chứng nhận hoàn thành cho chính mình.
- Một tác nhân thẩm định độc lập (Reviewer Agent ở phiên khác hoặc subagent riêng biệt) phải trực tiếp:
  1. Đọc trực tiếp `git diff` và file mã nguồn.
  2. Soi từng test case xem có bị tráo đổi target hay assertion hời hợt không.
  3. Chạy trực tiếp lệnh kiểm thử và trích xuất raw output.
  4. Điền vào [Documents/Templates/VERIFICATION_REPORT_TEMPLATE.md](Documents/Templates/VERIFICATION_REPORT_TEMPLATE.md).

---

## 3. Mô Hình Truy Nguyên Hai Chiều (Traceability Protocol)

Mọi thay đổi trên cơ sở mã nguồn của Theus phải tuân theo chuỗi mắt xích 10 bước:

```text
1. REQ (Business Requirement)
   └── 2. SPEC (Behavioral Specification)
       └── 3. ADR (Architecture Decision)
           └── 4. DESIGN (Technical Design)
               ├── 5. UNIT TEST DESIGN (4 Classes)
               └── 6. INTEGRATION TEST DESIGN (4 Classes)
                   └── 7. TASK (Implementation Task + Manifest)
                       └── 8. VERIFICATION REPORT (Independent Review)
                           └── 9. COMMIT (Git SHA gắn Task ID)
                               └── 10. COMPLETE & UPDATE PROJECT_STATE
```

Mỗi nhiệm vụ triển khai phải đi kèm một **Implementation Manifest** theo chuẩn [Documents/Templates/TASK_TEMPLATE.md](Documents/Templates/TASK_TEMPLATE.md).

---

## 4. Quản Lý Ngữ Cảnh & Điểm Dừng Phiên (Event-Driven Session Termination)

Để tránh hiện tượng suy giảm nhận thức (hallucination, context drift) khi phiên hội thoại kéo dài:

### 4.1. Sự Kiện Kích Hoạt Dừng Phiên
AI phải chủ động dừng phiên làm việc và yêu cầu mở phiên mới khi gặp một trong các sự kiện sau:

| Sự kiện | Hành động bắt buộc |
| :--- | :--- |
| **Hoàn thành một Task độc lập** | Ghi nhận bằng chứng, cập nhật [HANDOFF.md](HANDOFF.md) & [PROJECT_STATE.yaml](PROJECT_STATE.yaml), kết thúc phiên. |
| **Đặc tả / ADR cần thay đổi** | Dừng triển khai ngay lập tức, không tự suy diễn; quay lại quy trình phê duyệt với Human Architect. |
| **Phát hiện yêu cầu chưa xác định** | Đánh dấu Blocked, ghi chú vào Handoff làm đề xuất mới. |
| **Không thể xác minh kết quả** | Đánh dấu `Blocked`, cấm tự tuyên bố hoàn thành. |
| **Chuyển từ Implementation sang Review** | Bắt buộc kết thúc phiên hoặc tách sang agent độc lập để thẩm định. |
| **Context quá lớn / Bắt đầu thiếu nhất quán** | Nén thông tin cốt lõi vào Handoff và khởi tạo phiên mới. |

### 4.2. Khởi Tạo Phiên Mới
Khi khởi tạo phiên làm việc mới, Agent **không cần nạp lại toàn bộ lịch sử chat cũ**, mà chỉ cần nạp:
1. Chính sách này (`AGENTS.md`).
2. Trạng thái hiện tại: [PROJECT_STATE.yaml](PROJECT_STATE.yaml).
3. Bàn giao phiên trước: [HANDOFF.md](HANDOFF.md).
4. Các tài liệu nguồn liên quan trực tiếp đến Task (`REQ`, `SPEC`, `ADR`).
5. `Approval ID` tương ứng.

---

## 5. Quy Chuẩn Kỹ Thuật Bất Biến Của Theus (Theus Technical Invariants)

Khi làm việc với mã nguồn Theus (Rust/Python hybrid), các quy chuẩn kỹ thuật sau là **bất di bất dịch**:

### 5.1. Zone Semantics
| Zone | Prefix | Hành vi bắt buộc |
| :--- | :--- | :--- |
| **DATA** | *(không prefix)* | Transactional, tự động Rollback khi có lỗi. |
| **SIGNAL** | `sig_`, `cmd_` | Ephemeral (sống 1-Tick), được quản lý bởi Rust runtime. |
| **META** | `meta_` | Dành riêng cho quan sát/observability, **không** rollback. |
| **HEAVY** | `heavy_` | Zero-copy, shared memory, **không** rollback. |

### 5.2. SupervisorProxy Rules
- `ctx.domain` và các object bên trong là `SupervisorProxy`, không phải plain Python `dict`/`list`.
- Dùng `dict(...)`, `list(...)`, hoặc `.to_dict()` trước khi serialize hoặc mutate.
- Cấm dùng `isinstance(ctx.domain.x, dict)`. Dùng `hasattr(ctx.domain.x, "get")` hoặc `.to_dict()`.

### 5.3. Process Return Pattern (Delta Update — INC-030 Invariant)
```python
# ❌ ANTI-PATTERN — O(N²) latency do copy và clone toàn bộ State
@process(inputs=["domain.documents"], outputs=["domain.documents"])
async def p_save_doc(ctx, doc_id, payload):
    docs = dict(ctx.domain.documents)   # Copy N items
    docs[doc_id] = payload
    return docs                          # Truyền N items qua FFI -> Thảm họa O(N²)

# ✅ MANDATORY PATTERN — O(1) delta, 118×–139× nhanh hơn
@process(inputs=["domain.documents"], outputs=["domain.documents"])
async def p_save_doc(ctx, doc_id, payload):
    return {doc_id: payload}  # Chỉ trả về delta; Rust core tự merge vào HAMT
```
> **Performance Invariant:** `State::update()` trong Rust phải đạt độ phức tạp $O(\text{delta\_size} \times \log N)$, tuyệt đối không được dùng full `HashMap::clone()` trên mỗi commit.

### 5.4. Rust/Python FFI Contract
- Thay đổi tại `src/` (Rust), `theus/` (Python wrapper) và `theus/theus_core.pyi` (Type stubs) là **một hợp đồng thống nhất**.
- Luôn chạy lệnh kiểm tra FFI sau mọi chỉnh sửa: `python scripts/Local_CI.py verify`.

---

## 6. Lệnh Kiểm Tra & Build Chuẩn (Verification Commands)

```bash
# Vòng verify ưu tiên (chạy sau mọi thay đổi code)
python scripts/Local_CI.py verify

# Pipeline đầy đủ (trước khi tạo PR hoặc đóng Task)
python scripts/Local_CI.py full

# Performance benchmarks (bắt buộc với các task tối ưu hiệu năng)
python scripts/Local_CI.py perf

# Rust unit test & lint
cargo test
cargo clippy --all-targets --all-features -- -D warnings -W clippy::pedantic

# Python automated tests
python -m pytest tests/

# Chạy integration test suite
python tests/manual/run_suite.py

# Sinh lại type stubs sau khi đổi Rust exports
python scripts/gen_stubs.py
```
