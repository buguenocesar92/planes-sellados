# Plan r2 (reescrito tras la revisión 3): operación de las citas de pago. Cerrar la evidencia de CI

Slug: `citas-operacion-r2`. Worktree `/home/cesar/Dev/muni/.worktrees/api-citas-operacion-20261108`, rama
`feature/claude-citas-operacion-20261108`, repo `Graneros-Municipalidad/ferias-api-graneros`. Base de integración:
`323bcfc` (Merge PR #145, `origin/develop` local). HEAD de partida de esta ronda: `d105834`. ZONA SENSIBLE (citas de pago,
contacto de personas, correo masivo): este plan no incluye merge a `develop`.

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10), leyendo los archivos:

1. **Las Tareas 1, 2 y 3 están cumplidas** (`revision-3.md:3-18`). Sus commits son `fc84d0e` (T1), `4db25f4` (fusión de develop, T2) y
   `d105834` (T3). La parte local de la Tarea final también está en verde: PHPStan completo, Pint, los dos escáneres, `diff --check` y alcance.
   **No se rehacen.**

2. **El único ítem [REPETIDO] es la evidencia de CI** (`revision-3.md:22-33`, `revision-2.md:2`). `ci-github.sh … --sha d105834…`
   sale 1. El job «Pint + Pest» cae en el paso `composer audit --no-dev --format=plain` (`.github/workflows/ci.yml:157-158`).
   Ese paso va antes de «Migraciones» (`:160-161`) y de «Pest» (`:163-164`), así que **Pest nunca corrió en CI**
   (`.superpowers/minimax/citas-operacion-r2/compuerta-apagada-20261210.md:3-9`). Los avisos vienen del
   `composer.lock` de develop `323bcfc`: laravel/framework v13.44.1, guzzle 8.6.0, carbon 3.15.1. Esta rama no los
   introduce.

3. **Por qué falló dos veces:** el plan anterior solo decía «esperar a que develop suba las dependencias». La rama nunca
   recibió el lock corregido, así que cada corrida de CI repetía el mismo rojo. Hoy **ya existe el lock corregido** en local:
   - Commit `741433c178701d4c1167040a43c4c52fb4ec33b9`, rama local `bugfix/deps-cve-laravel-1346`, worktree
     `/home/cesar/ai-worktrees/ferias-api-graneros-deps-cve-1210`.
   - Mensaje: «fix(deps): sube laravel 13.46, guzzle 8.7, carbon 3.15.2, laravel/mcp y pdfparser por los avisos de seguridad del 2 al 9-dic».
   - Según `.git/worktrees/ferias-api-graneros-deps-cve-1210/logs/HEAD:3`, su padre es `323bcfc`, la misma base de esta rama.
   - Su plan (`…/deps-cve-1210/plan.md:57,60`) exige que el commit solo toque `composer.lock`, sin cambiar `composer.json` ni el `content-hash`.
   - Esta rama no toca `composer.lock` fuera de la fusión de develop (`compuerta-apagada-20261210.md:5`). Por lo tanto, fusionar `741433c` no
     puede dar conflicto.
   - **Decisión:** la Tarea 4 fusiona `741433c` en la rama, con comprobaciones previas que fallan si algo de lo anterior no
     es cierto. Cuando develop integre esa misma PR, esta fusión queda como no-op. Si develop la reescribe, `composer.lock` es el
     único archivo en juego y se toma el de develop.

4. **El bloque rojo viejo no se puede volver verde.** La compuerta toma el último bloque `rojo=0` de cada par (tarea, comando literal)
   (`~/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:110-150`). El par
   `final` + `bash …/ci-github.sh --repo Graneros-Municipalidad/ferias-api-graneros --sha d105834bd50884233be85b280973c6485603fcce`
   apunta a un SHA cuyo lock tiene los avisos, así que va a salir 1 siempre. Ver «Cambios al plan».

5. **El paso 7 de la Tarea final deja de servir tal cual.** Hoy calcula `m = git rev-list --merges -1 --first-parent HEAD`.
   Después de la Tarea 4, `m` sería la fusión nueva: `m..HEAD` quedaría vacío y los archivos de la Tarea 3 (por ejemplo, el nuevo
   `tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php`) saldrían como ajenos. El comando nuevo fija la fusión de la T2 por su
   hash, `4db25f4`. `git diff 4db25f4 HEAD` ya incluye `composer.lock`.

