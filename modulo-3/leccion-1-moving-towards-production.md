# Módulo 3 — Lección 1: Moving Towards Production

Antes de deployar, necesitas un sistema de observabilidad continuo alrededor del agente, no solo evals offline.

## Conceptos clave
- **El problema** — offline evals validan antes del deploy, pero no detectan errores en producción real
- **Ciclo de producción** — Traces reales → Evals online → Alertas → Mejoras → repeat
- **Tres preguntas clave antes de ir a prod:**
  1. ¿Qué tan bien está funcionando mi agente? (métricas reales)
  2. ¿Cómo detecto cuando algo sale mal? (evals online)
  3. ¿Cómo mejoro iterativamente? (feedback continuo)

## Lo que construye el módulo
```
Producción
  → Traces reales en LangSmith (ya tienes esto desde M1)
  → Insights Agent (L2) — analizar patrones en los traces
  → Online Evals (L3) — evaluar en tiempo real
  → Automations (L4) — alertas y acciones automáticas
```

## Gotchas
- Sin observabilidad en prod, solo sabes que algo falló cuando el usuario se queja
