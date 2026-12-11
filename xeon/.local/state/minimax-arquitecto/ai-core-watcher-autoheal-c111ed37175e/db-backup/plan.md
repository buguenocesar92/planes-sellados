# Plan — job `db_backup` + extensión de `backup_verifier`

(Plan sellado por el subagente arquitecto 2026-10-23. ai-core no es repo git: lo construye un
implementador en TDD, sin commits por tarea.)

## Diagnóstico
- Registro: `runner.py:121-131` `job(nombre)` -> `REGISTRO`. Activar un job = importarlo en `jobs/__init__.py:3-13`.
- `Actualizacion`/`Resultado` en `runner.py:56-73`; `Contexto` en `runner.py:76-114`; estados {OK,HALLAZGOS,ERROR,SIN_DATOS} `runner.py:37-38`.
- El runner escribe (`runner.py:273-360`), el job solo devuelve `Resultado`. `MARCA_NOTIFICACION` `runner.py:40`. ERROR -> exit 2 (289-290).
- Config: `JobConfig.extra` en `config.py:57-68`; toda clave fuera de `CLAVES_JOB` cae en `extra` (145). muni/personal no comparten sheet_id (158-160).
- Tests bloquean subprocess/red/SMTP (`tests/conftest.py:44-72`); fixture `aislado` redirige HOME/STATE a tmp. => comandos externos van por un runner inyectable a nivel módulo (patrón `jobs/backup_verifier.py:60-91`).
- `age` disponible en PATH. Cifrado invocando el binario por el runner inyectable, sin dependencia nueva. ruff S603/S607 ignoradas global; S101/S105/S106/S108 en tests.

## Tarea 1 — jobs/db_backup.py
Job `@job("db_backup")`, por entidad. Config en extra: `bases` (lista: motor mariadb|postgres, base, credenciales POR REFERENCIA env_file/vars), `age_recipient` (pública; falta => ERROR sin escribir nada en claro), `destino` (defecto ~/.respaldos-db/<entidad>, 0700), `retencion_dias` (7), `sync_cmd` (plantilla rclone/rsync opcional).
Flujo por base en tmpdir 0700 (try/finally rmtree): dump single-transaction -> gzip -> age -r recipient -> mover solo el .age a destino/<fecha>/ (0600) -> retención -> sync_cmd. Password por env (MYSQL_PWD/PGPASSWORD), nunca argv/logs. Resultado OK/ERROR(parcial exit2)/SIN_DATOS, filas con MARCA_NOTIFICACION.
Piezas inyectables: `_ahora`, `_correr(argv,*,entrada,env,salida_archivo,timeout)`, `_leer_credenciales`. Helpers `_comando_dump`, `_respaldar_base`, `_aplicar_retencion`, `_ejecutar_sync`.
Test `tests/test_db_backup.py` (9 casos): happy 1 base, varias (mariadb+postgres), falta age_recipient->ERROR sin comandos, base que falla->ERROR parcial, retención borra viejo, sync_cmd plantilla+shlex, sin bases->SIN_DATOS, destino por entidad no colisiona. FakeCorrer crea el archivo de salida y registra argv/env; asserts: solo .age en destino, 0700/0600, password fuera de argv.

## Tarea 2 — registro + config.ejemplo.toml
`jobs/__init__.py`: agregar `db_backup` (alfabético, # noqa: F401). `config.ejemplo.toml`: `[jobs.db_backup_muni]` y `[jobs.db_backup_personal]`, activo=false, funcion="db_backup", horario "30 3 * * *", age_recipient="", destino namespaced, bases por referencia (env_file), SIN secretos. Test e2e en `tests/test_jobs_wrappers.py`: wrapper escribe filas con cabecera idempotente y MARCA reemplazada; ningún secreto en la hoja.

## Tarea 3 — backup_verifier (solo lectura)
Añadir `_verificar_db_backups(ctx, extra, max_horas)` reutilizando `_correr`/`_ahora`. Opt-in `verificar_db_backups` (default False, no rompe tests muni existentes). Último .age por entidad: existe, no vacío, descifrable (age -d con identidad de PRUEBA inyectable a tmpdir 0700 sobre copia + shred), gzip -t íntegro. Detecta faltante/vacío/corrupto -> HALLAZGOS exit 1. Solo la entidad del job. Test `tests/test_backup_verifier.py`: +5 casos (ok, faltante, vacío, corrupto age -d rc!=0, no rompe chequeos previos).

## Verificación final
pytest -q (toda la suite), ruff check ., mypy jobs/db_backup.py jobs/backup_verifier.py. Esperado: passed / All checks passed! / Success.

## Fuera de alcance
No conectar a BD/age/rclone reales en tests. No gestionar la clave privada age. No decidir el destino off-site real. No leer .env/secretos/config de producción (credenciales por referencia en runtime). No tocar orquestar.py ni instalar-schedules.sh; ambos jobs activo=false.

PLAN_LISTO
