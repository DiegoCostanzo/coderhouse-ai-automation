# Checkpoint 8 · QA automatizado con AI-as-a-Judge

La respuesta del Agente de Políticas (RAG, M5) ya no sale directo al cliente. Primero pasa por un sub-workflow supervisor, donde un **Juez** de otra familia de modelo (Claude Sonnet 5.5) la audita contra los fragmentos del manual y devuelve un veredicto en JSON validado por esquema.

Informe: [`Checkpoint_Modulo8_Costanzo_Diego.pdf`](Checkpoint_Modulo8_Costanzo_Diego.pdf) (10 págs.)

| Archivo | Contenido |
|---|---|
| [`supervisor_judge_m8.json`](supervisor_judge_m8.json) | `M8 - SUPERVISOR_Judge` (23 nodos): ejecutor Gemini + RAG → `Juez_Calidad` (chain LLM + Structured Output Parser) → `Aplicar_Umbrales` → `Switch_Veredicto` con 3 rutas: **APROBADO** (Gmail), **CORREGIR** (Self-Healing, máx. 2 reintentos) y **ESCALAR** (Slack *Send and Wait*, 24 h) |
| [`manager_m8_supervisor.json`](manager_m8_supervisor.json) | Workflow principal (68 nodos): la rama «Políticas» llama al supervisor con `arquitectura = B` |
| [`banco_pruebas_ab_m8.json`](banco_pruebas_ab_m8.json) | Banco A/B: Golden Dataset de 5 casos × 2 arquitecturas, evaluación contra ground truth (`modo_prueba = true`, sin envíos reales) |
| [`resultados_ab_m8.json`](resultados_ab_m8.json) | Datos crudos de las corridas: tokens por llamada, veredictos, latencias e incidentes 429 |
| [`capturas/`](capturas/) | Capturas del editor y de las ejecuciones 214 (Self-Healing) y 240 (ESCALAR) |

Después de importar los JSON hay que reasignar las credenciales (Gemini, Gmail, Slack) y el ID del sub-workflow en `Ejecutar_SUPERVISOR_Judge`. El Juez usa los créditos AI Gateway de n8n.

## Resultado del A/B

| | A (`gemini-flash-lite-latest`) | B (`gemini-3-flash-preview`) |
|---|---|---|
| Precisión vs. ground truth | 100 % | 100 % |
| Exactitud al primer intento | 4,2 | 5,0 |
| Intentos promedio | 2,0 | 1,0 |
| Costo × 1.000 ejecuciones (precio de lista) | US$ 49,03 | US$ 22,35 |
| Latencia promedio | 26,2 s | 13,5 s |

Recomendación: **B**. Es 2,2 veces más barata, porque el Juez explica ~90 % del costo y en B se lo llama menos veces. Requiere el tier pago de Gemini o un reintento con espera progresiva, por los 429 que aparecieron en ráfaga.
