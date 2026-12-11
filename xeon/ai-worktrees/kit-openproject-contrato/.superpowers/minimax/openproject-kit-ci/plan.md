# Plan openproject-kit-ci — la CI de la PR #3 vuelve a verde

Repo: `/home/cesar/ai-worktrees/kit-openproject-contrato`, rama `feature/minimax-kit-contrato-ensayo`
(HEAD `332a3c5`), PR Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase#3 a `develop`.
Variables: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (expórtala antes de correr nada); slug `openproject-kit-ci`; todo se corre desde la raíz del worktree con `env -C`.

Zona sensible (puerta TLS del preflight): **no se fusiona**.

## Diagnóstico

- El job «Compose, sintaxis, pruebas y secretos» (run 48630453915) falla en el paso «Sintaxis de los scripts»
  (`.github/workflows/ci.yml:36-40`) con `exit code 123` de `xargs`. `gh run view --log-failed` muestra un único
  hallazgo:

  ```
  In scripts/preflight.sh line 101:
    [ "$CA_SANEADA" -nt "$REFERENCIA" ] || {
                    ^-^ SC3013 (warning): In POSIX sh, -nt is undefined.
  ```

- `scripts/preflight.sh:1` es `#!/bin/sh` y corre en `postgres:17-bookworm` con `/bin/sh` (`compose.yaml:45-50`).
  `-nt` no es POSIX (dash lo acepta, pero el contrato del script es `sh`).
- **Versión de shellcheck:** el runner `ubuntu-24.04` instala shellcheck **0.9.0** (apt). La 0.11.0 local NO
  reporta SC3013 sobre ese código (sale 0), así que el rojo se reproduce con el binario 0.9.0 oficial, ya
  descargado en `/home/cesar/.cache/hefesto-ci/shellcheck-v0.9.0/shellcheck`. Con él, el comando literal del
  workflow sale 123 y SC3013 en `preflight.sh:101` es el ÚNICO hallazgo (comprobado por el arquitecto).
- Semántica actual de `scripts/preflight.sh:100-105`: dentro de `if [ -f "$CA_SANEADA" ]`, la CA vale solo si
  su mtime es ESTRICTAMENTE posterior al de `$REFERENCIA` (creado con `mktemp` + `touch` en `:93-95`, antes de
  llamar al guard). `find A -newer B` compara igual (mtime estrictamente mayor, con nanosegundos).
- Cobertura actual (`tests/preflight_runtime.bats:197-243`): «más nuevo» lo cubre «el cliente usa la CA saneada
  que escribio el guard» y «ausente» lo cubre «un guard que no reescribe la CA saneada no vale». Ningún test
  ejerce la rama «existe pero NO es más nueva» (el `|| { … exit 1; }` de `:101-104`): con `-nt` cambiado por
  cualquier cosa que siempre dé verdadero, la suite seguiría verde. Esta tarea añade ese test.

## Patrones de diseño (Refactoring Guru)

No. Es un cambio de una condición de shell por su equivalente POSIX y un test. Ningún patrón aplica.

## Tarea 1: Comparación de mtime POSIX en el preflight

**Archivos:** `scripts/preflight.sh`, `tests/preflight_runtime.bats`.

### 1a. Test nuevo (rama «no más nueva»)

En `tests/preflight_runtime.bats`, dentro del guard de mentira de `preflight_con_guard_falso` (el heredoc
`GUARD`), justo DESPUÉS del bloque `if [ "${GUARD_ESCRIBE_CA:-1}" = "1" ]; then … fi`, añadir:

```sh
# GUARD_CA_VIEJA=1: la CA se escribe pero con un mtime del pasado, como si el
# guard hubiera dejado una CA que no es de esta ejecucion.
if [ "${GUARD_CA_VIEJA:-0}" = "1" ]; then
  touch -d '2000-01-01 00:00:00' "$TLS_DESTINO_CA_SANEADA"
fi
```

Y añadir este test inmediatamente después de `@test "una CA saneada de una ejecucion anterior no vale"`:

