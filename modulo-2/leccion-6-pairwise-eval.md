# Módulo 2 — Lección 6: Pairwise Evaluations

Compara dos versiones del agente entre sí en vez de dar un score absoluto. Más fácil para el LLM judge elegir "cuál es mejor" que poner un número.

## Conceptos clave
- 1 evaluador que recibe 2 outputs → decide cuál gana (no 2 evaluadores)
- `randomize_order=True` — evita que el LLM siempre prefiera la primera respuesta
- Flujo: corre experimento A → corre experimento B → compara con pairwise

## Gotchas
- Si las diferencias entre versiones son sutiles, el pairwise dará empate — necesitas versiones más distintas para ver diferencias claras
- El pairwise mide qué versión es mejor en relativo, no qué tan buena es en absoluto
