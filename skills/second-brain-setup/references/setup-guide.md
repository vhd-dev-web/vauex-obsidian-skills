# Zweites Gehirn Setup Guide

Diese Referenz beschreibt die Standardinstallation eines personalisierten Obsidian-Vaults als "Zweites Gehirn". Nutze sie, wenn der Skill `second-brain-setup` aktiv ist oder der Nutzer eine Setup-MD fuer die Vault-Installation bereitstellt.

## Grundprinzip

Der Agent arbeitet als Onboarding-Assistent. Er liest zuerst die bereitgestellte Markdown-Datei oder diese Referenz, fuehrt dann ein Interview, zeigt eine Strukturvorschau und erstellt erst nach ausdruecklicher Freigabe die Vault-Dateien.

Nicht sofort schreiben. Erst fragen, sammeln, zusammenfassen, bestaetigen lassen.

## Phase 1: Start und Sicherheitscheck

Pruefe zuerst:

- Ist der aktuelle Arbeitsordner der Obsidian-Vault?
- Gibt es bereits wichtige Dateien wie `CLAUDE.md`, `AGENTS.md`, `.obsidian/app.json`, `00 Kontext/`, `02 Projekte/`?
- Gibt es Codex-Skills unter `.codex/skills/` oder `.agents/skills/`?
- Gibt es Claude-Skills unter `.claude/skills/`?

Wenn Skills fehlen, erklaere kurz:

- Codex/Vauex nutzt `.codex/skills/` oder `.agents/skills/`.
- Claude/Claudian nutzt `.claude/skills/`.
- Fuer Obsidian-spezifische Skills kann der Nutzer das Repo `https://github.com/kepano/obsidian-skills` installieren.

Begruesse den Nutzer sinngemaess:

> Hey! Ich bin dein Setup-Assistent fuer dein Zweites Gehirn. Ich stelle dir gleich ein paar Fragen und baue dir basierend auf deinen Antworten eine personalisierte Ordnerstruktur, Kontextdateien und eine passende Agent-Kontextdatei auf. Das dauert etwa 15-20 Minuten. Am Ende hast du ein funktionsfaehiges Obsidian-Vault, das mit jeder Session besser wird. Bereit?

Warte auf Bestaetigung.

## Phase 2: Nutzung und Lebenssituation

Stelle Fragen einzeln und warte immer auf die Antwort.

1. "Wie willst du den Vault nutzen: geschaeftlich, privat oder beides?"
2. "In welcher Lebens- oder Arbeitssituation bist du gerade? Zum Beispiel Unternehmer, Freelancer, Angestellter, Student, Elternteil, Neuorientierung, Aufbauphase, Wachstum, Umzug, Gesundheit, Weiterbildung."
3. "Wie heisst du und was machst du beruflich oder hauptsaechlich?"
4. "Was sind deine 2-3 Hauptthemen oder Fachgebiete?"
5. "In welcher Sprache moechtest du dein Vault fuehren: Deutsch, Englisch oder gemischt?"
6. "Wie wuerdest du deinen Arbeitsstil beschreiben: eher strukturiert, eher kreativ-chaotisch, sehr visuell, stark projektgetrieben, oder etwas anderes?"

## Phase 3: Projekte

Frage:

> An welchen konkreten Projekten arbeitest du gerade? Das koennen berufliche Projekte, private Vorhaben, Lernprojekte oder alles mit klarem Ziel und Ende sein.

Fasse danach die Projekte zusammen und frage:

> Habe ich das richtig verstanden? Fehlt noch etwas oder soll ich etwas anders benennen?

## Phase 4: Bereiche

Erklaere kurz:

> Projekte haben ein Ende. Bereiche nicht. Ein Bereich ist eine laufende Verantwortung in deinem Leben, zum Beispiel Gesundheit, Finanzen, Kundenbetreuung, Content Creation, Weiterbildung oder Familie.

Frage:

> Welche laufenden Bereiche willst du im Blick behalten? Denk an berufliche und private Bereiche.

Wenn der Nutzer unsicher ist, nenne Beispiele passend zu seiner Lebenssituation.

## Phase 5: Ressourcen

Frage:

> Zu welchen Themen sammelst du regelmaessig Wissen oder Ressourcen? Das koennen Tools, Fachthemen, Hobbys, Recherchethemen, Methoden oder wiederkehrende Fragen sein.

## Phase 6: Kontextprofil

Erklaere kurz:

> Jetzt bauen wir dein Kontextprofil auf. Das sind Dateien, die der Agent spaeter als Referenz nutzen kann, zum Beispiel fuer Content, Entscheidungen, Angebote, Kommunikation und Projektarbeit.

