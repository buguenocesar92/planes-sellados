# seg-ci-github — informe de construcción

## Qué se hizo

Tarea 1 del plan, completa: el job `redis-reinicio` de `.github/workflows/ci.yml` ahora activa
`fs.protected_regular` en el runner **antes** del paso verde, para que la variante defectuosa
siga dando rojo en los runners de GitHub (que arrancan con `fs.protected_regular=0`).

- Nuevo paso «El kernel aplica fs.protected_regular como producción» (`id: kernel`), con el mismo
  `if` del filtro (`steps.filtro.outputs.redis == 'true'`), antes del paso `verde`.
- Lee `/proc/sys/fs/protected_regular` (por `RUTA_PROTECTED_REGULAR`, con valor por defecto,
  para poder simularlo en un test), corre `sudo -n sysctl -w fs.protected_regular=1`, vuelve a
  leer y, si sigue en 0 o el `sudo` falla, deja `::error title=Kernel sin fs.protected_regular` y
  sale con 1. Imprime el valor final.
- Los pasos verde y rojo quedan intactos. Ningún otro job tocado.

Tests agregados a `tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php`:

- El job tiene ese paso, con el `if` del filtro y antes del `verde`.
- El `run` termina en `exit 1` y trae `::error`.
- El `run` ejecutado con `bash -e` en un entorno simulado: con el kernel en 0 y un `sudo` que
  falla → salida 1 con `::error`; con el kernel en 1 → salida 0 sin llamar a `sudo`; con `sudo`
  que funciona → salida 0 y el kernel queda en 1.

Commit: `579b6bf7` — `ci(redis): en runners de GitHub el job activa fs.protected_regular como en
producción, para que el rojo de la variante defectuosa siga valiendo`.

## Verificaciones (todas en `verificacion.txt`, con su código de salida real)

| Bloque | Tarea | Rojo | Salida | Qué pasó |
|---|---|---|---|---|
| 1 | 1 | sí | 1 | **Rojo del entorno, no del plan**: el worktree no tenía `vendor/`, así que el contenedor murió con «Could not open input file: ./vendor/bin/pest». Los tests nunca corrieron. |
| 2 | 1 | sí | 2 | **El rojo real**: los dos tests nuevos fallan con «El job «redis-reinicio» no tiene el paso que activa fs.protected_regular en el runner». Los otros 56 pasan. |
| 3 | 1 | no | 1 | Intento de verde que falló por un detalle del test: `toContain('::error', 'mensaje')` — el segundo argumento de `toContain` en Pest es otra aguja, no el mensaje del fallo. Corregido. |
| 4 | 1 | no | 0 | **Verde de la tarea 1**: 58 tests, 463 aserciones, 0 fallos (los 58 «warnings» son el ruido conocido de `file_get_contents(/app/.env)` por el worktree sin `.env`). |
| 5 | final | no | 0 | Verde final de los 4 archivos de test del plan. |
| 6 | final | no | 0 | `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. |
| 7 | final | no | 0 | `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 17 BAJO (todos en archivos de commits anteriores de la rama: `e2e/android/*`, `resources/js/consola/*`, `resources/js/publico/*`; ninguno en los archivos tocados). |

El bloque 1 queda como está porque `verificacion.txt` es de solo anexar: se explica acá.

## Entorno: por qué faltaba `vendor/`

El worktree `seg-ci-github` se creó sin `vendor/`, y `seg-test.sh` monta el worktree sobre `/app`
del contenedor: sin `vendor/`, `./vendor/bin/pest` no existe dentro. Se copió el `vendor/` de
`seg-oraculo-429`, cuyo `composer.lock` es byte a byte el mismo (md5 `91360fbd…`), así que las
dependencias son las que pide este lock. `vendor/` está en `.gitignore`: no entra en el commit.

## Fuera de alcance, sin tocar

Otros jobs, Dependabot, push/PR/merge. No se corrió la suite completa, Playwright, PHPStan
completo ni builds: van al CI del PR.
