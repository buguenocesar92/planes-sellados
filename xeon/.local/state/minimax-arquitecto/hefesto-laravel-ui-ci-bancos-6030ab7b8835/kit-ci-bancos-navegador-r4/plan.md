# kit-ci-bancos-navegador — los bancos de navegador corren en GitHub y el CI cae si alguno se salta

Repo `hefesto-laravel-ui` (paquete Laravel/Blade del kit Hefesto), rama `feature/claude-ci-bancos-navegador`
(worktree `/home/cesar/ai-worktrees/hefesto-laravel-ui-ci-bancos`, desde `origin/develop` `be7932c`).
No es zona sensible; usa el mismo secreto de lectura que el job existente.
Ajustado el 2-dic por el coordinador para el tope de 2.000 min/mes de la cuenta: `paths`, Firefox solo hacia `main`,
`timeout-minutes: 15`, meta ≤ 8 min por corrida.

Versiones leídas (no asumidas): Pest 4 sobre `phpunit/phpunit 12.5.33` (`vendor/composer/installed.json`),
`symfony/yaml` presente (`vendor/symfony/yaml/Yaml.php`), Testbench, PHP 8.4 en CI (`.github/workflows/ci.yml:23-26`).

Regla del 2-dic (César): en el Xeon no corren suites completas, navegador, builds ni docker. Hasta hoy los bancos solo
corrían en local en el Xeon; desde hoy solo pueden correr en GitHub.

## Por qué existe este slug (r4, 2-dic)

Código y CI sin cambios desde r3: HEAD 7790388, PR #22 con «Bancos de navegador» en pass (run 46830470784: 578
pruebas, 0 saltadas, motores chromium). El plan r3 traía `gh run view R …` con el marcador `R` en la verificación final;
el script de evidencia del ARQUITECTO lo corrió literal (HTTP 404, exit 1) y la compuerta deja ese par en rojo para
siempre. r4 pone el id real 46830470784 (PR, Chromium). La corrida manual 46830483956 (Chromium + Firefox) cayó en
la caché por una coma en la clave: Tarea 7 nueva.
Nada más cambia. Antecedentes en r1, r2 y r3.
**Crítica del plan:** no es zona sensible; se sella con `ARQ_CRITICA_PLAN=0` (regla del coordinador del 2-dic).

## Por qué existe este slug (r3, 2-dic)

Todo el código está construido en r2 (9d9f6b3, 5d3c5dd, 7790388, sobre las Tareas 1–3 de r1). El comando verde de la
Tarea 5 del plan r2 (`--exclude-group=bancos`) no puede salir 0 nunca: todo `AvisosFlotantesTest.php` es del grupo
`bancos` y Pest responde «No tests found». Error del ARQUITECTO al escribir el plan. Como verificacion.txt es de solo
anexar y la compuerta exige la última corrida de cada par (tarea, comando) en 0, se abre r3 con ese único comando
corregido (`--filter="un duration explícito no resucita"`, la prueba que ejecuta Node por la ruta nueva de `Process`).
No cambia nada más del plan. Antecedentes en los slugs r1 y r2.
**Crítica del plan:** no es zona sensible; se sella con `ARQ_CRITICA_PLAN=0` (regla del coordinador del 2-dic).

## Diagnóstico

**El CI de hoy mide cero bancos.** `.github/workflows/ci.yml` (un solo job, `test`, `:15-58`): `setup-php`
(`:23-26`), `composer install` con el token de solo lectura `secrets.HEFESTO_READ_TOKEN` (`:32-35`, hace falta porque
`hefesto/laravel-shared` es un repo `vcs` privado), Pint (`:37-38`), PHPStan (`:40-41`), `setup-node` + `npm ci`
(`:46-51`) y `vendor/bin/pest` (`:53-54`). No instala Python, Playwright ni navegadores, ni crea `.venv-a11y`.
`runs-on` (`:19`) cae al Xeon si `vars.RUNNER_CI == 'xeon'`. Las acciones van por **etiqueta**, no por SHA
(`actions/checkout@v4`, `shivammathur/setup-php@v2`, `actions/setup-node@v4`): el job nuevo sigue esa convención.

**Cómo se lanzan los bancos.** No hay helper común: cada archivo de prueba define su propio buscador del intérprete
(`$ruta = __DIR__.'/../.venv-a11y/bin/python'` en 22 archivos, `$python = …` en 3; p. ej.
`tests/BotonEstadosNavegadorTest.php:25-29`), y si no existe llama a `markTestSkipped('Sin .venv-a11y … se salta, no
se da por hecha.')` (`:90`, `:123`) y luego `exec()` del `.py` (`:97`, `:136`). Inventario (grep de
`venv-a11y/bin/python` en `tests/**/*.php`), **24 archivos**, que son exactamente los 24 con `markTestSkipped`
(fuera de `tests/SinSaltasSinMotivoTest.php`, que solo los vigila):

`AgendaDeHorasTest, AjustesDeCuentaTest, AnilloDeAvanceTest, AsistenteDePasosTest, AvisosFlotantesTest,
BarraDeLoteTest, BotonEstadosNavegadorTest, CampoDeClaveTest, CargaAnunciadaTest, CifraComparadaTest, DatoSensibleTest,
DensidadDeTablaTest, DialogoDeConfirmacionTest, FormularioDeTramiteTest, GuardiaDeSesionTest, ListaDeRegistrosTest,
MigasDeRutaTest, PantallaDeBloqueoTest, PantallaDeResultadoTest, ParesDatoValorTest, PlantillaDePantallaTest,
RotuloDelAtajoTest, SelectorDeTemaTest, SolapasDeRutaTest` (todos en `tests/`).

Hay **35 llamadas a `markTestSkipped`** en ellos: 30 por falta de `.venv-a11y`, 4 por falta de `livewire/livewire`
en vendor (`AgendaDeHoras`, `AsistenteDePasos`, `CargaAnunciada`, `BotonEstadosNavegador`; llega con Filament de
desarrollo, así que en CI no se salta) y 1 por falta de `node_modules` (`RotuloDelAtajoTest`; `npm ci` lo cubre).
Esos 24 archivos suman **570 pruebas `it()`**: casi todas son estáticas (render Blade) y una o dos por archivo lanzan
el banco. Las que lanzan dependen de que una prueba anterior del MISMO archivo haya generado `build/<banco>/`
(p. ej. `BotonEstadosNavegadorTest.php:32` genera, `:86` abre): por eso el filtro es **por archivo**, no por prueba.
`tests/CalendarioFechaMinimaTest.php:615-650` genera `build/calendar/` y nombra Playwright en un comentario, pero
**no lanza nada**: queda fuera. `tests/GeneraVitrinaTest.php` tampoco lanza (la reja `npm run a11y:vitrina` usa
`scripts/a11y-check.py`, fuera de Pest).

Los bancos son los **28 `tests/navegador/*.py`**; cada uno tiene al menos un lanzador en esos 24 archivos
(comprobado por nombre de archivo). Cuatro bancos con Livewire real levantan `php -S 127.0.0.1:<puerto>` con su
router `tests/navegador/*-livewire.php` (p. ej. `agenda-de-horas-livewire.py:69-89`): funciona igual en GitHub.

**Navegadores.** 24 de los 28 bancos corren en **Chromium y Firefox**: 22 por la constante
`NAVEGADORES = ("chromium", "firefox")` (p. ej. `pantalla-resultado.py:50`, `agenda-de-horas-livewire.py:42`) y 2 por la
tupla escrita en el bucle (`guardia-de-sesion.py:662`, `campo-de-clave.py:376`). Los otros 4 solo usan Chromium:
`boton-estados.py:243` y `rotulo-del-atajo.py:382` (`--navegadores` con `default="chromium"`; ningún test Pest les
pasa la opción), `cifra-comparada.py:232` y `boton-estados-livewire.py:154` (`pw.chromium.launch()`). Total: **24
puntos** donde se elige Firefox (`grep -n '("chromium", "firefox")' tests/navegador/*.py`). **Ninguno usa WebKit** (la única coincidencia de
`webkit` es la propiedad CSS `webkitUserSelect`, `pantalla-resultado.py:102`). Todos lanzan headless (sin `DISPLAY`, sin
Xvfb). Hay 28 llamadas `….launch()`, una por banco y todas sin argumentos (`getattr(pw, <variable>).launch()` con
distintos nombres de variable, o `pw.chromium.launch()` / `p.chromium.launch()`).
**Hallazgo lateral:** `package.json:13` (`a11y:instalar`) solo instala `chromium`, aunque 24 bancos piden Firefox; en
el Xeon pasaba porque `~/.cache/ms-playwright` ya tenía `firefox-1572`. Se corrige en la Tarea 1.

