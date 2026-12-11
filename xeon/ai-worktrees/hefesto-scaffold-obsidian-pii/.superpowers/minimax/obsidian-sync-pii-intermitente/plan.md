# Plan — `obsidian-sync-pii-intermitente`: los temporales de los tests de Obsidian no simulan teléfonos

Slug: `obsidian-sync-pii-intermitente` · Repo: `/home/cesar/ai-worktrees/hefesto-scaffold-obsidian-pii`
(Hefesto-spa/hefesto-scaffold) · Rama: `bugfix/obsidian-sync-pii-intermitente`, desde `origin/develop` =
`ba97066ee5ac76536a9dd07516a0baf6e2792791`. Arquitecto: Opus (10-dic-2026).

## Datos de cliente: no

## Diagnóstico (medido el 10-dic)

1. **Síntoma.** `tests/Generador/ObsidianSyncTest.php:329` («--estricto sale 1 si la bóveda tiene PII en una nota humana…»)
   falla a veces: `hallazgos_sanitizacion` trae, además del correo de `adr-1.md:3`, un `telefono` en la **línea 6** de
   notas generadas.
2. **No es el reloj.** Todo lo que el test hace con fechas está fijo: `obsSync` pasa `--fecha` = `obsFecha()` =
   `'2026-11-27'` (`ObsidianSyncTest.php:28-31,148-159`), y los commits de los repos de prueba usan
   `GIT_AUTHOR_DATE`/`GIT_COMMITTER_DATE` fijos (`:104-109`), así que sus SHA son deterministas. En `generador/Obsidian`
   la única hora del sistema es `date('Y-m-d')` como respaldo cuando falta `--fecha` (`ComandoObsidianSync.php:88`,
   `SincronizacionAutomatica.php:29`). `Carbon::setTestNow` no aplica: el generador no usa Carbon.
3. **Causa real: el nombre aleatorio del temporal.** `obsTmp()` (`ObsidianSyncTest.php:57-64`) arma la raíz con
   `sys_get_temp_dir().'/obsidian-sync-'.bin2hex(random_bytes(6))`: 12 hexadecimales al azar. La línea 6 de cada nota es
   `repo_local: <esa ruta>/…` (`generador/Obsidian/RenderizadorDeFicha.php:19-29`: `---`, `tipo`, `dominio`, `estado`,
   `stack`, `repo_local`). El patrón `telefono` de `generador/Obsidian/Sanitizador.php:27`,
   `/(?<!\d)(?:\+?56\s?)?9\s?\d{4}\s?\d{4}(?!\d)/`, encuentra un móvil chileno cuando el sufijo trae `9` + 8 dígitos
   rodeados de letras (p. ej. `a912345678bc`).
   Reproducción del arquitecto (script aparte, sin tocar el repo):
   `Sanitizador::hallazgos("---\ntipo: proyecto\ndominio: hefesto\nestado: activo\nstack: []\nrepo_local: /tmp/obsidian-sync-a912345678bc/personal/hefesto-pos\n")`
   = `[['tipo' => 'telefono', 'linea' => 6]]`; y sobre 200 000 sufijos `bin2hex(random_bytes(6))`, el patrón acierta en
   el 0,15 % (por temporal; el test crea varias notas por corrida).
4. **El detector está bien.** Una cadena `9XXXXXXXX` aislada es lo que el detector debe marcar; no se relaja.
   Lo que se corrige es el test: sus temporales no deben poder contener dígitos.
5. El mismo patrón está en los 8 temporales de los tests de Obsidian (todos terminan en rutas que se escriben en notas
   o se sanitizan): `ObsidianSyncAvisosTest.php:36`, `ObsidianSyncClasificadorTest.php:38,218`,
   `ObsidianSyncEscritorTest.php:34`, `ObsidianSyncOcultosTest.php:25`, `ObsidianSyncRestosTest.php:27`,
   `ObsidianSyncSeguridadTest.php:20`, `ObsidianSyncTest.php:59`.
6. El encabezado «Lo escribió el arquitecto: el constructor NO lo modifica» está en `ObsidianSyncTest.php:23-26`,
   `ObsidianSyncAvisosTest.php:20`, `ObsidianSyncClasificadorTest.php:15`, `ObsidianSyncEscritorTest.php:17`,
   `ObsidianSyncRestosTest.php:16` y `ObsidianSyncSeguridadTest.php:14`. **El arquitecto autoriza aquí** cambiar en cada
   uno de los 7 archivos solo la(s) línea(s) del diagnóstico 5 (el sufijo del temporal) y agregar la carga del helper
   (`require_once __DIR__.'/Nucleo/ayudas.php';` más una línea en blanco); nada más de esos archivos.
