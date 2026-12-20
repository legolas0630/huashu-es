# huashu-es · adaptaciones al español de los skills de huashu

Adaptaciones al español, mantenidas y con crédito, de los skills de [花叔 (alchaincyf)](https://github.com/alchaincyf). No son traducciones sueltas: son forks bilingües con una capa propia.

## Qué hay aquí

| Repo | Estado | Qué es |
|---|---|---|
| [`nuwa-skill-es`](https://github.com/legolas0630/nuwa-skill-es) | ✅ publicado | Nuwa: destila a una persona en un Skill de perspectiva. SKILL.md + 8 references traducidas. |
| `huashu-design-es` | ⏳ siguiente | Diseño HTML: prototipos, decks, carruseles. |
| `darwin-skill-es` | planeado | Evolución de skills con evaluación. |
| Demos | ✅ | Dos destilaciones completas hechas con la versión en español: Octavio Paz y Chavela Vargas. |

## Qué cambia respecto al original

Cada repo lo declara en su propio README, en «Diferencias con el original». La regla general:

- **Se traduce** la prosa: SKILL.md, references que se usan, README.
- **No se traduce** el código, las rutas, los flags, los comandos, las keys del frontmatter ni los nombres de modelos.
- **Se adapta y se declara** lo que es cultural: por ejemplo, la lista de fuentes confiables (medios en español con proceso editorial en lugar de solo medios chinos).
- **Se conserva** el LICENSE y el aviso de autor original, y se agrega quién adapta.

## Las demos

En `demos/` hay dos destilaciones hechas con el propio Nuwa en español, cada una con su investigación, su set sellado y su registro de validación:

| Persona | Con Skill | Sin Skill | Valor agregado |
|---|---|---|---|
| Octavio Paz | 6/6 | 3/6 | +3 |
| Chavela Vargas | 6/6 | 4/6 | +2 |

Cada demo incluye `SKILL.md`, `references/research/` (seis vías con fuentes), `holdout.md`, `casebook.md`, `voice.md` y `FIDELITY.md`. Ver [demos/README.md](demos/README.md).

## Estructura

```
nuwa-skill-es/            el primer repo adaptado
demos/
  octavio-paz-perspective/
  chavela-vargas-perspective/
```

## La regla que sigue

Un repo por vez. Primero el que más sirve, no el que más estrellas tiene. Sin capa propia, no se publica.

## Licencia

Cada adaptación conserva la licencia de su original (MIT en la mayoría). Las demos son material propio, bajo MIT.

Todo el crédito del diseño y la autoría original es de 花叔 (alchaincyf).
