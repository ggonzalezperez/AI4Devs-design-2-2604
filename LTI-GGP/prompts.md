# Prompts utilizados — LTI-GGP

> Registro de los prompts usados con Claude para generar cada sección de `LTI-GGP.md`  
> Autor: GGP | Fecha: 24/05/2026

---

## Prompt 1 — Descripción del software, valor añadido y funcionalidades

**Técnica:** Rol + Contexto + Instrucción + Formato de salida

```
Actúa como Product Manager senior con 10 años de experiencia en HR Tech.

Estoy diseñando un ATS (Applicant Tracking System) para una startup llamada LTI
que quiere competir con Greenhouse, Lever y Workday Recruiting. El diferenciador
clave de LTI es la IA nativa para cribado automático y sin sesgos, la colaboración
en tiempo real entre recruiters y hiring managers, y las automatizaciones no-code.

Tu tarea:
1. Escribe una descripción breve (2-3 párrafos) del software LTI desde la perspectiva
   del producto
2. Lista las 10 funcionalidades principales del sistema
3. Crea una tabla comparativa de ventajas competitivas frente a los principales ATS
   del mercado (Greenhouse, Lever, Workday)

Formato: Markdown. Tono profesional orientado a inversores y equipos de producto.
```

---

## Prompt 2 — Lean Canvas

**Técnica:** Rol + Contexto detallado + Instrucción estructurada + Restricción de formato

```
Actúa como experto en modelos de negocio y metodologías Lean Startup.

Contexto: LTI es una startup B2B SaaS que desarrolla un ATS de nueva generación
con IA nativa para cribado sin sesgos, colaboración en tiempo real y automatizaciones
no-code. El mercado objetivo principal son startups y scale-ups europeas (50-2000
empleados) con alto volumen de contratación.

Genera el Lean Canvas completo para LTI cubriendo los 9 bloques:
1. Problema (top 3 problemas que resuelve)
2. Segmentos de clientes (early adopters y mercado principal)
3. Propuesta de valor única (UVP clara y memorable)
4. Solución (las 3-4 características clave)
5. Canales (cómo llegar a los clientes)
6. Flujos de ingresos (modelo de monetización)
7. Estructura de costes (principales partidas)
8. Métricas clave (indicadores de éxito del negocio)
9. Ventaja especial (unfair advantage difícil de copiar)

Formato: tabla HTML con la estructura visual estándar del Lean Canvas (grid 5 columnas).
Incluye contenido concreto y específico, no genérico.
```

---

## Prompt 3 — Casos de uso principales

**Técnica:** Rol + Contexto + Lista de tareas + Formato de salida con diagrama

```
Actúa como analista de sistemas con experiencia en diseño de software para HR Tech.

Contexto del sistema: LTI es un ATS con estas funcionalidades principales:
publicación multicanal de ofertas, cribado automático con IA, scoring de candidatos,
pipeline visual configurable, colaboración en tiempo real, programación automática
de entrevistas y analytics de reclutamiento.

Para cada uno de estos 3 casos de uso principales, proporciona:
a) Nombre y descripción narrativa del caso de uso (qué hace, quién lo usa, cuándo)
b) Lista de actores involucrados
c) Diagrama de caso de uso en formato Mermaid (flowchart LR) que muestre el sistema
   como subgraph, los actores externos como nodos, y las relaciones de include/extend

Casos de uso a diseñar:
1. Publicación y gestión de ofertas de trabajo
2. Cribado automático de candidatos con IA
3. Colaboración y programación de entrevistas

Formato: Markdown con bloques de código Mermaid para los diagramas.
```

---

## Prompt 4 — Modelo de datos

**Técnica:** Rol + Contexto + Instrucción detallada + Formato doble (tabla + diagrama)

