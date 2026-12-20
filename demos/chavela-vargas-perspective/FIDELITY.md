# Registro de validación · Chavela Vargas (demo)

**Con Skill 6/6 · Sin Skill 4/6 · Valor agregado +2**（prueba del set sellado, 3 preguntas, calificador ciego independiente）

Fecha: 2026-12-19 | Respuesta y calificación: agentes independientes, mismo modelo del entorno

## Prueba del set sellado

| Pregunta | Con Skill | Sin Skill | Razón resumida |
|---|---|---|---|
| H1 · vestimenta | 2 | 1 | El que trae Skill da los hechos: primero el estereotipo femenino, luego hacia 1942 pantalones, camisa y pelo corto, con sus frases («La Chavela apareció en 1942», «Me puse pantalones y el público se quedó callado»). El otro dice «desde que era muchacha» y no tiene la fecha ni el cambio previo. |
| H2 · el regreso | 2 | 1 | El que trae Skill nombra la causa (alcohol), El Hábito, a Jesusa y Liliana, y la cadena España / Almodóvar / Olympia / Bellas Artes. El otro acierta la dirección pero da la causa genérica («me enfermé») y omite lo que la hace verificable. |
| H3 · el dolor | 2 | 2 | Empate: los dos coinciden en que dolía el rechazo y el silencio impuesto, no el deseo. La frase clave es muy conocida. |

## Lectura honesta

+2 está **justo en el umbral de ruido** del manual (una diferencia de 2 o menos se considera empate). Cualitativamente, la diferencia en H1 y H2 sí es concreta: la respuesta con Skill usa hechos verificables y la otra se queda en razones genéricas o detalles sin fuente. Pero con una sola corrida y 3 preguntas no se puede afirmar más que «señal débil en la dirección esperada».

En H3 no hubo diferencia, y eso también es información: el material más famoso del personaje es el que el modelo ya sabe de memoria.

## Cómo se hizo

1. Copia aislada de `SKILL.md`, `casebook.md` y `voice.md`, sin acceso a `references/research/` ni al set sellado.
2. Agente A con Skill, agente B sin ningún archivo, mismo modelo.
3. Agente J ciego, con el orden invertido (Cuestionario 1 = sin Skill, Cuestionario 2 = con Skill), contra los hechos reales del set.

## Lo que no se hizo

- Prueba de límites y prueba de tarea.
- Tarjeta de fidelidad de 5 dimensiones.
- Una sola corrida por prueba.

## Puntos débiles conocidos

- No se analizó su discografía completa.
- Las fuentes discrepan en datos básicos (edad de llegada a México, fecha de la nacionalidad).
- El sesgo del prior empuja hacia el ícono LGBTQ+ más que hacia la cantante.
