# Einführung
(Hier steht die reine Fachlichkeit - Wie entsteht ein _Event_ (vgl. [Glossar](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Glossar)):  
Ein Ausflug mit der Freundesgruppe, wird meist über Chat organisiert und geplant, jedoch bietet ein Chat nicht alle zur Planung  des Events benötigten Funktionalitäten wie zum Beispiel:
* Übersicht über die wichtige Informationen zum Event, z.B. Ort, Zeit und Beschreibung
* Erstellung einer Einkaufsliste -> Was wird noch für ein Event benötigt/muss gekauft werden?
* Fahrgemeinschaften zum Eventort planen (wenn nötig)
* Übersicht über Ausgaben, die vor oder während einem Event anfallen und aufgeteilt werden solllen
* Teilen von Bildern untereinander, die während dem Event entstanden sind

All diese Informationen und Funktionalitäten sollen durch eine Web-basierte Anwendung unterstützt werden, die im folgenden näher spezifiziert werden. Die zusäztlichen Funktionalitäten wie Einkaufsliste werden als Widgets dargestellt. Dabei handelt es sich im allgemeinen bei Widgets um Funktionalitäten, die zusätzlich zu der Grundfunktionalität (Events erstellen und Freunde einladen) bestehen.

# Anforderungen aus Anwendersicht
(Hier wird angegeben welcher Teil der fachlichen Ebene durch die Webapp umgesetzt werden soll)
### Hauptziel und Zweck
- Es soll eine Website umgesetzt werden, in der Events erstellt und gespeichert werden können. Der Ersteller gibt alle Informationen zu dem Event (z.B. Beschreibung, Datum und Uhrzeit) ein und kann anschließend Freunde einladen. Durch die Website können alle Teilnehmer das Event einsehen und können sich zum Beispiel mit dem Widget _Einkaufsliste_ (Beschreibung #[Einkaufsliste](#einkaufsliste)) aktiv einbringen.
- Die Website umfasst ein Startseite, in der Events angezeigt, bearbeitet und erstellt werden können. Es besteht die Möglichkeit sich mit seinem Google Account einzuloggen. 
Außerdem sollen sukzessive neue Widgets (Worterklärung s. #[Glossar](../Glossar)) hinzugefügt werden können.

### Event
1. eventlink
  > - zu technisch Beispiel Event erstellen: Der Ersteller gibt in der Webapp die Daten für das Event ein (z.B. Name und Beschreibung), daraufhin wird dieses an das Backend weitergegeben. Dort wird das Event überprüft und wenn es keine Fehler gibt (z.B. leeres Feld) angelegt.
  > - zu technisch Beispiel Link erstellen: Um das Event mit Freunden teilen zu können, muss der Ersteller einen Link erstellen. Dafür wird eine Anfrage an das Backend geschickt, die den Link zurück gibt.
2.  Als Teilnehmer möchte ich durch den Link des Erstellers in die Webapp geleitet werden und dort zunächst Eventnamen und Eventbeschreibung sehen.
3.  Events erlauben ein Einbinden von Widgets.
### Datenbank
- Die Daten der Events müssen in einer Datenbank gespeichert werden. Damit die Benutzer ihre Events nach dem Einloggen sehen können, muss diese Information gespeichert werden.
- Die von den Widgets (Worterklärung s. #[Glossar](../Glossar)) benötigten Informationen sollen ebenfalls gespeichert werden.
### Login
- Als Benutzer will ich ein eigenes Konto haben, damit ich meine Events nach erneuten einloggen wieder alle sehen kann.
- Nur nach erfolgreichem Einloggen kann schreibend zugegriffen werden. Das bedeutet, ohne Anmeldung sind zwar die Informationen zu einem geteilten Event sichtbar, jedoch können keine Bearbeitungen durchgeführt werden.

### Widget-Anforderungen (Worterklärung s. #[Glossar](../Glossar))
Hier werden die _Widgets_ (vgl. #40) aufgelistet, die während der Entwicklungszeit der Website hinzugefügt werden. Widgets sind dabei Funktionalitäten, die zusätzlich zu der Grundfunktionalität (Events erstellen und Freunde einladen) bestehen. Die Reihenfolge, in der die Widgets aufgelistet sind, spiegelt auch die Reihenfolge der Umsetzung wieder. Nicht alle Widgets werden realisiert, dies ist eine Auflistung, was im Rahmen des Projekts möglich ist.

#### Einkaufsliste:  
Es soll eine Einkaufsliste hinzugefügt werden, bei der sich die Teilnehmer des Events eintragen können. 

#### Karte (Google Maps):  
Es wird ein Kartenausschnitt der Adresse des Eventortes dargestellt.

#### Abstimmung:
Hier können Teilnehmer Abstimmungen erstellen. Dies kann zum Beispiel zur Terminfindung verwendet werden. Jede Abstimmung enthält einen Titel, eine Frage und mehrere Antwortmöglichkeiten. Jeder Eventteilnehmer kann die Ergebnisse in (nahezu) Echtzeit einsehen und für jede Antwortmöglichkeit kann mehrfach ausgewählt werden (aber von jeder Person nur einmal).

#### Fahrgemeinschaft.
Teilnehmer sollen sich als Fahrer und Mitfahrer eintragen können und somit Fahrgemeinschaften bilden.
Ein Fahrer kann ein Auto erstellen und dabei die Anzahl der Sitzplätze angeben. Entsprechend viele Mitfahrer können sich in dieses Auto eintragen.

#### Ausgabenverteilung:
Teilnehmer können gezahlte Ausgaben hinzufügen, welche dann auf alle Teilnehmer verteilt werden können (ähnlich Splitwise).

#### Galerie (Google Drive):
In diesem Widget können alle Teilnehmer Bilder zum erlebten Event ohne Qualitätsverlust austauschen.

#### Wetter (OpenWeatherMap):
In diesem Widget werden die Wetterdaten für den Zeitraum und Ort des Events angezeigt. Die Wetterdaten werden von der OpenWeatherMap-API abgerufen.

#### Kommentarfunktion:
Die Teilnehmer können Kommentare in einem Chat austauschen. Die Kommentare sind einfache Textnachrichten.

#### Optionale Features
- Gruppen erstellen und einladen
- Dark Mode
- Sprache Englisch-Deutsch