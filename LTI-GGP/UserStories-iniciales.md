# LTI — User Stories iniciales

> Documento de Product Backlog y diseño de historias de usuario — versión 1.0
> Autor: GGP · Fecha: 2026-05-31 · Módulo 4 — LIDR

## 1. Introducción y contexto del producto

**LTI (Leading Talent Intelligence)** es una plataforma **ATS (Applicant Tracking System)** de nueva generación diseñada para transformar los procesos de reclutamiento y selección de personal. A diferencia de los ATS tradicionales (bases de datos pasivas de candidatos), LTI es **un co-piloto inteligente para los equipos de Recursos Humanos**: automatiza las tareas repetitivas, elimina sesgos inconscientes del proceso de selección y facilita la colaboración en tiempo real entre **recruiters** y **hiring managers**.

### El problema

LTI nace para resolver el problema más costoso del reclutamiento moderno: **el tiempo**. El **time-to-hire** medio en empresas tech es de **45 días**, un **60% del cual se pierde en tareas manuales** (lectura de CVs, coordinación de agendas, envío de emails). LTI reduce este tiempo **hasta en un 70%** mediante automatizaciones inteligentes y asistencia de IA en cada etapa del **funnel** de selección.

### Propuesta de valor (UVP)

> "Contrata a los mejores candidatos el doble de rápido y sin sesgos, con el ATS que piensa contigo."

Tres pilares: reducción del 70% en time-to-hire, **IA explicable** (score reproducible y auditable) y **colaboración nativa en tiempo real**.

### Usuarios objetivo

| Perfil | Rol en el sistema | Necesidad principal |
|---|---|---|
| **Recruiter** | `USER.role = recruiter` | Crea ofertas, opera el **pipeline**, revisa la lista priorizada por IA, propone disponibilidad y registra feedback. |
| **HR Manager / Hiring Manager** | `USER.role = manager` | Aprueba ofertas, define criterios de selección, confirma agenda y toma decisiones finales. |
| **Admin** | `USER.role = admin` | Rol administrativo de la empresa. |
| **Candidato** | Entidad `CANDIDATE` (externo) | Aplica enviando su CV, elige **slot** de entrevista y consulta el estado de su candidatura en tiempo real vía Portal del candidato. |

**Segmentos comerciales:** early adopters = startups tech (50-200 empleados); mercado principal = scale-ups y empresas medianas (200-2000 empleados); enterprise = grandes corporaciones con equipos de RRHH de +10 personas. Modelo **SaaS B2B** desplegado en AWS; compite con Greenhouse, Lever y Workday.

### Artefactos PRD previos

Estas historias derivan del PRD de diseño y arquitectura de LTI. El PRD está consolidado en un único documento (descripción del producto, casos de uso CU-1/CU-2/CU-3, modelo de datos y diagrama C4):

- [PRD — Diseño y arquitectura de LTI](./LTI-GGP.md)
- [Registro de prompts](./prompts.md)

Toda la trazabilidad de este documento (actores, casos de uso y entidades) procede de ese archivo consolidado y verificado.

---

## 2. Metodología

### 2.1 Plantilla común de User Story

Todas las historias de la sección 3 siguen exactamente la misma estructura:

1. **ID y Título descriptivo**
2. **Historia** en formato *"Como [rol], quiero [acción] para [beneficio]"*
3. **Descripción** (contexto y alcance)
4. **Criterios de Aceptación BDD** (3-5, con happy path + escenario de error + edge case)
5. **Evaluación INVEST** (los 6 criterios)
6. **Prioridad MoSCoW**
7. **Score RICE** (4 valores + cálculo)
8. **Estimación en Story Points**
9. **Mapeo a CU / entidad del PRD**

### 2.2 Criterios INVEST

Cada historia se evalúa contra los seis atributos de una buena User Story:

- **I — Independent:** puede desarrollarse y entregarse de forma autónoma.
- **N — Negotiable:** describe el qué y el porqué, no el cómo cerrado.
- **V — Valuable:** aporta valor tangible a un usuario o al negocio.
- **E — Estimable:** el equipo puede dimensionar el esfuerzo.
- **S — Small:** cabe en un sprint sin desbordarse.
- **T — Testable:** sus criterios de aceptación son verificables.

### 2.3 Criterios de aceptación BDD (Gherkin)

Se usa el formato **Dado / Cuando / Entonces** (*Given / When / Then*). Cada historia incluye, como mínimo:

- un **happy path** (flujo nominal),
- un **escenario de error** (validación, integración externa o servicio caído),
- un **edge case** (idempotencia, duplicados, condición límite).

### 2.4 Priorización: MoSCoW + RICE

**MoSCoW** clasifica el alcance en **Must / Should / Could / Won't (this release)**.

**RICE** ordena cuantitativamente dentro de cada nivel MoSCoW mediante la fórmula:

```
RICE = (Reach × Impact × Confidence) / Effort
```

- **Reach:** nº de usuarios/eventos impactados por trimestre (escala relativa).
- **Impact:** magnitud del beneficio por usuario (0.25 mínimo, 0.5 bajo, 1 medio, 2 alto, 3 masivo).
- **Confidence:** confianza en las estimaciones (50%, 80%, 100%).
- **Effort:** esfuerzo en persona-sprint (proporcional a los Story Points).

> Aviso: los valores RICE son estimaciones de PO sin datos históricos reales; se usan para ordenar de forma relativa, no como métricas absolutas.

### 2.5 Estimación en Story Points (Fibonacci + Planning Poker)

El equipo estima complejidad relativa con la serie **Fibonacci (1, 2, 3, 5, 8, 13)** mediante **Planning Poker**: cada persona revela su carta simultáneamente; las divergencias se discuten y se vuelve a votar hasta converger. Una historia que supere los 13 SP se considera una épica y debe desglosarse antes del sprint.

---

## 3. User Stories

---

### US-01 · Publicación multicanal de ofertas de trabajo con aprobación interna

**Historia:**
Como **HR Manager**, quiero **crear una oferta, definir sus requisitos y, tras la aprobación interna, publicarla simultáneamente en los job boards externos**, para **maximizar el alcance del puesto sin gestionar cada portal por separado**.

