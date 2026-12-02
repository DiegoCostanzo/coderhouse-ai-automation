# M4 · Checkpoint de Integraciones Avanzadas e Interconexión de Sistemas

> **Pre-entrega 4 (Checkpoint 4)** · Módulo 4 del curso AI Automation (CoderHouse). Esta carpeta `m4/` contiene todo lo entregado: el workflow [`checkpoint4_diego_costanzo.json`](checkpoint4_diego_costanzo.json), este README y las capturas.

Evolución del Manager de M3 (memoria + contexto): el agente ahora **recibe las consultas por email**, **sincroniza el contacto en un CRM real** y **avisa al equipo por Slack**. Las tres herramientas externas están conectadas por **OAuth2**.

| Rol | Herramienta | Credencial n8n | Uso en el workflow |
|---|---|---|---|
| Casilla de correo | **Gmail** | Gmail OAuth2 API | Trigger de entrada + **Create Draft** |
| CRM | **HubSpot CRM** (cuenta gratuita) | HubSpot OAuth2 API | **Search** (look up) + Create / Update de contactos |
| Canal del equipo | **Slack** (canal `#leads-viajes`) | Slack OAuth2 API | Aviso de cada email procesado |

**Archivo de entrega:** [`checkpoint4_diego_costanzo.json`](checkpoint4_diego_costanzo.json) · workflow `M4 - Manager Agente Leads Viajes (Integraciones)`

## Credenciales (las 3 conexiones OAuth2 activas)

![Credentials de n8n](capturas/01_credentials_lista.png)

![Gmail, HubSpot y Slack con "Account connected"](capturas/01b_credentials_oauth2_conectadas.png)

## Arquitectura

```
[Gmail_Trigger_Consultas]  (poll c/1 min · filtro to:<casilla>+viajes@gmail.com · solo no leídos · sin adjuntos)
        │
        ▼
① [Es_Auto_Reply (IF · OR · sin distinguir mayúsculas)] ── true ─▶ [Stop_Auto_Reply]  (corta el bucle infinito)
        │ false
        ▼
④ [Limpiar_Email (Set)]  From · Nombre_Remitente · Subject · BodyText (sin citas ni historial) · Thread_ID
        │                 Session_ID = email del remitente
        ▼
   [Email_Valido (IF: From con formato de email y cuerpo no vacío)] ── false ─▶ [Alerta_Payload_Invalido (Set)] → [Slack]
        │ true
        ▼
   MEMORIA M3 (Airtable por Session_ID) → [Router_Triage (Gemini · taxonomía cerrada)] → [Switch_Intencion]
   → Workers M2 (Registro / Escalamiento) → [Consolidar_Respuesta]
        │
        ▼
④ [Payload_CRM (Set)]  email · firstname · lastname · phone · intent · nota_crm
        │
        ▼
   [CRM_Payload_Valido (IF: email válido y no FUERA_DE_ALCANCE)] ── false ──────────────────────┐
        │ true                                                                                  │
        ▼                                                                                       │
② [HubSpot_Buscar_Contacto (Search · email EQ · límite 1)] → [Contacto_Existe (IF)]            │
        ├─ true  → [HubSpot_Actualizar_Contacto]  (solo nota + Lead Status IN_PROGRESS)         │
        └─ false → [HubSpot_Crear_Contacto]       (nombre, apellido, teléfono, nota, lifecycle) │
        │                                                                                       │
        ▼                                                                                       ▼
③ [Crear_Borrador_Gmail (Draft · mismo hilo · para el remitente)]  ◀───────────────────────────┘
        │
        ▼
   [Payload_Slack (Set: un solo campo "texto")] → [Notificar_Slack (#leads-viajes)]
        │
        ▼
   ESCRITURA DE MEMORIA M3 (resumen agéntico + upsert en Airtable) → [Resultado_Final]
```