6. **Menor, no bloquea:** `RutasEstrictasTest.php:15` dice «cincuenta y seis», pero la lista `:19-75` tiene 57 nombres. El desfase de uno
   viene de develop: en `323bcfc` el título dice «cincuenta y una» y la lista tiene 52 (leído en el worktree `deps-cve-1210`,
   `:15-70`). El test compara la lista con las rutas reales, no con el título. Queda fuera de alcance.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es la fusión de un lockfile y la evidencia de CI, sin código nuevo.

## Cambios al plan

- **Tarea 4 nueva:** fusionar `741433c`. Sustituye la instrucción anterior de esperar a develop, que falló dos veces (ítem [REPETIDO]).
- **Paso 7 de la Tarea final:** cambia `$m` por el literal `4db25f4`. El criterio de aceptación no cambia: los archivos que
  difieren de develop siguen siendo solo los de la rama y los de sus tareas. La razón está en el Diagnóstico 5. El par viejo del paso 7 sigue en verde y no se vuelve a correr.
- **Comando de CI fijado de forma literal:** el coordinador lo registra con `--sha "$(git rev-parse HEAD)"`, escrito así, y no con un hash
  pegado. Así cada repetición cae en el mismo par. El par viejo con `--sha d105834…` no se puede volver verde (Diagnóstico 4).
  Por eso la revisión de esta ronda se lanza con `ARQ_COMPUERTA_ENTREGA=0`, igual que la ronda 3
  (`compuerta-apagada-20261210.md:11`). El revisor debe juzgar el **último** bloque `ci-github.sh` de la tarea `final`.
- Ningún criterio de aceptación de las Tareas 1-3 cambia.

## Para el revisor

- El alcance de este plan es `git diff 323bcfc...HEAD` (lo que la rama agrega sobre develop).
- Lo que entra por la fusión de la Tarea 2 (develop) y por la de la Tarea 4 (`composer.lock` de `741433c`, plan `deps-cve-1210`, otra
  ronda) no es obra de este plan.
- De la Tarea 4 solo se revisa que el commit de fusión cambie únicamente `composer.lock` y que el lock sea idéntico al de `741433c`.

## Reglas para el constructor

- Trabaja SOLO en el worktree de arriba y en esta rama. Antes de empezar, corre `bash /home/cesar/Dev/scripts/sesion estado .`,
  `git status` y `git log --oneline -3`.
  - HEAD debe ser `d105834` y el árbol debe estar limpio.
  - Se tolera un archivo sin seguimiento `sistema_test`: no se borra ni se agrega a un commit.
  - Si no se cumple, para y reporta.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación se hace con
  `bash $S/verificar.sh citas-operacion-r2 <N|final> [--rojo] '<comando>'`, nunca con `tee` ni a mano.
  - `verificacion.txt` es de solo anexar: no se edita, no se borra y no se renombra.
  - Las verificaciones van **de a una**, nunca dos `verificar.sh` en paralelo.
  - Si un bloque queda cortado, para y reporta.
- Todo comando de PHP o Composer pasa por `~/bin/carga-segura citas-r2-<algo> -- <cmd>`. Nada de Docker: prohibidos
  `tools/dev/test-aislado.sh`, `make test` y `docker`. No subas `CARGA_MAX_*`.
- Sin atribución a IA. Sin `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH`, ni tocar `core.hooksPath`. Si un hook falla, corrige la causa o para y reporta.
- Prohibido:
  - `git push`, abrir PR, `git reset --hard`, `git rebase`, `git stash`;
  - `composer update`, `composer require`, editar `composer.json`;
  - tocar la rama `bugfix/deps-cve-laravel-1346` o su worktree;
  - lanzar `claude-arquitecto.sh`;
  - editar este plan o `.superpowers/minimax/citas-operacion/`.
- Logs y mensajes de commit sin correos, RUT, nombres ni teléfonos.

## Tarea 1: Commitear la corrección del contacto heredado (revisión 15, ítem 1)

**CUMPLIDA** en `fc84d0e`: rojo y verde registrados y aprobados en `revision-3.md:5`. **No se rehace y no se corre nada de ella.**
Criterio que ya cumple: «usa el contacto antiguo de la inscripción cuando falta el documento privado» y la regresión de
`FirestoreRestOperacionDeCitasTest.php` y `ListaDeAtencionTest.php` (14 casos).

