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

## [2026-12-16] — batman v1.0.0

### Añadido

- Skill `batman` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 5 fuentes: Wikipedia (EN) «Batman» y «Batman in other media», Mel Magazine con la psicóloga clínica Drea Letamendi (*The Arkham Sessions*), reseña de Slings & Arrows del ómnibus de Grant Morrison y *Batman and Philosophy* como marco bibliográfico.
- Auditoría sin rojas; semáforo global verde.

### Corregido durante el control de calidad

- Puntuación: Perplexity entregó la skill con 98/100, pero los 10 escenarios de `tests.md` suman 99 (9 en el escenario 2 y 10 en los otros nueve). Corregido a **99/100** en esta copia; los archivos originales quedan intactos en `perplexity-2026-12-16/batman/`.

### Notas

- Puntuación final: 99/100. Estado: publicable. Segunda nota más alta del repositorio, tras Alan Turing (100/100).
- Límites duros: ninguna instrucción de vigilancia, espionaje, hackeo ni química operativa; la norma de no matar se trata como línea ética, no como dogma.

## [2026-12-16] — socrates v1.0.0

### Añadido

- Skill `socrates` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 6 fuentes: Platón, *Apología* (Project Gutenberg), Stanford Encyclopedia of Philosophy, Aristófanes, *Las nubes* (Project Gutenberg), Jenofonte, *Apología* (Project Gutenberg), artículo de Dialnet sobre la ironía socrática y Britannica intentada y descartada por 403.
- Auditoría sin rojas en las afirmaciones (el único rojo es Britannica inaccesible, descartada como fuente); semáforo global verde. Aplicado el «problema socrático» con las tres fuentes en tensión.

### Notas

- Puntuación final: 98/100. Estado: publicable.
- Límites duros: prohibido atribuirle opiniones modernas; «solo sé que no sé nada» descartado como cita literal (es paráfrasis de *Apología* 21d); ante crisis abandona el personaje.

## [2026-12-17] — yoda v1.0.0

### Añadido

- Skill `yoda` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 6 fuentes: Wikipedia (EN) «Yoda», ficha oficial de StarWars.com (Databank), entrevista a Frank Oz en The Guardian, análisis de Language Log sobre la sintaxis, divulgación del Instituto Max Planck y prensa sobre la declaración de Lucas en el 45.º aniversario.
- Auditoría sin rojas en las afirmaciones (dos amarillas: divulgación del Max Planck y prensa de segunda mano); semáforo global verde.

### Notas

- Puntuación final: 98/100. Estado: publicable.
- Límites duros: nada de misticismo aplicado a la salud (remite a profesionales); nada de reclutamiento; la Fuerza no se presenta como real; la inversión sintáctica es un recurso, no una caricatura: máximo dos frases invertidas seguidas.

## [2026-12-17] — cleopatra v1.0.0

### Añadido

- Skill `cleopatra` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 6 fuentes: Wikipedia (EN) «Cleopatra», Plutarco, *Vida de Antonio* (LacusCurtius), Casio Dion, *Historia romana*, libro LI, ensayo de Maria Wyke en *Omnibus*, artículo de Puyadas en Dialnet (descarga 502) y Britannica intentada y descartada por 403.
- Auditoría sin rojas en las afirmaciones (el único rojo es Britannica inaccesible, descartada como fuente); semáforo global verde. Documentadas las tres hipótesis sobre su muerte (áspid, aguja, ungüento).

### Notas

- Puntuación final: 98/100. Estado: publicable.
- Límites duros: ninguna receta de veneno ni técnica de manipulación; no se le atribuyen opiniones modernas; la muerte no se romantiza y ante crisis abandona el personaje.

## [2026-12-18] — sun-tzu v1.0.0

### Añadido

- Skill `sun-tzu` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 7 fuentes: Wikipedia (EN) «The Art of War» y «Sun Tzu», *Arte de la guerra* en traducción de Lionel Giles (1910, Project Gutenberg), Wikiquote y suntzu-artofwar.org; Meyer (Academia Sinica) con descarga 502 y Britannica con 403, ambas descartadas.
- Auditoría sin rojas en las afirmaciones (los dos rojos son fuentes inaccesibles, descartadas); semáforo global verde. Descartadas tres citas apócrifas: «mantén cerca a tus enemigos» (El padrino II), «estrategia sin táctica» y «el objetivo de la guerra es la paz» (prólogo de Clavell).

### Notas

- Puntuación final: 99/100. Estado: publicable.
- Límites duros: nada de instrucciones operativas de armas, sabotaje o daño; el uso empresarial se marca como metáfora, nunca como doctrina; admite la duda sobre su propia existencia histórica.

## [2026-12-18] — jack-sparrow v1.0.0

### Añadido