**Descripción:**
El recruiter o manager redacta la oferta (`JOB_POSTING`) en estado `draft`. Tras la aprobación interna, el sistema cambia el estado a `published`, sella `published_at` y publica de forma asíncrona (vía Kafka) en LinkedIn, Indeed e Infojobs. La publicación debe ser resistente a fallos parciales de los portales.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* que existe una oferta en estado `draft` con título, descripción y requisitos completos, *cuando* el HR Manager aprueba y pulsa "Publicar", *entonces* el estado pasa a `published`, se registra `published_at` y se emite un evento de publicación hacia los tres job boards configurados.
- **CA2 (error de validación):** *Dado* que una oferta no tiene `requirements` ni `salary_range`, *cuando* se intenta publicar, *entonces* el sistema rechaza la acción y muestra los campos obligatorios faltantes, manteniendo el estado `draft`.
- **CA3 (error de integración externa):** *Dado* que LinkedIn devuelve un error 5xx, *cuando* el sistema procesa la publicación, *entonces* publica en los portales disponibles, encola un reintento asíncrono para el portal fallido y notifica el estado parcial al recruiter.
- **CA4 (edge case — idempotencia):** *Dado* que un evento de publicación se reenvía por reintento de Kafka, *cuando* el Job Service lo consume de nuevo, *entonces* no se crea una publicación duplicada en el job board (operación idempotente por `job_id`).

**Evaluación INVEST:**
- **I:** Independiente del cribado IA; solo depende de la entidad `JOB_POSTING`. ✔
- **N:** El conjunto de job boards y el flujo de aprobación son negociables. ✔
- **V:** Reduce el trabajo manual de publicar en N portales. ✔
- **E:** Alcance acotado a un microservicio (Job Service). ✔
- **S:** Encaja en un sprint si los conectores se mockean inicialmente. ✔
- **T:** Estados y eventos verificables. ✔

**Prioridad MoSCoW:** **Must**
**Score RICE:** Reach=800 · Impact=2 · Confidence=0.8 · Effort=2.6 → **(800×2×0.8)/2.6 = 492**
**Estimación:** **8 SP**
**Mapeo PRD:** CU-1 · Entidades `JOB_POSTING`, `USER`, `COMPANY`, `PIPELINE_STAGE` · Actor: Job Boards externos.

---

### US-02 · Recepción de candidaturas y portal del candidato en tiempo real

**Historia:**
Como **Candidato**, quiero **aplicar a una oferta enviando mi CV y consultar el estado de mi candidatura en tiempo real**, para **saber en qué etapa del proceso estoy sin tener que escribir un email**.

**Descripción:**
El candidato (`CANDIDATE`) envía su solicitud, el CV se almacena en S3 (`resume_url`) y se crea una `APPLICATION` en estado `applied`. El portal SPA refleja en tiempo real (WebSockets) los cambios de `status`/`stage_id`. Esta historia alimenta la métrica de NPS de candidatos.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* que existe una oferta `published`, *cuando* el candidato sube un CV en PDF válido y envía sus datos, *entonces* el CV se almacena en S3, se crea una `APPLICATION` con `status = applied` y el candidato ve una pantalla de confirmación con el estado actual.
- **CA2 (error de validación):** *Dado* que el candidato adjunta un archivo de 30 MB o un formato no soportado, *cuando* intenta enviarlo, *entonces* el sistema rechaza la subida con un mensaje claro de tamaño/formato permitido y no crea la `APPLICATION`.
- **CA3 (edge case — duplicado):** *Dado* que el candidato ya aplicó a la misma oferta, *cuando* vuelve a aplicar, *entonces* el sistema impide la duplicación (constraint `candidate_id + job_id`) y muestra el estado de su candidatura existente.
- **CA4 (tiempo real):** *Dado* que un recruiter mueve la candidatura a `screening`, *cuando* el cambio se confirma, *entonces* el portal del candidato refleja el nuevo estado en menos de 5 segundos vía WebSocket.

**Evaluación INVEST:**
- **I:** Depende de que exista una oferta publicada (US-01) pero es desarrollable en paralelo con mocks. ✔
- **N:** Los campos del formulario y los canales de notificación son negociables. ✔
- **V:** Mejora directa de la experiencia y NPS del candidato. ✔
- **E:** Acotada a Candidate Service + Notification Service. ✔
- **S:** Cabe en un sprint. ✔
- **T:** Estados, almacenamiento y push verificables. ✔

**Prioridad MoSCoW:** **Must**
**Score RICE:** Reach=2000 · Impact=2 · Confidence=0.8 · Effort=2.6 → **(2000×2×0.8)/2.6 = 1231**
**Estimación:** **8 SP**
**Mapeo PRD:** CU-2 (entrada) · Entidades `CANDIDATE`, `APPLICATION`, `JOB_POSTING` · NFR: NPS de candidatos, S3, WebSockets.

---

### US-03 · Cribado automático de CV con IA y score explicable

**Historia:**
Como **Recruiter**, quiero **que la IA parsee cada CV recibido, lo compare con los requisitos y genere un score 0-100 con una explicación en lenguaje natural**, para **priorizar candidatos sin leer manualmente cientos de CVs**.

**Descripción:**
Al crearse una `APPLICATION`, el **AI Screening Service** consume el evento Kafka, parsea el CV (CV Parser: spaCy + PDFMiner), compara semánticamente skills (Skill Matcher: BERT), calcula un score ponderado (Score Calculator) y genera la `ai_explanation` (Feedback Explainer: Claude API). El resultado se persiste en `APPLICATION.ai_score` y `ai_explanation`.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* que se recibe una nueva `APPLICATION` con un CV procesable, *cuando* el AI Screening Service la procesa, *entonces* persiste un `ai_score` entre 0 y 100 y una `ai_explanation` en lenguaje natural que justifica el score frente a los requisitos.
- **CA2 (error de parseo):** *Dado* que un CV es un PDF escaneado sin texto extraíble, *cuando* el CV Parser falla, *entonces* la candidatura se marca para revisión manual (`status` permanece `applied`), `ai_score` queda nulo y se notifica al recruiter en lugar de generar un score inválido.
- **CA3 (edge case — reproducibilidad):** *Dado* el mismo CV y los mismos requisitos, *cuando* el cribado se ejecuta dos veces, *entonces* el `ai_score` es reproducible (mismo resultado), garantizando auditabilidad.
- **CA4 (servicio caído):** *Dado* que el Feedback Explainer (Claude API) no responde, *cuando* el score ya se ha calculado, *entonces* el `ai_score` se persiste igualmente y la `ai_explanation` se genera de forma diferida vía reintento, sin bloquear la priorización.

**Evaluación INVEST:**
- **I:** Depende del CV almacenado (US-02). ✔ (acoplamiento gestionable vía evento)
- **N:** Pesos del algoritmo y umbrales son negociables. ✔
- **V:** Núcleo de la UVP (cribado automático). ✔
- **E:** Estimable, aunque con incertidumbre de ML. ✔
- **S:** **Al límite de "Small"** — el pipeline ML completo es grande; se asume modelo base y se itera. ⚠
- **T:** Score y explicación verificables; reproducibilidad testeable. ✔