Stelle einzeln:

1. "Wer ist deine Zielgruppe oder fuer wen arbeitest du? Was sind typische Probleme, Ziele oder Situationen dieser Menschen?"
2. "Was bietest du an? Produkte, Dienstleistungen, Beratung, Kurse, Content, interne Arbeit? Was macht dein Angebot oder deine Arbeit besonders?"
3. "Wie schreibst du? Duzt oder siezt du? Eher locker oder professionell? Gibt es Woerter, Formulierungen oder Stilmittel, die du vermeiden willst?"
4. "Hast du ein Branding? Firmenname, Farben, Schriften, Logo, Tonalitaet? Falls nicht, legen wir einen Platzhalter an."

## Phase 7: Strukturvorschau

Zeige eine geplante Struktur mit echten Namen aus den Antworten:

```text
Vault/
├── CLAUDE.md oder AGENTS.md
├── 00 Kontext/
│   ├── Ueber mich.md
│   ├── ICP.md
│   ├── Angebot.md
│   ├── Schreibstil.md
│   └── Branding.md
├── 01 Inbox/
│   └── Brain Dump.md
├── 02 Projekte/
│   ├── [Projekt 1].md
│   └── [Projekt 2].md
├── 03 Bereiche/
│   ├── [Bereich 1]/
│   │   └── [Bereich 1].md
│   └── [Bereich 2]/
├── 04 Ressourcen/
│   ├── [Thema 1]/
│   │   └── [Thema 1].md
│   └── [Thema 2]/
├── 05 Daily Notes/
├── 06 Archiv/
└── 07 Anhaenge/
```

Regeln:

- Projekte werden als einzelne `.md` Dateien direkt in `02 Projekte/` erstellt.
- Bereiche werden als Ordner in `03 Bereiche/` erstellt.
- Ressourcen werden als Ordner in `04 Ressourcen/` erstellt.
- In jedem Bereichs- und Ressourcenordner liegt eine gleichnamige Startnotiz.
- Verwende lesbare Namen, keine Slugs, wenn der Nutzer nichts anderes wuenscht.

Frage:

> Sieht das gut aus? Willst du noch etwas aendern, hinzufuegen oder entfernen?

Erst nach Bestaetigung weiter.

## Phase 8: Dateien erstellen

Erstelle die Ordner:

- `00 Kontext`
- `01 Inbox`
- `02 Projekte`
- `03 Bereiche`
- `04 Ressourcen`
- `05 Daily Notes`
- `06 Archiv`
- `07 Anhaenge`

Wenn ein Ordner existiert, nutze ihn weiter.

### Agent-Kontextdatei

Erstelle je nach Umgebung:

- `AGENTS.md`, wenn der Nutzer Vauex/Codex nutzt oder das Projekt bereits AGENTS.md bevorzugt.
- `CLAUDE.md`, wenn der Nutzer Claudian/Claude nutzt oder explizit Claude-Kontext will.
- Wenn beides parallel genutzt wird, erstelle `AGENTS.md` und lasse `CLAUDE.md` nur nach Zustimmung ersetzen oder ergaenzen.

Inhalt:

```markdown
# Vault Context

Dieses Vault ist das Zweite Gehirn von [Name].

## Ueber mich

[Name], [Rolle/Beruf]. [Kurze personalisierte Zusammenfassung.]
Ausfuehrliches Profil: [[00 Kontext/Ueber mich]]

## Vault-Struktur

- 00 Kontext/: Persoenliches Kontextprofil. Bei Content, Angeboten, Mails und Positionierung lesen.
- 01 Inbox/: Schnelle Gedanken, Brain Dumps, unverarbeitete Notizen.
- 02 Projekte/: Aktive Projekte mit konkretem Ziel und Ende.
- 03 Bereiche/: Laufende Verantwortungsbereiche ohne Enddatum.
- 04 Ressourcen/: Wissen, Referenzen, Recherche und Tools.
- 05 Daily Notes/: Tageslogbuch, Entscheidungen, offene Punkte und Session-Verlauf.
- 06 Archiv/: Abgeschlossene oder inaktive Inhalte.
- 07 Anhaenge/: Bilder, PDFs und Medien.

## Regeln

- Nutze [[Wikilinks]] zwischen Notizen.
- Neue Notizen ohne klaren Platz kommen in 01 Inbox/.
- Halte Notizen moeglichst atomar.
- Daily Notes im Format YYYY-MM-DD.md benennen.
- Nutze YAML Frontmatter mit tags, status und date, wo sinnvoll.
- Projekte starten als Datei direkt in 02 Projekte/.
- Bereiche und Ressourcen starten als Ordner.
- Nichts loeschen oder ueberschreiben ohne Bestaetigung.
- Wenn der Nutzer sagt "merk dir das", speichere die Information an der passenden Stelle.

## Session-Routinen

### Bei Session-Start

Pruefe 01 Inbox/ auf neue Notizen und biete an, sie einzusortieren.

### Bei Kontextfragen

Wenn der Nutzer fragt, was aktuell ist oder wo er stehen geblieben ist, lies die letzten Daily Notes und aktive Projektdateien.

### Bei Session-Ende

Biete an, eine Daily Note mit Zusammenfassung, Entscheidungen und naechsten Schritten zu erstellen.
```

