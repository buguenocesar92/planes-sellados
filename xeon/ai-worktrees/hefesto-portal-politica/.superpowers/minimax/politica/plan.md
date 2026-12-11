# Plan politica: política de workflows en hefesto-portal

- Entidad: Hefesto
- Repo: Hefesto-spa/hefesto-portal
- Rama: `bugfix/politica-workflows`
- Worktree: `/home/cesar/ai-worktrees/hefesto-portal-politica`
- Base: `90044827bd935598f1721dc2f2bc8eaeffc023aa` (origin/develop al 6-dic)
- Rama destino del PR: `develop`
- Checker canónico: `tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop
  `3fb00346d7b43901d8a75e169a1af217bb42b667`, blob `ed5936f9e576331c85d65bb20c555164dcbb2b49`, modo 100755,
  sha256 `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`.

## Datos de cliente: no

## Diagnóstico

El checker canónico corrido sobre la base (`bash <canónico> <wt>`) da **15 FALLO** y sale 1:

| # | archivo:línea | fallo |
|---|---|---|
| 1 | `.github/workflows/ci.yml:86` | `actions/checkout@v7` sin SHA (job `tests`) |
| 2 | `.github/workflows/ci.yml:89` | `shivammathur/setup-php@v2` sin SHA (job `tests`) |
| 3 | `.github/workflows/ci.yml:106` | `actions/setup-node@v7` sin SHA (job `tests`) |
| 4 | `.github/workflows/ci.yml:111` | `actions/cache@v6` sin SHA (job `tests`) |
| 5 | `.github/workflows/ci.yml:184` | `actions/checkout@v7` sin SHA (paso «Checkout de hefesto-registro») |
| 6 | `.github/workflows/ci.yml:257` | `actions/checkout@v7` sin SHA (job `seguridad`) |
| 7 | `.github/workflows/ci.yml:329` | `actions/checkout@v7` sin SHA (job `e2e`) |
| 8 | `.github/workflows/ci.yml:332` | `shivammathur/setup-php@v2` sin SHA (job `e2e`) |
| 9 | `.github/workflows/ci.yml:340` | `actions/cache@v6` sin SHA (job `e2e`) |
| 10 | `.github/workflows/ci.yml:382` | `actions/setup-node@v7` sin SHA (job `e2e`) |
| 11 | `.github/workflows/ci.yml:459` | `actions/upload-artifact@v7` sin SHA (job `e2e`) |
| 12 | `.github/workflows/ci.yml:481` | `actions/checkout@v7` sin SHA (job `secretos`) |
| 13 | `.github/workflows/consola.yml:63` | `actions/checkout@v7` sin SHA |
| 14 | `.github/workflows/consola.yml:66` | `actions/setup-node@v7` sin SHA |
| 15 | `.github/workflows/consola.yml:58-60` | job `consola` sin `timeout-minutes` |

Lo demás ya cumple: los cuatro workflows declaran `permissions:` de nivel superior (`contents: read`), `ci.yml` y
`consola.yml` (disparados en `pull_request`) tienen `concurrency` con `cancel-in-progress: true`, y `desplegar.yml`
(línea 29-31) y `migrar.yml` (línea 26-28) tienen `cancel-in-progress: false` y jobs con `timeout-minutes: 30`.
Ningún `pull_request_target` ni `curl | sh` (Trivy y gitleaks se bajan con `curl | tar`, que el checker acepta).

El repo **no tiene** `tools/security/check-workflow-policy.sh` (ausente) ni job de política en CI. Todos los jobs de
CI ya corren en `ubuntu-24.04` hospedado; los self-hosted son solo de despliegue (`[self-hosted, isla-portal]` en
`desplegar.yml` y `migrar.yml`) y se conservan.

SHA resueltos con `gh api repos/<owner>/<repo>/commits/<tag> -q .sha` (sin subir de versión mayor; el comentario lleva
el tag exacto que apunta al mismo commit):

| action | tag usado hoy | SHA | comentario |
|---|---|---|---|
| `actions/checkout` | `v7` | `3d3c42e5aac5ba805825da76410c181273ba90b1` | `# v7.0.1` |
| `shivammathur/setup-php` | `v2` | `eb7c497e18156a6bbabfef1d3a82760b9eda3962` | `# 2.40.0` |
| `actions/setup-node` | `v7` | `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce` | `# v7.2.0` |
| `actions/cache` | `v6` | `55cc8345863c7cc4c66a329aec7e433d2d1c52a9` | `# v6.1.0` |
| `actions/upload-artifact` | `v7` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` | `# v7.0.2` |

