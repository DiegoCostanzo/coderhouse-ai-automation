# Pre-entrega 7 · Diseño arquitectónico de un sistema agéntico vertical

Documento de diseño, sin workflow nuevo: especializa el agente de leads de **Brújula Viajes** (M1–M6) para la vertical **Sales Ops y Customer Success en turismo**.

Informe: [`PreEntrega_Modulo7_DiegoCostanzo.pdf`](PreEntrega_Modulo7_DiegoCostanzo.pdf) (11 págs.)

| Página de la consigna | Contenido |
|---|---|
| 1 · Relevamiento | Problema, framework de priorización (impacto 40 %, viabilidad no-code 35 %, adopción 25 %) y baseline manual (≈ 97 h/mes) |
| 2 · Arquitectura | Diagrama: Manager + 5 especialistas (Calificador, Políticas RAG, Posventa y riesgo, Seguimiento de cotizaciones, Auditor) y gate de autonomía. System prompts, mapa de permisos de mínimo privilegio y context engineering |
| 3 · Valor y HITL | Propuesta de valor, KPIs con baseline y meta a 90 días, semáforo 🟢🟡🔴, umbral de confianza 0,85 y protocolo de escalado forzado por Slack con botones |
| 4 · Scorecards | Scorecard de calificación de leads, de riesgo en posventa, rúbrica de objeciones con tags normalizados y versión de portafolio anonimizada |

Las reglas de negocio (penalidades, arrepentimiento, plazos, servicios no ofrecidos) salen del manual de políticas del M5 (`m5/documento/`). Los volúmenes del baseline son estimaciones de diseño para la agencia ficticia.