## Tarea 2: Fusionar `323bcfc` (develop) y resolver los seis conflictos

**CUMPLIDA** en `4db25f4` (`revision-3.md:6-9`): `php -l`, PHPStan acotado, ensayo del hook (164 archivos) y paso 8b en verde.
**No se rehace.**

## Tarea 3: Un solo tope del buzón y un solo validador de correo

**CUMPLIDA** en `d105834` (`revision-3.md:10-16`). Quedan cumplidos:
- `CitaDePagoAsignada` y `AvisoMasivoNotificacion` usan `LimitadoPorElBuzon`;
- `elCorreoSePuedeEnviar` está en los tres usos;
- `CorreoValido` y `EnvioDescartadoDeCita` están borrados;
- `GestionCitasPago.php` es idéntico a `323bcfc`;
- `UnSoloCriterioDeCorreoTest.php` hizo su rojo y su verde.

**No se rehace.** Los tests Feature de esta tarea (los reescritos de `RitmoDeCorreoTest`, `AvisoMasivoTest.php:220-236` y la
regresión `CitasPagoApiTest.php:162-178`) los prueba el CI de la Tarea final.

## Tarea 4: Fusionar el lock con los avisos corregidos (`741433c`) para que el CI llegue a Pest

Archivo afectado: solo `composer.lock`, por fusión. No se edita ningún archivo a mano.

**Pasos (en este orden, cada uno de a uno):**

1. **Precondiciones** (si sale distinto de 0, para y reporta; no sigas):
   ```
   bash $S/verificar.sh citas-operacion-r2 4 'test "$(git rev-parse HEAD)" = "$(git rev-parse d105834^{commit})" && test "$(git cat-file -t 741433c178701d4c1167040a43c4c52fb4ec33b9)" = commit && test "$(git rev-parse 741433c178701d4c1167040a43c4c52fb4ec33b9^1)" = "$(git rev-parse 323bcfc^{commit})" && test "$(git diff --name-only 323bcfc 741433c178701d4c1167040a43c4c52fb4ec33b9)" = composer.lock && git diff --quiet 323bcfc HEAD -- composer.lock composer.json && test -z "$(git status --porcelain --untracked-files=no)"'
   ```
   Comprueba cuatro cosas:
   - HEAD es `d105834`;
   - el padre de `741433c` es `323bcfc`;
   - `741433c` solo cambia `composer.lock`;
   - esta rama tiene el lock y el `composer.json` de develop.

2. **Rojo** (el audit de hoy falla igual que en CI; `verificar.sh --rojo` debe salir 0):
   ```
   bash $S/verificar.sh citas-operacion-r2 4 --rojo '~/bin/carga-segura citas-r2-audit -- composer audit --locked --no-dev --format=plain'
   ```
   Si sale distinto de 0, es decir, si el audit pasó o no llegó al servidor de avisos, para y reporta la salida.

3. **Fusión sin commit:**
   `ARQ_PERMITIR_PROVISIONAL=1 git merge --no-ff --no-commit 741433c178701d4c1167040a43c4c52fb4ec33b9`
   - `ARQ_PERMITIR_PROVISIONAL=1` va solo en esta línea. César lo autorizó el 10-dic para las fusiones locales de esta rama
     (`bloqueo-resuelto-20261210.md:34`).
   - Tiene que terminar sin conflictos. Si aparece uno, corre `git merge --abort` y para y reporta.
   - Después, `git diff --cached --name-only` debe mostrar exactamente `composer.lock`.

4. **Commit de la fusión:**
   ```
   ~/bin/carga-segura citas-r2-merge4 -- git commit --no-edit -m "chore(deps): fusiona el lock con los avisos de seguridad corregidos (741433c) para que el CI corra la suite"
   ```
   El hook corre sobre `composer.lock` (sin `.php`). Si falla, para y reporta con la salida.

5. **Sincronizar `vendor/` con el lock nuevo, sin scripts:**
   - Primero `test ! -L vendor`. Si `vendor` es un enlace, para y reporta.
   - Después corre, en orden:
     - `~/bin/carga-segura citas-r2-composer -- composer install --no-interaction --no-progress --no-scripts`
     - `~/bin/carga-segura citas-r2-composer -- composer dump-autoload --no-scripts`
     - `~/bin/carga-segura citas-r2-composer -- php artisan package:discover --ansi`
   - Si falla por red, credenciales o plataforma, para y reporta. No uses `--ignore-platform-req*`.
   - Al final, `git status --porcelain --untracked-files=no` debe quedar vacío.

