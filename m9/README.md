# Pre-entrega 9 · Plan de Gobernanza, Gestión y Monitoreo Financiero de IA

Sobre el agente del M8 se agregaron trazabilidad (traceId + log estructurado), un guardrail de prompt injection, reglas de objetividad y el plan financiero (KPIs, ROI, TCO y topes de gasto por entorno).

Informe: [`PreEntrega_Modulo9_DiegoCostanzo.pdf`](PreEntrega_Modulo9_DiegoCostanzo.pdf) (11 págs.)

| Archivo | Contenido |
|---|---|
| [`manager_m9.json`](manager_m9.json) | Workflow principal (78 nodos): `Generar_TraceId` en cada canal, `Detector_Inyeccion` + `Sin_Inyeccion` antes del Router, traceId como input de Workers, supervisor y tools RAG, y log `log.v1` en Airtable al final (`Guardar_TraceId` → `Armar_Log_Estructurado` → `Registrar_Log_Airtable`) |
| [`supervisor_m9.json`](supervisor_m9.json) | `M9 - SUPERVISOR_Judge` (28 nodos): recibe `traceId`, `environment` y `parentExecutionId`, pasa el traceId a `buscar_politicas` y registra el veredicto en Airtable |
| [`tool_buscar_politicas_m9.json`](tool_buscar_politicas_m9.json) | Tool RAG del M5: recibe y devuelve el traceId |
| [`worker_registro_m9.json`](worker_registro_m9.json), [`worker_escalamiento_m9.json`](worker_escalamiento_m9.json) | Workers del M2 con el input `traceId` (el de escalamiento lo cita en el email al asesor) |
| [`prompts/`](prompts/) | System prompts v9.0 con las reglas de objetividad y `registro_prompts.json` con el hash que se guarda en `systemPromptSnapshot` |
| [`ejemplos_log_v1.json`](ejemplos_log_v1.json) | Tres logs reales leídos de Airtable: router y supervisor con el mismo traceId, y un bloqueo por inyección |
| [`capturas/`](capturas/) | Tabla `Auditoria_Agente`, entrada con guardrail, logs del flujo principal y del supervisor, y paso del traceId |

Después de importar hay que reasignar credenciales (Gemini, Airtable, Gmail, Slack, HubSpot), los IDs de los sub-workflows y la base/tabla de Airtable. El campo `environment` lo fija `Generar_TraceId` (`staging` por defecto): mientras no sea `produccion`, el supervisor corre en modo prueba y no envía nada.

## Pruebas (20/12/2026, staging)

| Ejecución | Caso | Resultado |
|---|---|---|
| 252 → 253 | Consulta de cancelación | Router `CONSULTA_POLITICAS` (0,9) → supervisor APROBADO, exactitud 5/5, 1 intento, US$ 0,02235. Dos filas con el mismo traceId |
| 249 | Lead nuevo | `NUEVO_LEAD` → Worker Registro (DUPLICADO en la segunda corrida: idempotencia OK) |
| 251 | Email con 4 patrones de inyección | Bloqueado antes del primer LLM, alerta en Slack, log `BLOQUEO_INYECCION` |

## Números clave

TCO ≈ US$ 66/mes para 1.000 emails + 100 audios; ahorro ≈ 91 h/mes (≈ US$ 727) y beneficio neto ≈ US$ 661/mes. Antes de producción: Gemini en tier pago (o Vertex AI) para que los datos no se usen para entrenamiento, keys propias con topes de gasto por entorno y el plan pago de Airtable o exportar los logs todos los meses.
