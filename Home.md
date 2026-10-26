# DEV-Skill Wiki

Willkommen im Wiki zum **DEV-Skill**.

Ich habe den DEV-Skill gebaut, damit AI-Agenten bei Projektabschluss,
Release-Vorbereitung, Backup-Prüfung, Cleanup, GitHub-Abgleich und Browser-Smokes
nicht einfach losrennen, sondern nachvollziehbar und vorsichtig arbeiten.

Dieses Wiki erklärt die Idee hinter dem Skill und zeigt typische Workflows, die
du direkt mit Claude Code, ChatGPT Codex oder anderen AI-Agenten nutzen kannst.

## Schnellstart

Wenn der Skill installiert ist, kannst du ihn zum Beispiel so nutzen:

```text
/dev prüfe dieses Projekt nur lesend und erstelle einen Zustandsbericht.
```

Für riskantere Arbeiten solltest du den Rahmen klar eingrenzen:

```text
Nutze den DEV-Skill. Keine Deployments, keine Löschungen und keine Änderungen an
Live-Systemen ohne Rückfrage. Prüfe Git, Tests, Backups und Dokumentation.
```

## Wichtige Seiten

- [[Erste Schritte]]
- [[Agenten und Skill Aufbau]]
- [Workflows Übersicht](Workflows-Uebersicht)
- [[Workflow Backup Verwalten]]
- [[Workflow Speicherplatz Sparen]]
- [[Workflow Release Check]]
- [[Workflow Browser Smokes]]
- [[Workflow Changelog Pflegen]]
- [[Workflow Dev Fast]]
- [Fast-dev: eigenständiger Begleit-Skill](Workflow-Fast-Dev)
- [Release-Version veröffentlichen](Workflow-Release-Erstellen)
- [[Sicherheit und Datenschutz]]
- [[Projektanpassung]]

## Grundidee

Der Skill ist projektneutral. Er soll nicht wissen, wie dein Projekt heißt oder
wo deine Server liegen. Stattdessen soll der Agent zuerst Regeln, Dokumentation,
Git-Stand, Testbefehle und Betriebsinformationen im aktuellen Repository lesen.

Das Ziel ist kein blindes Automatisieren. Das Ziel ist ein sauberer,
nachvollziehbarer Arbeitsstand.

- [Verbindliches Playbook für Dev und Fast-dev](Workflow-Playbook)
