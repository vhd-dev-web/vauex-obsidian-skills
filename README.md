# Vauex Obsidian Skills

Free starter skills for building Obsidian workflows with Vauex and Codex.

This repository contains local Codex skills that can be copied into an Obsidian vault and used from Vauex. The included starter skills help set up a personalized Obsidian second brain and coordinate parallel agent work with Claude/Claudian.

## Included Skills

### second-brain-setup

Guided setup for a personalized Obsidian second-brain vault.

The skill:

- reads a setup Markdown guide before starting
- asks how the vault should be used: business, private life, or both
- interviews the user about life situation, projects, areas, resources, target audience, offer, writing style, and branding
- previews the planned vault structure
- creates folders and starter notes only after explicit confirmation
- can prepare `AGENTS.md` for Vauex/Codex or `CLAUDE.md` for Claude/Claudian workflows

### parallel-agent-handoff

Markdown handoff setup for vaults where Vauex/Codex and Claude/Claudian may work in parallel.

The skill:

- creates `00 Kontext/Übergabe.md`
- creates `05 Daily Notes/Session Log.md`
- optionally creates `00 Kontext/Arbeitslock.md`
- adds compact mandatory handoff rules to `CLAUDE.md` and/or `AGENTS.md`
- keeps the workflow Obsidian-native and avoids shell scripts
- reduces context usage by making agents read only the handoff, lock, and task-relevant notes first

## Installation

Copy a skill folder into your vault:

```text
Your Vault/
  .codex/
    skills/
      second-brain-setup/
        SKILL.md
        agents/
        references/
      parallel-agent-handoff/
        SKILL.md
        agents/
        references/
```

In PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "C:\Path\To\Your Vault\.codex\skills"
Copy-Item -Recurse -Force ".\skills\second-brain-setup" "C:\Path\To\Your Vault\.codex\skills\"
Copy-Item -Recurse -Force ".\skills\parallel-agent-handoff" "C:\Path\To\Your Vault\.codex\skills\"
```

Restart Obsidian or refresh Vauex/Codex skill discovery. Then trigger the skill from Vauex with:

```text
$second-brain-setup Richte dieses Vault als Zweites Gehirn ein und frage mich Schritt fuer Schritt ab.
```

```text
$parallel-agent-handoff Richte ein Übergabe-System für Vauex/Codex und Claude/Claudian im selben Vault ein. Achte auf sparsames Lesen von Kontext.
```

## Repository Structure

```text
skills/
  second-brain-setup/
    SKILL.md
    agents/
      openai.yaml
    references/
      setup-guide.md
  parallel-agent-handoff/
    SKILL.md
    agents/
      openai.yaml
    references/
      handoff-guide.md
```

## Licensing

The skills in this repository are released under the MIT License unless a skill folder states otherwise.

Vauex Core is open source. Future VHD Erfolg workflow packs, templates, and implementation services may be distributed separately under their own commercial terms.

## Attribution

Created for the Vauex ecosystem by VHD Erfolg.