7. **Dónde va el helper.** `tests/Pest.php` viaja a cada proyecto generado (`generador/Operaciones/Exclusiones.php:100`
   solo excluye `tests/Generador`), así que el helper **no** va ahí. El repo ya tiene el patrón: `tests/Generador/Nucleo/ayudas.php:16-24`
   (funciones globales con guarda `function_exists`, cargadas con `require_once __DIR__.'/Nucleo/ayudas.php';`, p. ej.
   `GeneradorEligeFrontendTest.php:11`). En los 7 archivos, la línea siguiente al último `use` es una línea en blanco.
8. Local sin `.env`: los tests salen con avisos de `phpdotenv` (`.env` no existe) que no son fallos; el CI los corre con
   su entorno.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: un helper de test y ocho reemplazos.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <repo>` y `env -C <repo> …`.
- TDD: rojo con `env -C <repo> bash $S/verificar.sh obsidian-sync-pii-intermitente 1 --rojo '<cmd>'` **antes** de
  cualquier cambio fuera del test nuevo; luego el cambio y el verde. `verificacion.txt` es de solo anexar.
- Local: tests de `tests/Generador/ObsidianSync*` (no usan base de datos), `php -l` y Pint por `~/bin/carga-segura`.
  Prohibido: suite completa, PHPStan del repo, E2E, Docker, `composer update`, subir `CARGA_MAX*`.
- Commits: `git -C <repo> -c core.fsmonitor=false commit --only -m "<mensaje dado>" -- <rutas>`. Español, sin atribución
  a IA, sin `--no-verify`, sin `*_OMITIR`. Nunca reset --hard, rebase, push, PR ni borrar ramas.
- No se toca `generador/` (el detector y el renderizador quedan iguales).
- Si algo no cuadra con el diagnóstico: `.superpowers/minimax/obsidian-sync-pii-intermitente/bloqueo.md` con la salida y parar.

## Tarea 1 — Temporales sin dígitos en los tests de Obsidian

**Pasos:**
1. Crear `tests/Generador/ObsidianSyncTemporalesTest.php`:
   ```php
   <?php

   declare(strict_types=1);

   use Generador\Obsidian\Sanitizador;

   require_once __DIR__.'/Nucleo/ayudas.php';

   /*
    * Causa del fallo intermitente de ObsidianSyncTest («--estricto sale 1 si la bóveda tiene PII…»): el temporal se
    * llamaba con 12 hexadecimales al azar y, si traían un 9 y ocho dígitos seguidos, la línea `repo_local:` de la nota
    * parecía un móvil chileno. El detector hace bien en marcarlo; lo que no puede pasar es que el test lo provoque.
    */

   it('una ruta con un 9 y ocho dígitos seguidos se lee como teléfono en la línea 6 de la nota (la causa)', function () {
       $nota = "---\ntipo: proyecto\ndominio: hefesto\nestado: activo\nstack: []\nrepo_local: /tmp/obsidian-sync-a912345678bc/personal/hefesto-pos\n";

       expect(Sanitizador::hallazgos($nota))->toBe([['tipo' => 'telefono', 'linea' => 6]]);
   });

   it('el sufijo de los temporales de los tests de Obsidian son 12 letras minúsculas, sin dígitos', function () {
       for ($i = 0; $i < 500; $i++) {
           expect(sufijoTemporalSinDigitos())->toMatch('/^[a-z]{12}$/');
       }
   });

   it('los temporales de los tests de Obsidian usan el sufijo sin dígitos', function () {
       $conHex = [];
       $sinHelper = [];
       $temporales = 0;
       foreach (glob(__DIR__.'/ObsidianSync*Test.php') ?: [] as $archivo) {
           if (basename($archivo) === 'ObsidianSyncTemporalesTest.php') {
               continue;
           }
           foreach (file($archivo) ?: [] as $n => $linea) {
               $donde = basename($archivo).':'.($n + 1);
               if (str_contains($linea, 'bin2hex(random_bytes(')) {
                   $conHex[] = $donde;
               }
               if (str_contains($linea, "sys_get_temp_dir().'/obsidian-")) {
                   $temporales++;
                   if (! str_contains($linea, 'sufijoTemporalSinDigitos()')) {
                       $sinHelper[] = $donde;
                   }
               }
           }
       }

       expect($conHex)->toBe([])
           ->and($sinHelper)->toBe([])
           ->and($temporales)->toBe(8);
   });

   it('el helper del sufijo no viaja a los proyectos generados', function () {
       expect((string) file_get_contents(base_path('tests/Pest.php')))->not->toContain('sufijoTemporalSinDigitos')
           ->and(elArbolBaseDejaAfuera('tests/Generador/Nucleo/ayudas.php'))->toBeTrue();
   });
   ```
2. Registrar el rojo (primera línea de la verificación). Se espera: los casos 1 y 4 verdes (caracteriza la causa con el detector
   actual), el 2 rojo (`sufijoTemporalSinDigitos` no existe) y el 3 rojo con las 8 líneas del diagnóstico 5. Copiar a
   `.superpowers/minimax/obsidian-sync-pii-intermitente/reporte.md` la lista del caso 3. Si el caso 1 sale rojo,
   `bloqueo.md` (el diagnóstico estaría mal) y parar. Si el caso 3 trae en `$conHex` o `$sinHelper` una línea distinta
   de las 8 del diagnóstico 5, o `$temporales` ≠ 8, `bloqueo.md` con la salida y parar. El caso 4 sale verde ya en el rojo
   (aún no hay helper en ningún lado): es regresión del destino.
3. En `tests/Generador/Nucleo/ayudas.php`, al final del archivo, agregar (no se toca `tests/Pest.php`):
   ```php
   if (! function_exists('sufijoTemporalSinDigitos')) {
       /**
        * Sufijo para carpetas temporales de tests: 12 letras minúsculas al azar, sin
        * dígitos. Los tests de Obsidian escriben la ruta del temporal en las notas, y
        * un sufijo hexadecimal con un 9 y ocho dígitos seguidos lo marca el
        * sanitizador como teléfono (ver ObsidianSyncTemporalesTest).
        */
       function sufijoTemporalSinDigitos(): string
       {
           $letras = 'abcdefghijklmnopqrstuvwxyz';
           $sufijo = '';
           for ($i = 0; $i < 12; $i++) {
               $sufijo .= $letras[random_int(0, 25)];
           }

           return $sufijo;
       }
   }
   ```
4. En los 7 archivos del diagnóstico 5: (a) justo después de la línea en blanco que sigue al último `use`, insertar
   `require_once __DIR__.'/Nucleo/ayudas.php';` y una línea en blanco; (b) en las 8 líneas del diagnóstico 5, reemplazar
   `bin2hex(random_bytes(6))` por `sufijoTemporalSinDigitos()`. Nada más cambia en esos archivos (diagnóstico 6).
5. Commit: `git -C <repo> add tests/Generador/ObsidianSyncTemporalesTest.php` (archivo nuevo) y luego el commit `--only`
   de abajo.
6. Registrar el verde (lee `HEAD`: va **después** del commit).

**Tests de aceptación:** los 4 casos de `ObsidianSyncTemporalesTest.php`: el 1 y el 4 en verde antes y después
(caracterizan la causa y el destino del helper); el 2 y el 3 en rojo antes del cambio y en verde después;
regresión: todos los `tests/Generador/ObsidianSync*Test.php` en verde (sin fallos; los avisos de `.env` no cuentan).

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-scaffold-obsidian-pii bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh obsidian-sync-pii-intermitente 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura obs-pii-t1 -- ./vendor/bin/pest tests/Generador/ObsidianSyncTemporalesTest.php --colors=never'
env -C /home/cesar/ai-worktrees/hefesto-scaffold-obsidian-pii bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh obsidian-sync-pii-intermitente 1 'XDEBUG_MODE=off ~/bin/carga-segura obs-pii-t1 -- ./vendor/bin/pest tests/Generador/ObsidianSync*Test.php --colors=never && test -z "$(git status --porcelain -- tests generador)" && test "$(git diff --numstat ba97066ee5ac76536a9dd07516a0baf6e2792791 HEAD -- generador | wc -l)" = 0 && for f in Avisos Escritor Ocultos Restos Seguridad ""; do test "$(git diff --numstat ba97066ee5ac76536a9dd07516a0baf6e2792791 HEAD -- tests/Generador/ObsidianSync${f}Test.php | cut -f1,2)" = "$(printf "3\t1")" || { echo "cambio de más en ObsidianSync${f}Test.php"; exit 1; }; done && test "$(git diff --numstat ba97066ee5ac76536a9dd07516a0baf6e2792791 HEAD -- tests/Generador/ObsidianSyncClasificadorTest.php | cut -f1,2)" = "$(printf "4\t2")" && test -z "$(git diff --name-only ba97066ee5ac76536a9dd07516a0baf6e2792791 HEAD -- tests/Pest.php)"'
```
(La segunda corre todos los `ObsidianSync*Test.php` (incluido `ObsidianSyncAjustesTest.php`) y fija que todo está
commiteado, que `generador/` y `tests/Pest.php` no cambiaron y, con `--numstat`, que cada archivo suma solo el `require_once`
y su línea en blanco y cambia solo la línea del sufijo (3 agregadas y 1 borrada; 4 y 2 en el Clasificador).)

