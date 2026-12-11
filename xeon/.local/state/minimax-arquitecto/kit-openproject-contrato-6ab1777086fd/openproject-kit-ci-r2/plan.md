# Plan openproject-kit-ci-r2 — gitleaks de la PR #3 en verde

Repo: `/home/cesar/ai-worktrees/kit-openproject-contrato`, rama `feature/minimax-kit-contrato-ensayo`
(HEAD `db5f5cd`), PR Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase#3 a `develop`.
Variables: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (expórtala antes de correr nada);
slug `openproject-kit-ci-r2`. `verificar.sh` ya corre en la raíz del worktree; el resto de comandos lleva
`git -C`/`env -C /home/cesar/ai-worktrees/kit-openproject-contrato` explícito.
Zona sensible (configuración del escáner de secretos): **no se fusiona**.

Continúa `openproject-kit-ci` (sellado, intocable). Su Tarea 1 está hecha (`db5f5cd`, shellcheck verde en
GitHub), y su revisión 1 la rechazó solo porque `ci-github.sh` salió 1 por un paso que antes no llegaba a correr.

## Diagnóstico

- Run 48632508067 (commit `db5f5cd`): «Sintaxis de los scripts» y «Suite bats» pasan; falla
  «Buscar secretos en el historico» (`.github/workflows/ci.yml:45-46`, `gitleaks detect --source . --no-banner --redact`,
  gitleaks **8.18.4** fijado en `ci.yml:22-26`) con `leaks found: 10`. El job `trivy` queda `skipped` por `needs`.
  Hasta ahora el paso no corría porque el job moría antes en shellcheck.
- Los 10 hallazgos son `generic-api-key` sobre valores de prueba (`PGPASSWORD`/`DB_PASSWORD` =
  `0123456789abcdef…` ×4, `DB_ADMIN_PASSWORD` = `fedcba9876543210…` ×4) en tests, en commits que solo están en
  esta rama (`git branch -r --contains` → solo `origin/feature/minimax-kit-contrato-ensayo`):

  ```
  04cf4a319e7656a5dc33bbc0b34746cfaff2926a:tests/tls_destino.bats:generic-api-key:304
  257e9e6428c6e4bacc40943b07c1f6aaebdd63b9:tests/tls_destino.bats:generic-api-key:160
  257e9e6428c6e4bacc40943b07c1f6aaebdd63b9:tests/tls_destino.bats:generic-api-key:172
  4062ed24a553857dd48ff7359d62b6ceeadbd6bb:tests/deploy.bats:generic-api-key:36
  4062ed24a553857dd48ff7359d62b6ceeadbd6bb:tests/deploy.bats:generic-api-key:37
  524b449ce5e2b6ffb7b145eb39ffaefef1e1a065:tests/tls_destino.bats:generic-api-key:136
  524b449ce5e2b6ffb7b145eb39ffaefef1e1a065:tests/tls_destino.bats:generic-api-key:152
  6f7ce112efcc8cfa2f17afe9a533b37db980a983:tests/preflight_runtime.bats:generic-api-key:29
  d4531fed3ea265b320c26c7707d4f235e3970463:tests/tls_destino.bats:generic-api-key:228
  d4531fed3ea265b320c26c7707d4f235e3970463:tests/tls_destino.bats:generic-api-key:240
  ```

  (Huellas `commit:archivo:regla:línea` sacadas del informe JSON de gitleaks; el arquitecto comprobó a mano que
  cada línea lleva uno de esos dos valores de prueba.)
- Al ser un escaneo del HISTÓRICO, cambiar los valores en el árbol no quita los hallazgos: los commits viejos
  siguen ahí. Reescribir la historia está prohibido (force-push).
- Elección: `.gitleaksignore` en la raíz con esas 10 huellas exactas. Es la exención más estrecha posible: perdona
  esos 10 hallazgos y nada más; un valor de prueba nuevo en otro commit/línea, o un secreto real en cualquier
  parte, se sigue detectando. NO se amplía la allowlist de `.gitleaks.toml` (su comentario `:6-10` exige que la
  exención sea por valor y estrecha; una regex sobre los valores de prueba la ensancharía a todo el repo).
