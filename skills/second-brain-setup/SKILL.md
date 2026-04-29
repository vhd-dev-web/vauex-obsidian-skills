---
name: second-brain-setup
description: Guided setup for a personalized Obsidian "second brain" vault. Use when the user wants an agent to install or structure a new Obsidian vault, upload or provide a setup Markdown guide, create PARA-style folders, generate vault context files, configure attachment storage, or run an interview that asks how the vault should be used for business, private life, or both.
---

# Second Brain Setup

## Core Workflow

Run this as an interactive installation, not as a one-shot template copy.

1. Identify the target vault. If the working directory is not clearly the vault root, ask for the vault path before writing files.
2. Locate the setup guide Markdown file provided by the user. If no guide is provided, use `references/setup-guide.md` as the default guide.
3. Read the guide before asking installation questions.
4. Interview the user one question at a time. Start with: "Wie willst du den Vault nutzen: geschaeftlich, privat oder beides?"
5. Continue with life situation, role, main topics, language, work style, current projects, ongoing areas, resources, target audience, offer, writing style, and branding.
6. Summarize the planned vault structure as a tree and ask for explicit confirmation before creating or overwriting anything.
7. Create folders and starter notes only after confirmation.
8. Never delete existing files. Before overwriting an existing file, ask whether to replace, merge, or skip.
9. Configure `.obsidian/app.json` so attachments go to `07 Anhaenge` when possible.
10. Finish with a short checklist of what was created and the next suggested step.

## Output Shape

The default vault structure is:

```text
00 Kontext/
01 Inbox/
02 Projekte/
03 Bereiche/
04 Ressourcen/
05 Daily Notes/
06 Archiv/
07 Anhaenge/
```

Use readable German filenames with spaces and title case. Projects start as Markdown files directly inside `02 Projekte/`. Areas and resources start as folders with a same-named starter note inside each folder.

## Reference

For the detailed interview script, file templates, and CLAUDE.md/AGENTS.md content rules, read `references/setup-guide.md`.
