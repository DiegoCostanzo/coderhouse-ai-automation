# M3 · Memoria persistente y resumen agéntico (Airtable + Session_ID)

Evolución del Manager de M2: se le suma la capa de memoria de largo plazo. Los Workers de M2 no cambian (el Manager los sigue llamando por ID).

| Archivo | Contenido |
|---|---|
| `manager_modulo3_costanzo_diego.json` | Workflow `M3 - Manager Agente Leads Viajes (Memoria)` |
| `manager_modulo3_costanzo_diego_prompt_resumen.txt` | Prompt del modelo mini (summarization) |

## Arquitectura

```
LECTURA (antes del agente)
[Chat Trigger] → [Buscar_Memoria (Airtable Search · {Session_ID} = sessionId · límite 1)]
              → [Usuario_Recurrente (IF: ¿vino un registro?)]
                   ├─ true  → [Cargar_Contexto (Set: user_name, status, last_summary, datos_clave)] ──────────┐
                   └─ false → [Registrar_Usuario_Nuevo (Airtable Upsert)] → [Contexto_Usuario_Nuevo (Set)] ──┤
                                                                                                             ▼
INYECCIÓN                                         [Router_Triage (Tools Agent) · System Prompt con
                                                   [INICIO DE CONTEXTO COMPARTIDO] … [FIN DEL CONTEXTO COMPARTIDO]]
                                                                     ▼
ORQUESTACIÓN M2 (sin cambios)        Switch_Intencion → Workers → Consolidar_Respuesta → Log_Trazabilidad (Gmail)
                                                                     ▼
ESCRITURA + SUMMARIZATION  [Preparar_Memoria] → [Leer_Historial (Chat Memory Manager)] → [Unificar_Historial]
                           → [Supera_5_Mensajes (IF)]
                                ├─ true  → [Resumir_Conversacion (Flash-Lite · respaldo Flash · parser JSON)] → [Memoria_Con_Resumen] ─┐
                                └─ false (o error del LLM) → [Memoria_Sin_Resumen (conserva el resumen previo)] ─────────────┤
                                                                                                                             ▼
                                                        [Guardar_Memoria (Airtable Create or Update · match Session_ID)] → [Salida_Chat]
```

## Base de memoria en Airtable

Base `Memoria del Agente — Leads Viajes`, tabla `Memoria`. Una fila por Session_ID.

| Campo | Tipo Airtable | Quién lo escribe | Variable inyectada |
|---|---|---|---|
| `Session_ID` (campo primario) | Single line text | Upsert al inicio (usuario nuevo) y al final (clave de matcheo) | — (filtro de la búsqueda) |
| `Nombre del usuario` | Single line text | Upsert: nombre extraído por el Router, o el guardado | `user_name` |
| `Fecha de actualización` | Date (con hora, ISO) | Upsert: `$now` | — |
| `Resumen consolidado` | Long text | Upsert: JSON `{asunto_principal, puntos_clave, accion_requerida}` | `last_summary` |
| `Estado del caso` | Single select | Inicio: `NUEVO` · Final: según la ruta | `status` |
| `Datos clave` | Long text | Upsert: JSON con los datos del lead (merge previo + nuevo, sin vacíos) | `datos_clave` |

Opciones de `Estado del caso`: `NUEVO`, `EN_CONVERSACION`, `DATOS_INCOMPLETOS`, `LEAD_REGISTRADO`, `ESCALADO_HUMANO`, `ERROR_TECNICO` (con *typecast* activado, si falta una opción Airtable la crea).

Reglas de la capa:
- **Aislamiento por Session_ID**: la lectura filtra con `filterByFormula` y la escritura matchea por `Session_ID`, así nunca se mezclan dos clientes.
- **Idempotencia**: los dos nodos que escriben (`Registrar_Usuario_Nuevo` y `Guardar_Memoria`) son *Create or Update* con match por `Session_ID`. Aunque `Buscar_Memoria` falle (está en *Continue on error*) y el IF lo tome como usuario nuevo, se actualiza la fila existente: nunca se duplica.
- **Fórmula segura**: `Buscar_Memoria` escapa las comillas simples del Session_ID antes de armar el `filterByFormula`.
- **Solo lo importante**: se guarda el resumen estructurado y los datos clave. Nunca la conversación completa, logs ni HTML.
- **Sin variables vacías**: el usuario nuevo recibe textos por defecto ("Sin registrar", "primera conversación…").
- **Tolerancia a fallos**: los nodos de Airtable tienen *Retry* + *Continue on error*. El resumen tiene **modelo de respaldo** (`Gemini_Flash_Respaldo`): si Flash-Lite falla (por ejemplo, 503 por alta demanda), responde Gemini 3 Flash. Si fallan los dos, se conserva el resumen anterior y el chat responde igual.

## Summarization

`Supera_5_Mensajes` cuenta los mensajes del historial de la sesión (cliente + agente) que devuelve `Leer_Historial`. Si son más de 5, `Resumir_Conversacion` manda el resumen previo, los datos clave y el historial reciente a Gemini 3.5 Flash-Lite (temperatura 0; respaldo: Gemini 3 Flash), con un Structured Output Parser que obliga el esquema:

```json
{ "asunto_principal": "string", "puntos_clave": ["string"], "accion_requerida": "string" }
```

