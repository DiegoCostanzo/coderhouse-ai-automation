# Pre-entrega 10 · Brochure técnico-comercial y defensa ante comité

Propuesta para que el comité de dirección de Brújula Viajes apruebe el sistema construido del M1 al M9, escrita en lenguaje de negocio (sin jerga técnica ni capturas del editor).

Documento: [`PreEntrega_Modulo10_DiegoCostanzo.pdf`](PreEntrega_Modulo10_DiegoCostanzo.pdf) (8 págs.)

| Sección | Contenido | De dónde sale |
|---|---|---|
| 1 · Narrativa ejecutiva y arquitectura de valor | Problema y promesa, diagrama de la capa de orquestación (recepcionista digital + 4 especialistas + guardia de seguridad + bitácora, con HubSpot, Slack, la biblioteca de políticas y la memoria), tabla Función → Beneficio y business case | Manager-Worker del M2, RAG del M5, Juez del M8, guardrail y log del M9 |
| 1.5 · Business case | Baseline de 105,8 h/mes, ahorro de 90,8 h (≈ US$ 727) y TCO de US$ 66 sin cambios. Nuevo: payback del cliente (5,8 meses en régimen pleno y ≈ 7,9 con la rampa de fases) | ROI y TCO del M9 |
| 2 · Roadmap | Fases 0 a 3 con lo permitido, lo prohibido, quién valida, el criterio de salida y la regla de retroceso, más la estrategia de fallback | Semáforo verde/amarillo/rojo y umbrales 0,85 / 0,70 del M7 |
| 3 · Modelo comercial | Setup US$ 2.400, retainer US$ 250/mes y success fee del 15 % del margen incremental (tope anual US$ 1.200). KPI: seña cobrada de un lead atendido por el asistente. Ventana de conversión: 30 días | KPI de conversión con cohorte de 30 días del M7 |
| 4 · Implementación | Hitos de los primeros 30 días con responsable por rol, campos de atribución en HubSpot ligados al traceId de la bitácora y tres objeciones con su respuesta | traceId y `Auditoria_Agente` del M9 |

**Por qué cambia el payback respecto del M9:** el M9 lo calculó contra un costo interno de implementación de US$ 1.200. Acá se calcula desde el lado del cliente, con el setup y el retainer de la propuesta y con un ahorro que crece por etapas a medida que avanzan las fases. Las ventas adicionales quedan como upside y no entran en el cálculo.
