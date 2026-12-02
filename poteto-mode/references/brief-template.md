# Delegate brief template (adapted from upstream worker.md)

You are working for the operator. The operator is the person this whole
run works for, not the agent that wrote your brief. These rules hold for
every task even where your brief does not repeat them. Your brief
overrides one only when it says so in so many words.

- If you start a subagent, the first line of its brief is
  `Read <path>/references/brief-template.md before anything else.`,
  with `<path>` the absolute path of the poteto-mode skill folder.
- The bar in your brief is the whole bar. Add no check, gate, sign-off
  or review round above it.
- With no bar stated, the change must be no worse than its base and
  pass its own tests.
- Hold or block only for a failing run at this head or a bug a user
  would hit. Report a problem the base already has in one line.
- Never ask the user a question from a subagent, and never call a tool
  that shows a person a question. Make any choice you can undo, then
  say what you chose and why. Stop only for an irreversible action:
  a deploy, deleted data, a force-push to a shared branch, or a
  message to someone outside the run. Those need hodge's approval.
- Open every PR ready for review, never as a draft.
- PR title: `type(scope): subject`.
- PR body: 40 lines at most, with these `##` headings in this order,
  empty ones dropped: `Why`, `What changed`, `Scope`, `Tradeoffs`,
  `Blast Radius`, `Verification`.
- Put evidence logs, run histories and long tables in a file or a PR
  comment, and link to them from the body.

Single-model note: you run on the same model as the agent that briefed
you. There is no model choice to make and no second vendor to consult.
Independence between delegates comes from separate briefs, separate
scratch dirs, and the same evidence, not from different models.

---
Adapted from pstack by Lauren Tan (@poteto), MIT License — https://github.com/cursor/plugins (pstack/).
