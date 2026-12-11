<!-- USO DE HERRAMIENTAS (no lo borres: va ANTES del bloque de boost para que
     `boost:install` no lo pise) -->

# Sesiones en paralelo (Claude Code / Gemini Antigravity / terminal manual)

El service worker de la PWA de terreno se borró dos veces esta semana sin que
el mensaje del commit lo dijera. Antes de tocar nada:
`/home/cesar/Dev/scripts/sesion estado .`. Al empezar: `sesion tomar . "qué vas a
hacer"`. Al terminar: `sesion soltar .`. No bloquea — es un aviso — pero si el
marcador es ajeno, revisá `git log --oneline -5` antes de repetir un borrado y
commiteá con `git commit --only -- <rutas>`. Detalle y motivo en `~/Dev/CLAUDE.md`.

**Desde la Fase 3 el retiro de la PWA es deliberado**: `/terreno`, `/offline`, el manifest, sus
scripts y `PoliticaConAlpine` se borraron a propósito (el commit dice qué archivos y por qué). Si
no están, no los restaures. **`public/sw.js` es la excepción y SÍ debe existir**: es la lápida que
desinstala el worker viejo de los teléfonos que lo tengan; se borra en un commit posterior, con el
mensaje diciéndolo, cuando lleve ≥ 30 días desplegada (`docs/DESPLIEGUE.md`).

# Usa SIEMPRE las herramientas disponibles en este repo

Antes de trabajar de memoria, aprovecha lo que este proyecto ya trae. En orden:

- **Skills** (`.claude/skills/**`): actívalas en cuanto entres a su dominio (Laravel,
  Octane, Pest, Tailwind, Echo…), no cuando te atasques. Están versionadas según los
  paquetes instalados; su guía manda sobre tu training data.
- **MCP de Laravel Boost** (`.mcp.json`): prefiere sus tools a hacer las cosas a mano —
  `database-query` y `database-schema` para leer la BD real (no inventes esquema),
  `search-docs` **antes** de escribir código (docs de la versión exacta instalada),
  `get-absolute-url`, `read-log-entries`/`last-error` para depurar. En proyectos Docker
  el server corre dentro del contenedor (`docker compose exec ... boost:mcp`).
- **filament-mcp** (si está instalado): opera los Resources de Filament. **Solo dev**,
  apagado por defecto (`FILAMENT_MCP_ENABLED=false`); nunca encenderlo en producción con
  datos personales (Ley 21.719).
- **Context7** (MCP global): documentación real y actualizada de librerías externas.
  Úsalo en vez de asumir APIs de memoria.
- **Plugins y agentes disponibles**: si hay uno que cubre la tarea (revisión de código,
  diseño, etc.), úsalo en vez de reimplementarlo.

Regla corta: **primero la herramienta del repo, después la memoria.** Si una tool puede
darte el dato exacto (esquema, docs de versión, estado de la BD), no lo adivines.

---

# Permisos del panel (Filament + Shield): OBLIGATORIO al agregar páginas/widgets

Shield genera el permiso y lo muestra como checkbox en la pantalla de Roles, **pero no
lo aplica solo**. Si falta el trait, el permiso se togglea y no hace nada: la auditoría
del ecosistema (2026-07) encontró esta falla propagada en 5 sistemas.

| Al crear… | Obligatorio | Si falta |
|---|---|---|
| **Page** | `use HasPageShield;` | Aparece en el menú aunque no tengas el permiso (un `canAccess()` propio da 403 pero **no oculta el ítem**: eso lo hace `shouldRegisterNavigation`) |
| **Widget** | `use HasWidgetShield;` | **Se muestra siempre**, ignorando el permiso |
| **Resource** | Policy en `app/Policies/` | **Filament permite TODO** cuando el recurso no tiene policy |

```php
use BezhanSalleh\FilamentShield\Traits\HasPageShield;   // páginas
use BezhanSalleh\FilamentShield\Traits\HasWidgetShield; // widgets

class MiPagina extends Page
{
    use HasPageShield; // controla acceso Y visibilidad en la navegación
}
```

Reglas complementarias:

- **Lógica de acceso propia** (no un permiso Shield): conserva tu `canAccess()` y añade
  `shouldRegisterNavigation()` que lo respete, o el ítem seguirá en el menú.
- **Widget decorativo** (subclase de `AccountWidget`, banner de bienvenida): no lo
  gatees — **exclúyelo** en `config/filament-shield.php`, o generará un permiso que se
  togglea sin efecto.
- **`super_admin.name` debe ser un rol que EXISTA** en el seeder. Si no coincide, el
  administrador pierde el `Gate::before` y deja de ver recursos y widgets (pasó en
  feria: quedó en `'super_admin'` cuando el rol real era `'administrador'`).
- **Nombres de permiso**: este scaffold usa la nomenclatura v4 (`view_mi_pagina`).
  Algunos sistemas municipales conservan la v3 (`page_MiPagina`) vía
  `FilamentShield::buildPermissionKeyUsing()`. Verifica con
  `FilamentShield::getPages()` antes de escribir el nombre a mano.
- **Test candado**: al agregar página/widget, cubre «sin permiso NO se ve (ni en el
  menú)» y «con permiso sí». Un test que solo comprueba el 403 no detecta este bug.

---
<laravel-boost-guidelines>
=== foundation rules ===

# Laravel Boost Guidelines

The Laravel Boost guidelines are specifically curated by Laravel maintainers for this application. These guidelines should be followed closely to ensure the best experience when building Laravel applications.

## Foundational Context

This application is a Laravel application and its main Laravel ecosystems package & versions are below. You are an expert with them all. Ensure you abide by these specific packages & versions.

- php - 8.5
- filament/filament (FILAMENT) - v5
- laravel/framework (LARAVEL) - v13
- laravel/octane (OCTANE) - v2
- laravel/prompts (PROMPTS) - v0
- livewire/livewire (LIVEWIRE) - v4
- larastan/larastan (LARASTAN) - v3
- laravel/boost (BOOST) - v2
- laravel/mcp (MCP) - v0
- laravel/pail (PAIL) - v1
- laravel/pint (PINT) - v1
- laravel/sail (SAIL) - v1
- pestphp/pest (PEST) - v4
- phpunit/phpunit (PHPUNIT) - v12
- rector/rector (RECTOR) - v2
- tailwindcss (TAILWINDCSS) - v3

## Skills Activation

This project has domain-specific skills available in `**/skills/**`. You MUST activate the relevant skill whenever you work in that domain—don't wait until you're stuck.

## Conventions

- You must follow all existing code conventions used in this application. When creating or editing a file, check sibling files for the correct structure, approach, and naming.
- Use descriptive names for variables and methods. For example, `isRegisteredForDiscounts`, not `discount()`.
- Check for existing components to reuse before writing a new one.

## Verification Scripts

- Do not create verification scripts or tinker when tests cover that functionality and prove they work. Unit and feature tests are more important.

## Application Structure & Architecture

- Stick to existing directory structure; don't create new base folders without approval.
- Do not change the application's dependencies without approval.

## Frontend Bundling

- If the user doesn't see a frontend change reflected in the UI, it could mean they need to run `npm run build`, `npm run dev`, or `composer run dev`. Ask them.

## Documentation Files

- You must only create documentation files if explicitly requested by the user.

## Replies

- Be concise in your explanations - focus on what's important rather than explaining obvious details.

=== boost rules ===

# Laravel Boost

## Tools

- Laravel Boost is an MCP server with tools designed specifically for this application. Prefer Boost tools over manual alternatives like shell commands or file reads.
- Use `database-query` to run read-only queries against the database instead of writing raw SQL in tinker.
- Use `database-schema` to inspect table structure before writing migrations or models.
- Use `get-absolute-url` to resolve the correct scheme, domain, and port for project URLs. Always use this before sharing a URL with the user.
- Use `browser-logs` to read browser logs, errors, and exceptions. Only recent logs are useful, ignore old entries.

## Searching Documentation (IMPORTANT)

- Always use `search-docs` before making code changes. Do not skip this step. It returns version-specific docs based on installed packages automatically.
- Pass a `packages` array to scope results when you know which packages are relevant.
- Use multiple broad, topic-based queries: `['rate limiting', 'routing rate limiting', 'routing']`. Expect the most relevant results first.
- Do not add package names to queries because package info is already shared. Use `test resource table`, not `filament 4 test resource table`.

### Search Syntax

1. Use words for auto-stemmed AND logic: `rate limit` matches both "rate" AND "limit".
2. Use `"quoted phrases"` for exact position matching: `"infinite scroll"` requires adjacent words in order.
3. Combine words and phrases for mixed queries: `middleware "rate limit"`.
4. Use multiple queries for OR logic: `queries=["authentication", "middleware"]`.

## Artisan

- Run Artisan commands directly via the command line (e.g., `php artisan route:list`). Use `php artisan list` to discover available commands and `php artisan [command] --help` to check parameters.
- Inspect routes with `php artisan route:list`. Filter with: `--method=GET`, `--name=users`, `--path=api`, `--except-vendor`, `--only-vendor`.
- Read configuration values using dot notation: `php artisan config:show app.name`, `php artisan config:show database.default`. Or read config files directly from the `config/` directory.

## Tinker

- Execute PHP in app context for debugging and testing code. Do not create models without user approval, prefer tests with factories instead. Prefer existing Artisan commands over custom tinker code.
- Always use single quotes to prevent shell expansion: `php artisan tinker --execute 'Your::code();'`
  - Double quotes for PHP strings inside: `php artisan tinker --execute 'User::where("active", true)->count();'`

=== php rules ===

# PHP

