# Plan: `asterisk-endurecido-r4`: endurecer `ci-imagen.bats` con criterios exactos

## Diagnóstico

- Worktree `~/ai-worktrees/asterisk-endurecido-r3`, rama `ci/asterisk-endurecido-r2`, base `51046229`. Las tareas de r3 (IP, workflow y hostname) ya están en los commits `8ce2cc14..51046229`. Este carril **no** las rehace.
- El carril r3 escaló tras 4 rondas de Codex, todas sobre la dureza de `infra/asterisk/tests/ci-imagen.bats`:
  1. criterios estructurales sin protección (permisos, job único, limpieza completa);
  2. nombre, `concurrency.group`, rama exclusiva y valores del entorno;
  3. pasos con comandos incompletos o buscados en todo el archivo, comentarios incluidos;
  4. `WF_OVERRIDE` y una evidencia `1..10` que no cubría la suite real.
  Esas rondas se revisaron contra un plan que reescribió el replan automático, no contra el sellado.
- Medí la suite actual (`51046229`) contra 18 mutaciones del workflow, aplicadas sobre una copia con `WF_OVERRIDE`. Estas **nueve siguen pasando** (huecos):
  - **m01:** `name:` cambiado y el correcto solo en un comentario. `ci-imagen.bats:69` usa `grep -qF` en todo el archivo.
  - **m02:** `timeout-minutes: 120` comentado. `:172`, literal en todo el archivo, comentarios incluidos.
  - **m03:** `cancel-in-progress: true` comentado (`:173`).
  - **m04:** `persist-credentials: false` comentado (`:174`). Hoy solo lo detecta `actionlint` porque el `with:` queda vacío. En el runner de GitHub no hay `actionlint`, `c10` hace `skip` y el hueco queda abierto.
  - **m05:** `python3-websocket` sacado del `apt-get install`. Sigue en el comentario de `asterisk-imagen.yml:38`, y `:175` lo encuentra ahí.
  - **m06:** `group:` cambiado y el correcto en un comentario (`:105`, `grep -qF`).
  - **m07:** `bats infra/asterisk/tests/ || true`. `:163` es un literal parcial.
  - **m08:** `docker build ... || true` (`:164`).
  - **m17:** `runs-on: windows-latest # runs-on: ubuntu-latest`. `:74` usa `grep -q` sin anclar.
- Las otras nueve (m09–m16, m18) ya fallan, y tienen que seguir fallando.
- El workflow `.github/workflows/asterisk-imagen.yml` está bien y **no se toca**.

## Patrones de diseño (Refactoring Guru)

**No**. Son aserciones de shell sobre un YAML: un patrón solo agregaría indirección.

## Reglas del constructor

- Constructor: sonnet headless (zona sensible, telefonía). **Sin Docker**: ninguna verificación lo necesita. Sin `carga-segura` ni `CARGA_MAX*`.
- Solo se tocan `infra/asterisk/tests/ci-imagen.bats` (modificar) e `infra/asterisk/tests/ci-imagen-mutaciones.bats` (crear). Nada más: ni el workflow, ni otro test, ni archivos fuera de `infra/asterisk/tests/`.
- `verificacion.txt` solo se anexa, y siempre mediante `verificar.sh`. Nunca se edita ni se trunca.
- Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, con los hooks del repo activos (son livianos y no usan Docker; nunca `core.hooksPath=/dev/null` ni `--no-verify`), en español, sin `Co-Authored-By` ni atribución a la IA. Sin push.
- `actionlint` está instalado en esta máquina (`~/.local/bin`), pero en el runner de GitHub no. Ninguna mutación puede depender de él: por eso cada corrida de mutaciones se repite con `PATH=/usr/bin:/bin`.
- No correr `claude-arquitecto.sh` (ni `revisar` ni `sellar`). No editar este plan.
- Si algo no se puede cumplir, escribir `bloqueo.md` en este directorio y detenerse.

## Tarea 1: Las mutaciones del workflow (rojo)

Crear `infra/asterisk/tests/ci-imagen-mutaciones.bats` **exactamente** con este contenido:

