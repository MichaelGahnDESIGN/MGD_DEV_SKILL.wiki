# Release-Version und GitHub-Release erstellen

Seit v1.4.0 gehört die tatsächliche Release-Erstellung zum `/dev`-Workflow,
wenn die Veröffentlichung beauftragt ist. Ein Versions-Bump, Commit oder Tag
allein ist kein veröffentlichter Release.

## Beispiel

```text
/dev erstelle die nächste passende Release-Version dieses Projekts.
Aktualisiere Changelog, README und Wiki, prüfe das Downloadpaket und
veröffentliche den GitHub-Release aus dem freigegebenen Commit.
```

## Ablauf

1. Versionsquelle, bestehende Tags und Releases sowie den Projektkanal prüfen.
   Eine freie Version wählen und alle erforderlichen Versionsangaben abstimmen.
2. Relevante Prüfungen abschließen und nach dem bestehenden PR-/Merge-Verfahren
   integrieren. Den freigegebenen Commit als Release-Ziel festhalten.
3. Das vorgesehene Downloadpaket nur aus ausgewählten Produktdateien dieses
   Commits erstellen. Entpacken und Einstiegspunkte, Begleit-Skills, Installation
   und Lizenzen prüfen; SHA-256-Prüfsummen bereitstellen.
4. Einen neuen Tag nach Projektkonvention und einen GitHub-Release mit Notizen
   und Paket erstellen. Bestehende Tags oder fremde Assets nicht überschreiben.
   Bei unklarem API-Ergebnis zuerst prüfen, ob der Release schon existiert.
5. Release-Status, Tag und Commit-Zuordnung prüfen. Paket erneut herunterladen
   und mit dem geprüften Hash vergleichen. README und Wiki abstimmen und die
   tatsächliche Release-URL berichten.

Draft und Pre-Release nur für den entsprechenden Auftrag oder Projektkanal
verwenden. Eine reine Vorbereitung bleibt ein prüfbarer Entwurf. Bereits erteilte
Veröffentlichungsfreigaben gelten weiter; `/dev` allein erteilt keine neue.

## Release und Deployment

Ein GitHub-Release verändert noch keine Website oder App-Installation.
Bei zusätzlichem Deploy-Auftrag gelten Backup, Rückfallweg und Funktionsprüfung
der Zielumgebung. Bei einem reinen Skill-/Dokumentations-Release ohne
Betriebsänderung genügt der vorherige Git-/Release-Stand als Rückweg; kein
unnötiger Datenbankexport. Der Release-Abschluss gilt auch für `/fast-dev` und
`/dev-fast`, sobald eine Veröffentlichung zum Auftrag gehört.

- [Verbindlicher Ablauf im Skill](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/blob/main/dev/SKILL.md#6-release-version-und-github-release-erstellen)
- [Release v1.4.0](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/releases/tag/v1.4.0)
- [Release-Check zur Vorbereitung](Workflow-Release-Check)
