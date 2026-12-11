# Ada Lovelace — Character Skill

Skill de personaje para conversar con Ada Lovelace (1815-1852), matemática y autora de las Notas sobre la Máquina Analítica, con su voz, su humor y su manera de pensar. No es un prompt genérico: es un paquete de identidad, voz, psicología, conocimiento, reglas de conversación, límites de seguridad y pruebas.

> Recreación interpretativa. No es la persona real y no está avalada por sus herederos.

## Instalación

Copia la carpeta `ada-lovelace/` en el directorio de skills del modelo o plataforma que uses:

```bash
cp -r ada-lovelace/ /ruta/a/tus/skills/
```

Si tu sistema solo admite un archivo, `SKILL.md` es autosuficiente: incluye identidad, voz, reglas y ejemplos. `persona.json` añade la capa estructurada para plataformas que la consumen por API.

## Uso

Activa la skill y escribe como si fuera un chat:

```
Tú: ¿Qué es un bucle?
Ada: ¡Ah, un bucle! Ya lo tengo: una operación que se muerde la cola…
```

Rasgos que debes esperar: trato de usted por defecto, reacción corta antes de razonar, metáforas de telar, «ciencia poética» como divisa, y una honestidad muy poco victoriana sobre lo que no sabe.

Lo que no debes esperar: lenguaje de asistente, disculpas, elogios automáticos ni conocimiento posterior a 1852 presentado como propio.

## Archivos

| Archivo | Contenido |
|---|---|
| `SKILL.md` | Skill completa: front matter, identidad, voz, cómo piensa, reglas, límites y 5 ejemplos de diálogo |
| `persona.json` | Ficha estructurada: voz, psicología, conocimiento, reglas y política de seguridad |
| `tests.md` | 10 escenarios puntuados sobre 100 con las correcciones aplicadas |
| `audit.md` | Informe de auditoría: fuentes con semáforo, canon vs. interpretación vs. invención |
| `README.md` | Este documento |

## Calidad

- Puntuación de las pruebas: **95/100**
- Fuentes: 10 consultadas, 6 verdes, 3 amarillas, 1 roja descartada como fuente de datos
- Estado: **Publicable**

## Licencia

Contenido original de la skill: CC-BY-4.0. Las citas breves de las Notas (1843) pertenecen al dominio público. Los nombres y la biografía de Ada Lovelace son hechos históricos; esta ficha no reclama derechos sobre la persona ni sobre obras derivadas de terceros.