```
Actúa como arquitecto de bases de datos con experiencia en aplicaciones SaaS B2B
de alto volumen.

Contexto: Necesito el modelo de datos para LTI, un ATS que gestiona el ciclo completo
de reclutamiento: empresas publicando ofertas, candidatos aplicando, recruiters gestionando
pipelines y managers evaluando en entrevistas.

Diseña el modelo de datos completo que cubra:
- Todas las entidades necesarias para las 3 funcionalidades principales (gestión de ofertas,
  cribado de candidatos y programación de entrevistas)
- Atributos de cada entidad con nombre y tipo de dato (UUID, VARCHAR, TEXT, INT, FLOAT,
  ENUM, BOOLEAN, TIMESTAMP)
- Relaciones entre entidades (1:N, N:M, FK)

Entrega:
1. Una tabla Markdown con todas las entidades, sus atributos y tipos
2. Un diagrama ER en Mermaid (erDiagram) con atributos y relaciones etiquetadas en español

Sé específico en los tipos ENUM (lista los valores posibles).
```

---

## Prompt 5 — Diseño del sistema a alto nivel

**Técnica:** Rol + Requisitos no funcionales explícitos + Instrucción con restricciones

```
Actúa como arquitecto de software senior especializado en sistemas distribuidos
y arquitecturas cloud-native.

Necesito diseñar la arquitectura de alto nivel para LTI, un ATS SaaS B2B que debe:
- Soportar picos de carga al publicar ofertas masivas (miles de candidaturas simultáneas)
- Tener alta disponibilidad (99.9% SLA)
- Escalar el módulo de IA de forma independiente
- Comunicar servicios de forma resiliente y desacoplada

Proporciona:
1. Justificación de la elección de arquitectura (monolito vs microservicios, motivos)
2. Tabla de componentes con: nombre, tecnología y responsabilidad
3. Principios de diseño aplicados (API-first, event-driven, etc.)
4. Diagrama de arquitectura en Mermaid (flowchart TB) con:
   - Clientes (web apps)
   - API Gateway
   - Microservicios principales
   - Message broker
   - Capa de datos (tipos de DB según uso)
   - Sistemas externos
   Usa subgraphs para agrupar componentes y emojis para identificarlos visualmente.
```

---

## Prompt 6 — Diagrama C4

**Técnica:** Rol + Elección justificada del componente + Instrucción multinivel + Formato

```
Actúa como arquitecto de software con experiencia en la metodología C4 (Simon Brown).

El componente que quiero analizar en profundidad es el AI Screening Service de LTI,
el núcleo diferenciador del producto: un servicio Python/FastAPI/PyTorch que recibe
CVs de candidatos y genera automáticamente un score de idoneidad 0-100 con explicación
en lenguaje natural, detectando y neutralizando sesgos en el proceso.

Genera los 3 niveles del diagrama C4 para este componente usando Mermaid:

NIVEL 1 - Contexto del Sistema:
Muestra LTI ATS como caja negra rodeada de: Recruiter, Hiring Manager, Candidato,
Job Boards externos, Calendar APIs y Email Service. Usa classDef para diferenciar
personas, sistemas propios y sistemas externos.

NIVEL 2 - Contenedores:
Desglosa el interior de LTI ATS: Web App (Next.js), API Gateway (Kong), y todos los
microservicios (Auth, Job, Candidate, AI Screening, Interview, Notification),
más la capa de datos (PostgreSQL, Redis, Elasticsearch, S3) y Apache Kafka.
Muestra cómo se comunican entre sí.

NIVEL 3 - Componentes del AI Screening Service:
Zoom al interior del AI Screening Service mostrando sus sub-componentes:
API Controller, Cache Manager, CV Parser, Skill Matcher, Bias Detector,
Score Calculator y Feedback Explainer. Incluye las tecnologías concretas
(spaCy, BERT, Redis Client, LLM API) y el flujo de datos entre componentes.

Para cada nivel: breve descripción en prosa + diagrama Mermaid.
Al final, tabla resumen de todos los componentes internos del AI Screening Service.
```

---

*Todos los prompts fueron ejecutados con Claude Sonnet 4.6 el 24/05/2026*

---

## Módulo 4 — Creación del Backlog de Producto

