## Quick Facts

|                      |                                                                                 |
|----------------------|---------------------------------------------------------------------------------|
| **Verzeichnis**      | [`./frontend`](https://github.com/SE-TINF22B2/G4-Get2Gether/tree/main/frontend) |
| **Lokale URL**       | http://localhost:4200                                                           |
| **Sprache**          | TypeScript, HTML, SCSS                                                          |
| **Framework**        | Angular 17                                                                      |
| **Packetverwaltung** | npm                                                                             |
|                      |                                                                                 |

## Komponentenbibliothek
Als Komponentenbibliothek wird [Angular Material](https://material.angular.io/) verwendet. Um die neueste Version des [Material Design](https://material.io) nutzen zu können, wurde zum Zeitpunkt der Entwicklung das Zusatzpaket [`@angular/material-experimental`](https://github.com/angular/components/tree/main/src/material-experimental) benötigt.

## Frontend Struktur
Die Verzeichnisstruktur entspricht einer typischen Angular Anwendung (siehe [Angular Doku](https://angular.io/guide/file-structure)).

Vereinfachte Übersicht der Verzeichnisstruktur des Frontend:
```
frontend
└── src
    ├── app                            < Anwendungsverzeichnis
    |   ├── create-event               < Event-Erstellen-Dialog
    │   ├── dashboard                  < Dashboard Komponenten
    │   │   ├── dashboard-content
    │   │   ├── side-menu
    │   │   └── ...
    │   ├── eventpage                  < Event Komponenten
    │   │   ├── default-event-page
    │   │   ├── event-banner
    │   │   └── ...
    │   ├── login                      < Login-Seite
    │   ├── splashscreen               < Lade-Seite
    │   ├── widgets                    < Widget Komponenten
    │   │   ├── expense-split-widget
    │   │   ├── maps-widget
    │   │   └── ...
    │   ├── app.component.ts
    │   ├── app.module.ts
    │   ├── app-routing.ts             < Routing Konfiguration
    │   ├── is-authenticated.guard.ts  < AuthGuard
    │   └── ...
    ├── assets                         < Statische Assets (Bilder)
    ├── environment                    < Umgebungsvariablen
    ├── model                          < Model-Klassen
    ├── services                       < Service-Klassen
    └── styles                         < SCSS Styles
```

## Datenaustausch mit dem Backend
Das Frontend kommuniziert mit dem Backend über die REST-API. Die Aufrufe der API-Endpunkte sind in den jeweiligen Service-Klassen implementiert. Die einzelnen Komponenten können wiederrum die Service-Klassen nutzen, um Daten vom Backend abzurufen oder Änderungen an das Backend zu senden.

Das durch die API vorgegebene Schema der Nutzdaten wird im Frontend durch TypeScript Typen in den jeweiligen Model-Klassen definiert.
Als Beispiel soll der Datenfluss anhand des Use-Cases "Neues Event erstellen" gezeigt werden.

Der Dialog erstellt beim Speichern ein `CreateEventCommand` Objekt, welches im nächsten Schritt an die Elterncomponente weitergegeben wird. In der `ProfileMenuComponent` wird die Servie-Klasse aufgerufen, welche den Http-Aufruf an das Backend durchführt. Die Antwort wird bis zur `ProfileMenuComponent` wieder zurückgegeben, welche anhand dieser die neue Eventseite aufruft und dem User anzeigt.
```mermaid
sequenceDiagram
    actor Alice
    Alice->>CreateEventDialogComponent: Speichern-Button drücken
    CreateEventDialogComponent->>ProfileMenuComponent: closeDialog(CreateEventCommand)
    ProfileMenuComponent->>EventService: createEvent(CreateEventCommand)
    EventService-->>Backend: http(CreateEventCommand)
    box Gray Database
    participant Backend
    end
    Backend-->>EventService: response(Event)
    EventService->>ProfileMenuComponent: response(Event)
    ProfileMenuComponent->>Alice: Redirect zur Eventseite
```