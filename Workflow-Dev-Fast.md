# Workflow Dev Fast

`/dev-fast` ist der kompatible Aufruf des schnellen Ablaufs von `/fast-dev`.
Es gibt keinen zweiten, abweichenden Schnellmodus.

1. [Playbook](Workflow-Playbook) vor der Umsetzung planen oder fortschreiben.
2. Nur den nächsten kleinen, unabhängig nutzbaren Schritt mit erfüllten
   Voraussetzungen lesen und umsetzen.
3. Genau die geänderte Hauptfunktion und ihre Schutzgrenzen prüfen; bei UI breit
   und schmal sichtbar gegenprüfen. Keine vollständigen Testläufe ohne Anlass.
4. Status und Beleg im Playbook eintragen, danach nach dem autorisierten
   Projektverfahren committen und ausliefern.
5. Direkt mit dem nächsten freigegebenen Schritt fortfahren. Bei Fehlern gezielt
   korrigieren; abhängige Schritte bleiben blockiert. Ein Teilergebnis beendet
   den Auftrag nicht.

Für umfangreiche Releases bleibt der vollständige `/dev`-Ablauf zuständig.
Wenn ein Release beauftragt ist, gehören Version, Paket, Tag und tatsächlicher
[GitHub-Release](Workflow-Release-Erstellen) auch im schnellen Ablauf dazu.
Tempo schafft keine zusätzliche Veröffentlichungs-, Zahlungs- oder Löschfreigabe.

Installation und Beispiele: [Fast-dev](Workflow-Fast-Dev).