**Versión de Playwright.** El repo **no la fija**: `a11y:instalar` hace `pip install --upgrade pip playwright`. La caché
local del Xeon tiene `chromium-1255` y `firefox-1572`, que son las revisiones de `playwright==1.65.2`
(`browsers.json` de un venv con `playwright-1.65.2.dist-info`): es la última con la que corrieron los bancos aquí. Se
fija `playwright==1.65.2` en `tests/navegador/requirements.txt` (nuevo) y la usan el CI y `a11y:instalar`.

**Movimiento y WebGL.** `grep -rniE "three|webgl|<canvas"` en `tests/navegador`, `resources/views` y `scripts`: **cero
coincidencias**. Ningún banco carga three.js ni WebGL. Varios bancos fijan `reduced_motion` por contexto, en los dos
sentidos (`pantalla-resultado.py:584` `"no-preference"`, `:598` `"reduce"`; `boton-estados.py:267` itera ambos); 5 no
lo nombran nunca (`agenda-de-horas-livewire`, `asistente-livewire`, `boton-estados-livewire`,
`carga-anunciada-livewire`, `densidad-de-tabla`).

**Capturas.** Solo `BotonEstadosNavegadorTest.php` pasa `--capturas` (a `build/boton-estados/capturas`); 8 bancos
saben tomar capturas si se les pide. El artefacto `build/**/capturas/` hoy saldrá casi vacío; se sube igual
(`if-no-files-found: ignore`) junto al informe JUnit, que es lo que sí sirve para diagnosticar.

**Obligatoriedad: `--fail-on-skipped`.** PHPUnit 12.5.33 lo trae: `vendor/phpunit/phpunit/src/TextUI/Configuration/
Cli/Builder.php:127` (opción) y `src/TextUI/ShellExitCodeCalculator.php:116-118` (con la opción, una prueba saltada
cambia el código de salida a fallo). Pest 4 no consume esa opción en sus plugins y entrega el resto de argumentos a
`PHPUnit\TextUI\Application` (`vendor/pestphp/pest/src/Kernel.php:96-100`); `--log-junit` lo reconoce Pest
(`src/Plugins/Snapshot.php:70`). No lo pude ejecutar aquí (regla del 2-dic), así que el job lleva un **segundo
candado independiente de Pest**: lee el JUnit y cae si hay cero pruebas o alguna `<skipped>`. Se descarta la variable
`HF_BANCOS_OBLIGATORIOS` en un helper: no hay helper común (habría que tocar 35 llamadas en 24 archivos y reescribir
`SinSaltasSinMotivoTest`, que exige el motivo como literal en cada `markTestSkipped(`), y un banco nuevo que copie el
patrón viejo quedaría fuera del candado. Con `--fail-on-skipped` + JUnit cualquier salto del grupo hace caer el job,
venga de donde venga, y en local (sin la opción) nada cambia.

**Secretos.** `composer install` necesita `secrets.HEFESTO_READ_TOKEN` (solo lectura): el job lo usa igual que
el job actual (mismo nombre, mismo paso, `ci.yml:32-35`) y es el único secreto del archivo. En un PR desde un fork
GitHub no entrega secretos: el job `bancos` **se salta** (condición `if:` sobre `head.repo.full_name`) y un job
mínimo `aviso-fork` deja un `::warning::` que lo explica; no queda en rojo por eso. `composer.lock` está en `.gitignore`: el job resuelve versiones frescas,
igual que `ci.yml`.

**¿Job en `ci.yml` o workflow aparte?** Aparte: `.github/workflows/bancos-navegador.yml`. `ci.yml` corre también en
`push` y puede caer al Xeon por `vars.RUNNER_CI`; el job nuevo exige otros disparadores (solo `pull_request` y
`workflow_dispatch`), `concurrency` por PR y `ubuntu-24.04` fijo. Meterlo en `ci.yml` obliga a un `if:` por evento y a
una concurrencia por job que también afectaría la lectura del workflow existente. Un archivo propio se entiende solo y
se puede desactivar sin tocar Pint/PHPStan/Pest.

**Firefox sin contar como saltado.** El job elige los motores con la variable `HF_BANCOS_MOTORES`
(`chromium` hacia `develop`; `chromium,firefox` hacia `main` y en `workflow_dispatch`). Los bancos no se saltan: cada
uno recorre menos motores. Cuesta tocar los 24 puntos del diagnóstico (una línea cada uno:
`NAVEGADORES = motores_activos(("chromium", "firefox"))`, o la tupla del bucle envuelta igual), y la Tarea 3 ya edita
los 28 `.py` para el import y el `launch()`, así que es la vía más barata. Pest no se entera: el banco sale 0 y la
prueba pasa; el candado de cero saltados sigue valiendo. Sin la variable (local) se usan los dos motores, como hoy.
Los 4 bancos solo-Chromium no cambian.

## Minutos: estimación y cómo medirlo

**Tope:** 2.000 min/mes para TODOS los repos privados de la cuenta (Linux = x1). Meta: **≤ 8 min por corrida hacia
`develop`**.

**Por corrida hacia `develop` (solo Chromium), con cachés calientes:** PHP + `composer install` con caché de
`~/.cache/composer` ~1 min; `npm ci` (caché npm) 0,5; Python + venv + pip (caché pip) 0,3; Chromium desde caché + apt
de sus dependencias ~0,7; grupo `bancos` en un motor ~4–5 min (la mitad del trabajo de navegador de antes; no hay
medición previa). **≈ 6,5–7,5 min.** En frío (sin caché) +1,5 min.
**Hacia `main` o a mano (Chromium + Firefox):** ≈ 10–13 min (Firefox es además el motor más lento). Cabe en
`timeout-minutes: 15` con poco margen: es el primer riesgo a medir.

**Corridas:** en los últimos 30 días el repo tuvo 13 PR (11 a `develop`, 2 a `main`; `gh pr list`). Supuesto
conservador con el ritmo de carriles actual: 25 PR a `develop` × 2 corridas efectivas (rondas de revisión; con
`cancel-in-progress` una corrida en curso se cancela al empujar) = 50 × 7 = **350 min**; 3 PR a `main` × 2 × 12 =
**72 min**. `paths` deja fuera los PR solo de docs/CHANGELOG/plan. **Total ≈ 420 min/mes** (≈ 21 % del tope), contra
~2.600 del plan anterior.

**Cómo medirlo (lo hace el arquitecto tras el primer run verde):**
1. `gh run list -R buguenocesar92/hefesto-laravel-ui --workflow bancos-navegador.yml -L 5 --json databaseId,headSha,event,createdAt,updatedAt`
   → R.
2. `gh run view R -R buguenocesar92/hefesto-laravel-ui --json jobs -q '.jobs[] | "\(.name) \(.startedAt) \(.completedAt)"'`
   y `gh run view R -R buguenocesar92/hefesto-laravel-ui --log | grep -E "bancos: [0-9]+ pruebas"`; anotar la
   duración real del job y del paso Pest en el informe de cierre.
3. Si el job pasa de **10 min** hacia `develop` (o roza los 15 hacia `main`), el arquitecto abre un carril nuevo para
   partir el grupo en dos o tres jobs/grupos (`bancos-a`, `bancos-b`…) o reducir trabajo repetido; no se sube el
   `timeout` en este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un workflow de CI, un archivo de requisitos, una etiqueta de
  grupo en 24 archivos y una función de 10 líneas que devuelve opciones de lanzamiento; no hay familia de objetos,
  variantes intercambiables ni estado que ordenar.

## Tarea 1 — Workflow `bancos-navegador.yml` y versión de Playwright fijada

**Archivos:** `.github/workflows/bancos-navegador.yml` (nuevo), `tests/navegador/requirements.txt` (nuevo),
`package.json` (solo el script `a11y:instalar`), `tests/BancosDeNavegadorEnCiTest.php` (nuevo), `README.md` (sección
«Desarrollo», l. 365-377), `CHANGELOG.md`.

**Contrato:**

1. `tests/navegador/requirements.txt`: una línea, `playwright==1.65.2`.
2. `package.json` → `a11y:instalar`:
   `python3 -m venv .venv-a11y && .venv-a11y/bin/pip install --upgrade pip && .venv-a11y/bin/pip install -r tests/navegador/requirements.txt && .venv-a11y/bin/python -m playwright install chromium firefox`.
