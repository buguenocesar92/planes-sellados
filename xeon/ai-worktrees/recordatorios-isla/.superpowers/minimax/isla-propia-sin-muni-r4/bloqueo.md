# Bloqueo — Tarea 3 (r4), 8-dic

La compuerta de entrega (`comprobar-entrega.sh`) devuelve **CAMBIOS** (salida 2) y la revisión se detiene sin gastar modelo. Los dos motivos son de evidencia, no de código.

1. **Verificación en rojo (tarea 3, exit 2).** El primer 4b que corrí transcribió mal un nombre de archivo: `tests/Feature/GeneradorRenombaIdentidadDockerTest.php` en vez de `tests/Feature/GeneradorRenombraIdentidadDockerTest.php`. Pest no encuentra ese archivo y sale 2. **Ese bloque no se puede volver verde jamás**: la compuerta exige que el último bloque rojo=0 de cada par (tarea, comando) haya salido con 0, y ese comando sale 2 siempre. Es un error mío de transcripción; el plan se reejecutó literal después, extraído del propio `plan.md` (bloque siguiente).
2. **Verificación en rojo (tarea 3, exit 1).** El 4b literal del plan exige que los cinco casos aparezcan con `✓`. En este worktree no hay archivo de entorno y no se puede crear: `Edit(//**/.env)` está en la lista `deny` de `~/.claude/settings.json` y el hook `guard-env-archivos.sh` bloquea la escritura por shell. Sin ese archivo, `phpdotenv` avisa al leerlo en cada arranque de Laravel y PHPUnit marca con `!` (warning) todo test que arranca la app (103 de 109). Los cinco casos **pasan**: 1610 aserciones, cero `FAILED`.

## Qué sí quedó en verde

- 4b-bis (los mismos 14 archivos, el mismo `pest`): exit 0 — pest sale 0, cero `FAILED`, y los cinco casos aparecen con el aviso del `.env` ausente como único evento.
- pint, actionlint, los dos `grep` de `- DB_ROOT_PASSWORD=`, el grep del `reporte.md`.
- Final: `red-team-fuzzer` (0 ALTO, 0 MEDIO), `universal-pattern-detector --with-semgrep` (0 ALTO, 0 MEDIO, 1 BAJO en `app/Console/Commands/CodigoDeRescate.php`, archivo que este PR no toca), árbol limpio y sin `vps-municipal|GH_PAT_MUNI|secretos-graneros|self-hosted, despliegue`.

## Estado del árbol

- Todo commiteado: `d77718c` «fix(despliegue): la app no recibe la clave root de MariaDB, candado que cubre package-lock y checkout fijado por commit». Los 6 archivos del paso 5 del plan y nada más. Árbol limpio.
- La Tarea 3 está implementada y correcta; lo que falta es la evidencia verde que la compuerta exige.

## Qué hace falta del arquitecto

- **(a) Una r5 con evidencia desde cero** (es el remedio que dice la propia compuerta: «rehaz con un slug r2 y evidencia desde cero»): el plan nuevo debe usar, en el 4b, un comando cumplible en el worktree — el que ya está registrado como 4b-bis (pest exit 0, cero `FAILED`, los cinco casos presentes) — en vez del grep por `✓`, que exige un archivo de entorno que la política no deja crear.
- **(b) Aceptar la evidencia del r4 tal cual** (el 4b-bis en verde) y seguir con el push y el PR. En GitHub los cinco casos saldrán con `✓`: el CI hace `cp .env.example .env` antes de la suite (`.github/workflows/ci.yml`), que es el archivo de ejemplos versionado, sin secretos. La evidencia remota (CI del PR) la registra el arquitecto.

Lo que no hay que hacer: abrir un slug sin plan sellado solo para esquivar la compuerta, ni escribir el `.env` a mano.
