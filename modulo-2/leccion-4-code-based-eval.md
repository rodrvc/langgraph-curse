# Módulo 2 — Lección 4: Code-based Eval

Evalúa el **comportamiento interno** del agente, no la respuesta final.

El evaluador `schema_before_query` verifica que cuando el agente consulta la DB, primero inspeccione el schema (`PRAGMA table_info`) antes de hacer una query real. Score 1 si lo hace bien, 0 si no.

Un evaluador code-based es simplemente una función Python que recibe el trace completo (`run`) y retorna un score. No usa LLM, es determinista.

**Por qué todos salieron 1:** la mayoría de preguntas del dataset son sobre políticas, el agente nunca toca la DB. Score 1 automático = "no aplica".
