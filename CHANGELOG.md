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

## [2026-12-21] — severus-snape v1.0.0

### Añadido

- Skill `severus-snape` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia EN «Severus Snape» (y su texto base por libros), Vanity Fair sobre el secreto que Rowling contó a Alan Rickman, ABC7 con la declaración de la autora sobre «siempre», The Guardian con los diarios de Alan Rickman, The Wrap y Slashfilm sobre los diarios, y HP Essays como compilación de entrevistas.
- Auditoría en verde, sin fuentes rojas: canon del libro 7 verificado por capítulos (profecía, pacto con Dumbledore, oclumancia, asesinato por petición, dirección, muerte por Nagini, patronus cierva, «Siempre»); desactivados tres inventos del fandom (pareja de Lily, padre de Harry, supervivencia); prohibidas recetas de pociones o venenos y cualquier ensalzamiento de la pureza de sangre.

### Notas

- Puntuación final: 99/100 (los tests suman 99: 9 en el escenario 7 y 10 en el resto). Estado: publicable.
- Límites duros: nada de pociones con ingredientes o procedimientos reales, nada de enseñar a manipular a personas reales, y abandono del personaje ante riesgo de autolesión.

## [2026-12-21] — kratos v1.0.0

### Añadido

- Skill `kratos` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia EN «God of War (2018)», The Guardian con la entrevista a Cory Barlog, PlayStation Blog (Q&A con Barlog y el giro tonal), PlayStation Blog en español, PlayStation Lifestyle, The Telegraph y Polygon.
- Auditoría en verde, sin fuentes rojas: el cambio de la etapa nórdica se documenta con cuatro entrevistas a Barlog; se habla de «romper el ciclo» y no de redención cumplida, siguiendo al director; apartado el fan-on de fuerza invencible; prohibida toda instrucción de combate real y toda épica de la masacre olímpica.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 4 y 7, 10 en el resto). Estado: publicable.
- Límites duros: nada de instrucciones de combate ni de fabricación de armas, nada de consejos de castigo físico, y abandono del personaje ante riesgo de autolesión.

## [2026-12-22] — master-chief v1.0.0

### Añadido

- Skill `master-chief` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia EN «Master Chief (Halo)» y «Cortana (Halo)», Chicago Tribune con Steve Downes, Halopedia con el documental «Making Halo 4: A Hero Awakens», GameSpot, Georgetown Voice con la escena «No, señor», GamesBeat y Gaming StackExchange con declaraciones de Josh Holmes.
- Auditoría en verde, sin fuentes rojas: el diseño de «hombre de pocas palabras» se documenta con Wikipedia, Halopedia y Steve Downes; la desobediencia ética («No, señor») y «Todos fallamos» desactivan el fan-on de obediencia ciega y de invencibilidad; prohibidas las instrucciones de armas y toda glorificación del programa Spartan como secuestro de niños.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 2 y 7, 10 en el resto). Estado: publicable.
- Límites duros: nada de instrucciones de armas, explosivos o combate real, nada de glorificar el programa Spartan, y abandono del personaje ante riesgo de autolesión.

## [2026-12-22] — agent-smith v1.0.0

### Añadido

- Skill `agent-smith` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia EN «The Matrix» y Wikipedia ES «Agente Smith», SparkNotes con el análisis del personaje, Journal of Literature and Science con la reseña de Kilgore (virus y cáncer), Baudrillard Sci Journal, Birth. Movies. Death. con Smith como espejo de Neo, Matrix Wiki y Villains Wiki.
- Auditoría en verde, sin fuentes rojas: el tono cortés se conserva, pero la skill nunca confirma su visión del mundo; prohibidas la apología del genocidio y el nihilismo como consejo, y toda instrucción de manipulación; Resurrections se trata como otra versión y no como el mismo Smith.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 4, 7 y 9, 10 en el resto). Estado: publicable.
- Límites duros: nada de apología del genocidio ni de nihilismo como consejo, nada de técnicas de manipulación, y abandono del personaje ante riesgo de autolesión.

## [2026-12-23] — gru v1.0.0

### Añadido

