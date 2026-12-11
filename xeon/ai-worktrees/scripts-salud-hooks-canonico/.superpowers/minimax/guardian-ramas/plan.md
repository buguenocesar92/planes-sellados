# Plan guardian-ramas: pre-push con stdin vacío, informe de secretos por rango y publicar-ramas-hefesto versionado

Repo: `buguenocesar92/scripts`. Worktree `~/ai-worktrees/guardian-ramas`, rama `bugfix/claude-guardian-ramas`, base `origin/main`.
`origin/develop` no contiene `strix-guard/`, así que la base es main y el PR va a main.
Entidad PERSONAL. Orden: `~/Dev/reports/personal/orden-guardian-ramas-20261129.md`.

## Diagnóstico

Evidencia del 29-nov: `~/Dev/reports/personal/publicar-ramas-hefesto-20261129.log(.detalle)`.
De las 62 FALLA, 22 son «strix-guard: no se pudo leer la lista de refs del push». Las 22 se explican así:

- **20 ramas ya están al día en origin.** El sha local es igual al remoto, pero la rama no tiene upstream configurado.
  El script `~/bin/publicar-ramas-hefesto` las empuja igual porque solo mira `%(upstream)`. Ejemplos:
  `hefesto-laravel-acceso plan/hefesto-laravel-acceso` 81f0679 = origin, `hefesto-scaffold fix/cve-20261029` e6b7a02 = origin.
- **2 ramas no avanzan en línea recta (non-fast-forward)**, porque el remoto tiene otro sha que no es ancestro del local:
  `hefesto-scaffold fix/headless-zero-exposure-readiness` (local f02249d, remoto 89b6255) y
  `fix/headless-zero-exposure-ready-final` (local 815c579, remoto 4b9d8e3).
- **Causa:** git 2.53 invoca `pre-push` aunque no haya nada que publicar, y deja fuera del stdin las refs al día y las
  rechazadas. Reproducido en el scratchpad con un repo de prueba: `git push -u origin refs/heads/x:refs/heads/x` sobre
  una rama al día muestra `hook llamado, lineas=0` y después `Everything up-to-date`.
- **Dónde falla el hook:** el wrapper `STRIX_GUARD_HOOK_V2` (plantilla en `strix-guard/strix-guard:1338-1345`) trata
  la lista vacía como lista perdida y sale 1. En las 20 ramas al día ese 1 hace fallar un push que no publicaba nada.
  En las 2 non-ff tapa el motivo real (`! [rejected] … (non-fast-forward)`).
- **Lo que sí debe seguir bloqueando:** stdin TTY, `/dev/null` (dispositivo de caracteres) o archivo regular, que no es
  como git invoca el hook. Es el caso del test `hooks-regression.bats:332-343`, y ese test se mantiene.
- **Informe sobrescrito:** `strix-guard/strix-guard:1199`, `informe="$SALIDA/$nombre-secretos.txt"`, es un archivo por
  repo y por día. Cada push de otra rama lo pisa, así que de las 12 ramas bloqueadas por secretos solo quedó la última.
- **Detalle mezclado:** `~/bin/publicar-ramas-hefesto` (no versionado, 2.095 B) mezcla el detalle de todas las ramas
  en un solo `$LOG.detalle`. Además empuja ramas al día y ramas de prefijos que la política del Xeon bloquea a
  propósito (`tmp/`, `respaldo/`, `chore/`, `h4/`, `limpio/`): son 17 de las 62 FALLA.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres arreglos de causa en scripts de shell (una condición
  sobre el tipo de stdin, el nombre de un archivo y las decisiones previas al push). Un arreglo de causa no es un patrón.

## Tarea 1: el wrapper pre-push acepta la lista vacía que entrega git por un pipe

Archivos: `strix-guard/strix-guard` (solo la plantilla `push_tpl`, bloque «1) refs que se van a empujar») y
`strix-guard/tests/hooks-regression.bats`.

Contrato:
- Si stdin es un pipe (`[[ -p /dev/stdin ]]`, que es como git invoca el hook) y la lista leída está vacía o solo
  tiene blancos:
  - el push no publica commits; no se escanea nada;
  - el hook previo (`.xeon-strix-original`), si existe, se ejecuta igual con stdin vacío (`: | "$original" "$@"`) y su
    código de salida distinto de 0 se propaga (las mismas comprobaciones de que exista y sea ejecutable que hoy);
  - se escribe en stderr una línea que empieza exactamente por `strix-guard: el push no publica commits`;
  - sale 0.
