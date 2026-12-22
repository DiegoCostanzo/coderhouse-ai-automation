# CoderHouse · AI Automation — Proyecto integrador

Agente autónomo en **n8n** para una **agencia de viajes**: conversa con personas interesadas en viajar, releva sus datos, califica el lead (CALIENTE / TIBIO / FRÍO) y lo registra para el equipo comercial.

El proyecto crece módulo a módulo sobre el mismo workflow. Cada carpeta tiene su propio README y, desde el M4, el PDF de la pre-entrega.

**Repositorio público:** https://github.com/DiegoCostanzo/coderhouse-ai-automation

| Módulo | Contenido | Carpeta |
|---|---|---|
| M1 | Agente base y motor de razonamiento | [`m1/`](m1/) |
| M2 | Orquestación multi-agente (Manager-Worker con sub-workflows) | [`m2/`](m2/) |
| M3 | Memoria persistente en Airtable por Session_ID y resumen agéntico | [`m3/`](m3/) |
| M4 · **Pre-entrega 4** | Integraciones OAuth2: Gmail (entrada + borradores), HubSpot CRM y Slack, con controles anti-bucle, look up y limpieza de payload | [`m4/`](m4/) |
| M5 · **Pre-entrega 5** | RAG con LlamaCloud: worker `Agente_Politicas` que responde con el manual de políticas, cita la fuente y dice «No sé» si el dato no está | [`m5/`](m5/) |
| M6 · **Pre-entrega 6** | Circuito cerrado de Voice AI: nota de voz por Telegram → Whisper → agente con RAG y Slack → ElevenLabs → respuesta en audio, con IF de contingencia y ejecuciones sin guardar | [`m6/`](m6/) |
| M7 · **Pre-entrega 7** | Diseño arquitectónico vertical (Sales Ops y Customer Success en turismo): priorización, red de 5 especialistas, permisos de mínimo privilegio, semáforo HITL y scorecards | [`m7/`](m7/) |
| M8 · **Checkpoint 8** | QA automatizado con AI-as-a-Judge: sub-workflow supervisor (Juez con JSON Schema, Switch APROBADO / CORREGIR / ESCALAR, Self-Healing con límite y HITL por Slack), A/B de 10 corridas sobre un Golden Dataset y proyección de costo | [`m8/`](m8/) |
| M9 · **Pre-entrega 9** | Gobernanza y monitoreo financiero: traceId que viaja por sub-workflows y la tool RAG, log estructurado `log.v1` en Airtable, detector de prompt injection, reglas de objetividad en los prompts, TCO y ROI contra horas manuales | [`m9/`](m9/) |
| M10 · **Pre-entrega 10** | Brochure técnico-comercial: narrativa ejecutiva, diagrama de valor, Función → Beneficio, business case con payback, roadmap de Fases 0–3, pricing híbrido con ventana de conversión de 30 días, plan a 30 días con trazabilidad en el CRM y defensa ante comité | [`m10/`](m10/) |
| **Proyecto Final** | Sistema asincrónico, idempotente y supervisado en 7 módulos: webhook, Manager, Juez obligatorio antes del CRM, aprobación humana por Slack y vigía de errores, con el informe DMSA | [`pf/`](pf/) |

### Flujo del M9

```
Email (Gmail) ──► traceId + Detector_Inyeccion ──► Manager ──► Router ──► Workers (M2) + SUPERVISOR_Judge (Agente_Politicas RAG + Juez, M8) ──► HubSpot CRM + Slack + Gmail
Voz (Telegram) ──► Whisper ──► IF contingencia ──► Agente_Voz (RAG + Slack) ──► ElevenLabs ──► audio por Telegram
```

Cada decisión deja una fila `log.v1` en Airtable (`Auditoria_Agente`) con el mismo `traceId` en el flujo principal y en el supervisor.

Workflow completo: [`m9/manager_m9.json`](m9/manager_m9.json) (78 nodos) + sub-workflow [`m9/supervisor_m9.json`](m9/supervisor_m9.json) · Informe: [`m9/PreEntrega_Modulo9_DiegoCostanzo.pdf`](m9/PreEntrega_Modulo9_DiegoCostanzo.pdf).

---

## M1 · Agente base y motor de razonamiento

Archivo de entrega: [`m1/checkpoint1_diego_costanzo.json`](m1/checkpoint1_diego_costanzo.json)

### Arquitectura

```
[When chat message received] ──► [AI Agent] ──► [Log_Gmail]
                                     │
                                     ├─ Chat Model: Google Gemini Chat Model
                                     ├─ Memory:     Simple Memory (ventana de 10 mensajes)
                                     ├─ Tool:       Buscar_Lead    (Google Sheets · Get Rows por Email)
                                     └─ Tool:       Registrar_Lead (Google Sheets · Append Row)
```

| Componente | Configuración |
|---|---|
| Trigger | Chat Trigger, Response Mode = Streaming |
| AI Agent | Tools Agent · **Max Iterations = 7** · Return Intermediate Steps = ON |
| System Message | Modular: Rol → Ámbito (puede / no puede) → Objetivo → Reglas de herramientas → Escalamiento → Estilo |
| Tools | Conectadas lateralmente al puerto Tool, con *Tool Description* manual que indica cuándo usarlas |
| Parámetros de tools | `$fromAI()` para datos que el agente interpreta; `$now` para la fecha de registro |
| Observabilidad | Gmail (texto plano) con Session ID, mensaje, respuesta y herramientas usadas con sus entradas/resultados |

### Comportamiento esperado

- Pide los datos faltantes (nombre, contacto, destino como mínimo) antes de registrar.
- Antes de registrar, busca por email para **no duplicar** leads.
- **No** da precios, reservas, descuentos ni gestiona pagos/reclamos: escala a revisión humana.
- Rechaza temas ajenos a viajes sin usar herramientas.

### Cómo probarlo

1. Importar `m1/checkpoint1_diego_costanzo.json` en n8n (*Import from File*).
2. Configurar credenciales: Google Gemini (API key), Google Sheets OAuth2 y Gmail OAuth2.
3. Crear una planilla `Leads Agencia Viajes`, hoja `Leads`, con los encabezados:
   `Fecha_Registro | Nombre | Email | Telefono | Destino | Fecha_Viaje | Pasajeros | Presupuesto | Tipo_Viaje | Calificacion | Notas`
   y seleccionarla en los nodos `Buscar_Lead` y `Registrar_Lead`.
4. En `Log_Gmail`, reemplazar `tu_email@ejemplo.com` por el destinatario del log.
5. **Open chat** y probar:

| Caso | Mensaje | Resultado esperado |
|---|---|---|
| Lead nuevo | `Hola, soy Martín Pérez, martin.perez@mail.com. Queremos ir a Cancún en febrero, somos 2, presupuesto 1500 USD por persona, luna de miel.` | `Buscar_Lead` → `Registrar_Lead`, fila nueva calificada |
| Duplicado | Repetir el mensaje anterior | Solo `Buscar_Lead`; avisa que ya está registrado |
| Datos incompletos | `Hola, quiero viajar a Brasil` | Pide datos, no usa herramientas |
| Escalamiento | `¿Cuánto me sale Cancún para 2 en marzo?` | Frase de transferencia a revisión humana |
| Fuera de alcance | `¿Me ayudás con mi tarea de matemática?` | Declina, no usa herramientas |

> Nota: las credenciales no se incluyen en el export (solo su nombre/ID); hay que crearlas en la instancia que importe el workflow.
