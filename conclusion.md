# Conclusión — Building Reliable Agents

El curso cierra con el ciclo completo de un agente confiable en producción.

## El ciclo completo
```
Desarrollar agente
  → M1: Observabilidad (tracing con LangSmith)
  → M2: Evals offline (datasets + evaluadores antes de deployar)
  → M3: Evals online + Automations (monitoreo continuo en producción)
  → Detectar problemas → mejorar agente → repeat
```

## Qué aprendiste
- **M1 — Observation:** LangSmith, @traceable, wrap_openai, thread_id para conversaciones
- **M2 — Evaluation:** datasets, code-based eval, LLM-as-judge, pairwise eval, aevaluate()
- **M3 — Production:** insights agent, online evals, automations en UI

## El agente Emma al final del curso
- `agent_v5.py` — versión final con RAG (knowledge base) + SQL (inventory DB) + memoria de conversación
- Evaluada con code-based (schema check) y LLM-as-judge (conciseness)
- Comparada contra v4 con pairwise eval
- Monitoreada con 1,000 traces sintéticos en LangSmith

## Takeaway principal
Un agente confiable no es solo el modelo — es el **sistema de observabilidad y evaluación** alrededor del modelo.
