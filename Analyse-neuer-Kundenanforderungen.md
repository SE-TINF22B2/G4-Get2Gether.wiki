## Anforderungen

Am 17.04.2024 gab es einen Kundentermin an welchem neue Anforderungen an das Produkt Get2Gether gestellt wurden.

Die erste Anforderung betrifft eine Integration mit Instagram. Ein Teilnehmer eines Events soll ein OnePager aus den Eventinformationen generieren können. Dieser OnePager kann anschließend auf verschiedenen Social Media Plattformen als Story hochgeladen werden.

Die zweite Anforderung ist eine Integration von einer bestehenden TODO App in Get2Gether. Als Beispiel wurde hier Google Tasks genannt. Bestehende TODOs sollen in Get2Gether zu einem Event angezeigt werden. TODOs sollen auch erstellt und mit Google synchronisiert werden

### Analyse des OnePagers

Aufgabe|Komplexität des Einbaus|Grobe erste Zeitschätzung|Hinweis
--------------|--------------|--------------|--------------
Button zur Erstellung im Frontend|Gering|2h|Der Button kann auf der Eventsübersichtsseite einfach eingefügt werden
Backend Logik|Gering|4h|Eventinformationen müssen geladen und an einen PDF/Image Erzeuger gesendet werden
PDF/Image Erzeuger einrichten|Mittel|15h|Ein passender PDF/Image erzeuger muss gefunden und konfiguriert werden

Architektonisch stellt dieses Feature keine größere Herausforderung dar, da es unabhängig von bisherigen Entwicklungen integriert werden kann. 

### Analyse der TODO App Integration

Aufgabe|Komplexität des Einbaus|Grobe erste Zeitschätzung|Hinweis
--------------|--------------|--------------|--------------
Schnittstellen-Analyse|Gering|3h|Überprüfung welche Schnittstellen Google Tasks anbietet und welche wir benötigen
Google Schnittstelle vom Backend aus ansprechen/synchronisieren|Mittel|10h|Schnittstelle von Google mit Create/Update/Delete ansprechen
TODO Funktionalität im Backend einbauen|Gering|3h|Schnittstellen für Create/Update/Delete einrichten 
TODO Funktionalität im Frontend einbauen|Gering|6h|Weiteres Widget muss hinzugefügt werden und das Anzeigen und Bearbeiten von TODOs ermöglichen

Auf Grund der modularen Widgets kann das Feature recht einfach über ein weiteres Widget integriert werden. Bestehende Architektur muss nicht verändert werden. Die Funktionalität kann einfach als weiteres Feature unabhängig bestehender Entwicklungen implementiert werden. Die Komplexität liegt hierbei beim Ansprechen der Google Schnittstelle