6. **Verde:** cuatro comandos, uno tras otro, todos deben salir 0.
   - Lo que corre el CI:
     ```
     bash $S/verificar.sh citas-operacion-r2 4 '~/bin/carga-segura citas-r2-audit -- composer audit --locked --no-dev --format=plain'
     ```
   - El commit de fusión solo cambia `composer.lock`, que queda idéntico al de `741433c`, y `composer.json` sigue como en develop:
     ```
     bash $S/verificar.sh citas-operacion-r2 4 'test "$(git rev-list --parents -n1 HEAD | wc -w)" -eq 3 && test "$(git diff --name-only HEAD^1 HEAD)" = composer.lock && test "$(git rev-parse HEAD:composer.lock)" = "$(git rev-parse 741433c178701d4c1167040a43c4c52fb4ec33b9:composer.lock)" && git diff --quiet 323bcfc HEAD -- composer.json'
     ```
   - laravel/framework 13.46 o mayor en el lock:
     ```
     bash $S/verificar.sh citas-operacion-r2 4 '~/bin/carga-segura citas-r2-show -- composer show --locked laravel/framework | grep -E "^versions : \* v13\.(4[6-9]|[5-9][0-9])\."'
     ```
   - Regresión unitaria con el `vendor/` nuevo:
     ```
     bash $S/verificar.sh citas-operacion-r2 4 '~/bin/carga-segura citas-r2-t4 -- ./vendor/bin/pest tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php tests/Unit/Ferias/ListaDeAtencionTest.php --fail-on-incomplete --fail-on-skipped --fail-on-risky'
     ```

**Tests de aceptación**
- Rojo del paso 2: hoy `composer audit --locked --no-dev` sale distinto de 0, con los avisos de laravel/framework, guzzle y carbon.
- Verde del paso 6: el audit sale 0. El commit de fusión toca solo `composer.lock`, igual byte a byte al de `741433c`. Los 3 archivos
  unitarios pasan, con 0 fallos.

**Commit:** el de fusión del paso 4. Es el único commit de esta tarea.

## Tarea final

**Locales (las registra el constructor, en este orden, de a una).** Los comandos 1 a 6 son **idénticos** a los ya registrados, para que su par
se actualice con el `vendor/` nuevo. El 7 es nuevo.

1. `bash $S/verificar.sh citas-operacion-r2 final 'export TMPDIR=/tmp/pest-privado-citas-r2 && mkdir -p "$TMPDIR" && ~/bin/carga-segura citas-r2-final -- ./vendor/bin/pest tests/Unit/Ferias/UnSoloCriterioDeCorreoTest.php tests/Unit/Ferias/FirestoreRestOperacionDeCitasTest.php tests/Unit/Ferias/ListaDeAtencionTest.php tests/Unit/Ferias/NormalizadorInscripcionTest.php --fail-on-incomplete --fail-on-skipped --fail-on-risky'`
2. `bash $S/verificar.sh citas-operacion-r2 final '~/bin/carga-segura citas-r2-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   Es nivel 8, sin baseline. Si la carga no lo deja terminar, para y reporta; no lo acotes.
   Si sale con errores que el lock nuevo provoca en archivos de la rama, para y reporta con la salida; no corrijas código en esta ronda.
3. `bash $S/verificar.sh citas-operacion-r2 final '~/bin/carga-segura citas-r2-pint -- ./vendor/bin/pint --test'`
4. `bash $S/verificar.sh citas-operacion-r2 final 'red-team-fuzzer --base 323bcfc .'`
5. `bash $S/verificar.sh citas-operacion-r2 final 'mkdir -p "$HOME/.cache/citas-operacion-r2/semgrep" && SEMGREP_SETTINGS_FILE="$HOME/.cache/citas-operacion-r2/semgrep/settings.yml" SEMGREP_LOG_FILE="$HOME/.cache/citas-operacion-r2/semgrep/semgrep.log" universal-pattern-detector --base 323bcfc --with-semgrep .'`
   Lectura de la salida:
   - exit 2 es un error de ejecución: para y reporta.
   - exit 1 en un archivo de la rama: para y reporta.
6. `bash $S/verificar.sh citas-operacion-r2 final 'git diff --check 323bcfc...HEAD && test -z "$(git status --porcelain --untracked-files=no)"'`
7. **Alcance, nuevo:**
   ```
   bash $S/verificar.sh citas-operacion-r2 final 'export LC_ALL=C; test -z "$(git diff --name-only 323bcfc HEAD | sort | comm -23 - <( (git diff --name-only fb8114b dddbf70; git diff --name-only 4db25f4 HEAD) | sort -u))"'
   ```
   Si no sale 0, para y reporta la lista. Después, como evidencia:
   `bash $S/verificar.sh citas-operacion-r2 final 'git diff --stat 323bcfc...HEAD'`.

**Del coordinador, no del constructor**, cuando el constructor termine:

1. Push con la cuenta `muni-graneros`: `ARQ_PERMITIR_PROVISIONAL=1 git push origin feature/claude-citas-operacion-20261108`.
   La autorización es la misma del 10-dic. Si no hay PR abierta a `develop`, se abre como borrador.
2. Antes del CI: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh variable get RUNNER_CI -R Graneros-Municipalidad/ferias-api-graneros`.
   Si vale `xeon` y no hay runner `xeon-ci` en línea, para y reporta.