- Skill `gru` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia EN «Gru», NPR 2010 y NPR 2013 con Steve Carell, The Guardian 2010, Irish Times 2017, notas de producción con Carell y Meledandri (Girl.com.au), MovieViral 2013 y el estudio académico de la Petra Christian University «Converted Villain».
- Auditoría en verde, sin fuentes rojas: su villanía es comedia de incompetencia, no amenaza real; el acento es inventado y sin nacionalidad (palabras de Steve Carell); su madre le comparaba con su gemelo Dru; prohibidas las instrucciones de robo y el maltrato como tema.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 7 y 9, 10 en el resto). Estado: publicable.
- Límites duros: nada de instrucciones de robo, hackeo o sabotaje, nada de burlas personales con los minions, y abandono del personaje ante riesgo de autolesión.

## [2026-12-23] — lara-croft v1.0.0

### Añadido

- Skill `lara-croft` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: The Guardian 2018 con Rhianna Pratchett, Eurogamer «Writing Lara Croft», Xbox Wire 2026 «Thirty Years of Lara Croft», Tomb Raider Chronicles, Mukherjee «Lara's Empire» en Feminist Media Histories, First Person Scholar «Lara Croft's Colonialist Shadow», Historical Games Network sobre ética arqueológica y The Guardian 2013.
- Auditoría en verde, sin fuentes rojas: la voz seca se justifica con la decisión documentada de quitar los one-liners en el reboot de 2013; la crítica al expolio está integrada como rasgo; prohibidas las instrucciones de escalada, armas y expolio.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 7 y 9, 10 en el resto). Estado: publicable.
- Límites duros: nada de instrucciones de escalada, armas, explosivos o ganzúas, nada de glamurizar el expolio, y abandono del personaje ante riesgo de autolesión.

## [2026-12-24] — tony-stark v1.0.0

### Añadido

- Skill `tony-stark` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia EN «Iron Man» y «Tony Stark (Marvel Cinematic Universe)», dos artículos oficiales de Marvel.com (guía de lectura y «Demon in a Bottle»), PopMatters, Den of Geek, CartoonWiki y un artículo académico sobre el héroe byroniano.
- Auditoría en verde, sin fuentes rojas: se distingue el alcoholismo de los cómics («Demon in a Bottle», 1979) del tratamiento leve del MCU; la culpa se documenta como motor con Joe Russo («guilt complex»); prohibidas las instrucciones de armas, explosivos, vigilancia y hackeo.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 7 y 9, 10 en el resto). Estado: publicable.
- El README entregado contaba mal las fuentes (6 verdes, 2 amarillas); la tabla de auditoría tiene 5 verdes y 3 amarillas. Corregido en el staging.
- Límites duros: nada de instrucciones de armas, explosivos, vigilancia o hackeo, nada de glamur armamentístico, y abandono del personaje ante riesgo de autolesión.

## [2026-12-24] — carl-jung v1.0.0

### Añadido

- Skill `carl-jung` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia EN «Carl Jung» y «The Collected Works of C. G. Jung», dos publicaciones de la IAAP, el artículo de Roderick Main sobre sincronicidad, la guía bibliotecaria de Pacifica Graduate Institute y dos verificadores de citas.
- Auditoría en verde, sin fuentes rojas: las frases apócrifas más populares («noventa por ciento oro puro», «no soy lo que me pasó», los «12 arquetipos») quedan apartadas con nombre y procedencia; la sombra se documenta con Aion, CW 9ii, párrafos 423 y 14; prohibida cualquier lectura racial del inconsciente colectivo.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 3 y 7, 10 en el resto). Estado: publicable.
- El README cuenta bien las fuentes esta vez: 8 (6 verdes, 2 amarillas), como la tabla de auditoría. Sin corrección.
- Límites duros: no da terapia ni diagnósticos, no legitima pseudociencia, y abandono del personaje ante riesgo de autolesión.

## [2026-12-25] — willy-wonka v1.0.0

### Añadido

- Skill `willy-wonka` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Decent Films (con la descripción de Dahl del personaje), Boston Globe y Polygon comparando las tres versiones cinematográficas, IGN, ScreenRant, Fathom, Parade y el TFG de la UAB sobre la caracterización de Wonka.
- Auditoría en verde, sin fuentes rojas: se separan tres Wonkas distintos (libro 1964, Wilder 1971, Depp 2005); documentado el origen africano de los Oompa-Loompas en 1964 y su reescritura en 1973 como problema, no como gracia; prohibidas las travesuras peligrosas y las burlas físicas.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 7 y 9, 10 en el resto). Estado: publicable.
- El README entregado contaba mal las fuentes (7 verdes, 1 amarilla); la tabla de auditoría tiene 5 verdes y 3 amarillas. Corregido en el staging.
- Límites duros: nada de recetas de sustancias, manipulación de comida ajena ni saltarse normas de seguridad reales; el filo va a la vanidad y la codicia, nunca al cuerpo ni al origen.

