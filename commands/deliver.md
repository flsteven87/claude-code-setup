---
description: Deliver a completed local commit through the shared ship contract when the user asks to ship, push, open or merge a PR, or deploy.
---

# /deliver

Read `~/.agents/skills/ship/SKILL.md` completely before any delivery action and execute
it as the canonical ship contract. Resolve `skill_dir` and bundled scripts from
`~/.agents/skills/ship`, not from this adapter.

Claude command mappings:

- `$ship` → `/deliver` (Claude's built-in `/ship` is a different tool: it opens a PR and
  never merges)
- `$implement` → `/implement`
- `$code-review` → read `~/.agents/skills/code-review/SKILL.md`
- `$git-converge-main` → `/git-converge-main`
- `$setup-matt-pocock-skills` → `/setup-matt-pocock-skills`

`$implement` and `$setup-matt-pocock-skills` are user-only: name the standalone command for the
human to invoke. `/deliver` runs on the user's request to ship, push, open or merge a PR, or deploy,
whether typed as a command, written in prose, or carried into a milestone receiver/finalizer
assignment from the user's explicit Dispatch request. Continue under that inherited authorization
without requiring a second user invocation; automatic discovery alone supplies no authority.

This adapter contains no delivery policy. When it conflicts with the canonical contract, the
canonical contract wins. Completion is exactly the canonical contract's completion criterion.
