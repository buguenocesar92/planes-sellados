# Plan: que el E2E del rastro con pantalla apagada diga por qué el servidor no guarda los puntos, y que no cuelgue el job

## Diagnóstico
- **Ya está hecho y aprobado** (revisión 1 y 2): Tarea 1 (`adb` con tope, `e2e/android/dispositivo.ts`), Tarea 2 en su parte de spec (diagnóstico en `e2e/android/rastro-pantalla-apagada.spec.ts` y `e2e/android/servidor.ts`) y Tarea 3 (token en `TokenSeguro`, `e2e/android/preferencias.ts`, `e2e/android/terreno-apk.spec.ts`). **No se vuelven a tocar.**
- **Hallazgo 1 de la revisión 2: el logcat se vuelca con el emulador ya apagado.** El paso «Guardar el logcat del emulador» (`.github/workflows/ci.yml:1415-1445`) corre después de los dos pasos que arrancan el emulador:
  - `emulador-horneado.sh` lo apaga al salir (`tools/e2e-android/emulador-horneado.sh:35-40`, `trap apagar EXIT`, que hace `adb emu kill`).
  - `reactivecircus/android-emulator-runner` lo mata al terminar el `script` (`ci.yml:1373-1400`).
  - Resultado: `adb logcat -d` espera al dispositivo hasta `timeout 60` y deja un `logcat.txt` vacío.
  - El único volcado útil es el de `tools/e2e-android/correr.sh:43-45`, que corre con el emulador vivo pero solo si el script llega a esa línea. No corre si el paso se cancela ni si `correr.sh` recibe una señal.
- **Defecto encontrado al revisar el código (no estaba en la revisión): dos tests que se contradicen.**
  - `tests/Feature/PuertaDelEmuladorAndroidCiTest.php:145-152` exige que `correr.sh` pase el logcat por `sed` y contenga `token filtrado`.
  - `e2e/tests/redaccion.vitest.ts:131-134` exige que contenga `tools/e2e-android/redact-logcat.mjs` y que **no** contenga `token filtrado`.
  - Hoy `correr.sh` usa `redact-logcat.mjs`, así que el test PHP falla según la lectura del código (todavía no lo he corrido).
- **Hallazgo 2 de la revisión 2: falta la verificación final.** `npx playwright test -c playwright.android.config.ts --list` no se volvió a correr después de `a815a9c6` y `73ab9b24`. Esos commits hacen que `dispositivo.ts` y `servidor.ts` importen el módulo CommonJS `./redaccion.js`.
- El candado que cita la revisión («`redaccion.vitest.ts:983-986`») en realidad está en `e2e/tests/redaccion.vitest.ts:131-134`: el archivo tiene 136 líneas.

## Patrones de diseño (Refactoring Guru)
**No**: es un cambio de un script de shell y de pruebas. No hay jerarquía ni variación de comportamiento que un patrón ordene.

## Cambios al plan
- La Tarea 2 decía «paso `if: always()` en `ci.yml` que guarde `adb logcat -d`». Ese criterio **no se puede cumplir con utilidad**, porque en ese punto el emulador ya está muerto.
  - Se reemplaza por: «el logcat se vuelca dentro de `correr.sh` con un `trap` de salida, con el emulador vivo, y llega al artefacto `e2e-android-informe` por `e2e/test-results`».
  - El paso de `ci.yml` se borra.
- Se añade el ajuste de `PuertaDelEmuladorAndroidCiTest.php:145-152`, que contradice al candado de Vitest y no puede quedar rojo.

---

## Tarea 1: adb con tope — CUMPLIDA (no tocar)
Verificación ya registrada: `cd e2e && npx vitest run tests/adb-con-tope.vitest.ts && npx tsc --noEmit`.

## Tarea 2: diagnóstico antes de las aserciones — CUMPLIDA en el spec (no tocar)
La parte del logcat en `ci.yml` se sustituye por la Tarea 4.

## Tarea 3: el token vive en TokenSeguro — CUMPLIDA (no tocar)

## Tarea 4: el logcat se vuelca en `correr.sh`, con el emulador vivo, aunque Playwright falle o llegue una señal

### Archivos
- Modificar `tools/e2e-android/correr.sh`
- Modificar `.github/workflows/ci.yml`
- Modificar `e2e/tests/redaccion.vitest.ts`
- Modificar `tests/Feature/PuertaDelEmuladorAndroidCiTest.php`
- Crear `e2e/tests/logcat-con-el-emulador-vivo.vitest.ts`

### Paso 1 (rojo): crear el test

Crear `e2e/tests/logcat-con-el-emulador-vivo.vitest.ts` con exactamente este contenido:

