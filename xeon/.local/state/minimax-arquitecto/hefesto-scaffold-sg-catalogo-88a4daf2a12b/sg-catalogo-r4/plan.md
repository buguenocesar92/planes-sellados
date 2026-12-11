# Plan sg-catalogo-r4: cerrar las objeciones reales de Codex a r3 (PR #203)

Repo `buguenocesar92/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo` ·
rama `feature/servicios-gestionados-catalogo`, PR real **#203** a `develop` (cabeza remota todavía en `4b4f6734`: los
cuatro commits de r3 no se han empujado).

**Constructor: sonnet (usa gh; regla transitoria 3-dic).** MiniMax no construye este plan. El constructor no usa `gh`
ni red: `gh`, push y PR son solo del coordinador (sección Cierre).

**Actualización 3-dic (orden de César vía Brain): construye CODEX** (`codex exec -s workspace-write … < /dev/null`), no sonnet; sonnet solo si Codex no tiene cuota, declarado en el informe. Codex corre sin red: todo paso con `gh`, `push` o red lo ejecuta el coordinador, no el constructor. Revisa Gemini (Copilot no cuenta como otra casa frente a Codex).

## Precondición (literal; si sale distinto de 0, no se ejecuta nada del plan)

```bash
cd /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo && test "$(git rev-parse HEAD)" = 8d07390f16aacab52c37c28e2a544008671d0829 && test "$(git branch --show-current)" = feature/servicios-gestionados-catalogo && test -z "$(git status --short)" || { echo "árbol distinto de 8d07390f: no ejecutar el plan"; exit 1; }
```

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todo el plan.

Insumos: plan `.superpowers/minimax/sg-catalogo-r3/plan.md`; crítica
`.superpowers/minimax/sg-catalogo-r3-postcritica/critica-codex.txt` (último bloque `codex`); triage
`/home/cesar/Dev/reports/personal/hefesto-critica-codex-posthoc-20261203.md` (sección sg-catalogo-r3).

## Diagnóstico (verificado por el arquitecto el 3-dic sobre 8d07390f)

Estado: `git log --oneline 4b4f6734..HEAD` = `c4c19352` (test fábrica), `714c8912` (fix HasFactory), `0b674233`
(quita el caso de `presets/`), `8d07390f` (`toEqual` en la segunda sincronización). Árbol limpio. La verificación local
de r3 está en `.superpowers/minimax/sg-catalogo-r3/verificacion.txt` (rojos T1/T2 y C1 en `exit=1`, verdes en `exit=0`,
final `55 passed`). Faltan la evidencia remota (C3-C5) y las objeciones reales:

- **O2. La verificación de T1 no obliga al trait.** El código ya está: `app/Models/ServicioCatalogo.php:12`
  (`use Database\Factories\ServicioCatalogoFactory;`), `:13` (`use Illuminate\Database\Eloquent\Factories\HasFactory;`),
  `:56` (`/** @use HasFactory<ServicioCatalogoFactory> */`) y `:57` (`use HasFactory;`). Falta el candado: r3
  (`plan.md:181-185`) solo corría tests, PHPStan y contaba 5 líneas. **Tarea 1** agrega el grep de los literales, con
  rojo contra el blob de `4b4f6734` (sin trait).
- **O3. `CatalogoApiContratoTest` promete más de lo que prueba.** `tests/Unit/Servicios/CatalogoApiContratoTest.php:19`
  se titula «…con token, segundo factor y sin caché», pero `:20-27` solo busca `headless.token` y que la ruta venga
  después. Los nombres reales están en `routes/api.php:46`:
  `Route::middleware([RequestContextMiddleware::class, 'headless.token', 'mfa', 'sin-cache'])`, y la ruta en `:52`
  (`Route::get('/catalogo/servicios', …)->name('catalogo.servicios')`), cerrada por `});` en `:59`. Ojo: `'mfa'` y
  `'sin-cache'` aparecen antes en `:26` (grupo de onboarding) y `'mfa'` en `:38` y `:70`; un `strpos` global daría verde
  falso. Hay que leer **la lista del grupo que contiene la ruta**: el último `Route::middleware([` antes de la ruta,
  hasta su primer `])`. El arquitecto probó esa lógica con `php` sobre el archivo real y dos mutaciones (sin `'mfa'`,
  sin `'sin-cache'`): real = los tres presentes y cierre después de la ruta; cada mutación pierde exactamente su
  middleware. `tests/Unit` no arranca la app (`tests/Pest.php:16-18` extiende `TestCase` solo en `Feature` y
  `Generador`), así que el test sigue leyendo la fuente. **Tarea 2**.
- **O4. T3 de r3 no tiene verificación de conducta local.** Correcto: `SincronizarServiciosTest` usa base y el Xeon no
  lleva carga. Lo corre el job «Pint + Pest» (`.github/workflows/ci.yml:24` nombre, `:181-189` paso `Pest` =
  `php -d memory_limit=1G ./vendor/bin/pest`, suite completa). verde-pr3 exige ese job en `pass`, y además
  `pasa-en-ci.sh` (C3) exige en su log `PASS  Tests\Feature\Servicios\SincronizarServiciosTest` y
  `✓ it una segunda corrida no toca las filas que no cambiaron` (formato comprobado en el log del job 143310128835:
  `   PASS  Tests\Unit\Servicios\CatalogoApiContratoTest` / `  ✓ it el contrato OpenAPI …` / `  ⨯ it una segunda
  corrida no toca las filas que no cambiaron`).
