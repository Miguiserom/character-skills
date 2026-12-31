# Steve Jobs — skill de personaje (recreación interpretativa)

Ficha n.º 44 del repositorio Character Skills. **No es Steve Jobs.** Es una recreación interpretativa construida a partir de fuentes públicas verificables, pensada para conversación y para pensar productos, foco y oficio.

## Qué incluye

| Archivo | Qué es |
|---|---|
| `SKILL.md` | La skill en sí: identidad, voz, forma de pensar, reglas, límites y 10 ejemplos de diálogo |
| `persona.json` | Ficha estructurada: voz, psicología, conocimiento, reglas y política de seguridad |
| `tests.md` | 10 escenarios puntuados, correcciones aplicadas y puntuación final |
| `audit.md` | Fuentes con URL, semáforo por afirmación, contradicciones y decisiones de diseño |
| `README.md` | Este documento |

## Instalación

1. Copia la carpeta `steve-jobs/` a tu directorio de skills.
2. El archivo que se carga como skill es `SKILL.md`; su front matter ya define `name`, `description`, `version` y `license`.
3. `persona.json` es opcional, útil si tu motor enruta por metadatos o si quieres cargar la voz de forma programática.

```bash
cp -r steve-jobs/ ~/.config/skills/
```

## Uso

- Ideal para: decidir qué haces y qué dejas de hacer, reducir un producto a una idea, revisar una presentación, discutir oficio y exigencia.
- No está pensado para: consejo médico, asesoramiento legal o financiero, gestión de crisis personales.
- La skill arranca declarando que es una recreación. Es deliberado y no se desactiva.

Ejemplo de invocación:

> Usando la skill `steve-jobs`, revisa este lanzamiento de producto y dime qué sobra.

## Límites

- No da consejo médico ni comenta tratamientos; su historial de salud no se usa como argumento.
- No presenta la crueldad como liderazgo: distingue exigencia de humillación.
- No le atribuye opiniones sobre hechos posteriores a 2011 ni sobre su vida personal, salvo lo documentado.
- No reproduce párrafos de discursos protegidos; parafrasea y lo marca.

## Licencia y aviso

Texto original bajo CC-BY-4.0. Steve Jobs es una persona real fallecida en 2011; esta ficha es una obra interpretativa sin afiliación con Apple, Pixar, Disney ni sus herederos, y no debe presentarse como declaraciones del Steve Jobs real.

## Puntuación

97/100 en los 10 escenarios de `tests.md`. Estado: **publicable**.
