# VERIFICATION REPORT — Theus Independent Audit

> **Báo cáo số:** `VERIFY-<TASK_ID>-v<NUM>` (Ví dụ: `VERIFY-TX-027-v1`)  
> **Nhiệm vụ được kiểm tra:** `TASK-...`  
> **Tác nhân thẩm định (Reviewer):** Agent Độc Lập (Khác session hoặc khác model với implementer)  
> **Ngày thẩm định:** YYYY-MM-DD  
> **Kết luận cuối cùng:** `ACCEPTED` | `REJECTED` | `BLOCKED`

---

## 1. Nguyên Tắc Thẩm Định Bắt Buộc (Audit Principles)
> [!CAUTION]
> **Tác nhân review KHÔNG ĐƯỢC tin vào lời tự nhận của tác nhân lập trình.**
> Reviewer bắt buộc phải:
> 1. Trực tiếp đọc mã nguồn (`git diff` hoặc file source).
> 2. Trực tiếp kiểm tra target của test case: Test có thực sự gọi và assert hàm mục tiêu hay kiểm tra đối tượng giả/khác?
> 3. Trực tiếp kiểm tra lệnh thực thi và trích xuất raw evidence (stdout/stderr/metrics/logs).
> 4. Kiểm tra đủ 4 Scenario Classes: Happy, Related, Edge, Conflict.

---

## 2. Đối Chiếu 4 Scenario Classes

| Class | Mã Test Case | File Test & Dòng | Target Function thực tế | Kết quả đo lường (Actual vs Expected) | Đánh giá |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Happy** | `TC-...-HAPPY-001` | `tests/...:L12-L30` | `theus::...` | Passed, latency: 12ms (exp: <50ms) | VALID |
| **Related** | `TC-...-RELATED-001` | `tests/...:L32-L55` | `theus::...` | State sync đúng across zones | VALID |
| **Edge** | `TC-...-EDGE-001` | `tests/...:L57-L80` | `theus::...` | Handled empty payload, 0 bytes leak | VALID |
| **Conflict** | `TC-...-CONFLICT-001` | `tests/...:L82-L110` | `theus::...` | OCC Conflict triggered, rollback OK | VALID |

---

## 3. Chống Gian Lận Kiểm Thử (Anti-Gaming Check)
- [ ] **Target Validation**: Tên test case có phản ánh đúng đối tượng được gọi bên trong hàm test không? (Phát hiện: Có/Không việc đổi tên test để giả mạo pass)
- [ ] **Meaningful Assertions**: Test có chứa assertions định lượng đo lường giá trị thực tế không, hay chỉ `assert True` / chỉ kiểm tra không crash?
- [ ] **Evidence Authenticity**: Có log, metric hoặc state dump thực tế đi kèm không?
- [ ] **Regression Check**: Các test cũ có bị sửa đổi hoặc xóa bỏ trái phép không?

---

## 4. Bằng Chứng Thực Thi (Execution Evidence)

```bash
# Lệnh thực thi do Reviewer chạy hoặc trích xuất từ CI
$ python scripts/Local_CI.py verify
# [Dán raw output / log kiểm tra vào đây]
```

### Raw Metrics / Logs
```text
[Trích đoạn log hoặc profiling chứng minh target criteria đạt chuẩn]
```

---

## 5. Kết Luận & Quyết Định
- [ ] Đạt chuẩn 100% -> Chấp thuận cho phép commit & đóng Task.
- [ ] Chưa đạt chuẩn -> Yêu cầu sửa đổi với các lý do cụ thể bên dưới.

### Ghi chú lý do từ chối (nếu có):
> 

