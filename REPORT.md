# Lab Report — Day 27: HITL PR Review Agent

- **Họ tên:** Chu Bá Tuấn Anh
- **MSSV:** 2A202600012
- **Ngày:** 15/05/2026

---

## 1. Tổng quan

Bài lab xây dựng một **Human-in-the-Loop (HITL) PR Review Agent** sử dụng **LangGraph**, có khả năng:
- Tự động đọc Pull Request từ GitHub, phân tích code changes, đề xuất review comments
- Routing theo confidence score để quyết định mức độ can thiệp của con người
- Ghi lại toàn bộ quyết định vào SQLite audit trail
- Cung cấp Streamlit web UI cho reviewer

**Tech stack:** Python 3.11+, LangGraph, LangChain, OpenAI GPT-4o-mini, httpx (GitHub REST API), aiosqlite, Streamlit, Rich, uv (package manager)

---

## 2. Kết quả từng Exercise

### Exercise 1 — Confidence Routing (`exercises/exercise_1_confidence.py`)

**Mục tiêu:** Xây dựng LangGraph cơ bản: fetch PR → analyze (LLM) → route theo confidence.

**Đã implement:**
- `node_analyze`: Gọi LLM với `with_structured_output(PRAnalysis)` để phân tích diff
- `node_route`: So sánh confidence với `AUTO_APPROVE_THRESHOLD` (0.73) và `ESCALATE_THRESHOLD` (0.58) để route
- `build_graph`: Wiring 6 nodes + conditional edges

**Kết quả:** PR #1 → `auto_approve` (confidence ~85%), PR #2 → `escalate` (confidence ~55%). Hai PR đi vào hai nhánh khác nhau ✓

---

### Exercise 2 — HITL với `interrupt()` (`exercises/exercise_2_hitl.py`)

**Mục tiêu:** Biến `human_approval` thành real pause-and-ask sử dụng `interrupt()` + `Command(resume=...)`.

**Đã implement:**
- `node_human_approval`: Gọi `interrupt()` với payload chứa confidence, summary, comments, diff_preview
- Compile graph với `checkpointer=MemorySaver()`
- While loop trong `main()` để xử lý interrupt/resume cycle

**Kết quả:** Graph pause đúng tại `human_approval`, hiện Rich panel cho reviewer chọn approve/reject/edit ✓

---

### Exercise 3 — Escalation Q&A (`exercises/exercise_3_escalation.py`)

**Mục tiêu:** Khi confidence thấp, agent hỏi câu hỏi cụ thể thay vì approve/reject.

**Đã implement:**
- Enhanced system prompt: yêu cầu LLM populate `escalation_questions` khi confidence < 60%
- `node_escalate`: `interrupt()` với `kind="escalation"` + danh sách questions
- `node_synthesize`: Re-prompt LLM với reviewer answers → refined analysis
- Graph wiring: `escalate → synthesize → commit`

