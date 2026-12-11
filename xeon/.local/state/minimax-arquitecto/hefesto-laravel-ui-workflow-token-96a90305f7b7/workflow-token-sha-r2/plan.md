# workflow-token-sha — el token de composer no convive con código del PR; acciones fijadas por SHA

Repo `hefesto-laravel-ui`, rama nueva `bugfix/claude-workflow-token-sha` desde `origin/develop`. **Base: `f9a171e`**.
Prioridad alta (dev-8e, 4-dic). Es **zona sensible**: credenciales de CI. Construye **Codex en sandbox**, o sonnet si
Codex no tiene cuota, y se declara. Un script determinista corre los `verificar.sh` y hace los commits (opción B).

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1, el script corre
`test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot sin respuesta y DeepSeek con 402. Lleva la
crítica de Codex registrada, con el veredicto anexado, y `ARQ_CRITICA_PLAN=0`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

Solo archivos de CI y pruebas sobre esos archivos. No se lee ni se escribe ningún secreto: el plan nombra
`secrets.HEFESTO_READ_TOKEN`, pero no su valor.

## Diagnóstico

1. **El token convive con código del PR.** `.github/workflows/bancos-navegador.yml:95-99` y `.github/workflows/ci.yml:30-34`
   ponen `COMPOSER_AUTH` (con `secrets.HEFESTO_READ_TOKEN`) en el paso `composer install`, y los dos workflows corren
   en `pull_request` sobre el código del PR (`bancos-navegador.yml:8`, `ci.yml:6`). Composer ejecuta durante el install
   los **plugins** que permite `config.allow-plugins` (hoy `pestphp/pest-plugin`) y los **scripts** de `composer.json`
   (`post-install-cmd`, `post-autoload-dump`…), y los dos los define el PR. Por eso, un PR que agrega un plugin o un
   script ejecuta su código con el token en el entorno. Es el mismo patrón de bundle #11.
   Atenuante, que no corrige: el `if:` de `bancos-navegador.yml:69` y el `runs-on` de `ci.yml:18` dejan fuera a los
   forks, así que el riesgo viene de una rama del propio repo (una credencial de colaborador comprometida o una
   dependencia maliciosa que agrega un plugin).
2. **Acciones de terceros sin fijar.** `shivammathur/setup-php@v2` (`bancos-navegador.yml:81`, `ci.yml:22`) es una
   etiqueta movible en un job que después recibe el token. Las de `actions/*` también van por etiqueta. SHA resueltos el
   4-dic con `gh api repos/<r>/git/ref/tags/<t>`:
   - `actions/checkout@v4` → `11d5960a326750d5838078e36cf38b85af677262` (v4.4.0)
   - `shivammathur/setup-php@v2` → `eb7c497e18156a6bbabfef1d3a82760b9eda3962` (2.40.0)
   - `actions/cache@v4` → `0057852bfaa89a56745cba8c7296529d2fc39830` (v4.3.0)
   - `actions/setup-node@v4` → `49933ea5288caeca8642d1e84afbd3f7d6820020` (v4.4.0)
   - `actions/setup-python@v5` → `a26af69be951a213d495a4c3e4e4022e16d87065` (v5.6.0)
   - `actions/upload-artifact@v4` → `ea165f8d65b6e75b540449e92b4886f43607fa02` (v4.6.2)
3. **El checkout guarda credenciales.** `actions/checkout` deja el `GITHUB_TOKEN` en `.git/config` por omisión
   (`persist-credentials`). El token es de solo lectura (`permissions: contents: read`), pero ningún paso posterior lo
   necesita.
4. **Pest sin `--fail-on-incomplete`.** `bancos-navegador.yml` corre `vendor/bin/pest --group=bancos --fail-on-skipped …`
   y `ci.yml:53` corre `./vendor/bin/pest` sin ninguna de las dos banderas. Es la compuerta 7 del merge de #21 y va en
   este carril porque toca los mismos archivos.

## r2 (4-dic)

`workflow-token-sha` cayó en el verde de la Tarea 2 por un defecto del plan, no del constructor: el test usaba
`toHaveKey($clave, $mensaje)`, y en Pest el segundo argumento es el **valor esperado**. Este r2 cambia solo esa línea
por `array_key_exists(...)->toBeTrue($mensaje)`; el resto del plan, la crítica de Codex anexada y sus objeciones
quedan iguales (ver `workflow-token-sha/notas.md`).

## Corrección elegida

**El token solo en un paso que no ejecuta código del PR.** El `composer install` con `COMPOSER_AUTH` lleva
`--no-scripts --no-plugins`: no ejecuta ningún plugin ni script del PR. Después, un paso **sin ningún secreto** corre
`composer dump-autoload`. Ese paso regenera el autoload y activa los plugins permitidos (`pestphp/pest-plugin`) y los
scripts de eventos de autoload (`pre/post-autoload-dump`), ya sin el token. **No** ejecuta `post-install-cmd`. Hoy
`composer.json` solo define `test`, `stan` y `lint` (`composer.json:58-62`), que no son eventos, así que no se pierde
nada. Si un PR futuro agrega un `post-install-cmd`, no correrá en CI, y esa es la dirección segura. No se
pasa a `environment` ni se saca de `pull_request`, porque los bancos tienen que correr en el PR. `COMPOSER_AUTH` vive solo
en el entorno de ese paso: Composer no lo escribe a disco, y el paso siguiente no lo ve.

## Patrones de diseño (Refactoring Guru)

No aplica: es configuración de CI. El principio es el de mínimo privilegio por paso, no un patrón de Refactoring Guru.

## Tarea 1 — Los candados (rojo)

**Archivos:** `tests/WorkflowsSegurosTest.php` (nuevo) y `tests/BancosDeNavegadorEnCiTest.php`.

**`tests/WorkflowsSegurosTest.php`**, tal cual:

```php
<?php

use Symfony\Component\Yaml\Yaml;

/*
 * workflow-token-sha (4-dic): ningún paso que ejecute código del PR ve el
 * token de composer, toda acción va fijada por SHA y Pest cae con pruebas
 * incompletas o saltadas. Vale para los dos workflows que reciben el token.
 */

