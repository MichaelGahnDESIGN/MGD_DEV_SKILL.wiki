# Fast-dev: kurze Playbooks, nutzbare Schritte

Seit [v1.4.0](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/releases/tag/v1.4.0)
ist der eigenständige Begleit-Skill `fast-dev/` auch im veröffentlichten Paket
enthalten. Seine Quelle liegt unter
[fast-dev/SKILL.md](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/blob/main/fast-dev/SKILL.md).

## Installation und Aufruf

Zusätzlich zu `dev/` den Ordner `fast-dev/` als eigenen Skill in den Skill-Pfad
kopieren. Der Paketname bleibt `fast-dev`, auch wenn er aus dem Divi-Repository
kommt. Nur eine Kopie installieren; lokale Anpassungen vor Updates sichern.
Die vollständigen Pfade und Update-Befehle stehen in der
[README](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL#installation-in-chatgpt-codex-oder-codex-desktop).

- Codex: `$fast-dev`; keine automatische Erkennung von `.codex/commands` voraussetzen.
- Claude Code: `/fast-dev` über den installierten Skill beziehungsweise die mitgelieferte Befehlsvorlage.
- `/dev-fast` ist der kompatible Alias desselben schnellen Ablaufs.

## Verbindliches Playbook

Bei jedem Aufruf gilt der [Playbook-Vertrag](Workflow-Playbook): zuerst Ziel,
Grundlinie und geordnete Schritte planen, vor jedem Schritt Voraussetzungen
abgleichen und danach Status sowie Beleg eintragen. Beim Fortsetzen Git und
Zielstand neu vergleichen. Planänderungen vor ihrer Ausführung begründen.
Die Vorlage liegt im installierten Ordner `fast-dev/references/`.

## Beispiel

```text
/fast-dev ergänze die beauftragte Funktion mit kurzem Playbook und gezielten
Prüfungen. Veröffentliche nur auf dem bereits freigegebenen Weg. Bestehende
Wartung und Zugriffsschranken bleiben aktiv.
```

Der Ablauf liest die betroffenen Regeln und Dateien, hält kleine lieferbare Schritte
fest, verwendet vorhandene Komponenten und prüft genau die geänderte Funktion.
Bei Oberflächen gehört eine echte Sichtprüfung dazu; bei Berechtigungen die
betroffene Schutzgrenze. Ein Teilergebnis beendet nicht den gesamten Auftrag.

## Releases und Grenzen

Bei einem Release-Auftrag gilt der vollständige
[Release-Abschluss](Workflow-Release-Erstellen): Version, Changelog, freigegebener
Commit, geprüftes Paket, Tag und GitHub-Release. Die nötigen Prüfungen werden
nicht aufgrund des schnellen Modus gestrichen. Ohne Veröffentlichungsauftrag
entsteht keine zusätzliche Freigabe. Secrets, Backups, produktive Daten und
Playtest-Artefakte bleiben lokal; keine Umgehung von PIN, Wartung oder Verschlüsselung.
