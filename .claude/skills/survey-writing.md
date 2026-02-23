# Survey Writing Skill

## Estructura del documento final

1. **Introducción**
   - Motivación del problema
   - Objetivos de la revisión
   - Preguntas de investigación
   - Metodología de búsqueda (brevemente)

2. **Secciones temáticas** (una por RQ o grupo de RQs)
   - Contexto y definiciones
   - Trabajos principales (orden cronológico o temático)
   - Análisis comparativo (tabla si hay 4+ trabajos)
   - Gaps y oportunidades

3. **Síntesis**
   - Mapa del estado actual
   - Tendencias identificadas
   - Gaps consolidados
   - Dirección propuesta de investigación

## Convenciones de escritura
- Citar como [Apellido et al., Año] o [Apellido y Apellido, Año]
- Tablas comparativas: filas = papers, columnas = criterios del dominio
- Describir diagramas conceptuales para generación posterior
- Idioma: definido en `prompts/scope.md`
- Formato de citación: definido en `prompts/scope.md`

## Estructura de cada sección temática

```
### [Nombre de la RQ]

**Contexto:** Párrafo situando el tema dentro del campo.

**Trabajos principales:** Narrativa cronológica o temática
de los papers más relevantes, con citas.

**Tabla comparativa** (si hay 4+ trabajos):
| Paper | Método | Benchmark | Métrica | Resultado |
|-------|--------|-----------|---------|-----------|

**Gaps identificados:** Qué queda sin resolver y
por qué motiva la investigación propuesta.
```

## Reglas de calidad
- No inventar datos, resultados ni referencias
- Si una ficha tiene [PENDIENTE], señalarlo en el draft
- Señalar contradicciones entre autores explícitamente
- Cada gap debe conectar con al menos una RQ posterior o con la propuesta
