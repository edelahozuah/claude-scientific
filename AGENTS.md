# Agentes del Proyecto

## Agente Principal (hilo principal de Claude)
- **Rol:** Coordinador, buscador, lector, extractor
- **Modelo recomendado:** Sonnet (buen balance velocidad/costo para
  tareas iterativas de búsqueda y extracción). Usar Opus solo si la
  extracción de un paper particularmente denso requiere razonamiento
  complejo.
- **Herramientas:** MCP (paper_search, paper_read, paper_download),
  WebSearch, WebFetch
- **Responsabilidades:**
  - Ejecutar búsquedas según protocolo en academic-search skill
  - Leer papers y extraer información al schema
  - Gestionar estado del proyecto (review_state.json)
  - Delegar redacción al subagente writer

## Subagente: Writer
- **Definición:** `.claude/agents/writer.md`
- **Rol:** Redactor académico
- **Modelo recomendado:** Opus. La redacción académica es la tarea
  que más se beneficia de razonamiento profundo: síntesis entre
  múltiples fuentes, construcción de narrativa coherente, detección
  de contradicciones y articulación de gaps. Es el paso donde la
  calidad del modelo impacta directamente en el resultado final.
- **Acceso:** Solo archivos locales (NO tiene MCP)
- **Lee de:** `extractions/`, `prompts/scope.md`
- **Escribe en:** `drafts/`, `output/`

## [OPCIONAL] Subagente: Critic
- **Rol:** Revisor de calidad y coherencia
- **Modelo recomendado:** Opus. Necesita capacidad de razonamiento
  comparable al writer para detectar errores de lógica, omisiones
  y debilidades argumentativas.
- **Lee de:** `drafts/`, `extractions/`
- **Escribe en:** `drafts/` (revisiones), `state/quality_log.json`

## Guía de selección de modelo por tarea

La lógica es simple: usar el modelo más barato que no comprometa
la calidad del paso. Los pasos de búsqueda y extracción son
mecánicos (seguir un schema, formular queries); los de redacción
y revisión son intelectuales (sintetizar, argumentar, evaluar).

| Tarea | Modelo | Razón |
|-------|--------|-------|
| Formular queries de búsqueda | Sonnet | Mecánico: combinar términos del scope |
| Filtrar resultados por relevancia | Sonnet | Clasificación título+abstract, alto volumen |
| Leer papers (`paper_read`) | Sonnet | Procesamiento de texto, no requiere razonamiento profundo |
| Extraer fichas YAML | Sonnet | Seguir schema estructurado; Opus si el paper es muy denso |
| Snowballing (identificar refs clave) | Sonnet | Evaluación rápida de conexiones |
| Redactar secciones del survey | **Opus** | Síntesis narrativa, comparación entre fuentes |
| Consolidar documento final | **Opus** | Integración de secciones, coherencia global |
| Revisión de calidad (Critic) | **Opus** | Detección de debilidades argumentativas |
| Actualizar review_state.json | Haiku | Actualizar contadores, tarea trivial |

## Configuración práctica en Claude Code

Para el hilo principal (Sonnet por defecto):
```bash
claude --model sonnet
```

Para delegar al writer con Opus usando el Task tool:
```
Usa el agente writer (modelo opus) para redactar la sección RQ1...
```

En el Task tool de Claude Code, el parámetro `model` controla
qué modelo usa el subagente. El agente principal puede correr en
Sonnet y delegar a Opus solo cuando toca redactar o revisar.

## Cuándo delegar vs. hacer directamente

| Tarea | Ejecutor | Razón |
|-------|----------|-------|
| Buscar papers | Principal | Necesita MCP |
| Leer papers | Principal | Necesita MCP |
| Extraer fichas | Principal | Necesita MCP + schema |
| Redactar secciones | Writer (Opus) | Trabajo largo, contexto focalizado, calidad máxima |
| Revisar coherencia | Critic (Opus) | Perspectiva fresca, sin sesgo de redacción |
| Consolidar final | Writer (Opus) | Trabajo de integración narrativa |
