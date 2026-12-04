# Pre-entrega 6 · Circuito cerrado de Voice AI

Esta etapa le suma una **capa de voz** al agente de leads de **Brújula Viajes** del M5: el cliente manda una nota de voz por Telegram y recibe la respuesta en audio.

Informe completo: [`PreEntrega_Modulo6_DiegoCostanzo.pdf`](PreEntrega_Modulo6_DiegoCostanzo.pdf). Al final tiene dos anexos: el JSON de la capa de voz (A) y el JSON completo del workflow (B).

## Circuito

```
Telegram_Trigger_Voz → Descargar_Audio → Whisper_Transcribir (data, es) → Audio_Vacio_o_Corrupto (IF)
   true  → Telegram_Contingencia ("no logré escuchar tu audio…")
   false → Agente_Voz (Tools Agent: Gemini + respaldo, memoria por chat,
                       buscar_politicas_voz = RAG M5, avisar_asesor = Slack)
             → ElevenLabs_TTS (Eleven Multilingual v2, stability 0,75, similarity_boost 0,75)
             → Telegram_Enviar_Audio (Send Audio, binario data, texto como caption)
   errores: agente → Telegram_Error_Agente · ElevenLabs → Telegram_Texto_Sin_Audio
```

- **System prompt de voz:** respuestas de 200 caracteres como máximo, sin enlaces, viñetas ni emojis. Además, el nodo de ElevenLabs filtra esos elementos y corta el texto en 220 caracteres.
- **Privacidad:** *Save successful/failed production executions* = **Do not save**. Ningún nodo guarda el audio: el binario solo existe durante la ejecución.
- **Descarga del audio:** el Telegram Trigger de n8n no descarga las notas de voz, solo fotos, documentos y videos. Por eso `Descargar_Audio` (Telegram → File → Get) deja el `.oga` en el binario `data` antes de Whisper.

## Contenido

| Ruta | Qué es |
|---|---|
| `manager_m6_voz.json` | Workflow completo: M5 + capa de voz, 68 nodos |
| `capa_voz_m6.json` | Solo los 16 nodos que agrega el M6 y sus conexiones; se puede pegar en el lienzo con Ctrl+V |
| `capturas/` | Lienzo, configuración de cada nodo, ejecuciones y Settings |

## Cómo importarlo

1. Importar `manager_m6_voz.json`. Requiere lo mismo que el M5: sub-workflows del M2, base de Airtable del M3 y tool del RAG del M5. Ver los README de esas carpetas.
2. Instalar el nodo verificado **ElevenLabs** (`@elevenlabs/n8n-nodes-elevenlabs`) desde el panel de nodos.
3. Crear las credenciales:
   - **Telegram API** con el token del bot creado con BotFather.
   - **ElevenLabs API** con permisos de Text to Speech y lectura de Voices.
   - **OpenAI**: en n8n Cloud alcanzan los *Gateway credits*; en otro caso, una API key propia. Al importar, `Whisper_Transcribir` es el único nodo que avisa que le falta la credencial: hay que abrirlo y elegirla. Lo verifiqué importando el JSON en un workflow nuevo, que cargó los 68 nodos.
4. Revisar en *Settings* que las ejecuciones de producción estén en *Do not save*.
5. Elegir *Execute → From Telegram_Trigger_Voz* y mandarle una nota de voz al bot.
