# 🚦 Solución al Rate Limit 429: Kommo → Dapta

> **Stack:** Solo Kommo + Dapta. Sin herramientas externas. Sin costos adicionales.

---

## El Problema Central

La API de Kommo permite **máximo 7 requests por segundo**. Si se excede, responde con `429 Too Many Requests` y el flujo colapsa completamente.

Cuando Kommo dispara un webhook (por ejemplo, cuando un lead pasa a la etapa _Carmen 1_), **Dapta lanza un flujo independiente por cada lead de forma paralela**. Si llegan 10 leads al mismo tiempo, hay 10 flujos corriendo en paralelo, cada uno intentando llamar a la Kommo API al mismo tiempo.

**Eso rompe el límite.**

```
10 leads simultáneos × 2 GET requests (lead + contact) = 20 req/s  ❌  Límite: 7 req/s
```

---

## Por Qué Fallan Los Enfoques Parciales

### ❌ Intento 1 — Flujo hace GETs y luego llama directamente

```
Webhook (×10 paralelo) → getleadinfo → getcontactinfo → 📞 llamada (×10 en paralelo)
```

**Resultado:** 20 requests simultáneos → 429 en getleadinfo o getcontactinfo.

---

### ❌ Intento 2 — Flujo hace GETs y encola en Campaña

Esta fue la primera corrección: mover la llamada de voz a una Campaña para que procese secuencialmente. Pero el `getleadinfo` **sigue estando en el flujo del webhook**, que aún corre en paralelo:

```
Webhook (×10 paralelo) → getleadinfo ❌ 429 → ... → Add to Campaign
```

**Resultado:** El error se desplazó un nodo atrás, pero el cuello de botella persiste porque los GETs a Kommo siguen siendo concurrentes.

```mermaid
sequenceDiagram
    participant K as Kommo
    participant F as "Dapta Flow (×10 en paralelo)"
    participant KAPI as Kommo API

    Note over K: 10 leads entran al mismo tiempo

    par 10 flujos simultáneos
        F->>KAPI: GET /leads/001 ← t=0s
        F->>KAPI: GET /leads/002 ← t=0s
        F->>KAPI: GET /leads/003 ← t=0s
        F->>KAPI: GET /leads/004..010 ← t=0s
    end

    KAPI-->>F: ✅ 200 OK (primeros 7)
    KAPI-->>F: ❌ 429 Too Many Requests (8, 9, 10)
    Note over F: 💥 Flow cancelado — savecontactid falla en cascada
```

---

## ✅ La Solución Definitiva

**Regla fundamental:** Ningún request a la Kommo API puede ocurrir dentro del flujo del webhook, porque ese flujo es intrínsecamente paralelo.

La solución es dividir la responsabilidad en dos etapas completamente separadas:

| Etapa                            | Flujo               | Naturaleza               | Toca Kommo API    |
| -------------------------------- | ------------------- | ------------------------ | ----------------- |
| **1. Recepción**                 | Flujo del Webhook   | Paralelo (N simultáneos) | ❌ Nunca          |
| **2. Enriquecimiento + Llamada** | Flujo de la Campaña | Secuencial (1 cada 3s)   | ✅ Sí, controlado |

El **Flujo del Webhook** solo extrae el `lead_id` del body y lo encola en la Campaña como `External ID`. Cero peticiones a Kommo.

La **Campaña de Dapta** procesa un contacto a la vez, con 3 segundos entre cada uno. Ahí sí se hace el GET a Kommo — de forma secuencial, nunca superando 1 req/s.

---

## Flujo Completo End-to-End

Este es el recorrido completo desde que Kommo dispara el evento hasta que se realiza la llamada:

