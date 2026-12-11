# banco-linea-sistema — el banco deja de probar «no-preference» en ui-sistema

Repo `hefesto-laravel-ui`, rama `feature/claude-kit-linea-original` (PR #25). **Base: `4a9bf5b`** (HEAD, con el
diagnóstico de la tarea 1). Tarea 2 del carril pedido por dev-8e el 4-dic. Construye **Codex en sandbox**, o sonnet si
Codex sigue sin cuota a las 05:50, y se declara. Un script determinista corre los `verificar.sh` y hace los commits
(opción B). Regla de Brain del 4-dic: MiniMax no construye planes cuya verificación pase por `carga-segura`.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Antes de la Tarea 1, el script corre
`test -x "$S/verificar.sh"`. Si falla, escribe `bloqueo.md` y PARA.

**Sellado con la excepción de Brain del 4-dic:** agy sin sesión, Copilot sin respuesta y DeepSeek con 402. Lleva la
crítica de Codex registrada, con el veredicto anexado, y `ARQ_CRITICA_PLAN=0`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

El banco es sintético: componentes del kit con textos inventados.

## Diagnóstico

1. **Lo que midió el CI** (slug `banco-linea-sistema-diag`, commit `4a9bf5b`, run 47281812791, bloque
   `--- diagnóstico esquema de color ---` del log):

   ```
   VERSION playwright=1.65.2 motor=chromium navegador=159.0.8154.6
   ESQUEMA motor=chromium emulado=no-preference dark=False light=True no-preference=False fondo-ui-sistema=rgb(238, 238, 229)
   ESQUEMA motor=chromium emulado=light dark=False light=True no-preference=False fondo-ui-sistema=rgb(238, 238, 229)
   ESQUEMA motor=chromium emulado=dark dark=True light=False no-preference=False fondo-ui-sistema=rgb(16, 17, 16)
   ```

   Con `no-preference` emulado, Chromium 159 responde `prefers-color-scheme: light` y nunca `no-preference`. La
   especificación ya no tiene el valor `no-preference`, así que ese esquema no se distingue de `light`. Lo comprobó la
   compuerta remota del diagnóstico: `headRefOid = HEAD` y el caso del JUnit sin fallo ni salto.
2. **El CSS no está mal.** `resources/css/hefesto-ui.css:208` (`@media screen and (prefers-color-scheme: light)`) hace
   lo que dice: con el sistema en claro, «Sistema» es crema. Lo que ya no se puede emular es «sistema sin preferencia».
   Por eso esta tarea **no toca el CSS** (decisión de dev-8e). Si un sistema sin preferencia debe verse oscuro o claro es
   una decisión de diseño de César y queda fuera de alcance.
3. **Lo que falla.** `tests/navegador/linea-original.py:57` espera `OSCURO` en `"ui-sistema"` con `"no-preference"`, y
   `:425` recorre `ESQUEMAS["chromium"] = ("no-preference", "dark", "light")` en todas las páginas. Las otras páginas
   esperan el mismo color con `no-preference` que con `light` o con `dark`, según el caso, y siguen pasando.
   `ui-sistema` es la única cuyo resultado cambia según la preferencia del sistema.
4. **Sin explicar:** por qué el banco pasó el 3-dic con el mismo pin. Del run verde ya no queda el log de pasos. Se
   declara; no cambia la corrección.

## Patrones de diseño (Refactoring Guru)

No aplica: se cambia una expectativa en un diccionario y se agrega un `continue` a un bucle.

## Tarea 1 — ui-sistema se mide en claro y en oscuro explícitos, no con «no-preference»

**Archivos:** `tests/navegador/linea-original.py` y `tests/LineaOriginalNavegadorTest.php`. Nada más.

### Paso 1a — candado estático (rojo)

Agregar al final de `tests/LineaOriginalNavegadorTest.php`:

```php
/*
 * banco-linea-sistema (4-dic): Chromium 159 no distingue «no-preference» de
 * «light» (diagnóstico en CI, run 47281812791). ui-sistema se mide solo en
 * «light» y «dark»; las otras ocho páginas siguen con sus tres esquemas.
 */
it('ui-sistema no espera nada con no-preference, las demás conservan sus tres esquemas y el salto está dentro del bucle (candado estático)', function () {
    $py = (string) file_get_contents(__DIR__.'/navegador/linea-original.py');

    expect(preg_match('/^ESPERADO = \{\n(.*?)^\}$/ms', $py, $bloque))->toBe(1, 'No encuentro el bloque ESPERADO.');

    $claves = [];
    foreach (explode("\n", trim($bloque[1], "\n")) as $linea) {
        expect(preg_match('/^    "([a-z-]+)": \{(.+)\},$/', $linea, $m))->toBe(1, "Línea de ESPERADO con otra forma: {$linea}");
        preg_match_all('/"(light|dark|no-preference)": /', $m[2], $k);
        $claves[$m[1]] = $k[1];
    }

    $tres = ['light', 'dark', 'no-preference'];
    expect($claves)->toBe([
        'ui-raiz' => $tres,
        'ui-oscuro-explicito' => $tres,
        'ui-sistema' => ['light', 'dark'],
        'ui-sistema-con-oscuro' => $tres,
        'ui-claro-explicito' => $tres,
        'ui-claro-clase' => $tres,
        'ui-anidado' => $tres,
        'filament-claro' => $tres,
        'filament-oscuro' => $tres,
    ], 'ui-sistema todavía espera algo con no-preference, o otra página perdió un esquema.');

    // El salto va como primera línea del bucle de esquemas, no en otro lado.
    expect(preg_match('/^( +)for esquema in ESQUEMAS\[motor\]:\n\1    if esquema not in ESPERADO\[nombre\]:\n\1        continue\n\1    recorrer\(/m', $py))
        ->toBe(1, 'El salto no está como primera línea del bucle de esquemas.');

    // El banco imprime cuántos recorridos hizo cada motor.
    expect($py)->toContain('print(f"RECORRIDOS {motor} {recorridos}")');

    expect(preg_match('/^ESQUEMAS = \{"chromium": \("no-preference", "dark", "light"\), "firefox": \("dark", "light"\)\}$/m', $py))->toBe(1);
});
```

Rojo, después del paso 1a (el test ya está escrito, así que el filtro lo encuentra):

`bash $S/verificar.sh banco-linea-sistema 1 --rojo 'vendor/bin/pest tests/LineaOriginalNavegadorTest.php --filter="ui-sistema no espera nada con no-preference" --fail-on-incomplete --fail-on-skipped'`
→ sale distinto de 0, con `1 failed` y `ui-sistema todavía espera algo con no-preference` en la salida.

### Paso 1b — el banco

En `tests/navegador/linea-original.py`:

1. La línea `    "ui-sistema": {"light": CREMA, "dark": OSCURO, "no-preference": OSCURO},` pasa a ser
   `    "ui-sistema": {"light": CREMA, "dark": OSCURO},`.
2. En `main`, el bloque de cada motor queda así (son nuevas `recorridos = 0`, el `if`/`continue`,
   `recorridos += 1` y el `print`; lo demás no cambia):

   ```python
                   try:
                       paginas = PAGINAS_FIREFOX if motor == "firefox" else PAGINAS
                       recorridos = 0
                       for nombre in paginas:
                           for ancho in ANCHOS:
                               for esquema in ESQUEMAS[motor]:
                                   if esquema not in ESPERADO[nombre]:
                                       continue
                                   recorrer(navegador, motor, base, nombre, ancho, esquema, capturas if motor == "chromium" else None, reg)
                                   recorridos += 1
                       print(f"RECORRIDOS {motor} {recorridos}")
                       if motor == "chromium":
   ```

   Valores esperados:
   - Chromium: 9 páginas × 2 anchos × 3 esquemas, menos 2 (ui-sistema sin no-preference en los dos anchos) = **52**.
   - Firefox: 6 páginas × 2 anchos × 2 esquemas = **24**.

3. Justo encima de `ESPERADO = {`, después del comentario `# Fondo esperado de cada página…`, agregar:

   ```python
   # ui-sistema no espera nada con «no-preference»: Chromium 159 emula ese esquema
   # como «light» (prefers-color-scheme: light verdadero, no-preference falso;
   # diagnóstico banco-linea-sistema, 4-dic), así que «sistema sin preferencia» no
   # se puede medir. Que un sistema sin preferencia se vea oscuro o claro lo decide diseño.
   ```