Passe den Inhalt an die echten Antworten an.

### Kontextdateien

`00 Kontext/Ueber mich.md`

```markdown
---
tags: [kontext]
---

# Ueber mich

## Wer bin ich
[Ausformuliertes Profil aus den Antworten.]

## Fachgebiete
[Hauptthemen.]

## Arbeits- und Lebenssituation
[Geschaeftlich/privat/beides plus Lebenssituation.]

## Werte und Positionierung
[Was erkennbar wichtig ist. Wenn wenig Input vorhanden ist, kurz offen lassen.]
```

`00 Kontext/ICP.md`

```markdown
---
tags: [kontext]
---

# Ideale Zielgruppe

## Wer ist meine Zielgruppe
[Ausformuliert.]

## Typische Probleme
[Liste oder kurze Abschnitte.]

## Ziele
[Liste oder kurze Abschnitte.]

## Wie ich helfe
[Verbindung aus Zielgruppe und Angebot.]
```

`00 Kontext/Angebot.md`

```markdown
---
tags: [kontext]
---

# Angebot

## Produkte und Services
[Angebote.]

## Besonderheiten
[USPs.]

## Preise
[Falls genannt, sonst: Noch zu ergaenzen.]
```

`00 Kontext/Schreibstil.md`

```markdown
---
tags: [kontext]
---

# Schreibstil und Tonalitaet

## Grundton
[Ton.]

## Ansprache
[Du/Sie/gemischt.]

## Regeln
- [Regeln.]

## Vermeiden
- [Vermeidungen.]

## Gute Beispiele
Wird mit der Zeit ergaenzt.
```

`00 Kontext/Branding.md`

```markdown
---
tags: [kontext]
---

# Branding

## Name
[Firma/Marke/Platzhalter.]

## Farben
[Falls bekannt.]

## Schriftarten
[Falls bekannt.]

## Logo
[Beschreibung oder Platzhalter.]

## Sonstiges
[Weitere Elemente.]
```

### Startnotizen

`01 Inbox/Brain Dump.md`

```markdown
---
tags: [inbox]
---

# Brain Dump

Hier landen schnelle Gedanken, Links, Ideen und To-dos, die spaeter einsortiert werden.
```

Projektdatei:

```markdown
---
tags: [projekt]
status: aktiv
erstellt: [HEUTE]
---

# [Projektname]

## Ziel
[1-2 Saetze.]

## Status
In Bearbeitung

## Naechste Schritte
- [ ] Wird ergaenzt

## Notizen
```

Bereichsdatei:

```markdown
---
tags: [bereich]
---

# [Bereich]

## Beschreibung
[Kurzbeschreibung.]

## Aktive Themen
-

## Referenzen
-
```

Ressourcendatei:

```markdown
---
tags: [ressource]
---

# [Thema]

## Ueberblick
Noch zu ergaenzen.

## Links und Quellen
-

## Notizen
-
```

### Obsidian-Anhaenge

Bearbeite `.obsidian/app.json`, falls vorhanden oder wenn `.obsidian/` existiert. Ergaenze:

```json
{
  "attachmentFolderPath": "07 Anhaenge"
}
```

Wenn `app.json` bereits JSON enthaelt, nur den Key ergaenzen oder aktualisieren.

## Phase 9: Abschluss

Fasse kurz zusammen:

- Ordnerstruktur erstellt
- Agent-Kontextdatei erstellt oder aktualisiert
- Kontextprofil erstellt
- Anzahl Projekte, Bereiche und Ressourcen
- Anhaenge-Ordner konfiguriert

Gib dann naechste Schritte:

1. Kontextdateien pruefen und ergaenzen.
2. Neue Gedanken zuerst in die Inbox werfen.
3. Bei neuen Regeln "merk dir das" sagen.
4. Daily Notes fuer Kontinuitaet nutzen.
