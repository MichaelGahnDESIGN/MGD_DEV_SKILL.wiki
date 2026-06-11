# Agenten und Skill Aufbau

Der DEV-Skill besteht bewusst aus wenigen Dateien.

```text
dev/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## `dev/SKILL.md`

Das ist die eigentliche Arbeitsanweisung. Sie beschreibt, wann der Skill genutzt
werden soll und wie der Agent Schritt für Schritt vorgeht.

Wichtig ist das Frontmatter am Anfang:

```yaml
---
name: dev
description: Use when ...
---
```

Viele Agenten nutzen diese Metadaten, um zu entscheiden, ob ein Skill zur
aktuellen Aufgabe passt.

## `dev/agents/openai.yaml`

Diese Datei ist eine zusätzliche Beschreibung für Umgebungen, die kurze
Interface-Metadaten anzeigen.

Der Skill funktioniert auch ohne diese Datei, solange der Agent `SKILL.md`
lesen und anwenden kann.

## Projektneutralität

Der Skill soll keine festen Projektnamen, privaten Pfade oder Serverdetails
enthalten. Projektspezifische Informationen gehören in das jeweilige Projekt,
zum Beispiel in:

- `AGENTS.md`
- `CLAUDE.md`
- `README.md`
- `docs/`
- Deployment-Runbooks
- Sicherheits- und Backup-Dokumentation