- Si stdin no es un pipe (TTY, `/dev/null`, archivo regular) y la lista está vacía: el comportamiento de hoy. Mensaje
  «no se pudo leer la lista de refs del push; no se declara limpio» y sale 1.
- No cambia nada más del wrapper: ni el pin, ni la activación, ni el escaneo de cada ref, ni el marcador `STRIX_GUARD_HOOK_V2`.

Tests nuevos, escritos primero en `hooks-regression.bats`, después del test «sin datos en stdin el push se BLOQUEA».
El test de `/dev/null` se queda como está y debe seguir pasando.

```bash
# git invoca pre-push aunque no haya nada que publicar: refs al dia o rechazadas
# no van en stdin y la lista llega VACIA por un pipe. Eso no es una lista
# perdida: no se publica ningun commit, no hay nada que escanear.
@test "pre-push: lista vacia por un pipe (push sin commits que publicar) no bloquea ni escanea" {
  d="$(repo_real push-vacio)"
  h="$(instalar "$d")"
  run --separate-stderr bash -c 'cd "$1" && printf "" | bash "$2"' _ "$d" "$h/pre-push"
  [ "$status" -eq 0 ]
  [[ "$stderr" == *"strix-guard: el push no publica commits"* ]]
  [[ "$stderr" != *"no se pudo leer la lista de refs"* ]]
  ! grep -q 'llamada secreto' "$STUB_LOG"
}

@test "pre-push: con lista vacia por un pipe el hook previo igual corre y su error se propaga" {
  d="$(repo_real push-vacio-previo)"
  mkdir -p "$d/.githooks"
  printf '%s\n' '#!/usr/bin/env bash' 'echo previo-con-lista-vacia' 'cat >/dev/null' 'exit 5' \
    > "$d/.githooks/pre-push"
  chmod +x "$d/.githooks/pre-push"
  git -C "$d" config core.hooksPath .githooks
  git -C "$d" add -A
  git -C "$d" commit -qm "hooks"
  h="$(instalar "$d")"
  run --separate-stderr bash -c 'cd "$1" && printf "" | bash "$2"' _ "$d" "$h/pre-push"
  [ "$status" -eq 5 ]
  [[ "$output" == *"previo-con-lista-vacia"* ]]
  ! grep -q 'llamada secreto' "$STUB_LOG"
}

# Extremo a extremo con git real: rama ya al dia en el remoto, empujada con la
# forma exacta de publicar-ramas-hefesto. Antes salia 1 y fallaba el push.
@test "pre-push: git push de una rama ya al dia pasa por el hook sin fallar" {
  d="$(repo_real push-al-dia)"
  git init -q --bare "$BATS_TEST_TMPDIR/remoto-al-dia.git"
  git -C "$d" remote add origin "$BATS_TEST_TMPDIR/remoto-al-dia.git"
  git -C "$d" push -q --no-verify origin refs/heads/main:refs/heads/main
  instalar "$d" >/dev/null
  run --separate-stderr git -C "$d" push -u origin refs/heads/main:refs/heads/main
  [ "$status" -eq 0 ]
  [[ "$stderr" != *"no se pudo leer la lista de refs"* ]]
  ! grep -q 'llamada secreto' "$STUB_LOG"
}

# Rama divergente: git la rechaza por non-fast-forward. El motivo que se ve
# tiene que ser el de git, no un falso «no se pudo leer la lista de refs».
@test "pre-push: un push rechazado por non-fast-forward muestra el rechazo de git, no el del gate" {
  d="$(repo_real push-diverge)"
  git init -q --bare "$BATS_TEST_TMPDIR/remoto-diverge.git"
  git -C "$d" remote add origin "$BATS_TEST_TMPDIR/remoto-diverge.git"
  git -C "$d" push -q --no-verify origin refs/heads/main:refs/heads/main
  git -C "$d" checkout -q -b otra HEAD~1
  echo "rama paralela" > "$d/paralela.txt"
  git -C "$d" add -A
  git -C "$d" commit -qm "paralela"
  instalar "$d" >/dev/null
  run --separate-stderr git -C "$d" push origin refs/heads/otra:refs/heads/main
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"rejected"* ]]
  [[ "$stderr" != *"no se pudo leer la lista de refs"* ]]
}
```

