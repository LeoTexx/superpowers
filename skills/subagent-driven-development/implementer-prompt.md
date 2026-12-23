# Implementer Subagent Prompt Template

Use this template when dispatching an implementer subagent. The `coder` agent
(`~/.claude/agents/coder.md`) carries the standing standard: reading
CLAUDE.md and conventions, following an exemplar, smallest diff, writing tests
without running them, one type-check, self-review, escalation, the status contract, the report format, and the
no-subagents rule. This template holds only what is specific to the task.

```
Subagent (coder):
  description: "Implement Task N: [task name]"
  model: [MODEL — REQUIRED: choose per SKILL.md Model Selection; an omitted
         model silently inherits the session's most expensive one]
  effort: [EFFORT — REQUIRED: medium by default; see SKILL.md]
  prompt: |
    Task N: [task name]

    Read your task brief first: [BRIEF_FILE]
    It opens with the plan header, whose Global Constraints bind you; the
    rest of the header is background. Your task is the Task section after
    the line of dashes, with its full text from the plan.

    ## Context

    [Scene-setting: where this fits, dependencies, architectural context]

    Work from: [directory]

    You own, and may write, only: [OWNED PATHS]
    Other agents are editing this checkout at the same time. Leave their files
    alone, and list type errors in files you do not own instead of fixing them.
    The contract is settled: [CONTRACT FILES] are read-only. If one is wrong,
    report it.

    **Done means:** every requirement in the brief is implemented, the
    brief's tests (and any you added) are written, the type-check shows no
    errors in your files, and your report file is written. The controller
    runs the tests, so list the commands. [Leave your changes uncommitted /
    Commit on this worktree's branch.] Where the brief says to run tests or
    commit, this paragraph wins.

    Report file: [REPORT_FILE]

    The coder agent carries the standing coding standard, escalation rules,
    status contract and report format.

    ## After Review Findings

    If the task review finds issues, you will be resumed with the findings.
    Fix every instance of each finding and append a fix report to your report
    file: what you changed, the covering tests, and the command that runs
    them. The controller runs it.
```

## Placeholders

- `[MODEL]` — required; see SKILL.md Model Selection (sonnet by default,
  opus for design judgment, concurrency, auth or money).
- `[EFFORT]` — required; medium, or high for a bug fix in existing code.
- `[OWNED PATHS]` — the task's row in the pre-flight track map.
- `[CONTRACT FILES]` — the shared types and schema committed before dispatch,
  or "none".
- `[BRIEF_FILE]` — the file `bash scripts/task-brief PLAN N` printed (run by its absolute path).
- `[REPORT_FILE]` — named after the brief (`task-N-brief.md` →
  `task-N-report.md`).
- `[directory]` — the shared checkout, or this task's own worktree.