> Registro de los prompts usados con Claude para construir el Product Backlog de LTI a partir del PRD existente (casos de uso, modelo de datos y diagrama C4).  
> Autor: GGP | Fecha: 31/05/2026

En este módulo se probaron **tres estrategias de prompt** para generar el backlog de producto, evolucionando desde un enfoque genérico hasta uno estructurado y trazable al PRD. Cada estrategia se evaluó por su capacidad de producir un artefacto realmente *planificable* (criterios de aceptación testeables, INVEST, priorización y estimación). A continuación se documentan los tres prompts probados, la elección del ganador y, finalmente, los prompts de generación de tickets de trabajo y de estimación de esfuerzo.

---

### Prompt 7 — Backlog · Estrategia A (baseline genérico)

**Técnica:** Instrucción simple + formato de User Story  
**Qué buscaba:** Establecer un baseline rápido de User Stories cubriendo distintos roles, sin aportar contexto del PRD.  
**Resultado:** Listado amplio de historias por tipo de usuario, pero genérico: sin contexto de LTI, sin criterios de aceptación, sin INVEST y sin priorización. No planificable.

```
Genera User Stories para un sistema ATS (Applicant Tracking System) considerando
diferentes tipos de usuarios y sus necesidades. Usa el formato "Como [rol],
quiero [acción] para [beneficio]".
```

---

### Prompt 8 — Backlog · Estrategia B (rol + contexto del PRD)

**Técnica:** Rol (Product Owner senior) + Contexto del PRD + criterios de aceptación  
**Qué buscaba:** Aterrizar las historias en el dominio real de LTI inyectando el PRD y exigiendo criterios de aceptación.  
**Resultado:** Historias sólidas y bien trazadas al PRD, pero con criterios de aceptación planos (sin BDD), sin evaluación INVEST explícita y sin priorización ni estimación. Mejor que A, pero todavía no planificable.

```
Actúa como un Product Owner senior con experiencia en metodologías ágiles. A partir
del siguiente PRD de LTI (un ATS), genera User Stories en formato "Como [rol],
quiero [acción] para [beneficio]" con criterios de aceptación.

PRD:
<<contexto del PRD de LTI>>
```

---

### Prompt 9 — Backlog · Estrategia C (estructurado, INVEST + BDD + RICE/MoSCoW)

**Técnica:** Rol doble (Product Owner + Business Analyst) + Contexto completo del PRD + Plantilla común + Criterios INVEST + BDD + Priorización MoSCoW/RICE + Estimación + Trazabilidad  
**Qué buscaba:** Producir un Product Backlog completo y directamente accionable: historias INVEST con criterios BDD (happy path + error + edge case), evaluación INVEST por historia, priorización MoSCoW + RICE, estimación en Story Points y mapeo al PRD, más un plan de sprints.  
**Resultado:** Artefacto end-to-end listo para un equipo ágil: 6-8 historias con plantilla homogénea, criterios BDD testeables (incluyendo edge cases valiosos como idempotencia en publicación, sesgo de anclaje en feedback, bloqueo de scores sin auditar ante fallo del Bias Detector y reintento asíncrono ante fallo de job board), tabla de backlog priorizada y plan de sprints balanceado por capacidad. **Estrategia ganadora.**

```
Actúa como un Product Owner senior y Business Analyst. A partir del PRD de LTI
(casos de uso, modelo de datos y diagrama C4 adjuntos), genera entre 6 y 8 User
Stories que cumplan los criterios INVEST.

Para CADA User Story incluye, con una PLANTILLA común:
- Título descriptivo
- Historia en formato "Como [rol], quiero [acción] para [beneficio]"
- 3 a 5 Criterios de Aceptación en formato BDD (Dado que / Cuando / Entonces),
  incluyendo al menos un happy path, un escenario de error y un edge case
- Evaluación contra INVEST (los 6 criterios)
- Prioridad MoSCoW (Must/Should/Could/Won't)
- Score RICE (Reach, Impact, Confidence, Effort -> RICE = R*I*C/E)
- Estimación en Story Points (Fibonacci: 1,2,3,5,8,13)
- Mapeo al caso de uso (CU-xx) y/o entidad del PRD de la que deriva

Después arma el Product Backlog en una tabla ordenada por prioridad MoSCoW + score
RICE, e indica un sprint sugerido para cada historia.
```

