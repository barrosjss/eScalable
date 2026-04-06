# 🚦 Rate Limit 429 Kommo ↔ Dapta — Solución Nativa

> **Stack usado:** Solo Kommo + Dapta. Sin herramientas externas. Sin costos adicionales.

---

## 📋 Índice

1. [Diagnóstico del Problema](#diagnóstico)
2. [Flujo Actual — Por qué falla](#flujo-actual)
3. [La Solución: Campañas de Dapta como Buffer](#la-solución)
4. [Flujo Propuesto — Arquitectura Nueva](#flujo-propuesto)
5. [Implementación Paso a Paso](#implementación)
6. [Configuración del Flow en Dapta](#configuración-del-flow)
7. [Configuración de la Campaña](#configuración-de-la-campaña)

---

## Diagnóstico

### El límite real de Kommo

La API de Kommo permite **máximo 7 requests por segundo**. Si se excede ese límite responde con `429 Too Many Requests`.

### Por qué el flujo actual falla

Cuando varios leads pasan a la etapa `Carmen 1` al mismo tiempo, **cada webhook de Kommo lanza un flujo de Dapta de forma paralela e independiente**. Cada flujo hace:

1. `GET /leads/{id}` → 1 request
2. `GET /contacts/{id}` → 1 request

Si entran **8 leads simultáneos**, Dapta intenta hacer **16 requests en menos de 1 segundo**, rompiendo el límite de 7/s.

```mermaid
sequenceDiagram
    participant K as Kommo
    participant D as Dapta (Flujo Actual)
    participant KAPI as Kommo API

    Note over K: 10 leads pasan a Carmen 1 al mismo tiempo

    par 10 flujos en paralelo
        K->>D: webhook lead_001
        K->>D: webhook lead_002
        K->>D: webhook lead_003
        K->>D: webhook lead_004..010
    end

    par Todos hacen requests simultáneos
        D->>KAPI: GET /leads/001
        D->>KAPI: GET /contacts/001
        D->>KAPI: GET /leads/002
        D->>KAPI: GET /contacts/002
        D->>KAPI: ...más requests...
    end

    KAPI-->>D: ✅ 200 OK (primeros 7)
    KAPI-->>D: ❌ 429 Too Many Requests
    Note over D: 💥 La cadena colapsa
```

---

## La Solución

### Campañas de Dapta como Buffer Nativo

Dapta tiene un sistema de **Campañas de Voz** con lógica de batch processing incorporada:

> *"Dapta processes contacts in batches rather than all at once. Within each batch, contacts are called **sequentially at a fixed rate of 1 call every 3 seconds**."*
> — [Dapta Docs: Call Logic & Limits](https://docs.dapta.ai/ai-voice-agents/how-to-create-your-first-campaign-in-dapta/call-logic-and-limits)

**En lugar de que el flujo de Dapta haga la llamada directamente, el flujo solo agrega el lead a una Campaña.** La campaña se encarga de hacer las llamadas de forma controlada, respetando el rate limit de Kommo.

### Por qué esto resuelve el problema

| Concepto | Flujo Actual (Roto) | Solución con Campaña |
|----------|---------------------|----------------------|
| **Trigger** | Webhook → llamada inmediata | Webhook → agregar a cola |
| **Concurrencia** | N flujos en paralelo | Siempre 1 contacto a la vez |
| **Rate de requests a Kommo** | N × 2 req/s simultáneos | 1 req cada 3 segundos (máx ~0.33/s) |
| **Riesgo de 429** | ❌ Alto cuando N > 3 | ✅ Nunca (muy por debajo del límite) |
| **Herramientas extra** | — | Ninguna |

---

## Flujo Propuesto

### Vista General de la Arquitectura

```mermaid
graph TB
    subgraph Kommo CRM
        PIPE[Pipeline] -->|Lead pasa a Carmen 1| WH[Webhook Trigger]
    end

    subgraph Dapta - Flow Studio
        WH -->|Recibe el lead_id| FL[Flujo: Recolector]
        FL --> GL[getleadinfo<br/>GET /leads/:id]
        GL --> GC[getcontactinfo<br/>GET /contacts/:id]
        GC --> SF[savefields<br/>extrae teléfono]
        SF --> ATC[Add Contact To Campaign<br/>📦 Encola el lead]
    end

    subgraph Dapta - Campaña Carmen 1
        ATC -->|Agrega a la cola| CAMP[Campaña Activa]
        CAMP -->|1 llamada cada 3 segundos| CALL[📞 Llamada de Seguimiento]
    end

    style Kommo CRM fill:#1e3a5f,color:#fff
    style Dapta - Flow Studio fill:#1a4731,color:#fff
    style Dapta - Campaña Carmen 1 fill:#4a1942,color:#fff
```

### Flujo Secuencial — Cómo opera el Gotero

```mermaid
sequenceDiagram
    participant K as Kommo
    participant F as Dapta Flow<br/>(Recolector)
    participant KAPI as Kommo API
    participant C as Campaña Dapta
    participant LEAD as Lead

    Note over K: 10 leads pasan a Carmen 1 al mismo tiempo

    par 10 flujos en paralelo (solo recolectan info)
        K->>F: webhook lead_001
        K->>F: webhook lead_002
        K->>F: webhook lead_003..010
    end

    Note over F,KAPI: El flujo hace 2 requests por lead<br/>pero son livianos y rápidos

    F->>KAPI: GET /leads/001
    KAPI-->>F: ✅ 200 info del lead
    F->>KAPI: GET /contacts/001
    KAPI-->>F: ✅ 200 teléfono
    F->>C: Add Contact To Campaign (teléfono, nombre)
    Note over C: Lead 001 en cola ✅

    F->>KAPI: GET /leads/002
    KAPI-->>F: ✅ 200
    F->>KAPI: GET /contacts/002
    KAPI-->>F: ✅ 200
    F->>C: Add Contact To Campaign
    Note over C: Lead 002 en cola ✅

    Note over C: La Campaña procesa 1 lead cada 3 segundos

    C->>LEAD: 📞 Llamada lead_001 (t=0s)
    C->>LEAD: 📞 Llamada lead_002 (t=3s)
    C->>LEAD: 📞 Llamada lead_003 (t=6s)
    C->>LEAD: 📞 Llamada lead_004..010 (t=9s...)
```

---

## Implementación

### Paso 1 — Crear la Campaña en Dapta

Antes de modificar el flujo, necesitas tener una Campaña configurada:

1. Ve a **AI Voice Agents → Campaigns**
2. Crea una nueva campaña: `Carmen 1 Seguimiento`
3. Asigna el **Agente de Voz** correcto
4. Configura el **Schedule** (horario en que se permiten las llamadas)
5. En **Advanced Settings**:
   - `Batch size`: 10–20 (empieza pequeño)
   - `Max attempts per contact`: 3
   - `Attempts per day`: 1
6. Activa la campaña

> ⚠️ La campaña debe estar en estado **Running** o **Scheduled** para recibir contactos desde el flujo.

---

### Paso 2 — Rediseñar el Flujo en Flow Studio

El flujo actual dispara la llamada directamente (`dapta_phone_call`). Hay que cambiarlo para que **solo agregue el contacto a la campaña**.

```mermaid
flowchart TD
    A[🔔 Trigger: Webhook Kommo] --> B[saveleadid\nextrae lead_id]
    B --> C{¿lead_id existe?}
    C -->|No| Z[❌ Stop]
    C -->|Sí| D[getleadinfo\nGET /leads/:id]
    D --> E[savecontactid\nextrae contact_id]
    E --> F[getcontactinfo\nGET /contacts/:id]
    F --> G{¿Respuesta OK?}
    G -->|Error| H[⚠️ Log error y Stop]
    G -->|✅ OK| I[savefields\nextrae teléfono y nombre]
    I --> J[verify_phone_number\nvalida formato]
    J --> K{¿Teléfono válido?}
    K -->|No| H
    K -->|Sí| L[📦 Add Contact To Campaign\n'Carmen 1 Seguimiento']

    style A fill:#2196F3,color:#fff
    style L fill:#4CAF50,color:#fff
    style H fill:#f44336,color:#fff
    style Z fill:#9E9E9E,color:#fff
```

**El nodo que cambia:**

| Nodo Anterior | Nodo Nuevo |
|---------------|------------|
| `dapta_phone_call` | `Add Contact To Campaign` |
| Hace la llamada inmediatamente | Agrega el lead a la cola de la campaña |

---

## Configuración del Flow

### Cómo agregar el nodo "Add Contact To Campaign"

En Flow Studio:

1. Abre el flujo existente (el que recibe el webhook de Kommo)
2. Elimina (o desconecta) el nodo `dapta_phone_call`
3. En el panel de Templates, busca: **"Add Contacts To Campaign"**
4. Arrastra el nodo al flujo y conéctalo después de `verify_phone_number`

### Configuración del nodo

```
Nodo: Add Contact To Campaign
─────────────────────────────
Campaign Name:   Carmen 1 Seguimiento      ← La campaña que creaste
Phone Number:    {{savefields.telefono}}   ← El teléfono guardado
Contact Name:    {{savefields.nombre}}     ← El nombre del lead
External ID:     {{saveleadid.lead_id}}    ← ID del lead en Kommo (útil para tracking)
```

---

## Configuración de la Campaña

### Parámetros recomendados

```
Campaña: Carmen 1 Seguimiento
══════════════════════════════════════════════

BÁSICOS
  Agente:           Carmen (Voice Agent)
  Timezone:         America/Mexico_City (o el que corresponda)

SCHEDULE
  Calling Days:     Weekdays (Lun–Vie)
  Horario:          9:00 AM – 7:00 PM

ADVANCED SETTINGS
  Batch size:       10
    └── Dapta llama a 10 leads, espera respuestas, sigue con los siguientes 10
  Max Attempts:     3
    └── Si no contesta, intenta hasta 3 veces en días distintos
  Attempts per day: 1
    └── No molesta al mismo lead más de 1 vez al día

RATE RESULTANTE
  1 llamada cada 3 segundos = ~20 llamadas/minuto
  Muy por debajo del límite de Kommo (7 req/s)
```

### Comparativa de Rate

```mermaid
graph LR
    subgraph Límite Kommo API
        L[7 requests/segundo]
    end
    subgraph Flujo Actual Roto
        R1[10 leads × 2 req = 20 req/s ❌]
    end
    subgraph Solución con Campaña
        R2[1 llamada cada 3s = 0.33 req/s ✅]
    end

    style L fill:#333,color:#fff
    style R1 fill:#c62828,color:#fff
    style R2 fill:#2e7d32,color:#fff
```

---

## Resultado Final

```mermaid
graph TD
    K[🔔 Kommo: Lead pasa a Carmen 1]
    K --> F[Dapta Flow\nRecolecta info del lead]
    F -->|GET lead + contact| KAPI[Kommo API\n✅ Solo 2 req por lead]
    F --> Q[📦 Campaña Dapta\nCola de llamadas]
    Q -->|1 contacto cada 3s| C1[📞 Llamada Lead 1]
    Q -->|3s después| C2[📞 Llamada Lead 2]
    Q -->|3s después| C3[📞 Llamada Lead 3]
    Q -->|...| CN[📞 Llamada Lead N]

    style K fill:#1565C0,color:#fff
    style F fill:#1B5E20,color:#fff
    style KAPI fill:#4A148C,color:#fff
    style Q fill:#E65100,color:#fff
```

### ¿Qué pasa si llegan 50 leads a la vez?

| Etapa | Comportamiento |
|-------|----------------|
| **Webhook → Flow** | 50 flujos corren en paralelo (solo leen info del lead) |
| **GET lead + contact** | ~100 requests distribuidos en pocos segundos — pueden dispararse rápido pero son operaciones de lectura livianas |
| **Add to Campaign** | Los 50 se agregan a la cola de la campaña al instante |
| **Campaña ejecuta** | 1 llamada cada 3 segundos → 50 llamadas en ~2.5 minutos, sin ningún 429 |

> 💡 **Si el volumen es muy alto** (50+ leads en segundos), considera reducir el `Batch size` a 5 para dar más tiempo entre lotes.

---

## Referencias

- [Dapta Docs: Add contacts to a campaign via Flow Studio](https://docs.dapta.ai/ai-voice-agents/how-to-create-your-first-campaign-in-dapta/add-contacts-to-a-campaign-via-flow-studio)
- [Dapta Docs: Call Logic & Limits](https://docs.dapta.ai/ai-voice-agents/how-to-create-your-first-campaign-in-dapta/call-logic-and-limits)
- [Kommo Docs: API Rate Limits](https://developers.kommo.com/docs/limitations)

---

*Documentado: Abril 2026 | eScalable Automatizaciones*
