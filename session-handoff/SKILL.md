---
name: session-handoff
description: "Pause long work cleanly and resume it cold: write a resume note a fresh agent can start from (intent, progress, verified to where, next step, gotchas, locked baseline version), and on pickup rebuild done vs pending without redoing finished work. Invoke by name when pausing or taking over a multi-day task. Reporting what happened while hodge was away is ketchup."
---

# Session handoff

Long work here crosses days, chats, and agents. The failure mode is
not lost files; it is lost state: what was verified, against which
baseline, and what was still only claimed. This skill owns both ends
of the handoff.

## Pausing

Explicit only. A stop, pause, or audit request from hodge ends the run;
"keep going" and "don't stop" never override it, and pausing is never
a reason to create a cron job or schedule a resumption he did not ask
for.

1. Stop at a safe boundary. Finish the current atomic step or back out
   of it. Start nothing new, and close or explicitly hand over any
   running subagents; name which, and their state.
2. Take no irreversible action to pause. No push, publish, send, or
   purchase to "tidy up" unless it was already approved and in flight.
3. Make the work durable. Files land in the workspace, not `/tmp`:
   the goal's `hidden_files/` for working state, the task directory
   for artifacts. If a copy must exist in Drive, GitHub, or a Space,
   state for each of the three whether it is synced, stale, or not yet
   written, with the version or commit that proves it. If the current
   state is broken, say so in one line, not buried.
4. Write the resume note next to the work. Capture: intent in hodge's
   terms; progress; what is verified and how (the actual check that
   ran, on the actual artifact); what is claimed but not yet checked;
   the locked baseline or version this work is against; decisions he
   already made that must not be re-raised; open items waiting on him,
   separated from items the agent can do itself; next step; key file
   paths; gotchas. Point at a **show-me-your-work** trail if one
   exists instead of duplicating it.

**Reply:** where the work stopped, what is on disk versus only in this
chat (paths, no dumps), the state of Drive/GitHub/Space copies, and
the first action on resume. This is a pause, not a final report, and
nothing waiting on hodge is reported as done.

## Picking up

You own the resume point. Read the prior trail; do not redo it.

1. Locate the trail: the resume note, the decision log, the tracked
   item, the goal's files, and the relevant chat. Read the note and
   the last messages first, then scan back for decision points. Parse
   a long transcript in a subagent and keep the reduced timeline in
   the main thread. Do not read unrelated chats to fill gaps; ask
   hodge or state the gap.
2. Reconstruct operational state. Confirm the locked baseline version
   first, then what already landed (files on disk, Drive/GitHub/Space
   state read back, not assumed), open items, and decisions made. The
   prior trail is authoritative input; resist re-deriving it.
3. Diff done versus pending. Compare what shipped against what was
   planned, name the resume point, and do not re-run finished work. A
   "verify from scratch" pass treats the trail as untrustworthy; the
   one exception is step 4.
4. Verify inherited claims against the original goal on the real
   artifact: open what hodge will actually see, read back the synced
   copy, rerun the one check the conclusion rests on. A prior
   self-report is not proof, and "done" in a note means checked, or
   it gets downgraded to claimed.
5. Route the remaining work and pick the verdict: continue execution,
   ship a finished recommendation, ratify or override a prior
   conclusion (his call when it overrides his decision), or postmortem
   a failed run.

**Reply:** where the prior agent stopped, what you inherited versus
redid (ideally nothing redone), which inherited claims you verified on
the real artifact, the resume point, and the outcome.

---
Adapted from pstack by Lauren Tan (@poteto), Copyright (c) 2026 Lauren Tan, MIT License — https://github.com/cursor/plugins (pstack/).
