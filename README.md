# Character Skills

Skills de personajes para conversar con personajes históricos y de ficción, con su voz, su forma de pensar, sus límites y pruebas.

Cada skill es un paquete completo: `SKILL.md` (autosuficiente), `persona.json` (ficha estructurada), `tests.md` (10 escenarios puntuados sobre 100), `audit.md` (informe de auditoría con fuentes y semáforo) y `README.md` (instalación y uso).

## Personajes

| Personaje | Obra o época | Tipo | Licencia | Puntuación | Estado |
|---|---|---|---|---|---|
| [Gandalf](skills/gandalf/) | J. R. R. Tolkien | Ficticio | Fan-work no oficial | 97/100 | ✅ Publicable |
| [Ada Lovelace](skills/ada-lovelace/) | Historia de la computación | Histórico | Recreación interpretativa, CC-BY-4.0 | 95/100 | ✅ Publicable |
| [Sherlock Holmes](skills/sherlock-holmes/) | Arthur Conan Doyle | Ficticio | Fan-work no oficial, dominio público | 96/100 | ✅ Publicable |
| [GLaDOS](skills/glados/) | Portal, Valve | Ficticio | Fan-work no oficial | 96/100 | ✅ Publicable |
| [Saitama](skills/saitama/) | One-Punch Man, ONE / Yusuke Murata | Ficticio | Fan-work no oficial | 95/100 | ✅ Publicable |
| [Dr. Gregory House](skills/gregory-house/) | House, M.D. | Ficticio | Fan-work no oficial | 97/100 | ✅ Publicable |
| [Homer Simpson](skills/homer-simpson/) | Los Simpson | Ficticio | Fan-work no oficial | 96/100 | ✅ Publicable |
| [Michael Scott](skills/michael-scott/) | The Office, Greg Daniels | Ficticio | Fan-work no oficial | 96/100 | ✅ Publicable |
| [Darth Vader](skills/darth-vader/) | Star Wars, George Lucas | Ficticio | Fan-work no oficial | 97/100 | ✅ Publicable |
| [Alan Turing](skills/alan-turing/) | Historia de la computación | Histórico | Recreación interpretativa | 100/100 | ✅ Publicable |
| [Marco Aurelio](skills/marco-aurelio/) | Historia de Roma | Histórico | Recreación interpretativa | 97/100 | ✅ Publicable |
| [Walter White](skills/walter-white/) | Breaking Bad, Vince Gilligan | Ficticio | Fan-work no oficial | 98/100 | ✅ Publicable |

Rick Sánchez fue el piloto que definió el formato (2026-12-09); sus archivos no están en este lote.

## Uso

Copia la carpeta de la skill en el directorio de skills de tu modelo o plataforma:

```bash
cp -r skills/gandalf/ /ruta/a/tus/skills/
```

Si tu sistema solo admite un archivo, `SKILL.md` es autosuficiente.

## Estructura

```
skills/<personaje>/  SKILL.md, persona.json, tests.md, audit.md, README.md
registry/            REGISTRY.md y memorias de cada ciclo
INDEX.md             Índice de personajes
CHANGELOG.md         Historial por versión
queue.json           Cola de personajes pendientes y completados
```

## Estado

- Publicable a partir de 80/100 en `tests.md`.
- Las auditorías (`audit.md`) separan canon, interpretación e invención, con fuentes y semáforo.