4. En el docstring, la línea `    «Sistema» (\`data-hf-theme="system"\`) es crema solo con el SO en claro; el` queda igual, y
   la siguiente, `    activador explícito manda sobre el SO; el anidado respeta cada sección;`, pasa a ser
   `    activador explícito manda sobre el SO (sin preferencia no se emula: ver ESPERADO); el anidado respeta cada sección;`.

5. En `tests/LineaOriginalNavegadorTest.php`, en el test del banco real
   (`it('en Chromium y Firefox: tema que gana…')`), justo después de la aserción `toBeGreaterThanOrEqual(60 * …)`, agregar:

   ```php
       // Cantidad EXACTA de recorridos por motor: si se salta un esquema o una
       // página de más, el número cambia (banco-linea-sistema, 4-dic).
       foreach (['chromium' => 52, 'firefox' => 24] as $motor => $esperados) {
           if (in_array($motor, motoresDeBancos(), true)) {
               expect($salida)->toContain("RECORRIDOS {$motor} {$esperados}");
           }
       }
   ```

No se toca nada más: ni la lista de capturas (`ui-raiz-1440-no-preference` es de `ui-raiz`, que sigue midiendo
`no-preference`) ni el diagnóstico `esquema-de-color.py`.

### Verdes

- `bash $S/verificar.sh banco-linea-sistema 1 'python3 -c '"'"'compile(open("tests/navegador/linea-original.py").read(), "linea-original.py", "exec")'"'"''` → 0.
- `bash $S/verificar.sh banco-linea-sistema 1 'set -o pipefail; vendor/bin/pest tests/LineaOriginalNavegadorTest.php --filter="candado estático|genera el banco" --colors=never --fail-on-incomplete --fail-on-skipped | command grep -E "Tests: +4 passed"'`
  → 0: los tres candados estáticos y «genera el banco». Este verde no ejecuta el banco de navegador; eso lo cubre el
  final remoto.
- `bash $S/verificar.sh banco-linea-sistema 1 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped'` → todo verde.
- `bash $S/verificar.sh banco-linea-sistema 1 'vendor/bin/pint --test tests/LineaOriginalNavegadorTest.php'` → 0.

Commit (lo hace el script):
`git -c core.fsmonitor=false commit -m "test(navegador): ui-sistema se mide en claro y oscuro; Chromium 159 emula no-preference como light" --only -- tests/navegador/linea-original.py tests/LineaOriginalNavegadorTest.php`

## Verificación final

- `bash $S/verificar.sh banco-linea-sistema final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → 0.
- `bash $S/verificar.sh banco-linea-sistema final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh banco-linea-sistema final 'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh banco-linea-sistema final 'git diff --quiet HEAD && test "$(git rev-list --count 4a9bf5b..HEAD)" = 1 && test "$(git diff --name-only 4a9bf5b HEAD | tr "\n" " ")" = "tests/LineaOriginalNavegadorTest.php tests/navegador/linea-original.py "'`
  → 0: un solo commit, solo los dos archivos.
- `bash $S/verificar.sh banco-linea-sistema final 'python3 -c "import re,sys; t=open(\".superpowers/minimax/banco-linea-sistema/verificacion.txt\").read(); sys.exit(1 if re.search(r\"^\\s*Tests:.*\\(0 assertions\\)\", t, re.M) else 0)"'`
  → 0: ninguna línea de resultado de Pest con cero aserciones. El patrón exige `Tests:` al principio de la línea, así
  que no coincide con el encabezado de este mismo comando (el defecto del slug de diagnóstico).

**Final remoto, como parte ejecutable de la aceptación.** El banco real solo corre en CI: la regla del 2-dic prohíbe
abrir navegador en local. Después del push, y cuando terminen los checks, el arquitecto corre
`bash $S/verificar.sh banco-linea-sistema final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/final-remoto.sh 25 feature/claude-kit-linea-original "RECORRIDOS chromium 52"'`
y espera 0, antes de `revisar`. El script `final-remoto.sh <pr> <rama> <texto-en-log>` sale 0 solo si se cumplen las
cinco condiciones:
- `headRefOid` es igual a `git rev-parse HEAD`;
- `isCrossRepository` es `false`;
- «Bancos de navegador» aparece exactamente una vez y en `pass`;
- «Pint + PHPStan + Pest» está en `pass`;
- el log del run de `bancos-navegador.yml` con `headSha = HEAD` contiene el texto.

