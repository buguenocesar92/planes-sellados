<!-- crítica: claude (claude-fable-5-2), 2026-11-30T16:21:09-03:00 -->
# Crítica del plan `filament-5122` (discapacidad-graneros)

El plan es sólido en lo esencial, pero tiene siete defectos que un implementador literal no resolverá solo, más dos observaciones menores. Solo pude leer archivos (sin shell ni grep), así que marco lo que no pude comprobar.

## Objeciones

1. **El humo de assets de la Tarea 2 (`plan.md:300`) corre `suite.sh` sin el «entorno de suite».** Contradice la regla de `plan.md:31-33` («toda corrida de `suite.sh` va con este prefijo exacto»).
   - Sin el prefijo, `suite.sh:19` usa la base `sistema_test` y `suite.sh:44` solo corre `migrate --force`: no hay `shield:generate`, ni `db:seed`, ni `SEED_DEMO_PASSWORD`. El `suite-base.log` contra el que se compara se generó con otra base y con siembra.
   - **Corrección:** anteponer en `:300`, tras `carga-segura di5122-assetsR2 --`, el mismo `env SUITE_DB=graneros_test SUITE_PRE="…" SUITE_ENV="…"` literal de `plan.md:33`.

2. **Ese humo no prueba la republicación, y la «Respuesta 8» (`plan.md:348`) lo presenta como si lo hiciera.**
   - `tests/Feature/AssetsDelPanelPublicadosTest.php:21` solo mira URLs con `/vendor/`; los assets de Filament viven en `/js/filament/…`.
   - `tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php:25,54` solo pide `/discapacidad/login`, que no carga `select.js`.
   - Pasaría igual con los `select.js` de 5.12.1.
   - **Corrección:** decir en `:297-300` y `:348` que el humo solo detecta regresión del layout y de los assets de `/vendor/`. La evidencia de republicación son los `cmp` y la idempotencia.

3. **Los rojos de la Tarea 2 no muestran su causa, y uno puede dar rojo por un motivo equivocado.**
   - `plan.md:270` usa `cmp -s` y `plan.md:285` usa `git diff --quiet`: ambos son mudos, y `plan.md:79` exige que la salida muestre la causa.
   - En `:270`, si una ruta de `vendor/…/dist/` no existe, `cmp -s` falla igual y el rojo «vale». `vendor/` no existe hoy en el worktree, así que `vendor/filament/filament/dist/index.js` queda NO VERIFICADO.
   - **Corrección para `:270`, `:290` y `:295`:** anteponer `test -f` de los seis archivos (si falta alguno, `bloqueo.md`, no rojo), y reemplazar los `cmp -s` por `sha256sum` de los seis archivos seguido de `cmp` sin `-s`.
   - **Corrección para `:285`:** agregar antes `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/;` para que la lista quede en `verificacion.txt`.

4. **`command -v red-team-fuzzer universal-pattern-detector` (`plan.md:207`) probablemente sale 0 con que exista uno solo.** Es mi lectura del builtin de bash; NO VERIFICADO por ejecución (se comprueba con `bash -c 'command -v ls noexiste_xyz; echo $?'`).
   - **Corrección:** `command -v red-team-fuzzer && command -v universal-pattern-detector`.
   - Sí verifiqué que ambos binarios existen y aceptan `--base` y `--with-semgrep` (`red-team-fuzzer:569`, `universal-pattern-detector:1770,1773`), según el subagente de lectura.

5. **La comprobación de directorio es tautológica.** `plan.md:103-105` y `:207` usan `test "$PWD" = …` dentro de `verificar.sh`, que siempre hace `cd "$raiz"` antes (`verificar.sh:73`).
   - Los comandos que dependen del directorio actual corren fuera de `verificar.sh`: la receta de composer, los `sed` de `:226,236,238`, y `php85-test`, que monta `$PWD` (`php85-test:7`).
   - `plan.md:190` usa `git rev-parse --show-toplevel`, que también es cierto desde un subdirectorio.
   - **Corrección:** agregar `test "$PWD" = /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 &&` al inicio del comando de `:190`, y repetirlo delante de cada `sed` y de cada llamada directa a `php85-test` o a la receta.

