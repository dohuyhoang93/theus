# INC-032 — Theus Rust Core Nuốt Exception Python Một Cách Im Lặng

| Field | Value |
|---|---|
| **Incident ID** | INC-032 |
| **Severity** | P0 – Vi phạm triết lý cốt lõi của Theus; gây lỗi âm thầm không thể debug |
| **Status** | OPEN |
| **Reported** | 2026-10-30 |
| **Discovered via** | INC-031 post-mortem |
| **Component** | `theus` Rust core — `engine.rs`, `proxy.rs`, `structures.rs` |
| **Affected versions** | Theus v3.0.27 (và mọi version trước) |
| **Linked** | INC-031 (`episode: 0` do false shadow delta) |

---

## 1. Triết lý Theus bị vi phạm

Theus tự định nghĩa rằng:

> *"Mọi thay đổi trạng thái phải tường minh, có thể trace, và không bao giờ bị mất im lặng."*

INC-032 là vi phạm trực tiếp: **Theus Rust core đang nuốt exception từ Python mà không log, không warning, không propagate** — dẫn đến hành vi sai nhưng không có bất kỳ tín hiệu nào cho developer.

---

## 2. Các vị trí nuốt lỗi đã xác nhận

### 2.1 🔴 CRITICAL — `engine.rs:821–827` (`infer_shadow_deltas`)

```rust
let are_equal = match original.bind(py).rich_compare(current.bind(py), CompareOp::Eq) {
    Ok(res) => {
        match res.is_truthy() {
            Ok(b) => b,
            Err(_) => {
                // Fallback for NumPy arrays: (a == b).all()
                res.call_method0("all").is_ok_and(|x| x.is_truthy().unwrap_or(false))
            }
        }
    },
    Err(_) => false   // ← NUỐT LỖI: coi như "đối tượng thay đổi" nếu comparison fail
};
```

**Hậu quả thực tế (INC-031):**
- `pd.DataFrame.__eq__` trả về `DataFrame`, không phải `bool`
- `is_truthy()` → `Err(ValueError)`
- Fallback `.all()` — nếu object không có `.all()` (ví dụ: `datetime`, `Enum`, custom class) → `is_ok_and(...)` → `false`
- Object bị coi là **luôn thay đổi** → false shadow delta → corrupt toàn bộ pipeline
- **Không có bất kỳ log nào**

**Kịch bản nguy hiểm:**
Bất kỳ Python object nào mà `__eq__` không trả về bool (pandas, numpy, SQLAlchemy ORM objects, custom `__eq__` bị lỗi...) đều trigger hành vi này **im lặng**.

---

### 2.2 🟠 HIGH — `proxy.rs:71–89` (shadow transaction lookup)

```rust
Ok(sys) => match sys.getattr("modules") {
    Ok(m) => m,
    Err(_) => return None,   // ← không log
},
Err(_) => return None,       // ← không log

// ...
Err(_) => return None,       // ← không log
Err(_) => None,              // ← không log
```

**Hậu quả:** Nếu `sys.modules` hoặc `theus.guards` không load được (import lỗi, môi trường bị hỏng...), shadow transaction lookup âm thầm trả về `None`. Kết quả: process chạy mà không có transaction context, không có lỗi nào được raise.

---

### 2.3 🟠 HIGH — `proxy.rs:256, 996, 1020` (shadow value fallback)

```rust
// Khi wrap string → shadow
Err(_) => val   // ← fallback về raw value, bỏ qua shadow tracking

// Khi lấy shadow từ transaction
Err(_) => val.clone_ref(py)   // ← fallback về raw value, không log
```

**Hậu quả:** Shadow tracking bị bypass âm thầm. Các thay đổi object không được track trong shadow delta → delta bị miss → commit thiếu dữ liệu.

---

### 2.4 🟡 MEDIUM — `structures.rs:725` (ProcessContext attribute lookup)

```rust
Err(_) => {
    // Return None or raise?   ← comment thể hiện tác giả đã biết nhưng không quyết
    Err(PyAttributeError::new_err(...))
}
```

Comment `// Return None or raise?` là bằng chứng tác giả **biết đây là vùng không chắc chắn** nhưng không giải quyết. Hiện tại đang raise — đúng — nhưng comment phải được xóa và quyết định phải được document.

---

## 3. Phân tích nguyên nhân gốc rễ

Không phải một lỗi đơn lẻ mà là **một pattern thiết kế sai** được lặp lại:

```
Python exception xảy ra trong Rust
       ↓
Rust muốn tiếp tục (không muốn crash toàn bộ engine)
       ↓
Chọn giải pháp dễ: Err(_) => <fallback value>
       ↓
Không log, không metric, không warning
       ↓
Developer thấy kết quả sai nhưng không có signal nào để debug
```