- Always use curly braces for control structures, even for single-line bodies.
- Use PHP 8 constructor property promotion: `public function __construct(public GitHub $github) { }`. Do not leave empty zero-parameter `__construct()` methods unless the constructor is private.
- Use explicit return type declarations and type hints for all method parameters: `function isAccessible(User $user, ?string $path = null): bool`
- Use TitleCase for Enum keys: `FavoritePerson`, `BestLake`, `Monthly`.
- Prefer PHPDoc blocks over inline comments. Only add inline comments for exceptionally complex logic.
- Use array shape type definitions in PHPDoc blocks.

=== deployments rules ===

# Deployment

- Laravel can be deployed using [Laravel Cloud](https://cloud.laravel.com/), which is the fastest way to deploy and scale production Laravel applications.

=== laravel/core rules ===

# Do Things the Laravel Way

- Use `php artisan make:` commands to create new files (i.e. migrations, controllers, models, etc.). You can list available Artisan commands using `php artisan list` and check their parameters with `php artisan [command] --help`.
- If you're creating a generic PHP class, use `php artisan make:class`.
- Pass `--no-interaction` to all Artisan commands to ensure they work without user input. You should also pass the correct `--options` to ensure correct behavior.

### Model Creation

- When creating new models, create useful factories and seeders for them too. Ask the user if they need any other things, using `php artisan make:model --help` to check the available options.

## APIs & Eloquent Resources

- For APIs, default to using Eloquent API Resources and API versioning unless existing API routes do not, then you should follow existing application convention.

## URL Generation

- When generating links to other pages, prefer named routes and the `route()` function.

## Testing

- When creating models for tests, use the factories for the models. Check if the factory has custom states that can be used before manually setting up the model.
- Faker: Use methods such as `$this->faker->word()` or `fake()->randomDigit()`. Follow existing conventions whether to use `$this->faker` or `fake()`.
- When creating tests, make use of `php artisan make:test [options] {name}` to create a feature test, and pass `--unit` to create a unit test. Most tests should be feature tests.

## Vite Error

- If you receive an "Illuminate\Foundation\ViteException: Unable to locate file in Vite manifest" error, you can run `npm run build` or ask the user to run `npm run dev` or `composer run dev`.

=== octane/core rules ===

# Laravel Octane

This application uses Laravel Octane, a long-running PHP server. The application bootstraps once and handles many requests within the same process.

- Never store request-specific state in singletons or static properties, because it can leak across requests.
- Use `config('octane.server')` to detect the active driver (`swoole`, `roadrunner`, or `frankenphp`).
- Prefer scoped bindings (`$this->app->scoped()`) over singletons for per-request services.

When working on Octane-specific features (concurrency, shared tables, memory, driver configuration, testing), invoke `octane-development` for detailed rules.

=== pint/core rules ===

# Laravel Pint Code Formatter

- If you have modified any PHP files, you must run `vendor/bin/pint --dirty --format agent` before finalizing changes to ensure your code matches the project's expected style.
- Do not run `vendor/bin/pint --test --format agent`, simply run `vendor/bin/pint --format agent` to fix any formatting issues.

=== pest/core rules ===

## Pest

- This project uses Pest for testing. Create tests: `php artisan make:test --pest {name}`.
- The `{name}` argument should not include the test suite directory. Use `php artisan make:test --pest SomeFeatureTest` instead of `php artisan make:test --pest Feature/SomeFeatureTest`.
- Run tests: `php artisan test --compact` or filter: `php artisan test --compact --filter=testName`.
- Do NOT delete tests without approval.

</laravel-boost-guidelines>

## Diseño, interactividad y animación

**Las convenciones completas viven en la skill global `blade-livewire-design`
(`~/.claude/skills/blade-livewire-design/SKILL.md`) — fuente única.** Tokens,
reglas de dashboard, accesibilidad, patrones Livewire 4 y gotchas del ecosistema.
No duplicar ese contenido acá: si una convención cambia, se cambia en la skill.

### Versiones de ESTE repo (verificado en composer.lock)

| Paquete | Versión |
|---|---|
| laravel/framework | `v13.30.1` |
| livewire/livewire | `v4.4.2` |
| filament/filament | `v5.7.6` |
| laravel/octane | `v2.17.5` |
| laravel/reverb | `v1.11.0` |
| php | `8.5` (imagen y CI; `composer.json` pide `^8.4` como piso) |

Livewire **4**: usar `@island`, `wire:show` / `wire:text` / `wire:bind`
(optimistic UI), `wire:sort` para drag & drop, `#[Transition]`.
Componentes de **clase**, no single-file → `@placeholder` NO aplica acá;
el estado de carga va con `placeholder()` en la clase o `wire:loading`.

### Restricciones que no se negocian

- Blade + Livewire + Alpine + Filament siguen siendo el stack del panel y de la
  landing. **React con Inertia vive en tres superficies y en ninguna otra**: `/consola`
  (`resources/js/consola`), la denuncia ciudadana (`/denuncia`, `resources/js/publico`) y,
  desde la Fase 4, la PWA del vecino (`/vecino`, `resources/js/vecino`, interruptor
  `pwa-del-vecino`, **nace apagado** — ver «PWA del vecino» más abajo). Nunca dentro de una
  página Livewire o Filament, y nunca mitad React y mitad Blade en la misma pantalla. Son
  tres superficies con **tres middleware distintos** —`HandleInertiaRequests` para la
  consola, `HandleInertiaRequestsPublico` para la denuncia, `HandleInertiaRequestsVecino`
  para el vecino— y ninguna ruta puede llevar dos: cada middleware comparte sólo lo suyo (el
  público y el del vecino no llevan `auth` ni `ziggy`), y mezclarlos publicaría los permisos
  del operador en una página que abre cualquier vecino. Ninguno de los tres se cuelga del
  grupo `web`. Lo cobran `tests/Feature/InertiaVaSoloDondeCorrespondeTest.php` (las tres
  superficies y que ninguna ruta lleve dos de los tres middleware a la vez),
  `tests/Feature/Publico/PropsPublicasSinIdentidadTest.php` y
  `tests/Feature/Consola/FronteraDeLaConsolaTest.php`. **Vue, Svelte y jQuery
  siguen vetados sin excepción.** `/ubicacion/{token}` (`resources/js/ubicacion.ts`, F4-18) es
  una CUARTA superficie en React pero **SIN Inertia**: monta el mapa con pin y el callejero a
  mano sobre un `<form>` servido por Blade, sin sesión de operador ni Ziggy — es una isla suelta,
  no una página Inertia, y no la cuentan los tests de arriba. La app de terreno
  (`resources/app-terreno/`) es **React SIN Inertia** dentro de un APK Capacitor: cliente puro
  con Bearer, sin props, sin sesión ni Ziggy (ver «App de terreno» al final). Los únicos service
  workers que se registran en todo el sistema, aparte de la lápida `public/sw.js`, son dos:
  `/vecino/sw.js` con `scope: '/vecino/'` (registrado sólo por
  `resources/js/vecino/lib/registro-del-worker.ts`, bundle del vecino) y `/denuncia-sw.js` con
  `scope: '/denuncia'` (registrado sólo por `resources/js/publico/lib/registro-del-worker.ts`, bundle
  público; ver «Marca, dos columnas y PWA instalable»). Ninguna vista Blade registra nada:
  `tests/Feature/CandadosDelEcosistemaTest.php` recorre todas las vistas y falla ante cualquier
  registro en ellas, y `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` recorre `resources/**` y sólo
  admite esos dos archivos.
- Alpine viene dentro de Livewire: nunca instalarlo ni importarlo aparte en el
  bundle del panel. (Un entrypoint público aislado que no carga Livewire es la
  única excepción, y se declara como `input` propio en `vite.config.js`.)
- Tailwind para todo el estilado; nada de CSS suelto salvo `@layer` en `app.css`.
- Animación: **Motion One** (`motion` ^13). No usar GSAP, anime.js ni AOS.
  **No está en `window`**: el entrypoint que lo exponía no lo cargaba ninguna
  vista y se quitó del build (ver el comentario en `vite.config.js`). Quien
  necesite animar, lo importa en SU entrypoint —`import { animate } from 'motion'`—
  y no da por hecho que `window.animate` existe.
- Todo componente debe funcionar sin JS antes de animarse.
- CSS moderno (anchor positioning, scroll-driven, container queries) solo como
  mejora progresiva, dentro de `@supports`.
- `@vitejs/plugin-react` quedó una serie atrás a propósito: la siguiente exige
  Vite 8 y este repo protege Vite 7. Quien suba Vite puede subirlo también.

# Lo que trajo la nivelación con el scaffold (Fase 1, 2026-09)

## Módulo `sitio` (landing pública)

`/` la sirve `App\Http\Controllers\Sitio\PortadaController` dentro del grupo de middleware
`sitio`, que **no arranca sesión**: por eso la respuesta se puede cachear (`public, max-age=300`
+ ETag). Quien tenga sesión y entre a `/` ve la portada, no un redirect; el salto al panel según
el rol ocurre al iniciar sesión (`homePath()`). Qué se indexa lo decide
`App\Support\Indexacion` leyendo `config('sitio.rutas_indexables')`: hoy `/`, `denuncia` y
`consultar`. `robots.txt` y `sitemap.xml` salen de `routes/sitio.php`.

## Interruptores (Pennant)

Las features se declaran en `config/features.php` y se manejan con
`php artisan feature <nombre> {encendida|apagada|por-defecto}`. Sirven para apagar en producción,
sin desplegar, lo que la Fase 2 encienda. `MFA_ENABLED` y las notificaciones de salud siguen
siendo variables de entorno: convertirlas es otra tarea.
`mapas-del-panel` (nace apagado) muestra u oculta «Mapa operativo» y «Tablero de despacho» del panel:
`php artisan feature mapas-del-panel encendida` (ver «Consola de operador» más abajo).
`version-nueva-en-pantallas` (nace apagado): tras un despliegue la sala avisa «Actualizar» y el muro se recarga solo sin avisos en pantalla, más una recarga diaria de madrugada (`config/consola.php`, «pantallas»; runbook en `docs/DESPLIEGUE.md`).
`cierre-por-inactividad` (nace apagado) gobierna el cierre de las sesiones web sin actividad humana
(`CerrarSesionPorInactividad`, `App\Support\Sesion\*`): encendido, los sondeos, los `poll` de Livewire y la
firma de canales dejan de contar y sólo renuevan el latido `POST /sesion/actividad` o una navegación
iniciada por la persona; el puesto de sala (sólo rol operador) queda exento o con plazo propio. Runbook:
`docs/DESPLIEGUE.md`, «Encender el cierre por inactividad».
`iconos-de-vehiculos` (nace apagado) dibuja los móviles vistos desde arriba y girados en los mapas de la
central: el tipo sale del registro (`Vehiculo.tipo`), el rumbo se calcula en el navegador
(`resources/js/geo/rumbo.ts`) y no viaja ni se guarda; llega por `app.iconos_de_vehiculos` y por `@js`
en el Blade del panel.
La app de terreno **no** tiene interruptor para sus funciones: su código va dentro del APK y la vuelta
atrás es reinstalar el APK anterior. **Una única excepción, deliberada: `grabacion-de-terreno`.**
La grabación de audio nace apagada y se enciende y apaga desde el servidor (`GET /turno` trae
`grabacion_habilitada`, y los endpoints de audio responden 403 apagada), porque es el mecanismo por
el que la Municipalidad deja de grabar el mismo día en que Asesoría Jurídica, la Contraloría o la
Dirección lo digan, sin repartir un APK a la flota. Spec:
`docs/superpowers/specs/2026-09-21-grabacion-y-transcripcion-terreno-design.md`. **No se enciende
sin las puertas de su §7 y sin el WER medido en teléfono real** (`docs/DESPLIEGUE.md`).

## Consola de operador (`/consola`, Inertia + React)

- Manda la skill `inertia-react-design`, **no** `blade-livewire-design`.
- Una página es de Inertia o de Blade/Livewire, nunca mitad y mitad:
  `FronteraDeLaConsolaTest` e `InertiaVaSoloDondeCorrespondeTest` lo cobran.
- Eloquent **nunca** llega a `Inertia::render`: siempre una Data class de `app/Data/Consola`
  (`PropsDeLaConsolaSonDataTest`).
- Los tipos de TypeScript **no se escriben a mano**: salen de las Data classes con
  `npm run types:generate` (o `php artisan typescript:transform` dentro del contenedor) y se
  commitean. `TiposGeneradosAlDiaTest` regenera y compara. **Si ese test corrió antes, borrar
  `resources/js/consola/types/typescript-transformer-manifest.json` antes de
  `typescript:transform`**: con el manifiesto al día el generador no reescribe `generated.d.ts`.
- `npm run types:check` corre el generador y después `tsc --noEmit`. Si no hay PHP en el host, el
  equivalente son los dos comandos por separado: `… exec -T app php artisan typescript:transform`
  y `npx tsc --noEmit`.
- `npm run test:js` corre Vitest sobre `resources/js/consola/**` y `resources/js/publico/**` (`vitest.config.ts`).
- `npm run dev` **sigue siendo `vite`** con recarga en caliente: el `dev` del preset (build en
  watch, sin HMR) no se adoptó porque apagaba la recarga de panel, terreno, denuncia y mapa.
- `typescript` está en `^7.0.2` en la raíz, igual que en `e2e/`. No bajarlo sin medirlo.
- `vite.config.js` declara **22** entradas: las once del sistema (con
  `resources/js/filepond-accesible.js` y `resources/js/foco-en-error.js`, que el panel carga en
  `HEAD_END`; el segundo lleva el foco al primer campo con error tras una validación), `resources/js/punto-en-el-mapa.ts`
  («Marcar en el mapa» de los formularios de incidente y procedimiento del panel), las dos de la consola, las dos
  del bundle público (`publico.css`, `publico/app.tsx`), `resources/js/ubicacion.ts` (la isla de
  React sin Inertia de `/ubicacion/{token}`, F4-18), `resources/js/emergencia.tsx` (el botón «Emergencia» sobre la
  página Blade de `/denuncia/emergencia`, también sin Inertia), las dos de la PWA del vecino
  (`vecino.css`, `vecino/app.tsx`), la del toque de la vista de demostración
  (`resources/js/demo/entrada.ts`, que sólo carga `partials/demo-toque.blade.php` con la doble llave) y
  `resources/js/sesion-inactiva-panel.ts` (el aviso del cierre por inactividad en el panel).
  No se copia el del scaffold: `tests/Feature/EntradasDeViteTest.php` lo impide.
- **Aviso del cierre por inactividad** (`cierre-por-inactividad`): lo monta `app.tsx` para TODA la consola
  (`components/ui/AvisoDeInactividad.tsx`), y el reloj vive en `resources/js/sesion/` porque lo comparte el
  panel (`sesion-inactiva-panel.ts`): ahí no se importa React.
- Las rutas que la consola publica al navegador están en la lista blanca de `config/ziggy.php`
  (`only`), una por una. Agregar una pantalla es agregar también su línea ahí, a propósito.
- El limitador `throttle:consola` se define en `AppServiceProvider::boot()`, **no** en
  `routes/consola.php`: producción corre `php artisan route:cache` y los archivos de rutas no se
  cargan.
- **Tema de la consola (Automático / Claro / Oscuro)**: preferencia por equipo en
  `localStorage['consola.tema']` (`resources/js/consola/lib/tema.ts`), aplicada como `data-tema`
  en `<html>` por un guion mínimo con nonce en `consola.blade.php` (antes del primer pintado; la
  CSP sigue sin `'unsafe-inline'`). La variante `dark` de Tailwind 4 es un `@custom-variant` en
  `consola.css` sobre ese atributo (+ media query sólo en `auto`); **no escribir
  `@media (prefers-color-scheme: dark)` suelto** (`temaCss.test.ts`). «Noche (bajo brillo)»
  depende del tema efectivo oscuro (`useTemaOscuro`).
- **La sala (`/consola/sala`, entrega 1, 2026-09-22)** es la única pantalla operativa de la
  consola (spec `docs/superpowers/specs/2026-09-22-consola-tiempo-real-design.md`). Estado en
  `resources/js/consola/sala/store.ts` (reductor puro, sin librería), eventos por
  `sala/useSalaEnVivo.ts` (Reverb + reconciliación contra `GET /consola/sala/estado`), acciones JSON
  en `sala/api.ts` + `sala/acciones.ts` (mismo origen, `X-XSRF-TOKEN`, errores en palabras), SLA en
  `sala/sla.ts`, atajos en `sala/atajos.ts` (un solo archivo, E-O8). Los tipos de dominio salen de
  `app/Data/Consola/Sala/*` (generados); los payloads de Reverb se declaran a mano en
  `sala/tipos.ts` y son el contrato de `app/Events/*`: quien cambie un evento cambia ese archivo.
  **Nada del reportante viaja a la sala.**
- **La tripulación de las patrullas NO viaja en `PatrullaDeSalaData`**: esa Data va también al muro
  (`MuroData`) y por Reverb (`central`, `central.muro`), y ninguno de los dos lleva nombres de
  funcionarios. La franja «Patrullas en turno» la pide aparte, por
  `GET /consola/sala/tripulaciones` (`TripulacionDeSalaData`, `sala/useTripulaciones.ts`, mismo
  permiso `view_any_incidente`), y `TripulacionesDeLaSalaTest` cobra que los nombres no salgan
  por ningún otro lado.
- La firma de TODO canal privado lleva `channel_data.user_id` (`App\Support\EmisorConIdentidad`):
  así Reverb puede cerrar los sockets de una cuenta al revocarla (`CorteDeConexionesEnVivo`,
  `CorteDeTerrenoEnVivo`). Un cliente propio que firme por HTTP y se suscriba a mano debe reenviarlo.
- Los tres eventos de incidente (`IncidenteCreado`, `IncidenteAsignado`, `IncidenteCambioEstado`)
  son `ShouldBroadcastNow` (37ac62b): se emiten en la misma petición, sin pasar por el worker. No
  volverlos a la cola. **Se emiten SIEMPRE con `AvisoEnVivo::intentar(fn () => Evento::dispatch(…))`**,
  que difiere con `DB::afterCommit()` hasta que comita la transacción de más afuera y atrapa ahí
  mismo el fallo del broadcaster (va al log, sin datos personales). El diferimiento no es
  cosmético: sin él, un intento revertido por deadlock (la transacción reintenta hasta 3 veces) le
  avisaba a la sala y al vecino de un cambio de estado que la base nunca llegó a guardar; hace falta
  aunque `transicionar()` emita fuera de SU transacción, porque anidado en `cerrarPaso`, la cola o
  `reasignar` ese punto sigue dentro de la de afuera. El `try` tiene que estar DENTRO del callback
  diferido (B1): con el diferimiento sólo en el evento (`ShouldDispatchAfterCommit`), la emisión
  corría en `DatabaseTransactionsManager::commit()`, fuera de todo `try`, y con Reverb caído cada
  despacho, cierre o cancelación ya guardado devolvía 500 y cortaba los `afterCommit` siguientes (la
  cola). Los eventos conservan `ShouldDispatchAfterCommit` como red, pero un `dispatch()` a pelo
  reabre B1. Además son `ShouldRescue` (B4): Laravel emite por el broadcaster ANTES de llamar a los
  listeners del mismo evento, así que un broadcast que lanzaba se saltaba el correo y el push al
  vecino y el aviso a supervisores (pánico incluido); `App\Support\GestorDeEmisionEnVivo` (el
  `BroadcastManager` del sistema, vía `extend()` en `AppServiceProvider::register()`) lo atrapa y lo
  registra con `AvisoEnVivo::registrarFallo()`: clase, código y mensaje recortado a 120, nunca el
  payload. `AvisoEnVivoConBroadcasterCaidoTest` lo cobra (broadcaster que lanza, cada listener una
  vez, y candado de que todo `dispatch`/`new` de estos eventos pase por `AvisoEnVivo`). El canal de presencia `sala` (`routes/channels.php`) devuelve
  `id`, `nombre` y `rol`; **nunca el correo**, y no se persiste (decisión 9 de
  `docs/privacidad/decisiones-del-municipio.md`). Los avisos de audio (`audio.recibido`, que lleva
  `grabado_por`, y `transcripcion.lista`) **no** van por `central`: van por `central.audio`, que firma
  `view_any_incidente` **y** `widget_cronologia_de_audio` (D-9); la sala y el widget sólo se suscriben con
  ese permiso. Un evento con datos de audio nuevo va a ese canal (`CanalDeAudioDeLaCentralTest`).
- **Un turno «Fuera de servicio» con un incidente encima nunca se muestra así** (H5, F4-36):
  `Turno::estadoDespachoParaMostrar()` es la única fuente del texto y el color a pintar — con un
  incidente activo pisa el estado real y devuelve «Con incidente en curso» en el color de «En
  camino» — y la usan los cinco sitios que antes leían `estado_despacho` directo: el mapa
  (`MapaOperativo`), `TurnosTable`, `TurnoInfolist`, `PatrullaDeSalaData` (datos de la sala) y el
  evento en vivo `VehiculoActualizoPosicion`. `PatrulleroController::disponibilidad()` cierra la
  carrera que lo producía: bloquea el turno (`lockForUpdate`, mismo orden turno → incidente que el
  Despachador) y la escritura es **condicional** — el `UPDATE` sólo aplica si `estado_despacho`
  sigue siendo Disponible o FueraServicio en ese momento —, así que un despacho concurrente a mitad
  del cambio ya no deja ni un «fuera de servicio con el incidente encima» ni un «disponible yendo
  en camino» (61a7fcd, aef4892, 304579c).
- Interruptor `consola-react` (nace apagado): gobierna **sólo** el 403 (y la salida del menú) de
  Despacho/Mapa/Resumen en Filament; la sala existe con el interruptor apagado. El aterrizaje por rol
  **no** depende de él (decisión de César, 2026-09-24): `User::homePath()` manda patrullero → `/app-de-terreno`
  (su pantalla Blade; si además puede entrar al panel, gana el panel),
  operador y supervisor → `/consola/sala` (si tienen `view_any_incidente`; si no, `/admin`), jefatura
  y administrador → `/admin`, y quien no tiene `access_panel_admin` → `/`. Los tres finales de
  ingreso (`POST /login`, `/admin/login` vía `RespuestaDeIngreso` y `VerificarMfa`) pasan por
  `App\Support\DestinoTrasIngresar`, que respeta un enlace profundo sólo si es local y de una
  superficie que la persona puede abrir, y nunca uno al login, al MFA o al logout
  (`AterrizajePorRolTest`, con los casos de redirección abierta). La página de ingreso es la misma
  `Ingresar` de los demás sistemas municipales. Retiro de las páginas de Filament: no antes de un mes
  en producción (Fase 4.8). Runbook en `docs/DESPLIEGUE.md`, «Encender la sala de operaciones».
- **El mapa operativo vive SÓLO en la consola** (decisión de César, 2026-10-02): la sala
  (`MapaVivo.tsx` + `sala/marcadores.ts`) y el mapa en segunda pantalla (`/consola/sala/mapa`).
  «Mapa operativo» (`/admin/mapa`) y «Tablero de despacho» (`/admin/despacho`) **no se borraron**:
  viven ocultas tras el interruptor `mapas-del-panel`, que **nace APAGADO** — fuera del menú, 403 y
  sin cargar `resources/js/mapa.js` en el panel (`App\Support\MapasDelPanel::visibles()`, una sola
  fuente). Se vuelven a mostrar sin redeploy con `php artisan feature mapas-del-panel encendida`
  (`apagada` / `por-defecto` para volver). `consola-react` encendida manda sobre éste. Su código,
  `mapa.js`/`mapa-encuadre.js`/`mapa-recarga.js`, sus entradas de Vite y sus permisos de Shield
  (`page_despacho`, `page_mapa_operativo`, que además abren las capas de la sala) se conservan. En
  el menú del panel las reemplazan «Sala de operaciones» y «Mapa de la sala» (`view_any_incidente`,
  el mismo permiso de las rutas). Los tests y las E2E que miden esas páginas encienden el
  interruptor (`e2e/tests/mapasDelPanel.ts`). Candado: `tests/Feature/MapasDelPanelTest.php`
  (oculto/visible, permisos, roles que llegan a la sala, y que ninguna otra vista o página del panel
  monte el mapa viejo). El panel no tiene mapas de contexto: la ubicación de un incidente se fija
  con dirección/callejero/geocodificar y latitud/longitud en texto.

## Vista de demostración (`/consola/demostracion`, 2026-09-30)

Spec `docs/superpowers/specs/2026-09-30-vista-de-demostracion-design.md`. Los guiones del modo
demostración (`App\Support\Demo\Guiones\*`, `CatalogoDeGuiones`) se ven en las superficies REALES en
marcos del mismo origen: teléfono (PWA del vecino, `/ubicacion/{token}` o el APK espejo), sala y
ficha del panel. Cada marco se actualiza por sus propios medios (sala por Reverb, APK por su canal y
su sondeo, PWA por su sondeo de 30 s): **sin Reverb y sin worker la vista no se mueve** — para
verificarla hay que levantar el stack completo.

- **Doble llave**: interruptor `modo-demostracion` **y** entorno de demo (`EntornoDeDemo`); fuera de
  eso todas sus rutas son 404. Sólo administración y supervisión. Ninguna cabecera de encuadre cambia
  (`X-Frame-Options: SAMEORIGIN`, sin `frame-ancestors`; lo cobra `EncuadreDeLaVistaTest`).
- **Pase del vecino bajo `/vecino/demo/*`**: la cookie del vecino es `Path=/vecino`, así que la consola
  no la emite: `POST /consola/demostracion/sesiones/vecino` entrega un pase firmado de 60 s y un solo
  uso (`PaseDelVecino`, en caché), el marco abre `GET /vecino/demo/entrar` y al detener la vista llama
  `POST /vecino/demo/salir`. Si el navegador ya trae la cookie de un teléfono real, `entrar` se niega
  (409) y no la toca. Ojo: Redis devuelve los enteros como texto — `PaseDelVecino` valida con
  `FILTER_VALIDATE_INT`, no con `is_int` (con `is_int` todo pase daba 403 en producción).
- **APK espejo**: `npm run app:build:espejo` (`vite.app-terreno-espejo.config.js`) compila el APK como
  web a `storage/app/terreno-espejo/` (nunca a `public/`) y lo sirve `EspejoDelTerrenoController` en
  `/consola/demostracion/terreno` detrás de la doble llave. Preferencias en memoria y avisos mudos;
  el APK real no gana ni una línea (`apk-real-intacto.test.ts`). Token de terreno de demo de 30 min.
- «Detener y limpiar» (`DatosDeDemo::limpiar`) borra también tokens, dispositivos y archivos de la demo.
- E2E: `e2e/tests/consola-vista-de-demostracion.spec.ts` (guion de la denuncia, en vivo). Contra un
  stack levantado con `docker run` se apunta `enLaAplicacion()` con `E2E_CONTENEDOR=<contenedor>`.
- **Demo guiada completa (2026-10-02, spec `docs/superpowers/specs/2026-10-02-demo-guiada-completa-design.md`)**:
  doce guiones en `CatalogoDeGuiones` (el último, `RecorridoCompleto`, encadena los principales con un contexto
  por capítulo). **Todo paso lleva objetivo** `superficie:objetivo` declarado como `data-demo` en su superficie, y
  si el paso cambia teléfono, panel o sala, el objetivo va ahí: lo cobra `ObjetivoDeLosPasosTest` leyendo el código
  de la UI. Un `data-demo` nuevo es un atributo inerte; en el APK la prop `demo` de `Seccion` lo pone; en el panel
  toda tabla lleva `tabla` (`Table::configureUsing`). La vista manda `demo:resaltar` sólo al marco del objetivo
  (`resources/js/demo/resaltar.ts`: anillo por CSSOM, dentro de un `<dialog>` marca el nodo, un marcador fuera de
  encuadre resalta el mapa). `PantallasDeDemo::sala()` lleva la sala a `?ficha=<id>` o a `/consola/sala/mapa`.
  En angosto los tres marcos quedan montados con `hidden` (desmontados se perdían avisos de una sola vez).
  E2E `e2e/tests/demo-guiada-completa.spec.ts`: entra UNA vez como administración, vacía por tinker los cupos por
  usuario de `consola` y `broadcasting-auth` entre prueba y prueba, y el stack del E2E sube
  `BROADCAST_AUTH_POR_MINUTO` (avanza sin las pausas de una presentación); `RITMO_REAL=1` corre el recorrido completo
  a ritmo real con los topes de producción. Sin `public/teselas/` (se generan en el servidor) el 404 del estilo del
  mapa de la denuncia es lo único que tolera.

## Metadatos de generación

`.scaffold-meta.json` y `scaffold.json` dicen de qué scaffold nació este sistema (entidad `muni`,
preset `completo`, frontend `inertia-react`, puertos 8050/8051). Los lee
`php /home/cesar/Dev/scaffold-cli/bin/scaffold info --proyecto=.`. No se editan a mano salvo para
corregirlos: `scaffold add` los actualiza solo.

# La denuncia ciudadana en React (Fase 2, 2026-09)

## Dos caminos, un servidor

`/denuncia` es Inertia + React. `/denuncia/sin-javascript` es el **mismo formulario** en Blade,
sin una línea de JS, enlazado desde el `<noscript>` de la vista raíz pública. Los dos hacen
`POST /denuncia`: mismo controlador, mismo `RegistrarDenunciaRequest`, mismo limitador
`denuncia-ciudadana`. La validación y los límites viven en el servidor, una sola vez.
`ParidadDeLosDosCaminosDeDenunciaTest` **falla si se agrega un campo a uno solo de los dos**.

## Errores de validación

El foco va al PRIMER campo con error **después de pintar**, nunca dentro de `onError`: ahí React
todavía no dibujó ni el mensaje ni el banner, y el foco no tenía a dónde ir. Lo hace un efecto
sobre un contador `intento` en `resources/js/publico/components/denuncia/Formulario.tsx`.

La lista de campos visibles y su ORDEN (el de la pantalla) están en `destinos`
(`Formulario.tsx`), y su espejo es `App\Support\Publico\ErroresDelFormularioSinJavascript` (el
Blade, que además pone `autofocus` en el primero con error: sin JavaScript es lo único que mueve
el foco). **Agregar un campo es agregarlo en los dos**, con la misma etiqueta.

En el diálogo de emergencia, Enter envía SÓLO en el paso de la dirección: en el de confirmación no
comparte la ubicación, deja el foco en «Enviar aviso de emergencia» (Ley 21.719).

## El interruptor y la vuelta atrás

`denuncia-en-react` (`config/features.php`), **apagada**. Apagada, `/denuncia` sirve el formulario
Blade sin JavaScript —no redirige a `/denuncia/sin-javascript`: cambiar la URL rompería la
canónica y sacaría del índice la dirección que la gente teclea—. El camino de respaldo ES el plan
de contingencia: por eso no se conservó `resources/js/denuncia.js` ni `PoliticaConAlpine` sobre
`/denuncia`. **Borde ya resuelto:** si se apaga con la pantalla React abierta, el GET que sigue al
envío lleva `X-Inertia`; una visita de Inertia recibe un 409 + `X-Inertia-Location` (con el folio
reservado por `reflash()`) y no HTML de Blade, que Inertia dibujaría en un modal.

## Qué NO viaja a la superficie pública

`HandleInertiaRequestsPublico` comparte `errors`, `app.nombre` y `flash`. **Nada más.** Ni `auth`
en ninguna forma, ni `ziggy`, ni nada del dominio. Las direcciones llegan como props de página
calculadas con `route()`; `ziggy-js` **no se importa** en el bundle público. Es un middleware
aparte, a propósito: un `if (auth()->check())` en un `share()` compartido es una pieza que alguien
puede invertir sin querer. `e2e/tests/publico-sin-filtracion.spec.ts` lo mide sobre el HTML con
una sesión de funcionario abierta.

## Antiabuso: sin terceros, y sin atrapar a un lector de pantalla

Campo señuelo invisible más tiempo mínimo de llenado firmado, los dos comprobados **en el
servidor** dentro del Form Request. **Nada de CAPTCHA ni de Turnstile**: un tercero en un canal de
denuncias recibiría la IP y la huella de cada vecino (Ley 21.719) y exige JavaScript. El señuelo se
esconde fuera de pantalla con CSS, `aria-hidden`, `tabindex="-1"`; `contraste.ts` y
`publico-accesibilidad.spec.ts` saltan sólo los subárboles `aria-hidden` que están **fuera de
pantalla**; uno visible se mide (desde 384fe36). No frena a quien pide el
formulario, espera y contesta: para eso está el throttle por IP y por RUT. **Un envío de menos de
3 s se rechaza:** al probar a mano, esperar 4 s.

## Caché y nonce

Las tres rutas responden `Cache-Control: private, no-store` y no entran al grupo `sitio`: el
nonce de CSP cambia en cada petición y un proxy compartido serviría el de otro visitante.

## Indexación

`/denuncia` se indexa a propósito (`config('sitio.rutas_indexables')`, y sólo por hosts de
`dominios_indexables`: en `127.0.0.1` todo sale `noindex`, medir con host `localhost`). El
`<noscript>` de la vista raíz es contenido, no un aviso. `/denuncia/sin-javascript` sale `noindex`
**sola** y lleva canónica a `/denuncia`: **añadirla a `rutas_indexables` sería el error**. Inertia
SSR se descartó (proceso Node vivo junto a Octane).

## 429 y 419

Manejados en `bootstrap/app.php`: vuelven al formulario con `flash.error`, **y cada pantalla lo
pinta** (`Formulario.tsx` vía `Denuncia.tsx`; `sin-javascript.blade.php`). Que el mensaje esté en
la sesión no basta: la primera versión no lo mostraba en ninguna y sólo se vio en el navegador.
Se enganchan por `HttpExceptionInterface`, no por la clase: `prepareException()` ya convirtió
`TokenMismatchException` en `HttpException(419)`. Laravel 13 acepta un envío con
`Sec-Fetch-Site: same-origin` sin mirar el token: en un navegador moderno el 419 casi no ocurre.

El **429 del GET** también está cubierto, y no por simetría: ese GET lo dispara el cliente de
Inertia al seguir la redirección de un envío que YA guardó la denuncia, y `lectura-publica`
(60/min por IP) lo comparten diez rutas públicas con media comuna detrás de un CGNAT. Con
`X-Inertia` sale un **409 + `X-Inertia-Location`**; la navegación completa que el cliente hace
después recibe el 429 crudo —una página de error, no un modal— y ahí termina, sin bucle. El
`reflash()` corre en los dos caminos: el flash envejece en cada petición que guarda la sesión, así
que sin él el propio 429 se llevaría el folio recién emitido.

## Gotchas de verificación

- Octane cachea el manifiesto de Vite: tras `npm run build`, `php artisan octane:reload`.
- La pantalla React sólo existe con el interruptor encendido; dejarlo apagado al terminar.

## Marca, dos columnas y PWA instalable (2026-10-03)

Spec `docs/superpowers/specs/2026-10-03-denuncia-responsiva-pwa-design.md`; plan
`docs/superpowers/plans/2026-10-03-denuncia-responsiva-pwa.md`.

- **La marca de Graneros va en los dos caminos.** `Marco.tsx` (React) y `x-denuncia.marco`
  (`resources/views/components/denuncia/marco.blade.php`, lo que usan `denuncia/sin-javascript.blade.php`
  y el `<noscript>` de `publico.blade.php`) son espejos: mismos textos, mismos tokens `--sp-*`, misma
  grilla. `tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php` falla si cambia uno solo.
  `publico.css` escanea el componente Blade (`@source`): sin esa línea sus clases no se generan.
- **Escritorio en dos columnas** (≥ 1024 px): `lg:grid-cols-[minmax(0,1fr)_20rem]`; a la derecha el
  aviso del 133 y el lateral (`<aside aria-label="Información de la denuncia">`, pegajoso bajo la
  cabecera). En el teléfono todo se apila en el orden del DOM: Hero, 133, formulario, lateral. El 133
  existe UNA vez y lo mueve la grilla, no una copia. `scroll-margin-top` en los controles para que el
  foco no quede bajo la cabecera pegajosa (WCAG 2.4.11).
- **PWA propia de la denuncia**, separada de la del vecino y SIN interruptor: `GET
  /denuncia/manifest.webmanifest` (`start_url` y `scope` `/denuncia`), `GET /denuncia-sw.js` (sirve
  `resources/denuncia/sw.js`; vive en la raíz porque un worker en `/denuncia/sw.js` no podría cubrir
  `/denuncia` sin barra) y `GET /denuncia/sin-conexion` (estática: sin sesión, sin nonce, sin CSRF,
  con el 133 y «Reintentar» → `/denuncia`). Rutas en `routes/denuncia-pwa.php`, cargado desde
  `bootstrap/app.php`, SIN el grupo `web` (se guardan en el teléfono: no pueden emitir Set-Cookie), con
  `throttle:pwa-denuncia` (cupo propio, `PWA_DENUNCIA_POR_MINUTO`, 300/min: el navegador revalida el worker en cada navegación y no debe gastar el de `lectura-publica`). El worker **nunca hace `cache.put` de una respuesta de red**: precachea
  sólo la página sin conexión y la sirve cuando una navegación GET dentro de `/denuncia` falla sin red;
  POST, `/denuncia/calles`, assets e Inertia no se interceptan. Lo cobran
  `tests/Feature/Publico/PwaDeLaDenunciaTest.php` (HTTP), `PwaDeLaDenunciaAcotadaTest.php` (archivo)
  y `tests/js/sw-de-la-denuncia.test.js` (el worker ejecutado en `node:vm`). El Blade no registra nada:
  el registro va en el bundle (`resources/js/publico/lib/registro-del-worker.ts`, tras `load`).
  «Instalar la app» (`components/denuncia/InstalarLaApp.tsx`, `lib/instalacion.ts`) sólo aparece en la
  superficie que llamó a `capturarInstalacion()` (el bundle público): en `/vecino/denuncia`, que
  reexporta la misma página, no se ofrece.
- Verificación en vivo desde un worktree: no hay stack de worktree; se levanta con `docker run`
  (base y puerto propios) y Playwright apunta con `BASE_URL` y `E2E_CONTENEDOR` (ver el plan, Tarea 9).

## Tema oscuro (2026-11)

La denuncia sigue el tema del teléfono: `prefers-color-scheme`, sin conmutador, sin cookie y sin
JavaScript, así que vale igual para el camino sin JavaScript y para `/vecino/denuncia`, que
reexporta la misma página y carga `publico.css`.

- **Los valores oscuros de `--sp-*` viven en `publico.css`**, dentro de
  `@media screen and (prefers-color-scheme: dark)`, sobre `.sp-scope:not(.sp-solo-claro)`. Sólo se
  redefinen los diez tokens de tema: la barra de gobierno (`--sp-gob*`) y la franja (`--sp-fr*`) son
  marca y van igual en los dos.
- **El `screen and` no es decorativo**: al imprimir el comprobante (`@media print`) valen siempre los
  tokens claros; con los oscuros el folio saldría en gris claro sobre papel blanco.
- **`sp-solo-claro`**: la isla de `/ubicacion/{token}` (`UbicacionMapa.tsx`) monta `.sp-scope` como
  una superficie clara dentro de una tarjeta oscura propia; lleva esa clase y queda como estaba.
- **`components/denuncia/` y las vistas Blade de `denuncia/` NO llevan colores fijos de Tailwind**,
  sólo tokens: un `bg-white` o un `text-slate-700` no cambian con el tema y dejan tarjetas blancas o
  textos grises oscuros sobre fondo oscuro. Cada campo de texto lleva `bg-[var(--sp-sup)]
  text-[var(--sp-tinta)]` y `border-[var(--sp-linea2)]`.
- El `<meta name="theme-color">` va con `media` por tema, y el oscuro es el `--sp-bg` de la hoja.
- **Quien agregue un par texto/fondo nuevo lo suma a `PARES`** en
  `tests/js/contraste-de-la-denuncia.test.js` (mide los dos temas sin navegador). La batería
  `e2e/tests/publico-accesibilidad.spec.ts` lo mide después en el navegador, en claro y en oscuro.

# App de terreno (APK, React sin Inertia; Fase 3, 2026-09)

- `resources/app-terreno/` es la ÚNICA superficie del patrullero. `/terreno` y `/offline` (la PWA)
  **ya no existen** (404): tampoco su manifiesto, `TerrenoController`, `resources/js/terreno*.js` ni
  `PoliticaConAlpine`. Se borraron a propósito; no los restaures. Quien inicia sesión en la web
  aterriza en `/app-de-terreno` (`AppDeTerrenoController`, Blade sobre `auth.layout`, tras `auth` + `mfa`): le dice
  que opera desde la app y lo lleva a instalarla con su código de inscripción, que se canjea en `/instalar` de
  dispositivos-graneros (`despacho.terreno_url_instalacion`; acá no se reciben códigos). El correo de contacto es
  opcional y lo ajusta el administrador en el panel (`AjustesDeTerreno`, tabla `ajustes`).
  `auth.layout` nace en oscuro y tiene tema claro (`data-tema` en la raíz, `localStorage['acceso.tema']`, dos
  guiones en línea con `@cspNonce`); el tema claro son reglas `:where(:root[data-tema="claro"])` al final de su hoja.
  Patrullero es EXCLUYENTE con cualquier otro rol (`Roles::combinacionPermitida()`), y cambiar los roles de una
  cuenta cierra sus sesiones (`CorteDeAccesoPorCambioDeRoles`).
- **`public/sw.js` es una lápida y SÍ debe existir**: no intercepta nada, borra las cachés y se da de
  baja, para desinstalar el worker viejo de los teléfonos que lo tengan. Se borra en un commit
  posterior (con el mensaje diciéndolo, y quitando su excepción en `CandadosDelEcosistemaTest` y su
  caso en `RetiroDeLaPwaDeTerrenoTest`) **sólo cuando lleve >= 30 días desplegada en producción**
  (`docs/DESPLIEGUE.md`, «Retiro de la PWA»). Borrarlo antes deja vivo al worker viejo.
- Layout de `resources/app-terreno/`: `index.html` (raíz `#terreno`), `ui/` (componentes React, `main.tsx`,
  `hooks.ts`), `turno.ts` (store y máquina de estado: una sola fuente, sin React), `cola.ts`, `infraccion.ts`,
  `arranque-nativo.ts` (el puente nativo, UNA vez por vida del módulo, fuera de React) y `tipos.ts`. Los `.js`
  heredados (`api.js` con la cola sin conexión, `reintentos.js`, `terreno-nativo.js`, `tiempo-real.js`,
  `estado-conexion.js`, `gps-estado.js`, `avisos-estado.js`, `mensajes-de-error.js`) se conservan sin
  reescribir, tipados con `.d.ts` al lado. Los tests (`*.test.ts[x]`) van junto al código.
- Se compila aparte del build de Laravel: `npm run app:build` -> `capacitor-www/` (`vite.app-terreno.config.js`,
  `base: './'`, sin manifiesto de Vite ni Ziggy). Los tipos van a mano en `tipos.ts`, con un test PHP
  (`ContratoDeTiposDeTerrenoTest`) que compara sus claves con `PatrulleroController::turnoComoArray()`: mide
  nombres de clave, no tipos ni nulabilidad. Cero dependencias nuevas; `@ionic/core` se quitó.
- Pruebas: `npm run test:js` (Vitest, incluye `resources/app-terreno/**`) y `node --test tests/js/*.test.js`
  para los `.js` heredados (`reintentos.test.js` y `api-cola.test.js` no se tocan: fijan la política de la
  cola). Los módulos `.ts` corren bajo Vitest porque el Node de desarrollo (v20) no importa `.ts`.
- `salir()` (Ley 21.719) es una sola función con orden fijo, cada paso en su propio `try`, y una generación de
  sesión que impide que una cola o un GPS en vuelo resuciten tras salir. `borrado-al-salir.test.ts` recorre
  `estadoInicial`, pero sólo cobra un campo nuevo si el helper `estadoDeUnTurnoUsado()` lo ensucia: quien
  agregue un campo al store lo agrega también ahí.
- **Arranque en frío sin señal** (`instantanea.ts`, 2026-10-03): cada `GET /turno` bueno deja en `Preferences`
  (`terreno.instantanea-del-turno`, mismo nivel que el token) la patrulla por lista blanca —sin dotación,
  incidente, ronda, resumen, fotos ni audio; grabación siempre apagada al restaurar— y el teléfono de la central.
  Si el arranque falla con algo reintentable (red, 5xx, 429, 426) y la memoria no tiene patrulla, se pinta el
  turno desde ahí; la siguiente lectura buena reconcilia. Caduca a las 16 h (`despacho.turno_horas_maximas`); la
  borran `salir()` (tras la cola, antes del token) y el 401. Sin instantánea y sin poder consultar
  (`ultimaPeticion === 'fallo-de-red'`), la pantalla sin turno ofrece el PÁNICO igual: se encola y, si no había
  turno, la central lo rechaza con 403 y la cola lo avisa. E2E: `e2e/tests/terreno-arranque-sin-red.spec.ts`.
- **Detalle de los avisos del canal `terreno.usuario.{id}`**: el socket sólo trae ids; `GET novedades/vigente`
  (nota de traspaso: texto y fecha, sin autor) y `GET apoyos/{incidente}` (folio, móvil, lugar y hora de un
  pánico ABIERTO de OTRA patrulla; nada del reportante, audio ni fotos) los leen
  (`DetalleDeAvisosController`). Todo lo que no sea pánico abierto ajeno responde el mismo 404, sin route
  model binding, y con tope propio de 20/min. «Ver» muestra el detalle con «Cómo llegar» y no despacha nada.
  `novedadVigente`, `novedadAbierta` y `detalleDeApoyo` se limpian en `salir()`.
- **No hay interruptor Pennant para terreno, salvo `grabacion-de-terreno`** (ver «Interruptores»). Para
  todo lo demás, la vuelta atrás es reinstalar el APK anterior de su release.
- **Audio de terreno** (`resources/app-terreno/cola-audio.ts`, `custodia-de-audio.ts`, plugin Java
  `GrabacionDeAudioPlugin` + `ServicioDeGrabacion` + `TramosCifrados`): los bytes viven cifrados en el
  plugin y la cola es un índice en `terreno.cola-audio`. `salir()` destruye la clave PRIMERO; los tramos
  sin subir se custodian 24 h con una huella del funcionario (no su correo). El E2E del bundle usa el
  doble `window.__GRABACION_DE_AUDIO_DOBLE__`, que sólo se mira fuera del APK. `grabacion.test.ts` y
  `borrado-al-salir.test.ts` fijan el comportamiento; el plugin Java sólo se prueba en un teléfono real.
- APK: `.github/workflows/apk.yml`. `versionCode`/`versionName` salen de la etiqueta `vMAYOR.MENOR.PARCHE`
  (`tools/version-apk.mjs`; codigo = mayor*10000 + menor*100 + parche). Una etiqueta o release sin los cuatro
  secretos (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`)
  **falla**; el propio workflow verifica firma, `versionCode` y que no sea depurable. La variante `prueba` es un
  APK de depuración llamado PRUEBA, `versionCode` 1 (Gradle rechaza 0): nunca se entrega como release. Local:
  `npm run app:build && npx cap sync android` y `cd android && ./gradlew assembleDebug`.
- Revocar tokens: `php artisan terreno:revocar-tokens [--patrullero=correo] [--dispositivo=nombre] [--seco]
  [--motivo=texto] [--por=puesto] [--forzar]`. Sin opciones revoca todos los que llevan la habilidad `terreno` **escrita**
  (un token comodín `['*']` de otro sistema NO cae); no cierra turnos y, con turnos abiertos y sin `--forzar`,
  aborta. **No existe `--todos`.** Detalles que ya costaron un hallazgo: `--dispositivo` empareja **exacto y
  distinguiendo mayúsculas**; un alcance acotado que no empareja nada **falla** (antes decía «listo» con cero
  revocados); `--motivo` es **obligatorio con `--forzar`** y no admite correos, porque va al log junto al
  usuario del sistema operativo; `--seco` cuenta sin borrar. **Revocar NO impide volver a entrar**: la
  contraseña sigue emitiendo tokens, así que para un teléfono robado hay que revocar **y** rotar la contraseña
  **o quitarle el rol `patrullero`** (el rol se comprueba en cada petición: corta el token vivo y la emisión de
  uno nuevo). **«Desactivar al usuario» no existe**: no hay columna `activo` en `users`. Y `--dispositivo` no
  sirve para un teléfono concreto mientras la app mande siempre `app-terreno`. Procedimiento completo y ventana
  en `docs/DESPLIEGUE.md`.
- **Versión mínima (Fase 0 del catálogo de apps)**: `ExigirVersionMinimaDeTerreno` responde 426 a un
  `X-Terreno-Version` menor que `TERRENO_VERSION_MINIMA` (`0` = apagado), antes de `auth:sanctum` y
  también en `POST /api/terreno/token`; **el pánico (`api.patrullero.panico`) queda exento** y la cola
  **reintenta** el 426 (`reintentos.js`). Toda ruta nueva bajo `api/patrullero/` lleva el middleware
  primero o `VersionMinimaDeTerrenoTest` falla. «Primero» se mide sobre la pila ya ordenada: declararlo
  primero en la ruta no basta, por eso va con `prependToPriorityList` en `bootstrap/app.php`. La
  cabecera está en `config/cors.php` (`CorsAppTest` la cobra). El número lo hornea `apk.yml`
  (`VITE_VERSION_CODE_TERRENO`).
- **Actualizador del catálogo de apps** (`ActualizadorPlugin.java`, `TokenDelCatalogo.java`, `catalogo.ts`,
  `ui/useActualizacion.ts`, `ui/AvisoDeActualizacion.tsx`, `ui/InscripcionEnElCatalogo.tsx`): el host
  sale de `VITE_CATALOGO_TERRENO` (variable del repo `CATALOGO_TERRENO`; vacía = apagado) y solo puede ser
  `https://*.municipalidadgraneros.cl` (en un APK depurable, además `http://localhost:<puerto>` para el
  emulador con `adb reverse`). El token del catálogo es **del aparato**: `salir()` no lo borra, vive
  cifrado con el Android Keystore y nunca en Preferences; lo borra el 410 de la baja. De un teléfono
  personal no sale el modelo y nunca se pide instalar sin confirmación. La instalación se ofrece solo
  fuera de turno (ingreso y «sin turno»); en turno el aviso solo informa. **Android cierra la app al
  instalar y no avisa a JS**: la versión intentada se anota antes y el éxito se detecta al reabrir
  comparando el `versionCode` (`actualizacionCompletada()`). Con la app bloqueada (426),
  `consultar({ bloqueada: true })` pregunta siempre al servidor propio, y el diálogo nunca queda sin
  mensaje. El contrato con `dispositivos-graneros`
  (rutas `/catalogo/v1`, cabeceras y claves) lo fija `ContratoDelCatalogoDeAppsTest`; la interfaz la mide
  `e2e/tests/terreno-catalogo.spec.ts` sobre el bundle. Spec
  `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md`; runbook en `docs/DESPLIEGUE.md`,
  «Actualizar la flota desde el catálogo de apps».
- El CI prueba el APK en un emulador (`e2e/android/`, `playwright.android.config.ts`, job `e2e-android`, sólo si
  cambia el terreno). No cubre el GPS de fondo real ni la cámara; el caso de la foto está en `test.fixme`.
  El bundle se mide también sin emulador: `npm --prefix e2e run test:bundle`
  (`e2e/playwright.bundle.config.ts`), y **corre en CI** como un paso propio del job `e2e`, sin
  Laravel ni base de datos. Son los específicos que `playwright.config.ts` excluye (`testIgnore`):
  lo que se saque de una lista hay que ponerlo en la otra, o no lo corre nadie
  (`PuertaDeLasE2eDelBundleTest`).
- Con JavaScript apagado la app se ve en blanco: `index.html` sólo trae `<div id="terreno">`. Es lo esperable en
  una SPA de cliente dentro de un APK (siempre hay JS); el candado que existe es que el texto del pánico sea
  contenido del primer render (`renderToString`).
- «Llamar a la central» (T2, F4-33) lee `config('despacho.telefono_central')`, es decir
  `DESPACHO_TELEFONO_CENTRAL`, que está en `.env.example` comentada (`d3b5fe6`). **Pendiente para
  César**: ponerla en el `.env` real; sin ella el botón viaja vacío al APK y la app no lo dibuja.

# PWA del vecino (`/vecino`, Fase 4, 2026-09)

- Tercera superficie Inertia + React del sistema (junto a `/consola` y `/denuncia`), bajo el
  interruptor `pwa-del-vecino` (`config/features.php`, **nace apagado**). Middleware propio
  `HandleInertiaRequestsVecino`, vista raíz `resources/views/vecino.blade.php`, código en
  `resources/js/vecino/`, bundle propio (`vecino.css`, `vecino/app.tsx`) porque registra un
  service worker y trae pantallas que la denuncia no necesita.
- Los únicos service workers que se registran en todo el sistema, aparte de la lápida
  `public/sw.js` de la PWA de terreno retirada (ver «App de terreno»), son éste -`/vecino/sw.js`
  con `scope: '/vecino/'`, registrado sólo por `resources/js/vecino/lib/registro-del-worker.ts` (el
  bundle que carga `vecino.blade.php`; la vista misma no llama a `serviceWorker.register`)- y el
  de la PWA de la denuncia (`/denuncia-sw.js`, `scope: '/denuncia'`, ver «Marca, dos columnas y PWA
  instalable»): scopes distintos, cachés con prefijos distintos (`vecino-shell-` / `denuncia-`),
  ninguno toca las del otro. `tests/Feature/CandadosDelEcosistemaTest.php` recorre TODAS las vistas
  Blade del repo y falla si aparece un registro en ellas, y
  `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` recorre `resources/**` y sólo admite esos dos
  archivos.
- `tests/Feature/InertiaVaSoloDondeCorrespondeTest.php` cobra las tres superficies a la vez: que el
  middleware del vecino sólo alcance rutas bajo `/vecino`, que el worker, el manifest y la API del
  vecino no lleven Inertia, y que ninguna ruta lleve dos de los tres middleware de Inertia.
- `HandleInertiaRequestsVecino` **hereda de `HandleInertiaRequestsPublico` a propósito** (no
  reimplementa el contrato): comparte lo mismo que la denuncia (`errors`, `app.nombre`, `flash`) más
  `app.urlInicio` (la ruta del inicio del vecino, de `RutaDelVecino::inicio(false)`: estática, sin
  identidad; la usa la marca de la cabecera) y cambia la vista raíz (`vecino`).
  `SuperficieDelVecinoTest` fija `app` en `['nombre','urlInicio']`. El borde de salida de datos de una
  página que abre cualquiera no depende de que un `if` esté bien escrito.
- El token del teléfono viaja en una cookie **propia** (`vecino_dispositivo`,
  `config('vecino.cookie')`), HttpOnly + Secure + `SameSite=Strict` + `Path=/vecino`
  (`App\Support\Vecino\CookieDeDispositivo`): **nunca en `localStorage` ni `IndexedDB`** (un XSS en
  otra superficie del mismo dominio no puede leerla) y no viaja fuera de `/vecino`. Es distinta de
  la cookie de sesión de Laravel (`Path=/`, la del funcionario en un equipo compartido).
- El worker se sirve desde **`resources/vecino/sw.js`** (no `public/`; `WorkerController::worker()`
  decide entre ese archivo y la lápida propia `resources/vecino/sw-lapida.js` según
  `Feature::active('pwa-del-vecino')`) y cachea **sólo** la lista cerrada del shell — nunca una
  navegación, una visita Inertia ni `/vecino/api/*`. La lápida `public/sw.js` de la PWA de terreno
  (ver «Sesiones en paralelo» arriba) es un archivo distinto y no se toca.
- La lista blanca de hosts de Web Push vive en `config('vecino.push.hosts_permitidos')` y
  `sufijos_permitidos` — configuración de servidor, nunca del request: es lo que evita un SSRF al
  validar el `endpoint` que manda el navegador, tanto al suscribir como al enviar.
- `routes/vecino/*.php`: un archivo por pieza, cargados en orden alfabético por `routes/vecino.php`
  (`glob()`), para que tareas en paralelo agreguen rutas sin tocar el mismo archivo.
  `HandleInertiaRequestsVecino` va sólo en los archivos que renderizan páginas, nunca en el grupo
  `web` genérico.
- Los limitadores (`vecino-lectura`, `vecino-escritura`, `vecino-enlace`) se registran en
  `App\Providers\VecinoServiceProvider::boot()`, **no** en `routes/vecino/*.php`: producción corre
  `route:cache` y un `RateLimiter::for()` en un archivo de rutas no se registraría nunca. Limitan
  por dispositivo (hash de la cookie) además de por IP, porque media comuna sale por el mismo CGNAT.
- `App\Support\Vecino\RutaDelVecino::url()` devuelve `null` si esa ruta todavía no existe, para que
  las tareas en paralelo del plan enlacen entre pantallas sin depender de en qué ola llegó cada una.
  Con todo integrado ninguna debe quedar en `null`: lo cobra
  `tests/Feature/Vecino/RutasDelVecinoCompletasTest.php`.
- El interruptor `pwa-del-vecino` (`config/features.php`) **nace apagado**: encenderlo en
  producción es una decisión operativa, no de código — ver el runbook en `docs/DESPLIEGUE.md`.

# Cadena de custodia de fotos de terreno (F4-32, F4-42, 2026-09-24)

- Toda foto que guarda un patrullero —cierre de incidente, odómetro, foto de procedimiento— y toda
  captura del NVR se **vuelve a codificar con GD antes de escribir a disco**
  (`FotoDeTerreno::escribir()`/`guardar()`): eso quita el bloque EXIF (GPS, modelo y hora que le
  agrega el propio teléfono) y el `sha256` que queda en la base es el del binario YA guardado sin
  EXIF, no el del original que mandó el teléfono. `decodificar()` mira
  `getimagesizefromstring()` (**tope 16 megapíxeles**, `FotoDeTerreno::MAXIMO_PIXELES`; eran 40
  hasta 15555aa, pista 23) **antes** de pedirle nada a GD: sin esa guarda, un PNG de pocos bytes
  que declara 20000×20000 le costaba a GD ~800 MB de RSS y varios segundos (`memory_limit` no lo
  frena — esa memoria la reserva GD, no el motor de PHP). Se bajó a 16 porque cada foto se
  decodifica y re-codifica en línea en los dos workers de Octane que atienden también la central,
  y lo que llega de verdad queda muy por debajo (1280 px de ancho desde el APK, ~8,3 MP un
  fotograma 4K del NVR). **No lo subas para alinearlo con otro texto**: el número vive en la
  constante y en este párrafo. Una imagen inválida da **422 antes de cualquier efecto** (resolver el
  incidente, cerrar el turno, crear el incidente de cámara): la comprobación real corre dentro de
  `decodificar()`, que en los cuatro caminos ya se ejecuta ANTES del efecto — antes corría dentro
  de `escribir()`, que en algunos de esos caminos corría DESPUÉS (f71fa01, corregido en la propia
  revisión ronda 1, dc96c67).
- **Fotos de la denuncia ciudadana** (público, sin cuenta; revisión previa al deploy 2026-09-30):
  tope propio **16 MP** (eran 12 hasta el 18-nov-2026: la cámara de Android saca 4080×3072) (`FotoDeTerreno::MAXIMO_PIXELES_PUBLICO`, rechazo por cabecera con 422 «La
  foto es demasiado grande…»), **una sola decodificación por foto** (`prepararSubida()` valida y
  re-codifica en el Form Request; el registro sólo escribe bytes con `escribirPreparada()`, **nada
  de GD dentro de `DB::transaction`**) y el limitador `denuncia-con-fotos` por IP (3 cada 10 min y
  10/h, en `config/denuncia.php`), que corre en la ruta antes de decodificar y no cuenta envíos sin
  archivos. `FotosDeLaDenunciaSinDobleDecodificacionTest` mide 3 decodificaciones para 3 fotos.
- Retención en `config/despacho.php` → `fotos_dias`: **180 días** para foto de incidente y para
  foto de procedimiento (antes 365 y 30; se igualan porque las dos son evidencia de una actuación
  frente a un tercero, con personas y domicilios reconocibles aunque ya no lleven EXIF), **365**
  para el odómetro (administración pura, sin cambio). Ninguno de los tres números es una política
  aprobada: `docs/privacidad/decisiones-del-municipio.md` §10 deja el aumento de 30 a 180 días de
  la foto de procedimiento **explícitamente pendiente de que Asesoría Jurídica lo confirme o lo
  corrija** — no lo cambies sin esa decisión.
- **Miniatura de la galería del procedimiento en el APK** (`GET
  /procedimientos/{procedimiento}/fotos/{foto}`, sin sesión, dentro del grupo
  `SoloPatrulleroConTurno`): sirve la copia difuminada cuando existe, igual que
  `FotoPrivadaController` en el panel. **Riesgo residual aceptado**: con `difuminado-de-caras`
  encendido y la copia todavía sin generar, la patrulla dueña del turno ve la miniatura del
  ORIGINAL, no un 404 ni una espera. `tests/Feature/GaleriaDelProcedimientoTest.php` fija ese
  comportamiento a propósito (8539300, e9f7a05): cambiarlo es una decisión de Jurídica (D-3), no un
  accidente de código.

# Visión por foto y eventos de cámaras (Fase 4.9, 2026-09-22)

Spec: `docs/superpowers/specs/2026-09-22-vision-y-eventos-de-camaras-design.md`. Plan:
`docs/superpowers/plans/2026-09-22-vision-y-eventos-de-camaras.md`. Runbook: `docs/DESPLIEGUE.md`,
«Microservicios: nativa o remota» y «Encender la Fase 4.9».

- **Tres interruptores Pennant, los tres APAGADOS** en `config/features.php`: `patente-por-foto` (A),
  `difuminado-de-caras` (B) y `eventos-de-camaras` (C). Cada uno se decide en UN sitio
  (`ProcesarFotoDeTerreno` para A y B, `CamaraController` para C, `VisionCheck` para la salud) y
  `InterruptoresDeVisionTest` cobra que apagados no cambie ninguna respuesta ni se encole nada. **Orden
  de encendido: C → A → B** (C cuesta cero RAM en el VPS; B cambia qué imagen ve la gente y espera a
  Jurídica, D-3). No se encienden en una rama: es una decisión de despliegue con las puertas del runbook.
- **Dos modalidades, un contrato.** `vision` corre nativo (servicio del compose en la red interna
  `seguridad-graneros_vision`, `internal: true`, sin `ports:`) o remoto (`deploy/vision-remoto/`, HTTPS
  detrás de Caddy publicado sólo a la IP del VPS municipal). Laravel no distingue: `config/vision.php`
  lee `VISION_URL`/`VISION_TOKEN` y `App\Services\Vision\Vision` manda bytes y recibe JSON o bytes.
  **Candado de esquema**: `ModalidadDeVisionTest` falla si `VISION_URL` va por `http://` a un host
  alcanzable desde fuera (`HostDeTiempoReal::alcanzableDesdeFuera()` invertido); el transcriptor
  tiene el mismo candado. Cambiar de modalidad es cambiar dos variables y `docker compose stop vision`.
- **El servicio nunca recibe URLs, rutas, ids ni nombres de modelo** (requisito 5 del estándar de
  microservicios). El teléfono manda bytes; el bridge manda bytes y un slug validado por regex; el Job
  manda bytes al host de `config`. Si alguien propone «pasarle la URL de la foto», es la puerta a un
  SSRF y la respuesta es no. Tokens por canal, nunca compartidos: `VISION_TOKEN` (Laravel ↔ vision),
  `CAMARAS_TOKEN` (bridge ↔ CAD); el bridge no reutiliza el `INGEST_TOKEN` de control de acceso.
- **La patente confirmada sólo la escribe una persona.** `patente_leida` + `patente_confianza` es
  una sugerencia (`App\Support\Patente` normaliza y valida `BBBB00`/`BB0000`); `patente_confirmada` y
  `patente_aceptada_por_user_id` los escribe únicamente `ProcedimientoFoto::confirmarPatente()`
  —desde el APK (`ProcedimientoController`) o, sólo en entorno de demo, el guion de la vista de
  demostración que simula ese toque—. Nunca copiar la leída a la confirmada en un Job, un seeder ni una acción del panel. La
  confianza baja (< `vision.confianza_minima`, 0,8) sólo etiqueta, en palabras, nunca decide.
- **`difuminadas/` no se sirve por ruta.** `FotoPrivadaController` sirve la copia difuminada cuando la
  foto la tiene y responde 404 a `fotos/difuminadas/…` pedido directo; el original va por
  `fotos.original` con `ver_foto_original` (supervisor y jefatura) **y** motivo, y queda en
  `activity_log` (`fotos`) con `ip_hash`. **El motivo nunca va en la URL** (terminaba en los logs de
  acceso): la acción «Ver original» lo registra y deja un pase de un solo uso de 60 s en la sesión
  (`App\Support\AutorizacionDeFotoOriginal`); la ruta sin pase da 403. `FotoDifuminadaYOriginalTest`
  y `VerOriginalDeLaFotoTest` lo cobran. Las carpetas que
  existen son las de `FotoDeTerreno::CARPETAS` (fuente única con la purga).
- **Capturas del NVR**: `capturas_de_camara`, disco privado carpeta `capturas`, evidencia del AVISO y
  no del hecho: `vehiculos:purgar-rastro` las borra con `despacho.capturas_dias` (7 descartado / 180
  confirmado hasta D-4) dejando la fila con `ruta` null y `purgado_en`. La miniatura del listado sale
  de `Incidente::ultimaCaptura()` (relación propia, eager loaded en `IncidentesTable`) por
  `route('fotos.ver')`, con `alt` «Captura de {cámara}, {evento}, {hora}» y tamaño fijo 64×36.
- **Sin datos personales en logs** en los tres lados: ni patentes, ni rutas de fotos con nombre, ni
  IPs en claro. El bridge tiene `test_pii_fuera_del_log.py`; acá, `VerOriginalDeLaFotoTest`
  comprueba que la bitácora guarde `ip_hash` y no `ip`.
