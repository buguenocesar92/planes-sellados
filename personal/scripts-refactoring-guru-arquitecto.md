# scripts — refactoring-guru-arquitecto (catálogo de patrones + detector con reglas de conveniencia)

**Fecha:** 2026-10-27 · **Rama:** `feature/minimax-refactoring-guru-arquitecto` (worktree, base `051c30c`) · **Estado:** APROBADO-PROVISIONAL (revisado por subagentes MiniMax; falta `confirmar` con Claude) · **Sin push/merge**

## Qué es

La skill del arquitecto (`~/.config-claude`) gana un subcomando `patron` que
devuelve, en milisegundos y sin salir a internet ni llamar a un modelo, la ficha
técnica de un patrón o un code smell de Refactoring Guru: problema, solución,
cuándo conviene y cuándo **no**, el umbral medido y el enlace oficial. El
catálogo se arma con un extractor determinista y queda versionado en el repo.

En paralelo, el detector de Patterns/Olores dejó de sugerir patrones a ciegas:
cada hallazgo dice **si conviene** aplicar el patrón que propone, con el umbral
que se midió (3 ramas, 5 argumentos, 6 dependencias, 50 líneas, 10 ramas, 350
líneas). Un hallazgo con `conveniente: false` es una sugerencia, no trabajo
pendiente: esa es la regla anti-*patternitis*.

## Resultado

- 13 commits en el repo `scripts` (rama de trabajo) y 3 en `~/.config-claude`
  (`bbdc212`, `34f033a`, `7fc80a0`).
- Suite del repo: **67/67**. Bats de la skill: **23/23** + **19/19** de la suite
  existente. Los 4 comandos de verificación del plan salen con **exit 0**, con su
  exit code anotado en `verificacion.txt`.
- Escáneres: `red-team-fuzzer` 0 ALTO / 0 MEDIO; detector con semgrep local
  0 ALTO / 0 MEDIO / 16 BAJO (sugerencias).
- Catálogo: 22 patrones GoF + 23 code smells, con la categoría y los signos y
  causas que publica el sitio.
- Anti-drift con test: las reglas del catálogo se comparan **exactamente** con
  las constantes `REGLA_*` del detector.

## Lo que encontró la revisión de la ronda 1 (y se corrigió)

Dos hallazgos eran silenciosos y de fondo, y habrían decidido refactorizaciones
equivocadas:

1. **El auditor rankeaba sobre una muestra.** El detector recorta la lista de
   hallazgos a 50 mientras su total sigue siendo el completo (317 en
   web-graneros), así que el "patrón más urgente" salía **Command** cuando sobre
   el conjunto real es **Builder (127) vs Command (117)**. Ese reporte ya estaba
   publicado y es lo que el arquitecto leería para decidir. Corregido: el
   auditor pide todos los items y avisa cuando el detector trunca.
2. **`LARGE_CLASS` juzgaba una clase por su número de dependencias.** Una clase
   de 419 líneas con 6 dependencias salía con dos veredictos opuestos y el
   motivo decía "referencia 0 dependencias" (falso). Ahora el tamaño y el
   acoplamiento son tipos distintos.

También se corrigieron: dos definiciones incompatibles de "capa de entrada"
(por ruta vs por nombre de clase), el cálculo del número de línea que se comía
21,8 s de 24 s en un PHP de 2 MB, la ficha que no mostraba problema ni
solución, el fallback de la skill que decía 40 líneas donde el detector aplica
50, y un commit mío que arrastró 9 líneas del trabajo sin commitear de otra
sesión (la cadena de Copilot), que quedó fuera de los commits.

## Desviación del plan, registrada

El plan pedía una herramienta de descubrimiento de un tercero como motor
principal del extractor, con el parsing estructurado como fallback. La
implementación usa el **parser determinista como motor** (para que el catálogo
sea reproducible y no dependa de un modelo) y deja esa herramienta como apoyo
opcional, activable con `--reverse-api` y **nunca ejecutado con éxito** en esta
máquina. Está escrito en `desviaciones.md` y en el docstring del extractor: el
plan y el código no afirman cosas distintas.

## Pendiente de César

- **Push/merge** de la rama del repo `scripts` y de la rama de `~/.config-claude`
  (decisión suya; nada se publicó).
- **`confirmar` con Claude** cuando haya cuota: la revisión fue hecha por
  subagentes MiniMax, así que la aprobación es **provisional** (igual que en la
  cadena de la skill: Codex o MiniMax aprueban, Claude confirma).
- El trabajo sin commitear de otra sesión en `~/.config-claude` (cadena de
  Copilot en `claude-arquitecto.sh`, `SKILL.md` y `proveedores.sh`) sigue ahí,
  intacto y visible con `git diff feature/minimax-patron-arquitecto`.
