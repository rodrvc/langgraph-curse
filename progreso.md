# Progreso del Curso — Building Reliable Agents

**Inicio:** 2026-05-25
**Ultima actualizacion:** 2026-05-27

---

## Modulo 0: Getting Started
| Leccion | Estado | Fecha |
|---------|--------|-------|
| Intro + Setup | COMPLETADA | 2026-05-25 |

---

## Modulo 1: Observation
| Leccion | Estado | Fecha | Notas |
|---------|--------|-------|-------|
| L1: Observability | COMPLETADA | 2026-05-25 | Conceptual, sin codigo |
| L2: Tracing con LangSmith | COMPLETADA | 2026-05-25 | Ejercicio third_party_agent.py OK |
| L3: Analyzing your Agent | COMPLETADA | 2026-05-26 | Exploracion UI LangSmith: vistas Messages/Turns/Details, traces reales con RateLimitError |

### Conceptos dominados (M1)
- [x] Para que sirve LangSmith (observabilidad de agentes)
- [x] Env vars: LANGSMITH_API_KEY, LANGSMITH_TRACING, LANGSMITH_PROJECT
- [x] wrap_openai / wrap_anthropic para tracing manual
- [x] Decorator @traceable y run_type
- [x] Diferencia tracing automatico vs manual

### Conceptos por reforzar (M1)
- [ ] Agrupar traces con thread_id (teoria vista, practica pendiente)
- [ ] Manejo de historial de conversacion (stateful agents)
- [ ] Navegar la UI de LangSmith para analizar traces

### Practica sugerida antes de M1-L3
1. Abrir LangSmith y explorar los traces que generaste con third_party_agent.py
2. Modificar el ejercicio para agregar thread_id a los traces
3. Correr el agente 2-3 veces y verificar que los traces se agrupan

---

## Modulo 2: Evaluation
| Leccion | Estado | Fecha | Notas |
|---------|--------|-------|-------|
| L1: Evaluating Agents | COMPLETADA | 2026-05-26 | Conceptual: Dataset+Target+Evaluator, Offline vs Online, tipos de evaluadores |
| L2: Creating Datasets | COMPLETADA | 2026-05-26 | Dataset OfficeFlow subido via CSV, sin reference outputs |
| L3: Running Experiments | COMPLETADA | 2026-05-26 | Intro a evaluate(), dummy_app |
| L4: Eval 1 - Code-based Eval | COMPLETADA | 2026-05-26 | schema_before_query con agent_v5, todos score 1 |
| L5: Eval 2 - LLM as Judge | COMPLETADA | 2026-05-26 | Conciseness evaluator en UI, escala continua, aevaluate() sin evaluadores en código |
| L6: Eval 3 - Pairwise Evaluations | COMPLETADA | 2026-05-26 | v4 vs v5, scores iguales por diferencias sutiles entre versiones |

---

## Modulo 3: Moving Towards Production
| Leccion | Estado | Fecha | Notas |
|---------|--------|-------|-------|
| L1: Moving Towards Production | COMPLETADA | 2026-05-27 | Conceptual: ciclo prod, 3 preguntas clave |
| L2: Insights Agent | COMPLETADA | 2026-05-27 | Agente sobre API LangSmith, 1000 traces sintéticos subidos |
| L3: Online Evals | COMPLETADA | 2026-05-27 | Evals en tiempo real sobre traces de prod, config en UI |
| L4: Automations | COMPLETADA | 2026-05-27 | Trigger + Action, webhook/dataset/annotation queue |

---

## Conclusion
| Leccion | Estado | Fecha |
|---------|--------|-------|
| Conclusion | COMPLETADA | 2026-05-27 |

---

## Resumen de progreso
- **Completadas:** 15 de 15 lecciones
- **Progreso:** 100%
- **Curso completado:** 2026-05-27