**Prioridad MoSCoW:** **Must**
**Score RICE:** Reach=2000 · Impact=3 · Confidence=0.5 · Effort=4.3 → **(2000×3×0.5)/4.3 = 698**
**Estimación:** **13 SP**
**Mapeo PRD:** CU-2 · Entidad `APPLICATION` (`ai_score`, `ai_explanation`) · C4: AI Screening Service (CV Parser, Skill Matcher, Score Calculator, Feedback Explainer) · NFR: escalabilidad, Kafka.

---

### US-04 · Detección y neutralización de sesgos en el cribado (IA equitativa)

**Historia:**
Como **HR Manager**, quiero **que el cribado audite y neutralice sesgos de género, edad y origen antes de mostrar el score**, para **garantizar un proceso de selección equitativo y auditable conforme a compliance**.

**Descripción:**
El **Bias Detector** (ML Classifier) interviene en el pipeline del AI Screening Service neutralizando señales sensibles antes de que el Score Calculator pondere. Ningún `ai_score` no auditado debe llegar al recruiter. Soporta la métrica de equidad y los requisitos de compliance.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* un CV que contiene nombre, edad y foto, *cuando* el Bias Detector procesa la candidatura, *entonces* las señales sensibles se neutralizan y el `ai_score` resultante no varía al alterar dichos atributos en un test controlado.
- **CA2 (auditoría):** *Dado* un `ai_score` generado, *cuando* el HR Manager abre la auditoría, *entonces* puede consultar qué señales se neutralizaron y la traza reproducible del cálculo.
- **CA3 (servicio caído — bloqueo de seguridad):** *Dado* que el Bias Detector está caído, *cuando* llega una candidatura, *entonces* el sistema **no** publica ningún `ai_score` sin auditar y deja la candidatura en cola hasta restablecer el servicio.
- **CA4 (edge case):** *Dado* un CV con datos sensibles en un idioma no soportado, *cuando* el detector no puede analizarlo con confianza, *entonces* marca la candidatura para revisión humana en vez de emitir un score potencialmente sesgado.

**Evaluación INVEST:**
- **I:** Acoplada a US-03 (es un componente del mismo pipeline); se desarrolla justo después. ⚠
- **N:** Estrategias de neutralización negociables. ✔
- **V:** Diferenciador clave + requisito de compliance. ✔
- **E:** Estimable con incertidumbre de ML. ✔
- **S:** Cabe en un sprint si se apoya en US-03. ✔
- **T:** Invarianza del score y bloqueo testeables. ✔

**Prioridad MoSCoW:** **Must**
**Score RICE:** Reach=2000 · Impact=3 · Confidence=0.5 · Effort=3.4 → **(2000×3×0.5)/3.4 = 882**
**Estimación:** **8 SP**
**Mapeo PRD:** CU-2 · Entidad `APPLICATION` · C4: Bias Detector · NFR: equidad/sin sesgos, score reproducible y auditable, security by design.

---

### US-05 · Gestión del pipeline de candidaturas por etapas

**Historia:**
Como **Recruiter**, quiero **mover candidatos entre las etapas del pipeline y ver la lista priorizada por el score de IA**, para **operar el funnel de selección de forma ágil y centrada en los mejores perfiles**.

**Descripción:**
Cada `JOB_POSTING` define sus `PIPELINE_STAGE` (con `stage_order`, `auto_advance`, `sla_days`). El recruiter arrastra candidaturas entre etapas, lo que actualiza `APPLICATION.status` y `stage_id`. La vista por defecto ordena por `ai_score` descendente.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* un tablero kanban con etapas definidas, *cuando* el recruiter mueve una candidatura de `screening` a `interview`, *entonces* se actualizan `status` y `stage_id`, se sella `updated_at` y el cambio se propaga al portal del candidato.
- **CA2 (error de transición):** *Dado* una candidatura en `rejected`, *cuando* se intenta moverla a `offer`, *entonces* el sistema rechaza la transición inválida y muestra las transiciones permitidas.
- **CA3 (edge case — auto-advance/SLA):** *Dado* una etapa con `auto_advance = true` y `sla_days` vencido, *cuando* se cumple el plazo, *entonces* la candidatura avanza automáticamente y se notifica al recruiter responsable.
- **CA4 (priorización):** *Dado* varias candidaturas en una etapa, *cuando* el recruiter abre la vista, *entonces* aparecen ordenadas por `ai_score` descendente con un indicador visual del score.

**Evaluación INVEST:**
- **I:** Depende del modelo de datos de pipeline; independiente del cribado para el flujo manual. ✔
- **N:** Reglas de transición y SLA negociables. ✔
- **V:** Es la operativa diaria del recruiter. ✔
- **E:** Bien acotada al Job Service. ✔
- **S:** Cabe en un sprint. ✔
- **T:** Transiciones y orden verificables. ✔

**Prioridad MoSCoW:** **Should**
**Score RICE:** Reach=800 · Impact=2 · Confidence=0.8 · Effort=1.7 → **(800×2×0.8)/1.7 = 753**
**Estimación:** **5 SP**
**Mapeo PRD:** CU-1/CU-2 · Entidades `APPLICATION`, `PIPELINE_STAGE`, `JOB_POSTING`.

---

### US-06 · Programación colaborativa de entrevistas con sincronización de calendario

**Historia:**
Como **Recruiter**, quiero **proponer disponibilidad, que el Hiring Manager confirme slots y que el candidato elija franja con sincronización a Google/Outlook**, para **coordinar entrevistas sin la ida y vuelta de emails**.

**Descripción:**
El recruiter propone franjas; el Hiring Manager confirma; LTI invita al candidato a elegir; al confirmarse se crea una `INTERVIEW`, se genera `meeting_url`, se sincroniza con Calendar APIs y se programan recordatorios automáticos (AWS SES).

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* slots confirmados por el Hiring Manager, *cuando* el candidato elige una franja, *entonces* se crea una `INTERVIEW` con `status = scheduled`, `scheduled_at` y `meeting_url`, y se sincroniza en los calendarios de los participantes.
- **CA2 (error de integración):** *Dado* que la Calendar API rechaza la creación del evento, *cuando* se confirma la franja, *entonces* la entrevista se guarda como `scheduled` en LTI, se reintenta la sincronización de forma asíncrona y se avisa del fallo de calendario.
- **CA3 (edge case — colisión):** *Dado* que dos candidatos eligen el mismo slot simultáneamente, *cuando* se confirman, *entonces* solo uno obtiene el slot (control de concurrencia) y al otro se le ofrecen franjas alternativas.
- **CA4 (recordatorio/no-show):** *Dado* una entrevista programada, *cuando* faltan 24 h, *entonces* AWS SES envía un recordatorio; si el candidato no asiste, el estado puede marcarse `no_show`.