```bash
#!/usr/bin/env bats
# ci-imagen-mutaciones.bats: cada mutación del workflow tiene que romper ci-imagen.bats.
#
# ci-imagen.bats vigila el workflow solo-CI con aserciones estáticas. Acá se comprueba que esas
# aserciones detectan lo que dicen detectar: se copia el workflow, se le aplica una mutación
# concreta (el criterio escrito en un comentario, un `|| true`, un permiso de más) y la suite
# tiene que fallar contra la copia (WF_OVERRIDE). El workflow real no se toca nunca.

setup() {
  WF_REAL="$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml"
  SUITE="$BATS_TEST_DIRNAME/ci-imagen.bats"
  M="$BATS_TEST_TMPDIR/asterisk-imagen.yml"
  cp "$WF_REAL" "$M"
}

# Aplica la mutación y exige que haya cambiado algo (una expresión que no aplica no prueba nada).
_muta() {
  sed -i "$1" "$M"
  if cmp -s "$WF_REAL" "$M"; then
    echo "la mutación no cambió el workflow: $1" >&2
    return 1
  fi
}

# La suite tiene que fallar contra la copia mutada.
_rompe() {
  run env WF_OVERRIDE="$M" bats "$SUITE"
  [ "$status" -ne 0 ]
}

@test "m00: el workflow real, sin mutar, pasa la suite" {
  run env WF_OVERRIDE="$M" bats "$SUITE"
  [ "$status" -eq 0 ]
}

@test "m01: el nombre del workflow escrito solo en un comentario" {
  _muta '1s/.*/name: otra\n# name: Imagen Asterisk endurecida (solo CI)/'
  _rompe
}

@test "m02: timeout-minutes comentado" {
  _muta 's/^    timeout-minutes: 120$/    # timeout-minutes: 120/'
  _rompe
}

@test "m03: cancel-in-progress comentado" {
  _muta 's/^  cancel-in-progress: true$/  # cancel-in-progress: true/'
  _rompe
}

@test "m04: persist-credentials comentado" {
  _muta 's/^          persist-credentials: false$/          # persist-credentials: false/'
  _rompe
}

@test "m05: python3-websocket fuera de la instalación (queda solo en el comentario)" {
  _muta 's/install -y bats python3-websocket$/install -y bats/'
  _rompe
}

@test "m06: el grupo de concurrencia cambiado, el correcto en un comentario" {
  _muta 's/^  group: asterisk-imagen-\${{ github.ref }}$/  group: x\n  # group: asterisk-imagen-${{ github.ref }}/'
  _rompe
}

@test "m07: los bats con || true" {
  _muta 's/^          bats infra\/asterisk\/tests\/$/          bats infra\/asterisk\/tests\/ || true/'
  _rompe
}

@test "m08: el docker build con || true" {
  _muta 's/^          docker build -t seguridad-graneros\/asterisk-1511:endurecido infra\/asterisk$/          docker build -t seguridad-graneros\/asterisk-1511:endurecido infra\/asterisk || true/'
  _rompe
}

@test "m09: sin el paso de cdr_ y cel_" {
  _muta '/^      - name: Ningún módulo cdr_ ni cel_$/,/^$/d'
  _rompe
}

@test "m10: una variable del humo comentada" {
  _muta 's/^          ASTERISK_LAB_IP: 172.29.17.2$/          # ASTERISK_LAB_IP: 172.29.17.2/'
  _rompe
}

@test "m11: una segunda rama dispara el workflow" {
  _muta 's/^      - ci\/asterisk-endurecido-r2$/      - ci\/asterisk-endurecido-r2\n      - develop/'
  _rompe
}

@test "m12: disparo manual" {
  _muta 's/^  push:$/  workflow_dispatch:\n  push:/'
  _rompe
}

@test "m13: un permiso de escritura de paquetes" {
  _muta 's/^  contents: read$/  contents: read\n  packages: write/'
  _rompe
}

@test "m14: la limpieza solo si todo salió bien" {
  _muta 's/^        if: always()$/        if: success()/'
  _rompe
}

@test "m15: el humo con || true" {
  _muta 's/^          bash infra\/asterisk\/tests\/humo.sh$/          bash infra\/asterisk\/tests\/humo.sh || true/'
  _rompe
}

@test "m16: un paso sin set -euo pipefail" {
  _muta '/^          set -euo pipefail$/{x;s/^/x/;/^x\{5\}$/{x;d};x}'
  _rompe
}

@test "m17: otro runner, ubuntu-latest solo en un comentario" {
  _muta 's/^    runs-on: ubuntu-latest$/    runs-on: windows-latest # runs-on: ubuntu-latest/'
  _rompe
}

@test "m18: la limpieza no borra el .env" {
  _muta 's/^          rm -f infra\/asterisk\/.env$/          # rm -f infra\/asterisk\/.env/'
  _rompe
}

@test "m19: timeout-minutes 120 fuera del job (el job queda con 600)" {
  _muta 's/^    timeout-minutes: 120$/    timeout-minutes: 600/; s/^  cancel-in-progress: true$/  cancel-in-progress: true\n    timeout-minutes: 120/'
  _rompe
}

@test "m20: un paso extra sin modo estricto" {
  _muta 's/^      - name: Limpiar el laboratorio$/      - name: Paso extra\n        run: true\n\n      - name: Limpiar el laboratorio/'
  _rompe
}

@test "b01: un comentario con todas las anclas no confunde a la suite" {
  _muta '1a # bash infra/asterisk/tests/humo.sh | docker build -t | bats infra/asterisk/tests/ | install -y bats | if: always()'
  run env WF_OVERRIDE="$M" bats "$SUITE"
  [ "$status" -eq 0 ]
}
```

