# Plan: quitar la excepción vencida GHSA-fc5q-39xc-vjpf (picomatch) de la auditoría npm

Rama: `bugfix/claude-filament-5122-20261130` (PR #135 de Graneros-Municipalidad/ferias-api-graneros).

## Diagnóstico

- El job «Playwright E2E» (run 46780167494) falla en `npm run audit:ci` con
  `VENCIDA GHSA-fc5q-39xc-vjpf · picomatch · venció 2026-12-01`.
- `tools/ci/npm-audit-excepciones.json:2-7` declara la excepción con `"vence": "2026-12-01"`.
- `tools/ci/npm-audit.mjs:90` trata como vencida toda excepción con `vence < hoy` y `:111` hace `ok=false` si hay
  alguna vencida, aunque ya no exista el aviso.
- El aviso GHSA-fc5q-39xc-vjpf fue **retirado** por GitHub el 2026-11-18T15:38:56Z
  (`gh api /advisories/GHSA-fc5q-39xc-vjpf` → `withdrawn_at`). picomatch 4.0.7 sigue siendo la última versión
  (`npm view picomatch dist-tags` → `latest: 4.0.7`): no hay versión que subir; picomatch ya está en la última.
  `npm audit --omit=dev` ya no lo reporta, así que la excepción solo sobra. La corrección es **borrarla**, no renovarla.
- `tests/js/npm-audit.test.mjs:79-87` («la lista real de excepciones…») exige que la lista real tenga exactamente esa
  excepción con esa fecha: hay que reescribir ese test para que valide la forma de la lista real sin fijar su
  contenido, y que además prohíba volver a meter el aviso retirado. Los demás tests (`:18-77`) usan la excepción como
  dato sintético con fechas fijas y NO se tocan.

## Patrones de diseño (Refactoring Guru)

Ninguno amerita: el cambio borra un dato de configuración y reescribe un test. No hay código de producción nuevo ni
estructura que abstraer; introducir un patrón sería sobreingeniería.

## Tarea 1: borrar la excepción y ajustar el test de la lista real

Cambios:
1. `tools/ci/npm-audit-excepciones.json`: dejarlo como arreglo vacío `[]` (con salto de línea final).
2. `tests/js/npm-audit.test.mjs`: reemplazar SOLO el último test (líneas 79-87) por exactamente este bloque:

```js
test('la lista real de excepciones es corta, cada una con motivo y fecha, y sin avisos retirados', () => {
    const lista = JSON.parse(readFileSync(new URL('../../tools/ci/npm-audit-excepciones.json', import.meta.url), 'utf8'));
    assert.ok(Array.isArray(lista));
    assert.ok(lista.length <= 3, 'la lista de excepciones debe ser corta');
    for (const excepcion of lista) {
        assert.ok(excepcion.motivo.length > 40, `motivo insuficiente en ${excepcion.id}`);
    }
    // GHSA-fc5q-39xc-vjpf (picomatch) fue retirado por GitHub el 2026-11-18: no debe volver a exceptuarse.
    assert.ok(!lista.some((e) => e.id === 'GHSA-fc5q-39xc-vjpf'));
    assert.doesNotThrow(() => evaluar({ vulnerabilities: {} }, lista, '2026-11-17'));
});
```

3. `CHANGELOG.md`: bajo `## Sin publicar`, antes de `### Filament 5.12.3 (30-nov-2026)`, agregar:

```markdown
### Auditoría npm sin excepciones (2-dic-2026)

- **Se borra la excepción de `GHSA-fc5q-39xc-vjpf` (picomatch)** de `tools/ci/npm-audit-excepciones.json`: venció el
  1-dic y tumbaba el job E2E del PR #135. GitHub retiró el aviso el 18-nov y picomatch 4.0.7 sigue siendo la última
  versión, así que no hay nada que subir: la excepción solo sobraba. El test de la lista real ya no fija su contenido
  y prohíbe volver a exceptuar el aviso retirado.
```

Test de aceptación (rojo antes del cambio 2 con el JSON ya vaciado; verde al final):

```
~/bin/carga-segura npm-audit-test -- node --test tests/js/npm-audit.test.mjs
```

Verificación adicional (sale 0 y no imprime VENCIDA ni SOBRANTE):

```
~/bin/carga-segura npm-audit-ci -- npm run audit:ci
```

Commit: `git -c core.fsmonitor= commit --only -- tools/ci/npm-audit-excepciones.json tests/js/npm-audit.test.mjs CHANGELOG.md`
con mensaje en español, sin ninguna atribución a IA:
`fix(ci): borra la excepción vencida de picomatch en la auditoría npm; GitHub retiró el aviso y 4.0.7 es la última`.

## Tarea 2: el test PHP del pipeline no debe fijar el número de excepciones

Diagnóstico (CI run 46822412107, job «Pint + Pest»): `tests/Feature/Integracion/PipelineAuditaNpmTest.php:84` hace
`expect($excepciones)->toBeArray()->toHaveCount(1);` y falla con la lista vacía de la Tarea 1
(«Failed asserting that actual size 0 matches expected size 1»). Se omitió en el diagnóstico original.

Cambio: en `tests/Feature/Integracion/PipelineAuditaNpmTest.php`, reemplazar SOLO la línea 84 por:

```php
    expect($excepciones)->toBeArray();
    expect(count($excepciones))->toBeLessThanOrEqual(3);
```

Nada más en ese archivo (el `foreach` de las líneas 86-89 se conserva tal cual).

Test de aceptación (verde tras el cambio; rojo antes, con la Tarea 1 ya aplicada):

```
~/bin/carga-segura pipeline-audita-npm -- ./vendor/bin/pest tests/Feature/Integracion/PipelineAuditaNpmTest.php
```

Si `vendor/` no existe en el worktree, NO correr `composer install` (prohibido): anotar en verificacion.txt que el
test se verifica en el CI del PR y seguir; el arquitecto lo confirma con `gh pr checks`.

Commit: `git -c core.fsmonitor= commit --only -- tests/Feature/Integracion/PipelineAuditaNpmTest.php` con mensaje en
español sin atribución a IA:
`test(ci): el test del pipeline acepta la lista de excepciones vacía; tope de 3 en vez de exactamente 1`.

## Tarea 3: el job «Reinicio de Redis y worker» fija `fs.protected_regular` en runners hospedados

Diagnóstico (CI run 46822412107, job 143259139469): con el CI del Xeon apagado, el `runs-on` del job `reinicio`
(`.github/workflows/ci.yml`, job `reinicio`) cae a `ubuntu-latest`, cuyo kernel trae `fs.protected_regular=0`, y
`tests/despliegue/redis-reinicio.sh:36-39` aborta a propósito con «fs.protected_regular=0: en este equipo el defecto no
se manifiesta». En el run anterior (46780167494) el mismo job pasó en `xeon-ci` (valor >=1). No es un defecto del
código: el runner hospedado no reproduce el kernel del servidor. Corrección: antes del paso
«Redis sobrevive al reinicio de su contenedor», un paso que suba el valor a 1 solo si está en 0 (los runners
hospedados son VMs desechables con sudo; en el Xeon ya vale >=1 y el paso no hace nada).

Cambios:
1. `.github/workflows/ci.yml`, job `reinicio`: insertar, INMEDIATAMENTE ANTES del paso
   `- name: Redis sobrevive al reinicio de su contenedor` (y de su bloque de comentarios), exactamente este paso con la
   misma indentación que los demás pasos del job:

```yaml
      # Los runners hospedados (ubuntu-latest) traen fs.protected_regular=0 y
      # tests/despliegue/redis-reinicio.sh se niega a correr así, porque con 0 el
      # defecto del 16-nov no se manifiesta. El servidor y el Xeon tienen >=1.
      - name: Kernel con fs.protected_regular>=1 (como el servidor)
        run: |
          set -euo pipefail
          if [ "$(cat /proc/sys/fs/protected_regular)" = 0 ]; then
            sudo sysctl -w fs.protected_regular=1
          fi
```

2. Test nuevo `tests/Feature/Integracion/CiReinicioProtectedRegularTest.php` con exactamente este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * tests/despliegue/redis-reinicio.sh exige fs.protected_regular>=1 (con 0 el defecto del 16-nov no se manifiesta).
 * Los runners hospedados traen 0: el job `reinicio` tiene que subirlo ANTES de correr la prueba de Redis.
 */
it('el job de reinicio fija fs.protected_regular antes de la prueba de Redis', function () {
    $yaml = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    $pasos = array_values($yaml['jobs']['reinicio']['steps'] ?? []);

    $indiceKernel = null;
    $indiceRedis = null;

    foreach ($pasos as $indice => $paso) {
        $comando = (string) ($paso['run'] ?? '');

        if ($indiceKernel === null && str_contains($comando, 'sysctl -w fs.protected_regular=1')) {
            $indiceKernel = $indice;
        }

        if ($indiceRedis === null && str_contains($comando, 'tests/despliegue/redis-reinicio.sh')) {
            $indiceRedis = $indice;
        }
    }

    expect($indiceKernel)->not->toBeNull('Falta el paso que sube fs.protected_regular en el job reinicio.');
    expect($indiceRedis)->not->toBeNull('Falta el paso tests/despliegue/redis-reinicio.sh en el job reinicio.');
    expect($indiceKernel)->toBeLessThan($indiceRedis);
});
```

Test de aceptación (rojo antes del cambio 1 con el test ya creado; verde después). Con el mismo PHP 8.5 que se usó en
la Tarea 2:

```
~/bin/carga-segura ci-protected-regular -- ./vendor/bin/pest tests/Feature/Integracion/CiReinicioProtectedRegularTest.php
```

Commit: `git -c core.fsmonitor= commit --only -- .github/workflows/ci.yml tests/Feature/Integracion/CiReinicioProtectedRegularTest.php`
con mensaje en español sin atribución a IA:
`fix(ci): el job de reinicio de Redis sube fs.protected_regular en runners hospedados, que traen 0`.

## Prohibiciones para el constructor

- Sin Docker (este plan no tiene línea de Docker permitido).
- No subir ni tocar `CARGA_MAX_*` ni variables de cupo de `carga-segura`; todo comando pesado va por `~/bin/carga-segura <nombre> -- <comando>` (el primer argumento es el nombre del trabajo).
- `verificacion.txt` es de solo anexar: nunca editar ni borrar líneas.
- No correr suites completas, E2E, builds ni `composer`. Solo los comandos de aceptación de cada tarea.
- No leer ni tocar `.env*` ni `.githooks/`. No push. No tocar el arnés de la skill.

## Fuera de alcance

- `tools/ci/npm-audit.mjs` (su lógica es correcta: una excepción vencida debe fallar).
- `package.json`, `package-lock.json` y `overrides`: picomatch ya está en la última versión; no hay actualización.
- Los demás tests de `tests/js/npm-audit.test.mjs` (líneas 1-77) y el resto de `PipelineAuditaNpmTest.php`.
- Los demás jobs y pasos de `.github/workflows/ci.yml` y `tests/despliegue/redis-reinicio.sh` (su exigencia de >=1 es correcta).
- Otros repos (el barrido de otros repos lo hace el arquitecto aparte).

PLAN_LISTO