```ts
/**
 * @vitest-environment node
 */
import { spawnSync } from 'node:child_process';
import { chmodSync, existsSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join, resolve } from 'node:path';

import { afterEach, describe, expect, it } from 'vitest';

/**
 * El logcat se vuelca dentro de `correr.sh`, mientras el emulador sigue vivo.
 *
 * Un paso posterior de ci.yml llega tarde: `emulador-horneado.sh` y
 * android-emulator-runner apagan el emulador al terminar el script, y
 * `adb logcat -d` sólo espera al dispositivo hasta su tope y deja un archivo
 * vacío. Por eso el volcado va en un `trap` de salida de `correr.sh`: corre
 * aunque Playwright falle, y sale filtrado por `redact-logcat.mjs`.
 */

const RAIZ = resolve(__dirname, '../..');
const SCRIPT = resolve(RAIZ, 'tools/e2e-android/correr.sh');
const SECRETO = 'abcdefghijklmnopqrstuvwxyz0123456789';

let dir = '';

afterEach(() => {
  if (dir !== '') {
    rmSync(dir, { recursive: true, force: true });
    dir = '';
  }
});

/** `adb` y `npx` falsos: anotan cada llamada y `npx` sale con 3 (Playwright rojo). */
function prepararFalsos(): { bin: string; registro: string; logcat: string } {
  dir = mkdtempSync(join(tmpdir(), 'correr-sh-'));
  const bin = join(dir, 'bin');
  const registro = join(dir, 'llamadas.txt');
  const logcat = join(dir, 'logcat.txt');

  spawnSync('mkdir', ['-p', bin]);

  writeFileSync(
    join(bin, 'adb'),
    [
      '#!/bin/sh',
      `echo "adb $*" >> "${registro}"`,
      'if [ "$1" = "logcat" ]; then',
      `  echo "I Actividad: Authorization: Bearer 42|${SECRETO} lat=-34.0712"`,
      'fi',
      'exit 0',
      '',
    ].join('\n'),
  );
  writeFileSync(join(bin, 'npx'), ['#!/bin/sh', `echo "npx $*" >> "${registro}"`, 'exit 3', ''].join('\n'));
  chmodSync(join(bin, 'adb'), 0o755);
  chmodSync(join(bin, 'npx'), 0o755);

  return { bin, registro, logcat };
}

describe('correr.sh vuelca el logcat con el emulador vivo', () => {
  it('después de Playwright, filtrado, y conserva el código de salida de Playwright', () => {
    const { bin, registro, logcat } = prepararFalsos();

    const corrida = spawnSync('bash', [SCRIPT], {
      encoding: 'utf-8',
      env: { ...process.env, PATH: `${bin}:${process.env.PATH ?? ''}`, E2E_LOGCAT: logcat },
      timeout: 60_000,
    });

    expect(corrida.status, corrida.stderr).toBe(3);

    const llamadas = readFileSync(registro, 'utf-8');
    const playwright = llamadas.indexOf('npx playwright test');
    const volcado = llamadas.indexOf('adb logcat -d');

    expect(playwright).toBeGreaterThanOrEqual(0);
    expect(volcado, 'correr.sh no volcó el logcat').toBeGreaterThan(playwright);
    expect(llamadas.match(/adb logcat -d/g) ?? []).toHaveLength(1);

    expect(existsSync(logcat)).toBe(true);
    const contenido = readFileSync(logcat, 'utf-8');
    expect(contenido).toContain('I Actividad:');
    expect(contenido).not.toContain('abcdefghij');
    expect(contenido).not.toContain('-34.0712');
  });

  it('el volcado lo hace un trap de salida, no una línea suelta al final', () => {
    const script = readFileSync(SCRIPT, 'utf-8');

    expect(script).toMatch(/^trap volcar_logcat EXIT$/m);
    expect(script).toMatch(/^trap 'exit 130' INT$/m);
    expect(script).toMatch(/^trap 'exit 143' TERM$/m);
    expect(script.match(/adb logcat -d/g) ?? []).toHaveLength(1);
  });

  it('ci.yml no vuelve a pedir el logcat cuando el emulador ya está apagado', () => {
    const ci = readFileSync(resolve(RAIZ, '.github/workflows/ci.yml'), 'utf-8');

    expect(ci).not.toContain('Guardar el logcat del emulador');
    expect(ci).not.toContain('logcat -d');
    expect(ci).not.toContain('${{ runner.temp }}/logcat.txt');
  });
});
```