![Workflow completo (ejecución #153, todo en verde)](capturas/02_workflow_completo_ejecucion.png)

## Los 4 controles que pide la rúbrica

| # | Nodo | Qué evita | Configuración |
|---|---|---|---|
| ① | `Es_Auto_Reply` (IF) inmediatamente después del trigger | **Bucle infinito** de auto-respuestas | Modo **OR**: asunto contiene `Auto-reply`, `Automatic reply`, `Out of office`, `Undeliverable`, `Delivery Status Notification`, `Respuesta automática`, `Fuera de la oficina`; remitente contiene `no-reply@`, `noreply@`, `mailer-daemon`; header `Auto-Submitted: auto-*`. Rama true → `Stop_Auto_Reply` (No Operation). |
| ② | `HubSpot_Buscar_Contacto` + `Contacto_Existe` antes del Create | **Error 409** (contacto duplicado) | Search por `email EQ`. Si existe → **Update**; si no → **Create**. |
| ③ | `Crear_Borrador_Gmail` | Envíos autónomos (**Human-in-the-loop**) | Operación **Create Draft**, en el mismo hilo (`threadId`) y dirigido al remitente. Ningún nodo envía emails: una persona revisa y hace clic en *Enviar*. |
| ④ | `Limpiar_Email`, `Payload_CRM` + `CRM_Payload_Valido`, `Payload_Slack` | **Error 400** (payload mal formado) y "pasillo de la muerte" | Cada Set deja solo los campos que usa el nodo siguiente (el email crudo trae HTML, headers y metadatos). Los IF validan que el email tenga formato correcto y que haya contenido antes de llamar al agente o al CRM. A Slack llega un único campo de texto. |

No se filtra `RE:` en el asunto: la respuesta de un cliente a nuestro borrador es una consulta legítima y el agente debe procesarla con su memoria.

![Entrada: trigger, anti auto-reply, limpieza y validación](capturas/04_entrada_filtros_detalle.png)

![CRM, borrador y Slack](capturas/03_crm_borrador_slack_detalle.png)

## Mínimo privilegio

| Herramienta | Lectura (pasado) | Escritura (futuro) | Qué NO hace |
|---|---|---|---|
| Gmail | Solo los emails dirigidos al alias `+viajes` y no leídos; sin descargar adjuntos | Solo **borradores** | No envía, no borra, no etiqueta, no lee el resto de la casilla |
| HubSpot | Search de **un** contacto por email, pidiendo 5 propiedades (`email`, `firstname`, `lastname`, `phone`, `lifecyclestage`) | Solo objetos **contacto**. Update toca únicamente `message` y `hs_lead_status`, así no pisa datos que cargó un vendedor. Create carga nombre, apellido, teléfono, nota y etapa `lead` | No toca deals, tickets, empresas ni borra registros |
| Slack | — | Un mensaje en **un** canal (`#leads-viajes`) | No lee mensajes ni escribe en otros canales |

Las credenciales son **Managed OAuth2** de n8n Cloud: el token no se ve ni se exporta en el JSON (solo su nombre e ID).

**Fuente única de verdad:** HubSpot es el dueño del dato del contacto; Airtable guarda la memoria de la conversación y la planilla de M2 sigue como registro operativo del Worker.

**Resiliencia:** los nodos de HubSpot y Slack reintentan una vez ante falla (`Retry On Fail`, 3 s) y, si siguen fallando, el flujo continúa (`On Error: Continue`). El error queda informado en el mensaje de Slack y el borrador se crea igual.

## Pruebas de regresión (ejecución manual, 25/11/2026)

| Caso | Email de prueba | Resultado |
|---|---|---|
| Auto-reply | Asunto `Out of office: vuelvo el lunes` | `Gmail_Trigger` → `Es_Auto_Reply` (true) → `Stop_Auto_Reply`. No se invocó al agente ni se consumieron tokens. |
| Contacto existente (**Update**) · #149 | `Consulta viaje Bariloche`: *"Hola, soy Laura Gómez. Queremos ir a Bariloche en julio, somos 4 adultos…"* | Router `NUEVO_LEAD` (confianza 1) → Worker registra el lead → HubSpot Search lo encuentra → **Update** → borrador en el hilo → aviso en Slack. |
| Duplicado · #151 | El mismo email, segunda ejecución | El Worker detecta el duplicado ("Ya tenemos tu consulta registrada…"); HubSpot vuelve a Update (no crea otro contacto); memoria guardada en Airtable. 32 nodos ejecutados, 0 errores. |
| Contacto nuevo (**Create**) · #153 | Desde otra casilla: `Info viaje a mendoza`: *"Hola, me llamo Paola Ruiz, quiero viajar a Mendoza en marzo con mi pareja…"* | HubSpot Search no lo encuentra → **Create** (contacto nuevo con nombre y teléfono) → borrador → Slack: *"contacto nuevo creado (Look up → Create)"*. |

| Evidencia | |
|---|---|
| Auto-reply ignorado | ![](capturas/05_gmail_out_of_office_ignorado.png) |
| Borrador generado en el hilo (pendiente de *Enviar*) | ![](capturas/06_gmail_borrador_bariloche.png) |
| Consulta desde otra casilla (caso Create) | ![](capturas/07_gmail_consulta_mendoza.png) |
| Contactos en HubSpot | ![](capturas/08_hubspot_contactos.png) |
| Avisos en Slack (Update ×2 y Create) | ![](capturas/09_slack_leads_viajes.png) |

## Cambios respecto de M3

- **Entrada:** el Chat Trigger se reemplaza por `Gmail_Trigger_Consultas`. `Limpiar_Email` expone `sessionId` y `chatInput`, así la lógica de memoria y orquestación de M3 queda igual.
- **Router:** el System Prompt suma una sección `# CANAL`: el mensaje llega por email, el remitente cuenta como contacto y la respuesta va a un borrador con formato de email.
- **Observabilidad:** el log por Gmail de M3 se reemplaza por Slack. Un email de log a la misma casilla vigilada podría volver a disparar el flujo (bucle).
- **Ajustes post-feedback (02/12/2026):** misma corrección que en M3. `Registrar_Usuario_Nuevo` pasa a *Upsert* por `Session_ID` (no duplica filas aunque falle la búsqueda), `Buscar_Memoria` escapa comillas, el modelo del Router queda fijado (`models/gemini-3-flash-preview`) y el resumen suma un modelo de respaldo (`Gemini_Flash_Respaldo`) por si Flash-Lite devuelve 503. Detalle y prueba en [`../m3/README.md`](../m3/README.md#prueba-post-feedback-02122026-sesión-nueva-recurrente-y-resumen-sin-duplicar-filas).
- **Modelo:** se mantiene **Google Gemini**. El curso recomienda GPT-4o o Claude Sonnet, pero ninguno tiene nivel gratuito en su API; cambiarlo es reemplazar solo el nodo *Chat Model* conectado al Router.

## Cómo recrear las dependencias (portabilidad)

El JSON de M4 no funciona solo: llama a dos sub-workflows de M2 y lee/escribe la base de Airtable de M3. Los IDs que trae (workflows, base, tabla, canal y credenciales) son los de mi instancia y **no existen en otra**. Hay que recrear estas piezas en este orden, antes de importar M4.

### Paso 1 · Planilla de leads (la usa el Worker de registro)

Crear un Google Sheet (por ejemplo `Leads Agencia Viajes`) con una hoja `Leads` cuya **fila 1** tenga exactamente estos encabezados:

```
Fecha_Registro | Nombre | Email | Telefono | Destino | Fecha_Viaje | Pasajeros | Presupuesto | Tipo_Viaje | Calificacion | Notas
```

### Paso 2 · Workers de M2 (sub-workflows)

1. *Import from File* → [`../m2/worker1_modulo2_costanzo_diego.json`](../m2/worker1_modulo2_costanzo_diego.json) (`M2 - Worker_Registro_Lead`). En `Buscar_Duplicado` y `Registrar_Lead`: elegir la credencial **Google Sheets OAuth2** y, **From list**, la planilla y la hoja del paso 1. Guardar.
2. *Import from File* → [`../m2/worker2_modulo2_costanzo_diego.json`](../m2/worker2_modulo2_costanzo_diego.json) (`M2 - Worker_Escalamiento_Humano`). Elegir la credencial de **Google Gemini** y la de **Gmail OAuth2**. En `Enviar_Alerta_Asesor`, cambiar `asesor@ejemplo.com` por la casilla del asesor. Guardar.

Los Workers no necesitan estar activos: arrancan con *Execute Workflow Trigger* y el Manager los invoca.

### Paso 3 · Base de memoria en Airtable (M3)

Crear una base (por ejemplo `Memoria del Agente — Leads Viajes`) con una tabla `Memoria` y estos campos. Los nombres tienen que ser **idénticos**, con mayúsculas y tildes, porque los nodos los mapean por nombre:

| Campo | Tipo en Airtable | Configuración |
|---|---|---|
| `Session_ID` | Single line text | **Campo primario** (clave del upsert) |
| `Nombre del usuario` | Single line text | — |
| `Fecha de actualización` | Date | *Include time* activado, zona `America/Argentina/Buenos_Aires` |
| `Resumen consolidado` | Long text | — |
| `Estado del caso` | Single select | Opciones: `NUEVO`, `EN_CONVERSACION`, `DATOS_INCOMPLETOS`, `LEAD_REGISTRADO`, `ESCALADO_HUMANO`, `ERROR_TECNICO` |
| `Datos clave` | Long text | — |

En n8n, crear la credencial **Airtable OAuth2 API** y, en la pantalla de autorización de Airtable, darle acceso a esa base.

### Paso 4 · Importar M4 y volver a apuntar todo

1. *Import from File* → `checkpoint4_diego_costanzo.json`.
2. **Sub-workflows:** en `Ejecutar_Worker_Registro` y `Ejecutar_Worker_Escalamiento` → *Workflow* → **From list**, elegir los Workers importados en el paso 2. Los campos de entrada ya vienen mapeados.
3. **Airtable:** en `Buscar_Memoria`, `Registrar_Usuario_Nuevo` y `Guardar_Memoria`, elegir la credencial y, **From list**, la base y la tabla `Memoria` del paso 3.
4. **Credenciales OAuth2:** **Gmail** (trigger y `Crear_Borrador_Gmail`), **HubSpot** (los 3 nodos `HubSpot_*`), **Slack** (`Notificar_Slack` y `Slack_Alerta_Invalido`) y **Google Gemini** (los 2 nodos *Chat Model*).
5. **Trigger:** en `Gmail_Trigger_Consultas` → *Filters* → *Search*, reemplazar el placeholder `to:TU_USUARIO+viajes@gmail.com` por el alias de la casilla que se va a vigilar. Por ejemplo, si la casilla es `agencia@gmail.com`, queda `to:agencia+viajes@gmail.com`. Gmail entrega en la misma casilla todo lo que llega a `agencia+viajes@…`, así que no hace falta crear otra cuenta. El filtro hace que el agente lea **solo** esos emails (mínimo privilegio).
6. **Slack:** crear el canal (por ejemplo `#leads-viajes`), invitar a la app de n8n (`/invite @n8n`) y elegirlo **From list** en los dos nodos de Slack.
7. **HubSpot:** no hay que crear nada. Usa las propiedades estándar de contacto (`email`, `firstname`, `lastname`, `phone`, `message`, `hs_lead_status`, `lifecyclestage`).

### Paso 5 · Probar

1. Desde **otra** casilla, mandar un email al alias `+viajes` (por ejemplo, *"Hola, soy Laura Gómez, queremos ir a Bariloche en julio, somos 4 adultos, mi teléfono es…"*).
2. Clic en **Execute workflow**. El trigger toma el último email no leído que cumpla el filtro.
3. Verificar: contacto creado en HubSpot, borrador en el hilo de Gmail, aviso en Slack y fila en Airtable con `Session_ID` = email del remitente.
4. Repetir con el mismo remitente. HubSpot debe ir por **Update** (no crea otro contacto) y Airtable debe **actualizar la misma fila** (no duplicarla).
5. Mandar un email con asunto `Out of office: …`. Debe cortar en `Stop_Auto_Reply`.
