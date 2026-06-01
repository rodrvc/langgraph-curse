# Módulo 2 — Lección 5: LLM as Judge

Usa un segundo LLM para evaluar criterios subjetivos que código no puede medir: conciseness, helpfulness, tono.

## Conceptos clave
- El evaluador se configura en la **UI de LangSmith** y se ata al dataset — no en el código
- El script corre `aevaluate()` sin pasar evaluadores, LangSmith los aplica automáticamente
- Usa **tu API key** de OpenAI — no es gratis, cada evaluación es una llamada al LLM

## Gotchas
- Los evaluadores prebuilt pueden usar escala binaria (0/1) o continua (0-5) — verificar antes de correr
- Valores > 1 son normales si el evaluador usa escala 0-5
- Delay normal en la UI — LangSmith va mostrando scores a medida que el LLM juez evalúa cada run
