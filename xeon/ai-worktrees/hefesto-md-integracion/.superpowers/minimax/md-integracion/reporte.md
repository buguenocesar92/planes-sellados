# Reporte — md-integracion

| Tarea | Estado | Commit |
|---|---|---|
| 1 `./scaffold test --all` | Hecha, verde | acfe39b |
| 2 Arnés de paridad | Hecha, verde (2/2; ruff y mypy limpios) | a198b79 |
| 3 Filament 5 contra manifiestos compilados (re-plan v2, dentro de `packages/hefesto-php`) | Hecha, verde (932 tests del paquete, PHPStan limpio, `composer.json` raíz intacto) | 0a19175 |
| 4 CI motor-declarativo.yml | Hecha, verde | 3992927 |
| 5 Pipeline Aegis + README | Hecha; los 5 comandos salen 0 tras la Tarea 6 | 2acafee |
| 6 Rojo preexistente de `security` | Hecha, verde (`composer audit` limpio, suite raíz 1457 passed) | 55d4572 |

## Desviaciones y decisiones

- **T1**: `agregarPlan()` quedó como método privado (igual que `lintPlan`) y no como closure, porque
  PHPStan nivel 8 perdía el tipo `list<string>` en los arrays pasados por referencia. `cwd` se rechaza
  si empieza con `/` o contiene `..`, tal cual lo dice el plan.
- **T2**: `phpstan.neon` suma un `ignoreErrors` acotado (`class.notFound`, `#Hefesto\\Declarativo\\#`,
  solo en `tools/motor-declarativo/runtime-php.php`). La app raíz no puede depender de `hefesto/php`
  (lo impide el candado `PaqueteDelNucleoNoViajaTest`), así que PHPStan no ve esas clases. Queda fuera
  de los bloques `sólo-en-el-scaffold` porque `tools/motor-declarativo/` viaja al proyecto generado.
  Vectores y candado corren en un solo proceso por runtime (61 + 3 casos). Si un runtime no arranca,
  se registra como mismatch `id: "*"`: nunca se salta.
- **T3**: bloqueada porque contradice `tests/Generador/PaqueteDelNucleoNoViajaTest.php:24-37` y el
  build de Docker (`.dockerignore` excluye `packages`). Los 6 tests pasaban con `require-dev` (más
  `Schema::make(new FormularioFalso)`, que Filament 5.10 necesita), pero el candado prohíbe también
  `require-dev` y los repositorios path. Revertí todo; en `bloqueo.md` hay tres opciones.
- **T4**: el Wasm se construye con `working-directory: core-rs`, para que cargo respete
  `rust-toolchain.toml`, llamando a `$GITHUB_WORKSPACE/core-rs/npm/validator-wasm/scripts/build.sh`.
  En runners sin rustup se agrega `~/.cargo/bin` a `$GITHUB_PATH`. PHP 8.4 usa el mismo SHA de
  `shivammathur/setup-php` que `integracion-nucleo.yml`; uv 0.13.8, el SHA de `data-py.yml`.
  `check-workflow-policy.sh` y `check-toolchain-pins.sh`, en verde. El CI real no se ejecutó: no hubo push.
- **T5**: la primera corrida de `test --all` falló en 2 tests de `DescripcionesDelNucleoRustTest`. Los
  crates `hefesto-validator` y `hefesto-validator-wasm` no aparecían en `core-rs/README.md` ni en la
  ficha de `presets/rust-wasm/preset.json`, aunque el preset sí los copia. Quedó corregido en 2acafee.

## Re-plan v2 (sesión 2)

- **T3**: `ContratoCompiladoTest.php` con los 6 casos, lee `schemas/modulos` vía `dirname(__DIR__, 5)` y falla con
  mensaje claro si falta el compilado. Reutiliza los fixtures existentes (`RemateResourceFalso`, `OnboardingResourceFalso`,
  `FormularioFalso`). El `Fieldset` de `coordenadas` no tiene `getName()` en Filament 5: el test comprueba su posición y tipo.
  Las marcas viejas de la T3 v1 (`tests/Feature/MotorDeclarativo`) quedaron como `VERIFICAR-RETIRADO`, con su salida intacta.
