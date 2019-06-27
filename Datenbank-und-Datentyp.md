## Datenbank
Es wurde entschieden während der Entwicklungsphase mit der von Google bereit gestellten Datenbank "Firebase" zu arbeiten, da diese eine hervorragende Administrationsoberfläche und eine detaillierte Dokumentation bietet.

Nach dem Launch des Systems wird empfohlen eine eigene SQL Datenbank zu erstellen, und die Rechte zu sichern und die Datenbank je nach bedarf anzupassen. 

## Datentyp
Das System nutzt JSON Daten, um Informationen zwischen dem Server und dem Client auszutauschen. Dieses Format wurde gewählt, da die Syntag im vergleich zu der Syntax der Auszeichnungssprache XML verständlicher ist. Ebenfalls wird die Bandbreite und der Speicherplatz nicht so stark belastet, da weniger Overhead produziert wird.