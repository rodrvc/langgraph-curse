# Módulo 2 — Lección 3: Running Experiments

Introduce `evaluate()` — la función que conecta Dataset + Agente + Evaluador y crea un experimento en LangSmith.

```python
results = evaluate(
    target_function,
    data="nombre-del-dataset",
    evaluators=[mi_evaluador],
)
```

El ejercicio usa un `dummy_app` con un evaluador trivial solo para aprender la mecánica. Nada real todavía.
