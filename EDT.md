# EDT/WSB

<!---
```
@startwbs
<style>
wbsDiagram {
  .green {
      BackgroundColor green
      FontColor white
      Bold strong
  }
}
</style>
!theme materia
* ABC Jobs <<green>>
**[#ADD1B2] Gestión de Autenticación
*** Task 1
*** Task 2
**[#E3664A] Gestión de Proyectos
*** Task 3
**** Task 3.1
**** Task 3.2
*** Task 4
*** Task 5
**[#A9DCDF] Gestión de Candidatos
**[#B4A7E5] Gestión de Entrevistas
**[#EB937F] Gestión de Pruebas
@endwbs
```
-->

![your-UML-diagram-name](http://www.plantuml.com/plantuml/png/NP5DQiCm48NtEiMKxhn8IU8a18o9V-n2LrrqLxeOMuCZOaiWZHj2oQbwX5wiYfrYNAsUvdtlQK07nsZvN3aHERwq50klSuMDnGw-1C2YiKHwaBUJOdrghEcrp4nhB0pktIkDvd5wFYgcluHf9JYsHZT-SXLN4JtTdthW8tK47J9PXIA09CtWnLGEecWeZcCH1E-FIPulqzK7F9DZzVEjGH8aFPDcLMDzctWiW3Tq9rXESZM4Y_Ls6oRpyAir5whPk0bUYs3IY-NijfgmS9ARSRTzdkNbl3v3BPN4eTyZQPZiYiqSAJHR-bIESMIATB_UbV-txAdo_e6qzB_o2m00)


## Test Journey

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