```mermaid
flowchart TD
    subgraph KOMMO ["🔵 Kommo CRM"]
        PL["Pipeline\nLead pasa a etapa Carmen 1"]
        PL -->|"Dispara webhook\n(solo manda lead_id)"| WH["📡 Webhook POST\na Dapta"]
    end

    subgraph FLOW ["🟢 Dapta — Flujo del Webhook\n(corre en paralelo, N veces)"]
        WH --> SL["saveleadid\nExtrae lead_id del body"]
        SL --> CHK{"¿lead_id\nexiste?"}
        CHK -->|"No"| STOP["❌ Stop"]
        CHK -->|"Sí"| ATC["📦 Add Contact To Campaign\n──────────────────────\nPhone: +10000000000 (placeholder)\nContact Name: Lead lead_id\nExternal ID: lead_id\nCampaña: Carmen 1 Seguimiento"]
    end

    subgraph QUEUE ["🟠 Campaña Dapta — Cola de Espera"]
        ATC -->|"Agrega a la cola"| Q["📋 Cola de Contactos\n[lead_001, lead_002, lead_003...]"]
        Q -->|"Procesa 1 cada 3 segundos"| NEXT["▶ Siguiente contacto"]
    end

    subgraph CAMPFLOW ["🟣 Dapta — Flujo de la Campaña\n(corre SECUENCIALMENTE, 1 a la vez)"]
        NEXT --> GL["getleadinfo\nGET /leads/:external_id\n→ Kommo API ✅"]
        GL --> SCI["savecontactid\nExtrae contact_id del lead"]
        SCI --> GC["getcontactinfo\nGET /contacts/:contact_id\n→ Kommo API ✅"]
        GC --> SF["savefields\nExtrae teléfono y nombre real"]
        SF --> VP{"¿Teléfono\nválido?"}
        VP -->|"No"| ERR["⚠️ Log y Stop"]
        VP -->|"Sí"| CALL["📞 Llamada de Voz\ncon datos completos del lead"]
    end

    style KOMMO fill:#1e3a5f,color:#fff
    style FLOW fill:#1a4731,color:#fff
    style QUEUE fill:#4a2800,color:#fff
    style CAMPFLOW fill:#3b0764,color:#fff
    style STOP fill:#4a0000,color:#fff
    style ERR fill:#4a0000,color:#fff
    style CALL fill:#14532d,color:#fff
    style ATC fill:#92400e,color:#fff
```

### Cómo se ve el rate en la práctica (10 leads simultáneos)

```mermaid
sequenceDiagram
    participant K as Kommo
    participant F as "Dapta Webhook Flow (×10)"
    participant Q as "Campaña — Cola"
    participant KAPI as Kommo API
    participant LEAD as Lead

    Note over K: 10 leads pasan a Carmen 1 al mismo tiempo

    par 10 flujos en paralelo — SIN tocar Kommo API
        K->>F: webhook lead_001 → extrae lead_id → Add to Campaign ✅
        K->>F: webhook lead_002 → extrae lead_id → Add to Campaign ✅
        K->>F: webhook lead_003..010 → Add to Campaign ✅
    end

    Note over Q: Cola lista: [001, 002, 003, ..., 010]

    Q->>KAPI: GET /leads/001 (t=0s) ✅
    Q->>KAPI: GET /contacts/001 (t=0s) ✅
    Q->>LEAD: 📞 Llamada lead_001 (t=0s)

    Q->>KAPI: GET /leads/002 (t=3s) ✅
    Q->>KAPI: GET /contacts/002 (t=3s) ✅
    Q->>LEAD: 📞 Llamada lead_002 (t=3s)

    Note over KAPI: Máx 2 req cada 3s = 0.66 req/s
    Note over KAPI: ✅ Límite de Kommo: 7 req/s — nunca se supera
```

---

## Comparativa: Antes vs. Después

|                            | ❌ Flujo Roto                | ✅ Solución Definitiva           |
| -------------------------- | ---------------------------- | -------------------------------- |
| **Quién hace GET a Kommo** | Flujo del webhook (paralelo) | Flujo de la campaña (secuencial) |
| **Requests simultáneos**   | N × 2 al mismo tiempo        | Máximo 2 cada 3 segundos         |
| **Rate máximo**            | 20+ req/s con 10 leads       | 0.66 req/s siempre               |
| **Riesgo de 429**          | ❌ Cualquier pico lo rompe   | ✅ Imposible superarlo           |
| **Herramientas extra**     | —                            | Ninguna                          |

---

## Implementación

### Paso 1 — Crear la Campaña en Dapta

1. Ve a **AI Voice Agents → Campaigns → Nueva Campaña**
2. Nombre: `Carmen 1 Seguimiento`
3. Asigna el **Agente de Voz** (Carmen)
4. Configura el **Schedule** (horario permitido para llamar)
5. En **Advanced Settings**:
   - `Batch size`: `10` (procesa de a 10, luego espera confirmación)
   - `Max attempts per contact`: `3`
   - `Attempts per day`: `1`
6. **Activa la campaña** → debe quedar en estado `Running` o `Scheduled`

> ⚠️ Si la campaña no está activa, el nodo "Add Contact To Campaign" recibirá un error.

---

### Paso 2 — Flujo del Webhook (el liviano)

Este flujo debe quedar con **solo 3 nodos**:

```
Trigger (Webhook) → saveleadid → Add Contact To Campaign
```

**Configuración del nodo `Add Contact To Campaign`:**

