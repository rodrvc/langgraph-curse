# Handoff — Building Reliable Agents Course

> Sesión: 2026-05-26 | Progreso: 10/15 lecciones (67%)

## Next step

Arrancar **Módulo 3 — L1: Moving Towards Production**.

Antes de L1, el estudiante debe correr el setup del módulo:
```bash
cd lca-reliable-agents/python/module-3/lesson-2
uv run --env-file ../.env python upload_traces.py
```
Esto sube ~1,000 traces sintéticos a LangSmith (proyecto `lca-reliable-agents`). Sin esto las lecciones L2, L3, L4 no tienen datos para trabajar.

---

## Estado al cierre

### Completado hoy (2026-05-26)
- M1-L3: Analyzing your Agent — UI de LangSmith, vistas Messages/Turns/Details
- M2 completo: evaluaciones offline con code-based eval, LLM-as-judge y pairwise

### Pendiente
- M3-L1: Moving Towards Production (conceptual)
- M3-L2: Insights Agent
- M3-L3: Online Evals
- M3-L4: Automations
- Conclusion

---

## Contexto del proyecto

- **Repo del curso:** `lca-reliable-agents/python/`
- **Notas del curso:** `langgraph-curse/`
- **Correr scripts:** siempre con `uv run --env-file .env` desde `python/`
- **Agente del curso:** Emma, customer support de OfficeFlow (agent_v5.py)
- **Dataset en LangSmith:** `officeflow-dataset` (25 preguntas, sin reference outputs)
- **Skill para guardar notas:** `langgraph-course-notes` (ya instalado)

