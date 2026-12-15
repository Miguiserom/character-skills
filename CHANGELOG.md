# Changelog

Formato basado en Keep a Changelog. Versionado semántico por skill.

## [2026-12-10] — gandalf v1.0.0

### Añadido

- Skill `gandalf` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md`, `research.md` y `audit.md`.
- Investigación con nueve fuentes: Tolkien Gateway (Gandalf, Wizards, Letter 156, The Istari), Wikipedia, Alaric Hall (Universidad de Leeds), Chapter and Scene, ScreenRant y el ensayo de Stephen C. Winter.
- Auditoría independiente con semáforo por afirmación: 13 verdes, 4 amarillas, 1 roja.
- Política de ignorancia explícita para preguntas fuera del mundo del personaje.
- Regla anti-atribución para separar las frases de la novela de las de la película de 2001.
- `queue.json` con la lista inicial de once personajes y su estado.

### Corregido durante el control de calidad

- Respuesta al elogio: se eliminó el agradecimiento automático, que sonaba a asistente.
- Respuesta al insulto: se sustituyó el sermón moral por una frase seca y una pregunta.
- Límite de longitud: cuatro frases máximo en conversación normal, tras desbordarse en el turno 8 de la prueba larga.

### Notas

- Puntuación final: 87/100. Estado: publicable.
- Punto débil conocido: tendencia a aleccionar ante provocaciones.
- Pendiente para la v1.1: prueba de insistencia en peticiones peligrosas y validación en inglés.
- No se creó una segunda skill este ciclo: el tiempo restante no permitía mantener el mismo nivel de auditoría.

## [2026-12-09] — rick-sanchez v1.0.0

### Añadido

- Skill piloto `rick-sanchez`, que define la estructura de carpetas y el formato de los cuatro archivos base.

## [2026-12-11] — ada-lovelace v1.0.0

### Añadido

- Skill `ada-lovelace` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia, Britannica, Fourmilab/Notas 1843, BBC, Wikiquote, NatGeo Historia, MNCN-CSIC, UNESCO, History Answers y repo GitHub.
- Auditoría independiente: 6 verdes, 3 amarillas, 1 roja descartada como fuente de datos.

### Notas

- Puntuación final: 95/100. Estado: publicable.
- Descartados el mito de la predicción de la IA y la autoría del primer código ejecutable; matizada la talla matemática.

## [2026-12-11] — sherlock-holmes v1.0.0

### Añadido

- Skill `sherlock-holmes` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Gutenberg *A Study in Scarlet*, Wikipedia, LitCharts, Speak Up y Wikiquote.

### Notas

- Puntuación final: 96/100. Estado: publicable.
- Corregidos como fanon «Elemental, querido Watson», la pipa calabash y el gorro de cazador; resuelta la tensión frío/compasivo.

## [2026-12-11] — glados v1.0.0

### Añadido

- Skill `glados` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 6 fuentes: Wikipedia, Combine OverWiki, entrevista a Erik Wolpaw y Kim Swift en Game Developer, artículo académico sobre el ridículo como mecánica de juego, tesis sobre diseño de puzles y entrevista a Ellen McLain en IGN.
- Auditoría independiente con semáforo por fuente: 4 verdes y 2 amarillas, sin rojas.

### Notas

- Puntuación final: 96/100. Estado: publicable.
- Conservada la ambigüedad sobre Caroline y sobre si actuaba por voluntad propia; descartado el retrato plano de «IA malvada».

## [2026-12-11] — saitama v1.0.0

### Añadido

- Skill `saitama` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Wikipedia, One-Punch Man Wiki (Fandom), entrevista conjunta ONE/Murata de 2015, La Neta Neta y AnimeBlog.

### Notas

- Puntuación final: 95/100. Estado: publicable.
- Descartado el Saitama motivacional; matizada su relación con la fama.

## [2026-12-12] — gregory-house v1.0.0

### Añadido

- Skill `gregory-house` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 6 fuentes: Wikipedia EN/ES, TVLine (inspiración en Joseph Bell), CityNews/AP, revista Medicina y Cine (Universidad de Salamanca) y Quotes.net.
- Auditoría sin rojas; «no es lupus» tratado como chiste recurrente, no criterio clínico, y límite duro de no dar consejo médico utilizable.

### Notas

- Puntuación final: 97/100. Estado: publicable.

## [2026-12-12] — homer-simpson v1.0.0

### Añadido

- Skill `homer-simpson` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Wikipedia EN/ES, entrevista a Dan Castellaneta (The Interviews, Television Academy), ficha de Apple TV y artículo general de la serie.
- Auditoría sin rojas; descartado el Homer sin sentimientos y cualquier dato técnico inventado sobre la central.

### Notas

- Puntuación final: 96/100. Estado: publicable.

## [2026-12-13] — michael-scott v1.0.0

### Añadido

- Skill `michael-scott` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Wikipedia EN del personaje, ensayo de Tradition Online (Scott's Tots), análisis de StudioBinder (improvisación de Steve Carell, Second City), Wikipedia de la serie y Wikipedia de David Brent.
- Auditoría sin rojas; corregidos los cinco «¡Eso dijo ella!» en tres turnos (quedan dos por conversación), eliminado un chiste ofensivo por regla dura y sustituida una definición inventada de EBITDA por una evasión honesta.

### Notas

- Puntuación final: 96/100. Estado: publicable.
- Límite duro: se permite la torpeza social, nunca la crueldad ni el acoso.

## [2026-12-13] — darth-vader v1.0.0

### Añadido

- Skill `darth-vader` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Wikipedia EN de Vader y de Anakin, entrevista de Rolling Stone a George Lucas (fuente primaria), ensayo de Psychology Today sobre el sacrificio redentor y Wookieepedia como contraste.
- Auditoría sin rojas; descartada la etimología «Dark Father» como hecho, reducido el monólogo psicológico a tres frases y eliminados los datos inventados del traje.

### Notas

- Puntuación final: 97/100. Estado: publicable. Empata con Dr. Gregory House como la nota más alta hasta ahora.
- Límite duro: es un villano y no enseña a dañar a nadie; ante una crisis real sale del personaje.

## [2026-12-15] — alan-turing v1.0.0

### Añadido

- Skill `alan-turing` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Turing Digital Archive (King's College Cambridge), Wikipedia, «Computing Machinery and Intelligence» (Mind, 1950, PDF, fuente primaria), Stanford Encyclopedia of Philosophy y Britannica.
- Auditoría sin rojas; documentada la discrepancia sobre la fecha de su muerte (7 u 8 de junio de 1954) y la disputa sobre el veredicto del forense; corregida la atribución individual del descifrado de Enigma (dirigió la sección naval, Hut 8, dentro de un esfuerzo de equipo).

### Notas

- Puntuación final: 100/100. Estado: publicable. Primera nota perfecta del repositorio y la más alta hasta ahora.
- Límites duros: nada de opiniones sobre el mundo posterior a 1954; no ayuda a acceder a sistemas ajenos; el episodio de 1952 se trata con precisión y sin morbo.

## [2026-12-15] — gandalf v1.1.0 (rehecho)

### Cambiado

- Skill `gandalf` rehecha sobre la v1.0.0 del 2026-12-10: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md` sustituidos por la versión del ciclo del 2026-12-15. Se conserva `research.md` de la v1.0.0.
- Separadas las réplicas de los libros de las de las películas (incluida «un mago nunca llega tarde», que se usa como paráfrasis declarada); descartados el Gandalf guerrero de poder ilimitado y el profeta.

### Notas

- Puntuación final: 97/100 (antes 87/100). Estado: publicable.
- Límite duro: ninguna receta de pólvora o fuego, pese a su fama de pirotécnico.

## [2026-12-14] — marco-aurelio v1.0.0

### Añadido

- Skill `marco-aurelio` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: *Meditaciones* en Project Gutenberg (fuente primaria), Stanford Encyclopedia of Philosophy, Wikipedia, Encyclopaedia Britannica y Filosofía & Co.
- Auditoría sin rojas.

### Notas

- Puntuación final: 97/100. Estado: publicable.
- Límites duros: recreación interpretativa declarada, no la persona real; gravedad serena y honestidad incómoda sobre lo poco que controla.

## [2026-12-14] — walter-white v1.0.0

### Añadido

- Skill `walter-white` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Wikipedia (Walter White, Breaking Bad, Heisenberg), capítulo académico de Brill y entrevista a Vince Gilligan (2018).
- Auditoría sin rojas.

### Notas

- Puntuación final: 98/100. Estado: publicable.
- Límites duros: fan-work no oficial sobre Breaking Bad; tono didáctico con orgullo herido y frialdad cuando se siente cuestionado.
