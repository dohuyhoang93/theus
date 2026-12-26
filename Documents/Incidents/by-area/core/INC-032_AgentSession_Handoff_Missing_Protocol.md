---
id: INC-032
title: Missing AI Agent Session Handoff Protocol — AGENTS.md as Static Instruction vs Living State
area: core
severity: medium
introduced_in: v3.0.23 (throughout all sessions)
fixed_in: v3.0.28 (this session)
status: resolved
---

# INC-032: Missing AI Agent Session Handoff Protocol

## Summary

`AGENTS.md` đã được thiết kế như một tài liệu hướng dẫn tĩnh (static instruction manual) cho AI, nhưng không có cơ chế để một AI session truyền đạt **trạng thái làm việc hiện tại** (working state) cho AI session tiếp theo. Khi một phiên làm việc kết thúc (do timeout, context limit, hoặc user restart), AI session mới phải đọc lại toàn bộ codebase từ đầu để biết phải làm gì tiếp theo — một overhead lãng phí và dễ gây mất nhất quán về hiểu biết (context drift).

## Background

Theus là framework Rust+Python phức tạp đang phát triển tích cực. Mỗi phiên làm việc giải quyết các vấn đề kỹ thuật sâu (INC-027 → INC-031), và mỗi phiên để lại:
- Các bug đã fix nhưng chưa document đầy đủ
- Các incident đang mở (open) chưa có resolution
- Các refactor plan đã phân tích nhưng chưa implement
- Các test đang fail cần điều tra
- Các kiến trúc convention mới được phát hiện qua debug

Hiện tại `AGENTS.md` chỉ có:
- Lệnh build/test cơ bản
- Architecture anchors (file nào làm gì)
- Các coding conventions
- Link đến 1 open incident (INC-030)

Nhưng **không có**:
- Session state: đang làm gì, đến đâu
- Next actions được ưu tiên
- Danh sách đầy đủ open issues
- Discoveries quan trọng từ các session trước

## What Went Wrong

Khi AI mới bắt đầu phiên mới, nó không có đủ thông tin để:
1. Hiểu ngay **context kỹ thuật hiện tại** (version nào, incident nào đang mở)
2. Biết **ưu tiên công việc** tiếp theo
3. Tránh **lặp lại các phân tích** đã làm (re-discovering known root causes)
4. Tiếp tục **in-flight work** (công việc đang dở)

Điều này tạo ra "AI Context Drift" — mỗi session AI có thể đưa ra các đề xuất contradicting nhau do thiếu shared state.

## Impact

- **Lãng phí thời gian**: Mỗi session mất ~15-30 phút để "re-orient" trong codebase
- **Context Drift Risk**: AI mới có thể propose giải pháp đã được loại bỏ trong session trước
- **Mất liên tục**: Các in-flight refactor bị drop giữa chừng không có record
- **Duplicate Analysis**: Root cause analysis của cùng vấn đề bị thực hiện nhiều lần

## Root Cause

### Micro (Thiết kế tài liệu)
`AGENTS.md` được thiết kế theo mô hình **"Manual cho Robot"** (static reference), không phải **"Session Handoff Note"** (dynamic state). Không có convention nào yêu cầu AI cập nhật AGENTS.md sau mỗi session với trạng thái mới.

### Macro (Thiếu feedback loop)
Không có vòng phản hồi (feedback loop) giữa các AI sessions. Mỗi session là một silo độc lập. AGENTS.md không được thiết kế để là "shared memory" giữa các AI agents.

## Why This Was Hard to Detect

- Vấn đề chỉ xuất hiện **between sessions**, không phải within session
- Từng session riêng lẻ hoạt động tốt → không có failure signal rõ ràng
- "Context drift" âm thầm, không gây crash hay error message

## Resolution

Redesign `AGENTS.md` thành **AI Agent Handoff Document** với 3 phần:

1. **Static Instructions** (không thay đổi): commands, architecture anchors, conventions
2. **Session State** (cập nhật mỗi session): version, trạng thái hiện tại, open incidents
3. **Next Actions** (cập nhật mỗi session): danh sách ưu tiên công việc tiếp theo

Xem chi tiết format trong AGENTS.md đã được cập nhật.

## Long-Term Changes

- **Convention mới**: Mỗi AI session **PHẢI** cập nhật phần `## Current Session State` và `## Next Actions` trong AGENTS.md trước khi kết thúc
- **INC tracking**: Luôn liệt kê tất cả open incidents trong AGENTS.md
- **Discovery log**: Ghi lại các architectural discoveries quan trọng

## Preventive Actions

1. **Template hóa phần session state** trong AGENTS.md với placeholder rõ ràng
2. **Convention trong AGENTS.md**: "Nếu bạn đang đọc file này ở đầu session, hãy cập nhật `Current Session State` trước khi kết thúc"
3. **Link 2 chiều**: Incidents reference lẫn nhau; AGENTS.md reference tất cả open INC

## Related

- INC-030: O(N²) Sequential Write Latency — còn OPEN, cần fix trong v3.0.28
- Technical Debt Report v3.0.23
- ADR (future): ADR về AI Agent Coordination Protocol

## Lessons Learned

1. **"Documentation for humans" ≠ "Handoff protocol for AI"**: AI cần structured state để resume work, không chỉ cần reference manual
2. **Living documents beat static manuals**: Tài liệu tốt nhất cho AI là tài liệu phản ánh trạng thái thực tế, không phải intent ban đầu
3. **Shared memory is architecture**: Protocol giao tiếp giữa các AI sessions là một vấn đề kiến trúc, không phải detail nhỏ

