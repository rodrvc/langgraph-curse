# Módulo 3 — Lección 2: Insights Agent

Construir un agente que consulta la API de LangSmith para responder preguntas sobre tus traces de producción.

## Conceptos clave
- **LangSmith API** — expone endpoints para listar runs, filtrar por proyecto, leer inputs/outputs
- **Insights Agent** — agente LLM con herramientas que llaman a la API de LangSmith; responde preguntas como "¿qué categorías llegan más?" o "¿dónde falla Emma?"
- **Traces sintéticos** — 1,000 traces generados (200 por categoría) para tener datos reales que analizar:
  - `inventory` — preguntas de stock
  - `policy` — devoluciones, envíos, políticas
  - `out_of_scope` — cosas que Emma no maneja
  - `both` — inventario + política en un mensaje
  - `website_troubleshooting` — problemas con el portal

## Setup
```bash
# Subir traces sintéticos (necesario para que L3 y L4 tengan datos)
cd python/module-3/lesson-2
uv run --env-file ../../.env python upload_traces.py
```

## Gotchas
- Los traces se suben con timestamps desplazados al presente (para que aparezcan como recientes en LangSmith)
- Sin correr `upload_traces.py`, las lecciones siguientes no tienen datos para trabajar
