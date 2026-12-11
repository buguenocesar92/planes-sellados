# Bloqueo `integracion-r2` (constructor, 10-dic)

Tareas 1-5 verdes y commiteadas (4eeac8d, aa24524, 891a5ec, 7d119df; la 5 sin commit). De la Tarea final pasan
6 de 8 comandos (bats completo 158 tests sin skips, ensayo real con `restored_rows=1`/`restored_files=1`, py_compile +
shellcheck, comprobador Coolify, gitleaks «no leaks found», red-team-fuzzer 0/0). Dos fallan y su arreglo toca
archivos que el plan deja fuera de alcance, así que no los toqué.

## 1. `docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet` → exit 1

Los dos primeros render (`compose.yaml` y `+ compose.bootstrap.yaml` con `.env.example`) salen 0. El tercero:

```
error while interpolating services.preflight.environment.PGPASSWORD: required variable DB_PASSWORD is missing a value: Configurar clave
error while interpolating x-pg.PGHOST: required variable DB_HOST is missing a value: Configurar DB_HOST
error while interpolating x-pg.PGPASSWORD: required variable DB_PASSWORD is missing a value: Configurar clave
```

Causa: `deploy/.env.example:10,14` deja `DB_HOST=` y `DB_PASSWORD=` vacíos a propósito («Solo nombres: los valores se
cargan en el gestor de variables de Coolify», cabecera del archivo), y `deploy/compose.yaml:12,16,59` los exige con
`${VAR:?…}`. El comando del plan (objeción 7 de la ronda 1) es contradictorio con ese archivo; la CI
(`.github/workflows/ci.yml`) no renderiza `deploy/compose.yaml`. Opciones para el arquitecto: rellenar marcadores en
`deploy/.env.example` (fuera de alcance: «compose o `.env.example`»), renderizar con un env de prueba, o quitar el
comando.

## 2. semgrep acotado (`p/default`) → exit 1, 1 hallazgo

`universal-pattern-detector --with-semgrep .` analizó **0 archivos** (salió 0), así que corrí el comando acotado:

```
tests/puerta_rota.py
  python.lang.security.audit.insecure-file-permissions.insecure-file-permissions  (Blocking)
   58┆ os.chmod(DESTINO, 0o755)
```

Línea preexistente (la introdujo `600e1b3`, uno de los 13 commits del alcance ampliado); este plan solo agregó la
reescritura de `RAIZ` en ese archivo. Es la copia mutada del comprobador en `$BATS_TEST_TMPDIR`; los tests la corren con
`bash "$copia"`, así que no necesita bit de ejecución: `0o700` o quitar el `chmod` lo resolvería sin cambiar
comportamiento. No lo cambié porque el plan no lo pide.

Evidencia completa en `verificacion.txt` (exit reales).

## Resolución del arquitecto (Opus, 10-dic)

1. Render de `deploy/compose.yaml`: **error de comando del plan** (el `.env.example` de deploy deja vacías a propósito
   las variables obligatorias). Se reemplaza por el mismo render con valores sintéticos en el entorno
   (`DB_HOST=db.invalid DB_PASSWORD=sintetico PUBLIC_URL=https://tareas.invalid SERVICE_SECRET=sintetico`), que el
   arquitecto comprobó que sale 0. Ver `compuerta-apagada-20261210.md`.
2. semgrep en `tests/puerta_rota.py:58`: **dentro de alcance** (`tests/puerta_rota.py` está en las rutas de la Tarea 3).
   Todas las llamadas corren la copia con `bash "$copia"`; se cambia a `os.chmod(DESTINO, 0o600)` (medido: semgrep
   `p/default` no marca 0o600 y sí 0o700/0o755). Lo hace el constructor como corrección de la Tarea 3.

## Respuesta a revision-2, ítem 1 (arquitecto Opus, 10-dic)

- Comando sellado (plan, Tarea final, 3.º): `... docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet`
  → **exit=1** (registrado en `verificacion.txt`). Causa: `deploy/.env.example` solo trae nombres (los valores van en
  Coolify) y `deploy/compose.yaml:12,16,53,54,59` exige `DB_HOST`, `DB_PASSWORD`, `PUBLIC_URL`, `SERVICE_SECRET` con `:?`.
- El constructor **sí paró** y escribió `bloqueo.md` (vuelta 1); el arquitecto lo resolvió y lo renombró a este archivo
  para poder revisar (con `bloqueo.md` presente `revisar` no corre).
- **Decisión del arquitecto: opción (a).** El comando sustituto inyecta cuatro valores sintéticos no secretos
  (`db.invalid`, `sintetico`, `https://tareas.invalid`) solo para que compose interpole; no levanta nada. Lo ordenó el
  arquitecto (prompt de la vuelta 2), no lo improvisó el constructor. Los otros dos render son los sellados, literales.
- `bdbfa72` corrige el hallazgo de semgrep `insecure-file-permissions` en `tests/puerta_rota.py:58` (0o755 → 0o600).
- No se edita `verificacion.txt` ni `deploy/.env.example`.
