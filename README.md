# pstack-muse

A port of the **pstack** minimal set, adapted for **Muse** (Meta's personal
AI agent). pstack turns a coding agent into a rigorous engineering team:
go deep before going fast, write less but higher-quality code, and verify
with real runtime evidence before calling a job done.

## Origin and thanks

This is an adaptation, not an original work. The upstream project is
**pstack** by **Lauren Tan ([@poteto](https://x.com/poteto))**, an engineer
at Cursor and a React core team member. Thank you, Lauren, for publishing
her everyday workflow as open source — this port would not exist without it.

- Upstream: <https://github.com/cursor/plugins> (folder `pstack/`, MIT License)
- This port keeps the substance of the upstream skills and playbooks, and
  rewrites only the harness-specific mechanics (see below).
- Not affiliated with Cursor, Lauren Tan, or Meta.

## What is included

30 skills, each a directory with `SKILL.md` + `skill.yaml`:

- `poteto-mode` — the router. Start a task here: it matches one of three
  playbooks, writes the steps into tracked items, delegates via subagents,
  and demands verification evidence before reporting back. Playbooks live
  in `poteto-mode/playbooks/`: `bug-fix`, `feature`, `refactoring`.
- `poteto-principles` — index of the 24 engineering principles.
- `principle-*` (24) — the principles themselves, near-verbatim from
  upstream: prove-it-works, subtract-before-you-add, fix-root-causes,
  guard-the-context-window, and 20 more.
- `blast-radius`, `benchmark-checklist`, `tdd` — the verification trio.
- `show-me-your-work` — decision-log discipline for long or unattended
  tasks (includes a small benign local TSV append script, `log.sh`).

## What was adapted

Muse runs **one model** for the parent agent and all subagents, with no
per-role model selection and no reasoning-budget knob. So:

- **All model routing was deleted**: model names/slugs, reasoning levels,
  per-role model assignment, and multi-model review panels. Second opinions
  here are independent briefs on the same model — the files say so wherever
  upstream promised a cross-vendor panel.
- **Invocation discipline**: upstream's `disable-model-invocation: true`
  is expressed as `include_in_prompt: false` in every `skill.yaml`, plus an
  explicit rule in the router: these skills trigger only when the router or
  the user invokes them by name.
- **Harness mechanics translated**: todolist → tracking tracked items;
  Task/subagent delegation → subagent spawn with a written brief; `/loop` →
  iteration via shell or scheduled workflow; Cursor-only features (BugBot,
  automations, worktrees, `.mdc` rules, `~/.cursor` paths, control skills)
  → deleted or replaced with workspace scratch dirs, goal `hidden_files/`
  logs, and the parent agent's live-browser task.
- History/transcript references → the agent's conversation history, memory
  search, and database.

## What was excluded (and why)

- `setup-pstack` — its whole purpose is picking models per role and writing
  Cursor rules files. Meaningless on a single-model harness.
- `make-bot-ui` — needs Cursor routine/webhook APIs.
- `benny` automation pack, `shipping` / `autopilot` / `babysit` /
  `worktree-cleanup` playbooks, `statechart`, `ketchup-video` — all depend
  on Cursor-only services or toolchains.
- `cursor-team-kit` skills (`deslop`, `control-ui`, `control-cli`) are not
  part of pstack upstream either; references to them were removed.

## How to use

Copy the skill directories into `~/workspace/custom-skills/` (keep the
`NOTICE.md` alongside them), then ask Muse to run `poteto-mode` with a goal
and how you will know it is done, for example:

> Run poteto-mode: this command drifts every 750ms when idle. Reproduce
> first, then fix and verify.

The router picks the playbook, copies its steps into tracked items, and
runs the other skills as the steps need them. The principles are consulted
through the router, not loaded up front, so an idle session pays almost
no context for them.

## License

MIT License — see `LICENSE`. Copyright (c) 2026 Lauren Tan for the
original work; adaptations copyright (c) 2026 voltshogan. The MIT terms
require keeping the copyright notice; it is retained in `LICENSE` and in
the footer of every adapted `SKILL.md`.