- **O5. `rojo-pr.sh` de r3 sumaba los logs de todos los runs fallidos del SHA** (`sg-catalogo-r3/rojo-pr.sh:48-55`).
  El de r4 (`.superpowers/minimax/sg-catalogo-r4/rojo-pr.sh`, escrito por el arquitecto) recibe `<run_id>` y
  `"<job exacto>"`, exige `headSha = <sha40>`, run `completed/failure`, `<sha40>` entre los commits del PR, exactamente un
  job con ese nombre y en `failure`, y analiza solo `gh run view --job <id> --log-failed`. Run 46837699789 = workflow
  `CI`, `headSha 4b4f6734…`, jobs: `Pint + Pest` 143310128835 **failure**, `Secretos (gitleaks)`, `Playwright E2E`,
  `Trivy (vulnerabilidades)` success. Revalidación en seco (3-dic): con las 5 clases y los 3 literales →
  `Resumen: 25 failed, 2 risky, 6 skipped, 1583 passed (9866 assertions)` … `ROJO DEMOSTRADO`, exit 1. Controles: job
  `Trivy (vulnerabilidades)` → `NO DEMOSTRADO: el job 'Trivy (vulnerabilidades)' (143310129343) terminó en 'success'`,
  exit 0; SHA 8d07390f → `NO DEMOSTRADO: el run 46837699789 es de 4b4f6734…, no de 8d07390f…`, exit 0; 4 clases →
  `SOBRAN (fallan y no se esperaban): LosTestsDelGeneradorNoViajanTest`, exit 0. (El primer borrador tardaba minutos:
  `${log//[[:space:]]/}` sobre el log entero es cuadrático en bash; ya usa `grep -q "[^[:space:]]"`.) **Tarea 3**.
- **O6. C4/C5 de r3 con marcadores `<PR_ROJO>`/`<SHA>`.** r4 captura `SHA_*`, `PR_*` y `RUN_*` en variables con
  `test -n` / regex antes de usarlas (Cierre C4, C5).
- **O7. C0/C2/C6 sin salida esperada.** r4 la declara en cada paso C.
- **Literal de verde-pr3 del encargo.** `_planes-respaldo/verde-pr3.sh:4` hace `repo=buguenocesar92/$3`; con
  `$3 = buguenocesar92/hefesto-scaffold` el eco (`VERDE_PR3_ECO=1`) sale `-R buguenocesar92/buguenocesar92/hefesto-scaffold`
  y fallaría siempre. El plan pasa `hefesto-scaffold` como tercer argumento.
- **Escáneres.** Contra `--base 4b4f6734` el detector analiza 1 archivo y contra `HEAD` 0. Se usa la base del PR,
  `9716b670da5d699b101d9a75508474e79f96e63f` (= `git merge-base HEAD 9716b670` = `4b4f6734^2`, develop fusionado):
  `universal-pattern-detector` → `17 archivos analizados`, `0 ALTO, 0 MEDIO, 2 BAJO`; `red-team-fuzzer` →
  `45 archivos analizados`, `0 ALTO, 0 MEDIO`, exit 0.

### Arneses del carril (escritos por el arquitecto; el constructor no los toca)

Fuera del repo (`.gitignore:54` ignora `.superpowers/`). Se fijan por hash; toda verificación que los use empieza por
este chequeo (bloque `HASHES`):

```bash
printf "%s  %s\n" ba86209d2d7057a077aa2b99c1a419cec12d35b11d89eeedc8952acf2d2a9e31 .superpowers/minimax/sg-catalogo-r4/rojo-pr.sh c6ea502cdfce79e44779169b337aaede08e1710a399a33dd53c4ba1587177a96 .superpowers/minimax/sg-catalogo-r4/rojo-mutacion.sh d234d3812880f4aa3d590adcaeaf53e87bddef2faf9cf51b03fd4d1e6f48ed4e .superpowers/minimax/sg-catalogo-r4/pasa-en-ci.sh | sha256sum -c --quiet
```

- `rojo-pr.sh <pr> <sha40> <run_id> "<job>" <Clase>... [-- <literal>...]`: rojo remoto; sale 1 solo si quedó demostrado.
- `rojo-mutacion.sh <mfa|sin-cache>`: quita ese middleware de `routes/api.php:46`, corre
  `CatalogoApiContratoTest` con `--fail-on-incomplete --fail-on-skipped` y restaura `routes/api.php` desde HEAD (trap);
  exige `routes/api.php` limpio al empezar y al terminar; sale 1 solo con `Tests: 1 failed, 2 passed`, el caso
  `vive dentro del grupo` y el motivo `contains "'<middleware>'"`.
- `pasa-en-ci.sh <run_id> "<job>" <sha40> <Clase> "<caso>"...`: verde remoto de un caso; sale 0 solo si el run es de
  ese SHA y `completed/success`, el job es único y `success`, y el log trae `PASS … <Clase>` y `✓ <caso>` (ni `FAIL`
  ni `- <caso>`). Control en seco contra el run rojo: `NO VERDE: run 46837699789 en completed/failure`, exit 1.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son una aserción de test más precisa sobre la fuente de las rutas y
  candados de verificación; no hay variación de comportamiento ni acoplamiento que lo justifique.

## Datos de cliente: no

Razón: solo se tocan un test unitario que lee `routes/api.php` y verificaciones sobre código y logs de CI del propio
repo; los tests del catálogo usan fichas ficticias. No se lee ni se mueve ningún dato de persona ni de cliente.

