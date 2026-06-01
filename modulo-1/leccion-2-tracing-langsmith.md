# Módulo 1 — Lección 2: Tracing con LangSmith

**Fuente:** [Curso Building Reliable Agents, M1 L2](https://academy.langchain.com/courses/take/building-reliable-agents/multimedia/72509388-lesson-2-tracing-with-langsmith)

## ¿Qué es esto?

Cómo instrumentar agentes para que cada llamada al LLM, tool call y decisión quede registrada en LangSmith (observabilidad/debugging).

---

## Setup base (siempre necesario)

`.env` en la raíz del proyecto:

```bash
LANGSMITH_API_KEY=your_api_key_here
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=your_project_name
MODEL_PROVIDER_KEY=your_api_key_here
```

```python
from dotenv import load_dotenv
load_dotenv()
```

---

## Escenario 1: Con integración nativa (LangChain/LangGraph)

Si usas LangChain o LangGraph, **solo con las vars de entorno ya tracéa automáticamente**.
No hace falta código extra.

Frameworks con integración nativa:
- LangChain, LangGraph, Deep Agents
- Claude Agent SDK
- OpenAI Agent SDK
- Vercel AI SDK
- Claude Code
- OpenTelemetry (OTel)

---

## Escenario 2: Tracing manual (frameworks sin integración)

### Paso 1: Wrappear las llamadas al LLM

```python
from openai import OpenAI
from langsmith.wrappers import wrap_openai

client = OpenAI()
wrapped_client = wrap_openai(client)  # ahora tracéa automáticamente
```

Wrappers disponibles: `wrap_openai`, `wrap_anthropic`, `wrap_gemini`

### Paso 2: Decorator `@traceable` en funciones clave

```python
from langsmith import traceable

@traceable(run_type="tool")  # run_type categoriza en la UI
def weather_retriever():
    return "It is sunny today"

@traceable
def agent(question: str) -> dict:
    # tu pipeline aquí
    ...
```

Usar `@traceable` en:
- Tool calls → `run_type="tool"`
- Pipeline/orquestación principal

> **Importante:** Retornar el **mensaje completo** (lista de mensajes), no solo la respuesta final. Así LangSmith ve todos los pasos intermedios y tool calls.

### Paso 3: Agrupar traces en threads (conversaciones)

Para que LangSmith agrupe toda una conversación junta, pasar metadata con una de estas keys:
- `session_id`
- `thread_id`  
- `conversation_id`

```python
@traceable(metadata={"thread_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479"})
def chat_pipeline(messages: list):
    ...
```

El valor puede ser cualquier string — se recomienda UUID.

---

## Historial de conversación (stateful agents)

LangSmith **observa** el historial, pero **no lo almacena** para el agente. Debes manejarlo tú:

```python
# Almacén en memoria (en producción usar DB)
thread_store: dict[str, list] = {}

def get_thread_history(thread_id: str) -> list:
    return thread_store.get(thread_id, [])

def save_thread_history(thread_id: str, messages: list):
    thread_store[thread_id] = messages
```

Flujo:
1. Cargar historial del thread
2. Combinar historial + nuevo mensaje
3. Llamar al LLM
4. Guardar conversación completa (historial + input + respuesta)

---

## Resumen rápido

| Caso | Solución |
|------|----------|
| LangChain/LangGraph | Solo vars de entorno, automático |
| OpenAI/Anthropic directo | `wrap_openai` + `@traceable` |
| Agrupar conversación | Metadata con `thread_id` |
| Historial persistente | Manejarlo tú (dict/DB) + `thread_id` |