Verificación. La salida esperada es `1..22`. Son dos corridas, medidas en `51046229`:
- sin `actionlint` (`PATH=/usr/bin:/bin`) fallan m01–m08, m17, m19, m20 y b01;
- con `actionlint` fallan las mismas salvo m04 y m19, que hoy solo detecta `actionlint`.

```
bash $S/verificar.sh asterisk-endurecido-r4 1 --rojo 'bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
bash $S/verificar.sh asterisk-endurecido-r4 1 --rojo 'env PATH=/usr/bin:/bin bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
```

Commit: `git -c core.fsmonitor=false commit --only -m '<mensaje>' -- infra/asterisk/tests/ci-imagen-mutaciones.bats`.

## Tarea 2: Endurecer `ci-imagen.bats` (verde)

Modificar solo `infra/asterisk/tests/ci-imagen.bats`. Los criterios son exactos: se comparan líneas completas, sangría incluida, o bloques completos por igualdad de cadenas. Nunca alcanza con encontrar un literal en algún lugar del archivo.

0. **Los comentarios no cuentan.** `setup()` genera la vista activa del workflow, sin las líneas que son solo comentario:
   ```
   WFA="$BATS_TEST_TMPDIR/activo.yml"; grep -vE '^[[:space:]]*#' "$WF" > "$WFA"
   ```
   Todo opera sobre `$WFA`: las búsquedas, las anclas, los números de línea y la extracción de bloques, tanto en los helpers (`_inicio`, `_paso`, `_run_del_paso`, `_env_del_humo`) como en los tests c1–c12. La única excepción es `c10`, que le pasa `"$WF"` a `actionlint`. Un comentario con anclas (b01) no puede cambiar ningún resultado.
1. **c1:** `[ "$(head -n 1 "$WFA")" = 'name: Imagen Asterisk endurecida (solo CI)' ]`.
2. **c2:**
   - existe exactamente una línea de `$WFA` que contiene `runs-on:`, y es exactamente `    runs-on: ubuntu-latest` (m17);
   - sigue la prohibición actual de `self-hosted|xeon|RUNNER_CI`.
3. **c4:** el bloque `concurrency:` son las líneas que siguen a `^concurrency:$` hasta la próxima línea sin sangría, sin contar las vacías. Tiene que ser **exactamente** estas dos líneas (m03, m06):
   - `  group: asterisk-imagen-${{ github.ref }}`
   - `  cancel-in-progress: true`
4. **c11 (nuevo): las claves del job en su lugar.** Tiene que fallar sin `actionlint` (m04, m19).
   - La cabecera del job son las líneas no vacías entre `^  imagen:$` y `^    steps:$`. Tiene que ser **exactamente** esto, en este orden:
     - `    name: Compilar y probar la imagen`
     - `    runs-on: ubuntu-latest`
     - `    timeout-minutes: 120`
   - El paso de checkout (`_paso 'uses: actions/checkout@'`, sin líneas vacías) tiene que ser **exactamente**:
     - `      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`
     - `        with:`
     - `          persist-credentials: false`
5. **c12 (nuevo): el `run:` exacto en los once pasos.** Para cada paso, `_run_del_paso "<ancla>"` es **idéntico** al bloque esperado: comparación de cadenas, no `grep`. Salvo la limpieza, cada bloque es exactamente dos líneas, `set -euo pipefail` y el comando:
   - instalación (ancla `install -y bats`): `sudo apt-get update && sudo apt-get install -y bats python3-websocket`;
   - bats (ancla `bats infra/asterisk/tests/`): `bats infra/asterisk/tests/`;
   - build (ancla `docker build -t`): `docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk`;
   - las seis comprobaciones de imagen: los `cmd_*` de `c8`, cada uno con su comando como ancla;
   - humo (ancla `bash infra/asterisk/tests/humo.sh`): `bash infra/asterisk/tests/humo.sh`;
   - limpieza (ancla `if: always()`): tres líneas, `set -euo pipefail`, `docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true` y `rm -f infra/asterisk/.env`.

   Además, no puede haber pasos de más (m20). En `$WFA` hay exactamente:
   - 12 líneas `^      - ` (el checkout más los 11 pasos con `run:`);
   - 11 líneas que contienen `run:`, todas exactamente `        run: |`;
   - 11 líneas `^          set -euo pipefail$`.

   Cada ancla tiene que aparecer en **exactamente una** línea de `$WFA`. `_inicio` lo exige: si la encuentra cero veces o más de una, falla.