**Commit:** `test(obsidian): los temporales de los tests ya no llevan dígitos al azar; un 9 y ocho dígitos en la ruta se leía como teléfono`
(rutas: `tests/Generador/Nucleo/ayudas.php tests/Generador/ObsidianSyncTemporalesTest.php` y los 7 archivos `tests/Generador/ObsidianSync*Test.php` tocados).

## Tarea final

Constructor (local):
```bash
env -C /home/cesar/ai-worktrees/hefesto-scaffold-obsidian-pii bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh obsidian-sync-pii-intermitente final 'F=$(git diff --name-only --diff-filter=d ba97066ee5ac76536a9dd07516a0baf6e2792791 HEAD -- "*.php"); XDEBUG_MODE=off ~/bin/carga-segura obs-pii-pint -- ./vendor/bin/pint --test $F'
env -C /home/cesar/ai-worktrees/hefesto-scaffold-obsidian-pii bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh obsidian-sync-pii-intermitente final 'red-team-fuzzer --base ba97066ee5ac76536a9dd07516a0baf6e2792791 . && universal-pattern-detector --with-semgrep --base ba97066ee5ac76536a9dd07516a0baf6e2792791 .'
```
`universal-pattern-detector` excluye `tests/` y todo el diff es de tests: su salida (0 archivos analizados) se anota
así en `reporte.md` y **no** cuenta como evidencia de seguridad.
Si Pint falla: `./vendor/bin/pint $F`, `commit --only -m "style: formato de Pint" -- <archivos>` y repetir.
Arquitecto (tras el push; Pest completo, PHPStan nivel 8 y E2E en el CI):
```bash
env -C /home/cesar/ai-worktrees/hefesto-scaffold-obsidian-pii bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh obsidian-sync-pii-intermitente final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```

