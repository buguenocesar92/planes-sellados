# Cómo se genera una app nueva con el scaffold de Hefesto (solo lectura, 2026-12-06)

Fuente: `Hefesto-spa/hefesto-scaffold`, `origin/develop` @ `5ede6e46` (2026-12-06), leído con `git show origin/develop:<ruta>`.
No se ejecutó `new` (ni `--dry-run`), composer, docker ni builds. Complementa `base-hefesto.md` (no repito lo que ya dice).
Rutas abajo relativas al repo scaffold; `ComandoNew` = `generador/Consola/ComandoNew.php`.

## 1. El comando `./scaffold new`

`./scaffold` es un shim bash que hace `exec php bin/scaffold "$@"` (`scaffold:2-6`). `bin/scaffold:8-14` exige `vendor/` **del
propio scaffold** (si no: «corré `make up` o `composer install`»). El checkout local lo tiene.

**Flags** (`ComandoNew.php:38-46` ayuda, `:118-137` definición):
- Entidad: **`--shared=hefesto`** (no existe `--entidad`; es OBLIGATORIO, sin default, `ComandoNew.php:449-452`). El enum solo tiene `hefesto`
  (`generador/Manifiesto/Entidad.php:13-15`). **No existe `entidad: muni`** en `develop`: la excepción de adopción única no está en el enum.
- Frontend: `--frontend=livewire` (default) `| inertia-react` (el esquema `presets/esquema.json` admite además `astro-react`).
- Base de datos: `--db=mariadb` (default) `| postgres` (`generador/Manifiesto/Manifiesto.php:17-22`).
- Presets: `--preset=completo` (único; default, `Manifiesto.php:15`). `paquete-compartido` se aplica **siempre** (`generador/Generacion/Planificador.php:18,25`).
- Módulos/opcionales: `--con=a,b` y aditivos `--with-rust-wasm --with-go-gateway --with-polars` (`ComandoNew.php:80-84`).
  Opcionales válidos: `./scaffold catalogo --json` (los 13 presets: aegis-control-plane, astro-react, completo, go-gateway,
  inertia-react, modulos, mvp-supabase, paquete-compartido, polars, python-fastapi, rescate, rust-wasm, terreno).
- Otros: `--port=` (default primer bloque libre desde 8001; db = app+1), `--no-up --no-git --no-assets`, `--repos-locales[=DIR]`
  (paquetes `path`, solo pruebas, nunca desplegar), `--desde=scaffold.json`, `--dry-run`, `--json`.
- Manifiesto (`Manifiesto.php:24`): claves `esquema,nombre,entidad,preset,frontend,db,opcionales,destino,puertos,post`.

**Comando recomendado en un host sin Docker** (no ejecutado):
```
./scaffold new "Mi App" ~/Dev/personal --shared=hefesto --db=postgres --frontend=livewire --no-up --no-assets
# o por manifiesto:
./scaffold new --desde=/ruta/scaffold.json ~/Dev/personal --no-up
```
Con `inertia-react` hay que quitar `--no-assets` solo si se quiere compilar; igual exige npm+composer en el PATH (ver abajo).

**Paso a paso** (`ComandoNew.php:156-260`):
1. Resuelve manifiesto (flags, `--desde` o asistente si hay TTY) → `validarContra($registro)` (`:163-169`).
2. `exigirEjecutablesDelFrontend` (`:170`, `:96-101`): con `inertia-react` exige `npm` y `composer` en el PATH antes de copiar nada.
3. Resuelve destino absoluto `<destino|padre del scaffold>/<slug>`; **rechaza destino dentro del scaffold** (`:180`) y **destino existente** (`:181-183`).
4. Comprueba/elige puerto (`:191-194`), arma `Proyecto` (`:196-206`).
5. `Planificador` ordena pasos: preset `completo` → `paquete-compartido` → frontend (si no livewire) → opcionales (`Planificador.php:25-31`).
6. `--dry-run` solo imprime el plan (`:228-236`).
7. `Ejecutor` copia el árbol con `CopiarArbol` + `Exclusiones::delArbolBase()` (excluye vendor, node_modules, `.env*`, `presets`, `generador`, `bin`,
   `scaffold`, `tests/Generador`, `docs/superpowers`, `.superpowers`, `core-rs`, `gateway-go`, `data-py`, `packages`, workflows del generador y del núcleo
   políglota; `generador/Operaciones/Exclusiones.php:43-125`). **`artisan` y `public/index.php` sí viajan** (están en la raíz de develop y no se excluyen).
   `paquete-compartido` ejecuta `tools/usar-paquete-compartido.php`: migra RutHelper/RutValido/Coordenadas a `hefesto/laravel-shared`, pinta la paleta Hefesto,
   fija `entidad.tipo`, declara el VCS de `Hefesto-spa/hefesto-laravel-shared` (`presets/paquete-compartido/preset.json`).
