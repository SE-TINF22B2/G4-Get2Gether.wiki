## Quick Facts
|                 |                                                                               |
|-----------------|-------------------------------------------------------------------------------|
| **Verzeichnis** | [`./backend`](https://github.com/SE-TINF22B2/G4-Get2Gether/tree/main/backend) |
| **Lokale URL**  | http://localhost:8080                                                         |
| **Sprache**     | Java                                                                          |
| **Framework**   | Spring Boot                                                                   |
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
- [ArchUnit](https://www.archunit.org/) (Unit-Tests zur Architekturüberprüfung)

## Backend Struktur
Als Build-Tool nutzt das Backend [Gradle](https://gradle.org/). Demnach entspricht die Ordnerstuktur eines typischen Gradle Projekts.

Überblick über die Ordnerstruktur des Backends:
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

Die Packages sind nach Features unterteilt (User, Event, Widget), die jeweils den selben Aufbau haben.

Packagestruktur am Beispiel vom Event Feature:
```
event
├── adapter
│   ├── in (eingehende Adapter)
│   │   └── EventController.java
│   └── out (ausgehende Adapter)
│       └── EventRepository.java
├── application
│   ├── mapper
│   │   └── EventMapper.java
│   └── EventService.java
└── model
    ├── Event.java
    ├── EventCreateCommand.java
    ├── EventDetailDto.java
    └── > weitere Model-Klassen...
```

## Architektur
Die Architektur des Backends orientiert sich an der **Hexagonalen Architektur** (auch unter _Ports and Adapters_ bekannt). Die Grundgedanke der Hexagonalen Architektur ist die Trennung zwischen Domain und externen Abhängigkeiten. Domain-Klassen sollen nur von anderen Domain-Klassen abhängen und keine Beziehung zu externen Abhängigkeiten besitzen, wie z.B. Webcontroller und der Persistent.

Wie in untenstehender Abbildung zu sehen, zeigen alle Abhängigkeiten nur nach innen, also zu den Domain-Entities und der Domain-Logik. Zwischen externen Adaptern und der Domain stehen die Use-Cases. In unserem Projekt werden die Use-Cases durch die jeweiligen Services implementiert.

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