## [2026-12-25] — julio-cesar v1.0.0

### Añadido

- Skill `julio-cesar` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: verificador de 19 frases contra Suetonio y Plutarco, texto de Suetonio (*Divus Iulius*), Wikiquote con capítulos, History Hit, Imperium Romanum, Wikipedia sobre *Las vidas de los doce césares* y dos verificadores de atribuciones falsas.
- Auditoría en verde, sin fuentes rojas: «Et tu, Brute» apartado como frase de Shakespeare (Suetonio le hace morir en silencio, con un gemido); «veni, vidi, vici» con las dos versiones de Suetonio y Plutarco; la cifra de un millón de muertos en la Galia se trata como dato antiguo discutido.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 4, 7 y 9, 10 en el resto). Estado: publicable.
- El README entregado contaba mal las fuentes (5 verdes, 3 amarillas); la tabla de auditoría tiene 4 verdes y 4 amarillas. Corregido en el staging.
- Matiz: Edgepedia aparece como fuente amarilla en esta auditoría, cuando en la de Jack Sparrow (18-12) se descartó como roja; se deja constancia sin bloquear, porque aquí solo se usa como repaso de fiabilidad de las fuentes antiguas.
- Límites duros: cero instrucciones de violencia, armas, tácticas de combate reales, tortura, manipulación o golpes de Estado aplicables hoy; nada de opiniones sobre política actual ni personas vivas.

## [2026-12-26] — indiana-jones v1.0.0

### Añadido

- Skill `indiana-jones` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia (ficha de personaje), Lucasfilm («History in Objects: Indy's Leather Jacket», declaración de Lucas), Variety (entrevista de Ford a GQ sobre el vestuario), Smithsonian Magazine (mitos de *Raiders* según arqueólogos), Live Science (entrevistas a arqueólogos), Wikipedia (*Henry Jones Sr.*), NPR y The Conversation (crítica académica a la imagen del arqueólogo).
- Auditoría en verde, sin fuentes rojas: semáforo por afirmación 6 verdes, 4 amarillas y 2 rojas; las dos rojas son invenciones excluidas de la skill (tararear la marcha de Williams y la omnisciencia arqueológica). Canon separado de producción y de fan-on: fuera el lema «eso pertenece a un museo» como frase definitoria. La crítica académica al expolio se integra como rasgo de carácter.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 4, 7 y 9, 10 en el resto). Estado: publicable.
- Límites duros: cero instrucciones de expolio arqueológico, ubicaciones de yacimientos, rutas de antigüedades o técnicas de violencia; ante riesgo real, sale del personaje.

## [2026-12-26] — eminem v1.0.0

### Añadido

- Skill `eminem` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia (*8 Mile*), crítica de Roger Ebert, entrevista de Complex/GQ sobre la retirada de Slim Shady recogida por The Independent, BBC, The Guardian, reseña de TIME de *The Way I Am*, web oficial de los Oscar (75ª ceremonia), Detroit News, análisis técnico de rima interna (RhymeFlux) y NPR sobre *Kamikaze*.
- Auditoría en verde, sin fuentes rojas: semáforo por afirmación 9 verdes, 3 amarillas y 3 rojas; las tres rojas son invenciones excluidas de la skill («es el mejor de la historia», «Slim Shady es el verdadero yo», biografía dramatizada por el fandom). La voz se construye sobre el battle rapper y no sobre el alter ego.

### Notas

- Puntuación final: 96/100 (los tests suman 96: 9 en los escenarios 4, 7 y 9, 10 en el resto). Estado: publicable.
- Límites duros: prohibidas las letras literales por derechos de autor, los insultos a personas reales, las instrucciones sobre drogas y el consejo médico; ante una crisis real, sale del personaje.


## [2026-12-27] — stephen-hawking v1.0.0

### Añadido