8. `comprobarConjunto` (`:388-431`): JSON válido, sin `presets/`, sin `tests/Generador`, ningún workflow invoca `bin/scaffold`; si falla borra el destino.
9. `Meta::escribir` (`generador/Generacion/Meta.php:30-61`): escribe `scaffold.json` y `.scaffold-meta.json` (commit del scaffold, fecha, PHP usado).
10. `PostGeneracion` (`generador/Generacion/PostGeneracion.php:27-49`): `.env` desde `.env.example`; `npm ci && npm run build` (si hay npm y no `--no-assets`);
    `git init` + `core.hooksPath .githooks` + `git add -A` + commit «chore: proyecto X generado desde el scaffold» (`:85-106`); `docker compose up -d --build`
    solo si hay `auth.json` utilizable (`:108-135`), si no imprime los pasos de auth.

**Composer / red / PHP:**
- Un `new` livewire con `--no-up --no-assets --no-git` **no ejecuta composer ni npm**: copia y parchea archivos y deja el `composer.lock` del scaffold.
  El `composer.lock` no se resincroniza con las dependencias del paquete compartido (`tools/usar-paquete-compartido.php:371-374` comenta que depende de `--prefer-dist`
  en la instalación posterior): `composer install` en la app necesita **token de GitHub de lectura** (`composer config --auth github-oauth.github.com <token>`;
  `PostGeneracion.php:142-151`) porque los `hefesto/*` son VCS privados. Sin token solo funciona `--repos-locales`.
- `inertia-react`: **requiere npm, composer y red** al generar para sincronizar locks; sin red borra el destino y sale 1
  (`presets/inertia-react/preset.json`, `ComandoNew.php:86-101`).
- PHP: `composer.json:15` pide `"php": "^8.4"` (no 8.5). La imagen/CI usan 8.5: `Dockerfile:172,185` (FrankenPHP 1.14.0, PHP 8.5.13), `.github/workflows/ci.yml:45` (`php-version: '8.5'`).
  Por tanto **el host con PHP 8.4 puede correr `./scaffold new` y `composer install`**; PHP 8.5 solo hace falta para igualar la imagen. PR #176 (abierto) pasa el defecto a 8.6 con 8.5 en paralelo.

## 2. ¿Dentro de un repo existente?

**No.** `new` solo crea un directorio nuevo `<padre>/<slug>`: falla si existe (`ComandoNew.php:181-183`) y no hay opción para clonar un remoto ni para añadirse a un repo.
- `git init` es local, sin `remote` ni push (`PostGeneracion.php:85-106`). `post.github: true` está **bloqueado**: «todavía no está disponible» (`generador/Manifiesto/Post.php:29-31`).
- El único `gh repo create ... --push` es un plan impreso por `scaffold architect` (`generador/Arquitectura/ProvisionadorCloudflareGit.php:79`), no lo ejecuta.
- Para publicar: `git -C <app> remote add origin git@github.com:Hefesto-spa/<slug>.git && git -C <app> push -u origin main` (o `gh repo create` a mano). `ComandoProvision` solo imprime la isla.
- Para llevarlo a un repo ya existente hay que generar en un directorio nuevo y volcar el contenido (o fusionar a mano); no hay soporte de generador.

