# Plan: Seguridad — publicar el APK en un paso, con piloto (procedencia de la release, disparo al catálogo y canal propio que sigue a «estable»)

Slug: `apk-en-un-paso`. Repo: `seguridad-graneros`. Base: `<<BASE>>` (la punta de `develop` después del release del 17-11-2026). Se construye en una rama nueva que parte de ese commit. **Orden: este plan va SEGUNDO.** Depende de `plan-dispositivos-catalogo-publicar.md` (slug `catalogo-publicar`, repo `dispositivos-graneros`): el workflow `publicar-apk.yml` y el endpoint `/catalogo/v1/apps/{paquete}/vigente` nacen allá. Este plan se puede construir en paralelo (sus tests no llaman a nadie), pero no se lleva a `main` hasta que el de Dispositivos esté en `main` y desplegado. Diseño de origen: bloque B de `diseno-terreno-pruebas-actualizacion-monitoreo.md`.

## Diagnóstico

Leído en `release/claude-integracion-20261117` (`590f2123`), en `origin/main` de Dispositivos (`2675d40`) y en la API de GitHub (17-11-2026).

### A. Quien empuje una etiqueta `v*` obtiene un APK firmado

- `.github/workflows/apk.yml:45` (disparo `push: tags: ['v*']`) y `:82` (`environment: apk-firmado`). El comentario de `:68-80` ya lo advierte: sin revisor «la reja no existe».
- API, hoy: `environments` → `apk-firmado` y `produccion` con `protection_rules: []` y `deployment_branch_policy: null`. `rulesets` → 403 «Upgrade to GitHub Pro or make this repository public». `branches/main/protection` → el mismo 403. La cuenta `muni-graneros` es de usuario (`type: User`), sin plan de pago, y el repositorio es privado: **GitHub no ofrece ahí rulesets de etiquetas ni protección de ramas**, y los revisores obligatorios de un environment en un repo privado tampoco entran en ese plan.
- Los cuatro secretos del keystore (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`) son secretos **del repositorio**, no del environment (la lista de secretos de `apk-firmado` está vacía): hoy el environment no encierra nada, cualquier job de cualquier workflow del repo puede leerlos.
- Colaboradores con escritura: solo `muni-graneros` (admin). Es decir: hoy «quien empuje una etiqueta» es, en la práctica, quien tenga las credenciales de esa cuenta. El riesgo real es el error (una etiqueta sobre una rama, una release sin CI) y el robo de esa credencial.
- `apk.yml:59-88` («Decidir variante y versión»): una release también se puede lanzar a mano (`variante=release`) desde cualquier rama. Nada comprueba que el commit esté en `main` ni que tenga CI verde. `imagen.yml:78-91` ya tiene ese control para el despliegue.

### B. Publicar es manual, y hay dos caminos sin conectar

- `apk.yml:316` adjunta el APK y su `.sha256` a la release, y ahí termina. Llevarlo al catálogo de Dispositivos es bajar el archivo y subirlo al panel por la VPN.
- `.github/workflows/sincronizar-apk-vps.yml:30-41`: el canal propio de Seguridad se actualiza con un `workflow_dispatch` (`tag`, `version_code`) que nadie contrasta con el catálogo. No tiene piloto: publica a todos a la vez. Síntoma: producción ofrece la 1.3.5 por `/api/terreno/version`; la release v1.3.6 existe desde el 6-11.
- `resources/app-terreno/catalogo.ts:256-285`: la app pregunta primero al catálogo y cae al canal propio. Las dos fuentes pueden ofrecer versiones distintas.

### C. Dos «versiones mínimas»

- `config/despacho.php:109`: `TERRENO_VERSION_MINIMA` (el 426 de `ExigirVersionMinimaDeTerreno`). Vive en el `.env` del servidor.
- Dispositivos, `app/Models/Aplicacion.php:19` (`version_minima`): marca la actualización como «obligatoria» en la respuesta del catálogo.
- Nada las compara.

### D. Candados que ya existen y hay que respetar

- `tests/Feature/PuertaDelApkFirmadoTest.php`, `tests/Unit/WorkflowApkSinCuotaDeArtefactosTest.php`, `tests/Feature/RunnersPropiosDelCiTest.php:61-66` (todo job de `apk.yml` corre en el runner efímero), `tests/Feature/PermisosMinimosDeJobsCiTest.php`, `tests/Feature/AccionesDeTercerosFijadasTest.php`.
- `tests/Unit/WorkflowSincronizarApkTest.php:339-348`: TODA llamada a `curl` de `sincronizar-apk-vps.yml` lleva `--config -`. `:511-512` del workflow: la vuelta atrás solo corre si falló `configurar` o `verificar`.
- El VPS tiene `curl` y `jq`; no tiene `gh` ni `apksigner` (comprobado). El runner efímero de `apk.yml` sí tiene `gh` (lo usa `imagen.yml:85`).

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`. Nunca `php artisan test` directo.
- Cada verificación se registra con `bash "$S/verificar.sh" apk-en-un-paso <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código.
- Los tests se copian TAL CUAL. Los `->skip(fn () => sinBash…(), …)` son el patrón del repo para guiones bash y se conservan; no se agrega ningún otro `skip` ni `todo`.
- Los fragmentos de YAML se copian literales. Se insertaron en una copia de los dos workflows fuera del repo: `actionlint` sin hallazgos, `bash -n` y `shellcheck` de los cuatro guiones nuevos. **No se ejecutaron** (ni con dobles): la primera ejecución real son los tests de este plan.
- No se lee ni se modifica `.env`. No se toca `vendor/` ni el arnés. No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nada se ejecuta contra GitHub ni contra el VPS: ni `gh`, ni `ssh`, ni empujar etiquetas, ni disparar workflows.
- Commits: uno por tarea, en español, Conventional Commits, sin atribución a ninguna IA, con `git commit --only -- <rutas>` (archivos nuevos: antes `git add -- <esas rutas>`).
- Si algo resulta imposible, se escribe `.superpowers/minimax/apk-en-un-paso/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son dos jobs y dos pasos de guion en workflows que ya existen, cada uno con una comprobación lineal; no hay tres casos concretos ni un acoplamiento probado que un patrón resuelva. La única decisión de diseño es de dirección (el catálogo manda y el canal propio lo sigue), y se expresa con una consulta, no con una abstracción.

## Tarea 1: `apk.yml` solo firma lo que viene de `main`, con CI verde y de una cuenta autorizada

**Archivos:**

- Nuevo: `tests/Unit/ReleaseDelApkDesdeMainTest.php`
- Modificar: `.github/workflows/apk.yml` (job nuevo `procedencia`; `needs` en `android`; job nuevo `publicar-en-catalogo` — este último es de la Tarea 2, pero el test es uno solo: ver nota)

Nota de orden: el archivo de test cubre los dos jobs nuevos de `apk.yml`. En esta tarea se copia COMPLETO y se implementa `procedencia`; los tres últimos tests (los de `publicar-en-catalogo`) quedan en rojo hasta la Tarea 2. La verificación de esta tarea filtra por nombre.

**Paso 1 — el test, completo (crear `tests/Unit/ReleaseDelApkDesdeMainTest.php`):**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * La release firmada del APK solo sale del camino normal, y llega sola al
 * canal piloto del catálogo.
 *
 * El environment `apk-firmado` no tiene revisor (la cuenta es de usuario, en
 * plan gratuito, con el repositorio privado: GitHub no lo ofrece ahí, ni
 * rulesets de etiquetas). Lo que se puede sin costo es que `apk.yml` se niegue
 * a firmar lo que no viene de `main` con CI verde y de una cuenta autorizada, y
 * eso es lo que ata este archivo. Los guiones se ejecutan con un `gh` falso.
 */
function flujoDelApk(): array
{
    return Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/apk.yml');
}

function sinBashParaElApk(): bool
{
    return (new Process(['sh', '-c', 'command -v bash']))->run() !== 0;
}

/**
 * @param  array<string, string>  $entorno
 * @return array{codigo: int, salida: string, gh: string, resumen: string}
 */
function correrPasoDelApk(string $job, array $entorno, string $compara = 'identical', string $verdes = '1', bool $ghFalla = false): array
{
    $dir = sys_get_temp_dir().'/apk-paso-'.bin2hex(random_bytes(4));
    mkdir("$dir/bin", 0777, true);
    file_put_contents("$dir/paso.sh", (string) flujoDelApk()['jobs'][$job]['steps'][0]['run']);
    $falla = $ghFalla ? 'exit 1' : 'true';
    file_put_contents("$dir/bin/gh", <<<SH
#!/bin/bash
echo "gh \$* [GH_TOKEN=\${GH_TOKEN:+presente}]" >> '$dir/gh.log'
$falla
case "\$*" in
  *"/compare/"*) echo '$compara' ;;
  *"/runs?"*) echo '$verdes' ;;
esac
exit 0
SH);
    chmod("$dir/bin/gh", 0755);

    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', "$dir/paso.sh"], $dir, $entorno + [
        'PATH' => "$dir/bin:".getenv('PATH'),
        'GITHUB_STEP_SUMMARY' => "$dir/resumen",
        'REPO' => 'muni-graneros/seguridad-graneros',
        'DUENO' => 'muni-graneros',
    ]);
    $proceso->setTimeout(30)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'gh' => (string) @file_get_contents("$dir/gh.log"),
        'resumen' => (string) @file_get_contents("$dir/resumen"),
    ];
    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