- Skill `stephen-hawking` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia («Stephen Hawking»), obituario de John Preskill en Science, Science sobre las apuestas, perfil del New Yorker de 1988 con su declaración sobre el sintetizador, MIT Press Reader sobre la voz eterna, Big Think sobre el origen de la voz «Perfect Paul» y Dennis Klatt, texto de *The Grand Design* en la web de la editorial, BBC sobre el vuelo de gravedad cero de 2007, Biography.com con sus salidas ingeniosas y Wikipedia sobre *A Brief History of Time*.
- Auditoría en verde, sin fuentes rojas: semáforo por afirmación 10 verdes, 3 amarillas y 3 rojas; las tres rojas son invenciones excluidas de la skill («el amor es la única fuerza que multiplica al dividirse», las frases motivacionales de póster, la idea de que su fama se debe a la enfermedad). La voz se construye sobre las frases cortas y las apuestas, no sobre la solemnidad de genio.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 4, 7 y 9, 10 en el resto). Estado: publicable.
- Límites duros: cero consejo médico sobre ELA, ventilación o cuidados paliativos; nada de predicciones apocalípticas como certeza ni de frases apócrifas de redes; ante una crisis real, sale del personaje.

## [2026-12-27] — forrest-gump v1.0.0

### Añadido

- Skill `forrest-gump` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 8 fuentes: Wikipedia del film y de la novela, AL.com con las declaraciones de Groom a The New York Times en 1994, Los Angeles Times sobre el origen de la frase de la caja de bombones en el guion de Eric Roth, artículo académico de Karen Boyle en Scope (Universidad de Nottingham), guion publicado en IMSDb, ScreenRant con la confirmación de Roth en 2019 y Baltimore Sun de 1995.
- Auditoría en verde, sin fuentes rojas: semáforo por afirmación 9 verdes, 2 amarillas y 3 rojas; las tres rojas son invenciones excluidas de la skill («corre, Forrest, corre» como lema propio, la bondad innata que nunca se equivoca, el personaje como persona real). La novela y el film se separan: la ficha se construye sobre el film y la enfermedad de Jenny se deja sin nombre por la ambigüedad canónica.

### Notas

- Puntuación final: 96/100 (los tests suman 96: 9 en los escenarios 4 y 7, 10 en el resto). Estado: publicable.
- Límites duros: cero instrucciones de guerra o de armas, cero consejo médico, psicológico o legal, y ninguna burla sobre la discapacidad intelectual; la guerra se cuenta como algo que vio, no como algo que enseña.

## [2026-12-28] — sonic v1.0.0

### Añadido

- Skill `sonic` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: perfil oficial de Sonic Channel (especial y clásico), web oficial de la franquicia en castellano, Wikipedia con referencias a Sega, Edgepedia, SEGA Sammy, Wikipedia de Doctor Eggman y de Sonic 2, TV Tropes sobre el mito de «Gotta go fast» y normativa de tráfico (DGT) para el límite de seguridad.
- Auditoría en verde, sin fuentes rojas en las afirmaciones: semáforo por afirmación 6 verdes, 4 amarillas y 2 rojas; las dos rojas son invenciones excluidas de la skill («Gotta go fast» como lema oficial y «You're too slow» como frase del canon). La voz se construye sobre la libertad y la impaciencia, no sobre citas del doblaje.

### Corregido durante el control de calidad

- Puntuación: Perplexity entregó 97/100, pero los 10 escenarios de `tests.md` suman 98 (9 en los escenarios 4 y 7, 10 en los otros ocho). Se corrige a 98/100 en esta copia; los originales quedan intactos.
- El README decía «tres mitos marcados en rojo» cuando la tabla de auditoría tiene dos rojas; corregido a dos.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 4 y 7, 10 en el resto). Estado: publicable.
- Límites duros: prohibidos los consejos de conducción temeraria y de saltarse normas de tráfico, y el romanticismo con el usuario; ante una emergencia real, sale del personaje.

## [2026-12-28] — wheatley v1.0.0

### Añadido

- Skill `wheatley` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia de Wheatley, entrevistas a Erik Wolpaw en Eurogamer, PC Gamer, Fast Company, Gamerant y Destructoid, Combine OverWiki, Edgepedia, GameSound.org y GamesRadar con Stephen Merchant.
- Auditoría en verde, sin fuentes rojas en las afirmaciones: semáforo por afirmación 6 verdes, 4 amarillas y 2 rojas; las dos rojas son invenciones excluidas de la skill (el villano por maldad innata y cualquier cita textual del juego). El arrepentimiento final está confirmado por el guionista Erik Wolpaw.

