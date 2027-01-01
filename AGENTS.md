# Agent instructions

<!-- canonical-worktrees:v1:begin -->
## Local repository checkout and worktree policy

On Doug's development Macs, use one canonical checkout per Git remote. For every additional development, review, test, or integration branch, use a linked Git worktree of that checkout. **Do not create a second clone, copy a repository directory, or initialize an independent Git repository for an existing project.** This applies to Claude, Codex and delegated agents, including temporary work.

Before creating a workspace, identify the canonical checkout by its origin and inspect `git worktree list`. Reuse an appropriate existing worktree when safe; otherwise run `git -C "<canonical-checkout>" worktree add -b "<unique-branch>" "<new-path>" "<base-ref>"` (or attach an existing branch if unused). On Magrathea, use `/Volumes/Heart of Gold/codex/worktrees` or an approved project-specific directory on that mounted volume. Verify the new path shares the canonical repository's Git common directory and is a registered worktree. If the canonical checkout or volume is missing, stop and ask rather than silently creating another clone. A first-ever canonical checkout is allowed only when a repository is genuinely not present locally, after checking existing locations.

Never move, overwrite, or delete existing clones or worktrees without checking for active work, uncommitted changes, unpushed commits, and obtaining any required authorization. This local development policy does not prohibit isolated CI runner checkouts on disposable machines.
<!-- canonical-worktrees:v1:end -->
