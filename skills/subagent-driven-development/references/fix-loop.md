# The Fix Loop

Part of superpowers:subagent-driven-development. The task review reported
spec ❌, a Critical or Important finding, or a ⚠️ item you confirmed as a real
gap.

Before the loop starts, two routes leave it immediately:

- Record Minor findings in the progress ledger as you go
  (`Task <N>: minor (deferred): <one-liner>`), and point the final
  whole-branch review at that list so it can triage which must be fixed
  before merge. A roll-up nobody reads is a silent discard. Minor findings
  never enter the loop.
- A finding labeled plan-mandated — or any finding that conflicts with
  what the plan's text requires — is yours to rule on: weigh the finding
  against the plan text, decide with the spec as the binding authority, and
  ledger the ruling before you act on it. Do not dismiss the finding because
  the plan mandates it, and do not dispatch a fix that contradicts the plan
  without a recorded ruling.
Everything else enters the loop. A fix round is one fix dispatch plus one
scoped re-review. There is no fixed round cap: from round 3 on, every further
round has to be earned at a checkpoint.

**Rounds 1-2 — resume the original implementer.** Send it only the open
Critical and Important findings, verbatim, each naming the class with every
instance. Its context is intact: it knows the task, the code, and its own
choices. If your harness cannot send another message to a live subagent,
dispatch a fresh `coder` carrying the brief path, the report-file path, and the
findings — the report file is the persistent memory either way.

**Round 3 onward — checkpoint before every round.** Ask the implementer to
defend another round: open findings per round so far (the trend), whether the
latest are new classes or ones that came back, any fix that undid an earlier
one, what the next round changes, and its recommendation. You rule:

- **Continue:** the open count is falling and the findings are genuinely new.
  Resume the implementer.
- **Raise effort:** the open findings are missed cases or unrun checks. Resume
  the implementer at higher effort.
- **Escalate the model:** the same problem survived an effort raise, or its
  fixes keep breaking something new the same way. Dispatch a fresh `coder` on a
  more capable model with the brief path, the report-file path, the open
  findings, and: "A prior implementer attempted this task [R] times; you own it
  now. Read the report file for what was tried."
- **Hard stop:** the count is flat or rising, findings come back after being
  fixed, fixes contradict each other, or the findings trace to the plan's
  design. The approach is the problem. Take the breaker below, and put the
  pattern under **Needs from you** in your final message.

Ledger every ruling:
`Task <N>: checkpoint R<R> — <continue|effort|model|hard stop> — <why>`.

Other tasks keep running while one is in its fix loop.

**Every round, either way:** the implementer fixes, appends its fix report to
the same report file, and returns the short contract. You then run the tests
covering the amended code, append the command and output to the report file, and
commit the fix by path. Dispatch the re-review once those are in place. A
one-line fix does not need the whole suite.

**The re-review is scoped.** Run `bash scripts/review-package PLAN_FILE FIX_BASE HEAD`
by its absolute path, from the working tree you're executing in, where FIX_BASE is the commit before this fix and HEAD is the fix commit itself (other tasks commit to the same branch, so never use the moving HEAD), and dispatch
[re-review-prompt.md](../re-review-prompt.md) with the findings list, the
brief, the report file, and the printed diff path. The re-reviewer verdicts
each finding ADDRESSED or NOT ADDRESSED and flags new breakage in the fix
diff only. New Critical/Important breakage in the fix diff joins the open
findings list. Out-of-scope observations go to the ledger as deferred
minors — they never extend the loop.

**After each round,** append to the ledger:
`Task <N>: fix round <R> (<X> addressed, <Y> open — <finding one-liners>; commits <a7>..<b7>)`

Never fix findings yourself in the controller session — your context stays
clean for coordination, and controller fixes skip review.

**The breaker.** When a checkpoint ends in a hard stop, stop dispatching fixes
for this task. Adjudicate each open finding yourself — you hold the plan and
the cross-task context the reviewer lacks:

- **The reviewer is wrong, or the point is contestable:** park it —
  `Task <N>: parked — <finding> — Ruling: <why the code stands>`. The final
  review sees both sides.
- **Real, but nothing downstream builds on it:** park it the same way, with
  a ruling that says it's real and deferred.
- **Real and load-bearing** — a later task builds on it, or it reveals a
  plan defect: rule on the smallest change that unblocks the dependent work,
  ledger it as `Task <N>: Ruling: <finding> — <what you decided and why>`,
  and carry it into the next task's dispatch. Parking a structural failure
  silently lets every dependent task build on it. Stop only when the defect
  leaves every path forward a guess.

Adjudicate only after a hard stop. Adjudicating earlier to end a loop is
pre-judging with a different name. Every adjudication is a ledger entry —
a silent discard is forbidden.
