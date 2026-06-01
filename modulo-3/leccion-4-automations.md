# Módulo 3 — Lección 4: Automations

Reglas automáticas en LangSmith que disparan acciones cuando los scores de evals online superan/bajan un umbral.

## Conceptos clave
- **Automation** — combinación de: Trigger (condición) + Action (qué hacer)
- **Triggers** — basados en scores de online evals: "si score < 0.5 en los últimos 100 traces"
- **Actions disponibles:**
  - Agregar trace a un dataset (para revisión manual o re-entrenamiento)
  - Enviar webhook (integrar con Slack, PagerDuty, sistemas propios)
  - Agregar a annotation queue (para que un humano revise)

## Casos de uso típicos
- Score bajo → agregar automáticamente a annotation queue para revisión humana
- Score bajo → webhook a Slack para alertar al equipo
- Score alto → agregar a dataset de ejemplos buenos para future evals

## Flujo completo M3
```
Prod traces → Online Eval (L3) → Score → Automation rule (L4)
                                              ↓
                              Dataset / Webhook / Annotation Queue
```

## Gotchas
- Las automations se configuran 100% desde la UI de LangSmith, sin código
- El ciclo completo (trace → eval → automation → acción) puede tardar segundos o minutos según volumen
