# Plan integ-alertas-ntfy-supabase-r4 — cierre de la integración del kit de alertas (rama al día, evidencia nueva)

## Datos de cliente: no

Repo `Hefesto-spa/hefesto-alertas-ntfy-supabase`, worktree `/home/cesar/ai-worktrees/hefesto-alertas-ntfy-supabase-integ`,
rama `feature/integracion-ensayo-6dic`, HEAD `88a872b` (6-dic). Arquitecto, crítico y revisor: Claude Opus (regla de
César del 10-dic para esta tanda: solo Claude). Constructor: subagente `implementador-tdd` (Sonnet). **Zona sensible**
(restauración de respaldos): la PR queda abierta sin merge.

## Diagnóstico (medido el 2026-12-10)

- Slug `integ-alertas-ntfy-supabase` (sellado 6-dic, base `344550e`): `verificacion.txt:488` tiene un `### VERIFICAR
  inicio tarea=2 … ensayo-restauracion.sh` sin `fin` (corte por la pausa del 6-dic); su `bloqueo.md` lo registra y
  `verificar.sh` ya no anexa ahí. Los slugs `-r2` y `-r3` son solo carpetas de evidencia sin plan sellado (`-r3`
  termina con `tarea=2 exit=141`, corte por SIGPIPE). Por eso toda la evidencia se rehace en este slug.
- `revision-3.md` (Copilot, 6-dic, sobre `ceef66c`), única objeción: «`scripts/restore.py:142-153` y
  `scripts/restore_files.py:55-59`: se restaura la base antes de verificar el hash de `files.tar.gz`; además, si falta
  ese hash, la verificación se omite». **Resuelta solo a medias** en el commit `88a872b` (posterior a la revisión, nunca revisado):
  `scripts/restore.py:73-83` (`files.tar.gz exige hash en el manifiesto y debe coincidir, antes de escribir nada`),
  llamado en el preflight antes de `restore_db.py` (`scripts/restore.py:152-157`; `restore_db.py` va en `:160-165`), con dos tests nuevos en
  `tests/restore.bats` («rechaza files.tar.gz alterado…» y «…sin hash en el manifiesto…»). Esta ronda registra el rojo
  contra `ceef66c`, que prueba que esos tests exigen que el error nombre `files.tar.gz` antes de cualquier otra
  validación; que la base no se escribe lo prueba en verde la aserción `count(*) = 0` en HEAD.
  La otra mitad sigue abierta en HEAD: `scripts/restore_files.py:55-59` hace `if esperado and real != esperado:`, así
  que sin `files_sha256` en el manifiesto se salta la verificación, y ese script se llama solo (`restore_files.py:8`).
  La cierra la Tarea 4. `backup.py` siempre escribe el hash cuando genera `files.tar.gz` (`scripts/backup.py:123-131`
  y `:150-169`: `contenidos` lo incluye y `files_sha256` es el diccionario de todos), así que exigirlo no rompe
  respaldos válidos.
- `git -C <wt> rev-list --count HEAD..origin/develop` = 9: `origin/develop` sumó `n8n/` (PR #4, 6 archivos, 454
  líneas) y modificó `.github/workflows/ci.yml`, que esta rama también modificó (`75a8c9a`: shellcheck sobre
  `tests/*.sh` y `bash -n`); `git merge-tree --write-tree origin/develop HEAD` no reporta conflictos.
  Para publicar la PR la rama tiene que quedar al día (behind_by = 0).
- La rama hermana `feature/minimax-integracion-grupoa-alertas` (worktree `…-minimax-grupoa`) persigue el mismo
  objetivo con otra serie de commits y quedó en CAMBIOS mecánico; se cierra como duplicada de esta y no se mezcla.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: esta ronda solo integra `develop` y rehace evidencia; no cambia
  código del kit.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 3), para `docker compose … config -q` (Tarea 2) y para `bats` sobre