**hefesto-app-colegio NO salió de `new`.** Historial (`gh api repos/Hefesto-spa/hefesto-app-colegio/commits`):
- `80e4a429` 2026-10-18 «Aplicacion: hefesto-app-colegio — Codigo fuente del proyecto … de Hefesto Studio. Se sube el codigo tal como quedo en desarrollo»: volcado único de
  `.env.example, .gitignore, README.md, api/, deploy/, docs/, herramientas/, web/` (167 archivos). Sin `scaffold.json` ni `.scaffold-meta.json` en la raíz, sin commit
  «generado desde el scaffold». Es Laravel en `api/` + Nuxt en `web/`, distinto del árbol del scaffold.
- 2026-12-06: `c61bf5ce`, `8280adcf`, `9bf40c41`, `fa8a2f0d` en rama `feature/api-y-web-construibles` → PR #1 fusionado (69c85849) → PR #2 `develop→main` fusionado (d371a345). Solo esos 2 PR.
- Rama por defecto `main`. Es decir: las `hefesto-app-*` se publicaron como volcado de carpeta a un repo, no con el scaffold.

## 3. acceso, mfa y panel-base

Hoy el scaffold declara solo `hefesto/laravel-shared ^0.1`, `hefesto/laravel-ui ^0.1` y `hefesto/laravel-candados ^0.1` (dev) (`composer.json:20-21,35`).
- `develop` **no tiene** plan ni spec que los sume: `git grep` de `laravel-acceso|laravel-mfa|panel-base` en `docs/ tools/ presets/ generador/ composer.json` solo da
  menciones incidentales en `CHANGELOG.md` y los specs motor-declarativo (§0.8 «No existe hefesto/laravel-mfa en el scaffold»), scaffold-import y karin.
  `.superpowers/` en develop solo trae `minimax/contrato-vectores-firma/` (no relacionado).
- 36 PR abiertos (`gh pr list -R Hefesto-spa/hefesto-scaffold --state open`): ninguno trata acceso/mfa/panel-base. Relevantes: #247 release de diciembre, #248 Controller base,
  #218 quita identidad municipal, #192 perfil de institución, #176 PHP 8.6, #166 `hefesto/red-segura`, #163 Postgres por omisión, #161 graduar MVP, #158/#159/#160 preset motor-declarativo/Astro.
- **El árbol base ya trae su propio MFA**, no el paquete: middleware alias `'mfa' => TwoFactorAuthentication::class` (`bootstrap/app.php:139`) y panel Filament con Shield, ARCOP y
  `EnsureVpnOrTunnelAccess` (`app/Providers/Filament/AdminPanelProvider.php:202-212,250`). Sumar `laravel-mfa`/`laravel-acceso` implicaría reemplazarlo, no solo añadir.
- Mecánica para sumarlos (solo como informe, la llevan dev-5e/dev-da): editar `composer.json` con `require` + `repositories` VCS (`no-api: true`) de cada paquete y de sus
  transitivos (Composer no los resuelve solo), subir shared/ui a `^0.2/^0.3` (mfa 0.1.0 exige shared ^0.2 y ui ^0.2), y llevarlo al flujo de `tools/usar-paquete-compartido.php`
  (tiene la lista de paquetes en torno a `:185,384-403`) o a un preset nuevo registrado en `presets/<nombre>/{preset.json,Preset.php}`.

## 4. BuscadorDePersonas

- **¿Viene por defecto? Sí**, en el árbol base (se copia en cada app): `app/Privacidad/BuscadorDePersonas.php:25` (`implements BuscaTitulares`), enlazado en
  `app/Providers/AppServiceProvider.php:70` (`$this->app->bind(BuscaTitulares::class, BuscadorDePersonas::class)`) y montado en el panel con
  `PanelArcopPlugin::make()->titulares(BuscadorDePersonas::class)->credencial(...)` (`app/Providers/Filament/AdminPanelProvider.php:202-209`).
