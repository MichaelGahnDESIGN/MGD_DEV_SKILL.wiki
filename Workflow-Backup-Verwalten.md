# Workflow Backup Verwalten

Backups sind nur dann hilfreich, wenn klar ist, was sie enthalten, ob sie
vollständig sind und wie man sie wiederherstellen würde.

Dieser Workflow hilft dabei, Backups mit einem Agenten zu prüfen, ohne vorschnell
etwas zu löschen.

## Beispiel-Prompt

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Nutze den DEV-Skill und prüfe die vorhandenen Backup-Hinweise in diesem Projekt.
> Erstelle zuerst nur eine Inventarliste. Keine Backups löschen, verschieben oder
> überschreiben. Dokumentiere, welche Backup-Familien erkennbar sind und welche
> Restore-Fragen offen bleiben.
> ```

## Vorgehen

1. Projektregeln und Betriebsdokumentation lesen.
2. Backup-Orte nur aus vorhandener Dokumentation ableiten.
3. Backup-Familien unterscheiden, zum Beispiel Code, Datenbank, Uploads, Medien,
   Konfiguration oder komplette Serverstände.
4. Alter, Umfang und erkennbare Vollständigkeit erfassen.
5. Prüfen, ob Hashes, Manifeste oder Restore-Hinweise existieren.
6. Offene Risiken dokumentieren.

## Was der Agent nicht tun sollte

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> - keine Backups löschen;
> - keine Datenbankdumps öffnen, wenn sensible Daten enthalten sein könnten;
> - keine privaten Pfade oder Serverdetails in öffentliche Dokumentation schreiben;
> - keine Restore-Annahmen erfinden;
> - keine Live-Systeme anfassen, nur weil ein Backup vorhanden wirkt.

## Ergebnis

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Ein guter Bericht enthält:
>
> - gefundene Backup-Familien;
> - letzte erkennbare Backup-Zeitpunkte;
> - Hinweise auf Vollständigkeit oder Lücken;
> - vorhandene Hashes oder Prüfsummen;
> - offenen Restore-Pfad;
> - klare Empfehlung, was vor Cleanup oder Deployment noch geprüft werden muss.
