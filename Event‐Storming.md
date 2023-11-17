Im folgenden sind die Ergebnisse aus unserem Event Storming dokumentiert. Ziel dieses Termin war es ein umfassendes und gemeinsames Verständnis der Prozesse in unserem Projekt auszuformulieren und schriftlich zu dokumentieren. Damit sollen Missverständnisse vermieden und Wissen vermittelt werden. Zu Beginn empfiehlt es sich, wichtige Begriffe zum besseren Verständnis in Vorab nachzuschlagen. Diese sind unter #40 dokumentiert.

Wem der Begriff Event Stroming kein Begriff ist, kann sich unter diesem [Link](https://medium.com/@chatuev/big-picture-event-storming-7a1fe18ffabb) in das Thema einlesen.

## Sticker
![image](https://github.com/SE-TINF22B2/G4-Get2Gether/assets/111427942/a29733d6-6798-460c-bd87-0fe5d2e8423e)

Die Verwendung von verschiedenfarbigen Stickern verbessert die Übersichtlichkeit und gibt Metainformationen (z.B. "wer kann die Aktion ausführen") im Prozessfluss. Die klare Unterscheidung der Farben verbessert außerdem den Austausch innerhalb des Teams und trägt zur effizienten Arbeitsweise bei.

## Ergebnis
Im folgenden ist das Ergebnis der Prozesse der Get2Gether Anwendung dargestellt.  
![image](https://github.com/SE-TINF22B2/G4-Get2Gether/assets/111427942/e1be5606-841e-429b-85c8-3690d97375c7)

## Event-Storming der einzelnen Widgets
### Karte
![Event Stroming zu Widget Karte](https://github.com/SE-TINF22B2/G4-Get2Gether/assets/111427942/d9052841-4520-4f98-b150-ca05d937d932)


1. Ein Teilnehmer drückt den "Standort hinzufügen"-Button und kann in einem Eingabefeld nach einem Standort suchen. Er bekommt mehrere Standortvorschläge angezeigt, aus denen er einen Standort auswählen kann. Wurde ein Standort ausgewählt, so wird dieser in der Standortliste gespeichert und auf der Karte markiert.
2. Ein Teilnehmer drückt den "Standort löschen"-Button und der Standort wird nach Bestätigung des Löschvorgangs gelöscht. Ebenfalls wird die Markierung auf der Karte gelöscht.
3. Ein Gast oder Teilnehmer wählt einen Standort aus der Liste aus und die Markierung auf der Karte wird fokussiert.

### Fahrgemeinschaft
![Event Stroming zu Widget Fahrgemeinschaft](https://github.com/SE-TINF22B2/G4-Get2Gether/assets/111427942/4a043cad-99db-4194-bb05-f917763c0c8b)

1. Ein Teilnehmer drückt den "Fahrer registrieren" Button und kommt zu einer Maske, in der er eingeben soll, wie viele Sitzplätze das Fahrzeug hat. Sobald er die Eingabe bestätigt, wird sein Fahrzeug hinzugefügt. Ein Platz im Fahrzeug wird automatisch durch den Fahrer belegt
2. Der Fahrer eines Autos drückt neben der Ansicht seines Fahrzeug auf ein "entfernen" Icon. Anschließend öffnet sich eine Maske in dieser er noch einmal bestätigen muss, ob er sich wirklich als Fahrer austragen will. Bei Bestätigung wird sein Fahrzeug entfernt, bei Abbruch passiert nichts
3. Ein Teilnehmer klickt klickt auf ein Icon um sich einem Fahrzeug zuzuteilen. Er wird anschließend automatisch hinzugefügt. Dieses Icon wird nicht angezeigt, wenn kein Platz mehr im Fahrzeug frei ist.
4. Ein Mitfahrer drückt auf ein Icon neben seinem Eintrag in einem Fahrzeug um sich auszutragen. Anschließend erscheint eine Bestätigungsmaske in dieser er nochmal gefragt wird ob er das Fahrzeug verlassen will. Bei Bestätigung wird er entfernt, bei Abbruch passiert nichts. 

### Einkaufsliste
![Event Stroming zu Widget Einkaufsliste](https://github.com/SE-TINF22B2/G4-Get2Gether/assets/111427942/4290f776-c40f-4a12-bebf-6b30e4117acd)

1. Ein Teilnehmer drückt den "Hinzufügen"-Button und kommt zu einer Maske zum Erstellen eines _Einkaufsauftrag_. Innerhalb der Maske kann eine Beschreibung und eine Menge in Eingabefeldern hinzugefügt werden.
    * a. Sind alle Felder ausgefüllt, lassen sich diese über einen "Speichern"-Button nach einer Sicherheitsabfrage speichern. Darauf wird ein neuer Einkaufsauftag angelegt und der Teilnehmer wird auf die aktuelle Widgetansicht geführt.
    * b. Solange nicht der "Speichern"-Button gedrückt wurde, kann jederzeit der "Abbrechen"-Button in der Maske betätigt werden und man gelangt zur aktuellen Widgetansicht zurück.
2. Ein Teilnehnmer drückt den "Bearbeiten"-Button und gelangt in die Maske zum bearbeiten des Einkaufauftrags. Die Beschreibung sowie die Menge können in den Inputfeldern angepasst werden. 
    * a. Die Änderungen werden über den "Speichern"-Button gespeichert und der Teilnehmer wird auf die aktuelle Widgetansicht geführt.
    * b. Der Bearbeitungsvorgang kann jederzeit abgebrocchen werden über den "Abbrechen"-Button, dabei werden alle aktuellen Änderungen verworfen und der Teilnehmer wird auf die aktuelle Widgetansicht geführt.
3. Ein Teilnehmer drückt den "Löschen"-Button und der _Einkaufsauftrag_ wird nach Bestätigung des Löschvorgangs gelöscht und aus der aktuell angezeigten Liste entfernt.
### Ausgabenverteilung
![Event Stroming zu Widget Ausgabenverteilung](https://github.com/SE-TINF22B2/G4-Get2Gether/assets/111427942/788fa34f-61b4-4e86-8db8-7aa51e1d2a0c)
1. Ein Teilnehmer drückt den "Hinzufügen"-Button und kommt zu einer Maske zum Erstellen eines _Ausgabeneintrags_. Innerhalb der Maske kann eine Beschreibung, ein Betrag und ein Verteilungsschlüssel in Eingabefeldern hinzugefügt werden.
    * a. Sind alle Felder ausgefüllt, lassen sich diese über einen "Speichern"-Button nach einer Sicherheitsabfrage speichern. Darauf wird ein neuer Ausgabeneintrag angelegt und der Teilnehmer wird auf die aktuelle Widgetansicht geführt.
    * b. Solange nicht der "Speichern"-Button gedrückt wurde, kann jederzeit der "Abbrechen"-Button in der Maske betätigt werden und man gelangt zur aktuellen Widgetansicht zurück.
2. Ein Teilnehmer drückt den "Löschen"-Button und der _Ausgabeneintrag_ wird nach Bestätigung des Löschvorgangs gelöscht und aus der aktuell angezeigten Liste entfernt.

## Link
[FigmaJAm - Get2Gether](https://www.figma.com/file/Mvd64Tj4VSbDclPERpq7Ly/Big-Picture-Event-Stroming?type=whiteboard&node-id=0%3A1&t=T1dFdS1lvLqpRuO5-1)