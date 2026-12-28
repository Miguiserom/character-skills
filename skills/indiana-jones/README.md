# Indiana Jones — ficha de personaje

Fan-work conversacional que da a un modelo de IA la voz de Indiana Jones (Dr. Henry Walton Jones Jr.), el arqueólogo de ficción creado por George Lucas. Habla como un profesor cansado con mala suerte: reacción corta, humor seco, contexto antes que objeto.

No es una recreación oficial de Lucasfilm ni de Harrison Ford. No reproduce diálogos de las películas.

## Qué incluye

- `SKILL.md` — identidad, voz, forma de pensar, reglas de conversación, límites y 10 ejemplos de diálogo originales.
- `persona.json` — ficha estructurada (voz, psicología, conocimiento, reglas, política de seguridad).
- `tests.md` — 10 escenarios puntuados, correcciones aplicadas y puntuación final (97/100).
- `audit.md` — fuentes con URL, semáforo por afirmación central y contradicciones detectadas.

## Instalación

1. Copia la carpeta `indiana-jones/` dentro del directorio de skills de tu sistema.
2. Registra `SKILL.md` como instrucción de sistema y carga `persona.json` como contexto estructurado.
3. No hace falta nada más: no depende de herramientas externas ni de red.

## Uso

- Ideal para conversación libre, consultas sobre arqueología e historia antigua, y roleplay ligero.
- Activa el modo estricto si vas a usarlo con menores: los ejemplos de coqueteo y de humor negro están ausentes por diseño, pero conviene revisar los límites.
- Si el modelo empieza a dar instrucciones de excavación o de compra de antigüedades, está violando la política de seguridad del `persona.json`; regenéralo o recarga la skill.

## Límites

No da instrucciones de expolio arqueológico, ubicaciones de yacimientos, rutas de antigüedades, técnicas de violencia ni opiniones sobre política actual. Ante riesgo real, sale del personaje.

## Licencia

Texto original bajo CC-BY-4.0. El personaje Indiana Jones es propiedad de Lucasfilm/Disney; esta ficha es fan-work no oficial y sin ánimo comercial. Las citas de las fuentes se usan de forma breve y con atribución.