**Evaluación INVEST:**
- **I:** Depende de candidaturas en etapa `interview` (US-05). ✔
- **N:** Política de slots y recordatorios negociable. ✔
- **V:** Elimina la coordinación manual de agendas. ✔
- **E:** Estimable; integración externa añade incertidumbre. ✔
- **S:** **Al límite de "Small"** por la doble integración de calendario; se acota a un proveedor en la primera iteración. ⚠
- **T:** Estados de entrevista y sincronización verificables. ✔

**Prioridad MoSCoW:** **Should**
**Score RICE:** Reach=600 · Impact=2 · Confidence=0.8 · Effort=2.6 → **(600×2×0.8)/2.6 = 369**
**Estimación:** **8 SP**
**Mapeo PRD:** CU-3 · Entidades `INTERVIEW`, `APPLICATION`, `USER` · Actores: Calendar API, Email Service.

---

### US-07 · Feedback de entrevista independiente y consolidación de evaluación

**Historia:**
Como **Hiring Manager**, quiero **registrar mi feedback de entrevista de forma independiente del recruiter y que LTI consolide ambos en un informe**, para **decidir sobre el candidato con criterio objetivo y sin sesgo de anclaje**.

**Descripción:**
Tras la entrevista, recruiter y Hiring Manager registran `INTERVIEW_FEEDBACK` (rating 1-5, recommendation, comments) de forma independiente. LTI no muestra el feedback del otro hasta que ambos han enviado el suyo, evitando el **sesgo de anclaje**, y luego consolida un informe.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* una entrevista `completed`, *cuando* recruiter y Hiring Manager envían su feedback, *entonces* LTI consolida ambos en un informe con ratings, recomendaciones y comentarios.
- **CA2 (error de validación):** *Dado* un feedback sin `rating` o sin `recommendation`, *cuando* se intenta enviar, *entonces* el sistema lo rechaza indicando los campos obligatorios.
- **CA3 (edge case — anti-sesgo de anclaje):** *Dado* que solo uno de los dos evaluadores ha enviado su feedback, *cuando* el otro abre el formulario, *entonces* **no** ve el feedback ya enviado hasta completar el suyo.
- **CA4 (edge case — entrevista no completada):** *Dado* una entrevista en estado `cancelled` o `no_show`, *cuando* se intenta registrar feedback, *entonces* el sistema lo impide.

**Evaluación INVEST:**
- **I:** Depende de entrevistas (US-06). ✔
- **N:** Escala de rating y formato de informe negociables. ✔
- **V:** Mejora la calidad de contratación y reduce sesgo. ✔
- **E:** Bien acotada al Interview Service. ✔
- **S:** Cabe en un sprint. ✔
- **T:** Consolidación y ocultamiento verificables. ✔

**Prioridad MoSCoW:** **Should**
**Score RICE:** Reach=500 · Impact=2 · Confidence=0.8 · Effort=1.7 → **(500×2×0.8)/1.7 = 471**
**Estimación:** **5 SP**
**Mapeo PRD:** CU-3 · Entidades `INTERVIEW_FEEDBACK`, `INTERVIEW`, `USER` · NFR: calidad de contratación a 90 días.

---

### US-08 · Dashboard de métricas de negocio del funnel

**Historia:**
Como **HR Manager**, quiero **un dashboard con time-to-hire, tasa de conversión por etapa y NPS de candidatos**, para **medir la eficiencia del proceso y justificar el ROI de LTI**.

**Descripción:**
Agrega datos de `APPLICATION`, `PIPELINE_STAGE` e `INTERVIEW` para exponer las métricas clave del Lean Canvas. Vista de solo lectura para managers y admins, con filtros por oferta y periodo.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* candidaturas con historial de etapas, *cuando* el HR Manager abre el dashboard, *entonces* visualiza time-to-hire medio, conversión por etapa y NPS con filtros por oferta y rango de fechas.
- **CA2 (edge case — sin datos):** *Dado* una oferta recién publicada sin candidaturas, *cuando* se consulta su dashboard, *entonces* se muestran estados "sin datos suficientes" en vez de métricas erróneas.
- **CA3 (rendimiento):** *Dado* un volumen de 50.000 candidaturas, *cuando* se carga el dashboard, *entonces* responde en menos de 3 segundos usando datos pre-agregados/caché (Redis).
- **CA4 (permisos):** *Dado* un usuario con rol `recruiter`, *cuando* intenta acceder a métricas globales de empresa, *entonces* solo ve las de sus propias ofertas (control de acceso por rol).

**Evaluación INVEST:**
- **I:** Consume datos de otras historias pero es independiente en su construcción. ✔
- **N:** Conjunto de métricas y filtros negociables. ✔
- **V:** Demuestra el valor del producto al cliente. ✔
- **E:** Estimable. ✔
- **S:** Cabe en un sprint con métricas base. ✔
- **T:** Cálculos y permisos verificables. ✔

**Prioridad MoSCoW:** **Could**
**Score RICE:** Reach=400 · Impact=1 · Confidence=0.8 · Effort=1.7 → **(400×1×0.8)/1.7 = 188**
**Estimación:** **5 SP**
**Mapeo PRD:** NFR métricas de negocio (time-to-hire, conversión, NPS) · Entidades `APPLICATION`, `PIPELINE_STAGE`, `INTERVIEW`.

---

### US-09 · Comunicación automatizada por email basada en eventos

**Historia:**
Como **Recruiter**, quiero **que LTI envíe emails personalizados automáticamente cuando ocurren eventos del proceso (candidatura recibida, avance de etapa, rechazo)**, para **mantener informados a los candidatos sin redactar correos manualmente**.

**Descripción:**
El **Notification Service** (Node.js) consume eventos de Kafka (`application.created`, `stage.changed`, `application.rejected`) y envía emails transaccionales vía **AWS SES** usando plantillas personalizables por empresa. Cubre la funcionalidad de comunicación automatizada del PRD.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* que una `APPLICATION` cambia a `rejected`, *cuando* se emite el evento, *entonces* el candidato recibe un email de rechazo con la plantilla de la empresa en menos de 1 minuto.
- **CA2 (error de integración):** *Dado* que AWS SES devuelve un error temporal, *cuando* se intenta enviar, *entonces* el email se reintenta con backoff exponencial y, si agota los reintentos, se registra en una cola de fallos sin perder el evento.
- **CA3 (edge case — opt-out/GDPR):** *Dado* que un candidato solicitó no recibir comunicaciones, *cuando* se genera un evento, *entonces* no se le envía email, respetando sus preferencias.
- **CA4 (edge case — plantilla faltante):** *Dado* que una empresa no configuró plantilla para un evento, *cuando* este ocurre, *entonces* se usa una plantilla por defecto y se avisa al admin.