- Busca por documento (`porDocumento`) y por `nombres`/`apellidos` sobre `App\Models\Persona`, máximo 15 (`BuscadorDePersonas.php:34,39-63`), `encontrar` en `:65`, `comoSeBusca` en `:88`.
- **Registrar un modelo con datos personales**: el modelo implementa `Hefesto\Shared\Privacidad\Contratos\TitularDeDatos` (ejemplo `app/Models/Persona.php:35`, métodos
  `titularNombre()` y `exportarDatosPersonales()`); si la gente se guarda de otra forma, se **reemplaza la clase** `BuscadorDePersonas` por una propia y se cambia el
  `bind` en `AppServiceProvider.php:70` y el `->titulares(...)` del panel. Lo que cesa de tratarse lo declara cada sistema con `->alcanceDelCese()` en el plugin
  (comentario `AdminPanelProvider.php:194-201`). Datos sensibles de campo: `EncryptedSeguro` (regla global). No existe un registro de «modelos con PII» de config: la unidad es el titular.
  Para módulos declarativos, `@security(#{ pii: true, arcopErasable: true })` (spec motor declarativo §2, ver §5).
- **Test que lo prueba**: `tests/Feature/ArcopListoTest.php:31-56`:
```php
it('el sistema sabe buscar a quien viene al mesón', function () {
    expect(app(BuscaTitulares::class))->toBeInstanceOf(BuscadorDePersonas::class);
});
it('encuentra a una persona por su documento, con o sin puntos', function () {
    Persona::factory()->create(['nombres' => 'Ana', 'apellidos' => 'Pérez', 'nro_documento' => '12.345.678-5']);
    foreach (['12345678-5', '12.345.678-5', '123456785'] as $comoLoEscriben) {
        expect(app(BuscaTitulares::class)->buscar($comoLoEscriben))->not->toBeEmpty();
    }
});
```
  y `tests/Feature/ArcopAltaDeSolicitudTest.php:59-85` (instancia correcta y `comoSeBusca()` visible en la pantalla «Nueva solicitud»). Usan `RefreshDatabase`.

## 5. Agregar un módulo de dominio (no hay un `md-crud` literal)

`git grep "md-crud"` no da resultados. Hay tres mecanismos, ninguno es «YAML → CRUD» directo:

**A. `scaffold module add` (módulos precompilados, el que sirve hoy).** `./scaffold module list|verify|add <slug> --proyecto=<ruta-app>`
(`generador/Consola/ComandoModule.php:36,59-62,183-190`). Instala desde `presets/modulos/<slug>/` (hoy: caja, comun, cotizaciones, distribuidora, mantenciones, pos,
requerimientos, soporte): copia según `manifest.json` (migraciones renumeradas por reloj `:232`, `app/Modulos/<Mod>/...`), registra el ServiceProvider en `bootstrap/providers.php`,
anota en `.scaffold-meta.json` (`Meta::agregarModulo`, `Meta.php:106`). No pisa archivos distintos, no actualiza versiones (`:212,269`), exige git limpio y `Meta` del proyecto.

**B. `scaffold import` → módulo desde un esquema (JSON, el más parecido a «declarar un CRUD»).** `./scaffold import <dir|https://github.com/o/r> --slug=x --name="..." --module-version=1.0.0`,
o **sin leer ningún origen**: `./scaffold import --desde-ir modulo.ir.json --slug=x` (`generador/Consola/ComandoImport.php:26-48`). El **IR v1** es JSON
(`schemas/ir/modulo-ir-v1.schema.json`): `{ir_version:"1", module:{slug,name,version,source_stack,requires_presets,multi_tenant_key}, entities:[{name,table,soft_deletes,auditable,
rls_isolated,expose_headless,fields[],relations[],state_machine}], business_rules[]}`. El compilador (`generador/Importador/Compilador.php`) emite, por entidad y bajo
`app/Modulos/<S>/`: modelo Eloquent, migración portable, **Resource de Filament + 3 páginas** (`Importador/Emisor/FilamentResourceEmitter.php:9-15`), policy, tests, hash de búsqueda,
tenant y módulo FastAPI/TypeSpec. Luego `module verify <slug>` y `module add <slug> --proyecto=<app>`. `--dry-run`/`--solo-ir` para revisar antes.
Probarlo: `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`, `ComandoImportTest.php`.

