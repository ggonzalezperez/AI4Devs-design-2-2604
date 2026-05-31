# LTI — Applicant Tracking System del Futuro

> Documento de diseño y arquitectura — versión 1.0  
> Autor: GGP | Fecha: 24/05/2026

---

## Índice

1. [Descripción del Software LTI](#1-descripción-del-software-lti)
2. [Casos de Uso Principales](#2-casos-de-uso-principales)
3. [Modelo de Datos](#3-modelo-de-datos)
4. [Diseño del Sistema a Alto Nivel](#4-diseño-del-sistema-a-alto-nivel)
5. [Diagrama C4: AI Screening Service](#5-diagrama-c4-ai-screening-service)

---

## 1. Descripción del Software LTI

### ¿Qué es LTI?

**LTI (Leading Talent Intelligence)** es una plataforma ATS (Applicant Tracking System) de nueva generación diseñada para transformar los procesos de reclutamiento y selección de personal. A diferencia de los ATS tradicionales, que actúan principalmente como bases de datos pasivas de candidatos, LTI es un **co-piloto inteligente** para los equipos de Recursos Humanos: automatiza las tareas repetitivas, elimina sesgos inconscientes del proceso de selección y facilita la colaboración en tiempo real entre recruiters y hiring managers.

LTI nace para resolver el problema más costoso del reclutamiento moderno: el tiempo. El **time-to-hire** medio en empresas tech es de 45 días, un 60% del cual se pierde en tareas manuales (lectura de CVs, coordinación de agendas, envío de emails). LTI reduce este tiempo hasta en un 70% mediante automatizaciones inteligentes y asistencia de IA en cada etapa del funnel de selección.

### Valor Añadido y Ventajas Competitivas

| Ventaja | LTI | Competidores (Greenhouse, Lever, Workday) |
|---|---|---|
| **IA nativa para cribado** | Motor ML propio, sin sesgos, explicable | Filtros básicos por palabras clave |
| **Colaboración en tiempo real** | Workspace compartido, comentarios en vivo | Flujos de aprobación asíncronos |
| **Automatización no-code** | Flujos configurables con editor visual | Requiere integración técnica o scripts |
| **Analytics predictivo** | Predice time-to-hire y calidad de contratación | Reportes históricos básicos |
| **Experiencia del candidato** | Portal personalizado con seguimiento en tiempo real | Emails genéricos de estado |
| **Detección de sesgos** | Auditoría automática de lenguaje e igualdad | No disponible nativamente |

### Funcionalidades Principales

1. **Publicación multicanal** — Distribuye ofertas simultáneamente en LinkedIn, Indeed, Infojobs y más de 200 job boards con un solo clic
2. **CV Parsing con IA** — Extrae automáticamente skills, experiencia, formación y competencias de cualquier formato de CV
3. **Scoring y cribado inteligente** — Puntúa candidatos de 0 a 100 según su idoneidad para cada puesto, con explicación en lenguaje natural
4. **Pipeline visual configurable** — Tablero Kanban de candidatos con etapas personalizables y automatización de avance por SLA
5. **Colaboración en tiempo real** — Comentarios, etiquetas y evaluaciones compartidas entre recruiters y managers con notificaciones instantáneas
6. **Programación automática de entrevistas** — Sincronización con Google Calendar y Outlook, propuesta de slots y confirmación automatizada
7. **Tests y evaluaciones online** — Biblioteca de pruebas técnicas y de competencias integrada en el pipeline
8. **Comunicación automatizada** — Emails y mensajes personalizados activados por eventos (aplicación recibida, avance de etapa, rechazo)
9. **Analytics e informes** — Dashboards con métricas clave: time-to-hire, funnel de conversión, diversidad, fuentes más efectivas
10. **Portal del candidato** — Interfaz donde los candidatos siguen el estado de su candidatura en tiempo real

### Lean Canvas

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <tr>
    <td rowspan="2" width="20%" valign="top">
      <strong>PROBLEMA</strong><br><br>
      • Los recruiters dedican +60% del tiempo a tareas manuales (leer CVs, coordinar agendas)<br>
      • Procesos fragmentados entre múltiples herramientas (email, Excel, LinkedIn)<br>
      • Sesgos inconscientes en la selección reducen diversidad<br>
      • Mala experiencia para el candidato: sin feedback, sin visibilidad
    </td>
    <td width="20%" valign="top">
      <strong>SOLUCIÓN</strong><br><br>
      • Motor de IA para cribado automático y sin sesgos<br>
      • Plataforma unificada con todos los flujos de reclutamiento<br>
      • Automatización no-code de tareas repetitivas<br>
      • Portal del candidato con seguimiento en tiempo real
    </td>
    <td rowspan="2" width="20%" valign="top">
      <strong>PROPUESTA DE VALOR ÚNICA</strong><br><br>
      <em>"Contrata a los mejores candidatos el doble de rápido y sin sesgos, con el ATS que piensa contigo."</em><br><br>
      Reducción del 70% en time-to-hire · IA explicable · Colaboración nativa en tiempo real
    </td>
    <td width="20%" valign="top">
      <strong>VENTAJA ESPECIAL</strong><br><br>
      • Motor de IA propietario entrenado con datos de millones de contrataciones<br>
      • Algoritmo de detección de sesgos patentado<br>
      • Red de datos anónimos que mejora con cada contratación
    </td>
    <td rowspan="2" width="20%" valign="top">
      <strong>SEGMENTOS DE CLIENTES</strong><br><br>
      <strong>Early adopters:</strong><br>
      Startups tech en fase de crecimiento (50-200 empleados)<br><br>
      <strong>Mercado principal:</strong><br>
      Scale-ups y empresas medianas (200-2000 empleados) con alto volumen de contratación<br><br>
      <strong>Enterprise:</strong><br>
      Grandes corporaciones con equipos de RRHH de +10 personas
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>MÉTRICAS CLAVE</strong><br><br>
      • Time-to-hire (días)<br>
      • Tasa de conversión por etapa del pipeline<br>
      • Score de calidad de contratación (90 días)<br>
      • NPS de candidatos<br>
      • Reducción de horas de RRHH por contratación
    </td>
    <td valign="top">
      <strong>CANALES</strong><br><br>
      • Product Hunt y communities de RRHH<br>
      • LinkedIn Ads dirigidos a HR Managers<br>
      • Partnerships con consultoras de RRHH<br>
      • SEO/Content: blog de mejores prácticas<br>
      • Programa de referidos para usuarios
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong>ESTRUCTURA DE COSTES</strong><br><br>
      • Infraestructura cloud (AWS): ~30% de ingresos<br>
      • Equipo de producto, IA e ingeniería: ~40%<br>
      • Ventas, marketing y CS: ~20%<br>
      • I+D del motor de IA: ~10%
    </td>
    <td colspan="3" valign="top">
      <strong>FUENTES DE INGRESOS</strong><br><br>
      • <strong>SaaS mensual/anual</strong> por usuario activo: desde 79€/mes (Starter) hasta 299€/mes (Pro)<br>
      • <strong>Plan Enterprise</strong> con precio negociado: contrato anual + SLA personalizado<br>
      • <strong>Add-ons de IA</strong>: módulo de analytics predictivo, módulo de diversidad e inclusión<br>
      • <strong>Marketplace de integraciones</strong>: comisión del 15% sobre apps de terceros
    </td>
  </tr>
</table>

---

## 2. Casos de Uso Principales

### Caso de Uso 1: Publicación y Gestión de Ofertas de Trabajo

**Descripción**

El HR Manager o Recruiter crea una oferta de trabajo dentro de LTI, define los requisitos del puesto y configura el pipeline de selección. Una vez aprobada internamente, el sistema la publica de forma simultánea en los job boards configurados. A partir de ese momento, el recruiter gestiona las candidaturas recibidas desde un panel centralizado, pudiendo filtrar, priorizar y mover candidatos por las etapas del pipeline.

**Actores:**
- HR Manager — aprueba ofertas y define criterios de selección
- Recruiter — crea la oferta, gestiona candidaturas y opera el pipeline
- Job Boards externos — reciben la publicación (LinkedIn, Indeed, Infojobs...)

**Diagrama:**

```mermaid
flowchart LR
    subgraph LTI["Sistema LTI ATS"]
        UC1("Crear oferta\nde trabajo")
        UC2("Definir requisitos\ny criterios IA")
        UC3("Configurar pipeline\nde selección")
        UC4("Aprobar oferta")
        UC5("Publicar en\njob boards")
        UC6("Gestionar\ncandidaturas")
        UC7("Mover candidato\npor etapas")
    end

    HM["👤 HR Manager"]
    REC["👤 Recruiter"]
    JB["🌐 Job Boards\nLinkedIn · Indeed · Infojobs"]

    HM -->|inicia| UC1
    REC -->|inicia| UC1
    UC1 -->|incluye| UC2
    UC1 -->|incluye| UC3
    HM -->|aprueba| UC4
    UC4 -->|desencadena| UC5
    UC5 -->|publica en| JB
    REC -->|opera| UC6
    UC6 -->|incluye| UC7
```

---

### Caso de Uso 2: Cribado Automático de Candidatos con IA

**Descripción**

Cuando un candidato envía su solicitud, el motor de IA de LTI procesa automáticamente el CV: extrae entidades relevantes (skills, años de experiencia, formación), las compara con los requisitos del puesto y genera un score de idoneidad de 0 a 100 acompañado de una explicación en lenguaje natural. El sistema también ejecuta un análisis de sesgos para garantizar una evaluación equitativa. El recruiter recibe la lista de candidatos ya priorizada y puede revisar, aprobar o rechazar candidatos con un solo clic.

**Actores:**
- Candidato — envía su solicitud con CV adjunto
- Motor IA — procesa el CV y genera el scoring
- Recruiter — revisa la lista priorizada y toma decisiones

**Diagrama:**

```mermaid
flowchart LR
    subgraph LTI["Sistema LTI ATS"]
        UC1("Recibir\nsolicitud y CV")
        UC2("Parsear CV y\nextraer entidades")
        UC3("Comparar skills vs\nrequisitos del puesto")
        UC4("Detectar y\nneutralizar sesgos")
        UC5("Calcular score\nde idoneidad 0-100")
        UC6("Generar explicación\nen lenguaje natural")
        UC7("Priorizar lista\nde candidatos")
        UC8("Revisar candidatos\ny decidir")
    end

    CAND["👤 Candidato"]
    AI["🤖 Motor IA"]
    REC["👤 Recruiter"]

    CAND -->|envía solicitud| UC1
    UC1 -->|desencadena| AI
    AI -->|ejecuta| UC2
    UC2 -->|alimenta| UC3
    UC3 -->|alimenta| UC4
    UC4 -->|alimenta| UC5
    UC5 -->|incluye| UC6
    UC6 -->|genera| UC7
    REC -->|opera| UC8
    UC7 -->|presenta a| UC8
```

---

### Caso de Uso 3: Colaboración y Programación de Entrevistas

**Descripción**

Una vez que un candidato supera el cribado, el Recruiter propone su disponibilidad en LTI. El Hiring Manager confirma los slots que le encajan. LTI envía automáticamente una invitación al candidato para que elija su franja horaria preferida. Al confirmar, el sistema sincroniza el evento en los calendarios de todos los participantes (Google Calendar/Outlook) y programa recordatorios automáticos. Tras la entrevista, Recruiter y Hiring Manager registran su feedback de forma independiente en la plataforma, lo que permite a LTI generar un informe de evaluación consolidado.

**Actores:**
- Recruiter — propone disponibilidad y registra feedback
- Hiring Manager — confirma agenda y evalúa al candidato
- Candidato — selecciona su slot de entrevista preferido
- Calendar API — Google Calendar / Microsoft Outlook (sistema externo)

**Diagrama:**

```mermaid
flowchart LR
    subgraph LTI["Sistema LTI ATS"]
        UC1("Proponer slots\nde disponibilidad")
        UC2("Confirmar\ndisponibilidad")
        UC3("Enviar invitación\nal candidato")
        UC4("Seleccionar slot\npreferido")
        UC5("Confirmar\nentrevista")
        UC6("Sincronizar\ncalendarios")
        UC7("Enviar\nrecordatorios")
        UC8("Registrar\nfeedback")
        UC9("Generar informe\nde evaluación")
    end

    REC["👤 Recruiter"]
    HMG["👤 Hiring Manager"]
    CAND["👤 Candidato"]
    CAL["📅 Google Calendar\nOutlook 365"]

    REC -->|inicia| UC1
    UC1 -->|notifica| HMG
    HMG -->|ejecuta| UC2
    UC2 -->|desencadena| UC3
    CAND -->|recibe y ejecuta| UC4
    UC4 -->|confirma| UC5
    UC5 -->|incluye| UC6
    UC6 -->|sincroniza con| CAL
    UC6 -->|incluye| UC7
    REC -->|ejecuta tras entrevista| UC8
    HMG -->|ejecuta tras entrevista| UC8
    UC8 -->|genera| UC9
```

---

## 3. Modelo de Datos

### Entidades y Atributos

| Entidad | Atributo | Tipo | Descripción |
|---|---|---|---|
| **COMPANY** | id | UUID (PK) | Identificador único |
| | name | VARCHAR(255) | Nombre de la empresa |
| | industry | VARCHAR(100) | Sector de actividad |
| | size | INT | Número de empleados |
| | logo_url | VARCHAR(500) | URL del logo |
| | created_at | TIMESTAMP | Fecha de alta |
| **USER** | id | UUID (PK) | Identificador único |
| | name | VARCHAR(255) | Nombre completo |
| | email | VARCHAR(255) | Email corporativo (único) |
| | role | ENUM | recruiter / manager / admin |
| | company_id | UUID (FK → COMPANY) | Empresa a la que pertenece |
| | created_at | TIMESTAMP | Fecha de alta |
| **JOB_POSTING** | id | UUID (PK) | Identificador único |
| | title | VARCHAR(255) | Título del puesto |
| | description | TEXT | Descripción del puesto |
| | requirements | TEXT | Requisitos y skills necesarios |
| | status | ENUM | draft / published / paused / closed |
| | salary_range | VARCHAR(100) | Rango salarial (ej. "35k-45k€") |
| | location | VARCHAR(255) | Ciudad o "Remote" |
| | remote_policy | ENUM | remote / hybrid / onsite |
| | created_by | UUID (FK → USER) | Recruiter que la creó |
| | company_id | UUID (FK → COMPANY) | Empresa publicadora |
| | published_at | TIMESTAMP | Fecha de publicación |
| | closed_at | TIMESTAMP | Fecha de cierre |
| **CANDIDATE** | id | UUID (PK) | Identificador único |
| | name | VARCHAR(255) | Nombre completo |
| | email | VARCHAR(255) | Email de contacto |
| | phone | VARCHAR(30) | Teléfono |
| | linkedin_url | VARCHAR(500) | Perfil de LinkedIn |
| | resume_url | VARCHAR(500) | URL del CV en S3 |
| | created_at | TIMESTAMP | Fecha de registro |
| **APPLICATION** | id | UUID (PK) | Identificador único |
| | candidate_id | UUID (FK → CANDIDATE) | Candidato que aplica |
| | job_id | UUID (FK → JOB_POSTING) | Oferta a la que aplica |
| | status | ENUM | applied / screening / interview / offer / hired / rejected |
| | ai_score | FLOAT | Score de idoneidad (0-100) |
| | ai_explanation | TEXT | Explicación del score generada por IA |
| | stage_id | UUID (FK → PIPELINE_STAGE) | Etapa actual del pipeline |
| | applied_at | TIMESTAMP | Fecha de candidatura |
| | updated_at | TIMESTAMP | Última actualización |
| **PIPELINE_STAGE** | id | UUID (PK) | Identificador único |
| | job_id | UUID (FK → JOB_POSTING) | Oferta asociada |
| | name | VARCHAR(100) | Nombre de la etapa (ej. "Entrevista técnica") |
| | stage_order | INT | Posición en el pipeline |
| | auto_advance | BOOLEAN | Si avanza automáticamente por SLA |
| | sla_days | INT | Días máximos en esta etapa antes de alerta |
| **INTERVIEW** | id | UUID (PK) | Identificador único |
| | application_id | UUID (FK → APPLICATION) | Candidatura asociada |
| | interviewer_id | UUID (FK → USER) | Entrevistador principal |
| | scheduled_at | TIMESTAMP | Fecha y hora de la entrevista |
| | duration_min | INT | Duración en minutos |
| | type | ENUM | phone / video / onsite / technical_test |
| | status | ENUM | scheduled / completed / cancelled / no_show |
| | meeting_url | VARCHAR(500) | URL de videollamada (Zoom, Meet...) |
| **INTERVIEW_FEEDBACK** | id | UUID (PK) | Identificador único |
| | interview_id | UUID (FK → INTERVIEW) | Entrevista evaluada |
| | user_id | UUID (FK → USER) | Usuario que da el feedback |
| | rating | INT | Valoración global (1-5) |
| | comments | TEXT | Comentarios cualitativos |
| | recommendation | ENUM | strong_yes / yes / neutral / no / strong_no |
| | submitted_at | TIMESTAMP | Fecha de envío |

### Diagrama Entidad-Relación

```mermaid
erDiagram
    COMPANY {
        uuid id PK
        varchar name
        varchar industry
        int size
        timestamp created_at
    }
    USER {
        uuid id PK
        varchar name
        varchar email
        enum role
        uuid company_id FK
        timestamp created_at
    }
    JOB_POSTING {
        uuid id PK
        varchar title
        text description
        text requirements
        enum status
        varchar salary_range
        enum remote_policy
        uuid created_by FK
        uuid company_id FK
        timestamp published_at
    }
    CANDIDATE {
        uuid id PK
        varchar name
        varchar email
        varchar phone
        varchar linkedin_url
        varchar resume_url
        timestamp created_at
    }
    APPLICATION {
        uuid id PK
        uuid candidate_id FK
        uuid job_id FK
        enum status
        float ai_score
        text ai_explanation
        uuid stage_id FK
        timestamp applied_at
    }
    PIPELINE_STAGE {
        uuid id PK
        uuid job_id FK
        varchar name
        int stage_order
        boolean auto_advance
        int sla_days
    }
    INTERVIEW {
        uuid id PK
        uuid application_id FK
        uuid interviewer_id FK
        timestamp scheduled_at
        int duration_min
        enum type
        enum status
        varchar meeting_url
    }
    INTERVIEW_FEEDBACK {
        uuid id PK
        uuid interview_id FK
        uuid user_id FK
        int rating
        text comments
        enum recommendation
        timestamp submitted_at
    }

    COMPANY ||--o{ USER : "emplea"
    COMPANY ||--o{ JOB_POSTING : "publica"
    USER ||--o{ JOB_POSTING : "crea"
    JOB_POSTING ||--o{ APPLICATION : "recibe"
    JOB_POSTING ||--o{ PIPELINE_STAGE : "define"
    CANDIDATE ||--o{ APPLICATION : "envía"
    APPLICATION }o--|| PIPELINE_STAGE : "se encuentra en"
    APPLICATION ||--o{ INTERVIEW : "genera"
    INTERVIEW ||--o{ INTERVIEW_FEEDBACK : "recibe"
    USER ||--o{ INTERVIEW : "conduce"
    USER ||--o{ INTERVIEW_FEEDBACK : "escribe"
```

---

## 4. Diseño del Sistema a Alto Nivel

### Arquitectura General

LTI adopta una **arquitectura de microservicios desplegada en AWS**, elegida por su capacidad de escalar cada componente de forma independiente según la demanda (especialmente el AI Screening Service, con picos de carga al publicar ofertas masivas).

**Principios de diseño:**
- **API-first**: todas las funcionalidades expuestas como APIs REST/GraphQL versionadas
- **Event-driven**: los servicios se comunican de forma asíncrona vía Apache Kafka para garantizar resiliencia y desacoplamiento
- **Separation of concerns**: cada microservicio es propietario de su base de datos (patrón Database per Service)
- **Security by design**: autenticación centralizada, zero-trust entre servicios, cifrado en tránsito y reposo

**Componentes principales:**

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Web Application | Next.js + React | Portal SPA para recruiters, managers y candidatos |
| API Gateway | Kong | Enrutamiento, autenticación, rate limiting, logging |
| Auth Service | Node.js + JWT/OAuth2 | Login, SSO (Google/Microsoft), gestión de sesiones |
| Job Service | Node.js + Express | CRUD de ofertas, publicación multicanal en job boards |
| Candidate Service | Python + FastAPI | Perfiles de candidatos, parsing de CVs, gestión de documentos |
| AI Screening Service | Python + FastAPI + PyTorch | Scoring de candidatos, detección de sesgos, explicaciones |
| Interview Service | Node.js + Express | Scheduling, sincronización de calendarios, recordatorios |
| Notification Service | Node.js | Emails transaccionales, notificaciones push, WebSockets |
| Search Service | Python + Elasticsearch | Búsqueda full-text de candidatos y ofertas |
| PostgreSQL | AWS RDS | Datos transaccionales (principal) |
| Redis | AWS ElastiCache | Caché de sesiones y resultados de IA |
| Elasticsearch | AWS OpenSearch | Índice de búsqueda de candidatos |
| S3 | AWS S3 | Almacenamiento de CVs y documentos |
| Apache Kafka | AWS MSK | Bus de eventos asíncronos entre servicios |

### Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph Clients["Clientes"]
        REC["👤 Recruiter\nWeb App"]
        HMG["👤 Hiring Manager\nWeb App"]
        CAN["👤 Candidato\nPortal"]
    end

    subgraph GW_LAYER["API Gateway — Kong"]
        GW["Autenticación · Rate Limiting\nEnrutamiento · Logging"]
    end

    subgraph SERVICES["Microservicios"]
        AS["🔐 Auth Service\nNode.js"]
        JS["📋 Job Service\nNode.js"]
        CS["👤 Candidate Service\nPython"]
        AIS["🤖 AI Screening Service\nPython · PyTorch"]
        IS["📅 Interview Service\nNode.js"]
        NS["🔔 Notification Service\nNode.js"]
        SS["🔍 Search Service\nPython"]
    end

    subgraph MQ["Message Broker"]
        KFK["📨 Apache Kafka\nAWS MSK"]
    end

    subgraph DATA["Capa de Datos"]
        PG[("💾 PostgreSQL\nAWS RDS")]
        RD[("⚡ Redis\nAWS ElastiCache")]
        ES[("🔍 Elasticsearch\nAWS OpenSearch")]
        S3[("📁 S3\nAWS S3")]
    end

    subgraph EXT["Sistemas Externos"]
        JB["🌐 Job Boards\nLinkedIn · Indeed"]
        CAL["📅 Calendar APIs\nGoogle · Outlook"]
        SES["📧 AWS SES\nEmail"]
    end

    Clients --> GW_LAYER
    GW_LAYER --> AS & JS & CS & AIS & IS & NS & SS
    JS & CS & AIS & IS --> KFK
    KFK --> NS
    AS --> RD
    JS & CS & IS --> PG
    AIS --> PG & RD
    CS --> S3
    SS --> ES
    CS -->|"indexa candidatos"| ES
    IS --> CAL
    NS --> SES
    JS --> JB
```

---

## 5. Diagrama C4: AI Screening Service

El componente elegido para el análisis C4 en profundidad es el **AI Screening Service**, el núcleo diferenciador de LTI. Es el responsable de evaluar automáticamente la idoneidad de cada candidato, eliminando horas de cribado manual y asegurando una evaluación objetiva y explicable.

### Nivel 1 — Contexto del Sistema

Muestra LTI ATS como una caja negra en relación con sus usuarios y sistemas externos.

```mermaid
graph TB
    classDef person fill:#08427b,color:#fff,stroke:#073d73,rx:50
    classDef system fill:#1168bd,color:#fff,stroke:#0e5ea8
    classDef external fill:#6b6b6b,color:#fff,stroke:#555555

    REC["👤 Recruiter\n─────────────\nGestiona ofertas de trabajo\ny revisa candidatos"]:::person
    HMG["👤 Hiring Manager\n─────────────\nEvalúa candidatos finales\ny toma decisiones"]:::person
    CAN["👤 Candidato\n─────────────\nAplica a ofertas\ny consulta su estado"]:::person

    LTI["🏢 LTI ATS\n─────────────\nPlataforma de gestión de candidatos\ncon IA nativa y colaboración\nen tiempo real"]:::system

    JB["🌐 Job Boards\n─────────────\nLinkedIn, Indeed, Infojobs\nFuentes de candidatos"]:::external
    CAL["📅 Calendar APIs\n─────────────\nGoogle Calendar\nMicrosoft Outlook 365"]:::external
    EMAIL["📧 Email Service\n─────────────\nAWS SES\nNotificaciones transaccionales"]:::external

    REC -->|"Crea ofertas, gestiona\npipeline y candidatos"| LTI
    HMG -->|"Revisa candidatos filtrados\ny registra evaluaciones"| LTI
    CAN -->|"Aplica a ofertas y\nconsulta estado de candidatura"| LTI
    LTI -->|"Publica ofertas\nmulticanal"| JB
    LTI -->|"Sincroniza entrevistas\nen calendario"| CAL
    LTI -->|"Envía notificaciones\ny confirmaciones"| EMAIL
```

---

### Nivel 2 — Contenedores

Desglosa LTI ATS en sus contenedores de software (aplicaciones y almacenes de datos).

```mermaid
graph TB
    classDef webapp fill:#1168bd,color:#fff,stroke:#0e5ea8
    classDef service fill:#0e5ea8,color:#fff,stroke:#073d73
    classDef db fill:#2d6a4f,color:#fff,stroke:#1b4332
    classDef queue fill:#9b2226,color:#fff,stroke:#6a040f
    classDef gateway fill:#774936,color:#fff,stroke:#5a3728

    subgraph LTI["LTI ATS — Boundary del Sistema"]
        WEB["📱 Web Application\n────────────────\nNext.js · React\nPortal SPA para todos los usuarios"]:::webapp

        GW["🔀 API Gateway\n────────────────\nKong\nAuth · Rate Limiting · Routing"]:::gateway

        AS["🔐 Auth Service\n────────────────\nNode.js\nJWT · OAuth2 · SSO"]:::service
        JS["📋 Job Service\n────────────────\nNode.js\nGestión de ofertas y publicación"]:::service
        CS["👤 Candidate Service\n────────────────\nPython · FastAPI\nPerfiles · CVs · Parsing"]:::service
        AIS["🤖 AI Screening Service\n────────────────\nPython · FastAPI · PyTorch\nML scoring · Bias detection"]:::service
        IS["📅 Interview Service\n────────────────\nNode.js\nScheduling · Calendar sync"]:::service
        NS["🔔 Notification Service\n────────────────\nNode.js\nEmails · Push · WebSockets"]:::service

        KFK["📨 Apache Kafka\n────────────────\nAWS MSK\nBus de eventos asíncronos"]:::queue

        PG[("💾 PostgreSQL\n────────────────\nAWS RDS\nDatos transaccionales")]:::db
        REDIS[("⚡ Redis\n────────────────\nAWS ElastiCache\nCaché y sesiones")]:::db
        ES[("🔍 Elasticsearch\n────────────────\nAWS OpenSearch\nBúsqueda full-text")]:::db
        S3[("📁 S3\n────────────────\nAWS S3\nDocumentos y CVs")]:::db
    end

    WEB --> GW
    GW --> AS & JS & CS & AIS & IS & NS
    JS & CS & AIS & IS -->|"Publican eventos"| KFK
    KFK -->|"Consume eventos"| NS
    AS --> REDIS
    JS & CS & IS --> PG
    AIS --> PG & REDIS
    CS --> S3 & ES
```

---

### Nivel 3 — Componentes del AI Screening Service

Zoom al interior del AI Screening Service, mostrando sus sub-componentes y sus interacciones.

```mermaid
graph TB
    classDef component fill:#1168bd,color:#fff,stroke:#0e5ea8
    classDef external fill:#6b6b6b,color:#fff,stroke:#555555

    subgraph AIS["AI Screening Service — Python · FastAPI · PyTorch"]
        API["📡 API Controller\n────────────────\nFastAPI Router\nExpone endpoints REST y\nconsume eventos de Kafka"]:::component

        CACHE["⚡ Cache Manager\n────────────────\nRedis Client\nEvita reprocesar candidatos\nya evaluados para el mismo job"]:::component

        PARSER["📄 CV Parser\n────────────────\nspaCy · PDFMiner · docx2txt\nExtrae entidades: skills,\nexperiencia, educación, idiomas"]:::component

        MATCHER["🎯 Skill Matcher\n────────────────\nBERT Sentence Embeddings\nCompara semánticamente las\nskills del CV con los requisitos\ndel puesto (no solo palabras clave)"]:::component

        BIAS["⚖️ Bias Detector\n────────────────\nML Classifier\nDetecta y neutraliza sesgos\nde género, edad y origen en\nel análisis del candidato"]:::component

        SCORER["🏆 Score Calculator\n────────────────\nWeighted Algorithm\nGenera puntuación 0-100\nponderando: skills match, exp,\nformación y señales culturales"]:::component

        EXPLAINER["💬 Feedback Explainer\n────────────────\nLLM Integration (Claude API)\nGenera un párrafo explicativo\ndel score en lenguaje natural\npara el recruiter"]:::component
    end

    KAFKA["📨 Kafka\nBus de eventos"]:::external
    S3["📁 S3\nAlmacén de CVs"]:::external
    PG["💾 PostgreSQL\nBase de datos principal"]:::external
    REDIS_EXT["⚡ Redis\nAlmacén de caché"]:::external

    KAFKA -->|"Evento: nueva aplicación\n{applicationId, jobId}"| API
    API -->|"¿Resultado en caché?"| CACHE
    CACHE -->|"Cache miss: procesar"| PARSER
    PARSER -->|"Descarga CV del candidato"| S3
    PARSER -->|"Entidades extraídas"| MATCHER
    MATCHER -->|"Skills match score"| BIAS
    BIAS -->|"Análisis sin sesgos"| SCORER
    SCORER -->|"Score + componentes"| EXPLAINER
    EXPLAINER -->|"Guarda resultado completo"| PG
    EXPLAINER -->|"Cachea para futuros jobs\nsimilares"| REDIS_EXT
    SCORER -->|"Evento: score calculado\n{applicationId, score}"| KAFKA
```

**Descripción de los componentes internos:**

| Componente | Tecnología | Función |
|---|---|---|
| **API Controller** | FastAPI Router | Punto de entrada: consume eventos Kafka de nuevas candidaturas y expone endpoints REST para consultas síncronas |
| **Cache Manager** | Redis Client | Evita reprocesar candidatos ya evaluados para el mismo puesto; TTL configurable por empresa |
| **CV Parser** | spaCy + PDFMiner | Extrae entidades estructuradas de CVs en PDF, Word y texto plano: skills, años de experiencia, formación, idiomas |
| **Skill Matcher** | BERT Embeddings | Comparación semántica (no por palabras clave) entre las skills del candidato y los requisitos del puesto para mayor precisión |
| **Bias Detector** | ML Classifier | Identifica y neutraliza señales de sesgo (género inferido por nombre, edad estimada por fechas) para garantizar evaluación equitativa |
| **Score Calculator** | Weighted Algorithm | Combina los outputs anteriores con pesos configurables por empresa para generar un score 0-100 reproducible y auditable |
| **Feedback Explainer** | Claude API (LLM) | Genera un resumen en lenguaje natural del score para el recruiter: puntos fuertes, gaps y recomendación |

---

*Documento generado como parte del ejercicio de diseño del Módulo 4 — LIDR*
