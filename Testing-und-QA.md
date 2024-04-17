Um eine hohe Softwarequalität zu sichern, bedarf es neben einer wartbaren Softwarearchitektur auch eine gute Teststrategie.

Es wird dabei zwischen automatisierte Tests und manuelle Tests unterschieden.

## Automatisierte Tests
Automatisierte Tests werden automatisch bei jedem Push ausgeführt und bieten eine sofortige Rückmeldung im Fall von Mängeln.
Da die automatisierten Tests die Basis der Qualitätssicherung darstellen, sollte eine hohe Testabdeckung vorhanden sein.

Unser Ziel ist die Abdeckung aller wichtigen Usecases und Funktionen durch automatisierte Tests.
Hauptmerkmal muss hier also auf die _Services_ gesetzt werden, da diese die Usecases implementieren und somit die meiste Logik enthalten.

> [!NOTE]  
> **Wichtig**: Es gilt **Qualität über Quantität**.

### ArchUnit Tests
Eine weitere wichtiger Aspekt in der Softwarequalitätssicherung ist die Einhaltung der Architekturvorgaben.

[ArchUnit](https://www.archunit.org/) ist ein Werkzeug, womit die Einhaltung von Architekturvorgaben getestet werden kann.
Zudem kann ArchUnit für weitere automatische Überprüfungen vielfältig eingesetzt werden, z.B. um Namenskonventionen zu erzwingen.

Ihr Rahmen dieses Projektes werden wir allerdings nicht das volle Potential von ArchUnit ausnutzen können.
Wenige kleinere Checks wurden in der [`ArchUnitTest`](https://github.com/SE-TINF22B2/G4-Get2Gether/blob/main/backend/src/test/java/com/dhbw/get2gether/backend/ArchUnitTest.java) Klasse implementiert.

## Manuelle Tests
Manuelles Testen umfasst die manuelle Funktionsüberprüfung einer Softwarekomponente.

Manuelle Tests können folgende Bereiche umfassen:
- Testen der UI auf Funktion, Styling und Layout
- Testen von Usecases im Backend, z.B. über Aufrufen der RestAPI _(hier kann die Swagger-UI nützlich sein)_

## Code QA
Fertig implementierter Code sollte durch eine zweite Person "abgenommen" werden (Vier-Augen-Prinzip).

Da wir [Trunk-based Development](https://trunkbaseddevelopment.com/) praktizieren, muss die [Commit Convention](https://github.com/SE-TINF22B2/G4-Get2Gether/wiki/Projekthandbuch#commit-convention) eingehalten werden, um eine Zuordnung zwischen Commits und zugehöriger Story gewährleisten zu können. Die zweite Person kann die im Rahmen einer Story vorgenommenen Code-Änderungen begutachten und im Falle eines Mangels den Autor kontaktieren.

Angesichts dem eher geringen Umfang des Projektes wird auf eine Code QA pro Story verzichtet und auf eine fortlaufende Trust-based QA mit einer finalen Abnahme zum Ende der Implementierungsphase gesetzt.