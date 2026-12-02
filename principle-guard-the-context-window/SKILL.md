---
name: principle-guard-the-context-window
description: "Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents; keep summaries in the main thread, not raw payloads."
---

# Guard the Context Window

**Why:** Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

**Pattern:**
- **Size phases and cap scope.** Limit files per phase, set turn budgets, account for mechanism costs.
- **Route bulk to subagents.** A subagent reads the long file or the large output and returns a summary. The main thread keeps the summary, never the raw payload.
- **Re-ground instead of re-reading.** When context is long, re-read the source file rather than trusting a stale summary of it.

---
Adapted from pstack by Lauren Tan (@poteto), MIT License — https://github.com/cursor/plugins (pstack/).