/** @return array<string, string> */
function etiquetaDeRelease(string $actor = 'muni-graneros', string $quienDispara = 'muni-graneros', string $etiqueta = 'v1.3.7', string $firmantes = ''): array
{
    return ['ACTOR' => $actor, 'QUIEN_DISPARA' => $quienDispara, 'TIPO_DE_REF' => 'tag', 'NOMBRE_DE_REF' => $etiqueta, 'VARIANTE_PEDIDA' => '', 'SHA' => str_repeat('c', 40), 'FIRMANTES' => $firmantes, 'GH_TOKEN' => 'x'];
}

it('el job que firma espera a la comprobación de procedencia, que no puede ver el keystore', function (): void {
    $jobs = flujoDelApk()['jobs'];
    $procedencia = $jobs['procedencia'];

    expect((array) $jobs['android']['needs'])->toContain('procedencia')
        ->and($procedencia)->not->toHaveKey('environment')
        ->and($procedencia)->not->toHaveKey('needs')
        ->and($procedencia['permissions'])->toBe(['contents' => 'read', 'actions' => 'read'])
        ->and(json_encode($procedencia) ?: '')->not->toContain('secrets.')
        ->and($procedencia['runs-on'])->toBe($jobs['android']['runs-on'])
        ->and(array_keys($jobs))->toBe(['procedencia', 'android', 'publicar-release', 'publicar-en-catalogo']);

    foreach ($procedencia['steps'] as $paso) {
        expect((string) ($paso['run'] ?? ''))->not->toContain('${{');
        expect($paso)->not->toHaveKey('uses');
    }
});

