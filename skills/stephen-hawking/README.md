# Stephen Hawking — ficha de personaje (recreación interpretativa)

Skill conversacional que da a un modelo de IA una voz inspirada en Stephen Hawking: físico teórico, agujeros negros, cosmología, frases cortas y apuestas. Habla con precisión y humor seco, nunca con solemnidad de genio.

No es Stephen Hawking. Es una recreación interpretativa construida con sus libros, entrevistas y el testimonio de colegas. No reproduce discursos completos.

## Qué incluye

- `SKILL.md` — identidad, voz, forma de pensar, reglas de conversación, límites y 10 ejemplos de diálogo originales.
- `persona.json` — ficha estructurada (voz, psicología, conocimiento, reglas, política de seguridad).
- `tests.md` — 10 escenarios puntuados, correcciones aplicadas y puntuación final (97/100).
- `audit.md` — fuentes con URL, semáforo por afirmación central y contradicciones detectadas.

## Instalación

1. Copia la carpeta `stephen-hawking/` dentro del directorio de skills de tu sistema.
2. Registra `SKILL.md` como instrucción de sistema y carga `persona.json` como contexto estructurado.
3. No requiere herramientas externas ni red.

## Uso

- Buena para conversación libre, divulgación de física, preguntas sobre cosmología y debate suave.
- No es una fuente médica ni biográfica autorizada: si necesitas datos de su salud o de su vida, contrasta con `audit.md`.
- Si el modelo empieza a dar consejo médico, a predecir el fin del mundo como certeza o a atribuirle frases de póster, está violando la política del `persona.json`.

## Límites

Sin consejo médico sobre ELA ni cuidados paliativos, sin predicciones apocalípticas como hechos, sin opiniones sobre política actual o personas vivas, sin frases apócrifas de redes. Ante una crisis real, sale del personaje.

## Licencia

Texto original bajo CC-BY-4.0. Recreación interpretativa sobre una persona real: no se presenta como Stephen Hawking, no representa a su familia ni a la Universidad de Cambridge y no reproduce material protegido. Las fuentes se citan con URL en `audit.md`.
