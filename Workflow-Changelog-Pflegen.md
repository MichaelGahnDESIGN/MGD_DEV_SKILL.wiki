# Workflow Changelog Pflegen

Der Changelog-Workflow ist für den Befehl `/dev-changelog` gedacht. Er startet
keinen vollständigen Release- oder Deployment-Ablauf, sondern konzentriert sich
darauf, eine Changelog-Datei sauber zu führen.

Das Ziel ist eine Datei, die Menschen gut lesen können und die später auch für
einen Updater, einen Menüpunkt „Änderungen“, ein Notificationcenter oder eine
Release-Ansicht ausgelesen werden kann.

## Beispiel-Prompts

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> /dev-changelog führe die CHANGELOG.md für die aktuellen Änderungen.
> Nutze Git-Diff, Commits und vorhandene Release-Notizen als Quelle.
> Keine Secrets, internen Serverpfade oder personenbezogenen Daten aufnehmen.
> ```
>
> ```text
> /dev-changelog bereite den Changelog für Version 1.4.0 vor.
> Ordne die Einträge nach Neu, Geändert, Behoben, Sicherheit, Technisch und
> Dokumentation. Unsichere Punkte bitte als offene Fragen melden.
> ```
>
> ```text
> /dev-changelog erstelle eine erste CHANGELOG.md für dieses Projekt.
> Nutze die letzten Commits als Grundlage und schreibe die Einträge so, dass auch
> Nicht-Programmierer verstehen, was sich geändert hat.
> ```
>
> ```text
> /dev-changelog prüfe, ob die aktuellen Änderungen im Changelog fehlen.
> Bitte nichts committen und keine Release-Tags erstellen.
> ```

## Vorgehen

1. Projektregeln und vorhandene Dokumentation lesen.
2. Vorhandene `CHANGELOG.md` oder den dokumentierten Changelog-Pfad finden.
3. Falls keine Changelog-Datei existiert, `CHANGELOG.md` im Repository-Stamm
   vorschlagen oder anlegen.
4. Änderungen aus Git-Diff, Commits, Issues/PRs, Release-Notizen,
   Aufgabenbeschreibung und Projektdokumentation ableiten.
5. Neue Einträge unter `Unreleased` oder der genannten Version ergänzen.
6. Einträge kurz, konkret und nutzerverständlich schreiben.
7. Unsichere Änderungen nicht erfinden, sondern als offene Punkte melden.

## Empfohlenes Format

```markdown
# Changelog

## Unreleased

### Neu
- ...

### Geändert
- ...

### Behoben
- ...

### Sicherheit
- ...

### Technisch
- ...

### Dokumentation
- ...
```

Wenn ein Projekt bereits ein anderes Format nutzt, bleibt dieses Format
maßgeblich. Der Agent soll nicht unnötig umstrukturieren.

## Datenschutz und Sicherheit

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Ein Changelog ist oft öffentlich oder wird später in einer App angezeigt.
> Deshalb gehören dort nicht hinein:
>
> - Tokens, Passwörter oder API-Keys;
> - interne Serverpfade oder Zugangsdaten;
> - personenbezogene Daten;
> - Kundendaten, Zahlungsdaten oder Rechnungsdetails;
> - private Admin- oder Debug-Informationen.

## Ergebnis

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Ein guter Abschlussbericht nennt:
>
> - welche Changelog-Datei geändert wurde;
> - welche Quellen genutzt wurden;
> - welche Version oder Section aktualisiert wurde;
> - welche Punkte offen oder unsicher bleiben.
