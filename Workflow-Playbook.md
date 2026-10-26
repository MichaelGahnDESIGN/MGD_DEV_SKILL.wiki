# Playbook vor jeder Umsetzung

`/dev`, `/fast-dev` und `/dev-fast` planen bei jedem Aufruf zuerst ein Playbook.
Ein vorhandener Ablauf wird fortgeschrieben. Der Agent nennt den Pfad kurz;
ohne Projektvorgabe verwendet er `docs/playbooks/<Datum>-<Auftrag>.md`.
Ein ausdrücklich rein lesender Auftrag erhält sein Playbook im Bericht und
verändert keine Datei.

## Was darin steht

- Konkretes Ziel, beauftragter Umfang, bestehende Freigaben und geschützte Bereiche.
- Ausgangscommit und Grundlinie: Was funktioniert bereits, welche Altfehler sind bekannt?
- Geordnete Schritte mit stabilen IDs, Voraussetzungen und betroffenen Dateien.
- Vorab festgelegte Erfolgskriterien, passende Prüfung und Rückfallweg je Schritt.
- Status und tatsächlicher Beleg nach jedem Schritt: `geplant`, `in Arbeit`,
  `geprüft`, `blockiert` oder begründet `entfallen`.

Vor jedem Schritt wird geprüft, ob er der nächste ausführbare Eintrag ist.
Eine rote Prüfung blockiert davon abhängige Schritte; der Agent korrigiert
gezielt die Ursache. Ein fehlender Beleg wird nicht nachträglich durch ein
schwächeres Kriterium passend gemacht. Unabhängige Schritte dürfen bei erlaubter
Delegation parallel laufen, derselbe Dateibereich wird nicht parallel geändert.

## Fortsetzen und Planänderungen

Beim Fortsetzen zuerst Playbook, Git und Zielzustand vergleichen. Bereits belegte
Schritte nur bei geänderter Grundlage erneut prüfen. Wenn sich der Plan ändern
muss, vor dem neuen Weg Datum, Grund und Auswirkungen auf Reihenfolge, Kriterien
und Freigaben festhalten. Keine still übersprungenen Punkte.

Vor Abschluss alle Schritte abgleichen. Lokal, GitHub, Release und Live bekommen
ihre eigenen Nachweise; ein Push ist kein Deployment. Bestehende Todo-IDs werden
nur verlinkt. Das Playbook erklärt die Ausführung und erzeugt keine zweite
Aufgabenverwaltung. Es erteilt keine zusätzliche Freigabe und enthält keine
Secrets, personenbezogenen Protokolle oder privaten Betriebsdaten.

## Portable Vorlagen

- [Dev-Vorlage](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/blob/main/dev/references/PLAYBOOK.template.md)
- [Fast-dev-Vorlage](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/blob/main/fast-dev/references/PLAYBOOK.template.md)

Beide Vorlagen werden mit dem jeweiligen Skillordner installiert und bleiben
inhaltlich gleich. Fast-dev hält Schritte und Prüfungen klein; Schutzgrenzen,
Rückfallweg und tatsächliche Belege bleiben verbindlich.
