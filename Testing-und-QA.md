Um eine hohe Softwarequalität zu sichern, bedarf es neben einer wartbaren Softwarearchitektur auch eine gute Teststrategie.

Es wird dabei zwischen automatisierte Tests und manuelle Tests unterschieden.

## Automatisierte Tests
Automatisierte Tests werden automatisch bei jedem Push ausgeführt und bieten eine sofortige Rückmeldung im Fall von Mängeln.
Da die automatisierten Tests die Basis der Qualitätssicherung darstellen, sollte eine hohe Testabdeckung vorhanden sein.

Unser Ziel ist die Abdeckung aller wichtigen Use-Cases und Funktionen durch automatisierte Tests.
Hauptmerkmal muss hier also auf die _Services_ gesetzt werden, da diese die Use-Cases implementieren und somit die meiste Logik enthalten (siehe [Architektur](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Backend-Dokumentation#architektur)).

> [!NOTE]  
> **Wichtig**: Es gilt **Qualität über Quantität**.

### Erstellung von Tests
Die Tests werden im Backend mit JUnit erstellt, wobei für Assertions [AssertJ](https://assertj.github.io/doc/) verwendet wird, um eine bessere Lesbarkeit und einen höhere Funktionalität zu bekommen.

Um eine konsistente Struktur der Tests zu erhalten und zudem bei der Testerstellung als Orientierungshilfe zu dienen, sollten die Testmethoden nach folgenden Schema aufgebaut sein:
```java
@Test
void should<Was wird erwartet?>() {
    // given
    > Erstellung und Vorbereitung des Testszenarios
    > z.B. Erzeugen von Objekten, Initialisierung von Mocks, ...

    // when
    > die zu testende Methode wird aufgerufen

    // then
    > Ergebnis wird mittels Assertions ausgewertet
}
```

> [!IMPORTANT]  
> Eine Testmethode sollte jeweils nur **einen Aspekt testen**.

### ArchUnit Tests
Eine weitere wichtiger Aspekt in der Softwarequalitätssicherung ist die Einhaltung der Architekturvorgaben.

[ArchUnit](https://www.archunit.org/) ist ein Werkzeug, womit die Einhaltung von Architekturvorgaben getestet werden kann.
Zudem kann ArchUnit für weitere automatische Überprüfungen vielfältig eingesetzt werden, z.B. um Namenskonventionen zu erzwingen.

Ihr Rahmen dieses Projektes werden wir allerdings nicht das volle Potential von ArchUnit ausnutzen können.
Wenige kleinere Checks wurden in der [`ArchUnitTest`](https://github.com/SE-TINF22B2/G4-Get2Gether/blob/main/backend/src/test/java/com/dhbw/get2gether/backend/ArchUnitTest.java) Klasse implementiert, welche auf grobe Architekturverletzungen und Namenskonventionen überprüfen.

## Manuelle Tests
Manuelles Testen umfasst die manuelle Funktionsüberprüfung einer Softwarekomponente.

Manuelle Tests können folgende Bereiche umfassen:
- Testen der UI auf Funktion, Styling und Layout
- Testen von Use-Cases im Backend, z.B. über Aufrufen der RestAPI _(hier kann die Swagger-UI nützlich sein)_

## Code QA
Fertig implementierter Code sollte durch eine zweite Person "abgenommen" werden (Vier-Augen-Prinzip).

Da wir [Trunk-based Development](https://trunkbaseddevelopment.com/) praktizieren, muss die [Commit Convention](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Projekthandbuch#commit-convention) eingehalten werden, um eine Zuordnung zwischen Commits und zugehöriger Story gewährleisten zu können. Die zweite Person kann die im Rahmen einer Story vorgenommenen Code-Änderungen begutachten und im Falle eines Mangels den Autor kontaktieren oder den Mangel selber beheben.

Ist eine Story oder Task abgeschlossen, wird sie vom Status `In Progress` in den Status `Code-QA` gesetzt. Eine weitere Person kann nun die Code-Änderungen begutachten und anschließend die Story schließen, bzw. auf den Status `Done` setzen.

Neben den Code-QAs wird zudem, mit einer finalen Abnahme zum Ende der Implementierungsphase, die gesamte Anwendung auf Funktionalität überprüft.