6. **«Fuera de alcance» contradice la Tarea 1.** `plan.md:359` excluye «el resto de la tabla de versiones y la cabecera de `CLAUDE.md`», pero `plan.md:237-238` edita esa cabecera (`CLAUDE.md:220`) y la verificación 5 exige numstat `2\t2`.
   - **Corrección:** reescribir `:359` como «Cualquier línea de `CLAUDE.md` distinta de `:220` y `:226`; el título de `LayoutDelPanelRenderizadoTest.php`».

7. **El re-registro tras el commit de la Tarea 1 es ambiguo.** `plan.md:262-264` dice «las verificaciones… que comparan `--numstat` o `sha256` contra BASE y la de alcance», sin nombrarlas.
   - **Corrección:** «volver a registrar, con el mismo literal, las verificaciones 4, 5 y 6». La 10 no aplica: no hay `.php` en el diff.

## Observaciones menores

8. **La verificación 8 (`plan.md:257`) puede bloquear por entorno después de haber tocado el lock.** Exige salida 0 de siete archivos en un entorno que no es el del CI: el CI arma su entorno desde una plantilla (`ci-cd.yml:170-173`) y `suite.sh` no. No pude leer esa plantilla (el hook lo impide): NO VERIFICADO.
   - **Corrección:** agregar al Paso 0, tras `:201`, una verificación que corra esos mismos siete archivos sobre BASE con el entorno de suite. Se espera que el único fallo posible sea ninguno; cualquier fallo ahí va a `bloqueo.md` antes del update.

9. **`CHANGELOG.md` existe con sección «Sin publicar» (`CHANGELOG.md:5`) y el plan no lo menciona.** La regex de `alcance.sh` (`plan.md:296,319`) rechazaría tocarlo. No pude comprobar si #143 anotó la subida a 5.12.1.
   - **Corrección:** decidirlo por escrito. O una línea en «Sin publicar» dentro de la Tarea 1 (sumando `CHANGELOG\.md` a las regex de `:255`, `:296`, `:319` y al `--only` de `:261`), o listarlo en «Fuera de alcance» con el motivo.

## Verificado sin objeción

- `composer.json:15,33,61-64,101-103` y los dos `sed` de `CLAUDE.md:220,226` calzan con el texto real.
- `ConfiguracionCoherenteTest.php:8-14` lee `filament/filament` del lock y lo busca en `CLAUDE.md`, como dice el plan.
- `OverrideDeLayoutDeFilamentTest.php:23`, `LayoutDelPanelRenderizadoTest.php:53`, `UsuariosSinEscaladaTest.php:33,46` y `MuniUiAlDiaTest.php:36` son lo que el plan cita.
- `ci-cd.yml:66-72,101-106,179-205` y `phpunit.xml:29-30` coinciden con la descripción del job.
- `tests/bootstrap.php` aborta si la base no contiene «test»; `graneros_test` y `sistema_test` pasan.
- Los ayudantes hacen lo que el plan afirma: `solo-filament.py:29` exige al menos un cambio; `comparar.sh:9` falla si la suite no terminó; `alcance.sh:17`; `audit-cero.sh` sale 0/1/2.
- `.githooks/pre-commit` corre gitleaks, y Pint y PHPStan solo sobre `.php` preparados.
- Seguridad: `composer-privado.sh` entrega la credencial solo al proceso de composer y no la imprime; no encontré exposición de secretos ni mezcla de entidades.

## No verificado

- Los literales de `composer.lock` de la tabla de `plan.md:59-70`.
- El conteo «26 `fillForm`» y si hay otros tests que fijen `5.12.1`.
- Los sha de los assets y del layout en 5.12.2.
- La imagen docker `seguridad-graneros-app:php2shell-8.5.12`.
- Que `filament:upgrade` arranque sin red ni base de datos dentro de `php85-test`.

Las guardas del plan convierten cualquier desvío en estos puntos en `bloqueo.md`, no en un resultado falso.

CRITICA: OBJECIONES