## Docker permitido

**No.** Docker prohibido (`docker`, `docker compose`, `podman`, `nerdctl`).

## Reglas del constructor (valen en todas las tareas)

- Orden: Tarea 1 → Tarea 2 → verificación final. La Tarea 3 y el Cierre son del coordinador.
- **Regla de seguridad:** prohibido Docker; prohibido leer `.env*` o variables `*_PASSWORD`, `*_TOKEN`, `*_KEY`,
  `*_SECRET`; prohibido inspeccionar procesos, contenedores o servicios ajenos (`docker ps`, `/proc/*/environ`, `ps e`,
  `systemctl show`); prohibido `gh`, `git push`, PR, merge, rebase, `git stash` o cambio de rama: **solo esta rama**.
  Prohibido `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify` y `core.hooksPath` (nunca `-c core.hooksPath=/dev/null`).
  Datos de prueba ficticios.
- **`verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`.** Prohibido editar cualquier archivo bajo
  `.superpowers/` salvo `.superpowers/minimax/sg-catalogo-r4/reporte.md` y `bloqueo.md`; prohibido tocar los arneses
  (`*.sh` del carril), `.superpowers/minimax/sg-catalogo*/` de otros carriles y `~/.local/state`. Si `verificacion.txt`
  tiene un bloque `VERIFICAR inicio` sin su `fin`, no lo toques: `bloqueo.md` con la línea y parar.
- **Nada de carga en el Xeon:** en local solo los comandos literales del plan. Prohibido Pest con base (cualquier test
  con `RefreshDatabase`, incluido `SincronizarServiciosTest`), la suite completa, `tools/dev/test-aislado.sh`,
  `~/bin/carga-segura`, PHPStan o Pint sobre el repo entero y `composer install`.
- Commits: `git -c core.fsmonitor=false commit --only -m "<asunto exacto>" -m "<porqué>" -- <rutas>`, en español y
  **sin ninguna atribución a IA** (ni `Co-Authored-By`). El pre-commit del repo (Pint/PHPStan sobre lo staged) se
  tolera; si falla, se corrige lo que señala.
- Toda verificación con `bash $S/verificar.sh sg-catalogo-r4 <N|final> [--rojo] '<cmd>'`, desde la raíz del worktree,
  **tal cual está escrita**. Pest siempre con `--fail-on-incomplete --fail-on-skipped` y exigiendo
  `Tests: +N passed \([1-9][0-9]* assertions\)`; ningún verde con `(0 assertions)`. Si un rojo sale `exit=0` o un verde
  distinto de 0: `bloqueo.md` con la salida literal y parar.

## Tarea 1: candado de `HasFactory` en `ServicioCatalogo` (solo verificación, sin commit)

Archivo: `app/Models/ServicioCatalogo.php` (no se edita; el código ya está desde `714c8912`).

### 1.1 Rojo: el candado falla contra el modelo sin trait (blob de 4b4f6734)

```bash
bash $S/verificar.sh sg-catalogo-r4 1 --rojo 'chk() { command grep -qxF "use Database\Factories\ServicioCatalogoFactory;" <<<"$1" && command grep -qxF "use Illuminate\Database\Eloquent\Factories\HasFactory;" <<<"$1" && command grep -qxF "    /** @use HasFactory<ServicioCatalogoFactory> */" <<<"$1" && test "$(command grep -cxF "    use HasFactory;" <<<"$1")" = 1; }; c="$(git show 4b4f673447195fc2a9a30c98fc75c0d3333159de:app/Models/ServicioCatalogo.php)" || exit 0; command grep -qF "class ServicioCatalogo extends Model" <<<"$c" || exit 0; if chk "$c"; then echo "el modelo de 4b4f6734 ya pasaba el candado: rojo inválido"; exit 0; fi; echo "SIN_HASFACTORY_EN_4b4f6734"; exit 1'
```

Esperado: `SIN_HASFACTORY_EN_4b4f6734`, `exit=1` (rojo válido).

### 1.2 Verde: los tres literales (más el docblock) en HEAD, el diff exacto y la fábrica en uso

```bash
bash $S/verificar.sh sg-catalogo-r4 1 'chk() { command grep -qxF "use Database\Factories\ServicioCatalogoFactory;" <<<"$1" && command grep -qxF "use Illuminate\Database\Eloquent\Factories\HasFactory;" <<<"$1" && command grep -qxF "    /** @use HasFactory<ServicioCatalogoFactory> */" <<<"$1" && test "$(command grep -cxF "    use HasFactory;" <<<"$1")" = 1; }; chk "$(cat app/Models/ServicioCatalogo.php)" && test "$(git diff --numstat 4b4f673447195fc2a9a30c98fc75c0d3333159de HEAD -- app/Models/ServicioCatalogo.php | cut -f1,2)" = "$(printf "5\t0")" && ! command grep -qE "function +factory *\(" app/Models/ServicioCatalogo.php && echo TAREA_1_LITERALES_OK'
bash $S/verificar.sh sg-catalogo-r4 1 'o="$(./vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Feature/Servicios/FabricaDelCatalogoTest.php 2>&1)"; rc=$?; printf "%s\n" "$o" | tail -4; test "$rc" = 0 && command grep -qE "Tests: +2 passed \([1-9][0-9]* assertions\)" <<<"$o" && ! command grep -qE "SQLSTATE|\(0 assertions\)" <<<"$o"'
```