3. `.github/workflows/bancos-navegador.yml`, con comentarios en español que expliquen el porqué de cada bloque:
   - `name: Bancos de navegador`.
   - `on:`
     - `pull_request` con `branches: [develop, main]` y `paths:` exactamente esta lista (la Tarea 2 agrega los 24
       archivos del grupo `bancos`, uno por línea, al final): `'resources/**'`, `'src/**'`, `'tests/navegador/**'`
       (incluye `requirements.txt` y `lanzamiento.py`), `'tests/Helpers/**'`, `'tests/Pest.php'`,
       `'tests/TestCase.php'`, `'composer.json'`, `'composer.lock'`, `'package.json'`, `'package-lock.json'`,
       `'phpunit.xml'`, `'.github/workflows/bancos-navegador.yml'`. Un PR solo de docs, `CHANGELOG.md`, `README.md`
       u otros tests no lo dispara.
     - `workflow_dispatch:` vacío (no lo filtra `paths`). **Sin `push`.**
   - `permissions:` `contents: read` (nada más).
   - `concurrency:` `group: bancos-navegador-${{ github.event.pull_request.number || github.ref }}`,
     `cancel-in-progress: true` (un push nuevo al PR cancela la corrida en curso).
   - Job `bancos` (`name: Bancos de navegador`):
     - `if: github.event_name == 'workflow_dispatch' || github.event.pull_request.head.repo.full_name == github.repository`
       (desde un fork no hay secretos: se salta, no cae).
     - `runs-on: ubuntu-24.04` literal (nunca el Xeon), `timeout-minutes: 15`, **sin `strategy`/matriz**.
     - `env:` `HF_BANCOS_MOTORES: ${{ (github.event_name == 'workflow_dispatch' || github.base_ref == 'main') && 'chromium,firefox' || 'chromium' }}`.
     - Pasos, en este orden:
       1. `actions/checkout@v4`.
       2. `shivammathur/setup-php@v2` con `php-version: '8.4'`, `coverage: none` (igual que `ci.yml`).
       3. `actions/cache@v4` con `path: ~/.cache/composer` y
          `key: composer-${{ runner.os }}-${{ hashFiles('composer.json') }}` (no hay `composer.lock` versionado).
       4. `composer install --no-progress --prefer-dist` con el mismo `env: COMPOSER_AUTH` de `ci.yml:33-34` y su
          comentario.
       5. `actions/setup-node@v4` (`node-version: '22'`, `cache: npm`) y `npm ci`.
       6. `actions/setup-python@v5` con `python-version: '3.12'`, `cache: pip`,
          `cache-dependency-path: tests/navegador/requirements.txt`.
       7. Crear el venv: `python -m venv .venv-a11y` y `.venv-a11y/bin/pip install -r tests/navegador/requirements.txt`.
       8. `actions/cache@v4` con `path: ~/.cache/ms-playwright` y
          `key: ms-playwright-${{ runner.os }}-${{ hashFiles('tests/navegador/requirements.txt') }}-${{ env.HF_BANCOS_MOTORES }}`
          (caché por versión de Playwright y por juego de navegadores).
       9. `.venv-a11y/bin/python -m playwright install --with-deps ${HF_BANCOS_MOTORES//,/ }` (instala solo los
          motores de esta corrida; con caché, solo las dependencias del sistema; **nunca WebKit**).
       10. `vendor/bin/pest --group=bancos --fail-on-skipped --log-junit build/bancos-junit.xml`.
       11. `name: Ninguna prueba de banco saltada`: lee el JUnit con Python estándar y cae si no hay casos o si alguno
           tiene `<skipped>`; imprime siempre `bancos: <N> pruebas, <S> saltadas, motores <HF_BANCOS_MOTORES>` (el
           arquitecto la busca en el log). El JUnit lo genera la propia corrida (no es entrada externa). Cuerpo:
           ```yaml
           run: |
             python3 - build/bancos-junit.xml <<'PY'
             import os
             import sys
             import xml.etree.ElementTree as ET
             casos = ET.parse(sys.argv[1]).getroot().findall(".//testcase")
             saltadas = [c.get("name") for c in casos if c.find("skipped") is not None]
             print(f"bancos: {len(casos)} pruebas, {len(saltadas)} saltadas, motores {os.environ['HF_BANCOS_MOTORES']}")
             for nombre in saltadas:
                 print(f"  saltada: {nombre}")
             sys.exit(1 if not casos or saltadas else 0)
             PY
           ```
       12. `actions/upload-artifact@v4` con `if: always()`, `name: bancos-navegador`, `path:` las dos líneas
           `build/**/capturas/` y `build/bancos-junit.xml`, `retention-days: 7`, `if-no-files-found: ignore`.
   - Job `aviso-fork`: `if: github.event_name == 'pull_request' && github.event.pull_request.head.repo.full_name != github.repository`,
     `runs-on: ubuntu-24.04`, `timeout-minutes: 2`, un solo paso
     `run: echo "::warning::PR desde un fork: sin secretos no se instala hefesto/laravel-shared y los bancos de navegador no corren aquí. Un mantenedor puede lanzarlos con workflow_dispatch."`.
   - El único secreto nombrado en el archivo es `secrets.HEFESTO_READ_TOKEN`.
4. `README.md` «Desarrollo»: dos líneas — los bancos de navegador corren en GitHub (workflow `bancos-navegador.yml`,
   solo en PR a `develop`/`main` que toquen código, o a mano; Firefox solo hacia `main` y a mano) y caen si alguno se
   salta; la versión de Playwright vive en
   `tests/navegador/requirements.txt` y `npm run a11y:instalar` instala Chromium y Firefox.
5. `CHANGELOG.md` → `## [Sin publicar]`, en la subsección existente que corresponda (o `### Cambiado` si no hay):
   «CI: los bancos de navegador corren en GitHub (Chromium; Firefox además hacia `main`) y el job cae si alguno se salta».

**Test (archivo nuevo `tests/BancosDeNavegadorEnCiTest.php`; sin funciones con nombre, por
`tests/ArchivosDePruebaIndependientesTest.php`):**

```php
<?php

use Symfony\Component\Yaml\Yaml;

/*
|--------------------------------------------------------------------------
| Los bancos de navegador corren en GitHub, y un banco saltado es un rojo
|--------------------------------------------------------------------------
|
| Hasta el 2-dic los bancos (`tests/navegador/*.py`) solo corrían en el Xeon;
| en GitHub se saltaban todos porque no había `.venv-a11y`, y el CI quedaba
| verde sin medir nada. Desde ese día el Xeon no corre navegador: el workflow
| `bancos-navegador.yml` los corre en un PR y cae si alguno se salta.
*/

beforeEach(function () {
    $raiz = dirname(__DIR__);
    $ruta = $raiz.'/.github/workflows/bancos-navegador.yml';

    $this->raiz = $raiz;
    $this->textoFlujo = is_file($ruta) ? (string) file_get_contents($ruta) : '';
    $this->flujo = $this->textoFlujo === '' ? [] : (array) Yaml::parse($this->textoFlujo);
    $this->job = $this->flujo['jobs']['bancos'] ?? [];
    // Todo el `run:` y el `uses:` de los pasos, para buscar comandos.
    $this->pasos = collect($this->job['steps'] ?? []);
});

it('existe el workflow de los bancos, solo para PR a develop y main y a mano', function () {
    // Symfony Yaml deja `on` como cadena; por si un parser lo lee como booleano, se acepta la clave 1.
    $on = $this->flujo['on'] ?? $this->flujo[1] ?? null;

    expect($this->textoFlujo)->not->toBe('')
        ->and($on)->toBeArray()
        ->and(array_keys($on))->toEqualCanonicalizing(['pull_request', 'workflow_dispatch'])
        ->and($on['pull_request']['branches'])->toEqualCanonicalizing(['develop', 'main']);

    // Un PR solo de docs no gasta minutos: `paths` nombra lo que cambia lo que miden los bancos.
    expect($on['pull_request']['paths'] ?? [])->toContain(
        'resources/**', 'src/**', 'tests/navegador/**', 'tests/Helpers/**', 'tests/Pest.php', 'tests/TestCase.php',
        'composer.json', 'composer.lock', 'package.json', 'package-lock.json', 'phpunit.xml',
        '.github/workflows/bancos-navegador.yml',
    )
        // `not->toContain()` con varios valores solo niega «todos»: uno por llamada.
        ->not->toContain('**')
        ->not->toContain('tests/**')
        ->not->toContain('docs/**')
        ->not->toContain('**/*.md');
});

it('el workflow tiene permisos mínimos y cancela la corrida vieja del mismo PR', function () {
    expect($this->flujo['permissions'] ?? null)->toBe(['contents' => 'read'])
        ->and($this->flujo['concurrency']['cancel-in-progress'] ?? null)->toBeTrue()
        ->and((string) ($this->flujo['concurrency']['group'] ?? ''))->toContain('github.event.pull_request.number');
});

