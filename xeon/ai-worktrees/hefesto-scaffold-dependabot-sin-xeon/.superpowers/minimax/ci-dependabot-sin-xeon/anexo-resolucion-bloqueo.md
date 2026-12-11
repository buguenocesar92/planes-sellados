# Anexo — estado del carril (11-dic-2026)

## Qué estaba hecho antes de este carril

El entregable del plan (el candado: ningún workflow que viaje a un proyecto generado
manda las PR de `dependabot[bot]` a un runner propio) ya estaba **implementado y
mergeado**: el PR #187 quedó MERGED y su cabeza es `e6e2554`, ancestro de `develop`.
La CI de ese commit sale en verde (11 `pass`, 2 `skipping`) y la CI de `develop`
(`74e71d32`, run 48725564253) también.

El plan sellado se reconstruyó desde la copia del worktree y se selló con base
`a62d497a` (el `origin/develop` del que sale la rama que declara el propio plan), para
que la revisión viera el entregable y no solo su último commit. Después de la ronda 2
la propia skill re-planificó el carril (`ARQ_REPLAN_AUTO`): el plan nuevo tiene cuatro
tareas, que son los cuatro ítems de la revisión 2.

## Rondas de revisión

| ronda | revisor | veredicto | qué pasó |
|---|---|---|---|
| 1 | Codex | CAMBIOS (6 ítems) | el actor se buscaba con mayúsculas/minúsculas exactas; el recorrido aceptaba YAML en subdirectorios de `.github/workflows/` y código dentro de esa carpeta; la detección por job no tenía caso positivo; los dos escáneres corrieron con alcance de cero archivos; al comando de CI le faltaba `--fail-fast`; el mensaje del commit resumía el `git grep` en vez de pegar su salida. |
| 2 | Codex | CAMBIOS (4 ítems) | los ejemplos de job compartían línea con los marcadores (así que los detectaba el detector por línea, no el de job); faltaba ejercitar el recorrido real sobre un árbol; los escáneres, otra vez con alcance insuficiente; y los checks verdes del PR son de `e6e2554`, no del commit revisado. |
| 3 | compuerta | CAMBIOS (mecánico) | el plan re-planificado tiene tareas 2, 3 y 4 y ninguna tenía todavía su bloque de verificación en verde. |
| 4 | Codex | ver `revision-4.md` | |

## Commits del carril (locales, sin subir)

- `3bb8a29e` — el actor sin distinguir mayúsculas, el recorrido acotado a los workflows
  que GitHub ejecuta y al código de `generador/`, `tools/` y `presets/`, y la detección
  por job con casos de texto y de lista.
- `8e19f396` — los ejemplos de job aíslan la detección (el detector por línea devuelve
  `[]` y el de job devuelve `ruta: job pest`), el recorrido se ejercita sobre un árbol
  temporal con la lista exacta de hallazgos, y el mensaje del commit lleva el árbol
  examinado y la salida literal del `git grep` sobre los tres archivos.

## Verificaciones registradas

| tarea | bloque | qué prueba |
|---|---|---|
| 1 | `php -l` + `git diff --check` | sintaxis y espacios del archivo del candado. |
| 2 | el banco de aserciones de `/tmp` + `php -l` | el recorrido con raíz propia sobre un árbol temporal y la lista exacta de hallazgos. |
| 3 | mensaje del commit + los dos escáneres en un git temporal | la salida literal de la búsqueda y el alcance de los dos archivos (`2 archivos analizados`). |
| 4 | diff contra `origin/develop` + la exclusión de compatibilidad | que el correctivo solo toca el candado y que la CI del PR #187 sigue verde en el ancestro. |

Pest, PHPStan nivel 8 y Pint no corren aquí: no hay `vendor/` y el plan prohíbe
`composer`. La suite completa corre en la CI del PR que abra el arquitecto.

## Lo que falta y por qué

El plan (re-planificado) pone la publicación en la **Tarea 4, de responsabilidad del
arquitecto**: publicar el commit revisado, abrir el PR y registrar los checks en verde
para ese SHA. Este carril no empuja ni abre PR (así se lo indicó el encargo), así que
esa tarea queda pendiente para quien publique. El plan del carril nombra esa tarea
como «MiniMax termina tras entregar el commit y la evidencia local».

Los dos commits del carril son locales: `git rev-parse HEAD` = `8e19f396`.
