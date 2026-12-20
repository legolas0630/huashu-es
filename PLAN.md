# huashu-es · adaptaciones bilingües de los skills de alchaincyf

Objetivo: ser la referencia en español de los skills de alchaincyf, con crédito claro, y que eso se convierta en estrellas y comunidad.

**Alcance: solo sus repos con más estrellas, uno a la vez.** No se abre el siguiente hasta que el anterior esté publicado y con demo.

## Orden

| # | Upstream | Stars | Repo en español |
|---|---|---|---|
| 1 | nuwa-skill | 40.8k | `nuwa-skill-es` |
| 2 | huashu-design | 32.6k | `huashu-design-es` |
| 3 | huashu-art-motion | 8.9k | `huashu-art-motion-es` |
| 4 | darwin-skill | 7.4k | `darwin-skill-es` |
| 5 | huashu-motion | 3.8k | `huashu-motion-es` |

Fuera: `huashu-bird-sticker` (dataset de imágenes CC BY 4.0, no es un skill) y los orange books (proyecto editorial aparte).

## El playbook: el mismo para cada repo

### 0 · Auditoría (antes de escribir nada)

- Leer el upstream completo: qué es código, qué es prosa, qué es asset.
- Licencia y aviso de copyright: MIT en la mayoría. Se conserva tal cual.
- Inventario: cuántos archivos de prosa hay y cuáles se usan de verdad.
- Tamaño: si los assets pesan más de 50 MB, se decide si van al repo o solo al release.

### 1 · Fork con historia

- Fork en GitHub (no copia limpia), y `git remote add upstream https://github.com/alchaincyf/<repo>.git`.
- Rama `es` para la traducción, `main` sigue al upstream.

### 2 · Esqueleto bilingüe

- `README.md` en inglés: se conserva el original, con una línea arriba: "Versión en español: README.es.md".
- `README.es.md` completo, con crédito en la primera línea: "Basado en X de 花叔 (alchaincyf), MIT. Traducción y adaptación mantenida por Carlos Cruces."
- Selector de idioma arriba de todo.
- `GLOSARIO.md`: skill/habilidad, harness, prompt, pesos, modelo base, checkpoint, fine-tuning, inferencia...

### 3 · Traducir

- `SKILL.md` primero; después solo las referencias que se usan.
- **Nunca se traduce**: código, nombres de archivo, rutas, flags, keys del frontmatter YAML, nombres de comandos ni identificadores de modelos.
- Se traduce prosa, títulos, comentarios de ejemplo y descripciones.
- Una traducción vieja es peor que ninguna: si el upstream cambia, se actualiza o se borra.

### 4 · Probar en español

- Instalar el skill traducido en Hermes y correrlo de verdad, con el texto en español.
- Checklist: las rutas siguen funcionando, los valores del frontmatter son válidos, los comandos que menciona existen, el agente entiende el disparador.
- Si algo se rompe por la traducción, se arregla aquí, no en el release.

### 5 · La capa única (lo que hace que valga la pena el fork)

Traducir no basta: hay que agregar algo que el original no tiene. Por repo:

- **nuwa-es**: figuras hispanas (Octavio Paz, García Márquez, Cantinflas, Chavela Vargas...) destiladas como ejemplos, y un "modo LatAm" del diagnóstico.
- **huashu-design-es**: plantillas de carrusel 3:4 para Instagram hechas con tus tarjetas de noticias, notas de tipografía en español (acentos, ñ, comillas latinas), y tus propios demos.
- **art-motion-es**: un film demo en español y el glosario de estilos de arte traducidos.
- **darwin-skill-es**: un set de prueba (test-prompts.json) con prompts reales en español.
- **huashu-motion-es**: un film de lanzamiento en español como ejemplo.

Común a todos:

- `EJEMPLOS.md` con salidas reales, no inventadas.
- Un video demo de 30-60 s.
- Sección "Diferencias con el original".
- Nota de uso en LatAm (rutas Windows/Mac, zonas horarias, moneda si aplica).

### 6 · Publicar

- Descripción de GitHub bilingüe: "Spanish-first fork of X · Adaptación al español de X".
- Topics: `agent-skills`, `spanish`, `espanol`, `claude-code`, `hermes`, `ai`, `skills`, `latam`.
- Social preview (1200×630) con la marca y el crédito al autor.
- Release `v1.0.0-es.1` con el changelog de la traducción.
- Un post en tu cuenta de noticias.

### 7 · Mantener

- Una vez al mes: `git fetch upstream && git merge upstream/main` en la rama `es`.
- Si upstream rompe la estructura, se adapta.
- `NOTES.md` con lo que se cambió y lo que falta.

## Definición de terminado

- [ ] README bilingüe + crédito + licencia intacta
- [ ] SKILL.md traducido y probado en Hermes
- [ ] GLOSARIO.md
- [ ] Al menos un ejemplo en español con salida real
- [ ] Video demo
- [ ] Repo publicado con topics y social preview
- [ ] Post en la cuenta
- [ ] Upstream sincronizable

## Métrica honesta

Por repo, a 30 días: 10 estrellas orgánicas y 0 reclamos. Si hay 0 estrellas con un repo bien hecho, el problema es distribución, no traducción.

## Cómo trabajamos

- Un repo por vez, empezando por `nuwa-skill-es`.
- Todo el material vive en este repo (un subfolder por adaptación) y el progreso se registra en el repo de skills-library (`projects/huashu-es.json`).
