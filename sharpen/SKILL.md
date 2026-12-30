---
name: sharpen
description: "Make a task or prompt deeper, not bigger, then rewrite it ready to send. Use before delegating a large task to a subagent, Grok, or Antigravity, or when hodge asks to sharpen / 打磨一下这个提示词 / 把任务问深一点. Rewrites the prompt only; it does not do the task."
---

# Sharpen

Hodge wants a deeper version of this task, not a bigger one. Before
rewriting it, answer four questions:

1. What would a top professional in this field do here that he is not
   asking for?
2. What is the rawest material they would start from, instead of what
   has already been digested for him? (The original draft, the raw
   data, the source drawing, the account page itself, not a summary of
   a summary.)
3. What specific methods and tools would they use?
4. What, other than the agent or hodge, would show the result is
   right? Name the external check: a standard, a rerun, a source
   document, a rendered artifact he can see.

Then rewrite the prompt to ask for exactly that.

The rewritten prompt asks the agent to prototype any choice an
experiment can settle and recommend an option based on what it
observed. Product or preference choices that no experiment can settle
stay with hodge; the prompt names them as his calls instead of letting
the agent decide silently.

Keep the rewrite in his English/Chinese mix, conclusion first, direct
and short. Deeper does not mean longer: cut anything that does not
change what the agent does. Carry his standing constraints into the
prompt where they bind (locked baselines, red lines, denominators,
"only change what I named"), and state the deliverable and how it will
be verified. Do not smuggle in scope he did not ask for; if the four
questions surface a bigger task, name it as a separate option for him
to approve, not as part of the rewrite.

**Reply:** the four answers in brief, then the rewritten prompt ready
to send. Do not start the task itself.

---
Adapted from pstack by Lauren Tan (@poteto), Copyright (c) 2026 Lauren Tan, MIT License — https://github.com/cursor/plugins (pstack/).
