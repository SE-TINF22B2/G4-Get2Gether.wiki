# Einführung
(Hier steht die reine Fachlichkeit - Wie entsteht ein _Event_ (vgl. [Glossar](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Glossar)):  
Ein Ausflug mit der Freundesgruppe, wird meist über Chat organisiert und geplant, jedoch bietet ein Chat nicht alle zur Planung  des Events benötigten Funktionalitäten wie zum Beispiel:
* Übersicht über die wichtige Informationen zum Event, z.B. Ort, Zeit und Beschreibung
* Erstellung einer Einkaufsliste -> Was wird noch für ein Event benötigt/muss gekauft werden?
* Fahrgemeinschaften zum Eventort planen (wenn nötig)
* Übersicht über Ausgaben, die vor oder während einem Event anfallen und aufgeteilt werden solllen
* Teilen von Bildern untereinander, die während dem Event entstanden sind

All diese Informationen und Funktionalitäten sollen durch eine Web-basierte Anwendung unterstützt werden, die im folgenden näher spezifiziert werden. Die zusäztlichen Funktionalitäten wie Einkaufsliste werden als Widgets dargestellt. Dabei handelt es sich im allgemeinen bei _[Widgets](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Glossar)_ um Funktionalitäten, die zusätzlich zu der Grundfunktionalität (Events erstellen und Freunde einladen) bestehen.

# Anforderungen aus Anwendersicht
(Hier wird angegeben welcher Teil der fachlichen Ebene durch die Webapp umgesetzt werden soll)
### Hauptziel und Zweck
- Es soll eine Website umgesetzt werden, in der Events erstellt und gespeichert werden können. Der Ersteller gibt alle Informationen zu dem Event (z.B. Beschreibung, Datum und Uhrzeit) ein und kann anschließend Freunde einladen. Durch die Website können alle Teilnehmer das Event einsehen und können sich zum Beispiel mit dem Widget _[Einkaufsliste](#einkaufsliste)_ aktiv einbringen.
- Die Website umfasst ein Startseite, in der Events angezeigt, bearbeitet und erstellt werden können. Es besteht die Möglichkeit sich mit seinem Google Account einzuloggen. 
Außerdem sollen sukzessive neue Widgets hinzugefügt werden können.

### Event
- Als Ersteller kann ich die Ideen, die ich für ein Event habe in die Website eingeben, also ein Event in der Website erstellen. Ich kann alle Daten und Fakten zu dem Event hinterlegen und so mein Event organisieren. Das Event kann jederzeit bearbeitet werden.
- Das Event lässt sich durch Widgets erweitern. Aus den möglichen Widgets kann das Benötigte ausgewählt werden und anschließend nach Bedarf genutzt werden.
- Als Ersteller kann ich nach dem Erstellen eines Events den Link zum Event kopieren und an meine Freunde weitergeben.
- Als Teilnehmer möchte ich durch den Link des Erstellers in die Webapp geleitet werden und dort das Event sehen.

### Login
- Als Benutzer will ich ein eigenes Konto haben, damit ich meine Events nach erneuten einloggen wieder alle sehen kann.
- Nur nach erfolgreichem Einloggen kann das Event nicht nur gesehen, sondern auch bearbeitet werden. Das bedeutet, ohne Anmeldung sind zwar die Informationen zu einem geteilten Event sichtbar, jedoch können keine Bearbeitungen durchgeführt werden.

### Widget-Anforderungen
Hier werden die _[Widgets](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Glossar)_ aufgelistet, die während der Entwicklungszeit der Website hinzugefügt werden. Widgets sind dabei Funktionalitäten, die zusätzlich zu der Grundfunktionalität (Events erstellen und Freunde einladen) bestehen. Die Reihenfolge, in der die Widgets aufgelistet sind, spiegelt auch die Reihenfolge der Umsetzung wieder. Nicht alle Widgets werden realisiert, dies ist eine Auflistung, was im Rahmen des Projekts möglich ist.

* Einkaufsliste
  > Es soll eine Einkaufsliste hinzugefügt werden, bei der sich die Teilnehmer des Events eintragen können. Man kann angeben was gekauft wird/werden muss und wie viel davon für das Event benötigt wird.
* Karte (Google Maps)
  > Es wird ein Kartenausschnitt der Adresse des Eventortes dargestellt.
* Fahrgemeinschaft
  > Teilnehmer sollen sich als Fahrer und Mitfahrer eintragen können und somit Fahrgemeinschaften bilden.
Ein Fahrer kann ein Auto erstellen und dabei die Anzahl der Sitzplätze angeben. Entsprechend viele Mitfahrer können sich in dieses Auto eintragen.
* Ausgabenverteilung
  > Teilnehmer können gezahlte Ausgaben hinzufügen, welche dann auf alle Teilnehmer verteilt werden können (ähnlich Splitwise).
* Abstimmung
  > Hier können Teilnehmer Abstimmungen erstellen. Dies kann zum Beispiel zur Terminfindung verwendet werden. Jede Abstimmung enthält einen Titel, eine Frage und mehrere Antwortmöglichkeiten. Jeder Eventteilnehmer kann die Ergebnisse in (nahezu) Echtzeit einsehen und für jede Antwortmöglichkeit kann mehrfach ausgewählt werden (aber von jeder Person nur einmal).
* Galerie (Google Drive)
  > In diesem Widget können alle Teilnehmer Bilder zum erlebten Event ohne Qualitätsverlust austauschen.
* Wetter (OpenWeatherMap)
  > In diesem Widget werden die Wetterdaten für den Zeitraum und Ort des Events angezeigt. Die Wetterdaten werden von der OpenWeatherMap-API abgerufen.
* Kommentarfunktion
  > Die Teilnehmer können Kommentare in einem Chat austauschen. Die Kommentare sind einfache Textnachrichten.

#### Optionale Features
- Gruppen erstellen und einladen
- Dark Mode
- Sprache Englisch-Deutsch

### nicht Funktionale Anforderungen
- Benutzerfreudlichkeit
  - Die Anwendung soll ein geräteunabhängiges Design haben und Erstbenutzer sollen die App verstehen können ohne davor eine Einführung bekommen zu haben.
  - Alle Aktionen sollen mit möglichst wenig Klicks umsetzbar sein, um ein angenehmes Arbeiten zu ermöglichen.
- Sicherheit und Kompatibilität
  - Die Events sollen nur mit dem Link erreichbar sein und nur eingeladene Gäste sollen so zu Teilnehmern des Events werden können.
  - Die Accounts der Nutzer sollen so sicher wie möglich vor Diebstahl des Accounts sein.
  - Die Anwendung soll das nur die vorhergesehenen Prozesse ermöglichen und die Funktionalität soll so weit wie möglich im Backend umgesetzt sein.
  - Alle externen Schnittstellen sollen ohne zu großen Aufwand austauschbar sein, um die Abhängigkeit von den jeweiligen Systemen zu verringern.
***
   ➡️ Nächstes Kapitel: [Event-Storming](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Event%E2%80%90Storming)