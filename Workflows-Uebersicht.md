# Workflows Übersicht

Der DEV-Skill ist kein einzelner Befehl für eine einzelne Aufgabe. Er ist ein
Rahmen für mehrere wiederkehrende Projekt-Workflows.

## Häufige Workflows

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Übersicht der Workflows und ihrer Ziele:

| Workflow | Ziel |
| --- | --- |
| [[Workflow Backup Verwalten]] | Backups prüfen, einordnen und sicher dokumentieren |
| [[Workflow Speicherplatz Sparen]] | Speicherfresser finden, ohne wichtige Daten zu löschen |
| [[Workflow Release Check]] | Projekt für Übergabe, Merge, Release oder Deployment vorbereiten |
| [[Workflow Browser Smokes]] | Weboberflächen mit Browser oder Playwright prüfen |
| [[Workflow Changelog Pflegen]] | Änderungen so dokumentieren, dass Menschen und spätere Tools sie nutzen können |
| [Fast-dev](Workflow-Fast-Dev) | Freigegebene Umsetzung mit kurzem Playbook und gezielten Prüfungen |
| [Release erstellen](Workflow-Release-Erstellen) | Version, Paket, Tag und tatsächlichen GitHub-Release abschließen |
| [[Workflow Dev Fast]] | Schnell, tokensparend und schrittweise deployen, wenn Kontext oder Nutzungslimit knapp sind |

## Gute Prompt-Struktur

Ein guter Prompt enthält vier Dinge:

1. Ziel: Was soll erreicht werden?
2. Grenze: Was darf nicht passieren?
3. Umgebung: Lokal, Staging, Live oder nur GitHub?
4. Bericht: Was soll am Ende dokumentiert werden?

Beispiel:

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Nutze den DEV-Skill und prüfe, ob dieses Projekt releasebereit ist.
> Keine Live-Änderungen, keine Löschungen und keine Datenbank-Migrationen ohne
> Rückfrage. Führe vorhandene Tests aus und schreibe am Ende einen knappen Bericht.
> ```

Für reine Changelog-Pflege reicht ein fokussierter Prompt:

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> /dev-changelog aktualisiere die CHANGELOG.md anhand der aktuellen Git-Änderungen.
> Keine Secrets, internen Serverpfade oder personenbezogenen Daten aufnehmen.
> ```

## Sicherheitsregel

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Wenn du unsicher bist, starte lesend. Ein Agent kann sehr viel schneller prüfen
> als ein Mensch. Er sollte aber nicht schneller löschen, deployen oder sensible
> Daten ausgeben.

- [Verbindliches Playbook für Dev und Fast-dev](Workflow-Playbook)
