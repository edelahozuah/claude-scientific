# Academic Search Skill

## Objetivo
Descubrir papers relevantes para cada RQ usando búsqueda sistemática.

## MCP: academic-mcp (LinXueyuanStdio/academic-mcp)

Instalación: `pip install academic-mcp`

### Sintaxis de `paper_search`
La herramienta recibe una lista de objetos. Cada objeto especifica
una fuente (`searcher`) y una query:

```python
paper_search([
  {"searcher": "arxiv", "query": "graph coloring metaheuristic", "max_results": 10},
  {"searcher": "semantic_scholar", "query": "graph coloring metaheuristic", "max_results": 10}
])
```

Searchers disponibles (gratuitos): `arxiv`, `semantic_scholar`, `crossref`,
`core`, `pubmed`, `pubmed_central`, `biorxiv`, `medrxiv`, `google_scholar`,
`iacr_eprint`, `researchgate`.

Searchers con API key: `ieee`, `scopus`, `springer`, `sciencedirect`.

Searchers con acceso institucional: `acm`, `web_of_science`, `jstor`.

### Sintaxis de `paper_download`
```python
paper_download([
  {"searcher": "arxiv", "paper_id": "2106.12345"}
])
```
Los PDFs se guardan en la ruta configurada en `ACADEMIC_MCP_DOWNLOAD_PATH`
(por defecto `./papers`).

### Sintaxis de `paper_read`
```python
paper_read(path="papers/2106.12345.pdf")
```
Extrae el texto del PDF descargado.

## Protocolo por ronda

### Ronda 1: Búsqueda directa
1. Leer `prompts/scope.md` para obtener RQs y referencias base
2. Para cada RQ, formular 2-3 queries usando términos clave del dominio
3. Ejecutar `paper_search` lanzando la misma query en 2-3 fuentes simultáneas:
   ```python
   paper_search([
     {"searcher": "semantic_scholar", "query": "...", "max_results": 15},
     {"searcher": "arxiv", "query": "...", "max_results": 15},
     {"searcher": "crossref", "query": "...", "max_results": 10}
   ])
   ```
4. Filtrar resultados por relevancia (título + abstract)
5. Hacer snowballing: para cada paper relevante encontrado,
   buscar sus referencias citadas y papers que lo citan

### Ronda 2: Llenado de gaps
1. Revisar cobertura actual en `state/review_state.json`
2. Identificar RQs con cobertura < target
3. Reformular queries con sinónimos y términos alternativos
4. Buscar en fuentes complementarias (CORE, PubMed, Google Scholar)
5. Repetir snowballing sobre nuevos hallazgos

## Formato de salida (YAML)

```yaml
round: 1
date: "YYYY-MM-DD"
queries:
  - query: "términos de búsqueda"
    searchers: [semantic_scholar, arxiv, crossref]
    results_count: 45
    relevant_count: 12

papers:
  - id: "DOI:10.xxxx/xxxxx"
    title: "Título del paper"
    authors: ["Apellido1", "Apellido2"]
    year: 2020
    venue: "Nombre de la revista/conferencia"
    relevance: high|medium|low
    rqs: [1, 3, 4]
    searcher: semantic_scholar|arxiv|ieee|scopus|crossref|core|pubmed
    found_via: direct|snowball_citing|snowball_refs
    notes: "Breve nota de por qué es relevante"
```

## Criterios de relevancia
- **Alta:** Aborda directamente una RQ con resultados empíricos
- **Media:** Relacionado tangencialmente, aporta contexto o método
- **Baja:** Solo referencia al tema, sin contribución directa

## Cuándo parar
- Cada RQ alcanza su target de papers (definido en scope.md)
- O se alcanza saturación: 3 queries consecutivas con menos del 5% de papers nuevos únicos
