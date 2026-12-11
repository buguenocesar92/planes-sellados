# Revisiones anteriores de desplegar-smoke-argv (copiadas antes del re-sello del 11-dic)

Estado: plan v1, base 3f3bf5572ce989fe62ddbaa6eb7007d17e58a6ce, ronda 2.

## revision-1.md

1. `tests/isla-desplegar-smoke.bats:169`: el test aplana argv mediante el stub que registra `$*`; no distingue cuatro argumentos de un único argumento con espacios. Agregar al stub un registro opcional que preserve límites —por ejemplo, argumentos separados por NUL— y afirmar cantidad y valores exactos tras `exec -T app`.

2. `tests/islas-tablero-salud.bats:136`: ocurre lo mismo con `tablero-runuser`, que registra `$*`. El test no demuestra que cada elemento de `smoke.cmd` llegue como argumento independiente. Registrar argv preservando límites y comprobar exactamente `php`, `artisan`, `smoke` y `--formato=json` como cuatro argumentos.

VEREDICTO: CAMBIOS
1. `tests/isla-desplegar-smoke.bats:169`: el test aplana argv mediante el stub que registra `$*`; no distingue cuatro argumentos de un único argumento con espacios. Agregar al stub un registro opcional que preserve límites —por ejemplo, argumentos separados por NUL— y afirmar cantidad y valores exactos tras `exec -T app`.

2. `tests/islas-tablero-salud.bats:136`: ocurre lo mismo con `tablero-runuser`, que registra `$*`. El test no demuestra que cada elemento de `smoke.cmd` llegue como argumento independiente. Registrar argv preservando límites y comprobar exactamente `php`, `artisan`, `smoke` y `--formato=json` como cuatro argumentos.

VEREDICTO: CAMBIOS

## revision-2.md

1. `tests/islas-tablero-rol.bats:304`: el caso de 21 elementos agrega un `)` extra al JSON. Así, `validar` puede fallar al parsear la entrada y el test pasa sin comprobar el límite de longitud. Elimina ese paréntesis para que el filtro genere JSON válido y el rechazo dependa de la validación del comando.

VEREDICTO: CAMBIOS

