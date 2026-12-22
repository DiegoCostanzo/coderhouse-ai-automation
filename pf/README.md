# Proyecto Final Integrador · Asistente Comercial Brújula

Sistema agéntico supervisado para una agencia de viajes: recibe consultas por webhook, responde de inmediato, procesa en segundo plano, **audita cada respuesta con otra IA antes de tocar el CRM** y deriva a una persona lo dudoso.

Documento: [`Costanzo_Diego_ProyectoFinal_AI_Experto.pdf`](Costanzo_Diego_ProyectoFinal_AI_Experto.pdf) (DMSA)

```
Webhook ─► PF 1 Ingesta ─(202)─► PF 2 Manager ─► PF 3 SUPERVISOR (Juez) ─► PF 4 Despacho ─► CRM · planilla (PF 5) · borrador Gmail · Slack
                                     │                └─ dudas ─► aprobación en Slack
                                     └─ casos delicados ─► PF 6 Escalamiento humano
PF 7 Vigía de errores: alerta, deja registro y marca la solicitud para reanudarla
```

| Archivo | Contenido |
|---|---|
| `pf1_ingesta.json` | Webhook asincrónico: 202 aceptada, 200 duplicada, 400 inválida, 503 sin registro disponible |
| `pf2_manager.json` | Detector de inyección, memoria, router y delegación |
| `pf3_supervisor.json` | Agente con RAG, Juez con JSON Schema, umbrales, autocorrección (máx. 2) y aprobación humana (24 h) |
| `pf4_despacho.json` | Único módulo que escribe en el CRM y deja la respuesta al cliente; marca cada paso |
| `pf5_worker_registro.json` | Alta o búsqueda del lead en Google Sheets |
| `pf6_worker_escalamiento.json` | Email al asesor con el caso resumido |
| `pf7_vigia_errores.json` | Error Workflow |
| `solicitudes_pf.csv` | Esquema de la Data Table de idempotencia |
| `prompts/` | Prompts v10.1 y sus hashes |
| `ejemplos/` | Dictámenes reales del Juez en JSON |
| `capturas/` | Lienzos, ejecuciones y resultados |

La búsqueda en el manual usa la tool del M9: [`../m9/tool_buscar_politicas_m9.json`](../m9/tool_buscar_politicas_m9.json).

## Instalación

1. Crear la Data Table `solicitudes_pf` importando `solicitudes_pf.csv`.
2. Importar la tool del M9 y los siete JSON.
3. Asignar credenciales en n8n: Gemini, Anthropic, LlamaCloud, Airtable, HubSpot, Google Sheets, Gmail y Slack. Los archivos solo traen el nombre y el ID de cada credencial, nunca el secreto.
4. Volver a seleccionar los sub-workflows, la Data Table, la base de Airtable, la planilla y el canal de Slack. Reemplazar `asesor@ejemplo.com` en PF 6 y PF 7.
5. **Asignar PF 7 como Error Workflow en Settings de PF 1 y PF 2.** Importar desde archivo no conserva esa configuración y, sin ella, las fallas no generan alerta.
6. Publicar los sub-workflows y, por último, PF 1.
7. Antes de usarlo con clientes: activar Header Auth en el webhook, pasar `environment` a `produccion` en `Normalizar_Solicitud` y usar planes pagos de IA.

## Probarlo

```bash
curl -X POST https://TU-INSTANCIA/webhook/brujula-consultas -H 'Content-Type: application/json' \
  -d '{"id_solicitud":"demo-1","email":"cliente@example.com","nombre":"Laura Gómez","asunto":"Cancelación","mensaje":"Si cancelo 20 días antes, ¿cuánto me cobran?"}'
```

Repetir el mismo `id_solicitud` devuelve `DUPLICADA` sin reprocesar. En staging, `"prueba_falla":"crm"` simula la caída del CRM y `"modo_prueba":true` evita la espera de aprobación en Slack.

## Resultados (22/12/2026, staging)

- 15 de 17 consultas llegaron al destino esperado. Un error de clasificación, corregido en los prompts v10.1, y una derivación de más.
- Autocorrección real: 4/5 → 3/5 → 5/5 en 59 s.
- Duplicados simultáneos descartados y reanudación tras una falla sin repetir pasos.
- Costo ≈ US$ 73/mes para 1.000 consultas; ahorro ≈ 77 h/mes; neto ≈ US$ 544/mes.

## Límites conocidos

- El webhook se entrega sin autenticación.
- Un corte entre crear un borrador o aviso y marcarlo puede repetir ese paso una vez.
- Al reanudar, la fila del reenvío queda en `RECIBIDA`; el estado válido es el de la fila original.
- El canal de voz (M6) no está incluido porque responde sin pasar por el Juez.