it('el job de los bancos va en ubuntu-24.04, sin matriz, con 15 minutos y sin correr desde forks', function () {
    $aviso = $this->flujo['jobs']['aviso-fork'] ?? [];

    expect(array_keys($this->flujo['jobs'] ?? []))->toEqualCanonicalizing(['bancos', 'aviso-fork'])
        ->and($this->job['runs-on'] ?? null)->toBe('ubuntu-24.04')
        ->and($this->job)->not->toHaveKey('strategy')
        ->and($this->job['timeout-minutes'] ?? null)->toBe(15)
        ->and((string) ($this->job['if'] ?? ''))->toContain('github.event.pull_request.head.repo.full_name == github.repository')
        ->and((string) ($this->job['if'] ?? ''))->toContain("github.event_name == 'workflow_dispatch'")
        // Desde un fork: aviso, no rojo.
        ->and((string) ($aviso['if'] ?? ''))->toContain('github.event.pull_request.head.repo.full_name != github.repository')
        ->and(collect($aviso['steps'] ?? [])->pluck('run')->implode("\n"))->toContain('::warning::');
});

it('Firefox solo hacia main y a mano; hacia develop solo Chromium', function () {
    $motores = (string) ($this->job['env']['HF_BANCOS_MOTORES'] ?? '');

    expect($motores)->toContain("github.base_ref == 'main'")
        ->and($motores)->toContain("github.event_name == 'workflow_dispatch'")
        ->and($motores)->toContain("'chromium,firefox'")
        ->and($motores)->toMatch("/\\|\\|\\s*'chromium'\\s*}}\\s*$/");
});

