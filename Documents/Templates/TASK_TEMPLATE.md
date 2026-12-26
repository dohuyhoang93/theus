# TASK TEMPLATE — Theus Implementation Task

> **Mã nhiệm vụ:** `TASK-<MODULE>-<NUM>` (Ví dụ: `TASK-TX-027`)  
> **Trạng thái:** `draft` | `approved` | `in_progress` | `under_review` | `verified` | `closed`

---

## 1. Traceability Header

| Thành phần | Định danh bắt buộc | Mô tả |
| :--- | :--- | :--- |
| **Yêu cầu (Requirement)** | `REQ-...` | Business / System Requirement nguồn |
| **Đặc tả (Specification)** | `SPEC-...` | Bản đặc tả hành vi chi tiết |
| **Quyết định kiến trúc (ADR)** | `ADR-...` | Quyết định thiết kế kỹ thuật liên quan |
| **Thiết kế kỹ thuật (Design)** | `DESIGN-...` | Tài liệu thiết kế chi tiết |
| **Phê duyệt (Approval ID)** | `APR-...` | Mã chấp thuận từ Human Architect |
| **Unit Test Suite** | `UT-...` | Bộ unit test (đủ 4 classes) |
| **Integration Test Suite** | `IT-...` | Bộ integration test |
| **Báo cáo xác minh** | `VERIFY-...` | Verification Report do tác nhân độc lập thực hiện |
| **Commit Git SHA** | `<git_sha>` | Mã băm commit khi hoàn thành |

---

## 2. Implementation Manifest

```yaml
implementation_id: "IMP-YYYY-XXX"
status: "in_progress" # draft | in_progress | verified | closed

agent:
  provider: "google" # or anthropic, openai
  model: "gemini-3.8-flash"
  session_id: "session-uuid"

inputs:
  requirement:
    id: "REQ-TX-014"
    version: 2
    hash: "sha256:..."
  specification:
    id: "SPEC-TX-014"
    version: 2
    hash: "sha256:..."
  adr:
    id: "ADR-TX-002"
    version: 3
    hash: "sha256:..."
  approval:
    id: "APR-2026-001"
    hash: "sha256:..."

outputs:
  git_commit: null # Điền sau khi commit
  modified_files:
    - "src/transaction.rs"
    - "theus/engine.py"
    - "tests/test_transaction.py"

verification:
  test_suite: "TX-TEST-SUITE-014"
  report: "VERIFY-TX-027-v1"
```

---

## 3. Scope of Work (Phạm vi công việc)
### Được phép làm (In Scope):
- [ ] Triển khai hàm `...`
- [ ] Viết test cho 4 kịch bản: `happy`, `related`, `edge`, `conflict`.

### Tuyệt đối không được làm (Out of Scope / Restrictions):
- ⛔ Không sửa đổi Public API.
- ⛔ Không tự ý sửa cấu trúc dữ liệu cốt lõi ngoài ADR đã duyệt.
- ⛔ Không xóa hoặc sửa pass các test cũ đang fail mà không có incident liên quan.

---

## 4. Test Matrix Checklist (Tối thiểu 4 Classes)
- [ ] **Happy Path**: Dữ liệu chuẩn, thực thi trôi chảy (`TC-...-HAPPY-...`)
- [ ] **Related Path**: Tác động phụ tới các zone lân cận (`TC-...-RELATED-...`)
- [ ] **Edge Cases**: Giá trị biên, rỗng, null, cực đại (`TC-...-EDGE-...`)
- [ ] **Conflict / Failure Cases**: OCC conflict, rollback, exceptions (`TC-...-CONFLICT-...`)

---

## 5. Verification Sign-off (Ký duyệt xác minh độc lập)
- **Reviewer Agent Model**: 
- **Verification Report Reference**: 
- **Sign-off Date**: 
- **Final Result**: `PASSED` / `REJECTED`

