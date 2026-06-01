# Módulo 2 — Lección 1: Evaluating Agents

**Tipo:** Conceptual (sin código)

## Los 3 componentes de una evaluación

| Componente | Qué es |
|---|---|
| **Dataset** | Colección de ejemplos: inputs + outputs esperados |
| **Target function** | Tu agente o la parte que querés testear |
| **Evaluator** | Función que le pone un score al output |

## Offline vs Online

| | Offline | Online |
|---|---|---|
| **Cuándo** | Pre-deploy, durante desarrollo | En producción |
| **Datos** | Dataset curado con reference outputs | Traces reales sin reference outputs |
| **Usos** | Benchmarking, regression testing, unit tests | Monitoreo, anomaly detection |

## Tipos de evaluadores

| Tipo | Cómo funciona | Cuándo usarlo |
|---|---|---|
| **Code** | Función determinista | Formato exacto, estructura, exact match |
| **LLM-as-judge** | Un LLM puntúa el output | Calidad subjetiva: claridad, tono |
| **Pairwise** | Compara 2 outputs entre sí | Cuando es difícil dar score absoluto |

## Reference-free vs Reference-based

- **Reference-free:** no necesita respuesta correcta → sirve offline Y online (safety, formato, calidad general)
- **Reference-based:** necesita el output esperado → solo offline (correctness, exact match, factual accuracy)

## Para agentes: 3 cosas a evaluar
1. **Final response** — ¿La respuesta final es correcta?
2. **Trajectory** — ¿El agente tomó el camino esperado? (tool calls en orden correcto)
3. **Single step** — ¿Un paso específico fue el correcto?
