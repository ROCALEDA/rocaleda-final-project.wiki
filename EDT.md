## Estructura de División del Trabajo

```mermaid
journey
    title ABC Jobs
    section Sprint 1
      Make tea: 5: Roberto
      Go upstairs: 3: Camilo
      Do work: 1: Roberto, Camilo
    section Sprint 2
      Go downstairs: 5: Daniela
      Sit down: 3: Cristian
    section Sprint 3
      Go downstairs: 5: Roberto
      Sit down: 3: Camilo
```

# Test Diagrama de Flujo.

```mermaid
flowchart TD
    A[Christmas] -->|Get money| B(Go shopping)
    B --> C{Let me think}
    C -->|One| D[Laptop]
    C -->|Two| E[iPhone]
    C -->|Three| F[fa:fa-car Car]
```

# Test Diagrama de Secuencia

```mermaid
sequenceDiagram
    participant dotcom
    participant iframe
    participant viewscreen
    dotcom->>iframe: loads html w/ iframe url
    iframe->>viewscreen: request template
    viewscreen->>iframe: html & javascript
    iframe->>dotcom: iframe ready
    dotcom->>iframe: set mermaid data on iframe
    iframe->>iframe: render mermaid
```

# Test Diagrama de Clases

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
      +String beakColor
      +swim()
      +quack()
    }
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    class Zebra{
      +bool is_wild
      +run()
    }
```


# EDT/WSB

```
@startwbs
skinparam monochrome true
* Business Process Modelling WBS
** Launch the project
*** Complete Stakeholder Research
*** Initial Implementation Plan
** Design phase
*** Model of AsIs Processes Completed
**** Model of AsIs Processes Completed1
**** Model of AsIs Processes Completed2
*** Measure AsIs performance metrics
*** Identify Quick Wins
** Complete innovate phase
@endwbs
```

![your-UML-diagram-name](http://www.plantuml.com/plantuml/png/ZP2nJiDG34NtV8NdRF05fR1K0gdGeRDvkMrCykp8Ta3yFGr15MCdIzQHZ-_THBBdrtiqCOXEx5ofcbhftIeeVKRJqdOEKKJGtgqiyyKwZAFecOxRGzEszCopbfwo1qrk7oXvsRRqQ7KQaQ13ye3UnWvERmYmb_wNsAcay4Yx1QpGv1HJse-iozqdX9oLffu32x-QoKxq4BlhFuYhgMlQcx2x6xdxrGgEsR5I4_naNbaBg29TIgnHEcZAwPjUPoa37KMZ-T-1gDed9_xIRA3TfVWV)