Timeout de `consola`: las últimas 8 corridas de «Consola» duraron entre 38 s y 65 s (`gh run list -w Consola`);
se fija `timeout-minutes: 10`.

Tests existentes que leen los workflows y que este cambio debe seguir cumpliendo: `CiHospedadoSinXeonTest` exige que
`ci-listo.needs` contenga **exactamente** todos los demás jobs de `ci.yml` (por eso el job nuevo entra en `needs`) y que
todo job de CI corra en `ubuntu-24.04`; `RunnerDeCiFijoTest`; `PuertaDeAccesibilidadCiTest`;
`PoliticaDeAuditoriaDeDependenciasTest` (ventana de 8 líneas sobre `composer config policy.advisories.block false`:
no se agregan ni quitan líneas en el job `tests`); `CiInstalaNodeParaGenerarConConsolaTest` (busca
`uses` que empiece con `actions/setup-node@`); `WorkflowDeDespliegueTest` (busca `actions/checkout@`). Ninguno
compara el tag.

Coordinación: otra sesión tocará después el paso «Registro de tenants de pruebas» (registry-test) del job `tests` de
`ci.yml`. Este plan **no cambia ese paso** (líneas 211-241) ni su lógica; lo único que se toca cerca es el `uses:` del
paso anterior «Checkout de hefesto-registro» (línea 184), que exige la política.

## Patrones de diseño (Refactoring Guru)

No amerita: es configuración de CI y una copia de un script existente.

## Restricciones del constructor

- El constructor es sonnet headless.
- Sin Docker, red, push, PR, merge, stash, reset, rebase, checkout ni amend.
- Nunca `pkill`: matar solo por PID propio.
- Sin `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, saltar hooks, `core.hooksPath` ni instalar dependencias.
  `vendor/` ya está en el worktree (lo dejó el arquitecto, copia del mismo `composer.lock`); no se toca.
- Solo los archivos listados en el Alcance.
- Commits en español sin atribución a IA (nada de `Co-Authored-By`, «Claude», «IA», «AI»).
- `verificacion.txt` solo lo anexa `verificar.sh`; no se edita ni se borra.
- No editar este plan.

## Tarea 1: checker canónico, actions fijadas por SHA, timeout de consola y job «Política de workflows»

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando se corre desde el worktree
(`env -C /home/cesar/ai-worktrees/hefesto-portal-politica …`), nunca con `cd X &&`.

### 1.1 Test primero

Crear `tests/Feature/PoliticaDeWorkflowsTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * Política de workflows (6-dic). El checker es copia byte a byte del canónico de hefesto-scaffold@develop
 * (tools/security/check-workflow-policy.sh): permisos explícitos, actions fijadas por SHA de 40 caracteres, sin
 * pull_request_target ni curl | sh, todo job con timeout-minutes 1..60 y concurrency coherente. Si alguien edita la
 * copia o agrega un workflow que no cumple, este test cae antes que el job «Política de workflows» de ci.yml.
 */
const POLITICA_WORKFLOWS_CHECKER = 'tools/security/check-workflow-policy.sh';
const POLITICA_WORKFLOWS_SHA256_CANONICO = 'dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003';

it('el checker de política de workflows es idéntico al canónico de hefesto-scaffold', function (): void {
    $ruta = base_path(POLITICA_WORKFLOWS_CHECKER);
    expect(is_file($ruta))->toBeTrue('falta '.POLITICA_WORKFLOWS_CHECKER);
    expect(hash_file('sha256', $ruta))->toBe(
        POLITICA_WORKFLOWS_SHA256_CANONICO,
        POLITICA_WORKFLOWS_CHECKER.' difiere del canónico de hefesto-scaffold@develop',
    );
});

it('todos los workflows cumplen la política', function (): void {
    $proceso = new Process(['bash', base_path(POLITICA_WORKFLOWS_CHECKER), base_path()]);
    $proceso->run();
    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
});

