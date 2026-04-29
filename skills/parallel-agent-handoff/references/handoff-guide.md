# Parallel Agent Handoff Guide

Use this guide to install a shared Markdown handoff layer for Obsidian vaults where multiple AI systems may work in parallel, for example Vauex/Codex and Claude/Claudian.

## Files To Create

Create these files if they do not already exist:

```text
00 Kontext/Übergabe.md
05 Daily Notes/Session Log.md
00 Kontext/Arbeitslock.md
```

Update these files when present:

```text
CLAUDE.md
AGENTS.md
```

If a target file already exists, never overwrite it without confirmation. Merge missing sections or append a compact block.

## Why Markdown

Use Markdown instead of Bash or automation scripts because:

- both Vauex/Codex and Claude/Claudian can read it safely
- it works directly inside the vault
- it is transparent and versionable
- it is Obsidian-native
- it avoids Windows shell differences

## Data-Saving Operating Rule

The installed handoff system should reduce context usage. Add these rules to the vault context:

1. Read `00 Kontext/Übergabe.md` first.
2. Then check `00 Kontext/Arbeitslock.md`.
3. Read the current Daily Note only when the task needs session continuity.
4. Open only the notes linked from the handoff or directly relevant to the task.
5. Avoid full-vault scans unless the user asks for audit, cleanup, search, or inventory.
6. After work, update the handoff and session log in short bullet points.

## Template: 00 Kontext/Übergabe.md

```markdown
---
tags: [kontext, handoff]
status: aktiv
last_updated: YYYY-MM-DD
---

# Übergabe

## Aktueller Stand
Kurzbeschreibung des aktuellen Arbeitsstands.

## Letzter Bearbeiter
Vauex / Codex / Claude / Claudian / Nutzer

## Ziel der aktuellen Session
Was gerade erreicht werden soll.

## Bereits erledigt
- 

## Offene Punkte
- 

## Dateien in Bearbeitung
- 

## Nächster Schritt
Was der nächste Agent als Erstes tun soll.

## Blocker / Warnungen
- 

## Kontext sparsam lesen
- Zuerst diese Übergabe lesen.
- Danach den Arbeitslock prüfen.
- Nur relevante verlinkte Notizen öffnen.
- Keine Voll-Vault-Scans ohne konkreten Grund.
```

## Template: 05 Daily Notes/Session Log.md

```markdown
# Session Log

## YYYY-MM-DD

- System: Vauex / Codex / Claude / Claudian
- Ziel:
- Bearbeitete Dateien:
- Entscheidungen:
- Nächste Schritte:
- Offene Fragen:
```

Append new sessions at the top below the title unless the existing file uses another clear order.

## Template: 00 Kontext/Arbeitslock.md

```markdown
---
tags: [kontext, handoff, lock]
status: frei
belegt_von: niemand
belegt_bis:
---

# Arbeitslock

## Aktive Sperren
- keine

## Regeln
- Wenn ein Agent an einem Bereich arbeitet, wird der Bereich hier eingetragen.
- Andere Agenten ändern diesen Bereich nicht parallel.
- Sperren sind organisatorisch, nicht technisch.
- Wenn eine Sperre veraltet wirkt, den Nutzer fragen, bevor sie ignoriert wird.

## Schreibbereiche

| Bereich | Owner | Status | Darf überschrieben werden? | Hinweis |
|---|---|---|---|---|
| Beispiel | niemand | frei | nein | Vor Nutzung anpassen |
```

## Context Block For CLAUDE.md

Append this section if `CLAUDE.md` exists and does not already contain a comparable rule:

```markdown
## Arbeitsprotokoll für parallele Agenten

Dieses Vault kann parallel von Vauex/Codex, Claude, Claudian oder anderen Agenten bearbeitet werden. Arbeite sparsam mit Kontext und respektiere Übergaben.

Vor jeder Arbeit:
1. `00 Kontext/Übergabe.md` lesen.
2. `00 Kontext/Arbeitslock.md` prüfen.
3. Nur relevante verlinkte Notizen oder direkt betroffene Dateien öffnen.
4. Keine Voll-Vault-Scans ohne konkreten Grund.

Nach jeder Arbeit:
1. Änderungen kurz dokumentieren.
2. `00 Kontext/Übergabe.md` aktualisieren.
3. Einen knappen Eintrag in `05 Daily Notes/Session Log.md` ergänzen.
4. Nächste Schritte, offene Fragen und Blocker eintragen.

Konfliktregel:
- Keine Dateien löschen oder überschreiben ohne ausdrückliche Bestätigung.
- Wenn `00 Kontext/Arbeitslock.md` einen Bereich als belegt markiert, diesen Bereich nicht parallel bearbeiten.
- Bei Unsicherheit zuerst fragen.
```

## Context Block For AGENTS.md

Use `AGENTS.md` as a compact pointer for Vauex/Codex. Avoid duplicating the full context when `CLAUDE.md` is already the detailed vault guide:

```markdown
## Parallel Agent Handoff

Before working, read:

1. `00 Kontext/Übergabe.md`
2. `00 Kontext/Arbeitslock.md`
3. Only the linked or task-relevant notes

After working, update:

1. `00 Kontext/Übergabe.md`
2. `05 Daily Notes/Session Log.md`

Do not run full-vault scans unless the task requires it. Do not overwrite or delete files without confirmation.
```

If the vault has no `CLAUDE.md`, `AGENTS.md` may contain the full rule block instead.

## Merge Guidance

When files already exist:

- Preserve the user's wording and structure.
- Add missing sections at the end under a clear heading.
- Do not replace a detailed `CLAUDE.md` with a generated one.
- Do not create duplicate headings if the same rule already exists.
- Update frontmatter only if it is safe to add missing keys.

## Final Summary

After setup, report:

- which handoff files were created
- whether `CLAUDE.md` was updated
- whether `AGENTS.md` was created or updated
- any files that were skipped because they already existed
- the next action for the user