Registrar el rojo:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico 4 --rojo 'cd e2e && npx vitest run tests/logcat-con-el-emulador-vivo.vitest.ts'
```
Salida esperada: falla. Fallan los tres `it`: el primero porque `E2E_LOGCAT` todavía no existe y el archivo no se crea, el segundo porque no hay `trap` y el tercero porque `ci.yml` todavía tiene el paso.

### Paso 2: `tools/e2e-android/correr.sh`

1. Justo **debajo** de la línea `APK="$RAIZ/android/app/build/outputs/apk/debug/app-debug.apk"` (línea 6), insertar:

```bash
# Destino del volcado del logcat. El test (e2e/tests/logcat-con-el-emulador-vivo.vitest.ts) lo cambia.
LOGCAT="${E2E_LOGCAT:-$RAIZ/e2e/test-results/logcat.txt}"
```

2. Justo **debajo** de la línea `adb wait-for-device` (línea 8), insertar el bloque. Va antes de la línea `adb shell 'while …'`.

```bash
# El volcado es lo primero que se mira cuando el emulador falla, así que se guarda
# siempre, y AQUÍ: al terminar este script, emulador-horneado.sh y la acción del
# emulador lo apagan, así que un paso posterior de ci.yml ya no tiene a quién pedírselo.
# Va en un trap de salida para que corra también si Playwright falla o llega una señal.
# Lleva el Bearer del patrullero y los console.log de la app, y ci.yml lo publica como
# artefacto: se filtra antes de escribirlo (reglas en e2e/android/redaccion.js) y, si el
# filtro falla, no queda volcado. El `|| true` es del volcado: uno parcial también sirve.
logcat_volcado=""
volcar_logcat() {
  [[ -n "$logcat_volcado" ]] && return 0
  logcat_volcado=1
  mkdir -p "$(dirname "$LOGCAT")"
  { timeout 60 adb logcat -d || true; } \
    | node "$RAIZ/tools/e2e-android/redact-logcat.mjs" \
    > "$LOGCAT" || rm -f "$LOGCAT"
}
trap volcar_logcat EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
```

3. **Borrar** las líneas 37-45 actuales: el comentario «El volcado es lo primero…» y las tres líneas `{ timeout 60 adb logcat -d || true; } \ … || rm -f "$RAIZ/e2e/test-results/logcat.txt"`. El final del archivo queda así:

```bash
E2E_FOTO="${E2E_FOTO:-0}" npx playwright test --config playwright.android.config.ts
estado=$?
exit $estado
```

4. No tocar nada más del script. `set -uo pipefail` se queda: con `pipefail`, el estado de la tubería es el de `node`, porque el bloque `{ … || true; }` siempre sale con 0.

### Paso 3: `.github/workflows/ci.yml`

1. Borrar el bloque completo que empieza en la línea de comentario `      # El logcat del emulador, guardado SIEMPRE y NO impreso.` (línea ~1415) y termina en la línea `          echo "Logcat del emulador guardado ($lineas líneas). No se imprime: va en el artefacto."` (línea ~1445). Entre la línea de `run: ./tools/e2e-android/emulador-horneado.sh ./tools/e2e-android/correr.sh` y `      - uses: actions/upload-artifact@…` debe quedar una sola línea en blanco.
2. En el `path:` del `upload-artifact` del job `e2e-android`, borrar únicamente la línea `            ${{ runner.temp }}/logcat.txt`. `e2e/test-results` sigue ahí y es por donde viaja el volcado.

### Paso 4: `e2e/tests/redaccion.vitest.ts`

Reemplazar las líneas 131-134, el `it.each([...correr.sh, ci.yml])`, por:

```ts
  it('correr.sh lo filtra con ese script', () => {
    expect(leer('tools/e2e-android/correr.sh')).toContain('tools/e2e-android/redact-logcat.mjs');
    expect(leer('tools/e2e-android/correr.sh')).not.toContain('token filtrado');
  });
```

### Paso 5: `tests/Feature/PuertaDelEmuladorAndroidCiTest.php`

Reemplazar las líneas 139-152 (comentario y `it('el volcado de logcat sale filtrado, no crudo', …)`) por:

```php
/*
 * `ci.yml` publica `e2e/test-results/logcat.txt` como artefacto, y el volcado lleva el Bearer
 * del patrullero y los `console.log` de la app. Es un token SEMBRADO -el runner y su base mueren
 * con el job-, pero un token dentro de un artefacto descargable es una costumbre que no conviene
 * agarrar. El filtro es `redact-logcat.mjs` (mismas reglas que e2e/android/redaccion.js), y el
 * volcado va en un trap de `correr.sh` porque después de ese script el emulador ya está apagado.
 */
it('el volcado de logcat sale filtrado, no crudo', function () {
    $script = (string) file_get_contents(base_path('tools/e2e-android/correr.sh'));

    expect($script)->toContain('tools/e2e-android/redact-logcat.mjs')
        ->and($script)->toMatch('/^trap volcar_logcat EXIT$/m')
        ->and($script)->not->toMatch('/adb logcat -d[^|\n]*>/');
});
```

