# NOTICE — pstack adaptations

The skills in the `poteto-mode`, `poteto-principles`, `principle-*`,
`blast-radius`, `benchmark-checklist`, `tdd`, and `show-me-your-work`
directories in this folder are adapted from **pstack** by Lauren Tan
(@poteto), Copyright (c) 2026 Lauren Tan, MIT License.

Second batch, adapted 2026-12-30 with hodge's approval after a
read-only comparison against upstream: `ketchup`, `interrogate`,
`sharpen`, `why`, `correct`, `reflect`, `session-handoff` (upstream
`pause-safely` and `session-pickup` playbooks merged into one skill),
and `swarm`. Same adaptation rules as below, plus: upstream review
panels and parallel-runner machinery were inlined as Muse subagent
fan-out with rerun verification and an explicit same-model limit;
repo/PR/CI objects were replaced with hodge's actual surfaces (Drive,
GitHub mirror, Space, drawings, thesis drafts, tracked items);
`correct`/`reflect` destinations are these custom skills, with
`~/AGENTS.md` and `~/MEMORY.md` changes requiring his approval.

Source: https://github.com/cursor/plugins (folder `pstack/`, main branch).

What was adapted, not copied verbatim:

- All model routing was deleted (model names/slugs, reasoning budgets,
  per-role model assignment, review-panel composition). Muse runs one
  model for the parent agent and all subagents; no cross-vendor review
  is promised anywhere in these files.
- Cursor-only mechanics were deleted or replaced with Muse equivalents:
  todolist tool -> tracking tracked items; Task/subagent_type delegation
  -> subagent.spawn with a written brief; `/loop` -> iteration via exec
  or a cron/workflow; control-ui/control-cli/deslop/BugBot/automations/
  worktrees/.mdc rules files/`~/.cursor` paths -> deleted or replaced
  with scratch dirs under `~/workspace/`, logs under the goal's
  `hidden_files/`, and the parent agent's live-browser task.
- Transcript/history references were redirected to `muse.db`,
  `muse.memory_search`, and conversation history.
- `disable-model-invocation: true` in upstream frontmatter is expressed
  here as `include_in_prompt: false` in each `skill.yaml`, plus an
  explicit invocation discipline in the router skill: these skills
  trigger only when the router or the user invokes them by name.
  Exception, second batch: `ketchup`, `why`, and `sharpen` carry
  `include_in_prompt: true` with trigger-scoped descriptions, so they
  can match when hodge asks for a catch-up, a decision's source, or a
  deeper prompt. The other five second-batch skills stay `false`.

Explicitly excluded (not ported): `setup-pstack`, `make-bot-ui`, the
`benny` automation pack, the shipping/autopilot/babysit/worktree-cleanup
playbooks, `statechart`, `ketchup-video`, `bootstrap.ts`, `watch-pr`,
and all `cursor-team-kit` references.

MIT License (from the upstream LICENSE file):

> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the
> "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish,
> distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to
> the following conditions:
>
> The above copyright notice and this permission notice shall be included
> in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
> EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
> MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
> IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
> CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
> TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
> SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
