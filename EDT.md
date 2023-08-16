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
