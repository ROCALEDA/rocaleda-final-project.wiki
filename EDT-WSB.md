# Estructura de División del Trabajo

<!---
```
@startwbs
!theme materia
*[#fbb4ae] ABC Jobs
**[#b3cde3] Gestión de Autenticación
*** Task 1
*** Task 2
**[#ccebc5] Gestión de Proyectos
*** Task 3
**** Task 3.1
**** Task 3.2
*** Task 4
*** Task 5
**[#decbe4] Gestión de Candidatos
**[#fed9a6] Gestión de Entrevistas
**[#ffffcc] Gestión de Pruebas
@endwbs
```
-->

![your-UML-diagram-name](http://www.plantuml.com/plantuml/png/NP31IiKm44Ntxoj6t7KXlDTMSDTQH73bmfrqCPbSCKXJIAQAt-Kd-6EELGmngvF9kPSaGrPE-kRouKoViO0MLgJ0X-Rn_CcvZZ7JU3tHtMfAOqFNYaSxqosoXi-FI1uqRegeGLY-9wOrzC3vXOu5JtjO14xwEdoVrdU8hhd8hU4VNnohtQbeNS5-h_SGXwwkdpZwuFcdtzu4VyMNjN8JDU4rPELVnvR8_rjkS7O-87hxhIy0)


# Test Journey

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

