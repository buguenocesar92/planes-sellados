# Crítica de Codex, 4-dic (salida literal de `codex exec -s read-only`)

```
Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a241b3-749a-7072-9576-46fdd4aa6df7
--------
user
Eres crítico de planes de implementación (otra casa que el arquitecto). Lee .superpowers/minimax/sin-xeon/plan.md entero y los archivos que cita (archivo:línea) para comprobarlos contra el código real. Busca: tests de aceptación que no prueban lo que dicen o que pasarían sin el cambio; archivo:línea que no coinciden; tareas sin comando de verificación o sin salida esperada; dependencias rotas entre tareas; comandos que fallarían tal como están escritos; huecos que dejan al constructor cumplir la letra y no la intención; riesgos de seguridad sin cubrir. No edites nada, no corras tests ni red. No reveles valores de secretos. Responde con objeciones numeradas y concretas (con archivo:línea y la corrección propuesta) y termina con una última línea que diga exactamente CRITICA: OK o CRITICA: OBJECIONES.
codex
Voy a leer el plan completo, extraer todos sus `archivo:línea` y contrastarlos con el código y la configuración reales. Haré sólo inspección de archivos: no editaré nada, no ejecutaré tests ni usaré red.
exec
/bin/bash -lc "sed -n '1,260p' .superpowers/minimax/sin-xeon/plan.md" in /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
 succeeded in 0ms:
# Plan: sin-xeon (hefesto-laravel-ui): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»

Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-ui`. Rama `ci/sin-xeon` desde `origin/develop`, worktree
`/home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon`. Base de sellado `4489736d17bf3bcd0de6872d069c607feaaed455`. Rama destino del PR: `develop`. Directiva de Brain (4-dic): el Xeon se va.
Las dependencias del worktree las instaló el arquitecto (`composer install` y `npm ci`, por `carga-segura`, desde el `composer.json` de la base; `vendor/`, `composer.lock` y `node_modules/` están ignorados). El constructor no instala nada.

## Datos de cliente: no

## Diagnóstico (origin/develop `4489736d`)

Inventario de `.github/workflows/*` (toda línea con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):

- `.github/workflows/ci.yml:16-17`: **COMENTARIO**. explica el conmutador («El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon». / Un PR desde un fork nunca toca el runner propio: cae al de GitHub.»).
- `.github/workflows/ci.yml:18`: **CI**. job `test` (Pint + PHPStan + Pest): `runs-on` con el conmutador RUNNER_CI → `[self-hosted, xeon-ci]`.
- `.github/workflows/bancos-navegador.yml:3`: **COMENTARIO**. «ya no corren en el Xeon (regla del 2-dic)»: historia, no cambia.
- `.github/workflows/bancos-navegador.yml:72`: **CI**. job `bancos`: ya es `runs-on: ubuntu-24.04`, no cambia.
- `.github/workflows/bancos-navegador.yml:182`: **CI**. job `aviso-fork`: ya es `runs-on: ubuntu-24.04`, no cambia.

Totales: **3 líneas de CI** (1 con el conmutador RUNNER_CI, que cambian), **0 de despliegue**.

- No hay workflows de despliegue: `.github/workflows/` tiene `ci.yml` y `bancos-navegador.yml`, los dos de CI. Líneas de despliegue: **0**.
- Mencionan «xeon» sin exigirlo: `.githooks/pre-push:40` y `tests/githooks/pre-push-tags.bats:19,24,114` (nombre de archivo `pre-push.xeon-strix-original`), `CHANGELOG.md` y `.superpowers/`. Fuera de alcance.
- Tests que leen los workflows y siguen en verde con el cambio (ensayado): `tests/WorkflowsSegurosTest.php:41-109` (toda acción fijada por SHA, un solo paso con secreto, un solo paso de Pest; «CI listo» no usa acciones, ni secretos, ni Pest) y `tests/BancosDeNavegadorEnCiTest.php` (solo lee `bancos-navegador.yml`, que no cambia).
- No hay `tools/security/check-workflow-runners*`, `check-toolchain-pins*`, `.github/actionlint.yaml` ni `Makefile`. Ningún test ni herramienta exige el Xeon o RUNNER_CI: **no hay Tarea 2**.
- `actionlint` con shellcheck sale 1 en la base por un aviso previo (SC2086 info en `bancos-navegador.yml:145`, `${HF_BANCOS_MOTORES//,/ }` sin comillas, a propósito). Las verificaciones usan `actionlint -shellcheck=`, sin tocar ese archivo.

Workflows de CI en `pull_request` que «CI listo» NO cubre: `bancos-navegador.yml` (on `pull_request` a develop y main **con filtro `paths`**, y `workflow_dispatch`; jobs `bancos` y `aviso-fork`). No entra al `needs` de «CI listo» porque es otro workflow: si Brain exige solo «CI listo», un PR podría fusionarse con los bancos de navegador en rojo. Para exigirlo habría que nombrar «Bancos de navegador» en el ruleset, teniendo en cuenta que por el `paths` no corre en todo PR (un check requerido que no corre deja el PR esperando).

Por qué `ubuntu-24.04` y no `ubuntu-latest`: imagen fijada, como el scaffold; una imagen que cambia sola rompe el CI sin aviso.

## Patrones de diseño (Refactoring Guru)

- No amerita: es configuración de CI y un test de política.

## Restricciones del constructor (obligatorias)

- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout` de rama,
  `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier variable `*_OMITIR`, `SKIP_PREPUSH_TESTS`, saltar hooks (`--no-verify`),
  `core.hooksPath`, `composer install|update|require`, `npm install|ci` y `carga-segura`. No editar la skill.
- Solo se tocan `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). Ningún otro archivo, ningún otro workflow.
- Pest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).
- Mensajes de commit en español, sin atribución a IA ni `Co-Authored-By`.
- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: los workflows de CI corren en ubuntu-24.04 y ci.yml suma «CI listo»

Archivos: `tests/CiSinXeonTest.php` (nuevo) y `.github/workflows/ci.yml`.

Test primero, `tests/CiSinXeonTest.php`, con exactamente este contenido:
```php
<?php

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se va (directiva del 4-dic): todo job de CI corre en GitHub hospedado, en ubuntu-24.04 fijo, sin el
 * conmutador RUNNER_CI ni la etiqueta xeon-ci. Este repo no tiene workflows de despliegue con runner propio: si
 * aparece uno, la primera prueba cae y obliga a clasificarlo. «CI listo» agrupa los jobs de ci.yml y es el único
 * check que exige el ruleset de la organización: su `needs` nombra a todos los demás jobs y cae si alguno no
 * terminó en success o skipped.
 */
const CI_SIN_XEON_WORKFLOWS = ['bancos-navegador.yml', 'ci.yml'];

it('el repo solo tiene workflows de CI, ninguno de despliegue con runner propio', function () {
    $raiz = dirname(__DIR__).'/.github/workflows/';
    $archivos = array_map('basename', array_merge(glob($raiz.'*.yml') ?: [], glob($raiz.'*.yaml') ?: []));
    sort($archivos);

    expect($archivos)->toBe(CI_SIN_XEON_WORKFLOWS);
});

it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);

    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
        expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} nombra «{$prohibido}»");
    }

    $jobs = (array) (Yaml::parse($texto)['jobs'] ?? []);

    expect($jobs)->not->toBeEmpty();

    foreach ($jobs as $nombre => $job) {
        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
    }
})->with(CI_SIN_XEON_WORKFLOWS);

it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
    $jobs = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs'] ?? []);
    $listo = $jobs['ci-listo'] ?? null;

    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');

    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    $needs = (array) ($listo['needs'] ?? []);
    sort($resto);
    sort($needs);

    expect($resto)->not->toBeEmpty()
        ->and($needs)->toBe($resto)
        ->and($listo['name'] ?? null)->toBe('CI listo')
        ->and($listo['if'] ?? null)->toBe('always()')
        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
        ->and($listo['timeout-minutes'] ?? null)->toBe(5)
        ->and($listo['permissions'] ?? null)->toBe([])
        ->and($listo['steps'] ?? [])->toHaveCount(1)
        ->and($listo['steps'][0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"]);
});

it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
    $listo = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs']['ci-listo'] ?? []);
    $script = (string) ($listo['steps'][0]['run'] ?? '');

    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');

    // Como lo corre GitHub: bash --noprofile --norc -eo pipefail, con RESULTADOS en el entorno.
    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', $script], null, ['RESULTADOS' => $resultados]);
    $proceso->run();

    expect($proceso->getExitCode())->toBe($esperado, "RESULTADOS={$resultados}: ".$proceso->getOutput().$proceso->getErrorOutput());
})->with([
    'todos en success' => ['success success', 0],
    'success y skipped' => ['success skipped', 0],
    'todos en skipped' => ['skipped skipped', 0],
    'uno en failure' => ['success failure', 1],
    'uno en cancelled' => ['cancelled success', 1],
]);
```

Qué prueba: (1) la lista de workflows del repo es exactamente la de CI, así que un workflow de despliegue nuevo obliga a
clasificarlo (hoy no hay ninguno que conservar); (2) ningún workflow de CI nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` y
todo job corre en `ubuntu-24.04`; (3) «CI listo» existe con `if: always()` y su `needs` es exactamente el resto de los
jobs (si alguien agrega un job, cae); (4) el `run` de «CI listo», extraído del YAML y ejecutado con `RESULTADOS` simulado,
pasa con success/skipped y falla con failure/cancelled. `symfony/process` llega por Laravel/Testbench (ya en `vendor/`).

Rojo (antes de tocar `ci.yml`; fallan exactamente 7 por aserción: el runner en `ci.yml`, «CI listo» ausente y los 5 casos
del paso; pasan 2):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +7 failed, 2 passed" && printf "%s\n" "$o" | grep -qF "ci.yml nombra «RUNNER_CI»" && printf "%s\n" "$o" | grep -qF "ci.yml no tiene el job «ci-listo»"; test $? != 0'`

Implementación (solo `.github/workflows/ci.yml`):

- `.github/workflows/ci.yml:16-18` (job `test`): las tres líneas de antes
  ```yaml
      # El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon».
      # Un PR desde un fork nunca toca el runner propio: cae al de GitHub.
      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
  ```
  quedan en una sola:
  ```yaml
      runs-on: ubuntu-24.04
  ```
- Al final del archivo, después de `ci.yml:61` (el `run` del paso «Pest»), una línea en blanco y este job (dentro de `jobs:`, con dos espacios de
  indentación como los demás), literal:
  ```yaml
    ci-listo:
      name: CI listo
      if: always()
      needs: [test]
      runs-on: ubuntu-24.04
      timeout-minutes: 5
      permissions: {}
      steps:
        - name: Todos los jobs de CI terminaron en success o skipped
          env:
            RESULTADOS: ${{ join(needs.*.result, ' ') }}
          run: |
            for r in $RESULTADOS; do
              case "$r" in
                success|skipped) ;;
                *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
              esac
            done
  ```
- Nada más cambia: ni el resto de los jobs, ni `on`, ni `permissions`, ni otros workflows.

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint -shellcheck= && git diff --quiet 4489736d17bf3bcd0de6872d069c607feaaed455 -- .github/workflows/bancos-navegador.yml && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`

Commit (una sola invocación de shell, literal):
`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit (un commit, dos archivos exactos, árbol limpio):
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor; ninguna necesita Docker)

Cada `<cmd>` envuelto así, de a uno y en orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest && test -d node_modules`
2. `actionlint -shellcheck=` — `actionlint -shellcheck=` sale 0 en la base y con el cambio (ensayado); con shellcheck sale 1 por el aviso previo de `bancos-navegador.yml:145`, fuera de alcance.
3. `~/bin/carga-segura sin-xeon-ui-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never --exclude-group=bancos --fail-on-incomplete --fail-on-skipped && ~/bin/carga-segura sin-xeon-ui-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks` — Pest sin el grupo `bancos` (1116 en la base, 1125 con el cambio, ensayado), PHPStan nivel 8, Pint y los bats del hook. El grupo `bancos` necesita navegador real y corre en GitHub (`bancos-navegador.yml`).
4. `~/bin/carga-segura sin-xeon-rtf -- red-team-fuzzer . && ~/bin/carga-segura sin-xeon-upd -- universal-pattern-detector --with-semgrep .` (los dos salen 0 con el cambio, ensayado; el test usa `Process` con arreglo, no `exec`)
5. `gitleaks git --redact --log-opts="4489736d17bf3bcd0de6872d069c607feaaed455..HEAD" .`
6. `git merge-base --is-ancestor 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD && test "$(git rev-list --count 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD)" = 1 && test -z "$(git diff --name-only 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD -- .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-ui'`

## Fuera de alcance

- Despliegue: el repo no tiene workflows de despliegue; si apareciera uno, no se toca en este plan.
- Docs, README, CHANGELOG, `.superpowers/` y los hooks de `.githooks/` (solo nombran `xeon` en un nombre de archivo).
- `bancos-navegador.yml` (ya en ubuntu-24.04; su SC2086 de la línea 145 tampoco se toca) y su inclusión en el ruleset.
- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).
- Cualquier otro cambio en `ci.yml` (acciones, pasos, permisos, triggers).

PLAN_LISTO

codex
Ya tengo el plan completo. Ahora estoy comprobando cada afirmación contra `.github/workflows`, los tests de política existentes, la configuración de Pest/Composer y los scripts/comandos que el plan declara; prestaré especial atención a las aserciones que podrían ser tautológicas o a verificaciones que no prueban el comportamiento de GitHub.
exec
/bin/bash -lc "printf '%s\\n' '--- files ---'; rg --files .github/workflows tests .githooks .superpowers/minimax/sin-xeon composer.json phpunit.xml* 2>/dev/null | sort; printf '%s\\n' '--- ci.yml ---'; nl -ba .github/workflows/ci.yml; printf '%s\\n' '--- bancos workflow key sections ---'; nl -ba .github/workflows/bancos-navegador.yml | sed -n '1,210p'; printf '%s\\n' '--- policy tests ---'; nl -ba tests/WorkflowsSegurosTest.php | sed -n '1,180p'; printf '%s\\n' '--- browser tests ---'; nl -ba tests/BancosDeNavegadorEnCiTest.php | sed -n '1,220p'; printf '%s\\n' '--- composer ---'; nl -ba composer.json | sed -n '1,220p'" in /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
 succeeded in 0ms:
--- files ---
.githooks/pre-commit
.githooks/pre-push
.githooks/strix-guard.sha256
.github/workflows/bancos-navegador.yml
.github/workflows/ci.yml
.superpowers/minimax/sin-xeon/plan.md
composer.json
phpunit.xml
tests/AgendaDeHorasTest.php
tests/AjustesDeCuentaTest.php
tests/AlertaRolEIconoTest.php
tests/AnilloDeAvanceTest.php
tests/AnuncioYResumenTest.php
tests/ArchivosDePruebaIndependientesTest.php
tests/ArmazonDePanelTest.php
tests/AsistenteDePasosTest.php
tests/AvisosFlotantesTest.php
tests/AyudaBreveTest.php
tests/BancosDeNavegadorEnCiTest.php
tests/BarraDeLoteTest.php
tests/BordeDeSuperficieTest.php
tests/BotonEstadosNavegadorTest.php
tests/BotonEstadosTest.php
tests/BuscadorEnListaLargaTest.php
tests/CabeceraDeTablaTest.php
tests/CalendarioFechaMinimaTest.php
tests/CampoDeClaveTest.php
tests/CamposChilenosTest.php
tests/CamposConErrorTest.php
tests/CargaAnunciadaTest.php
tests/CifraComparadaTest.php
tests/ComponentesAccesibilidadTest.php
tests/ComponentesDatosTest.php
tests/ComponentesDeMarcaTest.php
tests/ComponentesFormularioTest.php
tests/ComponentesLivewireTest.php
tests/ComponentesNavegacionTest.php
tests/ComponentesRenderTest.php
tests/ConflictoDeFilamentTest.php
tests/ContrasteAlertaTest.php
tests/ContrasteMensajeErrorTest.php
tests/ContrasteTokensTest.php
tests/CssSeguroEndurecidoTest.php
tests/CssSeguroTest.php
tests/DataTableScrollRelativeTest.php
tests/DatoSensibleTest.php
tests/DensidadDeTablaTest.php
tests/DialogoDeConfirmacionTest.php
tests/DialogosCoherentesTest.php
tests/DiffCamposTest.php
tests/EsqueletoCssSeguroTest.php
tests/EstilosEnLineaGuardaFormasTest.php
tests/EstilosEnLineaGuardaTest.php
tests/EstilosEnLineaSegurosTest.php
tests/FilepondVideoJsTest.php
tests/Fixtures/BuscadorDeVecinos.php
tests/Fixtures/PanelArcopDePruebaProvider.php
tests/Fixtures/PanelDePruebaProvider.php
tests/Fixtures/UsuarioDePrueba.php
tests/Fixtures/Vecino.php
tests/Fixtures/VerificadorDePadron.php
tests/Fixtures/migrations/0001_01_01_000000_create_users_table.php
tests/Fixtures/migrations/0001_01_01_000100_create_vecinos_table.php
tests/FocoDelPanelFilamentTest.php
tests/FocoDelPanelNavegadorTest.php
tests/FocoVisibleTest.php
tests/FormularioDeTramiteTest.php
tests/FranjaDeMarcaTest.php
tests/GeneraVitrinaTest.php
tests/GrupoDeCasillasTest.php
tests/GuardiaDeSesionTest.php
tests/HefestoPanelTest.php
tests/Helpers/EstilosEnLinea.php
tests/Helpers/FuentesEnDisco.php
tests/Helpers/MotoresDeBancos.php
tests/Helpers/PaletasYTonosDeAlerta.php
tests/Helpers/PropsObligatorias.php
tests/Helpers/ReglasCss.php
tests/HojaImprimibleTest.php
tests/ImpresionGanaAlTemaTest.php
tests/LineaDeTiempoAuditableTest.php
tests/ListaDeRegistrosTest.php
tests/MenuDesplegableAccesibleTest.php
tests/MigasDeRutaTest.php
tests/MotoresDeBancosTest.php
tests/MovimientoReducidoEnPanelTest.php
tests/NavegacionDeclarativaTest.php
tests/NonceCspEnLineaTest.php
tests/OrdenYLoteTest.php
tests/OtpInputErrorAccesibleTest.php
tests/PanelArcopTest.php
tests/PanelFlotanteTest.php
tests/PantallaDeBloqueoTest.php
tests/PantallaDeResultadoTest.php
tests/ParesDatoValorTest.php
tests/PatronPestanasTest.php
tests/Pest.php
tests/PlantillaDePantallaTest.php
tests/PlantillasCompilanTest.php
tests/RotuloDelAtajoTest.php
tests/SegmentedFocoRespaldoTest.php
tests/SelectorDeTemaTest.php
tests/ShellsTituloTest.php
tests/SinBaselineTest.php
tests/SinRastrosDeDepuracionTest.php
tests/SinSaltasSinMotivoTest.php
tests/SkipLinkTest.php
tests/SolapasDeRutaTest.php
tests/SolicitudResourceTest.php
tests/TablaAnchaYPaginacionTest.php
tests/TablaOrdenableAccesibleTest.php
tests/TablasColumnasNoArregloTest.php
tests/TemaFilamentTest.php
tests/TestCase.php
tests/TextareaYCasillaTest.php
tests/TodosRendericanTest.php
tests/VitrinaNavegableTest.php
tests/WorkflowsSegurosTest.php
tests/ZonaArchivosAccesibleTest.php
tests/githooks/pre-push-tags.bats
tests/navegador/agenda-de-horas-livewire.php
tests/navegador/agenda-de-horas-livewire.py
tests/navegador/agenda-de-horas.py
tests/navegador/ajustes-cuenta.py
tests/navegador/anillo-de-avance.py
tests/navegador/asistente-livewire.php
tests/navegador/asistente-livewire.py
tests/navegador/asistente.py
tests/navegador/avisos-flotantes.py
tests/navegador/barra-de-lote.py
tests/navegador/boton-estados-livewire.php
tests/navegador/boton-estados-livewire.py
tests/navegador/boton-estados.py
tests/navegador/campo-de-clave.py
tests/navegador/carga-anunciada-livewire.php
tests/navegador/carga-anunciada-livewire.py
tests/navegador/carga-anunciada.py
tests/navegador/cifra-comparada.py
tests/navegador/dato-sensible.py
tests/navegador/densidad-de-tabla.py
tests/navegador/dialogo-de-confirmacion.py
tests/navegador/foco-del-panel.py
tests/navegador/formulario-de-tramite.py
tests/navegador/guardia-de-sesion.py
tests/navegador/lanzamiento.py
tests/navegador/lista-de-registros.py
tests/navegador/migas-de-ruta.py
tests/navegador/pantalla-bloqueo.py
tests/navegador/pantalla-resultado.py
tests/navegador/pares-dato-valor.py
tests/navegador/plantilla-pantalla.py
tests/navegador/requirements.txt
tests/navegador/rotulo-del-atajo.py
tests/navegador/selector-tema.py
tests/navegador/solapas-de-ruta.py
--- ci.yml ---
     1	name: CI
     2	
     3	on:
     4	  push:
     5	    branches: [main, develop]
     6	  pull_request:
     7	    branches: [main, develop]
     8	
     9	# Solo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.
    10	permissions:
    11	  contents: read
    12	
    13	jobs:
    14	  test:
    15	    name: Pint + PHPStan + Pest
    16	    # El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon».
    17	    # Un PR desde un fork nunca toca el runner propio: cae al de GitHub.
    18	    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    19	    steps:
    20	      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
    21	        with:
    22	          persist-credentials: false
    23	
    24	      - uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
    25	        with:
    26	          php-version: '8.4'
    27	          coverage: none
    28	
    29	      # `hefesto/laravel-shared` es un repositorio `vcs` privado (ver
    30	      # composer.json): sin credenciales composer no puede clonarlo y el job cae
    31	      # con un 404 que parece «el paquete no existe». El token es de SOLO
    32	      # LECTURA y vive como secreto del repositorio; nunca en el archivo.
    33	      # Sin scripts ni plugins: el token no convive con código del PR (workflow-token-sha, 4-dic).
    34	      - name: composer install
    35	        env:
    36	          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.HEFESTO_READ_TOKEN }}"}}'
    37	        run: composer install --no-progress --prefer-dist --no-scripts --no-plugins
    38	
    39	      # Plugins y scripts del composer.json, ya sin el token en el entorno.
    40	      - name: composer dump-autoload
    41	        run: composer dump-autoload
    42	
    43	      - name: Pint (linter)
    44	        run: ./vendor/bin/pint --test
    45	
    46	      - name: PHPStan (nivel 8)
    47	        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
    48	
    49	      # Los bancos de navegador que genera Pest (pantalla-bloqueo, selector-tema,
    50	      # plantilla-pantalla…) embeben Alpine y el plugin Focus desde node_modules:
    51	      # sin ellos las pruebas fallan con «corre `npm install`».
    52	      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0
    53	        with:
    54	          node-version: '22'
    55	          cache: npm
    56	
    57	      - run: npm ci
    58	
    59	      # El grupo bancos necesita navegador real: corre en bancos-navegador.yml. Acá se saltaría y --fail-on-skipped lo haría caer.
    60	      - name: Pest
    61	        run: ./vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped
--- bancos workflow key sections ---
     1	name: Bancos de navegador
     2	
     3	# Los bancos (`tests/navegador/*.py`) ya no corren en el Xeon (regla del 2-dic):
     4	# solo corren aquí. Un PR que cambia lo que miden los bancos los dispara; uno
     5	# solo de docs, CHANGELOG o README no gasta minutos (la cuenta tiene un tope
     6	# mensual para repos privados). Sin `push`: el PR ya los corrió.
     7	on:
     8	  pull_request:
     9	    branches: [develop, main]
    10	    paths:
    11	      - 'resources/**'
    12	      - 'src/**'
    13	      # Incluye requirements.txt y lanzamiento.py.
    14	      - 'tests/navegador/**'
    15	      - 'tests/Helpers/**'
    16	      - 'tests/Pest.php'
    17	      - 'tests/TestCase.php'
    18	      - 'composer.json'
    19	      - 'composer.lock'
    20	      - 'package.json'
    21	      - 'package-lock.json'
    22	      - 'phpunit.xml'
    23	      # Cualquier workflow: un cambio en ci.yml también puede romper el entorno de los bancos.
    24	      - '.github/workflows/**'
    25	      # Los archivos del grupo `bancos`: si uno cambia, corre (lo exige BancosDeNavegadorEnCiTest).
    26	      - 'tests/AgendaDeHorasTest.php'
    27	      - 'tests/AjustesDeCuentaTest.php'
    28	      - 'tests/AnilloDeAvanceTest.php'
    29	      - 'tests/AsistenteDePasosTest.php'
    30	      - 'tests/AvisosFlotantesTest.php'
    31	      - 'tests/BarraDeLoteTest.php'
    32	      - 'tests/BotonEstadosNavegadorTest.php'
    33	      - 'tests/CampoDeClaveTest.php'
    34	      - 'tests/CargaAnunciadaTest.php'
    35	      - 'tests/CifraComparadaTest.php'
    36	      - 'tests/DatoSensibleTest.php'
    37	      - 'tests/DensidadDeTablaTest.php'
    38	      - 'tests/DialogoDeConfirmacionTest.php'
    39	      - 'tests/FocoDelPanelNavegadorTest.php'
    40	      - 'tests/FormularioDeTramiteTest.php'
    41	      - 'tests/GuardiaDeSesionTest.php'
    42	      - 'tests/ListaDeRegistrosTest.php'
    43	      - 'tests/MigasDeRutaTest.php'
    44	      - 'tests/PantallaDeBloqueoTest.php'
    45	      - 'tests/PantallaDeResultadoTest.php'
    46	      - 'tests/ParesDatoValorTest.php'
    47	      - 'tests/PlantillaDePantallaTest.php'
    48	      - 'tests/RotuloDelAtajoTest.php'
    49	      - 'tests/SelectorDeTemaTest.php'
    50	      - 'tests/SolapasDeRutaTest.php'
    51	  # A mano (no lo filtra `paths`): corre Chromium y Firefox.
    52	  workflow_dispatch:
    53	
    54	# Solo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.
    55	permissions:
    56	  contents: read
    57	
    58	# Un push nuevo al mismo PR cancela la corrida en curso: no se pagan minutos
    59	# por un commit que ya quedó viejo.
    60	concurrency:
    61	  group: bancos-navegador-${{ github.event.pull_request.number || github.ref }}
    62	  cancel-in-progress: true
    63	
    64	jobs:
    65	  bancos:
    66	    name: Bancos de navegador
    67	    # Desde un fork GitHub no entrega secretos y composer no puede clonar
    68	    # `hefesto/laravel-shared` (repo privado): el job se salta y `aviso-fork`
    69	    # lo explica, en vez de caer en rojo por algo que el autor no controla.
    70	    if: github.event_name == 'workflow_dispatch' || github.event.pull_request.head.repo.full_name == github.repository
    71	    # Literal: nunca el Xeon (ahí no corre navegador). Sin matriz: un solo job.
    72	    runs-on: ubuntu-24.04
    73	    timeout-minutes: ${{ (github.event_name == 'workflow_dispatch' || github.base_ref == 'main') && 30 || 15 }}
    74	    env:
    75	      # Hacia `develop` solo Chromium; hacia `main` y a mano, Chromium y Firefox
    76	      # (Firefox es el motor más lento). Un motor recortado no es una prueba
    77	      # saltada: cada banco recorre menos motores (ver tests/navegador/lanzamiento.py).
    78	      HF_BANCOS_MOTORES: ${{ (github.event_name == 'workflow_dispatch' || github.base_ref == 'main') && 'chromium,firefox' || 'chromium' }}
    79	    steps:
    80	      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
    81	        with:
    82	          persist-credentials: false
    83	
    84	      - uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
    85	        with:
    86	          php-version: '8.4'
    87	          coverage: none
    88	
    89	      # No hay `composer.lock` versionado: la clave sale de composer.json.
    90	      - uses: actions/cache@0057852bfaa89a56745cba8c7296529d2fc39830 # v4.3.0
    91	        with:
    92	          path: ~/.cache/composer
    93	          key: composer-${{ runner.os }}-${{ hashFiles('composer.json') }}
    94	
    95	      # `hefesto/laravel-shared` es un repositorio `vcs` privado (ver
    96	      # composer.json): sin credenciales composer no puede clonarlo y el job cae
    97	      # con un 404 que parece «el paquete no existe». El token es de SOLO
    98	      # LECTURA y vive como secreto del repositorio; nunca en el archivo.
    99	      # Sin scripts ni plugins: el token no convive con código del PR (workflow-token-sha, 4-dic).
   100	      - name: composer install
   101	        env:
   102	          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.HEFESTO_READ_TOKEN }}"}}'
   103	        run: composer install --no-progress --prefer-dist --no-scripts --no-plugins
   104	
   105	      # Plugins y scripts del composer.json, ya sin el token en el entorno.
   106	      - name: composer dump-autoload
   107	        run: composer dump-autoload
   108	
   109	      # Los bancos embeben Alpine y el plugin Focus desde node_modules.
   110	      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0
   111	        with:
   112	          node-version: '22'
   113	          cache: npm
   114	
   115	      - run: npm ci
   116	
   117	      - uses: actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065 # v5.6.0
   118	        with:
   119	          python-version: '3.12'
   120	          cache: pip
   121	          cache-dependency-path: tests/navegador/requirements.txt
   122	
   123	      # Los lanzadores de Pest buscan el intérprete en `.venv-a11y/bin/python`;
   124	      # sin ese venv se saltan (y el job cae por eso, ver más abajo).
   125	      - name: Venv con la versión fijada de Playwright
   126	        run: |
   127	          python -m venv .venv-a11y
   128	          .venv-a11y/bin/pip install -r tests/navegador/requirements.txt
   129	
   130	      # `actions/cache` rechaza las comas en la clave: la lista de motores
   131	      # (`chromium,firefox`) se pasa a guiones antes de usarla.
   132	      - name: Clave de motores
   133	        id: motores
   134	        run: echo "clave=${HF_BANCOS_MOTORES//,/-}" >> "$GITHUB_OUTPUT"
   135	
   136	      # Caché por versión de Playwright y por juego de navegadores.
   137	      - uses: actions/cache@0057852bfaa89a56745cba8c7296529d2fc39830 # v4.3.0
   138	        with:
   139	          path: ~/.cache/ms-playwright
   140	          key: ms-playwright-${{ runner.os }}-${{ hashFiles('tests/navegador/requirements.txt') }}-${{ steps.motores.outputs.clave }}
   141	
   142	      # Solo los motores de esta corrida; con caché, solo las dependencias del
   143	      # sistema. Nunca WebKit: ningún banco lo usa.
   144	      - name: Navegadores de Playwright
   145	        run: .venv-a11y/bin/python -m playwright install --with-deps ${HF_BANCOS_MOTORES//,/ }
   146	
   147	      # `--fail-on-skipped`: un banco saltado (venv, Livewire o node_modules
   148	      # ausentes) es un rojo, no un verde que no midió nada.
   149	      - name: Pest (grupo bancos)
   150	        run: vendor/bin/pest --group=bancos --fail-on-incomplete --fail-on-skipped --log-junit build/bancos-junit.xml
   151	
   152	      # Segundo candado, independiente de Pest: lee el JUnit y cae si no hay
   153	      # pruebas o alguna quedó saltada. El JUnit lo genera la propia corrida.
   154	      - name: Ninguna prueba de banco saltada
   155	        run: |
   156	          python3 - build/bancos-junit.xml <<'PY'
   157	          import os
   158	          import sys
   159	          import xml.etree.ElementTree as ET
   160	          casos = ET.parse(sys.argv[1]).getroot().findall(".//testcase")
   161	          saltadas = [c.get("name") for c in casos if c.find("skipped") is not None]
   162	          print(f"bancos: {len(casos)} pruebas, {len(saltadas)} saltadas, motores {os.environ['HF_BANCOS_MOTORES']}")
   163	          for nombre in saltadas:
   164	              print(f"  saltada: {nombre}")
   165	          sys.exit(1 if not casos or saltadas else 0)
   166	          PY
   167	
   168	      # Capturas e informe JUnit para diagnosticar, también cuando falla.
   169	      - uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
   170	        if: always()
   171	        with:
   172	          name: bancos-navegador
   173	          path: |
   174	            build/**/capturas/
   175	            build/bancos-junit.xml
   176	          retention-days: 7
   177	          if-no-files-found: ignore
   178	
   179	  aviso-fork:
   180	    name: Aviso de PR desde un fork
   181	    if: github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name != github.repository
   182	    runs-on: ubuntu-24.04
   183	    timeout-minutes: 2
   184	    steps:
   185	      - run: |
   186	          echo "::warning::PR desde un fork: sin secretos no se instala hefesto/laravel-shared y los bancos de navegador no corren aquí. Un mantenedor puede lanzarlos con workflow_dispatch."
--- policy tests ---
     1	<?php
     2	
     3	use Symfony\Component\Yaml\Yaml;
     4	
     5	/*
     6	 * workflow-token-sha (4-dic): ningún paso que ejecute código del PR ve el
     7	 * token de composer, toda acción va fijada por SHA y Pest cae con pruebas
     8	 * incompletas o saltadas. Vale para los dos workflows que reciben el token.
     9	 */
    10	
    11	dataset('workflows con token', ['ci.yml', 'bancos-navegador.yml']);
    12	
    13	// Las acciones permitidas, con su SHA y su versión exactos (resueltos el 4-dic con gh api).
    14	const ACCIONES_FIJADAS = [
    15	    'actions/checkout' => ['11d5960a326750d5838078e36cf38b85af677262', 'v4.4.0'],
    16	    'shivammathur/setup-php' => ['eb7c497e18156a6bbabfef1d3a82760b9eda3962', '2.40.0'],
    17	    'actions/cache' => ['0057852bfaa89a56745cba8c7296529d2fc39830', 'v4.3.0'],
    18	    'actions/setup-node' => ['49933ea5288caeca8642d1e84afbd3f7d6820020', 'v4.4.0'],
    19	    'actions/setup-python' => ['a26af69be951a213d495a4c3e4e4022e16d87065', 'v5.6.0'],
    20	    'actions/upload-artifact' => ['ea165f8d65b6e75b540449e92b4886f43607fa02', 'v4.6.2'],
    21	];
    22	
    23	function flujoDelWorkflow(string $archivo): array
    24	{
    25	    return (array) Yaml::parse((string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo));
    26	}
    27	
    28	function pasosDelWorkflow(string $archivo): array
    29	{
    30	    $pasos = [];
    31	
    32	    foreach (flujoDelWorkflow($archivo)['jobs'] ?? [] as $job) {
    33	        foreach ($job['steps'] ?? [] as $paso) {
    34	            $pasos[] = $paso;
    35	        }
    36	    }
    37	
    38	    return $pasos;
    39	}
    40	
    41	it('toda acción es una de las permitidas, fijada por su SHA exacto y con su versión exacta en un comentario', function (string $archivo) {
    42	    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);
    43	
    44	    preg_match_all('/^\s*-?\s*uses:\s*(\S+)(.*)$/m', $texto, $m, PREG_SET_ORDER);
    45	
    46	    expect($m)->not->toBeEmpty();
    47	
    48	    foreach ($m as [, $accion, $resto]) {
    49	        expect(preg_match('/^([A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+)@([0-9a-f]{40})$/', $accion, $partes))->toBe(1, "{$archivo}: «{$accion}» no está fijada por SHA.");
    50	        expect(array_key_exists($partes[1], ACCIONES_FIJADAS))->toBeTrue("{$archivo}: «{$partes[1]}» no es una acción permitida.");
    51	
    52	        [$sha, $version] = ACCIONES_FIJADAS[$partes[1]];
    53	
    54	        expect($partes[2])->toBe($sha, "{$archivo}: «{$partes[1]}» no lleva el SHA fijado.")
    55	            ->and(trim($resto))->toBe("# {$version}", "{$archivo}: «{$partes[1]}» no dice su versión exacta.");
    56	    }
    57	})->with('workflows con token');
    58	
    59	it('ningún secreto vive en el env del workflow ni del job', function (string $archivo) {
    60	    $flujo = flujoDelWorkflow($archivo);
    61	
    62	    expect(json_encode($flujo['env'] ?? []) ?: '')->not->toContain('secrets.');
    63	
    64	    foreach ($flujo['jobs'] ?? [] as $nombre => $job) {
    65	        expect(json_encode($job['env'] ?? []) ?: '')->not->toContain('secrets.', "{$archivo}: el job «{$nombre}» tiene un secreto en su env.");
    66	    }
    67	})->with('workflows con token');
    68	
    69	it('el único paso con el token instala sin scripts ni plugins, y el siguiente regenera el autoload sin secretos', function (string $archivo) {
    70	    $pasos = pasosDelWorkflow($archivo);
    71	    $conSecreto = array_values(array_filter($pasos, fn (array $p) => str_contains(json_encode($p) ?: '', 'secrets.')));
    72	
    73	    expect($conSecreto)->toHaveCount(1, "{$archivo}: más de un paso nombra un secreto.");
    74	
    75	    $instalar = $conSecreto[0];
    76	
    77	    expect(trim((string) ($instalar['run'] ?? '')))->toBe('composer install --no-progress --prefer-dist --no-scripts --no-plugins')
    78	        ->and(array_keys($instalar['env'] ?? []))->toBe(['COMPOSER_AUTH']);
    79	
    80	    $indice = array_search($instalar, $pasos, true);
    81	    $siguiente = $pasos[$indice + 1] ?? [];
    82	
    83	    expect(trim((string) ($siguiente['run'] ?? '')))->toBe('composer dump-autoload')
    84	        ->and($siguiente)->not->toHaveKey('env');
    85	})->with('workflows con token');
    86	
    87	it('el checkout no deja credenciales guardadas', function (string $archivo) {
    88	    $checkouts = array_filter(pasosDelWorkflow($archivo), fn (array $p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/checkout@'));
    89	
    90	    expect($checkouts)->not->toBeEmpty();
    91	
    92	    foreach ($checkouts as $paso) {
    93	        expect($paso['with']['persist-credentials'] ?? null)->toBeFalse("{$archivo}: el checkout guarda credenciales.");
    94	    }
    95	})->with('workflows con token');
    96	
    97	it('Pest corre en un solo paso, con su comando exacto, y cae con pruebas incompletas o saltadas', function (string $archivo, string $paso, string $comando) {
    98	    $pasos = pasosDelWorkflow($archivo);
    99	    $conPest = array_values(array_filter($pasos, fn (array $p) => preg_match('/vendor\/bin\/pest\b/', (string) ($p['run'] ?? '')) === 1));
   100	
   101	    expect($conPest)->toHaveCount(1, "{$archivo}: Pest se invoca en más de un paso.")
   102	        ->and($conPest[0]['name'] ?? null)->toBe($paso)
   103	        ->and(trim((string) $conPest[0]['run']))->toBe($comando);
   104	
   105	    expect(array_key_exists('if', $conPest[0]))->toBeFalse("{$archivo}: el paso de Pest no puede llevar condición.");
   106	})->with([
   107	    'ci.yml' => ['ci.yml', 'Pest', './vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped'],
   108	    'bancos-navegador.yml' => ['bancos-navegador.yml', 'Pest (grupo bancos)', 'vendor/bin/pest --group=bancos --fail-on-incomplete --fail-on-skipped --log-junit build/bancos-junit.xml'],
   109	]);
--- browser tests ---
     1	<?php
     2	
     3	use Symfony\Component\Yaml\Yaml;
     4	
     5	/*
     6	|--------------------------------------------------------------------------
     7	| Los bancos de navegador corren en GitHub, y un banco saltado es un rojo
     8	|--------------------------------------------------------------------------
     9	|
    10	| Hasta el 2-dic los bancos (`tests/navegador/*.py`) solo corrían en el Xeon;
    11	| en GitHub se saltaban todos porque no había `.venv-a11y`, y el CI quedaba
    12	| verde sin medir nada. Desde ese día el Xeon no corre navegador: el workflow
    13	| `bancos-navegador.yml` los corre en un PR y cae si alguno se salta.
    14	*/
    15	
    16	beforeEach(function () {
    17	    $raiz = dirname(__DIR__);
    18	    $ruta = $raiz.'/.github/workflows/bancos-navegador.yml';
    19	
    20	    $this->raiz = $raiz;
    21	    $this->textoFlujo = is_file($ruta) ? (string) file_get_contents($ruta) : '';
    22	    $this->flujo = $this->textoFlujo === '' ? [] : (array) Yaml::parse($this->textoFlujo);
    23	    $this->job = $this->flujo['jobs']['bancos'] ?? [];
    24	    // Todo el `run:` y el `uses:` de los pasos, para buscar comandos.
    25	    $this->pasos = collect($this->job['steps'] ?? []);
    26	});
    27	
    28	it('existe el workflow de los bancos, solo para PR a develop y main y a mano', function () {
    29	    // Symfony Yaml deja `on` como cadena; por si un parser lo lee como booleano, se acepta la clave 1.
    30	    $on = $this->flujo['on'] ?? $this->flujo[1] ?? null;
    31	
    32	    expect($this->textoFlujo)->not->toBe('')
    33	        ->and($on)->toBeArray()
    34	        ->and(array_keys($on))->toEqualCanonicalizing(['pull_request', 'workflow_dispatch'])
    35	        ->and($on['pull_request']['branches'])->toEqualCanonicalizing(['develop', 'main']);
    36	
    37	    // Un PR solo de docs no gasta minutos: `paths` nombra lo que cambia lo que miden los bancos.
    38	    expect($on['pull_request']['paths'] ?? [])->toContain(
    39	        'resources/**', 'src/**', 'tests/navegador/**', 'tests/Helpers/**', 'tests/Pest.php', 'tests/TestCase.php',
    40	        'composer.json', 'composer.lock', 'package.json', 'package-lock.json', 'phpunit.xml',
    41	        '.github/workflows/**',
    42	    )
    43	        // Un cambio en cualquier workflow (ci.yml incluido) dispara los bancos: el final remoto los exige por nombre.
    44	        ->not->toContain('.github/workflows/bancos-navegador.yml')
    45	        // `not->toContain()` con varios valores solo niega «todos»: uno por llamada.
    46	        ->not->toContain('**')
    47	        ->not->toContain('tests/**')
    48	        ->not->toContain('docs/**')
    49	        ->not->toContain('**/*.md');
    50	});
    51	
    52	it('el workflow tiene permisos mínimos y cancela la corrida vieja del mismo PR', function () {
    53	    expect($this->flujo['permissions'] ?? null)->toBe(['contents' => 'read'])
    54	        ->and($this->flujo['concurrency']['cancel-in-progress'] ?? null)->toBeTrue()
    55	        ->and((string) ($this->flujo['concurrency']['group'] ?? ''))->toContain('github.event.pull_request.number');
    56	});
    57	
    58	it('el job de los bancos va en ubuntu-24.04, sin matriz, con 15 minutos para un motor y 30 para dos, y sin correr desde forks', function () {
    59	    $aviso = $this->flujo['jobs']['aviso-fork'] ?? [];
    60	
    61	    expect(array_keys($this->flujo['jobs'] ?? []))->toEqualCanonicalizing(['bancos', 'aviso-fork'])
    62	        ->and($this->job['runs-on'] ?? null)->toBe('ubuntu-24.04')
    63	        ->and($this->job)->not->toHaveKey('strategy')
    64	        ->and((string) ($this->job['timeout-minutes'] ?? ''))->toContain("github.base_ref == 'main'")
    65	        ->and((string) ($this->job['timeout-minutes'] ?? ''))->toContain("github.event_name == 'workflow_dispatch'")
    66	        ->and((string) ($this->job['timeout-minutes'] ?? ''))->toMatch('/&&\s*30\s*\|\|\s*15\s*}}\s*$/')
    67	        ->and((string) ($this->job['if'] ?? ''))->toContain('github.event.pull_request.head.repo.full_name == github.repository')
    68	        ->and((string) ($this->job['if'] ?? ''))->toContain("github.event_name == 'workflow_dispatch'")
    69	        // Desde un fork: aviso, no rojo.
    70	        ->and((string) ($aviso['if'] ?? ''))->toContain('github.event.pull_request.head.repo.full_name != github.repository')
    71	        ->and(collect($aviso['steps'] ?? [])->pluck('run')->implode("\n"))->toContain('::warning::');
    72	});
    73	
    74	it('Firefox solo hacia main y a mano; hacia develop solo Chromium', function () {
    75	    $motores = (string) ($this->job['env']['HF_BANCOS_MOTORES'] ?? '');
    76	
    77	    expect($motores)->toContain("github.base_ref == 'main'")
    78	        ->and($motores)->toContain("github.event_name == 'workflow_dispatch'")
    79	        ->and($motores)->toContain("'chromium,firefox'")
    80	        ->and($motores)->toMatch("/\\|\\|\\s*'chromium'\\s*}}\\s*$/");
    81	});
    82	
    83	it('instala el venv con la versión fijada de Playwright y solo los motores de la corrida, con caché', function () {
    84	    $usos = $this->pasos->pluck('uses')->filter()->implode("\n");
    85	    $comandos = $this->pasos->pluck('run')->filter()->implode("\n");
    86	    $cache = $this->pasos->first(fn ($p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/cache@')
    87	        && ($p['with']['path'] ?? null) === '~/.cache/ms-playwright');
    88	    $cacheComposer = $this->pasos->first(fn ($p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/cache@')
    89	        && ($p['with']['path'] ?? null) === '~/.cache/composer');
    90	
    91	    expect($usos)->toContain('actions/setup-python@')
    92	        ->and($comandos)->toContain('python -m venv .venv-a11y')
    93	        ->and($comandos)->toContain('.venv-a11y/bin/pip install -r tests/navegador/requirements.txt')
    94	        ->and($comandos)->toContain('.venv-a11y/bin/python -m playwright install --with-deps ${HF_BANCOS_MOTORES//,/ }')
    95	        ->and($comandos)->not->toContain('install --with-deps chromium firefox')
    96	        ->and($comandos)->not->toContain('webkit')
    97	        ->and($comandos)->toContain('npm ci')
    98	        ->and($cache)->not->toBeNull()
    99	        ->and((string) ($cache['with']['key'] ?? ''))->toContain("hashFiles('tests/navegador/requirements.txt')")
   100	        ->and((string) ($cache['with']['key'] ?? ''))->toContain('steps.motores.outputs.clave')
   101	        ->and((string) ($cache['with']['key'] ?? ''))->not->toContain('env.HF_BANCOS_MOTORES')
   102	        ->and($comandos)->toContain('echo "clave=${HF_BANCOS_MOTORES//,/-}" >> "$GITHUB_OUTPUT"')
   103	        ->and($cacheComposer)->not->toBeNull();
   104	
   105	    expect((string) file_get_contents($this->raiz.'/tests/navegador/requirements.txt'))
   106	        ->toMatch('/^playwright==\d+\.\d+\.\d+$/m');
   107	
   108	    $scripts = json_decode((string) file_get_contents($this->raiz.'/package.json'), true)['scripts'];
   109	
   110	    expect($scripts['a11y:instalar'])->toContain('-r tests/navegador/requirements.txt')
   111	        ->and($scripts['a11y:instalar'])->toContain('playwright install chromium firefox');
   112	});
   113	
   114	it('corre solo el grupo bancos y cae si alguna prueba se salta', function () {
   115	    $comandos = $this->pasos->pluck('run')->filter()->implode("\n");
   116	    $candado = $this->pasos->first(fn ($p) => ($p['name'] ?? '') === 'Ninguna prueba de banco saltada');
   117	
   118	    expect($comandos)->toContain('vendor/bin/pest --group=bancos --fail-on-incomplete --fail-on-skipped --log-junit build/bancos-junit.xml')
   119	        ->and($candado)->not->toBeNull()
   120	        ->and((string) $candado['run'])->toContain('build/bancos-junit.xml')
   121	        ->and((string) $candado['run'])->toContain('skipped')
   122	        ->and((string) $candado['run'])->toContain('saltadas');
   123	});
   124	
   125	it('sube las capturas y el informe como artefacto de 7 días, también cuando falla', function () {
   126	    $subida = $this->pasos->first(fn ($p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/upload-artifact@'));
   127	
   128	    expect($subida)->not->toBeNull()
   129	        ->and($subida['if'] ?? null)->toBe('always()')
   130	        ->and((string) $subida['with']['path'])->toContain('build/**/capturas/')
   131	        ->and((string) $subida['with']['path'])->toContain('build/bancos-junit.xml')
   132	        ->and($subida['with']['retention-days'] ?? null)->toBe(7);
   133	});
   134	
   135	it('el único secreto que nombra el workflow es el token de solo lectura de composer', function () {
   136	    preg_match_all('/secrets\.([A-Za-z0-9_]+)/', $this->textoFlujo, $m);
   137	
   138	    expect(array_values(array_unique($m[1])))->toBe(['HEFESTO_READ_TOKEN']);
   139	});
   140	
   141	// ─── Un banco nuevo no puede quedar fuera del job ───────────────────────────
   142	
   143	it('toda prueba que lanza un banco de navegador está en el grupo bancos, y solo esas', function () {
   144	    $lanzan = [];
   145	    $agrupados = [];
   146	
   147	    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($this->raiz.'/tests'));
   148	
   149	    foreach ($archivos as $archivo) {
   150	        if (! $archivo->isFile() || $archivo->getExtension() !== 'php' || $archivo->getPathname() === __FILE__) {
   151	            continue;
   152	        }
   153	
   154	        $contenido = (string) file_get_contents($archivo->getPathname());
   155	        $relativo = substr($archivo->getPathname(), strlen($this->raiz) + 1);
   156	
   157	        if (str_contains($contenido, '.venv-a11y/bin/python')) {
   158	            $lanzan[] = $relativo;
   159	        }
   160	
   161	        if (preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", $contenido) === 1) {
   162	            $agrupados[] = $relativo;
   163	        }
   164	    }
   165	
   166	    sort($lanzan);
   167	    sort($agrupados);
   168	
   169	    expect($agrupados)->toBe($lanzan)
   170	        ->and(count($lanzan))->toBeGreaterThanOrEqual(24);
   171	});
   172	
   173	it('todo banco de tests/navegador lo lanza alguna prueba del grupo bancos', function () {
   174	    $grupo = collect(glob($this->raiz.'/tests/*Test.php') ?: [])
   175	        ->map(fn (string $f) => (string) file_get_contents($f))
   176	        ->filter(fn (string $c) => preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", $c) === 1)
   177	        ->implode("\n");
   178	
   179	    $huerfanos = collect(glob($this->raiz.'/tests/navegador/*.py') ?: [])
   180	        ->map(fn (string $f) => basename($f))
   181	        ->reject(fn (string $b) => $b === 'lanzamiento.py')
   182	        ->reject(fn (string $b) => str_contains($grupo, $b))
   183	        ->values()
   184	        ->all();
   185	
   186	    expect($huerfanos)->toBe([]);
   187	});
   188	
   189	it('todo archivo del grupo bancos dispara el workflow cuando cambia', function () {
   190	    $on = $this->flujo['on'] ?? $this->flujo[1] ?? [];
   191	    $paths = $on['pull_request']['paths'] ?? [];
   192	
   193	    $grupo = collect(glob($this->raiz.'/tests/*Test.php') ?: [])
   194	        ->filter(fn (string $f) => preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", (string) file_get_contents($f)) === 1)
   195	        ->map(fn (string $f) => 'tests/'.basename($f))
   196	        ->values();
   197	
   198	    expect($grupo->count())->toBeGreaterThanOrEqual(24)
   199	        ->and($grupo->reject(fn (string $f) => in_array($f, $paths, true))->values()->all())->toBe([]);
   200	});
   201	
   202	// ─── Movimiento reducido y sin 3D en todos los bancos ──────────────────────
   203	
   204	it('todo banco lanza su navegador con las opciones comunes', function () {
   205	    $sinOpciones = [];
   206	
   207	    foreach (glob($this->raiz.'/tests/navegador/*.py') ?: [] as $banco) {
   208	        if (basename($banco) === 'lanzamiento.py') {
   209	            continue;
   210	        }
   211	
   212	        $codigo = (string) file_get_contents($banco);
   213	        $lanzamientos = preg_match_all('/\.launch\(/', $codigo);
   214	        $conOpciones = preg_match_all('/\.launch\(\*\*opciones_de_lanzamiento\(/', $codigo);
   215	
   216	        if ($lanzamientos === 0
   217	            || $lanzamientos !== $conOpciones
   218	            || preg_match('/^from lanzamiento import (motores_activos, )?opciones_de_lanzamiento$/m', $codigo) !== 1) {
   219	            $sinOpciones[] = basename($banco);
   220	        }
--- composer ---
     1	{
     2	    "name": "hefesto/laravel-ui",
     3	    "description": "Sistema de diseño y componentes Blade de Hefesto (tokens oklch, temas claro/oscuro, componentes de panel de datos y tema para Filament).",
     4	    "type": "library",
     5	    "license": "proprietary",
     6	    "require": {
     7	        "php": "^8.4",
     8	        "hefesto/laravel-shared": "^0.2",
     9	        "illuminate/support": "^13.0",
    10	        "illuminate/view": "^13.0"
    11	    },
    12	    "require-dev": {
    13	        "filament/filament": "^5.12.2",
    14	        "orchestra/testbench": "^11.0",
    15	        "pestphp/pest": "^4.0",
    16	        "pestphp/pest-plugin-livewire": "^4.0",
    17	        "laravel/pint": "^1.13",
    18	        "larastan/larastan": "^3.10"
    19	    },
    20	    "autoload": {
    21	        "psr-4": {
    22	            "Hefesto\\Ui\\": "src/"
    23	        }
    24	    },
    25	    "autoload-dev": {
    26	        "psr-4": {
    27	            "Hefesto\\Ui\\Tests\\": "tests/",
    28	            "Workbench\\App\\": "workbench/app/"
    29	        }
    30	    },
    31	    "extra": {
    32	        "laravel": {
    33	            "providers": [
    34	                "Hefesto\\Ui\\HefestoUiServiceProvider"
    35	            ]
    36	        }
    37	    },
    38	    "minimum-stability": "stable",
    39	    "prefer-stable": true,
    40	    "suggest": {
    41	        "filament/filament": "Para usar el plugin HefestoPanel, que viste los paneles con la identidad de Hefesto."
    42	    },
    43	    "conflict": {
    44	        "filament/filament": "<5.12.2"
    45	    },
    46	    "config": {
    47	        "allow-plugins": {
    48	            "pestphp/pest-plugin": true
    49	        }
    50	    },
    51	    "repositories": {
    52	        "hefesto-shared": {
    53	            "type": "vcs",
    54	            "url": "https://github.com/buguenocesar92/hefesto-laravel-shared.git",
    55	            "no-api": true
    56	        }
    57	    },
    58	    "scripts": {
    59	        "test": "pest",
    60	        "stan": "phpstan analyse --memory-limit=1G",
    61	        "lint": "pint --test"
    62	    }
    63	}

exec
/bin/bash -lc "printf '%s\\n' '--- references and runner mentions ---'; rg -n --hidden --glob '"'!vendor/**'"' --glob '"'!node_modules/**'"' 'RUNNER_CI|xeon-ci|self-hosted|runs-on|CI listo|ci-listo|carga-segura|verificar.sh|red-team-fuzzer|universal-pattern-detector|actionlint|gitleaks' .github tests .githooks .superpowers composer.json package.json .gitignore 2>/dev/null; printf '%s\\n' '--- config ---'; nl -ba phpunit.xml; nl -ba tests/Pest.php | sed -n '1,180p'; printf '%s\\n' '--- gitignore ---'; nl -ba .gitignore 2>/dev/null; printf '%s\\n' '--- available minimax scripts ---'; find /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts -maxdepth 1 -type f -printf '%f\\n' 2>/dev/null | sort; printf '%s\\n' '--- worktree status ---'; git status --short --branch" in /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
 succeeded in 0ms:
--- references and runner mentions ---
.superpowers/minimax/sin-xeon/plan.md:1:# Plan: sin-xeon (hefesto-laravel-ui): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»
.superpowers/minimax/sin-xeon/plan.md:5:Las dependencias del worktree las instaló el arquitecto (`composer install` y `npm ci`, por `carga-segura`, desde el `composer.json` de la base; `vendor/`, `composer.lock` y `node_modules/` están ignorados). El constructor no instala nada.
.superpowers/minimax/sin-xeon/plan.md:11:Inventario de `.github/workflows/*` (toda línea con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):
.superpowers/minimax/sin-xeon/plan.md:13:- `.github/workflows/ci.yml:16-17`: **COMENTARIO**. explica el conmutador («El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon». / Un PR desde un fork nunca toca el runner propio: cae al de GitHub.»).
.superpowers/minimax/sin-xeon/plan.md:14:- `.github/workflows/ci.yml:18`: **CI**. job `test` (Pint + PHPStan + Pest): `runs-on` con el conmutador RUNNER_CI → `[self-hosted, xeon-ci]`.
.superpowers/minimax/sin-xeon/plan.md:16:- `.github/workflows/bancos-navegador.yml:72`: **CI**. job `bancos`: ya es `runs-on: ubuntu-24.04`, no cambia.
.superpowers/minimax/sin-xeon/plan.md:17:- `.github/workflows/bancos-navegador.yml:182`: **CI**. job `aviso-fork`: ya es `runs-on: ubuntu-24.04`, no cambia.
.superpowers/minimax/sin-xeon/plan.md:19:Totales: **3 líneas de CI** (1 con el conmutador RUNNER_CI, que cambian), **0 de despliegue**.
.superpowers/minimax/sin-xeon/plan.md:23:- Tests que leen los workflows y siguen en verde con el cambio (ensayado): `tests/WorkflowsSegurosTest.php:41-109` (toda acción fijada por SHA, un solo paso con secreto, un solo paso de Pest; «CI listo» no usa acciones, ni secretos, ni Pest) y `tests/BancosDeNavegadorEnCiTest.php` (solo lee `bancos-navegador.yml`, que no cambia).
.superpowers/minimax/sin-xeon/plan.md:24:- No hay `tools/security/check-workflow-runners*`, `check-toolchain-pins*`, `.github/actionlint.yaml` ni `Makefile`. Ningún test ni herramienta exige el Xeon o RUNNER_CI: **no hay Tarea 2**.
.superpowers/minimax/sin-xeon/plan.md:25:- `actionlint` con shellcheck sale 1 en la base por un aviso previo (SC2086 info en `bancos-navegador.yml:145`, `${HF_BANCOS_MOTORES//,/ }` sin comillas, a propósito). Las verificaciones usan `actionlint -shellcheck=`, sin tocar ese archivo.
.superpowers/minimax/sin-xeon/plan.md:27:Workflows de CI en `pull_request` que «CI listo» NO cubre: `bancos-navegador.yml` (on `pull_request` a develop y main **con filtro `paths`**, y `workflow_dispatch`; jobs `bancos` y `aviso-fork`). No entra al `needs` de «CI listo» porque es otro workflow: si Brain exige solo «CI listo», un PR podría fusionarse con los bancos de navegador en rojo. Para exigirlo habría que nombrar «Bancos de navegador» en el ruleset, teniendo en cuenta que por el `paths` no corre en todo PR (un check requerido que no corre deja el PR esperando).
.superpowers/minimax/sin-xeon/plan.md:40:  `core.hooksPath`, `composer install|update|require`, `npm install|ci` y `carga-segura`. No editar la skill.
.superpowers/minimax/sin-xeon/plan.md:44:- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
.superpowers/minimax/sin-xeon/plan.md:47:## Tarea 1: los workflows de CI corren en ubuntu-24.04 y ci.yml suma «CI listo»
.superpowers/minimax/sin-xeon/plan.md:60: * conmutador RUNNER_CI ni la etiqueta xeon-ci. Este repo no tiene workflows de despliegue con runner propio: si
.superpowers/minimax/sin-xeon/plan.md:61: * aparece uno, la primera prueba cae y obliga a clasificarlo. «CI listo» agrupa los jobs de ci.yml y es el único
.superpowers/minimax/sin-xeon/plan.md:75:it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
.superpowers/minimax/sin-xeon/plan.md:78:    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
.superpowers/minimax/sin-xeon/plan.md:87:        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
.superpowers/minimax/sin-xeon/plan.md:91:it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
.superpowers/minimax/sin-xeon/plan.md:93:    $listo = $jobs['ci-listo'] ?? null;
.superpowers/minimax/sin-xeon/plan.md:95:    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');
.superpowers/minimax/sin-xeon/plan.md:97:    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
.superpowers/minimax/sin-xeon/plan.md:104:        ->and($listo['name'] ?? null)->toBe('CI listo')
.superpowers/minimax/sin-xeon/plan.md:106:        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
.superpowers/minimax/sin-xeon/plan.md:113:it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
.superpowers/minimax/sin-xeon/plan.md:114:    $listo = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs']['ci-listo'] ?? []);
.superpowers/minimax/sin-xeon/plan.md:117:    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');
.superpowers/minimax/sin-xeon/plan.md:134:clasificarlo (hoy no hay ninguno que conservar); (2) ningún workflow de CI nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` y
.superpowers/minimax/sin-xeon/plan.md:135:todo job corre en `ubuntu-24.04`; (3) «CI listo» existe con `if: always()` y su `needs` es exactamente el resto de los
.superpowers/minimax/sin-xeon/plan.md:136:jobs (si alguien agrega un job, cae); (4) el `run` de «CI listo», extraído del YAML y ejecutado con `RESULTADOS` simulado,
.superpowers/minimax/sin-xeon/plan.md:139:Rojo (antes de tocar `ci.yml`; fallan exactamente 7 por aserción: el runner en `ci.yml`, «CI listo» ausente y los 5 casos
.superpowers/minimax/sin-xeon/plan.md:141:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +7 failed, 2 passed" && printf "%s\n" "$o" | grep -qF "ci.yml nombra «RUNNER_CI»" && printf "%s\n" "$o" | grep -qF "ci.yml no tiene el job «ci-listo»"; test $? != 0'`
.superpowers/minimax/sin-xeon/plan.md:147:      # El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon».
.superpowers/minimax/sin-xeon/plan.md:149:      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
.superpowers/minimax/sin-xeon/plan.md:153:      runs-on: ubuntu-24.04
.superpowers/minimax/sin-xeon/plan.md:158:    ci-listo:
.superpowers/minimax/sin-xeon/plan.md:159:      name: CI listo
.superpowers/minimax/sin-xeon/plan.md:162:      runs-on: ubuntu-24.04
.superpowers/minimax/sin-xeon/plan.md:180:1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint -shellcheck= && git diff --quiet 4489736d17bf3bcd0de6872d069c607feaaed455 -- .github/workflows/bancos-navegador.yml && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`
.superpowers/minimax/sin-xeon/plan.md:183:`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`
.superpowers/minimax/sin-xeon/plan.md:186:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`
.superpowers/minimax/sin-xeon/plan.md:190:Cada `<cmd>` envuelto así, de a uno y en orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
.superpowers/minimax/sin-xeon/plan.md:191:1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest && test -d node_modules`
.superpowers/minimax/sin-xeon/plan.md:192:2. `actionlint -shellcheck=` — `actionlint -shellcheck=` sale 0 en la base y con el cambio (ensayado); con shellcheck sale 1 por el aviso previo de `bancos-navegador.yml:145`, fuera de alcance.
.superpowers/minimax/sin-xeon/plan.md:193:3. `~/bin/carga-segura sin-xeon-ui-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never --exclude-group=bancos --fail-on-incomplete --fail-on-skipped && ~/bin/carga-segura sin-xeon-ui-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks` — Pest sin el grupo `bancos` (1116 en la base, 1125 con el cambio, ensayado), PHPStan nivel 8, Pint y los bats del hook. El grupo `bancos` necesita navegador real y corre en GitHub (`bancos-navegador.yml`).
.superpowers/minimax/sin-xeon/plan.md:194:4. `~/bin/carga-segura sin-xeon-rtf -- red-team-fuzzer . && ~/bin/carga-segura sin-xeon-upd -- universal-pattern-detector --with-semgrep .` (los dos salen 0 con el cambio, ensayado; el test usa `Process` con arreglo, no `exec`)
.superpowers/minimax/sin-xeon/plan.md:195:5. `gitleaks git --redact --log-opts="4489736d17bf3bcd0de6872d069c607feaaed455..HEAD" .`
.superpowers/minimax/sin-xeon/plan.md:198:Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
.superpowers/minimax/sin-xeon/plan.md:199:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-ui'`
.superpowers/minimax/sin-xeon/plan.md:206:- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).
.github/workflows/ci.yml:16:    # El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon».
.github/workflows/ci.yml:18:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
.github/workflows/bancos-navegador.yml:72:    runs-on: ubuntu-24.04
.github/workflows/bancos-navegador.yml:182:    runs-on: ubuntu-24.04
.githooks/pre-push:127:# quien empuja y el escaner lo pasa a gitleaks tal cual, que lo parte por
.githooks/pre-commit:13:# ── 1. Secretos: gitleaks sobre lo staged, antes que nada ─────────────────────
.githooks/pre-commit:14:# Por qué existe: un `.gitleaks.toml` que ningún commit ejecuta no protege nada; un
.githooks/pre-commit:15:# `.env` commiteado por error llegaría al historial. Usa el `.gitleaks.toml` de la raíz del repo si existe.
.githooks/pre-commit:16:# Compatible con gitleaks 8.18 (`protect --staged`) y ≥ 8.19 (`git --pre-commit --staged`).
.githooks/pre-commit:17:if command -v gitleaks >/dev/null 2>&1; then
.githooks/pre-commit:18:    if gitleaks git --help >/dev/null 2>&1; then
.githooks/pre-commit:19:        gitleaks_ok=0; gitleaks git --pre-commit --staged --redact --no-banner -v || gitleaks_ok=$?
.githooks/pre-commit:21:        gitleaks_ok=0; gitleaks protect --staged --redact --no-banner -v || gitleaks_ok=$?
.githooks/pre-commit:23:    if [ "$gitleaks_ok" -ne 0 ]; then
.githooks/pre-commit:25:        echo "❌ pre-commit: gitleaks encontró un posible secreto en lo staged. Se canceló." >&2
.githooks/pre-commit:26:        echo "   Sácalo del commit (o, si es un falso positivo, añade la excepción en .gitleaks.toml)." >&2
.githooks/pre-commit:30:    echo "pre-commit: gitleaks no está instalado; NO se escanearon secretos (instálalo: github.com/gitleaks/gitleaks)." >&2
tests/BancosDeNavegadorEnCiTest.php:62:        ->and($this->job['runs-on'] ?? null)->toBe('ubuntu-24.04')
--- config ---
     1	<?xml version="1.0" encoding="UTF-8"?>
     2	<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     3	         bootstrap="vendor/autoload.php" colors="true">
     4	    <testsuites>
     5	        <testsuite name="Package">
     6	            <directory>tests</directory>
     7	        </testsuite>
     8	    </testsuites>
     9	</phpunit>
     1	<?php
     2	
     3	use Hefesto\Ui\Tests\TestCase;
     4	
     5	uses(TestCase::class)->in(__DIR__);
     6	
     7	/*
     8	|--------------------------------------------------------------------------
     9	| Helpers compartidos entre archivos de prueba
    10	|--------------------------------------------------------------------------
    11	|
    12	| Una función que usa MÁS DE UN `*Test.php` vive acá o en `tests/Helpers/`,
    13	| nunca dentro de otro archivo de prueba: eso funciona en la suite entera por
    14	| casualidad (Pest carga todos los archivos antes de ejecutar) y revienta con
    15	| «Call to undefined function» en `pest --parallel` o al correr un archivo solo.
    16	| Lo vigila `ArchivosDePruebaIndependientesTest`.
    17	|
    18	| Pest ya carga `tests/Helpers/` en el arranque (`BootFiles`, con include_once);
    19	| el require explícito es para que quien lea este archivo sepa dónde buscar, y
    20	| no duplica nada.
    21	*/
    22	foreach (glob(__DIR__.'/Helpers/*.php') ?: [] as $helper) {
    23	    require_once $helper;
    24	}
    25	
    26	/*
    27	|--------------------------------------------------------------------------
    28	| Medición de contraste WCAG, compartida
    29	|--------------------------------------------------------------------------
    30	|
    31	| Vivían dentro de `ContrasteTokensTest.php`. Se suben acá porque ahora las usa
    32	| también `FocoVisibleTest.php`, y depender de que un archivo de test declare
    33	| funciones para otro deja el resultado atado al orden alfabético con que Pest
    34	| carga los archivos: un renombre y la suite muere con «undefined function».
    35	| `Pest.php` se carga siempre y primero.
    36	*/
    37	
    38	/** Luminancia relativa W3C (WCAG 2.x, fórmula de sRGB). */
    39	function luminanciaRelativa(string $hex): float
    40	{
    41	    $hex = ltrim($hex, '#');
    42	    [$r, $g, $b] = array_map(fn (string $h) => hexdec($h) / 255, str_split($hex, 2));
    43	
    44	    $canal = fn (float $c) => $c <= 0.04045 ? $c / 12.92 : (($c + 0.055) / 1.055) ** 2.4;
    45	
    46	    return 0.2126 * $canal($r) + 0.7152 * $canal($g) + 0.0722 * $canal($b);
    47	}
    48	
    49	/** Ratio de contraste W3C entre dos colores hex, siempre ≥ 1. */
    50	function ratioContraste(string $hex1, string $hex2): float
    51	{
    52	    $l1 = luminanciaRelativa($hex1);
    53	    $l2 = luminanciaRelativa($hex2);
    54	    [$claro, $oscuro] = $l1 > $l2 ? [$l1, $l2] : [$l2, $l1];
    55	
    56	    return ($claro + 0.05) / ($oscuro + 0.05);
    57	}
    58	
    59	/** El CSS de tokens del paquete. */
    60	function cssHefestoUi(): string
    61	{
    62	    return file_get_contents(__DIR__.'/../resources/css/hefesto-ui.css');
    63	}
    64	
    65	/** El CSS del tema de Filament. */
    66	function cssHefestoUiFilament(): string
    67	{
    68	    return file_get_contents(__DIR__.'/../resources/css/hefesto-ui-filament.css');
    69	}
    70	
    71	/** El primer bloque `{...}` que aparece después de `$ancla` en `$css`. */
    72	function bloqueTrasAncla(string $css, string $ancla): string
    73	{
    74	    $inicio = mb_strpos($css, $ancla);
    75	
    76	    if ($inicio === false) {
    77	        return '';
    78	    }
    79	
    80	    $apertura = mb_strpos($css, '{', $inicio);
    81	    $cierre = mb_strpos($css, '}', $apertura);
    82	
    83	    return mb_substr($css, $apertura, $cierre === false ? null : $cierre - $apertura);
    84	}
    85	
    86	/** El valor hex de `--hf-{$nombre}` dentro de un bloque ya recortado. */
    87	function tokenHex(string $bloque, string $nombre): ?string
    88	{
    89	    if (preg_match('/--hf-'.preg_quote($nombre, '/').':\s*(#[0-9a-fA-F]{6})/', $bloque, $m)) {
    90	        return strtolower($m[1]);
    91	    }
    92	
    93	    return null;
    94	}
    95	
    96	/*
    97	| Resolución de colores que NO son un hex literal
    98	|--------------------------------------------------------------------------
    99	|
   100	| `tokenHex()` solo sabe leer `#rrggbb`, y con eso alcanzaba mientras la única
   101	| hoja medida fuera `hefesto-ui.css`. El tema del panel no es así: en su rama
   102	| oscura los fondos de estado se escriben `color-mix(in srgb, var(--hf-t-brasa)
   103	| 18%, #161e2a)`. Medir solo lo que es hex deja esa mitad de la paleta —la que
   104	| ve un funcionario dentro de un panel Filament— sin una sola comprobación.
   105	|
   106	| La mezcla se calcula sobre sRGB con gamma (que es lo que significa «in srgb»
   107	| en CSS Color 4, frente a «srgb-linear»), y el resultado coincide al segundo
   108	| decimal con los valores leídos píxel a píxel en Chromium 151, Firefox 153 y
   109	| WebKit 26.5 que están en docs/VERIFICACION-NAVEGADOR.md §8.10.
   110	*/
   111	
   112	/** El valor CRUDO de `--hf-{$nombre}` en un bloque ya recortado, sin resolver. */
   113	function tokenValor(string $bloque, string $nombre): ?string
   114	{
   115	    if (preg_match('/--hf-'.preg_quote($nombre, '/').'\s*:\s*([^;}]+)/', $bloque, $m)) {
   116	        return trim($m[1]);
   117	    }
   118	
   119	    return null;
   120	}
   121	
   122	/**
   123	 * Resuelve un valor de color del paquete a `#rrggbb`: sigue las cadenas de
   124	 * `var(--…)` buscando la declaración dentro de `$hoja` y calcula
   125	 * `color-mix(in srgb, A P%, B)`.
   126	 */
   127	function colorResuelto(?string $valor, string $hoja, int $saltos = 0): ?string
   128	{
   129	    $valor = trim((string) $valor);
   130	
   131	    if ($valor === '' || $saltos > 8) {
   132	        return null;
   133	    }
   134	
   135	    if (preg_match('/^#([0-9a-fA-F]{6})$/', $valor, $m)) {
   136	        return '#'.strtolower($m[1]);
   137	    }
   138	
   139	    if (preg_match('/^var\(\s*(--[A-Za-z0-9_-]+)\s*(?:,[^)]*)?\)$/', $valor, $m)) {
   140	        if (preg_match('/'.preg_quote($m[1], '/').'\s*:\s*([^;}]+)/', $hoja, $d)) {
   141	            return colorResuelto($d[1], $hoja, $saltos + 1);
   142	        }
   143	
   144	        return null;
   145	    }
   146	
   147	    if (preg_match('/^color-mix\(\s*in\s+srgb\s*,\s*(.+?)\s+([0-9.]+)%\s*,\s*(.+?)\s*\)$/i', $valor, $m)) {
   148	        $a = colorResuelto($m[1], $hoja, $saltos + 1);
   149	        $b = colorResuelto($m[3], $hoja, $saltos + 1);
   150	
   151	        if ($a === null || $b === null) {
   152	            return null;
   153	        }
   154	
   155	        $peso = ((float) $m[2]) / 100;
   156	        $mezcla = '#';
   157	
   158	        for ($i = 1; $i < 7; $i += 2) {
   159	            $ca = hexdec(substr($a, $i, 2));
   160	            $cb = hexdec(substr($b, $i, 2));
   161	            $mezcla .= str_pad(dechex((int) round($ca * $peso + $cb * (1 - $peso))), 2, '0', STR_PAD_LEFT);
   162	        }
   163	
   164	        return $mezcla;
   165	    }
   166	
   167	    return null;
   168	}
   169	
   170	/** Como `tokenHex()`, pero resolviendo `var()` y `color-mix()` contra la hoja entera. */
   171	function tokenColor(string $bloque, string $hoja, string $nombre): ?string
   172	{
   173	    return colorResuelto(tokenValor($bloque, $nombre), $hoja);
   174	}
--- gitignore ---
     1	/vendor/
     2	composer.lock
     3	# Manifiesto local (no versionado): resuelve `hefesto/laravel-shared` desde la
     4	# copia de trabajo del módulo, para poder ejercitar el contrato antes de que
     5	# exista una versión publicada. Es de esta máquina, no del proyecto.
     6	/composer.local.json
     7	/composer.local.lock
     8	/.phpunit.cache/
     9	
    10	# direnv (tokens locales; NUNCA versionar)
    11	.envrc
    12	.direnv/
    13	
    14	# caché de la reja de accesibilidad (axe-core se descarga o llega por npm)
    15	/scripts/.cache/
    16	/node_modules/
    17	a11y-informe.json
    18	.venv-a11y
    19	/build/
    20	
    21	# Artefactos de herramientas locales (no son configuración del proyecto).
    22	/.claude/
    23	/.mcp.json
    24	CLAUDE.md
    25	auth.json
    26	.env
    27	.env.*
    28	/.superpowers/
    29	
    30	# Generado por `npm run registro` desde el código de los componentes.
    31	/registry.json
    32	.phpunit.result.cache
--- available minimax scripts ---
ci-github.sh
claude-arquitecto.sh
comprobar-entrega.sh
comprobar-patrones.sh
comun.sh
criticos.sh
deepseek.sh
denegar-sensibles.json
minimax-construye.sh
minimax-cuentas.sh
patron-catalogo.sh
proveedores.sh
verificar.sh
zonas-sensibles.txt
--- worktree status ---
## ci/sin-xeon...origin/develop

exec
/bin/bash -lc "printf '%s\\n' '--- verificar.sh ---'; nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh | sed -n '1,260p'; printf '%s\\n' '--- ci-github.sh ---'; nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh | sed -n '1,260p'; printf '%s\\n' '--- minimax constructor command policy ---'; nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh | sed -n '1,280p'" in /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
 succeeded in 0ms:
--- verificar.sh ---
     1	#!/usr/bin/env bash
     2	# verificar.sh: registra una verificación con su CÓDIGO DE SALIDA real.
     3	#
     4	# El constructor (minimax-construye.sh) deja con este script la evidencia de cada comando del
     5	# plan en <repo>/.superpowers/minimax/<slug>/verificacion.txt: la salida Y el código de salida.
     6	# Con `tee` el código se pierde (la tubería devuelve el del tee), y un verificacion.txt sin
     7	# código no distingue un test en verde de uno en rojo.
     8	#
     9	# Uso: bash verificar.sh <slug> <tarea|final> [--rojo] '<comando>'
    10	#
    11	#   <slug>    identificador de la tarea (^[a-z0-9][a-z0-9._-]*$)
    12	#   <tarea>   número de tarea del plan, o 'final' para la verificación de cierre
    13	#   --rojo    el comando TIENE que fallar (el test rojo del TDD): sale 0 si falló y 1 si pasó
    14	#   <comando> una sola cadena; se corre con `bash -c` en la raíz del repo
    15	#
    16	# Lo que queda escrito en verificacion.txt:
    17	#   ### VERIFICAR inicio tarea=<t> rojo=<0|1> cmd=<comando>
    18	#   <salida del comando>          (las líneas que empiezan con '### VERIFICAR' van con '| ' arriba)
    19	#   ### VERIFICAR fin tarea=<t> rojo=<0|1> exit=<código real del comando>
    20	#
    21	# Y lo MISMO, byte a byte, en el espejo: <estado>/minimax-arquitecto/<id>/<slug>/verificacion.espejo.
    22	# El espejo vive fuera del repo: es lo que permite a la compuerta de entrega distinguir un
    23	# verificacion.txt que escribió verificar.sh de uno editado, recortado o renombrado a mano.
    24	#
    25	# Salidas: el código del comando (sin --rojo); 0 si el comando falló y 1 si pasó (con --rojo);
    26	# 64 si el slug, la tarea o el comando no valen; 75 si hay otra verificación del mismo slug en
    27	# curso; 65 si verificacion.txt tiene un bloque abierto (la verificación anterior se cortó).
    28	#
    29	# El comando se evalúa con `bash -c` a propósito: es el comando de verificación del plan, con
    30	# la misma confianza que el código que verifica (lo corre el constructor, que ya ejecuta
    31	# comandos del plan con permisos abiertos). No es entrada de un usuario externo: aceptar el
    32	# comando como una sola cadena es lo que permite tuberías y `set -o pipefail` en la verificación.
    33	set -uo pipefail
    34	
    35	error() { printf 'verificar.sh: %s\n' "$*" >&2; }
    36	
    37	# La última marca de verificacion.txt (línea y texto): los deja _hay_bloque_abierto.
    38	MARCA_NUM=""
    39	MARCA_LINEA=""
    40	
    41	# _con_prefijo: pasa la salida del comando tal cual, pero con '| ' delante de las líneas que
    42	# empiezan por '### VERIFICAR': un comando no puede falsificar una marca del protocolo.
    43	_con_prefijo() {
    44	  local linea
    45	  while IFS= read -r linea || [[ -n "$linea" ]]; do
    46	    if [[ "$linea" == '### VERIFICAR'* ]]; then
    47	      printf '| %s\n' "$linea"
    48	    else
    49	      printf '%s\n' "$linea"
    50	    fi
    51	  done
    52	}
    53	
    54	# _anexar: anexa una línea a verificacion.txt Y al espejo, con los mismos bytes y en el mismo
    55	# orden. Si el espejo no se puede escribir, avisa y sigue: el espejo nunca cambia el resultado
    56	# de una verificación.
    57	_anexar() {
    58	  printf '%s\n' "$1" >> "$verificacion" || { error "no se pudo escribir en $verificacion"; exit 1; }
    59	  if [[ -n "$ESPEJO" ]]; then
    60	    printf '%s\n' "$1" >> "$ESPEJO" 2>/dev/null || error "no se pudo escribir el espejo $ESPEJO"
    61	  fi
    62	}
    63	
    64	# _hay_bloque_abierto <verificacion.txt>: verdadero si la última marca del archivo es un 'inicio'
    65	# sin su 'fin' (la verificación anterior se cortó: el constructor murió, lo mataron o se terminó
    66	# la cuota). Deja el número de línea y el texto de esa marca en MARCA_NUM y MARCA_LINEA.
    67	_hay_bloque_abierto() {
    68	  local archivo="$1" n=0 linea
    69	  MARCA_NUM=""
    70	  MARCA_LINEA=""
    71	  [[ -f "$archivo" ]] || return 1
    72	  while IFS= read -r linea || [[ -n "$linea" ]]; do
    73	    n=$((n + 1))
    74	    # Solo cuentan las marcas del protocolo: las líneas '| ### VERIFICAR ...' son salida del
    75	    # comando, no marcas.
    76	    if [[ "$linea" == '### VERIFICAR '* ]]; then
    77	      MARCA_NUM="$n"
    78	      MARCA_LINEA="$linea"
    79	    fi
    80	  done < "$archivo"
    81	  [[ "$MARCA_LINEA" == '### VERIFICAR inicio '* ]]
    82	}
    83	
    84	if (( $# < 3 )); then
    85	  error "uso: verificar.sh <slug> <tarea|final> [--rojo] '<comando>'"
    86	  exit 64
    87	fi
    88	slug="$1"
    89	tarea="$2"
    90	shift 2
    91	rojo=0
    92	if [[ "${1:-}" == "--rojo" ]]; then
    93	  rojo=1
    94	  shift
    95	fi
    96	if (( $# < 1 )) || [[ -z "${1:-}" ]]; then
    97	  error "falta el comando a verificar"
    98	  exit 64
    99	fi
   100	comando="$1"
   101	
   102	[[ "$slug" =~ ^[a-z0-9][a-z0-9._-]*$ ]] || { error "slug inválido: '$slug'"; exit 64; }
   103	[[ "$tarea" =~ ^[0-9]+$ || "$tarea" == "final" ]] || { error "tarea inválida: '$tarea'"; exit 64; }
   104	
   105	raiz="$(git rev-parse --show-toplevel 2>/dev/null)" || {
   106	  error "no se está dentro de un repo git"
   107	  exit 64
   108	}
   109	verificacion="$raiz/.superpowers/minimax/$slug/verificacion.txt"
   110	mkdir -p "$(dirname "$verificacion")" || { error "no se pudo crear $(dirname "$verificacion")"; exit 1; }
   111	# El comando se corre en la raíz del repo, no en el subdirectorio desde el que se invocó.
   112	cd "$raiz" || { error "no se pudo entrar en la raíz del repo ($raiz)"; exit 1; }
   113	
   114	# El espejo: la misma evidencia, byte a byte, pero FUERA del repo. La ruta es la del estado del
   115	# slug, la misma que calcula comun.sh:iniciar (id = basename de la raíz + sha256 de su realpath).
   116	# Si no se puede escribir, se avisa y se sigue: el espejo nunca cambia el resultado de la
   117	# verificación, solo deja la evidencia sin contraste.
   118	id="$(basename "$raiz")-$(printf '%s' "$(realpath "$raiz")" | sha256sum | cut -c1-12)"
   119	ruta_espejo="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$id/$slug/verificacion.espejo"
   120	espejo_dir="$(dirname "$ruta_espejo")"
   121	ESPEJO=""
   122	
   123	# El candado: una sola verificación por slug a la vez. Vive en el estado del slug (fuera del repo);
   124	# si ese directorio no se pudo crear, al lado de verificacion.txt, con un nombre que no casa con
   125	# 'verificacion*' (la compuerta de entrega rechaza la evidencia hermana).
   126	lock_fd=""
   127	candidatos=()
   128	mkdir -p "$espejo_dir" 2>/dev/null && candidatos+=("$espejo_dir/verificar.lock")
   129	candidatos+=("$(dirname "$verificacion")/.verificar.lock")
   130	for cand in "${candidatos[@]}"; do
   131	  ( : >> "$cand" ) 2>/dev/null || continue
   132	  exec {lock_fd}>>"$cand" || continue
   133	  break
   134	done
   135	if [[ -z "$lock_fd" ]]; then
   136	  error "no se pudo crear el candado de verificación"
   137	  exit 1
   138	fi
   139	# El candado vive hasta que el script termina. Si no se obtiene, hay otra verificación del mismo
   140	# slug en curso: esta no anexa nada y no es un bloque cortado.
   141	if ! flock -n "$lock_fd"; then
   142	  error "otra verificación en curso para $slug; espera a que termine."
   143	  exit 75
   144	fi
   145	
   146	# Un bloque abierto: la última marca de verificacion.txt es un 'inicio' sin su 'fin'. Anexar
   147	# encima lo deja peor (la compuerta lo rechaza tarde); la única salida es rehacer con un slug r2.
   148	if _hay_bloque_abierto "$verificacion"; then
   149	  mensaje="bloque abierto en verificacion.txt (línea $MARCA_NUM: $MARCA_LINEA): la verificación anterior se cortó. No se anexa nada: rehaz con un slug r2 y evidencia desde cero."
   150	  error "$mensaje"
   151	  printf '%s verificar.sh: %s\n' "$(date -Iseconds)" "$mensaje" >> "$(dirname "$verificacion")/bloqueo.md" \
   152	    || error "no se pudo escribir el bloqueo en $(dirname "$verificacion")/bloqueo.md"
   153	  exit 65
   154	fi
   155	
   156	# El espejo se abre recién después de las guardas: mientras no se verificó nada, no se escribe.
   157	if : >> "$ruta_espejo" 2>/dev/null; then
   158	  ESPEJO="$ruta_espejo"
   159	else
   160	  error "no se pudo escribir el espejo $ruta_espejo"
   161	fi
   162	
   163	# El comando va en una sola línea: un salto de línea en el medio rompería el protocolo.
   164	cmd_linea="$(printf '%s' "$comando" | tr '\n' ' ')"
   165	_anexar "$(printf '### VERIFICAR inicio tarea=%s rojo=%d cmd=%s' "$tarea" "$rojo" "$cmd_linea")"
   166	
   167	# El código de salida real del comando (no el de la tubería): lo escribe el propio comando.
   168	finc="$(mktemp "${TMPDIR:-/tmp}/verificar.XXXXXX")" || { error "no se pudo crear el temporal"; exit 1; }
   169	trap 'rm -f "$finc"' EXIT
   170	# Los destinos del tee: el archivo del repo y el espejo. Los dos reciben los mismos bytes.
   171	destinos=(-a "$verificacion")
   172	if [[ -n "$ESPEJO" ]]; then
   173	  destinos+=(-a "$ESPEJO")
   174	fi
   175	{ bash -c "$comando" 2>&1; printf '%s' "$?" > "$finc"; } | _con_prefijo | tee "${destinos[@]}"
   176	rc="$(cat "$finc" 2>/dev/null || echo 1)"
   177	[[ "$rc" =~ ^[0-9]+$ ]] || rc=1
   178	
   179	_anexar "$(printf '### VERIFICAR fin tarea=%s rojo=%d exit=%s' "$tarea" "$rojo" "$rc")"
   180	
   181	if (( rojo == 1 )); then
   182	  # El test rojo del TDD: si el comando pasó, la prueba no probó nada.
   183	  (( rc != 0 )) && exit 0
   184	  exit 1
   185	fi
   186	exit "$rc"
--- ci-github.sh ---
     1	#!/usr/bin/env bash
     2	set -uo pipefail
     3	
     4	error() {
     5	  printf 'ci-github: %s\n' "$*" >&2
     6	}
     7	
     8	if ! command -v jq >/dev/null 2>&1; then
     9	  error 'falta la dependencia jq'
    10	  exit 2
    11	fi
    12	
    13	repo=''
    14	sha=''
    15	timeout_s=5400
    16	interval_s=120
    17	
    18	while (($#)); do
    19	  case "$1" in
    20	    --repo)
    21	      (($# >= 2)) || { error 'falta el valor de --repo'; exit 64; }
    22	      repo="$2"
    23	      shift 2
    24	      ;;
    25	    --sha)
    26	      (($# >= 2)) || { error 'falta el valor de --sha'; exit 64; }
    27	      sha="$2"
    28	      shift 2
    29	      ;;
    30	    --timeout)
    31	      (($# >= 2)) || { error 'falta el valor de --timeout'; exit 64; }
    32	      timeout_s="$2"
    33	      shift 2
    34	      ;;
    35	    --intervalo)
    36	      (($# >= 2)) || { error 'falta el valor de --intervalo'; exit 64; }
    37	      interval_s="$2"
    38	      shift 2
    39	      ;;
    40	    *)
    41	      error "argumento desconocido: $1"
    42	      exit 64
    43	      ;;
    44	  esac
    45	done
    46	
    47	if [[ ! "$repo" =~ ^[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$ ]]; then
    48	  error 'el repo debe tener la forma dueño/repo'
    49	  exit 64
    50	fi
    51	owner="${repo%%/*}"
    52	repo_name="${repo#*/}"
    53	if [[ "$owner" == '.' || "$owner" == '..' || "$repo_name" == '.' || "$repo_name" == '..' ]]; then
    54	  error 'el dueño y el repo no pueden ser . ni ..'
    55	  exit 64
    56	fi
    57	
    58	if [[ -z "$sha" ]]; then
    59	  if ! sha="$(git rev-parse HEAD 2>/dev/null)"; then
    60	    error 'no se pudo obtener HEAD de un repo git'
    61	    exit 64
    62	  fi
    63	fi
    64	if [[ ! "$sha" =~ ^[[:xdigit:]]{40}$ ]]; then
    65	  error 'el sha debe tener 40 caracteres hexadecimales'
    66	  exit 64
    67	fi
    68	
    69	if [[ ! "$timeout_s" =~ ^[0-9]+$ ]] || (( timeout_s < 1 )); then
    70	  error 'el timeout debe ser un entero mayor o igual que 1'
    71	  exit 64
    72	fi
    73	if [[ ! "$interval_s" =~ ^[0-9]+$ ]] || (( interval_s < 1 )); then
    74	  if [[ "$interval_s" != 0 || "${CI_GITHUB_TEST:-}" != 1 ]]; then
    75	    error 'el intervalo debe ser un entero mayor o igual que 1'
    76	    exit 64
    77	  fi
    78	fi
    79	
    80	case "${owner,,}" in
    81	  graneros-municipalidad|muni-graneros) cuenta='muni-graneros' ;;
    82	  hefesto-spa|buguenocesar92) cuenta='buguenocesar92' ;;
    83	  *)
    84	    error "dueño sin cuenta asignada: $owner"
    85	    exit 64
    86	    ;;
    87	esac
    88	
    89	tmp_dir="${TMPDIR:-/tmp}/ci-github.$$"
    90	if ! (umask 077 && mkdir "$tmp_dir"); then
    91	  error 'no se pudo crear el directorio temporal'
    92	  exit 2
    93	fi
    94	trap 'rm -rf "$tmp_dir"' EXIT
    95	
    96	token=''
    97	if ! token="$(
    98	  env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN -u GH_TOKEN \
    99	    gh auth token --hostname github.com --user "$cuenta" 2>"$tmp_dir/token.err"
   100	)"; then
   101	  error "sin token para $cuenta"
   102	  exit 2
   103	fi
   104	if [[ -z "$token" ]]; then
   105	  error "sin token para $cuenta"
   106	  exit 2
   107	fi
   108	
   109	gh_api() {
   110	  local salida="$1"
   111	  local errores="$2"
   112	  shift 2
   113	  GH_TOKEN="$token" env -u GH_HOST -u GH_ENTERPRISE_TOKEN -u GITHUB_ENTERPRISE_TOKEN -u GITHUB_TOKEN \
   114	    gh api --hostname github.com "$@" >"$salida" 2>"$errores"
   115	}
   116	
   117	emitir_reporte() {
   118	  if [[ -f "$tmp_dir/reporte.tsv" ]]; then
   119	    cat "$tmp_dir/reporte.tsv"
   120	  fi
   121	  printf 'ci-github: %s@%s: %d checks, %d verdes, %d no verdes, %d pendientes\n' \
   122	    "$repo" "${sha:0:7}" "$ultimo_total" "$ultimo_verdes" "$ultimo_no_verdes" "$ultimo_pendientes"
   123	}
   124	
   125	inicio="$(date +%s)"
   126	fallidas=0
   127	tuvo_vuelta_buena=0
   128	tuvo_checks=0
   129	ultimo_total=0
   130	ultimo_verdes=0
   131	ultimo_no_verdes=0
   132	ultimo_pendientes=0
   133	
   134	while :; do
   135	  vuelta_ok=0
   136	  commit_ok=0
   137	  if gh_api "$tmp_dir/commit.json" "$tmp_dir/commit.err" "repos/$repo/commits/$sha"; then
   138	    commit_ok=1
   139	  fi
   140	
   141	  if (( !commit_ok )); then
   142	    if grep -Eq 'HTTP (404|422)' "$tmp_dir/commit.err"; then
   143	      error "el commit $sha no existe en $repo o la cuenta $cuenta no tiene acceso: empuja la rama o revisa la cuenta"
   144	      exit 3
   145	    fi
   146	  else
   147	    check_ok=0
   148	    status_ok=0
   149	    if gh_api "$tmp_dir/check-runs.json" "$tmp_dir/check-runs.err" --paginate "repos/$repo/commits/$sha/check-runs"; then
   150	      if jq -s '[.[].check_runs[]]' "$tmp_dir/check-runs.json" >"$tmp_dir/checks.json" 2>"$tmp_dir/jq.err"; then
   151	        check_ok=1
   152	      fi
   153	    fi
   154	    if (( check_ok )) && gh_api "$tmp_dir/status.json" "$tmp_dir/status.err" "repos/$repo/commits/$sha/status"; then
   155	      if jq -e . "$tmp_dir/status.json" >"$tmp_dir/status-valid.json" 2>"$tmp_dir/jq.err"; then
   156	        status_ok=1
   157	      fi
   158	    fi
   159	
   160	    if (( check_ok && status_ok )); then
   161	      if jq -r -n \
   162	        --slurpfile runs "$tmp_dir/checks.json" \
   163	        --slurpfile status "$tmp_dir/status-valid.json" '
   164	        def check_runs:
   165	          ($runs[0] // [])
   166	          | sort_by([(.name // ""), (.id // 0)])
   167	          | group_by(.name // "")
   168	          | map(.[-1])
   169	          | map({
   170	              clase: (if .status != "completed" then "pendiente"
   171	                      elif .conclusion == "success" or .conclusion == "skipped" or .conclusion == "neutral" then "verde"
   172	                      else "no_verde" end),
   173	              valor: (if .status != "completed" then "pendiente" else (.conclusion // "null") end),
   174	              nombre: (.name // ""),
   175	              url: (.html_url // "-")
   176	            });
   177	        def classic_statuses:
   178	          reduce (($status[0].statuses // [])[]) as $item
   179	            ({seen: {}, items: []};
   180	             if .seen[($item.context // "")] then .
   181	             else .seen[($item.context // "")] = true | .items += [$item]
   182	               end)
   183	          | .items
   184	          | map({
   185	              clase: (if .state == "pending" then "pendiente"
   186	                      elif .state == "success" then "verde"
   187	                      else "no_verde" end),
   188	              valor: (.state // "null"),
   189	              nombre: (.context // ""),
   190	              url: (.target_url // "-")
   191	            });
   192	        (check_runs + classic_statuses)
   193	        | sort_by(.nombre)
   194	        | .[]
   195	        | [.clase, .valor, .nombre, .url]
   196	        | @tsv
   197	      ' >"$tmp_dir/reporte.tsv" 2>"$tmp_dir/jq.err"; then
   198	        vuelta_ok=1
   199	      fi
   200	    fi
   201	  fi
   202	
   203	  if (( vuelta_ok )); then
   204	    fallidas=0
   205	    tuvo_vuelta_buena=1
   206	    ultimo_total=0
   207	    ultimo_verdes=0
   208	    ultimo_no_verdes=0
   209	    ultimo_pendientes=0
   210	    : >"$tmp_dir/reporte-formateado.tsv"
   211	    while IFS=$'\t' read -r clase valor nombre url; do
   212	      [[ -n "$clase" ]] || continue
   213	      printf '%s\t%s\t%s\n' "$valor" "$nombre" "$url" >>"$tmp_dir/reporte-formateado.tsv"
   214	      ultimo_total=$((ultimo_total + 1))
   215	      case "$clase" in
   216	        verde) ultimo_verdes=$((ultimo_verdes + 1)) ;;
   217	        no_verde) ultimo_no_verdes=$((ultimo_no_verdes + 1)) ;;
   218	        pendiente) ultimo_pendientes=$((ultimo_pendientes + 1)) ;;
   219	      esac
   220	    done <"$tmp_dir/reporte.tsv"
   221	    mv "$tmp_dir/reporte-formateado.tsv" "$tmp_dir/reporte.tsv"
   222	    if (( ultimo_total > 0 )); then
   223	      tuvo_checks=1
   224	    fi
   225	    if (( ultimo_total > 0 && ultimo_pendientes == 0 )); then
   226	      emitir_reporte
   227	      if (( ultimo_no_verdes > 0 )); then
   228	        exit 1
   229	      fi
   230	      exit 0
   231	    fi
   232	  else
   233	    fallidas=$((fallidas + 1))
   234	    if (( fallidas >= 5 )); then
   235	      if (( tuvo_vuelta_buena )); then
   236	        emitir_reporte
   237	      fi
   238	      error 'API de GitHub no disponible'
   239	      exit 2
   240	    fi
   241	  fi
   242	
   243	  ahora="$(date +%s)"
   244	  if (( ahora - inicio >= timeout_s )); then
   245	    if (( !tuvo_vuelta_buena )); then
   246	      error 'API de GitHub no disponible'
   247	      exit 2
   248	    fi
   249	    if (( !tuvo_checks )); then
   250	      emitir_reporte
   251	      error "no hay checks para $sha: ¿el workflow corre en esta rama?"
   252	      exit 4
   253	    fi
   254	    emitir_reporte
   255	    exit 124
   256	  fi
   257	  if (( interval_s > 0 )); then
   258	    sleep "$interval_s"
   259	  fi
   260	done
--- minimax constructor command policy ---
     1	#!/usr/bin/env bash
     2	# minimax-construye: desde una sesión Claude, MiniMax (headless) implementa el plan que Claude selló con
     3	# `claude-arquitecto.sh sellar|planificar <slug>`. Claude vigila con `claude-arquitecto.sh revisar <slug>`;
     4	# si pide CAMBIOS, se vuelve a correr este script y MiniMax recibe la revisión.
     5	#
     6	# Uso (desde la raíz del repo):  bash minimax-construye.sh <slug>
     7	#
     8	# Automode: mismas herramientas que la sesión principal, sin confirmaciones de permisos.
     9	# Plan y revisiones se conservan en $STATE; la construcción recibe las denegaciones
    10	# de archivos sensibles. MINIMAX_PERMISOS permite elegir otro modo explícitamente.
    11	set -euo pipefail
    12	SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
    13	# shellcheck source=comun.sh disable=SC1091
    14	source "$SCRIPT_DIR/comun.sh"
    15	# shellcheck source=minimax-cuentas.sh disable=SC1091
    16	source "$SCRIPT_DIR/minimax-cuentas.sh"
    17	
    18	slug="${1:-}"
    19	iniciar "$slug"
    20	
    21	[[ -f "$STATE/plan.md" ]] || die "no hay plan sellado: Claude escribe $WORK/plan.md y corre 'claude-arquitecto.sh sellar $slug'"
    22	mkdir -p "$WORK"
    23	cp "$STATE/plan.md" "$WORK/plan.md"   # restaura cualquier edición de MiniMax a la copia
    24	
    25	ronda="$(leer_ronda)"
    26	correcciones=""
    27	# Plan reescrito por el arquitecto: MiniMax debe releerlo entero (Tarea 5 re-plan).
    28	replan_aviso=""
    29	if [[ -f "$STATE/plan-version.txt" ]]; then
    30	  version="$(cat "$STATE/plan-version.txt")"
    31	  if [[ "$version" =~ ^[0-9]{1,3}$ ]] && (( version > 1 )); then
    32	    replan_aviso="El arquitecto reescribió el plan (versión $version): relee plan.md COMPLETO antes de seguir; las tareas ya cumplidas se conservan, las reescritas reemplazan a las anteriores."
    33	  fi
    34	fi
    35	if (( ronda > 0 )) && [[ -f "$STATE/revision-$ronda.md" ]]; then
    36	  if [[ "$(grep -oE 'VEREDICTO: (APROBADO|CAMBIOS)' "$STATE/revision-$ronda.md" | tail -1 || true)" == "VEREDICTO: APROBADO" ]]; then
    37	    echo "La revisión $ronda ya está APROBADA: nada que construir."
    38	    exit 0
    39	  fi
    40	  cp "$STATE/revision-$ronda.md" "$WORK/revision-$ronda.md"
    41	  correcciones="Esta es una ronda de corrección: la revisión $WORK/revision-$ronda.md pidió CAMBIOS. Resuelve cada hallazgo y los cambios necesarios para cumplir los criterios de aceptación."
    42	fi
    43	
    44	# No cargar el agente implementador-tdd del antiguo SDD: exige una sola tarea,
    45	# otra ruta de plan y autorización humana para publicar; contradice este flujo.
    46	BRIEF="Eres el implementador autónomo de César. Completa el objetivo del plan sellado con las herramientas disponibles, verifica los cambios y resuelve las correcciones sin pedir permisos adicionales. Respeta el alcance y no reveles secretos."
    47	
    48	# La evaluación de patrones viaja EN el prompt, no solo en el archivo del plan: el constructor tiene
    49	# que construir el patrón que el arquitecto decidió, con su regla de conveniencia y su enlace, y
    50	# no reinterpretarlo. La misma sección que se selló, sacada del plan por el script de la compuerta.
    51	# Si no se puede extraer, se para: construir con la decisión del arquitecto ausente o equivocada es
    52	# peor que no construir.
    53	if ! seccion_patrones="$(bash "$SCRIPT_DIR/comprobar-patrones.sh" --mostrar "$STATE/plan.md")"; then
    54	  die "no se pudo extraer la evaluación de patrones del plan sellado ($STATE/plan.md): el constructor no puede construir sin la decisión del arquitecto. Si el plan se selló antes de la compuerta de patrones, agrégale la sección '## Patrones de diseño (Refactoring Guru)' y vuelve a sellar con 'claude-arquitecto.sh sellar <slug>'"
    55	fi
    56	[[ -n "$seccion_patrones" ]] \
    57	  || die "el plan sellado ($STATE/plan.md) no trae evaluación de patrones: el constructor no puede construir sin la decisión del arquitecto"
    58	
    59	prompt="Repo: $REPO (rama $(git -C "$REPO" branch --show-current)).
    60	Implementa el objetivo y los criterios de aceptación del plan $WORK/plan.md, tarea por tarea en orden: test primero, código mínimo, verificación.
    61	$replan_aviso
    62	$correcciones
    63	Evaluación de patrones del plan (decidida por el arquitecto):
    64	$seccion_patrones
    65	Si el plan propone un patrón de diseño, construye ESE patrón, con la regla de conveniencia y el enlace que el plan cita. Si el plan dice que no amerita patrón, no introduzcas ninguno.
    66	Registra cada verificación con: bash $SCRIPT_DIR/verificar.sh $slug <N|final> '<comando>'; para el test que debe fallar antes del código, añade --rojo tras la tarea. Escribe en $WORK/verificacion.txt con el código de salida real. Al cerrar cada tarea corre su verificación y no pases a la siguiente hasta verla en verde. Antes de terminar, con tarea final, corre red-team-fuzzer . y universal-pattern-detector --with-semgrep . si cambió algo que no sea documentación, y deja todo commiteado. Revisar rechaza sin llamar a ningún modelo si falta algo de esto.
    67	Trabaja de principio a fin sin pedir permisos ni confirmación para comandos, dependencias, tests, builds, correcciones o commits de esta tarea. Decide los detalles de implementación dentro del alcance.
    68	Commit local por tarea (mensaje en español, sin atribución a IA). Push, merge y despliegues se ejecutan si el objetivo los incluye, después de la revisión; no pidas de nuevo una autorización ya dada. Nunca uses git stash (la pila se comparte con otras sesiones), no cambies de rama, no toques lo que el plan pone fuera de alcance, no edites nada bajo .superpowers/minimax salvo verificacion.txt, bloqueo.md, reporte.md y los archivos auxiliares que el plan pida crear en $WORK (nunca plan.md ni revision-*.md).
    69	Si un hallazgo invalida el plan, documenta el motivo exacto en $WORK/bloqueo.md para que el arquitecto lo ajuste automáticamente; continúa las partes independientes. No conviertas un problema técnico en una solicitud de permiso.
    70	Si en esta corrida el bloqueo quedó RESUELTO (por ejemplo porque el motivo era del entorno y ya no aplica) y el plan se cumple entero, borra $WORK/bloqueo.md al terminar: mientras exista, la revisión pide replanificar y no avanza. Deja el resto de la evidencia en $WORK/verificacion.txt.
    71	Claude revisará todo tu trabajo contra el plan antes de darlo por bueno.
    72	$REGLA_SECRETOS"
    73	
    74	# Identidad git fija desde la config del repo: MiniMax inventó correos de autor en tres rondas
    75	# (cesar@example.com, cesar.bugueno@localhost, cesar@buguenocesar92.cl). César es el único autor.
    76	ident_nombre="$(git -C "$REPO" config user.name || true)"
    77	ident_correo="$(git -C "$REPO" config user.email || true)"
    78	if [[ -z "$ident_nombre" || -z "$ident_correo" ]]; then
    79	  echo "minimax-construye: falta user.name o user.email en la config git de $REPO; configúralos antes de construir" >&2
    80	  exit 1
    81	fi
    82	export GIT_AUTHOR_NAME="$ident_nombre" GIT_COMMITTER_NAME="$ident_nombre"
    83	export GIT_AUTHOR_EMAIL="$ident_correo" GIT_COMMITTER_EMAIL="$ident_correo"
    84	
    85	MCP=(); [[ "${MINIMAX_SIN_MCP:-0}" == 1 ]] && MCP=(--strict-mcp-config)
    86	LOG="$WORK/construccion-$((ronda + 1)).log"
    87	echo "minimax-construye: plan=$STATE/plan.md ronda=$((ronda + 1)) permisos=${MINIMAX_PERMISOS:-bypassPermissions} log=$LOG" >&2
    88	cd "$REPO"
    89	: > "$LOG"   # el log se trunca al empezar y se va anexando: conserva todos los intentos de la corrida
    90	
    91	# Cuentas MiniMax: elige la que tenga saldo y, si se agota a mitad, continúa con la siguiente.
    92	usadas=""
    93	while true; do
    94	  rc_elegir=0
    95	  elegir_cuenta "$usadas" || rc_elegir=$?
    96	  if (( rc_elegir != 0 )); then
    97	    exit "$rc_elegir"
    98	  fi
    99	  echo "minimax-construye: cuenta MiniMax '$CUENTA_NOMBRE'" >&2
   100	  rc=0
   101	  MINIMAX_KEY_FILE="$CUENTA_RUTA" claude-switch minimax -p "$prompt" \
   102	    --append-system-prompt "$BRIEF" \
   103	    --permission-mode "${MINIMAX_PERMISOS:-bypassPermissions}" \
   104	    --settings "$DENEGAR_SENSIBLES" \
   105	    "${MCP[@]}" \
   106	    --max-turns "${MINIMAX_MAX_TURNOS:-150}" 2>&1 | tee -a "$LOG" || rc="${PIPESTATUS[0]}"
   107	  if (( rc == 0 )); then
   108	    exit 0
   109	  fi
   110	  # Solo se rota si la cuenta se quedó sin saldo: un fallo de otro tipo se propaga tal cual.
   111	  estado="$(sondear_cuenta "$CUENTA_RUTA")"
   112	  if [[ "$estado" != "sin_saldo" ]]; then
   113	    exit "$rc"
   114	  fi
   115	  marcar_agotado "minimax-cuenta-$CUENTA_NOMBRE"
   116	  usadas="${usadas:+$usadas }$CUENTA_NOMBRE"
   117	  prompt="$prompt
   118	
   119	Un intento anterior se cortó por falta de saldo: revisa git log y git status, conserva lo hecho y continúa desde ahí."
   120	done

exec
/bin/bash -lc "nl -ba /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh | sed -n '117,330p'; printf '%s\\n' '--- actionlint availability/config references ---'; command -v actionlint || true; rg -n 'Bancos de navegador|CI listo|ruleset|required status|branch protection|ci-github' .superpowers .github README.md docs 2>/dev/null | head -200" in /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
 succeeded in 0ms:
   117	emitir_reporte() {
   118	  if [[ -f "$tmp_dir/reporte.tsv" ]]; then
   119	    cat "$tmp_dir/reporte.tsv"
   120	  fi
   121	  printf 'ci-github: %s@%s: %d checks, %d verdes, %d no verdes, %d pendientes\n' \
   122	    "$repo" "${sha:0:7}" "$ultimo_total" "$ultimo_verdes" "$ultimo_no_verdes" "$ultimo_pendientes"
   123	}
   124	
   125	inicio="$(date +%s)"
   126	fallidas=0
   127	tuvo_vuelta_buena=0
   128	tuvo_checks=0
   129	ultimo_total=0
   130	ultimo_verdes=0
   131	ultimo_no_verdes=0
   132	ultimo_pendientes=0
   133	
   134	while :; do
   135	  vuelta_ok=0
   136	  commit_ok=0
   137	  if gh_api "$tmp_dir/commit.json" "$tmp_dir/commit.err" "repos/$repo/commits/$sha"; then
   138	    commit_ok=1
   139	  fi
   140	
   141	  if (( !commit_ok )); then
   142	    if grep -Eq 'HTTP (404|422)' "$tmp_dir/commit.err"; then
   143	      error "el commit $sha no existe en $repo o la cuenta $cuenta no tiene acceso: empuja la rama o revisa la cuenta"
   144	      exit 3
   145	    fi
   146	  else
   147	    check_ok=0
   148	    status_ok=0
   149	    if gh_api "$tmp_dir/check-runs.json" "$tmp_dir/check-runs.err" --paginate "repos/$repo/commits/$sha/check-runs"; then
   150	      if jq -s '[.[].check_runs[]]' "$tmp_dir/check-runs.json" >"$tmp_dir/checks.json" 2>"$tmp_dir/jq.err"; then
   151	        check_ok=1
   152	      fi
   153	    fi
   154	    if (( check_ok )) && gh_api "$tmp_dir/status.json" "$tmp_dir/status.err" "repos/$repo/commits/$sha/status"; then
   155	      if jq -e . "$tmp_dir/status.json" >"$tmp_dir/status-valid.json" 2>"$tmp_dir/jq.err"; then
   156	        status_ok=1
   157	      fi
   158	    fi
   159	
   160	    if (( check_ok && status_ok )); then
   161	      if jq -r -n \
   162	        --slurpfile runs "$tmp_dir/checks.json" \
   163	        --slurpfile status "$tmp_dir/status-valid.json" '
   164	        def check_runs:
   165	          ($runs[0] // [])
   166	          | sort_by([(.name // ""), (.id // 0)])
   167	          | group_by(.name // "")
   168	          | map(.[-1])
   169	          | map({
   170	              clase: (if .status != "completed" then "pendiente"
   171	                      elif .conclusion == "success" or .conclusion == "skipped" or .conclusion == "neutral" then "verde"
   172	                      else "no_verde" end),
   173	              valor: (if .status != "completed" then "pendiente" else (.conclusion // "null") end),
   174	              nombre: (.name // ""),
   175	              url: (.html_url // "-")
   176	            });
   177	        def classic_statuses:
   178	          reduce (($status[0].statuses // [])[]) as $item
   179	            ({seen: {}, items: []};
   180	             if .seen[($item.context // "")] then .
   181	             else .seen[($item.context // "")] = true | .items += [$item]
   182	               end)
   183	          | .items
   184	          | map({
   185	              clase: (if .state == "pending" then "pendiente"
   186	                      elif .state == "success" then "verde"
   187	                      else "no_verde" end),
   188	              valor: (.state // "null"),
   189	              nombre: (.context // ""),
   190	              url: (.target_url // "-")
   191	            });
   192	        (check_runs + classic_statuses)
   193	        | sort_by(.nombre)
   194	        | .[]
   195	        | [.clase, .valor, .nombre, .url]
   196	        | @tsv
   197	      ' >"$tmp_dir/reporte.tsv" 2>"$tmp_dir/jq.err"; then
   198	        vuelta_ok=1
   199	      fi
   200	    fi
   201	  fi
   202	
   203	  if (( vuelta_ok )); then
   204	    fallidas=0
   205	    tuvo_vuelta_buena=1
   206	    ultimo_total=0
   207	    ultimo_verdes=0
   208	    ultimo_no_verdes=0
   209	    ultimo_pendientes=0
   210	    : >"$tmp_dir/reporte-formateado.tsv"
   211	    while IFS=$'\t' read -r clase valor nombre url; do
   212	      [[ -n "$clase" ]] || continue
   213	      printf '%s\t%s\t%s\n' "$valor" "$nombre" "$url" >>"$tmp_dir/reporte-formateado.tsv"
   214	      ultimo_total=$((ultimo_total + 1))
   215	      case "$clase" in
   216	        verde) ultimo_verdes=$((ultimo_verdes + 1)) ;;
   217	        no_verde) ultimo_no_verdes=$((ultimo_no_verdes + 1)) ;;
   218	        pendiente) ultimo_pendientes=$((ultimo_pendientes + 1)) ;;
   219	      esac
   220	    done <"$tmp_dir/reporte.tsv"
   221	    mv "$tmp_dir/reporte-formateado.tsv" "$tmp_dir/reporte.tsv"
   222	    if (( ultimo_total > 0 )); then
   223	      tuvo_checks=1
   224	    fi
   225	    if (( ultimo_total > 0 && ultimo_pendientes == 0 )); then
   226	      emitir_reporte
   227	      if (( ultimo_no_verdes > 0 )); then
   228	        exit 1
   229	      fi
   230	      exit 0
   231	    fi
   232	  else
   233	    fallidas=$((fallidas + 1))
   234	    if (( fallidas >= 5 )); then
   235	      if (( tuvo_vuelta_buena )); then
   236	        emitir_reporte
   237	      fi
   238	      error 'API de GitHub no disponible'
   239	      exit 2
   240	    fi
   241	  fi
   242	
   243	  ahora="$(date +%s)"
   244	  if (( ahora - inicio >= timeout_s )); then
   245	    if (( !tuvo_vuelta_buena )); then
   246	      error 'API de GitHub no disponible'
   247	      exit 2
   248	    fi
   249	    if (( !tuvo_checks )); then
   250	      emitir_reporte
   251	      error "no hay checks para $sha: ¿el workflow corre en esta rama?"
   252	      exit 4
   253	    fi
   254	    emitir_reporte
   255	    exit 124
   256	  fi
   257	  if (( interval_s > 0 )); then
   258	    sleep "$interval_s"
   259	  fi
   260	done
--- actionlint availability/config references ---
/home/cesar/.local/bin/actionlint
.github/workflows/bancos-navegador.yml:1:name: Bancos de navegador
.github/workflows/bancos-navegador.yml:66:    name: Bancos de navegador
.superpowers/minimax/sin-xeon/plan.md:1:# Plan: sin-xeon (hefesto-laravel-ui): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»
.superpowers/minimax/sin-xeon/plan.md:23:- Tests que leen los workflows y siguen en verde con el cambio (ensayado): `tests/WorkflowsSegurosTest.php:41-109` (toda acción fijada por SHA, un solo paso con secreto, un solo paso de Pest; «CI listo» no usa acciones, ni secretos, ni Pest) y `tests/BancosDeNavegadorEnCiTest.php` (solo lee `bancos-navegador.yml`, que no cambia).
.superpowers/minimax/sin-xeon/plan.md:27:Workflows de CI en `pull_request` que «CI listo» NO cubre: `bancos-navegador.yml` (on `pull_request` a develop y main **con filtro `paths`**, y `workflow_dispatch`; jobs `bancos` y `aviso-fork`). No entra al `needs` de «CI listo» porque es otro workflow: si Brain exige solo «CI listo», un PR podría fusionarse con los bancos de navegador en rojo. Para exigirlo habría que nombrar «Bancos de navegador» en el ruleset, teniendo en cuenta que por el `paths` no corre en todo PR (un check requerido que no corre deja el PR esperando).
.superpowers/minimax/sin-xeon/plan.md:47:## Tarea 1: los workflows de CI corren en ubuntu-24.04 y ci.yml suma «CI listo»
.superpowers/minimax/sin-xeon/plan.md:61: * aparece uno, la primera prueba cae y obliga a clasificarlo. «CI listo» agrupa los jobs de ci.yml y es el único
.superpowers/minimax/sin-xeon/plan.md:62: * check que exige el ruleset de la organización: su `needs` nombra a todos los demás jobs y cae si alguno no
.superpowers/minimax/sin-xeon/plan.md:91:it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
.superpowers/minimax/sin-xeon/plan.md:104:        ->and($listo['name'] ?? null)->toBe('CI listo')
.superpowers/minimax/sin-xeon/plan.md:113:it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
.superpowers/minimax/sin-xeon/plan.md:117:    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');
.superpowers/minimax/sin-xeon/plan.md:135:todo job corre en `ubuntu-24.04`; (3) «CI listo» existe con `if: always()` y su `needs` es exactamente el resto de los
.superpowers/minimax/sin-xeon/plan.md:136:jobs (si alguien agrega un job, cae); (4) el `run` de «CI listo», extraído del YAML y ejecutado con `RESULTADOS` simulado,
.superpowers/minimax/sin-xeon/plan.md:139:Rojo (antes de tocar `ci.yml`; fallan exactamente 7 por aserción: el runner en `ci.yml`, «CI listo» ausente y los 5 casos
.superpowers/minimax/sin-xeon/plan.md:159:      name: CI listo
.superpowers/minimax/sin-xeon/plan.md:183:`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`
.superpowers/minimax/sin-xeon/plan.md:186:2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`
.superpowers/minimax/sin-xeon/plan.md:198:Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
.superpowers/minimax/sin-xeon/plan.md:199:`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-ui'`
.superpowers/minimax/sin-xeon/plan.md:205:- `bancos-navegador.yml` (ya en ubuntu-24.04; su SC2086 de la línea 145 tampoco se toca) y su inclusión en el ruleset.
.superpowers/minimax/sin-xeon/plan.md:206:- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).

codex
El contraste ya muestra dos riesgos de intención importantes: el agregador sólo puede conocer los jobs de `ci.yml`, mientras que los bancos viven en otro workflow; además, la comprobación remota propuesta acepta cualquier conjunto de checks verdes y no exige que exista `CI listo`. Estoy terminando de revisar los comandos y las aserciones para separar objeciones reales de observaciones menores.
exec
/bin/bash -lc "nl -ba .superpowers/minimax/sin-xeon/plan.md | sed -n '1,230p'" in /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
 succeeded in 0ms:
     1	# Plan: sin-xeon (hefesto-laravel-ui): el CI sale del Xeon a ubuntu-24.04 hospedado y suma «CI listo»
     2	
     3	Entidad: **Hefesto** (org `Hefesto-spa`). Repo `Hefesto-spa/hefesto-laravel-ui`. Rama `ci/sin-xeon` desde `origin/develop`, worktree
     4	`/home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon`. Base de sellado `4489736d17bf3bcd0de6872d069c607feaaed455`. Rama destino del PR: `develop`. Directiva de Brain (4-dic): el Xeon se va.
     5	Las dependencias del worktree las instaló el arquitecto (`composer install` y `npm ci`, por `carga-segura`, desde el `composer.json` de la base; `vendor/`, `composer.lock` y `node_modules/` están ignorados). El constructor no instala nada.
     6	
     7	## Datos de cliente: no
     8	
     9	## Diagnóstico (origin/develop `4489736d`)
    10	
    11	Inventario de `.github/workflows/*` (toda línea con `RUNNER_CI`, `xeon`, `self-hosted` o `runs-on`):
    12	
    13	- `.github/workflows/ci.yml:16-17`: **COMENTARIO**. explica el conmutador («El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon». / Un PR desde un fork nunca toca el runner propio: cae al de GitHub.»).
    14	- `.github/workflows/ci.yml:18`: **CI**. job `test` (Pint + PHPStan + Pest): `runs-on` con el conmutador RUNNER_CI → `[self-hosted, xeon-ci]`.
    15	- `.github/workflows/bancos-navegador.yml:3`: **COMENTARIO**. «ya no corren en el Xeon (regla del 2-dic)»: historia, no cambia.
    16	- `.github/workflows/bancos-navegador.yml:72`: **CI**. job `bancos`: ya es `runs-on: ubuntu-24.04`, no cambia.
    17	- `.github/workflows/bancos-navegador.yml:182`: **CI**. job `aviso-fork`: ya es `runs-on: ubuntu-24.04`, no cambia.
    18	
    19	Totales: **3 líneas de CI** (1 con el conmutador RUNNER_CI, que cambian), **0 de despliegue**.
    20	
    21	- No hay workflows de despliegue: `.github/workflows/` tiene `ci.yml` y `bancos-navegador.yml`, los dos de CI. Líneas de despliegue: **0**.
    22	- Mencionan «xeon» sin exigirlo: `.githooks/pre-push:40` y `tests/githooks/pre-push-tags.bats:19,24,114` (nombre de archivo `pre-push.xeon-strix-original`), `CHANGELOG.md` y `.superpowers/`. Fuera de alcance.
    23	- Tests que leen los workflows y siguen en verde con el cambio (ensayado): `tests/WorkflowsSegurosTest.php:41-109` (toda acción fijada por SHA, un solo paso con secreto, un solo paso de Pest; «CI listo» no usa acciones, ni secretos, ni Pest) y `tests/BancosDeNavegadorEnCiTest.php` (solo lee `bancos-navegador.yml`, que no cambia).
    24	- No hay `tools/security/check-workflow-runners*`, `check-toolchain-pins*`, `.github/actionlint.yaml` ni `Makefile`. Ningún test ni herramienta exige el Xeon o RUNNER_CI: **no hay Tarea 2**.
    25	- `actionlint` con shellcheck sale 1 en la base por un aviso previo (SC2086 info en `bancos-navegador.yml:145`, `${HF_BANCOS_MOTORES//,/ }` sin comillas, a propósito). Las verificaciones usan `actionlint -shellcheck=`, sin tocar ese archivo.
    26	
    27	Workflows de CI en `pull_request` que «CI listo» NO cubre: `bancos-navegador.yml` (on `pull_request` a develop y main **con filtro `paths`**, y `workflow_dispatch`; jobs `bancos` y `aviso-fork`). No entra al `needs` de «CI listo» porque es otro workflow: si Brain exige solo «CI listo», un PR podría fusionarse con los bancos de navegador en rojo. Para exigirlo habría que nombrar «Bancos de navegador» en el ruleset, teniendo en cuenta que por el `paths` no corre en todo PR (un check requerido que no corre deja el PR esperando).
    28	
    29	Por qué `ubuntu-24.04` y no `ubuntu-latest`: imagen fijada, como el scaffold; una imagen que cambia sola rompe el CI sin aviso.
    30	
    31	## Patrones de diseño (Refactoring Guru)
    32	
    33	- No amerita: es configuración de CI y un test de política.
    34	
    35	## Restricciones del constructor (obligatorias)
    36	
    37	- Constructor: **MiniMax** (`minimax-construye.sh`). Zona no sensible por decisión del coordinador.
    38	- Prohibido: Docker, red (`git fetch`/`pull`, `gh`), push, PR, tags, merge, `git stash`, `reset`, `rebase`, `checkout` de rama,
    39	  `commit --amend`, `pkill`, `CARGA_MAX_*`, cualquier variable `*_OMITIR`, `SKIP_PREPUSH_TESTS`, saltar hooks (`--no-verify`),
    40	  `core.hooksPath`, `composer install|update|require`, `npm install|ci` y `carga-segura`. No editar la skill.
    41	- Solo se tocan `.github/workflows/ci.yml` y `tests/CiSinXeonTest.php` (nuevo). Ningún otro archivo, ningún otro workflow.
    42	- Pest corre sobre archivos concretos, nunca la suite entera (la suite completa la corre el arquitecto y GitHub).
    43	- Mensajes de commit en español, sin atribución a IA ni `Co-Authored-By`.
    44	- `verificacion.txt` solo lo anexa `verificar.sh`: nunca se edita, recorta ni renombra.
    45	- Todo comando lleva `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
    46	
    47	## Tarea 1: los workflows de CI corren en ubuntu-24.04 y ci.yml suma «CI listo»
    48	
    49	Archivos: `tests/CiSinXeonTest.php` (nuevo) y `.github/workflows/ci.yml`.
    50	
    51	Test primero, `tests/CiSinXeonTest.php`, con exactamente este contenido:
    52	```php
    53	<?php
    54	
    55	use Symfony\Component\Process\Process;
    56	use Symfony\Component\Yaml\Yaml;
    57	
    58	/*
    59	 * El Xeon se va (directiva del 4-dic): todo job de CI corre en GitHub hospedado, en ubuntu-24.04 fijo, sin el
    60	 * conmutador RUNNER_CI ni la etiqueta xeon-ci. Este repo no tiene workflows de despliegue con runner propio: si
    61	 * aparece uno, la primera prueba cae y obliga a clasificarlo. «CI listo» agrupa los jobs de ci.yml y es el único
    62	 * check que exige el ruleset de la organización: su `needs` nombra a todos los demás jobs y cae si alguno no
    63	 * terminó en success o skipped.
    64	 */
    65	const CI_SIN_XEON_WORKFLOWS = ['bancos-navegador.yml', 'ci.yml'];
    66	
    67	it('el repo solo tiene workflows de CI, ninguno de despliegue con runner propio', function () {
    68	    $raiz = dirname(__DIR__).'/.github/workflows/';
    69	    $archivos = array_map('basename', array_merge(glob($raiz.'*.yml') ?: [], glob($raiz.'*.yaml') ?: []));
    70	    sort($archivos);
    71	
    72	    expect($archivos)->toBe(CI_SIN_XEON_WORKFLOWS);
    73	});
    74	
    75	it('ningún workflow de CI nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
    76	    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);
    77	
    78	    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
    79	        expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} nombra «{$prohibido}»");
    80	    }
    81	
    82	    $jobs = (array) (Yaml::parse($texto)['jobs'] ?? []);
    83	
    84	    expect($jobs)->not->toBeEmpty();
    85	
    86	    foreach ($jobs as $nombre => $job) {
    87	        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
    88	    }
    89	})->with(CI_SIN_XEON_WORKFLOWS);
    90	
    91	it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
    92	    $jobs = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs'] ?? []);
    93	    $listo = $jobs['ci-listo'] ?? null;
    94	
    95	    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');
    96	
    97	    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    98	    $needs = (array) ($listo['needs'] ?? []);
    99	    sort($resto);
   100	    sort($needs);
   101	
   102	    expect($resto)->not->toBeEmpty()
   103	        ->and($needs)->toBe($resto)
   104	        ->and($listo['name'] ?? null)->toBe('CI listo')
   105	        ->and($listo['if'] ?? null)->toBe('always()')
   106	        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
   107	        ->and($listo['timeout-minutes'] ?? null)->toBe(5)
   108	        ->and($listo['permissions'] ?? null)->toBe([])
   109	        ->and($listo['steps'] ?? [])->toHaveCount(1)
   110	        ->and($listo['steps'][0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"]);
   111	});
   112	
   113	it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
   114	    $listo = (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs']['ci-listo'] ?? []);
   115	    $script = (string) ($listo['steps'][0]['run'] ?? '');
   116	
   117	    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');
   118	
   119	    // Como lo corre GitHub: bash --noprofile --norc -eo pipefail, con RESULTADOS en el entorno.
   120	    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', $script], null, ['RESULTADOS' => $resultados]);
   121	    $proceso->run();
   122	
   123	    expect($proceso->getExitCode())->toBe($esperado, "RESULTADOS={$resultados}: ".$proceso->getOutput().$proceso->getErrorOutput());
   124	})->with([
   125	    'todos en success' => ['success success', 0],
   126	    'success y skipped' => ['success skipped', 0],
   127	    'todos en skipped' => ['skipped skipped', 0],
   128	    'uno en failure' => ['success failure', 1],
   129	    'uno en cancelled' => ['cancelled success', 1],
   130	]);
   131	```
   132	
   133	Qué prueba: (1) la lista de workflows del repo es exactamente la de CI, así que un workflow de despliegue nuevo obliga a
   134	clasificarlo (hoy no hay ninguno que conservar); (2) ningún workflow de CI nombra `RUNNER_CI`, `xeon-ci` ni `self-hosted` y
   135	todo job corre en `ubuntu-24.04`; (3) «CI listo» existe con `if: always()` y su `needs` es exactamente el resto de los
   136	jobs (si alguien agrega un job, cae); (4) el `run` de «CI listo», extraído del YAML y ejecutado con `RESULTADOS` simulado,
   137	pasa con success/skipped y falla con failure/cancelled. `symfony/process` llega por Laravel/Testbench (ya en `vendor/`).
   138	
   139	Rojo (antes de tocar `ci.yml`; fallan exactamente 7 por aserción: el runner en `ci.yml`, «CI listo» ausente y los 5 casos
   140	del paso; pasan 2):
   141	`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 --rojo 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php 2>&1)"; printf "%s\n" "$o"; printf "%s\n" "$o" | grep -qE "Tests: +7 failed, 2 passed" && printf "%s\n" "$o" | grep -qF "ci.yml nombra «RUNNER_CI»" && printf "%s\n" "$o" | grep -qF "ci.yml no tiene el job «ci-listo»"; test $? != 0'`
   142	
   143	Implementación (solo `.github/workflows/ci.yml`):
   144	
   145	- `.github/workflows/ci.yml:16-18` (job `test`): las tres líneas de antes
   146	  ```yaml
   147	      # El CI corre en el Xeon cuando la variable de repo RUNNER_CI vale «xeon».
   148	      # Un PR desde un fork nunca toca el runner propio: cae al de GitHub.
   149	      runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   150	  ```
   151	  quedan en una sola:
   152	  ```yaml
   153	      runs-on: ubuntu-24.04
   154	  ```
   155	- Al final del archivo, después de `ci.yml:61` (el `run` del paso «Pest»), una línea en blanco y este job (dentro de `jobs:`, con dos espacios de
   156	  indentación como los demás), literal:
   157	  ```yaml
   158	    ci-listo:
   159	      name: CI listo
   160	      if: always()
   161	      needs: [test]
   162	      runs-on: ubuntu-24.04
   163	      timeout-minutes: 5
   164	      permissions: {}
   165	      steps:
   166	        - name: Todos los jobs de CI terminaron en success o skipped
   167	          env:
   168	            RESULTADOS: ${{ join(needs.*.result, ' ') }}
   169	          run: |
   170	            for r in $RESULTADOS; do
   171	              case "$r" in
   172	                success|skipped) ;;
   173	                *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
   174	              esac
   175	            done
   176	  ```
   177	- Nada más cambia: ni el resto de los jobs, ni `on`, ni `permissions`, ni otros workflows.
   178	
   179	Verde (código 0):
   180	1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'o="$(php -d memory_limit=1G vendor/bin/pest --colors=never tests/CiSinXeonTest.php tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php 2>&1)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "[0-9]+ failed" && vendor/bin/pint --test tests/CiSinXeonTest.php && actionlint -shellcheck= && git diff --quiet 4489736d17bf3bcd0de6872d069c607feaaed455 -- .github/workflows/bancos-navegador.yml && test -z "$(git grep -nE "RUNNER_CI|xeon-ci|self-hosted" -- .github)"'`
   181	
   182	Commit (una sola invocación de shell, literal):
   183	`m="$(mktemp)" && printf '%s\n\n%s\n' "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" "El Xeon se va: el conmutador RUNNER_CI ya no tiene a dónde mandar los jobs y queda ubuntu-24.04 fijo, la misma imagen que el scaffold. «CI listo» agrupa todos los jobs de ci.yml para que el ruleset de la organización exija un solo check, y cae si alguno no terminó en success o skipped." >"$m" && git add -- tests/CiSinXeonTest.php && git -c core.fsmonitor=false commit --only -F "$m" -- .github/workflows/ci.yml tests/CiSinXeonTest.php; r=$?; rm -f "$m"; exit $r`
   184	
   185	Alcance, tras el commit (un commit, dos archivos exactos, árbol limpio):
   186	2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon 1 'test "$(git rev-list --count 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "ci: el CI corre en ubuntu-24.04 hospedado y suma el job agregador «CI listo»" && test "$(git diff --name-only 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/CiSinXeonTest.php " && test -z "$(git status --porcelain)"'`
   187	
   188	## Verificación final (la corre el ARQUITECTO, no el constructor; ninguna necesita Docker)
   189	
   190	Cada `<cmd>` envuelto así, de a uno y en orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final '<cmd>'` → código 0:
   191	1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v bats && test -x "$HOME/bin/carga-segura" && test -x vendor/bin/pest && test -d node_modules`
   192	2. `actionlint -shellcheck=` — `actionlint -shellcheck=` sale 0 en la base y con el cambio (ensayado); con shellcheck sale 1 por el aviso previo de `bancos-navegador.yml:145`, fuera de alcance.
   193	3. `~/bin/carga-segura sin-xeon-ui-suite -- php -d memory_limit=1G vendor/bin/pest --colors=never --exclude-group=bancos --fail-on-incomplete --fail-on-skipped && ~/bin/carga-segura sin-xeon-ui-stan -- composer stan && vendor/bin/pint --test && bats tests/githooks` — Pest sin el grupo `bancos` (1116 en la base, 1125 con el cambio, ensayado), PHPStan nivel 8, Pint y los bats del hook. El grupo `bancos` necesita navegador real y corre en GitHub (`bancos-navegador.yml`).
   194	4. `~/bin/carga-segura sin-xeon-rtf -- red-team-fuzzer . && ~/bin/carga-segura sin-xeon-upd -- universal-pattern-detector --with-semgrep .` (los dos salen 0 con el cambio, ensayado; el test usa `Process` con arreglo, no `exec`)
   195	5. `gitleaks git --redact --log-opts="4489736d17bf3bcd0de6872d069c607feaaed455..HEAD" .`
   196	6. `git merge-base --is-ancestor 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD && test "$(git rev-list --count 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD)" = 1 && test -z "$(git diff --name-only 4489736d17bf3bcd0de6872d069c607feaaed455 HEAD -- .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B 4489736d17bf3bcd0de6872d069c607feaaed455..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`
   197	
   198	Remoto, que registra el ARQUITECTO tras empujar `ci/sin-xeon` y abrir el PR a `develop` (prueba de ejecución real en GitHub hospedado, con «CI listo» incluido). Salida esperada: 0.
   199	`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" sin-xeon final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-ui'`
   200	
   201	## Fuera de alcance
   202	
   203	- Despliegue: el repo no tiene workflows de despliegue; si apareciera uno, no se toca en este plan.
   204	- Docs, README, CHANGELOG, `.superpowers/` y los hooks de `.githooks/` (solo nombran `xeon` en un nombre de archivo).
   205	- `bancos-navegador.yml` (ya en ubuntu-24.04; su SC2086 de la línea 145 tampoco se toca) y su inclusión en el ruleset.
   206	- La variable de repo `RUNNER_CI` en GitHub y el ruleset de la organización (los ajusta Brain).
   207	- Cualquier otro cambio en `ci.yml` (acciones, pasos, permisos, triggers).
   208	
   209	PLAN_LISTO

exec
/bin/bash -lc "printf '%s\\n' '--- process dependency evidence ---'; rg -n 'symfony/process|Symfony\\\\\\\\Component\\\\\\\\Process' composer.json composer.lock vendor/composer/installed.php vendor 2>/dev/null | head -80; printf '%s\\n' '--- yaml dependency evidence ---'; rg -n 'symfony/yaml|Symfony\\\\\\\\Component\\\\\\\\Yaml' composer.json composer.lock vendor/composer/installed.php vendor 2>/dev/null | head -80; printf '%s\\n' '--- installed metadata files ---'; ls -l composer.lock vendor/composer/installed.php 2>/dev/null || true" in /home/cesar/ai-worktrees/hefesto-laravel-ui-sin-xeon
 succeeded in 260ms:
--- process dependency evidence ---
vendor/composer/installed.php:1758:        'symfony/process' => array(
vendor/composer/installed.php:1763:            'install_path' => __DIR__ . '/../symfony/process',
composer.lock:1212:                "symfony/process": "^7.4.5 || ^8.0.5",
composer.lock:1544:                "symfony/process": "^5.4 | ^6.0 | ^7.0 || ^8.0",
composer.lock:3432:                "symfony/process": "^7.4|^8.0",
composer.lock:4088:                "symfony/process": "^7.4|^8.0",
composer.lock:4188:                "symfony/process": "^7.4|^8.0",
composer.lock:4274:                "symfony/process": "^7.4|^8.0",
composer.lock:4280:                "symfony/process": "For PGP/MIME signing and encryption support"
composer.lock:5331:            "name": "symfony/process",
composer.lock:5335:                "url": "https://github.com/symfony/process.git",
composer.lock:5340:                "url": "https://api.github.com/repos/symfony/process/zipball/2c176461fd9614ffa1bb292ca7c95205d0e928c9",
composer.lock:5357:                    "Symfony\\Component\\Process\\": ""
composer.lock:5380:                "source": "https://github.com/symfony/process/tree/v8.2.0"
composer.lock:5960:                "symfony/process": "^7.4|^8.0",
composer.lock:6480:                "symfony/process": "^7.4.5 || ^8.0.5"
composer.lock:9240:                "symfony/process": "^6.0|^7.0|^8.0"
composer.lock:9294:                "symfony/process": "^7.4.5|^8.0.5",
composer.lock:9363:                "symfony/process": "^7.4.5|^8.0.5",
composer.lock:9376:                "symfony/process": "Required to use Orchestra\\Testbench\\remote function (^7.4|^8.0).",
composer.lock:9444:                "symfony/process": "^7.4|^8.0",
composer.lock:9580:                "symfony/process": "^7.4.13|^8.1.0"
composer.lock:10336:                "symfony/process": "^5.2"
composer.lock:11473:                "symfony/process": "^7.4.17"
composer.lock:12252:                "symfony/process": "^5.4|^6.4|^7.1|^8.0"
vendor/league/commonmark/composer.json:46:        "symfony/process": "^5.4 | ^6.0 | ^7.0 || ^8.0",
vendor/sebastian/diff/composer.json:34:        "symfony/process": "^7.4.17"
vendor/phpstan/phpdoc-parser/composer.json:17:		"symfony/process": "^5.2"
vendor/brianium/paratest/composer.json:49:        "symfony/process": "^7.4.5 || ^8.0.5"
vendor/spatie/shiki-php/composer.json:25:        "symfony/process": "^5.4|^6.4|^7.1|^8.0"
vendor/composer/autoload_psr4.php:42:    'Symfony\\Component\\Process\\' => array($vendorDir . '/symfony/process'),
vendor/composer/installed.php:1758:        'symfony/process' => array(
vendor/composer/installed.php:1763:            'install_path' => __DIR__ . '/../symfony/process',
vendor/composer/autoload_static.php:125:            'Symfony\\Component\\Process\\' => 26,
vendor/composer/autoload_static.php:428:        'Symfony\\Component\\Process\\' => 
vendor/composer/autoload_static.php:430:            0 => __DIR__ . '/..' . '/symfony/process',
vendor/composer/installed.json:256:                "symfony/process": "^7.4.5 || ^8.0.5"
vendor/composer/installed.json:3247:                "symfony/process": "^7.4.5 || ^8.0.5",
vendor/composer/installed.json:3815:                "symfony/process": "^5.4 | ^6.0 | ^7.0 || ^8.0",
vendor/composer/installed.json:5743:                "symfony/process": "^6.0|^7.0|^8.0"
vendor/composer/installed.json:5800:                "symfony/process": "^7.4.5|^8.0.5",
vendor/composer/installed.json:5872:                "symfony/process": "^7.4.5|^8.0.5",
vendor/composer/installed.json:5885:                "symfony/process": "Required to use Orchestra\\Testbench\\remote function (^7.4|^8.0).",
vendor/composer/installed.json:5956:                "symfony/process": "^7.4|^8.0",
vendor/composer/installed.json:6098:                "symfony/process": "^7.4.13|^8.1.0"
vendor/composer/installed.json:6965:                "symfony/process": "^5.2"
vendor/composer/installed.json:8745:                "symfony/process": "^7.4.17"
vendor/composer/installed.json:9715:                "symfony/process": "^5.4|^6.4|^7.1|^8.0"
vendor/composer/installed.json:9941:                "symfony/process": "^7.4|^8.0",
vendor/composer/installed.json:10704:                "symfony/process": "^7.4|^8.0",
vendor/composer/installed.json:10807:                "symfony/process": "^7.4|^8.0",
vendor/composer/installed.json:10896:                "symfony/process": "^7.4|^8.0",
vendor/composer/installed.json:10902:                "symfony/process": "For PGP/MIME signing and encryption support"
vendor/composer/installed.json:12074:            "name": "symfony/process",
vendor/composer/installed.json:12079:                "url": "https://github.com/symfony/process.git",
vendor/composer/installed.json:12084:                "url": "https://api.github.com/repos/symfony/process/zipball/2c176461fd9614ffa1bb292ca7c95205d0e928c9",
vendor/composer/installed.json:12103:                    "Symfony\\Component\\Process\\": ""
vendor/composer/installed.json:12126:                "source": "https://github.com/symfony/process/tree/v8.2.0"
vendor/composer/installed.json:12146:            "install-path": "../symfony/process"
vendor/composer/installed.json:12725:                "symfony/process": "^7.4|^8.0",
vendor/orchestra/sidekick/composer.json:45:        "symfony/process": "^6.0|^7.0|^8.0"
vendor/pestphp/pest/composer.json:30:        "symfony/process": "^7.4.13|^8.1.0"
vendor/orchestra/workbench/composer.json:38:        "symfony/process": "^7.4|^8.0",
vendor/orchestra/testbench-core/composer.json:54:        "symfony/process": "^7.4.5|^8.0.5",
vendor/orchestra/testbench-core/composer.json:74:        "symfony/process": "Required to use Orchestra\\Testbench\\remote function (^7.4|^8.0).",
vendor/orchestra/testbench/composer.json:32:        "symfony/process": "^7.4.5|^8.0.5",
vendor/symfony/http-kernel/composer.json:45:        "symfony/process": "^7.4|^8.0",
vendor/symfony/console/Helper/ProcessHelper.php:39:            throw new \LogicException('The ProcessHelper cannot be run as the Process component is not installed. Try running "compose require symfony/process".');
vendor/symfony/console/composer.json:37:        "symfony/process": "^7.4|^8.0",
vendor/symfony/mime/composer.json:31:        "symfony/process": "^7.4|^8.0",
vendor/symfony/mime/composer.json:43:        "symfony/process": "For PGP/MIME signing and encryption support"
vendor/symfony/process/composer.json:2:    "name": "symfony/process",
vendor/symfony/process/composer.json:29:        "psr-4": { "Symfony\\Component\\Process\\": "" },
vendor/laravel/framework/src/Illuminate/Queue/composer.json:29:        "symfony/process": "^7.4.5 || ^8.0.5"
vendor/laravel/framework/src/Illuminate/Process/composer.json:23:        "symfony/process": "^7.4.5 || ^8.0.5"
vendor/symfony/var-dumper/composer.json:26:        "symfony/process": "^7.4|^8.0",
vendor/symfony/mailer/composer.json:35:        "symfony/process": "^7.4|^8.0",
vendor/symfony/mailer/MailerBundle.php:473:                throw new LogicException('PGP/MIME signed messages support cannot be enabled as the Process component is not installed. Try running "composer require symfony/process".');
vendor/symfony/mailer/MailerBundle.php:490:                throw new LogicException('PGP/MIME encrypted messages support cannot be enabled as the Process component is not installed. Try running "composer require symfony/process".');
vendor/laravel/framework/src/Illuminate/Console/composer.json:29:        "symfony/process": "^7.4.5 || ^8.0.5"
--- yaml dependency evidence ---
vendor/composer/installed.php:1836:        'symfony/yaml' => array(
vendor/composer/installed.php:1841:            'install_path' => __DIR__ . '/../symfony/yaml',
composer.lock:1545:                "symfony/yaml": "^2.3 | ^3.0 | ^4.0 | ^5.0 | ^6.0 | ^7.0 || ^8.0",
composer.lock:1550:                "symfony/yaml": "v2.3+ required if using the Front Matter extension"
composer.lock:5436:                "symfony/yaml": "^7.4|^8.0"
composer.lock:5715:                "symfony/yaml": "^7.4|^8.0"
composer.lock:8175:                "symfony/yaml": "^7.0|^8.0"
composer.lock:9100:                "symfony/yaml": "^7.4.0|^8.0.0"
composer.lock:9176:                "symfony/yaml": "^7.4|^8.0"
composer.lock:9295:                "symfony/yaml": "^7.4|^8.0",
composer.lock:9364:                "symfony/yaml": "^7.4.0|^8.0.0",
composer.lock:9377:                "symfony/yaml": "Required for Testbench CLI (^7.4|^8.0).",
composer.lock:9445:                "symfony/yaml": "^7.4|^8.0"
composer.lock:12513:            "name": "symfony/yaml",
composer.lock:12517:                "url": "https://github.com/symfony/yaml.git",
composer.lock:12522:                "url": "https://api.github.com/repos/symfony/yaml/zipball/f73c6c770da98c69037cccfebc314cead3333599",
composer.lock:12544:                    "Symfony\\Component\\Yaml\\": ""
composer.lock:12567:                "source": "https://github.com/symfony/yaml/tree/v8.2.0"
vendor/composer/autoload_psr4.php:36:    'Symfony\\Component\\Yaml\\' => array($vendorDir . '/symfony/yaml'),
vendor/composer/installed.php:1836:        'symfony/yaml' => array(
vendor/composer/installed.php:1841:            'install_path' => __DIR__ . '/../symfony/yaml',
vendor/composer/autoload_static.php:119:            'Symfony\\Component\\Yaml\\' => 23,
vendor/composer/autoload_static.php:404:        'Symfony\\Component\\Yaml\\' => 
vendor/composer/autoload_static.php:406:            0 => __DIR__ . '/..' . '/symfony/yaml',
vendor/composer/installed.json:3459:                "symfony/yaml": "^7.0|^8.0"
vendor/composer/installed.json:3816:                "symfony/yaml": "^2.3 | ^3.0 | ^4.0 | ^5.0 | ^6.0 | ^7.0 || ^8.0",
vendor/composer/installed.json:3821:                "symfony/yaml": "v2.3+ required if using the Front Matter extension"
vendor/composer/installed.json:5597:                "symfony/yaml": "^7.4.0|^8.0.0"
vendor/composer/installed.json:5676:                "symfony/yaml": "^7.4|^8.0"
vendor/composer/installed.json:5801:                "symfony/yaml": "^7.4|^8.0",
vendor/composer/installed.json:5873:                "symfony/yaml": "^7.4.0|^8.0.0",
vendor/composer/installed.json:5886:                "symfony/yaml": "Required for Testbench CLI (^7.4|^8.0).",
vendor/composer/installed.json:5957:                "symfony/yaml": "^7.4|^8.0"
vendor/composer/installed.json:12183:                "symfony/yaml": "^7.4|^8.0"
vendor/composer/installed.json:12471:                "symfony/yaml": "^7.4|^8.0"
vendor/composer/installed.json:12790:            "name": "symfony/yaml",
vendor/composer/installed.json:12795:                "url": "https://github.com/symfony/yaml.git",
vendor/composer/installed.json:12800:                "url": "https://api.github.com/repos/symfony/yaml/zipball/f73c6c770da98c69037cccfebc314cead3333599",
vendor/composer/installed.json:12824:                    "Symfony\\Component\\Yaml\\": ""
vendor/composer/installed.json:12847:                "source": "https://github.com/symfony/yaml/tree/v8.2.0"
vendor/composer/installed.json:12867:            "install-path": "../symfony/yaml"
vendor/composer/installed.json:13442:        "symfony/yaml",
vendor/laravel/pail/composer.json:40:        "symfony/yaml": "^7.0|^8.0"
vendor/orchestra/workbench/composer.json:39:        "symfony/yaml": "^7.4|^8.0"
vendor/orchestra/canvas/composer.json:42:        "symfony/yaml": "^7.4.0|^8.0.0"
vendor/orchestra/canvas-core/composer.json:43:        "symfony/yaml": "^7.4|^8.0"
vendor/league/commonmark/CHANGELOG.md:597:- Added support for symfony/yaml v6.0 in FrontMatterExtension (#739)
vendor/orchestra/testbench-core/composer.json:55:        "symfony/yaml": "^7.4.0|^8.0.0",
vendor/orchestra/testbench-core/composer.json:75:        "symfony/yaml": "Required for Testbench CLI (^7.4|^8.0).",
vendor/orchestra/testbench/composer.json:33:        "symfony/yaml": "^7.4|^8.0",
vendor/league/commonmark/composer.json:47:        "symfony/yaml": "^2.3 | ^3.0 | ^4.0 | ^5.0 | ^6.0 | ^7.0 || ^8.0",
vendor/league/commonmark/composer.json:53:        "symfony/yaml": "v2.3+ required if using the Front Matter extension"
vendor/symfony/yaml/composer.json:2:    "name": "symfony/yaml",
vendor/symfony/yaml/composer.json:45:        "psr-4": { "Symfony\\Component\\Yaml\\": "" },
vendor/league/commonmark/src/Extension/FrontMatter/Data/SymfonyYamlFrontMatterParser.php:29:            throw new MissingDependencyException('Failed to parse yaml: "symfony/yaml" library is missing');
vendor/bin/yaml-lint:7: * This file includes the referenced bin path (../symfony/yaml/Resources/bin/yaml-lint)
vendor/bin/yaml-lint:115:        return include("phpvfscomposer://" . __DIR__ . '/..'.'/symfony/yaml/Resources/bin/yaml-lint');
vendor/bin/yaml-lint:119:return include __DIR__ . '/..'.'/symfony/yaml/Resources/bin/yaml-lint';
vendor/symfony/routing/composer.json:32:        "symfony/yaml": "^7.4|^8.0"
vendor/symfony/translation/composer.json:38:        "symfony/yaml": "^7.4|^8.0"
--- installed metadata files ---
-rw-rw-r-- 1 cesar cesar 478261 Dec  4 12:23 composer.lock
-rw-rw-r-- 1 cesar cesar  75413 Dec  4 12:23 vendor/composer/installed.php

ERROR: You’ve hit your usage limit. Upgrade to Pro (https://chatgpt.com/explore/pro), visit https://chatgpt.com/settings/usage to purchase more credits or try again at 3:49 PM.
ERROR: You’ve hit your usage limit. Upgrade to Pro (https://chatgpt.com/explore/pro), visit https://chatgpt.com/settings/usage to purchase more credits or try again at 3:49 PM.
tokens used
60.027
rc=1
```