`tests/` en las Tareas 2 y 4 (rojo, verde y suite completa, siempre bajo `carga-segura`) (HEAD y la copia temporal de `ceef66c`), con los contenedores que crea la suite
`tests/*.bats`: `ntfy_pg_*_$$` (`tests/helper.bash:35`, p. ej. `ntfy_pg_origen_$$`, `ntfy_pg_destino_$$`,
`ntfy_pg_backup_$$`; borrados en cada `teardown`) y los efímeros `--rm` de `postgres:17-alpine` que lanzan
`backup.py`/`restore_db.py --directo` (`scripts/restore.py:22-23`); esos dos `bats` van también
bajo `/home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- …`. Siempre así:
- el ensayo se ejecuta únicamente con el comando literal de la Tarea 3 (`env HEFESTO_RESPALDO_AUDIT=<slug>/audit-ensayo.log /home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bash tests/ensayo-restauracion.sh`);
- también se permiten los efímeros `--rm` de `postgres:17-alpine` que lanzan los propios `tests/*.bats`
  (`tests/backup.bats:63-64`, `--network host`, solo `pg_restore --list` sobre el dump sintético);
- contenedores, redes y volúmenes propios y efímeros (nombre con `ensayo-` y `$$`), borrados en el `trap` del script;
  nunca `docker ps -a`/`rm`/`stop`/`prune` sobre recursos ajenos;