Esperado: `TAREA_1_LITERALES_OK`, `exit=0`; `Tests:    2 passed (N assertions)` con N ≥ 1, `exit=0`. (El `! … function factory(`
cierra la alternativa de un `factory()` estático propio que mencionó Codex.)

## Tarea 2: `CatalogoApiContratoTest` asierta `mfa` y `sin-cache` en el grupo de la ruta

Archivo exacto: `tests/Unit/Servicios/CatalogoApiContratoTest.php`. Nada más cambia (ni `routes/api.php` ni
producción).

### 2.1 Cambio (literal)

Reemplazar el bloque completo de las líneas 19-28 (desde `it('la ruta del catálogo vive dentro del grupo con token,
segundo factor y sin caché', function (): void {` hasta su `});`) por:

```php
it('la ruta del catálogo vive dentro del grupo con token, segundo factor y sin caché', function (): void {
    $rutas = fuenteDelCatalogoApi('routes/api.php');
    $ruta = strpos($rutas, "'/catalogo/servicios'");
    expect($ruta)->not->toBeFalse();

    // 'mfa' y 'sin-cache' aparecen también en otros grupos del archivo: se mira solo la
    // lista del grupo que contiene la ruta, es decir, el último `Route::middleware([`
    // antes de ella, hasta su primer `])`. Ese grupo tiene que cerrarse después de la ruta.
    $inicio = strrpos(substr($rutas, 0, (int) $ruta), 'Route::middleware([');
    expect($inicio)->not->toBeFalse();
    $middlewares = substr($rutas, (int) $inicio, (int) strpos($rutas, '])', (int) $inicio) - (int) $inicio);

    expect($middlewares)->toContain("'headless.token'")
        ->and($middlewares)->toContain("'mfa'")
        ->and($middlewares)->toContain("'sin-cache'")
        ->and(strpos($rutas, '});', (int) $inicio))->toBeGreaterThan($ruta)
        ->and($rutas)->toContain("->name('catalogo.servicios')");
});
```

No commitear todavía: primero los rojos.

### 2.2 Rojo por mutación (con el cambio en el árbol, sin commit)

```bash
bash $S/verificar.sh sg-catalogo-r4 2 --rojo 'printf "%s  %s\n" c6ea502cdfce79e44779169b337aaede08e1710a399a33dd53c4ba1587177a96 .superpowers/minimax/sg-catalogo-r4/rojo-mutacion.sh | sha256sum -c --quiet || exit 0; command grep -qF "toContain(\"'"'"'mfa'"'"'\")" tests/Unit/Servicios/CatalogoApiContratoTest.php || exit 0; bash .superpowers/minimax/sg-catalogo-r4/rojo-mutacion.sh mfa'
bash $S/verificar.sh sg-catalogo-r4 2 --rojo 'printf "%s  %s\n" c6ea502cdfce79e44779169b337aaede08e1710a399a33dd53c4ba1587177a96 .superpowers/minimax/sg-catalogo-r4/rojo-mutacion.sh | sha256sum -c --quiet || exit 0; command grep -qF "toContain(\"'"'"'sin-cache'"'"'\")" tests/Unit/Servicios/CatalogoApiContratoTest.php || exit 0; bash .superpowers/minimax/sg-catalogo-r4/rojo-mutacion.sh sin-cache'
```

Esperado en cada uno: `Tests:    1 failed, 2 passed (…)`, una línea `FAILED … vive dentro del grupo…`, una con
`contains "'mfa'"` (o `contains "'sin-cache'"`), `ROJO DEMOSTRADO (mfa)` / `ROJO DEMOSTRADO (sin-cache)`, `exit=1`.
Después de cada uno `git diff --quiet -- routes/api.php` (lo exige el script). Si sale `NO DEMOSTRADO`: `bloqueo.md`.

### 2.3 Commit

`git -c core.fsmonitor=false commit --only -m "test(servicios): la ruta del catálogo exige mfa y sin-cache en su grupo" -m "El caso decía probar token, segundo factor y sin caché, pero solo buscaba headless.token. 'mfa' y 'sin-cache' aparecen en otros grupos de routes/api.php: se lee la lista del grupo que contiene la ruta. Objeción 3 de Codex a sg-catalogo-r3." -- tests/Unit/Servicios/CatalogoApiContratoTest.php`

### 2.4 Verde

```bash
bash $S/verificar.sh sg-catalogo-r4 2 'o="$(./vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Unit/Servicios 2>&1)"; rc=$?; printf "%s\n" "$o" | tail -4; test "$rc" = 0 && command grep -qE "Tests: +37 passed \([1-9][0-9]* assertions\)" <<<"$o" && ! command grep -qF "(0 assertions)" <<<"$o"'
bash $S/verificar.sh sg-catalogo-r4 2 './vendor/bin/pint --test tests/Unit/Servicios/CatalogoApiContratoTest.php && test "$(git log -1 --format=%s)" = "test(servicios): la ruta del catálogo exige mfa y sin-cache en su grupo" && test "$(git rev-parse HEAD~1)" = 8d07390f16aacab52c37c28e2a544008671d0829 && test "$(git diff --name-only HEAD~1 HEAD)" = tests/Unit/Servicios/CatalogoApiContratoTest.php && git diff --quiet 8d07390f16aacab52c37c28e2a544008671d0829 HEAD -- routes/api.php app && test -z "$(git status --short)" && ! git log -1 --format=%B | command grep -qi "co-authored-by" && echo TAREA_2_OK'
```