Además, el arquitecto revisa a mano las capturas del artefacto y cita del log las versiones de filament y laravel.

## Objeciones de la crítica de Codex (4-dic 05:59) y cómo quedan

1. **El rojo no encontraba el test.** El test se escribe en el paso 1a y el rojo corre después, así que el filtro lo
   encuentra. Además, ahora el rojo exige `1 failed`.
2. **El candado era débil.** Ahora:
   - compara las claves exactas de las 9 páginas;
   - exige que el salto sea la primera línea del bucle;
   - el banco imprime la cantidad de recorridos por motor, y el test exige la cantidad **exacta** (52 y 24).
3. y 4. **No había verificación funcional ni cierre remoto ejecutable.** Ahora `final-remoto.sh` es parte de la
   verificación final.
5. **`--fail-on-incomplete` en el workflow: excepción declarada por nombre.** Lo agrega el carril
   `workflow-token-sha` (rama `bugfix/claude-workflow-token-sha`), que ya toca `.github/` y su candado. Hacerlo aquí
   chocaría con ese carril. Por eso #25 no se fusiona antes de que ese carril llegue a `develop`: es compuerta de
   merge.

## Criterios de aceptación

- El rojo falla por `ui-sistema todavía espera algo con no-preference.`
- Verdes y final en 0; ningún `(0 assertions)`.
- «Bancos de navegador» de #25 en `pass` sin excluir ni saltar ningún test.

## Prohibiciones del entorno

- No abrir navegador en local (regla del 2-dic).
- No tocar `resources/` (el CSS), `.github/`, `vendor/`, `.githooks/`, `.env`, la skill ni los hooks.
- No excluir ni marcar como saltado el test de `:110`.
- No subir `CARGA_MAX`. Nunca `--no-verify` ni `SKIP_PREPUSH_TESTS`.

## Fuera de alcance

- El CSS y la decisión de cómo se ve «sistema» sin preferencia: es de César, por medio del coordinador.
- #26: después del merge de #25, se trae develop a la rama de densidad.
- `/design-sync`.

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T05:59:01-03:00
slug: banco-linea-sistema
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-linea-original/.superpowers/minimax/banco-linea-sistema/plan.md
sha256 del plan criticado: aedecb106e1fa827f2ac09451060866295b8a52297dcb62cc180b594186fcd11
HEAD del repo: 4a9bf5bc4e545f5e262d8d2381167fc9302e8f67
rc de codex_lectura: 0
----
Encontré 5 objeciones:

1. **El rojo no falla hoy por la razón declarada.**  
   `plan.md:54-79` añade el test antes de ejecutarlo, pero en el HEAD actual `tests/LineaOriginalNavegadorTest.php:58-244` no existe ese test. El filtro selecciona cero pruebas; no produce el mensaje esperado.  
   Corrección: usar en el rojo un comando que falle directamente contra el HEAD actual, o separar explícitamente la creación del test de su ejecución roja.

2. **El candado estático permite implementaciones incorrectas.**  
   `plan.md:64-72` solo cuenta ocho textos `"no-preference"` y busca un `if` mediante regex. Puede omitirse también otra página, esconder el octavo texto en un comentario o colocar el `continue` fuera del bucle real. Además, `linea-original.py:239` y `:423-426` aceptarían silenciosamente cualquier esquema ausente.  
   Corrección: limitar el salto a `nombre == "ui-sistema" and esquema == "no-preference"` y comprobar que las otras ocho páginas conservan exactamente sus tres esquemas. El test de navegador debe verificar una cantidad exacta de mediciones, no solo el mínimo de `:172-175`.

3. **Los verdes locales no prueban el cambio funcional.**  
   `plan.md:111-117` solo ejecuta candados estáticos e infraestructura; no ejecuta el banco real de `tests/LineaOriginalNavegadorTest.php:152-183`. Por tanto, la aceptación depende completamente de un cierre remoto que el plan no implementa como comando.  
   Corrección: incluir una verificación CI literal que ejecute el banco real y compruebe su resultado, o declarar formalmente ese job como parte ejecutable de la aceptación.

