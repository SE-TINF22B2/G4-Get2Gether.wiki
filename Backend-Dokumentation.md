## Dependencies
Das Backend basiert auf Java und nutzt das [Spring Boot](https://spring.io/projects/spring-boot) Framework.

Es werden folgende Komponenten des Spring Boot Frameworks genutzt:
- [Spring Web](https://docs.spring.io/spring-boot/docs/current/reference/html/web.html) (Webserver und Unterstützung für RESTful APIs)
- [Thymeleaf](https://www.thymeleaf.org/) (HTML Template Engine)
- [Spring Data MongoDB](https://spring.io/projects/spring-data-mongodb) (Unterstützung für MongoDB)
- [Spring Security](https://spring.io/projects/spring-security) (Authentifikation und Zugriffskontrolle)
- [Spring OAuth2 Client](https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html) (Integration von OAuth2 Providern, wie z.B. Google OAuth)

Zudem werden folgende Bibliotheken im Backend genutzt:
- [Mapstruct](https://mapstruct.org/) (Mapper für Java Objekte)
- [Lombok](https://projectlombok.org/) (Annotations für automatisierte Codegenerierung von Gettern/Settern/Builder und mehr)
- [springdoc-openapi](https://springdoc.org/) (Automatische Generierung von einer OpenAPI 3 Spezifikation und Bereitstellung mittels Swagger-UI)

Für die Tests werden folgende Frameworks und Bibliotheken genutzt:
- [JUnit 5](https://junit.org/junit5/) (Java Testframework)
- [AssertJ](https://assertj.github.io/doc/) (Fluent Assertion Bibliothek für Java)

## Package Struktur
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

