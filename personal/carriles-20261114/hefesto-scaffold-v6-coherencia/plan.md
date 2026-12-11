# Plan sellado — Carril C1 `v6-coherencia`: cinco incoherencias del núcleo V6 entre código y documentos

- **Repo:** `hefesto-scaffold` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-scaffold-minimax-v6-coherencia` · **Rama:** `bugfix/minimax-v6-coherencia` · **Base:** `origin/develop` (`07c9e94`).
- **Constructor:** MiniMax. **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=codex,claude`. La Tarea 4 toca autenticación del gateway: si la aprobación sale provisional, la confirma Claude.
- **Carriles vecinos que NO se pisan:** `v6-ci-nucleo` (dueño de `.github/workflows/`) y el carril de `core-rs/crates/hefesto-crypto`.
- **Origen:** las incoherencias salieron al escribir `docs/superpowers/arquitectura/nucleo-v6.md` (rama `docs/claude-v6-arquitectura`, §1.5, §2.6 y §2.8). Las cinco se verificaron contra el código de esta base; las cinco resultaron ciertas.

## Diagnóstico

Entorno preparado en el worktree el 2026-11-14: `composer install --no-interaction` (salida 0). Línea base medida ese día, con los comandos exactos de este plan:

- `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/Nucleo tests/Generador/PresetsDelNucleoPoliglotaTest.php` → verde (el directorio `Nucleo` más ese archivo: más de 270 passed, 6 skipped, 0 failed).
- `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Feature/HeadlessRebuildOutboxRelevoTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php` → `26 passed`.
- `./vendor/bin/pint --test` → `passed`. `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
- `cd gateway-go && gofmt -l . && go vet ./... && go test ./... -race` → sin salida de `gofmt`, `go vet` limpio, los cinco paquetes `ok`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0 ambos.
- **Ojo:** `tools/dev/test-aislado.sh v6coh tests/Generador` (el directorio entero) NO sirve de verificación: trae 1 fallo previo y ajeno (`CmsAstroContractTest`, que necesita Node y la imagen `hefesto-php-runtime:local` no lo trae). Por eso este plan nombra siempre archivos o `tests/Generador/Nucleo`.

Hechos, uno por incoherencia:

1. **La ficha del preset `rust-wasm` y el README de `core-rs` describen un workspace que ya no existe.** `presets/rust-wasm/preset.json:4` dice «Todavía NO trae nada de WebAssembly (ni bindings ni paquete npm)», pero `presets/rust-wasm/Preset.php:17-21` copia `core-rs/` entero, y `core-rs/` contiene hoy `crates/hefesto-chile`, `crates/hefesto-crypto`, `crates/hefesto-wasm-bindings` y `npm/core-wasm`. `core-rs/README.md:10-11` lista un solo crate; `core-rs/README.md:28-37` enuncia «el crate no hace E/S» para todo el workspace (`hefesto-crypto` pide aleatoriedad al sistema); `core-rs/README.md:54-56` dice que lo lleva «el preset opcional que corresponda, si algún día existe». Esa ficha es lo que muestra `bin/scaffold catalogo`.
2. **`core-wasm.yml` viaja a todo proyecto generado.** `generador/Operaciones/Exclusiones.php:119-121` excluye `core-rs.yml`, `gateway-go.yml` y `data-py.yml` del árbol base, pero no `core-wasm.yml`. **Reproducido el 2026-11-14** generando un proyecto sin ningún `--with-*` (`php bin/scaffold new "Prueba Coh" <tmp> --shared=hefesto --port=8931 --no-up --no-git --no-assets`): su `.github/workflows/` quedó con `ci.yml`, `core-wasm.yml`, `desplegar.yml`, `migrar.yml`, `preview.yml` y `supply-chain.yml`, y sin `core-rs/`. El workflow se omite solo (`.github/workflows/core-wasm.yml:36-46`), así que no rompe: es ruido que el comentario de `Exclusiones.php:115-118` dice no querer. Corregirlo exige dos cosas a la vez: excluirlo del árbol base **y** que el preset `rust-wasm` lo copie, o un proyecto con `--with-rust-wasm` se quedaría con el paquete y sin su workflow.
3. **`dist/` del paquete npm viaja con el preset si existe en el checkout.** `core-rs/npm/core-wasm/.gitignore:1` ignora `/dist`, pero `CopiarArbol` no lee `.gitignore` (`generador/Operaciones/CopiarArbol.php:120-136`) y `Exclusiones::deArtefactosDeCompilacion()` (`generador/Operaciones/Exclusiones.php:149-158`) no tiene ninguna regla que case con `npm/core-wasm/dist`. **Comprobado el 2026-11-14** con el test de la Tarea 2 sobre el código de hoy: falla con «rust-wasm se llevaría npm/core-wasm/dist/hefesto_core_wasm_bg.wasm». `scripts/build.sh:23-25` es quien crea ese directorio.
4. **Dos formatos distintos bajo la misma cabecera `X-Hefesto-Signature`.** El gateway lee `X-Hefesto-Signature` (`gateway-go/internal/auth/hmac.go:51`) y exige `t=<unix>,v1=<64 hex>` (`gateway-go/internal/auth/hmac.go:149-177`). El webhook del CMS lee la misma cabecera (`app/Services/HeadlessApi/CmsWebhookSignature.php:36`) y exige `sha256=<64 hex>` (`app/Services/HeadlessApi/CmsWebhookSignature.php:57`); la misma cabecera la emite el relevo hacia GitHub y Cloudflare (`app/Services/HeadlessApi/CloudflareGitRebuilder.php:208-210`). Una petición lleva un solo valor por cabecera: con el HMAC del gateway activo delante de Laravel, la petición del webhook cae en `parseSignatureHeader` (`hmac.go:150-153`: una sola parte) y el gateway responde 401 antes de llegar a PHP; y si el cliente pone ahí la firma del gateway, es Laravel quien la rechaza por `invalid_signature_format`. El contrato `sha256=` es el que ya consumen terceros (está en `schemas/openapi/headless-v1.json` y `docs/HEADLESS-API-OPENAPI.md:21`); el del gateway no lo consume nadie todavía (versión 0.1.0, sin publicar, ningún `docker-compose*.yml` lo levanta).
5. **`docs/CONTRATO-CMS-ASTRO.md:73-75` promete una atomicidad que el código no da.** Dice que la fila del outbox «se escribe en la misma transacción que el cambio de negocio: no hay rebuild sin registro ni registro sin cambio». El observador escucha `created`, `updated` y `deleted` (`app/Observers/AutoHeadlessRebuildObserver.php:22-35`), que Eloquent emite **después** de ejecutar la sentencia, y la fila se inserta con `firstOrCreate` sin abrir transacción (`app/Services/HeadlessApi/CloudflareGitRebuilder.php:155-169`). Solo comparten transacción si quien guarda abrió una. El panel de este scaffold no la abre: `->databaseTransactions()` existe en Filament (`vendor/filament/filament/src/Panel/Concerns/HasDatabaseTransactions.php:11`) y `app/` no lo llama.

**Lo que NO se pudo ejecutar al redactar (el constructor lo descubre en su rojo/verde):** el hook de la sesión que redactó prohíbe editar código, así que solo se ensayaron las Tareas 1 y 2 (rojo y verde de la Tarea 1 vistos: 3 failed → 56 passed; rojo de la Tarea 2 visto: 3 failed por el motivo esperado). Los tests nuevos de las Tareas 3, 4 y 5 y el test «los workflows que copia rust-wasm…» de la Tarea 1 están escritos contra el código leído, **sin ejecutar**. Los rojos de las Tareas 3 y 5 se comprobaron por lectura (las frases que el test prohíbe están hoy en los archivos); el rojo de la Tarea 4 es un error de compilación (símbolos que aún no existen).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son dos reglas de exclusión, una operación más en un preset, un nombre de cabecera que pasa de literal a campo configurable y tres textos corregidos; no hay familias de algoritmos ni tres casos que justifiquen una abstracción. Un «proveedor de formatos de firma» en el gateway para un solo formato sería anticipación.

## Decisiones de diseño

1. **El gateway cambia de cabecera; el webhook no se toca.** Cabecera propia por omisión `X-Hefesto-Gateway-Signature`, configurable con `HEFESTO_GW_HMAC_HEADER`. Porque el contrato `sha256=` del webhook ya está publicado en OpenAPI y lo consumen terceros, y el del gateway no tiene consumidores. Es un cambio incompatible para un cliente del gateway que firmara con la cabecera vieja: se documenta, y `HEFESTO_GW_HMAC_HEADER=X-Hefesto-Signature` devuelve el comportamiento anterior (con el choque incluido, dicho en el README).
2. **Nombre de cabecera acotado.** Solo `X-<letras, dígitos o guiones>`, hasta 64 caracteres, normalizado a la forma canónica, y nunca `X-Forwarded-*` ni `X-Real-Ip` (las reescribe el proxy, `gateway-go/internal/proxy/proxy.go:24-27`). Así no se puede apuntar el HMAC a `Authorization` ni a `Cf-Access-Jwt-Assertion`, que son de otros factores. Definir la cabecera sin secreto es un error de arranque: quien la configura cree tener HMAC activo.
3. **El gateway no borra su cabecera al reenviar.** Hoy tampoco la borra y cambiarlo es comportamiento nuevo sin que nadie lo pida; el valor es una firma ya gastada (la caché antirrepetición la rechaza). Queda fuera de alcance.
4. **Incoherencia 5: se corrige el documento, no el observador.** El observador corre en `created`/`updated`/`deleted`, cuando la sentencia del cambio ya se ejecutó: sin transacción de quien guarda ya está confirmada y el observador no puede meterla en una transacción propia. Hacerlo de verdad exigiría envolver el guardado (eventos `saving`/`deleting` o `->databaseTransactions()` en el panel), que cambia el comportamiento de todas las pantallas. Se documenta la verdad y se fija con tests que pasan hoy sin tocar `app/`.
5. **`core-wasm.yml` pasa a viajar con el preset `rust-wasm`.** Mismo trato que `core-rs.yml`. La versión del preset queda en `1.0.0` (la fija `PresetsDelNucleoPoliglotaTest`): todavía no hay proyectos generados con él que migrar.
6. **`dist` se excluye anclado (`/npm/core-wasm/dist`), no por nombre suelto.** Un `dist` sin anclar dejaría afuera cualquier directorio `dist` de código en el workspace; es el mismo criterio que `/target` y `/bin`.
7. **No se toca ningún workflow.** El comentario de `.github/workflows/core-wasm.yml:36-37` («también viaja a los proyectos generados, donde el paquete todavía no está») queda desactualizado y el job `generado` de `generador.yml` no comprueba que `core-wasm.yml` llegue: las dos cosas se le dejan anotadas al carril `v6-ci-nucleo` (ver «Fuera de alcance»).

## Reglas para el constructor (valen para todas las tareas)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. TDD: primero el test (rojo con `bash $S/verificar.sh v6-coherencia <N> --rojo '<cmd>'`), después el cambio mínimo, después el verde con `bash $S/verificar.sh v6-coherencia <N> '<cmd>'`. Todos los comandos se corren desde la raíz del worktree.
- Antes de la Tarea 1: `composer install --no-interaction` (el worktree nace sin `vendor/`).
- Tests PHP: **siempre** `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh <args de pest>`. Nunca `make test`, nunca `--parallel`. **Prohibido** usar contenedores o imágenes `scaffold-laravel-filament-pwa-app-*` (son de otra entidad) ni `TEST_AISLADO_DB`. Si el stack `hefesto-scaffold-app-*` no corre, se escribe `bloqueo.md`; no se busca otro contenedor. Esa imagen no trae bash, git ni node.
- Pint en el host: `./vendor/bin/pint --test` (no `test-aislado.sh --pint`). Si marca un archivo tocado por la tarea, se corrige con `./vendor/bin/pint <archivo>` y se vuelve a comprobar. PHPStan: `./vendor/bin/phpstan analyse --memory-limit=2G`.
- Go: desde `gateway-go/`, `gofmt -l .` sin salida, `go vet ./...` y `go test ./... -race`. Sin dependencias nuevas en `go.mod`.
- Un commit local por tarea: `git commit --only -- <rutas>`. Mensaje en español con el porqué, Conventional Commits. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`. Nada de `rebase`, `squash` ni `--amend`.
- **No tocar `.github/workflows/`** (ningún archivo) **ni `core-rs/crates/hefesto-crypto/`**: son de otros carriles. Tampoco `app/Observers/`, `app/Services/HeadlessApi/` ni `schemas/openapi/`: este plan no cambia el webhook ni el outbox.
- No tocar nada fuera de los archivos listados en cada tarea. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude` ni el arnés de revisión. No `push`, PR, merge ni `docker push`. No instalar toolchains.
- Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/v6-coherencia/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.
- Los tests de este plan son el contrato: se les puede pasar el formateador y hacer el ajuste mínimo que exija el linter o el compilador (un `import` que falte o sobre, partir una línea), pero **no se cambian, quitan ni debilitan casos ni aserciones**. Varios no pudieron ejecutarse al redactar (ver Diagnóstico): si uno falla por un defecto del propio test y no de la implementación, se escribe `bloqueo.md` con la salida completa; no se edita la aserción para que pase.
- Los mensajes de error y los logs no llevan nunca el secreto HMAC, firmas ni cuerpos de petición.
- Identificadores en inglés (los de Go) o como ya estén en el archivo (el generador está en español); comentarios y mensajes en español.

## Tarea 1

**`core-wasm.yml` deja de viajar en el árbol base y pasa a viajar con el preset `rust-wasm`.**

Archivos:
- `generador/Operaciones/Exclusiones.php` (modificar).
- `presets/rust-wasm/Preset.php` (modificar).
- `tests/Generador/Nucleo/ExclusionesTest.php` (modificar un test existente).
- `tests/Generador/PresetsDelNucleoPoliglotaTest.php` (modificar dos tests existentes, el origen falso y agregar un test). **Se autoriza cambiar las expectativas viejas** de `rust-wasm` en ese archivo: fijan el comportamiento que este plan corrige.

Cambios de producción:
- En `Exclusiones::delArbolBase()`, inmediatamente después de `['excluir', '/.github/workflows/core-rs.yml'],` agregar `['excluir', '/.github/workflows/core-wasm.yml'],`. En el comentario de las líneas 115-118 nombrar también `core-wasm.yml` como workflow del preset `rust-wasm`.
- En `presets/rust-wasm/Preset.php`, después de `new CopiarArchivo('.github/workflows/core-rs.yml'),` agregar `new CopiarArchivo('.github/workflows/core-wasm.yml'),`, y actualizar el docblock de la clase («y sus dos workflows»).

Tests (código completo de cada cambio):

1. `tests/Generador/Nucleo/ExclusionesTest.php`, test «los workflows del núcleo políglota viajan con su preset, no con el árbol base»: la lista del `foreach` pasa de `['core-rs', 'gateway-go', 'data-py']` a:

```php
    foreach (['core-rs', 'core-wasm', 'gateway-go', 'data-py'] as $nombre) {
```

2. `tests/Generador/PresetsDelNucleoPoliglotaTest.php`, función `origenFalsoDelNucleo()`: después de la línea `'.github/workflows/core-rs.yml' => "name: Core RS\n",` agregar:

```php
        '.github/workflows/core-wasm.yml' => "name: Core Wasm\n",
```

3. Mismo archivo, test «cada preset copia su directorio a un subdirectorio homónimo, con su workflow y sin artefactos»: la entrada `rust-wasm` de `$esperados` queda:

```php
        'rust-wasm' => ['.github/workflows/core-rs.yml', '.github/workflows/core-wasm.yml', 'core-rs/.gitignore', 'core-rs/Cargo.toml', 'core-rs/crates/hefesto-chile/src/lib.rs'],
```

4. Mismo archivo, test «el catálogo muestra las rutas con el subdirectorio y el workflow al final»: la expectativa queda:

```php
        ->toBe(['core-rs/.gitignore', 'core-rs/Cargo.toml', 'core-rs/crates/hefesto-chile/src/lib.rs', '.github/workflows/core-rs.yml', '.github/workflows/core-wasm.yml']);
```

5. Mismo archivo, test nuevo al final (agregar `use Generador\Operaciones\CopiarArchivo;` y `use Generador\Operaciones\Exclusiones;` a los `use` de la cabecera, en orden alfabético):

```php
it('los workflows que copia rust-wasm existen en el scaffold y no viajan en el árbol base', function () {
    // Las dos mitades de la misma regla: si el árbol base ya lo lleva, el
    // preset sobra; si el preset no lo lleva, el proyecto se queda sin él.
    $operaciones = Registro::desdeDirectorio(base_path('presets'))->preset('rust-wasm')->operaciones(proyectoSobreOrigen(base_path()));
    $workflows = [];
    foreach ($operaciones as $operacion) {
        if ($operacion instanceof CopiarArchivo) {
            $workflows[] = $operacion->relativa();
        }
    }

    expect($workflows)->toBe(['.github/workflows/core-rs.yml', '.github/workflows/core-wasm.yml']);
    foreach ($workflows as $workflow) {
        expect(is_file(base_path($workflow)))->toBeTrue("{$workflow} no existe en el scaffold")
            ->and(Exclusiones::delArbolBase()->dejaAfuera($workflow))->toBeTrue("{$workflow} viajaría también en el árbol base");
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-coherencia 1 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/Nucleo/ExclusionesTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php'`
- Verde: `bash $S/verificar.sh v6-coherencia 1 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/Nucleo tests/Generador/PresetsDelNucleoPoliglotaTest.php && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- Salida esperada del rojo (comprobada el 2026-11-14 con los cambios 1 a 4): fallan «los workflows del núcleo políglota viajan con su preset…», «cada preset copia su directorio…» (`No existe`/lista distinta) y «el catálogo muestra las rutas…»; con el cambio 5 falla además el test nuevo. Verde: 0 failed, al menos 270 passed; Pint `passed`; PHPStan `[OK] No errors`.

Criterios de aceptación: los tests pasan; `Exclusiones::delArbolBase()->dejaAfuera('.github/workflows/core-wasm.yml')` es `true`; el preset `rust-wasm` tiene exactamente dos `CopiarArchivo`; ningún archivo de `.github/workflows/` cambió (`git diff --stat 07c9e94 -- .github` vacío).

## Tarea 2

**El preset `rust-wasm` no se lleva el `dist/` del paquete npm.**

Archivos:
- `presets/rust-wasm/Preset.php` (modificar).
- `tests/Generador/PresetsDelNucleoPoliglotaTest.php` (sembrar el artefacto en el origen falso y agregar un test).

Cambio de producción: en `presets/rust-wasm/Preset.php`, `Exclusiones::deArtefactosDeCompilacion()` pasa a `Exclusiones::deArtefactosDeCompilacion('/npm/core-wasm/dist')` (anclado a la raíz de la copia, que es `core-rs/`; mismo mecanismo que `'/hefesto-gw'` en `presets/go-gateway/Preset.php:19`). `Exclusiones.php` no cambia: `deArtefactosDeCompilacion()` sin argumentos sigue devolviendo 8 reglas (lo fija `ExclusionesTest`).

Tests (código completo):

1. `tests/Generador/PresetsDelNucleoPoliglotaTest.php`, función `origenFalsoDelNucleo()`: después de la línea `'core-rs/crates/hefesto-chile/src/lib.rs' => "// lib\n",` agregar (las listas esperadas de la Tarea 1 **no cambian**: ese `dist/` no debe llegar):

```php
        // Lo que deja `scripts/build.sh` del paquete npm: git lo ignora, la copia no.
        'core-rs/npm/core-wasm/dist/hefesto_core_wasm_bg.wasm' => 'artefacto de wasm-bindgen',
        'core-rs/npm/core-wasm/dist/SHA256SUMS' => 'artefacto de wasm-bindgen',
```

2. Mismo archivo, test nuevo al final:

```php
it('rust-wasm no se lleva el dist/ que deja el build del paquete npm, y sí su fuente', function () {
    // `core-rs/npm/core-wasm/dist/` lo ignora git, pero CopiarArbol no lee
    // .gitignore: quien generaba tras construir el Wasm le dejaba al proyecto
    // un binario viejo que ningún commit del proyecto explica.
    $operaciones = Registro::desdeDirectorio(base_path('presets'))->preset('rust-wasm')->operaciones(proyectoSobreOrigen(base_path()));
    $arboles = array_values(array_filter($operaciones, fn (object $operacion): bool => $operacion instanceof CopiarArbol));

    expect($arboles)->toHaveCount(1);
    $exclusiones = $arboles[0]->exclusiones();
    foreach (['npm/core-wasm/dist/hefesto_core_wasm_bg.wasm', 'npm/core-wasm/dist/hefesto_core_wasm.js', 'npm/core-wasm/dist/SHA256SUMS', 'npm/core-wasm/node_modules/x/index.js', 'target/debug/x'] as $artefacto) {
        expect($exclusiones->dejaAfuera($artefacto))->toBeTrue("rust-wasm se llevaría {$artefacto}");
    }
    // Anclado al paquete: un `dist` en otra parte del workspace es fuente.
    foreach (['npm/core-wasm/package.json', 'npm/core-wasm/.gitignore', 'npm/core-wasm/scripts/build.sh', 'npm/core-wasm/test/contrato.test.mjs', 'crates/hefesto-wasm-bindings/src/lib.rs', 'crates/hefesto-chile/src/dist/mod.rs', 'Cargo.lock'] as $fuente) {
        expect($exclusiones->dejaAfuera($fuente))->toBeFalse("rust-wasm dejaría afuera {$fuente}");
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-coherencia 2 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/PresetsDelNucleoPoliglotaTest.php'`
- Verde: `bash $S/verificar.sh v6-coherencia 2 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/Nucleo tests/Generador/PresetsDelNucleoPoliglotaTest.php && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- Salida esperada del rojo (comprobada el 2026-11-14): 3 failed — «cada preset copia su directorio…» y «el catálogo muestra las rutas…» porque aparece `core-rs/npm/core-wasm/dist/…`, y el test nuevo con «rust-wasm se llevaría npm/core-wasm/dist/hefesto_core_wasm_bg.wasm». Verde: 0 failed, al menos 270 passed.

Criterios de aceptación: los tests pasan; `core-rs/npm/core-wasm/package.json`, `scripts/` y `test/` siguen viajando; `generador/Operaciones/Exclusiones.php` no cambió en esta tarea.

## Tarea 3

**La ficha de `rust-wasm` y el README de `core-rs` dicen lo que hay.**

Archivos:
- `presets/rust-wasm/preset.json` (modificar solo `descripcion`).
- `core-rs/README.md` (modificar tres secciones).
- `tests/Generador/DescripcionesDelNucleoRustTest.php` (nuevo).

Texto exacto de `descripcion` en `presets/rust-wasm/preset.json` (una sola línea JSON; el resto de la ficha no cambia, `version` sigue en `1.0.0`):

```text
Copia el workspace Rust del scaffold a core-rs/ del proyecto: los crates hefesto-chile (RUT, IVA, UF/UTM, DTE y totales de venta), hefesto-crypto (Argon2id, AES-256-GCM, índice ciego, árbol de Merkle, frase de recuperación y bóveda) y hefesto-wasm-bindings (enlace wasm-bindgen de RUT, IVA y la bóveda), más el paquete npm/core-wasm (@hefesto/core-wasm: scripts de build reproducible y tests de Node), con su Cargo.lock y su toolchain fijado. Trae dos workflows: core-rs.yml (fmt, clippy y tests) y core-wasm.yml (clippy wasm32, build reproducible y tests de Node). No trae el .wasm compilado: dist/ no viaja y se construye en el proyecto con scripts/build.sh, que exige wasm-bindgen-cli 0.2.130 y el destino wasm32-unknown-unknown. Exige Rust en el equipo y en el runner, no instala toolchains y no conecta nada con el código Laravel.
```

Cambios en `core-rs/README.md`:

1. El árbol de las líneas 6-12 queda:

````markdown
```
core-rs/
├── Cargo.toml            # workspace (resolver 2, lints heredados por los crates)
├── rust-toolchain.toml   # versión exacta del toolchain + clippy + rustfmt
├── crates/
│   ├── hefesto-chile/          # RUT, IVA, UF/UTM, DTE y totales de venta; sin E/S
│   ├── hefesto-crypto/         # contraseñas, sobre AEAD, índice ciego, Merkle, bóveda
│   └── hefesto-wasm-bindings/  # enlace wasm-bindgen de RUT, IVA y la bóveda
└── npm/
    └── core-wasm/        # paquete @hefesto/core-wasm: build reproducible y tests de Node
```
````

2. La sección `## La regla del crate: no hace E/S` pasa a titularse `## La regla de hefesto-chile: no hace E/S`; su primera frase en negrita pasa a `**hefesto-chile no hace entrada/salida.**`, y al final de la sección se agrega este párrafo:

```markdown
La regla es de `hefesto-chile`. `hefesto-crypto` tampoco abre red ni archivos, pero sí
pide aleatoriedad al sistema operativo (sales, nonces, claves): sus límites están en
`crates/hefesto-crypto/README.md`. El paquete `npm/core-wasm/` se construye con
`scripts/build.sh`, que deja el resultado en `dist/` (ignorado por git).
```

3. La última sección, titulada «¿Viaja esto a un proyecto generado?», conserva su encabezado de nivel 2 tal cual y su cuerpo (hoy tres líneas) se reemplaza por:

```markdown
Solo si se pide. `generador/Operaciones/Exclusiones.php` excluye `/core-rs` del árbol
base, y el preset opcional `rust-wasm` (`--with-rust-wasm`, o `scaffold add rust-wasm`)
copia el workspace entero —los tres crates y `npm/core-wasm/`— junto con los workflows
`core-rs.yml` y `core-wasm.yml`. No viajan `target/`, `node_modules/` ni
`npm/core-wasm/dist/`: el `.wasm` se construye en el proyecto.
```

Test completo (`tests/Generador/DescripcionesDelNucleoRustTest.php`):

```php
<?php

declare(strict_types=1);

use Generador\Registro\Registro;

/**
 * La ficha del preset rust-wasm es lo que muestra `bin/scaffold catalogo`, y
 * el README de core-rs lo que lee quien abre el workspace. Las dos quedaron
 * describiendo un solo crate y «nada de WebAssembly» cuando el preset ya
 * copiaba tres crates y el paquete npm. Los crates se leen del disco: sumar
 * uno sin nombrarlo en los dos textos hace fallar este test.
 */
function cratesDelNucleoRust(): array
{
    $crates = array_map(basename(...), glob(base_path('core-rs/crates/*'), GLOB_ONLYDIR) ?: []);
    sort($crates);

    return $crates;
}

it('el workspace tiene los crates que este test espera encontrar', function () {
    expect(cratesDelNucleoRust())->toContain('hefesto-chile', 'hefesto-crypto', 'hefesto-wasm-bindings')
        ->and(is_file(base_path('core-rs/npm/core-wasm/package.json')))->toBeTrue();
});

it('la ficha de rust-wasm cuenta lo que el preset copia de verdad', function () {
    $descripcion = Registro::desdeDirectorio(base_path('presets'))->ficha('rust-wasm')->descripcion;

    foreach ([...cratesDelNucleoRust(), 'npm/core-wasm', 'core-rs.yml', 'core-wasm.yml', 'dist/', 'wasm-bindgen-cli'] as $esperado) {
        expect(str_contains($descripcion, $esperado))->toBeTrue("la ficha de rust-wasm no menciona {$esperado}");
    }
    expect(str_contains($descripcion, 'Todavía NO'))->toBeFalse('la ficha sigue diciendo que el preset no trae WebAssembly')
        ->and(str_contains($descripcion, 'ni bindings ni paquete npm'))->toBeFalse('la ficha sigue negando los bindings y el paquete npm');
});

it('el README de core-rs nombra cada crate, el paquete npm y el preset que lo lleva', function () {
    $readme = (string) file_get_contents(base_path('core-rs/README.md'));

    foreach (cratesDelNucleoRust() as $crate) {
        expect(str_contains($readme, "{$crate}/"))->toBeTrue("core-rs/README.md no lista el crate {$crate}");
    }
    foreach (['npm/', 'core-wasm/', '`rust-wasm`', '--with-rust-wasm', 'core-wasm.yml', '**hefesto-chile no hace entrada/salida.**'] as $esperado) {
        expect(str_contains($readme, $esperado))->toBeTrue("core-rs/README.md no menciona {$esperado}");
    }
    expect(str_contains($readme, 'si algún día existe'))->toBeFalse('el README sigue diciendo que el preset no existe')
        ->and(str_contains($readme, '**El crate no hace entrada/salida.**'))->toBeFalse('el README sigue aplicando la regla de hefesto-chile a todo el workspace');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-coherencia 3 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/DescripcionesDelNucleoRustTest.php'`
- Verde: `bash $S/verificar.sh v6-coherencia 3 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/DescripcionesDelNucleoRustTest.php tests/Generador/Nucleo tests/Generador/PresetsDelNucleoPoliglotaTest.php && ./vendor/bin/pint --test'`
- Salida esperada del rojo: el primer test pasa; los otros dos fallan («la ficha de rust-wasm no menciona hefesto-chile» —la ficha de hoy no nombra ningún crate— y «core-rs/README.md no lista el crate hefesto-crypto»). Verde: 0 failed, al menos 273 passed (`PresetsRealesTest` y `ContratosDePresetsTest` siguen exigiendo una descripción de más de 200 caracteres; `CatalogoTest` exige que el catálogo la imprima entera).

Criterios de aceptación: los tres tests pasan; `preset.json` sigue siendo JSON válido con los mismos campos; `core-rs/crates/hefesto-crypto/` no cambió; ningún otro párrafo del README cambió.

## Tarea 4

**El gateway firma en su propia cabecera, `X-Hefesto-Gateway-Signature`, configurable.**

Archivos:
- `gateway-go/internal/auth/hmac.go` (modificar).
- `gateway-go/internal/auth/hmac_test.go` (modificar: tres literales y dos tests nuevos).
- `gateway-go/internal/config/config.go` (modificar).
- `gateway-go/internal/config/config_test.go` (agregar un test).
- `gateway-go/internal/server/server.go` (modificar una línea).
- `gateway-go/internal/server/server_test.go` (modificar: tres literales, imports y un test nuevo).
- `gateway-go/README.md` (modificar).
- **Se autoriza cambiar los literales `"X-Hefesto-Signature"` de los tests existentes** por la constante nueva: fijan la cabecera vieja. Son exactamente seis: `hmac_test.go:31`, `:91`, `:96` y `server_test.go:194`, `:321`, `:384`. El vector `hmacV1` y el del README **no cambian**: el nombre de la cabecera no entra en la cadena firmada.

Contrato exacto:

```go
// gateway-go/internal/auth/hmac.go

// DefaultSignatureHeader es la cabecera propia del gateway. No es
// X-Hefesto-Signature: esa la usa el webhook del CMS con otro formato
// (sha256=<hex>) y una petición lleva un solo valor por cabecera.
const DefaultSignatureHeader = "X-Hefesto-Gateway-Signature"

// NewHMAC conserva su firma y lee DefaultSignatureHeader.
func NewHMAC(secret []byte, tolerance time.Duration, now func() time.Time, maxBody int64) *HMAC

// WithHeader cambia la cabecera que lee Check. Con "" conserva la que tenía.
// Devuelve el mismo verificador para encadenar; se llama antes de servir peticiones.
func (h *HMAC) WithHeader(name string) *HMAC
```

- `HMAC` gana un campo `header string`; `Check` lee `r.Header.Get(h.header)` en vez del literal. Nada más cambia en `Check`: formato `t=…,v1=…`, cadena firmada, tolerancia, caché antirrepetición y tope de cuerpo quedan igual.

```go
// gateway-go/internal/config/config.go
type Config struct {
	// … campos actuales …
	HMACHeader string // HEFESTO_GW_HMAC_HEADER, por defecto "X-Hefesto-Gateway-Signature"
}
```

- `Load` deja siempre `cfg.HMACHeader` con un valor: `auth.DefaultSignatureHeader` si `HEFESTO_GW_HMAC_HEADER` viene vacía (`config` importa `internal/auth`; `auth` no importa `config`, no hay ciclo).
- Si viene con valor: `strings.TrimSpace`, luego `http.CanonicalHeaderKey`, y se valida contra `^X-[A-Za-z0-9-]{1,62}$`. Se rechaza además si empieza por `X-Forwarded-` o es `X-Real-Ip`. Todo rechazo agrega **un** error cuyo texto contiene `HEFESTO_GW_HMAC_HEADER` y no repite el valor recibido.
- Si `HEFESTO_GW_HMAC_HEADER` viene con valor y `HEFESTO_GW_HMAC_SECRET_FILE` viene vacía: error `HEFESTO_GW_HMAC_HEADER exige HEFESTO_GW_HMAC_SECRET_FILE`.
- La cabecera sola no cuenta como factor: `sinFactores` no cambia.

```go
// gateway-go/internal/server/server.go, paso 5
hmacAuth := auth.NewHMAC(cfg.HMACSecret, defaultHMACTolerance, now, cfg.MaxBodyBytes).WithHeader(cfg.HMACHeader)
```

(Un `config.Config` armado a mano con `HMACHeader` vacío —como en los tests existentes— usa la de omisión.)

Tests, código completo.

1. `gateway-go/internal/auth/hmac_test.go`: en `firmada` (línea 31) y en `TestHMACOtraRutaOMetodoNoPasa` (líneas 91 y 96) el literal `"X-Hefesto-Signature"` pasa a `DefaultSignatureHeader`. Tests nuevos al final del archivo:

```go
func TestHMACCabeceraPropiaPorOmision(t *testing.T) {
	if DefaultSignatureHeader != "X-Hefesto-Gateway-Signature" {
		t.Fatalf("cabecera por omisión inesperada: %q", DefaultSignatureHeader)
	}
	// La firma del gateway puesta en la cabecera del webhook del CMS ya no se lee.
	r := httptest.NewRequest(http.MethodPost, "/api/v1/pagos?x=1", strings.NewReader(hmacBody))
	r.Header.Set("X-Hefesto-Signature", "t=1794600000,v1="+hmacV1)
	if got := nuevo(hmacT).Check(r); !errors.Is(got, ErrMissingCredential) {
		t.Fatalf("la cabecera del webhook no es la del gateway: quería ErrMissingCredential, obtuve %v", got)
	}
	// La firma del webhook (sha256=…) en la cabecera del gateway es una credencial inválida.
	if got := nuevo(hmacT).Check(firmada("sha256="+hmacV1, hmacBody)); !errors.Is(got, ErrInvalidCredential) {
		t.Fatalf("el formato del webhook no es una firma del gateway: obtuve %v", got)
	}
}

func TestHMACCabeceraConfigurable(t *testing.T) {
	ok := "t=1794600000,v1=" + hmacV1
	heredada := func() *http.Request {
		r := httptest.NewRequest(http.MethodPost, "/api/v1/pagos?x=1", strings.NewReader(hmacBody))
		r.Header.Set("X-Hefesto-Signature", ok)
		return r
	}

	if err := nuevo(hmacT).WithHeader("X-Hefesto-Signature").Check(heredada()); err != nil {
		t.Fatalf("con la cabecera heredada configurada debe pasar: %v", err)
	}
	if err := nuevo(hmacT).WithHeader("x-hefesto-signature").Check(heredada()); err != nil {
		t.Fatalf("el nombre de la cabecera no distingue mayúsculas: %v", err)
	}
	if got := nuevo(hmacT).WithHeader("X-Hefesto-Signature").Check(firmada(ok, hmacBody)); !errors.Is(got, ErrMissingCredential) {
		t.Fatalf("configurada otra cabecera, la de omisión ya no cuenta: obtuve %v", got)
	}
	if err := nuevo(hmacT).WithHeader("").Check(firmada(ok, hmacBody)); err != nil {
		t.Fatalf("WithHeader(\"\") conserva la de omisión: %v", err)
	}
}
```

2. `gateway-go/internal/config/config_test.go`: test nuevo al final (no se toca la tabla de `TestLoad`):

```go
func TestLoadCabeceraHMAC(t *testing.T) {
	cargar := func(env map[string]string) (*Config, error) {
		return Load(
			func(k string) string { return env[k] },
			func(path string) ([]byte, error) {
				if path == "/run/secrets/hmac" {
					return []byte(strings.Repeat("a", 32) + "\n"), nil
				}
				return nil, errors.New("archivo no encontrado")
			},
		)
	}
	conHMAC := func(cabecera string) map[string]string {
		env := map[string]string{
			"HEFESTO_GW_UPSTREAM":         "http://127.0.0.1:8000",
			"HEFESTO_GW_HMAC_SECRET_FILE": "/run/secrets/hmac",
		}
		if cabecera != "" {
			env["HEFESTO_GW_HMAC_HEADER"] = cabecera
		}
		return env
	}

	validas := []struct{ nombre, valor, quiere string }{
		{"por omisión es la cabecera propia del gateway", "", "X-Hefesto-Gateway-Signature"},
		{"se puede volver a la heredada", "X-Hefesto-Signature", "X-Hefesto-Signature"},
		{"se recorta y se normaliza a la forma canónica", "  x-mi-firma  ", "X-Mi-Firma"},
		{"64 caracteres es el largo máximo", "X-" + strings.Repeat("a", 62), "X-A" + strings.Repeat("a", 61)},
	}
	for _, c := range validas {
		t.Run(c.nombre, func(t *testing.T) {
			cfg, err := cargar(conHMAC(c.valor))
			if err != nil {
				t.Fatalf("error inesperado: %v", err)
			}
			if cfg.HMACHeader != c.quiere {
				t.Fatalf("HMACHeader: quería %q, obtuve %q", c.quiere, cfg.HMACHeader)
			}
		})
	}

	invalidas := []struct{ nombre, valor string }{
		{"con espacios", "X Hefesto Firma"},
		{"sin prefijo X-", "Authorization"},
		{"la de Cloudflare Access", "Cf-Access-Jwt-Assertion"},
		{"con dos puntos", "X-Firma:"},
		{"con salto de línea", "X-Firma\r\nX-Otra: 1"},
		{"reservada del proxy", "X-Forwarded-For"},
		{"reservada del proxy en minúsculas", "x-real-ip"},
		{"65 caracteres", "X-" + strings.Repeat("a", 63)},
		{"solo el prefijo", "X-"},
	}
	for _, c := range invalidas {
		t.Run(c.nombre, func(t *testing.T) {
			cfg, err := cargar(conHMAC(c.valor))
			if err == nil {
				t.Fatalf("esperaba error, obtuve cfg=%+v", cfg)
			}
			if !strings.Contains(err.Error(), "HEFESTO_GW_HMAC_HEADER") {
				t.Fatalf("el error no nombra la variable: %q", err.Error())
			}
		})
	}

	t.Run("la cabecera sin secreto es un error de arranque", func(t *testing.T) {
		_, err := cargar(map[string]string{
			"HEFESTO_GW_UPSTREAM":      "http://127.0.0.1:8000",
			"HEFESTO_GW_BEARER_SHA256": validHash,
			"HEFESTO_GW_HMAC_HEADER":   "X-Mi-Firma",
		})
		if err == nil {
			t.Fatal("esperaba error: se configuró la cabecera sin HEFESTO_GW_HMAC_SECRET_FILE")
		}
		for _, sub := range []string{"HEFESTO_GW_HMAC_HEADER", "HEFESTO_GW_HMAC_SECRET_FILE"} {
			if !strings.Contains(err.Error(), sub) {
				t.Fatalf("error %q no contiene %q", err.Error(), sub)
			}
		}
	})

	t.Run("la cabecera sola no cuenta como factor de autenticación", func(t *testing.T) {
		_, err := cargar(map[string]string{
			"HEFESTO_GW_UPSTREAM":    "http://127.0.0.1:8000",
			"HEFESTO_GW_HMAC_HEADER": "X-Mi-Firma",
		})
		if err == nil || !strings.Contains(err.Error(), "el gateway no arranca sin autenticación") {
			t.Fatalf("debía fallar cerrado, obtuve %v", err)
		}
	})

	t.Run("sin HMAC la configuración igual trae la cabecera por omisión", func(t *testing.T) {
		cfg, err := cargar(map[string]string{
			"HEFESTO_GW_UPSTREAM":      "http://127.0.0.1:8000",
			"HEFESTO_GW_BEARER_SHA256": validHash,
		})
		if err != nil {
			t.Fatalf("error inesperado: %v", err)
		}
		if cfg.HMACHeader != "X-Hefesto-Gateway-Signature" {
			t.Fatalf("HMACHeader por omisión inesperado: %q", cfg.HMACHeader)
		}
	})
}
```

3. `gateway-go/internal/server/server_test.go`: agregar a los imports `"regexp"`, `"sync"` y `"github.com/buguenocesar92/hefesto-scaffold/gateway-go/internal/auth"`; en las líneas 194, 321 y 384 el literal `"X-Hefesto-Signature"` pasa a `auth.DefaultSignatureHeader`. Test nuevo al final:

```go
// El webhook del CMS (Laravel) exige X-Hefesto-Signature: sha256=<64 hex>.
// Con el gateway delante, su firma (t=…,v1=…) tiene que viajar en otra cabecera
// o una de las dos verificaciones rechaza siempre la petición.
func TestServerConviveConLaFirmaDelWebhookDelCMS(t *testing.T) {
	formatoWebhook := regexp.MustCompile(`^sha256=[a-f0-9]{64}$`)

	var mu sync.Mutex
	llamadas := 0
	firmaVista := ""
	upstreamSrv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		mu.Lock()
		llamadas++
		firmaVista = r.Header.Get("X-Hefesto-Signature")
		mu.Unlock()
		// La misma comprobación de formato que CmsWebhookSignature::verify.
		if !formatoWebhook.MatchString(r.Header.Get("X-Hefesto-Signature")) {
			w.WriteHeader(http.StatusUnauthorized)
			_, _ = w.Write([]byte(`{"error":"invalid_signature_format"}`))
			return
		}
		w.WriteHeader(http.StatusAccepted)
		_, _ = w.Write([]byte(`{"accepted":true}`))
	}))
	defer upstreamSrv.Close()

	u, err := url.Parse(upstreamSrv.URL)
	if err != nil {
		t.Fatal(err)
	}

	hmacKey := bytes.Repeat([]byte("k"), 32)
	claveWebhook := bytes.Repeat([]byte("w"), 32)
	cuerpo := `{"resource":"onboarding-tours","action":"updated","key":"tour"}`
	uri := "/api/v1/webhooks/cms"
	ts := fmt.Sprintf("%d", testHMACT)

	macWebhook := hmac.New(sha256.New, claveWebhook)
	_, _ = macWebhook.Write([]byte(ts + ".evt-1." + cuerpo))
	firmaWebhook := "sha256=" + hex.EncodeToString(macWebhook.Sum(nil))
	firmaGateway, _ := calcularFirmaHMAC(hmacKey, testHMACT, http.MethodPost, uri, cuerpo)

	nuevoGateway := func(cabecera string) http.Handler {
		return New(&config.Config{
			Listen:       "127.0.0.1:8080",
			Upstream:     u,
			HMACSecret:   hmacKey,
			HMACHeader:   cabecera,
			RateRPS:      20,
			RateBurst:    40,
			MaxBodyBytes: 1024,
		}, Deps{Now: func() time.Time { return time.Unix(testHMACT, 0) }})
	}
	peticionDelWebhook := func() *http.Request {
		r := httptest.NewRequest(http.MethodPost, uri, strings.NewReader(cuerpo))
		r.RemoteAddr = "203.0.113.10:4000"
		r.Header.Set("X-Hefesto-Timestamp", ts)
		r.Header.Set("X-Hefesto-Event-Id", "evt-1")
		r.Header.Set("X-Hefesto-Signature", firmaWebhook)
		return r
	}
	estado := func() (int, string) {
		mu.Lock()
		defer mu.Unlock()
		return llamadas, firmaVista
	}
	reiniciar := func() {
		mu.Lock()
		defer mu.Unlock()
		llamadas = 0
		firmaVista = ""
	}

	t.Run("con la cabecera propia las dos firmas viajan juntas", func(t *testing.T) {
		reiniciar()
		req := peticionDelWebhook()
		req.Header.Set(auth.DefaultSignatureHeader, firmaGateway)
		rec := httptest.NewRecorder()
		nuevoGateway("").ServeHTTP(rec, req)

		n, vista := estado()
		if rec.Code != http.StatusAccepted || n != 1 {
			t.Fatalf("quería 202 y una llamada al upstream, obtuve %d (%s) y %d llamadas", rec.Code, rec.Body.String(), n)
		}
		if vista != firmaWebhook {
			t.Fatalf("la firma del webhook debía llegar intacta a Laravel, llegó %q", vista)
		}
	})

	t.Run("sin la firma del gateway el webhook firmado no llega a Laravel", func(t *testing.T) {
		reiniciar()
		rec := httptest.NewRecorder()
		nuevoGateway("").ServeHTTP(rec, peticionDelWebhook())

		if n, _ := estado(); rec.Code != http.StatusUnauthorized || rec.Body.String() != `{"error":"unauthorized"}` || n != 0 {
			t.Fatalf("quería 401 del gateway sin tocar el upstream, obtuve %d (%s) y %d llamadas", rec.Code, rec.Body.String(), n)
		}
	})

	t.Run("con la cabecera heredada el gateway rechaza la firma del webhook", func(t *testing.T) {
		reiniciar()
		rec := httptest.NewRecorder()
		nuevoGateway("X-Hefesto-Signature").ServeHTTP(rec, peticionDelWebhook())

		if n, _ := estado(); rec.Code != http.StatusUnauthorized || rec.Body.String() != `{"error":"unauthorized"}` || n != 0 {
			t.Fatalf("quería 401 del gateway sin tocar el upstream, obtuve %d (%s) y %d llamadas", rec.Code, rec.Body.String(), n)
		}
	})

	t.Run("con la cabecera heredada, la firma del gateway la rechaza Laravel", func(t *testing.T) {
		reiniciar()
		req := peticionDelWebhook()
		req.Header.Set("X-Hefesto-Signature", firmaGateway)
		rec := httptest.NewRecorder()
		nuevoGateway("X-Hefesto-Signature").ServeHTTP(rec, req)

		if n, _ := estado(); rec.Code != http.StatusUnauthorized || rec.Body.String() != `{"error":"invalid_signature_format"}` || n != 1 {
			t.Fatalf("quería 401 del upstream por formato, obtuve %d (%s) y %d llamadas", rec.Code, rec.Body.String(), n)
		}
	})
}
```

`gateway-go/README.md`:
- Tabla de variables: fila nueva después de `HEFESTO_GW_HMAC_SECRET_FILE`: `` | `HEFESTO_GW_HMAC_HEADER` | No | `X-Hefesto-Gateway-Signature` | Cabecera donde el cliente envía la firma HMAC. Solo `X-<letras, dígitos o guiones>` (hasta 64 caracteres), nunca `X-Forwarded-*` ni `X-Real-Ip`; exige `HEFESTO_GW_HMAC_SECRET_FILE`. | ``
- El título de la línea 34 pasa a `## Formato de la firma HMAC (`X-Hefesto-Gateway-Signature`)`, y las tres apariciones de `X-Hefesto-Signature:` del bloque de formato y del ejemplo (líneas 39, 60 y 62) pasan a `X-Hefesto-Gateway-Signature:`. El vector `dc7d9292…180d` queda igual.
- Sección nueva de nivel 2, titulada exactamente «Convivencia con el webhook del CMS», justo antes de la sección «Orden de la cadena de responsabilidad y códigos HTTP». Su cuerpo:

```markdown
El webhook de Laravel (`POST /api/v1/webhooks/cms`) usa `X-Hefesto-Signature: sha256=<hex>`
junto con `X-Hefesto-Timestamp` y `X-Hefesto-Event-Id`; ese contrato está publicado en el
OpenAPI y no cambia. La firma del gateway viaja en otra cabecera,
`X-Hefesto-Gateway-Signature: t=<unix>,v1=<hex>`, así que un cliente que llama al webhook a
través del gateway envía las dos, cada una con su secreto. El gateway reenvía
`X-Hefesto-Signature` sin leerla.

**Cambio incompatible respecto de la 0.1.0 inicial:** el gateway leía su firma en
`X-Hefesto-Signature`. `HEFESTO_GW_HMAC_HEADER=X-Hefesto-Signature` devuelve ese
comportamiento, pero entonces el webhook del CMS no puede pasar por el gateway: una
petición lleva un solo valor por cabecera y los dos formatos se excluyen.
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-coherencia 4 --rojo 'cd gateway-go && go test ./internal/auth/ ./internal/config/ ./internal/server/'`
- Verde: `bash $S/verificar.sh v6-coherencia 4 'cd gateway-go && test -z "$(gofmt -l .)" && go vet ./... && go test ./... -race && grep -q "HEFESTO_GW_HMAC_HEADER" README.md && grep -q "Convivencia con el webhook del CMS" README.md'`
- Salida esperada del rojo: los tres paquetes fallan al compilar (`undefined: DefaultSignatureHeader`, `WithHeader`, `HMACHeader`). Verde: sin salida de `gofmt`, `go vet` limpio, los paquetes `auth`, `config`, `proxy`, `ratelimit` y `server` en `ok`.

Criterios de aceptación: todos los tests de Go pasan con `-race`; `go.mod` y `go.sum` no cambiaron; `Check` lee `r.Header.Get(h.header)` y no un nombre de cabecera fijo; nada bajo `app/`, `schemas/` ni `tests/Feature/HeadlessRebuildWebhookTest.php` cambió (el contrato del webhook queda intacto); el log de rechazo sigue sin llevar firmas (`TestServerLogDeRechazoNoContieneSecretos` pasa sin debilitarse).

## Tarea 5

**`docs/CONTRATO-CMS-ASTRO.md` dice cuándo el outbox comparte transacción, y un test lo demuestra.**

Archivos:
- `docs/CONTRATO-CMS-ASTRO.md` (modificar un párrafo).
- `tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php` (nuevo).
- Ningún archivo de `app/` cambia.

El párrafo de las líneas 73-78 (desde «La fila del rebuild» hasta «impide la doble entrega.») se reemplaza por estos dos:

```markdown
La fila del rebuild (`headless_rebuild_outbox`) la escribe el observador de forma
síncrona, dentro del mismo `save()` o `delete()` y después de la sentencia que guarda
el cambio. Comparte transacción con el cambio de negocio solo si quien guarda abrió una
transacción (`DB::transaction`, o `->databaseTransactions()` en el panel de Filament, que
este scaffold no activa): en ese caso deshacerla se lleva también la fila y el aviso a la
cola. Sin transacción abierta son dos escrituras independientes: si la del outbox falla,
el cambio queda guardado sin fila en el outbox, la excepción llega a quien guardó y ese
rebuild hay que pedirlo de nuevo (volver a guardar el registro o
`POST /api/v1/webhooks/cms`).

El job de la cola entrega la fila en el acto; el relevo agendado
(`hefesto:rebuild-outbox relevar`, cada minuto) barre lo que la cola perdió —
Redis vaciado, worker muerto a mitad de una entrega, reintento vencido— y el
reclamo con `FOR UPDATE SKIP LOCKED` sobre la fila impide la doble entrega.
```

Test completo (`tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php`):

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessRebuildOutbox;
use App\Models\OnboardingTour;
use App\Services\HeadlessApi\CloudflareGitRebuilder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Mockery\MockInterface;

uses(RefreshDatabase::class);

/*
 * Lo que docs/CONTRATO-CMS-ASTRO.md («Relevo del outbox») afirma sobre la
 * atomicidad entre el cambio de negocio y su fila del outbox. El observador
 * corre en created/updated/deleted, DESPUÉS de la sentencia: solo comparten
 * transacción si quien guarda abrió una.
 */
beforeEach(function (): void {
    config()->set('headless.rebuild.enabled', true);
    config()->set('headless.rebuild.github_repo', 'organizacion/frontend-astro');
    config()->set('headless.rebuild.github_token', 'gh-token');
    config()->set('headless.rebuild.cloudflare_deploy_hook', null);
    Http::fake(['api.github.com/*' => Http::response([], 204)]);
});

/** @return array<string, mixed> */
function tourParaAtomicidadDelOutbox(string $system): array
{
    return ['name' => 'Tour de atomicidad', 'system' => $system, 'role' => 'vecino', 'surface' => 'app', 'active' => true];
}

it('la fila del outbox se escribe dentro del mismo save, antes de que retorne', function (): void {
    OnboardingTour::query()->create(tourParaAtomicidadDelOutbox('camino-normal'));

    $filas = HeadlessRebuildOutbox::query()->get();
    expect($filas)->toHaveCount(1)
        ->and($filas[0]->resource)->toBe('onboarding-tours')
        ->and($filas[0]->action)->toBe('created')
        ->and($filas[0]->record_key)->toBe('camino-normal');
    Http::assertSentCount(1);
});

it('con una transacción de quien guarda, deshacerla se lleva el cambio, la fila del outbox y el aviso', function (): void {
    $filasDentro = null;

    try {
        DB::transaction(function () use (&$filasDentro): void {
            OnboardingTour::query()->create(tourParaAtomicidadDelOutbox('con-transaccion'));
            $filasDentro = HeadlessRebuildOutbox::query()->count();

            throw new RuntimeException('falla posterior al guardado');
        });
    } catch (RuntimeException $excepcion) {
        expect($excepcion->getMessage())->toBe('falla posterior al guardado');
    }

    expect($filasDentro)->toBe(1, 'dentro de la transacción la fila ya estaba escrita')
        ->and(OnboardingTour::query()->where('system', 'con-transaccion')->exists())->toBeFalse()
        ->and(HeadlessRebuildOutbox::query()->count())->toBe(0);
    Http::assertNothingSent();
});

it('sin transacción de quien guarda, el cambio queda guardado aunque la fila del outbox no se escriba', function (): void {
    $this->mock(CloudflareGitRebuilder::class, function (MockInterface $mock): void {
        $mock->shouldReceive('trigger')->once()->andThrow(new RuntimeException('outbox no disponible'));
    });

    expect(fn () => OnboardingTour::query()->create(tourParaAtomicidadDelOutbox('sin-transaccion')))
        ->toThrow(RuntimeException::class, 'outbox no disponible');

    expect(OnboardingTour::query()->where('system', 'sin-transaccion')->exists())->toBeTrue()
        ->and(HeadlessRebuildOutbox::query()->count())->toBe(0);
    Http::assertNothingSent();
});

it('el contrato describe la atomicidad del outbox tal como la demuestran los tests de arriba', function (): void {
    $contrato = (string) preg_replace('/\s+/', ' ', (string) file_get_contents(base_path('docs/CONTRATO-CMS-ASTRO.md')));

    expect(str_contains($contrato, 'no hay rebuild sin registro ni registro sin cambio'))->toBeFalse('el contrato sigue prometiendo atomicidad incondicional')
        ->and(str_contains($contrato, 'se escribe en la misma transacción que el cambio de negocio'))->toBeFalse('el contrato sigue prometiendo la misma transacción siempre');
    foreach ([
        'solo si quien guarda abrió una transacción',
        '`DB::transaction`',
        'Sin transacción abierta son dos escrituras independientes',
        'el cambio queda guardado sin fila en el outbox',
        '`FOR UPDATE SKIP LOCKED`',
    ] as $frase) {
        expect(str_contains($contrato, $frase))->toBeTrue("el contrato no dice: {$frase}");
    }
});
```

Notas para el constructor sobre ese test (no cambian las aserciones):
- `OnboardingTour` es el modelo que ya usa `tests/Feature/HeadlessApiAutoEndpointsTest.php:324-330` para el mismo observador; su `slug_key` es `system` (por eso `record_key` es el valor de `system`, como en la línea 337 de ese test).
- La cola de la suite es `sync` (`phpunit.xml:41`): el job corre en el acto, por eso `Http::assertSentCount(1)` en el primer test y `assertNothingSent()` cuando la transacción se deshace (el despacho va `afterCommit`, `CloudflareGitRebuilder.php:189`).
- El observador se resuelve del contenedor en cada evento, así que el `mock` registrado en el test es el que recibe `trigger`.

Verificación:
- Rojo: `bash $S/verificar.sh v6-coherencia 5 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php'`
- Verde: `bash $S/verificar.sh v6-coherencia 5 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php tests/Feature/HeadlessRebuildOutboxRelevoTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php && ./vendor/bin/pint --test'`
- Salida esperada del rojo: los tres tests de comportamiento **pasan** (describen el código de hoy, que no se toca) y falla solo el cuarto, con «el contrato sigue prometiendo atomicidad incondicional». Si alguno de los tres primeros falla en el rojo, es un defecto del test o un hecho del código que este plan leyó mal: `bloqueo.md` con la salida, sin tocar `app/`. Verde: 0 failed, al menos 30 passed.

Criterios de aceptación: los cuatro tests pasan; `git diff --stat 07c9e94 -- app` vacío; el resto de `docs/CONTRATO-CMS-ASTRO.md` no cambió (la lista de reintentos y el aviso final quedan igual).

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh v6-coherencia final 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh v6coh tests/Generador/Nucleo tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/DescripcionesDelNucleoRustTest.php tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php tests/Feature/HeadlessRebuildOutboxRelevoTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php'
bash $S/verificar.sh v6-coherencia final './vendor/bin/pint --test'
bash $S/verificar.sh v6-coherencia final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh v6-coherencia final 'cd gateway-go && test -z "$(gofmt -l .)" && go vet ./... && go test ./... -race'
bash $S/verificar.sh v6-coherencia final 'test -z "$(git -c core.fsmonitor=false -c core.hooksPath=/dev/null diff --name-only 07c9e94 -- .github core-rs/crates/hefesto-crypto app schemas)"'
bash $S/verificar.sh v6-coherencia final 'red-team-fuzzer .'
bash $S/verificar.sh v6-coherencia final 'universal-pattern-detector --with-semgrep .'
```

Los siete tienen que salir 0. `git status --short` limpio. Cinco commits, uno por tarea.

## Fuera de alcance

- **Cualquier archivo de `.github/workflows/`.** Quedan dos pendientes para el carril `v6-ci-nucleo`, que el arquitecto le traslada: (a) el comentario de `core-wasm.yml:36-37` («también viaja a los proyectos generados, donde el paquete todavía no está») deja de ser cierto tras la Tarea 1; (b) el paso «Llegó el núcleo políglota» de `generador.yml:193-202` debería comprobar también `test -f .github/workflows/core-wasm.yml`, y `WorkflowGeneraUnProyectoTest` exigirlo.
- `core-rs/crates/hefesto-crypto/` (otro carril) y todo el código Rust: aquí solo cambian `core-rs/README.md` y la ficha del preset.
- El contrato del webhook del CMS (`CmsWebhookSignature`, OpenAPI, `HeadlessRebuildWebhookTest`): no cambia.
- Que el gateway borre su cabecera de firma antes de reenviar, o que firme hacia el upstream.
- Abrir una transacción en el observador o activar `->databaseTransactions()` en el panel: cambia el comportamiento de todas las pantallas y merece su propio plan.
- Otras frases inexactas de `docs/CONTRATO-CMS-ASTRO.md` (líneas 62-63: «el observador dispara `repository_dispatch`», cuando hoy escribe la fila y es el job quien entrega) y de `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md` (el *cooldown* de la línea 70).
- `docs/superpowers/arquitectura/nucleo-v6.md`: vive en la rama `docs/claude-v6-arquitectura`; al integrar este carril hay que actualizar ahí §1.5 (las tres «precisiones»), §2.6 (cabecera del gateway y la variable nueva) y §1.6/§2.8 si citan la frase del contrato.
- La línea del `README.md` raíz que dice «más su workflow» (`README.md:41-45`): `rust-wasm` trae dos; es un detalle que no confunde y `DocumentacionDeFlagsTest` fija ese párrafo.
- Subir la versión del preset `rust-wasm`.
- `push`, PR, merge, `docker push` e instalación de toolchains.

PLAN_LISTO