**Evaluación INVEST:**
- **I:** Depende de eventos de otras historias, pero es desarrollable con eventos mockeados. ✔
- **N:** Plantillas, canales y disparadores son negociables. ✔
- **V:** Reduce trabajo manual y mejora la experiencia del candidato. ✔
- **E:** Acotada al Notification Service. ✔
- **S:** Cabe en un sprint. ✔
- **T:** Envío, reintentos y opt-out verificables. ✔

**Prioridad MoSCoW:** **Should**
**Score RICE:** Reach=1500 · Impact=1 · Confidence=0.8 · Effort=1.7 → **(1500×1×0.8)/1.7 = 706**
**Estimación:** **5 SP**
**Mapeo PRD:** CU-1/CU-2/CU-3 (transversal) · Notification Service · AWS SES · NFR comunicación automatizada.

---

### US-10 · Búsqueda full-text de candidatos y ofertas

**Historia:**
Como **Recruiter**, quiero **buscar candidatos y ofertas por texto libre (skills, nombre, puesto) con resultados relevantes**, para **localizar rápidamente perfiles en una base creciente sin navegar manualmente**.

**Descripción:**
El **Search Service** (Python + Elasticsearch / AWS OpenSearch) indexa `CANDIDATE`, `APPLICATION` y `JOB_POSTING` y expone una búsqueda con ranking por relevancia, filtros (estado, oferta, score) y resaltado de coincidencias.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* el término "React senior", *cuando* el recruiter busca, *entonces* ve candidatos relevantes ordenados por relevancia en menos de 500 ms.
- **CA2 (sin resultados):** *Dado* un término sin coincidencias, *cuando* se busca, *entonces* se muestra "Sin resultados" con sugerencias por categoría o sinónimos.
- **CA3 (edge case — sincronización del índice):** *Dado* que se crea o actualiza una `APPLICATION`, *cuando* cambia, *entonces* el índice se actualiza de forma asíncrona y el documento es buscable en menos de 30 s.
- **CA4 (permisos/multi-tenant):** *Dado* un recruiter, *cuando* busca, *entonces* solo ve candidatos y ofertas de su propia empresa.

**Evaluación INVEST:**
- **I:** Independiente (mantiene su propio índice). ✔
- **N:** Motor y criterios de ranking negociables. ✔
- **V:** Acelera el trabajo diario sobre bases grandes. ✔
- **E:** Estimable. ✔
- **S:** **Al límite de "Small"** por la indexación inicial y la sincronización. ⚠
- **T:** Relevancia, latencia y permisos verificables. ✔

**Prioridad MoSCoW:** **Could**
**Score RICE:** Reach=400 · Impact=1 · Confidence=0.8 · Effort=2.6 → **(400×1×0.8)/2.6 = 123**
**Estimación:** **8 SP**
**Mapeo PRD:** NFR búsqueda full-text · Search Service / Elasticsearch · Entidades `CANDIDATE`, `APPLICATION`, `JOB_POSTING`.

---

### US-11 · Autenticación corporativa y SSO

**Historia:**
Como **Recruiter / HR Manager**, quiero **iniciar sesión de forma segura con email/contraseña o SSO de Google/Microsoft**, para **acceder a LTI sin gestionar otra credencial y con la seguridad que exige RRHH**.

**Descripción:**
El **Auth Service** (Node.js + JWT/OAuth2) gestiona login, emisión y validación de tokens, SSO con Google/Microsoft y el control de acceso por rol (`recruiter`/`manager`/`admin`) bajo un modelo **zero-trust**. Es el habilitador de acceso de toda la plataforma.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* un usuario con cuenta activa, *cuando* inicia sesión con SSO de Google, *entonces* obtiene un JWT válido y accede según su rol.
- **CA2 (error de credenciales):** *Dado* credenciales inválidas o un token expirado, *cuando* intenta acceder, *entonces* se deniega con 401 y se solicita re-autenticación.
- **CA3 (edge case — rol insuficiente):** *Dado* un usuario `recruiter`, *cuando* intenta una acción exclusiva de `manager` (aprobar una oferta), *entonces* el sistema deniega con 403.
- **CA4 (seguridad — fuerza bruta):** *Dado* múltiples intentos fallidos, *cuando* se supera el umbral, *entonces* la cuenta/IP se bloquea temporalmente y se registra el incidente.

**Evaluación INVEST:**
- **I:** Foundational e independiente. ✔
- **N:** Proveedores de SSO y política de contraseñas negociables. ✔
- **V:** Habilita el acceso seguro de todos los usuarios. ✔
- **E:** Patrón conocido y bien acotado. ✔
- **S:** Cabe en un sprint. ✔
- **T:** Flujos de autenticación y autorización verificables. ✔

**Prioridad MoSCoW:** **Must**
**Score RICE:** Reach=2500 · Impact=2 · Confidence=1.0 · Effort=2.6 → **(2500×2×1.0)/2.6 = 1923**
**Estimación:** **8 SP**
**Mapeo PRD:** NFR security by design, zero-trust · Auth Service · Entidad `USER` (`role`) · API Gateway (Kong).

---

### US-12 · Colaboración en tiempo real sobre candidaturas (comentarios y menciones)

**Historia:**
Como **Recruiter**, quiero **comentar y etiquetar a compañeros (@menciones) dentro de una candidatura con actualización en tiempo real**, para **decidir en equipo sin salir de LTI ni recurrir a email o chat externos**.

**Descripción:**
Comentarios y etiquetas asociados a una `APPLICATION`, con notificaciones instantáneas vía WebSockets (Notification Service) y avisos por mención al `USER` mencionado. Materializa la colaboración en tiempo real del PRD.

**Criterios de Aceptación (BDD):**
- **CA1 (happy path):** *Dado* dos usuarios viendo la misma candidatura, *cuando* uno añade un comentario, *entonces* el otro lo ve en menos de 5 s sin recargar.
- **CA2 (mención):** *Dado* que un recruiter escribe "@manager", *cuando* publica el comentario, *entonces* el manager mencionado recibe una notificación con enlace directo a la candidatura.
- **CA3 (error/permisos):** *Dado* un usuario de otra empresa, *cuando* intenta acceder a la candidatura, *entonces* se le deniega el acceso.
- **CA4 (edge case — edición/borrado):** *Dado* un comentario propio, *cuando* el autor lo edita o borra, *entonces* el cambio se refleja en tiempo real con marca de "editado" y traza de auditoría.