- `.env` sintético y claves desechables que genera el propio script; nunca se lee ni se imprime un `.env` real;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify` ni subir el cupo de carga-segura; si carga-segura encola,
  esperar.

## Reglas para el constructor

- `V=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`; toda verificación con
  `bash $V integ-alertas-ntfy-supabase-r4 <N|final> [--rojo] '<cmd>'` (corre en la raíz del worktree).
  `verificacion.txt` es de solo anexar y solo lo escribe verificar.sh; si sale 65, parar y reportar.
- `git -C /home/cesar/ai-worktrees/hefesto-alertas-ntfy-supabase-integ` y `env -C`; nunca `cd`. Sin push, sin `gh`,
  sin `--no-verify`, sin `*_OMITIR`, sin atribución a IA. Nunca `git reset --hard`, `stash`, `rebase`, ni borrar
  ramas o worktrees.
- No se edita ningún archivo del kit salvo los dos de la Tarea 4 (`scripts/restore_files.py`, `tests/restore.bats`). Si una verificación falla por un defecto real del kit, no se
  arregla aquí: escribir `.superpowers/minimax/integ-alertas-ntfy-supabase-r4/bloqueo.md` con el comando y las últimas
  40 líneas de salida, y parar. Si un test resulta contradictorio, lo mismo.
- Si un escáner o gitleaks sale ≠ 0: no crear allowlists ni exclusiones; `bloqueo.md` con herramienta, regla y
  ruta:línea (nunca el valor) y parar. Si al final `git status --short` muestra algo fuera de `.superpowers/`, no
  commitearlo: listarlo en `bloqueo.md`.

## Orden de ejecución

**0 → 1 → 2 → 4 → 3 → final.** La Tarea 4 cambia `restore_files.py`, que el ensayo de la Tarea 3 recorre
(`restore.py:168-169` lo llama cuando hay `files.tar.gz`; `tests/ensayo-restauracion.sh:187-207`): el ensayo tiene que
correr sobre el HEAD final. Las etiquetas de evidencia (`3`, `4`) no cambian.

## Tarea 0 — Herramientas (antes de todo)

```bash
bash $V integ-alertas-ntfy-supabase-r4 0 'for c in bats node gitleaks red-team-fuzzer universal-pattern-detector docker shellcheck age-keygen openssl python3 /home/cesar/bin/carga-segura; do command -v "$c" >/dev/null || { echo "falta $c"; r=1; }; done; python3 -c "import sys; assert sys.version_info>=(3,11)" || r=1; python3 -c "import yaml" || { echo "falta PyYAML"; r=1; }; node -e "const [a,b]=process.versions.node.split(\".\").map(Number);process.exit(a>19||(a===19&&b>=6)||(a===18&&b>=15)?0:1)" || { echo "node sin --test-reporter"; r=1; }; test ! -e .env || { echo "hay .env en la raiz"; r=1; }; exit ${r:-0}'
```

Si sale ≠ 0: anotar en `bloqueo.md` qué falta y parar (no instalar nada global). Sin commit. El `.env` de la raíz
solo se comprueba con `test -e`: nunca se lee (lo leería `docker compose` en `compose.bats:33-38`). Medido el 10-dic:
node v22.23.4, PyYAML presente, sin `.env` en la raíz.

## Tarea 1 — Rama al día con develop

**Pasos**

1. `git -C <wt> fetch origin develop`.
2. `git -C <wt> merge --no-ff -m "Integra develop (n8n) para dejar la rama al dia antes de abrir la PR" origin/develop`. Debe ser un merge sin conflictos. Si hay conflicto:
   `git -C <wt> merge --abort`, escribir `bloqueo.md` y parar.

**Tests de aceptación** (regresión; no hay rojo: es integración):
- `git rev-list --count HEAD..origin/develop` es `0`.
- El `ci.yml` fusionado conserva los dos cambios: el paso `node --test` de develop y el shellcheck sobre `tests/*.sh`
  con `bash -n` de esta rama.
- La suite de `n8n/` que trae develop sigue verde en la rama, con el mismo comando que su CI (`origin/develop:.github/workflows/ci.yml:18`: `node --test n8n/test/workflows.test.mjs`) y al menos un test pasado.

**Verificación**

```bash
bash $V integ-alertas-ntfy-supabase-r4 1 'test "$(git rev-list --count HEAD..origin/develop)" -eq 0 || exit 1; out="$(node --test --test-reporter=tap n8n/test/workflows.test.mjs 2>&1)"; rc=$?; printf "%s\n" "$out"; { test $rc -eq 0 && printf "%s\n" "$out" | grep -qE "^# pass [1-9]"; } || exit 1; grep -qF "node --test n8n/test/workflows.test.mjs" .github/workflows/ci.yml && grep -qF "tests/helper.bash tests/*.sh" .github/workflows/ci.yml && grep -qF "for f in tests/*.sh; do bash -n" .github/workflows/ci.yml'
```

**Commit**: el propio merge, con el mensaje en español del paso 2. No hay otro commit.

## Tarea 2 — El arreglo de `88a872b` está probado: rojo contra `ceef66c`, verde hoy

**Pasos**: sin cambios de código; solo evidencia.

**Tests de aceptación** (ya existen en `tests/restore.bats`):
- «restore.py rechaza files.tar.gz alterado antes de escribir la base» y «restore.py rechaza files.tar.gz sin hash en
  el manifiesto antes de escribir la base»: **rojos** con el `scripts/` de `ceef66c` (antes del arreglo),
  **verdes** con el de HEAD.
- Regresión: el resto de `tests/*.bats`.

**Verificación** (en este orden):

```bash
bash $V integ-alertas-ntfy-supabase-r4 2 'bash -c "t=\$(mktemp -d); trap '"'"'rm -rf \$t'"'"' EXIT; git archive ceef66c | tar -x -C \$t && cp tests/restore.bats tests/helper.bash \$t/tests/ && { env -u DB_HOST -u DB_PASSWORD -u PUBLIC_URL -u COMPOSE_FILE -u COMPOSE_PROJECT_NAME -u COMPOSE_PROFILES HEFESTO_RESPALDO_AUDIT=\$t/audit.log /home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bats --tap \$t/tests/restore.bats > \$t/out.tap 2>&1; true; } && cat \$t/out.tap && grep -q \"^not ok .*files.tar.gz alterado\" \$t/out.tap && grep -q \"^not ok .*sin hash en el manifiesto\" \$t/out.tap && grep -q \"^ok .*restore_db reconstruye la tabla sintetica\" \$t/out.tap && grep -q \"^ok .*restore.py con --confirmar restaura\" \$t/out.tap && test \"\$(grep -cE \"^# \\(in test file .*restore\\.bats, line 1(45|47|55|57)\\)\" \$t/out.tap)\" -eq 2"'
bash $V integ-alertas-ntfy-supabase-r4 2 'env -u DB_HOST -u DB_PASSWORD -u PUBLIC_URL -u COMPOSE_FILE -u COMPOSE_PROJECT_NAME -u COMPOSE_PROFILES HEFESTO_RESPALDO_AUDIT=/home/cesar/ai-worktrees/hefesto-alertas-ntfy-supabase-integ/.superpowers/minimax/integ-alertas-ntfy-supabase-r4/audit-bats.log /home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bats tests/'
bash $V integ-alertas-ntfy-supabase-r4 2 'shellcheck -S warning scripts/*.sh ops/*.sh tests/helper.bash tests/*.sh && for f in tests/*.sh; do bash -n "$f" || exit 1; done && bash scripts/coolify-check.sh'
bash $V integ-alertas-ntfy-supabase-r4 2 'docker compose --env-file .env.example -f compose.yaml config -q && docker compose --env-file .env.example -f deploy/compose.yaml config -q'
```

Esperado: los cuatro `exit=0` (el tercero reproduce `ci.yml:23-24` y `:32`). El primero sale 0 solo si los dos tests fallan contra `ceef66c` **y** los dos tests de
control pasan (el entorno Docker funcionó, así que el rojo no es un fallo de entorno). El reporte del constructor
copia las líneas de diagnóstico de bats (`# (in test file … line N)`) de los dos rojos y dice qué aserción falló.
Alcance honesto del rojo: en `ceef66c` el preflight del volumen (`volumen_adjuntos_vacio`) puede cortar antes que el
hash y el rojo caer en `restore.bats:145`/`:155` (el mensaje no nombra `files.tar.gz`) en vez de `:147`/`:157` (la
base quedó escrita). Si es así, el rojo prueba que hoy el hash se valida **antes que cualquier otra validación y
antes de escribir**, y la propiedad «no se escribe la base» la prueba en verde la aserción `psql … count(*) = 0` de
HEAD; el reporte lo dice tal cual. El segundo, toda la suite en verde con HEAD.

**Commit**: ninguno.

## Tarea 3 — Evidencia nueva del ensayo de restauración

**Verificación** (en este orden; el segundo comando se corre inmediatamente después del ensayo, que es el bloque que lee):

```bash
bash $V integ-alertas-ntfy-supabase-r4 3 'env HEFESTO_RESPALDO_AUDIT=/home/cesar/ai-worktrees/hefesto-alertas-ntfy-supabase-integ/.superpowers/minimax/integ-alertas-ntfy-supabase-r4/audit-ensayo.log /home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bash tests/ensayo-restauracion.sh'
bash $V integ-alertas-ntfy-supabase-r4 3 'F=.superpowers/minimax/integ-alertas-ntfy-supabase-r4/verificacion.txt; b="$(awk "/^### VERIFICAR inicio tarea=3 rojo=0 cmd=env HEFESTO_RESPALDO_AUDIT=\\/home\\/cesar\\/ai-worktrees\\/hefesto-alertas-ntfy-supabase-integ\\/\\.superpowers\\/minimax\\/integ-alertas-ntfy-supabase-r4\\/audit-ensayo\\.log \\/home\\/cesar\\/bin\\/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bash tests\\/ensayo-restauracion\\.sh\$/{b=\"\";on=1} on{b=b \"\\n\" \$0} on&&/^### VERIFICAR fin tarea=3 /{u=b;on=0} END{print u}" "$F")"; printf "%s\n" "$b" | grep -q "^### VERIFICAR fin tarea=3 .*exit=0$" || { echo "ultimo ensayo sin exit=0"; exit 1; }; for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 "restored_files=1 (files)"; do printf "%s\n" "$b" | grep -qxF "$l" || { echo "falta $l"; exit 1; }; done; printf "%s\n" "$b" | grep -q "ENSAYO OK" || { echo "falta ENSAYO OK"; exit 1; }; echo "rutas_home=$(printf "%s\n" "$b" | grep -v "^### VERIFICAR" | grep -c /home/)"' 
bash $V integ-alertas-ntfy-supabase-r4 3 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'
```

Esperado: los tres `exit=0`. No reintentar el ensayo más de una vez; si falla dos veces, `bloqueo.md`. La salida del
ensayo no debería contener la ruta `/home/` del host (la regla de `VALIDACION.txt`): el segundo comando imprime
`rutas_home=N` sobre el último bloque sin las cabeceras; si N ≥ 1 se anota en el reporte (no bloquea ni se corrige
aquí). `VALIDACION.txt` y `catalogo.yaml` conservan la fecha 2026-12-06: no se editan.

**Commit**: ninguno.

## Tarea 4 — `restore_files.py` exige el hash de `files.tar.gz` (la mitad abierta de `revision-3.md`)

**Pasos**
1. Añadir a `tests/restore.bats`, justo después del test «restore.py rechaza files.tar.gz sin hash en el manifiesto
   antes de escribir la base», exactamente:

```bash
@test "restore_files.py rechaza files.tar.gz sin hash en el manifiesto" {
  printf 'x' > "$RUN_DIR/files.tar.gz"
  mkdir -p "$TMP_ENV/bin"
  printf '#!/bin/sh\nexit 99\n' > "$TMP_ENV/bin/docker"
  chmod +x "$TMP_ENV/bin/docker"
  run env PATH="$TMP_ENV/bin:$PATH" python3 "$REPO_ROOT/scripts/restore_files.py" "$RUN_DIR"
  [ "$status" -ne 0 ]
  [ "$status" -ne 99 ]
  [[ "$output" == *"sin sha256 en el manifiesto"* ]]
}
```

   (el `RUN_DIR` del `setup` viene de `backup.py --directo`, sin `files.tar.gz` ni su hash; el `docker` falso que sale
   99 prueba que no se llegó a escribir en el volumen. La aserción del mensaje evita un falso rojo: hoy el script
   sigue y falla en `tarfile` con otra traza.)
2. Rojo, registrado **sin** `--rojo`: el comando sale 0 solo si el test nuevo falla en la aserción del mensaje (no en
   el `setup`, que levanta Postgres con Docker y puede fallar por entorno), como el primer comando de la Tarea 2:
   `bash $V integ-alertas-ntfy-supabase-r4 4 'o=$(mktemp); env -u DB_HOST -u DB_PASSWORD -u PUBLIC_URL -u COMPOSE_FILE -u COMPOSE_PROJECT_NAME -u COMPOSE_PROFILES HEFESTO_RESPALDO_AUDIT=/home/cesar/ai-worktrees/hefesto-alertas-ntfy-supabase-integ/.superpowers/minimax/integ-alertas-ntfy-supabase-r4/audit-t4.log /home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bats --tap --filter "restore_files.py rechaza files.tar.gz sin hash" tests/restore.bats > "$o" 2>&1; cat "$o"; grep -q "^not ok .*restore_files.py rechaza" "$o" && grep -qF "sin sha256 en el manifiesto\"* ]]" "$o" && ! grep -q "from function .setup" "$o"; r=$?; rm -f "$o"; exit $r'`
   El reporte copia la línea `# (in test file … line N)`. Si sale ≠ 0, `bloqueo.md` y PARA.
3. En `scripts/restore_files.py:58-59` cambiar
   `    if esperado and real != esperado:` + `        raise SystemExit('Hash incorrecto')` por exactamente
   `    if not esperado or real != esperado:` + `        raise SystemExit('files.tar.gz sin sha256 en el manifiesto o incorrecto; no se escribio nada')`.
4. Verde: `bash $V integ-alertas-ntfy-supabase-r4 4 'env -u DB_HOST -u DB_PASSWORD -u PUBLIC_URL -u COMPOSE_FILE -u COMPOSE_PROJECT_NAME -u COMPOSE_PROFILES HEFESTO_RESPALDO_AUDIT=/home/cesar/ai-worktrees/hefesto-alertas-ntfy-supabase-integ/.superpowers/minimax/integ-alertas-ntfy-supabase-r4/audit-t4.log /home/cesar/bin/carga-segura ensayo-hefesto-alertas-ntfy-supabase -- bats --filter "restore_files.py rechaza files.tar.gz sin hash" tests/restore.bats'`, y después la suite completa con el comando literal de la Tarea 2
   (`… bats tests/`) registrado con `4`, y `bash $V integ-alertas-ntfy-supabase-r4 4 'python3 -m py_compile scripts/restore_files.py'`.

**Tests de aceptación**: el test nuevo (rojo hoy, verde tras el cambio) y toda la suite `tests/*.bats` en verde.

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-alertas-ntfy-supabase-integ -c core.fsmonitor=false commit -m "restore_files exige el sha256 de files.tar.gz: sin hash en el manifiesto ya no restaura (mitad abierta de la revision 3)" --only -- scripts/restore_files.py tests/restore.bats`

## Tarea final — Secretos y escáneres

Cada uno por separado:

```bash
bash $V integ-alertas-ntfy-supabase-r4 final 'gitleaks detect --source . --no-banner --redact'
bash $V integ-alertas-ntfy-supabase-r4 final 'red-team-fuzzer .'
bash $V integ-alertas-ntfy-supabase-r4 final 'universal-pattern-detector --with-semgrep .'
```

Todos `exit=0` (las herramientas ya se comprobaron en la Tarea 0).

## Respuesta a la crítica (ronda 1, Opus)

Se aceptan las 8: (1) `## Docker permitido` cubre los `bats` de la Tarea 2 y van bajo carga-segura; (2) el rojo exige
dos tests de control en verde y el reporte dice qué aserción falló, con el alcance honesto del rojo escrito; (3) el
comando de `n8n` es el de la CI de develop y exige `# pass N>0`; (4) la comprobación del ensayo mira solo el último
bloque, exige `exit=0` y `ENSAYO OK`; (5) `rutas_home=N` medible y no bloqueante; (6) Tarea 0 de herramientas antes
de todo, con Python ≥ 3.11 y carga-segura; (7) se validan los dos compose; (8) cita corregida a `restore.py:152-157`.

## Respuesta a la crítica (ronda 2, Opus)

Se aceptan las 5: (1) los dos compose con `--env-file .env.example`, igual que la CI; (2) el comprobador del ensayo
se ancla al comando exacto del ensayo y toma solo su `fin`, y se corre justo después; (3) `## Docker permitido` cubre
`ntfy_pg_*_$$` y los `postgres:17-alpine --rm` de los scripts; (4) `node --test --test-reporter=tap` con el código de
salida real y sin tubería cortada; (5) el diagnóstico dice qué prueba el rojo y qué prueba el verde, el rojo exige
que los dos fallos caigan en `restore.bats:145/147/155/157` (no en `setup`) y corre sin `DB_HOST`/`DB_PASSWORD`/`PUBLIC_URL`.

## Respuesta a la crítica (ronda 3, Opus)

Se aceptan las 5, verificadas en el código: (1) `restore.py:40-48` anexa a `~/.local/state/hefesto-respaldo/audit.log`
sin `HEFESTO_RESPALDO_AUDIT`, y el ensayo solo la fija para `backup.py` (`ensayo-restauracion.sh:187`): el rojo usa
`$t/audit.log`, la suite y el ensayo escriben en `.superpowers/minimax/integ-alertas-ntfy-supabase-r4/` (ignorado por
`.git/info/exclude:7`), y el `awk` del comprobador se ancla al comando nuevo; (2) Tarea 0 exige que no haya `.env` en la
raíz (sin leerlo) y la suite corre con `env -u` como el rojo; (3) PyYAML y Node ≥ 18.15 en la Tarea 0; (4) `## Docker
permitido` cubre `tests/backup.bats:63-64`; (5) `-u COMPOSE_FILE -u COMPOSE_PROJECT_NAME -u COMPOSE_PROFILES` en el rojo
y en la suite.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus (`consultas.log`: tres del carril anterior y dos de este lote). Las objeciones de las
rondas 4 y 5 quedaron resueltas en el plan; se sella con `ARQ_CRITICA_PLAN=0` por el tope de rondas. El revisor
comprueba:
1. **Seguridad/integridad, resuelta con código:** Tarea 4 cierra la mitad abierta de `revision-3.md`
   (`restore_files.py` exige el hash), con rojo por mensaje y `docker` falso que prueba que no se escribe nada.
2. El diagnóstico ya no dice que develop no toca la rama; la Tarea 1 comprueba con tres `grep` que el `ci.yml`
   fusionado conserva los dos cambios.
3. La Tarea 2 reproduce el shellcheck, `bash -n` y `coolify-check.sh` del CI.
4. Mensaje del merge en español.
5. Ronda 5: el código de salida de la Tarea 1 incluye `node --test` y `# pass N`; orden 0→1→2→4→3 para que el ensayo
   corra sobre el HEAD final; `## Docker permitido` cubre los `bats` de la Tarea 4; el rojo de la Tarea 4 exige el
   fallo en la aserción del mensaje y no en el `setup`.
Zona sensible: la PR queda abierta sin merge hasta la revisión de otra casa.

## Respuesta a la crítica (ronda 4, Opus)

Se aceptan las 4: (1) Tarea 4 nueva cierra `restore_files.py:58` con TDD (medido: `backup.py` siempre escribe el
hash de `files.tar.gz` cuando lo genera); (2) diagnóstico corregido y tres `grep` sobre el `ci.yml` fusionado;
(3) la Tarea 2 reproduce shellcheck, `bash -n` y `coolify-check.sh` (medido hoy en HEAD: exit 0 el shellcheck y `bash -n`);
(4) mensaje del merge en español.

## Fuera de alcance

- Cualquier cambio a `scripts/` (salvo `scripts/restore_files.py:58-59`, Tarea 4), `compose.yaml`, `deploy/`, `catalogo.yaml`, `VALIDACION.txt`, `.github/` o `n8n/`.
- Portar a esta rama lo de la rama hermana `…-minimax-grupoa` (puerto libre del Postgres efímero, `docs/CONTRATO.md`).
- Push, PR y merge (los hace el arquitecto; zona sensible: la PR queda abierta sin merge).

PLAN_LISTO
