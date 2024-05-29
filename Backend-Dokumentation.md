## Quick Facts
|                 |                                                                               |
|-----------------|-------------------------------------------------------------------------------|
| **Verzeichnis** | [`./backend`](https://github.com/SE-TINF22B2/G4-Get2Gether/tree/main/backend) |
| **Lokale URL**  | http://localhost:8080                                                         |
| **Swagger-UI**  | http://localhost:8080/swagger-ui/index.html                                   |
| **Sprache**     | Java 17                                                                       |
| **Framework**   | Spring Boot 3                                                                 |
| **Build Tool**  | Gradle                                                                        |
| **Architektur** | Hexagonale Architektur                                                        |
|                 |                                                                               |

## Dependencies
Das Backend basiert auf Java und nutzt das [Spring Boot](https://spring.io/projects/spring-boot) Framework.

Es werden folgende Komponenten des Spring Boot Frameworks genutzt:
- [Spring Web](https://docs.spring.io/spring-boot/docs/current/reference/html/web.html) (Webserver und Unterstützung für RESTful APIs)
- [Thymeleaf](https://www.thymeleaf.org/) (HTML Template Engine)
- [Spring Data MongoDB](https://spring.io/projects/spring-data-mongodb) (Unterstützung für MongoDB)
- [Spring Security](https://spring.io/projects/spring-security) (Authentifikation und Zugriffskontrolle)
- [Spring OAuth2 Client](https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html) (Integration von OAuth2 Providern, wie z.B. Google OAuth)

Zudem werden folgende Bibliotheken genutzt:
- [Mapstruct](https://mapstruct.org/) (Mapper für Java Objekte)
- [Lombok](https://projectlombok.org/) (Annotations für automatisierte Codegenerierung von Gettern/Settern/Builder und mehr)
- [springdoc-openapi](https://springdoc.org/) (Automatische Generierung von einer OpenAPI 3 Spezifikation und Bereitstellung mittels Swagger-UI)

Für die Tests werden folgende Frameworks und Bibliotheken genutzt:
- [JUnit 5](https://junit.org/junit5/) (Java Testframework)
- [AssertJ](https://assertj.github.io/doc/) (Fluent Assertion Bibliothek für Java)
- [Mockito](https://site.mockito.org/) (Erstellen von Mock-Objekten)
- [ArchUnit](https://www.archunit.org/) (Unit-Tests zur Architekturüberprüfung)

## Backend Struktur
Als Build-Tool wird im Backend [Gradle](https://gradle.org/) genutzt. Daher entspricht die Ordnerstruktur einem typischen Gradle-Projekt.

Vereinfachte Übersicht der Verzeichnisstruktur des Backends:
```
backend
└── src
    ├── main
    │   ├── java
    │   │   └── com.dhbw.get2gether.backend
    │   │       ├── authentication
    │   │       │   └── > Custom Authentication Logik für Guests
    │   │       ├── event
    │   │       │   ├── adapter
    │   │       │   │   ├── in
    │   │       │   │   └── out
    │   │       │   ├── application
    │   │       │   │   ├── mapper
    │   │       │   │   │   └── EventMapper.java
    │   │       │   │   └── EventService.java
    │   │       │   └── model
    │   │       │       ├── Event.java
    │   │       │       ├── EventCreateCommand.java
    │   │       │       ├── EventDetailDto.java
    │   │       │       └── > weitere Model-Klassen...
    │   │       ├── user
    │   │       │   ├── adapter
    │   │       │   │   └── ...
    │   │       │   ├── application
    │   │       │   │   └── ...
    │   │       │   └── model
    │   │       │       └── ...
    │   │       └── widget
    │   │           └── ...
    │   └── resources
    │       └── > Statische Assets (CSS, Bilder) und HTML Templates
    └── test
        └── java
            └── com.dhbw.get2gether.backend
                └── > Testklassen
```

Die Packages sind nach Features unterteilt (User, Event, Widget), die jeweils den selben Aufbau haben. Im `resources` Ordner befinden sich die HTML Templates und Assets für die Landingpage und Fehlerseiten.

Die Packages der einzelnen Features sind entsprechend der genutzten Hexagonalen Architektur in `adapter`, `application` und `model` unterteilt.
Im Abschnitt [Architektur](#architektur) wird nochmal gesondert auf die Architektur eingegangen.

Packagestruktur am Beispiel vom Event Feature:
```
event
├── adapter
│   ├── in                          < eingehende Adapter
│   │   └── EventController.java    < REST Controller
│   └── out                         < ausgehende Adapter
│       └── EventRepository.java    < MongoDB Adapter
├── application                     < Use-Case Ebene
│   ├── mapper                      < Mapper für Model-Klassen
│   │   └── EventMapper.java
│   └── EventService.java
└── model                           < Domain-Klassen (Entities, DTOs, etc.)
    ├── Event.java
    ├── EventCreateCommand.java
    ├── EventDetailDto.java
    └── > weitere Model-Klassen...
```

## Architektur
Die Architektur des Backends orientiert sich an der **Hexagonalen Architektur** (auch unter _Ports and Adapters_ bekannt). Der Grundgedanke der Hexagonalen Architektur ist die Trennung der Domain von anderen Abhängigkeiten. Domain-Klassen sollen nur von anderen Domain-Klassen abhängen und keine Beziehung zu externen Abhängigkeiten besitzen, wie z.B. Webcontroller und der Persistent. Dadurch kann die Domain-Logik leicht erweitert und getestet werden. Zudem können externe Systeme, wie z.B. die Datenbank, durch ein anderes ersetzt werden, ohne dass die Anwendungslogik angepasst werden muss.

Wie in der untenstehender Abbildung zu sehen, zeigen alle Abhängigkeiten nur nach innen, also zu den Domain-Entities und der Domain-Logik. Zwischen externen Adaptern und der Domain stehen die Use-Cases, welche somit als Vermittler zwischen eingehenden/ausgehenden Adaptern und der Domain fungieren. In unserem Projekt werden die Use-Cases in Form von Service-Klassen implementiert.

![Hexagonale Architektur](https://github.com/SE-TINF22B2/G4-Get2Gether/assets/29163322/4be9d30c-2351-45b0-bd5e-9e738fded1ae)

## Datenfluss eines API-Aufrufs
Als Beispiel soll der Datenfluss anhand des Use-Cases "Daten eines Events aufrufen" gezeigt werden.

Der API-Aufruf wird vom jeweiligen Controller entgegengenommen - hier `EventController`. Dieser ruft den `EventService` auf und übergibt eventuelle Daten. Der `EventService` lädt das Event aus der Datenbank mittels dem `EventRepository` und wandelt dies mittels dem `EventMapper` in ein für die API passendes Model `EventDto` um. Der `EventController` erhält das `EventDto` und schickt dies als Antwort des API-Anrufs zurück.

```mermaid
sequenceDiagram
    actor Alice
    Alice-->>+EventController: /event/1234
    EventController->>+EventService: getEvent(Alice, 1234)
    participant EventMapper
    EventService->>+EventRepository: getById(1234)
    box Gray Database
    participant MongoDB
    end
    EventRepository-->>+MongoDB: query(1234)
    MongoDB-->>-EventRepository: Event(id=1234)
    EventRepository->>-EventService: Event(id=1234)
    EventService->>+EventMapper: mapToDto(Event(id=1234))
    EventMapper->>-EventService: EventDto(id=1234)
    EventService->>-EventController: EventDto(id=1234)
    EventController-->>-Alice: EventDto(id=1234)
```

## Security: Authentication und Authorization
Für die Authentication und Zugriffskontrolle wird Spring Security genutzt. Die Authentication mittels OAuth2 wird dabei vom Spring OAuth2 Client übermommen. Die eigene Authentication-Logik für Gäste ist im [`authentication`](https://github.com/SE-TINF22B2/G4-Get2Gether/tree/main/backend/src/main/java/com/dhbw/get2gether/backend/authentication) Package zu finden.

In der [`SecurityConfig`](https://github.com/SE-TINF22B2/G4-Get2Gether/blob/main/backend/src/main/java/com/dhbw/get2gether/backend/SecurityConfig.java) Klasse wird die Zugriffskontrolle auf URL-Ebene konfiguriert (Stichwort: **SecurityFilterChain**).
Die Zugriffskontrolle einzelner Nutzer auf bestimmte Resourcen wird in den jeweiligen Service-Klassen umgesetzt.

In den Services wird die Zugriffskontrolle auf Methoden-Ebene durch die Spring Security Annotations `@PreAuthorize` und `@PostAuthorize` umgesetzt.  
Mit der `@PreAuthorize` Annotation kann geprüft werden, ob der Nutzer im aktuellen SecurityContext Zugriff auf eine Methode hat, bevor diese ausgeführt wird.  
Mit der `@PreAuthorize` Annotation wird zuerst die Methode ausgeführt und dann geprüft, ob der Benutzer Zugriff auf die Methode hat. Dies hat den Vorteil, dass auf den Rückgabewert der Methode zugegriffen werden kann und somit überprüft werden kann, ob der Benutzer berechtigt ist, auf die jeweilige Ressource zuzugreifen.

Die Zugriffsüberprüfung wird in den beiden Annotations `@PreAuthorize` und `@PostAuthorize` mittels dr [Spring Expression Language](https://docs.spring.io/spring-framework/reference/core/expressions.html) (_SpEL_) definiert. Mit _SpEL_ kann zum Beispiel die Benutzerrolle ganz einfach überprüft werden. Es lassen sich aber auch komplexere Bedingungen erstellen:
```java
@PreAuthorize("hasRole('USER')")
public Event createEvent(AuthenticatedPrincipal principal, EventCreateCommand eventCreateCommand) {
    // ...
}

// Info: userAuthorizationService.isAuthorized() prüft, ob der Principal zu den angefragten User-Objekt gehört
@PostAuthorize("@userAuthorizationService.isAuthorized(principal, returnObject) OR hasRole('ADMIN')")
public User getUserById(String id) {
    return userRepository.getById(id);
}
```