- El comentario del archivo no lleva `=valor` (la regla `generic-api-key` lo cazaría en el commit nuevo).
  Comprobado en el clon COMMITEANDO el archivo: 0 hallazgos con el alcance `--full-history HEAD`.
- Comprobado por el arquitecto en un clon descartable con el binario oficial 8.18.4
  (`/home/cesar/.cache/hefesto-ci/gitleaks-8.18.4/gitleaks`): sin el archivo sale 1 con `leaks found: 10`; con las 10
  huellas sale 0; con una línea de comentario `#` delante sigue saliendo 0; quitando una huella vuelve a salir 1
  con `leaks found: 1`. gitleaks lee `.gitleaksignore` del directorio `--source`.

- **Alcance del escaneo local:** gitleaks 8.18.4 recorre por defecto `git log --all`, que en un worktree incluye
  ramas y `refs/stash` de otras sesiones. En local se acota con `--log-opts="--full-history HEAD"` (solo lo
  alcanzable desde esta rama; comprobado: 10 hallazgos). El veredicto con el alcance de la CI (clon de la PR) lo da
  `ci-github.sh` en la verificación final.

## Patrones de diseño (Refactoring Guru)

No. Es un archivo de configuración de exenciones. Ningún patrón aplica.

## Tarea 1: Exención por huella de los valores de prueba en gitleaks

**Archivos:** `.gitleaksignore` (nuevo).

### 1a. Rojo

```bash
bash $S/verificar.sh openproject-kit-ci-r2 1 --rojo 'G=/home/cesar/.cache/hefesto-ci/gitleaks-8.18.4/gitleaks; test -x "$G" || exit 0; out="$("$G" detect --source . --no-banner --redact --log-opts="--full-history HEAD" 2>&1)"; rc=$?; printf "%s\n" "$out"; if [ "$rc" -eq 1 ] && printf "%s" "$out" | grep -q "leaks found: 10"; then exit 1; fi; exit 0'
```

Debe salir 1: solo pasa como rojo si gitleaks sale exactamente 1 con `leaks found: 10` (un binario ausente o
un conteo distinto salen 0 y NO cuentan como rojo; en ese caso parar y reportar).

### 1b. Archivo

Crear `/home/cesar/ai-worktrees/kit-openproject-contrato/.gitleaksignore` con EXACTAMENTE este contenido:

```
# Huellas de gitleaks (commit:archivo:regla:linea) de valores de PRUEBA en los tests:
# Contrasenas de prueba hexadecimales fijas en los tests (PGPASSWORD, DB_PASSWORD, DB_ADMIN_PASSWORD).
# No son secretos. El escaneo es del historico, asi que cambiar el valor no los quita.
# Se exime cada hallazgo concreto, no un patron: un valor nuevo o un secreto real
# en cualquier otro commit o linea se sigue detectando.
04cf4a319e7656a5dc33bbc0b34746cfaff2926a:tests/tls_destino.bats:generic-api-key:304
257e9e6428c6e4bacc40943b07c1f6aaebdd63b9:tests/tls_destino.bats:generic-api-key:160
257e9e6428c6e4bacc40943b07c1f6aaebdd63b9:tests/tls_destino.bats:generic-api-key:172
4062ed24a553857dd48ff7359d62b6ceeadbd6bb:tests/deploy.bats:generic-api-key:36
4062ed24a553857dd48ff7359d62b6ceeadbd6bb:tests/deploy.bats:generic-api-key:37
524b449ce5e2b6ffb7b145eb39ffaefef1e1a065:tests/tls_destino.bats:generic-api-key:136
524b449ce5e2b6ffb7b145eb39ffaefef1e1a065:tests/tls_destino.bats:generic-api-key:152
6f7ce112efcc8cfa2f17afe9a533b37db980a983:tests/preflight_runtime.bats:generic-api-key:29
d4531fed3ea265b320c26c7707d4f235e3970463:tests/tls_destino.bats:generic-api-key:228
d4531fed3ea265b320c26c7707d4f235e3970463:tests/tls_destino.bats:generic-api-key:240
```

