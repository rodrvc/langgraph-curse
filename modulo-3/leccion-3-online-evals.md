# Módulo 3 — Lección 3: Online Evals

Evals que corren automáticamente sobre cada trace de producción en tiempo real, sin intervención manual.

## Conceptos clave
- **Online eval vs offline eval** — offline corre sobre un dataset fijo antes de deployar; online corre sobre traces reales en producción mientras el agente está vivo
- **Configuración en LangSmith UI** — se define un evaluador (prompt LLM-as-judge) que se aplica a todos los nuevos traces del proyecto
- **Sampling** — puedes evaluar el 100% de traces o un porcentaje (útil en prod con alto volumen)
- **Score automático** — cada trace recibe un score que queda guardado en LangSmith para monitoreo

## Flujo
```
Nuevo trace llega a LangSmith
  → Online evaluator se dispara automáticamente
  → LLM-as-judge evalúa el trace
  → Score queda asignado al trace
  → Visible en la UI y usable en Automations (L4)
```

## Gotchas
- Los evaluadores online usan tokens extra (LLM llamando a LLM) — considerar el costo en alto volumen
- El mismo tipo de evaluador que en offline (conciseness, correctness, etc.) pero se configura en la UI, no en código