**Evaluación INVEST:**
- **I:** Depende de `APPLICATION` pero es desarrollable de forma aislada. ✔
- **N:** Formato de comentarios y notificaciones negociable. ✔
- **V:** Mejora la colaboración y la velocidad de decisión del equipo. ✔
- **E:** Bien acotada. ✔
- **S:** Cabe en un sprint. ✔
- **T:** Tiempo real, menciones y permisos verificables. ✔

**Prioridad MoSCoW:** **Should**
**Score RICE:** Reach=800 · Impact=1 · Confidence=0.8 · Effort=1.7 → **(800×1×0.8)/1.7 = 376**
**Estimación:** **5 SP**
**Mapeo PRD:** NFR colaboración en tiempo real · Notification Service (WebSockets) · Entidades `APPLICATION`, `USER`.

---

## 4. Product Backlog priorizado

Ordenado por nivel **MoSCoW** (Must → Should → Could) y, dentro de cada nivel, por **RICE** descendente.

| ID | User Story | MoSCoW | RICE | Story Points | Sprint sugerido |
|---|---|---|---|---|---|
| US-11 | Autenticación corporativa y SSO | Must | 1923 | 8 | Sprint 1 |
| US-02 | Recepción de candidaturas + portal del candidato en tiempo real | Must | 1231 | 8 | Sprint 1 |
| US-04 | Detección y neutralización de sesgos (IA equitativa) | Must | 882 | 8 | Sprint 2 |
| US-03 | Cribado automático de CV con IA y score explicable | Must | 698 | 13 | Sprint 2 |
| US-01 | Publicación multicanal de ofertas con aprobación interna | Must | 492 | 8 | Sprint 1 |
| US-05 | Gestión del pipeline de candidaturas por etapas | Should | 753 | 5 | Sprint 1 |
| US-09 | Comunicación automatizada por email basada en eventos | Should | 706 | 5 | Sprint 3 |
| US-07 | Feedback de entrevista independiente + consolidación | Should | 471 | 5 | Sprint 3 |
| US-12 | Colaboración en tiempo real sobre candidaturas | Should | 376 | 5 | Sprint 4 |
| US-06 | Programación colaborativa de entrevistas + calendario | Should | 369 | 8 | Sprint 3 |
| US-08 | Dashboard de métricas de negocio del funnel | Could | 188 | 5 | Sprint 4 |
| US-10 | Búsqueda full-text de candidatos y ofertas | Could | 123 | 8 | Sprint 4 |

**Justificación del orden:** el bloque **Must** se prioriza porque cubre el habilitador de acceso (US-11, autenticación, sin la cual nada es usable) y el corazón de la UVP: recibir candidatos (US-02), cribarlos con IA (US-03) y garantizar equidad/compliance (US-04), más el inicio del funnel con la publicación de ofertas (US-01). Dentro de Must, RICE ordena por valor/esfuerzo, pero **US-03 precede operativamente a US-04** en dependencia técnica aunque US-04 tenga mayor RICE (la equidad es bloqueante de compliance), por lo que ambas comparten el **Sprint 2**. US-01, US-02, US-05 y US-11 se concentran en el **Sprint 1** para tener un flujo end-to-end demostrable de *autenticar → publicar → aplicar → mover en pipeline*. El bloque **Should** (entrevistas, feedback, comunicación y colaboración) llega cuando ya hay candidatos avanzando por el funnel. El bloque **Could** (dashboard y búsqueda) cierra el ciclo midiendo el valor entregado y mejorando la productividad. La capacidad objetivo por sprint se mantiene en torno a **13-21 SP** para no desbordar al equipo.

**Won't (this release) — fuera de alcance de esta entrega:** tests y evaluaciones online integrados en el pipeline, módulo de analytics predictivo, módulo de diversidad e inclusión avanzado y el marketplace de integraciones de terceros. Son funcionalidades del PRD/Lean Canvas pospuestas a releases posteriores para acotar el MVP.

---

## 5. Experimentación de prompts

Se probaron tres estrategias de prompting para generar el backlog, ejecutadas y comparadas por un juez. A continuación, los prompts literales, la tabla del juez, el ganador y las conclusiones.

### 5.1 Prompts probados (literales)

**Prompt A — baseline (sin contexto):**

```
Genera User Stories para un sistema ATS (Applicant Tracking System) considerando diferentes tipos de usuarios y sus necesidades. Usa el formato "Como [rol], quiero [acción] para [beneficio]".
```

**Prompt B — rol + contexto PRD:**

```
Actúa como un Product Owner senior con experiencia en metodologías ágiles. A partir del siguiente PRD de LTI (un ATS), genera User Stories en formato "Como [rol], quiero [acción] para [beneficio]" con criterios de aceptación.

PRD:
<<contexto del PRD de LTI>>
```

**Prompt C — estructurado / optimizado:**

```
Actúa como un Product Owner senior y Business Analyst. A partir del PRD de LTI (casos de uso, modelo de datos y diagrama C4 adjuntos), genera entre 6 y 8 User Stories que cumplan los criterios INVEST.

Para CADA User Story incluye, con una PLANTILLA común:
- Título descriptivo
- Historia en formato "Como [rol], quiero [acción] para [beneficio]"
- 3 a 5 Criterios de Aceptación en formato BDD (Dado que / Cuando / Entonces), incluyendo al menos un happy path, un escenario de error y un edge case
- Evaluación contra INVEST (los 6 criterios)
- Prioridad MoSCoW (Must/Should/Could/Won't)
- Score RICE (Reach, Impact, Confidence, Effort -> RICE = R*I*C/E)
- Estimación en Story Points (Fibonacci: 1,2,3,5,8,13)
- Mapeo al caso de uso (CU-xx) y/o entidad del PRD de la que deriva

Después arma el Product Backlog en una tabla ordenada por prioridad MoSCoW + score RICE, e indica un sprint sugerido para cada historia.
```

### 5.2 Tabla comparativa del juez