**Vấn đề cốt lõi:** Rust coi PyO3 errors như recoverable operational errors thay vì bugs cần được surface lên.

---

## 4. Tác động

| Tác động | Mức độ |
|---|---|
| Sai lệch delta tracking | 🔴 Dữ liệu corrupt |
| Commit thiếu key | 🔴 State bị mất |
| False shadow delta | 🔴 Logic sai (INC-031) |
| Không thể debug | 🔴 Developer blind |
| Mọi Python object có `__eq__` bất thường đều là time bomb | 🔴 Systemic |

---

## 5. Đề xuất Fix

### Fix 1 — CRITICAL: Emit `warnings.warn` trong `infer_shadow_deltas` (engine.rs:821–827)

**Thay `Err(_) => false` bằng:**
```rust
Err(e) => {
    // INC-032: MUST surface — silent false here causes false shadow deltas (see INC-031)
    let _ = py.import("warnings").and_then(|w| {
        let msg = format!(
            "theus: infer_shadow_deltas comparison failed for path '{}': {}. \
             Object treated as always-changed. This may cause false shadow deltas. \
             Fix: add compare=False to dataclass field, or implement proper __eq__. \
             See INC-031, INC-032.",
            path, e
        );
        w.call_method1("warn", (msg, w.get_type::<pyo3::exceptions::PyRuntimeWarning>()))
    });
    false  // vẫn fallback để không crash workflow, nhưng đã warn
}
```

**Lý tưởng hơn** (nếu không trong hot path): `return Err(e)` — propagate lên Python để crash rõ ràng.

---

### Fix 2 — HIGH: Log khi shadow transaction lookup fail (proxy.rs:71–89)

```rust
Err(e) => {
    eprintln!("[theus][WARN] Shadow tx lookup failed (sys.modules): {}. \
               Shadow context unavailable — delta tracking may be incomplete.", e);
    return None;
}
```

---

### Fix 3 — HIGH: Log khi shadow value fallback (proxy.rs:256, 996, 1020)

```rust
Err(e) => {
    eprintln!("[theus][WARN] Shadow tracking fallback for value at '{}': {}. \
               Delta may be incomplete for this path.", path, e);
    val
}
```

---

### Fix 4 — PROCESS: Test bắt buộc cho silent swallow

```python
# tests/test_shadow_delta_comparison.py

class BadEq:
    """Object with __eq__ that raises — simulates pd.DataFrame behavior."""
    def __eq__(self, other):
        raise ValueError("ambiguous truth value")

def test_infer_shadow_deltas_bad_eq_emits_warning():
    """INC-032: infer_shadow_deltas must emit RuntimeWarning (not silently return false)."""
    import warnings
    engine = TheusEngine(...)
    engine.state["obj"] = BadEq()
    engine.state["obj"] = BadEq()  # trigger comparison

    with warnings.catch_warnings(record=True) as w:
        warnings.simplefilter("always")
        engine._core.flush_shadow_deltas()
        assert len(w) >= 1
        assert "infer_shadow_deltas" in str(w[0].message)
        assert issubclass(w[0].category, RuntimeWarning)
```

---

## 6. Action Items

- [ ] **@theus-core**: Apply Fix 1 — emit `warnings.warn(RuntimeWarning)` trong `infer_shadow_deltas` khi comparison fail. **Không chấp nhận silent `false`.**
- [ ] **@theus-core**: Apply Fix 2 & 3 — log warning khi shadow tx lookup hoặc shadow value fallback fail.
- [ ] **@theus-core**: Audit toàn bộ `Err(_) => <value>` trong tất cả `.rs` files — mỗi instance phải có justification comment hoặc được thay bằng log/propagate.
- [ ] **@theus-core**: Thêm `tests/test_shadow_delta_comparison.py` với `BadEq` test case (xem Fix 4).
- [ ] **@theus-core**: Xóa comment `// Return None or raise?` ở `structures.rs:726` — document rõ quyết định.
- [ ] **@theus-docs**: Thêm vào developer guide: *"Any Python object stored in Theus state MUST have a `__eq__` returning bool, or use `compare=False` in dataclass fields."*

---

## 7. Relationship to Other Incidents

| Incident | Relationship |
|---|---|
| **INC-031** | Directly caused by the silent `Err(_) => false` in `infer_shadow_deltas`. INC-032 is the systemic pattern; INC-031 is one symptom. |
| **INC-029** | Context sync degradation — may have related silent fallbacks in sync path |
| **INC-030** | Unrelated (CoW performance issue) |

---

> [!CAUTION]
> **INC-032 là P0 bởi vì:** Mọi lỗi tiếp theo tương tự INC-031 sẽ **vô hình** cho đến khi ai đó mất hàng ngày debug. Theus đảm bảo "no silent state loss" — điều đó phải áp dụng cho cả Rust core, không chỉ Python layer.

