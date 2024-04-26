## Anforderungen

Am 17.04.2024 gab es einen Kundentermin an welchem neue Anforderungen an das Produkt Get2Gether gestellt wurden.

Die erste Anforderung betrifft eine Integration mit Instagram. Ein Teilnehmer eines Events soll ein OnePager aus den Eventinformationen generieren können. Dieser OnePager kann anschließend auf verschiedenen Social Media Plattformen als Story hochgeladen werden.

Die zweite Anforderung ist eine Integration von einer bestehenden TODO App in Get2Gether. Als Beispiel wurde hier Google Tasks genannt. Bestehende TODOs sollen in Get2Gether zu einem Event angezeigt werden. TODOs sollen auch erstellt und integriert werden

### Analyse des OnePagers

Aufgabe|Komplexität des Einbaus|Grobe erste Zeitschätzung|Hinweis
--------------|--------------|--------------|--------------
Button zur Erstellung im Frontend|Gering|2h|Der Button kann auf der Eventsübersichtsseite einfach eingefügt werden
Backend Logik|Gering|4h|Eventinformationen müssen geladen und an einen PDF/Image Erzeuger gesendet werden
PDF/Image Erzeuger einrichten|Mittel|15h|Ein passender PDF/Image erzeuger muss gefunden und konfiguriert werden



Aufgabe|Komplexität des Einbaus|Grobe erste Zeitschätzung|Hinweis
--------------|--------------|--------------|--------------