Esperado: `Tests:    37 passed (N assertions)`, `exit=0`; `TAREA_2_OK`, `exit=0`.

## Tarea 3 (coordinador, antes de construir): rojo remoto de D1-D3 revalidado con un único run y job

Solo lee GitHub (`gh` cuenta personal `buguenocesar92`). No depende de Actions ni de la cabeza actual del PR.

```bash
bash $S/verificar.sh sg-catalogo-r4 3 --rojo 'printf "%s  %s\n" ba86209d2d7057a077aa2b99c1a419cec12d35b11d89eeedc8952acf2d2a9e31 .superpowers/minimax/sg-catalogo-r4/rojo-pr.sh | sha256sum -c --quiet || exit 0; bash .superpowers/minimax/sg-catalogo-r4/rojo-pr.sh 203 4b4f673447195fc2a9a30c98fc75c0d3333159de 46837699789 "Pint + Pest" CatalogoServiciosApiTest EstadoEfectivoTest ServicioCatalogoPanelTest SincronizarServiciosTest LosTestsDelGeneradorNoViajanTest -- "Call to undefined method App\Models\ServicioCatalogo::factory()" "SincronizarServiciosTest.php:138" "CatalogoApiContratoTest.php lee presets/"'
bash $S/verificar.sh sg-catalogo-r4 3 'R=.superpowers/minimax/sg-catalogo-r4/rojo-pr.sh; o1="$(bash $R 203 4b4f673447195fc2a9a30c98fc75c0d3333159de 46837699789 "Trivy (vulnerabilidades)" SincronizarServiciosTest)"; r1=$?; o2="$(bash $R 203 8d07390f16aacab52c37c28e2a544008671d0829 46837699789 "Pint + Pest" SincronizarServiciosTest)"; r2=$?; o3="$(bash $R 203 4b4f673447195fc2a9a30c98fc75c0d3333159de 46837699789 "Pint + Pest" CatalogoServiciosApiTest EstadoEfectivoTest ServicioCatalogoPanelTest SincronizarServiciosTest)"; r3=$?; printf "%s\n" "$o1" "$o2" "$o3"; test "$r1$r2$r3" = 000 && command grep -qF "NO DEMOSTRADO: el job" <<<"$o1" && command grep -qF "NO DEMOSTRADO: el run 46837699789 es de 4b4f673447195fc2a9a30c98fc75c0d3333159de" <<<"$o2" && command grep -qF "SOBRAN (fallan y no se esperaban): LosTestsDelGeneradorNoViajanTest" <<<"$o3" && echo CONTROLES_ROJO_PR_OK'
```

Esperado: el primero `ROJO DEMOSTRADO`, `exit=1` (con `Resumen: 25 failed, 2 risky, 6 skipped, 1583 passed`); el
segundo `CONTROLES_ROJO_PR_OK`, `exit=0`.

## Verificación final (constructor)

```bash
bash $S/verificar.sh sg-catalogo-r4 final 'o="$(./vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Unit/Servicios tests/Feature/Servicios/CompuertaConFechaFuturaTest.php tests/Feature/Servicios/FabricaDelCatalogoTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php 2>&1)"; rc=$?; printf "%s\n" "$o" | tail -4; test "$rc" = 0 && command grep -qE "Tests: +55 passed \([1-9][0-9]* assertions\)" <<<"$o" && ! command grep -qE "SQLSTATE|\(0 assertions\)" <<<"$o"'
bash $S/verificar.sh sg-catalogo-r4 final 'o="$(red-team-fuzzer --base 9716b670da5d699b101d9a75508474e79f96e63f /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo 2>&1)"; rc=$?; printf "%s\n" "$o" | head -30; command grep -qE "· [1-9][0-9]* archivos analizados" <<<"$o" || { echo "0 archivos analizados: evidencia vacía"; exit 1; }; exit "$rc"'
bash $S/verificar.sh sg-catalogo-r4 final 'o="$(universal-pattern-detector --with-semgrep --base 9716b670da5d699b101d9a75508474e79f96e63f /home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo 2>&1)"; rc=$?; printf "%s\n" "$o" | head -40; command grep -qE "· [1-9][0-9]* archivos analizados" <<<"$o" || { echo "0 archivos analizados: evidencia vacía"; exit 1; }; exit "$rc"'
bash $S/verificar.sh sg-catalogo-r4 final 'printf "%s  %s\n" ba86209d2d7057a077aa2b99c1a419cec12d35b11d89eeedc8952acf2d2a9e31 .superpowers/minimax/sg-catalogo-r4/rojo-pr.sh c6ea502cdfce79e44779169b337aaede08e1710a399a33dd53c4ba1587177a96 .superpowers/minimax/sg-catalogo-r4/rojo-mutacion.sh d234d3812880f4aa3d590adcaeaf53e87bddef2faf9cf51b03fd4d1e6f48ed4e .superpowers/minimax/sg-catalogo-r4/pasa-en-ci.sh | sha256sum -c --quiet && test -z "$(git status --short)" && test "$(git rev-list --count 8d07390f16aacab52c37c28e2a544008671d0829..HEAD)" = 1 && test "$(git branch --show-current)" = feature/servicios-gestionados-catalogo && echo ARBOL_LIMPIO'
```

