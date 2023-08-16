# Estructura de División del Trabajo

<!---
```
@startwbs
!theme materia
*[#fbb4ae] ABC Jobs
**[#b3cde3] Gestión de Autenticación
***[#b3cde3] Registrar persona
**** Web
**** Móvil
***[#b3cde3] Registrar empresa Web
***[#b3cde3] Inicio y Cierre de Sesión
**** Web
**** Móvil
***[#b3cde3] Recuperar Contraseña
**** Web
**** Móvil
***[#b3cde3] Verificación en dos pasos móvil 
**[#ccebc5] Gestión de Proyectos
***[#ccebc5] Crear un proyecto por parte de una empresa
***[#ccebc5] Gestionar recursos de empresa
***[#ccebc5] Definir y almacenar perfiles requeridos para proyectos
***[#ccebc5] Registrar y gestionar la ficha de las personas de la empresa
**[#decbe4] Gestión de Candidatos
***[#decbe4] Buscar candidatos por criterio
***[#decbe4] Seleccionar candidato para integrar a un equipo empresarial 
***[#decbe4] Emparejar candidato con empresa
***[#decbe4] Evaluar desempeño de candidato
**[#fed9a6] Gestión de Entrevistas
***[#fed9a6] Consultar entrevistas programadas 
***[#fed9a6] Consultar resultado de entrevistas 
***[#fed9a6] Notificar sobre entrevistas 
***[#fed9a6] Programación de Entrevistas 
**[#ffffcc] Gestión de Pruebas
***[#ffffcc] Registrar resultado de prueba técnica de un candidato
***[#ffffcc] Crear pruebas automáticas en la nube
***[#ffffcc] Calificar prueba automáticamente
***[#ffffcc] Consultar resultados de pruebas técnicas y psicológicas
***[#ffffcc] Realizar prueba adaptativa
@endwbs
```
-->

![your-UML-diagram-name](http://www.plantuml.com/plantuml/png/ZLD1RjH04Bpd5OEuvPg0n2t94Y6GG16Hu81oQBTxDuFi6TCztYZyXYD7b2VuOvJjsEjPDe0FqSIkggwgwJspH9hk2Zjwbcwb5bTJ4lLqTFpb-ReeJabktFd5ohsBW1pZPN72fPpSk3TYoNSFmPNYpjia8Nacxjy0ji1zb8stfAIk4RKOe8p7VPPYFBpl7hQ-UeeZTQDYDC0poDlWsKTtxrPULALtSIqsZV-dFhUDzFgh6337fFlrFxu-YVhr5DC9iaTp3Hd-rWFS3HKnIy4lyegkDDuBfuWIbv2L2boqmJMFtrqJ5PAQXaXjeAa2yFQbOm1NaKNX0F33qDUozi4hggAg9fOmNiNQLs9WVsiHQioXv9h3DkSBWSfc7bsHGnktXD4ustJ1Dlo_C0wXKhYGqxoI5ONIbpGFcp0NhJ7KUVuyTCBg4vp677ijbJ33pf8mHl4XoQQtJ7s_oEcRE7bIJvNBbIvhiEHhfiCnJ8mzy9Qg5j1I3D-nFH777N68l9Ro5RtC8r-6fBBrbWYPbo3ieRLLWgJi8Frj845D9SvFuLM6GzaxoCWvuKDCm-ggirZetv1NZqFvW6at9iF3lB_VhHHJgWamhqtkiXcmBdK_ES3IkEXPUxF6z0iPAUQeJR7kVYJG31dwDGjj8NiKgeQi4st9gX4yWn_iqdOsRVPfMFx6FCUgUzXu_ZCindvV32sfIPJybexE99HtXVq6)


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