## Publicación (arquitecto, tras APROBADO)

Esperar a que la PR #274 esté MERGED (coordinador, 10-dic): #274 (serde_json por RUSTSEC en `core-rs`) destraba el job
de auditoría de dependencias que hoy deja en rojo la CI de todo PR del repo; sin ella el CI de esta rama no puede salir
verde. Si #274 se cierra sin merge, se sigue sin esperar y se reporta el estado del CI tal cual. Integrar develop si la rama quedó detrás (merge normal). Push
de `bugfix/obsidian-sync-pii-intermitente`, PR a `develop`, CI verde, y con `<sha>` = HEAD empujado:
`test "$(gh api repos/Hefesto-spa/hefesto-scaffold/compare/develop...<sha> --jq .behind_by)" = 0 && gh pr merge <n> -R Hefesto-spa/hefesto-scaffold --merge --match-head-commit <sha>`.

## Sellado forzado (César, 10-dic)

Tres rondas de crítica Opus (`sellar-obs-1..3.log`). La 3.ª solo trajo dos objeciones menores de redacción (conteo de
casos en «Tests de aceptación» y numeración 7b/7 del diagnóstico), ambas aplicadas; no cambian tests ni comandos. Lo que
no pudo comprobar: `red-team-fuzzer --base` existe (`red-team-fuzzer --help`: `[--base BASE]`, comprobado por el arquitecto).
Se sella con `ARQ_CRITICA_PLAN=0`.

## Fuera de alcance

- Cambiar `Sanitizador` (el detector) o `RenderizadorDeFicha`.
- Los otros ~80 tests del repo que usan `bin2hex(random_bytes(` en temporales que no pasan por el sanitizador.
- Push, PR, merge (arquitecto), Docker, `composer update`.

PLAN_LISTO