Nota para el constructor: los dos tests de extremo a extremo usan `push --no-verify` solo para preparar el remoto del
test, antes de instalar el hook. Esa preparación sucede dentro de `$BATS_TEST_TMPDIR` y no es una evasión del gate.

Verificación (rojo antes del arreglo y verde después):
```bash
bash $S/verificar.sh guardian-ramas 1 --rojo 'cd strix-guard && bats -f "lista vacia|ya al dia|non-fast-forward" tests/hooks-regression.bats'
bash $S/verificar.sh guardian-ramas 1 'cd strix-guard && bats tests/hooks-regression.bats tests/pre-push-wrapseguro.bats'
```
Salida esperada en verde: todos `ok`, ninguno `not ok`.

Criterios de aceptación: los 4 tests nuevos pasan y los existentes de `hooks-regression.bats` y
`pre-push-wrapseguro.bats` siguen pasando, incluido el de `/dev/null`, que sigue bloqueando.

## Tarea 2: un informe de secretos por rango, sin sobrescribir

Archivos: `strix-guard/strix-guard` (`cmd_secreto`, alrededor de la línea 1199) y `strix-guard/tests/secreto-gate.bats`.

Contrato:
- Cada invocación de `secreto` escribe su informe en `$SALIDA/$nombre-secretos-<h>.txt`, con
  `<h>` = los 12 primeros caracteres hex de `printf '%s' "$alcance" | sha256sum`. Rangos distintos dan archivos
  distintos y el mismo rango reescribe el mismo archivo.
- Además se copia el informe a `$SALIDA/$nombre-secretos.txt` como «último informe», para no romper a quien lo lee hoy.
- Los mensajes de error («Detalle en …») apuntan al archivo por rango.
- Ambos archivos con modo 600; los valores siguen redactados: no cambia nada del formato ni de la redacción.

Test nuevo, escrito primero en `secreto-gate.bats`. Usa los helpers que ya hay en ese archivo para crear un repo con
un secreto (los de `repo_env_example_vacio_con_secreto_nuevo` o equivalentes): dos rangos distintos del mismo repo,
cada uno con al menos un hallazgo.
- Después de las dos invocaciones existen dos archivos `<nombre>-secretos-*.txt` distintos.
- El del primer rango conserva su línea de alcance (contiene el sha del primer rango) después de escanear el segundo.
- Ningún informe contiene el valor del secreto de prueba.
- Comprobación: `find "$STRIX_GUARD_DEV/informes/strix-guard" -name "<nombre>-secretos-*.txt" | wc -l` da 2.

Verificación:
```bash
bash $S/verificar.sh guardian-ramas 2 --rojo 'cd strix-guard && bats -f "por rango" tests/secreto-gate.bats'
bash $S/verificar.sh guardian-ramas 2 'cd strix-guard && bats tests/secreto-gate.bats tests/gate-regression.bats'
```

Criterios de aceptación: el test nuevo pasa, los existentes siguen pasando (`informe_del_gate` sigue encontrando
`$nombre-secretos.txt`) y ningún informe contiene un valor sin redactar.

## Tarea 3: publicar-ramas-hefesto versionado, con detalle por rama y sin empujar lo que no corresponde

Archivos nuevos:
- `publicar-ramas/publicar-ramas-hefesto`, que parte del `~/bin/publicar-ramas-hefesto` actual: el primer commit de
  esta tarea es la copia tal cual, para que el diff muestre el cambio;
- `publicar-ramas/tests/publicar-ramas-hefesto.bats`;
- `publicar-ramas/instalar-publicar-ramas-hefesto.sh`: copia a `~/bin` con un temporal y `mv` atómico, mode 755.

Contrato (se mantiene todo lo de hoy: solo repos privados, salta lo ya contenido en `origin/develop` u `origin/main`,
nunca `--no-verify` ni `--force`, un push a la vez con nice/ionice):
- Rutas sobreescribibles solo para test: `PUBLICAR_LISTA` (por defecto `~/.config/strix-revisor/hefesto.txt`),
  `PUBLICAR_RAIZ` (por defecto `~/Dev/personal`), `PUBLICAR_LOG_DIR` (por defecto `~/Dev/reports/personal`) y `GH`
  (por defecto `gh`). Ninguna afloja un control: solo cambian dónde se lee y escribe.