it('ci.yml corre el checker en el job «Política de workflows» y «CI listo» lo espera', function (): void {
    $jobs = Yaml::parseFile(base_path('.github/workflows/ci.yml'))['jobs'];
    expect($jobs)->toHaveKey('politica');
    $politica = $jobs['politica'];
    expect($politica['name'] ?? null)->toBe('Política de workflows');
    expect($politica['runs-on'] ?? null)->toBe('ubuntu-24.04');
    expect($politica['timeout-minutes'] ?? null)->toBe(5);
    expect($politica['permissions'] ?? null)->toBe(['contents' => 'read']);
    $corridas = array_column($politica['steps'] ?? [], 'run');
    expect($corridas)->toContain('bash '.POLITICA_WORKFLOWS_CHECKER);
    $checkout = $politica['steps'][0] ?? [];
    expect((string) ($checkout['uses'] ?? ''))->toStartWith('actions/checkout@');
    expect($checkout['with']['persist-credentials'] ?? null)->toBeFalse();
    expect((array) ($jobs['ci-listo']['needs'] ?? []))->toContain('politica');
});
```

### 1.2 Rojo

```
bash "$S/verificar.sh" politica 1 --rojo 'php vendor/bin/pest --colors=never tests/Feature/PoliticaDeWorkflowsTest.php'
```

Esperado: sale 1, los tres tests en ⨯, por aserción: «falta tools/security/check-workflow-policy.sh / Failed asserting
that false is true», «Failed asserting that 127 is identical to 0» y «Failed asserting that an array has the key
'politica'». (Los avisos de `.env` ausente son del entorno y no cuentan.)

### 1.3 Implementación, archivo por archivo

**a) `tools/security/check-workflow-policy.sh` (nuevo).** Copia exacta del canónico, desde el clon local del scaffold
(sin red), y modo ejecutable como en el scaffold:

```
git -C /home/cesar/Dev/personal/hefesto-scaffold cat-file -e 3fb00346d7b43901d8a75e169a1af217bb42b667:tools/security/check-workflow-policy.sh || { echo "falta el commit canónico en el clon local: detenerse y reportar"; exit 1; }
mkdir -p tools/security
git -C /home/cesar/Dev/personal/hefesto-scaffold show 3fb00346d7b43901d8a75e169a1af217bb42b667:tools/security/check-workflow-policy.sh > tools/security/check-workflow-policy.sh
chmod 755 tools/security/check-workflow-policy.sh
echo "dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003  tools/security/check-workflow-policy.sh" | sha256sum -c -
```

Si `cat-file` o `sha256sum -c` fallan, **detenerse** y escribir `.superpowers/minimax/politica/bloqueo.md`. No buscar
otra copia del checker en otros worktrees ni repos: hay muchas copias antiguas (sin la regla de timeouts) y ninguna
sirve. No editar ni reformatear el archivo.

**b) `.github/workflows/ci.yml`.** Solo estos cambios; el resto queda byte a byte igual (en particular el paso
«Registro de tenants de pruebas» y los comentarios, que tienen otra sesión esperando).

Fijar por SHA (12 líneas; la sangría y lo que va antes de `uses:` no cambian):

| línea | antes | después |
|---|---|---|
| 86 | `      - uses: actions/checkout@v7` | `      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` |
| 89 | `        uses: shivammathur/setup-php@v2` | `        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0` |
| 106 | `        uses: actions/setup-node@v7` | `        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0` |
| 111 | `        uses: actions/cache@v6` | `        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0` |
| 184 | `        uses: actions/checkout@v7` | `        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` |
| 257 | `      - uses: actions/checkout@v7` | `      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` |
| 329 | `      - uses: actions/checkout@v7` | `      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` |
| 332 | `        uses: shivammathur/setup-php@v2` | `        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0` |
| 340 | `        uses: actions/cache@v6` | `        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0` |
| 382 | `        uses: actions/setup-node@v7` | `        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0` |
| 459 | `      - uses: actions/upload-artifact@v7` | `      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2` |
| 481 | `      - uses: actions/checkout@v7` | `      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` |

Job nuevo, insertado justo **antes** de la línea 502 (`  # Agregador: el ruleset de la organización exige solo
este check. needs lleva`), después de la línea en blanco que cierra el job `secretos`; termina con una línea en blanco:

```yaml
  # Política de workflows: corre el checker canónico de hefesto-scaffold (copia
  # byte a byte, la vigila PoliticaDeWorkflowsTest) sobre .github/workflows:
  # permisos explícitos, actions fijadas por SHA, timeouts y concurrency.
  politica:
    name: Política de workflows
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Comprobar la política de workflows
        run: bash tools/security/check-workflow-policy.sh