```bash
@test "una CA saneada que existe pero no es mas nueva que la referencia no vale" {
  # El guard escribe la CA pero con un mtime anterior a la marca de referencia:
  # el preflight tiene que rechazarla por la comparacion de mtime, no por su ausencia.
  local pre
  pre="$(preflight_con_guard_falso)"
  preparar_psql
  run env PATH="$BATS_TEST_TMPDIR/bin:$PATH" GUARD_CA_VIEJA=1 \
    TLS_DESTINO_CA_SANEADA="$BATS_TEST_TMPDIR/ca.pem" \
    $(entorno | tr '\n' ' ') \
    PGHOST=db.ejemplo.example.invalid TLS_DESTINO_SERVICIOS=otro \
    sh "$pre"
  [ "$status" -ne 0 ]
  [[ "$output" == *"la CA saneada no es de esta ejecucion"* ]]
  [[ "$output" != *"Preflight OK"* ]]
}
```

Los tres sentidos quedan cubiertos por tests que llaman al preflight real:
- más nueva → «el cliente usa la CA saneada que escribio el guard» (status 0, `PGSSLROOTCERT` = CA saneada);
- no más nueva → el test nuevo (status ≠ 0 con el mensaje de `:102`);
- ausente → «un guard que no reescribe la CA saneada no vale» (status ≠ 0).

### 1a-bis. El test nuevo detecta la regresión (mutación, antes del arreglo)

Con `scripts/preflight.sh` todavía SIN cambiar (con `-nt`):

1. Sustituir temporalmente la línea 101 `  [ "$CA_SANEADA" -nt "$REFERENCIA" ] || {` por `  [ -f "$CA_SANEADA" ] || {`.
2. `bash $S/verificar.sh openproject-kit-ci 1 --rojo 'bats -f "no es mas nueva" tests/preflight_runtime.bats'`
   — debe salir ≠ 0 y la salida debe nombrar como fallido el test
   «una CA saneada que existe pero no es mas nueva que la referencia no vale».
3. Restaurar: `git -C /home/cesar/ai-worktrees/kit-openproject-contrato checkout -- scripts/preflight.sh`.
4. Comprobar: `git -C /home/cesar/ai-worktrees/kit-openproject-contrato diff --quiet -- scripts/preflight.sh` sale 0. Si no, parar.

### 1a-ter. El test nuevo pasa con el código sin mutar

`bash $S/verificar.sh openproject-kit-ci 1 'bats -f "no es mas nueva" tests/preflight_runtime.bats'`
— debe salir 0 con `-nt` todavía en su sitio. Si sale ≠ 0, parar y reportar: el test está mal, no el preflight.

### 1b. Rojo

```bash
bash $S/verificar.sh openproject-kit-ci 1 --rojo 'find scripts -name "*.sh" -print0 | PATH=/home/cesar/.cache/hefesto-ci/shellcheck-v0.9.0:$PATH xargs -0 -r shellcheck -S warning -x'
```

Debe salir ≠ 0 (123) con SC3013 en `scripts/preflight.sh:101`. (Es el comando literal del workflow,
`.github/workflows/ci.yml:39`, con el shellcheck de la versión del runner delante en el `PATH`.)

### 1c. Arreglo mínimo

En `scripts/preflight.sh:101`, sustitución literal:

- texto actual: `  [ "$CA_SANEADA" -nt "$REFERENCIA" ] || {`
- texto nuevo:  `  [ -n "$(find -H "$CA_SANEADA" -prune -newer "$REFERENCIA" 2>/dev/null)" ] || {`

Y encima de esa línea (dentro del `if`, misma sangría), un comentario de una línea:
`  # find -H -newer: lo mismo que -nt (sigue el enlace, mtime estrictamente posterior) pero POSIX.`

Notas para el constructor (no cambiar):
- `-H` (POSIX) sigue el symlink de la línea de órdenes, igual que `test -nt` y que `[ -f ]` de `:100`.
- `-prune` evita recorrer si la ruta fuera un directorio; `2>/dev/null` + `-n` hace que una referencia ausente
  o un error de `find` den FALSO (cierra en rojo). En el contexto del script la CA existe (`if [ -f ]`) y la
  referencia siempre existe (`mktemp`+`touch` con `set -e`), así que el comportamiento observable es idéntico.