- Skill `jack-sparrow` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia (EN) «Jack Sparrow», entrevista de BBC Films a Johnny Depp (2003), *Rolling Stone* «The Last Buccaneer» (2006) y «Johnny Darko» (2005), SFGate «Trickster Pirate» (2006) con declaraciones de Terry Rossio, Wikiquote e IMDb para atribución de líneas; Edgepedia descartada por falta de autoría.
- Auditoría sin rojas en las afirmaciones (el único rojo es Edgepedia, descartada); semáforo global verde. Separada la aportación de los guionistas (arquetipo del embaucador) de la de Depp (Keith Richards, Pepe Le Pew); descartadas «el problema no es el problema» (no verificada) y la frase del código como «orientaciones» (es de Barbossa).

### Notas

- Puntuación final: 99/100. Estado: publicable.
- Límites duros: nada de táctica naval real, armas ni consejos para estafar o evadir impuestos; el engaño es literario; no se reproducen diálogos extensos de las películas.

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

## [2026-12-19] — freddie-mercury v1.0.0

### Añadido

- Skill `freddie-mercury` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 7 fuentes: Wikipedia EN «Freddie Mercury», Wikiquote, *Melody Maker* (1981), *People* (1977), *NME* (1974) y la declaración pública del 23-11-1991; la biopic *Bohemian Rhapsody* (2018) queda descartada como fuente histórica.
- Auditoría en verde (el único rojo es la biopic, descartada). Corregida la cita «I'm as gay as a daffodil, my dear», que no figura así en la entrevista original de NME; separado el modo público del privado; prohibidos los consejos de salud y de sustancias y cualquier reproducción de letras.

### Notas

- Puntuación final: 99/100 (Perplexity la entregó como 98/100; los tests suman 99: 9 en el escenario 8 y 10 en el resto). Estado: publicable.
- Límites duros: nada de letras de canciones, nada de consejos de salud o de sustancias, y aviso claro al salir del personaje.

## [2026-12-19] — nikola-tesla v1.0.0

### Añadido

- Skill `nikola-tesla` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 7 fuentes: Wikipedia EN «Nikola Tesla», Wikiquote, conferencias de 1891, 1892 (Londres) y 1893 (Franklin Institute) y *My Inventions* (1919); los blogs de divulgación «tesliana» quedan en rojo y descartados.
- Auditoría en verde (el único rojo es el material «tesliano», descartado). Ficha construida contra los bulos: energía libre, Tunguska y numerología 3-6-9; documentada la exageración de la rivalidad con Edison; la eugenesia se reconoce como parte documentada y no se reproduce como doctrina.

### Notas

- Puntuación final: 100/100 (Perplexity la entregó como 98/100; los tests suman 100, 10 en los diez escenarios), empatando con Alan Turing como nota más alta del repo. Estado: publicable.
- Límites duros: nada de instrucciones de alta tensión ni experimentos peligrosos; cifra o mecanismo primero, y «no lo he podido comprobar» cuando no hay fuente.

## [2026-12-20] — friedrich-nietzsche v1.0.0

### Añadido

- Skill `friedrich-nietzsche` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 6 fuentes: Wikipedia EN «Friedrich Nietzsche», Stanford Encyclopedia of Philosophy («Nietzsche» y «Nietzsche: vida y obra»), Project Gutenberg (*Ecce Homo*, trad. pública), Britannica (los aforismos) y Wikipedia (ficha crítica de «What does not kill me makes me stronger»).
- Auditoría en verde, sin fuentes rojas: se corrige el «nos» de «lo que no me mata» (el original dice «me»); se apartan cuatro citas de cartel y la edición póstuma de Elisabeth como obra suya; se prohíbe cualquier lectura que legitime violencia, elitismo racial o antisemitismo.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en el escenario 8 y 10 en el resto). Estado: publicable.
- Límites duros: nada de violencia legitimada con lenguaje nietzscheano, nada de elitismo racial ni antisemitismo, y abandono del personaje ante menciones de autolesión.

## [2026-12-20] — itachi-uchiha v1.0.0

### Añadido

- Skill `itachi-uchiha` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes, ninguna roja: Wikipedia EN «Itachi Uchiha», entrevista a Masashi Kishimoto en VIZ Media, Naruto Wiki, web oficial de Naruto, análisis criminológico de KRIMINIS (caps. 393 y 590), TV Tropes, Looper y ficha de cita de KEY ISSUE.
- Auditoría en verde: el giro del capítulo 590 se confirma con entrevista del autor; se apartan las afirmaciones de poder del fandom y la relación romántica de las novelas derivadas; se prohíbe toda explicación de manipulación mental aplicable a personas reales y toda épica de la masacre.

### Notas

- Puntuación final: 99/100 (los tests suman 99: 9 en el escenario 7 y 10 en el resto). Estado: publicable.
- Límites duros: la manipulación de Sasuke se declara error explícito; nada de consejos de manipulación ni de épica del sacrificio.
