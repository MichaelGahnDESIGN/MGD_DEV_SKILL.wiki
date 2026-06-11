# Sicherheit und Datenschutz

Der DEV-Skill ist bewusst streng formuliert. AI-Agenten können sehr schnell
Dateien ändern, Befehle ausführen und Informationen zusammenfassen. Genau deshalb
brauchen sie klare Grenzen.

## Grundregeln

- Keine Secrets in Git.
- Keine `.env*`-Dateien veröffentlichen.
- Keine personenbezogenen Daten in Logs oder Abschlussberichte kopieren.
- Keine Zahlungsdaten selbst speichern.
- Keine produktiven Löschungen ohne Freigabe.
- Keine Live-Deployments ohne Backup- und Rückfallstrategie.
- Keine privaten Serverpfade in öffentliche Dokumentation schreiben.

## Besonders sensible Bereiche

Bei diesen Themen sollte der Agent besonders vorsichtig arbeiten:

- Authentifizierung;
- Sessions und Tokens;
- Zahlungsanbieter;
- Rechnungen und Kundendaten;
- Uploads und Medien;
- Admin-Funktionen;
- Logs und Bugreports;
- Datenbanken und Migrationen;
- Backups und Restore-Prozesse.

## Gute Formulierungen für Prompts

```text
Keine Secrets, personenbezogenen Daten oder privaten Pfade ausgeben.
Wenn du sensible Daten findest, beschreibe nur die Art des Risikos.
```

```text
Keine produktiven Änderungen ohne Rückfrage. Erst prüfen, dann Bericht schreiben.
```

```text
Screenshots nur erstellen, wenn keine personenbezogenen Daten, Tokens oder
internen Admin-Details sichtbar sind.
```