- `find` viene de `findutils`, paquete «Priority: required» de Debian bookworm, presente en
  `postgres:17-bookworm` (donde corre el preflight): no hay que instalar nada.
- Nada más cambia en `preflight.sh`.

### 1d. Verde

```bash
bash $S/verificar.sh openproject-kit-ci 1 'find scripts -name "*.sh" -print0 | PATH=/home/cesar/.cache/hefesto-ci/shellcheck-v0.9.0:$PATH xargs -0 -r shellcheck -S warning -x && find scripts -name "*.sh" -print0 | xargs -0 -r shellcheck -S warning -x && find scripts -name "*.sh" -print0 | xargs -0 -r -n1 bash -n && bats tests/backup_restore.bats tests/catalogo.bats tests/estado_coolify.bats tests/firma_permisos.bats tests/preflight_runtime.bats tests/restauracion_base.bats tests/tls_destino.bats'
```

Debe salir 0 (shellcheck 0.9.0 y el local, `bash -n`, y las siete suites bats que no usan Docker real, incluido
el test nuevo; `backup_restore` y `restauracion_base` usan el stub `tests/stubs/docker`). El arquitecto las corrió
sobre `332a3c5`: 124 tests en verde. Quedan fuera `tests/compose-paridad.bats` y `tests/deploy.bats`, que llaman
a `docker compose` real; la suite completa (`bats tests/`) la corre la CI de GitHub y queda cubierta por `ci-github.sh` en la verificación final.

### 1e. Commit

```bash
git -C /home/cesar/ai-worktrees/kit-openproject-contrato commit --only -m "El preflight compara la CA saneada con find -newer: -nt no es POSIX y la CI lo rechaza" -- scripts/preflight.sh tests/preflight_runtime.bats
```

Luego `git -C /home/cesar/ai-worktrees/kit-openproject-contrato push origin feature/minimax-kit-contrato-ensayo` (push normal, sin `--force`,
sin `--no-verify`) para que corra la CI de la PR.
Si el push sale ≠ 0 (no fast-forward u otro error), parar y reportar la salida. Prohibido `pull`, `rebase`,
`merge`, `--force` y `--force-with-lease`.

## Verificación final

Desde la raíz del worktree, tras el push:

```bash
bash $S/verificar.sh openproject-kit-ci final 'red-team-fuzzer .'
bash $S/verificar.sh openproject-kit-ci final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh openproject-kit-ci final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase'
```

Las tres deben salir 0.
Si `ci-github.sh` sale 1 por un paso distinto de «Sintaxis de los scripts» (bats de otro archivo, gitleaks,
trivy), guardar `gh run view <run> -R Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase --log-failed`,
reportarlo y NO corregir nada fuera de `scripts/preflight.sh` ni del test nuevo. Si sale 2, 3, 4 o 124, reportar y parar. Si un escáner sale 1 por un hallazgo PREVIO a este diff (no en `scripts/preflight.sh:100-105`
ni en el test nuevo), reportarlo con la salida exacta y no tocar nada fuera de alcance.

## Fuera de alcance

- Fusionar la PR #3 (zona sensible: la fusión la decide César).
- Cambiar el workflow `.github/workflows/ci.yml` (ni fijar versión de shellcheck ni bajar `-S warning`).
- Cualquier otro script, test o compose; refactorizar el preflight o extraer helpers.
- Docker (no hay `## Docker permitido`).
- Riesgo conocido, previo a este cambio y no objeto de este plan: el mtime de Linux se toma de un reloj de
  resolución gruesa; si el guard escribe la CA en el mismo tic que `touch "$REFERENCIA"`, la comparación da
  falso (igual con `-nt` que con `find -newer`). Como `rm -f "$CA_SANEADA"` (`:94`) ya garantiza que la CA es de
  esta ejecución, quitar la comparación de mtime queda para otra tarea.
- Editar `verificacion.txt`, `plan.md` o los artefactos de `openproject-kit`.

PLAN_LISTO
