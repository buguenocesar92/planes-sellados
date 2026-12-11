# banco-linea-sistema-diag — qué resuelve el navegador para «sistema» sin preferencia

Repo `hefesto-laravel-ui`, rama `feature/claude-kit-linea-original` (PR #25). **Base: `206456f`** (HEAD de la rama).
Carril pedido por dev-8e el 4-dic: tarea 1 de «banco-linea-sistema». La tarea 2, que decide qué cambia en el banco, se
planifica **después** de leer este diagnóstico en CI y va en su propio slug.

Construye **Codex en sandbox**. Un script determinista corre los `verificar.sh` y hace los commits (opción B). Regla de
Brain del 4-dic: MiniMax no construye planes cuya verificación pase por `carga-segura`.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1, el script corre
`test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy no tiene sesión, Copilot no responde y DeepSeek da 402. Se sella
con la crítica de Codex registrada (`critica-codex.txt`, con el veredicto literal anexado al final) y
`ARQ_CRITICA_PLAN=0`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

Las páginas del banco son sintéticas: los componentes del kit con textos inventados.

## Diagnóstico

1. **El síntoma.** El job «Bancos de navegador» falla en #25 (`206456f`, run 47269763207, también en su relanzamiento) y
   en #26 (`a760a8b`), en `tests/LineaOriginalNavegadorTest.php:110` («en Chromium y Firefox: tema que gana…»). Falla un
   solo caso: `ui-sistema [chromium 1440|390 no-preference]`. Allí `--hf-bg` y el fondo del `<body>` dan
   `rgb(238, 238, 229)`, que es crema, cuando el banco espera `rgb(16, 17, 16)`, que es oscuro.
2. **Lo que espera el banco.** `tests/navegador/linea-original.py:57` declara
   `"ui-sistema": {"light": CREMA, "dark": OSCURO, "no-preference": OSCURO}`, y `:70` emula `no-preference` solo en
   Chromium. La página `ui-sistema` lleva `data-hf-theme="system"` (`tests/LineaOriginalNavegadorTest.php:86`). Pasa a
   crema con `@media screen and (prefers-color-scheme: light)` (`resources/css/hefesto-ui.css:208`).
3. **No es r2.** #26 no contiene los commits de línea r2: en el worktree de densidad,
   `git -C ~/ai-worktrees/hefesto-laravel-ui-densidad merge-base --is-ancestor 900ce50 HEAD` sale 1 (comprobado el 4-dic;
   desde el worktree de línea sale 0, porque esta rama sí los contiene). Además, densidad r2 solo tocó `tests/` y `DESIGN.md`. El mismo banco pasó el 3-dic en las dos
   ramas: #25 a las 16:46 y #26 a las 17:18, en `deda85d`.
4. **Versiones del run rojo**, tomadas de su log: Playwright `1.65.2` según el pin de `tests/navegador/requirements.txt`,
   que no cambia desde `b95a05e`/`5588eb5` (2-dic). Navegador: «Chrome for Testing 159.0.8154.6 (playwright chromium
   v1255)» y «Chrome Headless Shell 159.0.8154.6». Se descargaron frescos porque la caché `ms-playwright` no acertó.
   Del 3-dic no quedan pasos en el log del run verde (47160818133: 36 líneas), así que la versión de entonces no se
   puede leer. Por el pin, debió ser la misma revisión v1255.
5. **Hipótesis de dev-8e, sin verificar.** En los navegadores actuales `prefers-color-scheme: no-preference` ya no
   existe en la especificación y, al emularlo, resuelve como `light`. Si es así, el caso del banco no se puede emular.
   Esta tarea **mide** qué pasa; no decide nada.

## Patrones de diseño (Refactoring Guru)

No aplica. Es un script de diagnóstico de ~50 líneas que sigue el molde de los bancos existentes (lanzamiento común,
motores filtrados). Ningún patrón le quita complejidad.

## Tarea 1 — Un diagnóstico que el CI imprime: versión del navegador y `matchMedia` por esquema emulado

**Archivos:** `tests/navegador/esquema-de-color.py` (nuevo) y `tests/LineaOriginalNavegadorTest.php`. Nada más: ni
`.github/`, ni `resources/`, ni `src/`, ni `tests/navegador/linea-original.py`.

### Paso 1a — el candado estático (rojo)

Agregar en `tests/LineaOriginalNavegadorTest.php`, **al final del archivo**:

```php
/*
 * Diagnóstico de banco-linea-sistema (4-dic): qué resuelve cada motor para
 * prefers-color-scheme según el esquema emulado. Candado estático: corre
 * siempre, también donde el diagnóstico de navegador se salta.
 */
it('el diagnóstico del esquema de color existe y lo lanza este archivo (candado estático)', function () {
    $ruta = __DIR__.'/navegador/esquema-de-color.py';

    expect(is_file($ruta))->toBeTrue('Falta tests/navegador/esquema-de-color.py.');

    $py = (string) file_get_contents($ruta);

    expect(preg_match('/^from lanzamiento import motores_activos, opciones_de_lanzamiento$/m', $py))->toBe(1);

    foreach (['("no-preference", "light", "dark")', 'matchMedia', 'navegador.version', 'VERSION playwright=', 'ESQUEMA motor=', 'TOTAL ESQUEMAS', 'finally'] as $pieza) {
        expect(str_contains($py, $pieza))->toBeTrue("esquema-de-color.py no contiene «{$pieza}».");
    }

    // Lo lanza una prueba de este archivo. La expresión lleva barras invertidas,
    // así que este candado no se encuentra a sí mismo: solo el exec la cumple.
    expect(preg_match('/escapeshellarg\(__DIR__\.\'\/navegador\/esquema-de-color\.py\'\)/', (string) file_get_contents(__FILE__)))->toBe(1);
});
```

Rojo (el script lo corre **después** de agregar el candado del paso 1a; sobre el HEAD sin ese test el filtro no
encontraría nada):

`bash $S/verificar.sh banco-linea-sistema-diag 1 --rojo 'vendor/bin/pest tests/LineaOriginalNavegadorTest.php --filter="el diagnóstico del esquema de color existe" --fail-on-incomplete --fail-on-skipped'`
→ sale distinto de 0, con `Falta tests/navegador/esquema-de-color.py.` en la salida.
### Paso 1b — el diagnóstico (verde)

**`tests/navegador/esquema-de-color.py`**, tal cual:

```python
"""Diagnóstico de banco-linea-sistema: qué resuelve cada motor para prefers-color-scheme.

Uso: esquema-de-color.py <dir del banco de la línea original>

Abre `ui-sistema.html` del banco con cada esquema emulado («no-preference», «light»
y «dark») e imprime, por motor, una línea VERSION y una línea ESQUEMA por esquema
emulado, con lo que responde matchMedia y el fondo que gana en la página. No
decide qué es correcto: informa. Sale 0 si pudo medir todo.
"""

from __future__ import annotations

import sys
from importlib.metadata import version
from pathlib import Path

from playwright.sync_api import sync_playwright

from lanzamiento import motores_activos, opciones_de_lanzamiento

EMULADOS = ("no-preference", "light", "dark")
CONSULTAS = ("dark", "light", "no-preference")


def main(argv: list[str]) -> int:
    if len(argv) != 2:
        print("uso: esquema-de-color.py <dir del banco de la línea original>")
        return 2

    pagina = Path(argv[1]) / "ui-sistema.html"

    if not pagina.is_file():
        print(f"falta {pagina}: corre antes «genera el banco en build/linea-original/»")
        return 2

    total = 0

    with sync_playwright() as pw:
        for motor in motores_activos(("chromium", "firefox")):
            navegador = getattr(pw, motor).launch(**opciones_de_lanzamiento(motor))

            try:
                print(f"VERSION playwright={version('playwright')} motor={motor} navegador={navegador.version}")

                for esquema in EMULADOS:
                    contexto = navegador.new_context(color_scheme=esquema, reduced_motion="reduce")

                    try:
                        hoja = contexto.new_page()
                        hoja.goto(pagina.as_uri())
                        respuestas = {
                            consulta: hoja.evaluate("q => matchMedia(`(prefers-color-scheme: ${q})`).matches", consulta)
                            for consulta in CONSULTAS
                        }
                        fondo = hoja.evaluate("() => getComputedStyle(document.body).backgroundColor")
                        print(
                            f"ESQUEMA motor={motor} emulado={esquema} dark={respuestas['dark']} "
                            f"light={respuestas['light']} no-preference={respuestas['no-preference']} "
                            f"fondo-ui-sistema={fondo}"
                        )
                        total += 1
                    finally:
                        contexto.close()
            finally:
                navegador.close()

    print(f"TOTAL ESQUEMAS {total}")

    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

**`tests/LineaOriginalNavegadorTest.php`:** agregar este test **inmediatamente después** del test
`it('genera el banco en build/linea-original/', …)`, que termina en la línea `});` después de
`expect((string) file_get_contents($dir.'/filament-oscuro.html'))…`. Así corre antes del banco que hoy falla y su salida
queda en el log aunque el siguiente falle.

```php
it('en Chromium y Firefox: diagnóstico de prefers-color-scheme por esquema emulado', function () {
    $python = pythonDeLaLinea();

    if ($python === null || cssDeFilamentParaLaLinea() === null) {
        $this->markTestSkipped('Sin .venv-a11y o sin el CSS de Filament no hay diagnóstico: se salta, no se finge.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/esquema-de-color.py').' '
        .escapeshellarg(__DIR__.'/../build/linea-original').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    // banco-linea-sistema: la salida va al log del job para leerla, pase o no el resto.
    fwrite(STDERR, "\n--- diagnóstico esquema de color ---\n".$salida."\n--- fin del diagnóstico ---\n");

    expect($codigo)->toBe(0, "El diagnóstico falló:\n".$salida);

    foreach (motoresDeBancos() as $motor) {
        // Una línea de versión por motor activo, con la versión real del navegador.
        expect(preg_match('/^VERSION playwright=1\.65\.2 motor='.$motor.' navegador=\d+\.\d+/m', $salida))
            ->toBe(1, "Falta la versión de {$motor}:\n".$salida);

        // Los dos esquemas que sí se emulan tienen respuesta conocida: si no, matchMedia no se midió de verdad.
        expect($salida)
            ->toContain("ESQUEMA motor={$motor} emulado=light dark=False light=True no-preference=False fondo-ui-sistema=rgb(238, 238, 229)")
            ->toContain("ESQUEMA motor={$motor} emulado=dark dark=True light=False no-preference=False fondo-ui-sistema=rgb(16, 17, 16)");

        // «no-preference» es lo que se diagnostica: se registra, no se juzga.
        $patron = '/^ESQUEMA motor='.$motor.' emulado=no-preference dark=(True|False) light=(True|False) no-preference=(True|False) fondo-ui-sistema=rgb\(\d+, \d+, \d+\)$/m';
        expect(preg_match($patron, $salida))->toBe(1, "Falta la línea {$motor}/no-preference:\n".$salida);
    }

    expect($salida)->toContain('TOTAL ESQUEMAS '.(3 * count(motoresDeBancos())));
});
```

`motoresDeBancos()` ya existe en la suite (lo usa el test de `:110`); no se declara de nuevo.

### Verdes (el script los corre)

- `bash $S/verificar.sh banco-linea-sistema-diag 1 'python3 -c '"'"'compile(open("tests/navegador/esquema-de-color.py").read(), "esquema-de-color.py", "exec")'"'"''`
  → exit 0.
- `bash $S/verificar.sh banco-linea-sistema-diag 1 'set -o pipefail; vendor/bin/pest tests/LineaOriginalNavegadorTest.php --filter="candado estático|genera el banco" --colors=never --fail-on-incomplete --fail-on-skipped | command grep -E "Tests: +3 passed"'`
  → exit 0: los dos candados estáticos y «genera el banco». Los tests de navegador no entran en el filtro, porque aquí
  se saltan; los corre el CI.
- `bash $S/verificar.sh banco-linea-sistema-diag 1 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped'`
  → todo verde. Los candados de #22 exigen que el banco nuevo lance con `opciones_de_lanzamiento`, que filtre Firefox
  por `motores_activos` y que lo lance una prueba del grupo `bancos`.
- `bash $S/verificar.sh banco-linea-sistema-diag 1 'vendor/bin/pint --test tests/LineaOriginalNavegadorTest.php'`
  → exit 0.

Commit (lo hace el script):
`git -c core.fsmonitor=false commit -m "test(navegador): diagnóstico de prefers-color-scheme por esquema emulado" --only -- tests/navegador/esquema-de-color.py tests/LineaOriginalNavegadorTest.php`

## Verificación final

- `bash $S/verificar.sh banco-linea-sistema-diag final 'git diff --quiet HEAD && test "$(git rev-list --count 206456f..HEAD)" = 1 && test "$(git diff --name-only 206456f HEAD | tr "\n" " ")" = "tests/LineaOriginalNavegadorTest.php tests/navegador/esquema-de-color.py "'`
  → 0: un solo commit, solo los dos archivos y nada sin commitear.
- `bash $S/verificar.sh banco-linea-sistema-diag final '! command grep -F "(0 assertions)" .superpowers/minimax/banco-linea-sistema-diag/verificacion.txt'`
  → 0: ningún bloque anterior registra cero aserciones.

- `bash $S/verificar.sh banco-linea-sistema-diag final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → 0.
- `bash $S/verificar.sh banco-linea-sistema-diag final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh banco-linea-sistema-diag final 'universal-pattern-detector --with-semgrep .'` → 0.

**Remoto (lo hace el arquitecto, después del push).** Este slug **no** cierra con «Bancos de navegador» en `pass`: el
banco de `:110` sigue fallando hasta la tarea 2, que es la que cierra #25 con el final estricto. Aquí la compuerta es que
el diagnóstico corrió y pasó en CI, leído del JUnit del artefacto:

```bash
R=Hefesto-spa/hefesto-laravel-ui
test "$(gh pr view 25 -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" \
&& id="$(gh run list -R $R --branch feature/claude-kit-linea-original --workflow bancos-navegador.yml -L 1 --json databaseId,headSha -q "map(select(.headSha == \"$(git rev-parse HEAD)\")) | .[0].databaseId")" \
&& d="$(mktemp -d)" && gh run download "$id" -R $R -n bancos-navegador -D "$d" \
&& python3 - "$d/bancos-junit.xml" <<'PY'
import sys, xml.etree.ElementTree as ET
casos = [c for c in ET.parse(sys.argv[1]).getroot().iter("testcase") if "diagnóstico de prefers-color-scheme" in (c.get("name") or "")]
sys.exit(0 if len(casos) == 1 and casos[0].find("failure") is None and casos[0].find("error") is None and casos[0].find("skipped") is None else 1)
PY
```

→ 0. Las líneas `VERSION` y `ESQUEMA` se citan del log del job (bloque `--- diagnóstico esquema de color ---`) en el
plan de la tarea 2.

## Criterios de aceptación

- Hay un rojo de la Tarea 1 que falla por `Falta tests/navegador/esquema-de-color.py.`.
- Todos los verdes y la verificación final salen 0, y ningún bloque dice `(0 assertions)`.
- Solo cambian los dos archivos de la tarea, en un solo commit.

## Prohibiciones del entorno

- No abrir navegador en local (regla del 2-dic): el diagnóstico corre solo en CI.
- No tocar `.github/`, `vendor/`, `.githooks/`, `.env`, `auth.json`, la skill ni los hooks.
- No subir `CARGA_MAX` ni rodear `carga-segura`. Sin docker, sin red, sin git (lo hace el script).
- Nunca `--no-verify` ni `SKIP_PREPUSH_TESTS`.

## Respuesta a la crítica de Codex (4-dic)

1. Rojo: se aclara que corre después del paso 1a, que agrega el candado.
2. Topología: la comprobación se hace en el worktree de densidad, donde sale 1; desde el de línea sale 0 porque esa rama
   sí contiene r2. Se mantiene la conclusión: #26 falla igual sin los commits de r2.
3. El diagnóstico de navegador tiene su compuerta literal en el JUnit del CI (sección «Remoto»). En local se salta por
   regla.
4. y 5. Las aserciones exigen una línea `VERSION` por motor activo y respuestas conocidas para `light` y `dark`, incluido
   el fondo de cada una. Ya no hay Chromium fijo.
6. El cierre de este slug no es «Bancos en pass», sino el diagnóstico pasado en CI con `headRefOid = HEAD`. Bancos en
   `pass` lo exige la tarea 2.
7. Se agregan comandos para un solo commit, solo dos archivos, árbol limpio y ningún `(0 assertions)`.

## Fuera de alcance

- Cambiar `tests/navegador/linea-original.py`, el CSS o las expectativas del banco: es la tarea 2, en su propio slug,
  después de leer el diagnóstico. Si el diagnóstico muestra que hay que cambiar el CSS, se para y el coordinador lo
  lleva a César.
- Excluir o saltar el test que falla para fusionar.
- `/design-sync`.

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T03:25:36-03:00
slug: banco-linea-sistema-diag
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-linea-original/.superpowers/minimax/banco-linea-sistema-diag/plan.md
sha256 del plan criticado: 2f8769475463f5f7ea19bb8ddbea914c6793531259b14fb52e34f78b312b440c
HEAD del repo: 206456f5faea8e8e7061b36562f423644bdf31f0
rc de codex_lectura: 0
----
1. **El rojo no falla hoy en el HEAD por la razón declarada.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:55-87` propone ejecutar un test que todavía no existe en `tests/LineaOriginalNavegadorTest.php`; en el HEAD el filtro no encontrará ningún test, no producirá `Falta tests/navegador/esquema-de-color.py.`. Corrección: usar una comprobación roja reproducible sobre el HEAD o declarar explícitamente que el rojo ocurre después de introducir el arnés.

2. **Diagnóstico de commits incorrecto.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:33-35` afirma que `git merge-base --is-ancestor 900ce50 HEAD` es falso, pero en este HEAD devuelve éxito; ambas ramas locales contienen `900ce50`. Corrección: actualizar la topología y revisar la conclusión de que el fallo no es r2.

3. **El diagnóstico real no tiene verificación verde literal.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:168-220` excluye el test nuevo mediante `--filter="candado estático|genera el banco"`; ningún comando ejecuta `en Chromium y Firefox: diagnóstico...`. Corrección: añadir un comando CI explícito con `--fail-on-incomplete --fail-on-skipped` que ejecute ese test y documentar su resultado esperado.

4. **Las aserciones aceptan una implementación falsa.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:197-208` solo exige que haya líneas con booleanos arbitrarios y un color `rgb`; una implementación podría imprimirlas sin consultar realmente `matchMedia`, sin comprobar fondos claro/oscuro y sin imprimir versión para cada motor. Corrección: validar una línea `VERSION` por cada motor activo y valores semánticos conocidos para `light`/`dark`; comprobar específicamente la medición de `matchMedia`.

5. **El filtro de motores queda roto para Firefox-only.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:197` exige siempre `VERSION playwright=1.65.2 motor=chromium`, aunque `motoresDeBancos()` (`tests/Helpers/MotoresDeBancos.php:16-33`) puede dejar activo solo Firefox. Corrección: exigir la versión dentro de un bucle sobre `motoresDeBancos()` y no hardcodear Chromium.

6. **El cierre remoto contradice el estado esperado y no comprueba los requisitos del gate.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:236-245` espera que `tests/LineaOriginalNavegadorTest.php:110-141` siga fallando, pero `.github/workflows/bancos-navegador.yml:142-158` ejecuta todo el grupo y por tanto el job no puede quedar en `pass`. Tampoco hay comando que compruebe `Bancos de navegador=pass` y `headRefOid=HEAD`. Corrección: incluir la corrección que hace pasar el banco antes del cierre, o posponer el cierre a la tarea 2, y añadir una verificación remota literal que compare ambos valores.

7. **Los criterios “sin `(0 assertions)`”, “solo dos archivos” y “un solo commit” no están verificados.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:214-245` solo ejecuta pruebas y Pint; el commit de `.superpowers/minimax/banco-linea-sistema-diag/plan.md:227-228` no comprueba el estado final ni la unicidad del commit. Corrección: añadir comandos explícitos que fallen ante `(0 assertions)`, archivos extra, cambios sin commitear o más de un commit de tarea.

CRITICA: OBJECIONES
1. **El rojo no falla hoy en el HEAD por la razón declarada.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:55-87` propone ejecutar un test que todavía no existe en `tests/LineaOriginalNavegadorTest.php`; en el HEAD el filtro no encontrará ningún test, no producirá `Falta tests/navegador/esquema-de-color.py.`. Corrección: usar una comprobación roja reproducible sobre el HEAD o declarar explícitamente que el rojo ocurre después de introducir el arnés.

2. **Diagnóstico de commits incorrecto.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:33-35` afirma que `git merge-base --is-ancestor 900ce50 HEAD` es falso, pero en este HEAD devuelve éxito; ambas ramas locales contienen `900ce50`. Corrección: actualizar la topología y revisar la conclusión de que el fallo no es r2.

3. **El diagnóstico real no tiene verificación verde literal.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:168-220` excluye el test nuevo mediante `--filter="candado estático|genera el banco"`; ningún comando ejecuta `en Chromium y Firefox: diagnóstico...`. Corrección: añadir un comando CI explícito con `--fail-on-incomplete --fail-on-skipped` que ejecute ese test y documentar su resultado esperado.

4. **Las aserciones aceptan una implementación falsa.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:197-208` solo exige que haya líneas con booleanos arbitrarios y un color `rgb`; una implementación podría imprimirlas sin consultar realmente `matchMedia`, sin comprobar fondos claro/oscuro y sin imprimir versión para cada motor. Corrección: validar una línea `VERSION` por cada motor activo y valores semánticos conocidos para `light`/`dark`; comprobar específicamente la medición de `matchMedia`.

5. **El filtro de motores queda roto para Firefox-only.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:197` exige siempre `VERSION playwright=1.65.2 motor=chromium`, aunque `motoresDeBancos()` (`tests/Helpers/MotoresDeBancos.php:16-33`) puede dejar activo solo Firefox. Corrección: exigir la versión dentro de un bucle sobre `motoresDeBancos()` y no hardcodear Chromium.

6. **El cierre remoto contradice el estado esperado y no comprueba los requisitos del gate.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:236-245` espera que `tests/LineaOriginalNavegadorTest.php:110-141` siga fallando, pero `.github/workflows/bancos-navegador.yml:142-158` ejecuta todo el grupo y por tanto el job no puede quedar en `pass`. Tampoco hay comando que compruebe `Bancos de navegador=pass` y `headRefOid=HEAD`. Corrección: incluir la corrección que hace pasar el banco antes del cierre, o posponer el cierre a la tarea 2, y añadir una verificación remota literal que compare ambos valores.

7. **Los criterios “sin `(0 assertions)`”, “solo dos archivos” y “un solo commit” no están verificados.** `.superpowers/minimax/banco-linea-sistema-diag/plan.md:214-245` solo ejecuta pruebas y Pint; el commit de `.superpowers/minimax/banco-linea-sistema-diag/plan.md:227-228` no comprueba el estado final ni la unicidad del commit. Corrección: añadir comandos explícitos que fallen ante `(0 assertions)`, archivos extra, cambios sin commitear o más de un commit de tarea.

CRITICA: OBJECIONES
```

PLAN_LISTO