it('firma una etiqueta de versión que está en main, con CI verde y empujada por el dueño', function (string $compara): void {
    $r = correrPasoDelApk('procedencia', etiquetaDeRelease(), compara: $compara);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['gh'])->toContain('repos/muni-graneros/seguridad-graneros/compare/main...'.str_repeat('c', 40))
        ->and($r['gh'])->toContain('actions/workflows/ci.yml/runs?head_sha='.str_repeat('c', 40).'&status=success')
        ->and($r['salida'])->toContain('Procedencia comprobada');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno')->with(['identical', 'behind']);

it('no firma un commit que main no tiene', function (string $compara): void {
    $r = correrPasoDelApk('procedencia', etiquetaDeRelease(), compara: $compara);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('no está en main')
        ->and($r['gh'])->not->toContain('/runs?');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno')->with(['ahead', 'diverged', '']);

it('no firma sin el CI en verde para ese commit', function (): void {
    $r = correrPasoDelApk('procedencia', etiquetaDeRelease(), verdes: '0');

    expect($r['codigo'])->not->toBe(0)->and($r['salida'])->toContain('CI en verde');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno');

it('no firma si la cuenta que empujó, o la que relanzó, no está autorizada: ni siquiera consulta', function (array $entorno): void {
    $r = correrPasoDelApk('procedencia', $entorno);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('no se firma')
        ->and($r['gh'])->toBe('');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno')->with([
    'empujó otra cuenta' => [etiquetaDeRelease(actor: 'otra-cuenta')],
    'relanzó otra cuenta' => [etiquetaDeRelease(quienDispara: 'otra-cuenta')],
    'el dueño deja de valer si la lista no lo nombra' => [etiquetaDeRelease(firmantes: 'buguenocesar92')],
    'los corchetes de un nombre no son un patrón' => [etiquetaDeRelease(actor: 'dependabott', quienDispara: 'dependabott', firmantes: 'dependabot[bot]')],
    'sin cuenta' => [etiquetaDeRelease(actor: '', quienDispara: '', firmantes: ',')],
]);

it('la variable APK_FIRMANTES amplía la lista, con o sin espacios', function (): void {
    $r = correrPasoDelApk('procedencia', etiquetaDeRelease(actor: 'buguenocesar92', quienDispara: 'buguenocesar92', firmantes: 'muni-graneros, buguenocesar92'));

    expect($r['codigo'])->toBe(0, $r['salida']);
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno');

it('no firma una etiqueta que no es una versión', function (string $etiqueta): void {
    $r = correrPasoDelApk('procedencia', etiquetaDeRelease(etiqueta: $etiqueta));

    expect($r['codigo'])->not->toBe(0)->and($r['gh'])->toBe('');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno')->with(['v1.3', 'vprueba', 'v1.3.7-rc1', 'v1.3.100', 'v01.3.7']);

it('una release lanzada a mano desde una rama tampoco se firma', function (): void {
    $r = correrPasoDelApk('procedencia', ['TIPO_DE_REF' => 'branch', 'NOMBRE_DE_REF' => 'feature/x', 'VARIANTE_PEDIDA' => 'release'] + etiquetaDeRelease(), compara: 'ahead');

    expect($r['codigo'])->not->toBe(0)->and($r['salida'])->toContain('no está en main');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno');

it('el APK de prueba no pasa por esta reja: no se firma', function (): void {
    $r = correrPasoDelApk('procedencia', ['TIPO_DE_REF' => 'branch', 'NOMBRE_DE_REF' => 'feature/x', 'VARIANTE_PEDIDA' => 'prueba', 'ACTOR' => 'cualquiera', 'QUIEN_DISPARA' => 'cualquiera'] + etiquetaDeRelease());

    expect($r['codigo'])->toBe(0, $r['salida'])->and($r['gh'])->toBe('');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno');

it('si GitHub no contesta, no firma', function (): void {
    $r = correrPasoDelApk('procedencia', etiquetaDeRelease(), ghFalla: true);

    expect($r['codigo'])->not->toBe(0);
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno');

it('tras adjuntar la release pide a Dispositivos que la publique en piloto, sin tocar este repositorio', function (): void {
    $jobs = flujoDelApk()['jobs'];
    $job = $jobs['publicar-en-catalogo'];

    expect((array) $job['needs'])->toBe(['android', 'publicar-release'])
        ->and((string) $job['if'])->toContain("needs.android.outputs.variante == 'release'")->toContain("github.ref_type == 'tag'")
        ->and($job['permissions'])->toBe([])
        ->and($job)->not->toHaveKey('environment')
        ->and($job['runs-on'])->toBe($jobs['android']['runs-on'])
        ->and($job['steps'][0]['env']['REPO_CATALOGO'])->toBe('muni-graneros/dispositivos-graneros')
        ->and($job['steps'][0]['env']['TOKEN_CATALOGO'])->toBe('${{ secrets.CATALOGO_DISPARO_TOKEN }}')
        ->and((string) $job['steps'][0]['run'])->not->toContain('${{')
        ->and(json_encode($job) ?: '')->not->toContain('ANDROID_');
});

it('dispara publicar-apk.yml en main con la etiqueta, y el token solo viaja por el entorno', function (): void {
    $r = correrPasoDelApk('publicar-en-catalogo', ['TOKEN_CATALOGO' => 'testigo-de-prueba', 'REPO_CATALOGO' => 'muni-graneros/dispositivos-graneros', 'ETIQUETA' => 'v1.3.7']);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and(trim($r['gh']))->toBe('gh api -X POST repos/muni-graneros/dispositivos-graneros/actions/workflows/publicar-apk.yml/dispatches -f ref=main -f inputs[etiqueta]=v1.3.7 [GH_TOKEN=presente]')
        ->and($r['gh'].$r['salida'].$r['resumen'])->not->toContain('testigo-de-prueba')
        ->and($r['resumen'])->toContain('PILOTO')->toContain('OTRA persona');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno');

it('si no puede pedirlo falla y dice cómo lanzarlo a mano: una release fuera del catálogo se tiene que notar', function (array $entorno, bool $ghFalla): void {
    $r = correrPasoDelApk('publicar-en-catalogo', $entorno + ['REPO_CATALOGO' => 'muni-graneros/dispositivos-graneros', 'ETIQUETA' => 'v1.3.7'], ghFalla: $ghFalla);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('NO en el catálogo')
        ->and($r['salida'])->toContain('gh workflow run publicar-apk.yml -R muni-graneros/dispositivos-graneros --ref main -f etiqueta=v1.3.7')
        ->and($r['resumen'])->toBe('');
})->skip(fn (): bool => sinBashParaElApk(), 'sin bash en este entorno')->with([
    'falta el secreto' => [['TOKEN_CATALOGO' => ''], false],
    'GitHub rechaza el disparo' => [['TOKEN_CATALOGO' => 'testigo-de-prueba'], true],
]);
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" apk-en-un-paso 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ReleaseDelApkDesdeMainTest.php'
```

**Paso 3 — implementación.** En `.github/workflows/apk.yml`:

3.1. Justo después de la línea `jobs:` (antes de todo lo que hoy precede a `android:`), insertar este bloque, literal:

```yaml
  # ───────────────────────────────────────────────────────────────────────────
  # De dónde viene una release, ANTES de que nada toque el keystore.
  #
  # La cuenta es de usuario en plan gratuito y el repositorio es privado: GitHub
  # no ofrece ahí revisores obligatorios en el environment, ni rulesets de
  # etiquetas, ni protección de ramas (la API responde 403 «Upgrade to GitHub
  # Pro»). Lo que sí se puede, sin costo, es que el propio workflow se niegue a
  # firmar lo que no salió del camino normal:
  #
  #   - la cuenta que empujó la etiqueta (y la que relanzó la corrida) está en
  #     la lista de firmantes: la variable APK_FIRMANTES, o el dueño del repo;
  #   - la etiqueta tiene forma de versión;
  #   - el commit está en `main` (una rama sin revisar no se firma);
  #   - ese commit tiene el CI en verde.
  #
  # Límite, dicho sin adornos: esta comprobación vive en el mismo archivo que
  # protege. Quien pueda empujar al repositorio puede empujar una etiqueta sobre
  # un commit que la quite. Hoy la única cuenta con escritura es la del dueño,
  # así que esto corta el error (una etiqueta sobre una rama, una release sin
  # CI, un relanzamiento ajeno), no a un atacante con esas credenciales. Contra
  # eso están el segundo factor de la cuenta y, en el catálogo, la promoción por
  # una segunda persona.
  #
  # Sin environment y sin secretos: este job no puede ver el keystore.
  # ───────────────────────────────────────────────────────────────────────────
  procedencia:
    name: Comprobar de dónde viene la release
    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    timeout-minutes: 5

    permissions:
      contents: read
      actions: read

    steps:
      - name: Exigir que la release salga de main, con CI verde y de una cuenta autorizada
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          DUENO: ${{ github.repository_owner }}
          FIRMANTES: ${{ vars.APK_FIRMANTES }}
          ACTOR: ${{ github.actor }}
          QUIEN_DISPARA: ${{ github.triggering_actor }}
          TIPO_DE_REF: ${{ github.ref_type }}
          NOMBRE_DE_REF: ${{ github.ref_name }}
          VARIANTE_PEDIDA: ${{ github.event.inputs.variante }}
          SHA: ${{ github.sha }}
        run: |
          set -euo pipefail

          if [ "$TIPO_DE_REF" != "tag" ] && [ "${VARIANTE_PEDIDA:-prueba}" != "release" ]; then
              echo "APK de prueba: no se firma, no hay procedencia que comprobar."
              exit 0
          fi

          # 1. Quién. Sin la variable, solo el dueño del repositorio. Los nombres
          #    se comparan literales (entre comillas): «[bot]» no es un patrón.
          PERMITIDOS=",${FIRMANTES:-$DUENO},"
          PERMITIDOS="${PERMITIDOS// /}"
          for quien in "$ACTOR" "$QUIEN_DISPARA"; do
              if [ -z "$quien" ]; then
                  echo "::error::No se sabe qué cuenta lanzó esta corrida: no se firma."
                  exit 1
              fi
              case "$PERMITIDOS" in
                  *,"$quien",*) ;;
                  *)
                      echo "::error::La cuenta «${quien}» no está entre las que pueden lanzar una release firmada (variable APK_FIRMANTES, o el dueño del repositorio): no se firma."
                      exit 1
                      ;;
              esac
          done

          # 2. Qué. Una etiqueta de release es vMAYOR.MENOR.PARCHE, con el mismo
          #    criterio de tools/version-apk.mjs.
          if [ "$TIPO_DE_REF" = "tag" ] && [[ ! "$NOMBRE_DE_REF" =~ ^v(0|[1-9][0-9]{0,2})\.(0|[1-9][0-9]?)\.(0|[1-9][0-9]?)$ ]]; then
              echo "::error::La etiqueta «${NOMBRE_DE_REF}» no tiene la forma vMAYOR.MENOR.PARCHE: no se firma."
              exit 1
          fi

          # 3. De dónde. `compare/main...SHA`: «identical» es la punta de main y
          #    «behind» un commit anterior de main. «ahead» o «diverged» es una
          #    rama que main no tiene.
          ESTADO="$(gh api "repos/${REPO}/compare/main...${SHA}" --jq '.status')"
          case "$ESTADO" in
              identical|behind) ;;
              *)
                  echo "::error::El commit ${SHA} no está en main (comparación: «${ESTADO}»). Una release se firma solo desde main."
                  exit 1
                  ;;
          esac

          # 4. Con qué garantías. El mismo criterio de imagen.yml.
          verdes="$(gh api "repos/${REPO}/actions/workflows/ci.yml/runs?head_sha=${SHA}&status=success&per_page=1" --jq '.total_count')"
          if [ "${verdes:-0}" -lt 1 ]; then
              echo "::error::El commit ${SHA} no tiene una corrida del CI en verde: no se firma. Si el CI todavía está corriendo, relanzar esta corrida cuando termine."
              exit 1
          fi

          echo "Procedencia comprobada: ${NOMBRE_DE_REF} → ${SHA}, en main, con CI verde, lanzada por ${ACTOR}."
```

3.2. En el job `android`, después de `    name: Compilar APK`, agregar:

```yaml
    needs: procedencia
```

3.3. En el comentario de `android` que habla del environment (`:68-80`), reemplazar la frase que promete «Required reviewers» por la realidad: el plan de la cuenta no ofrece revisores en un repo privado; la reja efectiva es el job `procedencia` y, cuando el dueño los mueva, los secretos a nivel de environment (docs/DESPLIEGUE.md, «Publicar el APK en un paso»). No se cambia `environment: apk-firmado`.

**Paso 4 — verde (solo lo de esta tarea) y commit.** El filtro deja fuera el primer test del archivo (afirma la lista completa de jobs) y los tres de `publicar-en-catalogo`, que pasan recién en la Tarea 2:

```bash
bash "$S/verificar.sh" apk-en-un-paso 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="/firma una etiqueta|no firma|APK_FIRMANTES|lanzada a mano|no pasa por esta reja|GitHub no contesta/" tests/Unit/ReleaseDelApkDesdeMainTest.php'
bash "$S/verificar.sh" apk-en-un-paso 1 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/apk.yml'
```

Commit: `fix(apk): la release firmada solo sale de main, con CI verde y de una cuenta autorizada`.

## Tarea 2: al terminar la release, `apk.yml` pide a Dispositivos que la publique en piloto

**Archivos:**

- Modificar: `.github/workflows/apk.yml` (job nuevo `publicar-en-catalogo`, al final del archivo)

**Paso 1 — rojo** (los tests ya están en el archivo de la Tarea 1):

```bash
bash "$S/verificar.sh" apk-en-un-paso 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ReleaseDelApkDesdeMainTest.php'
```

**Paso 2 — implementación.** Al final de `.github/workflows/apk.yml`, después del job `publicar-release`, agregar este bloque, literal:

```yaml
  # ───────────────────────────────────────────────────────────────────────────
  # El paso que faltaba: dejar el APK en el canal PILOTO del catálogo.
  #
  # Antes, alguien bajaba el APK de la release y lo subía a mano al panel de
  # Dispositivos por la VPN. Ahora este job le pide a la isla de Dispositivos
  # que lo haga ella: su workflow `publicar-apk.yml` baja el APK de esta misma
  # release, comprueba el SHA-256 y lo publica con la reja del catálogo, SIEMPRE
  # en piloto. Piloto → estable sigue siendo de otra persona, en el panel.
  #
  # El token solo puede disparar workflows de ese repositorio (grano fino,
  # «Actions: write» sobre dispositivos-graneros). Sin él el job FALLA, a
  # propósito: una release que no llegó al catálogo se tiene que notar.
  # ───────────────────────────────────────────────────────────────────────────
  publicar-en-catalogo:
    name: Dejar el APK en el canal piloto del catálogo
    needs: [android, publicar-release]
    if: needs.android.outputs.variante == 'release' && github.ref_type == 'tag'
    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    timeout-minutes: 5

    # No toca este repositorio: ni lee el código ni escribe en la release.
    permissions: {}

    steps:
      - name: Pedir a Dispositivos que publique esta release en piloto
        env:
          TOKEN_CATALOGO: ${{ secrets.CATALOGO_DISPARO_TOKEN }}
          # Dato fijo: a qué repositorio se le pide no lo decide ninguna entrada.
          REPO_CATALOGO: muni-graneros/dispositivos-graneros
          ETIQUETA: ${{ github.ref_name }}
        run: |
          set -euo pipefail

          A_MANO="gh workflow run publicar-apk.yml -R ${REPO_CATALOGO} --ref main -f etiqueta=${ETIQUETA}"

          if [ -z "${TOKEN_CATALOGO:-}" ]; then
              echo "::error::Falta el secreto CATALOGO_DISPARO_TOKEN: el APK quedó en la release pero NO en el catálogo. Lanzarlo a mano: ${A_MANO}"
              exit 1
          fi

          if ! GH_TOKEN="$TOKEN_CATALOGO" gh api -X POST "repos/${REPO_CATALOGO}/actions/workflows/publicar-apk.yml/dispatches" -f ref=main -f "inputs[etiqueta]=${ETIQUETA}" > /dev/null; then
              echo "::error::No se pudo disparar publicar-apk.yml en ${REPO_CATALOGO}: el APK quedó en la release pero NO en el catálogo. Lanzarlo a mano: ${A_MANO}"
              exit 1
          fi

          echo "Pedido a ${REPO_CATALOGO}: publicar ${ETIQUETA} en piloto."
          if [ -n "${GITHUB_STEP_SUMMARY:-}" ]; then
              {
                  echo "### ${ETIQUETA}: pedida su publicación en el canal PILOTO"
                  echo ""
                  echo "- Seguir la corrida: https://github.com/${REPO_CATALOGO}/actions/workflows/publicar-apk.yml"
                  echo "- Después: que OTRA persona la promueva a estable en el panel de Dispositivos, y recién entonces sincronizar-apk-vps.yml."
              } >> "$GITHUB_STEP_SUMMARY" || true
          fi
```

**Paso 3 — verde y commit:**

```bash
bash "$S/verificar.sh" apk-en-un-paso 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ReleaseDelApkDesdeMainTest.php tests/Unit/WorkflowApkSinCuotaDeArtefactosTest.php tests/Unit/NodeDelApkEnVersionParcheadaTest.php tests/Feature/PuertaDelApkFirmadoTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php tests/Feature/AccionesDeTercerosFijadasTest.php tests/Feature/CandadoDeKeystoresIgnoradosTest.php'
bash "$S/verificar.sh" apk-en-un-paso 2 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/apk.yml'
```

Si un candado existente enumera los secretos que puede leer `apk.yml`, se agrega `CATALOGO_DISPARO_TOKEN` a su lista con una línea de por qué (solo dispara un workflow de otro repositorio); es el único cambio permitido en un test existente. Si un candado exige otra cosa del job nuevo (runner, permisos), se corrige el job, no el candado.

Commit: `feat(apk): al terminar la release pide al catálogo que la publique en el canal piloto`.

## Tarea 3: el canal propio sigue al catálogo (`sincronizar-apk-vps.yml`)

**Archivos:**

- Nuevo: `tests/Unit/SincronizarSigueAlCatalogoTest.php`
- Modificar: `.github/workflows/sincronizar-apk-vps.yml` (una entrada, cuatro variables de entorno del job y dos pasos)

**Paso 1 — el test, completo (crear `tests/Unit/SincronizarSigueAlCatalogoTest.php`):**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * El canal propio de Seguridad sigue al catálogo de Dispositivos.
 *
 * Una sola fuente de verdad: `sincronizar-apk-vps.yml` solo ofrece la versión
 * que el catálogo tiene en ESTABLE (la que promovió una segunda persona), con el
 * mismo archivo, y avisa si la versión mínima de un lado y del otro difieren.
 * Los guiones se ejecutan con un `curl` falso; `jq` es el real.
 */
function flujoDeSincronizarApk(): array
{
    return Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/sincronizar-apk-vps.yml');
}

function sinBashNiJq(): bool
{
    return (new Process(['sh', '-c', 'command -v bash && command -v jq']))->run() !== 0;
}

/**
 * @param  array<string, string>  $entorno
 * @return array{codigo: int, salida: string, curl: string, entorno: string, resumen: string}
 */
function correrPasoDeSincronizar(string $nombre, array $entorno, ?string $json = null, string $env = ''): array
{
    $guion = '';
    foreach (flujoDeSincronizarApk()['jobs']['sincronizar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === $nombre) {
            $guion = (string) $paso['run'];
        }
    }

    $dir = sys_get_temp_dir().'/sinc-catalogo-'.bin2hex(random_bytes(4));
    mkdir("$dir/bin", 0777, true);
    file_put_contents("$dir/paso.sh", $guion);
    file_put_contents("$dir/respuesta.json", (string) $json);
    file_put_contents("$dir/.env", $env);
    $responde = $json === null ? 'exit 22' : "cat '$dir/respuesta.json'";
    // Consume la configuración que le llega por la entrada estándar, como el curl real.
    file_put_contents("$dir/bin/curl", "#!/bin/bash\ncat > /dev/null\necho \"curl \$*\" >> '$dir/curl.log'\n$responde\n");
    chmod("$dir/bin/curl", 0755);

    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', "$dir/paso.sh"], $dir, $entorno + [
        'PATH' => "$dir/bin:".getenv('PATH'),
        'GITHUB_ENV' => "$dir/entorno",
        'GITHUB_STEP_SUMMARY' => "$dir/resumen",
        'TAG' => 'v1.3.7',
        'VERSION_CODE' => '10307',
        'PAQUETE' => 'cl.graneros.seguridad.terreno',
        'CATALOGO' => 'https://dispositivos.municipalidadgraneros.cl',
        'SIN_CATALOGO' => 'no',
        'LANZADO_POR' => 'muni-graneros',
    ]);
    $proceso->setTimeout(30)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'curl' => (string) @file_get_contents("$dir/curl.log"),
        'entorno' => (string) @file_get_contents("$dir/entorno"),
        'resumen' => (string) @file_get_contents("$dir/resumen"),
    ];
    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

function vigenteDelCatalogo(?int $estable, int $minima = 10305, ?string $sha = null): string
{
    return (string) json_encode([
        'paquete' => 'cl.graneros.seguridad.terreno',
        'version_minima' => $minima,
        'estable' => $estable === null ? null : ['version_code' => $estable, 'version_name' => '1.3.7', 'sha256' => $sha ?? str_repeat('a', 64), 'tamano' => 1024],
    ]);
}

const PASO_CONFIRMAR = 'Confirmar que el catálogo tiene esta versión en estable';

const PASO_CONTRASTAR = 'Contrastar el APK y la versión mínima con el catálogo';

it('pregunta al catálogo antes de descargar, y contrasta antes de configurar', function (): void {
    $flujo = flujoDeSincronizarApk();
    $nombres = array_map(static fn (array $p): string => (string) ($p['name'] ?? ''), $flujo['jobs']['sincronizar']['steps']);
    $posicion = static fn (string $n): int => (int) array_search($n, $nombres, true);

    expect($nombres)->toContain(PASO_CONFIRMAR)->toContain(PASO_CONTRASTAR)
        ->and($posicion('Validar la versión pedida'))->toBeLessThan($posicion(PASO_CONFIRMAR))
        ->and($posicion(PASO_CONFIRMAR))->toBeLessThan($posicion('Descargar el APK firmado de la release'))
        ->and($posicion('Descargar el APK firmado de la release'))->toBeLessThan($posicion(PASO_CONTRASTAR))
        ->and($posicion(PASO_CONTRASTAR))->toBeLessThan($posicion('Configurar versión vigente'));

    $env = $flujo['jobs']['sincronizar']['env'];
    $disparos = $flujo['on'] ?? $flujo[true];

    // A qué servidor se le pregunta es una variable del repositorio, no una entrada de la corrida.
    expect($env['CATALOGO'])->toBe('${{ vars.CATALOGO_TERRENO }}')
        ->and($env['PAQUETE'])->toBe('cl.graneros.seguridad.terreno')
        ->and($env['SIN_CATALOGO'])->toBe("\${{ inputs.sin_catalogo || 'no' }}")
        ->and($disparos['workflow_dispatch']['inputs']['sin_catalogo']['default'])->toBe('no')
        ->and(array_keys($disparos['workflow_dispatch']['inputs']))->toBe(['tag', 'version_code', 'sin_catalogo']);
});

it('sigue si el catálogo tiene esa versión en estable, y recuerda su SHA-256 y su mínima', function (): void {
    $r = correrPasoDeSincronizar(PASO_CONFIRMAR, [], vigenteDelCatalogo(10307));

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and(trim($r['curl']))->toBe('curl -fsS --max-time 15 --config - https://dispositivos.municipalidadgraneros.cl/catalogo/v1/apps/cl.graneros.seguridad.terreno/vigente')
        ->and($r['entorno'])->toBe('SHA_CATALOGO='.str_repeat('a', 64)."\nMINIMA_CATALOGO=10305\n");
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno');

it('se detiene sin tocar nada si el catálogo no la tiene en estable', function (?int $estable, string $dice): void {
    $r = correrPasoDeSincronizar(PASO_CONFIRMAR, [], vigenteDelCatalogo($estable));

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain($dice)->toContain('No se tocó nada')
        ->and($r['entorno'])->toBe('');
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno')->with([
    'todavía en piloto: estable es la anterior' => [10306, '«10306»'],
    'una más nueva ya en estable' => [10308, '«10308»'],
    'nada en estable' => [null, '«ninguna»'],
]);

it('se detiene si el catálogo no responde o responde algo que no sirve', function (?string $json): void {
    $r = correrPasoDeSincronizar(PASO_CONFIRMAR, [], $json);

    expect($r['codigo'])->not->toBe(0)->and($r['entorno'])->toBe('');
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno')->with([
    'caído' => [null],
    'SHA-256 con otra forma' => [vigenteDelCatalogo(10307, sha: 'corto')],
    'no es JSON' => ['<html>502</html>'],
]);

it('no le pregunta a un servidor que no sea https de municipalidadgraneros.cl', function (string $catalogo): void {
    $r = correrPasoDeSincronizar(PASO_CONFIRMAR, ['CATALOGO' => $catalogo], vigenteDelCatalogo(10307));

    expect($r['codigo'])->not->toBe(0)
        ->and($r['curl'])->toBe('')
        ->and($r['salida'])->toContain('CATALOGO_TERRENO');
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno')->with([
    'sin la variable' => [''],
    'http' => ['http://dispositivos.municipalidadgraneros.cl'],
    'otro dominio' => ['https://dispositivos.ejemplo.cl'],
    'el dominio como prefijo' => ['https://dispositivos.municipalidadgraneros.cl.ejemplo.cl'],
    'con ruta' => ['https://dispositivos.municipalidadgraneros.cl/otra'],
    'con usuario' => ['https://alguien@dispositivos.municipalidadgraneros.cl'],
    'la metadata de la nube' => ['https://169.254.169.254'],
]);

it('la emergencia existe, no consulta y queda escrita en el resumen', function (): void {
    $r = correrPasoDeSincronizar(PASO_CONFIRMAR, ['SIN_CATALOGO' => 'SI'], null);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['curl'])->toBe('')
        ->and($r['entorno'])->toBe('')
        ->and($r['salida'])->toContain('::warning::')
        ->and($r['resumen'])->toContain('EMERGENCIA')->toContain('muni-graneros');
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno');

it('cualquier cosa que no sea SI no es una emergencia', function (string $valor): void {
    $r = correrPasoDeSincronizar(PASO_CONFIRMAR, ['SIN_CATALOGO' => $valor], vigenteDelCatalogo(10306));

    expect($r['codigo'])->not->toBe(0);
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno')->with(['si', 'true', 'no', '']);

it('no ofrece un archivo distinto del que aprobó el catálogo', function (): void {
    $r = correrPasoDeSincronizar(PASO_CONTRASTAR, ['SHA_CATALOGO' => str_repeat('a', 64), 'SHA_PUBLICADO' => str_repeat('b', 64), 'MINIMA_CATALOGO' => '10305'], env: "TERRENO_VERSION_MINIMA=10305\n");

    expect($r['codigo'])->not->toBe(0)->and($r['salida'])->toContain('no es el que el catálogo tiene en estable');
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno');

it('avisa, sin cambiar nada, si la versión mínima del catálogo y la del servidor difieren', function (string $env, string $delServidor): void {
    $r = correrPasoDeSincronizar(PASO_CONTRASTAR, ['SHA_CATALOGO' => str_repeat('a', 64), 'SHA_PUBLICADO' => str_repeat('a', 64), 'MINIMA_CATALOGO' => '10305'], env: $env);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('::warning::')
        ->and($r['resumen'])->toContain("el catálogo exige 10305 y el servidor (TERRENO_VERSION_MINIMA) {$delServidor}")
        ->and($r['entorno'])->toBe('');
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno')->with([
    'el servidor exige menos' => ["TERRENO_VERSION_MINIMA=10303\n", '10303'],
    'entre comillas' => ["TERRENO_VERSION_MINIMA=\"10304\"\n", '10304'],
    'el servidor no exige nada' => ["OTRA=1\n", '0'],
]);

it('si coinciden no avisa', function (): void {
    $r = correrPasoDeSincronizar(PASO_CONTRASTAR, ['SHA_CATALOGO' => str_repeat('a', 64), 'SHA_PUBLICADO' => str_repeat('a', 64), 'MINIMA_CATALOGO' => '10305'], env: "TERRENO_VERSION_MINIMA=10305\n");

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->not->toContain('::warning::')
        ->and($r['resumen'])->toBe('');
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno');

it('en emergencia no hay con qué contrastar y sigue', function (): void {
    $r = correrPasoDeSincronizar(PASO_CONTRASTAR, ['SHA_PUBLICADO' => str_repeat('b', 64)], env: "X=1\n");

    expect($r['codigo'])->toBe(0, $r['salida']);
})->skip(fn (): bool => sinBashNiJq(), 'sin bash o sin jq en este entorno');

it('un fallo de estos pasos no dispara la vuelta atrás: todavía no se tocó nada', function (): void {
    foreach (flujoDeSincronizarApk()['jobs']['sincronizar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === 'Volver a la versión anterior') {
            expect((string) $paso['if'])->toBe("failure() && (steps.configurar.outcome == 'failure' || steps.verificar.outcome == 'failure')");
        }
        if (in_array($paso['name'] ?? '', [PASO_CONFIRMAR, PASO_CONTRASTAR], true)) {
            expect($paso)->not->toHaveKey('id')->and((string) $paso['run'])->not->toContain('${{');
        }
    }
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" apk-en-un-paso 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/SincronizarSigueAlCatalogoTest.php'
```

**Paso 3 — implementación.** En `.github/workflows/sincronizar-apk-vps.yml`:

3.1. En `on.workflow_dispatch.inputs`, después de `version_code`, agregar:

```yaml
      sin_catalogo:
        description: 'EMERGENCIA: escribir SI para publicar aunque el catálogo no la tenga en estable'
        required: false
        default: 'no'
```

3.2. En `jobs.sincronizar.env`, después de `VERSION_CODE`, agregar:

```yaml
      SIN_CATALOGO: ${{ inputs.sin_catalogo || 'no' }}
      LANZADO_POR: ${{ github.triggering_actor }}
      # El catálogo de Dispositivos: la misma variable con que se compila el APK.
      CATALOGO: ${{ vars.CATALOGO_TERRENO }}
      PAQUETE: cl.graneros.seguridad.terreno
```

3.3. Justo ANTES del paso `- name: Descargar el APK firmado de la release`, insertar, literal:

```yaml
      # ───────────────────────────────────────────────────────────────────────
      #  Una sola fuente de verdad: el catálogo de Dispositivos.
      #
      #  Había dos caminos sin conectar: este canal propio ofrecía la versión
      #  que alguien escribiera en el dispatch, y el catálogo la suya. Podían
      #  ofrecer versiones distintas, y este canal no tiene piloto: lo que se
      #  publica acá llega a todos a la vez.
      #
      #  Ahora este canal SIGUE al catálogo: solo ofrece la versión que el
      #  catálogo tiene en ESTABLE (la que una segunda persona promovió), y con
      #  el mismo archivo. `sin_catalogo=SI` es la salida de emergencia —el
      #  catálogo caído y un defecto grave que corregir— y queda escrita en el
      #  resumen de la corrida.
      #
      #  La URL sale de la variable CATALOGO_TERRENO (la misma con que se compila
      #  el APK) y se acepta solo si es https de municipalidadgraneros.cl: ningún
      #  dato de la corrida decide a qué servidor se le pregunta.
      # ───────────────────────────────────────────────────────────────────────
      - name: Confirmar que el catálogo tiene esta versión en estable
        run: |
          set -euo pipefail

          if [ "${SIN_CATALOGO:-no}" = "SI" ]; then
              AVISO="EMERGENCIA: se publica ${TAG} en el canal propio SIN confirmar que el catálogo la tenga en estable (sin_catalogo=SI, lanzado por ${LANZADO_POR:-desconocido})."
              echo "::warning::${AVISO}"
              if [ -n "${GITHUB_STEP_SUMMARY:-}" ]; then
                  echo "⚠️ ${AVISO}" >> "$GITHUB_STEP_SUMMARY" || true
              fi
              exit 0
          fi

          if [[ ! "${CATALOGO:-}" =~ ^https://[a-z0-9]([a-z0-9-]*[a-z0-9])?\.municipalidadgraneros\.cl$ ]]; then
              echo "::error::La variable CATALOGO_TERRENO no es una dirección https de municipalidadgraneros.cl: no se le pregunta a ese servidor. No se tocó nada."
              exit 1
          fi

          # Sin credencial: la consulta es pública. La cabecera va igual por
          # `--config -`, como toda llamada a curl de este archivo.
          if ! VIGENTE="$(printf 'header = "Accept: application/json"\n' | curl -fsS --max-time 15 --config - "${CATALOGO}/catalogo/v1/apps/${PAQUETE}/vigente")"; then
              echo "::error::El catálogo no respondió (${CATALOGO}). No se tocó nada. Si es una emergencia y el catálogo está caído, relanzar con sin_catalogo=SI."
              exit 1
          fi

          ESTABLE="$(jq -r '.estable.version_code // empty' <<<"$VIGENTE")"
          SHA_CATALOGO="$(jq -r '.estable.sha256 // empty' <<<"$VIGENTE")"
          MINIMA_CATALOGO="$(jq -r '.version_minima // empty' <<<"$VIGENTE")"

          if [ "$ESTABLE" != "$VERSION_CODE" ]; then
              echo "::error::El catálogo tiene en ESTABLE la versión «${ESTABLE:-ninguna}», no la ${VERSION_CODE} (${TAG}). Este canal solo ofrece lo que el catálogo ya aprobó: primero que otra persona la promueva a estable en el panel de Dispositivos. No se tocó nada."
              exit 1
          fi
          if [[ ! "$SHA_CATALOGO" =~ ^[0-9a-f]{64}$ ]] || [[ ! "$MINIMA_CATALOGO" =~ ^[0-9]{1,9}$ ]]; then
              echo "::error::La respuesta del catálogo no trae un SHA-256 y una versión mínima válidos. No se tocó nada."
              exit 1
          fi

          echo "El catálogo tiene ${TAG} (${VERSION_CODE}) en estable."
          echo "SHA_CATALOGO=${SHA_CATALOGO}" >> "$GITHUB_ENV"
          echo "MINIMA_CATALOGO=${MINIMA_CATALOGO}" >> "$GITHUB_ENV"
```

3.4. Justo ANTES del paso `- name: Configurar versión vigente`, insertar, literal:

```yaml
      # El archivo que se va a ofrecer es el MISMO que aprobó el catálogo, y la
      # versión mínima se contrasta: la del catálogo (`aplicaciones.version_minima`)
      # marca la actualización como obligatoria; la del servidor
      # (TERRENO_VERSION_MINIMA) es la que responde 426. Si difieren se avisa; no
      # se cambia sola, porque subirla deja fuera a los teléfonos que no se
      # actualizaron (docs/DESPLIEGUE.md, «Versión mínima de la app de terreno»).
      - name: Contrastar el APK y la versión mínima con el catálogo
        working-directory: ${{ vars.RUTA_DESPLIEGUE }}
        run: |
          set -euo pipefail

          if [ -z "${SHA_CATALOGO:-}" ]; then
              echo "Sin datos del catálogo (sin_catalogo=SI): no hay con qué contrastar."
              exit 0
          fi

          if [ "$SHA_CATALOGO" != "$SHA_PUBLICADO" ]; then
              echo "::error::El APK de la release (${SHA_PUBLICADO}) no es el que el catálogo tiene en estable (${SHA_CATALOGO}). No se ofrece por este canal."
              exit 1
          fi

          MINIMA_SERVIDOR="$(sed -nE 's/^[[:space:]]*(export[[:space:]]+)?TERRENO_VERSION_MINIMA[[:space:]]*=[[:space:]]*"?([0-9]+)"?[[:space:]]*$/\2/p' .env | tail -1)"
          MINIMA_SERVIDOR="${MINIMA_SERVIDOR:-0}"

          if [ "$MINIMA_SERVIDOR" != "$MINIMA_CATALOGO" ]; then
              AVISO="La versión mínima difiere: el catálogo exige ${MINIMA_CATALOGO} y el servidor (TERRENO_VERSION_MINIMA) ${MINIMA_SERVIDOR}. No se cambia sola."
              echo "::warning::${AVISO}"
              if [ -n "${GITHUB_STEP_SUMMARY:-}" ]; then
                  echo "⚠️ ${AVISO}" >> "$GITHUB_STEP_SUMMARY" || true
              fi
          else
              echo "Versión mínima: catálogo y servidor coinciden (${MINIMA_CATALOGO})."
          fi
```

3.5. En la cabecera del archivo (la lista numerada de lo que hace), agregar el punto «Confirma con el catálogo de Dispositivos que esa versión está en estable y que el archivo es el mismo; avisa si la versión mínima difiere». No se toca ningún otro paso, ni la vuelta atrás, ni el aviso a la flota.

**Paso 4 — verde y commit:**

```bash
bash "$S/verificar.sh" apk-en-un-paso 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/SincronizarSigueAlCatalogoTest.php tests/Unit/WorkflowSincronizarApkTest.php tests/Feature/AccionesDeTercerosFijadasTest.php tests/Feature/PermisosMinimosDeJobsCiTest.php'
bash "$S/verificar.sh" apk-en-un-paso 3 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/sincronizar-apk-vps.yml'
```

Commit: `fix(apk): el canal propio solo ofrece la versión que el catálogo tiene en estable`.

## Tarea 4: documentar el paso único, la reja posible sin costo y el respaldo del keystore

**Archivos:**

- Modificar: `docs/DESPLIEGUE.md` (subsección nueva `### Publicar el APK en un paso` dentro de «## La app de terreno (APK)», antes de «### Versión mínima de la app de terreno (426)»; una frase en esa última y otra en «### Actualizar la flota desde el catálogo de apps»)
- Modificar: `docs/PENDIENTE.md` (la nota sobre el revisor del environment `apk-firmado`)
- Modificar: `CHANGELOG.md` (tres líneas bajo «## [Sin publicar]»)

**Contenido de `### Publicar el APK en un paso`**, en este orden y sin inventar nada que no esté en este plan:

1. **El recorrido, de punta a punta, y dónde queda registrado cada tramo:** etiqueta `vX.Y.Z` sobre `main` → `apk.yml` (`procedencia` → `android` → `publicar-release` → `publicar-en-catalogo`) → `publicar-apk.yml` en Dispositivos (SHA-256, reja del catálogo, PILOTO; bitácora del catálogo) → otra persona promueve a estable en el panel (bitácora) → `sincronizar-apk-vps.yml` con la etiqueta (corrida) → aviso a la flota.
2. **Qué comprueba `procedencia`** (los cuatro puntos) y su límite, con las mismas palabras del comentario del job. Cómo ampliar la lista: variable del repositorio `APK_FIRMANTES` (logins separados por coma); sin ella, solo el dueño.
3. **Qué permite el plan de la cuenta (comprobado con la API el 17-11-2026):** revisores del environment, rulesets de etiquetas y protección de ramas → no disponibles (403 «Upgrade to GitHub Pro»). Qué sí: la comprobación en el workflow, mover los secretos del keystore al environment `apk-firmado`, y limitar ese environment a etiquetas `v*` (los dos últimos, pasos manuales del dueño, abajo).
4. **Los dos tokens que cruzan repositorios**, ambos de grano fino, de la cuenta `muni-graneros`, con vencimiento: `CATALOGO_DISPARO_TOKEN` acá (solo `dispositivos-graneros`, «Actions: Read and write») y `SEGURIDAD_RELEASES_TOKEN` allá (solo `seguridad-graneros`, «Contents: Read-only»). Qué pasa si falta el de acá: el job falla y dice el comando para lanzarlo a mano.
5. **El canal propio sigue a estable:** qué comprueba `sincronizar-apk-vps.yml`, el mensaje cuando la versión no está en estable, y la emergencia `sin_catalogo=SI` (cuándo usarla, y que queda en el resumen).
6. **La versión mínima:** hay dos (catálogo: «obligatoria»; servidor: 426). El workflow avisa si difieren y no cambia ninguna. Hasta que el dueño decida (ver «Decisiones»), el procedimiento es: subir primero la del catálogo en el panel y después `TERRENO_VERSION_MINIMA`, las dos al mismo valor.
7. **Respaldo del keystore** — el bloque «Respaldo del keystore» de este plan, copiado literal.
8. **Guion de la primera release con este cambio** — el bloque «Guion de la primera release» de este plan, copiado literal.

En `docs/PENDIENTE.md`: reemplazar la tarea «marcar Required reviewers en apk-firmado» por las tres que sí se pueden (mover los secretos al environment, limitar el environment a etiquetas `v*`, comprobar el respaldo del keystore), con su comando.

**Verificación y commit:**

```bash
bash "$S/verificar.sh" apk-en-un-paso 4 'grep -q "^### Publicar el APK en un paso" docs/DESPLIEGUE.md && grep -q "CATALOGO_DISPARO_TOKEN" docs/DESPLIEGUE.md && grep -q "APK_FIRMANTES" docs/DESPLIEGUE.md && grep -q "sin_catalogo=SI" docs/DESPLIEGUE.md && grep -q "Respaldo del keystore" docs/DESPLIEGUE.md && grep -q "Upgrade to GitHub Pro" docs/DESPLIEGUE.md'
bash "$S/verificar.sh" apk-en-un-paso 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ChangelogTest.php'
```

Commit: `docs(apk): documenta la publicación en un paso, la reja sin costo y el respaldo del keystore`.

## Verificación final

Después del commit de la Tarea 4, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" apk-en-un-paso final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" apk-en-un-paso final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" apk-en-un-paso final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" apk-en-un-paso final './vendor/bin/pint --test'
bash "$S/verificar.sh" apk-en-un-paso final 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/apk.yml .github/workflows/sincronizar-apk-vps.yml'
bash "$S/verificar.sh" apk-en-un-paso final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" apk-en-un-paso final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" apk-en-un-paso final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades (un solo proceso agota los 512M de `phpunit.xml`). Este plan no toca JS: no hay Vitest ni `tsc`.
- Si falla un test ajeno, se comprueba en un worktree limpio de `<<BASE>>`; si allá también falla, se anota en `reporte.md` y no se toca.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan.
- En `.superpowers/minimax/apk-en-un-paso/reporte.md`: `git log --oneline -5` y las últimas 30 líneas de `verificacion.txt`.

### Pasos manuales del dueño y del arquitecto (NO son del constructor)

Todos con `GH_TOKEN="$(gh auth token --user muni-graneros)"` delante; nunca `gh auth switch`.

1. **Token de disparo (dueño, una vez).** Cuenta `muni-graneros` → Settings → Developer settings → Fine-grained tokens → «Only select repositories»: `dispositivos-graneros`; permiso «Actions: Read and write»; vencimiento a un año. Cargarlo: `gh secret set CATALOGO_DISPARO_TOKEN -R muni-graneros/seguridad-graneros` (pega el valor cuando lo pida). Comprobar por nombre: `gh api repos/muni-graneros/seguridad-graneros/actions/secrets --jq '.secrets[].name'`.
2. **Mover el keystore al environment (dueño; exige tener el respaldo a mano, ver abajo).** Hoy los cuatro `ANDROID_*` son secretos del repositorio. Recrearlos en el environment y borrar los del repositorio:
   ```bash
   for s in ANDROID_KEYSTORE_BASE64 ANDROID_KEYSTORE_PASSWORD ANDROID_KEY_ALIAS ANDROID_KEY_PASSWORD; do gh secret set "$s" --env apk-firmado -R muni-graneros/seguridad-graneros; done
   gh api repos/muni-graneros/seguridad-graneros/environments/apk-firmado/secrets --jq '.secrets[].name'   # los cuatro
   for s in ANDROID_KEYSTORE_BASE64 ANDROID_KEYSTORE_PASSWORD ANDROID_KEY_ALIAS ANDROID_KEY_PASSWORD; do gh secret delete "$s" -R muni-graneros/seguridad-graneros; done
   ```
   Después, una corrida de `apk.yml` con `variante=prueba` debe seguir pasando (no usa el keystore) y la siguiente release debe firmar. Efecto: solo un job que declare `environment: apk-firmado` ve el keystore.
3. **Limitar el environment a etiquetas `v*` (arquitecto; NO verificado: es una escritura y puede que el plan la rechace).**
   ```bash
   gh api -X PUT repos/muni-graneros/seguridad-graneros/environments/apk-firmado -F 'deployment_branch_policy[protected_branches]=false' -F 'deployment_branch_policy[custom_branch_policies]=true'
   gh api -X POST repos/muni-graneros/seguridad-graneros/environments/apk-firmado/deployment-branch-policies -f name='v*' -f type=tag
   gh api repos/muni-graneros/seguridad-graneros/environments/apk-firmado --jq '.deployment_branch_policy'
   ```
   Si el primer comando responde 422 o 403, el plan no lo permite: se anota y se deja como está (vuelta atrás: el mismo PUT con `-F deployment_branch_policy=null`). OJO: si se aplica, `variante=prueba` lanzada desde una rama dejaría de poder entrar al environment; en ese caso hay que sacar `environment: apk-firmado` de la variante de prueba en otro plan antes de aplicarlo. Por eso NO se aplica sin esa revisión.
4. **(Opcional) Más de una cuenta firmante:** `gh variable set APK_FIRMANTES -R muni-graneros/seguridad-graneros --body 'muni-graneros'`.

**Respaldo del keystore** (sin leer ningún secreto). Si el keystore se pierde no hay más actualizaciones: Android no acepta otra firma sobre la app instalada y habría que reinstalar teléfono por teléfono. Dónde debe estar: (a) en GitHub, como los cuatro secretos `ANDROID_*` (solo sirven para firmar: GitHub no los devuelve); (b) una copia cifrada FUERA de GitHub, en `secretos-graneros` (sops/age, con las llaves de respaldo del runbook) — el archivo `.jks`/`.keystore` en base64, el alias y las dos contraseñas; (c) una copia fuera de línea bajo custodia municipal. Cómo comprobar que existe, sin abrirlo:

```bash
gh api repos/muni-graneros/seguridad-graneros/actions/secrets --jq '.secrets[].name' | grep -c '^ANDROID_'      # 4 (o en el environment, tras el paso 2)
git -C "$HOME/secretos-graneros" ls-files | grep -i -E 'keystore|jks|apk|firma'                                  # debe listar el archivo cifrado (solo nombres)
```

Y cómo comprobar que la copia es la buena, el día que se abra: su huella SHA-256 (`keytool -list -v -keystore <copia> -alias <alias>`, pide la contraseña) tiene que ser la misma `huella_certificado` que el catálogo de Dispositivos tiene para `cl.graneros.seguridad.terreno` y la que imprime `apksigner verify --print-certs` en el paso «Verificar el APK de release» de la última corrida de `apk.yml`. **Estado hoy: no comprobado** (este plan no lee `secretos-graneros`). Si el segundo comando no lista nada, el respaldo fuera de GitHub NO existe y hay que crearlo antes del paso 2 de arriba.

**Guion de la primera release** (sin ensayo, es la primera prueba completa). Con el plan de Dispositivos ya en `main` y desplegado, y los dos tokens cargados:

1. `git tag vX.Y.Z <commit de main con CI verde>` y empujar la etiqueta (lo hace el dueño, como hoy).
2. En la corrida de `apk.yml`: `procedencia` verde con «Procedencia comprobada: …»; `android` y `publicar-release` como siempre; `publicar-en-catalogo` verde con el resumen «pedida su publicación en el canal PILOTO».
3. En Dispositivos: `gh run list -R muni-graneros/dispositivos-graneros --workflow publicar-apk.yml --limit 1` → verde; en el panel, la versión en piloto subida por «Publicación automática».
4. Prueba negativa de la procedencia (una vez): `gh workflow run apk.yml -R muni-graneros/seguridad-graneros --ref <una rama que no sea main> -f variante=release -f version=0.0.1` → `procedencia` falla con «no está en main» y `android` no corre (el keystore no se toca).
5. Antes de promover: `gh workflow run sincronizar-apk-vps.yml -R muni-graneros/seguridad-graneros -f tag=vX.Y.Z -f version_code=<código>` → debe FALLAR en «Confirmar que el catálogo…» con «El catálogo tiene en ESTABLE la versión «…»» y sin tocar nada.
6. Otra persona promueve a estable en el panel. Repetir el comando del punto 5 → verde; `curl -fsS https://seguridad.municipalidadgraneros.cl/api/terreno/version` ofrece la nueva. Si el resumen avisa que la versión mínima difiere, es información, no un fallo.

## Lo que nunca se afloja

- **El keystore no lo ve ningún job nuevo.** `procedencia` no tiene environment ni secretos; `publicar-en-catalogo` no tiene environment y su único secreto solo dispara un workflow de otro repositorio. `android` no corre si `procedencia` falla.
- **Las comprobaciones de la release** (`apksigner verify`, no depurable, versión de la etiqueta, sin la red de CI, SHA-256 antes de adjuntar) quedan como están. No se cambia ningún paso de `android` ni de `publicar-release`.
- **Nada promueve a estable.** `apk.yml` solo PIDE la publicación en piloto; la promoción es de otra persona en el panel de Dispositivos. `sincronizar-apk-vps.yml` no ofrece por el canal propio nada que el catálogo no tenga en estable, salvo la emergencia explícita, que queda escrita.
- **A qué servidor se le pregunta no lo decide la corrida.** El repositorio del catálogo es una constante; la URL del catálogo es una variable del repositorio validada como https de `municipalidadgraneros.cl`. Ninguna entrada se interpola en un guion.
- **Ninguna credencial viaja por argv ni por el log.** El token de disparo va por el entorno de `gh`; toda llamada a `curl` de `sincronizar-apk-vps.yml` sigue llevando `--config -`.
- **La versión mínima no se cambia sola.** El workflow compara y avisa; el 426 sigue subiéndose a propósito, fuera del cambio de turno, y el pánico sigue exento.
- **La vuelta atrás de la sincronización** y el aviso a la flota no se tocan: los pasos nuevos fallan antes de que se toque nada.
- **Los tests no se debilitan.** Los dos archivos nuevos se copian tal cual; de los existentes solo se admite sumar `CATALOGO_DISPARO_TOKEN` a una lista de secretos permitidos, si existe.

## Fuera de alcance

- Todo lo de `dispositivos-graneros` (comando, endpoint, workflow): es el plan `catalogo-publicar`, que va primero.
- Que la promoción a estable dispare sola la sincronización (evento o tarea programada en la isla): queda el clic. Mover la versión mínima a un ajuste del panel con dos personas y conteo de teléfonos; guardar la versión por teléfono (etapa B4).
- Aplicar el mínimo del catálogo a `TERRENO_VERSION_MINIMA` desde el workflow.
- Cambiar `environment: apk-firmado`, crear o mover secretos, variables, tokens o reglas del environment: son los pasos manuales de arriba.
- La app (`resources/app-terreno/`, `android/`), `ActualizadorPlugin`, la consulta al abrir turno y al volver del segundo plano.
- Un MDM, la primera instalación y la instalación con la app cerrada.
- `git push`, etiquetas, PR, merge, despliegue y disparar workflows.

PLAN_LISTO