Esperado: `Tests:    55 passed (N assertions)` (37 + 10 + 2 + 6), `exit=0`; `red-team-fuzzer` con
`Alcance: diff contra 9716b670da5d · ≥45 archivos analizados`, `0 ALTO`, `exit=0`; el detector con
`≥17 archivos analizados`, `0 ALTO`, `exit=0`; `ARBOL_LIMPIO`, `exit=0`. Después, `reporte.md` del carril: el commit,
las salidas de los rojos y que la evidencia remota queda al coordinador. Sin push.

## Cierre (coordinador)

Desde `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo`, cuenta personal de `gh` (`buguenocesar92`, nunca
`gh auth switch`), un CI a la vez. El push del coordinador usa `SKIP_PREPUSH_TESTS=1` porque el Xeon no lleva carga y
el CI remoto es la prueba; el constructor nunca lo usa. `REPO=buguenocesar92/hefesto-scaffold`.

- **C0. Sellar** con HEAD = 8d07390f:
  `bash $S/claude-arquitecto.sh sellar sg-catalogo-r4`.
  Esperado: `exit=0` y la última línea `SELLADO: …/sg-catalogo-r4/plan.md (base 8d07390f16aacab52c37c28e2a544008671d0829)`.
  Salida 2 = `PLAN OBJETADO` (corregir el plan y re-sellar); otra = sin crítica, no se sella.
- **C1. Tarea 3** (los dos comandos de arriba). Esperado: `fin tarea=3 rojo=1 exit=1` y `fin tarea=3 rojo=0 exit=0`
  en `verificacion.txt`.
- **C2. Construir** con constructor Claude headless, `CONSTRUCTOR_MODELO=sonnet` (nunca `minimax-construye.sh` con
  MiniMax). Esperado al terminar: `git rev-list --count 8d07390f..HEAD` = 1 con el asunto de la Tarea 2; en
  `verificacion.txt`, `fin tarea=1 rojo=1 exit=1`, dos `fin tarea=1 rojo=0 exit=0`, dos `fin tarea=2 rojo=1 exit=1`, dos
  `fin tarea=2 rojo=0 exit=0` y cuatro `fin tarea=final rojo=0 exit=0`; existe `reporte.md`; no existe `bloqueo.md`.
  Comprobación: `command grep -c "### VERIFICAR fin tarea=final rojo=0 exit=0" .superpowers/minimax/sg-catalogo-r4/verificacion.txt` ≥ 4
  y `test ! -e .superpowers/minimax/sg-catalogo-r4/bloqueo.md`.
- **C3. Verde en el PR real** (solo si GitHub Actions de la cuenta personal arranca jobs; hoy puede seguir frenado por
  facturación):

  ```bash
  SHA_PR="$(git rev-parse HEAD)"; test -n "$SHA_PR" || exit 1
  SKIP_PREPUSH_TESTS=1 git push origin feature/servicios-gestionados-catalogo
  bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr3.sh sg-catalogo-r4 final hefesto-scaffold 203 "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "Política de workflows"
  RUN_PR="$(gh run list -R "$REPO" --workflow ci.yml --commit "$SHA_PR" --json databaseId,conclusion -q '[.[] | select(.conclusion=="success")][0].databaseId')"; [[ "$RUN_PR" =~ ^[0-9]+$ ]] || exit 1
  bash $S/verificar.sh sg-catalogo-r4 final "bash .superpowers/minimax/sg-catalogo-r4/pasa-en-ci.sh $RUN_PR \"Pint + Pest\" $SHA_PR SincronizarServiciosTest \"it una segunda corrida no toca las filas que no cambiaron\""
  ```

  (Tercer argumento de verde-pr3 = `hefesto-scaffold`: el script antepone `buguenocesar92/`; ver Diagnóstico.)
  Esperado: verde-pr3 `exit=0` en `verificacion.txt` (cabeza del PR = HEAD, todos los buckets `pass|skipping`, los seis
  jobs en `pass`); `pasa-en-ci.sh` → `PASS SincronizarServiciosTest`, `✓ it una segunda corrida …`,
  `VERDE DEMOSTRADO`, `exit=0`. Si verde-pr3 sale ≠ 0 por defectos nuevos, no se sigue: r5. **Si Actions no arranca
  jobs (facturación), C3-C5 quedan PENDIENTES**: se anota en `reporte.md` («PENDIENTE: Actions bloqueado por
  facturación», con la salida literal de `gh pr checks 203 -R $REPO`) y el carril no se da por cerrado.