- **T6, dependencias**: el comando del plan con `--with-dependencies` también subía `egulias/email-validator`,
  `masterminds/html5` y `symfony/polyfill-php85`, y llevaba `league/csv` a 9.30.0. Eso incumple el criterio («solo
  `symfony/*` y `league/csv`, parche mínimo»). Se rehízo desde el lock de HEAD, sin `--with-dependencies` y con
  `--with league/csv:9.29.1`, nombrando las dependencias symfony necesarias. Quedan: `league/csv` 9.28.0→9.29.1 y
  `symfony/{routing,http-kernel,http-foundation,mailer,mime,html-sanitizer,var-dumper}`→v8.1.12.
- **T6, SecretosDeArchivo**: se usa `realpath` con contención bajo `realpath($directorio)`, y se lee `$real`. Con eso,
  semgrep `p/php` ya no marca `tainted-filename`: antes daba 3 hallazgos en las líneas 41 y 45, ahora 0. Lo comprobé sobre
  la misma clase. Por eso no se agregaron las anotaciones `nosemgrep`, que el plan pide solo si el hallazgo persiste.

## Resultados finales (verificacion.txt)

- `./scaffold test --all --json`: ok, `skipped: []`. Pest raíz: 1456 passed / 2 risky / 6 skipped.
  Además pasan esquemas-ui, cargo, node:core-wasm, node:validator-wasm, data-py,
  npm:hefesto-astro-ui, npm:hefesto-mobile-ui, pest:hefesto-php y paridad.
- `./scaffold lint --strict --json`: ok (pint, phpstan, npm-lint).
- `./scaffold security --sbom --sast --sca --json`: exit 0 tras la Tarea 6 (el `sbom.cdx.json` que genera se borró del árbol).
- Segunda corrida completa en serie, tras T3 y T6: los cinco comandos salen 0 y `test --all` da `skipped: []`.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO.

## Entorno usado (no queda en el repo)

La suite Pest corrió contra una MariaDB efímera propia (127.0.0.1:3417), con `APP_KEY` y `DB_*` por
variables de entorno. No hay credenciales en los comandos ni en `verificacion.txt`. Sin `APP_KEY`,
2 tests de `HigieneDeDespliegueTest` fallan por el entorno; es un problema ya conocido.

## Deuda señalada

- `tools/motor-declarativo/` y `.github/workflows/motor-declarativo.yml` viajan al proyecto generado,
  pero sin `core-rs/`, `data-py/` ni `packages/`. El workflow se omite con `::notice::`; el arnés, en
  cambio, no funciona ahí. Conviene sumarlos a `Exclusiones::delArbolBase` (queda fuera del alcance de este plan).
- La salida legible de `./scaffold test` (sin `--json`) no muestra `skipped`; solo aparece en el JSON.

## Corrección de la revisión 1

- Ítem 1 («Tarea 5 sin verificación en verde»): los cinco comandos de la Tarea 5 se habían registrado con
  `tarea=final`, y la compuerta exige un bloque verde con `tarea=5`. Volví a correrlos en serie con
  `verificar.sh md-integracion 5 …`. Los cinco salieron 0 (`verificacion.txt`, líneas 4750–5316); `test --all` dio
  `skipped: []` y la paridad dio 61 casos, 3 adulterados y 0 desajustes. No cambió código ni hubo commit nuevo.
  La suite corrió contra una MariaDB efímera propia (127.0.0.1:3421), con `APP_KEY` y `DB_*` por variable de
  entorno. La base ya está detenida y el `sbom.cdx.json` generado se borró.
- `comprobar-entrega.sh plan.md verificacion.txt` sale 0.
