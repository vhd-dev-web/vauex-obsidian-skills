---
name: parallel-agent-handoff
description: Set up a lightweight Markdown handoff system for Obsidian vaults where Vauex/Codex, Claude, Claudian, or other agents work in parallel. Use when the user wants shared transition notes, a session log, an optional work lock, or CLAUDE.md/AGENTS.md rules that reduce duplicated reads and prevent agents from overwriting each other.
---

# Parallel Agent Handoff

## Goal

Create an Obsidian-native handoff system for parallel agent work. Prefer Markdown files over scripts. Keep the system small, transparent, readable, and cheap in context.

## Workflow

1. Confirm the target vault root if it is not obvious.
2. Read `references/handoff-guide.md`.
3. Check whether these files already exist:
   - `00 Kontext/Übergabe.md`
   - `05 Daily Notes/Session Log.md`
   - `00 Kontext/Arbeitslock.md`
   - `CLAUDE.md`
   - `AGENTS.md`
4. Create missing folders and files.
5. If a file already exists, preserve it. Append or merge only the missing handoff sections.
6. Add a mandatory parallel-agent rule to `CLAUDE.md` when present or requested.
7. Add or update `AGENTS.md` as a short pointer for Vauex/Codex. Avoid duplicating the full rules there.
8. After setup, summarize exactly what changed.

## Data-Saving Rules

Install these rules into the vault context:

- Read `00 Kontext/Übergabe.md` before starting work.
- Read `00 Kontext/Arbeitslock.md` before editing shared files.
- Read only relevant linked notes; avoid full-vault scans unless the task needs them.
- Update `00 Kontext/Übergabe.md` and `05 Daily Notes/Session Log.md` after work.
- Keep handoff entries concise: current goal, changed files, next step, blockers.

## Reference

Use `references/handoff-guide.md` for templates, merge guidance, and the exact context block to add to `CLAUDE.md` or `AGENTS.md`.
