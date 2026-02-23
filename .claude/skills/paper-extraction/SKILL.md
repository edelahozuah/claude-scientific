# Paper Extraction Skill

## Objetivo
Extraer información estructurada de cada paper leído con `paper_read`.

## Schema YAML

```yaml
paper_id: "DOI o identificador"
title: "Título completo"
authors:
  - name: "Nombre Apellido"
    affiliation: "Universidad/Instituto"
year: 2020
venue: "Nombre de revista/conferencia"
type: journal|conference|preprint|book_chapter

abstract: |
  Resumen del paper (copiar o sintetizar si es muy largo)

problem:
  description: "Qué problema resuelve"
  domain: "Dominio específico"

methodology:
  approach: "Descripción del método"
  type: exact|heuristic|metaheuristic|hybrid|ml_based|analytical
  base_algorithm: "Algoritmo base si aplica"
  key_innovation: "Qué aporta de nuevo"

experiments:
  benchmarks: ["Nombre de benchmarks usados"]
  metrics: ["Métricas reportadas"]
  baselines: ["Contra qué se compara"]
  key_results: |
    Resultados principales en texto libre

relevance:
  rqs: [1, 3]
  contribution_type: method|theory|empirical|survey|benchmark
  strength: high|medium|low

connections:
  builds_on: ["ref1", "ref2"]
  contradicts: ["ref3"]
  extends: ["ref4"]

gaps_identified: |
  Gaps o limitaciones que el propio paper reconoce

quotes:
  - text: "Cita textual relevante (literal)"
    page: 5
    context: "Para qué sirve esta cita en la revisión"

notes: |
  Observaciones adicionales del investigador/Claude
```

## Instrucciones de extracción
1. Usar `paper_read` para acceder al contenido completo
2. Si el paper es muy largo, priorizar: abstract, intro, método, conclusiones
3. Completar TODOS los campos; usar "N/A" si no aplica
4. Las citas textuales deben ser literales y con número de página
5. El campo `connections` es crítico para snowballing y narrativa
6. Guardar como `extractions/[apellido][año]_[keyword].yaml`

## Ejemplo de nombre de archivo
- `extractions/smith2021_graph_coloring.yaml`
- `extractions/gonzalez2023_metaheuristic.yaml`
