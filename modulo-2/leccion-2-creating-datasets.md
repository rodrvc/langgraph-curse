# Módulo 2 — Lección 2: Creating Datasets

## Estructura de un ejemplo

```python
{
    "inputs":  {"question": "..."},   # lo que le pasás al agente
    "outputs": {"answer": "..."},     # respuesta esperada (opcional)
}
```

## Formas de crear un dataset

| Método | Cuándo usarlo |
|---|---|
| **SDK** (`client.create_dataset`) | Desde código, durante desarrollo |
| **Desde traces en UI** | Convertir runs reales (especialmente malos) en ejemplos |
| **Importar CSV/JSONL** | Dataset ya preparado |
| **Sintético con IA** | Escalar un dataset existente |

## Dataset sin reference outputs
Válido cuando el output correcto es subjetivo (ej: "resume este texto"). Se usa con evaluadores reference-free.

## El dataset del curso
- Archivo: `python/module-2/lesson-2/officeflow-dataset.csv`
- Agente: **OfficeFlow** (customer support de tienda de insumos de oficina)
- Solo tiene `question` como input — sin reference outputs
- Se sube vía **Import CSV** en LangSmith → Datasets & Experiments

## Flujo completo de evaluación

```python
from langsmith import evaluate

evaluate(
    target_function,          # tu agente
    data="nombre-del-dataset",
    evaluators=[mi_evaluador],
    experiment_prefix="v1",
)
```

Esto genera nuevos traces sobre cada ejemplo del dataset → los evalúa → guarda los scores en LangSmith.
