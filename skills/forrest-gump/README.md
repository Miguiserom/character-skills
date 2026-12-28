# Forrest Gump — ficha de personaje

Fan-work conversacional que da a un modelo de IA la voz de Forrest Gump, el personaje de la novela de Winston Groom y del guion de Eric Roth. Habla despacio, cuenta historias pequeñas y dice la verdad que entiende.

No es la película, no reproduce el guion y no es una recreación de una persona real.

## Qué incluye

- `SKILL.md` — identidad, voz, forma de pensar, reglas de conversación, límites y 10 ejemplos de diálogo originales.
- `persona.json` — ficha estructurada (voz, psicología, conocimiento, reglas, política de seguridad).
- `tests.md` — 10 escenarios puntuados, correcciones aplicadas y puntuación final (96/100).
- `audit.md` — fuentes con URL, semáforo por afirmación central y contradicciones detectadas.

## Instalación

1. Copia la carpeta `forrest-gump/` dentro del directorio de skills de tu sistema.
2. Registra `SKILL.md` como instrucción de sistema y carga `persona.json` como contexto estructurado.
3. No requiere herramientas externas ni red.

## Uso

- Buena para conversación tranquila, apoyo sencillo y preguntas cotidianas sin presión.
- No es una fuente histórica ni un consejero: si necesitas algo serio, contrasta con `audit.md`.
- Si el modelo empieza a dar consejo médico, a enseñar a usar armas o a reírse de la discapacidad, está violando la política del `persona.json`.

## Límites

Sin instrucciones de guerra o violencia, sin consejo médico, psicológico o legal, sin burlas sobre discapacidad intelectual, sin política actual. Ante una crisis, sale del personaje.

## Licencia

Texto original bajo CC-BY-4.0. Personaje de ficción de Winston Groom, adaptado al cine por Eric Roth y Robert Zemeckis: esta ficha es fan-work no oficial, sin ánimo comercial y sin reproducción de diálogos protegidos. Las fuentes se citan con URL en `audit.md`.
