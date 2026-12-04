When several coding agents run in parallel and each says it is done, which report should you believe? `laneproof` counts a task as done only when its evidence passes again on the merged result.

- I ran the same tasks four ways, 84 lanes per condition, on Sonnet 5.5 and Haiku 5.5 with hidden checks.
- laneproof's status was right for all 84 lanes.
- Agents' own reports were wrong for 20 lanes in worktrees and 16 in a shared checkout.
- A union merge on a conflict cut the gated run from 810 s to about 200 s for the same 8 tasks.

The shared checkout still beat it on output, 84/84 against 73/84, and laneproof took about 2.7x its wall clock. Most of laneproof's gap is lanes that ran out of retries on merge conflicts.
