# Flashcards — Modulo 1: Observation & Tracing

---

### Card 1: LangSmith en una frase
**Q:** Para que sirve LangSmith?
**A:** Es el debugger/observador de tus agentes. Te deja ver cada llamada al LLM, cada tool call, y cada decision que tomo el agente, con tiempos y costos.

---

### Card 2: Tracing automatico vs manual
**Q:** Cuando el tracing es automatico y cuando necesitas codigo extra?
**A:**
- **Automatico**: Si usas LangChain, LangGraph, Claude Agent SDK, OpenAI Agent SDK, Vercel AI SDK. Solo necesitas las env vars.
- **Manual**: Si usas SDKs directos (openai, anthropic). Necesitas `wrap_openai(client)` + `@traceable`.

---

### Card 3: Env vars obligatorias
**Q:** Que variables de entorno necesitas para que LangSmith funcione?
**A:**
```
LANGSMITH_API_KEY=tu_key
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=nombre_proyecto
```

---

### Card 4: wrap_openai
**Q:** Que hace `wrap_openai(client)` y por que lo necesitas?
**A:** Envuelve el cliente de OpenAI para que cada llamada al LLM se registre automaticamente en LangSmith. Sin esto, LangSmith no ve las llamadas directas al SDK.

---

### Card 5: @traceable
**Q:** Para que sirve el decorator `@traceable` y cuando usas `run_type`?
**A:** Registra la ejecucion de una funcion como un "run" en LangSmith. Usas `run_type="tool"` para que aparezca categorizado como tool call en la UI. Sin run_type, aparece como run generico.

---

### Card 6: Agrupar en threads
**Q:** Como haces para que LangSmith agrupe varios mensajes de una conversacion juntos?
**A:** Pasas metadata con `thread_id` (o `session_id` o `conversation_id`):
```python
@traceable(metadata={"thread_id": "uuid-aqui"})
```

---

### Card 7: Historial de conversacion
**Q:** LangSmith maneja el historial de conversacion del agente?
**A:** No. LangSmith solo observa. Tu debes manejar el historial (guardar/cargar mensajes) y pasarlo al LLM en cada llamada.

---

### Card 8: Que retornar en @traceable
**Q:** Por que es importante retornar la lista completa de mensajes en una funcion @traceable?
**A:** Porque asi LangSmith puede ver todos los pasos intermedios (tool calls, razonamiento). Si solo retornas la respuesta final, pierdes visibilidad del proceso.

---

## Como usar estas flashcards
1. Lee la pregunta (Q), intenta responder sin mirar
2. Compara con la respuesta (A)
3. Si fallaste, marca la card para revision
4. Repite las marcadas antes de la proxima sesion
