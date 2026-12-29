---
name: fix-issues
description: >-
  Plan and implement batches of GitHub issues, including all bugs, all open issues,
  a priority-limited batch, or explicit issue numbers. Use for batch issue fixing
  with reviewed plans, isolated worktrees, optional automatic merging, and
  GitHub Project updates. Also use to groom projects after the batch merges.
---

# Fix GitHub issues in batches

## Contents

- [Workflow](#workflow)
- [Authorization and outcomes](#authorization-and-outcomes)
- [References](#references)
- [references/workflow.md](references/workflow.md)
- [references/projects.md](references/projects.md)
- [references/runtimes.md](references/runtimes.md)
- [references/worker.md](references/worker.md)

## Workflow

For a follow-up reporting merged PRs, resume the batch at
[post-merge grooming](references/projects.md#post-merge-grooming). Skip issue selection.

1. Read [references/workflow.md](references/workflow.md) and the applicable runtime
   section in [references/runtimes.md](references/runtimes.md). Check repository
   capabilities before asking the opening questions.
2. Ask which issues to address (**All bugs**, **All issues**, **Highest priority up
   to a maximum**, or **Issue numbers**) and how to publish PRs (**Draft**,
   **Ready to merge**, **GitHub auto-merge** when available, or **Agent-managed
   merge**). Honor choices supplied in the invocation.
3. Research issues, existing fixes, and linked [projects](references/projects.md).
   In every PR mode, include eligible moves to **In progress** in the batch plan.
   For either automatic merge mode, offer post-merge grooming during planning
   if open projects are linked. Obtain approval of the plan before any writes.
4. Delegate development using [references/worker.md](references/worker.md). Each
   development worker must have an exclusive worktree and branch. As each fix
   starts, move its approved cards in the parent session. Coordinate PRs, native
   stacks, issue updates, project changes, merging, and cleanup there.

## Authorization and outcomes

Use native Plan mode when the host exposes it. Respect an active Plan mode until
the host exits it. Approval text alone does not change a runtime restriction.

Ask explicitly before proceeding on an issue with another assignee. Add the local
user without removing existing assignees. Close only approved WONTFIX decisions or
verified fixes already on the default branch. An open PR leaves its issue open.

Open PRs with closing references. Merge only as explicitly selected and approved.
In every mode, file distinct, evidence-backed findings. Evaluate each new issue
for project membership and add clear matches under the approved plan without a
separate prompt. Keep discoveries outside the implementation batch.
Remove run-created worktrees after preserving the work and disclose cleanup failures.
For drafts and ready PRs, end with an offer to groom linked projects when the user
reports the merges.

## References

The shared workflow defines selection, evidence, approval, publication, merging, and cleanup.
The projects reference covers work in progress, new issues, and post-merge grooming.
The runtime reference defines planning and delegation for Claude Code and Codex.
The worker reference is the common delegation contract, not a separately installed
agent or a dependency on another skill.