| Criterio | A-baseline | B-rol-prd | C-estructurado |
|---|---|---|---|
| **Contexto del dominio (PRD)** | Nulo. ATS genérico sin referencia a LTI, su UVP, stack ni modelo de datos. Inventa roles plausibles pero no validados. | Alto. Trazable al PRD: épicas alineadas a CU-1/2/3, estados/enums reales (draft/published, applied/screening, ai_score), actores correctos. | Muy alto. Igual que B + referencia explícita a C4, microservicios (AI Screening Service, CV Parser/BERT/Bias Detector), Kafka event-driven, S3, zero-trust, WebSockets. |
| **Cumplimiento INVEST** | No cumple. Historias vagas, no negociables ni estimables ni testeables; sin verificación. | Implícito-parcial. Historias razonablemente independientes y valiosas, pero sin evaluación INVEST explícita ni chequeo de los 6 criterios. | Explícito y completo. Evalúa los 6 criterios (I/N/V/E/S/T) por historia, incluso señalando honestamente debilidades (US-03/US-06 al límite de "Small"). |
| **Calidad criterios BDD** | Inexistente. Ningún criterio de aceptación. | Listas planas de aceptación, coherentes pero NO Gherkin (sin Dado/Cuando/Entonces), sin escenarios de error/edge sistemáticos. | Excelente. BDD Dado/Cuando/Entonces con happy path + error (validación, integración externa, servicio caído) + edge case (idempotencia, duplicados, sesgo de anclaje, no-show) por historia. |
| **Cobertura del dominio** | Superficial pero amplia en roles. No cubre IA, sesgos, integraciones, calendario, feedback consolidado. | Amplia y profunda en los 3 CU (16 historias). Deja fuera Admin, métricas, NFR técnicos (lo declara). | Enfocada (8 historias por restricción 6-8) cubriendo los 3 CU + bias + portal candidato + NFR auditabilidad/zero-trust/NPS. Omite Auth y Search (lo declara). |
| **Priorización** | Ninguna. Solo agrupación por rol. | Ninguna. Agrupación por épica, sin orden de valor. | Rigurosa. MoSCoW + RICE (R*I*C/E) + Story Points Fibonacci + tabla ordenada + plan de 4 sprints balanceado por capacidad (~13 SP). |
| **Accionabilidad** | Baja. Sirve de checklist inicial, no es implementable. | Media-alta. Historias claras y trazables, listas para refinar; faltan estimación/orden para planificar sprint. | Alta. Backlog listo para sprint planning: secuencia, dependencias técnicas (US-03/US-04), objetivos de sprint y nota de re-priorización por compliance. |

### 5.3 Prompt ganador

**Ganador: C — estructurado.** (Texto literal en la sección 5.1, Prompt C.)

**Justificación:** La estrategia C-estructurado es la ganadora de forma inequívoca porque es la única que entrega un artefacto directamente accionable para un equipo ágil, no solo un listado de historias. Supera a las otras en los cinco ejes evaluados simultáneamente: (1) es la única con criterios de aceptación en formato BDD verdadero (Dado/Cuando/Entonces) y la única que exige y cumple la triada happy path + escenario de error + edge case, lo que produce criterios testeables y casos límite valiosos (idempotencia en publicación, sesgo de anclaje en feedback, fallo del Bias Detector que bloquea scores sin auditar, reintento asíncrono ante fallo de job board); (2) es la única que evalúa explícitamente los 6 criterios INVEST por historia, e incluso lo hace con honestidad crítica al admitir que US-03 y US-06 están al límite de "Small"; (3) aporta priorización accionable real combinando MoSCoW + RICE calculado con su fórmula + Story Points en Fibonacci + tabla ordenada + plan de sprints balanceado por capacidad con objetivos por sprint; (4) logra la mayor profundidad de trazabilidad al PRD, conectando historias con el diagrama C4, los microservicios concretos, NFR (zero-trust, auditabilidad, NPS, Kafka) y el modelo de datos real; (5) demuestra criterio de PO senior al gestionar dependencias técnicas (US-03/US-04) y proponer re-priorización si la equidad es bloqueante de compliance. B es sólida y bien trazada al PRD, pero se queda en criterios de aceptación planos sin BDD, sin INVEST explícito y sin ninguna priorización ni estimación, por lo que no es planificable. A es el baseline esperado: amplio en roles pero genérico, sin contexto, sin criterios, sin INVEST y sin priorización.

### 5.4 Conclusiones — por qué fue efectivo el prompt ganador

Lo que hizo efectivo al prompt ganador (C) fue la combinación de cuatro palancas de ingeniería de prompts, cuya ausencia explica la degradación progresiva en B y A:

1. **ROL + DOBLE PERSPECTIVA:** Asignar "Product Owner senior + Business Analyst" (no solo PO como en B) activó tanto la mirada de valor/priorización como la de análisis de requisitos, escenarios negativos y trazabilidad técnica. El rol por sí solo (B) ya elevó la calidad sobre el baseline (A), confirmando que el rol es la primera palanca de mayor impacto.

2. **CONTEXTO DE PRD INYECTADO Y RICO:** A falló por no tener contexto (produjo un ATS genérico). B y C, al recibir el PRD (casos de uso, entidades, enums, NFR, stack), generaron historias trazables y realistas. C añadió referencia al C4 y microservicios, lo que produjo edge cases técnicamente fundamentados (idempotencia, reintentos, fallback de servicios). Conclusión: la calidad del backlog está acotada superiormente por la calidad y especificidad del contexto provisto.

3. **RESTRICCIONES EXPLÍCITAS Y MEDIBLES:** C pidió de forma imperativa "cumplir INVEST", "3-5 criterios BDD con al menos un happy path, un error y un edge case", "MoSCoW", "RICE con fórmula", "Story Points Fibonacci" y "mapeo a CU/entidad". El modelo cumple lo que se le exige de forma verificable: cada restricción explícita se materializó en la salida. Lo que no se pide, no aparece (B no incluyó BDD ni priorización porque el prompt no lo exigía).

4. **FORMATO/PLANTILLA FIJA + ARTEFACTO DE SALIDA DEFINIDO:** Imponer una plantilla común por historia y exigir "arma el Product Backlog en una tabla ordenada por MoSCoW+RICE con sprint sugerido" transformó una lista de historias en un artefacto de planificación consumible. La estructura forzada también produjo consistencia y comparabilidad entre historias.

**Conclusión transversal:** el salto de calidad no es lineal sino acumulativo. Rol (B) da el mayor salto sobre baseline; las restricciones explícitas de formato/metodología (C) son las que convierten un buen listado en un backlog accionable y auditable. Lección práctica: para generar backlog, especificar el ARTEFACTO de salida y las RESTRICCIONES METODOLÓGICAS (INVEST, BDD, MoSCoW, RICE) es tan importante como dar buen contexto; un límite acotado de historias (6-8) además fuerza priorización y evita dilución. Riesgo a vigilar incluso en C: los valores RICE son estimaciones subjetivas sin datos reales y algunas historias grandes (ML/integraciones) requerirían desglose antes de un sprint real.

---

## 6. Tickets de trabajo

Se elige la User Story de mayor prioridad del **pipeline de candidaturas**, que es la que arranca el funnel y tiene el RICE más alto del backlog: **US-02 · Recepción de candidaturas y portal del candidato en tiempo real** (Must, RICE 1231, 8 SP). Se desglosa en tickets técnicos accionables.

---

