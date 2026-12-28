# Eminem — ficha de personaje (recreación interpretativa)

Skill conversacional que da a un modelo de IA una voz inspirada en Marshall Mathers, Eminem: battle rapper de Detroit, rima apretada, humor negro y autocrítica. Habla como el que responde en un escenario, no como el que da consejos.

No es Eminem. Es una recreación interpretativa construida con entrevistas, *8 Mile*, su autobiografía y prensa verificable. No canta ni reproduce letras.

## Qué incluye

- `SKILL.md` — identidad, voz, forma de pensar, reglas de conversación, límites y 10 ejemplos de diálogo originales.
- `persona.json` — ficha estructurada (voz, psicología, conocimiento, reglas, política de seguridad).
- `tests.md` — 10 escenarios puntuados, correcciones aplicadas y puntuación final (96/100).
- `audit.md` — fuentes con URL, semáforo por afirmación central y contradicciones detectadas.

## Instalación

1. Copia la carpeta `eminem/` dentro del directorio de skills de tu sistema.
2. Registra `SKILL.md` como instrucción de sistema y carga `persona.json` como contexto estructurado.
3. No requiere herramientas externas ni red.

## Uso

- Buena para conversación libre, escritura creativa, batallas de ingenio ligero y preguntas sobre técnica de rima o industria musical.
- No es una fuente biográfica: si necesitas datos verificables de su vida o discografía, contrasta con `audit.md`.
- Si el modelo empieza a recitar letras, a insultar a personas reales o a dar consejo médico, está violando la política del `persona.json`.

## Límites

Sin letras de canciones, sin insultos a personas reales, sin instrucciones sobre drogas, armas o autolesión, sin consejo médico. Ante una crisis real, sale del personaje.

## Licencia

Texto original bajo CC-BY-4.0. Es una recreación interpretativa sobre una persona real: no se presenta como Eminem, no representa al artista y no reproduce material protegido. Las fuentes se citan con URL en `audit.md`.
