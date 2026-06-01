# Módulo 1 — Lección 3: Analyzing your Agent

**Fuente:** Curso Building Reliable Agents, M1 L3
**Tipo:** Práctica en UI de LangSmith (sin código nuevo)

## Las 3 vistas de un trace

| Vista | Atajo | Para qué |
|-------|-------|----------|
| **Messages** | `M` | Escanear el thread completo: inputs, outputs, tool calls. Encontrar dónde está el problema. |
| **Turns** | `T` | Overview estructural por turno. Útil si no hay mensajes renderizables. |
| **Details** | `D` | Debugging: inputs, outputs, timing, tokens, errores de un run específico. |

## Flujo recomendado
1. Abrir thread → vista **Messages** → identificar el turno/tool call sospechoso
2. Click en ese mensaje → salta a **Details** → inspeccionar en profundidad
3. Volver a **Messages** para seguir escaneando

## Anotaciones
- Click en **Annotate** (arriba derecha) para agregar feedback manual a cualquier run
- Se puede anotar cualquier run intermedio, no solo el root
- Útil para marcar runs buenos/malos y construir datasets

## Importante
- Sin `thread_id` en la metadata → solo ves traces individuales, sin tab Threads ni Turns
- Con `thread_id` → los runs se agrupan como conversación navegable

## Lo que el estudiante vio en práctica
- Proyecto `lca-reliable-agents` en LangSmith con 4 runs del agente
- 3 runs exitosos + 1 con `RateLimitError` (quota de API)
- Pudo leer latencia, tokens y el error exacto desde la vista Details
- Tab Threads vacía porque `third_party_agent.py` no tiene `thread_id`
