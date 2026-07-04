# Codex Asset Sync Policy

This repository owns its portable Codex assets under `.codex/`. The goal is for
useful agent knowledge to move with normal Git commits so every checkout and
workstation receives the same skills, agents, environments, and support files
when the branch propagates.

## What To Sync

Sync a Codex asset into `.codex/` when all of the following are true:

- The asset was created, discovered, imported, or materially improved while
  working on this repository.
- It produced a positive result, such as a successful fix, faster diagnosis,
  repeatable workflow, clearer review, better CI handling, or safer release
  operation.
- The asset is reusable by future agents or by the same developer on another
  machine.
- The asset is portable and does not require one machine's absolute paths,
  credentials, caches, or local runtime state.
- The asset was authored for this repo, or it has clear redistribution rights
  and any required attribution or license notes are included.

Examples that should travel as repo sidecars:

- `.codex/skills/<name>/SKILL.md`
- Skill support files such as `agents/`, `references/`, `scripts/`, `templates/`,
  examples, tests, fixtures, and small static assets.
- Repo-scoped agent definitions under `.codex/agents/` when that format is used.
- Repo-scoped environment, hook, or tool configuration under `.codex/` when it is
  portable across developer machines.
- Documentation that explains when to use the asset and how to verify it.

Large binaries, generated media, datasets, or static assets larger than a small
fixture need explicit review before they enter `.codex/`. Prefer documenting how
to regenerate or fetch large inputs instead of committing them.

## How To Sync

1. Copy the whole reusable asset subtree into the matching `.codex/` location.
   Do not split a skill from the scripts, references, templates, tests, or agent
   metadata it needs.
2. Keep the asset self-contained. Prefer repo-relative paths and commands.
3. For scripts, hooks, and environment setup, document the expected side effects
   and keep behavior idempotent. Do not add destructive operations, credential
   reads, external writes, or network side effects unless they are essential,
   reviewed, and guarded by clear user intent.
4. Add focused validation for scripts or logic-heavy assets when practical, and
   run it before committing.
5. Include `.codex/` changes in the same commit or PR as the work that proved the
   asset useful. If there is no code change, make a small standalone Codex asset
   commit.
6. Before finishing, run this from any subdirectory:

   ```bash
   git status --short -- ':(top).codex' ':(top)AGENTS.md'
   ```

   Report any changed or untracked `.codex` files so they are not lost on the
   current machine.

## What Not To Sync

Do not commit machine-local or sensitive Codex state:

- Authentication files, API keys, OAuth material, tokens, cookies, or secrets.
- Session transcripts, rollout logs, sqlite databases, history files, crash
  dumps, telemetry, or local state stores.
- Customer data, private/internal docs, confidential prompts, private URLs, or
  third-party content without clear redistribution rights.
- Plugin caches, downloaded package caches, generated build output, or temporary
  test artifacts.
- Files whose commands only work on one workstation because they embed absolute
  paths, local usernames, private mount points, or one-off simulator/device IDs.
- Experimental assets that did not produce a useful, repeatable result.

If an otherwise useful asset needs local setup, commit only the portable asset
and document the setup step. Keep each machine's private configuration outside
the repository.

## Maintenance Expectations

- Update existing repo-owned skills in place when a better workflow is proven.
- Prefer small, reviewable asset updates over dumping a whole user-level
  `~/.codex` directory into the repo.
- Keep names stable so future commits update the same skill or agent instead of
  creating duplicates.
- Remove or deprecate stale assets when they are replaced by a better repo-owned
  workflow.
