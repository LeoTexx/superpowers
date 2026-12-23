# The Pre-flight Scan

Part of superpowers:subagent-driven-development. Run it once, before
dispatching Task 1.

Before dispatching Task 1, scan the plan once for conflicts, writing down
what you checked as you check it:

- tasks that contradict each other or the plan's Global Constraints
- anything the plan explicitly mandates that the review rubric treats as a
  defect (a test that asserts nothing, verbatim duplication of a logic block)

The scan's output is a table, not a verdict. One row for every pair of tasks
that share a file or an interface: the two tasks, what one produces against
what the other consumes, and what you found. One row for every task: whether
its own text agrees with itself — the tests it specifies against the code it
specifies, the files it creates against the files it later touches. "The scan
is clean" without those rows is not a scan you ran.

Write the table to the ledger. Rule on everything you find before execution
begins — each finding against the plan text that mandates it — and record
each ruling in the ledger. If the scan is clean, proceed without comment.
Rule on each conflict it surfaces — the spec is the binding authority, the
plan is its argument — record the ruling beside its row, and dispatch
Task 1. The review loop remains the net for conflicts that only emerge from
implementation.

## The track map

Then map what can run at the same time. One row per task: the paths it writes
(from its Files block), the tasks it depends on (from its Interfaces block), and
whether it is ready now. A plan that states no ownership still lists files:
derive it, and write it down.

For every path that appears in two rows, choose one and record it as a ruling:

- **Contract** (types, schema, event shapes): you write it, type-check it and
  commit it before the first dispatch. Its consumers stop depending on each
  other.
- **Manifest, lockfile, migration, generated file, registry, route table:** you
  own it. Take the edit out of both tasks and make it before dispatch or after
  both land.
- **Splittable source file:** split it so each task owns its own file.
- **Anything else:** one worktree per task, or run those two in sequence.

The first dispatch is every task whose row now says ready.
