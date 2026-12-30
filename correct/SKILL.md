---
name: correct
description: "Turn repeated corrections into structure: group mistakes that have happened twice into classes, fix each at the highest level that works (eliminate by architecture, then an enforced check, then a test, docs last), prove each new check fails on a real past mistake, and keep a rule-to-enforcement table. Invoke by name, or when hodge corrects the same mistake again. Mining one conversation for skill edits is reflect."
---

# Correct

Hodge keeps correcting the same mistakes. Owning a mistake means
turning it into a rule on the spot; this skill goes one step further
and makes the mistake hard or impossible to repeat, instead of relying
on the next agent remembering.

Assume every future agent sees only the files it opened, copies the
nearest example, and takes the shortest path that looks done. Design
the workspace, the checklist, and the checks so the easy path is the
right one.

## Find the mistake classes

Read the evidence: his corrections in chat, the alignment record of
past frictions, decision logs, and the artifacts where the mistake
landed. Group mistakes into classes. A class counts once it has
happened twice; a one-off gets fixed and noted, not engineered
against. Name each class by the failure, not by the incident: "changed
what he did not name in a drawing revision", "quoted a price or date
from a stale record", "reported a Space updated without opening what
he sees", "mixed denominators between two counts".

## Fix each class at the highest level that works

1. **Eliminate it with structure.** One source of truth instead of
   hand-synced copies. A named-items checklist generated from his
   instruction before a revision starts. Delete the old version, old
   path, or dead example an agent would copy. Make the wrong thing
   unrepresentable: a template with no slot for the invented field.
2. **Enforce it with a check whose failure names the fix.** A diff
   gate on a drawing revision that lists every element that moved and
   fails on any he did not name. A date or price claim that must cite
   the account page or official source checked this session. A
   symbol-and-denominator validator over a thesis table before it
   ships. If the pattern is already common, fail only when a change
   adds more.
3. **Test the behavior.** Fix or delete any check that still passes
   when the behavior it guards breaks, or that fails when only
   internals change.
4. **Write docs or rules last, only for judgment calls.** Nothing
   fails when an agent skips them, so they are the weakest level, not
   the default.

Small things do not get structure. If the fix costs more than the
mistake class has ever cost, say so and stop at a rule. Overbuilt
gates are their own failure mode: they get bypassed, then trusted.

## Fix and prove

Fix the most frequent classes now, one at a time. Prove each new check
fails on a real past mistake: run it against the actual earlier
artifact, record, or transcript that went wrong, and show the failure
output. A check that has never been seen to fail is decoration.
Exceptions carry a reason, an expiry, and hodge's approval.

## Keep the rule table

Keep a table pairing each rule with what enforces it, next to the
skill or workflow it guards. When hodge corrects a mistake, fix it and
add or update the row. If the rule was already written and nothing
enforced it, that is a repeat: fix it at the highest level in the same
change, do not just reword the rule. Drop a rule once its mistake
can't happen. Changes to `~/AGENTS.md` or `~/MEMORY.md` themselves
need his approval; propose the exact wording, do not edit first.

**Reply:** each class with its evidence (the two occurrences), the
level picked, why a higher level did not work, and the proof the new
check fails on the past mistake.

---
Adapted from pstack by Lauren Tan (@poteto), Copyright (c) 2026 Lauren Tan, MIT License — https://github.com/cursor/plugins (pstack/).
