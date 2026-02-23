# Template: Revisión Sistemática del Estado del Arte con Claude

Repositorio base para realizar revisiones sistemáticas de literatura
académica usando Claude Code con [academic-mcp](https://github.com/LinXueyuanStdio/academic-mcp),
un servidor MCP que integra 19 fuentes académicas (arXiv, Semantic Scholar,
PubMed, IEEE, Scopus, Google Scholar, CORE, CrossRef, entre otras).

## Inicio rápido

### 1. Instalar academic-mcp
```bash
pip install academic-mcp
```
Verifica que funcione ejecutando `python -m academic_mcp` (debería
iniciar el servidor MCP por stdio).

### 2. Configurar el problema
Completa `prompts/scope.md` con tu problema, RQs y referencias base.
O usa `prompts/bootstrap.md` para que Claude genere la configuración
a partir de la descripción de tu problema.

### 3. Configurar API keys (opcional)
Edita `.mcp.json` y añade tus claves en los campos correspondientes.
Las fuentes gratuitas (arXiv, Semantic Scholar, PubMed, Google Scholar,
CrossRef, CORE, bioRxiv, medRxiv, ResearchGate, IACR ePrint) funcionan
sin key. Las fuentes con key (IEEE, Scopus, Springer, ScienceDirect)
son opcionales y amplían la cobertura según tu disciplina.

### 4. Iniciar la búsqueda
```
Lee .claude/skills/academic-search/SKILL.md y busca papers para RQ1
usando paper_search. Guarda resultados en found/round_1.yaml
```

### 5. Leer y extraer papers
```
Lee .claude/skills/paper-extraction/SKILL.md.
Usa paper_download para descargar el PDF y paper_read para leerlo.
Extrae la info al schema y guarda en extractions/[autor][año]_[keyword].yaml
```

### 6. Redactar secciones
```
Usa el agente writer para redactar la sección RQ1 a partir
de las fichas en extractions/. Guarda en drafts/section_rq1_v1.md
```

### 7. Consolidar
```
Usa el agente writer para consolidar todos los drafts en
output/estado_del_arte_v1.md siguiendo la estructura en
.claude/skills/survey-writing.md
```

## Estructura del repositorio

```
proyecto/
├── CLAUDE.md                          # Contexto del proyecto
├── AGENTS.md                          # Roles de agentes
├── .mcp.json                          # Config academic-mcp
├── .claude/
│   ├── settings.local.json            # Permisos y dominios
│   ├── agents/writer.md               # Subagente escritor
│   └── skills/
│       ├── academic-search/SKILL.md   # Protocolo de búsqueda
│       ├── paper-extraction/SKILL.md  # Schema de extracción
│       └── survey-writing.md          # Guía de redacción
├── prompts/
│   ├── scope.md                       # Problema + RQs + refs base
│   └── bootstrap.md                   # Prompt de configuración inicial
├── found/                             # Resultados de búsqueda (YAML)
├── papers/                            # PDFs descargados
├── extractions/                       # Fichas estructuradas (YAML)
├── drafts/                            # Borradores por sección (MD)
├── output/                            # Documento final consolidado
└── state/review_state.json            # Progreso del proyecto
```

## Pipeline

```
Búsqueda → Descarga → Lectura → Extracción → Redacción → Consolidación
   ↓          ↓          ↓          ↓            ↓            ↓
found/     papers/    papers/   extractions/   drafts/      output/
```

## Fuentes academic-mcp por disciplina

| Disciplina | Fuentes prioritarias (searchers) | Keys necesarias |
|-----------|----------------------------------|-----------------|
| CS / Ingeniería | `semantic_scholar`, `ieee`, `arxiv`, `acm` | IEEE (opcional) |
| Biomedicina | `pubmed`, `pubmed_central`, `biorxiv`, `semantic_scholar` | Ninguna |
| Ciencias Sociales | `scopus`, `core`, `crossref`, `jstor` | Scopus |
| Física / Matemáticas | `arxiv`, `semantic_scholar`, `springer` | Springer (opcional) |
| Criptografía / Seguridad | `iacr_eprint`, `arxiv`, `semantic_scholar` | Ninguna |

## Tipos de revisión soportados

- **Narrativa / Estado del arte** — Configuración base del template
- **Sistemática (PRISMA)** — Añadir skill de screening en dos fases
- **Scoping review** — RQs más amplias, schema reducido
- **Meta-análisis** — Añadir carpeta `data/` y campos cuantitativos al schema

## Checklist de inicio

- [ ] `pip install academic-mcp` ejecutado
- [ ] `prompts/scope.md` con al menos 3 RQs y términos de búsqueda
- [ ] `.mcp.json` con API keys para fuentes de pago (si aplica)
- [ ] `state/review_state.json` inicializado con targets por RQ
- [ ] Carpetas `found/`, `papers/`, `extractions/`, `drafts/`, `output/` creadas
- [ ] Referencias base del investigador listadas en scope.md