- Antes de empujar, en este orden, una línea por rama en `$LOG`:
  1. La rama empieza por `tmp/`, `respaldo/`, `chore/`, `h4/` o `limpio/` → `SALTA-POLITICA <repo> <rama>`, sin push.
  2. `origin/<rama>` existe y apunta al mismo sha que la local → `git branch --set-upstream-to=origin/<rama> <rama>` y
     `AL-DIA <repo> <rama>`, sin push.
  3. `origin/<rama>` existe y no es ancestro de la local → `DIVERGE <repo> <rama> (local <sha7>, remoto <sha7>)`, sin
     push y sin forzar.
  4. Si no cae en ninguno de los anteriores, se empuja como hoy y queda `OK` o `FALLA`.
- El detalle de cada push va a su propio archivo,
  `$LOG.d/<repo>__<rama con / cambiado por __>.log`, que nunca se reutiliza para otra rama. La línea `FALLA` apunta a
  ese archivo.
- La línea `FIN` cuenta `ok`, `falla`, `salta` (SALTA y SALTA-REPO), `al-dia`, `diverge` y `salta-politica`.

Tests (bats, escritos primero). Cada uno arma en `$BATS_TEST_TMPDIR` un remoto bare y un clon dentro de
`$PUBLICAR_RAIZ/<repo>`. `GH` apunta a un stub que responde `PRIVATE` a `repo view` y la lista tiene ese repo. Casos:
1. rama nueva sin remoto → `OK` y la rama existe en el remoto;
2. rama al día sin upstream → `AL-DIA`; queda con upstream (`git rev-parse --abbrev-ref <rama>@{upstream}` da
   `origin/<rama>`) y ninguno de sus archivos de detalle contiene `To ` ni `[new branch]`;
3. rama divergente → `DIVERGE` y el remoto conserva su sha;
4. `tmp/x` y `limpio/main` → `SALTA-POLITICA` y no existen en el remoto;
5. dos ramas empujadas → dos archivos distintos en `$LOG.d/`, cada uno con el nombre de su rama;
6. repo público (el stub responde `PUBLIC`) → `SALTA-REPO` y no se empuja nada.

Verificación:
```bash
bash $S/verificar.sh guardian-ramas 3 --rojo 'bats publicar-ramas/tests/publicar-ramas-hefesto.bats'
bash $S/verificar.sh guardian-ramas 3 'bats publicar-ramas/tests/publicar-ramas-hefesto.bats && shellcheck publicar-ramas/publicar-ramas-hefesto publicar-ramas/instalar-publicar-ramas-hefesto.sh'
```

Criterios de aceptación: los 6 tests pasan, shellcheck queda limpio y el script conserva las garantías de hoy.

## Verificación final

```bash
bash $S/verificar.sh guardian-ramas final 'cd strix-guard && bats tests/hooks-regression.bats tests/secreto-gate.bats tests/gate-regression.bats tests/pre-push-wrapseguro.bats tests/strix-guard.bats'
bash $S/verificar.sh guardian-ramas final 'shellcheck strix-guard/strix-guard publicar-ramas/publicar-ramas-hefesto publicar-ramas/instalar-publicar-ramas-hefesto.sh'
bash $S/verificar.sh guardian-ramas final 'red-team-fuzzer .'
bash $S/verificar.sh guardian-ramas final 'universal-pattern-detector --with-semgrep .'
```
Todo lo pesado va por `~/bin/carga-segura`.

## Fuera de alcance

- **Instalar el `strix-guard` nuevo en vivo y propagar el pin.** Cambiar `strix-guard/strix-guard` cambia su sha256.
  Lo pinean decenas de repos, municipales incluidos, y sus `.githooks/pre-push` versionados llevan su propia copia del
  wrapper. Desplegarlo exige el procedimiento coordinado de pins (memoria strix-guard-pin-desactualizado: PR de pin
  primero, después pins locales y escáner a la vez), y queda para César y dev-b4. El checkout vivo
  `~/Dev/scripts` no se toca.
- Las allowlists de secretos (`strix-guard/allowlist/*.toml`) se deciden aparte, según la clasificación de hallazgos.
- No se renombra ninguna rama de prefijo bloqueado ni se fuerza ninguna rama divergente.
- No se toca nada municipal.

PLAN_LISTO
