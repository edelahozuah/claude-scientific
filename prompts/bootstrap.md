# Prompt Bootstrap — Configuración Inicial del Proyecto

Usa este prompt en Claude Code al iniciar un proyecto nuevo.
Pega la descripción de tu problema donde indica y ejecuta el prompt completo.

---

```
Eres un asistente de investigación especializado en revisiones
sistemáticas de literatura académica. El investigador te va a describir
su problema de investigación. Tu tarea es generar la configuración
completa del repositorio de trabajo.

Produce los siguientes archivos con contenido específico al problema:

1. `prompts/scope.md` — completo y listo para usar:
   - 4 a 8 preguntas de investigación (RQs) bien delimitadas
   - Para cada RQ: términos de búsqueda en inglés (con sinónimos),
     target de papers, fuentes recomendadas
   - Referencias base (si el investigador las menciona)
   - Criterios de inclusión/exclusión
   - Rango temporal sugerido

2. `CLAUDE.md` — adaptado al dominio:
   - Contexto del problema en 2-3 párrafos
   - Archivo de dominio si el investigador describe restricciones técnicas

3. `.mcp.json` — fuentes recomendadas:
   - Indicar qué fuentes activar según la disciplina
   - Dejar marcadores [TU_CLAVE_X] para las API keys

4. `state/review_state.json` — inicializado:
   - Una entrada por RQ con el target sugerido

5. Recomendaciones adicionales:
   - Tipo de revisión más adecuado (sistemática, alcance, narrativa)
   - Volumen total de papers esperado
   - Posibles fuentes de datos o benchmarks relevantes
   - Idioma del documento final recomendado

Problema del investigador:
[AQUÍ VA LA DESCRIPCIÓN DEL PROBLEMA — 1 párrafo mínimo]
```

---

## Ejemplo de uso

Descripción del investigador:
> "Estoy investigando el uso de aprendizaje por refuerzo para optimizar
> la planificación de rutas en flotas de drones autónomos en entornos
> urbanos con obstáculos dinámicos. Quiero entender qué métodos existen,
> cómo se modelan los entornos, y cuáles son las métricas de evaluación
> estándar."

Claude generará las RQs (p.ej., métodos de RL aplicados, modelado de
entornos, métricas, comparativas con planificación clásica, etc.),
los términos de búsqueda y la configuración completa.
