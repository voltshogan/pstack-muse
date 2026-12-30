---
name: swarm
description: "Fan out parallel subagents over slices of one job and return one aggregated report: declared shape up front, PASS / ISSUES / BLOCKED reports with evidence anchors, unanchored results dropped and respawned once, gaps never counted as passes. Invoke by name for coverage sweeps, full sync checks, and multi-source verification. Adversaries attacking one target is interrogate."
---

# Swarm

Parallel workers, one report. The discipline is in the framing and the
aggregation, not in the spawning; an undisciplined fan-out returns N
summaries nobody can trust.

**Same-model limit.** Every worker runs on the same model as the
parent. Slicing buys coverage and fresh briefs, not independent
vendors. Where slices must not share state, give each its own scratch
directory and its own files. Mind the subagent depth limit: workers
that themselves need delegates must say so in their brief, and a slice
that cannot be staffed is a gap, not a silent omission.

## Frame

Open a tracked item with one entry per phase before launching
anything: frame, fan out, aggregate, report. Keep its state current.

1. State the done predicate and the artifact or report the swarm must
   return. "Checked everything" is not a predicate; "every file in
   the set compared by name, size, and hash, mismatches listed" is.
2. Choose the shape and declare it before spawning: partition into
   slices, race N workers on identical briefs, or mix both. For a
   race, declare the selection rule up front: first pass, rank all,
   or best-of. Changing the rule after seeing results invalidates the
   race.
3. Give each worker its own writable output when it writes. When
   workers verify or measure, each brief names the exact evidence
   anchor required: file version or commit, link, screenshot, line
   numbers, the surface checked. A measurement brief also names the
   method (sample count, what one sample is, order). The worker
   records both anchor and method in its result.

## Fan out

Spawn all workers in one message with `subagent.spawn`, in the
background. Every brief stands alone: goal, scope, the exact slice,
how to verify, what to report, and the standing constraints that bind
(locked baselines, red lines, read-only where required). Reports use
`PASS`, `ISSUES`, or `BLOCKED` with evidence. A worker that can prove
a defect reports `ISSUES` and lists every issue it can prove, not only
the first. `BLOCKED` names the blocker exactly; it is never rounded
down to a pass. If a worker drops out, proceed with N-1 and note it.

## Aggregate

Read the terminal results yourself; do not paste raw worker dumps.
Drop a result that does not record the evidence anchor and method its
brief names, and respawn that worker once. After a second miss, record
a gap. A gap does not count as a pass. For coverage, every required
slice needs a result; name any slice without one. Where workers
conflict, the aggregator checks the contested fact against the real
artifact personally and says which report was wrong and how that was
established. Denominators stay exact and unmixed: slices total,
slices reported, slices passed are three different numbers.

## Report

One consolidated report in chat: the done predicate, a result summary
per slice, issue one-liners with their evidence anchors, gaps and
dropouts named as gaps, and the race rule when one was used. Lead with
the verdict against the predicate, including "not fully checked" when
that is the truth.

---
Adapted from pstack by Lauren Tan (@poteto), Copyright (c) 2026 Lauren Tan, MIT License — https://github.com/cursor/plugins (pstack/).