```
Campaign Name:  Carmen 1 Seguimiento
Phone Number:   +10000000000               ← placeholder, el flujo de campaña lo reemplaza
Contact Name:   Lead {{saveleadid.lead_id}}
External ID:    {{saveleadid.lead_id}}     ← este es el dato que importa
```

> 💡 El `External ID` es el puente entre los dos flujos. El flujo de la campaña lo usa para hacer el GET correcto a Kommo.

**Eliminar o desconectar:**

- `getleadinfo` ← fuera del webhook flow
- `getcontactinfo` ← fuera del webhook flow
- `savecontactid` ← fuera del webhook flow
- `dapta_phone_call` ← fuera completamente

---

### Paso 3 — Flujo de la Campaña (el completo)

Este flujo corre de forma **secuencial y controlada** cada vez que la campaña procesa un contacto de la cola. Es aquí donde van los GETs a Kommo porque corren 1 a la vez, nunca en paralelo.

```mermaid
flowchart TD
    T["🎯 Trigger: Campaign\n─────────────────────\nRecibe: external_id = lead_id de Kommo\n(el que guardamos en Add Contact To Campaign)"]

    T --> GL["🔍 getleadinfo\n─────────────────────\nGET /api/v4/leads/:external_id\n→ Kommo API"]

    GL --> GL_CHK{"¿Respuesta OK?\n(status 200)"}
    GL_CHK -->|"❌ Error / 404"| ERR1["⛔ Stop\nLead no encontrado"]
    GL_CHK -->|"✅ OK"| SCI

    SCI["💾 savecontactid\n─────────────────────\nExtrae de la respuesta:\ncontact_id = _embedded.contacts[0].id"]

    SCI --> SCI_CHK{"¿contact_id\nexiste?"}
    SCI_CHK -->|"❌ Nulo"| ERR2["⛔ Stop\nSin contacto vinculado"]
    SCI_CHK -->|"✅ Existe"| GC

    GC["🔍 getcontactinfo\n─────────────────────\nGET /api/v4/contacts/:contact_id\n→ Kommo API"]

    GC --> GC_CHK{"¿Respuesta OK?\n(status 200)"}
    GC_CHK -->|"❌ Error"| ERR3["⛔ Stop\nContacto no accesible"]
    GC_CHK -->|"✅ OK"| SF

    SF["💾 savefields\n─────────────────────\nExtrae de la respuesta:\ntelefono = custom_fields_values\n  [field_code=PHONE].values[0].value\nnombre = name"]

    SF --> SF_CHK{"¿Teléfono\nexiste y es válido?"}
    SF_CHK -->|"❌ Vacío / inválido"| ERR4["⛔ Stop\nSin teléfono real"]
    SF_CHK -->|"✅ Válido"| CALL

    CALL["📞 Dapta Phone Call\n─────────────────────\nLlama a: savefields.telefono\nAgente: Carmen\nNombre del lead: savefields.nombre"]

    CALL --> DONE["✅ Llamada iniciada\nDapta maneja la conversación"]

    style T fill:#1565C0,color:#fff
    style GL fill:#4527A0,color:#fff
    style SCI fill:#4527A0,color:#fff
    style GC fill:#4527A0,color:#fff
    style SF fill:#1B5E20,color:#fff
    style CALL fill:#E65100,color:#fff
    style DONE fill:#2E7D32,color:#fff
    style ERR1 fill:#B71C1C,color:#fff
    style ERR2 fill:#B71C1C,color:#fff
    style ERR3 fill:#B71C1C,color:#fff
    style ERR4 fill:#B71C1C,color:#fff
```

**Lo que pasa en cada iteración cuando todo va bien:**

La campaña toma el siguiente contacto de la cola y arranca el flujo. Lo primero que tiene disponible es el `external_id`, que no es más que el `lead_id` que el webhook guardó. Con ese número le pregunta a Kommo: *"dame todo lo que sabes de este lead"*. Kommo responde con la ficha completa del deal, y dentro de esa respuesta viene el ID del contacto vinculado.

Con ese `contact_id` en mano, hace una segunda pregunta a Kommo: *"dame la información de este contacto"*. Kommo devuelve el perfil completo — nombre, teléfono, campos personalizados. El flujo extrae el teléfono real y el nombre del lead de esa respuesta.

Ya con el teléfono verdadero, Dapta inicia la llamada de voz. El agente Carmen toma la línea y la conversación comienza.

Cuando esa llamada termina, la campaña espera 3 segundos y pasa al siguiente contacto de la cola. El ciclo se repite.

---

## Parámetros de la Campaña