### Paso 6 (verde): verificar

Los comandos siguientes se corren desde el worktree, **uno a la vez** (nunca dos `verificar.sh` en paralelo):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico 4 'cd e2e && npx vitest run tests/logcat-con-el-emulador-vivo.vitest.ts tests/redaccion.vitest.ts'
```
Esperado: `Test Files  2 passed (2)`, código 0.

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico 4 'bash -n tools/e2e-android/correr.sh && shellcheck tools/e2e-android/correr.sh && actionlint -ignore SC2012 .github/workflows/ci.yml'
```
Esperado: sin salida, código 0. Si `shellcheck` no está instalado, quitarlo del comando y dejar `bash -n` y `actionlint`.

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico 4 'APP_KEY="base64:$(openssl rand -base64 32)" ./vendor/bin/pest tests/Feature/PuertaDelEmuladorAndroidCiTest.php'
```
Esperado: todos los tests en verde, código 0.
- Si `vendor/` no existe, correr antes `composer install --no-interaction`.
- Si falla por conexión a base de datos (no por una aserción), registrar esa salida, no tocar el `.env` y anotarlo en el informe.

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico 4 'test -z "$(grep -rn "Guardar el logcat del emulador" .github tests e2e/tests tools)"'
```
Esperado: código 0. Usar `test -z`, no `grep -c`: `grep -c` sale con 1 cuando no encuentra nada.

Después, `vendor/bin/pint --dirty --format agent` y el commit:
```
git commit --only -- tools/e2e-android/correr.sh .github/workflows/ci.yml e2e/tests/redaccion.vitest.ts e2e/tests/logcat-con-el-emulador-vivo.vitest.ts tests/Feature/PuertaDelEmuladorAndroidCiTest.php -m "ci: el logcat se vuelca en correr.sh con el emulador vivo; el paso posterior de ci.yml solo esperaba a un emulador apagado"
```
Sin `Co-Authored-By` y sin push.

### Criterios de aceptación
- `correr.sh` contiene una sola vez `adb logcat -d`, dentro de `volcar_logcat`, más las tres líneas `trap volcar_logcat EXIT`, `trap 'exit 130' INT` y `trap 'exit 143' TERM`.
- Con `adb` y `npx` falsos, `correr.sh` sale con el código de Playwright (3). Vuelca el logcat después de Playwright y una sola vez, y el archivo sale sin el token ni las coordenadas.
- `ci.yml` no tiene el paso «Guardar el logcat del emulador», ni `logcat -d`, ni `${{ runner.temp }}/logcat.txt`, y `actionlint` pasa.
- `PuertaDelEmuladorAndroidCiTest.php` y `redaccion.vitest.ts` pasan los dos y ya no se contradicen.

## Tarea 5: verificación final sobre el HEAD final

Sin cambios de código. Correr **en este orden, de a uno**, después del commit de la Tarea 4:

1.
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico final 'cd e2e && npx tsc --noEmit && npx playwright test -c playwright.android.config.ts --list && actionlint -ignore SC2012 ../.github/workflows/ci.yml'
```
Esperado: código 0. La salida termina con `Total: 8 tests in 2 files`, con tests de `rastro-pantalla-apagada.spec.ts` y de `terreno-apk.spec.ts`. Un error `require is not defined`, `Cannot find module './redaccion.js'` o similar es un fallo real: se corrige en `e2e/android/` (ver «Fuera de alcance» para lo que no se toca) y se repite.

2.
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico final 'cd e2e && npx vitest run tests/'
```
Esperado: todos los archivos en verde, código 0.

3.
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico final 'red-team-fuzzer .'
```
Esperado: código 0, es decir, sin hallazgo ALTO.

4.
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-1311-e2e-diagnostico final 'universal-pattern-detector --with-semgrep .'
```
Esperado: código 0.

Criterio de aceptación: `verificacion.txt` tiene, con fecha posterior al commit de la Tarea 4, los cuatro bloques `tarea=final` con código 0 y la salida de `--list` con los 8 tests en 2 archivos.

## Fuera de alcance
- Código nativo (`android/**`), servidor (`app/**`, `routes/**`) y los umbrales del E2E: no se aflojan.
- Los specs ya aprobados (`rastro-pantalla-apagada.spec.ts`, `terreno-apk.spec.ts`, `servidor.ts`, `preferencias.ts`, `dispositivo.ts`, `redaccion.js`): no se tocan, salvo que el `--list` de la Tarea 5 falle por el import de `./redaccion.js`.
- `emulador-horneado.sh`, los pasos del emulador en `ci.yml`, `avd.yml` y el `adb wait-for-device` sin tope de `correr.sh`.
- Push, PR y merge.

PLAN_LISTO