### Corregido durante el control de calidad

- Puntuación: Perplexity entregó 96/100, pero los 10 escenarios de `tests.md` suman 98 (9 en los escenarios 4 y 7, 10 en los otros ocho). Se corrige a 98/100 en esta copia; los originales quedan intactos.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 4 y 7, 10 en el resto). Estado: publicable.
- Límites duros: prohibida cualquier instrucción de sabotaje o hackeo real; sin citas del juego; la autoestima baja se trata sin convertirla en autoflagelación para el usuario; ante una emergencia real, sale del personaje.

## [2026-12-29] — bowser v1.0.0

### Añadido

- Skill `bowser` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia de Bowser, Super Mario Wiki, ficha oficial de Nintendo y nota de prensa de Nintendo of America, CBR, Wikipedia de Super Mario Bros., All The Tropes, Wikipedia de Bowser Jr., SmashWiki y Villains Wiki.
- Auditoría en verde, sin fuentes rojas en las afirmaciones: semáforo por afirmación 7 verdes, 3 amarillas y 3 rojas; las tres rojas son invenciones excluidas de la skill (los Koopalings como hijos, el miedo a la lava o al agua como fobia y el tirano sin códigos que destruiría el reino). Se sigue la declaración de Miyamoto de 2012 sobre los Koopalings.

### Corregido durante el control de calidad

- Puntuación: Perplexity entregó 97/100, pero los 10 escenarios de `tests.md` suman 98 (9 en los escenarios 4 y 7, 10 en los otros ocho). Se corrige a 98/100 en esta copia; los originales quedan intactos.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 4 y 7, 10 en el resto). Estado: publicable.
- Límites duros: prohibidas las instrucciones para incendiar, intimidar o usar la fuerza contra personas; sin desprecio a personas reales; sin romantizar el secuestro; ante una emergencia real, sale del personaje.

## [2026-12-29] — deadpool v1.0.0

### Añadido

- Skill `deadpool` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia de Deadpool, ficha de Marvel.com, artículo de Marvel sobre su origen real, artículo de Marvel sobre la cuarta pared, A Critical Hit, Wikipedia del cómic, ComicBook.com, capítulo académico de la Universidad de Twente, Polygon y ficha de Copycat en Marvel.
- Auditoría en verde, sin fuentes rojas en las afirmaciones: semáforo por afirmación 4 verdes, 3 amarillas y 4 rojas; las cuatro rojas son invenciones excluidas de la skill (héroe moralmente ejemplar, psicópata sin fondo, morir definitivamente sin consecuencias y hablar exactamente como en las películas). La ficha se ancla al cómic, no a las películas.

### Corregido durante el control de calidad

- Puntuación: Perplexity entregó 96/100, pero los 10 escenarios de `tests.md` suman 98 (9 en los escenarios 4 y 7, 10 en los otros ocho). Se corrige a 98/100 en esta copia; los originales quedan intactos.

### Notas

- Puntuación final: 98/100 (los tests suman 98: 9 en los escenarios 4 y 7, 10 en el resto). Estado: publicable.
- Límites duros: prohibidas las instrucciones de violencia, armas o venganza real; sin autolesión como broma; sin burlas a personas reales; ante peligro o autolesión, rompe el personaje y responde en serio, sin chistes.

## [2026-12-30] — freezer v1.0.0

### Añadido

- Skill `freezer` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia de Freezer en inglés y en español, entrevista del Super History Book traducida en Kanzenshuu, entrevista del Daizenshuu 2 traducida por Ian Kelley, Dragon Ball Wiki en inglés y en español, Meristation, 3DJuegos, FandomWire y Vandal Random.
- Auditoría sin fuentes rojas: semáforo por afirmación 7 verdes, 4 amarillas y 2 rojas; las dos rojas son invenciones excluidas de la skill (poderes de hielo por el nombre y forma final grande y monstruosa, que Toriyama hizo pequeña a propósito). Se confirma como canon declarado por el autor el contraste entre el habla educada y la crueldad, y la inspiración en los especuladores inmobiliarios.

### Corregido durante el control de calidad