```
Campaña: Carmen 1 Seguimiento
══════════════════════════════════════════════

BÁSICOS
  Agente:           Carmen (Voice Agent)
  Timezone:         America/Bogota (o el que corresponda)

SCHEDULE
  Calling Days:     Weekdays (Lun–Vie)
  Horario:          9:00 AM – 7:00 PM

ADVANCED SETTINGS
  Batch size:       10
    └─ Procesa 10 contactos, espera respuestas, sigue con los siguientes 10
  Max Attempts:     3
    └─ Si no contesta, reintenta hasta 3 veces en días distintos
  Attempts per day: 1
    └─ Máximo 1 intento por día por contacto

RATE RESULTANTE
  1 llamada cada 3 segundos = ~20 llamadas/minuto
  Máximo 0.66 req/s a Kommo API (límite: 7 req/s)  ✅
```

---

## ¿Qué pasa si llegan muchos leads a la vez?

| Volumen   | Comportamiento del Webhook Flow          | Comportamiento de la Campaña |
| --------- | ---------------------------------------- | ---------------------------- |
| 5 leads   | 5 flujos paralelos, agregan 5 a cola     | ~15s para procesar todos     |
| 20 leads  | 20 flujos paralelos, agregan 20 a cola   | ~1 min para procesar todos   |
| 50 leads  | 50 flujos paralelos, agregan 50 a cola   | ~2.5 min para procesar todos |
| 100 leads | 100 flujos paralelos, agregan 100 a cola | ~5 min para procesar todos   |

> En ningún escenario se supera el rate limit de Kommo. La campaña siempre procesa de forma secuencial sin importar cuántos leads entren al mismo tiempo.

---

## ❓ Preguntas Críticas — Respondidas con Documentación Oficial

### ⚠️ ¿Habrá errores de duplicados con el placeholder?

**Sí, si usas el mismo número para todos los leads. Pero tiene solución simple.**

#### El problema

El nodo `Add Contact To Campaign` requiere un número de teléfono válido. Si usas el mismo placeholder para todos los leads:

```
Phone: +10000000000  ← IDÉNTICO para lead_001, lead_002, lead_003...
```

Dapta detecta que el número ya existe en la campaña y **rechaza o sobrescribe el contacto**, causando que múltiples leads apunten al mismo registro.

#### La solución: placeholder único por lead usando el lead_id

El `lead_id` de Kommo es un número único por definición (ej: `24133079`). Úsalo para construir un número de teléfono ficticio pero siempre distinto:

```
Phone Number:  +{{saveleadid.lead_id}}
```

**Ejemplos reales:**

| lead_id de Kommo | Phone placeholder generado |
| ---------------- | -------------------------- |
| `24133079`       | `+24133079`                |
| `24133080`       | `+24133080`                |
| `24133081`       | `+24133081`                |

Cada lead tendrá un número único en la campaña. Nunca habrá duplicados.

> ⚠️ **Importante:** Este número placeholder **nunca se usa para llamar**. El flujo de la campaña obtiene el número real desde Kommo y hace la llamada con ese dato. El placeholder es solo una llave de acceso a la cola.

#### Configuración final del nodo `Add Contact To Campaign`

```
Campaign Name:  Carmen 1 Seguimiento
Phone Number:   +{{saveleadid.lead_id}}        ← único por lead
Contact Name:   Lead {{saveleadid.lead_id}}    ← identificable
External ID:    {{saveleadid.lead_id}}         ← el dato que usa el flujo de campaña
```

---

### ℹ️ Nota sobre el cooldown global de Dapta

La documentación confirma que Dapta tiene una regla de **cooldown de 1 hora por contacto, global entre todas las campañas**:

> _"If a contact was attempted in any campaign within the last hour, no other campaign will call them until the cooldown period has passed."_  
> — [Dapta Docs: Call Logic & Limits](https://docs.dapta.ai/ai-voice-agents/how-to-create-your-first-campaign-in-dapta/call-logic-and-limits)

Como los placeholders son ficticios y únicos, este cooldown no aplica entre leads distintos. Solo aplicaría si el mismo lead entra dos veces a la misma campaña (lo cual el `External ID` también previene).

---

## Referencias

- [Dapta Docs: Add contacts to a campaign via Flow Studio](https://docs.dapta.ai/ai-voice-agents/how-to-create-your-first-campaign-in-dapta/add-contacts-to-a-campaign-via-flow-studio)
- [Dapta Docs: Call Logic & Limits](https://docs.dapta.ai/ai-voice-agents/how-to-create-your-first-campaign-in-dapta/call-logic-and-limits)
- [Kommo Docs: API Rate Limits](https://developers.kommo.com/docs/limitations)

---

_Documentado: Abril 2026 | eScalable Automatizaciones_
