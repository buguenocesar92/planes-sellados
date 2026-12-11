# Plan r4b: poder ARCOP sin rutas manipuladas y tope de credencial atómico (0.24.1, Seguridad) — evidencia desde cero, rojos con sonda y sin colores

Repo: `laravel-muni-ui`, worktree `/home/cesar/ai-worktrees/laravel-muni-ui-foco-primario`, rama
`bugfix/claude-foco-boton-primario-20261130` (PR #57 en `Graneros-Municipalidad/laravel-muni-ui`, base `develop`,
versión 0.24.1 sin publicar). Zona sensible: identidad, archivos y datos personales (Ley 21.719).

**Por qué existe este slug.** `codex-idor-throttle-r4` se detuvo el 6-dic con un **rojo falso**. Su único bloque en
`verificacion.txt`, el rojo de la Tarea 1, salió `2 passed` (`exit=0`) sobre el archivo de la base. El arquitecto
había medido el 1-dic, sobre la misma base, `3 failed` por las razones correctas, y en Filament `v5.12.2`
`BaseFileUpload.php:72` trae `$shouldPreventFilePathTampering = false` por defecto. Si Pest hubiera cargado el archivo de
la base, el test «tiene activada la protección» tendría que haber fallado. O el archivo cambiado no era el que veía Pest
(carrera con otro lanzamiento, o un `trap` que restauró antes), o hay algo que el arquitecto no ve. Además, el comando
buscaba `Tests:[[:space:]]+N failed` en la salida **con colores** de Pest (`ESC[90mTests:ESC[39m`), que nunca coincide.

Este slug rehace r4 **desde cero** con dos cambios:
1. Toda invocación de Pest lleva `--colors=never`, y la salida se limpia de códigos ANSI antes de cada `grep`.
2. Cada rojo lleva una **sonda** que, dentro del mismo scope de `carga-segura` y justo antes de Pest, imprime el md5 del
   archivo cambiado y cuántas veces aparece la protección. El rojo solo vale si la sonda confirma que Pest ve el archivo
   de la base **y** Pest falla con el mensaje esperado.

Si aun así el rojo no se pone rojo, el constructor **no corrige nada**. Escribe `bloqueo.md` con la salida completa,
sonda incluida (es el diagnóstico), y termina. El arquitecto decide. Los slugs `codex-idor-throttle`, `-r2`, `-r3` y `-r4`
no se tocan: su evidencia queda como está.

