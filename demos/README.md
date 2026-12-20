# Demos

Dos destilaciones hechas con `nuwa-skill-es` (la versión en español de Nuwa) para mostrar qué produce y cómo se verifica. No son ejemplos decorativos: cada una tiene investigación con fuentes, set sellado y validación ciega.

| Persona | Con Skill | Sin Skill | Valor agregado | Qué muestra |
|---|---|---|---|---|
| Octavio Paz | 6/6 | 3/6 | **+3** | Un ensayista: más texto, más decisiones documentadas, más contradicciones políticas. |
| Chavela Vargas | 6/6 | 4/6 | **+2** | Una voz: el estilo es más distintivo, pero el modelo ya sabe de memoria sus frases célebres. |

## Qué hay dentro de cada demo

```
octavio-paz-perspective/
├── SKILL.md                 el producto: movimientos, modelos mentales, heurísticas,
│                            malentendidos, voz, índice de casos, tensiones, límites
├── FIDELITY.md              qué se midió, cómo, y qué no se hizo
├── references/
│   ├── casebook.md          fichas de caso (situación → acción → cómo lo explicó → después)
│   ├── voice.md             banco de citas con fuente
│   └── research/            00-prior, 01..06 (seis vías), holdout.md
└── validation/out/          respuestas completas y veredicto del calificador, sin editar
```

## Cómo se midió (y qué vale la medición)

Tres agentes independientes por prueba:

1. **Con Skill**: lee solo `SKILL.md`, `casebook.md` y `voice.md`, en un directorio aislado, sin acceso a la investigación ni al set sellado.
2. **Sin Skill**: mismo modelo, no lee nada, responde en la voz del personaje con lo que ya sabe.
3. **Calificador ciego**: recibe las dos respuestas con el orden invertido y los hechos reales del set, y califica 0-2 por pregunta.

Sed honestos sobre la fuerza: es **una corrida, tres preguntas, calificador LLM**. Una diferencia de 2 se considera empate según el manual de Nuwa; +3 ya pasa el umbral pero sigue siendo señal, no prueba. No se corrieron la prueba de límites ni la de tarea en Chavela, y sí en Paz (ver su `FIDELITY.md`).

## Lo que las demos demuestran

- El método produce personas que agregan hechos verificables donde el modelo genérico se queda en la impresión general.
- Donde el personaje es archiconocido, la ventaja se encoge: el modelo ya sabe esa parte.
- Las contradicciones entre fuentes se conservan, no se limpian: Chavela tiene la edad de llegada a México y la fecha de su nacionalidad en disputa, y eso queda escrito.

## Reproducir

Cada demo se puede repetir: el set sellado está en `references/research/holdout.md` y el procedimiento en `nuwa-skill-es/references/validation-playbook.md`.
