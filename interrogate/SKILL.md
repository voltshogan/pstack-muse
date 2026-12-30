---
name: interrogate
description: "Adversarial review that generates findings: several subagent adversaries try to break a change, design, experiment code, or audit object, and only findings proven by a run or an exact source line survive. Report only, never fix. Invoke by name. Consolidating or arbitrating audit reports that already exist is audit_arbitration_consolidation, not this."
---

# Interrogate

Adversaries try to break a change, a design, or an audit object. A
finding survives only when a run or an exact source line proves it.
Report the findings. Do not apply fixes; fixing is a separate task
hodge approves.

**Same-model limit, stated plainly.** Every adversary here runs on the
same model as the parent agent. Different briefs separate the angles,
not the vendor, so blind spots can be correlated: all adversaries can
miss the same thing. This is not a cross-vendor panel and must never
be reported as one. When a genuinely independent vendor's judgment
matters (a thesis audit verdict, a high-stakes design), say so and
route that check through Grok or Antigravity with a written brief
hodge approves, instead of pretending this fan-out covers it.

## Frame

The scope is what hodge names: a diff, a script, an experiment
pipeline, a drawing generator, a plan. Restate the intent in your own
words from his message and the governing documents (the locked
baseline, the red lines, the decisions already made). Ask him when the
intent is unclear; do not interrogate against an intent you invented.
Name what counts as breaking it before anyone starts.

## Fan out

Spawn the adversaries in parallel with `subagent.spawn`, each with a
written, standalone brief and its own scratch directory under
`~/workspace/` (or `/tmp` for throwaway repros). No shared mutable
state between adversaries. Vary the briefs by angle, for example:
correctness of the core logic, boundary and empty-input cases,
data-isolation and leakage paths, and whether the claimed result
actually follows from the evidence. The brief to each adversary:

> Break this. Prove each finding with a run against the real thing: a
> failing test, a repro script, command output showing the wrong
> behavior, or the exact source line that contradicts the governing
> document. For a design or plan, run a prototype or probe the current
> artifacts. Keep repros in your own scratch directory. Report each
> finding with a title, the exact command or line, the output it
> printed, and the output the intent requires. Leave out anything you
> did not run or cannot point to. That covers style, naming,
> structure, and risks that need a future change to matter. No
> findings is a valid result.

## Verify

Rerun each finding's command yourself, or read the cited line in the
real file. Keep a finding when the output shows the failure and the
failure breaks the stated intent. Drop the rest, including findings
that are true but outside the scope hodge named; note those separately
in one line rather than inflating the list. Merge findings that share
a root cause. Denominators stay exact: say how many adversaries ran,
how many findings each raised, and how many survived, without mixing
denominators between different counts.

## Output

- **Intent**: the restatement, and the governing baseline it came from.
- **Findings**: each verified finding with the command or line, its
  output, how it breaks the intent, and which adversaries found it.
  Say "no verified findings" when none survive; that is a legitimate
  result, not a failed review.
- **Dropped**: per adversary, the count dropped and why.
- **Limit**: one line restating the same-model limit, and whether a
  cross-vendor check is still warranted.

---
Adapted from pstack by Lauren Tan (@poteto), Copyright (c) 2026 Lauren Tan, MIT License — https://github.com/cursor/plugins (pstack/).