4. **El cierre remoto no es una verificación ejecutable.**  
   `plan.md:133-135` describe `pass`, `headRefOid` e `isCrossRepository`, pero no contiene ningún comando que los compruebe, ni exige realmente que `Bancos de navegador` aparezca una sola vez y no como `skipping`. El workflow permite saltarlo para forks en `.github/workflows/bancos-navegador.yml:65-70`.  
   Corrección: añadir un comando literal con `gh pr checks --json name,bucket` y `gh pr view --json headRefOid,isCrossRepository`, que compare `headRefOid` con `git rev-parse HEAD`, exija `isCrossRepository=false`, exactamente un `Bancos de navegador` con `bucket=pass`, y pase también los checks requeridos por nombre.

5. **El Pest remoto no lleva ambos flags exigidos.**  
   El job real usa solo `--fail-on-skipped` en `.github/workflows/bancos-navegador.yml:142-143`, y su contrato lo fija igualmente `tests/BancosDeNavegadorEnCiTest.php:112-120`; falta `--fail-on-incomplete`. Los comandos locales del plan sí lo incluyen, pero no protegen el job que debe sellar la aceptación.  
   Corrección: añadir `--fail-on-incomplete` al comando del workflow y actualizar su test estático, ampliando el alcance de archivos permitido; o declarar explícitamente una excepción por nombre.

CRITICA: OBJECIONES
Encontré 5 objeciones:

1. **El rojo no falla hoy por la razón declarada.**  
   `plan.md:54-79` añade el test antes de ejecutarlo, pero en el HEAD actual `tests/LineaOriginalNavegadorTest.php:58-244` no existe ese test. El filtro selecciona cero pruebas; no produce el mensaje esperado.  
   Corrección: usar en el rojo un comando que falle directamente contra el HEAD actual, o separar explícitamente la creación del test de su ejecución roja.

2. **El candado estático permite implementaciones incorrectas.**  
   `plan.md:64-72` solo cuenta ocho textos `"no-preference"` y busca un `if` mediante regex. Puede omitirse también otra página, esconder el octavo texto en un comentario o colocar el `continue` fuera del bucle real. Además, `linea-original.py:239` y `:423-426` aceptarían silenciosamente cualquier esquema ausente.  
   Corrección: limitar el salto a `nombre == "ui-sistema" and esquema == "no-preference"` y comprobar que las otras ocho páginas conservan exactamente sus tres esquemas. El test de navegador debe verificar una cantidad exacta de mediciones, no solo el mínimo de `:172-175`.

3. **Los verdes locales no prueban el cambio funcional.**  
   `plan.md:111-117` solo ejecuta candados estáticos e infraestructura; no ejecuta el banco real de `tests/LineaOriginalNavegadorTest.php:152-183`. Por tanto, la aceptación depende completamente de un cierre remoto que el plan no implementa como comando.  
   Corrección: incluir una verificación CI literal que ejecute el banco real y compruebe su resultado, o declarar formalmente ese job como parte ejecutable de la aceptación.

4. **El cierre remoto no es una verificación ejecutable.**  
   `plan.md:133-135` describe `pass`, `headRefOid` e `isCrossRepository`, pero no contiene ningún comando que los compruebe, ni exige realmente que `Bancos de navegador` aparezca una sola vez y no como `skipping`. El workflow permite saltarlo para forks en `.github/workflows/bancos-navegador.yml:65-70`.  
   Corrección: añadir un comando literal con `gh pr checks --json name,bucket` y `gh pr view --json headRefOid,isCrossRepository`, que compare `headRefOid` con `git rev-parse HEAD`, exija `isCrossRepository=false`, exactamente un `Bancos de navegador` con `bucket=pass`, y pase también los checks requeridos por nombre.

5. **El Pest remoto no lleva ambos flags exigidos.**  
   El job real usa solo `--fail-on-skipped` en `.github/workflows/bancos-navegador.yml:142-143`, y su contrato lo fija igualmente `tests/BancosDeNavegadorEnCiTest.php:112-120`; falta `--fail-on-incomplete`. Los comandos locales del plan sí lo incluyen, pero no protegen el job que debe sellar la aceptación.  
   Corrección: añadir `--fail-on-incomplete` al comando del workflow y actualizar su test estático, ampliando el alcance de archivos permitido; o declarar explícitamente una excepción por nombre.

CRITICA: OBJECIONES
```

PLAN_LISTO
