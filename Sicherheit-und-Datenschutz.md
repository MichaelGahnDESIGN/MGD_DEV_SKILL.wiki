# Sicherheit und Datenschutz

Der DEV-Skill ist bewusst streng formuliert. AI-Agenten können sehr schnell
Dateien ändern, Befehle ausführen und Informationen zusammenfassen. Genau deshalb
brauchen sie klare Grenzen.

## Grundregeln

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> - Keine Secrets in Git.
> - Keine `.env*`-Dateien veröffentlichen.
> - Keine personenbezogenen Daten in Logs oder Abschlussberichte kopieren.
> - Keine Zahlungsdaten selbst speichern.
> - Keine produktiven Löschungen ohne Freigabe.
> - Keine Live-Deployments ohne Backup- und Rückfallstrategie.
> - Keine privaten Serverpfade in öffentliche Dokumentation schreiben.

## Besonders sensible Bereiche

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Bei diesen Themen sollte der Agent besonders vorsichtig arbeiten:
>
> - Authentifizierung;
> - Sessions und Tokens;
> - Zahlungsanbieter;
> - Rechnungen und Kundendaten;
> - Uploads und Medien;
> - Admin-Funktionen;
> - Logs und Bugreports;
> - Datenbanken und Migrationen;
> - Backups und Restore-Prozesse.

## Gute Formulierungen für Prompts

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Keine Secrets, personenbezogenen Daten oder privaten Pfade ausgeben.
> Wenn du sensible Daten findest, beschreibe nur die Art des Risikos.
> ```
>
> ```text
> Keine produktiven Änderungen ohne Rückfrage. Erst prüfen, dann Bericht schreiben.
> ```
>
> ```text
> Screenshots nur erstellen, wenn keine personenbezogenen Daten, Tokens oder
> internen Admin-Details sichtbar sind.
> ```

## 🔒 Lokal-only — Playtests, Backups & sensible Daten

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Diese Daten dürfen **niemals** die lokale Maschine verlassen — weder nach GitHub noch nach Live/Deploy:
>
> - **Playtests:** Play-Test-Branches (`PlayTest*`) und -Artefakte (`PlayTest/`, Protokolle, Screenshots) bleiben lokal.
> - **Backups:** DB-Dumps, `*.sql`, `*.sql.gz`, `BACKUPS/` bleiben lokal — nie nach GitHub, nie in den Webroot/Live.
> - **Sensible Daten:** `.env*` (außer `.env.example`), Tokens, API-Keys, Passwörter, `*.pem`, `*.key`, Zugangsdaten — niemals committen/pushen/deployen.
> - **Push-Disziplin:** Nur den Hauptbranch (`main`) pushen, **niemals** `git push --all`/`--mirror`. `PlayTest*`-Branches werden nie gepusht.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Alle genannten Muster gehören in `.gitignore`. Technische Absicherung: der Pre-Push-Hook aus dem [DEV-Skill](https://github.com/MichaelGahnDESIGN/MGD-DEV-Skill) (`dev/hooks/pre-push`) blockiert solche Pushes hart — empfohlen, am besten global via `git config --global core.hooksPath ~/.git-hooks`.