**Merge de develop (6-dic).** El arquitecto actualizó la rama con `gh pr update-branch`: HEAD es ahora el merge
`78946a36b7a25c09d523aa8961b07f3e62f88791` (padre 1 = `7ea24ee`, padre 2 = develop `e688f8b`), que solo trae
`package.json`, `package-lock.json`, `demo/catalogo/package.json` y `demo/catalogo/package-lock.json` (bump de Dependabot
#38). No toca ningún archivo de este plan. La verificación de alcance se hace sobre `777ec46..7ea24ee` (el código) y se
comprueba aparte que el merge no tocó nada más.

**Base de revisión: `777ec4640864f10ca0af4fcb36ded09e1782355e`** («test(arcop): rojos de ruta manipulada y tope no
atómico»: los tests de aceptación, escritos y commiteados por el arquitecto). **Commits de código que este plan declara
y reutiliza** (ya están en la rama y en `origin`, encima de la base; no se rehacen salvo que una verificación falle):

| Commit | Tarea | Qué hace |
|---|---|---|
| `67fca4e` | 1 | `->preventFilePathTampering()` en `FileUpload::make('acreditacion_path')` |
| `5d4a197` | 2 | `reservarIntento()` con `RateLimiter::increment` antes del verificador; `cerrarIntento()` sin `hit` |
| `7ea24ee` | 3 | Ítem de «Seguridad» en `CHANGELOG.md` (Sin publicar, 0.24.1) |

HEAD al sellar: `78946a36b7a25c09d523aa8961b07f3e62f88791` (merge de develop encima de `7ea24ee`).

**Reglas del entorno (César, 2-dic 02:30).** El CI/CD del Xeon está apagado. En el Xeon no se corren suites completas,
E2E, builds ni Docker: local, solo el test puntual de cada tarea por `~/bin/carga-segura`. La verificación pesada
(Pint + PHPStan + Pest completo, `.github/workflows/ci.yml`) la hace el CI del PR #57 en GitHub.

## Cómo se corre cada verificación (obligatorio, evita el corte de r2)

**Una verificación a la vez, desacoplada de tu shell y esperada hasta su `fin`.** Tu shell corta los comandos en
primer plano a los 10 minutos y `carga-segura` puede encolar más que eso. Por eso **cada** comando `verificar.sh` de
este plan se lanza así (con el comando literal en `'<comando literal>'`) y no se lanza el siguiente hasta ver su `fin`:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
D=.superpowers/minimax/codex-idor-throttle-r4b
V=$D/verificacion.txt
# Llamada 1 (lanzar; el estado queda en archivos porque las variables no sobreviven entre llamadas):
grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null > $D/.antes || true; [ -s $D/.antes ] || echo 0 > $D/.antes
setsid -w nohup bash $S/verificar.sh codex-idor-throttle-r4b <N|final> [--rojo] '<comando literal>' >> $D/lanzamientos.log 2>&1 < /dev/null & echo $! > $D/.pid
# Llamadas siguientes (cada una de menos de 10 minutos). Redefinir S, D y V en cada llamada. Si el proceso sigue vivo
# al vencer el timeout (salida 124), repetir ESTA línea; no pasar a la comprobación mientras viva:
timeout 540 bash -c "while kill -0 \$(cat $D/.pid) 2>/dev/null; do sleep 20; done"
# Cuando ya no vive (kill -0 falla):
ahora=$(grep -c '^### VERIFICAR fin ' "$V" 2>/dev/null || true); ahora=${ahora:-0}
[ "$ahora" -gt "$(head -1 $D/.antes)" ] || { tail -20 $D/lanzamientos.log >> $D/bloqueo.md; exit 1; }   # sin fin nuevo: bloqueo y parar
fin=$(grep '^### VERIFICAR fin ' "$V" | tail -1); printf '%s\n' "$fin"
# Sin --rojo se exige que termine en " rojo=0 exit=0"; con --rojo, en " rojo=1 exit=1".
# Si no coincide: copiar el último bloque de $V a $D/bloqueo.md y terminar sin lanzar el comando siguiente.
```

- Se espera sin tope total (la cola puede tardar); cada espera parcial dura menos de 10 minutos y se repite.
- Nunca dos lanzamientos sin que el anterior haya escrito su `fin`. `verificacion.txt` solo se anexa: nunca se edita,
  renombra ni borra.
- Los comandos cortos (grep, git, pint de un archivo, escáneres) pueden ir igual por este mecanismo; es lo más seguro.
- Sin Docker. Sin subir ni exportar `CARGA_*`. Nunca `pkill -f`.

## La sonda (`sonda.php`, la escribió el arquitecto)

`.superpowers/minimax/codex-idor-throttle-r4b/sonda.php` ya existe junto a este plan (no está versionada, como el resto
de `.superpowers/`). Imprime qué archivo y qué md5 carga PHP para una clase, con el autoload del repo. Contenido exacto:

```php
<?php
// Sonda del arquitecto (r4b): qué archivo y qué md5 carga PHP para la clase dada, con el autoload del repo.
require getcwd().'/vendor/autoload.php';
$f = (new ReflectionClass($argv[1]))->getFileName();
echo 'CARGA ', $f, ' ', substr((string) md5_file($f), 0, 12), PHP_EOL;
```

**Paso 0, antes de la Tarea 1:**
`bash $S/verificar.sh codex-idor-throttle-r4b 1 'echo "c9e4b842631a19b8285d058acaf78d3994dee43f63fdcdeb035fcf9e5a6e9edc  .superpowers/minimax/codex-idor-throttle-r4b/sonda.php" | sha256sum -c -'`
Si falla (no existe o cambió), `bloqueo.md` y parar. No crearla ni editarla.

## Diagnóstico

Rutas y líneas sobre `0923713` (padre de la base); Filament `v5.12.2`, Laravel `v13.44.1` en el `vendor/` del worktree.
Hallazgos de Codex en `/home/cesar/ai-worktrees/dev26/codex-completa-arcop-enmascara-documento.md`.

### Hallazgo 1 (ALTA): ruta del poder controlada por el navegador (IDOR)

- `src/Filament/Privacidad/SolicitudResource.php:226-245`: `FileUpload::make('acreditacion_path')` sin
  `preventFilePathTampering()`. Un string en `data.acreditacion_path` (escribible por Livewire) no pasa por las reglas
  de archivo (`vendor/filament/forms/src/Components/BaseFileUpload.php:774` filtra solo `TemporaryUploadedFile`),
  llega a `CreateSolicitud.php:141-146` y se guarda; `SolicitudResource.php:982-1000` (`acreditacion()`) lo sirve.
- API real (`BaseFileUpload.php`): `:489` `preventFilePathTampering(bool|Closure $condition = true, ?Closure
  $allowFilePathUsing = null)`; `:749-770` agrega la regla que exige que cada string esté en `getOriginalFilePaths()`
  (`:1083-1105`, vacío en el alta porque no hay registro) o lo apruebe `allowFilePathUsing`; si no, falla con
  `filament-forms::validation.tampered_file_path`. En el alta solo pasa un `TemporaryUploadedFile` subido en la
  petición. `:850-860` y `:937-955` protegen además `removeUploadedFile` y `getUploadedFiles`.
- Otros `FileUpload` en `src/`: `grep -rn "FileUpload::make\|MediaLibraryFileUpload" src` → solo
  `SolicitudResource.php:226`.

### Hallazgo 2 (MEDIA): el tope de credenciales no es atómico

- `CreateSolicitud.php:90` consultaba `alcanzoElTope()` (`tooManyAttempts`), `:101` verificaba y `:107` →
  `contarIntento()` hacía `RateLimiter::hit` recién en el fallo: altas concurrentes pasaban todas bajo el tope.
- `RateLimiter::increment()` (`vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:161`) es atómico y
  devuelve el conteo nuevo; `decrement()` (`:192`) es `increment(-1)`; el temporizador se crea con `add`.

### Tests de aceptación (en la base, no se tocan)

- `tests/PanelArcopTest.php`, sección «La ruta del poder no la decide el navegador»: protección activada (rojo), ruta
  escrita a mano rechazada (rojo), subida real aceptada (control).
- `tests/IntentosDeCredencialDelAltaTest.php`, sección «El intento se reserva antes de verificar»: intento ya contado
  al verificar (rojo), 5 en vuelo frenan al sexto, frenado sin gastar la otra llave.
- Medido por el arquitecto sobre el código de la base (2026-12-01): `3 failed, 54 passed` en los dos archivos, cada
  rojo por la razón correcta (`false is true`; `Component has no errors`; el verificador vio `[[0, 0], [1, 1]]`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos arreglos de causa en un punto cada uno (activar una opción
  de Filament y reordenar reserva/verificación en un método); no hay tres casos ni acoplamiento probado.

## Datos de cliente: no

El plan no lleva datos de vecinos: solo código, tests con datos ficticios y comandos.

## Tarea 1: el poder solo se acepta si se subió en esta petición

Código: commit `67fca4e` (`src/Filament/Privacidad/SolicitudResource.php`, solo agrega el comentario y
`->preventFilePathTampering()` tras `->visibility('private')`, sin `allowFilePathUsing`).

**Rojo sobre el código de la base.** El comando pone temporalmente el archivo de la base, corre los dos tests y
restaura el de HEAD al salir (`trap`), en un solo `verificar.sh`. Usa `git show`, no `checkout`: no toca el índice.
En r2 se comprobó que el `trap` restaura el archivo aunque el comando muera. Comandos, en este orden y con el
mecanismo de arriba:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r4b 1 'F=src/Filament/Privacidad/SolicitudResource.php; readlink -f vendor; test "$(readlink -f vendor)" = "$(pwd -P)/vendor" && out=$(php -d opcache.enable_cli=0 .superpowers/minimax/codex-idor-throttle-r4b/sonda.php Muni\\Ui\\Filament\\Privacidad\\SolicitudResource) && printf "%s\n" "$out" && test "$out" = "CARGA $(realpath $F) $(git -c core.fsmonitor= show HEAD:$F | md5sum | cut -c1-12)"'
bash $S/verificar.sh codex-idor-throttle-r4b 1 --rojo 'F=src/Filament/Privacidad/SolicitudResource.php; esperado=$(git -c core.fsmonitor= show 777ec4640864f10ca0af4fcb36ded09e1782355e:$F | md5sum | cut -c1-12); trap "git -c core.fsmonitor= show HEAD:$F > $F" EXIT; trap "exit 130" INT; trap "exit 143" TERM; out=$(~/bin/carga-segura r4b-idor-rojo -- bash -c "trap \"git -c core.fsmonitor= show HEAD:$F > $F\" EXIT; git -c core.fsmonitor= show 777ec4640864f10ca0af4fcb36ded09e1782355e:$F > $F && echo SONDA md5=\$(md5sum < $F | cut -c1-12) proteccion=\$(grep -c preventFilePathTampering $F) && php -d opcache.enable_cli=0 .superpowers/minimax/codex-idor-throttle-r4b/sonda.php Muni\\\\Ui\\\\Filament\\\\Privacidad\\\\SolicitudResource && php -d opcache.enable_cli=0 vendor/bin/pest tests/PanelArcopTest.php --colors=never --filter=\"rutas manipuladas|escrita a mano\"" 2>&1 | sed "s/\x1b\[[0-9;]*m//g"); printf "%s\n" "$out"; printf "%s" "$out" | grep -q "SONDA md5=$esperado proteccion=0" && printf "%s" "$out" | grep -qF "CARGA $(realpath $F) $esperado" && printf "%s" "$out" | grep -qE "Tests:[[:space:]]+2 failed[[:space:]]+\(" && printf "%s" "$out" | grep -qF "false is true" && printf "%s" "$out" | grep -qF "Component has no errors." && printf "%s" "$out" | grep -qF "tests/PanelArcopTest.php:798" && printf "%s" "$out" | grep -qF "tests/PanelArcopTest.php:809" && exit 1; exit 0'
bash $S/verificar.sh codex-idor-throttle-r4b 1 'git -c core.fsmonitor= diff --quiet HEAD -- src/ && git -c core.fsmonitor= diff --cached --quiet HEAD -- src/'
bash $S/verificar.sh codex-idor-throttle-r4b 1 'F=src/Filament/Privacidad/SolicitudResource.php; out=$(php -d opcache.enable_cli=0 .superpowers/minimax/codex-idor-throttle-r4b/sonda.php Muni\\Ui\\Filament\\Privacidad\\SolicitudResource); printf "%s\n" "$out"; test "$out" = "CARGA $(realpath $F) $(git -c core.fsmonitor= show HEAD:$F | md5sum | cut -c1-12)" && ~/bin/carga-segura r4b-idor-verde -- php -d opcache.enable_cli=0 vendor/bin/pest tests/PanelArcopTest.php --colors=never --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle-r4b 1 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource.php'
```

**El primer comando de cada tarea es una condición previa:** comprueba que `vendor/` no sea un enlace a otro
checkout y que PHP cargue la clase desde este worktree, con el md5 de HEAD. Si sale distinto de 0, `bloqueo.md` y
terminar, sin lanzar el rojo. En el rojo, el archivo de la base se escribe **dentro** del scope de `carga-segura`, recién
cuando le toca el turno, para que el código vulnerable no quede en el árbol mientras se espera en la cola. El `trap`
exterior lo restaura al salir.

**Las líneas `:798`, `:809` y `:276` están medidas.** Son las que Pest reportó sobre esta misma base en
`.superpowers/minimax/codex-idor-throttle-r3/verificacion.txt` (líneas 10, 40 y 127 de ese archivo). Los nombres de los
tests no se usan porque Pest los trunca con `…`.

Esperado del rojo: `exit=1` del bloque `--rojo`. Para eso la salida tiene que traer todo lo siguiente: la línea
`CARGA <ruta real del archivo> <md5 de la base>` (PHP carga ese archivo y no otro), la línea
`SONDA md5=<md5 del archivo de la base> proteccion=0` (Pest vio el archivo sin la protección), `Tests: 2 failed`, `false is true`, `Component has no errors.`, y las líneas `tests/PanelArcopTest.php:798` y `:809` (los dos tests, cada uno
por su razón). Cualquier otra salida deja el bloque en `exit=0`. En ese caso
se escribe `bloqueo.md` con la salida completa y se termina, sin rehacer el rojo ni tocar los tests. Si la sonda muestra
otro md5 o `proteccion=1`, el problema es de entorno: otro proceso restauró el archivo. Si muestra `proteccion=0` pero `CARGA` apunta a otra
ruta u otro md5, el problema es de autoload o caché. Si todo eso cuadra y Pest pasa, el problema es del test. Las dos cosas van al `bloqueo.md` tal cual. Después del rojo, el árbol y el índice
vuelven a HEAD y `PanelArcopTest.php` pasa entero.

## Tarea 2: el intento de credencial se reserva antes de verificar

Código: commit `5d4a197` (`src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`): `reservarIntento()`
incrementa las dos llaves con `RateLimiter::increment($llave, VENTANA_DE_FALLOS_EN_SEGUNDOS)` antes del verificador;
si `max($conteos) > MAXIMO_FALLOS_DE_CREDENCIAL`, `decrement` en las dos, bitácora `identidad.verificacion_bloqueada`
y aviso de tope. Acierto: `clear` en las dos. Fallo: sin otro `hit`, solo bitácora `identidad.verificacion_fallida`
con el método. Una excepción del verificador deja la reserva contada. Mismas llaves, tope 5, ventana 900 s.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r4b 2 'F=src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php; readlink -f vendor; test "$(readlink -f vendor)" = "$(pwd -P)/vendor" && out=$(php -d opcache.enable_cli=0 .superpowers/minimax/codex-idor-throttle-r4b/sonda.php Muni\\Ui\\Filament\\Privacidad\\SolicitudResource\\Pages\\CreateSolicitud) && printf "%s\n" "$out" && test "$out" = "CARGA $(realpath $F) $(git -c core.fsmonitor= show HEAD:$F | md5sum | cut -c1-12)"'
bash $S/verificar.sh codex-idor-throttle-r4b 2 --rojo 'F=src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php; esperado=$(git -c core.fsmonitor= show 777ec4640864f10ca0af4fcb36ded09e1782355e:$F | md5sum | cut -c1-12); trap "git -c core.fsmonitor= show HEAD:$F > $F" EXIT; trap "exit 130" INT; trap "exit 143" TERM; out=$(~/bin/carga-segura r4b-throttle-rojo -- bash -c "trap \"git -c core.fsmonitor= show HEAD:$F > $F\" EXIT; git -c core.fsmonitor= show 777ec4640864f10ca0af4fcb36ded09e1782355e:$F > $F && echo SONDA md5=\$(md5sum < $F | cut -c1-12) incrementos=\$(grep -c RateLimiter::increment $F) && php -d opcache.enable_cli=0 .superpowers/minimax/codex-idor-throttle-r4b/sonda.php Muni\\\\Ui\\\\Filament\\\\Privacidad\\\\SolicitudResource\\\\Pages\\\\CreateSolicitud && php -d opcache.enable_cli=0 vendor/bin/pest tests/IntentosDeCredencialDelAltaTest.php --colors=never --filter=\"ya está contado\"" 2>&1 | sed "s/\x1b\[[0-9;]*m//g"); printf "%s\n" "$out"; printf "%s" "$out" | grep -q "SONDA md5=$esperado incrementos=0" && printf "%s" "$out" | grep -qF "CARGA $(realpath $F) $esperado" && printf "%s" "$out" | grep -qE "Tests:[[:space:]]+1 failed[[:space:]]+\(" && printf "%s" "$out" | grep -qF "Failed asserting that two arrays are identical." && printf "%s" "$out" | grep -qF "tests/IntentosDeCredencialDelAltaTest.php:276" && exit 1; exit 0'
bash $S/verificar.sh codex-idor-throttle-r4b 2 'git -c core.fsmonitor= diff --quiet HEAD -- src/ && git -c core.fsmonitor= diff --cached --quiet HEAD -- src/'
bash $S/verificar.sh codex-idor-throttle-r4b 2 'F=src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php; out=$(php -d opcache.enable_cli=0 .superpowers/minimax/codex-idor-throttle-r4b/sonda.php Muni\\Ui\\Filament\\Privacidad\\SolicitudResource\\Pages\\CreateSolicitud); printf "%s\n" "$out"; test "$out" = "CARGA $(realpath $F) $(git -c core.fsmonitor= show HEAD:$F | md5sum | cut -c1-12)" && ~/bin/carga-segura r4b-throttle-verde -- php -d opcache.enable_cli=0 vendor/bin/pest tests/IntentosDeCredencialDelAltaTest.php --colors=never --fail-on-skipped'
bash $S/verificar.sh codex-idor-throttle-r4b 2 '! grep -nE "tooManyAttempts|RateLimiter::hit" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
bash $S/verificar.sh codex-idor-throttle-r4b 2 'test "$(grep -c "RateLimiter::increment(\$llave, self::VENTANA_DE_FALLOS_EN_SEGUNDOS)" src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php)" -eq 1'
bash $S/verificar.sh codex-idor-throttle-r4b 2 'php vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php'
```

Esperado del rojo: `exit=1` solo si la salida trae `SONDA md5=<md5 de la base> incrementos=0`, `CARGA <ruta real> <md5 de la base>`, `Tests: 1 failed`,
`Failed asserting that two arrays are identical.` y `tests/IntentosDeCredencialDelAltaTest.php:276`.
Cualquier otra salida: `bloqueo.md` con la salida completa y terminar, igual que en la Tarea 1. Después, el árbol y el
índice vuelven a HEAD y los 13 tests del archivo pasan.

## Tarea 3: CHANGELOG

Código: commit `7ea24ee` (ítem en `## [Sin publicar]` → `### Seguridad`).

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r4b 3 'sec=$(awk "/^## \\[Sin publicar\\]/{u=1;next} /^## \\[/{u=0} u && /^### Seguridad/{s=1;next} u && /^### /{s=0} u && s" CHANGELOG.md); printf "%s" "$sec" | grep -qF "preventFilePathTampering()" && printf "%s" "$sec" | grep -qF "RateLimiter::increment"'
bash $S/verificar.sh codex-idor-throttle-r4b 3 'test "$(git -c core.fsmonitor= diff -U0 777ec4640864f10ca0af4fcb36ded09e1782355e -- CHANGELOG.md | grep -c "^+[^+]")" -le 7'
```

## Verificación final

### Paso 1: alcance y escáneres (uno por uno)

Los escáneres aceptan `--base` (comprobado por el arquitecto con `--help`: «--base BASE ref git contra la que se calcula
el diff»). Cualquier salida distinta de 0 (1 = hallazgo alto; otra = error de la herramienta): `bloqueo.md` con la salida y
terminar, sin corregir.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r4b final 'test "$(git -c core.fsmonitor= diff --name-only 777ec4640864f10ca0af4fcb36ded09e1782355e 7ea24ee8e19f87d35ba87858e6b8747998f503b2 | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md src/Filament/Privacidad/SolicitudResource.php src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php "'
bash $S/verificar.sh codex-idor-throttle-r4b final 'git -c core.fsmonitor= diff --quiet 777ec4640864f10ca0af4fcb36ded09e1782355e HEAD -- tests/'
bash $S/verificar.sh codex-idor-throttle-r4b final 'test "$(git -c core.fsmonitor= diff --name-only 7ea24ee8e19f87d35ba87858e6b8747998f503b2 HEAD | LC_ALL=C sort | tr "\n" " ")" = "demo/catalogo/package-lock.json demo/catalogo/package.json package-lock.json package.json "'
bash $S/verificar.sh codex-idor-throttle-r4b final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(git -c core.fsmonitor= status --porcelain -- src/ tests/ CHANGELOG.md)"'
bash $S/verificar.sh codex-idor-throttle-r4b final 'red-team-fuzzer --base 777ec4640864f10ca0af4fcb36ded09e1782355e .'
bash $S/verificar.sh codex-idor-throttle-r4b final 'universal-pattern-detector --with-semgrep --base 777ec4640864f10ca0af4fcb36ded09e1782355e .'
```

### Paso 2: CI del PR #57 en verde

La rama ya está en `origin` con `78946a3`; el constructor no empuja nada. Comandos (uno por vez, con la plantilla):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh codex-idor-throttle-r4b final 'test "$(env -u GH_TOKEN -u GITHUB_TOKEN -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN GH_TOKEN="$(env -u GH_TOKEN -u GITHUB_TOKEN -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN gh auth token --hostname github.com --user muni-graneros)" gh pr view 57 -R Graneros-Municipalidad/laravel-muni-ui --json headRefOid -q .headRefOid)" = "$(git -c core.fsmonitor= rev-parse HEAD)"'
bash $S/verificar.sh codex-idor-throttle-r4b final 'out=$(bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/laravel-muni-ui --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120 2>&1); rc=$?; printf "%s\n" "$out"; printf "ci-github rc=%d\n" "$rc"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qE "^success[[:space:]]+Pint \+ PHPStan \+ Pest[[:space:]]" && printf "%s\n" "$out" | grep -qE "^success[[:space:]]+Catálogo[[:space:]]" && printf "%s\n" "$out" | grep -qE "^success[[:space:]]+Livewire 3[[:space:]]" && printf "%s\n" "$out" | grep -qE "^success[[:space:]]+Secretos \(gitleaks\)[[:space:]]"'
```

`ci-github.sh` espera a que terminen los checks y sale 0 solo si todos están verdes; el comando exige además los cuatro
jobs (`Pint + PHPStan + Pest`, `Catálogo`, `Livewire 3`, `Secretos (gitleaks)`) en `success`. **Excepción a la plantilla, solo para este bloque:** si su `fin` trae `exit=1` y la salida muestra `ci-github rc=0`
(faltan jobs que todavía no se registran), se espera 300 s y se relanza el mismo bloque, hasta 3 lanzamientos en total;
recién al tercero se escribe `bloqueo.md`. Los bloques intermedios `final rojo=0 exit=1` con `ci-github rc=0` que dejen
esos reintentos quedan en `verificacion.txt` y son válidos si un reintento posterior del mismo bloque termina en
`rojo=0 exit=0`. Si sale `ci-github rc=1`, se toma el `<id>` de la URL `/actions/runs/<id>/` de la salida y se corre
`env -u GH_TOKEN -u GITHUB_TOKEN -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN GH_TOKEN="$(env -u GH_TOKEN -u GITHUB_TOKEN -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN gh auth token --hostname github.com --user muni-graneros)" gh run view <id> -R Graneros-Municipalidad/laravel-muni-ui --log-failed`.
Después se escribe `bloqueo.md` con lo que falló y se termina, sin corregir nada (el arquitecto decide). Con `rc` 2, 3, 4
64 o 124 no hay run fallido: `bloqueo.md` directo con la salida, sin `gh run view`. El token nunca se imprime.

## Fuera de alcance

- No tocar `codex-idor-throttle-r3` (su `verificacion.txt` ni su `bloqueo.md`).
- **Bloqueante de la etiqueta 0.24.1** (slug `codex-idor-throttle-r5`, antes de etiquetar; no en este slug): el docblock de `rechazar()` quedó en `CreateSolicitud.php:148-162`, encima del de
  `llavesDeIntentos()`, y `rechazar()` (`:228`) quedó sin documentar; y falta un test de ruta manipulada con
  `solicitante = titular` (campo oculto): `->set('data.solicitante', 'titular')->set('data.acreditacion_path', ['x' => <ruta de otro expediente>])`
  debe dejar `Solicitud::sole()->acreditacion_path === null`, y defensa en profundidad en `rutaDeAcreditacion()`: devolver
  `null` cuando el solicitante es el titular.
- No tocar los slugs viejos `codex-idor-throttle` y `codex-idor-throttle-r2` (ni sus `verificacion.txt`, `.ronda1` o
  `bloqueo.md`), `~/.claude`, el arnés, `verificar.sh`, `proveedores.sh`, ni variables `CARGA_*`.
- No tocar `tests/` ni `.env*`. No cambiar `acreditacion()`, el formato de las llaves, el tope ni la ventana.
- No habilitar workflows ni cambiar ajustes del repo u organización en GitHub.
- Sin push (lo hace el arquitecto), PR, merge ni tag. Sin Docker, suites completas, E2E ni builds locales; sin
  `composer update`/`require`; sin `git add -A`/`git add .`; sin `--no-verify`.
- Nada de `exec()`, `shell_exec()`, `system()`, `passthru()` ni backticks en PHP.

## Fuera de alcance (adicional de r4b)

- No tocar `codex-idor-throttle-r4`: ni su `verificacion.txt` (con el rojo falso), ni su `critica-plan.md` ni su
  `lanzamientos.log`.
- No intentar «arreglar» un rojo que no sale: ni cambiar el test, ni otro archivo de la base, ni reintentar con otro
  comando. Va a `bloqueo.md`.

## Zona sensible: sí

Lo construye **Codex (desde el 10-dic) o sonnet** con el lanzador; **nunca MiniMax**. Revisa otra casa. El tag 0.24.1
queda bloqueado hasta que r4b esté construido y aprobado, y después r5 (`codex-idor-throttle-r5`).

PLAN_LISTO
