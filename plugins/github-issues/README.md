# GitHub issue batches

Plan and fix batches of GitHub issues in Claude Code or Codex, using subagents in
exclusive Git worktrees. Independent fixes can run concurrently. Dependent fixes
become native GitHub stacked PRs. You choose how PRs merge and whether to groom
linked GitHub Projects afterward.

## Prerequisites

- A local Git checkout and authenticated GitHub access, with permission to assign
  issues, comment, close issues, create issues, and publish PRs.
- A runtime with subagents and isolated worktree support, plus the repository's
  normal development tools.
- The official `github/gh-stack` extension and direct feature-branch push access
  for dependent PRs. Native stacks require all branches in the same repository.
- For automatic merges, permission to merge under the repository's rules.
  Project discovery requires read access and card changes require write access.

The skill reports missing prerequisites without weakening permissions or silently
substituting ordinary PR chains. It does not automatically install extensions or
change repository settings. See
[GitHub's stacking documentation](https://github.com/github/gh-stack).

## Install and invoke

Claude Code:

```text
/plugin marketplace add esultanik/skills
/plugin install github-issues@esultanik-skills
/github-issues:fix-issues
```

Codex CLI:

```sh
codex plugin marketplace add ESultanik/skills
codex plugin add github-issues@esultanik-skills
```

Then invoke `$github-issues:fix-issues` or select it from `/skills`. You can include
your choices in the request, for example
`$github-issues:fix-issues Fix #12 and #18 and open draft PRs`.

## Selection and planning

Choose which issues to consider.

- **All bugs** identified from behavior, discussion, and code.
- **All issues** in the open backlog.
- **A maximum** number of open issues selected by priority.
- **Issue numbers** from an explicit list you provide.

At the same time, choose how to publish the batch's PRs.

| Choice | What happens |
| --- | --- |
| Draft | Maintainers decide when to mark PRs ready and merge them. |
| Ready to merge | Maintainers receive non-draft PRs. CI or reviews may still be pending. |
| GitHub auto-merge | GitHub merges when its requirements pass, possibly immediately. |
| Agent-managed merge | The agent merges after required and optional CI checks pass. |

The skill offers GitHub auto-merge when the repository and your access permit
it. Both automatic modes respect required reviews, branch protections, and merge
queues. Existing PRs need separate authorization for automatic merging.
The coordinator follows active checks and queue progress for agent-managed
merges or requested grooming until the work finishes or needs intervention.
If interrupted, resume the conversation to continue monitoring.

The coordinator checks for merged or open PRs before proposing work. The plan includes
evidence, acceptance checks, ownership, dependencies, and proposed direct closures.
You approve the concrete plan before changes begin. Issues assigned to another
user require explicit confirmation, including issues where you are a co-assignee.
The coordinator preserves existing assignees when adding you.

Claude Code enters native Plan mode when available. In Codex, you can invoke the
skill from `/plan`. Implementation waits for the client to exit Plan mode. When
agent-callable mode controls are unavailable, the skill uses read-only planning
and explicit approval without claiming to switch the native mode.

## GitHub Projects

In every PR mode, the plan lists existing issue cards that can move to
**In progress** on each linked board with a clear matching status. After you
approve the plan, the coordinator moves each card when work on its fix starts.
This applies even if you decline post-merge grooming.

When the coordinator files a new issue, it checks linked projects. It adds
the issue to each clearly relevant backlog without asking again,
preserves existing cards, and asks about uncertain matches. You can restrict
placement in the batch plan. Adding a card leaves scheduling and priority to
you and keeps the issue outside the current batch.

For automatic merges, the coordinator offers to groom all or selected boards
during planning. For drafts and ready PRs, the final report invites you to
return after merging. For example, say “PRs #31 and #32 merged. Please groom
the release board.” You can decline grooming and still use new-issue placement.

After verifying merges, the coordinator updates existing cards for merged PRs
and related issues, including issues outside the batch. It reports missing cards.
It also reviews every remaining card for missed connections and stale statuses,
then asks before changing any of those cards.

## Results and closure

Workers implement and check approved fixes in their own worktrees. The coordinator
reviews their output, opens PRs with closing references, and creates native stacks
where fixes depend on one another. For stacked PR squash merges, retain closing
references in the resulting commit messages or verify issue closure after landing.

Verified fixes already on the default branch can be closed with a resolving
PR/commit comment. WONTFIX proposals are closed as "not planned" only when approved
in the plan. Later proposals require new approval. Existing open PRs leave issues
open until merge, with comments added where useful.

New bugs and concrete improvements are shown to you, deduplicated, filed, and
assigned to you without expanding the batch. Regressions of previously completed
issues get a linked report with current evidence. Confidential security findings
follow the repository's private reporting process.

Run-created worktrees are removed after work is preserved. Branches backing open
PRs or unpublished work remain. Any unpreserved files, cleanup exceptions, or
blocked issues are reported alongside PR links, direct closures, and new findings.

## License

AGPL-3.0