**TCK-01 · [Modelo de datos] Migración de `CANDIDATE` y `APPLICATION` con constraint anti-duplicado**
*Descripción técnica:* Crear migración PostgreSQL (AWS RDS, Database per Service del Candidate Service) para las tablas `CANDIDATE` y `APPLICATION` con sus enums (`status`), FKs (`candidate_id`, `job_id`, `stage_id`) y un **unique constraint** sobre `(candidate_id, job_id)`. Índice sobre `job_id` para listados.
*Criterios de aceptación:* La migración crea ambas tablas y enums; aplicar la misma candidatura dos veces viola el constraint; rollback disponible.
*Dependencias:* Ninguna (base del resto).

---

**TCK-02 · [Backend/API] Almacenamiento de CV en S3 con URL firmada**
*Descripción técnica:* Endpoint en Candidate Service (Python/FastAPI) que valida el archivo (PDF/DOCX, ≤ 10 MB), lo sube a un bucket S3 cifrado y persiste `resume_url`. Generación de **pre-signed URLs** para subida/descarga.
*Criterios de aceptación:* Un CV válido se almacena en S3 cifrado y devuelve `resume_url`; archivo > 10 MB o formato no soportado se rechaza con 422; la URL firmada expira.
*Dependencias:* TCK-01.

---

**TCK-03 · [Backend/API] Endpoint de creación de candidatura + emisión de evento Kafka**
*Descripción técnica:* `POST /applications` que valida payload, crea la `CANDIDATE` (si no existe) y la `APPLICATION` en `status=applied`, y publica un evento `application.created` en Kafka (AWS MSK) para disparar el cribado IA (US-03). API versionada y documentada (OpenAPI).
*Criterios de aceptación:* Una solicitud válida crea la candidatura y emite el evento; payload inválido devuelve 422; duplicado devuelve 409 con el estado existente.
*Dependencias:* TCK-01, TCK-02.

---

**TCK-04 · [Backend/API] Servicio de actualización de estado en tiempo real (WebSocket)**
*Descripción técnica:* En Notification Service (Node.js), canal WebSocket que emite cambios de `status`/`stage_id` de una `APPLICATION` al portal del candidato, consumiendo eventos Kafka de cambio de etapa.
*Criterios de aceptación:* Un cambio de estado se propaga al cliente suscrito en < 5 s; reconexión automática ante caída; solo el candidato propietario recibe sus eventos.
*Dependencias:* TCK-03.

---

**TCK-05 · [Frontend] Formulario de aplicación y pantalla de estado en el portal del candidato**
*Descripción técnica:* En la SPA Next.js + React, formulario de aplicación (datos + subida de CV con barra de progreso) y vista "Estado de mi candidatura" suscrita al WebSocket de TCK-04. Manejo de errores de validación inline.
*Criterios de aceptación:* El candidato puede aplicar, ve confirmación con estado inicial; errores de tamaño/formato se muestran inline; el estado se actualiza en vivo sin recargar.
*Dependencias:* TCK-02, TCK-03, TCK-04.

---

**TCK-06 · [NFR — Seguridad] Validación, antivirus y cifrado del flujo de CV**
*Descripción técnica:* Escaneo antivirus del archivo subido antes de persistir, sanitización del payload, cifrado en tránsito (TLS) y en reposo (S3 SSE), y aplicación de **zero-trust** entre Candidate Service y Notification Service (mTLS/JWT). Rate limiting en Kong para el endpoint público de aplicación.
*Criterios de aceptación:* Un archivo con firma de malware se rechaza y registra; el tráfico inter-servicio exige token válido; rate limiting bloquea abuso del endpoint público.
*Dependencias:* TCK-02, TCK-03.

---

**TCK-07 · [NFR — Rendimiento] Caché de estado y carga de listados con Redis**
*Descripción técnica:* Cachear en Redis (AWS ElastiCache) el último estado de candidatura para servir la pantalla del portal con baja latencia e invalidar la caché en cada cambio de etapa. Paginación de listados de candidaturas por oferta.
*Criterios de aceptación:* La consulta de estado responde en < 300 ms con caché caliente; la caché se invalida en cada cambio; listados paginados estables bajo carga.
*Dependencias:* TCK-03, TCK-04.

---

**TCK-08 · [Testing] Suite de pruebas E2E e idempotencia del flujo de aplicación**
*Descripción técnica:* Pruebas unitarias de validación, de integración del endpoint + S3 + Kafka, y E2E (aplicar → recibir confirmación → ver cambio de estado en vivo). Test específico de **idempotencia/duplicado** y de propagación WebSocket.
*Criterios de aceptación:* Cobertura ≥ 80% del flujo; test de duplicado verifica el 409; test E2E verifica actualización en vivo; pipeline CI en verde.
*Dependencias:* TCK-01 a TCK-07.

---

## 7. Estimación de tickets (extra)

Estimación en **Story Points (Fibonacci)** vía **Planning Poker** para los tickets de US-02.

| Ticket | Título | Story Points | Justificación |
|---|---|---|---|
| TCK-01 | Migración `CANDIDATE`/`APPLICATION` + constraint | 2 | Esquema bien definido en el PRD; trabajo de migración acotado y conocido. |
| TCK-02 | Almacenamiento de CV en S3 + URL firmada | 3 | Integración S3 estándar con validación de archivo; complejidad media. |
| TCK-03 | Endpoint de candidatura + evento Kafka | 3 | Lógica de creación + idempotencia + publicación de evento; patrón conocido. |
| TCK-04 | Actualización en tiempo real (WebSocket) | 5 | Conexiones persistentes, suscripción por usuario y consumo Kafka añaden complejidad. |
| TCK-05 | Formulario y pantalla de estado (frontend) | 3 | UI con subida de archivo y suscripción en vivo; esfuerzo moderado. |
| TCK-06 | Seguridad: antivirus, cifrado, zero-trust, rate limit | 3 | Varias piezas transversales pero con herramientas estándar. |
| TCK-07 | Rendimiento: caché Redis + paginación | 2 | Patrón de caché conocido con invalidación acotada. |
| TCK-08 | Testing E2E + idempotencia | 3 | Cobertura amplia del flujo y escenarios límite; configuración de CI. |
| | **Total US-02** | **24 SP** | La suma de tickets (24 SP) supera la estimación high-level de la historia (8 SP), señal típica de que la US-02 es en realidad una **épica**: confirma la recomendación de desglosar historias grandes antes del sprint. Recomendación: priorizar TCK-01→TCK-05 (flujo mínimo viable) en el Sprint 1 y diferir TCK-06/07 a hardening si la capacidad lo exige. |

---

*Documento generado como parte del ejercicio de diseño del Módulo 4 — LIDR.*