```

`needs` de `ci-listo` (línea 507):

- antes: `    needs: [tests, seguridad, e2e, secretos]`
- después: `    needs: [tests, seguridad, e2e, secretos, politica]`

`concurrency` (líneas 13-15, `cancel-in-progress: true`) y `permissions` (19-20) de `ci.yml` no cambian: ya cumplen.

**c) `.github/workflows/consola.yml`.**

| línea | antes | después |
|---|---|---|
| 60-61 | `    runs-on: ubuntu-24.04` | `    runs-on: ubuntu-24.04` seguida de una línea nueva `    timeout-minutes: 10` |
| 63 | `      - uses: actions/checkout@v7` | `      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` |
| 66 | `        uses: actions/setup-node@v7` | `        uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0` |

`concurrency` (49-51, `cancel-in-progress: true`) y `permissions` (54-55) no cambian.

**d) `desplegar.yml` y `migrar.yml`:** no se tocan (ya cumplen; `cancel-in-progress: false`, un despliegue nunca
cancela otro en curso).

### 1.4 Verde

Los tres comandos, cada uno por `verificar.sh`:

```
bash "$S/verificar.sh" politica 1 'out="$(php vendor/bin/pest --colors=never tests/Feature/PoliticaDeWorkflowsTest.php tests/Feature/CiHospedadoSinXeonTest.php tests/Feature/RunnerDeCiFijoTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; rc=$?; printf "%s\n" "$out" | tail -4; [ "$rc" -eq 0 ] && printf "%s\n" "$out" | grep -Eq "Tests: +46 (warnings|passed) \(197 assertions\)"'
bash "$S/verificar.sh" politica 1 'bash tools/security/check-workflow-policy.sh'
bash "$S/verificar.sh" politica 1 'test "$(grep -Ehv "^\s*#" .github/workflows/ci.yml .github/workflows/consola.yml | grep -Ec "^\s*(- )?uses:")" = 15 && test "$(grep -Ehv "^\s*#" .github/workflows/ci.yml .github/workflows/consola.yml | grep -Eo "uses: [^ ]+ # [^ ]+" | sort | uniq -c | tr -s " " | tr "\n" "|")" = " 2 uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0| 7 uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1| 3 uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0| 1 uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2| 2 uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0|"'
```

Esperado: los tres salen 0. El primero exige además que corran los 46 tests con 197 aserciones (sin `.env` en el
worktree Pest los informa como «warnings» por el aviso de dotenv, con `.env` como «passed»; cualquier `failed` cambia
la línea y lo hace caer). El segundo imprime «Política de workflows OK: …». El tercero comprueba que hay exactamente 15
`uses:` en `ci.yml` y `consola.yml` y que cada uno es uno de los cinco SHA de la tabla del diagnóstico con su comentario
(7 checkout, 2 setup-php, 3 setup-node, 2 cache, 1 upload-artifact): un SHA copiado con un dígito cambiado lo hace caer.

### 1.5 Commit

Escribir el mensaje en `.superpowers/minimax/politica/commit-msg.txt` (está excluido de git):

```
Fija las actions por SHA y agrega la política de workflows a la CI

El checker canónico de hefesto-scaffold daba 15 fallos en develop: 14 actions
con tag mutable en ci.yml y consola.yml, y el job de consola sin timeout. Se
fijan por SHA (tag en comentario), consola lleva timeout de 10 minutos, se
agrega la copia exacta del checker y un job «Política de workflows» que «CI
listo» espera, para que una regresión no entre sin que nadie lo vea.
```

Commit literal (los archivos nuevos se marcan con `git add -N` para que `--only` los acepte):

```
git add -N tools/security/check-workflow-policy.sh tests/Feature/PoliticaDeWorkflowsTest.php
git update-index --chmod=+x tools/security/check-workflow-policy.sh
git -c core.fsmonitor=false commit --only -F .superpowers/minimax/politica/commit-msg.txt -- .github/workflows/ci.yml .github/workflows/consola.yml tools/security/check-workflow-policy.sh tests/Feature/PoliticaDeWorkflowsTest.php
```

El hook pre-commit corre Pint y gitleaks; si Pint cambiara el test, el commit igual lo incluye (en el ensayo no lo
cambió).

### 1.6 Alcance

Exactamente cuatro archivos respecto de la base:

- `.github/workflows/ci.yml`
- `.github/workflows/consola.yml`
- `tests/Feature/PoliticaDeWorkflowsTest.php` (nuevo)
- `tools/security/check-workflow-policy.sh` (nuevo, modo 100755)

## Verificación final

La corre el arquitecto, cada comando con
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '<cmd>'`:

1. `command -v actionlint php red-team-fuzzer universal-pattern-detector gitleaks semgrep >/dev/null && test -x /home/cesar/bin/carga-segura && test -f vendor/bin/pest`
2. `actionlint -no-color` (sobre la base `9004482` también sale 0: no hay hallazgos previos)
3. `bash tools/security/check-workflow-policy.sh && test "$(grep -Ehv "^\s*#" .github/workflows/ci.yml .github/workflows/consola.yml | grep -Ec "^\s*(- )?uses:")" = 15 && test "$(grep -Ehv "^\s*#" .github/workflows/ci.yml .github/workflows/consola.yml | grep -Eo "uses: [^ ]+ # [^ ]+" | sort | uniq -c | tr -s " " | tr "\n" "|")" = " 2 uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0| 7 uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1| 3 uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0| 1 uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2| 2 uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0|"`
4. `out="$(/home/cesar/bin/carga-segura portal-politica -- php vendor/bin/pest --colors=never tests/Feature/PoliticaDeWorkflowsTest.php tests/Feature/CiHospedadoSinXeonTest.php tests/Feature/RunnerDeCiFijoTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; rc=$?; printf "%s\n" "$out" | tail -4; [ "$rc" -eq 0 ] && printf "%s\n" "$out" | grep -Eq "Tests: +46 (warnings|passed) \(197 assertions\)"`
5. `/home/cesar/bin/carga-segura portal-politica -- red-team-fuzzer .`
6. `/home/cesar/bin/carga-segura portal-politica -- universal-pattern-detector --with-semgrep .`
7. `gitleaks git --redact --log-opts="90044827bd935598f1721dc2f2bc8eaeffc023aa..HEAD" .`
8. `test "$(git diff --name-only 90044827bd935598f1721dc2f2bc8eaeffc023aa..HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/consola.yml tests/Feature/PoliticaDeWorkflowsTest.php tools/security/check-workflow-policy.sh " && test "$(git ls-files -s tools/security/check-workflow-policy.sh | cut -c1-6)" = 100755 && ! git log --format=%B 90044827bd935598f1721dc2f2bc8eaeffc023aa..HEAD | grep -Eiq "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)"`

Remoto, después de publicar la rama (lo corre el arquitecto, fuera de este plan):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-portal --intervalo 120'`

## Fuera de alcance

- Código de la app (`app/`, `resources/`, `routes/`, `config/`, `database/`), Dockerfiles, `docker-compose*.yml`,
  `composer.*`, `package*.json` y cualquier archivo fuera de `.github/` y de `tools/security/check-workflow-policy.sh`
  (salvo el test nuevo).
- La lógica del paso «Registro de tenants de pruebas» (registry-test) del job `tests` de `ci.yml`: la cambia otra
  sesión después de este PR.
- `desplegar.yml` y `migrar.yml` (ya cumplen) y sus runners self-hosted de despliegue.
- Subir versiones mayores de actions.

## Respuesta a la crítica

Crítica de opus (ronda 1), las cinco objeciones aceptadas:

1. SHA mal copiado: 1.4 y el paso 3 final comprueban ahora que hay exactamente 15 `uses:` en `ci.yml`+`consola.yml` y
   que el conjunto con conteos es el literal esperado (7/2/3/2/1). Probado en el ensayo: con el SHA de checkout
   alterado en un dígito sale 1. Los cinco SHA los resolvió el arquitecto con `gh api …/commits/<tag>`.
2. Copia del checker: `cat-file -e` del commit canónico antes de copiar (el objeto `3fb00346…` sí está en el clon
   local; lo que no tiene el working tree del scaffold es irrelevante porque se lee del objeto) y `sha256sum -c -` en
   vez de imprimir; si falla, detenerse sin buscar otras copias.
3. Modo 100755: `git update-index --chmod=+x` después del `git add -N` (además `core.fileMode=true` en el worktree).
4. Verde vacío: el comando de Pest exige salida 0 **y** la línea `Tests: 46 (warnings|passed) (197 assertions)`.
5. actionlint: sale 0 sobre la base `9004482` (comprobado), así que no hay hallazgos previos.

PLAN_LISTO
