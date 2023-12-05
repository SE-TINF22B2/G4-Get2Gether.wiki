# Einführung
(Hier steht die reine Fachlichkeit - Wie entsteht ein _Event_ (vgl. [Glossar](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Glossar)):  
Ein Ausflug mit der Freundesgruppe, wird meist über Chat organisiert und geplant, jedoch bietet ein Chat nicht alle zur Planung  des Events benötigten Funktionalitäten wie zum Beispiel:
* Übersicht über die wichtigen Informationen zum Event, z.B. Ort, Zeit und Beschreibung
* Erstellung einer Einkaufsliste -> Was wird noch für ein Event benötigt/muss gekauft werden?
* Fahrgemeinschaften zum Eventort planen (wenn nötig)
* Übersicht über Ausgaben, die vor oder während einem Event anfallen und aufgeteilt werden sollen.
* Teilen von Bildern untereinander, die während dem Event entstanden sind.

All diese Informationen und Funktionalitäten sollen durch eine Web-basierte Anwendung unterstützt werden, die im Folgenden näher spezifiziert werden. Die zusätzlichen Funktionalitäten wie Einkaufsliste werden als Widgets dargestellt. Dabei handelt es sich im Allgemeinen bei _[Widgets](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Glossar)_ um Funktionalitäten, die zusätzlich zu der Grundfunktionalität (Events erstellen und Freunde einladen) bestehen.

# Anforderungen aus Anwendersicht
(Hier wird angegeben welcher Teil der fachlichen Ebene durch die Webapp umgesetzt werden soll)
### Hauptziel und Zweck
- Es soll eine Website umgesetzt werden, in der Events erstellt und gespeichert werden können. Der Ersteller gibt alle Informationen zu dem Event (z.B. Beschreibung, Datum und Uhrzeit) ein und kann anschließend Freunde einladen. Durch die Website können alle Teilnehmer das Event einsehen und können sich zum Beispiel mit dem Widget _[Einkaufsliste](#einkaufsliste)_ aktiv einbringen.
- Die Website umfasst eine Startseite, in der Events angezeigt, bearbeitet und erstellt werden können. Es besteht die Möglichkeit sich mit seinem Google Account einzuloggen. 
Außerdem sollen sukzessive neue Widgets hinzugefügt werden können.

### Event
- Als Ersteller kann ich die Ideen, die ich für ein Event habe in die Website eingeben, also ein Event in der Website erstellen. Ich kann alle Daten und Fakten zu dem Event hinterlegen und so mein Event organisieren. Das Event kann jederzeit bearbeitet werden.
- Das Event lässt sich durch Widgets erweitern. Aus den möglichen Widgets kann das Benötigte ausgewählt werden und anschließend nach Bedarf genutzt werden.
- Als Ersteller kann ich nach dem Erstellen eines Events den Link zum Event kopieren und an meine Freunde weitergeben.
- Als Teilnehmer möchte ich durch den Link des Erstellers in die Webapp geleitet werden und dort das Event sehen.

### Login
- Als Benutzer will ich ein eigenes Konto haben, damit ich meine Events nach erneuten einloggen wieder alle sehen kann.
- Als Benutzer will ich mich mit meinem Google-Konto anmelden können um nicht ein extra Konto mit E-Mail und Passwort anlegen zu müssen.
- Nur nach erfolgreichem Einloggen kann das Event nicht nur gesehen, sondern auch bearbeitet werden. Das bedeutet, ohne Anmeldung sind zwar die Informationen zu einem geteilten Event sichtbar, jedoch können keine Bearbeitungen durchgeführt werden.

### Widget-Anforderungen
Hier werden die _[Widgets](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Glossar)_ aufgelistet, die während der Entwicklungszeit der Website hinzugefügt werden. Widgets sind dabei Funktionalitäten, die zusätzlich zu der Grundfunktionalität (Events erstellen und Freunde einladen) bestehen. Die Reihenfolge, in der die Widgets aufgelistet sind, spiegelt auch die Reihenfolge der Umsetzung wider. Nicht alle Widgets werden realisiert, dies ist eine Auflistung, was im Rahmen des Projekts möglich ist.

* Einkaufsliste
  > Es soll eine Einkaufsliste hinzugefügt werden, bei der sich die Teilnehmer des Events eintragen können. Man kann angeben welche Artikel mit welcher Stückzahl gekauft werden müssen. Als Käufer kann man sich dann eintragen. Somit sieht jeder Teilnehmer, dass ein Artikel bereits gekauft wurde.
* Karte (Google Maps)
  > Es wird ein Kartenausschnitt mit verschiedenen Standorten angezeigt. Ein Beispielstand wäre der Eventstandort. Benutzer können aber auch eigene Standorte hinzufügen, welche zum Beispiel für das Bilden einer Fahrgemeinschaft genutzt werden können.
* Fahrgemeinschaft
  > Teilnehmer sollen sich als Fahrer und Mitfahrer eintragen können und somit Fahrgemeinschaften bilden.
Ein Fahrer kann ein Auto erstellen und dabei die Anzahl der Sitzplätze angeben. Entsprechend viele Mitfahrer können sich in dieses Auto eintragen. In Kombination mit der Karte kann der Fahrer ansehen, wo er die Teilnehmer abholen muss.
* Ausgabenverteilung
  > Teilnehmer können gezahlte Ausgaben als Ausgabeneintrag hinzufügen. Alle Ausgaben können auf ausgewählte oder alle Teilnehmer verteilt werden. Diese Information wird in dem jeweiligen Ausgabeneintrag hinterlegt. Jeder Teilnehmer kann sehen, wem er Geld schuldet und von wem er noch Geld erhält.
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

### Detailliertere Beschreibung der Anforderungen
Falls eine detailliertere Beschreibung der Anforderungen benötigt wird, können Sie diese in der Unterseite [Event-Storming](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Event‐Storming) einsehen. Hier sind die einzelnen Funktionalitäten in Diagrammen und auch in Textform genauer beschrieben.

***
   ➡️ Nächstes Kapitel: [Nicht funktionale Anforderungen](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Nicht-funktionale-Anforderungen)