dataset('workflows con token', ['ci.yml', 'bancos-navegador.yml']);

// Las acciones permitidas, con su SHA y su versión exactos (resueltos el 4-dic con gh api).
const ACCIONES_FIJADAS = [
    'actions/checkout' => ['11d5960a326750d5838078e36cf38b85af677262', 'v4.4.0'],
    'shivammathur/setup-php' => ['eb7c497e18156a6bbabfef1d3a82760b9eda3962', '2.40.0'],
    'actions/cache' => ['0057852bfaa89a56745cba8c7296529d2fc39830', 'v4.3.0'],
    'actions/setup-node' => ['49933ea5288caeca8642d1e84afbd3f7d6820020', 'v4.4.0'],
    'actions/setup-python' => ['a26af69be951a213d495a4c3e4e4022e16d87065', 'v5.6.0'],
    'actions/upload-artifact' => ['ea165f8d65b6e75b540449e92b4886f43607fa02', 'v4.6.2'],
];

function flujoDelWorkflow(string $archivo): array
{
    return (array) Yaml::parse((string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo));
}

function pasosDelWorkflow(string $archivo): array
{
    $pasos = [];

    foreach (flujoDelWorkflow($archivo)['jobs'] ?? [] as $job) {
        foreach ($job['steps'] ?? [] as $paso) {
            $pasos[] = $paso;
        }
    }

    return $pasos;
}

it('toda acción es una de las permitidas, fijada por su SHA exacto y con su versión exacta en un comentario', function (string $archivo) {
    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);

    preg_match_all('/^\s*-?\s*uses:\s*(\S+)(.*)$/m', $texto, $m, PREG_SET_ORDER);

    expect($m)->not->toBeEmpty();

    foreach ($m as [, $accion, $resto]) {
        expect(preg_match('/^([A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+)@([0-9a-f]{40})$/', $accion, $partes))->toBe(1, "{$archivo}: «{$accion}» no está fijada por SHA.");
        expect(array_key_exists($partes[1], ACCIONES_FIJADAS))->toBeTrue("{$archivo}: «{$partes[1]}» no es una acción permitida.");

        [$sha, $version] = ACCIONES_FIJADAS[$partes[1]];

        expect($partes[2])->toBe($sha, "{$archivo}: «{$partes[1]}» no lleva el SHA fijado.")
            ->and(trim($resto))->toBe("# {$version}", "{$archivo}: «{$partes[1]}» no dice su versión exacta.");
    }
})->with('workflows con token');