it('instala el venv con la versión fijada de Playwright y solo los motores de la corrida, con caché', function () {
    $usos = $this->pasos->pluck('uses')->filter()->implode("\n");
    $comandos = $this->pasos->pluck('run')->filter()->implode("\n");
    $cache = $this->pasos->first(fn ($p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/cache@')
        && ($p['with']['path'] ?? null) === '~/.cache/ms-playwright');
    $cacheComposer = $this->pasos->first(fn ($p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/cache@')
        && ($p['with']['path'] ?? null) === '~/.cache/composer');

    expect($usos)->toContain('actions/setup-python@')
        ->and($comandos)->toContain('python -m venv .venv-a11y')
        ->and($comandos)->toContain('.venv-a11y/bin/pip install -r tests/navegador/requirements.txt')
        ->and($comandos)->toContain('.venv-a11y/bin/python -m playwright install --with-deps ${HF_BANCOS_MOTORES//,/ }')
        ->and($comandos)->not->toContain('install --with-deps chromium firefox')
        ->and($comandos)->not->toContain('webkit')
        ->and($comandos)->toContain('npm ci')
        ->and($cache)->not->toBeNull()
        ->and((string) ($cache['with']['key'] ?? ''))->toContain("hashFiles('tests/navegador/requirements.txt')")
        ->and((string) ($cache['with']['key'] ?? ''))->toContain('env.HF_BANCOS_MOTORES')
        ->and($cacheComposer)->not->toBeNull();

    expect((string) file_get_contents($this->raiz.'/tests/navegador/requirements.txt'))
        ->toMatch('/^playwright==\d+\.\d+\.\d+$/m');

    $scripts = json_decode((string) file_get_contents($this->raiz.'/package.json'), true)['scripts'];

    expect($scripts['a11y:instalar'])->toContain('-r tests/navegador/requirements.txt')
        ->and($scripts['a11y:instalar'])->toContain('playwright install chromium firefox');
});

it('corre solo el grupo bancos y cae si alguna prueba se salta', function () {
    $comandos = $this->pasos->pluck('run')->filter()->implode("\n");
    $candado = $this->pasos->first(fn ($p) => ($p['name'] ?? '') === 'Ninguna prueba de banco saltada');

    expect($comandos)->toContain('vendor/bin/pest --group=bancos --fail-on-skipped --log-junit build/bancos-junit.xml')
        ->and($candado)->not->toBeNull()
        ->and((string) $candado['run'])->toContain('build/bancos-junit.xml')
        ->and((string) $candado['run'])->toContain('skipped')
        ->and((string) $candado['run'])->toContain('saltadas');
});

it('sube las capturas y el informe como artefacto de 7 días, también cuando falla', function () {
    $subida = $this->pasos->first(fn ($p) => str_starts_with((string) ($p['uses'] ?? ''), 'actions/upload-artifact@'));

    expect($subida)->not->toBeNull()
        ->and($subida['if'] ?? null)->toBe('always()')
        ->and((string) $subida['with']['path'])->toContain('build/**/capturas/')
        ->and((string) $subida['with']['path'])->toContain('build/bancos-junit.xml')
        ->and($subida['with']['retention-days'] ?? null)->toBe(7);
});

it('el único secreto que nombra el workflow es el token de solo lectura de composer', function () {
    preg_match_all('/secrets\.([A-Za-z0-9_]+)/', $this->textoFlujo, $m);

    expect(array_values(array_unique($m[1])))->toBe(['HEFESTO_READ_TOKEN']);
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 1 --rojo 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php'`
  → los 8 caen (no existe el workflow, ni `requirements.txt`).
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 1 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  → todo verde.
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 1 'vendor/bin/pint --test tests/BancosDeNavegadorEnCiTest.php'` → limpio.

**Criterios de aceptación:** el workflow cumple cada punto del contrato; `ci.yml` **no cambia**; la única versión de
Playwright del repo vive en `requirements.txt`. Confirmar que el test detecta el defecto quitando `--fail-on-skipped`
del workflow (debe volver a rojo) y dejarlo dicho en el commit.

## Tarea 2 — Grupo `bancos` en los 24 archivos que lanzan bancos, con candado contra bancos olvidados

**Archivos:** los 24 `tests/*Test.php` del inventario, `.github/workflows/bancos-navegador.yml` (solo `paths`),
`tests/BancosDeNavegadorEnCiTest.php`.

**Contrato:**

1. Cada uno de los 24 archivos lleva, después de sus `use` y antes de la primera función o prueba, la línea exacta
   `uses()->group('bancos');` (mismo patrón que `tests/HefestoPanelTest.php:11`). Nada más cambia en esos archivos.
   Ninguno tiene hoy `uses(`/`pest()` propio (comprobado).
2. Ningún otro archivo lleva ese grupo.
3. `on.pull_request.paths` del workflow suma, al final, los 24 archivos del grupo, uno por línea (`'tests/AgendaDeHorasTest.php'`,
   …). Un archivo de banco nuevo que entre al grupo y no a `paths` hace caer el candado de abajo.

**Test (agregar al final de `tests/BancosDeNavegadorEnCiTest.php`):**

```php
// ─── Un banco nuevo no puede quedar fuera del job ───────────────────────────

it('toda prueba que lanza un banco de navegador está en el grupo bancos, y solo esas', function () {
    $lanzan = [];
    $agrupados = [];

    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($this->raiz.'/tests'));

    foreach ($archivos as $archivo) {
        if (! $archivo->isFile() || $archivo->getExtension() !== 'php' || $archivo->getPathname() === __FILE__) {
            continue;
        }

        $contenido = (string) file_get_contents($archivo->getPathname());
        $relativo = substr($archivo->getPathname(), strlen($this->raiz) + 1);

        if (str_contains($contenido, '.venv-a11y/bin/python')) {
            $lanzan[] = $relativo;
        }

        if (preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", $contenido) === 1) {
            $agrupados[] = $relativo;
        }
    }

    sort($lanzan);
    sort($agrupados);

    expect($agrupados)->toBe($lanzan)
        ->and(count($lanzan))->toBeGreaterThanOrEqual(24);
});

it('todo banco de tests/navegador lo lanza alguna prueba del grupo bancos', function () {
    $grupo = collect(glob($this->raiz.'/tests/*Test.php') ?: [])
        ->map(fn (string $f) => (string) file_get_contents($f))
        ->filter(fn (string $c) => preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", $c) === 1)
        ->implode("\n");

    $huerfanos = collect(glob($this->raiz.'/tests/navegador/*.py') ?: [])
        ->map(fn (string $f) => basename($f))
        ->reject(fn (string $b) => $b === 'lanzamiento.py')
        ->reject(fn (string $b) => str_contains($grupo, $b))
        ->values()
        ->all();

    expect($huerfanos)->toBe([]);
});

it('todo archivo del grupo bancos dispara el workflow cuando cambia', function () {
    $on = $this->flujo['on'] ?? $this->flujo[1] ?? [];
    $paths = $on['pull_request']['paths'] ?? [];

    $grupo = collect(glob($this->raiz.'/tests/*Test.php') ?: [])
        ->filter(fn (string $f) => preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", (string) file_get_contents($f)) === 1)
        ->map(fn (string $f) => 'tests/'.basename($f))
        ->values();

    expect($grupo->count())->toBeGreaterThanOrEqual(24)
        ->and($grupo->reject(fn (string $f) => in_array($f, $paths, true))->values()->all())->toBe([]);
});
```

(`lanzamiento.py` lo crea la Tarea 3; la exclusión ya va aquí para no tocar este test después. Un banco que se lance
por otra vía —un helper en `tests/Helpers/` que arme la ruta del intérprete— lo atrapa el segundo test: su `.py`
quedaría sin mención en el grupo.)

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 2 --rojo 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php'`
  → caen los 3 nuevos (ningún archivo en el grupo ni en `paths`); los 8 de la Tarea 1 siguen verdes.
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 2 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php tests/SinSaltasSinMotivoTest.php'`
  → todo verde.
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 2 'vendor/bin/pint --test tests'` → limpio (Pint es estático).

**No correr localmente** ninguno de los 24 archivos ni `--group=bancos`: generan `build/` y lanzan Python; eso lo hace
GitHub. **Criterios:** el diff de los 24 archivos es exactamente una línea cada uno (más una en blanco si Pint la pide).

## Tarea 3 — Opciones comunes de lanzamiento: movimiento reducido, sin GPU/WebGL y motores elegidos por el job

**Archivos:** `tests/navegador/lanzamiento.py` (nuevo), los 28 `tests/navegador/*.py` (solo el import, las 28
llamadas `.launch()` y los 24 puntos que eligen Firefox), `tests/BancosDeNavegadorEnCiTest.php`, `CHANGELOG.md` (misma entrada de la Tarea 1, una
frase más).

**Por qué así:** ningún banco carga three.js, WebGL ni `<canvas>` (diagnóstico), así que apagar GPU y 3D no cambia lo que
miden y evita que un 3D por software ahogue el runner (pasó el 29-nov en otro CI). El bloqueo por ruta `**/three*` **no
se agrega**: exige un `context.route()` en cada contexto (decenas de puntos) y, con WebGL apagado en el motor, three no
tendría con qué dibujar; no compensa. Movimiento reducido: se fija como **preferencia del motor**, no del contexto; un
contexto que pide `reduced_motion="no-preference"` o `"reduce"` sigue mandando porque Playwright emula la media por
encima de la preferencia del motor. Así los bancos que prueban la animación en los dos sentidos no cambian.

**Contrato:**

1. `tests/navegador/lanzamiento.py`, exactamente:

```python
"""Opciones comunes con que todo banco lanza su navegador.

Movimiento reducido por omisión: un contexto que no pide `reduced_motion`
arranca con `prefers-reduced-motion: reduce`. El que lo pide explícito
(`reduced_motion="no-preference"` o `"reduce"`) sigue mandando: Playwright
emula la media por encima de la preferencia del motor.

Sin GPU ni 3D: ningún banco usa three.js, WebGL ni <canvas> (revisado el
2-dic), y un 3D por software en un runner sin GPU ya ahogó un CI (29-nov).

Motores: `HF_BANCOS_MOTORES` (p. ej. "chromium" o "chromium,firefox") recorta
la lista que pide cada banco; sin la variable se usan todos, como en local. Un
motor recortado no es una prueba saltada: el banco recorre menos motores.
"""

from __future__ import annotations

import os
from typing import Any

ARGUMENTOS_CHROMIUM = ("--force-prefers-reduced-motion", "--disable-gpu", "--disable-3d-apis")
PREFERENCIAS_FIREFOX = {"ui.prefersReducedMotion": 1, "webgl.disabled": True}


def opciones_de_lanzamiento(motor: str) -> dict[str, Any]:
    """Los argumentos de `BrowserType.launch()` para `motor` ("chromium" o "firefox")."""
    if motor == "chromium":
        return {"args": list(ARGUMENTOS_CHROMIUM)}
    if motor == "firefox":
        return {"firefox_user_prefs": dict(PREFERENCIAS_FIREFOX)}
    raise ValueError(f"motor sin opciones comunes: {motor!r}")


def motores_activos(pedidos: tuple[str, ...]) -> tuple[str, ...]:
    """Los motores de `pedidos` que permite `HF_BANCOS_MOTORES`, en el mismo orden."""
    permitidos = [m.strip() for m in os.environ.get("HF_BANCOS_MOTORES", "").split(",") if m.strip()]
    if not permitidos:
        return pedidos
    activos = tuple(m for m in pedidos if m in permitidos)
    if not activos:
        # Cero motores sería un banco que no mide nada y sale verde.
        raise SystemExit(f"HF_BANCOS_MOTORES={','.join(permitidos)} no deja ningún motor de {pedidos}")
    return activos
```

2. En cada uno de los 28 bancos: `from lanzamiento import opciones_de_lanzamiento` junto a los demás imports (el `.py`
   se ejecuta como `python tests/navegador/x.py`, así que `tests/navegador/` ya está en `sys.path[0]`), y cada
   `X.launch()` pasa a `X.launch(**opciones_de_lanzamiento(<motor>))`, donde `<motor>` es la variable que ya se usa
   en el `getattr(pw, <motor>)` (`nombre`, `nav`, `motor`, `marca`, `navegador`, `nombre_nav`, `nombre_navegador`) o
   el literal `"chromium"` en las formas `pw.chromium.launch()` / `p.chromium.launch()`. Nada más cambia en los bancos:
   ni aserciones, ni contextos, ni tiempos.
3. Los 24 puntos que eligen Firefox (diagnóstico) pasan a `motores_activos(("chromium", "firefox"))`: las 22
   constantes `NAVEGADORES = ("chromium", "firefox")` → `NAVEGADORES = motores_activos(("chromium", "firefox"))`, y los
   bucles `for nombre in ("chromium", "firefox"):` (`guardia-de-sesion.py:662`) y `for marca in ("chromium",
   "firefox"):` (`campo-de-clave.py:376`) → `for … in motores_activos(("chromium", "firefox")):`. El import queda
   `from lanzamiento import motores_activos, opciones_de_lanzamiento` en esos 24. Los mensajes finales que dicen
   `len(NAVEGADORES)` quedan bien solos; `guardia-de-sesion.py:689` dice «× 2 navegadores» literal: cambiarlo a
   `{len(motores)}` con la lista ya filtrada (única edición de texto permitida).
4. Si en el CI un banco falla **solo** porque su contexto sin `reduced_motion` ahora arranca reducido, el arreglo es
   agregar `reduced_motion="no-preference"` explícito en ese contexto de ese banco; nunca relajar una aserción. Eso lo
   ve el arquitecto en el PR (el constructor no puede correr bancos) y vuelve como ronda.

**Test (agregar al final de `tests/BancosDeNavegadorEnCiTest.php`):**

```php
// ─── Movimiento reducido y sin 3D en todos los bancos ──────────────────────

it('todo banco lanza su navegador con las opciones comunes', function () {
    $sinOpciones = [];

    foreach (glob($this->raiz.'/tests/navegador/*.py') ?: [] as $banco) {
        if (basename($banco) === 'lanzamiento.py') {
            continue;
        }

        $codigo = (string) file_get_contents($banco);
        $lanzamientos = preg_match_all('/\.launch\(/', $codigo);
        $conOpciones = preg_match_all('/\.launch\(\*\*opciones_de_lanzamiento\(/', $codigo);

        if ($lanzamientos === 0
            || $lanzamientos !== $conOpciones
            || preg_match('/^from lanzamiento import (motores_activos, )?opciones_de_lanzamiento$/m', $codigo) !== 1) {
            $sinOpciones[] = basename($banco);
        }
    }

    expect($sinOpciones)->toBe([]);
});

it('ningún banco elige Firefox sin pasar por HF_BANCOS_MOTORES', function () {
    $sinFiltro = [];
    $filtrados = 0;

    foreach (glob($this->raiz.'/tests/navegador/*.py') ?: [] as $banco) {
        $codigo = (string) file_get_contents($banco);
        $listas = preg_match_all('/\\(\\s*"chromium"\\s*,\\s*"firefox"\\s*\\)/', $codigo);
        $conFiltro = preg_match_all('/motores_activos\\(\\(\\s*"chromium"\\s*,\\s*"firefox"\\s*\\)\\)/', $codigo);
        $filtrados += $conFiltro;

        if ($listas !== $conFiltro) {
            $sinFiltro[] = basename($banco);
        }
    }

    expect($sinFiltro)->toBe([])
        ->and($filtrados)->toBeGreaterThanOrEqual(24);
});

it('las opciones comunes piden movimiento reducido y apagan GPU y WebGL en los dos motores', function () {
    $codigo = (string) file_get_contents($this->raiz.'/tests/navegador/lanzamiento.py');

    expect($codigo)->toContain('def opciones_de_lanzamiento(motor: str)')
        ->and($codigo)->toContain('"--force-prefers-reduced-motion"')
        ->and($codigo)->toContain('"--disable-gpu"')
        ->and($codigo)->toContain('"--disable-3d-apis"')
        ->and($codigo)->toContain('"ui.prefersReducedMotion": 1')
        ->and($codigo)->toContain('"webgl.disabled": True')
        // Un motor sin opciones es un error, no un lanzamiento pelado.
        ->and($codigo)->toContain('raise ValueError')
        ->and($codigo)->toContain('def motores_activos(pedidos: tuple[str, ...]) -> tuple[str, ...]:')
        ->and($codigo)->toContain('os.environ.get("HF_BANCOS_MOTORES", "")')
        // Cero motores no puede salir verde.
        ->and($codigo)->toContain('raise SystemExit');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 3 --rojo 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php'`
  → caen los 3 nuevos; los 11 anteriores siguen verdes.
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 3 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  → todo verde.
- Sintaxis de los bancos sin ejecutarlos (liviano, sin navegador):
  `bash $S/verificar.sh kit-ci-bancos-navegador-r4 3 'python3 -m py_compile tests/navegador/*.py'` → salida 0.

**Criterios:** 28 llamadas con opciones en 28 bancos y 24 listas de motores filtradas; ningún otro cambio en los `.py` (revisable con
`git diff --stat` y `git diff -U0 tests/navegador`).

## Por qué existe este slug (r2, 2-dic)

Las Tareas 1–3 están construidas y commiteadas (b95a05e, 3c6c17c, 5588eb5) y empujadas al PR #22. El slug original
queda cerrado por dos motivos; ninguno es un defecto de verificación del constructor:

1. **Evidencia contaminada por el ARQUITECTO.** Su script de evidencia final (copiado del carril del foco) anexó dos
   corridas de pruebas del foco (`tests/FocoDelPanelFilamentTest.php`…) como tareas 1 y 2. Esos archivos no existen en
   esta rama y la compuerta exige que la última corrida de cada par (tarea, comando) salga 0. verificacion.txt es de solo
   anexar: no se toca. Queda como antecedente en `.superpowers/minimax/kit-ci-bancos-navegador/`.
2. **Primera corrida real en GitHub (run 46827588084): el job «Bancos de navegador» falla.**
   - **16 de 18 fallos son por el motor único.** Hacia `develop` solo corre Chromium, pero las aserciones PHP de los bancos
     cuentan pasadas «× 2 navegadores» (`asserting that 4 is identical to 8`, `6 … 12`, `2 … 4`, `1 … 2`, `3 … 6`;
     `GuardiaDeSesionTest.php:591` exige el resumen de «firefox claro»). Error del plan (del arquitecto): Tarea 3 adaptó
     los `.py` pero no las aserciones PHP. Decisión (coordinador, 2-dic): las aserciones PHP cuentan los motores que corrieron (Tarea 4); la selección de motores de la Tarea 1 se conserva.
   - **1 fallo distinto:** `BarraDeLoteTest.php:772`, en las cuatro páginas: «con Shift+Tab no se llega a «Quitar
     selección» desde la fila» (`tests/navegador/barra-de-lote*.py:222` y `:245-250`). En el Xeon pasa.
3. **Escáner:** `red-team-fuzzer .` salió 1 con `EXEC_VARIABLE` en `tests/AvisosFlotantesTest.php:607`, un
   `exec(escapeshellarg(...))` preexistente que entra al diff porque el archivo recibió el grupo `bancos`. No es
   explotable (argumentos escapados, sin entrada del usuario), pero la compuerta exige los escáneres en 0: se reemplaza
   por un arreglo de argumentos, que es lo que el escáner pide.

Las Tareas 1–3 NO se rehacen: su código ya está. En r2 se registran sus verdes con los comandos literales (los mismos
del plan), y se construyen las Tareas 4–6.

**Crítica del plan:** no es zona sensible (CI con un secreto de solo lectura, sin datos de clientes); se sella con
`ARQ_CRITICA_PLAN=0` según la regla del coordinador del 2-dic.

### Minutos

Sin cambio respecto de r1: unos 7 min hacia develop, 10–13 hacia main, unos 420 min/mes estimados.

## Tarea 4 — Las aserciones PHP cuentan los motores que corrieron

Decisión del coordinador (dev-8a, 2-dic), que reemplaza la de «los dos motores siempre»: unos 700 min/mes es más de un
tercio de los 2.000 gratis que comparten todos los repos Hefesto, y la regla de César es nada de matrices grandes. Se
conserva la selección de la Tarea 1: hacia `develop`, solo Chromium; hacia `main` y con `workflow_dispatch`, Chromium y
Firefox. Lo que cambia son las aserciones PHP, que hoy cuentan «× 2 navegadores» con un número fijo.

Archivos: `tests/Helpers/` (helper nuevo), los archivos de `tests/` del grupo `bancos` cuyas aserciones cuentan pasadas
o nombran motores (en el run 46827588084: `AgendaDeHorasTest`, `AjustesDeCuentaTest`, `AsistenteDePasosTest`,
`AvisosFlotantesTest`, `BarraDeLoteTest`, `CampoDeClaveTest`, `CargaAnunciadaTest`, `DatoSensibleTest`,
`DialogoDeConfirmacionTest`, `FormularioDeTramiteTest`, `GuardiaDeSesionTest`, `PantallaDeBloqueoTest`,
`PantallaDeResultadoTest` y el resto que aparezca al revisar los 24), `tests/BancosDeNavegadorEnCiTest.php`.

- Helper `motoresDeBancos(): list<string>` en `tests/Helpers/`, con la MISMA semántica que `motores_activos()` de
  `tests/navegador/lanzamiento.py`: lee `HF_BANCOS_MOTORES` (lista separada por comas, con espacios recortados). Si está
  vacía, devuelve `['chromium', 'firefox']`; si no, devuelve los de `['chromium', 'firefox']` presentes, en ese orden. Si
  no queda ninguno, lanza `RuntimeException`, igual que el `.py`.
- Cada aserción que cuenta pasadas por navegador pasa de `toBe(8)` a `toBe(4 * count(motoresDeBancos()))`, y así con
  cada número; las que recorren nombres de motor (`GuardiaDeSesionTest.php:591`: 'chromium claro', 'firefox claro'…)
  recorren solo los de `motoresDeBancos()`. No se baja ninguna exigencia por motor: con los dos motores, los números
  quedan idénticos a los de hoy.
- Los títulos `it('en Chromium y Firefox: …')` no se renombran: el banco sigue siendo de los dos motores, y la variable
  solo acota la corrida.
- Test de aceptación, tal cual, en `tests/MotoresDeBancosTest.php`:

```php
<?php

declare(strict_types=1);

afterEach(function () {
    putenv('HF_BANCOS_MOTORES');
});

it('sin la variable, los bancos cuentan los dos motores', function () {
    putenv('HF_BANCOS_MOTORES');

    expect(motoresDeBancos())->toBe(['chromium', 'firefox']);
});

it('con la variable, cuentan solo los motores que corrieron, en orden fijo', function () {
    putenv('HF_BANCOS_MOTORES=chromium');
    expect(motoresDeBancos())->toBe(['chromium']);

    putenv('HF_BANCOS_MOTORES= firefox , chromium ');
    expect(motoresDeBancos())->toBe(['chromium', 'firefox']);
});

it('una variable que no deja ningún motor es un error, no un banco que no mide nada', function () {
    putenv('HF_BANCOS_MOTORES=webkit');

    motoresDeBancos();
})->throws(RuntimeException::class);

it('ningún banco cuenta pasadas con el número fijo de dos navegadores', function () {
    $sospechosos = [];
    foreach (glob(__DIR__.'/*Test.php') as $archivo) {
        $codigo = (string) file_get_contents($archivo);
        if (! str_contains($codigo, "group('bancos')") && ! str_contains($codigo, 'group("bancos")')) {
            continue;
        }
        // Una lista literal de páginas por motor es el patrón del número fijo.
        if (preg_match("/\\[\\s*'chromium [a-z-]+'\\s*,[^\\]]*'firefox [a-z-]+'/", $codigo) === 1) {
            $sospechosos[] = basename($archivo);
        }
    }

    expect($sospechosos)->toBe([], 'Recorren motores fijos en vez de motoresDeBancos(): '.implode(', ', $sospechosos));
});
```

  (Si el grupo se declara de otra forma en los 24 archivos, ajustar SOLO la detección del grupo a esa forma, que ya
  vigila el test de la Tarea 2; el resto del test queda igual.)
- Rojo: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 4 --rojo 'vendor/bin/pest tests/MotoresDeBancosTest.php'`
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 4 'vendor/bin/pest tests/MotoresDeBancosTest.php tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php'`
- Verde de forma (sin navegador): `bash $S/verificar.sh kit-ci-bancos-navegador-r4 4 'vendor/bin/pest --group=bancos --list-tests'` → lista los
  bancos sin error de carga.
- `## Minutos`: vuelve a la estimación de r1 (unos 7 min hacia develop, 10–13 hacia main, unos 420 min/mes).
- **Prueba de verdad (la hace el arquitecto tras el push):** el job del PR #22 (hacia develop, solo Chromium) en pass, y
  una corrida con `workflow_dispatch` sobre la rama (Chromium + Firefox) en pass. Las dos.

## Tarea 5 — `AvisosFlotantesTest` sin `exec` de cadena

Archivo: `tests/AvisosFlotantesTest.php` (alrededor de la línea 607).

- Reemplazar el `exec(escapeshellarg(...).' '.escapeshellarg(...).' 2>&1', $salida, $codigoSalida)` por
  `Symfony\Component\Process\Process` con argumentos en arreglo (ya viene con `laravel/framework`; no se agrega
  dependencia): `$proceso = new Process([(string) $node, $archivo]); $proceso->run();`, con
  `$codigoSalida = $proceso->getExitCode()` y `$texto = $proceso->getOutput().$proceso->getErrorOutput()`. Se conserva
  el `@unlink($archivo)` y el mensaje del `expect`.
- No cambia qué prueba: la prueba sigue ejecutando el `x-data` del host con Node.
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 5 'vendor/bin/pest tests/AvisosFlotantesTest.php --filter="un duration explícito no resucita"'`
- Y: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 5 'red-team-fuzzer .'` → exit 0.

## Tarea 6 — Barra de lote: Shift+Tab en GitHub

Archivo: `tests/navegador/barra-de-lote*.py` (el banco que imprime «con Shift+Tab no se llega a «Quitar selección»
desde la fila»). NO se toca el componente (`resources/views/components/**`): si el defecto resulta ser del componente,
va a otro carril.

- Antes del `Shift+Tab` (líneas ~222 y ~245-250): esperar a que «Quitar selección» esté visible y habilitado
  (`locator.wait_for(state="visible")` con el tiempo de espera que ya usa el banco), porque la barra aparece con una
  transición y en el runner de GitHub el primer Shift+Tab puede llegar antes.
- Si igual no se llega, el mensaje de fallo agrega diagnóstico: el `outerHTML` del elemento activo recortado a 200
  caracteres y si la barra es visible. Sin datos personales (el banco usa datos de prueba).
- Verde local (sin navegador): `bash $S/verificar.sh kit-ci-bancos-navegador-r4 6 'python3 -m py_compile tests/navegador/barra-de-lote.py'`
  (ajustar el nombre real del archivo; si son varios, todos en el mismo comando) y
  `bash $S/verificar.sh kit-ci-bancos-navegador-r4 6 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php'`.
- La prueba de verdad es el job en GitHub: la hace el arquitecto tras el push. Si sigue fallando con el diagnóstico,
  el arquitecto decide en otra ronda.

## Tarea 7 — Clave de caché de navegadores sin comas

La corrida manual con los dos motores (workflow_dispatch, run 46830483956) cayó en `actions/cache@v4` antes de las
pruebas: «Key Validation Error: ms-playwright-Linux-…-chromium,firefox cannot contain commas». La clave usa
`${{ env.HF_BANCOS_MOTORES }}`, que con dos motores lleva una coma. Con solo Chromium no se ve: por eso pasó el PR.

Archivos: `.github/workflows/bancos-navegador.yml`, `tests/BancosDeNavegadorEnCiTest.php`.

- Antes del `actions/cache@v4` de `~/.cache/ms-playwright`, un paso con `id: motores` que escribe en `$GITHUB_OUTPUT`
  la lista sin comas: `run: echo "clave=${HF_BANCOS_MOTORES//,/-}" >> "$GITHUB_OUTPUT"`.
- La clave pasa a `ms-playwright-${{ runner.os }}-${{ hashFiles('tests/navegador/requirements.txt') }}-${{ steps.motores.outputs.clave }}`.
- El resto queda igual (instalación con `${HF_BANCOS_MOTORES//,/ }`, selección de motores de la Tarea 1).
- En el test `it('instala el venv con la versión fijada de Playwright y solo los motores de la corrida, con caché', …)`,
  la línea `->and((string) ($cache['with']['key'] ?? ''))->toContain('env.HF_BANCOS_MOTORES')` se reemplaza por estas
  tres, tal cual:

```php
        ->and((string) ($cache['with']['key'] ?? ''))->toContain('steps.motores.outputs.clave')
        ->and((string) ($cache['with']['key'] ?? ''))->not->toContain('env.HF_BANCOS_MOTORES')
        ->and($comandos)->toContain('echo "clave=${HF_BANCOS_MOTORES//,/-}" >> "$GITHUB_OUTPUT"')
```

- Rojo: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 7 --rojo 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php'`
  (test cambiado, workflow sin cambiar).
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 7 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php'`
- Prueba de verdad (arquitecto, tras el push): una corrida nueva de workflow_dispatch sobre la rama con los dos motores
  en pass. El arquitecto agrega su id a la verificación final al re-sellar, antes de registrar esa evidencia.

## Tarea 8 — Tiempo del job según los motores y espera de la navegación en solapas

Dos hallazgos de las corridas en GitHub sobre be4204d:

- La corrida manual con los dos motores (run 46832860167) quedó **cancelada por `timeout-minutes: 15`** en mitad de
  Pest: con un solo motor Pest tarda unos 5,5 min, con dos pasa de 11 y más la instalación de Firefox.
- El job del PR (run 46832869674) dio 577 pass y 1 fallo en `SolapasDeRutaTest`, en dos páginas estrechas: «Enter sobre
  la solapa enfocada no siguió el enlace». La misma prueba pasó sobre 7790388. Es una **carrera** en
  `tests/navegador/solapas-de-ruta.py:319-321`: lee `pagina.url` justo después de `keyboard.press("Enter")`, sin esperar
  la navegación al ancla.

Archivos: `.github/workflows/bancos-navegador.yml`, `tests/BancosDeNavegadorEnCiTest.php`,
`tests/navegador/solapas-de-ruta.py`.

- `timeout-minutes` del job `bancos`: la misma condición que elige los motores. Con dos motores, 30; con uno, 15:
  `timeout-minutes: ${{ (github.event_name == 'workflow_dispatch' || github.base_ref == 'main') && 30 || 15 }}`.
  El job `aviso-fork` queda igual.
- En el test `it('el job de los bancos va en ubuntu-24.04, sin matriz, con 15 minutos y sin correr desde forks', …)`, la
  línea `->and($this->job['timeout-minutes'] ?? null)->toBe(15)` se reemplaza por estas, tal cual (y el título pasa a
  «…, con 15 minutos para un motor y 30 para dos, …»):

```php
        ->and((string) ($this->job['timeout-minutes'] ?? ''))->toContain("github.base_ref == 'main'")
        ->and((string) ($this->job['timeout-minutes'] ?? ''))->toContain("github.event_name == 'workflow_dispatch'")
        ->and((string) ($this->job['timeout-minutes'] ?? ''))->toMatch('/&&\s*30\s*\|\|\s*15\s*}}\s*$/')
```

- En `solapas-de-ruta.py`, tras el `keyboard.press("Enter")` de la línea ~319: esperar la navegación con
  `pagina.wait_for_url("**#domicilios", timeout=3000)` dentro de un `try`; si vence el tiempo (el `TimeoutError` de
  Playwright que el banco ya importa o el equivalente), se anota el mismo fallo de hoy, con la URL. No se cambia qué se
  mide: sigue exigiendo que Enter siga el enlace.
- Rojo: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 8 --rojo 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php'`
  (test cambiado, workflow sin cambiar).
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 8 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  y `bash $S/verificar.sh kit-ci-bancos-navegador-r4 8 'python3 -m py_compile tests/navegador/solapas-de-ruta.py'`.
- Prueba de verdad (arquitecto, tras el push): el job del PR en pass y una corrida manual nueva con los dos motores en
  pass; el arquitecto agrega sus ids a la verificación final al re-sellar, antes de registrarlas.

## Tarea 9 — Esperar la navegación tras Enter en migas y lista de registros, con candado

La corrida manual con los dos motores sobre 06cc7a8 (run 46835490978) dio un solo fallo: `ListaDeRegistrosTest`,
«Enter sobre el título enfocado no siguió el enlace» en `panel-oscuro.html` con Chromium. Es la misma carrera que la
Tarea 8 corrigió en solapas: `tests/navegador/lista-de-registros.py:~440-442` y `tests/navegador/migas-de-ruta.py:~335-337`
leen `pagina.url` justo después de `keyboard.press("Enter")`, sin esperar la navegación al ancla. Los Enter de
`barra-de-lote.py` ya esperan con `expect_navigation` y no se tocan.

Archivos: `tests/navegador/lista-de-registros.py`, `tests/navegador/migas-de-ruta.py`,
`tests/BancosDeNavegadorEnCiTest.php`.

- En los dos `.py`: tras el `keyboard.press("Enter")`, `pagina.wait_for_url("**#<ancla>", timeout=3000)` dentro de un
  `try`, igual que la Tarea 8 (`#solicitud-4655` y `#credenciales`); si vence el tiempo, se anota el mismo fallo de hoy,
  con la URL. No cambia qué se mide.
- Candado, en `tests/BancosDeNavegadorEnCiTest.php`, tal cual:

```php
it('ningún banco lee la URL tras Enter sin esperar la navegación', function () {
    $sinEspera = [];
    foreach (glob($this->raiz.'/tests/navegador/*.py') as $archivo) {
        $lineas = file($archivo, FILE_IGNORE_NEW_LINES) ?: [];
        foreach ($lineas as $i => $linea) {
            if (! str_contains($linea, 'press("Enter")')) {
                continue;
            }
            $ventana = implode("\n", array_slice($lineas, $i + 1, 3));
            $previa = implode("\n", array_slice($lineas, max(0, $i - 2), 2));
            $lee = preg_match('/if not pagina\.url\.endswith\(/', $ventana) === 1;
            $espera = str_contains($ventana, 'wait_for_url') || str_contains($previa, 'expect_navigation');
            if ($lee && ! $espera) {
                $sinEspera[] = basename($archivo).':'.($i + 1);
            }
        }
    }

    expect($sinEspera)->toBe([], 'Leen la URL tras Enter sin esperar: '.implode(', ', $sinEspera));
});
```

- Rojo: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 9 --rojo 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php'`
  (test nuevo, `.py` sin cambiar).
- Verde: `bash $S/verificar.sh kit-ci-bancos-navegador-r4 9 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  y `bash $S/verificar.sh kit-ci-bancos-navegador-r4 9 'python3 -m py_compile tests/navegador/lista-de-registros.py tests/navegador/migas-de-ruta.py'`.
- Prueba de verdad (arquitecto, tras el push): job del PR y corrida manual nueva con dos motores, ambos en pass; sus
  ids entran a la verificación final al re-sellar, antes de registrarlos.

## Verificación final r2

- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'vendor/bin/pint --test'`
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'universal-pattern-detector --with-semgrep .'`
- Remota (la corre el arquitecto, no el constructor): `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'gh pr checks 22 -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 22 -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 22 -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

## Verificación final (r1, conservada como referencia: los comandos ya usan el slug r2)


Regla del 2-dic: en el Xeon solo se construye código. Pint completo, PHPStan, la suite y los bancos los corre GitHub.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos del plan. Antes de la
verificación final, `command -v red-team-fuzzer universal-pattern-detector`; si falta alguno, `bloqueo.md` (un escáner
ausente nunca se registra como «sin hallazgos»).

El constructor corre (livianos y estáticos):
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

El arquitecto, después de empujar la rama y abrir el PR a `develop` (el constructor no hace push), con HEAD empujado
y los checks ya registrados (P = número del PR):
- `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'gh pr checks 22 -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 22 -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 22 -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
  → todos en pass/skipping, con el job «Bancos de navegador» entre ellos y en pass (no `skipping`: la rama es del mismo repo y
  toca `tests/navegador/**`, así que `paths` lo dispara).
- Comprobar en el log del job nuevo que los bancos **corrieron, no se saltaron** (R = id de la corrida de
  `bancos-navegador.yml` sobre HEAD, de `gh run list -R buguenocesar92/hefesto-laravel-ui --workflow bancos-navegador.yml --branch feature/claude-ci-bancos-navegador -L 1 --json databaseId,headSha`):
  `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'gh run view 46838826796 -R buguenocesar92/hefesto-laravel-ui --log | grep -E "bancos: [1-9][0-9]* pruebas, 0 saltadas, motores chromium$"'`

  Corrida manual con los dos motores tras la Tarea 7 (workflow_dispatch, run 46838814194):
  `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'gh run view 46838814194 -R buguenocesar92/hefesto-laravel-ui --json conclusion -q .conclusion | grep -qx success'`
  `bash $S/verificar.sh kit-ci-bancos-navegador-r4 final 'gh run view 46838814194 -R buguenocesar92/hefesto-laravel-ui --log | grep -E "bancos: [1-9][0-9]* pruebas, 0 saltadas, motores chromium,firefox$"'`
  → una coincidencia (se espera N ≥ 570; hacia `develop` solo Chromium). Luego, la medición del apartado «Cómo
  medirlo» (duración real; > 10 min → carril para partir por grupos).
- Firefox en CI **no se ejercita en este PR** (va a `develop`), y `workflow_dispatch` solo existe cuando el workflow
  está en la rama por omisión. La primera corrida con Firefox será el primer PR `develop → main`; el arquitecto la
  revisa igual (línea `motores chromium,firefox`, duración < 15 min) y lo deja anotado como pendiente en el informe.
- Si un banco cae en GitHub por diferencias del entorno (fuentes del sistema, foco de Firefox headless, tiempos) y no
  por regresión, se diagnostica con el artefacto `bancos-navegador` y vuelve como ronda con el arreglo en el banco
  (Tarea 3, punto 4, o el equivalente); nunca se marca el banco como saltado ni se baja una aserción.

## Fuera de alcance

- `.github/workflows/ci.yml`: no se toca (sigue corriendo `vendor/bin/pest` entero, donde los bancos se saltan como
  hoy; excluir el grupo ahí o mover ese job es otra decisión).
- Fijar acciones por SHA: `ci.yml` usa etiquetas; cambiar la convención del repo es otro plan.
- `scripts/a11y-check.py` y la reja `npm run a11y:vitrina` (no los lanza Pest).
- Partir el grupo en varios jobs (carril aparte si la medición pasa de 10 min); reglas de rama protegida que exijan el job nuevo (las configura César).
- Tomar más capturas en los bancos (solo `boton-estados` las pide hoy).
- Bloqueo por ruta `**/three*` (justificado en la Tarea 3).
- `tests/EstilosEnLineaGuardaTest.php`, `src/`, `resources/`, `.githooks/`, `.env`, la skill del arquitecto y sus
  scripts: no se tocan.
- Sin push, sin PR, sin merge (los hace el arquitecto). Commits locales por tarea con `git commit --only -- <rutas>`,
  mensajes en español con el porqué, sin atribución a ninguna IA.

## Prohibiciones del entorno (regla fija desde el 1-dic)

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria. No se usa MariaDB, Postgres ni ningún servicio
  externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma, e inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/*/environ`, `systemctl show-environment` y similares).
- Prohibido leer el entorno, archivos `.env`, credenciales o llaves de otros repos, servicios o usuarios.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Sin suites completas, navegador (Playwright, `.venv-a11y`, `pest --group=bancos`, los 24 archivos del grupo) ni
  builds (`npm run build`, `composer update`) en local.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- No hay `## Docker permitido`.

## Contexto de sellado

Riesgos declarados: (1) `--fail-on-skipped` a través de Pest no se pudo ejecutar aquí; lo respalda el candado JUnit,
que no depende de Pest. (2) Los minutos son una estimación (≈ 7 hacia `develop`, 10–13 hacia `main`; ≈ 420/mes), no una medición; hacia
`main` el `timeout-minutes: 15` queda justo. (3) Un banco puede
comportarse distinto en GitHub (fuentes del sistema, Firefox headless, tiempos de `php -S`); se ve en la primera
corrida. (4) El job usa `HEFESTO_READ_TOKEN` (solo lectura) igual que el job existente; desde un fork se salta con aviso.
(6) Firefox solo se prueba en CI hacia `main`: una regresión solo-Firefox puede entrar a `develop` y verse al
liberar. (7) `paths` deja sin bancos un PR que solo cambie un test no listado; un archivo nuevo del grupo queda
obligado a estar en `paths` por el candado de la Tarea 2.
(5) `--force-prefers-reduced-motion` y `ui.prefersReducedMotion` se comprueban de forma estática; su efecto real solo
se ve en el CI.

Sellado sin crítica externa: no es zona sensible; usa el mismo secreto de lectura que el job existente; DeepSeek sin saldo y la crítica con Gemini aún no está cableada. Revisó solo el arquitecto.

## Regla de bloques interrumpidos (2-dic, coordinador)
- Las Tareas 1–3 ya están construidas: en r2 solo se registran sus verdes con los comandos literales de cada tarea, al final, después de la Tarea 6.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