**Kết quả chạy thực tế (PR #2):**
```
→ fetch_pr: 4 files, head 501f95e
→ analyze:  confidence=55%, 4 question(s)
→ route:    decision=escalate (confidence=55%)

Escalation questions:
  Q1: Rationale for using MD5 for password hashing in auth.py (line 7)?
  Q2: Secure method for storing tokens instead of plaintext (auth.py, line 20)?
  Q3: Refactor add method in storage.py (line 22) to prevent SQL injection?
  Q4: Plan for dynamically retrieving user ID instead of hard-coding (sync.py, line 35)?

→ synthesize: refined confidence=70%
→ commit:     posted comment to PR #2
final_action = committed_after_escalation ✓
```

Agent đã phát hiện đúng các vấn đề bảo mật: MD5 hashing, plaintext token, SQL injection, hard-coded user_id.

---

### Exercise 4 — SQLite Audit Trail (`exercises/exercise_4_audit.py`)

**Mục tiêu:** Ghi structured audit event cho mỗi bước, sử dụng `AsyncSqliteSaver` để resume sau crash.

**Đã implement:**
- `audit()` helper: Gọi `write_audit_event()` với thread_id, pr_url, AuditEntry
- AuditEntry cho mỗi node: `fetch_pr`, `analyze`, `route`, `human_approval` (before+after), `commit`, `auto_approve`, `escalate` (before+after), `synthesize`
- Tổng cộng 10 TODOs hoàn thành

**Kết quả chạy thực tế (PR #1):**
```
→ fetch_pr:     3 files, head 1646156
→ analyze:      confidence=85%, 3 comment(s)
→ route:        decision=auto_approve (confidence=85%)
→ auto_approve: posted comment to PR #1
final_action = auto_committed ✓
```

**Audit replay:**
```
thread_id: 8ccda97d-b9ee-4376-b188-c72fe21db4c2
PR:        https://github.com/VinUni-AI20k/PR-Demo/pull/1
Events:    4 (fetch_pr → analyze → route → auto_approve)
Risk:      med → low (auto-approved)
```

---

### Exercise 5 — Streamlit UI (`app.py`)

**Mục tiêu:** Web UI bọc toàn bộ LangGraph flow, cho phép reviewer thao tác từ browser.

**Đã implement:**
- Import `build_graph` từ exercise 4
- Sidebar: Query `audit_events` hiển thị recent sessions
- `render_approval_card`: 3 buttons Approve/Reject/Edit + feedback input
- `render_escalation_card`: Dynamic form với text_input cho mỗi escalation question
- `run_graph`: Build graph với `AsyncSqliteSaver`, invoke hoặc resume tuỳ `resume_value`

**Kết quả chạy thực tế:**
```
Streamlit server: http://localhost:8501
Submitted PR #1 → auto_approve → posted comment ✓
```

---

## 3. Confidence Routing — Tổng hợp

| PR                               | Confidence | Branch         | Kết quả                                                 |
| -------------------------------- | ---------- | -------------- | ------------------------------------------------------- |
| #1 — Add task priority field     | 85%        | `auto_approve` | Comment posted tự động, không cần human                 |
| #2 — Add user login + cloud sync | 55%        | `escalate`     | Agent hỏi 4 câu hỏi → synthesize → refined 70% → posted |

Routing hoạt động đúng theo thresholds: `AUTO_APPROVE_THRESHOLD = 0.73`, `ESCALATE_THRESHOLD = 0.58`.

---

## 4. Deliverables Checklist

| Deliverable              | Status | File(s)                                                      |
| ------------------------ | ------ | ------------------------------------------------------------ |
| HITL Agent               | ✅      | `exercises/exercise_1-4_*.py`                                |
| Approval UI (Streamlit)  | ✅      | `app.py`                                                     |
| Confidence-based routing | ✅      | `common/schemas.py` + exercises                              |
| Audit trail (SQLite)     | ✅      | `exercise_4_audit.py`, `audit/schema.sql`, `audit/replay.py` |

---

## 5. Cách chạy

```bash
# Setup
uv sync
cp .env.example .env   # Điền OPENROUTER_API_KEY và GITHUB_TOKEN

# Exercise 1 — Confidence routing
uv run python exercises/exercise_1_confidence.py --pr https://github.com/VinUni-AI20k/PR-Demo/pull/1

# Exercise 2 — HITL interrupt (interactive)
uv run python exercises/exercise_2_hitl.py --pr https://github.com/VinUni-AI20k/PR-Demo/pull/1

# Exercise 3 — Escalation Q&A (interactive)
uv run python exercises/exercise_3_escalation.py --pr https://github.com/VinUni-AI20k/PR-Demo/pull/2

# Exercise 4 — Audit trail
uv run python exercises/exercise_4_audit.py --pr https://github.com/VinUni-AI20k/PR-Demo/pull/1
uv run python -m audit.replay --list
uv run python -m audit.replay --thread <thread_id>

# Exercise 5 — Streamlit web UI
uv run streamlit run app.py
```