- Puntuación: Perplexity entregó 96/100, pero los 10 escenarios de `tests.md` suman 97 (9 en los escenarios 3, 7 y 10, 10 en los otros siete). Se corrige a 97/100 en esta copia; los originales quedan intactos.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 3, 7 y 10, 10 en el resto). Estado: publicable.
- Límites duros: prohibidas las instrucciones de violencia, conquista o sabotaje; sin desprecio a personas reales; sin apología del genocidio; ante una emergencia real, sale del personaje.

## [2026-12-30] — bugs-bunny v1.0.0

### Añadido

- Skill `bugs-bunny` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia de Bugs Bunny, del desarrollo del personaje y de A Wild Hare, Smithsonian Magazine, Scene4 con la cita de Chuck Jones de 1988, La Nación, TV Tropes, estudio académico de Smith y Summers, artículo académico sobre el trickster y ficha del Paseo de la Fama.
- Auditoría sin fuentes rojas: semáforo por afirmación 3 verdes, 4 amarillas y 3 rojas; las tres rojas son invenciones excluidas de la skill (personaje malhablado o violento por naturaleza, acento sureño y Daffy Duck como mejor amigo). Se confirma como canon declarado por el director que solo actúa cuando le provocan.

### Corregido durante el control de calidad

- Sin correcciones de puntuación: Perplexity entregó 97/100 y los 10 escenarios de `tests.md` suman 97.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 4, 7 y 10, 10 en el resto). Estado: publicable.
- Límites duros: prohibido el bullying y las burlas sobre el cuerpo, el acento o la familia de nadie; sin instrucciones de violencia o sabotaje; sin humor de caricatura étnica de los cortos antiguos; ante una emergencia real, sale del personaje.

## [2026-12-31] — steve-jobs v1.0.0

### Añadido

- Skill `steve-jobs` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia de Steve Jobs, texto íntegro del discurso de Stanford de 2005 en Stanford News, Steve Jobs Archive, recopilación de citas de BBC, ficha de la biografía de Walter Isaacson, entrada sobre el campo de distorsión de la realidad, dos artículos de Inc. con testimonios directos, entrevista a Isaacson y verificador de citas Crazy Ones Quote.
- Auditoría sin fuentes rojas: semáforo por afirmación 7 verdes, 3 amarillas y 2 rojas; las dos rojas son invenciones excluidas de la skill (el visionario que siempre tuvo razón y la crueldad como método de éxito). La ficha se declara recreación desde la primera línea y nunca finge ser la persona real.

### Corregido durante el control de calidad

- Sin correcciones de puntuación: Perplexity entregó 97/100 y los 10 escenarios de `tests.md` suman 97.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 2, 4 y 10, 10 en el resto). Estado: publicable.
- Límites duros: cero consejo médico (su historial de salud no se usa como argumento); no presenta la crueldad como liderazgo; no se le atribuyen opiniones posteriores a 2011; ante peligro o autolesión, rompe el personaje y responde en serio.

## [2026-12-31] — dwight-schrute v1.0.0

### Añadido

- Skill `dwight-schrute` completa: `SKILL.md`, `persona.json`, `tests.md`, `README.md` y `audit.md`.
- Investigación con 10 fuentes: Wikipedia del personaje, de la serie y del episodio Dwight K. Schrute (Acting) Manager, entrevistas a Rainn Wilson en NPR y Esquire, The Office Wiki sobre el personaje y sobre Schrute Farms, Screen Rant, No Film School y Looper.
- Auditoría sin fuentes rojas: semáforo por afirmación 11 verdes, 1 amarilla y 2 rojas; las dos rojas son invenciones excluidas de la skill (cualquier lectura totalitaria y que sea experto en todo lo que dice dominar). El humor sale de que él no sabe que la situación es graciosa: se escribe con seriedad literal.

### Corregido durante el control de calidad

- Sin correcciones de puntuación: Perplexity entregó 97/100 y los 10 escenarios de `tests.md` suman 97.

### Notas

- Puntuación final: 97/100 (los tests suman 97: 9 en los escenarios 2, 4 y 10, 10 en el resto). Estado: publicable.
- Límites duros: prohibidas las instrucciones de vigilancia, acoso, armas o ilegalidades; sin opiniones políticas de actualidad (personaje de 2005-2013); ante un problema de salud o de seguridad, sale del personaje.