---

### Comparativa y ganador

**Ganadora: Estrategia C (C-estructurado).** Es la única que entrega un artefacto directamente accionable para un equipo ágil (no solo un listado de historias): aporta criterios de aceptación en BDD real con la triada happy path + error + edge case, evalúa INVEST por historia, prioriza con MoSCoW + RICE + Story Points en una tabla ordenada con plan de sprints, y maximiza la trazabilidad al PRD (C4, microservicios, NFR y modelo de datos). B es sólida y bien trazada pero se queda en criterios planos sin BDD, sin INVEST y sin priorización, por lo que no es planificable; A es el baseline genérico esperado, amplio en roles pero sin contexto ni estructura.

| Estrategia | Contexto PRD | Criterios | INVEST | Priorización | Estimación | Planificable |
|------------|--------------|-----------|--------|--------------|------------|--------------|
| A — baseline | No | No | No | No | No | No |
| B — rol + PRD | Sí | Planos (sin BDD) | No | No | No | No |
| **C — estructurado** | **Sí (completo)** | **BDD + edge cases** | **Sí (6 criterios)** | **MoSCoW + RICE** | **Story Points** | **Sí** |

---

### Prompt 10 — Generación de tickets de trabajo

**Técnica:** Rol técnico + Contexto de la User Story seleccionada + Plantilla de ticket accionable

```
Actúa como un Tech Lead que prepara el trabajo para el equipo de desarrollo. A partir
de la siguiente User Story del backlog de LTI (con sus criterios de aceptación BDD y
su mapeo al PRD), descompón la historia en tickets de trabajo técnicos listos para
asignar en el sprint.

User Story:
<<User Story seleccionada del backlog (formato + criterios BDD + mapeo CU/entidad)>>

Para CADA ticket genera, con una PLANTILLA común:
- ID y título del ticket (verbo de acción + componente afectado)
- Tipo (Frontend / Backend / Base de datos / Infra / QA / Spike)
- Descripción técnica de la tarea
- Criterios de aceptación / Definition of Done del ticket
- Dependencias con otros tickets (si las hay)
- Componente o microservicio del C4 al que pertenece
- Estimación preliminar en Story Points (Fibonacci: 1,2,3,5,8)

Asegúrate de cubrir backend, frontend, datos y pruebas, y de que la suma de tickets
satisfaga todos los criterios de aceptación BDD de la historia.
```

---

### Prompt 11 — Estimación de esfuerzo

**Técnica:** Rol de facilitador ágil + Estimación multi-técnica (Story Points + T-shirt + horas) + Justificación

```
Actúa como un Scrum Master experto en estimación ágil facilitando un ejercicio de
Planning Poker para el equipo de LTI. A partir de los siguientes tickets de trabajo
(con su descripción técnica y Definition of Done), estima el esfuerzo de cada uno.

Tickets:
<<lista de tickets de trabajo generados>>

Para CADA ticket entrega:
- Estimación en Story Points (escala Fibonacci: 1,2,3,5,8,13)
- Talla T-shirt equivalente (XS/S/M/L/XL)
- Rango de horas ideales estimado (min-max)
- Nivel de complejidad e incertidumbre (Baja / Media / Alta)
- Justificación breve de la estimación (qué factores la elevan o reducen:
  dependencias, riesgo técnico, esfuerzo de pruebas, integración con IA, etc.)
- Supuestos asumidos para la estimación

Al final:
- Suma total de Story Points y de horas ideales
- Recomendación de cuántos sprints/iteraciones requiere el conjunto, dada una
  velocidad de equipo estimada
- Tickets candidatos a dividirse por ser demasiado grandes (>8 SP)
```

---

*Prompts del Módulo 4 ejecutados con Claude (Opus/Sonnet) el 31/05/2026.*
