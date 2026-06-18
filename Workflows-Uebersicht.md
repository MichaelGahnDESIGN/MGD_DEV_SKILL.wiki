# Workflows Übersicht

Der DEV-Skill ist kein einzelner Befehl für eine einzelne Aufgabe. Er ist ein
Rahmen für mehrere wiederkehrende Projekt-Workflows.

## Häufige Workflows

| Workflow | Ziel |
| --- | --- |
| [[Workflow Backup Verwalten]] | Backups prüfen, einordnen und sicher dokumentieren |
| [[Workflow Speicherplatz Sparen]] | Speicherfresser finden, ohne wichtige Daten zu löschen |
| [[Workflow Release Check]] | Projekt für Übergabe, Merge, Release oder Deployment vorbereiten |
| [[Workflow Browser Smokes]] | Weboberflächen mit Browser oder Playwright prüfen |
| [[Workflow Changelog Pflegen]] | Änderungen so dokumentieren, dass Menschen und spätere Tools sie nutzen können |

## Gute Prompt-Struktur

Ein guter Prompt enthält vier Dinge:

1. Ziel: Was soll erreicht werden?
2. Grenze: Was darf nicht passieren?
3. Umgebung: Lokal, Staging, Live oder nur GitHub?
4. Bericht: Was soll am Ende dokumentiert werden?

Beispiel:

```text
Nutze den DEV-Skill und prüfe, ob dieses Projekt releasebereit ist.
Keine Live-Änderungen, keine Löschungen und keine Datenbank-Migrationen ohne
Rückfrage. Führe vorhandene Tests aus und schreibe am Ende einen knappen Bericht.
```

Für reine Changelog-Pflege reicht ein fokussierter Prompt:

```text
/dev-changelog aktualisiere die CHANGELOG.md anhand der aktuellen Git-Änderungen.
Keine Secrets, internen Serverpfade oder personenbezogenen Daten aufnehmen.
```

## Sicherheitsregel

Wenn du unsicher bist, starte lesend. Ein Agent kann sehr viel schneller prüfen
als ein Mensch. Er sollte aber nicht schneller löschen, deployen oder sensible
Daten ausgeben.