6. Del bucle de literales de `c8` se quitan `timeout-minutes: 120`, `cancel-in-progress: true`, `persist-credentials: false` y `python3-websocket`: ya los cubren c4, c11 y c12. Todo lo demás de c3 a c10 queda igual, salvo que ahora opera sobre `$WFA`.
7. **Sin depender de `actionlint`.** `c10` puede seguir haciendo `skip` si no está instalado, pero ninguna mutación puede depender de él.

Verificaciones:

```
bash $S/verificar.sh asterisk-endurecido-r4 2 'bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
bash $S/verificar.sh asterisk-endurecido-r4 2 'env PATH=/usr/bin:/bin bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
bash $S/verificar.sh asterisk-endurecido-r4 2 'bats infra/asterisk/tests/ci-imagen.bats'
bash $S/verificar.sh asterisk-endurecido-r4 2 'actionlint .github/workflows/asterisk-imagen.yml'
bash $S/verificar.sh asterisk-endurecido-r4 2 'git diff --quiet 51046229 -- .github/workflows/asterisk-imagen.yml'
bash $S/verificar.sh asterisk-endurecido-r4 2 'shellcheck -s bash -S error infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
```

Salidas esperadas:
- las dos corridas de mutaciones: `1..22`, todas `ok`;
- `ci-imagen.bats`: `1..12`, todas `ok`;
- el resto: código 0.

Commit: `git -c core.fsmonitor=false commit --only -m '<mensaje>' -- infra/asterisk/tests/ci-imagen.bats`.

## Final

```
bash $S/verificar.sh asterisk-endurecido-r4 final 'bats infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/ci-imagen-mutaciones.bats infra/asterisk/tests/publicacion.bats infra/asterisk/tests/decision.bats infra/asterisk/tests/fuentes.bats infra/asterisk/tests/hook.bats infra/asterisk/tests/local.bats infra/asterisk/tests/pjsip.bats infra/asterisk/tests/softphone.bats infra/asterisk/tests/tls.bats'
bash $S/verificar.sh asterisk-endurecido-r4 final 'env PATH=/usr/bin:/bin bats infra/asterisk/tests/ci-imagen-mutaciones.bats'
bash $S/verificar.sh asterisk-endurecido-r4 final 'test "$(git diff --name-only 51046229 HEAD | sort | tr "\n" " ")" = "infra/asterisk/tests/ci-imagen-mutaciones.bats infra/asterisk/tests/ci-imagen.bats "'
bash $S/verificar.sh asterisk-endurecido-r4 final '! git grep -lE "100.{1,2}88.{1,2}136.{1,2}51|tail.?86.?[4]b6d|xeon-x99.{1,2}tail"'
```

## Datos de cliente: no

El plan solo trae tests de shell sobre un YAML de CI. No hay datos de vecinos, llamadas, grabaciones, IPs ni hostnames reales.

## Fuera de alcance

- El workflow, cualquier otro test, `infra/asterisk/` fuera de `tests/` y el runbook.
- El push. Lo hace el arquitecto después de la aprobación: primero un squash sobre el merge-base con `origin/develop` y los greps de historia; después el push por SSH a `ci/asterisk-endurecido-r2`, sin PR y sin GHCR.
- El build y el humo con Docker: los prueba el run de Actions.

## Crítica del plan

Codex criticó la primera versión; el registro está en `critica-codex.md`, en este directorio. Sus cinco objeciones quedaron aplicadas:
- bloques exactos en c4 y c11;
- sin pasos de más, con m20;
- anclas únicas sobre la vista sin comentarios, con m19 y b01;
- el rojo también se corre sin `actionlint`;
- se aclaró que `actionlint` es solo una verificación local.

Se intentó sellar con la crítica de Gemini (`ARQ_CRITICOS=gemini`, `ARQ_GEMINI_MUNI=1`) y falló el 3-dic con rc=1. La copia de `~/.gemini` a `/tmp/critico-gemini.*` chocó con la cuota de `/tmp` («Se ha excedido la cuota de disco»): hay 18 copias abandonadas que suman 18G y no son de este carril. Por eso se sella con `ARQ_CRITICA_PLAN=0`, y la crítica registrada es la de Codex, ya aplicada.

PLAN_LISTO