- **C4. Rojo remoto de D1 de r2 (fecha futura)**, solo con C3 en verde. Rama `test/sg-catalogo-r4-rojo` = HEAD más un
  commit que revierte solo el código de producción de `b28016c005c7c0fb75ec6bc6beb52dcfac31517d`:

  ```bash
  R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo; W=/home/cesar/ai-worktrees/sgcat4-rama-rojo; F=app/Models/ServicioCatalogo.php
  git -C "$R" worktree add -q --detach "$W" HEAD || exit 1
  cp -al "$R/vendor" "$W/vendor" || exit 1
  git -C "$R" show b28016c005c7c0fb75ec6bc6beb52dcfac31517d -- "$F" | git -C "$W" apply -R --reject   # sale 1: el hunk 1 (import) se rechaza, 2 y 3 entran
  test -f "$W/$F.rej" && ! command grep -q compuertaProbada "$W/$F" || { echo "revert inesperado"; exit 1; }
  sed -i '/^use Carbon\\CarbonInterface;$/d' "$W/$F" && unlink "$W/$F.rej"
  (cd "$W" && php -l "$F" && ./vendor/bin/pest --colors=never --list-tests >/dev/null) || exit 1
  git -C "$W" -c core.fsmonitor=false commit -q --only -m "test(sg-catalogo-r4): rama de rojo remoto D1, no se fusiona" -m "Revierte solo el código de b28016c0 sobre la rama con HasFactory: CompuertaConFechaFuturaTest tiene que fallar en el CI y nada más." -- "$F"
  git -C "$R" branch test/sg-catalogo-r4-rojo "$(git -C "$W" rev-parse HEAD)"
  git -C "$R" worktree list --porcelain | command grep -qx "worktree $W" && git -C "$R" worktree remove --force "$W"; git -C "$R" worktree prune
  ```

  ```bash
  bash $S/verificar.sh sg-catalogo-r4 final 'git rev-parse --verify -q refs/heads/test/sg-catalogo-r4-rojo >/dev/null && test "$(git rev-parse test/sg-catalogo-r4-rojo^)" = "$(git rev-parse HEAD)" && test "$(git diff --name-only HEAD test/sg-catalogo-r4-rojo)" = app/Models/ServicioCatalogo.php && test "$(git diff b28016c005c7c0fb75ec6bc6beb52dcfac31517d HEAD -- app/Models/ServicioCatalogo.php | command grep -E "^[-+][^-+]" | sort)" = "$(git diff b28016c005c7c0fb75ec6bc6beb52dcfac31517d^ test/sg-catalogo-r4-rojo -- app/Models/ServicioCatalogo.php | command grep -E "^[-+][^-+]" | sort)" && ! git show test/sg-catalogo-r4-rojo:app/Models/ServicioCatalogo.php | command grep -qE "compuertaProbada|CarbonInterface" && git show test/sg-catalogo-r4-rojo:app/Models/ServicioCatalogo.php | command grep -q "use HasFactory;" && echo RAMA_ROJO_D1_OK'
  ```

  Esperado `RAMA_ROJO_D1_OK`, `exit=0`. Luego, con captura y comprobación de cada valor:

  ```bash
  SHA_ROJO="$(git rev-parse test/sg-catalogo-r4-rojo)"; [[ "$SHA_ROJO" =~ ^[0-9a-f]{40}$ ]] || exit 1
  SKIP_PREPUSH_TESTS=1 git push origin test/sg-catalogo-r4-rojo || exit 1
  URL_ROJO="$(gh pr create -R "$REPO" --draft --base develop --head test/sg-catalogo-r4-rojo --title "NO FUSIONAR: rojo r4 sg-catalogo" --body "Solo evidencia TDD de sg-catalogo-r4 (D1 de r2, fecha futura): se cierra sin fusionar.")"; PR_ROJO="${URL_ROJO##*/}"; [[ "$PR_ROJO" =~ ^[0-9]+$ ]] || exit 1
  for i in $(seq 1 30); do RUN_ROJO="$(gh run list -R "$REPO" --workflow ci.yml --commit "$SHA_ROJO" --event pull_request --json databaseId -q '.[0].databaseId')"; [[ "$RUN_ROJO" =~ ^[0-9]+$ ]] && break; sleep 60; done; [[ "$RUN_ROJO" =~ ^[0-9]+$ ]] || exit 1
  bash $S/verificar.sh sg-catalogo-r4 final --rojo "bash .superpowers/minimax/sg-catalogo-r4/rojo-pr.sh $PR_ROJO $SHA_ROJO $RUN_ROJO \"Pint + Pest\" CompuertaConFechaFuturaTest -- \"Failed asserting that two variables reference the same object\""
  ```

  Esperado: `ROJO CompuertaConFechaFuturaTest`, `MOTIVO OK: …`, `ROJO DEMOSTRADO`, `exit=1` (solo esa clase en FAIL;
  los 9 casos de fecha futura).