No tocar `.gitleaks.toml`, ni los tests, ni el workflow.

### 1c. Verde

```bash
bash $S/verificar.sh openproject-kit-ci-r2 1 '/home/cesar/.cache/hefesto-ci/gitleaks-8.18.4/gitleaks detect --source . --no-banner --redact --log-opts="--full-history HEAD" && diff <(grep -v "^#" .gitleaksignore) <(printf "%s\n" 04cf4a319e7656a5dc33bbc0b34746cfaff2926a:tests/tls_destino.bats:generic-api-key:304 257e9e6428c6e4bacc40943b07c1f6aaebdd63b9:tests/tls_destino.bats:generic-api-key:160 257e9e6428c6e4bacc40943b07c1f6aaebdd63b9:tests/tls_destino.bats:generic-api-key:172 4062ed24a553857dd48ff7359d62b6ceeadbd6bb:tests/deploy.bats:generic-api-key:36 4062ed24a553857dd48ff7359d62b6ceeadbd6bb:tests/deploy.bats:generic-api-key:37 524b449ce5e2b6ffb7b145eb39ffaefef1e1a065:tests/tls_destino.bats:generic-api-key:136 524b449ce5e2b6ffb7b145eb39ffaefef1e1a065:tests/tls_destino.bats:generic-api-key:152 6f7ce112efcc8cfa2f17afe9a533b37db980a983:tests/preflight_runtime.bats:generic-api-key:29 d4531fed3ea265b320c26c7707d4f235e3970463:tests/tls_destino.bats:generic-api-key:228 d4531fed3ea265b320c26c7707d4f235e3970463:tests/tls_destino.bats:generic-api-key:240)'
```

Debe salir 0: sin hallazgos con 8.18.4 y las líneas no comentadas de `.gitleaksignore` son EXACTAMENTE las 10
huellas, en ese orden (sin líneas vacías ni extra).

### 1d. Commit y push

```bash
git -C /home/cesar/ai-worktrees/kit-openproject-contrato add -- .gitleaksignore
git -C /home/cesar/ai-worktrees/kit-openproject-contrato commit --only -m "gitleaks exime por huella los diez valores de prueba del historico: el paso no corria porque shellcheck cortaba el job antes" -- .gitleaksignore
bash $S/verificar.sh openproject-kit-ci-r2 1 '/home/cesar/.cache/hefesto-ci/gitleaks-8.18.4/gitleaks detect --source . --no-banner --redact --log-opts="--full-history HEAD"'
git -C /home/cesar/ai-worktrees/kit-openproject-contrato push origin feature/minimax-kit-contrato-ensayo
```

El `verificar.sh` entre commit y push escanea el estado YA commiteado: debe salir 0; si sale ≠ 0, NO hacer push,
no hacer `--amend` y reportar. Un bloqueo de un hook local por `generic-api-key` en `.gitleaksignore` indicaría
que el comentario lleva un `=valor` (el contenido del plan no lo lleva).
No agregar ni commitear nada de `.superpowers/`. Tras el commit,
`git -C /home/cesar/ai-worktrees/kit-openproject-contrato status --porcelain` debe mostrar como mucho entradas bajo `.superpowers/`.
El `add` es solo de esa ruta (el archivo es nuevo y `commit --only` no toma rutas sin rastrear).

Push normal. Si el push sale ≠ 0, parar y reportar; prohibido `pull`, `rebase`, `merge`, `--force`,
`--force-with-lease`. Si un hook (gitleaks local u otro) bloquea el commit, parar y reportar la salida exacta.

## Verificación final

Desde la raíz del worktree, tras el push:

