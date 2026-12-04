# laneproof: agents say done, the merged result decides

When several coding agents run in parallel and each one says it is done, which report should you believe? `laneproof` counts a task as done only when its evidence passes again on the merged result. Its status was right for all 84 lanes, and agents' own reports were wrong for 20 lanes in worktrees and 16 in a shared checkout.

A plain shared checkout still beat it on output and speed. It finished 84/84 tasks against laneproof's 73/84, and laneproof took about 2.7x its wall clock.

## How it works

I run most of my work through parallel Claude Code agents, and starting them was the easy part. Knowing which "done" to believe was hard. laneproof is the part of my own harness that earned its keep, rebuilt as a small tool, with three parts.

- **Admission** lets each reservation start exactly one agent.
- **Receipts** count only re-runnable commands as evidence.
- **A gate** merges each lane onto the latest main and re-runs that evidence there before main moves.

## How I measured it

I ran the same tasks four ways: one agent at a time, four in one checkout, four in worktrees merged when the agent says done, and laneproof. Each condition had 84 lanes, on Sonnet 5.5 and Haiku 5.5, with hidden checks the agents never saw.

## What came out

- **Status.** laneproof's status was right for all 84 lanes. Agents' own reports were wrong for 20 lanes in worktrees and 16 in a shared checkout.
- **The shared checkout.** It finished 84/84 in the least time. Claude Code's stale-read check kept four agents in one directory from clobbering each other, so its reports were the problem, not its code.
- **laneproof's cost.** It finished 73/84 and took about 2.7x the shared checkout's wall clock. Most of the gap is lanes that ran out of retries on merge conflicts.
- **Union merging.** Because nothing lands unchecked, the gate can try a union merge on a conflict and keep it only if every check still passes. That cut the gated run from 810 s to about 200 s for the same 8 tasks.
- **Bugs.** Building the benchmark found four bugs, including `claude -p` runs that stay alive for minutes after their final result event while a background job they started hangs.

Code, tasks, hidden checks, raw redacted logs and a short report: https://github.com/abhaymettu/laneproof
