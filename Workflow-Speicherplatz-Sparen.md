# Workflow Speicherplatz Sparen

Speicherplatz sparen klingt einfach, ist aber riskant. In vielen Projekten
liegen wichtige Backups, Uploads, Logs oder Artefakte neben eindeutig
reproduzierbaren Dateien.

Dieser Workflow hilft, zuerst zu verstehen und erst danach zu löschen.

## Beispiel-Prompt

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Nutze den DEV-Skill und finde Speicherfresser in diesem Projekt.
> Bitte zuerst nur messen und berichten. Keine Dateien löschen, verschieben oder
> komprimieren. Markiere, was sicher reproduzierbar wirkt und was geprüft werden
> muss.
> ```

## Vorgehen

1. Projektstruktur und `.gitignore` lesen.
2. Große Ordner und Dateien inventarisieren.
3. Generierte Artefakte von möglichen Nutzdaten trennen.
4. Caches, Build-Ausgaben, Abhängigkeiten, Logs, Downloads und Backups getrennt
   betrachten.
5. Prüfen, welche Dateien reproduzierbar sind.
6. Erst danach Cleanup-Vorschläge machen.

## Typisch ungefährlicher

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Diese Dinge sind oft reproduzierbar, aber trotzdem projektabhängig:
>
> - Build-Ordner;
> - Paketmanager-Caches;
> - temporäre Testausgaben;
> - lokale Entwicklungsartefakte;
> - doppelte Exportdateien.

## Immer vorsichtig

> [!WARNING]
> **⚠️ FALLSTRICK** — Diese Dinge nie blind löschen:
>
> - Backups;
> - Datenbankdumps;
> - Uploads und Medien;
> - Rechnungsdaten;
> - Audit-Logs;
> - Migrationsdateien;
> - Konfigurationsdateien;
> - unbekannte Dateien mit möglichen Secrets.

## Cleanup-Prompt nach der Inventur

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Nutze die Inventarliste und schlage konkrete Cleanup-Schritte vor.
> Lösche nur eindeutig reproduzierbare Dateien und nur, wenn keine offenen Risiken
> mehr genannt sind. Alles andere bitte als manuelle Entscheidung markieren.
> ```