```bash
bash $S/verificar.sh openproject-kit-ci-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh openproject-kit-ci-r2 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh openproject-kit-ci-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase --sha "$(git -C /home/cesar/ai-worktrees/kit-openproject-contrato rev-parse HEAD)"'
bash $S/verificar.sh openproject-kit-ci-r2 final 'R=Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase; H="$(git -C /home/cesar/ai-worktrees/kit-openproject-contrato rev-parse HEAD)"; ids="$(gh run list -R "$R" --commit "$H" --workflow CI --json databaseId --jq ".[].databaseId")"; [ "$(printf "%s\n" "$ids" | grep -c .)" -ge 2 ] || exit 1; for id in $ids; do timeout 3600 sh -c "until [ \"\$(gh run view $id -R $R --json status --jq .status)\" = completed ]; do sleep 30; done" || exit 1; done; for id in $ids; do c="$(gh run view "$id" -R "$R" --json jobs --jq "[.jobs[] | select(.name==\"Compose, sintaxis, pruebas y secretos\") | .steps[] | select(.name==\"Buscar secretos en el historico\") | .conclusion] | .[0]")"; echo "$id $c"; [ "$c" = success ] || exit 1; done'
```

Aceptación de la Tarea 1 (es el cuarto comando, registrado en `verificacion.txt`; se cita su salida 0): en TODOS los runs del commit empujado (push y pull_request), obtenidos con
`gh run list -R Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase --commit "$(git -C /home/cesar/ai-worktrees/kit-openproject-contrato rev-parse HEAD)" --json databaseId,event,conclusion`, el paso «Buscar secretos en el historico» del job
«Compose, sintaxis, pruebas y secretos» sale `success` (`gh run view <run> -R Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase --json jobs`).
Lo esperado es que las tres salgan 0. Si `ci-github.sh` sale 1 por un paso distinto de «Buscar secretos en el
historico» (p. ej. el job `trivy`, que nunca ha corrido en esta rama), la tarea queda «entregada con bloqueo
externo» SOLO si el cuarto comando sale 0 y
`gh run view <id> -R Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase --json jobs --jq '.jobs[] | select(.conclusion=="failure") | {name, steps: [.steps[] | select(.conclusion=="failure") | .name]}'`
no incluye «Buscar secretos en el historico». En ese caso, guardar `gh run view <run> -R Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase --log-failed`
en `.superpowers/minimax/openproject-kit-ci-r2/bloqueo.md`, junto con la salida de ese `--jq`, reportarlo y NO corregir nada fuera de `.gitleaksignore`.
La CI escanea con `--all` todas las ramas remotas (`fetch-depth: 0`): si el paso de gitleaks falla con huellas
cuyo commit NO está en `git -C /home/cesar/ai-worktrees/kit-openproject-contrato rev-list HEAD`, es bloqueo
externo (otra rama); esas huellas NO se eximen en este plan. Si sale 2, 3, 4, 64 o 124, reportar y parar.

## Fuera de alcance

- **Nota para quien fusione (también va al informe y al aviso a César):** la PR #3 debe fusionarse con *merge
  commit* (gitflow `--merge`, no squash ni rebase). Las huellas llevan el SHA de cada commit; con squash o rebase
  dejan de coincidir y gitleaks falla en la rama destino. Si se fusionara por squash, habría que regenerar las
  huellas sobre el commit fusionado en otro plan.

- Fusionar la PR #3 (zona sensible: la fusión la decide César).
- `aquasecurity/trivy-action@v0.36.0` (`ci.yml:55`) está fijado por etiqueta, no por SHA, y este push lo ejecuta
  por primera vez en la rama. Fijarlo por SHA va en otro plan, antes de fusionar (se avisa a César).
- Reescribir historia, cambiar los valores de prueba en los tests, ampliar `.gitleaks.toml`, tocar el workflow.
- Cualquier hallazgo de `trivy` (si aparece, se reporta para otro plan).
- Docker (no hay `## Docker permitido`).
- Editar `verificacion.txt`, `plan.md` o los artefactos de `openproject-kit` y `openproject-kit-ci`.

PLAN_LISTO