it('ningún secreto vive en el env del workflow ni del job', function (string $archivo) {
    $flujo = flujoDelWorkflow($archivo);

    expect(json_encode($flujo['env'] ?? []) ?: '')->not->toContain('secrets.');

    foreach ($flujo['jobs'] ?? [] as $nombre => $job) {
        expect(json_encode($job['env'] ?? []) ?: '')->not->toContain('secrets.', "{$archivo}: el job «{$nombre}» tiene un secreto en su env.");
    }
})->with('workflows con token');

it('el único paso con el token instala sin scripts ni plugins, y el siguiente regenera el autoload sin secretos', function (string $archivo) {
    $pasos = pasosDelWorkflow($archivo);
    $conSecreto = array_values(array_filter($pasos, fn (array $p) => str_contains(json_encode($p) ?: '', 'secrets.')));

    expect($conSecreto)->toHaveCount(1, "{$archivo}: más de un paso nombra un secreto.");

    $instalar = $conSecreto[0];

    expect(trim((string) ($instalar['run'] ?? '')))->toBe('composer install --no-progress --prefer-dist --no-scripts --no-plugins')
        ->and(array_keys($instalar['env'] ?? []))->toBe(['COMPOSER_AUTH']);

    $indice = array_search($instalar, $pasos, true);
    $siguiente = $pasos[$indice + 1] ?? [];

    expect(trim((string) ($siguiente['run'] ?? '')))->toBe('composer dump-autoload')
        ->and($siguiente)->not->toHaveKey('env');
})->with('workflows con token');

