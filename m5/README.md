# Pre-entrega 5 · Ingesta documental y Cerebro Documental (RAG)

Agente de leads de **Brújula Viajes** (agencia ficticia). Esta etapa le suma a M4 un worker que responde preguntas sobre las políticas de la agencia usando solamente el manual interno. Lo busca en un índice de **LlamaCloud**, cita la fuente y, si el dato no está, responde **«No sé»**.

Informe completo (con anexos: JSON y manual): [`PreEntrega_Modulo5_DiegoCostanzo.pdf`](PreEntrega_Modulo5_DiegoCostanzo.pdf).

## Contenido

| Ruta | Qué es |
|---|---|
| `documento/Manual_Politicas_Brujula_Viajes_2026.pdf` | Manual curado que se subió a LlamaCloud: 13 págs., 16 secciones, 10 tablas |
| `documento/…_original_sin_curar.pdf` | Versión con portada, índice, historial y encabezados/pies repetidos (antes de la limpieza) |
| `manager_m5_politicas_rag.json` | Workflow principal (M4 + worker de políticas, 52 nodos). El filtro del Gmail Trigger tiene el placeholder `TU_USUARIO+viajes@gmail.com` |
| `tool_buscar_politicas.json` | Sub-workflow n8n de la tool: `Recibir_Consulta → Parametros_RAG → LlamaCloud_Retrieve → Filtrar_Min_Score` |
| `capturas/` | Evidencia de las 5 piezas; `capturas/mails/` tiene los emails de prueba con sus borradores |

## Arquitectura

```
Gmail Trigger → … → Router_Triage ──(CONSULTA_POLITICAS)──► Switch_Intencion
                                                             └─► Agente_Politicas (Gemini Flash-Lite + respaldo)
                                                                   └─ tool buscar_politicas ─► sub-workflow M5
                                                                         Parametros_RAG (top_k 4, min_score 0.05)
                                                                         LlamaCloud_Retrieve (POST /api/v1/retrieval/retrieve, híbrido 50/50)
                                                                         Filtrar_Min_Score (umbral sobre rerank_score + cita [Manual: …, págs. X-Y])
                                                                 → Resp_Politicas → Consolidar_Respuesta → borrador Gmail (HITL), CRM, Slack, memoria
```

Cambios en el workflow M4:

- **Router_Triage:** nueva intención `CONSULTA_POLITICAS` (riesgo BAJO). Pedir que se *ejecute* algo (cancelar, pagar) sigue siendo `ESCALAR_HUMANO`.
- **Switch_Intencion:** nueva salida `Politicas`, en el índice 3. El fallback pasa al índice 4.
- **Nodos nuevos:** `Agente_Politicas`, `Gemini_Politicas`, `buscar_politicas` y `Resp_Politicas`. Si el agente falla, sale por su error output a `Fallback_Worker_Caido`.
- **Modelos:** `gemini-flash-lite-latest` como principal y `gemini-3.1-flash-lite` como respaldo, compartido por el Router y el agente.

## Cómo importarlo

1. En LlamaCloud, crear un índice con el PDF de `documento/` usando el parse **Agentic**. Con Cost-Effective se pierde la tabla 8.1 (ver informe).
2. En n8n, crear una credencial **Header Auth** con `Authorization: Bearer llx-…`.
3. Importar `tool_buscar_politicas.json` y asignarle la credencial en `LlamaCloud_Retrieve`. En `Parametros_RAG`, reemplazar `index_id` y `project_id` por los propios.
4. **Publicar** el sub-workflow. Si no está publicado, el agente no lo puede llamar: «Workflow is not active».
5. En el workflow M4, apuntar la tool `buscar_politicas` al sub-workflow importado.

## Resultados (5 preguntas a ciegas, configuración final)

| # | Pregunta | Resultado |
|---|---|---|
| P1 | arrepentimiento compra por WhatsApp | ✓ correcta, con cita págs. 6-8 |
| P2 | «doy de baja el viaje 20 días antes» | ✗ el Router la escaló a un humano y la tool no se usó |
| P3 | 12 cuotas para Europa | ✓ parcial: correcta, pero no ofrece la alternativa |
| P4 | papeles para Miami | ✓ después de re-ingestar con parse Agentic |
| P5 | visa para Japón (no está en el manual) | ✓ «No sé» exacto |

Precisión: 60 % estricta y 80 % contando P3. No hubo datos inventados.
