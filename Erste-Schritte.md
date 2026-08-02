# Erste Schritte

Diese Seite hilft dir, den DEV-Skill sicher auszuprobieren.

## 1. Skill installieren

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Für viele Codex-Setups funktioniert:
>
> ```bash
> mkdir -p ~/.codex/skills
> cp -R dev ~/.codex/skills/dev
> ```
>
> Für viele Claude-Code-Setups funktioniert:
>
> ```bash
> mkdir -p ~/.claude/skills
> cp -R dev ~/.claude/skills/dev
> ```
>
> Wenn deine Umgebung einen anderen Skill-Ordner nutzt, nimm den Pfad aus deiner
> lokalen Dokumentation.

## 2. Mit einer lesenden Aufgabe starten

Starte nicht direkt mit Cleanup oder Deployment. Ein guter erster Test ist:

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> /dev prüfe dieses Projekt nur lesend und erstelle einen Zustandsbericht.
> ```

Der Agent sollte zuerst Projektregeln und Dokumentation lesen, dann Git-Status,
Branches, Remotes, Tests und offene Punkte einordnen.

## 3. Grenzen klar formulieren

Wenn du noch keine Änderungen möchtest, sag das ausdrücklich:

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Keine Dateiänderungen, keine Commits, keine Pushes, keine Deployments.
> Nur prüfen und berichten.
> ```

Wenn du Änderungen erlaubst, aber Live-Systeme schützen willst:

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Änderungen im Repository sind erlaubt. Keine Live-Änderungen, keine Datenbank-
> Migrationen und keine Löschungen ohne ausdrückliche Rückfrage.
> ```

## 4. Ergebnis prüfen

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Ein guter Abschlussbericht sollte nennen:
>
> - Projektname oder erkannter Arbeitsbereich;
> - Branch und aktueller Commit;
> - Remote-/GitHub-Stand;
> - gefundene Tests und ausgeführte Checks;
> - Browser-Smokes, falls passend;
> - Backup- oder Deployment-Hinweise;
> - offene Risiken und nächste Schritte.