it('el checkout no deja credenciales guardadas', function (string $archivo) {
    $checkouts = array_filter(pasosDelWorkflow($archivo), fn (array $p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/checkout@'));

    expect($checkouts)->not->toBeEmpty();

    foreach ($checkouts as $paso) {
        expect($paso['with']['persist-credentials'] ?? null)->toBeFalse("{$archivo}: el checkout guarda credenciales.");
    }
})->with('workflows con token');

it('Pest corre en un solo paso, con su comando exacto, y cae con pruebas incompletas o saltadas', function (string $archivo, string $paso, string $comando) {
    $pasos = pasosDelWorkflow($archivo);
    $conPest = array_values(array_filter($pasos, fn (array $p) => preg_match('/vendor\/bin\/pest\b/', (string) ($p['run'] ?? '')) === 1));

    expect($conPest)->toHaveCount(1, "{$archivo}: Pest se invoca en más de un paso.")
        ->and($conPest[0]['name'] ?? null)->toBe($paso)
        ->and(trim((string) $conPest[0]['run']))->toBe($comando);
})->with([
    'ci.yml' => ['ci.yml', 'Pest', './vendor/bin/pest --fail-on-incomplete --fail-on-skipped'],
    'bancos-navegador.yml' => ['bancos-navegador.yml', 'Pest (grupo bancos)', 'vendor/bin/pest --group=bancos --fail-on-incomplete --fail-on-skipped --log-junit build/bancos-junit.xml'],
]);
```

**`tests/BancosDeNavegadorEnCiTest.php`:** en el test `it('corre solo el grupo bancos y cae si alguna prueba se salta', …)`,
la línea
`    expect($comandos)->toContain('vendor/bin/pest --group=bancos --fail-on-skipped --log-junit build/bancos-junit.xml')`
pasa a ser
`    expect($comandos)->toContain('vendor/bin/pest --group=bancos --fail-on-incomplete --fail-on-skipped --log-junit build/bancos-junit.xml')`.

Rojo, después de escribir los dos archivos:

`bash $S/verificar.sh workflow-token-sha-r2 1 --rojo 'vendor/bin/pest tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php --fail-on-incomplete --fail-on-skipped'`
→ sale distinto de 0. Fallan dos cosas:
- `WorkflowsSegurosTest` cae con `no está fijada por SHA`, porque las acciones van por etiqueta;
- `BancosDeNavegadorEnCiTest`, en «corre solo el grupo bancos…», cae porque el workflow todavía no tiene
  `--fail-on-incomplete`.

El caso «ningún secreto vive en el env…» ya pasa en `HEAD`: es un candado contra la regresión, no un rojo.

Sin commit en esta tarea: el commit es uno solo, al final de la Tarea 2, porque el candado modificado de
`BancosDeNavegadorEnCiTest.php` solo pasa con los workflows nuevos.

## Tarea 2 — Los workflows

**Archivos:** `.github/workflows/ci.yml` y `.github/workflows/bancos-navegador.yml`. Nada más.

En **los dos**:

1. Cada `uses: <acción>@<etiqueta>` pasa a `uses: <acción>@<SHA> # <versión>`, con el SHA y la versión de la tabla del
   Diagnóstico 2. Ejemplo: `- uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0`. El
   `with:` de cada paso no cambia.
2. El paso `uses: actions/checkout@…` agrega:
   ```yaml
        with:
          persist-credentials: false
   ```
3. El paso `name: composer install` queda con `run: composer install --no-progress --prefer-dist --no-scripts --no-plugins`
   y el mismo `env:` (`COMPOSER_AUTH`). El comentario que lo precede agrega al final esta línea:
   `# Sin scripts ni plugins: el token no convive con código del PR (workflow-token-sha, 4-dic).`
4. **Inmediatamente después** de ese paso, un paso nuevo, sin `env:`:
   ```yaml
      # Plugins y scripts del composer.json, ya sin el token en el entorno.
      - name: composer dump-autoload
        run: composer dump-autoload
   ```

En **`ci.yml`**: `run: ./vendor/bin/pest` pasa a `run: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped`.

En **`bancos-navegador.yml`**: `run: vendor/bin/pest --group=bancos --fail-on-skipped --log-junit build/bancos-junit.xml`
pasa a `run: vendor/bin/pest --group=bancos --fail-on-incomplete --fail-on-skipped --log-junit build/bancos-junit.xml`.

No cambia nada más: ni los `on:`, ni los `if:`, ni los `permissions`, ni los `paths`.

### Verdes

- `bash $S/verificar.sh workflow-token-sha-r2 2 'vendor/bin/pest tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php --fail-on-incomplete --fail-on-skipped'`
  → todo verde: los 8 casos del archivo nuevo (4 tests × 2 workflows) y todos los candados de #22.
- `bash $S/verificar.sh workflow-token-sha-r2 2 'vendor/bin/pest tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped'`
  → verde: el archivo nuevo no declara nada que choque con otro. Los YAML los lee Symfony Yaml dentro de los dos tests
  de arriba, así que un YAML roto es un rojo.
- `bash $S/verificar.sh workflow-token-sha-r2 2 'vendor/bin/pint --test tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php'` → 0.

Commit (lo hace el script):
`git -c core.fsmonitor=false commit -m "seguridad(ci): el token de composer no convive con código del PR, acciones fijadas por SHA y Pest cae con incompletas" --only -- .github/workflows/ci.yml .github/workflows/bancos-navegador.yml tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php`

El script hace antes `git add -- tests/WorkflowsSegurosTest.php`, porque el archivo es nuevo.

## Verificación final

- `bash $S/verificar.sh workflow-token-sha-r2 final 'vendor/bin/pest --fail-on-incomplete --fail-on-skipped --exclude-group=bancos'`
  → todo verde: la suite sin los bancos de navegador, que aquí se saltan (regla del 2-dic) y corre el CI.
- `bash $S/verificar.sh workflow-token-sha-r2 final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → 0.
- `bash $S/verificar.sh workflow-token-sha-r2 final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh workflow-token-sha-r2 final 'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh workflow-token-sha-r2 final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers")"'`
  → 0: no queda ningún archivo sin commitear ni sin seguimiento fuera de `.superpowers/`.
- `bash $S/verificar.sh workflow-token-sha-r2 final 'git diff --quiet HEAD && test "$(git rev-list --count f9a171e..HEAD)" = 1 && test "$(git diff --name-only f9a171e HEAD | tr "\n" " ")" = ".github/workflows/bancos-navegador.yml .github/workflows/ci.yml tests/BancosDeNavegadorEnCiTest.php tests/WorkflowsSegurosTest.php "'`
  → 0: un solo commit con los cuatro archivos.
- `bash $S/verificar.sh workflow-token-sha-r2 final 'python3 -c "import re,sys; t=open(\".superpowers/minimax/workflow-token-sha-r2/verificacion.txt\").read(); sys.exit(1 if re.search(r\"^\\s*Tests:.*\\(0 assertions\\)\", t, re.M) else 0)"'` → 0.

**Final remoto estricto, parte ejecutable de la aceptación.** El arquitecto empuja la rama y abre el PR a `develop`
(después de construir, antes de `revisar`). Cuando terminan los checks, registra:

`bash $S/verificar.sh workflow-token-sha-r2 final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/final-remoto.sh "$(gh pr list -R Hefesto-spa/hefesto-laravel-ui --head bugfix/claude-workflow-token-sha --json number -q ".[0].number")" bugfix/claude-workflow-token-sha "Generated autoload files"'`
→ `FINAL-REMOTO OK`. El script exige:
- `headRefOid = HEAD`;
- `isCrossRepository = false`;
- «Bancos de navegador» exactamente una vez y en `pass`. El PR toca `bancos-navegador.yml`, así que dispara el
  workflow;
- «Pint + PHPStan + Pest» en `pass`;
- que el log del run de bancos con `headSha = HEAD` contenga la salida de `composer dump-autoload`.

El número del PR se resuelve por la rama dentro del mismo comando: el PR se abre después de construir.

## Objeciones de la crítica de Codex (4-dic) y cómo quedan

Incorporadas:
1. **Secretos en el env del workflow o del job.** Hay un test nuevo que lo prohíbe.
2. **SHA o versión inventados.** El test compara contra el mapa exacto `ACCIONES_FIJADAS`.
3. **`toContain` en Pest.** Ahora hay un único paso con Pest, elegido por nombre, y su `run` se compara exacto.
4. **El rojo.** Corre los dos archivos y declara los dos motivos.
5. **El final remoto.** Es un comando literal (`final-remoto.sh`) con el log de `dump-autoload`.
6. **Archivos sin seguimiento.** Se comprueban con `git status --porcelain --untracked-files=all`.
9. **El alcance de `dump-autoload`.** El texto se acotó: no ejecuta `post-install-cmd`, y hoy no hay scripts de
   eventos.

Declaradas, por decisión del coordinador:

7. **Runner propio del Xeon (`ci.yml:18`).** dev-8e decidió el 4-dic que el kit pasa a runners hospedados, porque el
   Xeon de Hefesto está apagado. Va en su propio carril, `runners-hospedados`, que se construye justo después de este
   (los dos tocan `ci.yml`). Ese carril también cambia el secreto a `COMPOSER_GH_TOKEN` de la organización y la URL a
   `Hefesto-spa`. Hasta que se fusione, el riesgo queda declarado.
8. **Sin `composer.lock`.** dev-8e decidió el 4-dic que no se versiona: el kit es una librería, y resolver de nuevo
   prueba lo que reciben los consumidores. La integridad de lo que se descarga la da Composer, con HTTPS y la firma de
   Packagist. Si conviene, se agregará un job `prefer-lowest` opcional.

## Criterios de aceptación

- El rojo falla por `no está fijada por SHA`.
- Verdes y final en 0; ningún `(0 assertions)`.
- En los dos workflows, ningún paso que ejecute código del PR tiene el token en su entorno.
- CI remoto en verde con los dos checks por nombre.

## Prohibiciones del entorno

- No leer ni imprimir el valor de ningún secreto. No crear `auth.json`. No leer `.env`.
- No cambiar `on:`, `permissions`, `if:` ni `paths` de los workflows.
- No subir `CARGA_MAX`. Nunca `--no-verify`, `SKIP_PREPUSH_TESTS` ni `HUMAN_OVERRIDE`.

## Fuera de alcance

- **Runner del Xeon:** `ci.yml:18` corre en el runner propio de la máquina con `vars.RUNNER_CI == 'xeon'` cuando el PR
  viene del mismo repo. Un runner propio que ejecuta código de PR tiene sus propios riesgos (persistencia entre
  corridas). Se reporta al coordinador; no se cambia aquí.
- **`composer.lock` no versionado:** cada corrida resuelve las dependencias de nuevo (`bancos-navegador.yml:87`). Es una
  posible causa del cambio de resultado entre el 3-dic y el 4-dic. Se reporta; no se cambia aquí.
- **El token fine-grained:** acotar `HEFESTO_READ_TOKEN` a un token fine-grained de solo lectura sobre
  `hefesto-laravel-shared` lo hace César en GitHub; no es código.
- Dependabot o Renovate para mantener los SHA al día.

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T07:22:08-03:00
slug: workflow-token-sha
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-workflow-token/.superpowers/minimax/workflow-token-sha/plan.md
sha256 del plan criticado: 9f6c480440832de242a5e692366d549092deef41e003a8363f7e3b82a0c7de10
HEAD del repo: f9a171e72e838ae6db0ce3136c232e473d928824
rc de codex_lectura: 0
----
Encontré objeciones; no modifiqué el repositorio.

1. `.superpowers/minimax/workflow-token-sha/plan.md:105-120`: el test solo inspecciona `steps`. Un `env` a nivel de workflow/job podría heredar `COMPOSER_AUTH` al paso `composer dump-autoload` y el test pasaría. Corrección: inspeccionar también `workflow.env` y `job.env`, prohibiendo secretos fuera del paso de instalación.

2. `.superpowers/minimax/workflow-token-sha/plan.md:92-103`: solo valida que el SHA tenga 40 hexadecimales y que haya un comentario semver; acepta un SHA inexistente o una versión incorrecta. Corrección: comparar cada acción contra el mapa exacto SHA-versión especificado.

3. `.superpowers/minimax/workflow-token-sha/plan.md:133-143,147-151`: `toContain()` puede pasar si el comando real ejecuta Pest sin la bandera y la cadena esperada aparece en un comentario o comando secundario. Corrección: seleccionar el paso Pest por nombre y exigir `toBe()` sobre su `run`, verificando que no haya otra invocación.

4. `.superpowers/minimax/workflow-token-sha/plan.md:147-156` y `tests/BancosDeNavegadorEnCiTest.php:112-120`: el comando rojo solo ejecuta el test nuevo. La modificación del test existente falla hoy en `HEAD` porque el workflow aún carece de `--fail-on-incomplete`, pero esa regresión no se verifica ni se declara. Corrección: ejecutar ambos archivos y documentar ambos motivos de fallo.

5. `.superpowers/minimax/workflow-token-sha/plan.md:217-220`: el final remoto no contiene un comando literal ni una aserción ejecutable para `headRefOid`, `isCrossRepository`, unicidad del check, conclusión `success` y logs. Corrección: consultar el PR y los check-runs del SHA exacto de `HEAD`, exigir exactamente un check de bancos con conclusión `SUCCESS`, y comprobar explícitamente el log de `composer dump-autoload`.

6. `.superpowers/minimax/workflow-token-sha/plan.md:213-215`: `git diff` no detecta archivos no versionados. Se podría dejar un archivo extra y pasar la verificación final. Corrección: añadir `git status --porcelain --untracked-files=all` y exigir salida vacía.

7. `.superpowers/minimax/workflow-token-sha/plan.md:237-239` y `.github/workflows/ci.yml:18`: el plan reconoce, pero deja sin mitigar, la ejecución de código del PR en un runner persistente propio. Eso mantiene riesgo de residuos entre corridas. Corrección: usar runner efímero/aislado o declarar este riesgo como excepción que impide considerar completa la aceptación de seguridad.

8. `.superpowers/minimax/workflow-token-sha/plan.md:240-241` y `.github/workflows/bancos-navegador.yml:86-90`: sin `composer.lock`, las dependencias se resuelven de nuevo en cada corrida; el cambio no asegura reproducibilidad ni integridad de la cadena de dependencias. Corrección: versionar el lockfile o exigir otra política de pinning/verificación antes de considerar cerrado el endurecimiento.

9. `.superpowers/minimax/workflow-token-sha/plan.md:49-53` y `composer.json:58-62`: `composer dump-autoload` no ejecuta `post-install-cmd`; además, el `composer.json` actual solo define `test`, `stan` y `lint`. La afirmación de que ese paso ejecuta “los plugins y scripts” es demasiado amplia. Corrección: limitar el criterio a eventos de autoload/plugins, o ejecutar explícitamente los scripts necesarios sin `COMPOSER_AUTH`.

CRITICA: OBJECIONES
Encontré objeciones; no modifiqué el repositorio.

1. `.superpowers/minimax/workflow-token-sha/plan.md:105-120`: el test solo inspecciona `steps`. Un `env` a nivel de workflow/job podría heredar `COMPOSER_AUTH` al paso `composer dump-autoload` y el test pasaría. Corrección: inspeccionar también `workflow.env` y `job.env`, prohibiendo secretos fuera del paso de instalación.

2. `.superpowers/minimax/workflow-token-sha/plan.md:92-103`: solo valida que el SHA tenga 40 hexadecimales y que haya un comentario semver; acepta un SHA inexistente o una versión incorrecta. Corrección: comparar cada acción contra el mapa exacto SHA-versión especificado.

3. `.superpowers/minimax/workflow-token-sha/plan.md:133-143,147-151`: `toContain()` puede pasar si el comando real ejecuta Pest sin la bandera y la cadena esperada aparece en un comentario o comando secundario. Corrección: seleccionar el paso Pest por nombre y exigir `toBe()` sobre su `run`, verificando que no haya otra invocación.

4. `.superpowers/minimax/workflow-token-sha/plan.md:147-156` y `tests/BancosDeNavegadorEnCiTest.php:112-120`: el comando rojo solo ejecuta el test nuevo. La modificación del test existente falla hoy en `HEAD` porque el workflow aún carece de `--fail-on-incomplete`, pero esa regresión no se verifica ni se declara. Corrección: ejecutar ambos archivos y documentar ambos motivos de fallo.

5. `.superpowers/minimax/workflow-token-sha/plan.md:217-220`: el final remoto no contiene un comando literal ni una aserción ejecutable para `headRefOid`, `isCrossRepository`, unicidad del check, conclusión `success` y logs. Corrección: consultar el PR y los check-runs del SHA exacto de `HEAD`, exigir exactamente un check de bancos con conclusión `SUCCESS`, y comprobar explícitamente el log de `composer dump-autoload`.

6. `.superpowers/minimax/workflow-token-sha/plan.md:213-215`: `git diff` no detecta archivos no versionados. Se podría dejar un archivo extra y pasar la verificación final. Corrección: añadir `git status --porcelain --untracked-files=all` y exigir salida vacía.

7. `.superpowers/minimax/workflow-token-sha/plan.md:237-239` y `.github/workflows/ci.yml:18`: el plan reconoce, pero deja sin mitigar, la ejecución de código del PR en un runner persistente propio. Eso mantiene riesgo de residuos entre corridas. Corrección: usar runner efímero/aislado o declarar este riesgo como excepción que impide considerar completa la aceptación de seguridad.

8. `.superpowers/minimax/workflow-token-sha/plan.md:240-241` y `.github/workflows/bancos-navegador.yml:86-90`: sin `composer.lock`, las dependencias se resuelven de nuevo en cada corrida; el cambio no asegura reproducibilidad ni integridad de la cadena de dependencias. Corrección: versionar el lockfile o exigir otra política de pinning/verificación antes de considerar cerrado el endurecimiento.

9. `.superpowers/minimax/workflow-token-sha/plan.md:49-53` y `composer.json:58-62`: `composer dump-autoload` no ejecuta `post-install-cmd`; además, el `composer.json` actual solo define `test`, `stan` y `lint`. La afirmación de que ese paso ejecuta “los plugins y scripts” es demasiado amplia. Corrección: limitar el criterio a eventos de autoload/plugins, o ejecutar explícitamente los scripts necesarios sin `COMPOSER_AUTH`.

CRITICA: OBJECIONES
```

## Bloqueo de crítica externa — 11-dic-2026

La cadena automática no obtuvo crítico (DeepSeek respondió 402/sin saldo) y la consulta directa a Antigravity (`agy2 gemini-4-neon-high`) permaneció sin salida durante varios minutos y fue interrumpida. Se sella con `ARQ_CRITICA_PLAN=0` por la autorización explícita del encargo del 11-dic; se conserva la crítica Codex ya anexada y se continúa solo con los cambios pendientes de la revisión 3.

PLAN_LISTO