**C. Motor declarativo TypeSpec (contrato v1, formularios y validación).** `schemas/modulos/<slug>.tsp` con decoradores `@modulo @ui @table @flow @validation @offline @security`
(spec `docs/superpowers/specs/2026-11-26-motor-declarativo-design.md` §2) → `./scaffold schema:compile` (`ComandoSchemaCompile.php:13`) → `schemas/modulos/<slug>.ui.schema.json` con sello SHA-256.
En PHP lo consume `packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php` + `HasDeclarativeSchema.php` (arma formulario/tabla Filament, validación y step-up MFA que falla cerrado).
Ejemplo real: `schemas/modulos/ficha_comercio.tsp`:
```
@modulo("bolsillo")
@security(#{ pii: true, publicWritable: true, arcopErasable: true })
@offline(#{ sync: "push_only", conflictStrategy: "append_only", cacheLimit: 500 })
model FichaComercio {
  @ui(#{ label: "RUT del comercio", widget: "rut" })
  @table(#{ searchable: true })
  @validation(#{ rule: "rut_mod11" })
  rut: string;
  @ui(#{ label: "Categoría", widget: "select" })
  @validation(#{ rule: "in", values: #["panaderia","verduleria","almacen"] })
  categoria: string;
```
Limitación: C genera el esquema de **formulario/validación**, no el Resource completo ni la tabla de BD; `packages/` no viaja a la app generada (`Exclusiones.php`, `/packages`) y el preset
`motor-declarativo` está solo en PR abiertos #158/#159/#160 (no en develop).

**Conclusión para las 6 verticales:** la vía de declaración con CRUD Filament generado es **B** (IR JSON → `import --desde-ir` → `module add`). El IR lo escribe una persona o un agente; no es
YAML. No lo ejecuté: no puedo afirmar que el resultado compile sin tocar nada (requiere correr tests de módulo). C sirve para formularios con reglas (RUT, rangos, offline), no para el CRUD.

## 6. CI de la app generada

**No trae un llamador del `ci.yml` reutilizable**: trae **una copia del propio `ci.yml`** (la copia de árbol incluye `.github/workflows/`; solo se excluyen los del generador y del núcleo
políglota, `Exclusiones.php:105-125`). Ese archivo es a la vez el CI del scaffold y el workflow reutilizable (`on: workflow_call` + `push main` + `pull_request main/develop`,
`.github/workflows/ci.yml:9-18`; secreto `COMPOSER_GH_TOKEN` opcional, `:10-13`). Jobs: `estatico` (Pint+PHPStan+audit, `ubuntu-24.04`, PHP 8.5, `:32-49`), `tests`, `seguridad`, `secretos`, `ci-listo`.
Workflows que viajan además: `desplegar.yml`, `migrar.yml`, `preview.yml`, `supply-chain.yml`, `esquemas-ui.yml`, `motor-declarativo.yml`, `contratos-node.yml`, `integracion-nucleo.yml`, `base-images.yml`
(los de núcleo políglota solo con su preset; ver lista en `Exclusiones.php`). Con `inertia-react` suma `consola.yml`.
El repo no contiene un archivo llamador de ejemplo; el formato sale de su comentario y de `tests/Generador/CiReutilizableTest.php:8-12,69-76`. Ejemplo para una app que prefiera llamarlo
(en vez de la copia), con SHA fijado:
```yaml
name: CI
on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  ci:
    uses: Hefesto-spa/hefesto-scaffold/.github/workflows/ci.yml@<sha-de-develop>
    secrets:
      COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}   # por nombre, nunca `secrets: inherit`
```
Ojo: `ci-nucleo-*` es el grupo de concurrencia del reutilizable (`ci.yml:26`) y un repo privado necesita que el scaffold permita el acceso de acciones de la org (no verificado).
Nada de esto fue ejecutado ni verificado en un repo real.

## No verificado
- No corrí `new` ni `module add`/`import`; las afirmaciones salen de lectura de código y de la lista del árbol.
- No abrí los PR #158-#160 ni leí los `preset.json` de `modulos`; no confirmé si `import --desde-ir` produce un módulo que pase `module verify` sin retoques.
- No hay evidencia de que alguna app `hefesto-app-*` nació de `new`; solo revisé colegio en detalle.
