# Pre-entrega 7 · Diseño arquitectónico de un sistema agéntico vertical

Documento de diseño, sin workflow nuevo: especializa el agente de leads de **Brújula Viajes** (M1–M6) para la vertical **Sales Ops y Customer Success en turismo**.

Informe: [`PreEntrega_Modulo7_DiegoCostanzo.pdf`](PreEntrega_Modulo7_DiegoCostanzo.pdf) (16 págs., versión 2)

| Página de la consigna | Contenido |
|---|---|
| 1 · Relevamiento | Problema, framework de priorización (impacto 40 %, viabilidad low-code 35 %, adopción 25 %) y baseline manual (≈ 97 h/mes) |
| 2 · Arquitectura | Diagrama: Manager + 5 especialistas (Calificador, Políticas RAG, Posventa y riesgo, Seguimiento de cotizaciones, Auditor) y gate de autonomía. System prompts, mapa de permisos de mínimo privilegio, context engineering y contrato JSON común de los seis agentes |
| 3 · Valor y HITL | Propuesta de valor, KPIs con baseline, meta a 90 días y reglas de medición, semáforo 🟢🟡🔴, umbral de confianza 0,85 y protocolo de escalado forzado por Slack con botones y casos ambiguos con su regla de desempate |
| 4 · Scorecards | Scorecard de calificación de leads, de riesgo en posventa, rúbrica de objeciones con tags normalizados y versión de portafolio anonimizada |

Las reglas de negocio (penalidades, arrepentimiento, plazos, servicios no ofrecidos) salen del manual de políticas del M5 (`m5/documento/`). Los volúmenes del baseline son estimaciones de diseño para la agencia ficticia.

## Versión 2 (ajustes por la devolución)

- **Terminología:** el sistema se presenta como *low-code* y no como "100 % no-code". Se explican los tres nodos Code deliberados (`Detector_Señales_Criticas`, `Validar_Contrato`, `Totales_Reporte`): son las reglas deterministas que no deben depender del LLM.
- **Esquemas JSON normalizados (§2.5):** sobre común para los seis agentes (`schema_version`, `agente`, `run_id`, `session_id`, `timestamp`, `confidence`, `accion_propuesta`, `payload`, `fuentes`, `errores`), con tipos y enums por agente, reglas de nomenclatura, validación con reintento y versionado.
- **Reglas de medición (§3.3):** fórmula, inclusiones/exclusiones y casos de borde de cada KPI (hora hábil, mediana y p90, borradores que no cuentan, muestra a ciegas).
- **Casos ambiguos (§3.6):** diez casos con su regla de desempate (término crítico débil o fuerte, dos intenciones, confianzas en el límite, varios deals, fuera de horario, contrato inválido, etc.).