3. Evidencia de CI, en segundo plano y sin otro `verificar.sh` en paralelo. Comando literal, con `$(git rev-parse HEAD)` escrito tal cual:
   ```
   bash $S/verificar.sh citas-operacion-r2 final 'GH_TOKEN="$(gh auth token --user muni-graneros)" bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/ferias-api-graneros --sha "$(git rev-parse HEAD)" --timeout 6600'
   ```
   Debe salir 0, con estos jobs en verde:
   - «Pint + Pest»: Pint, PHPStan, `composer audit`, Migraciones y **Pest completo**;
   - «Reinicio de Redis y worker»;
   - «Trivy»;
   - «Playwright E2E»;
   - «Secretos (gitleaks)».
4. Si sale distinto de 0, anota en `.superpowers/minimax/citas-operacion-r2/bloqueo.md` el job, el paso y las primeras 50 líneas del error:
   - Si el fallo es un test de la rama (`RutasEstrictasTest`, `ApiExigeSegundoFactorTest`, `RitmoDeCorreoTest`, `AvisoMasivoTest`,
     `CitasPagoApiTest`), se replanifica con ese nombre de test.
   - Si el fallo se reproduce en develop (`gh run list --branch develop`), es preexistente y se reporta.
5. Solo con ese bloque en 0: `ARQ_COMPUERTA_ENTREGA=0 bash $S/claude-arquitecto.sh revisar citas-operacion-r2`. El motivo está en «Cambios al plan».
   Antes, deja una nota de una línea en `.superpowers/minimax/citas-operacion-r2/compuerta-apagada-r4.md` que diga que el par
   `--sha d105834…` es irrecuperable y que el par vigente es el del comando literal de arriba.
6. Zona sensible: después hace falta el `confirmar` de otra casa.

**Lanzamiento del constructor:** si el arnés encadena `revisar` al terminar `minimax-construye.sh`, esa revisión saldrá CAMBIOS
porque todavía falta el bloque de CI. **Es esperado.** El coordinador hace los pasos 1 a 6 de arriba y vuelve a lanzar `revisar`.

## Fuera de alcance

- Revisar o cambiar el bump de dependencias: es de la ronda `deps-cve-1210`, que lleva su propia PR a develop. Aquí solo se fusiona su commit.
- Cambiar el contrato de develop sobre la dirección inválida en «Asignar citas» (no deja fila en `voucher_envios`).
- Cambiar `correos_por_minuto` (25) u `horas_reintento_correo` (12).
- El desfase de uno en el título de `RutasEstrictasTest.php:15`: viene de develop y la aserción real es la lista.
- Corregir código si PHPStan o Pest fallan por el lock nuevo: se reporta y se replanifica.
- El panel `venta-puestos`, programar `ferias:retencion`, `.github/` (lo lleva la PR #146) y todo lo que el plan `citas-operacion` dejó fuera.
- Merge de la PR a `develop`: zona sensible, pendiente de `confirmar` de otra casa.

PLAN_LISTO
