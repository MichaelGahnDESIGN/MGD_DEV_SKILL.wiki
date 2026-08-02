# Workflow Browser Smokes

Browser-Smokes prüfen, ob eine Weboberfläche sichtbar funktioniert. Sie ersetzen
keine vollständigen End-to-End-Tests, helfen aber dabei, offensichtliche Fehler
vor Übergabe, Release oder Deployment zu finden.

## Beispiel-Prompt

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```text
> Nutze den DEV-Skill und prüfe die Weboberfläche mit einem Browser-Smoke.
> Keine Formulare absenden, keine Einstellungen ändern, keine Uploads durchführen
> und keine produktiven Aktionen auslösen. Berichte nur sichtbare Ergebnisse.
> ```

## Typische Prüfungen

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> - Seite lädt ohne sichtbaren Fehler;
> - zentrale Navigation funktioniert;
> - Kernansicht oder Dashboard ist erreichbar;
> - README, Dokumentation oder Release-Seite wird korrekt angezeigt;
> - Formularvalidierung erscheint, ohne echte Daten zu senden;
> - Browser-Konsole zeigt keine relevanten Fehler;
> - Layout ist auf Desktop und bei Bedarf mobil plausibel.

## Playwright oder vorhandene Tests

Wenn das Projekt bereits Playwright-, Cypress- oder andere E2E-Tests hat, sollte
der Agent diese zuerst finden und bevorzugen. Manuelle Klickpfade sind nur dann
sinnvoll, wenn es keine passenden Tests gibt oder ein schneller Sichtcheck
gewünscht ist.

## Datenschutz

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Screenshots und Logs können sensible Daten enthalten. Deshalb gilt:
>
> - keine Screenshots von Kundendaten;
> - keine Tokens, Sessions oder E-Mail-Adressen veröffentlichen;
> - keine Admin-Details in öffentliche Issues kopieren;
> - keine Zahlungs- oder Versandaktionen auslösen;
> - keine Passwort- oder Einmalcode-Flows ohne klare Freigabe testen.
