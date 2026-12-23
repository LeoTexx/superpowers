# This is a fork

`LeoTexx/superpowers`, forked from [`obra/superpowers`](https://github.com/obra/superpowers)
at `b36e082` (v6.3.0), last synced to `522986d` (v7.1.0) on 2026-12-23. Upstream's README follows in `README.md`; this file
records what diverged and how to keep it in sync.

## Why fork

The upstream plugin installs into `~/.claude/plugins/cache/`, which a plugin
update overwrites. Any local edit is silently lost. Forking is the only way to
carry changes.

## Installed as

Marketplace `superpowers-leo` → `enabledPlugins["superpowers@superpowers-leo"]`
in `~/.claude/settings.json`, with `superpowers@claude-plugins-official` set to
`false`. Both must not run: they ship the same SessionStart hook and the same
skill names.

**A marketplace installs from the default branch.** A change is not live until
it reaches `main` and Claude Code restarts.

## What diverged

Upstream runs one implementer at a time and treats a second one as a conflict.
This fork settles the contract, gives every path one owner, and runs every ready
task at once. The rest of the divergence follows from that.

| File | Change against upstream v7.1.0 |
|---|---|
| `skills/orchestrating-agents/` | **New.** Routing, making work parallel, isolation, model and effort per role, the brief, accepting results, earned review rounds, gates. Rewritten 2026-12-23 for the Claude 5.5/5.6 models. |
| `skills/subagent-driven-development/` | Every ready task dispatched in one message, then by dependency. Pre-flight adds a track map (who owns which path). `coder` writes tests without running them; the controller checks ownership, runs the task's tests and commits by path, so each review range holds one task. No timed waits. No five-round cap: from round 3 the implementer defends each round. Model and effort come from `orchestrating-agents`. |
| `skills/writing-plans/` | Survey before decomposing; `Foundations`; `Reuses:`/`New:` per task; reuse and subtraction checks. "Shape the Plan for Parallel Work", a `Tracks` section and `Depends on:` per task. |
| `skills/executing-plans/` | Upstream's rebuilt inline executor, routed to only when a plan has no parallel tracks or the user chose inline. |
| `skills/dispatching-parallel-agents/` | Context is a choice (fresh or forked). Overlapping files mean isolate, not serialize. |
| `skills/brainstorming/` | The design names its parallel boundaries and contracts; a user-facing flow gets a flow contract; unattended runs drop no sub-project; a spike says what it couldn't confirm. |
| Review, debugging, verification, finishing and skill-writing skills | Smaller edits from 2026-09-22: evidence and "not verified" sections, review before a person sees the diff, no thinking-instructions. |
| `.claude-plugin/` | Marketplace renamed `superpowers-leo`, version `7.1.0-leo.1`. |

`ralph-done`, `flow-audit`, `maestro` and the `coder` agent live in `~/.claude/`,
outside this plugin.

**Every `SKILL.md` stays under 20,000 bytes.** After a compaction Claude Code
re-attaches only that much of a skill. `tests/skill-size` enforces it. Before the
v7.1.0 sync, this fork's `subagent-driven-development` was 37 KB, with its
fix-loop and final-review rules past the cut.

**Do not edit the installed copy.** `~/.claude/plugins/cache/` and `~/.claude/plugins/marketplaces/superpowers-leo` are overwritten by a plugin update. The September edits were made there and sat uncommitted for two weeks; one update would have erased them. Edit this repo, push `main`, then update the plugin.

Four corrections worth knowing, because upstream still has them:

- **"Never dispatch multiple implementation subagents in parallel (conflicts)"**
  — the parenthesis named the real constraint, and worktree isolation removes
  it. Now conditional on stated file ownership.
- **Worktree agents start from the remote default branch**, so a contract
  committed locally is invisible to them unless `worktree.baseRef` is `"head"`.
- **"Wait in bounded stretches of five to ten minutes"** — the harness
  re-invokes the controller on completion, so both the polling ban and the
  timed waiting are obsolete.
- **A worktree does not dissolve a shared-manifest conflict.** Two agents both
  adding dependencies to one `package.json` defer the conflict to merge time
  and add a lockfile to reconcile. That file needs one owner. This correction
  came from a clean baseline run that *rejected* worktrees with a better
  argument than the spec had.

## Evidence

Every change was tested RED/GREEN with `claude --safe-mode` as the control arm
and `--append-system-prompt` as the treatment arm, five reps, one scenario per
agent.

The design notes, plan and baseline runs are kept outside this repository. One known flaw of the method: Agent-tool subagents inherit the operator's memory and cannot produce a clean control.

**2026-12-23, `orchestrating-agents` rewrite** (Opus 5.6, medium effort, three
reps per arm, planning answers without tools):

| Scenario | No skill | Previous version | Rewrite |
|---|---|---|---|
| Four 200-line tasks behind one types file | 4 agents, 3/3 | **0 agents, 3/3** | 4 agents, 3/3 |
| Three tasks needing one shared helper, no ownership stated (held out) | not run | **0 agents, 3/3** | 3 agents, 3/3 |
| Two-line label change | 0 agents, 3/3 | 0 agents, 3/3 | 0 agents, 3/3 |
| One bug, unknown cause (held out) | not run | 0 agents, 3/3 | 0 agents, 3/3 |

The previous version's first routing row, "one agent can hold the whole task: do
it yourself", suppressed parallel work the model would have chosen unaided. On
the other scenarios the model already made much the same choices without the
skill, so the rewrite is half the length.

**2026-12-23, `writing-plans`** (same model, three outlines per arm for one
refunds feature): the previous version gave five tasks chained through shared
files, 3/3. The new one gave a contracts task, five feature tasks and a wiring
task, 3/3; all five feature tasks could run at once in two of the three outlines.

**2026-12-23, `subagent-driven-development` end to end** (one run, a five-task
toy plan, Opus 5.6 controller, Sonnet 5.6 coders): contract committed first, three
coders dispatched in one message, one commit and one review per task, final review
found four Important issues, fixed and re-reviewed. 45/45 tests, about 2.7
minutes, $2.42. Not exercised: worktree isolation, the round-3 checkpoint, a
failed track, resuming after compaction.

Earlier numbers: `writing-plans` went from **0/5** plans naming any existing
module to **5/5** with no duplication. The loosened parallel-implementer rule
held at **5/5** against an adversarial collision case.

## Syncing upstream

```bash
git fetch upstream
git merge upstream/main
```

Conflicts land in the rewritten skills; `orchestrating-agents` is new and
will not conflict. Take upstream's structure and re-apply the corrections above
— the spec explains each one's reasoning, so a mechanical re-application is
possible without re-deriving it.

Then:

```bash
git push origin main   # the marketplace installs from the default branch
```

and restart Claude Code.

## Contributing back

Nothing has been sent upstream. The four corrections listed above are general
rather than personal, and would be reasonable pull requests. The marketplace
rename and version bump are local and must not be included in one.
