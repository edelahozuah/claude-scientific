# [TÍTULO DEL PROYECTO]

## Contexto
[Descripción del problema de investigación en 2-3 párrafos.
Incluir: dominio, gap que se investiga, enfoque metodológico.]

## Archivos clave
- `prompts/scope.md` — Alcance completo (RQs, referencias base)
- `[archivo_dominio]` — Restricciones del problema (si aplica)

## Workflow

### Búsqueda y lectura (Sonnet, hilo principal, usa academic-mcp)
- Usar `paper_search` para descubrimiento multi-fuente
- Usar `paper_download` para descargar PDFs a `papers/`
- Usar `paper_read` para extraer texto de PDFs descargados
- Seguir instrucciones en `.claude/skills/academic-search/SKILL.md`
- Guardar resultados en `found/`

### Extracción (Sonnet, hilo principal, usa academic-mcp)
- Tras leer un paper con `paper_read`, extraer info estructurada
- Seguir schema en `.claude/skills/paper-extraction/SKILL.md`
- Guardar fichas YAML en `extractions/`

### Redacción (Opus, subagente writer, archivos locales)
- Delegar al agente writer (modelo Opus) para redactar secciones
- Writer lee de `extractions/` y escribe en `drafts/`
- Documento consolidado final va a `output/`

Ver `AGENTS.md` para justificación detallada de modelo por tarea.

## Herramientas MCP disponibles (academic-mcp)
Servidor: [LinXueyuanStdio/academic-mcp](https://github.com/LinXueyuanStdio/academic-mcp)

- `paper_search`: búsqueda multi-fuente. Recibe lista de objetos
  `[{"searcher": "arxiv", "query": "...", "max_results": 10}]`.
  Searchers gratuitos: arxiv, semantic_scholar, crossref, core,
  pubmed, pubmed_central, biorxiv, medrxiv, google_scholar,
  iacr_eprint, researchgate.
- `paper_download`: descarga PDFs a `./papers`.
  Formato: `[{"searcher": "arxiv", "paper_id": "2106.12345"}]`.
- `paper_read`: extrae texto de PDFs descargados.
  Formato: `paper_read(path="papers/archivo.pdf")`.

## IMPORTANTE: Siempre preferir paper_search y paper_read sobre
WebSearch/Fetch para papers académicos. Usar WebSearch solo para
fuentes no académicas (datasets Zenodo, páginas universitarias, white papers).