## Cómo probarlo

1. Airtable: crear la base y la tabla con los 6 campos de arriba (nombres idénticos, con mayúsculas y tildes). En n8n, crear la credencial **Airtable OAuth2 API** y, en la pantalla de autorización de Airtable, darle acceso a esa base.
2. n8n: *Import from File* → `manager_modulo3_costanzo_diego.json`.
3. En `Buscar_Memoria`, `Registrar_Usuario_Nuevo` y `Guardar_Memoria`: elegir la credencial de Airtable OAuth2 y, **From list**, la Base y la Table. En los 3 nodos de Gemini, elegir la credencial de Google Gemini.
4. En `Log_Trazabilidad`, poner el mail real. Verificar que los dos `Ejecutar_Worker_*` apunten a los Workers de M2.
5. Open chat:
   - Mensaje 1 (`Hola, soy Martín Pérez, quiero ir a Cancún`) → fila nueva en Airtable, Estado `NUEVO` → `DATOS_INCOMPLETOS`.
   - Mensajes 2 y 3 (email, fecha, pasajeros, presupuesto) → al pasar los 5 mensajes se completa `Resumen consolidado` con el JSON.
   - Siguiente mensaje en el mismo chat → en la ejecución, `Usuario_Recurrente` sale por *true* y el System Prompt del Router muestra el bloque de contexto con los datos de Airtable.

## Prueba post-feedback (02/12/2026): sesión nueva, recurrente y resumen sin duplicar filas

Correcciones aplicadas al JSON:

| Problema | Riesgo al importar o ejecutar | Corrección |
|---|---|---|
| Los nodos de Airtable no traían el tipo de autenticación ni la credencial | Al importar tomaban *Access Token* por defecto, distinto de la credencial OAuth2 usada, y el README pedía un PAT | `authentication: airtableOAuth2Api` + credencial en los 3 nodos; README alineado |
| `Registrar_Usuario_Nuevo` era *Create* | Si `Buscar_Memoria` fallaba, el IF lo tomaba como usuario nuevo y **duplicaba la fila** | Pasa a *Upsert* con match por `Session_ID` |
| `filterByFormula` sin escapar | Un Session_ID con `'` rompía la fórmula de Airtable | Escapa `'` → `\'` |
| Modelo del Router sin `modelName` explícito | Dependía del valor por defecto de la versión de n8n | Fijado en `models/gemini-3-flash-preview` |
| Resumen con un solo modelo | Con Flash-Lite saturado (503) nunca se generaba el resumen | Modelo de respaldo `Gemini_Flash_Respaldo` |

Prueba en el chat del editor, una sola sesión (`e583…`), 5 mensajes:

| # | Mensaje | Ruta de memoria | Resultado |
|---|---|---|---|
| 1 | *Hola, soy Martín Pérez, quiero ir a Cancún* | `Usuario_Recurrente` = false → `Registrar_Usuario_Nuevo` (upsert) | Fila nueva `recNrUFH01QGLpEby`, estado `DATOS_INCOMPLETOS` |
| 2 | *Mi email es martin.perez@mail.com. Viajamos 2 personas en febrero* | `Usuario_Recurrente` = **true** → `Cargar_Contexto` | El Router recibe `user_name: Martín Pérez` y los datos clave desde Airtable → `NUEVO_LEAD` → Worker de registro |
| 3 | *Es nuestra luna de miel, el presupuesto es de 1500 USD por persona* | Recurrente · historial = 6 mensajes > 5 | Flash-Lite devolvió 503 → `Memoria_Sin_Resumen` conserva el resumen previo; el chat respondió igual |
| 4 | *Preferimos hotel all inclusive frente al mar* | Recurrente | Mismo 503 (sin respaldo todavía) → se agregó `Gemini_Flash_Respaldo` |
| 5 | *Podríamos salir el 10 de febrero, por 10 noches* | Recurrente | Flash-Lite 503 → **respaldo OK** → `Memoria_Con_Resumen` → `Guardar_Memoria` actualiza **la misma fila** `recNrUFH01QGLpEby` (creada a las 14:22:51 UTC) |

Resumen guardado:

```json
{"asunto_principal":"Luna de miel en Cancún para 2 personas el 10 de febrero",
 "puntos_clave":["Martín Pérez viaja a Cancún por luna de miel con un acompañante","Salida el 10 de febrero por una estadía de 10 noches","Presupuesto de 1500 USD por persona","Preferencia por hotel all inclusive frente al mar","Contacto: martin.perez@mail.com"],
 "accion_requerida":"Asesor debe enviar cotización de hotel all inclusive por email"}
```

En Airtable quedó **una sola fila** para el Session_ID `e583…`, después de 5 ejecuciones.

![Mensaje 5: respaldo del resumen y upsert sobre la misma fila](capturas/05_prueba_recurrente_resumen_upsert.jpg)

![Airtable: una fila por Session_ID](capturas/06_airtable_una_fila_por_sesion.jpg)

**Prueba de importación:** el JSON de esta carpeta se importó con *Import from File* en un workflow nuevo. Resultado: 33 nodos, 0 nodos con issues, credenciales de Airtable y Gemini asignadas y el upsert y el respaldo presentes. Después la copia se archivó.

![Importación del JSON sin issues](capturas/07_prueba_importacion_sin_issues.jpg)
