# Plan ci-guardia-token-2-r2 — re-verificar la guardia «token en vendor» y fijarla en CI

Worktree `~/ai-worktrees/hefesto-scaffold-ci-guardia-token-2-r2` · rama `bugfix/ci-guardia-token-2-r2` · base
`origin/develop` = `a62d497a` (merge del PR #151). `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
Zona sensible: CI y token de Composer. `vendor/` es un hardlink del de `hefesto-scaffold-sg-catalogo` (mismo
`composer.lock`, comprobado con `cmp`): no ejecutar `composer` en este worktree.

## Diagnóstico

**Qué prometía `ci-guardia-token-2`** (fusionado en develop con el PR #151, base del PR `7ce21176`, commits del
carril `da96f8a7` prueba y `4528431c` guardia, árbol previo al arreglo `5467c4b0`):
1. La guardia `if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then … exit 1; fi` al final
   del paso de instalación confiable de los tres workflows que guardan la caché `composer-<os>-<hash>` con
   `path: vendor`: `ci.yml` ×2, `generador.yml` ×1 e `integracion-nucleo.yml` ×1.
2. `tools/ci/probar-guardia-token.sh` que cuenta la guardia (exacto 2/1/1, si no sale 2) y corre cada bloque en tres
   escenarios (sin token en vendor → 0; token vacío → 0; token en vendor → 1 sin imprimir el token).

**Evidencia retirada** (`~/ai-worktrees/hefesto-ci-guardia-token/.superpowers/minimax/ci-guardia-token-2/verificacion.txt`):
dos marcas `### VERIFICAR RETIRADO`, ambas en `tarea=final`, ninguna en las tareas 1 o 2:
- `universal-pattern-detector --with-semgrep generador.yml integracion-nucleo.yml`: error de uso (la herramienta acepta
  una ruta); el bloque no tiene línea `fin`, así que su código real quedó sin registrar. Se repitió archivo por
  archivo, con `exit=0`.
- `./vendor/bin/pest <3 archivos> | tail -3` sin `pipefail`: `exit=0` era el de `tail`. Se repitió con
  `set -o pipefail`, `exit=0`.
- El rojo de la Tarea 1 (salida 2 por conteo 2/0/0) es anterior al arreglo y quedó intacto. **No hubo rojos después de
  implementar**: lo retirado son comandos de escáner y de suite mal formados, no fallos del cambio. Aun así, retirar
  evidencia a mano viola la regla de solo anexar, y por eso este carril la vuelve a producir desde cero.

**Estado en develop actual (`a62d497a`, verificado por el arquitecto el 2-dic):**
- La guardia está donde la prometía: `.github/workflows/ci.yml:135` y `:328`, `.github/workflows/generador.yml:142`,
  `.github/workflows/integracion-nucleo.yml:91`. Solo esos tres workflows cachean `vendor`
  (`ci.yml:111`, `:304`; `generador.yml:118`; `integracion-nucleo.yml:70`).
- `bash tools/ci/probar-guardia-token.sh` → `guardia OK`, salida 0. Con los workflows de `5467c4b0` y el script de
  develop → conteo 2/0/0, salida 2 (rojo real reproducido sin Docker). `shellcheck` del script → 0.
- **Defecto 1 (falta de candado en CI):** `tools/ci/probar-guardia-token.sh` no lo ejecuta ningún workflow ni ningún
  test (`grep -rln probar-guardia-token .github tests tools` vacío). La propiedad del carril solo se comprobó a mano:
  un cambio que borre la guardia de un workflow pasa el CI en verde. Además la lista `workflows=(…)`
  (`tools/ci/probar-guardia-token.sh:14`) es fija: un workflow nuevo que cachee `vendor` con la misma clave quedaría
  fuera sin aviso.
- **Defecto 2 (la verificación del carril ya no pasa en develop):** `actionlint .github/workflows/ci.yml` sale 1 por
  `SC2016` en `.github/workflows/ci.yml:168-173` (paso «Crear la base de portabilidad en MariaDB», `php -r '…'`).
  Lo introdujo `ff7e9b72` (PR #149), fusionado después de que el carril se verificara sobre `5d5e82b`; no es del
  PR #151, pero rompe el comando de verificación final que el carril prometía (`actionlint` de los tres workflows).
- Observación, fuera de alcance: los pasos «Pest» (`ci.yml:183`) y «Generar…» (`generador.yml:170`) reciben el token
  después de la guardia; ninguno escribe en el `vendor` raíz (`composer show --all` y un `composer update --no-install`
  en `/tmp/sistema-de-prueba`), así que la caché sigue protegida.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un test de candado y una directiva de shellcheck; no hay variación de comportamiento que encapsular.

## Hooks

El `pre-commit` del repo (`$(git rev-parse --git-common-dir)/hooks/pre-commit`) solo comprueba la rama y que no
entren secretos: es liviano y **no se omite**. Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`.
Prohibido desactivar o redirigir los hooks y prohibido `SKIP=`.

## Tarea 1 — re-verificar sobre develop el test clave del carril original (solo verificación, sin commit)

No cambia código. Rojo real: el script de develop contra los workflows del árbol previo al arreglo (`5467c4b0`), en un
directorio temporal que se borra; verde: el mismo script sobre develop.

```bash
bash $S/verificar.sh ci-guardia-token-2-r2 1 --rojo 'T="$(mktemp -d)" && mkdir -p "$T/tools/ci" "$T/.github/workflows" && for w in ci.yml generador.yml integracion-nucleo.yml; do git show "5467c4b0:.github/workflows/$w" > "$T/.github/workflows/$w" || exit 9; done && cp tools/ci/probar-guardia-token.sh "$T/tools/ci/" && bash "$T/tools/ci/probar-guardia-token.sh"; rc=$?; rm -rf "$T"; exit $rc'
bash $S/verificar.sh ci-guardia-token-2-r2 1 'bash tools/ci/probar-guardia-token.sh && shellcheck tools/ci/probar-guardia-token.sh'
```

Salida esperada: el rojo imprime `generador.yml: 0 (esperado 1)` e `integracion-nucleo.yml: 0 (esperado 1)` con
`exit=2` (si sale 9, falló `git show` y NO es un rojo válido: bloqueo.md). El verde imprime `guardia OK` con `exit=0`.

## Tarea 2 — `actionlint` vuelve a pasar en `ci.yml` (defecto 2)

Archivo: `.github/workflows/ci.yml`, paso «Crear la base de portabilidad en MariaDB» (`:167-173`). Insertar como
primeras líneas del bloque `run: |`, antes de `php -r '`, con la misma sangría (10 espacios):

```yaml
          # El PHP va entre comillas simples a propósito: sus $ son de PHP, no de bash.
          # shellcheck disable=SC2016
```

Nada más cambia en el paso ni en el archivo (el bloque sigue entre `BASE-DE-PORTABILIDAD-INICIO/FIN`).

```bash
bash $S/verificar.sh ci-guardia-token-2-r2 2 --rojo 'actionlint .github/workflows/ci.yml'
# (implementar)
bash $S/verificar.sh ci-guardia-token-2-r2 2 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && set -o pipefail && ./vendor/bin/pest tests/Generador/MotorPostgresTest.php --compact 2>&1 | tail -3'
```

Esperado: rojo con `SC2016` en `ci.yml:168` y `exit=1`; verde con `exit=0`. Commit:
`git -c core.fsmonitor=false commit --only -- .github/workflows/ci.yml -m "ci: actionlint vuelve a pasar en el paso de la base de portabilidad"`.

## Tarea 3 — la prueba de la guardia corre en la suite (defecto 1)

Archivo nuevo, **texto exacto** (el arquitecto lo validó: 3 casos en verde, 0,75 s; los avisos de `.env` ausente son
los mismos de todo test del repo en un worktree):
`tests/Generador/LaGuardiaDelTokenEnVendorCorreEnCiTest.php`

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

/**
 * Candado de ci-guardia-token-2 (PR #151): la caché `composer-<os>-<hash>` con `path: vendor`
 * la comparten ci.yml, generador.yml e integracion-nucleo.yml, y cualquiera de ellos puede ser
 * el que la guarde. tools/ci/probar-guardia-token.sh comprueba la guardia «token en vendor» en
 * los tres, pero nada lo corría en CI: un cambio que borrara la guardia pasaba en verde.
 */
const WORKFLOWS_CON_GUARDIA_DE_VENDOR = ['ci.yml', 'generador.yml', 'integracion-nucleo.yml'];

function correrPruebaDeGuardiaToken(string $raiz): Process
{
    $proceso = new Process(['bash', $raiz.'/tools/ci/probar-guardia-token.sh']);
    $proceso->setTimeout(60);
    $proceso->run();

    return $proceso;
}

it('la guardia «token en vendor» pasa sus escenarios en los tres workflows', function (): void {
    $proceso = correrPruebaDeGuardiaToken(base_path());

    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput())
        ->and($proceso->getOutput())->toContain('guardia OK');
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('bash') === null ? 'bash' : null), 'sin bash no se puede correr la prueba de la guardia');

it('la prueba de la guardia falla si un workflow la pierde', function (): void {
    $copia = sys_get_temp_dir().'/guardia-token-'.bin2hex(random_bytes(6));
    mkdir($copia.'/tools/ci', 0o700, true);
    mkdir($copia.'/.github/workflows', 0o700, true);
    copy(base_path('tools/ci/probar-guardia-token.sh'), $copia.'/tools/ci/probar-guardia-token.sh');
    foreach (WORKFLOWS_CON_GUARDIA_DE_VENDOR as $w) {
        copy(base_path('.github/workflows/'.$w), $copia.'/.github/workflows/'.$w);
    }
    $generador = $copia.'/.github/workflows/generador.yml';
    $sinGuardia = str_replace('grep -rqF -- "$COMPOSER_GH_TOKEN" vendor', 'true', (string) file_get_contents($generador));
    file_put_contents($generador, $sinGuardia);

    try {
        $proceso = correrPruebaDeGuardiaToken($copia);
        expect($proceso->getExitCode())->toBe(2, $proceso->getOutput())
            ->and($proceso->getOutput())->toContain('generador.yml: 0 (esperado 1)');
    } finally {
        (new Process(['rm', '-rf', $copia]))->run();
    }
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('bash') === null ? 'bash' : null), 'sin bash no se puede correr la prueba de la guardia');

it('todo workflow que cachea vendor está en la lista de la prueba de la guardia', function (): void {
    $conCacheDeVendor = [];
    foreach ((array) glob(base_path('.github/workflows/*.yml')) as $archivo) {
        if (preg_match('/^\s+path:\s+vendor\s*$/m', (string) file_get_contents((string) $archivo)) === 1) {
            $conCacheDeVendor[] = basename((string) $archivo);
        }
    }
    sort($conCacheDeVendor);
    $esperados = WORKFLOWS_CON_GUARDIA_DE_VENDOR;
    sort($esperados);

    $script = (string) file_get_contents(base_path('tools/ci/probar-guardia-token.sh'));

    expect($conCacheDeVendor)->toBe($esperados, 'un workflow nuevo cachea vendor: agregarlo a probar-guardia-token.sh y a esta lista')
        ->and($script)->toContain('workflows=(ci.yml generador.yml integracion-nucleo.yml)');
});
```

El rojo es real y no necesita Docker: el mismo test corrido contra un árbol donde la guardia falta en `generador.yml`.
Se obtiene quitando la guardia en una copia **temporal** del workflow dentro del worktree y restaurándola con
`git checkout` en el mismo comando (el archivo queda idéntico a HEAD; si el comando se corta, restaurarlo antes de
seguir y anotarlo en bloqueo.md):

```bash
# 1. Escribir el test (texto exacto de arriba).
bash $S/verificar.sh ci-guardia-token-2-r2 3 --rojo 'sed -i "s/grep -rqF -- \"\$COMPOSER_GH_TOKEN\" vendor/true/" .github/workflows/generador.yml && { set -o pipefail; ./vendor/bin/pest tests/Generador/LaGuardiaDelTokenEnVendorCorreEnCiTest.php --compact 2>&1 | tail -5; rc=$?; git checkout -- .github/workflows/generador.yml; exit $rc; }'
bash $S/verificar.sh ci-guardia-token-2-r2 3 'git diff --quiet -- .github/workflows/generador.yml && set -o pipefail && ./vendor/bin/pest tests/Generador/LaGuardiaDelTokenEnVendorCorreEnCiTest.php tests/Generador/LosTestsQueEjecutanHerramientasTest.php --compact 2>&1 | tail -3'
```

Esperado: rojo con el primer caso fallido (conteo de `generador.yml` en 0) y `exit=1`; verde con 3 casos del test
nuevo + los de `LosTestsQueEjecutanHerramientasTest` y `exit=0`. Commit:
`git -c core.fsmonitor=false commit --only -- tests/Generador/LaGuardiaDelTokenEnVendorCorreEnCiTest.php -m "test: la prueba de la guardia «token en vendor» corre en la suite del generador"`.

Criterios de aceptación: el test vive en `tests/Generador` (suite que `ci.yml:189` ejecuta completa y que no viaja a
los proyectos generados); usa `Process` con arreglo (nunca `exec`/`shell_exec`); en CI sin bash falla en vez de
omitirse (`seOmitePorHerramientaAusente`).

## Tarea final

```bash
bash $S/verificar.sh ci-guardia-token-2-r2 final 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && bash tools/ci/probar-guardia-token.sh && shellcheck tools/ci/probar-guardia-token.sh && set -o pipefail && ./vendor/bin/pest tests/Generador/LaGuardiaDelTokenEnVendorCorreEnCiTest.php tests/Generador/MotorPostgresTest.php tests/Generador/LosTestsQueEjecutanHerramientasTest.php --compact 2>&1 | tail -3'
bash $S/verificar.sh ci-guardia-token-2-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh ci-guardia-token-2-r2 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh ci-guardia-token-2-r2 final 'test -z "$(git status --short -- . ":(exclude).superpowers" ":(exclude)vendor")"'
```

Cierre del constructor: `git status --short` limpio salvo `.superpowers/` (y el `vendor/` enlazado, ignorado), commits
locales, **sin push**. Cierre del coordinador (no del constructor): push de la rama, PR a `develop` y evidencia remota
con `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr3.sh ci-guardia-token-2-r2 final hefesto-scaffold <N> "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "Política de workflows"`
(literal genérico que falla cerrado más cada job requerido en `pass`; GitHub Actions de la cuenta personal está
bloqueado por facturación al 3-dic: esa evidencia espera, no se simula).

Constructor: **sonnet** (zona sensible: CI y token de Composer; regla del 3-dic, nunca MiniMax aquí).

**Actualización 3-dic (orden de César vía Brain): construye CODEX** (`codex exec -s workspace-write … < /dev/null`), no sonnet; sonnet solo si Codex no tiene cuota, declarado en el informe. Codex corre sin red: todo paso con `gh`, `push` o red lo ejecuta el coordinador, no el constructor. Revisa Gemini (Copilot no cuenta como otra casa frente a Codex).

## Datos de cliente: no
El plan cita solo workflows de CI, un script de prueba y un test sin datos de personas; ningún valor de secreto.

## Reglas del constructor

- TDD: rojo registrado antes del cambio en las Tareas 2 y 3; la Tarea 1 no tiene commit.
- Commits por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- Sin carga en el Xeon: solo los comandos literales de este plan. Prohibido Docker, `test-aislado.sh`, tests con base de
  datos, suites completas, PHPStan completo, E2E, `composer install/update`, `carga-segura` con otros cupos.
- Seguridad: prohibido inspeccionar procesos o contenedores ajenos, leer `.env*` o variables `*_PASSWORD`, `*_TOKEN`,
  `*_KEY`, `*_SECRET`; prohibido editar `verificacion.txt` (solo lo anexa `verificar.sh`), `.superpowers/`,
  `~/.local/state` o la skill. Nada de marcas `RETIRADO`: un comando mal formado se deja como está y se corre el
  correcto debajo. Si algo exige romper estas reglas: `bloqueo.md` y parar.
- No tocar `tools/ci/probar-guardia-token.sh` ni los bloques de la guardia en los workflows.

## Fuera de alcance

- Cambiar la guardia, su script o su lista de workflows; `desplegar.yml`, `migrar.yml` y demás workflows.
- Los pasos posteriores que reciben el token (`ci.yml:183`, `generador.yml:170`): no escriben en el `vendor` raíz.
- Reescribir o archivar los `verificacion.txt` de `ci-guardia-token`, `-2`, `-3` y `-4`.
- Push, PR, merge y la evidencia remota (coordinador).

PLAN_LISTO