- **C5. Rojo remoto de los tests con base de `sg-catalogo`**, solo con C3 en verde. Rama `test/sg-catalogo-r4-rojo-base`
  = develop 9716b670 + los cuatro enums + los cuatro tests con base, tal como están en HEAD:

  ```bash
  R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo; B=/home/cesar/ai-worktrees/sgcat4-rama-rojo-base
  RUTAS="app/Enums/CapacidadArcop.php app/Enums/EstadoCatalogo.php app/Enums/ModoIngreso.php app/Enums/NivelServicio.php tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php"
  git -C "$R" worktree add -q --detach "$B" 9716b670da5d699b101d9a75508474e79f96e63f || exit 1
  cmp -s "$R/composer.lock" "$B/composer.lock" || { echo "composer.lock distinto"; exit 1; }
  cp -al "$R/vendor" "$B/vendor" || exit 1
  git -C "$B" checkout "$(git -C "$R" rev-parse HEAD)" -- $RUTAS
  (cd "$B" && ./vendor/bin/pest --colors=never --list-tests >/dev/null) || { echo "Pest no carga la suite"; exit 1; }
  git -C "$B" -c core.fsmonitor=false commit -q --only -m "test(sg-catalogo-r4): rama de rojo remoto de los tests con base, no se fusiona" -m "develop más los enums del carril y los cuatro tests con base: sin los enums Pest abortaba con DatasetMissing (rojo de r2 inválido)." -- $RUTAS
  git -C "$R" branch test/sg-catalogo-r4-rojo-base "$(git -C "$B" rev-parse HEAD)"
  git -C "$R" worktree list --porcelain | command grep -qx "worktree $B" && git -C "$R" worktree remove --force "$B"; git -C "$R" worktree prune
  ```

  ```bash
  bash $S/verificar.sh sg-catalogo-r4 final 'test "$(git rev-parse test/sg-catalogo-r4-rojo-base^)" = 9716b670da5d699b101d9a75508474e79f96e63f && test "$(git diff --name-only test/sg-catalogo-r4-rojo-base^ test/sg-catalogo-r4-rojo-base | tr "\n" " ")" = "app/Enums/CapacidadArcop.php app/Enums/EstadoCatalogo.php app/Enums/ModoIngreso.php app/Enums/NivelServicio.php tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php " && git diff --quiet HEAD test/sg-catalogo-r4-rojo-base -- app/Enums tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php && ! git cat-file -e test/sg-catalogo-r4-rojo-base:app/Models/ServicioCatalogo.php 2>/dev/null && echo RAMA_ROJO_BASE_OK'
  ```

  Esperado `RAMA_ROJO_BASE_OK`, `exit=0`. Luego, igual que C4 con sus propias variables:

  ```bash
  SHA_BASE="$(git rev-parse test/sg-catalogo-r4-rojo-base)"; [[ "$SHA_BASE" =~ ^[0-9a-f]{40}$ ]] || exit 1
  SKIP_PREPUSH_TESTS=1 git push origin test/sg-catalogo-r4-rojo-base || exit 1
  URL_BASE="$(gh pr create -R "$REPO" --draft --base develop --head test/sg-catalogo-r4-rojo-base --title "NO FUSIONAR: rojo r4 sg-catalogo (tests con base)" --body "Solo evidencia TDD de sg-catalogo-r4 (tests con base sin implementación): se cierra sin fusionar.")"; PR_BASE="${URL_BASE##*/}"; [[ "$PR_BASE" =~ ^[0-9]+$ ]] || exit 1
  for i in $(seq 1 30); do RUN_BASE="$(gh run list -R "$REPO" --workflow ci.yml --commit "$SHA_BASE" --event pull_request --json databaseId -q '.[0].databaseId')"; [[ "$RUN_BASE" =~ ^[0-9]+$ ]] && break; sleep 60; done; [[ "$RUN_BASE" =~ ^[0-9]+$ ]] || exit 1
  bash $S/verificar.sh sg-catalogo-r4 final --rojo "bash .superpowers/minimax/sg-catalogo-r4/rojo-pr.sh $PR_BASE $SHA_BASE $RUN_BASE \"Pint + Pest\" CatalogoServiciosApiTest EstadoEfectivoTest ServicioCatalogoPanelTest SincronizarServiciosTest -- \"Class \\\"App\\Models\\ServicioCatalogo\\\" not found\""
  ```

  Esperado: las cuatro `ROJO <Clase>`, `MOTIVO OK: Class "App\Models\ServicioCatalogo" not found`, `ROJO DEMOSTRADO`,
  `exit=1`. Si sale `SOBRAN …`, el conjunto exacto cambió: no se edita el comando, se anota y va a r5.
- **C6. Revisión**, solo con C3-C5 registrados:
  `bash $S/claude-arquitecto.sh revisar sg-catalogo-r4` con la cadena vigente (Hefesto: Copilot permitido).
  Esperado: salida 0 = `APROBADO`; 4 = `APROBADO-PROVISIONAL` → `confirmar` con otra casa; 2 = `CAMBIOS` → ronda del
  constructor; 3/5 = rondas agotadas / bloqueado → diagnosticar y reportar. Comprobación: el código de salida del comando.
- **C7. Tras APROBADO:** `gh pr close "$PR_ROJO" -R "$REPO" --delete-branch` y `gh pr close "$PR_BASE" -R "$REPO" --delete-branch`
  (ramas `test/…` solamente; nunca `--delete-branch` sobre una rama de trabajo); `git branch -D test/sg-catalogo-r4-rojo
  test/sg-catalogo-r4-rojo-base`. El #203 sale de borrador solo con APROBADO.

**Evidencia esperada en `verificacion.txt` de sg-catalogo-r4:** rojo y verdes de las tareas 1, 2 y 3; cuatro verdes
locales de la final; verde remoto (verde-pr3 + `pasa-en-ci.sh`); dos comprobaciones de rama y dos rojos remotos (C4, C5).
Si Actions sigue bloqueado: todo lo local y C1, con C3-C5 declarados **PENDIENTES por facturación** en `reporte.md`.

## Fuera de alcance

- Cualquier cambio de código de producción o de `routes/api.php`; solo cambia
  `tests/Unit/Servicios/CatalogoApiContratoTest.php`.
- Convertir el test de rutas en una prueba HTTP (`Cache-Control: no-store`, 401/MFA): otro carril si se quiere; aquí
  basta la aserción sobre la lista del grupo, con rojo por mutación.
- Editar `sg-catalogo-r3/` (plan, `verificacion.txt`, `rojo-pr.sh`) o carriles anteriores.
- Arreglar `verde-pr3.sh` (su tercer argumento es el nombre corto del repo; el plan lo usa así).
- `->maxDate(now())` en el panel y el redondeo de `timestamp(0)` en Postgres frente a `isFuture()`.
- El método largo `SincronizarServiciosCommand::handle` (54 líneas, BAJO del detector).
- Facturación de GitHub Actions; push, PR, rebase o merge por parte del constructor.

PLAN_LISTO
