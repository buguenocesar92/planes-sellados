# Reporte md-astro-ci

## Estado
Tareas 1, 2 y 3 completas. Sin push, PR, merge ni CI remoto.

Las tareas 1 y 2 ya estaban commiteadas al empezar esta sesión (las dejó una construcción anterior). Esta sesión no
cambió código ni creó commits: comparó los 9 archivos de `01b7977..HEAD` con los bloques del plan (archivos nuevos
completos y diffs aplicados sobre `01b7977` en un directorio temporal) y los 9 son idénticos byte a byte; luego repitió
la Tarea 3. Los rojos de las tareas 1 y 2 son los registrados en `verificacion.txt` por la construcción anterior; no se
repitieron.

## Commits (sobre 01b7977)
- `6a082b0` feat(motor-declarativo): el workflow de Cloudflare Pages del proyecto prepara el motor antes de npm ci
- `7ea2854` feat(motor-declarativo): el preset exige el workflow cableado y documenta CI y el envío por el túnel

## Verificaciones
| Tarea | Comando | Resultado real |
|---|---|---|
| 1 rojo (registro previo) | test nuevo | 9 failed, 2 passed |
| 1 verde (registro previo) | pest (5 archivos) / PHPStan / Pint | 59 passed / sin errores / passed |
| 2 rojo (registro previo) | pest (3 archivos, sin lento) | 6 failed, 26 passed |
| 2 verde (registro previo) | pest (6 archivos) / PHPStan / Pint | 59 passed / sin errores / passed |
| final y 3 (esta sesión) | `vendor/bin/pest tests/Generador` | 660 passed, 1 risky, 0 failed (ambas corridas) |
| final y 3 | PHPStan | No errors |
| final y 3 | `red-team-fuzzer .` | 0 ALTO, 0 MEDIO, sale 0 |
| final y 3 | `universal-pattern-detector --with-semgrep .` | sale 0; 0 ALTO, 0 MEDIO, 2 BAJO |
| final y 3 | `check-workflow-policy.sh` | Política de workflows OK |
| final y 3 | `git diff --stat` sobre lo que no se toca | 0 líneas (sale 0) |

Caso del grupo `lento` («con los dos presets el frontend instala, compila y pasa todas sus validaciones»): corrió y pasó
en las dos corridas (29 s y 30 s).

`wc -l tools/aplicar-motor-en-astro.php`: 349. Mensajes de commit sin atribución a IA.

## Diferencia con lo esperado
El plan preveía a lo sumo un aviso BAJO del detector (`presets/motor-declarativo/Preset.php`, `operaciones()`). Salen
dos: el otro es `generador/Operaciones/Exclusiones.php:43`, en un archivo que esta rama no modifica.

## Limpieza
`git status` limpio; sin `data-py/.venv`; sin directorios temporales de los tests en `/tmp`. Los dos enlaces simbólicos
del árbol (`public/docs/manual` y `core-rs/crates/hefesto-chile/tests/vectors/venta.json`) están versionados y apuntan
dentro del repo.

## Sin probar
El workflow generado no se ejecutó en ningún CI real (fuera de alcance), y el patrón del túnel está sólo documentado.
