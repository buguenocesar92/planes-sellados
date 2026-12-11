# Plantillas dinámicas (sub-proyecto 1 del reemplazo de hefesto-studio.cl): plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Un módulo de plantillas web por rubro, guardado en base de datos y administrado entero desde Filament, que se publica en la landing (Blade SEO), se prueba en un personalizador Inertia + React y, detrás de un interruptor apagado, se descarga como pack saneado sin GSAP.

**Architecture:** Siete tablas `site_template_*` con barreras de negocio en los modelos; el pack (zip) entra por `UploadValidator` → `InspectorDeZip` → `NormalizadorDeVistaPrevia` dentro de un job en cola y queda en un disco privado `plantillas`. Lo publicado se sirve en Blade cacheable con ETag (`/plantillas`, `/en/templates`), las vistas previas en un documento en sandbox de origen opaco con su propia CSP, el personalizador en un grupo Inertia público nuevo sin sesión (`sitio-interactivo`) y las descargas con doble salto (contador + URL firmada) tras dos limitadores.

**Tech Stack:** PHP ^8.4 (contenedor 8.5) · Laravel 13.20 · Filament 5.7.6 · Livewire 4.4.2 · Shield 4.2.0 (fijado) · spatie/laravel-csp 3.29 · laravel/pennant ^1.26 · spatie/laravel-data ^4.23 · spatie/laravel-typescript-transformer ^3.3 · spatie/laravel-activitylog ^4.12 · inertiajs/inertia-laravel ^3.3 · @inertiajs/react ^3.7 · React 19.2 · TypeScript 5.9 · Tailwind 4.3 · motion ^13 · Pest 4.7 · Vitest 4.1 · Playwright (e2e/) · MariaDB.

**Spec:** `docs/superpowers/specs/2026-10-10-plantillas-dinamicas-design.md` (aprobado por César el 2026-10-10 con TODAS las recomendaciones de D1–D13). Quien ejecute lee el spec y este plan juntos.

## Global Constraints

Cada tarea las incluye implícitamente. Valores copiados del spec.

- **Versiones:** las de Tech Stack, verificadas en `composer.json`, `package.json` y `CLAUDE.md` (tabla «Versiones de ESTE repo»). Ninguna API de Filament/Livewire/Inertia sin `search-docs` (Boost) o lectura del `vendor/` en la sesión.
- **Cero dependencias nuevas** (composer ni npm). «Una dependencia npm nueva no entra sin auditoría (no se prevé ninguna).»
- **Sin GSAP en ningún lado.** El inspector rechaza el pack si un `.html` o `.css` coincide con `/GreenSock|gsap\.com|ScrollTrigger|gsap-core/i`; ningún zip descargable lo contiene. Animación: CSS `animation-timeline: view()` dentro de `@supports` y `prefers-reduced-motion: no-preference`.
- **Sin precios:** «los montos siguen saliendo solo del registro (`CatalogoPublico`) y del catálogo del Estudio»; los `items` del pack se fuerzan a `price: null, published: false` (barrera en el modelo).
- **Sin datos personales de visitantes:** «No hay formularios, cookies, analítica ni sesión en las rutas nuevas». El contador de descargas es `(versión, día, conteo)`; la IP solo vive como clave del limitador.
- **Nombres:** tablas con prefijo `site_template_`, modelos en inglés (`SiteTemplate…`), servicios/controladores/tests en español como el resto del repo.
- **i18n:** columnas `_es` / `_en` (D11); `_es` obligatorio para publicar; mismo slug en los dos idiomas (D13). `/en/templates/{slug}` da 404 si `SiteTemplate::tieneIngles()` es falso.
- **Slug:** regex `^[a-z0-9]+(-[a-z0-9]+)*$`, ≤ 60, inmutable desde la primera publicación.
- **Interruptores:** feature Pennant `plantillas` y `plantillas-descargas`, ambas nacen `false` en `config/features.php`.
- **Permisos (D5):** importar, subir versión, publicar, despublicar, usar versión y borrar → solo `super_admin`; `administrator` ve, crea, edita textos/imágenes/orden y solo VE estilos, niveles y categorías; `user` nada.
- **Zip:** ≤ 200 entradas; ≤ 15 MB por entrada; ≤ 60 MB descomprimido total; razón ≤ 100:1; extensiones `html, css, json, csv, md, txt, webp, png, jpg`; `pack.json` ≤ 64 KB; prefijo único `<slug>/`; sin symlinks, cifrado, zips anidados ni `extractTo()`.
- **CSP de la vista previa (literal del spec):** `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self' data:; connect-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'self'; sandbox allow-scripts`.
- **Límites de descarga:** por IP **10/hora**, global **500/hora**, URL firmada relativa de **5 min**; borradores con URL firmada relativa de **10 min**.
- **Rendimiento:** LCP < 2,5 s · INP < 200 ms (objetivo 150) · CLS < 0,1; portada de la ficha `prioritaria`; webp ≤ ~120 KB a 960 px; sin N+1.
- **Accesibilidad:** WCAG 2.2 AA en claro y oscuro; insignias y niveles con texto, nunca solo color; axe grave/crítico en una vista previa **bloquea publicar** (D9).
- **Migraciones:** nunca automáticas en producción; se genera el SQL con `make migraciones-sql DESDE=2026_10_10` → `docs/migraciones/2026-10-10-plantillas.sql` y César lo aplica (`MigracionesNoSeAplicanSolasEnProduccionTest`).
- **Commits:** en español explicando el porqué, `git commit --only -- <rutas>`, autor el `git config` del repo, **sin** `Co-Authored-By` ni atribución a IA, **nunca** push.

### Decisiones derivadas al leer el zip real (refinan el spec; César las ve en el informe)

El spec se escribió sobre el inventario del zip; al leer `downloads/cafeteria.zip` byte a byte aparecieron cinco hechos que obligan a precisar reglas sin cambiar su intención:

1. **Los 48 zips traen `.js`** (`assets/experience.js` con GSAP y `assets/system-runtime.js`). Con «ningún `.js`» como rechazo, ningún pack entraría. Regla aplicada: una entrada `.js` (y su compañera `*.js.LEGAL.txt`) se **omite** y se anota en `omitted`; el pack no se rechaza por eso. Lo que sí rechaza el pack: GSAP dentro de un `.html` o `.css`, o una extensión fuera de la lista blanca que no sea `.js`.
2. **`assets/THIRD-PARTY-NOTICES.md` nombra «GSAP 3.13.0 y ScrollTrigger» en texto.** Es un aviso, no código; si el escaneo GSAP lo omitiera, el pack se rechazaría por «falta THIRD-PARTY-NOTICES». Regla: el escaneo GSAP no se aplica a ese archivo (se conserva como evidencia y NO viaja tal cual en el zip descargable: el portal genera `LICENCIAS-DE-TERCEROS.md`).
3. **Cada vista trae un `<style>` en línea de ~80 KB** y un único `style="--accent:…"`. Con `style-src 'self'` el navegador los bloquearía. El normalizador extrae el `<style>` a `estilo-<vista>.css` y el atributo de marca a `marca.css` (`[data-marca]{…}`).
4. **Licencias y accesibilidad se registran POR VERSIÓN** (`site_template_versions.licenses_reviewed_*` y `accessibility_*`), no en `site_templates`. El requisito del spec («revisión posterior a la creación de la versión vigente») es el mismo; ponerlo en la versión evita que «Usar esta versión» deje una plantilla publicada con la revisión de otra versión.
5. **Columnas adicionales necesarias para reglas del spec:** `site_templates.copy_is_autogenerated` (§6.4 «marcado como autogenerado»), `site_template_versions.photo_credits` (créditos de fotos para la ficha y `LICENCIAS-DE-TERCEROS.md`, §10.1).

Además: la razón 100:1 se aplica a entradas ≥ 64 KB (un CSS de 2 KB comprime 100:1 sin ser una bomba); la acción opcional «Nueva plantilla desde zip» no se construye (YAGNI: se crea la ficha y se sube la versión); el runtime de la vista es un **guion clásico sin `import`/`export`**, porque un `<script type="module">` desde un documento de origen opaco se pide en modo CORS y Caddy no manda `Access-Control-Allow-Origin` para `/build/*`.

## Review Focus

Entradas o condiciones que el spec implica, que ninguna prueba del spec ejercita y que más probablemente muerden a quien use esto. Cada línea tiene su test en la tarea dueña.

1. **Pack con vistas faltantes** (un rubro sin `preview-boutique.html`): la versión queda `ready` con `views_available` sin `boutique`, la ficha no pinta esa miniatura, el personalizador no ofrece ese estilo y `/vista/boutique` da 404 (no 500). Tests en Tarea 15 (job) y Tarea 26 (ruta).
2. **Doble envío de la misma versión** (doble clic en «Subir versión» o dos sesiones a la vez): la segunda choca con `unique(site_template_id, version)` y debe terminar en `PackRechazado` con mensaje claro, no en un 500 con SQL. Test en Tarea 15.
3. **Fragmento hostil o largo en el personalizador** (`#nombre=<img src=x onerror=alert(1)>` o 200 caracteres con emoji, `accent=zzz`): el nombre se aplica con `textContent` truncado a 40 caracteres por grafema y el color inválido se ignora. Tests Vitest en Tarea 27 (runtime), Tarea 31 (lib) y Tarea 32 (pantalla).
4. **Zip con carpeta raíz distinta al slug** (`cafeteria-v2/…` para la plantilla `cafeteria`): rechazo con mensaje que nombra los dos, sin escribir nada. Test en Tarea 13.
5. **Categoría con acentos y espacios en `catalog.json`** («Servicios profesionales», «Belleza y Bienestar»): `code` estable (`servicios-profesionales`) y la segunda importación no crea duplicados. Test en Tarea 18.

---

## Cómo se ejecuta (restricciones del entorno)

1. **La suite necesita MariaDB (`sistema_test`) y el Postgres de registro** (`bin/registry-test-up`; `make test` hace ambas cosas). Los subagentes aislados en sandbox **no alcanzan una base por TCP ni Docker**. Por eso:
   - el implementador escribe el test y el código, corre lo que no necesita base (Vitest, `php -l`, Pint) y **devuelve el comando exacto** para el orquestador; si su entorno sí alcanza la base, lo corre él;
   - el **orquestador (sesión principal) corre la suite fuera del sandbox** contra una MariaDB desechable en `127.0.0.1:33306`:

     ```bash
     env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest <archivo>
     ```

     (`phpunit.xml` fuerza `DB_DATABASE=sistema_test`; la clave real de prueba no se escribe en ningún archivo). La MariaDB desechable se levanta con `systemd-run --user --unit=repro-mariadb-plantillas -p RuntimeMaxSec=2h -p MemoryMax=3G …` y se apaga al cerrar (`systemctl --user stop 'repro-*'`).
2. **`tests/Feature/Sitio/CacheDeLaPortadaTest.php` falla en este entorno** por falta del registro Postgres. No es regresión: se anota y se sigue. Cualquier otro rojo sí lo es.
3. **`.env.example` no lo puede editar la herramienta Edit** (permisos del usuario): las líneas nuevas van en un paso «👤 César edita `.env.example`» con el bloque exacto (Tarea 1). `EnvExampleCompletoTest` queda rojo hasta ese paso; el orquestador espera a César antes de cerrar la Tarea 1.
4. **Los agentes `implementador-tdd` quedan aislados en un worktree** y los briefs git-ignorados (`.superpowers/sdd/`) no viajan. Recomendación: usar **`general-purpose` sobre el checkout principal** (`/home/cesar/Dev/hefesto-portal`, rama `feature/sitio-studio`), una tarea a la vez, con `sesion tomar` antes y `sesion soltar` después. Si se usa `implementador-tdd` en worktree: el agente commitea en su rama del worktree; el orquestador reconcilia con `git -C /home/cesar/Dev/hefesto-portal cherry-pick <sha>` (nunca merge de ramas enteras), corre la suite en el checkout principal y borra el worktree. En ambos casos el brief de la tarea se pasa **dentro del prompt**, no como archivo.
5. **Pint y PHPStan** (no necesitan base):

   ```bash
   env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
   env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
   ```

   Frontend: `env -C /home/cesar/Dev/hefesto-portal npm run types:check` y `npx vitest run <archivo>`; build: `npm run build`.
6. **Antes de tocar el repo:** `/home/cesar/Dev/scripts/sesion estado /home/cesar/Dev/hefesto-portal`. Si hay marcador ajeno: `git log --oneline -5` y `git status` antes de cualquier reset/checkout.
7. **Modelo por tarea:** cada tarea lleva su nivel sugerido: **barato** (transcripción del código del plan), **estándar** (integración o multi-archivo), **el más capaz** (review final). Cada tarea cierra con su test verde, Pint, PHPStan (si tocó PHP) y commit; un `revisor-spec` por tarea antes de la siguiente.
8. **Cierre de cada fase:** la suite completa por el orquestador (comando del punto 1 sin `<archivo>`), `npm run types:check` si tocó frontend, y capturas 1440/390 × claro/oscuro si tocó UI.

## Mapa de archivos

| Archivo | Responsabilidad | Tarea |
|---|---|---|
| `CLAUDE.md`, `.ai/rules/sitio-publico.md`, `.ai/rules/index.md` | Enmienda D1 | 1 |
| `config/features.php`, `config/plantillas.php` | Interruptores y límites | 1 |
| `app/Enums/{SistemaDePlantilla,DisposicionDePlantilla,VistaDePlantilla}.php` | Listas cerradas | 2 |
| `database/migrations/2026_10_10_1*_*.php` | Esquema | 3 |
| `app/Models/SiteTemplate{Category,Style,PlanLevel}.php` + factories | Catálogo auxiliar | 4, 5 |
| `app/Models/SiteTemplate{,Version,Image,DownloadStat}.php` + factories | Plantilla y versiones con barreras | 4, 5, 7 |
| `app/Support/Plantillas/PublicacionRechazada.php` | Requisitos pendientes | 7 |
| `app/Policies/SiteTemplate*Policy.php`, `config/filament-shield.php`, `database/seeders/RolesSeeder.php` | Permisos | 6 |
| `app/Filament/Resources/SiteTemplate{Style,PlanLevel,Category}Resource*` | Recursos simples | 8 |
| `app/Filament/Resources/SiteTemplateResource*` | Recurso principal, relaciones y acciones | 9, 10, 16, 17, 28 |
| `app/Services/Uploads/UploadValidator.php` | Tipos `PACK_PLANTILLA`, `IMAGEN_PLANTILLA` (webp) | 11 |
| `app/Services/Plantillas/{EsquemaDePack,PackRechazado}.php` | Validación de `pack.json` | 12 |
| `app/Services/Plantillas/{InspectorDeZip,PackInspeccionado}.php` | Zip seguro | 13 |
| `app/Services/Plantillas/{NormalizadorDeVistaPrevia,VistaNormalizada}.php` | HTML/CSS saneado | 14 |
| `app/Services/Plantillas/{CreditosDeFotos,RegistradorDeVersion,ResultadoDeRegistro}.php`, `app/Jobs/ProcesarVersionDePlantilla.php`, `config/filesystems.php` | Pipeline de versión | 15 |
| `app/Services/Plantillas/AlmacenDeImagenesDePlantilla.php`, `app/Jobs/GenerarVariantesDeImagenDePlantilla.php` | Imágenes públicas | 17 |
| `app/Console/Commands/ImportarPlantillas.php` | `plantillas:importar` | 18 |
| `app/Support/Plantillas/{CacheDePlantillas,CatalogoDePlantillas,UrlsDePlantillas}.php`, `app/Providers/PlantillasServiceProvider.php` | Lectura cacheada, invalidación, sitemap | 19, 23, 26 |
| `routes/sitio.php`, `app/Http/Controllers/Sitio/PlantillasController.php`, `resources/views/sitio/plantillas/*` | Blade SEO | 21, 22 |
| `resources/views/components/sitio/{seo,layout,cabecera}.blade.php`, `resources/views/components/imagen.blade.php`, `app/Support/Sitio/Idioma.php`, `app/Support/Plantillas/DatosEstructurados.php`, `lang/{es,en}/plantillas.php` | SEO por plantilla y textos | 20 |
| `resources/views/sitio/portada.blade.php`, `resources/views/sitio/partials/plantillas-destacadas.blade.php`, `docker/caddy/estaticos.caddyfile` | Portada y estáticos | 24 |
| `database/seeders/PlantillasDeDemostracionSeeder.php`, `e2e/tests/plantillas*.spec.ts`, `e2e/playwright.config.ts` | E2E | 25, 29, 33, 38 |
| `app/Support/Csp/PoliticaDeVistaPrevia.php`, `app/Support/Plantillas/{RuntimeDeVistaPrevia,DocumentoDeVistaPrevia}.php`, `routes/plantillas.php`, `app/Http/Controllers/Plantillas/VistaPreviaController.php` | Vista previa en sandbox | 26 |
| `resources/js/plantillas/vista-previa.js` (+ test), `vite.config.js`, `vitest.config.ts` | Runtime sin GSAP | 27 |
| `app/Console/Commands/RegistrarAccesibilidadDePlantilla.php` | D9 | 28 |
| `routes/sitio-interactivo.php`, `app/Http/Middleware/HandleInertiaDelSitio.php`, `resources/views/sitio-interactivo.blade.php`, `resources/js/sitio-interactivo/app.tsx`, `bootstrap/app.php`, `config/inertia.php` | Grupo Inertia público | 30 |
| `app/Data/Sitio/*.php`, `app/Http/Controllers/Plantillas/PersonalizadorController.php`, `resources/js/consola/types/generated.d.ts` | Props tipadas | 30 |
| `resources/js/sitio-interactivo/lib/{contraste,fragmento,textos}.ts` (+ tests) | Lógica pura | 31 |
| `resources/js/sitio-interactivo/pages/Sitio/Personalizador.tsx`, `components/*` | Pantalla | 32 |
| `app/Jobs/ConstruirPackDescargable.php`, `app/Services/Plantillas/LicenciasDeTerceros.php` | Zip descargable | 34 |
| `app/Console/Commands/AuditarPacksDePlantillas.php` | Revisión de los 48 | 35 |
| `app/Http/Controllers/Plantillas/DescargaController.php`, `app/Providers/AppServiceProvider.php` | Descargas | 36 |
| `app/Console/Commands/{EnlacesDeBorradorDePlantillas,CargarMiniaturasDePlantillas}.php` | Apoyo a miniaturas | 37 |
| `e2e/tools/plantillas-miniaturas.spec.ts` | Miniaturas y axe de vistas (fuera de producción) | 38 |

## Mapa de nombres (contrato entre tareas)

| Nombre | Firma / valor |
|---|---|
| `App\Enums\SistemaDePlantilla` | `enum: string` → `Wordpress='wordpress'`, `Woocommerce='woocommerce'`, `Odoo='odoo'`, `Chatwoot='chatwoot'`, `Whatsapp='whatsapp'`, `Invoiceninja='invoiceninja'` |
| `App\Enums\DisposicionDePlantilla` | `Service='service'`, `Booking='booking'`, `Shop='shop'`, `Course='course'`, `Menu='menu'`, `Property='property'` |
| `App\Enums\VistaDePlantilla` | `Editorial`, `Boutique`, `Directo`, `Gestion`, `Atencion`, `Documentos`; `esEstilo(): bool`; `sistemaRequerido(): ?SistemaDePlantilla`; `archivoDelPack(): string` (`preview-<valor>.html`); `static estilos(): list<self>` |
| `SiteTemplate` | consts `ESTADO_BORRADOR='draft'`, `ESTADO_PUBLICADA='published'`, `SLUG_REGEX`; `tieneIngles(): bool`; `fuePublicada(): bool`; `texto(string $campo, string $idioma): ?string`; `lista(string $campo, string $idioma): list<string>`; `parrafos(string $idioma): list<string>`; `requisitosPendientes(): list<string>`; `publicar(User $quien): void`; `despublicar(User $quien): void`; `usarVersion(SiteTemplateVersion $version, User $quien): void`; scope `publicadas()`; relaciones `category()`, `minimumPlanLevel()`, `versions()`, `currentVersion()`, `images()`, `cover()` |
| `SiteTemplateVersion` | consts `ESTADO_PROCESANDO='processing'`, `ESTADO_LISTA='ready'`, `ESTADO_RECHAZADA='rejected'`, `ORIGEN_IMPORTACION='catalog_import'`, `ORIGEN_SUBIDA='zip_upload'`, `DISCO='plantillas'`; `carpeta(): string`; `tieneVista(VistaDePlantilla $vista): bool`; `accesibilidadAprobada(): bool`; `licenciasRevisadas(): bool`; `marcarLicenciasRevisadas(User $quien): void`; `registrarAccesibilidad(int $graves): void`; `static sinPrecios(array $pack): array`; const `CAMPOS_MUTABLES_EN_LISTA` |
| `SiteTemplateImage` | consts `ROL_PORTADA='cover'`, `ROL_MINIATURA='thumbnail'`, `ROL_GALERIA='gallery'`, `LICENCIAS=['propia','unsplash','ia','otra']` |
| `SiteTemplateDownloadStat::registrar(SiteTemplateVersion $version): void` | upsert `(version, día)` +1 |
| `PublicacionRechazada` | `extends DomainException`; `public readonly array $pendientes` (`list<string>`) |
| `PackRechazado` | `extends RuntimeException` (mensaje sin datos personales) |
| `EsquemaDePack::validar(array $pack): array` | devuelve el pack saneado |
| `InspectorDeZip::leerIdentidad(string $rutaZip): array{slug: string, version: string}` · `inspeccionar(string $rutaZip, string $destino, ?string $slugEsperado): PackInspeccionado` | |
| `PackInspeccionado` | readonly `slug`, `version`, `pack` (array), `archivos` (`array<string, string>` relativo → ruta absoluta), `omitidos` (`list<array{archivo: string, motivo: string}>`), `sha256` |
| `NormalizadorDeVistaPrevia::normalizar(string $html, VistaDePlantilla $vista): VistaNormalizada` · `sanearCss(string $css): string` · `static marcaCss(array $variables): string` | consts `TOKEN_RECURSO='__HEFESTO_RECURSO__'`, `TOKEN_RUNTIME='<!--__HEFESTO_RUNTIME__-->'` |
| `VistaNormalizada` | readonly `html`, `css`, `variables` (`array<string, string>`) |
| `CreditosDeFotos::leer(string $avisos, ?string $generadas): list<array{archivo: string, licencia: string, credito: string, url: ?string}>` | |
| `RegistradorDeVersion::registrar(SiteTemplate $plantilla, string $rutaZip, string $origen, ?int $usuarioId, bool $enCola = true): ResultadoDeRegistro` | |
| `ResultadoDeRegistro` | readonly `estado` (`'creada'|'sin_cambios'`), `version` |
| `ProcesarVersionDePlantilla(int $versionId)` | ShouldQueue, `tries=1`, `timeout=80` |
| `CacheDePlantillas` | `version(): int`, `clave(string $sufijo): string`, `invalidar(): void` (estáticos) |
| `CatalogoDePlantillas` | `publicadas(): Collection`, `porSlug(string $slug): ?SiteTemplate`, `destacadas(): Collection`, `porCategoria(string $idioma): Collection`, `niveles(): Collection`, `estilos(): Collection` |
| `UrlsDePlantillas::registrar(): void` | agrega la fuente al `Sitemap` |
| `RuntimeDeVistaPrevia` | `__construct(string $directorioDeBuild)`, `archivo(): string`, `url(): string`, `rutaAbsoluta(): string`; const `ENTRADA='resources/js/plantillas/vista-previa.js'` |
| `DocumentoDeVistaPrevia::armar(SiteTemplate $plantilla, SiteTemplateVersion $version, VistaDePlantilla $vista, bool $firmar): string` | |
| Rutas | `sitio.plantillas`, `sitio.plantillas.ver`, `sitio.en.plantillas`, `sitio.en.plantillas.ver`, `sitio.plantillas.vista`, `sitio.plantillas.vista.recurso`, `sitio.plantillas.vista.borrador`, `sitio.plantillas.personalizar`, `sitio.en.plantillas.personalizar`, `sitio.plantillas.descargar`, `sitio.en.plantillas.descargar`, `plantillas.descarga.archivo` |
| Permisos Shield | `view_any_site_template`, `view_site_template`, `create_site_template`, `update_site_template`, `delete_site_template`, `reorder_site_template`, `publish_site_template`, `upload_version_site_template`; `{view_any,view,create,update,delete}_site_template_{style,plan_level,category}` |
| Limitadores | `plantillas-descarga`, `plantillas-descarga-global` |
| Página Inertia | `Sitio/Personalizador`, prop única `personalizador: App.Data.Sitio.PersonalizadorData` |

---

# F0 — Reglas, interruptores y configuración

### Task 1: Enmienda D1 de las reglas, features apagadas y `config/plantillas.php`

**Nivel:** estándar · **Reglas:** `.ai/rules/reglas-y-boost.md`, `.ai/rules/configuracion.md`, `.ai/rules/sitio-publico.md`

**Files:**
- Modify: `CLAUDE.md` (sección «Restricciones que no se negocian», viñeta que empieza «**Inertia + React sólo en la consola de operador**»)
- Modify: `.ai/rules/sitio-publico.md` (frontmatter `paths:` y viñeta nueva al final)
- Modify: `.ai/rules/index.md` (fila de `sitio-publico.md`)
- Modify: `config/features.php`
- Create: `config/plantillas.php`
- Test: `tests/Feature/Plantillas/ConfiguracionDePlantillasTest.php`

**Interfaces:**
- Consumes: nada.
- Produces: features `plantillas` y `plantillas-descargas` (nacen `false`); claves `config('plantillas.*')`: `disco`, `subida.max_kb`, `zip.{max_entradas,max_bytes_por_entrada,max_bytes_total,max_razon,umbral_razon_bytes,max_pack_json}`, `destacadas`, `cache_segundos`, `vista_previa.firma_minutos`, `descargas.{por_ip,global,firma_minutos}`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

/**
 * Plantillas dinámicas, F0: los interruptores nacen apagados, la configuración
 * fija todas sus claves (configuracion.md) y las reglas dicen dónde vive el
 * Inertia público (D1). Si la enmienda no queda escrita, el próximo agente
 * «corregirá» el personalizador (spec §18, deriva de reglas).
 */
uses(RefreshDatabase::class);

it('las features de plantillas nacen apagadas', function () {
    $features = require config_path('features.php');

    expect($features)->toHaveKey('plantillas')
        ->and($features)->toHaveKey('plantillas-descargas')
        ->and($features['plantillas'])->toBeFalse()
        ->and($features['plantillas-descargas'])->toBeFalse()
        ->and(Feature::active('plantillas'))->toBeFalse()
        ->and(Feature::active('plantillas-descargas'))->toBeFalse();
});

it('config/plantillas.php fija todas sus claves', function () {
    expect(config('plantillas.disco'))->toBe('plantillas')
        ->and(config('plantillas.subida.max_kb'))->toBe(15360)
        ->and(config('plantillas.zip'))->toBe([
            'max_entradas' => 200,
            'max_bytes_por_entrada' => 15 * 1024 * 1024,
            'max_bytes_total' => 60 * 1024 * 1024,
            'max_razon' => 100,
            'umbral_razon_bytes' => 64 * 1024,
            'max_pack_json' => 64 * 1024,
        ])
        ->and(config('plantillas.destacadas'))->toBe(6)
        ->and(config('plantillas.cache_segundos'))->toBe(3600)
        ->and(config('plantillas.vista_previa.firma_minutos'))->toBe(10)
        ->and(config('plantillas.descargas.por_ip'))->toBe(10)
        ->and(config('plantillas.descargas.global'))->toBe(500)
        ->and(config('plantillas.descargas.firma_minutos'))->toBe(5);
});

it('las reglas del repo dicen dónde vive el Inertia público (D1)', function () {
    $claude = (string) file_get_contents(base_path('CLAUDE.md'));
    $regla = (string) file_get_contents(base_path('.ai/rules/sitio-publico.md'));
    $indice = (string) file_get_contents(base_path('.ai/rules/index.md'));

    expect(str_contains($claude, 'routes/sitio-interactivo.php'))->toBeTrue('CLAUDE.md no tiene la enmienda D1')
        ->and(str_contains($claude, 'Inertia + React sólo en la consola de operador'))->toBeFalse('CLAUDE.md conserva la regla vieja, que ya contradice /app y el personalizador')
        ->and(str_contains($regla, "  - 'routes/sitio-interactivo.php'"))->toBeTrue('sitio-publico.md no cubre el grupo nuevo en su frontmatter')
        ->and(str_contains($regla, 'PoliticaDeVistaPrevia'))->toBeTrue('sitio-publico.md no nombra la política de la vista previa')
        ->and(str_contains($indice, 'routes/sitio-interactivo.php'))->toBeTrue('index.md no mapea la regla al grupo nuevo: nadie la encontraría');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Plantillas/ConfiguracionDePlantillasTest.php`
Expected: FAIL — `plantillas` no está en `config/features.php`, `config('plantillas.disco')` es `null`, la enmienda no existe.

- [ ] **Step 3: Implementación mínima**

En `config/features.php`, antes del `];` final:

```php
    // Plantillas web por rubro (spec 2026-10-10): /plantillas, la ficha, la vista
    // previa en sandbox y el personalizador. Apagada hasta que César importe,
    // revise y publique (F7). Apagada → 404 en todas las rutas públicas del módulo.
    'plantillas' => false,

    // Descarga pública de packs (D3). Apagada hasta rehacer los zips sin GSAP y
    // revisar licencias de los 48 (`plantillas:auditar-packs`, spec §10.1).
    'plantillas-descargas' => false,
```

`config/plantillas.php`:

```php
<?php

/*
|--------------------------------------------------------------------------
| Plantillas web por rubro (spec 2026-10-10-plantillas-dinamicas)
|--------------------------------------------------------------------------
|
| Todas las claves fijadas (configuracion.md): lo único por despliegue son los
| dos límites de descarga. Los topes del zip son la defensa contra zip slip y
| zip bomb (spec §7.2) y no se aflojan por .env.
|
*/

return [

    // Disco privado donde viven origen.zip, las vistas saneadas y el descargable.
    'disco' => 'plantillas',

    // Tope del FileUpload del panel (KB). Por debajo del tope temporal de Livewire.
    'subida' => [
        'max_kb' => 15360,
    ],

    'zip' => [
        'max_entradas' => 200,
        'max_bytes_por_entrada' => 15 * 1024 * 1024,
        'max_bytes_total' => 60 * 1024 * 1024,
        'max_razon' => 100,
        // La razón de compresión solo se mide desde este tamaño: un CSS de 2 KB
        // comprime 100:1 sin ser una bomba.
        'umbral_razon_bytes' => 64 * 1024,
        'max_pack_json' => 64 * 1024,
    ],

    // Cuántas destacadas muestra la portada.
    'destacadas' => 6,

    // Vida del catálogo cacheado en Redis (se invalida por evento, esto es techo).
    'cache_segundos' => 3600,

    'vista_previa' => [
        // Enlace firmado de un borrador desde el panel (§9.4).
        'firma_minutos' => 10,
    ],

    'descargas' => [
        'por_ip' => (int) env('PLANTILLAS_DESCARGAS_POR_IP', 10),
        'global' => (int) env('PLANTILLAS_DESCARGAS_GLOBAL', 500),
        // Vida de la URL firmada del archivo (§10.2).
        'firma_minutos' => 5,
    ],

];
```

En `CLAUDE.md`, reemplazar la viñeta completa que empieza «- **Inertia + React sólo en la consola de operador** (`/consola`)…» (hasta «Convenciones: skill `inertia-react-design`.») por:

```markdown
- **Inertia + React vive en tres lugares** (enmienda D1, spec 2026-10-10-plantillas-dinamicas):
  `/consola` (operador), `/app` (cliente autenticado) y las **pantallas públicas interactivas**
  declaradas en `routes/sitio-interactivo.php`. Estas últimas: sin sesión, cookies ni CSRF;
  `noindex` con canonical a su página Blade; props solo por Data classes; política del sitio
  sin excepciones; nunca reemplazan la página SEO (toda URL indexable sigue siendo Blade y
  completa sin JavaScript). La vista previa de una plantilla es un documento en sandbox de
  origen opaco con su propia política (`PoliticaDeVistaPrevia`) y su runtime aislado
  (`resources/js/plantillas/vista-previa.js`, guion clásico sin `import`). Nunca React
  incrustado dentro de una página Livewire o Filament: si hace falta React, la página es de
  Inertia completa. Convenciones: skill `inertia-react-design`.
```

En `.ai/rules/sitio-publico.md`, el frontmatter queda:

```yaml
---
paths:
  - 'routes/sitio.php'
  - 'routes/sitio-interactivo.php'
  - 'routes/plantillas.php'
  - 'app/Http/Controllers/Sitio/**'
  - 'app/Http/Controllers/Plantillas/**'
  - 'app/Support/Sitio/**'
  - 'app/Support/Plantillas/**'
  - 'resources/views/sitio/**'
  - 'resources/views/sitio-interactivo.blade.php'
  - 'resources/views/components/sitio/**'
  - 'resources/css/sitio.css'
  - 'resources/js/sitio-interactivo/**'
  - 'resources/js/plantillas/**'
  - 'tools/paletas-de-entidad.php'
---
```

y al final del archivo se agrega:

```markdown
- **Pantallas públicas interactivas (D1, plantillas).** Inertia + React público vive SOLO en
  `routes/sitio-interactivo.php` (grupo sin `web`: `NoncePorPeticion`, `AddCspHeaders` con la
  política del sitio, `CabecerasDeEndurecimiento`, `HandleInertiaDelSitio`, `feature:…`).
  Sin sesión, cookies ni CSRF; `Cache-Control: no-cache`; `<meta name="robots"
  content="noindex,follow">` y canonical a la ficha Blade; props solo Data classes
  (`PropsDelSitioSonDataTest`); `share()` solo `app.nombre` e `idioma`. Ninguna ruta del grupo
  `sitio` renderiza Inertia (`FronteraDeLaConsolaTest`).
- **Vista previa de plantillas = documento en sandbox.** `routes/plantillas.php` sirve el HTML
  saneado con `PoliticaDeVistaPrevia` (`default-src 'none'`, `sandbox allow-scripts`, sin
  `allow-same-origin`/`allow-forms`/`allow-popups`/`allow-downloads`, `frame-ancestors
  'self'`) y `X-Robots-Tag: noindex`. El runtime (`resources/js/plantillas/vista-previa.js`)
  es un guion CLÁSICO sin `import`/`export`: un módulo pedido desde un origen opaco viaja en
  modo CORS y `/build/*` no manda `Access-Control-Allow-Origin`. Sin GSAP, nunca.
```

En `.ai/rules/index.md`, la fila de `sitio-publico.md` queda (mismo formato que escribe `RuleRepository::writeIndex()`):

```markdown
| routes/sitio.php, routes/sitio-interactivo.php, routes/plantillas.php, app/Http/Controllers/Sitio/**, app/Http/Controllers/Plantillas/**, app/Support/Sitio/**, app/Support/Plantillas/**, resources/views/sitio/**, resources/views/sitio-interactivo.blade.php, resources/views/components/sitio/**, resources/css/sitio.css, resources/js/sitio-interactivo/**, resources/js/plantillas/**, tools/paletas-de-entidad.php | .ai/rules/sitio-publico.md |
```

- [ ] **Step 4: 👤 César edita `.env.example`**

La herramienta Edit no puede escribir `.env.example`. El orquestador le pide a César agregar este bloque (al final, o junto a los límites de contacto):

```dotenv
# Plantillas (spec 2026-10-10): descarga pública de packs, detrás de la feature
# «plantillas-descargas» (nace apagada). Topes por hora: por IP y para todo el sitio.
PLANTILLAS_DESCARGAS_POR_IP=10
PLANTILLAS_DESCARGAS_GLOBAL=500
```

Sin este paso `tests/Feature/EnvExampleCompletoTest.php` queda rojo (el código lee dos claves que la plantilla no nombra).

- [ ] **Step 5: Correr y ver verde**

Run (orquestador): el comando del Step 2, más `…vendor/bin/pest tests/Feature/EnvExampleCompletoTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/ConfiguracionPresenteTest.php`
Expected: PASS (los cuatro archivos).

- [ ] **Step 6: Pint y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
git -C /home/cesar/Dev/hefesto-portal add config/plantillas.php tests/Feature/Plantillas/ConfiguracionDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas F0: interruptores apagados, configuración fijada y enmienda D1 de las reglas, para que el Inertia público tenga dónde vivir sin que el próximo agente lo revierta" -- CLAUDE.md .ai/rules/sitio-publico.md .ai/rules/index.md config/features.php config/plantillas.php tests/Feature/Plantillas/ConfiguracionDePlantillasTest.php
```

(`.env.example` lo commitea César junto a su edición, o el orquestador con `--only -- .env.example` cuando él lo autorice.)

---

# F1 — Esquema, modelos, permisos y panel

### Task 2: Enums `SistemaDePlantilla`, `DisposicionDePlantilla` y `VistaDePlantilla`

**Nivel:** barato

**Files:**
- Create: `app/Enums/SistemaDePlantilla.php`
- Create: `app/Enums/DisposicionDePlantilla.php`
- Create: `app/Enums/VistaDePlantilla.php`
- Test: `tests/Unit/Plantillas/EnumsDePlantillaTest.php`

**Interfaces:**
- Consumes: nada.
- Produces: los tres enums del Mapa de nombres; `VistaDePlantilla::patronDeRuta(): string` (`editorial|boutique|directo|gestion|atencion|documentos`).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Enums\DisposicionDePlantilla;
use App\Enums\SistemaDePlantilla;
use App\Enums\VistaDePlantilla;

it('los sistemas son los seis del catálogo', function () {
    expect(array_map(fn (SistemaDePlantilla $s): string => $s->value, SistemaDePlantilla::cases()))
        ->toBe(['wordpress', 'woocommerce', 'odoo', 'chatwoot', 'whatsapp', 'invoiceninja']);
});

it('las disposiciones son las seis del catálogo', function () {
    expect(array_map(fn (DisposicionDePlantilla $d): string => $d->value, DisposicionDePlantilla::cases()))
        ->toBe(['service', 'booking', 'shop', 'course', 'menu', 'property']);
});

it('cada vista sabe si es estilo, qué sistema exige y cómo se llama en el pack', function () {
    expect(VistaDePlantilla::Editorial->esEstilo())->toBeTrue()
        ->and(VistaDePlantilla::Gestion->esEstilo())->toBeFalse()
        ->and(VistaDePlantilla::Gestion->sistemaRequerido())->toBe(SistemaDePlantilla::Odoo)
        ->and(VistaDePlantilla::Atencion->sistemaRequerido())->toBe(SistemaDePlantilla::Chatwoot)
        ->and(VistaDePlantilla::Documentos->sistemaRequerido())->toBe(SistemaDePlantilla::Invoiceninja)
        ->and(VistaDePlantilla::Boutique->sistemaRequerido())->toBeNull()
        ->and(VistaDePlantilla::Directo->archivoDelPack())->toBe('preview-directo.html')
        ->and(VistaDePlantilla::estilos())->toBe([VistaDePlantilla::Editorial, VistaDePlantilla::Boutique, VistaDePlantilla::Directo])
        ->and(VistaDePlantilla::patronDeRuta())->toBe('editorial|boutique|directo|gestion|atencion|documentos');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run: `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Unit/Plantillas/EnumsDePlantillaTest.php` (no necesita base: puede correrlo el implementador)
Expected: FAIL — `Class "App\Enums\SistemaDePlantilla" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Enums/SistemaDePlantilla.php`:

```php
<?php

declare(strict_types=1);

namespace App\Enums;

/** Sistemas que un nivel de plantilla habilita (catalog.json → plans[].systems). */
enum SistemaDePlantilla: string
{
    case Wordpress = 'wordpress';
    case Woocommerce = 'woocommerce';
    case Odoo = 'odoo';
    case Chatwoot = 'chatwoot';
    case Whatsapp = 'whatsapp';
    case Invoiceninja = 'invoiceninja';

    public function etiqueta(): string
    {
        return match ($this) {
            self::Wordpress => 'WordPress',
            self::Woocommerce => 'WooCommerce',
            self::Odoo => 'Odoo',
            self::Chatwoot => 'Chatwoot',
            self::Whatsapp => 'WhatsApp',
            self::Invoiceninja => 'Invoice Ninja',
        };
    }
}
```

`app/Enums/DisposicionDePlantilla.php`:

```php
<?php

declare(strict_types=1);

namespace App\Enums;

/** Disposición de la plantilla (catalog.json → packs[].layout). Informativa. */
enum DisposicionDePlantilla: string
{
    case Service = 'service';
    case Booking = 'booking';
    case Shop = 'shop';
    case Course = 'course';
    case Menu = 'menu';
    case Property = 'property';
}
```

`app/Enums/VistaDePlantilla.php`:

```php
<?php

declare(strict_types=1);

namespace App\Enums;

/**
 * Las seis vistas previas que puede traer un pack: tres estilos del sitio web y
 * tres maquetas de sistemas (Odoo, Chatwoot, Invoice Ninja). La ruta pública de
 * la vista solo acepta estos valores (lista blanca, spec §9.2).
 */
enum VistaDePlantilla: string
{
    case Editorial = 'editorial';
    case Boutique = 'boutique';
    case Directo = 'directo';
    case Gestion = 'gestion';
    case Atencion = 'atencion';
    case Documentos = 'documentos';

    /** @return list<self> */
    public static function estilos(): array
    {
        return [self::Editorial, self::Boutique, self::Directo];
    }

    public function esEstilo(): bool
    {
        return in_array($this, self::estilos(), true);
    }

    public function sistemaRequerido(): ?SistemaDePlantilla
    {
        return match ($this) {
            self::Gestion => SistemaDePlantilla::Odoo,
            self::Atencion => SistemaDePlantilla::Chatwoot,
            self::Documentos => SistemaDePlantilla::Invoiceninja,
            default => null,
        };
    }

    public function archivoDelPack(): string
    {
        return "preview-{$this->value}.html";
    }

    public static function patronDeRuta(): string
    {
        return implode('|', array_map(fn (self $vista): string => $vista->value, self::cases()));
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run: el comando del Step 2. Expected: PASS (3 casos).

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Enums/SistemaDePlantilla.php app/Enums/DisposicionDePlantilla.php app/Enums/VistaDePlantilla.php tests/Unit/Plantillas/EnumsDePlantillaTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: enums de sistemas, disposiciones y vistas, para que la ruta de la vista previa y los niveles validen contra listas cerradas" -- app/Enums/SistemaDePlantilla.php app/Enums/DisposicionDePlantilla.php app/Enums/VistaDePlantilla.php tests/Unit/Plantillas/EnumsDePlantillaTest.php
```

---

### Task 3: Migraciones de las siete tablas y SQL para revisar

**Nivel:** estándar · **Reglas:** `MigracionesNoSeAplicanSolasEnProduccionTest`, spec §6.2 y Decisiones derivadas 4–5

**Files:**
- Create: `database/migrations/2026_10_10_100000_create_site_template_catalog_tables.php`
- Create: `database/migrations/2026_10_10_110000_create_site_templates_table.php`
- Create: `database/migrations/2026_10_10_120000_create_site_template_versions_table.php`
- Create: `database/migrations/2026_10_10_130000_create_site_template_images_table.php`
- Create: `database/migrations/2026_10_10_140000_create_site_template_download_stats_table.php`
- Create (generado): `docs/migraciones/2026-10-10-plantillas.sql`
- Test: `tests/Feature/Plantillas/EsquemaDePlantillasTest.php`

**Interfaces:**
- Consumes: nada.
- Produces: tablas `site_template_categories`, `site_template_styles`, `site_template_plan_levels`, `site_templates`, `site_template_versions`, `site_template_images`, `site_template_download_stats` con las columnas de abajo (los modelos de la Tarea 4 dependen de estos nombres exactos).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;

/** Esquema de plantillas (spec §6.2 + decisiones derivadas 4 y 5 del plan). */
uses(RefreshDatabase::class);

/** @return list<string> nombres de índices únicos de la tabla, por columnas */
function indicesUnicosDe(string $tabla): array
{
    return collect(Schema::getIndexes($tabla))
        ->filter(fn (array $indice): bool => $indice['unique'] && ! $indice['primary'])
        ->map(fn (array $indice): string => implode(',', $indice['columns']))
        ->values()
        ->all();
}

it('crea las siete tablas con sus columnas', function (string $tabla, array $columnas) {
    expect(Schema::hasTable($tabla))->toBeTrue("falta {$tabla}")
        ->and(Schema::hasColumns($tabla, $columnas))->toBeTrue("{$tabla} no tiene todas sus columnas");
})->with([
    ['site_template_categories', ['id', 'code', 'name_es', 'name_en', 'sort']],
    ['site_template_styles', ['id', 'code', 'name_es', 'name_en', 'description_es', 'description_en', 'sort', 'is_active']],
    ['site_template_plan_levels', ['id', 'code', 'name_es', 'name_en', 'systems', 'includes_pos', 'sort']],
    ['site_templates', ['id', 'uuid', 'slug', 'site_template_category_id', 'minimum_plan_level_id', 'layout', 'design_family', 'status', 'featured', 'sort', 'current_version_id', 'published_at', 'published_by_user_id', 'copy_is_autogenerated', 'name_es', 'name_en', 'summary_es', 'summary_en', 'description_es', 'description_en', 'cta_es', 'cta_en', 'seo_title_es', 'seo_title_en', 'seo_description_es', 'seo_description_en', 'tags_es', 'tags_en', 'requirements_es', 'requirements_en']],
    ['site_template_versions', ['id', 'uuid', 'site_template_id', 'version', 'source_sha256', 'source_kind', 'status', 'rejection_reason', 'pack', 'views_available', 'omitted', 'photo_credits', 'download_path', 'download_sha256', 'download_size', 'licenses_reviewed_at', 'licenses_reviewed_by_user_id', 'accessibility_serious', 'accessibility_checked_at', 'imported_by_user_id']],
    ['site_template_images', ['id', 'site_template_id', 'site_template_style_id', 'role', 'path', 'variants', 'width', 'height', 'bytes', 'sha256', 'alt_es', 'alt_en', 'license', 'credit', 'credit_url', 'sort']],
    ['site_template_download_stats', ['id', 'site_template_version_id', 'day', 'downloads']],
]);

it('declara los índices únicos que sostienen la idempotencia y las URLs', function () {
    expect(indicesUnicosDe('site_templates'))->toContain('slug')->toContain('uuid')
        ->and(indicesUnicosDe('site_template_versions'))->toContain('uuid')->toContain('site_template_id,version')
        ->and(indicesUnicosDe('site_template_download_stats'))->toContain('site_template_version_id,day')
        ->and(indicesUnicosDe('site_template_categories'))->toContain('code')
        ->and(indicesUnicosDe('site_template_styles'))->toContain('code')
        ->and(indicesUnicosDe('site_template_plan_levels'))->toContain('code');
});

it('el contador de descargas no tiene ninguna columna que identifique personas', function () {
    $columnas = Schema::getColumnListing('site_template_download_stats');
    $sospechosas = array_filter($columnas, fn (string $c): bool => preg_match('/ip|agent|referer|referrer|user|email|session/i', $c) === 1);

    expect(array_values($sospechosas))->toBe([]);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_USERNAME=root DB_PASSWORD=<clave-desechable> php -d memory_limit=1G vendor/bin/pest tests/Feature/Plantillas/EsquemaDePlantillasTest.php`
Expected: FAIL — «falta site_template_categories».

- [ ] **Step 3: Implementación mínima**

`database/migrations/2026_10_10_100000_create_site_template_catalog_tables.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/** Catálogo auxiliar de plantillas: categorías, estilos y niveles (spec §6.2). */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('site_template_categories', function (Blueprint $table): void {
            $table->id();
            $table->string('code', 40)->unique();
            $table->string('name_es', 60);
            $table->string('name_en', 60)->nullable();
            $table->unsignedSmallInteger('sort')->default(0);
            $table->timestamps();
        });

        Schema::create('site_template_styles', function (Blueprint $table): void {
            $table->id();
            $table->string('code', 32)->unique();
            $table->string('name_es', 60);
            $table->string('name_en', 60)->nullable();
            $table->string('description_es', 200)->nullable();
            $table->string('description_en', 200)->nullable();
            $table->unsignedSmallInteger('sort')->default(0);
            $table->boolean('is_active')->default(true);
            $table->timestamps();
        });

        // No son los planes del registro (D7): solo nombre y sistemas habilitados.
        Schema::create('site_template_plan_levels', function (Blueprint $table): void {
            $table->id();
            $table->string('code', 32)->unique();
            $table->string('name_es', 60);
            $table->string('name_en', 60)->nullable();
            $table->json('systems');
            $table->boolean('includes_pos')->default(false);
            $table->unsignedSmallInteger('sort')->default(0);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('site_template_plan_levels');
        Schema::dropIfExists('site_template_styles');
        Schema::dropIfExists('site_template_categories');
    }
};
```

`database/migrations/2026_10_10_110000_create_site_templates_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Una fila por rubro (spec §6.2). `current_version_id` recibe su FK en la
 * migración de versiones (dependencia circular). Sin datos personales: solo el
 * id de la cuenta del personal que publicó.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('site_templates', function (Blueprint $table): void {
            $table->id();
            $table->uuid('uuid')->unique();
            $table->string('slug', 60)->unique();
            $table->foreignId('site_template_category_id')->constrained('site_template_categories')->restrictOnDelete();
            $table->foreignId('minimum_plan_level_id')->constrained('site_template_plan_levels')->restrictOnDelete();
            $table->string('layout', 16);
            $table->string('design_family', 32);
            $table->string('status', 16)->default('draft');
            $table->boolean('featured')->default(false);
            $table->unsignedSmallInteger('sort')->default(0);
            $table->unsignedBigInteger('current_version_id')->nullable();
            $table->dateTime('published_at')->nullable();
            $table->foreignId('published_by_user_id')->nullable()->constrained('users')->nullOnDelete();
            $table->boolean('copy_is_autogenerated')->default(false);
            $table->string('name_es', 80);
            $table->string('name_en', 80)->nullable();
            $table->string('summary_es', 200)->nullable();
            $table->string('summary_en', 200)->nullable();
            $table->text('description_es')->nullable();
            $table->text('description_en')->nullable();
            $table->string('cta_es', 60)->nullable();
            $table->string('cta_en', 60)->nullable();
            $table->string('seo_title_es', 70)->nullable();
            $table->string('seo_title_en', 70)->nullable();
            $table->string('seo_description_es', 170)->nullable();
            $table->string('seo_description_en', 170)->nullable();
            $table->json('tags_es')->nullable();
            $table->json('tags_en')->nullable();
            $table->json('requirements_es')->nullable();
            $table->json('requirements_en')->nullable();
            $table->timestamps();

            $table->index(['status', 'sort']);
            $table->index(['featured', 'status']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('site_templates');
    }
};
```

`database/migrations/2026_10_10_120000_create_site_template_versions_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Una fila por versión de pack subida (spec §6.2). Inmutable en `ready` salvo
 * descargable, licencias y accesibilidad (barrera en el modelo). Licencias y
 * accesibilidad van POR VERSIÓN (decisión derivada 4 del plan).
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('site_template_versions', function (Blueprint $table): void {
            $table->id();
            $table->uuid('uuid')->unique();
            $table->foreignId('site_template_id')->constrained('site_templates')->restrictOnDelete();
            $table->string('version', 20);
            $table->char('source_sha256', 64);
            $table->string('source_kind', 16);
            $table->string('status', 16);
            $table->string('rejection_reason', 300)->nullable();
            $table->json('pack')->nullable();
            $table->json('views_available')->nullable();
            $table->json('omitted')->nullable();
            $table->json('photo_credits')->nullable();
            $table->string('download_path')->nullable();
            $table->char('download_sha256', 64)->nullable();
            $table->unsignedInteger('download_size')->nullable();
            $table->dateTime('licenses_reviewed_at')->nullable();
            $table->foreignId('licenses_reviewed_by_user_id')->nullable()->constrained('users')->nullOnDelete();
            $table->unsignedSmallInteger('accessibility_serious')->nullable();
            $table->dateTime('accessibility_checked_at')->nullable();
            $table->foreignId('imported_by_user_id')->nullable()->constrained('users')->nullOnDelete();
            $table->timestamps();

            $table->unique(['site_template_id', 'version']);
            $table->index(['site_template_id', 'status']);
        });

        Schema::table('site_templates', function (Blueprint $table): void {
            $table->foreign('current_version_id')->references('id')->on('site_template_versions')->nullOnDelete();
        });
    }

    public function down(): void
    {
        Schema::table('site_templates', function (Blueprint $table): void {
            $table->dropForeign(['current_version_id']);
        });

        Schema::dropIfExists('site_template_versions');
    }
};
```

`database/migrations/2026_10_10_130000_create_site_template_images_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/** Imágenes públicas de la landing: portada y miniaturas por estilo (spec §6.2). */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('site_template_images', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('site_template_id')->constrained('site_templates')->cascadeOnDelete();
            $table->foreignId('site_template_style_id')->nullable()->constrained('site_template_styles')->nullOnDelete();
            $table->string('role', 16);
            $table->string('path');
            $table->json('variants')->nullable();
            $table->unsignedInteger('width');
            $table->unsignedInteger('height');
            $table->unsignedInteger('bytes');
            $table->char('sha256', 64);
            $table->string('alt_es', 150);
            $table->string('alt_en', 150)->nullable();
            $table->string('license', 16);
            $table->string('credit', 200)->nullable();
            $table->string('credit_url', 300)->nullable();
            $table->unsignedSmallInteger('sort')->default(0);
            $table->timestamps();

            $table->index(['site_template_id', 'role', 'sort']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('site_template_images');
    }
};
```

`database/migrations/2026_10_10_140000_create_site_template_download_stats_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Contador agregado de descargas (spec §6.2, §14): versión, día y cuántas. Sin
 * IP, agente, referer ni usuario: EsquemaDePlantillasTest lo fija.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('site_template_download_stats', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('site_template_version_id')->constrained('site_template_versions')->cascadeOnDelete();
            $table->date('day');
            $table->unsignedInteger('downloads')->default(0);

            $table->unique(['site_template_version_id', 'day']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('site_template_download_stats');
    }
};
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS (7 + 1 + 1 casos).

- [ ] **Step 5: Generar el SQL para que César lo revise (orquestador, fuera del sandbox)**

```bash
make -C /home/cesar/Dev/hefesto-portal migraciones-sql DESDE=2026_10_10 SALIDA=docs/migraciones/2026-10-10-plantillas.sql
```

Expected: `docs/migraciones/2026-10-10-plantillas.sql` con los `CREATE TABLE` de las siete tablas y el `ALTER TABLE site_templates ADD CONSTRAINT … current_version_id`. Nada se aplica a ninguna base de producción. Correr además `…vendor/bin/pest tests/Feature/MigracionesNoSeAplicanSolasEnProduccionTest.php` → PASS.

- [ ] **Step 6: Commit**

```bash
git -C /home/cesar/Dev/hefesto-portal add database/migrations/2026_10_10_100000_create_site_template_catalog_tables.php database/migrations/2026_10_10_110000_create_site_templates_table.php database/migrations/2026_10_10_120000_create_site_template_versions_table.php database/migrations/2026_10_10_130000_create_site_template_images_table.php database/migrations/2026_10_10_140000_create_site_template_download_stats_table.php docs/migraciones/2026-10-10-plantillas.sql tests/Feature/Plantillas/EsquemaDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: esquema de siete tablas y su SQL para revisar, con el contador de descargas sin columnas que identifiquen personas" -- database/migrations/2026_10_10_100000_create_site_template_catalog_tables.php database/migrations/2026_10_10_110000_create_site_templates_table.php database/migrations/2026_10_10_120000_create_site_template_versions_table.php database/migrations/2026_10_10_130000_create_site_template_images_table.php database/migrations/2026_10_10_140000_create_site_template_download_stats_table.php docs/migraciones/2026-10-10-plantillas.sql tests/Feature/Plantillas/EsquemaDePlantillasTest.php
```

---

### Task 4: Modelos y factories

**Nivel:** barato · **Reglas:** `.ai/rules/policies.md` (las barreras llegan en la Tarea 5)

**Files:**
- Create: `app/Models/SiteTemplateCategory.php`, `app/Models/SiteTemplateStyle.php`, `app/Models/SiteTemplatePlanLevel.php`
- Create: `app/Models/SiteTemplate.php`, `app/Models/SiteTemplateVersion.php`, `app/Models/SiteTemplateImage.php`, `app/Models/SiteTemplateDownloadStat.php`
- Create: `database/factories/SiteTemplateCategoryFactory.php`, `database/factories/SiteTemplateStyleFactory.php`, `database/factories/SiteTemplatePlanLevelFactory.php`, `database/factories/SiteTemplateFactory.php`, `database/factories/SiteTemplateVersionFactory.php`, `database/factories/SiteTemplateImageFactory.php`
- Test: `tests/Feature/Plantillas/ModelosDePlantillasTest.php`

**Interfaces:**
- Consumes: tablas de la Tarea 3; enums de la Tarea 2.
- Produces: modelos con relaciones `SiteTemplate::{category, minimumPlanLevel, versions, currentVersion, images, cover}`, `SiteTemplateVersion::template`, `SiteTemplateImage::{template, style}`; `SiteTemplate::tieneIngles()`, `fuePublicada()`, `texto()`, `parrafos()`, scope `publicadas`; `SiteTemplateVersion::carpeta()`, `tieneVista()`, `accesibilidadAprobada()`, `licenciasRevisadas()`; `SiteTemplateDownloadStat::registrar()`; factories con estados `SiteTemplateFactory::conIngles()`, `::conVersionLista()`, `::publicada()`, `SiteTemplateVersionFactory::procesando()`, `::revisada()`, `SiteTemplateStyleFactory::codigo(string)`, `SiteTemplatePlanLevelFactory::codigo(string, array $sistemas)`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Enums\VistaDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateDownloadStat;
use App\Models\SiteTemplateVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

it('las factories arman una plantilla publicada coherente', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create();

    expect($plantilla->status)->toBe(SiteTemplate::ESTADO_PUBLICADA)
        ->and($plantilla->fuePublicada())->toBeTrue()
        ->and($plantilla->currentVersion)->toBeInstanceOf(SiteTemplateVersion::class)
        ->and($plantilla->currentVersion->tieneVista(VistaDePlantilla::Editorial))->toBeTrue()
        ->and($plantilla->currentVersion->licenciasRevisadas())->toBeTrue()
        ->and($plantilla->currentVersion->accesibilidadAprobada())->toBeTrue()
        ->and($plantilla->cover?->alt_es)->not->toBe('')
        ->and($plantilla->category->templates()->count())->toBe(1)
        ->and($plantilla->currentVersion->carpeta())->toBe($plantilla->uuid.'/'.$plantilla->currentVersion->uuid)
        ->and(SiteTemplate::query()->publicadas()->count())->toBe(1);
});

it('el inglés existe solo con sus campos obligatorios completos', function () {
    expect(SiteTemplate::factory()->create()->tieneIngles())->toBeFalse()
        ->and(SiteTemplate::factory()->conIngles()->create()->tieneIngles())->toBeTrue();
});

it('la descripción se parte en párrafos por línea en blanco', function () {
    $plantilla = SiteTemplate::factory()->create(['description_es' => "Uno.\n\n\nDos\ncon salto.\n\n"]);

    expect($plantilla->parrafos('es'))->toBe(['Uno.', "Dos\ncon salto."]);
});

it('el contador suma por versión y día sin crear filas de más', function () {
    $version = SiteTemplateVersion::factory()->create();

    SiteTemplateDownloadStat::registrar($version);
    SiteTemplateDownloadStat::registrar($version);

    expect(DB::table('site_template_download_stats')->count())->toBe(1)
        ->and((int) DB::table('site_template_download_stats')->value('downloads'))->toBe(2);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ModelosDePlantillasTest.php` (prefijo completo de «Cómo se ejecuta» punto 1)
Expected: FAIL — `Class "App\Models\SiteTemplate" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Models/SiteTemplateCategory.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Database\Factories\SiteTemplateCategoryFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

/**
 * Categoría de plantillas (las 8 del catálogo). Ordena las secciones de /plantillas.
 *
 * @property int $id
 * @property string $code
 * @property string $name_es
 * @property string|null $name_en
 * @property int $sort
 */
class SiteTemplateCategory extends Model
{
    /** @use HasFactory<SiteTemplateCategoryFactory> */
    use HasFactory;

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['sort' => 'integer'];
    }

    /** @return HasMany<SiteTemplate, $this> */
    public function templates(): HasMany
    {
        return $this->hasMany(SiteTemplate::class, 'site_template_category_id');
    }

    public function nombre(string $idioma): string
    {
        return $idioma === 'en' && filled($this->name_en) ? (string) $this->name_en : $this->name_es;
    }
}
```

`app/Models/SiteTemplateStyle.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Database\Factories\SiteTemplateStyleFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

/**
 * Estilo visual (editorial, boutique, directo). El código es la lista blanca de la
 * ruta de vista previa junto con VistaDePlantilla.
 *
 * @property int $id
 * @property string $code
 * @property string $name_es
 * @property string|null $name_en
 * @property string|null $description_es
 * @property string|null $description_en
 * @property int $sort
 * @property bool $is_active
 */
class SiteTemplateStyle extends Model
{
    /** @use HasFactory<SiteTemplateStyleFactory> */
    use HasFactory;

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['sort' => 'integer', 'is_active' => 'boolean'];
    }

    /** @return HasMany<SiteTemplateImage, $this> */
    public function images(): HasMany
    {
        return $this->hasMany(SiteTemplateImage::class, 'site_template_style_id');
    }

    public function nombre(string $idioma): string
    {
        return $idioma === 'en' && filled($this->name_en) ? (string) $this->name_en : $this->name_es;
    }

    public function descripcion(string $idioma): ?string
    {
        return $idioma === 'en' && filled($this->description_en) ? $this->description_en : $this->description_es;
    }
}
```

`app/Models/SiteTemplatePlanLevel.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Enums\SistemaDePlantilla;
use Database\Factories\SiteTemplatePlanLevelFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

/**
 * Nivel de la biblioteca de plantillas (básico, intermedio, premium). NO es un
 * plan del registro (D7): se muestra solo su nombre y se enlaza a /precios.
 *
 * @property int $id
 * @property string $code
 * @property string $name_es
 * @property string|null $name_en
 * @property list<string> $systems
 * @property bool $includes_pos
 * @property int $sort
 */
class SiteTemplatePlanLevel extends Model
{
    /** @use HasFactory<SiteTemplatePlanLevelFactory> */
    use HasFactory;

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['systems' => 'array', 'includes_pos' => 'boolean', 'sort' => 'integer'];
    }

    /** @return HasMany<SiteTemplate, $this> */
    public function templates(): HasMany
    {
        return $this->hasMany(SiteTemplate::class, 'minimum_plan_level_id');
    }

    public function nombre(string $idioma): string
    {
        return $idioma === 'en' && filled($this->name_en) ? (string) $this->name_en : $this->name_es;
    }

    /** @return list<SistemaDePlantilla> */
    public function sistemas(): array
    {
        return array_values(array_filter(array_map(
            fn (mixed $valor): ?SistemaDePlantilla => is_string($valor) ? SistemaDePlantilla::tryFrom($valor) : null,
            $this->systems ?? [],
        )));
    }

    public function habilita(SistemaDePlantilla $sistema): bool
    {
        return in_array($sistema, $this->sistemas(), true);
    }
}
```

`app/Models/SiteTemplate.php` (las barreras de `booted()` se completan en la Tarea 5 y la publicación en la Tarea 7):

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Database\Factories\SiteTemplateFactory;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\HasOne;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;
use Spatie\Activitylog\LogOptions;
use Spatie\Activitylog\Traits\LogsActivity;

/**
 * Una plantilla web por rubro (spec §6). Fuente de verdad: la base; lo edita el
 * panel. Las reglas de negocio viven acá (policies.md), no en la policy.
 *
 * @property int $id
 * @property string $uuid
 * @property string $slug
 * @property int $site_template_category_id
 * @property int $minimum_plan_level_id
 * @property string $layout
 * @property string $design_family
 * @property string $status
 * @property bool $featured
 * @property int $sort
 * @property int|null $current_version_id
 * @property Carbon|null $published_at
 * @property int|null $published_by_user_id
 * @property bool $copy_is_autogenerated
 * @property string $name_es
 * @property string|null $name_en
 * @property string|null $summary_es
 * @property string|null $summary_en
 * @property string|null $description_es
 * @property string|null $description_en
 * @property string|null $cta_es
 * @property string|null $cta_en
 * @property string|null $seo_title_es
 * @property string|null $seo_title_en
 * @property string|null $seo_description_es
 * @property string|null $seo_description_en
 * @property list<string>|null $tags_es
 * @property list<string>|null $tags_en
 * @property list<string>|null $requirements_es
 * @property list<string>|null $requirements_en
 * @property-read SiteTemplateCategory $category
 * @property-read SiteTemplatePlanLevel $minimumPlanLevel
 * @property-read SiteTemplateVersion|null $currentVersion
 * @property-read SiteTemplateImage|null $cover
 */
class SiteTemplate extends Model
{
    /** @use HasFactory<SiteTemplateFactory> */
    use HasFactory;

    use LogsActivity;

    public const string ESTADO_BORRADOR = 'draft';

    public const string ESTADO_PUBLICADA = 'published';

    public const string SLUG_REGEX = '/^[a-z0-9]+(-[a-z0-9]+)*$/';

    /** Sin estos, no hay versión inglesa (spec §6.1). */
    public const array CAMPOS_EN_OBLIGATORIOS = ['name_en', 'summary_en', 'description_en'];

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return [
            'featured' => 'boolean',
            'sort' => 'integer',
            'published_at' => 'datetime',
            'copy_is_autogenerated' => 'boolean',
            'tags_es' => 'array',
            'tags_en' => 'array',
            'requirements_es' => 'array',
            'requirements_en' => 'array',
        ];
    }

    protected static function booted(): void
    {
        static::creating(function (self $plantilla): void {
            $plantilla->uuid = $plantilla->uuid ?: (string) Str::uuid();
        });
    }

    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()
            ->logOnly(['status', 'slug', 'current_version_id', 'featured', 'published_at'])
            ->logOnlyDirty()
            ->dontSubmitEmptyLogs();
    }

    /** @return BelongsTo<SiteTemplateCategory, $this> */
    public function category(): BelongsTo
    {
        return $this->belongsTo(SiteTemplateCategory::class, 'site_template_category_id');
    }

    /** @return BelongsTo<SiteTemplatePlanLevel, $this> */
    public function minimumPlanLevel(): BelongsTo
    {
        return $this->belongsTo(SiteTemplatePlanLevel::class, 'minimum_plan_level_id');
    }

    /** @return HasMany<SiteTemplateVersion, $this> */
    public function versions(): HasMany
    {
        return $this->hasMany(SiteTemplateVersion::class);
    }

    /** @return BelongsTo<SiteTemplateVersion, $this> */
    public function currentVersion(): BelongsTo
    {
        return $this->belongsTo(SiteTemplateVersion::class, 'current_version_id');
    }

    /** @return HasMany<SiteTemplateImage, $this> */
    public function images(): HasMany
    {
        return $this->hasMany(SiteTemplateImage::class)->orderBy('sort');
    }

    /** @return HasOne<SiteTemplateImage, $this> */
    public function cover(): HasOne
    {
        return $this->hasOne(SiteTemplateImage::class)->where('role', SiteTemplateImage::ROL_PORTADA)->orderBy('sort');
    }

    /**
     * @param  Builder<self>  $query
     * @return Builder<self>
     */
    public function scopePublicadas(Builder $query): Builder
    {
        return $query->where('status', self::ESTADO_PUBLICADA);
    }

    public function tieneIngles(): bool
    {
        foreach (self::CAMPOS_EN_OBLIGATORIOS as $campo) {
            if (blank($this->{$campo})) {
                return false;
            }
        }

        return true;
    }

    /** Si alguna vez se publicó (aunque hoy esté despublicada): fija el slug y prohíbe borrar. */
    public function fuePublicada(): bool
    {
        return $this->published_at !== null || $this->getOriginal('published_at') !== null;
    }

    /** El texto de un campo pareado en el idioma pedido (`name`, `summary`, `cta`…). */
    public function texto(string $campo, string $idioma): ?string
    {
        $valor = $this->getAttribute("{$campo}_{$idioma}");

        return is_string($valor) && trim($valor) !== '' ? $valor : null;
    }

    /** @return list<string> */
    public function lista(string $campo, string $idioma): array
    {
        $valor = $this->getAttribute("{$campo}_{$idioma}");

        return is_array($valor) ? array_values(array_filter($valor, 'is_string')) : [];
    }

    /**
     * La descripción en párrafos (texto plano, párrafos por línea en blanco):
     * nunca HTML (spec §6.2).
     *
     * @return list<string>
     */
    public function parrafos(string $idioma): array
    {
        $texto = str_replace("\r\n", "\n", (string) $this->texto('description', $idioma));

        return array_values(array_filter(
            array_map('trim', preg_split('/\n\s*\n/', $texto) ?: []),
            fn (string $parrafo): bool => $parrafo !== '',
        ));
    }
}
```

`app/Models/SiteTemplateVersion.php` (barreras en la Tarea 5):

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Enums\VistaDePlantilla;
use Database\Factories\SiteTemplateVersionFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;

/**
 * Una versión de pack (spec §6.2). Inmutable una vez `ready`, como LegalDocument:
 * un cambio es una versión nueva.
 *
 * @property int $id
 * @property string $uuid
 * @property int $site_template_id
 * @property string $version
 * @property string $source_sha256
 * @property string $source_kind
 * @property string $status
 * @property string|null $rejection_reason
 * @property array<string, mixed>|null $pack
 * @property list<string>|null $views_available
 * @property list<array{archivo: string, motivo: string}>|null $omitted
 * @property list<array{archivo: string, licencia: string, credito: string, url: string|null}>|null $photo_credits
 * @property string|null $download_path
 * @property string|null $download_sha256
 * @property int|null $download_size
 * @property Carbon|null $licenses_reviewed_at
 * @property int|null $licenses_reviewed_by_user_id
 * @property int|null $accessibility_serious
 * @property Carbon|null $accessibility_checked_at
 * @property int|null $imported_by_user_id
 * @property Carbon $created_at
 * @property-read SiteTemplate $template
 */
class SiteTemplateVersion extends Model
{
    /** @use HasFactory<SiteTemplateVersionFactory> */
    use HasFactory;

    public const string ESTADO_PROCESANDO = 'processing';

    public const string ESTADO_LISTA = 'ready';

    public const string ESTADO_RECHAZADA = 'rejected';

    public const string ORIGEN_IMPORTACION = 'catalog_import';

    public const string ORIGEN_SUBIDA = 'zip_upload';

    public const string DISCO = 'plantillas';

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return [
            'pack' => 'array',
            'views_available' => 'array',
            'omitted' => 'array',
            'photo_credits' => 'array',
            'download_size' => 'integer',
            'licenses_reviewed_at' => 'datetime',
            'accessibility_serious' => 'integer',
            'accessibility_checked_at' => 'datetime',
        ];
    }

    protected static function booted(): void
    {
        static::creating(function (self $version): void {
            $version->uuid = $version->uuid ?: (string) Str::uuid();
        });
    }

    /** @return BelongsTo<SiteTemplate, $this> */
    public function template(): BelongsTo
    {
        return $this->belongsTo(SiteTemplate::class, 'site_template_id');
    }

    /** Carpeta en el disco privado `plantillas`: uuids, nunca ids. */
    public function carpeta(): string
    {
        return $this->template->uuid.'/'.$this->uuid;
    }

    public function tieneVista(VistaDePlantilla $vista): bool
    {
        return in_array($vista->value, $this->views_available ?? [], true);
    }

    public function licenciasRevisadas(): bool
    {
        return $this->licenses_reviewed_at !== null;
    }

    public function accesibilidadAprobada(): bool
    {
        return $this->accessibility_checked_at !== null && $this->accessibility_serious === 0;
    }
}
```

`app/Models/SiteTemplateImage.php` (barreras en la Tarea 5):

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Database\Factories\SiteTemplateImageFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

/**
 * Imagen pública de la landing (portada, miniatura por estilo, galería), en el
 * disco `public` con nombre por contenido (spec §6.2).
 *
 * @property int $id
 * @property int $site_template_id
 * @property int|null $site_template_style_id
 * @property string $role
 * @property string $path
 * @property list<array{w: int, path: string}>|null $variants
 * @property int $width
 * @property int $height
 * @property int $bytes
 * @property string $sha256
 * @property string $alt_es
 * @property string|null $alt_en
 * @property string $license
 * @property string|null $credit
 * @property string|null $credit_url
 * @property int $sort
 * @property-read SiteTemplate $template
 * @property-read SiteTemplateStyle|null $style
 */
class SiteTemplateImage extends Model
{
    /** @use HasFactory<SiteTemplateImageFactory> */
    use HasFactory;

    public const string ROL_PORTADA = 'cover';

    public const string ROL_MINIATURA = 'thumbnail';

    public const string ROL_GALERIA = 'gallery';

    public const array ROLES = [self::ROL_PORTADA, self::ROL_MINIATURA, self::ROL_GALERIA];

    public const array LICENCIAS = ['propia', 'unsplash', 'ia', 'otra'];

    protected $guarded = ['id'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['variants' => 'array', 'width' => 'integer', 'height' => 'integer', 'bytes' => 'integer', 'sort' => 'integer'];
    }

    /** @return BelongsTo<SiteTemplate, $this> */
    public function template(): BelongsTo
    {
        return $this->belongsTo(SiteTemplate::class, 'site_template_id');
    }

    /** @return BelongsTo<SiteTemplateStyle, $this> */
    public function style(): BelongsTo
    {
        return $this->belongsTo(SiteTemplateStyle::class, 'site_template_style_id');
    }

    /** Dirección pública relativa (`/storage/plantillas/<sha>.webp`). */
    public function url(): string
    {
        return '/storage/'.ltrim($this->path, '/');
    }

    /** `srcset` con las variantes 480/960 y el original. */
    public function srcset(): string
    {
        $candidatos = array_map(
            fn (array $variante): string => '/storage/'.ltrim($variante['path'], '/').' '.$variante['w'].'w',
            $this->variants ?? [],
        );
        $candidatos[] = $this->url().' '.$this->width.'w';

        return implode(', ', $candidatos);
    }

    public function alt(string $idioma): string
    {
        return $idioma === 'en' && filled($this->alt_en) ? (string) $this->alt_en : $this->alt_es;
    }
}
```

`app/Models/SiteTemplateDownloadStat.php`:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\DB;

/**
 * Conteo agregado de descargas por versión y día (spec §6.2, §14). Nada que
 * identifique a quien descarga.
 *
 * @property int $id
 * @property int $site_template_version_id
 * @property string $day
 * @property int $downloads
 */
class SiteTemplateDownloadStat extends Model
{
    public $timestamps = false;

    protected $guarded = ['id'];

    public static function registrar(SiteTemplateVersion $version): void
    {
        DB::table('site_template_download_stats')->upsert(
            [['site_template_version_id' => $version->id, 'day' => now()->toDateString(), 'downloads' => 1]],
            ['site_template_version_id', 'day'],
            ['downloads' => DB::raw('downloads + 1')],
        );
    }
}
```

`database/factories/SiteTemplateCategoryFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\SiteTemplateCategory;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<SiteTemplateCategory> */
class SiteTemplateCategoryFactory extends Factory
{
    protected $model = SiteTemplateCategory::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'code' => fake()->unique()->lexify('categoria-????'),
            'name_es' => fake()->words(2, true),
            'sort' => 0,
        ];
    }
}
```

`database/factories/SiteTemplateStyleFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\SiteTemplateStyle;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<SiteTemplateStyle> */
class SiteTemplateStyleFactory extends Factory
{
    protected $model = SiteTemplateStyle::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'code' => fake()->unique()->lexify('estilo-????'),
            'name_es' => fake()->words(2, true),
            'sort' => 0,
            'is_active' => true,
        ];
    }

    public function codigo(string $codigo): self
    {
        return $this->state(['code' => $codigo, 'name_es' => ucfirst($codigo)]);
    }
}
```

`database/factories/SiteTemplatePlanLevelFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\SiteTemplatePlanLevel;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<SiteTemplatePlanLevel> */
class SiteTemplatePlanLevelFactory extends Factory
{
    protected $model = SiteTemplatePlanLevel::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'code' => fake()->unique()->lexify('nivel-????'),
            'name_es' => 'Básico',
            'systems' => ['wordpress', 'woocommerce', 'odoo'],
            'includes_pos' => false,
            'sort' => 0,
        ];
    }

    /** @param list<string> $sistemas */
    public function codigo(string $codigo, array $sistemas): self
    {
        return $this->state(['code' => $codigo, 'name_es' => ucfirst($codigo), 'systems' => $sistemas]);
    }
}
```

`database/factories/SiteTemplateVersionFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<SiteTemplateVersion> */
class SiteTemplateVersionFactory extends Factory
{
    protected $model = SiteTemplateVersion::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'site_template_id' => SiteTemplate::factory(),
            'version' => '1.0.0',
            'source_sha256' => str_repeat('a', 64),
            'source_kind' => SiteTemplateVersion::ORIGEN_SUBIDA,
            'status' => SiteTemplateVersion::ESTADO_LISTA,
            'pack' => [
                'brand' => ['name' => 'Marca de ejemplo', 'headline' => 'Titular', 'primary' => '#773922', 'secondary' => '#f2eee5'],
                'pages' => ['Inicio', 'Contacto'],
                'modules' => ['website'],
                'items' => [],
                'systems' => [],
            ],
            'views_available' => ['editorial', 'boutique', 'directo'],
            'omitted' => [],
            'photo_credits' => [],
        ];
    }

    public function procesando(): self
    {
        return $this->state(['status' => SiteTemplateVersion::ESTADO_PROCESANDO, 'views_available' => []]);
    }

    /** Licencias revisadas y accesibilidad sin violaciones graves. */
    public function revisada(): self
    {
        return $this->state([
            'licenses_reviewed_at' => now(),
            'accessibility_serious' => 0,
            'accessibility_checked_at' => now(),
        ]);
    }
}
```

`database/factories/SiteTemplateImageFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateImage;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<SiteTemplateImage> */
class SiteTemplateImageFactory extends Factory
{
    protected $model = SiteTemplateImage::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        $sha = hash('sha256', fake()->unique()->uuid());

        return [
            'site_template_id' => SiteTemplate::factory(),
            'role' => SiteTemplateImage::ROL_PORTADA,
            'path' => "plantillas/{$sha}.webp",
            'variants' => [['w' => 480, 'path' => "plantillas/{$sha}-480.webp"], ['w' => 960, 'path' => "plantillas/{$sha}-960.webp"]],
            'width' => 1440,
            'height' => 900,
            'bytes' => 90_000,
            'sha256' => $sha,
            'alt_es' => 'Vista de la plantilla de ejemplo',
            'license' => 'propia',
            'sort' => 0,
        ];
    }
}
```

`database/factories/SiteTemplateFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Models\SiteTemplateImage;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateVersion;
use Illuminate\Database\Eloquent\Factories\Factory;

/** @extends Factory<SiteTemplate> */
class SiteTemplateFactory extends Factory
{
    protected $model = SiteTemplate::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'slug' => fake()->unique()->lexify('rubro-????'),
            'site_template_category_id' => SiteTemplateCategory::factory(),
            'minimum_plan_level_id' => SiteTemplatePlanLevel::factory(),
            'layout' => 'service',
            'design_family' => 'espresso',
            'status' => SiteTemplate::ESTADO_BORRADOR,
            'featured' => false,
            'sort' => 0,
            'name_es' => 'Cafetería',
            'summary_es' => 'Plantilla para una cafetería de barrio.',
            'description_es' => "Una carta clara.\n\nPedidos para retirar.",
            'cta_es' => 'Explorar la carta',
            'tags_es' => ['Pedido', 'Retiro'],
            'requirements_es' => [],
        ];
    }

    public function conIngles(): self
    {
        return $this->state([
            'name_en' => 'Coffee shop',
            'summary_en' => 'A template for a neighbourhood coffee shop.',
            'description_en' => "A clear menu.\n\nOrders for pickup.",
            'cta_en' => 'Explore the menu',
            'tags_en' => ['Order', 'Pickup'],
        ]);
    }

    /** Con una versión lista (sin revisar) como vigente. */
    public function conVersionLista(): self
    {
        return $this->afterCreating(function (SiteTemplate $plantilla): void {
            $version = SiteTemplateVersion::factory()->for($plantilla, 'template')->create();
            $plantilla->forceFill(['current_version_id' => $version->id])->saveQuietly();
        });
    }

    /** Lista para publicar (versión revisada y portada) pero todavía en borrador. */
    public function publicable(): self
    {
        return $this->afterCreating(function (SiteTemplate $plantilla): void {
            $version = SiteTemplateVersion::factory()->revisada()->for($plantilla, 'template')->create();
            SiteTemplateImage::factory()->for($plantilla, 'template')->create();
            $plantilla->forceFill(['current_version_id' => $version->id])->saveQuietly();
        });
    }

    public function publicada(): self
    {
        return $this->publicable()->afterCreating(function (SiteTemplate $plantilla): void {
            $plantilla->forceFill([
                'status' => SiteTemplate::ESTADO_PUBLICADA,
                'published_at' => now()->subMinute(),
            ])->saveQuietly();
        });
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS (4 casos).

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Models/SiteTemplate*.php database/factories/SiteTemplate*Factory.php tests/Feature/Plantillas/ModelosDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: modelos y factories con relaciones, inglés condicionado y contador agregado, base de todo lo que sigue" -- app/Models/SiteTemplate.php app/Models/SiteTemplateCategory.php app/Models/SiteTemplateStyle.php app/Models/SiteTemplatePlanLevel.php app/Models/SiteTemplateVersion.php app/Models/SiteTemplateImage.php app/Models/SiteTemplateDownloadStat.php database/factories/SiteTemplateCategoryFactory.php database/factories/SiteTemplateStyleFactory.php database/factories/SiteTemplatePlanLevelFactory.php database/factories/SiteTemplateFactory.php database/factories/SiteTemplateVersionFactory.php database/factories/SiteTemplateImageFactory.php tests/Feature/Plantillas/ModelosDePlantillasTest.php
```

---

### Task 5: Barreras de negocio en los modelos

**Nivel:** estándar · **Reglas:** `.ai/rules/policies.md` (barrera en el modelo, probar el efecto), spec §6.3 y §8.4

**Files:**
- Modify: `app/Models/SiteTemplate.php` (`booted()`)
- Modify: `app/Models/SiteTemplateVersion.php` (`booted()`, `sinPrecios()`, const `CAMPOS_MUTABLES_EN_LISTA`)
- Modify: `app/Models/SiteTemplateImage.php` (`booted()`)
- Modify: `app/Models/SiteTemplateCategory.php`, `app/Models/SiteTemplateStyle.php`, `app/Models/SiteTemplatePlanLevel.php` (`booted()`)
- Test: `tests/Feature/Plantillas/BarrerasDeLosModelosTest.php`

**Interfaces:**
- Consumes: modelos de la Tarea 4.
- Produces: `SiteTemplateVersion::sinPrecios(array $pack): array` (estático, lo usa `EsquemaDePack` en la Tarea 12); excepciones `InvalidArgumentException` / `LogicException` con mensajes en español; `deleting` que devuelve `false`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Models\SiteTemplateImage;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateStyle;
use App\Models\SiteTemplateVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * Las reglas valen vengan del botón, de un comando o de tinker (spec §8.4): se
 * prueban por EFECTO sobre el modelo, sin pasar por ninguna policy.
 */
uses(RefreshDatabase::class);

it('el slug de una plantilla que alguna vez se publicó no cambia', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria']);

    expect(fn () => $plantilla->update(['slug' => 'cafe']))->toThrow(LogicException::class);
    expect($plantilla->fresh()->slug)->toBe('cafeteria');

    $plantilla->forceFill(['status' => SiteTemplate::ESTADO_BORRADOR])->save();
    expect(fn () => $plantilla->fresh()->update(['slug' => 'cafe']))->toThrow(LogicException::class);
});

it('el slug de un borrador nunca publicado sí cambia, pero solo con el formato válido', function () {
    $plantilla = SiteTemplate::factory()->create(['slug' => 'cafeteria']);

    $plantilla->update(['slug' => 'cafe-de-barrio']);
    expect($plantilla->fresh()->slug)->toBe('cafe-de-barrio');

    expect(fn () => $plantilla->update(['slug' => 'Café Bonito']))->toThrow(InvalidArgumentException::class);
});

it('una plantilla publicada (o que lo fue) no se borra', function () {
    $publicada = SiteTemplate::factory()->publicada()->create();
    $publicada->delete();

    expect(SiteTemplate::query()->whereKey($publicada->id)->exists())->toBeTrue();
});

it('un borrador nunca publicado sí se borra', function () {
    $borrador = SiteTemplate::factory()->create();
    $borrador->delete();

    expect(SiteTemplate::query()->whereKey($borrador->id)->exists())->toBeFalse();
});

it('limita etiquetas y requisitos y rechaza disposiciones desconocidas', function () {
    expect(fn () => SiteTemplate::factory()->create(['tags_es' => array_fill(0, 9, 'x')]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => SiteTemplate::factory()->create(['tags_es' => [str_repeat('x', 31)]]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => SiteTemplate::factory()->create(['requirements_es' => array_fill(0, 7, 'x')]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => SiteTemplate::factory()->create(['layout' => 'landing']))->toThrow(InvalidArgumentException::class);
});

it('editar los textos en español apaga la marca de autogenerado', function () {
    $plantilla = SiteTemplate::factory()->create(['copy_is_autogenerated' => true]);

    $plantilla->update(['summary_es' => 'Texto escrito por César.']);

    expect($plantilla->fresh()->copy_is_autogenerated)->toBeFalse();
});

it('una versión lista no se reescribe, salvo descargable, licencias y accesibilidad', function () {
    $version = SiteTemplateVersion::factory()->create();

    expect(fn () => $version->update(['views_available' => ['editorial']]))->toThrow(LogicException::class);

    $version->update(['download_path' => 'x/descargable.zip', 'accessibility_serious' => 0, 'accessibility_checked_at' => now(), 'licenses_reviewed_at' => now()]);
    expect($version->fresh()->download_path)->toBe('x/descargable.zip');
});

it('una versión en proceso sí cambia de estado', function () {
    $version = SiteTemplateVersion::factory()->procesando()->create();

    $version->update(['status' => SiteTemplateVersion::ESTADO_LISTA, 'views_available' => ['editorial']]);

    expect($version->fresh()->status)->toBe(SiteTemplateVersion::ESTADO_LISTA);
});

it('los ítems del pack nunca guardan precio ni quedan publicados, y el movimiento GSAP se descarta', function () {
    $version = SiteTemplateVersion::factory()->create(['pack' => [
        'items' => [['id' => 'a', 'name' => 'Café', 'price' => 2500, 'published' => true]],
        'systems' => ['woocommerce' => ['sample_products' => [['id' => 'a', 'price' => 10, 'published' => true]]]],
        'design' => ['family' => 'espresso', 'motion' => 'gsap'],
    ]]);

    $pack = $version->fresh()->pack;

    expect($pack['items'][0]['price'])->toBeNull()
        ->and($pack['items'][0]['published'])->toBeFalse()
        ->and($pack['systems']['woocommerce']['sample_products'][0]['price'])->toBeNull()
        ->and($pack['design'])->not->toHaveKey('motion');
});

it('la versión vigente no se borra', function () {
    $plantilla = SiteTemplate::factory()->conVersionLista()->create();
    $vigente = $plantilla->fresh()->currentVersion;

    $vigente->delete();

    expect(SiteTemplateVersion::query()->whereKey($vigente->id)->exists())->toBeTrue();
});

it('una imagen exige texto alternativo, licencia conocida y crédito solo https', function () {
    expect(fn () => SiteTemplateImage::factory()->create(['alt_es' => ' ']))->toThrow(InvalidArgumentException::class)
        ->and(fn () => SiteTemplateImage::factory()->create(['license' => 'cc0']))->toThrow(InvalidArgumentException::class)
        ->and(fn () => SiteTemplateImage::factory()->create(['credit_url' => 'javascript:alert(1)']))->toThrow(InvalidArgumentException::class)
        ->and(fn () => SiteTemplateImage::factory()->create(['credit_url' => 'http://unsplash.com/x']))->toThrow(InvalidArgumentException::class);

    expect(SiteTemplateImage::factory()->create(['credit_url' => 'https://unsplash.com/photos/abc'])->credit_url)->toBe('https://unsplash.com/photos/abc');
});

it('categorías, estilos y niveles en uso no se borran; los libres sí', function () {
    $plantilla = SiteTemplate::factory()->create();
    $estilo = SiteTemplateStyle::factory()->create();
    SiteTemplateImage::factory()->for($plantilla, 'template')->create(['role' => SiteTemplateImage::ROL_MINIATURA, 'site_template_style_id' => $estilo->id]);

    $plantilla->category->delete();
    $plantilla->minimumPlanLevel->delete();
    $estilo->delete();

    expect(SiteTemplateCategory::query()->whereKey($plantilla->site_template_category_id)->exists())->toBeTrue()
        ->and(SiteTemplatePlanLevel::query()->whereKey($plantilla->minimum_plan_level_id)->exists())->toBeTrue()
        ->and(SiteTemplateStyle::query()->whereKey($estilo->id)->exists())->toBeTrue();

    $libre = SiteTemplateCategory::factory()->create();
    $libre->delete();
    expect(SiteTemplateCategory::query()->whereKey($libre->id)->exists())->toBeFalse();
});

it('un nivel solo habilita sistemas conocidos y los códigos van en minúsculas', function () {
    expect(fn () => SiteTemplatePlanLevel::factory()->create(['systems' => ['wordpress', 'shopify']]))->toThrow(InvalidArgumentException::class)
        ->and(fn () => SiteTemplateCategory::factory()->create(['code' => 'Servicios Profesionales']))->toThrow(InvalidArgumentException::class);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/BarrerasDeLosModelosTest.php`
Expected: FAIL — la primera barrera no lanza `LogicException` (el slug cambia).

- [ ] **Step 3: Implementación mínima**

En `app/Models/SiteTemplate.php`, agregar `use App\Enums\DisposicionDePlantilla;`, `use InvalidArgumentException;`, `use LogicException;` y reemplazar `booted()` por:

```php
    /** Topes de las listas por campo: [máximo de elementos, largo máximo]. */
    private const array LISTAS = [
        'tags_es' => [8, 30],
        'tags_en' => [8, 30],
        'requirements_es' => [6, 200],
        'requirements_en' => [6, 200],
    ];

    protected static function booted(): void
    {
        static::creating(function (self $plantilla): void {
            $plantilla->uuid = $plantilla->uuid ?: (string) Str::uuid();
        });

        static::saving(function (self $plantilla): void {
            $slug = (string) $plantilla->slug;

            if (preg_match(self::SLUG_REGEX, $slug) !== 1 || strlen($slug) > 60) {
                throw new InvalidArgumentException('Slug inválido: minúsculas, números y guiones, hasta 60 caracteres.');
            }

            if ($plantilla->exists && $plantilla->isDirty('slug') && $plantilla->getOriginal('published_at') !== null) {
                throw new LogicException('El slug de una plantilla que ya se publicó no cambia: su URL está indexada.');
            }

            if (! in_array($plantilla->status, [self::ESTADO_BORRADOR, self::ESTADO_PUBLICADA], true)) {
                throw new InvalidArgumentException('Estado de plantilla desconocido.');
            }

            if (DisposicionDePlantilla::tryFrom((string) $plantilla->layout) === null) {
                throw new InvalidArgumentException('Disposición de plantilla desconocida.');
            }

            foreach (self::LISTAS as $campo => [$maximo, $largo]) {
                $lista = array_values(array_filter(
                    array_map(fn (mixed $valor): string => is_string($valor) ? trim($valor) : '', (array) ($plantilla->getAttribute($campo) ?? [])),
                    fn (string $valor): bool => $valor !== '',
                ));

                if (count($lista) > $maximo) {
                    throw new InvalidArgumentException("«{$campo}» admite hasta {$maximo} elementos.");
                }

                foreach ($lista as $valor) {
                    if (mb_strlen($valor) > $largo) {
                        throw new InvalidArgumentException("Cada elemento de «{$campo}» tiene hasta {$largo} caracteres.");
                    }
                }

                $plantilla->setAttribute($campo, $lista);
            }

            // Un texto escrito a mano reemplaza al autogenerado de la importación.
            if ($plantilla->exists && ! $plantilla->isDirty('copy_is_autogenerated')
                && $plantilla->isDirty(['name_es', 'summary_es', 'description_es'])) {
                $plantilla->copy_is_autogenerated = false;
            }
        });

        // Una plantilla publicada se despublica, no se borra (spec §6.3).
        static::deleting(fn (self $plantilla): bool => ! $plantilla->fuePublicada());
    }
```

En `app/Models/SiteTemplateVersion.php`, agregar `use InvalidArgumentException;`, `use LogicException;` y:

```php
    /** Lo único que cambia en una versión `ready` (spec §6.2 + decisión derivada 4). */
    public const array CAMPOS_MUTABLES_EN_LISTA = [
        'download_path', 'download_sha256', 'download_size',
        'licenses_reviewed_at', 'licenses_reviewed_by_user_id',
        'accessibility_serious', 'accessibility_checked_at',
        'updated_at',
    ];

    protected static function booted(): void
    {
        static::creating(function (self $version): void {
            $version->uuid = $version->uuid ?: (string) Str::uuid();

            if (preg_match('/^\d{1,5}\.\d{1,5}\.\d{1,5}$/', (string) $version->version) !== 1) {
                throw new InvalidArgumentException('La versión del pack se escribe como 1.0.0.');
            }
        });

        static::saving(function (self $version): void {
            if (! in_array($version->status, [self::ESTADO_PROCESANDO, self::ESTADO_LISTA, self::ESTADO_RECHAZADA], true)) {
                throw new InvalidArgumentException('Estado de versión desconocido.');
            }

            if (! in_array($version->source_kind, [self::ORIGEN_IMPORTACION, self::ORIGEN_SUBIDA], true)) {
                throw new InvalidArgumentException('Origen de versión desconocido.');
            }

            $version->pack = self::sinPrecios((array) ($version->pack ?? []));
        });

        static::updating(function (self $version): void {
            if ($version->getOriginal('status') !== self::ESTADO_LISTA) {
                return;
            }

            if (array_diff(array_keys($version->getDirty()), self::CAMPOS_MUTABLES_EN_LISTA) !== []) {
                throw new LogicException('Una versión lista no se reescribe: sube una versión nueva del pack.');
            }
        });

        // La vigente no se borra: dejaría la plantilla sin vista.
        static::deleting(fn (self $version): bool => $version->template()->value('current_version_id') !== $version->id);
    }

    /**
     * Ningún ítem con precio ni publicado, y sin el `motion` de GSAP (spec §6.4).
     *
     * @param  array<string, mixed>  $pack
     * @return array<string, mixed>
     */
    public static function sinPrecios(array $pack): array
    {
        $limpiar = function (mixed $lista): array {
            $salida = [];

            foreach ((array) $lista as $item) {
                if (is_array($item)) {
                    $item['price'] = null;
                    $item['published'] = false;
                    $salida[] = $item;
                }
            }

            return $salida;
        };

        if (array_key_exists('items', $pack)) {
            $pack['items'] = $limpiar($pack['items']);
        }

        if (isset($pack['systems']['woocommerce']) && is_array($pack['systems']['woocommerce'])
            && array_key_exists('sample_products', $pack['systems']['woocommerce'])) {
            $pack['systems']['woocommerce']['sample_products'] = $limpiar($pack['systems']['woocommerce']['sample_products']);
        }

        if (isset($pack['design']) && is_array($pack['design'])) {
            unset($pack['design']['motion']);
        }

        return $pack;
    }
```

En `app/Models/SiteTemplateImage.php`, agregar `use InvalidArgumentException;` y:

```php
    protected static function booted(): void
    {
        static::saving(function (self $imagen): void {
            if (! in_array($imagen->role, self::ROLES, true)) {
                throw new InvalidArgumentException('Rol de imagen desconocido.');
            }

            if (! in_array($imagen->license, self::LICENCIAS, true)) {
                throw new InvalidArgumentException('Licencia de imagen desconocida.');
            }

            if (trim((string) $imagen->alt_es) === '') {
                throw new InvalidArgumentException('La imagen necesita texto alternativo en español.');
            }

            $url = $imagen->credit_url;

            if ($url !== null && $url !== '' && (! str_starts_with($url, 'https://') || filter_var($url, FILTER_VALIDATE_URL) === false)) {
                throw new InvalidArgumentException('El enlace del crédito tiene que ser https://.');
            }
        });
    }
```

En `app/Models/SiteTemplateCategory.php` (agregar `use InvalidArgumentException;`):

```php
    protected static function booted(): void
    {
        static::saving(function (self $categoria): void {
            if (preg_match('/^[a-z0-9]+(-[a-z0-9]+)*$/', (string) $categoria->code) !== 1) {
                throw new InvalidArgumentException('El código de la categoría va en minúsculas y guiones.');
            }
        });

        static::deleting(fn (self $categoria): bool => ! $categoria->templates()->exists());
    }
```

En `app/Models/SiteTemplateStyle.php` (agregar `use InvalidArgumentException;`):

```php
    protected static function booted(): void
    {
        static::saving(function (self $estilo): void {
            if (preg_match('/^[a-z0-9]+(-[a-z0-9]+)*$/', (string) $estilo->code) !== 1) {
                throw new InvalidArgumentException('El código del estilo va en minúsculas y guiones.');
            }
        });

        static::deleting(fn (self $estilo): bool => ! $estilo->images()->exists());
    }
```

En `app/Models/SiteTemplatePlanLevel.php` (agregar `use InvalidArgumentException;`):

```php
    protected static function booted(): void
    {
        static::saving(function (self $nivel): void {
            if (preg_match('/^[a-z0-9]+(-[a-z0-9]+)*$/', (string) $nivel->code) !== 1) {
                throw new InvalidArgumentException('El código del nivel va en minúsculas y guiones.');
            }

            foreach ((array) ($nivel->systems ?? []) as $sistema) {
                if (! is_string($sistema) || SistemaDePlantilla::tryFrom($sistema) === null) {
                    throw new InvalidArgumentException('Sistema desconocido en el nivel: '.(is_string($sistema) ? $sistema : '?').'.');
                }
            }
        });

        static::deleting(fn (self $nivel): bool => ! $nivel->templates()->exists());
    }
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2 y `…vendor/bin/pest tests/Feature/Plantillas/ModelosDePlantillasTest.php`. Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add tests/Feature/Plantillas/BarrerasDeLosModelosTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: barreras en los modelos (slug inmutable tras publicar, publicada no se borra, versión lista inmutable, ítems sin precio), porque el Gate::before de super_admin se salta cualquier regla escrita en la policy" -- app/Models/SiteTemplate.php app/Models/SiteTemplateVersion.php app/Models/SiteTemplateImage.php app/Models/SiteTemplateCategory.php app/Models/SiteTemplateStyle.php app/Models/SiteTemplatePlanLevel.php tests/Feature/Plantillas/BarrerasDeLosModelosTest.php
```

---

### Task 6: Policies, permisos de Shield y dueño de cada permiso

**Nivel:** estándar · **Reglas:** `CLAUDE.md` (permisos del panel), `.ai/rules/policies.md`, `.ai/rules/octane.md` (Shield es `scoped`), spec §8.3 y D5

**Files:**
- Create: `app/Policies/SiteTemplatePolicy.php`, `app/Policies/SiteTemplateVersionPolicy.php`, `app/Policies/SiteTemplateImagePolicy.php`, `app/Policies/SiteTemplateStylePolicy.php`, `app/Policies/SiteTemplatePlanLevelPolicy.php`, `app/Policies/SiteTemplateCategoryPolicy.php`
- Modify: `config/filament-shield.php` (`resources.manage`)
- Modify: `database/seeders/RolesSeeder.php`
- Test: `tests/Feature/Plantillas/PermisosDePlantillasTest.php`

**Interfaces:**
- Consumes: modelos (Tarea 4). El recurso `SiteTemplateResource` se crea en la Tarea 9; acá se referencia por FQCN como string en la config para no depender de la clase: `'App\\Filament\\Resources\\SiteTemplateResource'`.
- Produces: `SiteTemplatePolicy::{viewAny,view,create,update,delete,reorder,publish,uploadVersion}`; permisos del Mapa de nombres; `RolesSeeder::PERMISOS_DE_RECURSOS_DEL_ADMINISTRADOR`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateStyle;
use App\Models\SiteTemplateVersion;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

/**
 * D5: subir zips, publicar, usar versión y borrar son solo de super_admin; el
 * administrador edita textos, imágenes y orden, y solo ve estilos, niveles y
 * categorías. Las policies delegan en permisos Shield: sin policy, Filament
 * permitiría TODO (CLAUDE.md).
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    $permisos = [
        'view_any_site_template', 'view_site_template', 'create_site_template', 'update_site_template',
        'delete_site_template', 'reorder_site_template', 'publish_site_template', 'upload_version_site_template',
        'view_any_site_template_style', 'view_site_template_style', 'create_site_template_style',
        'view_any_site_template_plan_level', 'view_site_template_plan_level',
        'view_any_site_template_category', 'view_site_template_category',
    ];

    foreach ($permisos as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $this->seed(RolesSeeder::class);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
});

it('el administrador recibe lo suyo y nada de importar, publicar ni borrar', function () {
    $admin = Role::findByName('administrator', 'web');

    foreach (RolesSeeder::PERMISOS_DE_RECURSOS_DEL_ADMINISTRADOR as $permiso) {
        expect($admin->hasPermissionTo($permiso))->toBeTrue("al administrador le falta {$permiso}");
    }

    foreach (['publish_site_template', 'upload_version_site_template', 'delete_site_template', 'create_site_template_style'] as $permiso) {
        expect($admin->hasPermissionTo($permiso))->toBeFalse("el administrador no debería tener {$permiso} (D5)");
    }
});

it('las policies niegan sin permiso y conceden con él', function () {
    $nadie = User::factory()->create();
    $plantilla = SiteTemplate::factory()->conVersionLista()->create();
    $version = $plantilla->fresh()->currentVersion;

    expect($nadie->can('viewAny', SiteTemplate::class))->toBeFalse()
        ->and($nadie->can('publish', $plantilla))->toBeFalse()
        ->and($nadie->can('create', SiteTemplateVersion::class))->toBeFalse()
        ->and($nadie->can('viewAny', SiteTemplateStyle::class))->toBeFalse();

    $admin = User::factory()->create();
    $admin->assignRole('administrator');

    expect($admin->can('viewAny', SiteTemplate::class))->toBeTrue()
        ->and($admin->can('update', $plantilla))->toBeTrue()
        ->and($admin->can('reorder', SiteTemplate::class))->toBeTrue()
        ->and($admin->can('publish', $plantilla))->toBeFalse()
        ->and($admin->can('uploadVersion', $plantilla))->toBeFalse()
        ->and($admin->can('create', SiteTemplateVersion::class))->toBeFalse()
        ->and($admin->can('update', $version))->toBeFalse()
        ->and($admin->can('viewAny', SiteTemplateStyle::class))->toBeTrue()
        ->and($admin->can('create', SiteTemplateStyle::class))->toBeFalse();
});

it('Shield genera publish y upload_version para el recurso de plantillas', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));

    $permisos = collect(app(BezhanSalleh\FilamentShield\FilamentShield::class)->getResources())
        ->flatMap(fn (array $recurso): array => array_keys($recurso['permissions'] ?? []))
        ->all();

    expect($permisos)->toContain('publish_site_template')
        ->and($permisos)->toContain('upload_version_site_template')
        ->and($permisos)->toContain('reorder_site_template');
})->skip(fn (): bool => ! class_exists('App\\Filament\\Resources\\SiteTemplateResource'), 'el recurso nace en la Tarea 9; este caso se activa solo entonces');
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PermisosDePlantillasTest.php`
Expected: FAIL — `Undefined constant Database\Seeders\RolesSeeder::PERMISOS_DE_RECURSOS_DEL_ADMINISTRADOR`.

- [ ] **Step 3: Implementación mínima**

`app/Policies/SiteTemplatePolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\SiteTemplate;
use Illuminate\Foundation\Auth\User as AuthUser;

/**
 * Policy de plantillas: cada acción delega en su permiso Shield. Las reglas de
 * negocio (no borrar publicada, slug inmutable) viven en el modelo
 * (policies.md). `publish` y `uploadVersion` son métodos propios declarados en
 * `config/filament-shield.php` → `resources.manage`: tras cualquier
 * `shield:generate`, revisar el diff de esta clase (los borra).
 */
class SiteTemplatePolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_site_template');
    }

    public function view(AuthUser $authUser, SiteTemplate $plantilla): bool
    {
        return $authUser->can('view_site_template');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('create_site_template');
    }

    public function update(AuthUser $authUser, SiteTemplate $plantilla): bool
    {
        return $authUser->can('update_site_template');
    }

    public function delete(AuthUser $authUser, SiteTemplate $plantilla): bool
    {
        return $authUser->can('delete_site_template');
    }

    public function reorder(AuthUser $authUser): bool
    {
        return $authUser->can('reorder_site_template');
    }

    /** Publicar, despublicar, usar versión y marcar licencias (D5: solo super_admin). */
    public function publish(AuthUser $authUser, SiteTemplate $plantilla): bool
    {
        return $authUser->can('publish_site_template');
    }

    /** Subir o importar un zip: es código que termina en el dominio principal (D5). */
    public function uploadVersion(AuthUser $authUser, SiteTemplate $plantilla): bool
    {
        return $authUser->can('upload_version_site_template');
    }
}
```

`app/Policies/SiteTemplateVersionPolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\SiteTemplateVersion;
use Illuminate\Foundation\Auth\User as AuthUser;

/**
 * Las versiones se gestionan desde la ficha de la plantilla (gestor de
 * relación): reutilizan los permisos del recurso de plantillas. Crear = subir
 * zip; actualizar = usar como vigente o marcar licencias. No se borran desde el
 * panel (no hay método `delete`: sin él, la acción no existe).
 */
class SiteTemplateVersionPolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_site_template');
    }

    public function view(AuthUser $authUser, SiteTemplateVersion $version): bool
    {
        return $authUser->can('view_site_template');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('upload_version_site_template');
    }

    public function update(AuthUser $authUser, SiteTemplateVersion $version): bool
    {
        return $authUser->can('publish_site_template');
    }
}
```

`app/Policies/SiteTemplateImagePolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\SiteTemplateImage;
use Illuminate\Foundation\Auth\User as AuthUser;

/** Imágenes de la landing: las edita quien edita la plantilla. */
class SiteTemplateImagePolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_site_template');
    }

    public function view(AuthUser $authUser, SiteTemplateImage $imagen): bool
    {
        return $authUser->can('view_site_template');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('update_site_template');
    }

    public function update(AuthUser $authUser, SiteTemplateImage $imagen): bool
    {
        return $authUser->can('update_site_template');
    }

    public function delete(AuthUser $authUser, SiteTemplateImage $imagen): bool
    {
        return $authUser->can('update_site_template');
    }
}
```

`app/Policies/SiteTemplateStylePolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\SiteTemplateStyle;
use Illuminate\Foundation\Auth\User as AuthUser;

/** Estilos de plantilla: el administrador solo ve (D5). */
class SiteTemplateStylePolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_site_template_style');
    }

    public function view(AuthUser $authUser, SiteTemplateStyle $estilo): bool
    {
        return $authUser->can('view_site_template_style');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('create_site_template_style');
    }

    public function update(AuthUser $authUser, SiteTemplateStyle $estilo): bool
    {
        return $authUser->can('update_site_template_style');
    }

    public function delete(AuthUser $authUser, SiteTemplateStyle $estilo): bool
    {
        return $authUser->can('delete_site_template_style');
    }
}
```

`app/Policies/SiteTemplatePlanLevelPolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\SiteTemplatePlanLevel;
use Illuminate\Foundation\Auth\User as AuthUser;

/** Niveles de plantilla: el administrador solo ve (D5). */
class SiteTemplatePlanLevelPolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_site_template_plan_level');
    }

    public function view(AuthUser $authUser, SiteTemplatePlanLevel $nivel): bool
    {
        return $authUser->can('view_site_template_plan_level');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('create_site_template_plan_level');
    }

    public function update(AuthUser $authUser, SiteTemplatePlanLevel $nivel): bool
    {
        return $authUser->can('update_site_template_plan_level');
    }

    public function delete(AuthUser $authUser, SiteTemplatePlanLevel $nivel): bool
    {
        return $authUser->can('delete_site_template_plan_level');
    }
}
```

`app/Policies/SiteTemplateCategoryPolicy.php`:

```php
<?php

declare(strict_types=1);

namespace App\Policies;

use App\Models\SiteTemplateCategory;
use Illuminate\Foundation\Auth\User as AuthUser;

/** Categorías de plantilla: el administrador solo ve (D5). */
class SiteTemplateCategoryPolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_site_template_category');
    }

    public function view(AuthUser $authUser, SiteTemplateCategory $categoria): bool
    {
        return $authUser->can('view_site_template_category');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('create_site_template_category');
    }

    public function update(AuthUser $authUser, SiteTemplateCategory $categoria): bool
    {
        return $authUser->can('update_site_template_category');
    }

    public function delete(AuthUser $authUser, SiteTemplateCategory $categoria): bool
    {
        return $authUser->can('delete_site_template_category');
    }
}
```

En `config/filament-shield.php`, dentro de `'resources' => ['manage' => [ … ]]`, después de la entrada de `RoleResource::class`:

```php
            // Plantillas (spec 2026-10-10 §8.3): `publish` y `uploadVersion` son
            // métodos propios; con `policies.merge => true` se SUMAN a los de
            // siempre. `shield:generate` los borra de la policy: revisar el diff
            // de app/Policies/ (policies.md) y que PermisosDePlantillasTest siga verde.
            'App\\Filament\\Resources\\SiteTemplateResource' => [
                'viewAny', 'view', 'create', 'update', 'delete', 'reorder', 'publish', 'uploadVersion',
            ],
```

En `database/seeders/RolesSeeder.php`, después de `SOLO_SUPER_ADMIN`:

```php
    /**
     * Permisos de RECURSOS que recibe `administrator` (plantillas, spec 2026-10-10
     * §8.3 y D5). Importar, subir zips, publicar, usar versión y borrar quedan
     * para super_admin (Gate::before): un pack es código que termina en el
     * dominio principal. Solo se asignan los que ya existen en la BD.
     */
    public const PERMISOS_DE_RECURSOS_DEL_ADMINISTRADOR = [
        'view_any_site_template',
        'view_site_template',
        'create_site_template',
        'update_site_template',
        'reorder_site_template',
        'view_any_site_template_style',
        'view_site_template_style',
        'view_any_site_template_plan_level',
        'view_site_template_plan_level',
        'view_any_site_template_category',
        'view_site_template_category',
    ];
```

y reemplazar la línea `$admin->syncPermissions(['access_panel_admin', ...$this->permisosDeAdministrador()]);` por:

```php
        $admin->syncPermissions([
            'access_panel_admin',
            ...$this->permisosDeAdministrador(),
            ...Permission::whereIn('name', self::PERMISOS_DE_RECURSOS_DEL_ADMINISTRADOR)->where('guard_name', 'web')->pluck('name')->all(),
        ]);
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PermisosDePlantillasTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/GateBeforeUnicoTest.php tests/Feature/PoliciesDelPanelTest.php`
Expected: PASS (el tercer caso de PermisosDePlantillasTest queda `skipped` hasta la Tarea 9).

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Policies/SiteTemplate*Policy.php tests/Feature/Plantillas/PermisosDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: policies con permisos Shield y reparto D5, porque sin policy Filament permite todo y subir o publicar un pack es código que llega al dominio principal" -- app/Policies/SiteTemplatePolicy.php app/Policies/SiteTemplateVersionPolicy.php app/Policies/SiteTemplateImagePolicy.php app/Policies/SiteTemplateStylePolicy.php app/Policies/SiteTemplatePlanLevelPolicy.php app/Policies/SiteTemplateCategoryPolicy.php config/filament-shield.php database/seeders/RolesSeeder.php tests/Feature/Plantillas/PermisosDePlantillasTest.php
```

---

### Task 7: Publicación en el modelo (requisitos, publicar, despublicar, usar versión, licencias, accesibilidad)

**Nivel:** estándar · **Reglas:** `.ai/rules/policies.md`, spec §6.3, §8.2, D9

**Files:**
- Create: `app/Support/Plantillas/PublicacionRechazada.php`
- Modify: `app/Models/SiteTemplate.php` (métodos `requisitosPendientes`, `publicar`, `despublicar`, `usarVersion`)
- Modify: `app/Models/SiteTemplateVersion.php` (métodos `marcarLicenciasRevisadas`, `registrarAccesibilidad`)
- Test: `tests/Feature/Plantillas/PublicacionDePlantillasTest.php`

**Interfaces:**
- Consumes: policies (Tarea 6), barreras (Tarea 5), `VistaDePlantilla` (Tarea 2).
- Produces: `SiteTemplate::requisitosPendientes(): list<string>`, `publicar(User $quien): void` (lanza `AuthorizationException` o `PublicacionRechazada`), `despublicar(User $quien): void`, `usarVersion(SiteTemplateVersion $version, User $quien): void`; `SiteTemplateVersion::marcarLicenciasRevisadas(User $quien): void`, `registrarAccesibilidad(int $graves): void`; `PublicacionRechazada::$pendientes`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Models\User;
use App\Support\Plantillas\PublicacionRechazada;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

/** Requisitos para publicar comprobados en el modelo (spec §8.2, D9). */
uses(RefreshDatabase::class);

beforeEach(function () {
    Role::findOrCreate('super_admin', 'web');
    $this->cesar = User::factory()->create();
    $this->cesar->assignRole('super_admin');
});

it('publica una plantilla completa y deja quién y cuándo', function () {
    $plantilla = SiteTemplate::factory()->publicable()->create();

    $plantilla->fresh()->publicar($this->cesar);

    $plantilla->refresh();
    expect($plantilla->status)->toBe(SiteTemplate::ESTADO_PUBLICADA)
        ->and($plantilla->published_by_user_id)->toBe($this->cesar->id)
        ->and($plantilla->published_at)->not->toBeNull();
});

it('rechaza publicar y dice en texto cada requisito que falta', function (array $cambios, string $pendiente) {
    $plantilla = SiteTemplate::factory()->publicable()->create();
    $version = $plantilla->fresh()->currentVersion;

    if (isset($cambios['plantilla'])) {
        $plantilla->forceFill($cambios['plantilla'])->saveQuietly();
    }
    if (isset($cambios['version'])) {
        SiteTemplateVersion::query()->whereKey($version->id)->update($cambios['version']);
    }
    if (isset($cambios['sin_portada'])) {
        $plantilla->images()->delete();
    }

    try {
        $plantilla->fresh()->publicar($this->cesar);
        $this->fail('publicar() debía lanzar PublicacionRechazada');
    } catch (PublicacionRechazada $rechazo) {
        expect(implode(' ', $rechazo->pendientes))->toContain($pendiente);
    }

    expect($plantilla->fresh()->status)->toBe(SiteTemplate::ESTADO_BORRADOR);
})->with([
    'sin resumen' => [['plantilla' => ['summary_es' => null]], 'resumen'],
    'textos autogenerados' => [['plantilla' => ['copy_is_autogenerated' => true]], 'autogenerados'],
    'sin vista editorial' => [['version' => ['views_available' => json_encode(['boutique'])]], 'editorial'],
    'licencias sin revisar' => [['version' => ['licenses_reviewed_at' => null]], 'licencias'],
    'accesibilidad sin registrar' => [['version' => ['accessibility_checked_at' => null, 'accessibility_serious' => null]], 'accesibilidad'],
    'violaciones graves (D9)' => [['version' => ['accessibility_serious' => 2]], '2 violación'],
    'sin portada' => [['sin_portada' => true], 'portada'],
    'sin versión vigente' => [['plantilla' => ['current_version_id' => null]], 'versión lista'],
]);

it('quien no tiene publish no publica aunque llame al método directo', function () {
    $plantilla = SiteTemplate::factory()->publicable()->create();
    $admin = User::factory()->create();
    $admin->givePermissionTo(Permission::findOrCreate('update_site_template', 'web'));

    expect(fn () => $plantilla->fresh()->publicar($admin))->toThrow(AuthorizationException::class);
    expect($plantilla->fresh()->status)->toBe(SiteTemplate::ESTADO_BORRADOR);
});

it('despublicar la deja en borrador y conserva la marca de que fue publicada', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create();

    $plantilla->despublicar($this->cesar);

    expect($plantilla->fresh()->status)->toBe(SiteTemplate::ESTADO_BORRADOR)
        ->and($plantilla->fresh()->fuePublicada())->toBeTrue();
});

it('usar otra versión exige que sea de la plantilla, esté lista y, si está publicada, revisada', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create();
    $sinRevisar = SiteTemplateVersion::factory()->for($plantilla, 'template')->create(['version' => '1.1.0']);
    $ajena = SiteTemplateVersion::factory()->create(['version' => '2.0.0']);

    expect(fn () => $plantilla->usarVersion($ajena, $this->cesar))->toThrow(DomainException::class)
        ->and(fn () => $plantilla->usarVersion($sinRevisar, $this->cesar))->toThrow(PublicacionRechazada::class);

    $revisada = SiteTemplateVersion::factory()->revisada()->for($plantilla, 'template')->create(['version' => '1.2.0']);
    $plantilla->usarVersion($revisada, $this->cesar);

    expect($plantilla->fresh()->current_version_id)->toBe($revisada->id);
});

it('marcar licencias y registrar accesibilidad cambian solo esas columnas de una versión lista', function () {
    $version = SiteTemplateVersion::factory()->create();

    $version->marcarLicenciasRevisadas($this->cesar);
    $version->registrarAccesibilidad(0);

    $version->refresh();
    expect($version->licenciasRevisadas())->toBeTrue()
        ->and($version->licenses_reviewed_by_user_id)->toBe($this->cesar->id)
        ->and($version->accesibilidadAprobada())->toBeTrue();
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PublicacionDePlantillasTest.php`
Expected: FAIL — `Class "App\Support\Plantillas\PublicacionRechazada" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Support/Plantillas/PublicacionRechazada.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Plantillas;

use DomainException;

/** Publicar no se puede: la lista dice, en texto, qué falta (spec §8.2). */
final class PublicacionRechazada extends DomainException
{
    /** @param list<string> $pendientes */
    public function __construct(public readonly array $pendientes)
    {
        parent::__construct('No se puede publicar: '.implode(' ', $pendientes));
    }
}
```

En `app/Models/SiteTemplate.php`, agregar `use App\Enums\VistaDePlantilla;`, `use App\Support\Plantillas\PublicacionRechazada;`, `use DomainException;`, `use Illuminate\Support\Facades\DB;`, `use Illuminate\Support\Facades\Gate;` y los métodos:

```php
    /**
     * Lo que falta para publicar, en texto (spec §8.2 + D9). Vacío = publicable.
     *
     * @return list<string>
     */
    public function requisitosPendientes(): array
    {
        $pendientes = [];

        foreach (['name_es' => 'Falta el nombre en español.', 'summary_es' => 'Falta el resumen en español.', 'description_es' => 'Falta la descripción en español.'] as $campo => $mensaje) {
            if (blank($this->getAttribute($campo))) {
                $pendientes[] = $mensaje;
            }
        }

        if ($this->copy_is_autogenerated) {
            $pendientes[] = 'Los textos en español son los autogenerados de la importación: reescríbelos antes de publicar.';
        }

        $version = $this->currentVersion;

        if ($version === null || $version->status !== SiteTemplateVersion::ESTADO_LISTA) {
            $pendientes[] = 'No hay una versión lista como vigente.';
        } else {
            if (! $version->tieneVista(VistaDePlantilla::Editorial)) {
                $pendientes[] = 'La versión vigente no tiene la vista «editorial».';
            }

            if (! $version->licenciasRevisadas()) {
                $pendientes[] = 'Falta marcar la revisión de licencias de la versión vigente.';
            }

            if ($version->accessibility_checked_at === null) {
                $pendientes[] = 'Falta registrar la revisión de accesibilidad (axe) de la versión vigente.';
            } elseif ($version->accessibility_serious !== 0) {
                $pendientes[] = "La versión vigente tiene {$version->accessibility_serious} violación(es) grave(s) de accesibilidad.";
            }
        }

        $portada = $this->cover;

        if ($portada === null || blank($portada->alt_es)) {
            $pendientes[] = 'Falta la portada con texto alternativo en español.';
        }

        return $pendientes;
    }

    /** @throws PublicacionRechazada */
    public function publicar(User $quien): void
    {
        Gate::forUser($quien)->authorize('publish', $this);

        $pendientes = $this->requisitosPendientes();

        if ($pendientes !== []) {
            throw new PublicacionRechazada($pendientes);
        }

        $this->forceFill([
            'status' => self::ESTADO_PUBLICADA,
            'published_at' => now(),
            'published_by_user_id' => $quien->getKey(),
        ])->save();
    }

    /** Vuelve a borrador: la URL pasa a 404, nada se borra (spec §6.3). */
    public function despublicar(User $quien): void
    {
        Gate::forUser($quien)->authorize('publish', $this);

        $this->forceFill(['status' => self::ESTADO_BORRADOR])->save();
    }

    /** @throws PublicacionRechazada */
    public function usarVersion(SiteTemplateVersion $version, User $quien): void
    {
        Gate::forUser($quien)->authorize('publish', $this);

        if ($version->site_template_id !== $this->id || $version->status !== SiteTemplateVersion::ESTADO_LISTA) {
            throw new DomainException('Solo una versión lista de esta plantilla puede ser la vigente.');
        }

        if ($this->status === self::ESTADO_PUBLICADA
            && (! $version->tieneVista(VistaDePlantilla::Editorial) || ! $version->licenciasRevisadas() || ! $version->accesibilidadAprobada())) {
            throw new PublicacionRechazada(['La versión elegida no cumple los requisitos de publicación: vista editorial, licencias revisadas y accesibilidad sin violaciones graves.']);
        }

        DB::transaction(fn () => $this->forceFill(['current_version_id' => $version->id])->save());
    }
```

En `app/Models/SiteTemplateVersion.php`, agregar `use Illuminate\Support\Facades\Gate;` y:

```php
    /** «Revisé los avisos de terceros de esta versión» (decisión derivada 4). Solo quien publica. */
    public function marcarLicenciasRevisadas(User $quien): void
    {
        Gate::forUser($quien)->authorize('publish', $this->template);

        $this->forceFill([
            'licenses_reviewed_at' => now(),
            'licenses_reviewed_by_user_id' => $quien->getKey(),
        ])->save();
    }

    /** Resultado de axe sobre las vistas (D9): cuántas violaciones graves o críticas. */
    public function registrarAccesibilidad(int $graves): void
    {
        $this->forceFill([
            'accessibility_serious' => max(0, $graves),
            'accessibility_checked_at' => now(),
        ])->save();
    }
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS (1 + 8 + 4 casos).

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Support/Plantillas/PublicacionRechazada.php tests/Feature/Plantillas/PublicacionDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: publicar comprueba en el modelo textos, versión, licencias, accesibilidad y portada, y autoriza al actor, para que ni un botón oculto ni tinker publiquen algo incompleto" -- app/Support/Plantillas/PublicacionRechazada.php app/Models/SiteTemplate.php app/Models/SiteTemplateVersion.php tests/Feature/Plantillas/PublicacionDePlantillasTest.php
```

---

### Task 8: Recursos simples de estilos, niveles y categorías

**Nivel:** estándar · **Reglas:** `CLAUDE.md` (permisos del panel), `.ai/rules/frontend-y-assets.md` (recurso «simple» para que el modal sea modal), skill `blade-livewire-design`

**Files:**
- Create: `app/Filament/Resources/SiteTemplateStyleResource.php`, `app/Filament/Resources/SiteTemplateStyleResource/Pages/ManageSiteTemplateStyles.php`
- Create: `app/Filament/Resources/SiteTemplatePlanLevelResource.php`, `app/Filament/Resources/SiteTemplatePlanLevelResource/Pages/ManageSiteTemplatePlanLevels.php`
- Create: `app/Filament/Resources/SiteTemplateCategoryResource.php`, `app/Filament/Resources/SiteTemplateCategoryResource/Pages/ManageSiteTemplateCategories.php`
- Test: `tests/Feature/Plantillas/RecursosAuxiliaresDelPanelTest.php`

**Interfaces:**
- Consumes: modelos (Tarea 4), policies (Tarea 6).
- Produces: tres recursos en el grupo de navegación «Sitio», cada uno solo con página `index` (`Manage…`).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Filament\Resources\SiteTemplateCategoryResource;
use App\Filament\Resources\SiteTemplateCategoryResource\Pages\ManageSiteTemplateCategories;
use App\Filament\Resources\SiteTemplatePlanLevelResource;
use App\Filament\Resources\SiteTemplatePlanLevelResource\Pages\ManageSiteTemplatePlanLevels;
use App\Filament\Resources\SiteTemplateStyleResource;
use App\Filament\Resources\SiteTemplateStyleResource\Pages\ManageSiteTemplateStyles;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;

/**
 * Candado de permisos (CLAUDE.md): sin permiso NO se ve —ni en el menú— y da
 * 403; con «ver» se ve pero no se crea (D5: el administrador solo ve).
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Permission::findOrCreate('access_panel_admin', 'web');
});

dataset('recursos auxiliares', [
    'estilos' => [SiteTemplateStyleResource::class, ManageSiteTemplateStyles::class, 'site_template_style', 'Estilos de plantilla'],
    'niveles' => [SiteTemplatePlanLevelResource::class, ManageSiteTemplatePlanLevels::class, 'site_template_plan_level', 'Niveles de plantilla'],
    'categorías' => [SiteTemplateCategoryResource::class, ManageSiteTemplateCategories::class, 'site_template_category', 'Categorías de plantilla'],
]);

it('sin permiso no aparece en el menú y responde 403', function (string $recurso, string $pagina, string $sufijo, string $etiqueta) {
    $sinPermiso = User::factory()->create();
    $sinPermiso->givePermissionTo('access_panel_admin');
    $this->actingAs($sinPermiso);

    expect($recurso::canAccess())->toBeFalse()
        ->and($recurso::shouldRegisterNavigation())->toBeFalse();

    $this->get($recurso::getUrl())->assertForbidden();
    $this->get('/admin')->assertDontSee($etiqueta);
})->with('recursos auxiliares');

it('con permiso de ver aparece en el menú, abre y no ofrece crear', function (string $recurso, string $pagina, string $sufijo, string $etiqueta) {
    $administrador = User::factory()->create();
    $administrador->givePermissionTo(['access_panel_admin', Permission::findOrCreate("view_any_{$sufijo}", 'web'), Permission::findOrCreate("view_{$sufijo}", 'web')]);
    $this->actingAs($administrador);

    expect($recurso::shouldRegisterNavigation())->toBeTrue();
    $this->get($recurso::getUrl())->assertOk();
    $this->get('/admin')->assertSee($etiqueta);

    Livewire::actingAs($administrador)->test($pagina)->assertActionHidden('create');
})->with('recursos auxiliares');
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/RecursosAuxiliaresDelPanelTest.php`
Expected: FAIL — `Class "App\Filament\Resources\SiteTemplateStyleResource" not found`.

- [ ] **Step 3: Implementación mínima**

Antes de escribir: `search-docs` con `['manage records simple resource', 'create action modal']` (Filament 5) para confirmar `ManageRecords` y `CreateAction`.

`app/Filament/Resources/SiteTemplateStyleResource.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources;

use App\Filament\Resources\SiteTemplateStyleResource\Pages\ManageSiteTemplateStyles;
use App\Models\SiteTemplateStyle;
use Filament\Actions\DeleteAction;
use Filament\Actions\EditAction;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Components\Toggle;
use Filament\Resources\Resource;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\IconColumn;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

/**
 * Estilos de plantilla (editorial, boutique, directo). Recurso «simple»: solo
 * index con edición en modal (frontend-y-assets.md). Un estilo con miniaturas
 * no se borra (barrera en el modelo).
 */
class SiteTemplateStyleResource extends Resource
{
    protected static ?string $model = SiteTemplateStyle::class;

    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-swatch';

    protected static string|\UnitEnum|null $navigationGroup = 'Sitio';

    protected static ?string $navigationLabel = 'Estilos de plantilla';

    protected static ?string $modelLabel = 'estilo';

    protected static ?string $pluralModelLabel = 'Estilos de plantilla';

    protected static ?int $navigationSort = 20;

    public static function form(Schema $schema): Schema
    {
        return $schema->components([
            TextInput::make('code')->label('Código')->required()->maxLength(32)->regex('/^[a-z0-9]+(-[a-z0-9]+)*$/')->unique(ignoreRecord: true),
            TextInput::make('name_es')->label('Nombre (español)')->required()->maxLength(60),
            TextInput::make('name_en')->label('Nombre (inglés)')->maxLength(60),
            TextInput::make('description_es')->label('Descripción (español)')->maxLength(200),
            TextInput::make('description_en')->label('Descripción (inglés)')->maxLength(200),
            TextInput::make('sort')->label('Orden')->numeric()->minValue(0)->default(0),
            Toggle::make('is_active')->label('Activo')->default(true),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->defaultSort('sort')
            ->columns([
                TextColumn::make('code')->label('Código'),
                TextColumn::make('name_es')->label('Nombre'),
                IconColumn::make('is_active')->label('Activo')->boolean(),
                TextColumn::make('sort')->label('Orden'),
            ])
            ->recordActions([EditAction::make(), DeleteAction::make()]);
    }

    public static function getPages(): array
    {
        return ['index' => ManageSiteTemplateStyles::route('/')];
    }
}
```

`app/Filament/Resources/SiteTemplateStyleResource/Pages/ManageSiteTemplateStyles.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateStyleResource\Pages;

use App\Filament\Resources\SiteTemplateStyleResource;
use Filament\Actions\CreateAction;
use Filament\Resources\Pages\ManageRecords;

class ManageSiteTemplateStyles extends ManageRecords
{
    protected static string $resource = SiteTemplateStyleResource::class;

    protected function getHeaderActions(): array
    {
        return [CreateAction::make()];
    }
}
```

`app/Filament/Resources/SiteTemplatePlanLevelResource.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources;

use App\Enums\SistemaDePlantilla;
use App\Filament\Resources\SiteTemplatePlanLevelResource\Pages\ManageSiteTemplatePlanLevels;
use App\Models\SiteTemplatePlanLevel;
use Filament\Actions\DeleteAction;
use Filament\Actions\EditAction;
use Filament\Forms\Components\CheckboxList;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Components\Toggle;
use Filament\Resources\Resource;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\IconColumn;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

/**
 * Niveles de la biblioteca (básico, intermedio, premium). NO son planes del
 * registro (D7): sin precio. Un nivel en uso no se borra (barrera en el modelo).
 */
class SiteTemplatePlanLevelResource extends Resource
{
    protected static ?string $model = SiteTemplatePlanLevel::class;

    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-queue-list';

    protected static string|\UnitEnum|null $navigationGroup = 'Sitio';

    protected static ?string $navigationLabel = 'Niveles de plantilla';

    protected static ?string $modelLabel = 'nivel';

    protected static ?string $pluralModelLabel = 'Niveles de plantilla';

    protected static ?int $navigationSort = 21;

    public static function form(Schema $schema): Schema
    {
        $sistemas = [];
        foreach (SistemaDePlantilla::cases() as $sistema) {
            $sistemas[$sistema->value] = $sistema->etiqueta();
        }

        return $schema->components([
            TextInput::make('code')->label('Código')->required()->maxLength(32)->regex('/^[a-z0-9]+(-[a-z0-9]+)*$/')->unique(ignoreRecord: true),
            TextInput::make('name_es')->label('Nombre (español)')->required()->maxLength(60),
            TextInput::make('name_en')->label('Nombre (inglés)')->maxLength(60),
            CheckboxList::make('systems')->label('Sistemas que habilita')->options($sistemas)->required(),
            Toggle::make('includes_pos')->label('Incluye punto de venta'),
            TextInput::make('sort')->label('Orden')->numeric()->minValue(0)->default(0),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->defaultSort('sort')
            ->columns([
                TextColumn::make('code')->label('Código'),
                TextColumn::make('name_es')->label('Nombre'),
                TextColumn::make('systems')->label('Sistemas')->badge()
                    ->formatStateUsing(fn (string $state): string => SistemaDePlantilla::tryFrom($state)?->etiqueta() ?? $state),
                IconColumn::make('includes_pos')->label('Punto de venta')->boolean(),
            ])
            ->recordActions([EditAction::make(), DeleteAction::make()]);
    }

    public static function getPages(): array
    {
        return ['index' => ManageSiteTemplatePlanLevels::route('/')];
    }
}
```

`app/Filament/Resources/SiteTemplatePlanLevelResource/Pages/ManageSiteTemplatePlanLevels.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplatePlanLevelResource\Pages;

use App\Filament\Resources\SiteTemplatePlanLevelResource;
use Filament\Actions\CreateAction;
use Filament\Resources\Pages\ManageRecords;

class ManageSiteTemplatePlanLevels extends ManageRecords
{
    protected static string $resource = SiteTemplatePlanLevelResource::class;

    protected function getHeaderActions(): array
    {
        return [CreateAction::make()];
    }
}
```

`app/Filament/Resources/SiteTemplateCategoryResource.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources;

use App\Filament\Resources\SiteTemplateCategoryResource\Pages\ManageSiteTemplateCategories;
use App\Models\SiteTemplateCategory;
use Filament\Actions\DeleteAction;
use Filament\Actions\EditAction;
use Filament\Forms\Components\TextInput;
use Filament\Resources\Resource;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

/** Categorías de plantilla: ordenan las secciones de /plantillas. */
class SiteTemplateCategoryResource extends Resource
{
    protected static ?string $model = SiteTemplateCategory::class;

    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-tag';

    protected static string|\UnitEnum|null $navigationGroup = 'Sitio';

    protected static ?string $navigationLabel = 'Categorías de plantilla';

    protected static ?string $modelLabel = 'categoría';

    protected static ?string $pluralModelLabel = 'Categorías de plantilla';

    protected static ?int $navigationSort = 22;

    public static function form(Schema $schema): Schema
    {
        return $schema->components([
            TextInput::make('code')->label('Código')->required()->maxLength(40)->regex('/^[a-z0-9]+(-[a-z0-9]+)*$/')->unique(ignoreRecord: true),
            TextInput::make('name_es')->label('Nombre (español)')->required()->maxLength(60),
            TextInput::make('name_en')->label('Nombre (inglés)')->maxLength(60),
            TextInput::make('sort')->label('Orden')->numeric()->minValue(0)->default(0),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->defaultSort('sort')
            ->columns([
                TextColumn::make('code')->label('Código'),
                TextColumn::make('name_es')->label('Nombre'),
                TextColumn::make('templates_count')->label('Plantillas')->counts('templates'),
                TextColumn::make('sort')->label('Orden'),
            ])
            ->recordActions([EditAction::make(), DeleteAction::make()]);
    }

    public static function getPages(): array
    {
        return ['index' => ManageSiteTemplateCategories::route('/')];
    }
}
```

`app/Filament/Resources/SiteTemplateCategoryResource/Pages/ManageSiteTemplateCategories.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateCategoryResource\Pages;

use App\Filament\Resources\SiteTemplateCategoryResource;
use Filament\Actions\CreateAction;
use Filament\Resources\Pages\ManageRecords;

class ManageSiteTemplateCategories extends ManageRecords
{
    protected static string $resource = SiteTemplateCategoryResource::class;

    protected function getHeaderActions(): array
    {
        return [CreateAction::make()];
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/RecursosAuxiliaresDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Filament/Resources/SiteTemplateStyleResource.php app/Filament/Resources/SiteTemplateStyleResource app/Filament/Resources/SiteTemplatePlanLevelResource.php app/Filament/Resources/SiteTemplatePlanLevelResource app/Filament/Resources/SiteTemplateCategoryResource.php app/Filament/Resources/SiteTemplateCategoryResource tests/Feature/Plantillas/RecursosAuxiliaresDelPanelTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: recursos simples de estilos, niveles y categorías con candado de menú y 403, para que el administrador los vea sin poder cambiarlos (D5)" -- app/Filament/Resources/SiteTemplateStyleResource.php app/Filament/Resources/SiteTemplateStyleResource/Pages/ManageSiteTemplateStyles.php app/Filament/Resources/SiteTemplatePlanLevelResource.php app/Filament/Resources/SiteTemplatePlanLevelResource/Pages/ManageSiteTemplatePlanLevels.php app/Filament/Resources/SiteTemplateCategoryResource.php app/Filament/Resources/SiteTemplateCategoryResource/Pages/ManageSiteTemplateCategories.php tests/Feature/Plantillas/RecursosAuxiliaresDelPanelTest.php
```

---

### Task 9: `SiteTemplateResource`: listado, formulario en pestañas y orden por arrastre

**Nivel:** estándar · **Reglas:** `CLAUDE.md` (permisos del panel), skill `blade-livewire-design`, gotcha Livewire 4 `.live.blur` (no usar campos `live(onBlur: true)` para contadores), spec §8.1

**Files:**
- Create: `app/Filament/Resources/SiteTemplateResource.php`
- Create: `app/Filament/Resources/SiteTemplateResource/Pages/ListSiteTemplates.php`, `CreateSiteTemplate.php`, `EditSiteTemplate.php`
- Test: `tests/Feature/Plantillas/RecursoDePlantillasTest.php`

**Interfaces:**
- Consumes: modelos, policies, `DisposicionDePlantilla`.
- Produces: `SiteTemplateResource` (grupo «Sitio», etiqueta «Plantillas»), páginas `index`, `create`, `edit`; `EditSiteTemplate::getHeaderActions()` (la Tarea 10 agrega las acciones); `SiteTemplateResource::getRelations()` (las Tareas 16 y 17 agregan los gestores).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Filament\Resources\SiteTemplateResource;
use App\Filament\Resources\SiteTemplateResource\Pages\EditSiteTemplate;
use App\Filament\Resources\SiteTemplateResource\Pages\ListSiteTemplates;
use App\Models\SiteTemplate;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Permission::findOrCreate('access_panel_admin', 'web');
    Role::findOrCreate('super_admin', 'web');
});

function administradorDePlantillas(): User
{
    $usuario = User::factory()->create();
    $usuario->givePermissionTo(array_map(
        fn (string $permiso): Permission => Permission::findOrCreate($permiso, 'web'),
        ['access_panel_admin', 'view_any_site_template', 'view_site_template', 'create_site_template', 'update_site_template', 'reorder_site_template'],
    ));

    return $usuario;
}

it('sin view_any_site_template no ve «Plantillas» en el menú y recibe 403 en listado y ficha', function () {
    $sinPermiso = User::factory()->create();
    $sinPermiso->givePermissionTo('access_panel_admin');
    $plantilla = SiteTemplate::factory()->create();
    $this->actingAs($sinPermiso);

    expect(SiteTemplateResource::shouldRegisterNavigation())->toBeFalse();
    $this->get(SiteTemplateResource::getUrl('index'))->assertForbidden();
    $this->get(SiteTemplateResource::getUrl('edit', ['record' => $plantilla]))->assertForbidden();
    $this->get('/admin')->assertDontSee('Plantillas');
});

it('con permiso ve «Plantillas», el listado y la ficha', function () {
    $plantilla = SiteTemplate::factory()->create(['name_es' => 'Peluquería del centro']);
    $this->actingAs(administradorDePlantillas());

    expect(SiteTemplateResource::shouldRegisterNavigation())->toBeTrue();
    $this->get('/admin')->assertSee('Plantillas');
    $this->get(SiteTemplateResource::getUrl('index'))->assertOk()->assertSee('Peluquería del centro');
    $this->get(SiteTemplateResource::getUrl('edit', ['record' => $plantilla]))->assertOk();
});

it('el listado muestra el estado con texto, no solo color', function () {
    SiteTemplate::factory()->publicada()->create();
    SiteTemplate::factory()->create();

    Livewire::actingAs(administradorDePlantillas())->test(ListSiteTemplates::class)
        ->assertSee('Publicada')
        ->assertSee('Borrador');
});

it('editar el resumen guarda y apaga la marca de autogenerado', function () {
    $plantilla = SiteTemplate::factory()->create(['copy_is_autogenerated' => true]);

    Livewire::actingAs(administradorDePlantillas())->test(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])
        ->fillForm(['summary_es' => 'Resumen escrito a mano.'])
        ->call('save')
        ->assertHasNoFormErrors();

    expect($plantilla->fresh()->summary_es)->toBe('Resumen escrito a mano.')
        ->and($plantilla->fresh()->copy_is_autogenerated)->toBeFalse();
});

it('el slug queda de solo lectura una vez publicada', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create();

    Livewire::actingAs(administradorDePlantillas())->test(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])
        ->assertFormFieldIsDisabled('slug');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/RecursoDePlantillasTest.php`
Expected: FAIL — `Class "App\Filament\Resources\SiteTemplateResource" not found`.

- [ ] **Step 3: Implementación mínima**

Antes de escribir: `search-docs` con `['tabs schema components', 'reorderable table', 'tags input']` (Filament 5) y `grep -n "function assertFormFieldIsDisabled" -r vendor/filament` para confirmar el nombre del helper de prueba (si en 5.7.6 es `assertFormFieldDisabled`, usar ese en el test y anotarlo).

`app/Filament/Resources/SiteTemplateResource.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources;

use App\Enums\DisposicionDePlantilla;
use App\Filament\Resources\SiteTemplateResource\Pages\CreateSiteTemplate;
use App\Filament\Resources\SiteTemplateResource\Pages\EditSiteTemplate;
use App\Filament\Resources\SiteTemplateResource\Pages\ListSiteTemplates;
use App\Models\SiteTemplate;
use Filament\Actions\EditAction;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TagsInput;
use Filament\Forms\Components\Textarea;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Components\Toggle;
use Filament\Resources\Resource;
use Filament\Schemas\Components\Tabs;
use Filament\Schemas\Components\Tabs\Tab;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\IconColumn;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Filters\SelectFilter;
use Filament\Tables\Table;

/**
 * Plantillas web por rubro (spec §8.1). Textos es/en, SEO y orden los edita el
 * administrador; subir zips, publicar y usar versión, solo super_admin (D5,
 * policy + barreras del modelo). Nada de React dentro de Filament.
 */
class SiteTemplateResource extends Resource
{
    protected static ?string $model = SiteTemplate::class;

    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-rectangle-group';

    protected static string|\UnitEnum|null $navigationGroup = 'Sitio';

    protected static ?string $navigationLabel = 'Plantillas';

    protected static ?string $modelLabel = 'plantilla';

    protected static ?string $pluralModelLabel = 'Plantillas';

    protected static ?int $navigationSort = 10;

    public static function form(Schema $schema): Schema
    {
        $disposiciones = [];
        foreach (DisposicionDePlantilla::cases() as $disposicion) {
            $disposiciones[$disposicion->value] = $disposicion->value;
        }

        $soloLecturaSiPublicada = fn (?SiteTemplate $record): bool => $record?->fuePublicada() ?? false;

        return $schema->components([
            Tabs::make('plantilla')->columnSpanFull()->tabs([
                Tab::make('General')->schema([
                    TextInput::make('slug')->label('Slug (URL)')->required()->maxLength(60)
                        ->regex(SiteTemplate::SLUG_REGEX)->unique(ignoreRecord: true)
                        ->helperText('Minúsculas, números y guiones. No cambia una vez publicada.')
                        ->disabled($soloLecturaSiPublicada)
                        ->dehydrated(fn (?SiteTemplate $record): bool => ! ($record?->fuePublicada() ?? false)),
                    Select::make('site_template_category_id')->label('Categoría')->relationship('category', 'name_es')->required(),
                    Select::make('minimum_plan_level_id')->label('Nivel mínimo')->relationship('minimumPlanLevel', 'name_es')->required(),
                    Select::make('layout')->label('Disposición')->options($disposiciones)->required(),
                    TextInput::make('design_family')->label('Familia de diseño')->required()->maxLength(32),
                    Toggle::make('featured')->label('Destacada en la portada'),
                ]),
                Tab::make('Español')->schema([
                    TextInput::make('name_es')->label('Nombre')->required()->maxLength(80),
                    TextInput::make('summary_es')->label('Resumen')->maxLength(200)->helperText('Hasta 200 caracteres: tarjeta y descripción para redes.'),
                    Textarea::make('description_es')->label('Descripción (texto plano, párrafos separados por una línea en blanco)')->rows(8),
                    TextInput::make('cta_es')->label('Llamada a la acción')->maxLength(60),
                    TagsInput::make('tags_es')->label('Etiquetas (hasta 8)'),
                    TagsInput::make('requirements_es')->label('Requisitos (hasta 6)'),
                ]),
                Tab::make('English')->schema([
                    TextInput::make('name_en')->label('Name')->maxLength(80),
                    TextInput::make('summary_en')->label('Summary')->maxLength(200),
                    Textarea::make('description_en')->label('Description (plain text)')->rows(8),
                    TextInput::make('cta_en')->label('Call to action')->maxLength(60),
                    TagsInput::make('tags_en')->label('Tags (up to 8)'),
                    TagsInput::make('requirements_en')->label('Requirements (up to 6)'),
                ]),
                Tab::make('SEO')->schema([
                    TextInput::make('seo_title_es')->label('Título SEO (español)')->maxLength(70)->helperText('Hasta 70 caracteres. Vacío = nombre.'),
                    TextInput::make('seo_description_es')->label('Descripción SEO (español)')->maxLength(170)->helperText('Hasta 170 caracteres. Vacío = resumen.'),
                    TextInput::make('seo_title_en')->label('SEO title (English)')->maxLength(70),
                    TextInput::make('seo_description_en')->label('SEO description (English)')->maxLength(170),
                ]),
            ]),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->defaultSort('sort')
            ->reorderable('sort')
            ->columns([
                TextColumn::make('name_es')->label('Nombre')->searchable(),
                TextColumn::make('category.name_es')->label('Categoría'),
                TextColumn::make('status')->label('Estado')->badge()
                    ->formatStateUsing(fn (string $state): string => $state === SiteTemplate::ESTADO_PUBLICADA ? 'Publicada' : 'Borrador')
                    ->color(fn (string $state): string => $state === SiteTemplate::ESTADO_PUBLICADA ? 'success' : 'gray'),
                IconColumn::make('featured')->label('Destacada')->boolean(),
                TextColumn::make('currentVersion.version')->label('Versión vigente')->placeholder('—'),
                TextColumn::make('updated_at')->label('Actualizada')->dateTime('d-m-Y H:i'),
            ])
            ->filters([
                SelectFilter::make('status')->label('Estado')->options([SiteTemplate::ESTADO_BORRADOR => 'Borrador', SiteTemplate::ESTADO_PUBLICADA => 'Publicada']),
                SelectFilter::make('site_template_category_id')->label('Categoría')->relationship('category', 'name_es'),
            ])
            ->recordActions([EditAction::make()]);
    }

    public static function getRelations(): array
    {
        return [];
    }

    public static function getPages(): array
    {
        return [
            'index' => ListSiteTemplates::route('/'),
            'create' => CreateSiteTemplate::route('/crear'),
            'edit' => EditSiteTemplate::route('/{record}/editar'),
        ];
    }
}
```

`app/Filament/Resources/SiteTemplateResource/Pages/ListSiteTemplates.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateResource\Pages;

use App\Filament\Resources\SiteTemplateResource;
use Filament\Actions\CreateAction;
use Filament\Resources\Pages\ListRecords;

class ListSiteTemplates extends ListRecords
{
    protected static string $resource = SiteTemplateResource::class;

    protected function getHeaderActions(): array
    {
        return [CreateAction::make()];
    }
}
```

`app/Filament/Resources/SiteTemplateResource/Pages/CreateSiteTemplate.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateResource\Pages;

use App\Filament\Resources\SiteTemplateResource;
use Filament\Resources\Pages\CreateRecord;

class CreateSiteTemplate extends CreateRecord
{
    protected static string $resource = SiteTemplateResource::class;
}
```

`app/Filament/Resources/SiteTemplateResource/Pages/EditSiteTemplate.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateResource\Pages;

use App\Filament\Resources\SiteTemplateResource;
use Filament\Resources\Pages\EditRecord;

class EditSiteTemplate extends EditRecord
{
    protected static string $resource = SiteTemplateResource::class;

    protected function getHeaderActions(): array
    {
        return [];
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/RecursoDePlantillasTest.php tests/Feature/Plantillas/PermisosDePlantillasTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/NomenclaturaPermisosShieldTest.php`
Expected: PASS; el caso «Shield genera publish y upload_version» de PermisosDePlantillasTest deja de estar `skipped` y pasa.

- [ ] **Step 5: Verificar en el panel (orquestador, chrome-devtools)**

Con `make up` y una cuenta super_admin local: abrir `/admin/site-templates`, ordenar por arrastre **y** con los botones de mover por teclado (WCAG 2.2 «arrastrar con alternativa»); captura escritorio y móvil, claro y oscuro, en `docs/capturas/plantillas/panel-listado-*.png`. Si Filament 5.7.6 no ofrece alternativa por teclado al reordenar, se informa a César antes de seguir (no se inventa un componente).

- [ ] **Step 6: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Filament/Resources/SiteTemplateResource.php app/Filament/Resources/SiteTemplateResource tests/Feature/Plantillas/RecursoDePlantillasTest.php docs/capturas/plantillas
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: recurso del panel con textos es/en, SEO y orden, y candado de menú y 403, para editar el catálogo desde Filament como pidió César" -- app/Filament/Resources/SiteTemplateResource.php app/Filament/Resources/SiteTemplateResource/Pages/ListSiteTemplates.php app/Filament/Resources/SiteTemplateResource/Pages/CreateSiteTemplate.php app/Filament/Resources/SiteTemplateResource/Pages/EditSiteTemplate.php tests/Feature/Plantillas/RecursoDePlantillasTest.php docs/capturas/plantillas
```

---

### Task 10: Acciones Publicar y Despublicar, borrado bloqueado y prueba con la llamada HTTP real

**Nivel:** estándar · **Reglas:** `.ai/rules/tests.md` (`Livewire::test()` salta el middleware: el candado va por `postJson` a la ruta real), `.ai/rules/middleware-del-panel.md`, spec §8.1 y §8.3

**Files:**
- Modify: `app/Filament/Resources/SiteTemplateResource.php` (métodos estáticos `accionPublicar()`, `accionDespublicar()`)
- Modify: `app/Filament/Resources/SiteTemplateResource/Pages/EditSiteTemplate.php`
- Test: `tests/Feature/Plantillas/PublicarDesdeElPanelTest.php`

**Interfaces:**
- Consumes: `SiteTemplate::publicar()`, `despublicar()`, `requisitosPendientes()` (Tarea 7); `PublicacionRechazada`.
- Produces: acciones con nombres `publicar`, `despublicar` y `delete` en la cabecera de `EditSiteTemplate`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Filament\Resources\SiteTemplateResource;
use App\Filament\Resources\SiteTemplateResource\Pages\EditSiteTemplate;
use App\Models\SiteTemplate;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Testing\TestResponse;
use Livewire\Livewire;
use Livewire\Mechanisms\HandleComponents\Checksum;
use Livewire\Mechanisms\HandleRequests\HandleRequests;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Role::findOrCreate('super_admin', 'web');
    $this->cesar = User::factory()->create();
    $this->cesar->assignRole('super_admin');

    $this->administrador = User::factory()->create();
    $this->administrador->givePermissionTo(array_map(
        fn (string $permiso): Permission => Permission::findOrCreate($permiso, 'web'),
        ['access_panel_admin', 'view_any_site_template', 'view_site_template', 'update_site_template'],
    ));
});

/**
 * Llama una acción de la ficha por el endpoint REAL de Livewire, con el
 * snapshot firmado igual que el navegador (patrón de MfaProtegeAccionesTest):
 * `Livewire::test()` desactiva el middleware y no prueba nada de esto.
 */
function llamarAccionDeLaFichaPorHttp(SiteTemplate $plantilla, User $usuario, string $accion): TestResponse
{
    test()->actingAs($usuario);

    $snapshot = livewire(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])->snapshot;
    $snapshot['memo']['path'] = ltrim((string) parse_url(SiteTemplateResource::getUrl('edit', ['record' => $plantilla]), PHP_URL_PATH), '/');
    $snapshot['memo']['method'] = 'GET';
    unset($snapshot['checksum']);
    $snapshot['checksum'] = Checksum::generate($snapshot);

    return test()->withHeaders(['X-Livewire' => 'true'])
        ->postJson(app(HandleRequests::class)->getUpdateUri(), [
            'components' => [[
                'snapshot' => json_encode($snapshot),
                'updates' => [],
                'calls' => [
                    ['path' => '', 'method' => 'mountAction', 'params' => [$accion]],
                    ['path' => '', 'method' => 'callMountedAction', 'params' => []],
                ],
            ]],
        ]);
}

it('super_admin publica desde la ficha y queda en el historial', function () {
    $plantilla = SiteTemplate::factory()->publicable()->create();

    Livewire::actingAs($this->cesar)->test(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])
        ->callAction('publicar')
        ->assertHasNoActionErrors();

    expect($plantilla->fresh()->status)->toBe(SiteTemplate::ESTADO_PUBLICADA)
        ->and(Activity::query()->where('subject_type', $plantilla->getMorphClass())->where('subject_id', $plantilla->id)->exists())->toBeTrue();
});

it('si faltan requisitos no publica y los muestra en texto', function () {
    $plantilla = SiteTemplate::factory()->publicable()->create(['summary_es' => null]);

    Livewire::actingAs($this->cesar)->test(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])
        ->callAction('publicar')
        ->assertNotified('No se puede publicar todavía');

    expect($plantilla->fresh()->status)->toBe(SiteTemplate::ESTADO_BORRADOR);
});

it('sin publish la acción no aparece', function () {
    $plantilla = SiteTemplate::factory()->publicable()->create();

    Livewire::actingAs($this->administrador)->test(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])
        ->assertActionHidden('publicar')
        ->assertActionHidden('despublicar');
});

it('sin publish, llamar la acción por el endpoint real no cambia el estado', function () {
    $plantilla = SiteTemplate::factory()->publicable()->create();

    llamarAccionDeLaFichaPorHttp($plantilla, $this->administrador, 'publicar');

    expect($plantilla->fresh()->status)->toBe(SiteTemplate::ESTADO_BORRADOR);
});

it('super_admin despublica y la plantilla sigue ahí', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create();

    Livewire::actingAs($this->cesar)->test(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])
        ->callAction('despublicar');

    expect($plantilla->fresh()->status)->toBe(SiteTemplate::ESTADO_BORRADOR);
});

it('una plantilla que fue publicada no ofrece borrar y, aunque se borre por código, sigue ahí', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create();

    Livewire::actingAs($this->cesar)->test(EditSiteTemplate::class, ['record' => $plantilla->getRouteKey()])
        ->assertActionHidden('delete');

    $plantilla->delete();
    expect(SiteTemplate::query()->whereKey($plantilla->id)->exists())->toBeTrue();
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PublicarDesdeElPanelTest.php`
Expected: FAIL — la acción `publicar` no existe.

- [ ] **Step 3: Implementación mínima**

Antes de escribir: confirmar el formato de `calls` de Livewire 4 con `grep -n "\['method'\]\|\['params'\]\|\['path'\]" vendor/livewire/livewire/src/Mechanisms/HandleComponents/HandleComponents.php` y `grep -n "public function mountAction\|public function callMountedAction" vendor/filament/actions/src/Concerns/InteractsWithActions.php` (verificado el 2026-10-10: `mountAction(string $name, array $arguments = [], array $context = [])` y `callMountedAction(array $arguments = [])`).

En `app/Filament/Resources/SiteTemplateResource.php`, agregar `use App\Support\Plantillas\PublicacionRechazada;`, `use Filament\Actions\Action;`, `use Filament\Notifications\Notification;` y:

```php
    /** Publicar (D5: solo quien tiene publish). Los requisitos se dicen en texto antes de confirmar. */
    public static function accionPublicar(): Action
    {
        return Action::make('publicar')
            ->label('Publicar')
            ->icon('heroicon-o-globe-alt')
            ->color('success')
            ->requiresConfirmation()
            ->modalDescription(function (SiteTemplate $record): string {
                $pendientes = $record->requisitosPendientes();

                return $pendientes === []
                    ? 'La plantilla aparecerá en /plantillas y en el sitemap. Puede tardar hasta 5 minutos en verse en cachés intermedias.'
                    : 'Faltan requisitos: '.implode(' ', $pendientes);
            })
            ->visible(fn (SiteTemplate $record): bool => $record->status === SiteTemplate::ESTADO_BORRADOR
                && (auth()->user()?->can('publish', $record) ?? false))
            ->action(function (SiteTemplate $record): void {
                $usuario = auth()->user();

                if (! $usuario instanceof User) {
                    return;
                }

                try {
                    $record->publicar($usuario);
                    Notification::make()->success()->title('Plantilla publicada')->send();
                } catch (PublicacionRechazada $rechazo) {
                    Notification::make()->danger()->title('No se puede publicar todavía')
                        ->body(implode("\n", $rechazo->pendientes))->persistent()->send();
                }
            });
    }

    /** Despublicar: vuelve a borrador, la URL pasa a 404 (puede seguir en cachés hasta 300 s). */
    public static function accionDespublicar(): Action
    {
        return Action::make('despublicar')
            ->label('Despublicar')
            ->icon('heroicon-o-eye-slash')
            ->color('warning')
            ->requiresConfirmation()
            ->modalDescription('La URL dejará de existir. Un navegador o proxy puede seguir mostrándola hasta 5 minutos.')
            ->visible(fn (SiteTemplate $record): bool => $record->status === SiteTemplate::ESTADO_PUBLICADA
                && (auth()->user()?->can('publish', $record) ?? false))
            ->action(function (SiteTemplate $record): void {
                $usuario = auth()->user();

                if ($usuario instanceof User) {
                    $record->despublicar($usuario);
                    Notification::make()->success()->title('Plantilla despublicada')->send();
                }
            });
    }
```

(con `use App\Models\User;` arriba).

`app/Filament/Resources/SiteTemplateResource/Pages/EditSiteTemplate.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateResource\Pages;

use App\Filament\Resources\SiteTemplateResource;
use App\Models\SiteTemplate;
use Filament\Actions\DeleteAction;
use Filament\Resources\Pages\EditRecord;

class EditSiteTemplate extends EditRecord
{
    protected static string $resource = SiteTemplateResource::class;

    protected function getHeaderActions(): array
    {
        return [
            SiteTemplateResource::accionPublicar(),
            SiteTemplateResource::accionDespublicar(),
            // Solo borradores nunca publicados; la barrera real está en el modelo.
            DeleteAction::make()->hidden(fn (SiteTemplate $record): bool => $record->fuePublicada()),
        ];
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PublicarDesdeElPanelTest.php tests/Feature/MfaProtegeAccionesTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add tests/Feature/Plantillas/PublicarDesdeElPanelTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: publicar y despublicar desde la ficha con los requisitos en texto, probado también por el endpoint real de Livewire para que una acción oculta no se pueda disparar a mano" -- app/Filament/Resources/SiteTemplateResource.php app/Filament/Resources/SiteTemplateResource/Pages/EditSiteTemplate.php tests/Feature/Plantillas/PublicarDesdeElPanelTest.php
```

---

# F2 — Subida segura, inspección, normalización e importación

### Task 11: `UploadValidator` reconoce el pack (zip) y la imagen de plantilla (con webp)

**Nivel:** barato · **Reglas:** `.ai/rules/configuracion.md` (servicios), `.ai/rules/middleware-del-panel.md` (no tocar el middleware de la subida temporal), spec §7.1

**Files:**
- Modify: `app/Services/Uploads/UploadValidator.php`
- Test: `tests/Unit/Uploads/ValidadorDePlantillasTest.php`

**Interfaces:**
- Consumes: nada nuevo.
- Produces: `UploadValidator::PACK_PLANTILLA = 'pack_plantilla'` (zip ≤ 15 MB) y `UploadValidator::IMAGEN_PLANTILLA = 'imagen_plantilla'` (png, jpeg, webp ≤ 10 MB); `ArchivoValidado` con `mime = 'image/webp'` y `extension = 'webp'`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Services\Uploads\ArchivoRechazado;
use App\Services\Uploads\UploadValidator;
use Tests\TestCase;

uses(TestCase::class);

function archivoTemporalDePlantilla(string $contenido): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'val');
    file_put_contents($ruta, $contenido);

    return $ruta;
}

function webpDePrueba(int $ancho = 16, int $alto = 16): string
{
    $imagen = imagecreatetruecolor($ancho, $alto);
    ob_start();
    imagewebp($imagen, null, 80);

    return (string) ob_get_clean();
}

it('acepta un webp real como imagen de plantilla', function () {
    $validado = app(UploadValidator::class)->validar(archivoTemporalDePlantilla(webpDePrueba()), UploadValidator::IMAGEN_PLANTILLA);

    expect($validado->mime)->toBe('image/webp')
        ->and($validado->extension)->toBe('webp')
        ->and($validado->esImagenRaster())->toBeTrue();
});

it('rechaza un webp con HTML incrustado', function () {
    app(UploadValidator::class)->validar(archivoTemporalDePlantilla(webpDePrueba().'<script>alert(1)</script>'), UploadValidator::IMAGEN_PLANTILLA);
})->throws(ArchivoRechazado::class);

it('rechaza algo que dice RIFF pero no es webp', function () {
    app(UploadValidator::class)->validar(archivoTemporalDePlantilla('RIFF'.str_repeat("\0", 4).'WAVEfmt '.str_repeat('x', 64)), UploadValidator::IMAGEN_PLANTILLA);
})->throws(ArchivoRechazado::class);

it('acepta un zip real como pack de plantilla y rechaza un PDF disfrazado', function () {
    $ruta = (string) tempnam(sys_get_temp_dir(), 'zip');
    $zip = new ZipArchive;
    $zip->open($ruta, ZipArchive::CREATE | ZipArchive::OVERWRITE);
    $zip->addFromString('cafeteria/pack.json', '{}');
    $zip->close();

    expect(app(UploadValidator::class)->validar($ruta, UploadValidator::PACK_PLANTILLA)->mime)->toBe('application/zip');

    expect(fn () => app(UploadValidator::class)->validar(archivoTemporalDePlantilla("%PDF-1.4\n%%EOF"), UploadValidator::PACK_PLANTILLA))
        ->toThrow(ArchivoRechazado::class);
});

it('el pack no se acepta como imagen ni la imagen como pack', function () {
    expect(fn () => app(UploadValidator::class)->validar(archivoTemporalDePlantilla(webpDePrueba()), UploadValidator::PACK_PLANTILLA))
        ->toThrow(ArchivoRechazado::class);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run: `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Unit/Uploads/ValidadorDePlantillasTest.php` (sin base: lo corre el implementador)
Expected: FAIL — `Undefined constant App\Services\Uploads\UploadValidator::IMAGEN_PLANTILLA`.

- [ ] **Step 3: Implementación mínima**

En `app/Services/Uploads/UploadValidator.php`:

```php
    public const string PACK_PLANTILLA = 'pack_plantilla';

    public const string IMAGEN_PLANTILLA = 'imagen_plantilla';
```

en `TIPOS`, agregar:

```php
        // Plantillas (spec 2026-10-10 §7.1): el pack lo inspecciona después InspectorDeZip.
        self::PACK_PLANTILLA => ['bytes' => 15 * 1024 * 1024, 'mimes' => ['application/zip']],
        self::IMAGEN_PLANTILLA => ['bytes' => 10 * 1024 * 1024, 'mimes' => ['image/png', 'image/jpeg', 'image/webp']],
```

en `EXTENSIONES`, agregar `'image/webp' => 'webp',`; en `validar()`, el `match` queda:

```php
        match ($mime) {
            'image/png', 'image/jpeg', 'image/webp' => $this->revisarImagen($contenido),
            'application/pdf' => $this->revisarPdf($ruta, $contenido),
            'image/svg+xml' => $this->revisarSvg($contenido),
            default => null,
        };
```

y en `mimeReal()`, dentro del `match (true)` y antes de `$this->pareceSvg(...)`:

```php
            str_starts_with($contenido, 'RIFF') && substr($contenido, 8, 4) === 'WEBP' => 'image/webp',
```

- [ ] **Step 4: Correr y ver verde**

Run: el comando del Step 2 y `…vendor/bin/pest tests/Unit/Uploads/UploadValidatorTest.php` (sin regresiones). Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add tests/Unit/Uploads/ValidadorDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Subidas: tipos de pack de plantilla (zip) e imagen de plantilla con firma webp, para que lo que entra al módulo pase por la misma puerta validada por contenido" -- app/Services/Uploads/UploadValidator.php tests/Unit/Uploads/ValidadorDePlantillasTest.php
```

---

### Task 12: `EsquemaDePack` y el pack de prueba compartido

**Nivel:** estándar · **Reglas:** `.ai/rules/configuracion.md`, spec §4 y §7.2 (`pack.json` validado contra un esquema PHP)

**Files:**
- Create: `app/Services/Plantillas/PackRechazado.php`
- Create: `app/Services/Plantillas/EsquemaDePack.php`
- Create: `tests/Support/PackDePrueba.php`
- Test: `tests/Unit/Plantillas/EsquemaDePackTest.php`

**Interfaces:**
- Consumes: `SistemaDePlantilla`, `DisposicionDePlantilla` (Tarea 2), `SiteTemplateVersion::sinPrecios()` (Tarea 5).
- Produces: `EsquemaDePack::validar(array $pack): array` con claves `id, version, name, category, featured, layout, minimum_plan, tags, brand{name,headline,primary,secondary}, cta, categories, items, stages, pages, modules, requirements, systems, design{family,version,threejs,photo,illustration}`; `PackRechazado`; `Tests\Support\PackDePrueba::{pack, vista, webp, entradas, zip, falsearTamanoDeclarado, catalogo}` (lo usan las Tareas 13–18, 26 y 35).

- [ ] **Step 1: Escribir el pack de prueba compartido**

`tests/Support/PackDePrueba.php`:

```php
<?php

declare(strict_types=1);

namespace Tests\Support;

use ZipArchive;

/**
 * Packs de plantilla armados en la prueba, con la MISMA forma que los 48 zips
 * reales de `dist/plantillas/downloads/<slug>.zip` (leídos el 2026-10-10):
 * vistas con `<style>` en línea, un `style="--accent…"`, `experience.js` con
 * GSAP y su `.LEGAL.txt`, avisos que nombran GSAP en texto, fotos webp.
 */
final class PackDePrueba
{
    /** @return array<string, mixed> */
    public static function pack(string $slug = 'cafeteria', string $version = '1.0.0'): array
    {
        return [
            'id' => $slug,
            'version' => $version,
            'name' => 'Cafetería',
            'category' => 'Alimentos',
            'origin' => 'owner',
            'status' => 'draft',
            'featured' => true,
            'layout' => 'menu',
            'minimum_plan' => 'basico',
            'tags' => ['Pedido', 'Retiro'],
            'brand' => ['name' => 'Café de la esquina', 'headline' => 'El arte de una buena pausa.', 'primary' => '#773922', 'secondary' => '#F2EEE5', 'logo' => null],
            'cta' => 'Explorar la carta',
            'categories' => ['Café', 'Pastelería'],
            'items' => [['id' => "{$slug}-1", 'name' => 'Café de origen', 'category' => 'Café', 'price' => 2500, 'published' => true]],
            'stages' => ['Recibido', 'Listo para retiro'],
            'pages' => ['Inicio', 'Catálogo', 'Contacto'],
            'modules' => ['website', 'catalog', 'pos'],
            'requirements' => [],
            'systems' => [
                'wordpress' => ['format' => 'gutenberg-pattern', 'minimum_plan' => 'basico'],
                'woocommerce' => ['format' => 'native-csv-draft', 'sample_products' => [['id' => "{$slug}-1", 'name' => 'Café', 'price' => 10, 'published' => true]]],
            ],
            'design' => ['family' => 'espresso', 'version' => '4.1.0', 'motion' => 'gsap', 'threejs' => false, 'photo' => 'coffee-editorial', 'illustration' => 'coffee'],
        ];
    }

    /** Una vista previa con todo lo que el normalizador tiene que quitar o reescribir. */
    public static function vista(string $marca = 'Café de la esquina', string $acento = '#773922'): string
    {
        return <<<HTML
            <!doctype html><html lang="es"><head><meta charset="UTF-8"><meta http-equiv="refresh" content="0;url=https://malo.example"><title>{$marca}</title>
            <style>body{margin:0;background:var(--paper)}.hero{background:url(https://malo.example/x.png)}.foto{background:url(assets/photos/coffee.webp)}[data-reveal]{opacity:0}@import url(https://malo.example/a.css);</style>
            <link rel="stylesheet" href="assets/tailwind.css?v=4.1.0"><link rel="stylesheet" href="https://cdn.example/x.css"><link rel="icon" href="assets/favicon.png"><base href="https://malo.example/">
            <script src="assets/experience.js?v=4.1.0" defer></script></head>
            <body><main style="--accent:{$acento};--paper:#f3ebde;--ink:#25281f;--on-accent:#ffffff"><a class="wordmark" href="#">{$marca}</a>
            <a href="javascript:alert(1)" onclick="alert(2)">uno</a><a href="https://malo.example">fuera</a><a href="#explorar">dentro</a>
            <img src="assets/photos/coffee-editorial.webp" alt="Foto" srcset="assets/photos/coffee-editorial.webp 1x, https://malo.example/a.webp 2x"><img src="data:image/png;base64,iVBORw0KGgo=" alt="punto"><img src="https://malo.example/x.png" alt="externa">
            <iframe src="https://malo.example"></iframe><object data="x"></object><embed src="x">
            <section data-reveal><h2>Sección</h2></section>
            <form id="enquiry" action="https://malo.example/robar" method="post"><input name="name"><textarea></textarea><button formaction="https://malo.example">Enviar</button></form>
            <video poster="https://malo.example/p.png"></video></main>
            </body></html>
            HTML;
    }

    public static function webp(int $ancho = 8, int $alto = 8): string
    {
        $imagen = imagecreatetruecolor($ancho, $alto);
        ob_start();
        imagewebp($imagen, null, 80);

        return (string) ob_get_clean();
    }

    /** @return array<string, string> nombre en el zip → contenido */
    public static function entradas(string $slug = 'cafeteria', string $version = '1.0.0'): array
    {
        $avisos = <<<'MD'
            # Recursos de terceros

            ## Fotografías — Unsplash License
            https://unsplash.com/license

            - coffee.webp — Nathan Dumlao: https://unsplash.com/photos/wl5lJvJhkRM

            ## Software

            - GSAP 3.13.0 y ScrollTrigger: Standard License — https://gsap.com/standard-license/
            - Tailwind CSS 4.1.14: MIT

            ## Tipografías

            DM Sans y Cormorant Garamond: SIL Open Font License 1.1.
            MD;

        return [
            "{$slug}/pack.json" => (string) json_encode(self::pack($slug, $version), JSON_UNESCAPED_UNICODE),
            "{$slug}/LEEME.md" => "# {$slug}\n\nLéeme del generador.",
            "{$slug}/selection-example.json" => '{"style":"editorial"}',
            "{$slug}/preview-editorial.html" => self::vista(),
            "{$slug}/preview-boutique.html" => self::vista(),
            "{$slug}/preview-directo.html" => self::vista(),
            "{$slug}/preview-gestion.html" => '<!doctype html><html lang="es"><head><link rel="stylesheet" href="assets/system.css?v=4.1.0"><script src="assets/system-runtime.js?v=4.1.0" defer></script></head><body><input id="work-search"><div data-stage="a"><span data-stage-count></span><div class="work-tasks"><article data-task="tarea">Tarea</article></div></div></body></html>',
            "{$slug}/assets/tailwind.css" => '.a{color:var(--accent)}',
            "{$slug}/assets/system.css" => '.b{color:var(--ink)}',
            "{$slug}/assets/fonts.css" => '@font-face{font-family:X;src:url(data:font/woff2;base64,AAAA)}',
            "{$slug}/assets/THIRD-PARTY-NOTICES.md" => $avisos,
            "{$slug}/assets/GENERATED-IMAGES.md" => "# Imágenes conceptuales\n\n## coffee-editorial\n\nUse case: photorealistic.",
            "{$slug}/assets/photos/coffee-editorial.webp" => self::webp(),
            "{$slug}/assets/photos/coffee.webp" => self::webp(),
            "{$slug}/assets/experience.js" => '/*! GSAP 3.13.0 GreenSock */ console.log(1);',
            "{$slug}/assets/experience.js.LEGAL.txt" => 'GreenSock Standard License',
            "{$slug}/assets/system-runtime.js" => '(()=>{})();',
            "{$slug}/wordpress/home-pattern.html" => '<!-- wp:paragraph --><p>Hola</p><!-- /wp:paragraph -->',
            "{$slug}/woocommerce/products.csv" => "id,name,price\n{$slug}-1,Café,",
            "{$slug}/odoo/blueprint.json" => '{"categories":["Café"]}',
        ];
    }

    /**
     * @param  array<string, string>  $entradas
     * @param  (callable(ZipArchive): void)|null  $ajustar
     */
    public static function zip(array $entradas, ?callable $ajustar = null): string
    {
        $ruta = (string) tempnam(sys_get_temp_dir(), 'pack');
        $zip = new ZipArchive;
        $zip->open($ruta, ZipArchive::CREATE | ZipArchive::OVERWRITE);

        foreach ($entradas as $nombre => $contenido) {
            $zip->addFromString($nombre, $contenido);
        }

        if ($ajustar !== null) {
            $ajustar($zip);
        }

        $zip->close();

        return $ruta;
    }

    /**
     * Escribe un tamaño descomprimido FALSO en la cabecera local y en el
     * directorio central de una entrada (la entrada debe ir sin comprimir).
     */
    public static function falsearTamanoDeclarado(string $ruta, string $nombre, int $tamano): void
    {
        $bytes = (string) file_get_contents($ruta);
        $empaquetado = pack('V', $tamano);

        foreach (["PK\x03\x04" => [22, 26, 30], "PK\x01\x02" => [24, 28, 46]] as $firma => [$desplazamientoTamano, $desplazamientoLargo, $inicioNombre]) {
            $posicion = 0;

            while (($posicion = strpos($bytes, $firma, $posicion)) !== false) {
                $largo = unpack('v', substr($bytes, $posicion + $desplazamientoLargo, 2))[1];

                if (substr($bytes, $posicion + $inicioNombre, $largo) === $nombre) {
                    $bytes = substr_replace($bytes, $empaquetado, $posicion + $desplazamientoTamano, 4);
                }

                $posicion += 4;
            }
        }

        file_put_contents($ruta, $bytes);
    }

    /**
     * Una carpeta `dist/plantillas` extraída (catalog.json + downloads/<slug>.zip),
     * como la que el operador le pasa a `plantillas:importar`.
     *
     * @param  list<array<string, mixed>>  $packs
     */
    public static function catalogo(array $packs): string
    {
        $raiz = sys_get_temp_dir().'/catalogo-'.bin2hex(random_bytes(6));
        mkdir($raiz.'/downloads', 0700, true);

        file_put_contents($raiz.'/catalog.json', (string) json_encode([
            'schema_version' => '1.0.0',
            'release' => '2026-10-06',
            'status' => 'draft-library',
            'design_version' => '4.1.0',
            'styles' => [['id' => 'editorial', 'name' => 'Firma del rubro'], ['id' => 'boutique', 'name' => 'Editorial expresivo'], ['id' => 'directo', 'name' => 'Esencial']],
            'plans' => [
                'basico' => ['label' => 'Básico', 'systems' => ['wordpress', 'woocommerce', 'odoo'], 'pos' => false],
                'intermedio' => ['label' => 'Intermedio', 'systems' => ['wordpress', 'woocommerce', 'odoo', 'chatwoot', 'whatsapp'], 'pos' => true],
                'premium' => ['label' => 'Premium', 'systems' => ['wordpress', 'woocommerce', 'odoo', 'chatwoot', 'whatsapp', 'invoiceninja'], 'pos' => true],
            ],
            'packs' => $packs,
        ], JSON_UNESCAPED_UNICODE));

        foreach ($packs as $pack) {
            $entradas = self::entradas((string) $pack['id'], (string) $pack['version']);
            $entradas["{$pack['id']}/pack.json"] = (string) json_encode($pack, JSON_UNESCAPED_UNICODE);
            copy(self::zip($entradas), "{$raiz}/downloads/{$pack['id']}.zip");
        }

        return $raiz;
    }
}
```

- [ ] **Step 2: Escribir el test que falla**

`tests/Unit/Plantillas/EsquemaDePackTest.php`:

```php
<?php

use App\Services\Plantillas\EsquemaDePack;
use App\Services\Plantillas\PackRechazado;
use Tests\Support\PackDePrueba;
use Tests\TestCase;

uses(TestCase::class);

it('acepta el pack real y lo devuelve saneado', function () {
    $pack = app(EsquemaDePack::class)->validar(PackDePrueba::pack());

    expect($pack['id'])->toBe('cafeteria')
        ->and($pack['version'])->toBe('1.0.0')
        ->and($pack['brand']['secondary'])->toBe('#f2eee5')
        ->and($pack['items'][0]['price'])->toBeNull()
        ->and($pack['items'][0]['published'])->toBeFalse()
        ->and($pack['systems']['woocommerce']['sample_products'][0]['price'])->toBeNull()
        ->and($pack['design'])->not->toHaveKey('motion')
        ->and($pack)->not->toHaveKey('origin')
        ->and($pack)->not->toHaveKey('status');
});

it('rechaza cada campo inválido con un mensaje que lo nombra', function (Closure $romper, string $campo) {
    $pack = PackDePrueba::pack();
    $romper($pack);

    try {
        app(EsquemaDePack::class)->validar($pack);
        test()->fail('el esquema debía rechazar el pack');
    } catch (PackRechazado $rechazo) {
        expect($rechazo->getMessage())->toContain($campo);
    }
})->with([
    'id con mayúsculas' => [function (array &$p) { $p['id'] = 'Cafeteria'; }, 'id'],
    'versión no semver' => [function (array &$p) { $p['version'] = 'v1'; }, 'version'],
    'disposición desconocida' => [function (array &$p) { $p['layout'] = 'landing'; }, 'layout'],
    'color de marca no hex' => [function (array &$p) { $p['brand']['primary'] = 'red'; }, 'brand.primary'],
    'demasiadas etiquetas' => [function (array &$p) { $p['tags'] = array_fill(0, 9, 'x'); }, 'tags'],
    'sistema desconocido' => [function (array &$p) { $p['systems']['shopify'] = []; }, 'systems'],
    'módulo con espacios' => [function (array &$p) { $p['modules'] = ['web site']; }, 'modules'],
    'falta el nombre' => [function (array &$p) { unset($p['name']); }, 'name'],
    'items no es lista' => [function (array &$p) { $p['items'] = 'nada'; }, 'items'],
    'threejs no booleano' => [function (array &$p) { $p['design']['threejs'] = 'sí'; }, 'design.threejs'],
]);
```

- [ ] **Step 3: Correrlo y ver que falla**

Run: `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Unit/Plantillas/EsquemaDePackTest.php` (sin base)
Expected: FAIL — `Class "App\Services\Plantillas\EsquemaDePack" not found`.

- [ ] **Step 4: Implementación mínima**

`app/Services/Plantillas/PackRechazado.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use RuntimeException;

/** Un pack que no entra. El mensaje se muestra en el panel: técnico y sin datos personales. */
final class PackRechazado extends RuntimeException {}
```

`app/Services/Plantillas/EsquemaDePack.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use App\Enums\DisposicionDePlantilla;
use App\Enums\SistemaDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;

/**
 * Valida `pack.json` contra las claves y tipos que trae el catálogo real (spec
 * §4) y devuelve SOLO lo que el portal usa: lo demás (`origin`, `status`) se
 * descarta. Los ítems salen sin precio ni publicados; `design.motion` (GSAP)
 * no pasa. Falla cerrado: un campo raro rechaza el pack entero.
 */
final class EsquemaDePack
{
    private const string HEX = '/^#[0-9a-fA-F]{6}$/';

    private const string CODIGO = '/^[a-z0-9]+(-[a-z0-9]+)*$/';

    /**
     * @param  array<mixed>  $pack
     * @return array<string, mixed>
     *
     * @throws PackRechazado
     */
    public function validar(array $pack): array
    {
        $id = $this->texto($pack, 'id', 60);
        if (preg_match(SiteTemplate::SLUG_REGEX, $id) !== 1) {
            throw new PackRechazado('pack.json: «id» no es un slug válido.');
        }

        $version = $this->texto($pack, 'version', 20);
        if (preg_match('/^\d{1,5}\.\d{1,5}\.\d{1,5}$/', $version) !== 1) {
            throw new PackRechazado('pack.json: «version» no es semver (1.0.0).');
        }

        $layout = $this->texto($pack, 'layout', 16);
        if (DisposicionDePlantilla::tryFrom($layout) === null) {
            throw new PackRechazado('pack.json: «layout» desconocido.');
        }

        $nivel = $this->texto($pack, 'minimum_plan', 32);
        if (preg_match(self::CODIGO, $nivel) !== 1) {
            throw new PackRechazado('pack.json: «minimum_plan» no es un código válido.');
        }

        $marca = $pack['brand'] ?? null;
        if (! is_array($marca)) {
            throw new PackRechazado('pack.json: falta «brand».');
        }

        $sistemas = $pack['systems'] ?? [];
        if (! is_array($sistemas)) {
            throw new PackRechazado('pack.json: «systems» no es un objeto.');
        }
        foreach (array_keys($sistemas) as $sistema) {
            if (! is_string($sistema) || SistemaDePlantilla::tryFrom($sistema) === null || ! is_array($sistemas[$sistema])) {
                throw new PackRechazado('pack.json: «systems» trae un sistema desconocido.');
            }
        }

        $diseno = $pack['design'] ?? null;
        if (! is_array($diseno)) {
            throw new PackRechazado('pack.json: falta «design».');
        }
        if (! is_bool($diseno['threejs'] ?? false)) {
            throw new PackRechazado('pack.json: «design.threejs» no es booleano.');
        }

        $modulos = $this->lista($pack, 'modules', 20, 40);
        foreach ($modulos as $modulo) {
            if (preg_match(self::CODIGO, $modulo) !== 1) {
                throw new PackRechazado('pack.json: «modules» trae un código inválido.');
            }
        }

        $items = $pack['items'] ?? [];
        if (! is_array($items) || ! array_is_list($items) || count($items) > 50) {
            throw new PackRechazado('pack.json: «items» no es una lista de hasta 50.');
        }
        $itemsLimpios = [];
        foreach ($items as $item) {
            if (! is_array($item)) {
                throw new PackRechazado('pack.json: «items» trae un elemento inválido.');
            }
            $itemsLimpios[] = [
                'id' => $this->texto($item, 'id', 80, 'items.id'),
                'name' => $this->texto($item, 'name', 120, 'items.name'),
                'category' => $this->texto($item, 'category', 60, 'items.category'),
            ];
        }

        return SiteTemplateVersion::sinPrecios([
            'id' => $id,
            'version' => $version,
            'name' => $this->texto($pack, 'name', 80),
            'category' => $this->texto($pack, 'category', 60),
            'featured' => (bool) ($pack['featured'] ?? false),
            'layout' => $layout,
            'minimum_plan' => $nivel,
            'tags' => $this->lista($pack, 'tags', 8, 30),
            'brand' => [
                'name' => $this->texto($marca, 'name', 80, 'brand.name'),
                'headline' => $this->texto($marca, 'headline', 200, 'brand.headline', obligatorio: false),
                'primary' => $this->hex($marca, 'primary'),
                'secondary' => $this->hex($marca, 'secondary'),
            ],
            'cta' => $this->texto($pack, 'cta', 60, obligatorio: false),
            'categories' => $this->lista($pack, 'categories', 20, 60),
            'items' => $itemsLimpios,
            'stages' => $this->lista($pack, 'stages', 12, 60),
            'pages' => $this->lista($pack, 'pages', 20, 60),
            'modules' => $modulos,
            'requirements' => $this->lista($pack, 'requirements', 6, 200),
            'systems' => $sistemas,
            'design' => [
                'family' => $this->texto($diseno, 'family', 32, 'design.family'),
                'version' => $this->texto($diseno, 'version', 20, 'design.version', obligatorio: false),
                'threejs' => (bool) ($diseno['threejs'] ?? false),
                'photo' => $this->texto($diseno, 'photo', 60, 'design.photo', obligatorio: false),
                'illustration' => $this->texto($diseno, 'illustration', 60, 'design.illustration', obligatorio: false),
            ],
        ]);
    }

    /** @param array<mixed> $datos */
    private function texto(array $datos, string $clave, int $largo, ?string $etiqueta = null, bool $obligatorio = true): string
    {
        $etiqueta ??= $clave;
        $valor = $datos[$clave] ?? null;

        if ($valor === null && ! $obligatorio) {
            return '';
        }

        if (! is_string($valor) || ($obligatorio && trim($valor) === '') || mb_strlen($valor) > $largo) {
            throw new PackRechazado("pack.json: «{$etiqueta}» falta o supera {$largo} caracteres.");
        }

        return trim($valor);
    }

    /**
     * @param  array<mixed>  $datos
     * @return list<string>
     */
    private function lista(array $datos, string $clave, int $maximo, int $largo): array
    {
        $valor = $datos[$clave] ?? [];

        if (! is_array($valor) || ! array_is_list($valor) || count($valor) > $maximo) {
            throw new PackRechazado("pack.json: «{$clave}» no es una lista de hasta {$maximo}.");
        }

        foreach ($valor as $elemento) {
            if (! is_string($elemento) || mb_strlen($elemento) > $largo) {
                throw new PackRechazado("pack.json: «{$clave}» trae un elemento inválido.");
            }
        }

        return array_values(array_map('trim', $valor));
    }

    /** @param array<mixed> $marca */
    private function hex(array $marca, string $clave): string
    {
        $valor = $marca[$clave] ?? null;

        if (! is_string($valor) || preg_match(self::HEX, $valor) !== 1) {
            throw new PackRechazado("pack.json: «brand.{$clave}» no es un color #rrggbb.");
        }

        return strtolower($valor);
    }
}
```

- [ ] **Step 5: Correr y ver verde**

Run: el comando del Step 3. Expected: PASS (1 + 10 casos).

- [ ] **Step 6: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Services/Plantillas/PackRechazado.php app/Services/Plantillas/EsquemaDePack.php tests/Support/PackDePrueba.php tests/Unit/Plantillas/EsquemaDePackTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: esquema de pack.json que falla cerrado y deja solo lo que el portal usa, más un pack de prueba con la forma exacta de los 48 zips reales" -- app/Services/Plantillas/PackRechazado.php app/Services/Plantillas/EsquemaDePack.php tests/Support/PackDePrueba.php tests/Unit/Plantillas/EsquemaDePackTest.php
```

---

### Task 13: `InspectorDeZip` (zip slip, zip bomb, symlinks, cifrado, anidados, GSAP)

**Nivel:** estándar · **Reglas:** skill `auditoria-seguridad` (subida de archivos), `.ai/rules/octane.md` (sin estado entre peticiones), spec §7.2, §13 y Decisiones derivadas 1–2

**Files:**
- Create: `app/Services/Plantillas/InspectorDeZip.php`
- Create: `app/Services/Plantillas/PackInspeccionado.php`
- Test: `tests/Unit/Plantillas/InspectorDeZipTest.php`

**Interfaces:**
- Consumes: `EsquemaDePack`, `PackRechazado` (Tarea 12), `config('plantillas.zip')` (Tarea 1), `SiteTemplate::SLUG_REGEX`.
- Produces: `InspectorDeZip::leerIdentidad(string $rutaZip): array{slug: string, version: string}`; `InspectorDeZip::inspeccionar(string $rutaZip, string $destino, ?string $slugEsperado): PackInspeccionado`; consts `InspectorDeZip::PATRON_GSAP`, `InspectorDeZip::AVISOS = 'assets/THIRD-PARTY-NOTICES.md'`, `InspectorDeZip::IMAGENES_GENERADAS = 'assets/GENERATED-IMAGES.md'`.

**Vector cubierto:** quien suba un zip (super_admin por WireGuard, o un pack comprometido en el lote de 48) no puede escribir fuera del directorio temporal (nunca `extractTo()`, nombres decididos por el servidor), agotar disco o memoria (conteo real por stream, topes y razón), colar un enlace o un archivo cifrado que no se pueda revisar, ni meter JavaScript propio (`.js` omitido; GSAP en html/css rechaza).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Services\Plantillas\InspectorDeZip;
use App\Services\Plantillas\PackRechazado;
use Tests\Support\PackDePrueba;
use Tests\TestCase;

uses(TestCase::class);

function destinoDeInspeccion(): string
{
    return sys_get_temp_dir().'/inspeccion-'.bin2hex(random_bytes(6));
}

/** @param array<string, string> $entradas */
function rechazoDelInspector(array $entradas, ?Closure $ajustar = null, ?string $slug = 'cafeteria'): string
{
    try {
        app(InspectorDeZip::class)->inspeccionar(PackDePrueba::zip($entradas, $ajustar), destinoDeInspeccion(), $slug);
    } catch (PackRechazado $rechazo) {
        return $rechazo->getMessage();
    }

    test()->fail('el inspector debía rechazar el zip');
}

it('acepta un pack como los reales: omite el JavaScript y conserva los avisos', function () {
    $pack = app(InspectorDeZip::class)->inspeccionar(PackDePrueba::zip(PackDePrueba::entradas()), destinoDeInspeccion(), 'cafeteria');

    $omitidos = array_column($pack->omitidos, 'archivo');

    expect($pack->slug)->toBe('cafeteria')
        ->and($pack->version)->toBe('1.0.0')
        ->and(array_keys($pack->archivos))->toContain('pack.json', 'preview-editorial.html', 'assets/photos/coffee-editorial.webp', 'assets/THIRD-PARTY-NOTICES.md')
        ->and($omitidos)->toContain('assets/experience.js', 'assets/experience.js.LEGAL.txt', 'assets/system-runtime.js')
        ->and(array_keys($pack->archivos))->not->toContain('assets/experience.js')
        ->and($pack->sha256)->toHaveLength(64);

    foreach ($pack->archivos as $relativo => $ruta) {
        expect(basename($ruta))->not->toContain('/')->and(file_exists($ruta))->toBeTrue("no se escribió {$relativo}");
    }
});

it('lee la identidad del pack sin extraer nada', function () {
    expect(app(InspectorDeZip::class)->leerIdentidad(PackDePrueba::zip(PackDePrueba::entradas('cafeteria', '1.2.3'))))
        ->toBe(['slug' => 'cafeteria', 'version' => '1.2.3']);
});

it('rechaza cada vector con un mensaje claro', function (Closure $armar, string $fragmento) {
    [$entradas, $ajustar] = $armar(PackDePrueba::entradas());

    expect(rechazoDelInspector($entradas, $ajustar))->toContain($fragmento);
})->with([
    'segmento ..' => [fn (array $e) => [[...$e, 'cafeteria/../malo.md' => 'x'], null], 'inseguro'],
    'ruta absoluta' => [fn (array $e) => [[...$e, '/cafeteria/malo.md' => 'x'], null], 'inseguro'],
    'barra invertida' => [fn (array $e) => [[...$e, 'cafeteria\\malo.md' => 'x'], null], 'inseguro'],
    'enlace simbólico' => [fn (array $e) => [[...$e, 'cafeteria/enlace.md' => '/etc/passwd'], fn (ZipArchive $z) => $z->setExternalAttributesName('cafeteria/enlace.md', ZipArchive::OPSYS_UNIX, 0120777 << 16)], 'enlace simbólico'],
    'entrada cifrada' => [fn (array $e) => [$e, fn (ZipArchive $z) => $z->setEncryptionName('cafeteria/LEEME.md', ZipArchive::EM_AES_256, 'clave')], 'cifrado'],
    'zip anidado' => [fn (array $e) => [[...$e, 'cafeteria/otro.zip' => 'PK'], null], 'comprimido dentro'],
    '201 entradas' => [fn (array $e) => [array_merge($e, array_combine(array_map(fn (int $i): string => "cafeteria/extra/{$i}.md", range(1, 200)), array_fill(0, 200, 'x'))), null], 'más de 200'],
    'razón > 100:1' => [fn (array $e) => [[...$e, 'cafeteria/assets/relleno.css' => str_repeat('a', 2 * 1024 * 1024)], null], 'bomba'],
    'extensión .php' => [fn (array $e) => [[...$e, 'cafeteria/x.php' => '<?php'], null], 'extensión'],
    'GSAP en una vista' => [fn (array $e) => [[...$e, 'cafeteria/preview-boutique.html' => '<html><!-- GreenSock --></html>'], null], 'GSAP'],
    'GSAP en un css' => [fn (array $e) => [[...$e, 'cafeteria/assets/tailwind.css' => '/* ScrollTrigger */'], null], 'GSAP'],
    'sin pack.json' => [fn (array $e) => [array_diff_key($e, ['cafeteria/pack.json' => 1]), null], 'pack.json'],
    'pack.json roto' => [fn (array $e) => [[...$e, 'cafeteria/pack.json' => '{no es json'], null], 'pack.json'],
    'sin avisos de terceros' => [fn (array $e) => [array_diff_key($e, ['cafeteria/assets/THIRD-PARTY-NOTICES.md' => 1]), null], 'THIRD-PARTY-NOTICES'],
    'dos carpetas raíz' => [fn (array $e) => [[...$e, 'otra/LEEME.md' => 'x'], null], 'más de una carpeta'],
    'archivo suelto en la raíz' => [fn (array $e) => [[...$e, 'suelto.md' => 'x'], null], 'carpeta'],
]);

it('rechaza un tamaño real mayor que el declarado', function () {
    $entradas = [...PackDePrueba::entradas(), 'cafeteria/assets/grande.css' => str_repeat('b', 300_000)];
    $ruta = PackDePrueba::zip($entradas, fn (ZipArchive $z) => $z->setCompressionName('cafeteria/assets/grande.css', ZipArchive::CM_STORE));
    PackDePrueba::falsearTamanoDeclarado($ruta, 'cafeteria/assets/grande.css', 10);

    expect(fn () => app(InspectorDeZip::class)->inspeccionar($ruta, destinoDeInspeccion(), 'cafeteria'))->toThrow(PackRechazado::class);
});

it('un zip con otra carpeta raíz que la plantilla se rechaza nombrando las dos y sin escribir nada (Review Focus 4)', function () {
    $destino = destinoDeInspeccion();

    try {
        app(InspectorDeZip::class)->inspeccionar(PackDePrueba::zip(PackDePrueba::entradas('cafeteria-v2')), $destino, 'cafeteria');
        test()->fail('debía rechazar');
    } catch (PackRechazado $rechazo) {
        expect($rechazo->getMessage())->toContain('cafeteria-v2')->toContain('«cafeteria»');
    }

    expect(is_dir($destino))->toBeFalse();
});

it('un archivo que no es zip se rechaza al abrir', function () {
    $ruta = (string) tempnam(sys_get_temp_dir(), 'nozip');
    file_put_contents($ruta, 'esto no es un zip');

    expect(fn () => app(InspectorDeZip::class)->inspeccionar($ruta, destinoDeInspeccion(), null))->toThrow(PackRechazado::class);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run: `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Unit/Plantillas/InspectorDeZipTest.php` (sin base)
Expected: FAIL — `Class "App\Services\Plantillas\InspectorDeZip" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Services/Plantillas/PackInspeccionado.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

/** Lo que dejó el inspector: pack validado y entradas escritas con nombres del servidor. */
final readonly class PackInspeccionado
{
    /**
     * @param  array<string, mixed>  $pack
     * @param  array<string, string>  $archivos  ruta relativa en el pack → ruta absoluta en el temporal
     * @param  list<array{archivo: string, motivo: string}>  $omitidos
     */
    public function __construct(
        public string $slug,
        public string $version,
        public array $pack,
        public array $archivos,
        public array $omitidos,
        public string $sha256,
    ) {}
}
```

`app/Services/Plantillas/InspectorDeZip.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use App\Models\SiteTemplate;
use JsonException;
use RuntimeException;
use ZipArchive;

/**
 * Inspecciona un pack de plantilla sin confiar en nada de lo que declara
 * (spec §7.2). Falla cerrado. Nunca `extractTo()`: cada entrada se lee por
 * stream contando los bytes REALES y se escribe con un nombre que decide el
 * servidor. Los `.js` del pack se omiten (decisión derivada 1): el JavaScript
 * de la vista lo pone el portal.
 */
final class InspectorDeZip
{
    public const string PATRON_GSAP = '/GreenSock|gsap\.com|ScrollTrigger|gsap-core/i';

    public const string AVISOS = 'assets/THIRD-PARTY-NOTICES.md';

    public const string IMAGENES_GENERADAS = 'assets/GENERATED-IMAGES.md';

    private const array PERMITIDAS = ['html', 'css', 'json', 'csv', 'md', 'txt', 'webp', 'png', 'jpg'];

    private const array ANIDADAS = ['zip', 'gz', 'tgz', '7z', 'rar', 'tar', 'bz2', 'xz', 'zst'];

    public function __construct(private readonly EsquemaDePack $esquema) {}

    /**
     * Slug y versión del pack, sin extraer nada (para la idempotencia antes de encolar).
     *
     * @return array{slug: string, version: string}
     *
     * @throws PackRechazado
     */
    public function leerIdentidad(string $rutaZip): array
    {
        $zip = $this->abrir($rutaZip);

        try {
            $prefijo = $this->prefijoUnico($zip);
            $indice = $zip->locateName($prefijo.'/pack.json');

            if ($indice === false) {
                throw new PackRechazado('El zip no trae pack.json.');
            }

            $pack = $this->esquema->validar($this->decodificarPack($this->leerEntrada($zip, $indice, (int) config('plantillas.zip.max_pack_json'))));

            if ($pack['id'] !== $prefijo) {
                throw new PackRechazado("El pack.json dice «{$pack['id']}» y la carpeta del zip es «{$prefijo}».");
            }

            return ['slug' => (string) $pack['id'], 'version' => (string) $pack['version']];
        } finally {
            $zip->close();
        }
    }

    /** @throws PackRechazado */
    public function inspeccionar(string $rutaZip, string $destino, ?string $slugEsperado): PackInspeccionado
    {
        /** @var array{max_entradas: int, max_bytes_por_entrada: int, max_bytes_total: int, max_razon: int, umbral_razon_bytes: int, max_pack_json: int} $limites */
        $limites = config('plantillas.zip');
        $zip = $this->abrir($rutaZip);

        try {
            if ($zip->numFiles > $limites['max_entradas']) {
                throw new PackRechazado("El zip trae más de {$limites['max_entradas']} entradas.");
            }

            $prefijo = $this->prefijoUnico($zip);

            if ($slugEsperado !== null && $prefijo !== $slugEsperado) {
                throw new PackRechazado("El zip es de «{$prefijo}» y la plantilla es «{$slugEsperado}».");
            }

            if (! is_dir($destino) && ! mkdir($destino, 0700, true) && ! is_dir($destino)) {
                throw new RuntimeException('No se pudo crear el directorio temporal de inspección.');
            }

            $archivos = [];
            $omitidos = [];
            $total = 0;

            for ($i = 0; $i < $zip->numFiles; $i++) {
                $estado = $zip->statIndex($i, ZipArchive::FL_ENC_RAW);

                if ($estado === false) {
                    throw new PackRechazado('El zip tiene una entrada ilegible.');
                }

                $nombre = (string) $estado['name'];

                if (str_ends_with($nombre, '/')) {
                    continue;
                }

                $relativo = substr($nombre, strlen($prefijo) + 1);

                if ((int) ($estado['encryption_method'] ?? 0) !== 0) {
                    throw new PackRechazado("«{$relativo}» viene cifrado y no se puede revisar.");
                }

                if ($this->esEnlace($zip, $i)) {
                    throw new PackRechazado("«{$relativo}» es un enlace simbólico.");
                }

                $extension = strtolower(pathinfo($relativo, PATHINFO_EXTENSION));

                if (in_array($extension, self::ANIDADAS, true)) {
                    throw new PackRechazado("«{$relativo}» es un archivo comprimido dentro del zip.");
                }

                if ($extension === 'js' || str_ends_with(strtolower($relativo), '.js.legal.txt')) {
                    $omitidos[] = ['archivo' => $relativo, 'motivo' => 'JavaScript del pack: lo reemplaza el runtime del portal (experience.js trae GSAP).'];

                    continue;
                }

                if (! in_array($extension, self::PERMITIDAS, true)) {
                    throw new PackRechazado("«{$relativo}» tiene una extensión que no se acepta.");
                }

                $declarado = (int) $estado['size'];
                $comprimido = (int) $estado['comp_size'];

                if ($declarado > $limites['max_bytes_por_entrada']) {
                    throw new PackRechazado("«{$relativo}» supera los 15 MB.");
                }

                if ($declarado >= $limites['umbral_razon_bytes'] && ($comprimido === 0 || $declarado / $comprimido > $limites['max_razon'])) {
                    throw new PackRechazado("«{$relativo}» se comprime demasiado: parece una bomba de descompresión.");
                }

                $contenido = $this->leerEntrada($zip, $i, $declarado);
                $total += strlen($contenido);

                if ($total > $limites['max_bytes_total']) {
                    throw new PackRechazado('El zip supera los 60 MB descomprimido.');
                }

                if ($relativo !== self::AVISOS && preg_match(self::PATRON_GSAP, $contenido) === 1) {
                    if (in_array($extension, ['html', 'css'], true)) {
                        throw new PackRechazado("«{$relativo}» trae GSAP: no se acepta (sitio-publico.md).");
                    }

                    $omitidos[] = ['archivo' => $relativo, 'motivo' => 'Menciona o trae GSAP.'];

                    continue;
                }

                $ruta = $destino.'/'.hash('sha256', $relativo).'.'.$extension;
                file_put_contents($ruta, $contenido);
                $archivos[$relativo] = $ruta;
            }

            if (! isset($archivos['pack.json'])) {
                throw new PackRechazado('El zip no trae pack.json.');
            }

            if ((int) filesize($archivos['pack.json']) > $limites['max_pack_json']) {
                throw new PackRechazado('pack.json supera los 64 KB.');
            }

            if (! isset($archivos[self::AVISOS])) {
                throw new PackRechazado('Falta assets/THIRD-PARTY-NOTICES.md: sin avisos de terceros no se publica nada.');
            }

            $pack = $this->esquema->validar($this->decodificarPack((string) file_get_contents($archivos['pack.json'])));

            if ($pack['id'] !== $prefijo) {
                throw new PackRechazado("El pack.json dice «{$pack['id']}» y la carpeta del zip es «{$prefijo}».");
            }

            return new PackInspeccionado((string) $pack['id'], (string) $pack['version'], $pack, $archivos, $omitidos, (string) hash_file('sha256', $rutaZip));
        } finally {
            $zip->close();
        }
    }

    private function abrir(string $ruta): ZipArchive
    {
        $zip = new ZipArchive;

        if (! is_file($ruta) || $zip->open($ruta, ZipArchive::RDONLY | ZipArchive::CHECKCONS) !== true) {
            throw new PackRechazado('El archivo no es un zip válido o está dañado.');
        }

        return $zip;
    }

    /** Todas las entradas bajo una sola carpeta `<slug>/`, con nombres seguros. */
    private function prefijoUnico(ZipArchive $zip): string
    {
        $prefijo = null;

        for ($i = 0; $i < $zip->numFiles; $i++) {
            $estado = $zip->statIndex($i, ZipArchive::FL_ENC_RAW);
            $nombre = $estado === false ? '' : (string) $estado['name'];
            $this->validarNombre($nombre);

            if (! str_contains($nombre, '/')) {
                throw new PackRechazado('Todas las entradas van dentro de una carpeta <slug>/.');
            }

            $primero = explode('/', $nombre, 2)[0];
            $prefijo ??= $primero;

            if ($primero !== $prefijo) {
                throw new PackRechazado('El zip mezcla más de una carpeta raíz.');
            }
        }

        if ($prefijo === null || preg_match(SiteTemplate::SLUG_REGEX, $prefijo) !== 1) {
            throw new PackRechazado('La carpeta raíz del zip no es un slug válido.');
        }

        return $prefijo;
    }

    private function validarNombre(string $nombre): void
    {
        $inseguro = $nombre === '' || strlen($nombre) > 255 || ! mb_check_encoding($nombre, 'UTF-8')
            || str_contains($nombre, "\0") || str_contains($nombre, '\\') || str_contains($nombre, ':')
            || str_starts_with($nombre, '/');

        foreach (explode('/', rtrim($nombre, '/')) as $segmento) {
            $inseguro = $inseguro || $segmento === '' || $segmento === '.' || $segmento === '..';
        }

        if ($inseguro) {
            throw new PackRechazado('El zip trae un nombre de archivo inseguro.');
        }
    }

    private function esEnlace(ZipArchive $zip, int $indice): bool
    {
        $sistema = 0;
        $atributos = 0;

        if (! $zip->getExternalAttributesIndex($indice, $sistema, $atributos)) {
            return false;
        }

        return $sistema === ZipArchive::OPSYS_UNIX && (($atributos >> 16) & 0170000) === 0120000;
    }

    /** Lee la entrada contando bytes reales; más de lo declarado = rechazo. */
    private function leerEntrada(ZipArchive $zip, int $indice, int $tope): string
    {
        $flujo = $zip->getStreamIndex($indice);

        if ($flujo === false) {
            throw new PackRechazado('No se pudo leer una entrada del zip.');
        }

        $contenido = '';

        try {
            while (! feof($flujo)) {
                $trozo = fread($flujo, 65536);

                if ($trozo === false) {
                    throw new PackRechazado('No se pudo leer una entrada del zip.');
                }

                $contenido .= $trozo;

                if (strlen($contenido) > $tope) {
                    throw new PackRechazado('Una entrada del zip es más grande de lo que declara.');
                }
            }
        } finally {
            fclose($flujo);
        }

        return $contenido;
    }

    /** @return array<mixed> */
    private function decodificarPack(string $json): array
    {
        try {
            $datos = json_decode($json, true, 16, JSON_THROW_ON_ERROR);
        } catch (JsonException) {
            throw new PackRechazado('pack.json no es un JSON válido (o anida demasiado).');
        }

        if (! is_array($datos)) {
            throw new PackRechazado('pack.json no es un objeto.');
        }

        return $datos;
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run: el comando del Step 2. Expected: PASS (2 + 16 + 3 casos). Si el caso «entrada cifrada» falla porque la libzip local no cifra, se anota y se corre en el contenedor (`tools/dev/test-aislado.sh plantillas tests/Unit/Plantillas/InspectorDeZipTest.php`), donde la extensión `zip` trae cifrado AES.

- [ ] **Step 5: Probar contra un zip real (orquestador, fuera del repo)**

Extraer `~/Dev/hefesto-studio-docker.zip` en `$TMPDIR/hefesto-zip/` (nunca dentro del repo) y correr:

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan tinker --execute 'print_r(array_column(app(App\Services\Plantillas\InspectorDeZip::class)->inspeccionar(getenv("TMPDIR")."/hefesto-zip/hefesto-studio/dist/plantillas/downloads/cafeteria.zip", getenv("TMPDIR")."/insp-cafe", "cafeteria")->omitidos, "archivo"));'
```

Expected: imprime `assets/experience.js`, `assets/experience.js.LEGAL.txt`, `assets/system-runtime.js`; sin excepción.

- [ ] **Step 6: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Services/Plantillas/InspectorDeZip.php app/Services/Plantillas/PackInspeccionado.php tests/Unit/Plantillas/InspectorDeZipTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: inspector de zip que nunca extrae a ciegas, cuenta bytes reales y rechaza slip, bombas, enlaces, cifrado, anidados y GSAP, porque un pack termina servido en el dominio principal" -- app/Services/Plantillas/InspectorDeZip.php app/Services/Plantillas/PackInspeccionado.php tests/Unit/Plantillas/InspectorDeZipTest.php
```

---

### Task 14: `NormalizadorDeVistaPrevia` (primera capa contra el HTML del pack)

**Nivel:** estándar · **Reglas:** skill `auditoria-seguridad` (XSS almacenado), `.ai/rules/cabeceras-y-csp.md`, spec §9.2 y Decisión derivada 3

**Files:**
- Create: `app/Services/Plantillas/NormalizadorDeVistaPrevia.php`
- Create: `app/Services/Plantillas/VistaNormalizada.php`
- Test: `tests/Unit/Plantillas/NormalizadorDeVistaPreviaTest.php`

**Interfaces:**
- Consumes: `VistaDePlantilla` (Tarea 2), `PackRechazado` (Tarea 12), `Tests\Support\PackDePrueba::vista()`.
- Produces: `NormalizadorDeVistaPrevia::normalizar(string $html, VistaDePlantilla $vista): VistaNormalizada`; `sanearCss(string $css): string`; `static marcaCss(array $variables): string`; consts `TOKEN_RECURSO = '__HEFESTO_RECURSO__'` y `TOKEN_RUNTIME = '<!--__HEFESTO_RUNTIME__-->'` (los reemplaza `DocumentoDeVistaPrevia` en la Tarea 26).

**Vector cubierto:** XSS almacenado en el HTML que trajo otra herramienta. Primera capa: no queda ningún guion, manejador `on*`, URL ejecutable o externa, marco, formulario que envíe, `<base>` ni `<meta http-equiv>`. La segunda capa (CSP en sandbox de origen opaco) llega en la Tarea 26.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Enums\VistaDePlantilla;
use App\Services\Plantillas\NormalizadorDeVistaPrevia;
use App\Services\Plantillas\PackRechazado;
use Tests\Support\PackDePrueba;
use Tests\TestCase;

uses(TestCase::class);

function vistaNormalizada(?string $html = null): App\Services\Plantillas\VistaNormalizada
{
    return app(NormalizadorDeVistaPrevia::class)->normalizar($html ?? PackDePrueba::vista(), VistaDePlantilla::Editorial);
}

it('no deja guiones, manejadores, marcos, base ni meta http-equiv', function () {
    $html = vistaNormalizada()->html;

    expect($html)->not->toContain('experience.js')
        ->and(preg_match('/<script\b/i', $html))->toBe(0)
        ->and(preg_match('/\son[a-z]+\s*=/i', $html))->toBe(0)
        ->and($html)->not->toContain('javascript:')
        ->and($html)->not->toContain('<iframe')
        ->and($html)->not->toContain('<object')
        ->and($html)->not->toContain('<embed')
        ->and($html)->not->toContain('<base')
        ->and($html)->not->toContain('http-equiv');
});

it('no deja ninguna URL absoluta en atributos y apunta lo propio a los recursos de la versión', function () {
    $html = vistaNormalizada()->html;

    expect($html)->not->toContain('malo.example')
        ->and($html)->not->toContain('cdn.example')
        ->and($html)->toContain('__HEFESTO_RECURSO__/coffee-editorial.webp')
        ->and($html)->toContain('__HEFESTO_RECURSO__/tailwind.css')
        ->and($html)->toContain('href="#explorar"')
        ->and($html)->toContain('src="data:image/png;base64,iVBORw0KGgo="')
        ->and($html)->not->toContain('?v=4.1.0');
});

it('el formulario de demostración pierde a dónde y cómo enviar', function () {
    $html = vistaNormalizada()->html;

    expect($html)->toContain('<form id="enquiry">')
        ->and($html)->not->toContain('formaction')
        ->and($html)->not->toContain('method=');
});

it('saca el <style> en línea a una hoja y el estilo de marca a variables', function () {
    $vista = vistaNormalizada();

    expect($vista->html)->not->toContain('<style')
        ->and($vista->html)->not->toContain('style=')
        ->and($vista->html)->toContain('data-marca')
        ->and($vista->html)->toContain('__HEFESTO_RECURSO__/estilo-editorial.css')
        ->and($vista->html)->toContain('__HEFESTO_RECURSO__/marca.css')
        ->and($vista->html)->toContain(NormalizadorDeVistaPrevia::TOKEN_RUNTIME)
        ->and($vista->html)->toContain('Demostración: nada de lo que escribas aquí se envía.')
        ->and($vista->css)->toContain('background:var(--paper)')
        ->and($vista->css)->not->toContain('malo.example')
        ->and($vista->css)->not->toContain('@import')
        ->and($vista->css)->toContain('url("__HEFESTO_RECURSO__/coffee.webp")')
        ->and($vista->variables)->toBe(['--accent' => '#773922', '--paper' => '#f3ebde', '--ink' => '#25281f', '--on-accent' => '#ffffff']);
});

it('ninguna regla del pack deja oculto lo que GSAP revelaba', function () {
    expect(vistaNormalizada()->css)->not->toContain('data-reveal')
        ->and(vistaNormalizada()->html)->toContain('<section data-reveal');
});

it('rechaza un color de marca que no es hex', function () {
    vistaNormalizada(PackDePrueba::vista(acento: 'red;background:url(https://malo.example)'));
})->throws(PackRechazado::class);

it('sanea CSS suelto: deja fuentes y SVG en data:, quita lo externo', function () {
    $css = app(NormalizadorDeVistaPrevia::class)->sanearCss(
        '@font-face{src:url(data:font/woff2;base64,AAAA)}.i{background:url("data:image/svg+xml,%3Csvg%3E%3C/svg%3E")}.x{background:url(//malo.example/a.png)}.y{width:expression(alert(1))}'
    );

    expect($css)->toContain('url("data:font/woff2;base64,AAAA")')
        ->and($css)->toContain('data:image/svg+xml,%3Csvg%3E%3C/svg%3E')
        ->and($css)->not->toContain('malo.example')
        ->and($css)->not->toContain('expression(');
});

it('la hoja de marca usa solo los hex validados y anima con CSS, no con GSAP', function () {
    $css = NormalizadorDeVistaPrevia::marcaCss(['--accent' => '#773922', '--paper' => '#f3ebde']);

    expect($css)->toContain('[data-marca]{--accent:#773922;--paper:#f3ebde}')
        ->and($css)->toContain('animation-timeline:view()')
        ->and($css)->toContain('prefers-reduced-motion: no-preference');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run: `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Unit/Plantillas/NormalizadorDeVistaPreviaTest.php` (sin base)
Expected: FAIL — `Class "App\Services\Plantillas\NormalizadorDeVistaPrevia" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Services/Plantillas/VistaNormalizada.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

/** HTML saneado de una vista, su CSS en línea extraído y las variables de marca. */
final readonly class VistaNormalizada
{
    /** @param array<string, string> $variables */
    public function __construct(
        public string $html,
        public string $css,
        public array $variables,
    ) {}
}
```

`app/Services/Plantillas/NormalizadorDeVistaPrevia.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use App\Enums\VistaDePlantilla;
use Dom\Element;
use Dom\HTMLDocument;

/**
 * Primera capa contra el HTML de un pack (spec §9.2): corre al IMPORTAR, no al
 * servir. Parser HTML5 de PHP 8.4 (`Dom\HTMLDocument`), no regex. La segunda
 * capa es la CSP `sandbox allow-scripts` de origen opaco (PoliticaDeVistaPrevia).
 *
 * Las rutas propias se escriben con el token `__HEFESTO_RECURSO__/archivo` y el
 * runtime con `<!--__HEFESTO_RUNTIME__-->`: DocumentoDeVistaPrevia los resuelve
 * al servir (firmados si es un borrador). Así el HTML guardado no depende del
 * slug ni del hash del build.
 */
final class NormalizadorDeVistaPrevia
{
    public const string TOKEN_RECURSO = '__HEFESTO_RECURSO__';

    public const string TOKEN_RUNTIME = '<!--__HEFESTO_RUNTIME__-->';

    private const string ELIMINAR = 'script, iframe, object, embed, base, frame, frameset, applet, portal, meta[http-equiv]';

    private const array ATRIBUTOS_DE_URL = ['href', 'src', 'srcset', 'poster', 'action', 'formaction', 'xlink:href', 'data', 'background', 'ping', 'cite', 'method'];

    private const array VARIABLES_DE_MARCA = ['--accent', '--paper', '--ink', '--on-accent'];

    private const string FOTO = '#^(?:\./)*(?:assets/)?photos/([a-zA-Z0-9-]+)\.(?:webp|png|jpe?g)(?:[?\#].*)?$#';

    /** @throws PackRechazado */
    public function normalizar(string $html, VistaDePlantilla $vista): VistaNormalizada
    {
        $documento = HTMLDocument::createFromString($html, LIBXML_NOERROR);

        foreach ($documento->querySelectorAll(self::ELIMINAR) as $nodo) {
            $nodo->remove();
        }

        $css = '';
        foreach ($documento->querySelectorAll('style') as $estilo) {
            $css .= $estilo->textContent."\n";
            $estilo->remove();
        }

        foreach ($documento->querySelectorAll('link') as $enlace) {
            $hoja = $this->hojaDelPack((string) $enlace->getAttribute('href'));

            if (strtolower((string) $enlace->getAttribute('rel')) !== 'stylesheet' || $hoja === null) {
                $enlace->remove();

                continue;
            }

            foreach (iterator_to_array($enlace->attributes) as $atributo) {
                $enlace->removeAttribute($atributo->name);
            }
            $enlace->setAttribute('rel', 'stylesheet');
            $enlace->setAttribute('href', self::TOKEN_RECURSO.'/'.$hoja);
        }

        $variables = [];

        foreach ($documento->querySelectorAll('*') as $elemento) {
            if ($elemento->localName === 'link') {
                continue;
            }

            foreach (iterator_to_array($elemento->attributes) as $atributo) {
                $nombre = strtolower($atributo->name);

                if (str_starts_with($nombre, 'on')) {
                    $elemento->removeAttribute($atributo->name);

                    continue;
                }

                if ($nombre === 'style') {
                    $variables = [...$variables, ...$this->variablesDeMarca($atributo->value, $elemento)];
                    $elemento->removeAttribute($atributo->name);

                    continue;
                }

                if (! in_array($nombre, self::ATRIBUTOS_DE_URL, true)) {
                    continue;
                }

                $nuevo = match ($nombre) {
                    'href' => $this->href($atributo->value),
                    'src' => $this->src($atributo->value),
                    'srcset' => $this->srcset($atributo->value),
                    default => null,
                };

                if ($nuevo !== null) {
                    $elemento->setAttribute($atributo->name, $nuevo);
                } elseif ($nombre === 'href' && $elemento->localName === 'a') {
                    $elemento->setAttribute('href', '#');
                } else {
                    $elemento->removeAttribute($atributo->name);
                }
            }
        }

        $cabeza = $documento->head;
        $cuerpo = $documento->body;

        if ($cabeza === null || $cuerpo === null) {
            throw new PackRechazado("La vista «{$vista->value}» no tiene head o body.");
        }

        foreach (["estilo-{$vista->value}.css", 'marca.css'] as $hoja) {
            $enlace = $documento->createElement('link');
            $enlace->setAttribute('rel', 'stylesheet');
            $enlace->setAttribute('href', self::TOKEN_RECURSO.'/'.$hoja);
            $cabeza->append($enlace);
        }
        $cabeza->append($documento->createComment('__HEFESTO_RUNTIME__'));

        $aviso = $documento->createElement('div');
        $aviso->setAttribute('class', 'hefesto-demo-aviso');
        $aviso->setAttribute('role', 'note');
        $aviso->textContent = 'Demostración: nada de lo que escribas aquí se envía.';
        $cuerpo->prepend($aviso);

        return new VistaNormalizada($documento->saveHtml(), $this->sanearCss($css), $variables);
    }

    /** CSS del pack sin `@import`, sin `expression()`, sin URLs externas ni reglas que oculten `[data-reveal]`. */
    public function sanearCss(string $css): string
    {
        $css = (string) preg_replace('/@import[^;]*;?/i', '', $css);
        $css = (string) preg_replace('/expression\s*\(/i', 'invalid(', $css);
        $css = (string) preg_replace('/[^{}]*\[data-reveal[^\]]*\][^{}]*\{[^{}]*\}/i', '', $css);

        $saneado = preg_replace_callback('/url\(\s*([\'"]?)(.*?)\1\s*\)/is', function (array $coincidencia): string {
            $url = trim($coincidencia[2]);

            if (preg_match('#^data:(?:font/(?:woff2?|ttf|otf)|application/font-woff2?|image/(?:png|webp|jpeg|gif));base64,[A-Za-z0-9+/=\s]+$#i', $url) === 1) {
                return 'url("'.$url.'")';
            }

            if (preg_match('#^data:image/svg\+xml(?:;charset=utf-?8|;utf8)?,[^"\\\\]*$#i', $url) === 1) {
                return 'url("'.$url.'")';
            }

            if (preg_match(self::FOTO, $url, $foto) === 1) {
                return 'url("'.self::TOKEN_RECURSO.'/'.strtolower($foto[1]).'.webp")';
            }

            return 'none';
        }, $css);

        if ($saneado === null) {
            throw new PackRechazado('El CSS del pack no se pudo sanear.');
        }

        return $saneado;
    }

    /**
     * Hoja de marca de la versión: las cuatro variables (hex ya validados), la
     * franja de demostración y la entrada al hacer scroll SIN GSAP (CSS, con
     * reduced-motion y pausa respetados).
     *
     * @param  array<string, string>  $variables
     */
    public static function marcaCss(array $variables): string
    {
        $declaraciones = [];
        foreach (self::VARIABLES_DE_MARCA as $variable) {
            if (isset($variables[$variable]) && preg_match('/^#[0-9a-f]{6}$/', $variables[$variable]) === 1) {
                $declaraciones[] = $variable.':'.$variables[$variable];
            }
        }

        return '[data-marca]{'.implode(';', $declaraciones)."}\n"
            .".hefesto-demo-aviso{position:sticky;top:0;z-index:2147483647;margin:0;padding:.5rem 1rem;background:#111111;color:#ffffff;font:600 14px/1.4 system-ui,sans-serif;text-align:center}\n"
            ."@supports (animation-timeline: view()){@media (prefers-reduced-motion: no-preference){html:not([data-movimiento=\"pausado\"]) [data-reveal]{animation:hefesto-revelar linear both;animation-timeline:view();animation-range:entry 0 entry 240px}}}\n"
            ."@keyframes hefesto-revelar{from{opacity:.25;translate:0 38px}to{opacity:1;translate:0 0}}\n";
    }

    private function hojaDelPack(string $href): ?string
    {
        $limpio = (string) preg_replace('/[?#].*$/', '', trim($href));

        return preg_match('#^(?:\./)?assets/([a-zA-Z0-9-]+)\.css$#', $limpio, $coincidencia) === 1
            ? strtolower($coincidencia[1]).'.css'
            : null;
    }

    private function href(string $valor): ?string
    {
        $valor = trim($valor);

        if ($valor === '#' || preg_match('/^#[A-Za-z][\w-]*$/', $valor) === 1) {
            return $valor;
        }

        return $this->src($valor);
    }

    private function src(string $valor): ?string
    {
        $valor = trim($valor);

        if (preg_match('#^data:image/(?:png|webp|jpeg|gif);base64,[A-Za-z0-9+/=]+$#', $valor) === 1) {
            return $valor;
        }

        if (preg_match(self::FOTO, $valor, $foto) === 1) {
            return self::TOKEN_RECURSO.'/'.strtolower($foto[1]).'.webp';
        }

        return null;
    }

    private function srcset(string $valor): ?string
    {
        $candidatos = [];

        foreach (explode(',', $valor) as $candidato) {
            $partes = preg_split('/\s+/', trim($candidato)) ?: [];
            $url = $this->src((string) ($partes[0] ?? ''));

            if ($url !== null) {
                $candidatos[] = trim($url.' '.implode(' ', array_slice($partes, 1)));
            }
        }

        return $candidatos === [] ? null : implode(', ', $candidatos);
    }

    /**
     * @return array<string, string>
     *
     * @throws PackRechazado
     */
    private function variablesDeMarca(string $estilo, Element $elemento): array
    {
        preg_match_all('/(--[a-z-]+)\s*:\s*([^;]+)/i', $estilo, $pares, PREG_SET_ORDER);
        $variables = [];

        foreach ($pares as [, $variable, $valor]) {
            $variable = strtolower($variable);

            if (! in_array($variable, self::VARIABLES_DE_MARCA, true)) {
                continue;
            }

            $valor = strtolower(trim($valor));

            if (preg_match('/^#[0-9a-f]{6}$/', $valor) !== 1) {
                throw new PackRechazado("Color de marca inválido en {$variable}: se esperaba #rrggbb.");
            }

            $variables[$variable] = $valor;
        }

        if ($variables !== []) {
            $elemento->setAttribute('data-marca', '');
        }

        return $variables;
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run: el comando del Step 2. Expected: PASS (8 casos).

- [ ] **Step 5: Probar con una vista real (implementador u orquestador)**

Con el zip extraído en `$TMPDIR/hefesto-zip/` (Tarea 13, Step 5):

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan tinker --execute '$v = app(App\Services\Plantillas\NormalizadorDeVistaPrevia::class)->normalizar(file_get_contents(getenv("TMPDIR")."/hefesto-zip/hefesto-studio/dist/plantillas/packs/cafeteria/preview-editorial.html"), App\Enums\VistaDePlantilla::Editorial); echo strlen($v->html), " ", strlen($v->css), " ", json_encode($v->variables), " scripts=", substr_count($v->html, "<script");'
```

Expected: HTML ~17 KB, CSS ~81 KB, las cuatro variables, `scripts=0`.

- [ ] **Step 6: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Services/Plantillas/NormalizadorDeVistaPrevia.php app/Services/Plantillas/VistaNormalizada.php tests/Unit/Plantillas/NormalizadorDeVistaPreviaTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: normalizador DOM de las vistas que quita guiones, manejadores, URLs externas y formularios que envían, y saca el estilo en línea a hojas, como primera capa antes del sandbox" -- app/Services/Plantillas/NormalizadorDeVistaPrevia.php app/Services/Plantillas/VistaNormalizada.php tests/Unit/Plantillas/NormalizadorDeVistaPreviaTest.php
```

---

### Task 15: Pipeline de una versión: disco `plantillas`, registrador idempotente, créditos de fotos y job en cola

**Nivel:** estándar · **Reglas:** `.ai/rules/octane.md` (jobs), `.ai/rules/configuracion.md`, spec §6.4 («Versiones», «Conservación»), §7.3

**Files:**
- Modify: `config/filesystems.php` (disco `plantillas`)
- Create: `app/Services/Plantillas/CreditosDeFotos.php`
- Create: `app/Services/Plantillas/RegistradorDeVersion.php`
- Create: `app/Services/Plantillas/ResultadoDeRegistro.php`
- Create: `app/Jobs/ProcesarVersionDePlantilla.php`
- Test: `tests/Feature/Plantillas/ProcesarVersionDePlantillaTest.php`

**Interfaces:**
- Consumes: `InspectorDeZip`, `NormalizadorDeVistaPrevia`, `ImageReencoder`, modelos y barreras, `PackDePrueba`.
- Produces: disco `plantillas` (`storage/app/private/plantillas`, `serve: false`, `throw: true`); `RegistradorDeVersion::registrar(SiteTemplate, string $rutaZip, string $origen, ?int $usuarioId, bool $enCola = true): ResultadoDeRegistro`; `ResultadoDeRegistro::{CREADA, SIN_CAMBIOS}`; `ProcesarVersionDePlantilla(int $versionId)`; `CreditosDeFotos::leer()`. Estructura en disco: `<carpeta>/origen.zip`, `<carpeta>/vista/<vista>.html`, `<carpeta>/vista/recursos/{estilo-<vista>.css, marca.css, <hoja>.css, <foto>.webp}`, `<carpeta>/blueprints/<sistema>/<archivo>`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\PackRechazado;
use App\Services\Plantillas\RegistradorDeVersion;
use App\Services\Plantillas\ResultadoDeRegistro;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Storage;
use Tests\Support\PackDePrueba;

/** QUEUE_CONNECTION=sync en phpunit.xml: el job corre en línea. */
uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('plantillas');
    $this->plantilla = SiteTemplate::factory()->create(['slug' => 'cafeteria']);
});

it('registra, procesa y deja la versión lista con sus artefactos y como vigente', function () {
    $resultado = app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip(PackDePrueba::entradas()), SiteTemplateVersion::ORIGEN_SUBIDA, null);

    $version = $resultado->version->fresh();
    $carpeta = $version->carpeta();
    $disco = Storage::disk('plantillas');

    expect($resultado->estado)->toBe(ResultadoDeRegistro::CREADA)
        ->and($version->status)->toBe(SiteTemplateVersion::ESTADO_LISTA)
        ->and($version->views_available)->toBe(['editorial', 'boutique', 'directo', 'gestion'])
        ->and(array_column($version->omitted, 'archivo'))->toContain('assets/experience.js')
        ->and($version->pack['items'][0]['price'])->toBeNull()
        ->and($this->plantilla->fresh()->current_version_id)->toBe($version->id);

    foreach (['origen.zip', 'vista/editorial.html', 'vista/recursos/estilo-editorial.css', 'vista/recursos/marca.css', 'vista/recursos/tailwind.css', 'vista/recursos/coffee-editorial.webp', 'blueprints/woocommerce/products.csv'] as $archivo) {
        expect($disco->exists("{$carpeta}/{$archivo}"))->toBeTrue("falta {$archivo}");
    }

    expect($disco->get("{$carpeta}/vista/recursos/marca.css"))->toContain('--accent:#773922');
});

it('lee los créditos: Unsplash con autor y enlace, IA rotulada', function () {
    $version = app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip(PackDePrueba::entradas()), SiteTemplateVersion::ORIGEN_SUBIDA, null)->version->fresh();

    expect($version->photo_credits)->toContain(['archivo' => 'coffee.webp', 'licencia' => 'unsplash', 'credito' => 'Nathan Dumlao', 'url' => 'https://unsplash.com/photos/wl5lJvJhkRM'])
        ->and(collect($version->photo_credits)->firstWhere('archivo', 'coffee-editorial.webp')['licencia'] ?? null)->toBe('ia');
});

it('misma versión y mismo hash no hace nada', function () {
    $zip = PackDePrueba::zip(PackDePrueba::entradas());
    app(RegistradorDeVersion::class)->registrar($this->plantilla, $zip, SiteTemplateVersion::ORIGEN_SUBIDA, null);

    $otra = app(RegistradorDeVersion::class)->registrar($this->plantilla, $zip, SiteTemplateVersion::ORIGEN_SUBIDA, null);

    expect($otra->estado)->toBe(ResultadoDeRegistro::SIN_CAMBIOS)
        ->and(SiteTemplateVersion::query()->count())->toBe(1);
});

it('misma versión con otro contenido se rechaza: la versión es inmutable', function () {
    app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip(PackDePrueba::entradas()), SiteTemplateVersion::ORIGEN_SUBIDA, null);
    $cambiado = [...PackDePrueba::entradas(), 'cafeteria/LEEME.md' => 'otro texto'];

    expect(fn () => app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip($cambiado), SiteTemplateVersion::ORIGEN_SUBIDA, null))
        ->toThrow(PackRechazado::class, 'inmutable');
});

it('una versión nueva de una plantilla publicada queda lista sin reemplazar la vigente', function () {
    $publicada = SiteTemplate::factory()->publicada()->create(['slug' => 'panaderia']);
    $vigente = $publicada->current_version_id;

    app(RegistradorDeVersion::class)->registrar($publicada, PackDePrueba::zip(PackDePrueba::entradas('panaderia', '2.0.0')), SiteTemplateVersion::ORIGEN_SUBIDA, null);

    expect($publicada->fresh()->current_version_id)->toBe($vigente)
        ->and($publicada->versions()->where('version', '2.0.0')->value('status'))->toBe(SiteTemplateVersion::ESTADO_LISTA);
});

it('un pack que falla en el job queda rechazado con motivo y sin artefactos a medias', function () {
    $roto = [...PackDePrueba::entradas(), 'cafeteria/preview-editorial.html' => str_replace('#773922', 'red', PackDePrueba::vista())];

    $version = app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip($roto), SiteTemplateVersion::ORIGEN_SUBIDA, null)->version->fresh();

    expect($version->status)->toBe(SiteTemplateVersion::ESTADO_RECHAZADA)
        ->and($version->rejection_reason)->toContain('Color de marca')
        ->and(Storage::disk('plantillas')->exists($version->carpeta().'/vista'))->toBeFalse()
        ->and(Storage::disk('plantillas')->exists($version->carpeta().'/origen.zip'))->toBeTrue();
});

it('un pack sin preview-boutique queda listo sin ese estilo (Review Focus 1)', function () {
    $sinBoutique = array_diff_key(PackDePrueba::entradas(), ['cafeteria/preview-boutique.html' => 1]);

    $version = app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip($sinBoutique), SiteTemplateVersion::ORIGEN_SUBIDA, null)->version->fresh();

    expect($version->status)->toBe(SiteTemplateVersion::ESTADO_LISTA)
        ->and($version->views_available)->not->toContain('boutique')
        ->and(Storage::disk('plantillas')->exists($version->carpeta().'/vista/boutique.html'))->toBeFalse();
});

it('dos registros simultáneos de la misma versión terminan en PackRechazado, no en un error SQL (Review Focus 2)', function () {
    Event::listen('eloquent.creating: '.SiteTemplateVersion::class, function (SiteTemplateVersion $version): void {
        if (DB::table('site_template_versions')->where('version', $version->version)->doesntExist()) {
            DB::table('site_template_versions')->insert([
                'uuid' => (string) Illuminate\Support\Str::uuid(), 'site_template_id' => $version->site_template_id,
                'version' => $version->version, 'source_sha256' => str_repeat('c', 64), 'source_kind' => SiteTemplateVersion::ORIGEN_SUBIDA,
                'status' => SiteTemplateVersion::ESTADO_PROCESANDO, 'created_at' => now(), 'updated_at' => now(),
            ]);
        }
    });

    expect(fn () => app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip(PackDePrueba::entradas()), SiteTemplateVersion::ORIGEN_SUBIDA, null))
        ->toThrow(PackRechazado::class, 'ya se está registrando');
});

it('el zip de otra plantilla se rechaza antes de guardar nada', function () {
    expect(fn () => app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip(PackDePrueba::entradas('peluqueria')), SiteTemplateVersion::ORIGEN_SUBIDA, null))
        ->toThrow(PackRechazado::class);

    expect(SiteTemplateVersion::query()->count())->toBe(0);
});

it('el disco plantillas es privado y entra en los respaldos', function () {
    expect(config('filesystems.disks.plantillas.root'))->toBe(storage_path('app/private/plantillas'))
        ->and(config('filesystems.disks.plantillas.serve'))->toBeFalse()
        ->and(config('filesystems.disks.plantillas.throw'))->toBeTrue()
        ->and(config('backup.backup.source.files.include'))->toContain(base_path());

    foreach ((array) config('backup.backup.source.files.exclude') as $excluido) {
        expect(str_starts_with(storage_path('app/private/plantillas'), rtrim((string) $excluido, '/').'/'))->toBeFalse("los respaldos excluyen {$excluido}, que contiene las plantillas");
    }
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ProcesarVersionDePlantillaTest.php`
Expected: FAIL — `Disk [plantillas] does not have a configured driver` / clase no encontrada.

- [ ] **Step 3: Implementación mínima**

En `config/filesystems.php`, después del disco `uploads`:

```php
        // Plantillas (spec 2026-10-10 §6.4): origen.zip (evidencia, nunca se
        // sirve), vistas saneadas y descargable. Privado como «uploads»; entra en
        // los respaldos porque vive bajo base_path() (config/backup.php).
        'plantillas' => [
            'driver' => 'local',
            'root' => storage_path('app/private/plantillas'),
            'visibility' => 'private',
            'serve' => false,
            'throw' => true,
            'report' => false,
        ],
```

`app/Services/Plantillas/ResultadoDeRegistro.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use App\Models\SiteTemplateVersion;

/** Qué hizo el registrador con un zip: versión nueva o «sin cambios». */
final readonly class ResultadoDeRegistro
{
    public const string CREADA = 'creada';

    public const string SIN_CAMBIOS = 'sin_cambios';

    public function __construct(
        public string $estado,
        public SiteTemplateVersion $version,
    ) {}
}
```

`app/Services/Plantillas/CreditosDeFotos.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

/**
 * Créditos de las fotos de un pack: Unsplash desde THIRD-PARTY-NOTICES.md
 * (sección «Fotografías — Unsplash», líneas «- archivo.webp — Autor: URL») e
 * imágenes IA desde GENERATED-IMAGES.md (encabezados «## nombre»). Se usan en la
 * ficha y en LICENCIAS-DE-TERCEROS.md (spec §10.1). El nombre se pasa a .webp
 * porque las fotos se re-codifican.
 */
final class CreditosDeFotos
{
    /** @return list<array{archivo: string, licencia: string, credito: string, url: string|null}> */
    public function leer(string $avisos, ?string $generadas): array
    {
        $creditos = [];
        $seccion = '';

        foreach (preg_split('/\R/u', $avisos) ?: [] as $linea) {
            $linea = trim($linea);

            if (preg_match('/^##\s+(.+)$/u', $linea, $titulo) === 1) {
                $seccion = mb_strtolower($titulo[1]);

                continue;
            }

            if (str_contains($seccion, 'unsplash')
                && preg_match('/^-\s+([A-Za-z0-9-]+)\.(?:webp|png|jpe?g)\s+[—–-]\s+(.+?):\s+(https:\/\/unsplash\.com\/\S+)$/u', $linea, $foto) === 1) {
                $creditos[] = ['archivo' => strtolower($foto[1]).'.webp', 'licencia' => 'unsplash', 'credito' => mb_substr(trim($foto[2]), 0, 200), 'url' => $foto[3]];
            }
        }

        foreach (preg_split('/\R/u', (string) $generadas) ?: [] as $linea) {
            if (preg_match('/^##\s+([a-z0-9-]+)\s*$/', trim($linea), $imagen) === 1) {
                $creditos[] = ['archivo' => $imagen[1].'.webp', 'licencia' => 'ia', 'credito' => 'Imagen generada con IA (concepto ficticio)', 'url' => null];
            }
        }

        return $creditos;
    }
}
```

`app/Services/Plantillas/RegistradorDeVersion.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use App\Jobs\ProcesarVersionDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Http\File;
use Illuminate\Support\Facades\Storage;

/**
 * La ÚNICA puerta para crear una versión: la usan el panel y
 * `plantillas:importar` (spec §6.4). Idempotente por (slug, versión, sha256):
 * mismo hash → «sin cambios»; mismo número con otro hash → rechazo (una
 * versión es inmutable); número nuevo → versión `processing` + job.
 */
final class RegistradorDeVersion
{
    public function __construct(private readonly InspectorDeZip $inspector) {}

    /** @throws PackRechazado */
    public function registrar(SiteTemplate $plantilla, string $rutaZip, string $origen, ?int $usuarioId, bool $enCola = true): ResultadoDeRegistro
    {
        ['slug' => $slug, 'version' => $numero] = $this->inspector->leerIdentidad($rutaZip);

        if ($slug !== $plantilla->slug) {
            throw new PackRechazado("El zip es de «{$slug}» y la plantilla es «{$plantilla->slug}».");
        }

        $sha = (string) hash_file('sha256', $rutaZip);
        $existente = $plantilla->versions()->where('version', $numero)->first();

        if ($existente !== null) {
            if ($existente->source_sha256 === $sha) {
                return new ResultadoDeRegistro(ResultadoDeRegistro::SIN_CAMBIOS, $existente);
            }

            throw new PackRechazado("La versión {$numero} ya existe con otro contenido: una versión es inmutable, sube el número de versión del pack.");
        }

        try {
            $version = $plantilla->versions()->create([
                'version' => $numero,
                'source_sha256' => $sha,
                'source_kind' => $origen,
                'status' => SiteTemplateVersion::ESTADO_PROCESANDO,
                'pack' => [],
                'views_available' => [],
                'omitted' => [],
                'photo_credits' => [],
                'imported_by_user_id' => $usuarioId,
            ]);
        } catch (UniqueConstraintViolationException) {
            throw new PackRechazado("La versión {$numero} ya se está registrando o acaba de registrarse: revisa la lista de versiones.");
        }

        $version->setRelation('template', $plantilla);
        Storage::disk(SiteTemplateVersion::DISCO)->putFileAs($version->carpeta(), new File($rutaZip), 'origen.zip');

        $enCola
            ? ProcesarVersionDePlantilla::dispatch($version->id)
            : ProcesarVersionDePlantilla::dispatchSync($version->id);

        return new ResultadoDeRegistro(ResultadoDeRegistro::CREADA, $version->refresh());
    }
}
```

`app/Jobs/ProcesarVersionDePlantilla.php`:

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Enums\VistaDePlantilla;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\CreditosDeFotos;
use App\Services\Plantillas\InspectorDeZip;
use App\Services\Plantillas\NormalizadorDeVistaPrevia;
use App\Services\Plantillas\PackInspeccionado;
use App\Services\Plantillas\PackRechazado;
use App\Services\Uploads\ImageReencoder;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\Middleware\WithoutOverlapping;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Throwable;

/**
 * Procesa una versión `processing` (spec §7.3): inspecciona → normaliza vistas
 * → sanea CSS → re-codifica fotos → copia blueprints → marca.css → `ready`.
 * Cualquier fallo la deja `rejected` con motivo y borra los artefactos a medias.
 * Un solo intento: reprocesar es subir de nuevo. Registro solo con uuids.
 */
final class ProcesarVersionDePlantilla implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;

    public int $tries = 1;

    /** Menor que el retry_after (90 s) de la cola, como GenerarVariantesDeLogo. */
    public int $timeout = 80;

    public function __construct(public readonly int $versionId) {}

    /** @return list<object> */
    public function middleware(): array
    {
        $plantilla = (int) SiteTemplateVersion::query()->whereKey($this->versionId)->value('site_template_id');

        return [(new WithoutOverlapping("plantilla-{$plantilla}"))->expireAfter(120)];
    }

    public function handle(InspectorDeZip $inspector, NormalizadorDeVistaPrevia $normalizador, ImageReencoder $reencoder, CreditosDeFotos $creditos): void
    {
        $version = SiteTemplateVersion::query()->with('template')->find($this->versionId);

        if ($version === null || $version->status !== SiteTemplateVersion::ESTADO_PROCESANDO) {
            return;
        }

        $disco = Storage::disk(SiteTemplateVersion::DISCO);
        $carpeta = $version->carpeta();
        $temporal = storage_path('app/tmp/plantillas/'.Str::uuid());

        try {
            $pack = $inspector->inspeccionar($disco->path("{$carpeta}/origen.zip"), $temporal, $version->template->slug);

            if ($pack->version !== $version->version) {
                throw new PackRechazado('La versión del pack.json no coincide con la registrada.');
            }

            $omitidos = $pack->omitidos;
            $vistas = [];
            $variables = [];

            foreach (VistaDePlantilla::cases() as $vista) {
                $ruta = $pack->archivos[$vista->archivoDelPack()] ?? null;

                if ($ruta === null) {
                    continue;
                }

                $normalizada = $normalizador->normalizar((string) file_get_contents($ruta), $vista);
                $disco->put("{$carpeta}/vista/{$vista->value}.html", $normalizada->html);
                $disco->put("{$carpeta}/vista/recursos/estilo-{$vista->value}.css", $normalizada->css);
                $variables = $variables === [] ? $normalizada->variables : $variables;
                $vistas[] = $vista->value;
            }

            if ($vistas === []) {
                throw new PackRechazado('El pack no trae ninguna vista previa.');
            }

            $omitidos = [...$omitidos, ...$this->copiarRecursos($pack, $disco, $carpeta, $normalizador, $reencoder)];

            $disco->put("{$carpeta}/vista/recursos/marca.css", NormalizadorDeVistaPrevia::marcaCss(
                $variables !== [] ? $variables : ['--accent' => (string) $pack->pack['brand']['primary'], '--paper' => (string) $pack->pack['brand']['secondary']],
            ));

            if (($pack->pack['design']['threejs'] ?? false) === true) {
                $omitidos[] = ['archivo' => 'escena 3D', 'motivo' => 'Escena three.js omitida en esta fase (D8).'];
            }

            $creditosDeFotos = $creditos->leer(
                (string) file_get_contents($pack->archivos[InspectorDeZip::AVISOS]),
                isset($pack->archivos[InspectorDeZip::IMAGENES_GENERADAS]) ? (string) file_get_contents($pack->archivos[InspectorDeZip::IMAGENES_GENERADAS]) : null,
            );

            DB::transaction(function () use ($version, $pack, $vistas, $omitidos, $creditosDeFotos): void {
                $version->forceFill([
                    'status' => SiteTemplateVersion::ESTADO_LISTA,
                    'pack' => $pack->pack,
                    'views_available' => $vistas,
                    'omitted' => $omitidos,
                    'photo_credits' => $creditosDeFotos,
                    'rejection_reason' => null,
                ])->save();

                // Nunca publicada → la versión nueva pasa a ser la vigente (§6.4).
                if (! $version->template->fuePublicada()) {
                    $version->template->forceFill(['current_version_id' => $version->id])->save();
                }
            });
        } catch (PackRechazado $rechazo) {
            $this->rechazar($version, $disco, $carpeta, $rechazo->getMessage());
        } catch (Throwable $error) {
            Log::error('plantillas.version.error', ['version' => $version->uuid, 'clase' => $error::class]);
            $this->rechazar($version, $disco, $carpeta, 'Error interno al procesar el pack (detalle en el registro con el uuid de la versión).');
        } finally {
            File::deleteDirectory($temporal);
        }
    }

    /**
     * CSS del pack (saneado), fotos (re-codificadas a webp, fuera EXIF y lo
     * escondido) y blueprints por sistema.
     *
     * @return list<array{archivo: string, motivo: string}>
     */
    private function copiarRecursos(PackInspeccionado $pack, Filesystem $disco, string $carpeta, NormalizadorDeVistaPrevia $normalizador, ImageReencoder $reencoder): array
    {
        $omitidos = [];

        foreach ($pack->archivos as $relativo => $ruta) {
            if (preg_match('#^assets/([a-z0-9-]+)\.css$#', $relativo, $hoja) === 1) {
                if ($hoja[1] === 'marca' || str_starts_with($hoja[1], 'estilo-')) {
                    $omitidos[] = ['archivo' => $relativo, 'motivo' => 'Nombre reservado por el portal.'];

                    continue;
                }

                $disco->put("{$carpeta}/vista/recursos/{$hoja[1]}.css", $normalizador->sanearCss((string) file_get_contents($ruta)));
            } elseif (preg_match('#^assets/photos/([a-z0-9-]+)\.(?:webp|png|jpg)$#', strtolower($relativo), $foto) === 1) {
                $dimensiones = @getimagesize($ruta);

                if ($dimensiones === false || $dimensiones[0] * $dimensiones[1] > 16_000_000) {
                    throw new PackRechazado("«{$relativo}» no es una imagen válida o es demasiado grande en píxeles.");
                }

                $disco->put("{$carpeta}/vista/recursos/{$foto[1]}.webp", $reencoder->reencode($ruta, 'image/webp'));
            } elseif (preg_match('#^(wordpress|woocommerce|odoo|chatwoot|invoiceninja|whatsapp)/[A-Za-z0-9._-]+$#', $relativo) === 1) {
                $disco->put("{$carpeta}/blueprints/{$relativo}", (string) file_get_contents($ruta));
            }
        }

        return $omitidos;
    }

    private function rechazar(SiteTemplateVersion $version, Filesystem $disco, string $carpeta, string $motivo): void
    {
        $disco->deleteDirectory("{$carpeta}/vista");
        $disco->deleteDirectory("{$carpeta}/blueprints");

        $version->forceFill([
            'status' => SiteTemplateVersion::ESTADO_RECHAZADA,
            'rejection_reason' => mb_substr($motivo, 0, 300),
        ])->save();
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS (10 casos). Si el caso del doble registro (Review Focus 2) no dispara la violación de unicidad porque el listener corre después del `INSERT`, cambiar el `Event::listen` del test a `'eloquent.saving: '.SiteTemplateVersion::class` y anotarlo; el código del registrador no cambia.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Services/Plantillas/CreditosDeFotos.php app/Services/Plantillas/RegistradorDeVersion.php app/Services/Plantillas/ResultadoDeRegistro.php app/Jobs/ProcesarVersionDePlantilla.php tests/Feature/Plantillas/ProcesarVersionDePlantillaTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: registrador idempotente y job que procesa la versión en cola, guarda el origen como evidencia en un disco privado y deja rechazada con motivo cualquier versión que falle" -- config/filesystems.php app/Services/Plantillas/CreditosDeFotos.php app/Services/Plantillas/RegistradorDeVersion.php app/Services/Plantillas/ResultadoDeRegistro.php app/Jobs/ProcesarVersionDePlantilla.php tests/Feature/Plantillas/ProcesarVersionDePlantillaTest.php
```

---

### Task 16: Gestor «Versiones» en la ficha: subir zip, estado con sondeo, usar versión y marcar licencias

**Nivel:** estándar · **Reglas:** `CLAUDE.md` (permisos), `.ai/rules/middleware-del-panel.md` (la subida temporal ya tiene su middleware: no se toca), skill `blade-livewire-design`, spec §8.1 y D5

**Files:**
- Create: `app/Filament/Resources/SiteTemplateResource/RelationManagers/VersionsRelationManager.php`
- Modify: `app/Filament/Resources/SiteTemplateResource.php` (`getRelations()`)
- Test: `tests/Feature/Plantillas/GestorDeVersionesTest.php`

**Interfaces:**
- Consumes: `AlmacenDeSubidas::preparar()` con `UploadValidator::PACK_PLANTILLA`, `RegistradorDeVersion`, `SiteTemplate::usarVersion()`, `SiteTemplateVersion::marcarLicenciasRevisadas()`.
- Produces: gestor `VersionsRelationManager` con acciones `subir` (cabecera), `usar`, `licencias` (fila); la Tarea 28 agrega `vista_previa`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Filament\Resources\SiteTemplateResource\Pages\EditSiteTemplate;
use App\Filament\Resources\SiteTemplateResource\RelationManagers\VersionsRelationManager;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Tests\Support\PackDePrueba;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Storage::fake('plantillas');
    Role::findOrCreate('super_admin', 'web');
    $this->cesar = User::factory()->create();
    $this->cesar->assignRole('super_admin');
    $this->plantilla = SiteTemplate::factory()->create(['slug' => 'cafeteria']);
});

function gestorDeVersiones(User $usuario, SiteTemplate $plantilla): Livewire\Features\SupportTesting\Testable
{
    return Livewire::actingAs($usuario)->test(VersionsRelationManager::class, ['ownerRecord' => $plantilla, 'pageClass' => EditSiteTemplate::class]);
}

it('super_admin sube un zip y la versión queda lista', function () {
    $zip = UploadedFile::fake()->createWithContent('cafeteria.zip', (string) file_get_contents(PackDePrueba::zip(PackDePrueba::entradas())));

    gestorDeVersiones($this->cesar, $this->plantilla)
        ->callTableAction('subir', data: ['zip' => $zip])
        ->assertHasNoTableActionErrors();

    expect($this->plantilla->versions()->sole()->status)->toBe(SiteTemplateVersion::ESTADO_LISTA);
});

it('un zip rechazado avisa el motivo y no crea versión', function () {
    $zip = UploadedFile::fake()->createWithContent('otra.zip', (string) file_get_contents(PackDePrueba::zip(PackDePrueba::entradas('peluqueria'))));

    gestorDeVersiones($this->cesar, $this->plantilla)
        ->callTableAction('subir', data: ['zip' => $zip])
        ->assertNotified('Pack rechazado');

    expect($this->plantilla->versions()->count())->toBe(0);
});

it('el administrador ve las versiones pero no puede subir, usar ni marcar licencias (D5)', function () {
    $version = SiteTemplateVersion::factory()->for($this->plantilla, 'template')->create();
    $admin = User::factory()->create();
    $admin->givePermissionTo(array_map(fn (string $p) => Permission::findOrCreate($p, 'web'), ['access_panel_admin', 'view_any_site_template', 'view_site_template', 'update_site_template']));

    gestorDeVersiones($admin, $this->plantilla)
        ->assertCanSeeTableRecords([$version])
        ->assertTableActionHidden('subir')
        ->assertTableActionHidden('usar', $version)
        ->assertTableActionHidden('licencias', $version);
});

it('usar esta versión la deja vigente; marcar licencias las registra', function () {
    $vieja = SiteTemplateVersion::factory()->for($this->plantilla, 'template')->create(['version' => '1.0.0']);
    $nueva = SiteTemplateVersion::factory()->for($this->plantilla, 'template')->create(['version' => '1.1.0']);
    $this->plantilla->forceFill(['current_version_id' => $vieja->id])->saveQuietly();

    gestorDeVersiones($this->cesar, $this->plantilla->fresh())
        ->callTableAction('usar', $nueva)
        ->callTableAction('licencias', $nueva);

    expect($this->plantilla->fresh()->current_version_id)->toBe($nueva->id)
        ->and($nueva->fresh()->licenciasRevisadas())->toBeTrue();
});

it('muestra estado y omisiones en texto', function () {
    SiteTemplateVersion::factory()->for($this->plantilla, 'template')->create(['omitted' => [['archivo' => 'assets/experience.js', 'motivo' => 'GSAP']]]);
    SiteTemplateVersion::factory()->procesando()->for($this->plantilla, 'template')->create(['version' => '2.0.0']);

    gestorDeVersiones($this->cesar, $this->plantilla)
        ->assertSee('Lista')
        ->assertSee('Procesando')
        ->assertSee('assets/experience.js');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/GestorDeVersionesTest.php`
Expected: FAIL — `Class "…VersionsRelationManager" not found`.

- [ ] **Step 3: Implementación mínima**

Antes de escribir: `search-docs` con `['relation manager table header actions', 'file upload storeFiles false', 'table poll']` (Filament 5).

`app/Filament/Resources/SiteTemplateResource/RelationManagers/VersionsRelationManager.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateResource\RelationManagers;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Models\User;
use App\Services\Plantillas\PackRechazado;
use App\Services\Plantillas\RegistradorDeVersion;
use App\Services\Plantillas\ResultadoDeRegistro;
use App\Services\Uploads\AlmacenDeSubidas;
use App\Services\Uploads\ArchivoRechazado;
use App\Services\Uploads\UploadValidator;
use App\Support\Plantillas\PublicacionRechazada;
use Filament\Actions\Action;
use Filament\Forms\Components\FileUpload;
use Filament\Notifications\Notification;
use Filament\Resources\RelationManagers\RelationManager;
use Filament\Tables\Columns\IconColumn;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Gate;

/**
 * Versiones del pack (spec §8.1). Subir, usar y marcar licencias: solo quien
 * tiene upload_version / publish (D5). El estado se refresca solo cada 5 s
 * mientras el job procesa. Las omisiones se muestran en texto.
 */
class VersionsRelationManager extends RelationManager
{
    protected static string $relationship = 'versions';

    protected static ?string $title = 'Versiones';

    public function table(Table $table): Table
    {
        return $table
            ->defaultSort('id', 'desc')
            ->poll('5s')
            ->columns([
                TextColumn::make('version')->label('Versión'),
                TextColumn::make('status')->label('Estado')->badge()
                    ->formatStateUsing(fn (string $state): string => match ($state) {
                        SiteTemplateVersion::ESTADO_LISTA => 'Lista',
                        SiteTemplateVersion::ESTADO_RECHAZADA => 'Rechazada',
                        default => 'Procesando',
                    })
                    ->color(fn (string $state): string => match ($state) {
                        SiteTemplateVersion::ESTADO_LISTA => 'success',
                        SiteTemplateVersion::ESTADO_RECHAZADA => 'danger',
                        default => 'warning',
                    }),
                TextColumn::make('source_kind')->label('Origen')
                    ->formatStateUsing(fn (string $state): string => $state === SiteTemplateVersion::ORIGEN_IMPORTACION ? 'Importación' : 'Subida'),
                TextColumn::make('omitted')->label('Se omitió')->wrap()
                    ->getStateUsing(fn (SiteTemplateVersion $record): string => collect($record->omitted ?? [])
                        ->map(fn (array $omision): string => $omision['archivo'].' ('.$omision['motivo'].')')->implode('; ') ?: '—'),
                TextColumn::make('rejection_reason')->label('Motivo del rechazo')->placeholder('—')->wrap(),
                IconColumn::make('licenses_reviewed_at')->label('Licencias revisadas')->boolean()
                    ->getStateUsing(fn (SiteTemplateVersion $record): bool => $record->licenciasRevisadas()),
                TextColumn::make('accessibility_serious')->label('Accesibilidad (graves)')->placeholder('Sin revisar'),
                TextColumn::make('created_at')->label('Subida')->dateTime('d-m-Y H:i'),
            ])
            ->headerActions([$this->accionSubir()])
            ->recordActions([$this->accionUsar(), $this->accionLicencias()]);
    }

    private function accionSubir(): Action
    {
        return Action::make('subir')
            ->label('Subir versión (zip)')
            ->icon('heroicon-o-arrow-up-tray')
            ->schema([
                FileUpload::make('zip')->label('Pack (.zip del rubro)')
                    ->acceptedFileTypes(['application/zip', 'application/x-zip-compressed'])
                    ->maxSize((int) config('plantillas.subida.max_kb'))
                    ->storeFiles(false)
                    ->required(),
            ])
            ->visible(fn (): bool => auth()->user()?->can('uploadVersion', $this->plantilla()) ?? false)
            ->action(function (array $data): void {
                Gate::authorize('uploadVersion', $this->plantilla());
                $archivo = $data['zip'];
                $temporal = (string) tempnam(sys_get_temp_dir(), 'pack');

                try {
                    if (! $archivo instanceof UploadedFile) {
                        throw new ArchivoRechazado('El archivo no llegó completo.');
                    }

                    $preparado = app(AlmacenDeSubidas::class)->preparar($archivo, UploadValidator::PACK_PLANTILLA);
                    file_put_contents($temporal, $preparado->contenido);
                    $resultado = app(RegistradorDeVersion::class)->registrar($this->plantilla(), $temporal, SiteTemplateVersion::ORIGEN_SUBIDA, (int) auth()->id());

                    Notification::make()->success()
                        ->title($resultado->estado === ResultadoDeRegistro::SIN_CAMBIOS ? 'Sin cambios: esa versión ya estaba registrada' : "Versión {$resultado->version->version} recibida")
                        ->body($resultado->estado === ResultadoDeRegistro::SIN_CAMBIOS ? null : 'Se está procesando; el estado se actualiza solo.')
                        ->send();
                } catch (ArchivoRechazado|PackRechazado $rechazo) {
                    Notification::make()->danger()->title('Pack rechazado')->body($rechazo->getMessage())->persistent()->send();
                } finally {
                    @unlink($temporal);
                }
            });
    }

    private function accionUsar(): Action
    {
        return Action::make('usar')
            ->label('Usar esta versión')
            ->requiresConfirmation()
            ->visible(fn (SiteTemplateVersion $record): bool => $record->status === SiteTemplateVersion::ESTADO_LISTA
                && $this->plantilla()->current_version_id !== $record->id
                && (auth()->user()?->can('publish', $this->plantilla()) ?? false))
            ->action(function (SiteTemplateVersion $record): void {
                $usuario = auth()->user();

                if (! $usuario instanceof User) {
                    return;
                }

                try {
                    $this->plantilla()->usarVersion($record, $usuario);
                    Notification::make()->success()->title("La versión {$record->version} es la vigente")->send();
                } catch (PublicacionRechazada $rechazo) {
                    Notification::make()->danger()->title('No se puede usar todavía')->body(implode("\n", $rechazo->pendientes))->send();
                }
            });
    }

    private function accionLicencias(): Action
    {
        return Action::make('licencias')
            ->label('Marcar licencias revisadas')
            ->requiresConfirmation()
            ->modalDescription(fn (SiteTemplateVersion $record): string => 'Confirma que revisaste los avisos de terceros de ESTA versión. Fotos: '
                .(collect($record->photo_credits ?? [])->map(fn (array $foto): string => "{$foto['archivo']} ({$foto['licencia']}: {$foto['credito']})")->implode('; ') ?: 'ninguna')
                .'. Omitido: '.(collect($record->omitted ?? [])->pluck('archivo')->implode(', ') ?: 'nada').'.')
            ->visible(fn (SiteTemplateVersion $record): bool => $record->status === SiteTemplateVersion::ESTADO_LISTA
                && ! $record->licenciasRevisadas()
                && (auth()->user()?->can('publish', $this->plantilla()) ?? false))
            ->action(function (SiteTemplateVersion $record): void {
                $usuario = auth()->user();

                if ($usuario instanceof User) {
                    $record->marcarLicenciasRevisadas($usuario);
                    Notification::make()->success()->title('Licencias marcadas como revisadas')->send();
                }
            });
    }

    private function plantilla(): SiteTemplate
    {
        /** @var SiteTemplate $plantilla */
        $plantilla = $this->getOwnerRecord();

        return $plantilla;
    }
}
```

En `app/Filament/Resources/SiteTemplateResource.php`, `getRelations()` queda:

```php
    public static function getRelations(): array
    {
        return [
            RelationManagers\VersionsRelationManager::class,
        ];
    }
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/GestorDeVersionesTest.php tests/Feature/LimitesDeSubidaTest.php tests/Feature/SubidasNoEjecutablesTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Filament/Resources/SiteTemplateResource/RelationManagers/VersionsRelationManager.php tests/Feature/Plantillas/GestorDeVersionesTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: gestor de versiones en la ficha con subida validada, estado en vivo, usar versión y revisión de licencias, todo reservado a super_admin según D5" -- app/Filament/Resources/SiteTemplateResource/RelationManagers/VersionsRelationManager.php app/Filament/Resources/SiteTemplateResource.php tests/Feature/Plantillas/GestorDeVersionesTest.php
```

---

### Task 17: Imágenes de la landing (portada y miniaturas) con variantes 480/960

**Nivel:** estándar · **Reglas:** spec §7.1 (imágenes), §11 (webp ≤ ~120 KB a 960 px), `CLAUDE.md` (permisos)

**Files:**
- Create: `app/Services/Plantillas/AlmacenDeImagenesDePlantilla.php`
- Create: `app/Jobs/GenerarVariantesDeImagenDePlantilla.php`
- Create: `app/Filament/Resources/SiteTemplateResource/RelationManagers/ImagesRelationManager.php`
- Modify: `app/Filament/Resources/SiteTemplateResource.php` (`getRelations()`)
- Test: `tests/Feature/Plantillas/ImagenesDePlantillaTest.php`

**Interfaces:**
- Consumes: `AlmacenDeSubidas::preparar()` con `UploadValidator::IMAGEN_PLANTILLA`, `ImageReencoder`, `SiteTemplateImage`.
- Produces: `AlmacenDeImagenesDePlantilla::guardar(UploadedFile $archivo, SiteTemplate $plantilla, array $datos): SiteTemplateImage` (`$datos`: `role, site_template_style_id, alt_es, alt_en, license, credit, credit_url, sort`); `GenerarVariantesDeImagenDePlantilla(int $imagenId)`; gestor `ImagesRelationManager`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Filament\Resources\SiteTemplateResource\Pages\EditSiteTemplate;
use App\Filament\Resources\SiteTemplateResource\RelationManagers\ImagesRelationManager;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateImage;
use App\Models\User;
use App\Services\Plantillas\AlmacenDeImagenesDePlantilla;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Storage::fake('public');
    $this->plantilla = SiteTemplate::factory()->create();
});

it('guarda la imagen como webp con nombre por contenido, sus dimensiones reales y variantes', function () {
    $imagen = app(AlmacenDeImagenesDePlantilla::class)->guardar(
        UploadedFile::fake()->image('portada.png', 1440, 900),
        $this->plantilla,
        ['role' => SiteTemplateImage::ROL_PORTADA, 'alt_es' => 'Portada de la cafetería', 'license' => 'propia'],
    );

    $imagen->refresh();

    expect($imagen->path)->toBe("plantillas/{$imagen->sha256}.webp")
        ->and($imagen->width)->toBe(1440)
        ->and($imagen->height)->toBe(900)
        ->and(Storage::disk('public')->exists($imagen->path))->toBeTrue()
        ->and(array_column($imagen->variants, 'w'))->toBe([480, 960])
        ->and(Storage::disk('public')->exists("plantillas/{$imagen->sha256}-960.webp"))->toBeTrue()
        ->and($imagen->srcset())->toContain('-480.webp 480w');
});

it('una imagen más angosta que 480 no genera variantes más grandes que el original', function () {
    $imagen = app(AlmacenDeImagenesDePlantilla::class)->guardar(UploadedFile::fake()->image('chica.png', 400, 300), $this->plantilla,
        ['role' => SiteTemplateImage::ROL_GALERIA, 'alt_es' => 'Detalle', 'license' => 'propia']);

    expect($imagen->fresh()->variants)->toBe([]);
});

it('quien edita la plantilla sube la portada desde la ficha', function () {
    $editor = User::factory()->create();
    $editor->givePermissionTo(array_map(fn (string $p) => Permission::findOrCreate($p, 'web'), ['access_panel_admin', 'view_any_site_template', 'view_site_template', 'update_site_template']));

    Livewire::actingAs($editor)->test(ImagesRelationManager::class, ['ownerRecord' => $this->plantilla, 'pageClass' => EditSiteTemplate::class])
        ->callTableAction('create', data: [
            'archivo' => UploadedFile::fake()->image('portada.jpg', 1200, 800),
            'role' => SiteTemplateImage::ROL_PORTADA,
            'alt_es' => 'Portada',
            'license' => 'propia',
            'sort' => 0,
        ])
        ->assertHasNoTableActionErrors();

    expect($this->plantilla->fresh()->cover?->alt_es)->toBe('Portada');
});

it('sin update_site_template no se puede agregar imágenes', function () {
    $lector = User::factory()->create();
    $lector->givePermissionTo(array_map(fn (string $p) => Permission::findOrCreate($p, 'web'), ['access_panel_admin', 'view_any_site_template', 'view_site_template']));

    Livewire::actingAs($lector)->test(ImagesRelationManager::class, ['ownerRecord' => $this->plantilla, 'pageClass' => EditSiteTemplate::class])
        ->assertTableActionHidden('create');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ImagenesDePlantillaTest.php`
Expected: FAIL — `Class "App\Services\Plantillas\AlmacenDeImagenesDePlantilla" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Services/Plantillas/AlmacenDeImagenesDePlantilla.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use App\Jobs\GenerarVariantesDeImagenDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateImage;
use App\Services\Uploads\AlmacenDeSubidas;
use App\Services\Uploads\ArchivoRechazado;
use App\Services\Uploads\ImageReencoder;
use App\Services\Uploads\UploadValidator;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

/**
 * Imagen pública de una plantilla (spec §7.1): validada por contenido, re-codificada
 * a webp (fuera EXIF) y guardada en `public` con nombre por contenido, para poder
 * servirla `immutable`. Las variantes 480/960 las arma un job.
 */
final class AlmacenDeImagenesDePlantilla
{
    public function __construct(
        private readonly AlmacenDeSubidas $subidas,
        private readonly ImageReencoder $reencoder,
    ) {}

    /**
     * @param  array{role: string, site_template_style_id?: int|null, alt_es: string, alt_en?: string|null, license: string, credit?: string|null, credit_url?: string|null, sort?: int}  $datos
     *
     * @throws ArchivoRechazado
     */
    public function guardar(UploadedFile $archivo, SiteTemplate $plantilla, array $datos): SiteTemplateImage
    {
        $preparado = $this->subidas->preparar($archivo, UploadValidator::IMAGEN_PLANTILLA);
        $temporal = (string) tempnam(sys_get_temp_dir(), 'img');

        try {
            file_put_contents($temporal, $preparado->contenido);
            $webp = $this->reencoder->reencode($temporal, 'image/webp');
        } finally {
            @unlink($temporal);
        }

        $dimensiones = getimagesizefromstring($webp);

        if ($dimensiones === false) {
            throw new ArchivoRechazado('La imagen está dañada o no se puede leer.');
        }

        $sha = hash('sha256', $webp);
        $ruta = "plantillas/{$sha}.webp";
        Storage::disk('public')->put($ruta, $webp);

        $imagen = $plantilla->images()->create([
            'role' => $datos['role'],
            'site_template_style_id' => $datos['site_template_style_id'] ?? null,
            'path' => $ruta,
            'variants' => [],
            'width' => $dimensiones[0],
            'height' => $dimensiones[1],
            'bytes' => strlen($webp),
            'sha256' => $sha,
            'alt_es' => $datos['alt_es'],
            'alt_en' => $datos['alt_en'] ?? null,
            'license' => $datos['license'],
            'credit' => $datos['credit'] ?? null,
            'credit_url' => $datos['credit_url'] ?? null,
            'sort' => $datos['sort'] ?? 0,
        ]);

        GenerarVariantesDeImagenDePlantilla::dispatch($imagen->id);

        return $imagen;
    }
}
```

`app/Jobs/GenerarVariantesDeImagenDePlantilla.php`:

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Models\SiteTemplateImage;
use GdImage;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Support\Facades\Storage;

/** Variantes 480/960 en webp para `srcset` (spec §7.1, §11). Solo achica, nunca agranda. */
final class GenerarVariantesDeImagenDePlantilla implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;

    public const array ANCHOS = [480, 960];

    public int $tries = 1;

    public int $timeout = 60;

    public function __construct(public readonly int $imagenId) {}

    public function handle(): void
    {
        $imagen = SiteTemplateImage::query()->find($this->imagenId);

        if ($imagen === null) {
            return;
        }

        $disco = Storage::disk('public');
        $original = @imagecreatefromstring((string) $disco->get($imagen->path));

        if (! $original instanceof GdImage) {
            return;
        }

        $variantes = [];

        foreach (self::ANCHOS as $ancho) {
            if ($ancho >= $imagen->width) {
                continue;
            }

            $reducida = imagescale($original, $ancho);

            if (! $reducida instanceof GdImage) {
                continue;
            }

            ob_start();
            imagewebp($reducida, null, 80);
            $ruta = "plantillas/{$imagen->sha256}-{$ancho}.webp";
            $disco->put($ruta, (string) ob_get_clean());
            $variantes[] = ['w' => $ancho, 'path' => $ruta];
        }

        $imagen->forceFill(['variants' => $variantes])->save();
    }
}
```

`app/Filament/Resources/SiteTemplateResource/RelationManagers/ImagesRelationManager.php`:

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\SiteTemplateResource\RelationManagers;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateImage;
use App\Services\Plantillas\AlmacenDeImagenesDePlantilla;
use Filament\Actions\CreateAction;
use Filament\Actions\DeleteAction;
use Filament\Actions\EditAction;
use Filament\Forms\Components\FileUpload;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Filament\Resources\RelationManagers\RelationManager;
use Filament\Schemas\Components\Utilities\Get;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\ImageColumn;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Http\UploadedFile;

/** Portada, miniatura por estilo y galería (spec §8.1, pestaña «Imágenes»). */
class ImagesRelationManager extends RelationManager
{
    protected static string $relationship = 'images';

    protected static ?string $title = 'Imágenes';

    public function form(Schema $schema): Schema
    {
        return $schema->components([
            FileUpload::make('archivo')->label('Imagen (PNG, JPG o WebP)')
                ->acceptedFileTypes(['image/png', 'image/jpeg', 'image/webp'])
                ->maxSize(10240)->storeFiles(false)
                ->required(fn (?SiteTemplateImage $record): bool => $record === null)
                ->visible(fn (?SiteTemplateImage $record): bool => $record === null),
            Select::make('role')->label('Uso')->required()->options([
                SiteTemplateImage::ROL_PORTADA => 'Portada',
                SiteTemplateImage::ROL_MINIATURA => 'Miniatura de un estilo',
                SiteTemplateImage::ROL_GALERIA => 'Galería',
            ])->live(),
            Select::make('site_template_style_id')->label('Estilo')->relationship('style', 'name_es')
                ->visible(fn (Get $get): bool => $get('role') === SiteTemplateImage::ROL_MINIATURA)
                ->required(fn (Get $get): bool => $get('role') === SiteTemplateImage::ROL_MINIATURA),
            TextInput::make('alt_es')->label('Texto alternativo (español)')->required()->maxLength(150),
            TextInput::make('alt_en')->label('Alt text (English)')->maxLength(150),
            Select::make('license')->label('Licencia')->required()->options(array_combine(SiteTemplateImage::LICENCIAS, ['Propia', 'Unsplash', 'Generada con IA', 'Otra'])),
            TextInput::make('credit')->label('Crédito')->maxLength(200),
            TextInput::make('credit_url')->label('Enlace del crédito (https://)')->url()->maxLength(300)->startsWith(['https://']),
            TextInput::make('sort')->label('Orden')->numeric()->minValue(0)->default(0),
        ]);
    }

    public function table(Table $table): Table
    {
        return $table
            ->defaultSort('sort')
            ->columns([
                ImageColumn::make('path')->label('Imagen')->disk('public'),
                TextColumn::make('role')->label('Uso')->formatStateUsing(fn (string $state): string => match ($state) {
                    SiteTemplateImage::ROL_PORTADA => 'Portada',
                    SiteTemplateImage::ROL_MINIATURA => 'Miniatura',
                    default => 'Galería',
                }),
                TextColumn::make('style.name_es')->label('Estilo')->placeholder('—'),
                TextColumn::make('alt_es')->label('Texto alternativo')->wrap(),
                TextColumn::make('license')->label('Licencia'),
            ])
            ->headerActions([
                CreateAction::make()->using(function (array $data): Model {
                    /** @var SiteTemplate $plantilla */
                    $plantilla = $this->getOwnerRecord();
                    $archivo = $data['archivo'];
                    unset($data['archivo']);

                    abort_unless($archivo instanceof UploadedFile, 422);

                    return app(AlmacenDeImagenesDePlantilla::class)->guardar($archivo, $plantilla, $data);
                }),
            ])
            ->recordActions([EditAction::make(), DeleteAction::make()]);
    }
}
```

En `SiteTemplateResource::getRelations()`, agregar `RelationManagers\ImagesRelationManager::class,` después del de versiones.

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ImagenesDePlantillaTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Services/Plantillas/AlmacenDeImagenesDePlantilla.php app/Jobs/GenerarVariantesDeImagenDePlantilla.php app/Filament/Resources/SiteTemplateResource/RelationManagers/ImagesRelationManager.php tests/Feature/Plantillas/ImagenesDePlantillaTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: portada y miniaturas validadas por contenido, en webp con nombre por contenido y variantes 480/960, para que la landing tenga LCP y srcset sin imágenes del pack" -- app/Services/Plantillas/AlmacenDeImagenesDePlantilla.php app/Jobs/GenerarVariantesDeImagenDePlantilla.php app/Filament/Resources/SiteTemplateResource/RelationManagers/ImagesRelationManager.php app/Filament/Resources/SiteTemplateResource.php tests/Feature/Plantillas/ImagenesDePlantillaTest.php
```

---

### Task 18: `plantillas:importar` idempotente

**Nivel:** estándar · **Reglas:** `.ai/rules/configuracion.md` (comandos), spec §6.4 completa

**Files:**
- Create: `app/Console/Commands/ImportarPlantillas.php`
- Test: `tests/Feature/Plantillas/ImportarPlantillasTest.php`

**Interfaces:**
- Consumes: `EsquemaDePack`, `InspectorDeZip::leerIdentidad()`, `RegistradorDeVersion` (con `enCola: false`), modelos, `PackDePrueba::catalogo()`.
- Produces: `php artisan plantillas:importar {ruta} {--dry-run} {--solo=}`; código de salida 0 si todo entró o quedó igual, 1 si algún pack se rechazó o faltó su zip.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateStyle;
use App\Models\SiteTemplateVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Tests\Support\PackDePrueba;

uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('plantillas');
    $this->ruta = PackDePrueba::catalogo([
        PackDePrueba::pack('cafeteria'),
        [...PackDePrueba::pack('peluqueria'), 'name' => 'Peluquería', 'category' => 'Servicios profesionales', 'layout' => 'booking', 'minimum_plan' => 'intermedio', 'design' => [...PackDePrueba::pack()['design'], 'threejs' => true]],
    ]);
});

/** @return array<string, int|string> */
function fotoDeLaBase(): array
{
    return [
        'plantillas' => SiteTemplate::query()->count(),
        'versiones' => SiteTemplateVersion::query()->count(),
        'estilos' => SiteTemplateStyle::query()->count(),
        'niveles' => SiteTemplatePlanLevel::query()->count(),
        'categorias' => SiteTemplateCategory::query()->count(),
        'actualizado' => (string) SiteTemplate::query()->max('updated_at').'|'.SiteTemplateVersion::query()->max('updated_at'),
    ];
}

it('importa estilos, niveles, categorías, plantillas en borrador y sus versiones listas', function () {
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta])->assertExitCode(0);

    $cafeteria = SiteTemplate::query()->where('slug', 'cafeteria')->sole();
    $peluqueria = SiteTemplate::query()->where('slug', 'peluqueria')->sole();

    expect(SiteTemplateStyle::query()->pluck('code')->all())->toBe(['editorial', 'boutique', 'directo'])
        ->and(SiteTemplatePlanLevel::query()->where('code', 'intermedio')->sole()->systems)->toBe(['wordpress', 'woocommerce', 'odoo', 'chatwoot', 'whatsapp'])
        ->and(SiteTemplatePlanLevel::query()->where('code', 'intermedio')->sole()->includes_pos)->toBeTrue()
        ->and($cafeteria->status)->toBe(SiteTemplate::ESTADO_BORRADOR)
        ->and($cafeteria->name_es)->toBe('Cafetería')
        ->and($cafeteria->cta_es)->toBe('Explorar la carta')
        ->and($cafeteria->tags_es)->toBe(['Pedido', 'Retiro'])
        ->and($cafeteria->featured)->toBeTrue()
        ->and($cafeteria->layout)->toBe('menu')
        ->and($cafeteria->design_family)->toBe('espresso')
        ->and($cafeteria->copy_is_autogenerated)->toBeTrue()
        ->and($cafeteria->summary_es)->toContain('Inicio, Catálogo, Contacto')
        ->and($cafeteria->currentVersion?->status)->toBe(SiteTemplateVersion::ESTADO_LISTA)
        ->and($cafeteria->currentVersion?->source_kind)->toBe(SiteTemplateVersion::ORIGEN_IMPORTACION)
        ->and($peluqueria->minimumPlanLevel->code)->toBe('intermedio')
        ->and(array_column($peluqueria->currentVersion->omitted, 'archivo'))->toContain('escena 3D');
});

it('la categoría con acentos y espacios da un código estable y no se duplica (Review Focus 5)', function () {
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta]);
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta]);

    expect(SiteTemplateCategory::query()->where('code', 'servicios-profesionales')->count())->toBe(1)
        ->and(SiteTemplateCategory::query()->where('code', 'servicios-profesionales')->value('name_es'))->toBe('Servicios profesionales');
});

it('correrlo dos veces deja la base igual', function () {
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta])->assertExitCode(0);
    $antes = fotoDeLaBase();

    $this->travel(5)->minutes();
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta])->expectsOutputToContain('sin cambios')->assertExitCode(0);

    expect(fotoDeLaBase())->toBe($antes);
});

it('no pisa textos editados en el panel', function () {
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta]);
    SiteTemplate::query()->where('slug', 'cafeteria')->sole()->update(['name_es' => 'Café de César', 'summary_es' => 'Escrito a mano']);

    $this->artisan('plantillas:importar', ['ruta' => $this->ruta]);

    expect(SiteTemplate::query()->where('slug', 'cafeteria')->value('name_es'))->toBe('Café de César');
});

it('mismo número de versión con otro contenido se rechaza, sigue con los demás y sale con 1', function () {
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta]);

    $zip = new ZipArchive;
    $zip->open("{$this->ruta}/downloads/cafeteria.zip");
    $zip->addFromString('cafeteria/LEEME.md', 'cambiado sin subir versión');
    $zip->close();

    $this->artisan('plantillas:importar', ['ruta' => $this->ruta])
        ->expectsOutputToContain('cafeteria: rechazado')
        ->expectsOutputToContain('peluqueria: sin cambios')
        ->assertExitCode(1);
});

it('--dry-run informa sin escribir nada', function () {
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta, '--dry-run' => true])
        ->expectsOutputToContain('cafeteria: crearía la plantilla y la versión 1.0.0')
        ->assertExitCode(0);

    expect(SiteTemplate::query()->count())->toBe(0)
        ->and(SiteTemplateStyle::query()->count())->toBe(0)
        ->and(Storage::disk('plantillas')->allFiles())->toBe([]);
});

it('--solo limita a los slugs pedidos', function () {
    $this->artisan('plantillas:importar', ['ruta' => $this->ruta, '--solo' => 'peluqueria'])->assertExitCode(0);

    expect(SiteTemplate::query()->pluck('slug')->all())->toBe(['peluqueria']);
});

it('si falta el zip de un rubro lo informa, sigue y sale con 1', function () {
    unlink("{$this->ruta}/downloads/peluqueria.zip");

    $this->artisan('plantillas:importar', ['ruta' => $this->ruta])
        ->expectsOutputToContain('peluqueria: falta downloads/peluqueria.zip')
        ->assertExitCode(1);

    expect(SiteTemplate::query()->where('slug', 'cafeteria')->exists())->toBeTrue();
});

it('rechaza una ruta dentro del repo', function () {
    $this->artisan('plantillas:importar', ['ruta' => base_path('storage')])->assertExitCode(1);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ImportarPlantillasTest.php`
Expected: FAIL — `The command "plantillas:importar" does not exist.`

- [ ] **Step 3: Implementación mínima**

`app/Console/Commands/ImportarPlantillas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Enums\SistemaDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateStyle;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\EsquemaDePack;
use App\Services\Plantillas\InspectorDeZip;
use App\Services\Plantillas\PackRechazado;
use App\Services\Plantillas\RegistradorDeVersion;
use App\Services\Plantillas\ResultadoDeRegistro;
use Illuminate\Console\Command;
use Illuminate\Support\Str;
use JsonException;

/**
 * Siembra la biblioteca desde `dist/plantillas` YA EXTRAÍDA en un temporal
 * (spec §6.4). Corre a mano, nunca en el entrypoint. La base es la fuente de
 * verdad: solo crea lo que falta y no pisa lo editado en el panel. Versiones por
 * el mismo RegistradorDeVersion que usa el panel (idempotente por slug, versión
 * y sha256). Todo entra como borrador: publicar es humano.
 */
final class ImportarPlantillas extends Command
{
    protected $signature = 'plantillas:importar
        {ruta : Carpeta dist/plantillas extraída (fuera del repo)}
        {--dry-run : Informa qué haría sin escribir nada}
        {--solo= : Slugs separados por coma}';

    protected $description = 'Importa (idempotente) estilos, niveles, categorías, plantillas y versiones desde dist/plantillas';

    public function handle(EsquemaDePack $esquema, InspectorDeZip $inspector, RegistradorDeVersion $registrador): int
    {
        $ruta = rtrim((string) $this->argument('ruta'), '/');
        $real = realpath($ruta);

        if ($real === false || ! is_file("{$real}/catalog.json")) {
            $this->error('La ruta no tiene catalog.json.');

            return self::FAILURE;
        }

        if (str_starts_with($real.'/', base_path().'/')) {
            $this->error('La carpeta va en un temporal fuera del repo, nunca dentro.');

            return self::FAILURE;
        }

        try {
            $catalogo = json_decode((string) file_get_contents("{$real}/catalog.json"), true, 32, JSON_THROW_ON_ERROR);
        } catch (JsonException) {
            $this->error('catalog.json no es un JSON válido.');

            return self::FAILURE;
        }

        if (! is_array($catalogo) || ! is_array($catalogo['packs'] ?? null)) {
            $this->error('catalog.json no trae «packs».');

            return self::FAILURE;
        }

        $seco = (bool) $this->option('dry-run');
        $solo = array_filter(array_map('trim', explode(',', (string) $this->option('solo'))));

        if (! $seco) {
            $this->sembrarEstilos((array) ($catalogo['styles'] ?? []));
            $this->sembrarNiveles((array) ($catalogo['plans'] ?? []));
        }

        $fallas = 0;

        foreach ($catalogo['packs'] as $crudo) {
            $slug = is_array($crudo) && is_string($crudo['id'] ?? null) ? $crudo['id'] : '?';

            if ($solo !== [] && ! in_array($slug, $solo, true)) {
                continue;
            }

            try {
                $pack = $esquema->validar(is_array($crudo) ? $crudo : []);
                $zip = "{$real}/downloads/{$slug}.zip";

                if (! is_file($zip)) {
                    $this->warn("{$slug}: falta downloads/{$slug}.zip");
                    $fallas++;

                    continue;
                }

                if ($seco) {
                    $this->line($this->informeEnSeco($pack, $zip, $inspector));

                    continue;
                }

                $plantilla = $this->plantillaDesde($pack, $catalogo);
                $resultado = $registrador->registrar($plantilla, $zip, SiteTemplateVersion::ORIGEN_IMPORTACION, null, enCola: false);
                $version = $resultado->version->fresh();

                if ($resultado->estado === ResultadoDeRegistro::SIN_CAMBIOS) {
                    $this->line("{$slug}: sin cambios");
                } elseif ($version?->status === SiteTemplateVersion::ESTADO_LISTA) {
                    $this->info("{$slug}: versión {$version->version} lista");
                } else {
                    $this->warn("{$slug}: rechazado ({$version?->rejection_reason})");
                    $fallas++;
                }
            } catch (PackRechazado $rechazo) {
                $this->warn("{$slug}: rechazado ({$rechazo->getMessage()})");
                $fallas++;
            }
        }

        return $fallas === 0 ? self::SUCCESS : self::FAILURE;
    }

    /** @param array<mixed> $estilos */
    private function sembrarEstilos(array $estilos): void
    {
        foreach (array_values($estilos) as $orden => $estilo) {
            if (is_array($estilo) && is_string($estilo['id'] ?? null) && is_string($estilo['name'] ?? null)) {
                SiteTemplateStyle::query()->firstOrCreate(['code' => $estilo['id']], ['name_es' => $estilo['name'], 'sort' => $orden, 'is_active' => true]);
            }
        }
    }

    /** @param array<mixed> $niveles */
    private function sembrarNiveles(array $niveles): void
    {
        $orden = 0;

        foreach ($niveles as $codigo => $nivel) {
            if (! is_string($codigo) || ! is_array($nivel)) {
                continue;
            }

            $sistemas = array_values(array_filter((array) ($nivel['systems'] ?? []), fn (mixed $s): bool => is_string($s) && SistemaDePlantilla::tryFrom($s) !== null));

            SiteTemplatePlanLevel::query()->firstOrCreate(['code' => $codigo], [
                'name_es' => (string) ($nivel['label'] ?? Str::headline($codigo)),
                'systems' => $sistemas,
                'includes_pos' => (bool) ($nivel['pos'] ?? false),
                'sort' => $orden++,
            ]);
        }
    }

    /**
     * Crea la plantilla si falta (con textos fácticos autogenerados); si existe y
     * nunca se publicó, solo actualiza lo técnico. Nunca pisa los textos.
     *
     * @param  array<string, mixed>  $pack
     * @param  array<mixed>  $catalogo
     */
    private function plantillaDesde(array $pack, array $catalogo): SiteTemplate
    {
        $categoria = SiteTemplateCategory::query()->firstOrCreate(
            ['code' => Str::slug((string) $pack['category'])],
            ['name_es' => (string) $pack['category'], 'sort' => SiteTemplateCategory::query()->count()],
        );

        $nivel = SiteTemplatePlanLevel::query()->where('code', (string) $pack['minimum_plan'])->first()
            ?? throw new PackRechazado("El nivel «{$pack['minimum_plan']}» no existe en catalog.json.");

        $tecnico = [
            'site_template_category_id' => $categoria->id,
            'minimum_plan_level_id' => $nivel->id,
            'layout' => (string) $pack['layout'],
            'design_family' => (string) $pack['design']['family'],
            'featured' => (bool) $pack['featured'],
        ];

        $plantilla = SiteTemplate::query()->where('slug', (string) $pack['id'])->first();

        if ($plantilla === null) {
            return SiteTemplate::query()->create([
                ...$tecnico,
                'slug' => (string) $pack['id'],
                'status' => SiteTemplate::ESTADO_BORRADOR,
                'sort' => SiteTemplate::query()->count(),
                'copy_is_autogenerated' => true,
                'name_es' => (string) $pack['name'],
                'cta_es' => (string) $pack['cta'] ?: null,
                'tags_es' => $pack['tags'],
                'requirements_es' => $pack['requirements'],
                'summary_es' => mb_substr("Plantilla web para {$pack['name']}: ".implode(', ', (array) $pack['pages']).'.', 0, 200),
                'description_es' => "Plantilla de ejemplo para {$pack['name']} ({$pack['category']}).\n\nPáginas: ".implode(', ', (array) $pack['pages']).".\n\nMódulos: ".implode(', ', (array) $pack['modules']).'.',
            ]);
        }

        if (! $plantilla->fuePublicada()) {
            $plantilla->fill($tecnico);

            if ($plantilla->isDirty()) {
                $plantilla->save();
            }
        }

        return $plantilla;
    }

    /** @param array<string, mixed> $pack */
    private function informeEnSeco(array $pack, string $zip, InspectorDeZip $inspector): string
    {
        $slug = (string) $pack['id'];

        try {
            ['version' => $numero] = $inspector->leerIdentidad($zip);
        } catch (PackRechazado $rechazo) {
            return "{$slug}: rechazaría ({$rechazo->getMessage()})";
        }

        $plantilla = SiteTemplate::query()->where('slug', $slug)->first();

        if ($plantilla === null) {
            return "{$slug}: crearía la plantilla y la versión {$numero}";
        }

        $existente = $plantilla->versions()->where('version', $numero)->first();

        return match (true) {
            $existente === null => "{$slug}: crearía la versión {$numero}",
            $existente->source_sha256 === hash_file('sha256', $zip) => "{$slug}: sin cambios",
            default => "{$slug}: rechazaría (versión {$numero} inmutable con otro contenido)",
        };
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ImportarPlantillasTest.php tests/Feature/ConsoleCommandsTest.php`
Expected: PASS.

- [ ] **Step 5: Probar con los 48 reales en la MariaDB desechable (orquestador)**

```bash
env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_DATABASE=sistema_test DB_USERNAME=root DB_PASSWORD=<clave-desechable> php artisan migrate:fresh --force
env -C /home/cesar/Dev/hefesto-portal DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT=33306 DB_DATABASE=sistema_test DB_USERNAME=root DB_PASSWORD=<clave-desechable> FILESYSTEM_DISK=local php artisan plantillas:importar "$TMPDIR/hefesto-zip/hefesto-studio/dist/plantillas" --dry-run
```

Expected: 48 líneas «crearía la plantilla y la versión 1.0.0», sin «rechazaría». (La importación real queda para la F7, contra la base de trabajo, con César.)

- [ ] **Step 6: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Console/Commands/ImportarPlantillas.php tests/Feature/Plantillas/ImportarPlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: comando de importación idempotente del lote de 48, que no pisa lo editado en el panel, deja todo en borrador y pasa cada zip por la misma puerta que el panel" -- app/Console/Commands/ImportarPlantillas.php tests/Feature/Plantillas/ImportarPlantillasTest.php
```

---

# F3 — Blade SEO: índice, ficha, portada, sitemap y caché

### Task 19: Catálogo cacheado sin N+1 e invalidación por evento

**Nivel:** estándar · **Reglas:** `.ai/rules/octane.md` (sin estado de petición en estáticos), `.ai/rules/sitio-publico.md` (cacheable), spec §9.1 «Caché e invalidación»

**Files:**
- Create: `app/Support/Plantillas/CacheDePlantillas.php`
- Create: `app/Support/Plantillas/CatalogoDePlantillas.php`
- Create: `app/Providers/PlantillasServiceProvider.php`
- Modify: `bootstrap/providers.php`
- Test: `tests/Feature/Plantillas/CatalogoDePlantillasTest.php`

**Interfaces:**
- Consumes: modelos.
- Produces: `CacheDePlantillas::{version(): int, clave(string): string, invalidar(): void}`; `CatalogoDePlantillas::{publicadas(), porSlug(string), destacadas(), porCategoria(string $idioma), niveles(), estilos()}` (`porCategoria` devuelve `Collection<int, array{categoria: SiteTemplateCategory, plantillas: Collection<int, SiteTemplate>}>`); `PlantillasServiceProvider` (las Tareas 23 y 26 le agregan líneas).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Support\Plantillas\CacheDePlantillas;
use App\Support\Plantillas\CatalogoDePlantillas;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

it('lista solo publicadas, en orden, con todo cargado en pocas consultas', function () {
    $categoria = SiteTemplateCategory::factory()->create();
    SiteTemplate::factory()->count(5)->publicada()->create(['site_template_category_id' => $categoria->id]);
    SiteTemplate::factory()->create(['site_template_category_id' => $categoria->id]);

    DB::enableQueryLog();
    $publicadas = app(CatalogoDePlantillas::class)->publicadas();
    $publicadas->each(fn (SiteTemplate $p) => [$p->category->name_es, $p->minimumPlanLevel->name_es, $p->currentVersion?->version, $p->cover?->alt_es, $p->images->count()]);
    $consultas = count(DB::getQueryLog());

    expect($publicadas)->toHaveCount(5)
        ->and($consultas)->toBeLessThanOrEqual(8, "N+1: {$consultas} consultas para 5 plantillas");
});

it('la segunda lectura sale de la caché', function () {
    SiteTemplate::factory()->publicada()->create();
    app(CatalogoDePlantillas::class)->publicadas();

    DB::enableQueryLog();
    app(CatalogoDePlantillas::class)->publicadas();

    expect(DB::getQueryLog())->toBe([]);
});

it('guardar una plantilla invalida el catálogo y el sitemap', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create(['name_es' => 'Antes']);
    app(CatalogoDePlantillas::class)->publicadas();
    Cache::put('sitio:sitemap', 'viejo');
    $version = CacheDePlantillas::version();

    $plantilla->update(['name_es' => 'Después']);

    expect(CacheDePlantillas::version())->toBe($version + 1)
        ->and(Cache::has('sitio:sitemap'))->toBeFalse()
        ->and(app(CatalogoDePlantillas::class)->porSlug($plantilla->slug)?->name_es)->toBe('Después');
});

it('agrupa por categoría en su orden y en inglés deja solo las que tienen inglés', function () {
    $segunda = SiteTemplateCategory::factory()->create(['sort' => 2]);
    $primera = SiteTemplateCategory::factory()->create(['sort' => 1]);
    SiteTemplate::factory()->publicada()->conIngles()->create(['site_template_category_id' => $segunda->id]);
    SiteTemplate::factory()->publicada()->create(['site_template_category_id' => $primera->id]);

    $catalogo = app(CatalogoDePlantillas::class);

    expect($catalogo->porCategoria('es')->map(fn (array $g) => $g['categoria']->id)->all())->toBe([$primera->id, $segunda->id])
        ->and($catalogo->porCategoria('en'))->toHaveCount(1);
});

it('destacadas: solo featured publicadas, hasta el tope', function () {
    config()->set('plantillas.destacadas', 2);
    SiteTemplate::factory()->count(3)->publicada()->create(['featured' => true]);
    SiteTemplate::factory()->create(['featured' => true]);

    expect(app(CatalogoDePlantillas::class)->destacadas())->toHaveCount(2);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/CatalogoDePlantillasTest.php`
Expected: FAIL — `Class "App\Support\Plantillas\CatalogoDePlantillas" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Support/Plantillas/CacheDePlantillas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Plantillas;

use Illuminate\Support\Facades\Cache;

/**
 * Versión del catálogo cacheado (spec §9.1): `plantillas:catalogo:v{n}:…`.
 * Cualquier cambio en plantillas, versiones, imágenes, estilos, niveles o
 * categorías sube `n` (las claves viejas mueren solas por TTL) y olvida el
 * sitemap. Consecuencia aceptada: hasta 300 s de HTML viejo en cachés públicas.
 */
final class CacheDePlantillas
{
    public const string CLAVE_VERSION = 'plantillas:version';

    public static function version(): int
    {
        return (int) Cache::get(self::CLAVE_VERSION, 1);
    }

    public static function clave(string $sufijo): string
    {
        return 'plantillas:catalogo:v'.self::version().':'.$sufijo;
    }

    public static function invalidar(): void
    {
        Cache::add(self::CLAVE_VERSION, 1);
        Cache::increment(self::CLAVE_VERSION);
        Cache::forget('sitio:sitemap');
    }
}
```

`app/Support/Plantillas/CatalogoDePlantillas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Plantillas;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateStyle;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\Cache;

/**
 * Lo que la landing lee de plantillas: una consulta con eager loading (sin N+1)
 * cacheada en Redis bajo la versión de CacheDePlantillas. Igual para todo el
 * mundo: nada de sesión ni de usuario (sitio-publico.md).
 */
final class CatalogoDePlantillas
{
    /** @return Collection<int, SiteTemplate> */
    public function publicadas(): Collection
    {
        return Cache::remember(CacheDePlantillas::clave('publicadas'), (int) config('plantillas.cache_segundos'), fn (): Collection => SiteTemplate::query()
            ->publicadas()
            ->whereNotNull('current_version_id')
            ->with(['category', 'minimumPlanLevel', 'currentVersion', 'cover', 'images.style'])
            ->orderBy('sort')
            ->orderBy('id')
            ->get());
    }

    public function porSlug(string $slug): ?SiteTemplate
    {
        return $this->publicadas()->firstWhere('slug', $slug);
    }

    /** @return Collection<int, SiteTemplate> */
    public function destacadas(): Collection
    {
        return $this->publicadas()->where('featured', true)->take((int) config('plantillas.destacadas'))->values();
    }

    /** @return Collection<int, array{categoria: SiteTemplateCategory, plantillas: Collection<int, SiteTemplate>}> */
    public function porCategoria(string $idioma): Collection
    {
        return $this->publicadas()
            ->filter(fn (SiteTemplate $plantilla): bool => $idioma === 'es' || $plantilla->tieneIngles())
            ->groupBy('site_template_category_id')
            ->map(fn (Collection $grupo): array => ['categoria' => $grupo->first()->category, 'plantillas' => $grupo->values()])
            ->sortBy(fn (array $grupo): string => sprintf('%05d-%010d', $grupo['categoria']->sort, $grupo['categoria']->id))
            ->values();
    }

    /** @return Collection<int, SiteTemplatePlanLevel> */
    public function niveles(): Collection
    {
        return Cache::remember(CacheDePlantillas::clave('niveles'), (int) config('plantillas.cache_segundos'),
            fn (): Collection => SiteTemplatePlanLevel::query()->orderBy('sort')->orderBy('id')->get());
    }

    /** @return Collection<int, SiteTemplateStyle> */
    public function estilos(): Collection
    {
        return Cache::remember(CacheDePlantillas::clave('estilos'), (int) config('plantillas.cache_segundos'),
            fn (): Collection => SiteTemplateStyle::query()->where('is_active', true)->orderBy('sort')->orderBy('id')->get());
    }
}
```

`app/Providers/PlantillasServiceProvider.php`:

```php
<?php

declare(strict_types=1);

namespace App\Providers;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Models\SiteTemplateImage;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateStyle;
use App\Models\SiteTemplateVersion;
use App\Support\Plantillas\CacheDePlantillas;
use Illuminate\Support\ServiceProvider;

/**
 * Plantillas (spec 2026-10-10). Va DESPUÉS de AppServiceProvider en
 * bootstrap/providers.php: este reinicia el Sitemap y acá se agregan las URLs.
 * Los listeners de modelo son configuración de arranque (viven lo que el worker).
 */
final class PlantillasServiceProvider extends ServiceProvider
{
    /** @var list<class-string<\Illuminate\Database\Eloquent\Model>> */
    private const array MODELOS = [
        SiteTemplate::class, SiteTemplateVersion::class, SiteTemplateImage::class,
        SiteTemplateStyle::class, SiteTemplatePlanLevel::class, SiteTemplateCategory::class,
    ];

    public function boot(): void
    {
        foreach (self::MODELOS as $modelo) {
            $modelo::saved(fn () => CacheDePlantillas::invalidar());
            $modelo::deleted(fn () => CacheDePlantillas::invalidar());
        }
    }
}
```

En `bootstrap/providers.php`, agregar `use App\Providers\PlantillasServiceProvider;` y `PlantillasServiceProvider::class,` inmediatamente después de `AppServiceProvider::class,`.

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/CatalogoDePlantillasTest.php tests/Feature/Plantillas/ModelosDePlantillasTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Support/Plantillas/CacheDePlantillas.php app/Support/Plantillas/CatalogoDePlantillas.php app/Providers/PlantillasServiceProvider.php tests/Feature/Plantillas/CatalogoDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: catálogo público en una consulta cacheada con versión e invalidación por evento, para servir la landing sin N+1 y sin quedarse con datos viejos" -- app/Support/Plantillas/CacheDePlantillas.php app/Support/Plantillas/CatalogoDePlantillas.php app/Providers/PlantillasServiceProvider.php bootstrap/providers.php tests/Feature/Plantillas/CatalogoDePlantillasTest.php
```

---

### Task 20: SEO por página: alternativas de idioma, JSON-LD extra y textos `plantillas.php`

**Nivel:** estándar · **Reglas:** `.ai/rules/sitio-publico.md` (direcciones desde `app.url`, JSON-LD como único guion en línea, idioma en la URL), `.ai/rules/cabeceras-y-csp.md` (`@cspNonce`), spec §9.1 «SEO»

**Files:**
- Modify: `resources/views/components/sitio/seo.blade.php` (props `alternativas`, `datos`)
- Modify: `resources/views/components/sitio/layout.blade.php` (props `alternativas`, `datos`, `conmutador`)
- Modify: `resources/views/components/sitio/cabecera.blade.php` (prop `alternativas`; enlace «Plantillas» con `@feature('plantillas')`)
- Modify: `resources/views/components/imagen.blade.php` (prop `carga`)
- Modify: `app/Support/Sitio/Idioma.php` (`PAGINAS_BILINGUES` + `rutaDePlantilla()`)
- Create: `app/Support/Plantillas/DatosEstructurados.php`
- Create: `lang/es/plantillas.php`, `lang/en/plantillas.php`
- Test: `tests/Feature/Plantillas/SeoDePlantillasTest.php`

**Interfaces:**
- Consumes: `Direccion`, `Idioma`, `SiteTemplate`.
- Produces: `<x-sitio.seo :alternativas="array<string,string>|null" :datos="list<array>">`; `<x-sitio.layout … :alternativas :datos :conmutador>`; `<x-imagen … carga="eager|lazy">`; `Idioma::rutaDePlantilla(string $slug, string $idioma, string $accion = 'ver'): string`; `DatosEstructurados::indice(Collection $grupos, string $idioma): list<array>`, `DatosEstructurados::ficha(SiteTemplate $plantilla, string $idioma): list<array>`; claves `plantillas.*` iguales en es y en.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Support\Plantillas\DatosEstructurados;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Arr;
use Illuminate\Support\Facades\Blade;

uses(RefreshDatabase::class);

beforeEach(fn () => config()->set('app.url', 'https://hefesto-studio.cl'));

it('el componente SEO acepta alternativas propias y bloques JSON-LD extra, escapados', function () {
    $html = Blade::render('<x-sitio.seo titulo="Ficha" :alternativas="$alternativas" :datos="$datos" />', [
        'alternativas' => ['es' => '/plantillas/cafeteria'],
        'datos' => [['@context' => 'https://schema.org', '@type' => 'CreativeWork', 'name' => 'Café </script><script>alert(1)</script>']],
    ]);

    preg_match_all('/<script type="application\/ld\+json"[^>]*>(.*?)<\/script>/s', $html, $bloques);

    expect($bloques[1])->toHaveCount(2)
        ->and($html)->toContain('hreflang="es" href="https://hefesto-studio.cl/plantillas/cafeteria"')
        ->and($html)->not->toContain('hreflang="en"')
        ->and($html)->not->toContain('</script><script>alert(1)')
        ->and(json_decode($bloques[1][1], true)['name'])->toBe('Café </script><script>alert(1)</script>');
});

it('sin props, el componente sigue anunciando las páginas bilingües de siempre', function () {
    $this->get('/')->assertSee('hreflang="en"', false);
});

it('arma CreativeWork sin offers y BreadcrumbList para la ficha', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria', 'name_es' => 'Cafetería']);

    $datos = DatosEstructurados::ficha($plantilla->fresh(), 'es');
    $tipos = array_column($datos, '@type');

    expect($tipos)->toBe(['CreativeWork', 'BreadcrumbList'])
        ->and($datos[0])->not->toHaveKey('offers')
        ->and($datos[0]['url'])->toBe('https://hefesto-studio.cl/plantillas/cafeteria')
        ->and($datos[0]['image'])->toStartWith('https://hefesto-studio.cl/storage/plantillas/')
        ->and(Arr::last($datos[1]['itemListElement'])['name'])->toBe('Cafetería');
});

it('los textos de plantillas tienen las mismas claves en español e inglés', function () {
    $es = Arr::dot(require lang_path('es/plantillas.php'));
    $en = Arr::dot(require lang_path('en/plantillas.php'));

    expect(array_keys($en))->toBe(array_keys($es));
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/SeoDePlantillasTest.php`
Expected: FAIL — `Class "App\Support\Plantillas\DatosEstructurados" not found` (y el bloque JSON-LD extra no existe).

- [ ] **Step 3: Implementación mínima**

En `resources/views/components/sitio/seo.blade.php`: reemplazar la línea `@props(['titulo', 'descripcion' => null, 'imagen' => null])` por

```blade
@props(['titulo', 'descripcion' => null, 'imagen' => null, 'alternativas' => null, 'datos' => []])
```

reemplazar `$alternativas = \App\Support\Sitio\Idioma::alternativas();` por

```php
    // Una página con idiomas propios (p. ej. una ficha de plantilla, que tiene
    // inglés solo si sus textos están completos) los pasa; el resto, los de siempre.
    $alternativas = is_array($alternativas) ? $alternativas : \App\Support\Sitio\Idioma::alternativas();
```

y agregar al final del archivo, después del `<script type="application/ld+json" …>` existente:

```blade
@foreach ($datos as $bloque)
<script type="application/ld+json" @cspNonce>{!! json_encode($bloque, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT) !!}</script>
@endforeach
```

En `resources/views/components/sitio/layout.blade.php`: `@props([...])` pasa a

```blade
@props(['titulo', 'descripcion' => null, 'imagen' => null, 'pagina' => null, 'alternativas' => null, 'datos' => [], 'conmutador' => null])
```

`<x-sitio.seo …/>` pasa a `<x-sitio.seo :titulo="$titulo" :descripcion="$descripcion" :imagen="$imagen" :alternativas="$alternativas" :datos="$datos" />` y `<x-sitio.cabecera :pagina="$pagina" />` pasa a `<x-sitio.cabecera :pagina="$pagina" :alternativas="$conmutador ?? $alternativas" />`.

En `resources/views/components/sitio/cabecera.blade.php`: `@props(['pagina' => null])` pasa a `@props(['pagina' => null, 'alternativas' => null])`; la línea `$alternativas = \App\Support\Sitio\Idioma::alternativas();` pasa a `$alternativas = is_array($alternativas) ? $alternativas : \App\Support\Sitio\Idioma::alternativas();`; y en `$enlaces`, después de `'estudio' => …,`, se agrega la entrada condicionada:

```php
        ...(\Laravel\Pennant\Feature::active('plantillas') ? ['plantillas' => [$ruta('plantillas'), __('plantillas.nav')]] : []),
```

En `resources/views/components/imagen.blade.php`: en `@props`, agregar `'carga' => null,` (después de `'prioritaria' => false,`), documentarla en el bloque de comentario (`@param string|null $carga «eager» para imágenes sobre el pliegue que no son el LCP`) y reemplazar el bloque `@else loading="lazy"` por:

```blade
    @else
        loading="{{ $carga === 'eager' ? 'eager' : 'lazy' }}"
        decoding="async"
    @endif
```

En `app/Support/Sitio/Idioma.php`: `PAGINAS_BILINGUES` pasa a `['portada', 'plataforma', 'estudio', 'precios', 'contacto', 'plantillas']` y se agrega:

```php
    /**
     * Dirección relativa de una plantilla (mismo slug en los dos idiomas, D13):
     * `ver` → la ficha, `personalizar`, `descargar`.
     */
    public static function rutaDePlantilla(string $slug, string $idioma, string $accion = 'ver'): string
    {
        $nombre = $idioma === self::PREDETERMINADO ? "sitio.plantillas.{$accion}" : "sitio.{$idioma}.plantillas.{$accion}";

        return route($nombre, ['plantilla' => $slug], false);
    }
```

`app/Support/Plantillas/DatosEstructurados.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Plantillas;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateCategory;
use App\Support\Sitio\Direccion;
use App\Support\Sitio\Idioma;
use Illuminate\Support\Collection;

/**
 * JSON-LD de plantillas (spec §9.1): índice = CollectionPage + ItemList; ficha =
 * CreativeWork (SIN `offers`: no hay precio que declarar, D7) + BreadcrumbList.
 * Todo absoluto desde app.url (Direccion), nunca desde el host de la petición.
 */
final class DatosEstructurados
{
    /**
     * @param  Collection<int, array{categoria: SiteTemplateCategory, plantillas: Collection<int, SiteTemplate>}>  $grupos
     * @return list<array<string, mixed>>
     */
    public static function indice(Collection $grupos, string $idioma): array
    {
        $elementos = [];
        $posicion = 1;

        foreach ($grupos as $grupo) {
            foreach ($grupo['plantillas'] as $plantilla) {
                $elementos[] = [
                    '@type' => 'ListItem',
                    'position' => $posicion++,
                    'url' => Direccion::absoluta(Idioma::rutaDePlantilla($plantilla->slug, $idioma)),
                    'name' => (string) $plantilla->texto('name', $idioma),
                ];
            }
        }

        return [[
            '@context' => 'https://schema.org',
            '@type' => 'CollectionPage',
            'name' => __('plantillas.indice.titulo'),
            'inLanguage' => $idioma,
            'url' => Direccion::absoluta(Idioma::ruta('plantillas', $idioma)),
            'mainEntity' => ['@type' => 'ItemList', 'itemListElement' => $elementos],
        ]];
    }

    /** @return list<array<string, mixed>> */
    public static function ficha(SiteTemplate $plantilla, string $idioma): array
    {
        $url = Direccion::absoluta(Idioma::rutaDePlantilla($plantilla->slug, $idioma));
        $nombre = (string) $plantilla->texto('name', $idioma);

        return [
            array_filter([
                '@context' => 'https://schema.org',
                '@type' => 'CreativeWork',
                'name' => $nombre,
                'description' => $plantilla->texto('summary', $idioma),
                'inLanguage' => $idioma,
                'genre' => $plantilla->category->nombre($idioma),
                'url' => $url,
                'image' => $plantilla->cover !== null ? Direccion::absoluta($plantilla->cover->url()) : null,
            ], fn (mixed $valor): bool => $valor !== null && $valor !== ''),
            [
                '@context' => 'https://schema.org',
                '@type' => 'BreadcrumbList',
                'itemListElement' => [
                    ['@type' => 'ListItem', 'position' => 1, 'name' => __('plantillas.migas.inicio'), 'item' => Direccion::absoluta(Idioma::ruta('portada', $idioma))],
                    ['@type' => 'ListItem', 'position' => 2, 'name' => __('plantillas.indice.titulo'), 'item' => Direccion::absoluta(Idioma::ruta('plantillas', $idioma))],
                    ['@type' => 'ListItem', 'position' => 3, 'name' => $nombre, 'item' => $url],
                ],
            ],
        ];
    }
}
```

`lang/es/plantillas.php`:

```php
<?php

return [
    'nav' => 'Plantillas',
    'migas' => ['inicio' => 'Inicio'],
    'indice' => [
        'titulo' => 'Plantillas web por rubro',
        'descripcion' => 'Plantillas web para 48 rubros, con tres tratamientos visuales cada una, para personalizar y pedir al Estudio.',
        'h1' => 'Plantillas web por rubro',
        'bajada' => 'Elige tu rubro, mira la demostración y pídela al Estudio.',
        'categorias' => 'Categorías',
        'vacio' => 'Todavía no hay plantillas publicadas en este idioma.',
        'ver_en_espanol' => 'Ver las plantillas en español',
    ],
    'aviso_combinaciones' => 'Son 48 rubros con 3 tratamientos visuales cada uno, no 144 diseños hechos desde cero.',
    'nivel_minimo' => 'Nivel mínimo',
    'ficha' => [
        'ver_plantilla' => 'Ver la plantilla',
        'estilos' => 'Tres tratamientos visuales',
        'miniatura' => 'Vista del estilo :estilo',
        'incluye' => 'Qué incluye',
        'paginas' => 'Páginas',
        'modulos' => 'Módulos',
        'niveles' => 'Niveles y sistemas',
        'nivel' => 'Nivel',
        'sistemas' => 'Sistemas que habilita',
        'pos' => 'Punto de venta',
        'si' => 'Sí',
        'no' => 'No',
        'es_minimo' => 'Nivel mínimo de esta plantilla',
        'precios' => 'Ver precios',
        'precios_nota' => 'Los niveles de la plantilla no son planes ni precios: los precios están en la página de precios.',
        'requisitos' => 'Requisitos',
        'aviso_titulo' => 'Aviso',
        'aviso' => 'Plantilla de ejemplo en borrador: marcas, productos e imágenes son ilustrativos; las fotos de terceros tienen su licencia y crédito; las imágenes generadas con IA están rotuladas; revisa precios, impuestos y textos legales antes de publicar un negocio real.',
        'creditos' => 'Créditos de las imágenes',
        'imagen_ia' => 'Imagen generada con IA (concepto ficticio)',
        'personalizar' => 'Personalizar y ver demo',
        'ver_demo' => 'Ver la demostración',
        'pedir' => 'Pedir esta plantilla',
        'descargar' => 'Descargar pack',
        'volver' => 'Volver a las plantillas',
        'demo_en_espanol' => 'La demostración está en español.',
    ],
];
```

`lang/en/plantillas.php`:

```php
<?php

return [
    'nav' => 'Templates',
    'migas' => ['inicio' => 'Home'],
    'indice' => [
        'titulo' => 'Website templates by industry',
        'descripcion' => 'Website templates for 48 industries, each with three visual treatments, ready to customize and order from the Studio.',
        'h1' => 'Website templates by industry',
        'bajada' => 'Pick your industry, try the demo and order it from the Studio.',
        'categorias' => 'Categories',
        'vacio' => 'No templates are published in English yet: for now they are in Spanish.',
        'ver_en_espanol' => 'See the templates in Spanish',
    ],
    'aviso_combinaciones' => 'These are 48 industries with 3 visual treatments each, not 144 designs made from scratch.',
    'nivel_minimo' => 'Minimum level',
    'ficha' => [
        'ver_plantilla' => 'View template',
        'estilos' => 'Three visual treatments',
        'miniatura' => ':estilo style preview',
        'incluye' => 'What is included',
        'paginas' => 'Pages',
        'modulos' => 'Modules',
        'niveles' => 'Levels and systems',
        'nivel' => 'Level',
        'sistemas' => 'Systems it enables',
        'pos' => 'Point of sale',
        'si' => 'Yes',
        'no' => 'No',
        'es_minimo' => 'Minimum level for this template',
        'precios' => 'See pricing',
        'precios_nota' => 'Template levels are not plans or prices: prices are on the pricing page.',
        'requisitos' => 'Requirements',
        'aviso_titulo' => 'Notice',
        'aviso' => 'Draft sample template: brands, products and images are illustrative; third-party photos carry their licence and credit; AI-generated images are labelled; review prices, taxes and legal texts before publishing a real business.',
        'creditos' => 'Image credits',
        'imagen_ia' => 'AI-generated image (fictional concept)',
        'personalizar' => 'Customize and try the demo',
        'ver_demo' => 'Try the demo',
        'pedir' => 'Order this template',
        'descargar' => 'Download pack',
        'volver' => 'Back to templates',
        'demo_en_espanol' => 'The demo is in Spanish.',
    ],
];
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/SeoDePlantillasTest.php tests/Feature/Sitio`
Expected: PASS salvo `CacheDeLaPortadaTest` (rojo conocido por falta del registro, «Cómo se ejecuta» punto 2). El caso «arma CreativeWork» necesita las rutas de las Tareas 21 y 22: si se corre antes, queda rojo por `Route [sitio.plantillas.ver] not defined`; el implementador lo marca `->skip(fn (): bool => ! Illuminate\Support\Facades\Route::has('sitio.plantillas.ver'), 'rutas de la Tarea 22')` y lo quita en la Tarea 22.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Support/Plantillas/DatosEstructurados.php lang/es/plantillas.php lang/en/plantillas.php tests/Feature/Plantillas/SeoDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Sitio: SEO por página con idiomas propios y JSON-LD extra escapado, y textos de plantillas en los dos idiomas, para que cada ficha anuncie solo los idiomas que existen" -- resources/views/components/sitio/seo.blade.php resources/views/components/sitio/layout.blade.php resources/views/components/sitio/cabecera.blade.php resources/views/components/imagen.blade.php app/Support/Sitio/Idioma.php app/Support/Plantillas/DatosEstructurados.php lang/es/plantillas.php lang/en/plantillas.php tests/Feature/Plantillas/SeoDePlantillasTest.php
```

---

### Task 21: Índice `/plantillas` y `/en/templates`

**Nivel:** estándar · **Reglas:** `.ai/rules/sitio-publico.md` entera, skill `blade-livewire-design`, spec §9.1

**Files:**
- Modify: `routes/sitio.php`
- Create: `app/Http/Controllers/Sitio/PlantillasController.php` (método `indice`; `ver` llega en la Tarea 22)
- Create: `resources/views/sitio/plantillas/indice.blade.php`
- Create: `resources/views/sitio/plantillas/partials/tarjeta.blade.php`
- Test: `tests/Feature/Plantillas/IndiceDePlantillasTest.php`

**Interfaces:**
- Consumes: `CatalogoDePlantillas::porCategoria()`, `DatosEstructurados::indice()`, `RespuestaPublica::conEtag()`, `Idioma`.
- Produces: rutas `sitio.plantillas` (`GET /plantillas`) y `sitio.en.plantillas` (`GET /en/templates`), ambas con `feature:plantillas`; partial `sitio.plantillas.partials.tarjeta` (`$plantilla`, `$idioma`, `$carga`).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('app.url', 'https://hefesto-studio.cl');
    Feature::activate('plantillas');
});

it('con la feature apagada no existe', function () {
    Feature::deactivate('plantillas');

    $this->get('/plantillas')->assertNotFound();
    $this->get('/en/templates')->assertNotFound();
});

it('lista las publicadas por categoría, sin borradores ni precios', function () {
    SiteTemplate::factory()->publicada()->create(['name_es' => 'Cafetería publicada']);
    SiteTemplate::factory()->create(['name_es' => 'Borrador escondido']);

    $html = $this->get('/plantillas')->assertOk()->getContent();

    expect($html)->toContain('Cafetería publicada')
        ->and($html)->not->toContain('Borrador escondido')
        ->and($html)->not->toContain('CLP')
        ->and(substr_count($html, '<h1'))->toBe(1)
        ->and($html)->toContain('Nivel mínimo')
        ->and($html)->toContain('href="/plantillas/');
});

it('no arranca sesión, no emite cookies y es cacheable con ETag y 304', function () {
    SiteTemplate::factory()->publicada()->create();

    $respuesta = $this->get('/plantillas')->assertOk();
    $etag = $respuesta->headers->get('ETag');

    expect($respuesta->headers->getCookies())->toBe([])
        ->and((string) $respuesta->headers->get('Cache-Control'))->toContain('public')
        ->and($etag)->not->toBeNull()
        ->and((string) $respuesta->headers->get('Content-Security-Policy'))->toContain("script-src 'self'");

    $this->get('/plantillas', ['If-None-Match' => $etag])->assertStatus(304);
});

it('en inglés lista solo las que tienen inglés y, si no hay ninguna, lo dice y enlaza al español', function () {
    SiteTemplate::factory()->publicada()->create(['name_es' => 'Solo español']);

    $this->get('/en/templates')->assertOk()
        ->assertSee('for now they are in Spanish')
        ->assertSee('href="/plantillas" hreflang="es"', false)
        ->assertDontSee('Solo español');

    SiteTemplate::factory()->publicada()->conIngles()->create(['name_en' => 'Coffee shop EN']);

    $this->get('/en/templates')->assertSee('Coffee shop EN')->assertSee('href="/en/templates/', false);
});

it('declara CollectionPage e ItemList y canonical a sí misma', function () {
    SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria']);

    $html = $this->get('/plantillas')->getContent();

    expect($html)->toContain('"@type":"CollectionPage"')
        ->and($html)->toContain('"@type":"ItemList"')
        ->and($html)->toContain('<link rel="canonical" href="https://hefesto-studio.cl/plantillas">');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/IndiceDePlantillasTest.php`
Expected: FAIL — 404 en `/plantillas` con la feature encendida.

- [ ] **Step 3: Implementación mínima**

En `routes/sitio.php`: agregar `use App\Http\Controllers\Sitio\PlantillasController;`; dentro del grupo español (después de `sitio.precios`):

```php
    Route::middleware('feature:plantillas')->group(function (): void {
        Route::get('/plantillas', [PlantillasController::class, 'indice'])->name('sitio.plantillas');
    });
```

y dentro del grupo inglés (después de `precios`):

```php
    Route::middleware('feature:plantillas')->group(function (): void {
        Route::get('/templates', [PlantillasController::class, 'indice'])->name('plantillas');
    });
```

`app/Http/Controllers/Sitio/PlantillasController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Sitio;

use App\Support\Plantillas\CatalogoDePlantillas;
use App\Support\Plantillas\DatosEstructurados;
use App\Support\Sitio\Idioma;
use App\Support\Sitio\RespuestaPublica;
use Illuminate\Http\Response;

/**
 * Plantillas en la landing (spec §9.1): Blade completo sin JavaScript, igual para
 * todo el mundo, cacheable con ETag sin nonce (RespuestaPublica). Solo
 * publicadas: un borrador es 404, no 403 (no se confirma que existe).
 */
final class PlantillasController
{
    public function indice(CatalogoDePlantillas $catalogo): Response
    {
        $idioma = Idioma::actual();
        $grupos = $catalogo->porCategoria($idioma);

        return RespuestaPublica::conEtag(view('sitio.plantillas.indice', [
            'idioma' => $idioma,
            'grupos' => $grupos,
            'datos' => DatosEstructurados::indice($grupos, $idioma),
        ])->render());
    }
}
```

`resources/views/sitio/plantillas/partials/tarjeta.blade.php`:

```blade
{{--
    Tarjeta de una plantilla en /plantillas y en la portada. Sin precio (D7): el
    nivel mínimo va por NOMBRE. Miniatura con dimensiones reales y srcset; la
    primera fila llega con carga="eager" (no es el LCP, no lleva fetchpriority).
--}}
@php
    $miniatura = $plantilla->images->first(fn ($imagen) => $imagen->role === \App\Models\SiteTemplateImage::ROL_MINIATURA && $imagen->style?->code === 'editorial')
        ?? $plantilla->cover;
    $nombre = (string) $plantilla->texto('name', $idioma);
@endphp
<article class="flex h-full flex-col overflow-hidden rounded-lg border border-borde bg-superficie">
    @if ($miniatura)
        <x-imagen :src="$miniatura->url()" :ancho="$miniatura->width" :alto="$miniatura->height"
            :alt="$miniatura->alt($idioma)" :carga="$carga ?? null"
            srcset="{{ $miniatura->srcset() }}" sizes="(min-width: 1024px) 33vw, (min-width: 640px) 50vw, 100vw" class="w-full" />
    @endif
    <div class="flex flex-1 flex-col gap-2 p-5">
        <h3 class="text-lg font-semibold">
            <a href="{{ \App\Support\Sitio\Idioma::rutaDePlantilla($plantilla->slug, $idioma) }}" class="hover:underline">{{ $nombre }}</a>
        </h3>
        @if ($plantilla->texto('summary', $idioma))
            <p class="text-atenuado">{{ $plantilla->texto('summary', $idioma) }}</p>
        @endif
        <p class="mt-auto text-sm"><span class="font-semibold">{{ __('plantillas.nivel_minimo') }}:</span> {{ $plantilla->minimumPlanLevel->nombre($idioma) }}</p>
    </div>
</article>
```

`resources/views/sitio/plantillas/indice.blade.php`:

```blade
{{--
    /plantillas y /en/templates (spec §9.1). Secciones por categoría con índice de
    anclas: sin filtros con JavaScript, 48 elementos se recorren con anclas. En
    inglés solo las que tienen inglés completo; si no hay, se dice en texto.
--}}
<x-sitio.layout :titulo="__('plantillas.indice.titulo')" :descripcion="__('plantillas.indice.descripcion')" pagina="plantillas" :datos="$datos">
    <section class="page-hero" aria-labelledby="plantillas-h1">
        <div class="wrap">
            <h1 id="plantillas-h1">{{ __('plantillas.indice.h1') }}</h1>
            <p>{{ __('plantillas.indice.bajada') }}</p>
            <p class="text-sm text-atenuado">{{ __('plantillas.aviso_combinaciones') }}</p>
        </div>
    </section>

    @if ($grupos->isEmpty())
        <section class="page-section">
            <div class="wrap">
                <p role="note">{{ __('plantillas.indice.vacio') }}</p>
                @if ($idioma !== 'es')
                    <p><a href="{{ \App\Support\Sitio\Idioma::ruta('plantillas', 'es') }}" hreflang="es" lang="es" class="underline">{{ __('plantillas.indice.ver_en_espanol') }}</a></p>
                @endif
            </div>
        </section>
    @else
        <nav class="page-section" aria-label="{{ __('plantillas.indice.categorias') }}">
            <div class="wrap">
                <ul class="flex flex-wrap gap-3">
                    @foreach ($grupos as $grupo)
                        <li><a class="nav-link inline-flex min-h-11 items-center" href="#categoria-{{ $grupo['categoria']->code }}">{{ $grupo['categoria']->nombre($idioma) }}</a></li>
                    @endforeach
                </ul>
            </div>
        </nav>

        @foreach ($grupos as $indiceDeGrupo => $grupo)
            <section class="page-section" aria-labelledby="categoria-{{ $grupo['categoria']->code }}">
                <div class="wrap">
                    <h2 id="categoria-{{ $grupo['categoria']->code }}">{{ $grupo['categoria']->nombre($idioma) }}</h2>
                    <ul class="mt-6 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
                        @foreach ($grupo['plantillas'] as $indice => $plantilla)
                            <li>@include('sitio.plantillas.partials.tarjeta', ['plantilla' => $plantilla, 'idioma' => $idioma, 'carga' => $indiceDeGrupo === 0 && $indice < 3 ? 'eager' : null])</li>
                        @endforeach
                    </ul>
                </div>
            </section>
        @endforeach
    @endif
</x-sitio.layout>
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/IndiceDePlantillasTest.php tests/Feature/Sitio/PortadaTest.php tests/Feature/GridsDeLasVistasTienenColumnaMovilTest.php tests/Feature/DisenoConsistenteTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Http/Controllers/Sitio/PlantillasController.php resources/views/sitio/plantillas tests/Feature/Plantillas/IndiceDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Sitio: índice de plantillas en Blade por categoría, sin JavaScript ni sesión, cacheable con ETag y solo en el idioma que existe, detrás de la feature apagada" -- routes/sitio.php app/Http/Controllers/Sitio/PlantillasController.php resources/views/sitio/plantillas/indice.blade.php resources/views/sitio/plantillas/partials/tarjeta.blade.php tests/Feature/Plantillas/IndiceDePlantillasTest.php
```

---

### Task 22: Ficha `/plantillas/{slug}` y `/en/templates/{slug}`

**Nivel:** estándar · **Reglas:** `.ai/rules/sitio-publico.md` entera («Nada simulado»: pedidos por `x-sitio.consulta`), skill `blade-livewire-design`, spec §9.1, §10.3, D7, D10

**Files:**
- Modify: `routes/sitio.php`
- Modify: `app/Http/Controllers/Sitio/PlantillasController.php` (método `ver`)
- Create: `resources/views/sitio/plantillas/ficha.blade.php`
- Test: `tests/Feature/Plantillas/FichaDePlantillaTest.php`

**Interfaces:**
- Consumes: `CatalogoDePlantillas::{porSlug, niveles, estilos}`, `TextosLegales::aprobados()`, `DatosEstructurados::ficha()`, `Idioma::rutaDePlantilla()`, `Feature::active('plantillas-descargas')`.
- Produces: rutas `sitio.plantillas.ver` (`GET /plantillas/{plantilla}`) y `sitio.en.plantillas.ver` (`GET /en/templates/{plantilla}`), `{plantilla}` con `[a-z0-9]+(?:-[a-z0-9]+)*`. Los enlaces a la vista previa, al personalizador y a la descarga se pintan solo si sus rutas existen (`Route::has`), así esta tarea se puede mergear antes de las F4–F6.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('app.url', 'https://hefesto-studio.cl');
    Feature::activate('plantillas');
});

it('muestra la ficha publicada completa y escapa los textos', function () {
    $plantilla = SiteTemplate::factory()->publicada()->create([
        'slug' => 'cafeteria',
        'name_es' => 'Cafetería <script>alert(1)</script>',
        'description_es' => "Primer párrafo.\n\nSegundo <b>párrafo</b>.",
        'requirements_es' => ['Agenda y reservas requieren un módulo adicional.'],
    ]);
    SiteTemplateVersion::query()->whereKey($plantilla->current_version_id)->update(['photo_credits' => json_encode([
        ['archivo' => 'coffee.webp', 'licencia' => 'unsplash', 'credito' => 'Nathan Dumlao', 'url' => 'https://unsplash.com/photos/wl5lJvJhkRM'],
        ['archivo' => 'hero.webp', 'licencia' => 'ia', 'credito' => 'Imagen generada con IA (concepto ficticio)', 'url' => null],
    ])]);

    $html = $this->get('/plantillas/cafeteria')->assertOk()->getContent();

    expect(substr_count($html, '<h1'))->toBe(1)
        ->and($html)->toContain('Cafetería &lt;script&gt;alert(1)&lt;/script&gt;')
        ->and($html)->toContain('<p>Primer párrafo.</p>')
        ->and($html)->toContain('Segundo &lt;b&gt;párrafo&lt;/b&gt;.')
        ->and($html)->toContain('fetchpriority="high"')
        ->and($html)->toContain('Agenda y reservas requieren un módulo adicional.')
        ->and($html)->toContain('Plantilla de ejemplo en borrador')
        ->and($html)->toContain('Nathan Dumlao')
        ->and($html)->toContain('rel="noopener nofollow"')
        ->and($html)->toContain('Imagen generada con IA')
        ->and($html)->toContain('href="/precios"')
        ->and($html)->not->toContain('Descargar pack');
});

it('la tabla de niveles dice los sistemas en texto y marca el mínimo sin precio', function () {
    $basico = SiteTemplatePlanLevel::factory()->codigo('basico', ['wordpress', 'woocommerce', 'odoo'])->create(['sort' => 1]);
    SiteTemplatePlanLevel::factory()->codigo('premium', ['wordpress', 'invoiceninja'])->create(['sort' => 3, 'includes_pos' => true]);
    SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria', 'minimum_plan_level_id' => $basico->id]);

    $this->get('/plantillas/cafeteria')
        ->assertSee('WooCommerce')
        ->assertSee('Invoice Ninja')
        ->assertSee('Nivel mínimo de esta plantilla')
        ->assertDontSee('CLP');
});

it('un borrador, un slug inexistente o un slug inválido dan 404', function () {
    SiteTemplate::factory()->create(['slug' => 'borrador']);

    $this->get('/plantillas/borrador')->assertNotFound();
    $this->get('/plantillas/no-existe')->assertNotFound();
    $this->get('/plantillas/Mayus')->assertNotFound();
    $this->get('/plantillas/..%2F..')->assertNotFound();
});

it('en inglés existe solo con los textos en inglés completos, y solo entonces se anuncia hreflang en', function () {
    SiteTemplate::factory()->publicada()->create(['slug' => 'solo-es']);
    SiteTemplate::factory()->publicada()->conIngles()->create(['slug' => 'bilingue']);

    $this->get('/en/templates/solo-es')->assertNotFound();
    $this->get('/plantillas/solo-es')->assertDontSee('hreflang="en"', false);

    $this->get('/plantillas/bilingue')->assertSee('hreflang="en" href="https://hefesto-studio.cl/en/templates/bilingue"', false);
    $this->get('/en/templates/bilingue')->assertOk()->assertSee('Coffee shop')->assertSee('The demo is in Spanish.');
});

it('pedir la plantilla enlaza al flujo real o dice en texto que está cerrado', function () {
    SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria']);

    $this->get('/plantillas/cafeteria')->assertSee('data-consulta-cerrada', false);

    aprobarTextosLegales();
    $this->get('/plantillas/cafeteria')->assertSee('href="/app/estudio/nuevo"', false);
});

it('sin sesión ni cookies, con ETag y 304', function () {
    SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria']);

    $respuesta = $this->get('/plantillas/cafeteria');

    expect($respuesta->headers->getCookies())->toBe([]);
    $this->get('/plantillas/cafeteria', ['If-None-Match' => $respuesta->headers->get('ETag')])->assertStatus(304);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/FichaDePlantillaTest.php`
Expected: FAIL — 404 en `/plantillas/cafeteria` publicada.

- [ ] **Step 3: Implementación mínima**

En `routes/sitio.php`, dentro del `feature:plantillas` español:

```php
        Route::get('/plantillas/{plantilla}', [PlantillasController::class, 'ver'])
            ->where('plantilla', '[a-z0-9]+(?:-[a-z0-9]+)*')
            ->name('sitio.plantillas.ver');
```

y dentro del `feature:plantillas` inglés:

```php
        Route::get('/templates/{plantilla}', [PlantillasController::class, 'ver'])
            ->where('plantilla', '[a-z0-9]+(?:-[a-z0-9]+)*')
            ->name('plantillas.ver');
```

En `app/Http/Controllers/Sitio/PlantillasController.php` agregar `use App\Support\Legal\TextosLegales;`, `use Illuminate\Support\Facades\Route;`, `use Laravel\Pennant\Feature;` y:

```php
    public function ver(string $plantilla, CatalogoDePlantillas $catalogo, TextosLegales $textos): Response
    {
        $idioma = Idioma::actual();
        $registro = $catalogo->porSlug($plantilla);

        abort_if($registro === null || ($idioma !== 'es' && ! $registro->tieneIngles()), 404);

        $version = $registro->currentVersion;
        $alternativas = ['es' => Idioma::rutaDePlantilla($registro->slug, 'es')];

        if ($registro->tieneIngles()) {
            $alternativas['en'] = Idioma::rutaDePlantilla($registro->slug, 'en');
        }

        return RespuestaPublica::conEtag(view('sitio.plantillas.ficha', [
            'idioma' => $idioma,
            'plantilla' => $registro,
            'version' => $version,
            'niveles' => $catalogo->niveles(),
            'estilos' => $catalogo->estilos()->filter(fn ($estilo): bool => in_array($estilo->code, $version?->views_available ?? [], true))->values(),
            'registroAbierto' => $textos->aprobados(),
            'alternativas' => $alternativas,
            'conmutador' => [...$alternativas, 'en' => $alternativas['en'] ?? Idioma::ruta('plantillas', 'en')],
            'datos' => DatosEstructurados::ficha($registro, $idioma),
            'hayVistaPrevia' => Route::has('sitio.plantillas.vista'),
            'hayPersonalizador' => Route::has('sitio.plantillas.personalizar'),
            'hayDescarga' => Route::has('sitio.plantillas.descargar') && Feature::active('plantillas-descargas') && $version?->download_path !== null,
        ])->render());
    }
```

`resources/views/sitio/plantillas/ficha.blade.php`:

```blade
{{--
    Ficha de una plantilla (spec §9.1). Un solo <h1>; la portada es el LCP
    (prioritaria); la descripción en párrafos ESCAPADOS (nunca {!! !!}); niveles
    con texto, nunca solo color; sin precios (D7). Pedir = flujo real del Estudio
    (x-sitio.consulta, D10). Las llamadas a la demo, al personalizador y a la
    descarga existen solo si su ruta existe y, la descarga, si su interruptor
    está encendido.
--}}
@php
    $nombre = (string) $plantilla->texto('name', $idioma);
    $seoTitulo = $plantilla->texto('seo_title', $idioma) ?? $nombre;
    $seoDescripcion = $plantilla->texto('seo_description', $idioma) ?? $plantilla->texto('summary', $idioma);
    $portada = $plantilla->cover;
    $minimo = $plantilla->minimumPlanLevel;
    $creditos = collect($version?->photo_credits ?? []);
@endphp
<x-sitio.layout :titulo="$seoTitulo" :descripcion="$seoDescripcion" pagina="plantillas"
    :imagen="$portada ? ['src' => $portada->url()] : null" :alternativas="$alternativas" :conmutador="$conmutador" :datos="$datos">
    <section class="page-hero" aria-labelledby="plantilla-h1">
        <div class="wrap">
            <p><a href="{{ \App\Support\Sitio\Idioma::ruta('plantillas', $idioma) }}" class="underline">{{ __('plantillas.ficha.volver') }}</a></p>
            <h1 id="plantilla-h1">{{ $nombre }}</h1>
            @if ($plantilla->texto('summary', $idioma))
                <p>{{ $plantilla->texto('summary', $idioma) }}</p>
            @endif
            <p class="text-sm"><span class="font-semibold">{{ __('plantillas.nivel_minimo') }}:</span> {{ $minimo->nombre($idioma) }}</p>
            <div class="mt-6 flex flex-wrap items-center gap-4">
                @if ($hayPersonalizador)
                    <a class="btn btn-primary" href="{{ \App\Support\Sitio\Idioma::rutaDePlantilla($plantilla->slug, $idioma, 'personalizar') }}">{{ __('plantillas.ficha.personalizar') }}</a>
                @elseif ($hayVistaPrevia)
                    <a class="btn btn-primary" href="{{ route('sitio.plantillas.vista', ['plantilla' => $plantilla->slug, 'vista' => 'editorial'], false) }}" hreflang="es">{{ __('plantillas.ficha.ver_demo') }}</a>
                @endif
                <x-sitio.consulta :abierto="$registroAbierto" modo="estudio" :texto="__('plantillas.ficha.pedir')" clase="btn" />
                @if ($hayDescarga)
                    <a class="btn" href="{{ \App\Support\Sitio\Idioma::rutaDePlantilla($plantilla->slug, $idioma, 'descargar') }}">{{ __('plantillas.ficha.descargar') }}</a>
                @endif
            </div>
            @if ($idioma !== 'es')
                <p class="mt-3 text-sm text-atenuado">{{ __('plantillas.ficha.demo_en_espanol') }}</p>
            @endif
        </div>
    </section>

    @if ($portada)
        <section class="page-section">
            <div class="wrap">
                <x-imagen :src="$portada->url()" :ancho="$portada->width" :alto="$portada->height" :alt="$portada->alt($idioma)"
                    prioritaria srcset="{{ $portada->srcset() }}" sizes="(min-width: 1280px) 1200px, 100vw" class="w-full rounded-lg" />
            </div>
        </section>
    @endif

    <section class="page-section">
        <div class="wrap max-w-3xl">
            @foreach ($plantilla->parrafos($idioma) as $parrafo)
                <p>{{ $parrafo }}</p>
            @endforeach
        </div>
    </section>

    @php($miniaturas = $plantilla->images->filter(fn ($imagen) => $imagen->role === \App\Models\SiteTemplateImage::ROL_MINIATURA && $estilos->contains('id', $imagen->site_template_style_id)))
    @if ($miniaturas->isNotEmpty())
        <section class="page-section" aria-labelledby="plantilla-estilos">
            <div class="wrap">
                <h2 id="plantilla-estilos">{{ __('plantillas.ficha.estilos') }}</h2>
                <ul class="mt-6 grid grid-cols-1 gap-6 sm:grid-cols-3">
                    @foreach ($miniaturas as $miniatura)
                        <li>
                            <figure>
                                <x-imagen :src="$miniatura->url()" :ancho="$miniatura->width" :alto="$miniatura->height" :alt="$miniatura->alt($idioma)"
                                    srcset="{{ $miniatura->srcset() }}" sizes="(min-width: 640px) 33vw, 100vw" class="w-full rounded-lg" />
                                <figcaption class="mt-2 text-sm">{{ $miniatura->style?->nombre($idioma) }}</figcaption>
                            </figure>
                        </li>
                    @endforeach
                </ul>
            </div>
        </section>
    @endif

    @if ($version)
        <section class="page-section" aria-labelledby="plantilla-incluye">
            <div class="wrap grid grid-cols-1 gap-8 md:grid-cols-2">
                <div>
                    <h2 id="plantilla-incluye">{{ __('plantillas.ficha.incluye') }}</h2>
                    <h3 class="mt-4 font-semibold">{{ __('plantillas.ficha.paginas') }}</h3>
                    <ul class="list-disc ps-5">
                        @foreach ((array) ($version->pack['pages'] ?? []) as $pagina)
                            <li>{{ $pagina }}</li>
                        @endforeach
                    </ul>
                </div>
                <div>
                    <h3 class="mt-4 font-semibold md:mt-12">{{ __('plantillas.ficha.modulos') }}</h3>
                    <ul class="list-disc ps-5">
                        @foreach ((array) ($version->pack['modules'] ?? []) as $modulo)
                            <li>{{ $modulo }}</li>
                        @endforeach
                    </ul>
                </div>
            </div>
        </section>
    @endif

    <section class="page-section" aria-labelledby="plantilla-niveles">
        <div class="wrap">
            <h2 id="plantilla-niveles">{{ __('plantillas.ficha.niveles') }}</h2>
            <div class="mt-6 overflow-x-auto">
                <table class="w-full text-start">
                    <caption class="sr-only">{{ __('plantillas.ficha.niveles') }}</caption>
                    <thead>
                        <tr>
                            <th scope="col" class="text-start">{{ __('plantillas.ficha.nivel') }}</th>
                            <th scope="col" class="text-start">{{ __('plantillas.ficha.sistemas') }}</th>
                            <th scope="col" class="text-start">{{ __('plantillas.ficha.pos') }}</th>
                        </tr>
                    </thead>
                    <tbody>
                        @foreach ($niveles as $nivel)
                            <tr>
                                <th scope="row" class="text-start">
                                    {{ $nivel->nombre($idioma) }}
                                    @if ($nivel->id === $minimo->id)
                                        <span class="block text-sm font-normal">({{ __('plantillas.ficha.es_minimo') }})</span>
                                    @endif
                                </th>
                                <td>{{ collect($nivel->sistemas())->map(fn ($sistema) => $sistema->etiqueta())->implode(', ') }}</td>
                                <td>{{ $nivel->includes_pos ? __('plantillas.ficha.si') : __('plantillas.ficha.no') }}</td>
                            </tr>
                        @endforeach
                    </tbody>
                </table>
            </div>
            <p class="mt-3 text-sm">{{ __('plantillas.ficha.precios_nota') }} <a href="{{ \App\Support\Sitio\Idioma::ruta('precios', $idioma) }}" class="underline">{{ __('plantillas.ficha.precios') }}</a></p>
        </div>
    </section>

    @if ($plantilla->lista('requirements', $idioma) !== [])
        <section class="page-section" aria-labelledby="plantilla-requisitos">
            <div class="wrap max-w-3xl">
                <h2 id="plantilla-requisitos">{{ __('plantillas.ficha.requisitos') }}</h2>
                <ul class="list-disc ps-5">
                    @foreach ($plantilla->lista('requirements', $idioma) as $requisito)
                        <li>{{ $requisito }}</li>
                    @endforeach
                </ul>
            </div>
        </section>
    @endif

    <section class="page-section" aria-labelledby="plantilla-aviso">
        <div class="wrap max-w-3xl">
            <h2 id="plantilla-aviso">{{ __('plantillas.ficha.aviso_titulo') }}</h2>
            <p role="note">{{ __('plantillas.ficha.aviso') }}</p>
            <p class="text-sm text-atenuado">{{ __('plantillas.aviso_combinaciones') }}</p>

            @php($imagenesConCredito = $plantilla->images->filter(fn ($imagen) => filled($imagen->credit)))
            @if ($creditos->isNotEmpty() || $imagenesConCredito->isNotEmpty())
                <h3 class="mt-6 font-semibold">{{ __('plantillas.ficha.creditos') }}</h3>
                <ul class="list-disc ps-5 text-sm">
                    @foreach ($creditos as $credito)
                        <li>
                            {{ $credito['archivo'] }}:
                            @if ($credito['licencia'] === 'ia')
                                {{ __('plantillas.ficha.imagen_ia') }}
                            @elseif ($credito['url'])
                                <a href="{{ $credito['url'] }}" rel="noopener nofollow" class="underline">{{ $credito['credito'] }}</a> ({{ $credito['licencia'] }})
                            @else
                                {{ $credito['credito'] }} ({{ $credito['licencia'] }})
                            @endif
                        </li>
                    @endforeach
                    @foreach ($imagenesConCredito as $imagen)
                        <li>
                            @if ($imagen->credit_url)
                                <a href="{{ $imagen->credit_url }}" rel="noopener nofollow" class="underline">{{ $imagen->credit }}</a>
                            @else
                                {{ $imagen->credit }}
                            @endif
                            ({{ $imagen->license === 'ia' ? __('plantillas.ficha.imagen_ia') : $imagen->license }})
                        </li>
                    @endforeach
                </ul>
            @endif
        </div>
    </section>
</x-sitio.layout>
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/FichaDePlantillaTest.php tests/Feature/Plantillas/SeoDePlantillasTest.php`
Expected: PASS (quitar el `->skip(...)` del caso «arma CreativeWork» si se agregó en la Tarea 20).

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add resources/views/sitio/plantillas/ficha.blade.php tests/Feature/Plantillas/FichaDePlantillaTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Sitio: ficha de plantilla en Blade con textos escapados, niveles en texto sin precios, avisos y créditos, y pedido por el flujo real del Estudio" -- routes/sitio.php app/Http/Controllers/Sitio/PlantillasController.php resources/views/sitio/plantillas/ficha.blade.php tests/Feature/Plantillas/FichaDePlantillaTest.php tests/Feature/Plantillas/SeoDePlantillasTest.php
```

---

### Task 23: Sitemap de plantillas

**Nivel:** barato · **Reglas:** `.ai/rules/sitio-publico.md` («Nuevas URLs públicas … `Sitemap::agregar()` … `SitemapTest`»), spec §9.1 «Sitemap»

**Files:**
- Create: `app/Support/Plantillas/UrlsDePlantillas.php`
- Modify: `app/Providers/PlantillasServiceProvider.php` (llamar `UrlsDePlantillas::registrar()` en `boot()`)
- Test: `tests/Feature/Plantillas/SitemapDePlantillasTest.php`

**Interfaces:**
- Consumes: `Sitemap`, `Url`, `CatalogoDePlantillas::publicadas()`, `Idioma::rutaDePlantilla()`, `Feature`.
- Produces: `UrlsDePlantillas::registrar(): void`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Support\Plantillas\UrlsDePlantillas;
use App\Support\Sitio\Sitemap;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('sitio.dominios_indexables', ['sistema.ejemplo.cl']);
    Sitemap::reiniciar();
    UrlsDePlantillas::registrar();
});

function sitemapDePlantillas(): string
{
    return (string) test()->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()->getContent();
}

it('con la feature apagada no anuncia URLs que dan 404', function () {
    SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria']);

    expect(sitemapDePlantillas())->not->toContain('/plantillas');
});

it('anuncia índices y publicadas; la versión inglesa solo si existe', function () {
    Feature::activate('plantillas');
    SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria']);
    SiteTemplate::factory()->publicada()->conIngles()->create(['slug' => 'bilingue']);
    SiteTemplate::factory()->create(['slug' => 'borrador']);

    $xml = sitemapDePlantillas();

    expect($xml)->toContain('<loc>https://sistema.ejemplo.cl/plantillas</loc>')
        ->and($xml)->toContain('<loc>https://sistema.ejemplo.cl/en/templates</loc>')
        ->and($xml)->toContain('<loc>https://sistema.ejemplo.cl/plantillas/cafeteria</loc>')
        ->and($xml)->toContain('<loc>https://sistema.ejemplo.cl/en/templates/bilingue</loc>')
        ->and($xml)->not->toContain('/en/templates/cafeteria')
        ->and($xml)->not->toContain('borrador')
        ->and($xml)->toContain('<lastmod>');
});

it('se refresca al publicar sin esperar la hora de caché', function () {
    Feature::activate('plantillas');
    sitemapDePlantillas();

    SiteTemplate::factory()->publicada()->create(['slug' => 'nueva']);
    SiteTemplate::query()->where('slug', 'nueva')->sole()->update(['featured' => true]);

    expect(sitemapDePlantillas())->toContain('/plantillas/nueva');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/SitemapDePlantillasTest.php`
Expected: FAIL — `Class "App\Support\Plantillas\UrlsDePlantillas" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Support/Plantillas/UrlsDePlantillas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Plantillas;

use App\Models\SiteTemplate;
use App\Support\Sitio\Idioma;
use App\Support\Sitio\Sitemap;
use App\Support\Sitio\Url;
use Laravel\Pennant\Feature;

/**
 * URLs de plantillas en el sitemap (spec §9.1): perezosas, solo publicadas, la
 * inglesa solo si existe, y nada con la feature apagada. La caché del sitemap la
 * olvida CacheDePlantillas::invalidar() al publicar o cambiar algo.
 */
final class UrlsDePlantillas
{
    public static function registrar(): void
    {
        Sitemap::agregar(function (): array {
            if (! Feature::active('plantillas')) {
                return [];
            }

            $urls = [
                new Url('/plantillas', changefreq: 'weekly', priority: 0.8),
                new Url('/en/templates', changefreq: 'weekly', priority: 0.6),
            ];

            foreach (app(CatalogoDePlantillas::class)->publicadas() as $plantilla) {
                $urls[] = new Url(Idioma::rutaDePlantilla($plantilla->slug, 'es'), lastmod: self::ultimoCambio($plantilla), changefreq: 'monthly', priority: 0.7);

                if ($plantilla->tieneIngles()) {
                    $urls[] = new Url(Idioma::rutaDePlantilla($plantilla->slug, 'en'), lastmod: self::ultimoCambio($plantilla), changefreq: 'monthly', priority: 0.5);
                }
            }

            return $urls;
        });
    }

    private static function ultimoCambio(SiteTemplate $plantilla): ?string
    {
        $fechas = array_filter([$plantilla->published_at, $plantilla->updated_at]);

        return $fechas === [] ? null : max($fechas)->toAtomString();
    }
}
```

En `app/Providers/PlantillasServiceProvider.php`, agregar `use App\Support\Plantillas\UrlsDePlantillas;` y, al final de `boot()`:

```php
        // Después de AppServiceProvider::boot(), que reinicia el Sitemap.
        UrlsDePlantillas::registrar();
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/SitemapDePlantillasTest.php tests/Feature/Sitio/SitemapTest.php tests/Feature/Sitio/RobotsTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Support/Plantillas/UrlsDePlantillas.php tests/Feature/Plantillas/SitemapDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Sitio: plantillas publicadas en el sitemap, solo con la feature encendida y la inglesa solo si existe, para no anunciar URLs que dan 404" -- app/Support/Plantillas/UrlsDePlantillas.php app/Providers/PlantillasServiceProvider.php tests/Feature/Plantillas/SitemapDePlantillasTest.php
```

---

### Task 24: Destacadas en la portada, enlace en la cabecera e imágenes `immutable`

**Nivel:** estándar · **Reglas:** `.ai/rules/sitio-publico.md` (ETag de la portada), spec §9.1 «Portada», §11

**Files:**
- Modify: `app/Http/Controllers/Sitio/PortadaController.php`
- Modify: `resources/views/sitio/portada.blade.php`
- Create: `resources/views/sitio/partials/plantillas-destacadas.blade.php`
- Modify: `docker/caddy/estaticos.caddyfile`
- Modify: `tests/Feature/CacheDeEstaticosTest.php` (caso nuevo)
- Test: `tests/Feature/Plantillas/PortadaConPlantillasTest.php`

**Interfaces:**
- Consumes: `CatalogoDePlantillas::destacadas()`, partial `sitio.plantillas.partials.tarjeta`.
- Produces: variable `$destacadas` en `sitio.portada`; regla Caddy `/storage/plantillas/*` → `immutable`.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/Plantillas/PortadaConPlantillasTest.php`:

```php
<?php

use App\Models\SiteTemplate;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Livewire\Livewire;

uses(RefreshDatabase::class);

beforeEach(fn () => Livewire::flushState());

it('con la feature apagada la portada no menciona plantillas', function () {
    SiteTemplate::factory()->publicada()->create(['featured' => true, 'name_es' => 'Cafetería destacada']);

    $this->get('/')->assertOk()->assertDontSee('Cafetería destacada')->assertDontSee('href="/plantillas"', false);
});

it('con la feature encendida muestra las destacadas, enlaza al índice desde la cabecera y cambia el ETag', function () {
    $antes = $this->get('/')->headers->get('ETag');

    Feature::activate('plantillas');
    SiteTemplate::factory()->publicada()->create(['featured' => true, 'name_es' => 'Cafetería destacada']);
    SiteTemplate::factory()->publicada()->create(['featured' => false, 'name_es' => 'No destacada']);

    $respuesta = $this->get('/')->assertOk()
        ->assertSee('Cafetería destacada')
        ->assertDontSee('No destacada')
        ->assertSee('href="/plantillas"', false);

    expect($respuesta->headers->get('ETag'))->not->toBe($antes);
});
```

En `tests/Feature/CacheDeEstaticosTest.php`, agregar al final:

```php
it('las imágenes de plantillas (nombre por contenido) se guardan para siempre', function () {
    $reglas = (string) file_get_contents(base_path('docker/caddy/estaticos.caddyfile'));

    preg_match('/^@sellados path (.+)$/m', $reglas, $sellados);

    expect($sellados[1] ?? '')->toContain('/storage/plantillas/*');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PortadaConPlantillasTest.php tests/Feature/CacheDeEstaticosTest.php`
Expected: FAIL — la portada no muestra la destacada; la regla no existe. (Si `CacheDeLaPortadaTest`/el registro hace caer `/` en modo degradado sin ETag, el segundo caso compara `null` con un valor: anotarlo y correrlo con el registro levantado por `make test`.)

- [ ] **Step 3: Implementación mínima**

En `app/Http/Controllers/Sitio/PortadaController.php`: agregar `use App\Support\Plantillas\CatalogoDePlantillas;`, `use App\Support\Sitio\Idioma;`, `use Laravel\Pennant\Feature;`; la firma pasa a `public function __invoke(CatalogoPublico $catalogo, TextosLegales $textos, CatalogoDePlantillas $plantillas): Response` y el arreglo de la vista suma:

```php
            // Destacadas (spec §9.1): solo con la feature encendida; en inglés,
            // solo las que tienen inglés. Cambian el HTML y con él el ETag.
            'destacadas' => Feature::active('plantillas')
                ? $plantillas->destacadas()->filter(fn ($plantilla): bool => Idioma::actual() === 'es' || $plantilla->tieneIngles())->values()
                : collect(),
```

En `resources/views/sitio/portada.blade.php`, después de `@include('sitio.partials.projects')`:

```blade
    @include('sitio.partials.plantillas-destacadas', ['destacadas' => $destacadas])
```

`resources/views/sitio/partials/plantillas-destacadas.blade.php`:

```blade
{{-- Plantillas destacadas en la portada (≤ config('plantillas.destacadas')). Nada si no hay. --}}
@if ($destacadas->isNotEmpty())
    @php($idioma = \App\Support\Sitio\Idioma::actual())
    <section class="page-section" aria-labelledby="destacadas-h2">
        <div class="wrap">
            <h2 id="destacadas-h2">{{ __('plantillas.indice.titulo') }}</h2>
            <p class="text-atenuado">{{ __('plantillas.indice.bajada') }}</p>
            <ul class="mt-6 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
                @foreach ($destacadas as $plantilla)
                    <li>@include('sitio.plantillas.partials.tarjeta', ['plantilla' => $plantilla, 'idioma' => $idioma, 'carga' => null])</li>
                @endforeach
            </ul>
            <p class="mt-6"><a class="btn" href="{{ \App\Support\Sitio\Idioma::ruta('plantillas', $idioma) }}">{{ __('plantillas.nav') }}</a></p>
        </div>
    </section>
@endif
```

En `docker/caddy/estaticos.caddyfile`, la última línea `@sellados path …` agrega `/storage/plantillas/*` al final:

```caddyfile
@sellados path *.woff2 *.woff *.ttf /sitio/css/sitio.*.css /build/* /sitio-nuxt/css/* /sitio-nuxt/js/* /sitio/js/* /storage/plantillas/*
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PortadaConPlantillasTest.php tests/Feature/CacheDeEstaticosTest.php tests/Feature/Sitio/PortadaTest.php tests/Feature/Sitio/SitioStudioTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add resources/views/sitio/partials/plantillas-destacadas.blade.php tests/Feature/Plantillas/PortadaConPlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Sitio: destacadas en la portada y enlace en la cabecera detrás de la feature, e imágenes de plantillas inmutables en Caddy porque su nombre es su contenido" -- app/Http/Controllers/Sitio/PortadaController.php resources/views/sitio/portada.blade.php resources/views/sitio/partials/plantillas-destacadas.blade.php docker/caddy/estaticos.caddyfile tests/Feature/CacheDeEstaticosTest.php tests/Feature/Plantillas/PortadaConPlantillasTest.php
```

---

### Task 25: E2E de índice y ficha (sin JavaScript, axe claro/oscuro, LCP/CLS, capturas)

**Nivel:** estándar · **Reglas:** `.ai/rules/tests.md` (e2e), `e2e/tests/sitio.spec.ts` como modelo (`bypassCSP` para axe, `recorrer()`), spec §12 y §15 «E2E»

**Files:**
- Create: `database/seeders/PlantillasDeDemostracionSeeder.php`
- Create: `e2e/tests/plantillas.spec.ts`
- Modify: `e2e/playwright.config.ts` (`sitio` y `webkit-sitio` también corren `plantillas.spec.ts`; `chromium` lo ignora)
- Test: `tests/Feature/Plantillas/SeederDeDemostracionTest.php`

**Interfaces:**
- Consumes: factories, `RegistradorDeVersion`, `AlmacenDeImagenesDePlantilla`, `Tests\Support\PackDePrueba` (solo en local/testing).
- Produces: `PlantillasDeDemostracionSeeder` (se niega a correr en producción) con 2 plantillas publicadas: `cafeteria` (con inglés y portada) y `peluqueria` (solo español); spec `plantillas.spec.ts` con tags «sin JavaScript», «axe», «rendimiento».

- [ ] **Step 1: Escribir el test que falla (seeder)**

```php
<?php

use App\Models\SiteTemplate;
use Database\Seeders\PlantillasDeDemostracionSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

it('siembra dos plantillas publicadas con versión procesada y portada real', function () {
    Storage::fake('plantillas');
    Storage::fake('public');

    $this->seed(PlantillasDeDemostracionSeeder::class);

    $cafeteria = SiteTemplate::query()->where('slug', 'cafeteria')->sole();

    expect(SiteTemplate::query()->publicadas()->count())->toBe(2)
        ->and($cafeteria->tieneIngles())->toBeTrue()
        ->and($cafeteria->requisitosPendientes())->toBe([])
        ->and(Storage::disk('plantillas')->exists($cafeteria->currentVersion->carpeta().'/vista/editorial.html'))->toBeTrue();
});

it('se niega a correr en producción', function () {
    app()->detectEnvironment(fn () => 'production');

    expect(fn () => $this->seed(PlantillasDeDemostracionSeeder::class))->toThrow(RuntimeException::class);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/SeederDeDemostracionTest.php`
Expected: FAIL — `Class "Database\Seeders\PlantillasDeDemostracionSeeder" not found`.

- [ ] **Step 3: Implementación mínima (seeder)**

`database/seeders/PlantillasDeDemostracionSeeder.php`:

```php
<?php

declare(strict_types=1);

namespace Database\Seeders;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateImage;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateStyle;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\AlmacenDeImagenesDePlantilla;
use App\Services\Plantillas\RegistradorDeVersion;
use Illuminate\Database\Seeder;
use Illuminate\Http\UploadedFile;
use RuntimeException;
use Tests\Support\PackDePrueba;

/**
 * Dos plantillas publicadas para el e2e y las capturas (local y pruebas). En
 * producción no corre: la biblioteca real entra con `plantillas:importar` y la
 * publica César (F7).
 */
final class PlantillasDeDemostracionSeeder extends Seeder
{
    public function run(RegistradorDeVersion $registrador, AlmacenDeImagenesDePlantilla $imagenes): void
    {
        if (app()->isProduction()) {
            throw new RuntimeException('PlantillasDeDemostracionSeeder no corre en producción.');
        }

        // Los mismos estilos y niveles que trae catalog.json (los usa el personalizador).
        foreach ([['editorial', 'Firma del rubro'], ['boutique', 'Editorial expresivo'], ['directo', 'Esencial']] as $orden => [$codigo, $nombre]) {
            SiteTemplateStyle::query()->firstOrCreate(['code' => $codigo], ['name_es' => $nombre, 'sort' => $orden, 'is_active' => true]);
        }

        $niveles = [];
        foreach ([
            ['basico', 'Básico', ['wordpress', 'woocommerce', 'odoo'], false],
            ['intermedio', 'Intermedio', ['wordpress', 'woocommerce', 'odoo', 'chatwoot', 'whatsapp'], true],
            ['premium', 'Premium', ['wordpress', 'woocommerce', 'odoo', 'chatwoot', 'whatsapp', 'invoiceninja'], true],
        ] as $orden => [$codigo, $nombre, $sistemas, $pos]) {
            $niveles[$codigo] = SiteTemplatePlanLevel::query()->firstOrCreate(['code' => $codigo], ['name_es' => $nombre, 'systems' => $sistemas, 'includes_pos' => $pos, 'sort' => $orden]);
        }

        foreach ([['cafeteria', true], ['peluqueria', false]] as [$slug, $conIngles]) {
            $fabrica = SiteTemplate::factory();
            $plantilla = ($conIngles ? $fabrica->conIngles() : $fabrica)->create([
                'slug' => $slug, 'name_es' => ucfirst($slug), 'featured' => true, 'minimum_plan_level_id' => $niveles['basico']->id,
            ]);

            $version = $registrador->registrar($plantilla, PackDePrueba::zip(PackDePrueba::entradas($slug)), SiteTemplateVersion::ORIGEN_SUBIDA, null, enCola: false)->version->fresh();
            $version->forceFill(['licenses_reviewed_at' => now(), 'accessibility_serious' => 0, 'accessibility_checked_at' => now()])->save();

            $portada = (string) tempnam(sys_get_temp_dir(), 'portada');
            $lienzo = imagecreatetruecolor(1440, 900);
            imagefill($lienzo, 0, 0, (int) imagecolorallocate($lienzo, 119, 57, 34));
            imagewebp($lienzo, $portada, 80);
            $imagenes->guardar(new UploadedFile($portada, 'portada.webp', 'image/webp', null, true), $plantilla, [
                'role' => SiteTemplateImage::ROL_PORTADA, 'alt_es' => 'Portada de '.ucfirst($slug), 'alt_en' => 'Cover', 'license' => 'propia',
            ]);

            $plantilla->fresh()->forceFill(['status' => SiteTemplate::ESTADO_PUBLICADA, 'published_at' => now(), 'copy_is_autogenerated' => false])->save();
        }
    }
}
```

- [ ] **Step 4: Correr y ver verde (seeder)**

Run (orquestador): el comando del Step 2. Expected: PASS.

- [ ] **Step 5: Escribir el E2E**

`e2e/tests/plantillas.spec.ts`:

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test, type Page } from '@playwright/test';
import fs from 'node:fs';
import path from 'node:path';

/**
 * Plantillas en la landing (spec §12 y §15): índice y ficha completos sin
 * JavaScript, WCAG 2.2 AA en claro y oscuro, LCP/CLS y capturas 4×. Datos:
 * `php artisan db:seed --class=PlantillasDeDemostracionSeeder` y
 * `php artisan feature plantillas encendida` en la base del e2e.
 * `bypassCSP` solo para axe (se inyecta en línea sin nonce).
 */
const NORMAS = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];
const CAPTURAS = path.resolve(__dirname, '../../docs/capturas/plantillas');
const TAMANOS = { escritorio: { width: 1440, height: 900 }, movil: { width: 390, height: 844 } } as const;
const RUTAS = ['/plantillas', '/plantillas/cafeteria', '/en/templates', '/en/templates/cafeteria'];

async function abrir(page: Page, ruta: string, modo: 'light' | 'dark') {
  await page.emulateMedia({ colorScheme: modo });
  const respuesta = await page.goto(ruta);
  await page.waitForLoadState('networkidle');
  expect(respuesta?.status(), `${ruta} no respondió 200`).toBe(200);
}

async function recorrer(page: Page) {
  const alto = await page.evaluate(() => document.documentElement.scrollHeight);
  for (let y = 0; y <= alto; y += 500) {
    await page.evaluate((y) => window.scrollTo(0, y), y);
    await page.waitForTimeout(40);
  }
}

test.describe('plantillas con CSP de prueba relajada (axe)', () => {
  test.use({ bypassCSP: true });

  for (const ruta of RUTAS) {
    for (const modo of ['light', 'dark'] as const) {
      test(`axe ${ruta} en modo ${modo === 'light' ? 'claro' : 'oscuro'}`, async ({ page }) => {
        await abrir(page, ruta, modo);
        await recorrer(page);
        const resultado = await new AxeBuilder({ page }).withTags(NORMAS).analyze();
        const graves = resultado.violations.filter((v) => v.impact === 'serious' || v.impact === 'critical');
        expect(graves, graves.map((v) => `${v.id}: ${v.help}`).join('\n')).toEqual([]);
      });
    }
  }
});

test.describe('plantillas sin JavaScript', () => {
  test.use({ javaScriptEnabled: false });

  test('el índice y la ficha están completos sin JavaScript', async ({ page }) => {
    await abrir(page, '/plantillas', 'light');
    await expect(page.locator('h1')).toHaveCount(1);
    await expect(page.getByRole('link', { name: 'Cafeteria' })).toBeVisible();

    await abrir(page, '/plantillas/cafeteria', 'light');
    await expect(page.locator('h1')).toContainText('Cafeteria');
    await expect(page.getByRole('table')).toBeVisible();
    await expect(page.getByText('Plantilla de ejemplo en borrador')).toBeVisible();
  });
});

test('plantillas: sin violaciones de CSP y solo guiones propios', async ({ page }) => {
  const scripts: string[] = [];
  page.on('request', (r) => {
    if (r.resourceType() === 'script') scripts.push(new URL(r.url()).pathname);
  });
  await page.addInitScript(() => {
    (window as unknown as { __v: string[] }).__v = [];
    document.addEventListener('securitypolicyviolation', (e) => (window as unknown as { __v: string[] }).__v.push(`${e.violatedDirective} ${e.blockedURI}`));
  });
  await abrir(page, '/plantillas/cafeteria', 'dark');
  const violaciones = await page.evaluate(() => (window as unknown as { __v: string[] }).__v);
  expect(violaciones, violaciones.join('\n')).toEqual([]);
  expect(scripts.every((s) => s.startsWith('/build/')), scripts.join(', ')).toBe(true);
});

test('plantillas rendimiento: LCP < 2,5 s y CLS < 0,1 en la ficha', async ({ page }) => {
  await page.goto('/plantillas/cafeteria');
  const medidas = await page.evaluate(
    () =>
      new Promise<{ lcp: number; cls: number }>((resolver) => {
        let lcp = 0;
        let cls = 0;
        new PerformanceObserver((l) => l.getEntries().forEach((e) => (lcp = e.startTime))).observe({ type: 'largest-contentful-paint', buffered: true });
        new PerformanceObserver((l) => l.getEntries().forEach((e) => (cls += (e as unknown as { value: number }).value))).observe({ type: 'layout-shift', buffered: true });
        setTimeout(() => resolver({ lcp, cls }), 3000);
      }),
  );
  expect(medidas.lcp).toBeLessThan(2500);
  expect(medidas.cls).toBeLessThan(0.1);
});

test('plantillas capturas 4× del índice y la ficha', async ({ page }) => {
  test.setTimeout(240_000);
  fs.mkdirSync(CAPTURAS, { recursive: true });
  for (const [nombre, ruta] of [['indice', '/plantillas'], ['ficha', '/plantillas/cafeteria']] as const) {
    for (const modo of ['light', 'dark'] as const) {
      for (const [dispositivo, tamano] of Object.entries(TAMANOS)) {
        await page.setViewportSize(tamano);
        await abrir(page, ruta, modo);
        await recorrer(page);
        await page.screenshot({ path: path.join(CAPTURAS, `${nombre}-${dispositivo}-${modo === 'light' ? 'claro' : 'oscuro'}.png`), fullPage: true });
      }
    }
  }
});
```

En `e2e/playwright.config.ts`: el proyecto `chromium` suma `/plantillas\.spec\.ts$/` a su `testIgnore`; `sitio` pasa a `testMatch: /(sitio|plantillas)\.spec\.ts$/`; `webkit-sitio` pasa a `testMatch: /(sitio|plantillas)\.spec\.ts$/` (su `grep` ya incluye «sin JavaScript»).

- [ ] **Step 6: Correr el E2E (orquestador, fuera del sandbox)**

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan db:seed --class=PlantillasDeDemostracionSeeder
env -C /home/cesar/Dev/hefesto-portal php artisan feature plantillas encendida
env -C /home/cesar/Dev/hefesto-portal/e2e BASE_URL=http://localhost:8231 npx playwright test plantillas --project=sitio --project=webkit-sitio
```

Expected: todos verdes; 8 capturas en `docs/capturas/plantillas/`. Mirar las capturas (no describirlas de memoria) y revisar contraste por píxel de insignias y tabla en los dos modos. Al terminar: `php artisan feature plantillas por-defecto`.

- [ ] **Step 7: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
env -C /home/cesar/Dev/hefesto-portal make typecheck
git -C /home/cesar/Dev/hefesto-portal add database/seeders/PlantillasDeDemostracionSeeder.php e2e/tests/plantillas.spec.ts tests/Feature/Plantillas/SeederDeDemostracionTest.php docs/capturas/plantillas
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: e2e de índice y ficha sin JavaScript, axe en claro y oscuro, LCP/CLS y capturas, con datos de demostración que no corren en producción" -- database/seeders/PlantillasDeDemostracionSeeder.php e2e/tests/plantillas.spec.ts e2e/playwright.config.ts tests/Feature/Plantillas/SeederDeDemostracionTest.php docs/capturas/plantillas
```

---

# F4 — Vista previa en sandbox y runtime sin GSAP

### Task 26: `PoliticaDeVistaPrevia`, rutas de vista/recurso/borrador y documento servido

**Nivel:** estándar · **Reglas:** `.ai/rules/cabeceras-y-csp.md` (preset nuevo en `app/Support/Csp/`, «al escribir un test de cabeceras»), `.ai/rules/proxies-y-limites-por-ip.md` (routes/**), `.ai/rules/sitio-publico.md` (enmienda D1), spec §9.2, §9.4, D2

**Files:**
- Create: `app/Support/Csp/PoliticaDeVistaPrevia.php`
- Create: `app/Support/Plantillas/RuntimeDeVistaPrevia.php`
- Create: `app/Support/Plantillas/DocumentoDeVistaPrevia.php`
- Create: `app/Http/Controllers/Plantillas/VistaPreviaController.php`
- Create: `routes/plantillas.php`
- Modify: `bootstrap/app.php` (cargar `routes/plantillas.php`)
- Modify: `app/Providers/PlantillasServiceProvider.php` (`register()`: binding de `RuntimeDeVistaPrevia`)
- Test: `tests/Feature/Plantillas/VistaPreviaTest.php`

**Interfaces:**
- Consumes: `NormalizadorDeVistaPrevia::{TOKEN_RECURSO, TOKEN_RUNTIME}`, `CatalogoDePlantillas::porSlug()`, `VistaDePlantilla::patronDeRuta()`, disco `plantillas`.
- Produces: rutas `sitio.plantillas.vista` (`GET /plantillas/{plantilla}/vista/{vista}`, `feature:plantillas`), `sitio.plantillas.vista.recurso` (`GET /plantillas/{plantilla}/vista/{version}/recursos/{archivo}`), `sitio.plantillas.vista.borrador` (`GET /plantillas/{plantilla}/borrador/{version}/{vista}`, `signed:relative`, sin feature: César revisa borradores con la feature apagada); `RuntimeDeVistaPrevia::{archivo(), url(), rutaAbsoluta()}`; `DocumentoDeVistaPrevia::armar(SiteTemplate, SiteTemplateVersion, VistaDePlantilla, bool $firmar): string` y `resolverRecursos(string $contenido, SiteTemplate, SiteTemplateVersion, bool $firmar, bool $esHtml): string`.

**Vector cubierto:** el HTML de un pack (hecho por otra herramienta) corre en un **origen opaco**: sin cookies ni almacenamiento del portal, sin red (`connect-src 'none'`), sin enviar formularios, sin popups ni descargas, sin poder cargar nada de fuera (`default-src 'none'`). Los borradores solo con firma relativa vigente; los recursos de una versión no vigente, solo con firma. Nada es indexable.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\RegistradorDeVersion;
use App\Support\Plantillas\RuntimeDeVistaPrevia;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;
use Laravel\Pennant\Feature;
use Tests\Support\PackDePrueba;

uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('plantillas');
    Feature::activate('plantillas');

    $build = sys_get_temp_dir().'/build-'.bin2hex(random_bytes(4));
    mkdir($build.'/assets', 0700, true);
    file_put_contents($build.'/manifest.json', json_encode(['resources/js/plantillas/vista-previa.js' => ['file' => 'assets/vista-previa-prueba.js']]));
    app()->instance(RuntimeDeVistaPrevia::class, new RuntimeDeVistaPrevia($build));

    $this->plantilla = SiteTemplate::factory()->create(['slug' => 'cafeteria']);
    $this->version = app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip(PackDePrueba::entradas()), SiteTemplateVersion::ORIGEN_SUBIDA, null)->version->fresh();
});

function publicarParaVista(SiteTemplate $plantilla): void
{
    $plantilla->fresh()->forceFill(['status' => SiteTemplate::ESTADO_PUBLICADA, 'published_at' => now()])->save();
}

it('sirve la vista publicada en sandbox de origen opaco, sin indexar ni cookies', function () {
    publicarParaVista($this->plantilla);

    $respuesta = $this->get('/plantillas/cafeteria/vista/editorial')->assertOk();
    $csp = (string) $respuesta->headers->get('Content-Security-Policy');

    expect($csp)->toContain("default-src 'none'")
        ->and($csp)->toContain("script-src 'self'")
        ->and($csp)->toContain("connect-src 'none'")
        ->and($csp)->toContain("form-action 'none'")
        ->and($csp)->toContain("base-uri 'none'")
        ->and($csp)->toContain("frame-ancestors 'self'")
        ->and($csp)->toContain('sandbox allow-scripts')
        ->and($csp)->not->toContain('allow-same-origin')
        ->and($csp)->not->toContain('allow-forms')
        ->and($csp)->not->toContain('allow-popups')
        ->and($csp)->not->toContain("'unsafe-inline'")
        ->and((string) $respuesta->headers->get('X-Robots-Tag'))->toContain('noindex')
        ->and($respuesta->headers->getCookies())->toBe([]);
});

it('inserta el runtime del build y apunta los recursos a la versión', function () {
    publicarParaVista($this->plantilla);

    $html = $this->get('/plantillas/cafeteria/vista/editorial')->getContent();

    expect($html)->toContain('<script src="/build/assets/vista-previa-prueba.js" defer></script>')
        ->and($html)->toContain("/plantillas/cafeteria/vista/{$this->version->uuid}/recursos/marca.css")
        ->and($html)->not->toContain('__HEFESTO_RECURSO__')
        ->and($html)->not->toContain('__HEFESTO_RUNTIME__');
});

it('ETag estable y 304', function () {
    publicarParaVista($this->plantilla);

    $etag = $this->get('/plantillas/cafeteria/vista/editorial')->headers->get('ETag');

    $this->get('/plantillas/cafeteria/vista/editorial', ['If-None-Match' => $etag])->assertStatus(304);
});

it('404 para vista fuera de la lista blanca, vista que el pack no trae, borrador y feature apagada', function () {
    $this->get('/plantillas/cafeteria/vista/editorial')->assertNotFound();

    publicarParaVista($this->plantilla);
    $this->get('/plantillas/cafeteria/vista/otra')->assertNotFound();
    $this->get('/plantillas/cafeteria/vista/atencion')->assertNotFound();

    Feature::deactivate('plantillas');
    $this->get('/plantillas/cafeteria/vista/editorial')->assertNotFound();
});

it('un estilo que el pack no trae da 404 y no 500 (Review Focus 1)', function () {
    $plantilla = SiteTemplate::factory()->create(['slug' => 'panaderia']);
    $sinBoutique = array_diff_key(PackDePrueba::entradas('panaderia'), ['panaderia/preview-boutique.html' => 1]);
    app(RegistradorDeVersion::class)->registrar($plantilla, PackDePrueba::zip($sinBoutique), SiteTemplateVersion::ORIGEN_SUBIDA, null);
    publicarParaVista($plantilla);

    $this->get('/plantillas/panaderia/vista/boutique')->assertNotFound();
    $this->get('/plantillas/panaderia/vista/editorial')->assertOk();
});

it('los recursos públicos son inmutables, con tipo y nosniff; nombres raros dan 404', function () {
    publicarParaVista($this->plantilla);
    $base = "/plantillas/cafeteria/vista/{$this->version->uuid}/recursos";

    $css = $this->get("{$base}/marca.css")->assertOk();
    expect($css->headers->get('Content-Type'))->toBe('text/css; charset=UTF-8')
        ->and($css->headers->get('X-Content-Type-Options'))->toBe('nosniff')
        ->and((string) $css->headers->get('Cache-Control'))->toContain('immutable');

    $this->get("{$base}/coffee-editorial.webp")->assertOk()->assertHeader('Content-Type', 'image/webp');
    $this->get("{$base}/..%2F..%2Forigen.zip")->assertNotFound();
    $this->get("{$base}/origen.zip")->assertNotFound();
    $this->get("{$base}/no-existe.css")->assertNotFound();
});

it('el CSS de los recursos apunta sus fotos a la misma versión', function () {
    publicarParaVista($this->plantilla);

    $css = $this->get("/plantillas/cafeteria/vista/{$this->version->uuid}/recursos/estilo-editorial.css")->getContent();

    expect($css)->toContain('url("coffee.webp")')->and($css)->not->toContain('__HEFESTO_RECURSO__');
});

it('un borrador se ve con firma vigente, aunque la feature esté apagada; vencida o adulterada da 403', function () {
    Feature::deactivate('plantillas');
    $firmada = URL::temporarySignedRoute('sitio.plantillas.vista.borrador', now()->addMinutes(10), ['plantilla' => 'cafeteria', 'version' => $this->version->uuid, 'vista' => 'editorial'], absolute: false);

    $respuesta = $this->get($firmada)->assertOk();
    expect((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store')
        ->and($respuesta->getContent())->toContain('signature=');

    $this->get(str_replace('editorial', 'boutique', $firmada))->assertForbidden();
    $this->travel(11)->minutes();
    $this->get($firmada)->assertForbidden();
});

it('los recursos de una versión no vigente solo se sirven con firma', function () {
    $this->get("/plantillas/cafeteria/vista/{$this->version->uuid}/recursos/marca.css")->assertNotFound();

    $firmada = URL::temporarySignedRoute('sitio.plantillas.vista.recurso', now()->addMinutes(10), ['plantilla' => 'cafeteria', 'version' => $this->version->uuid, 'archivo' => 'marca.css'], absolute: false);
    $this->get($firmada)->assertOk()->assertHeader('Cache-Control', 'no-store, private');
});

it('la política de la vista previa solo se monta en sus rutas', function () {
    foreach (['sitio.plantillas.vista', 'sitio.plantillas.vista.recurso', 'sitio.plantillas.vista.borrador'] as $nombre) {
        $middleware = Illuminate\Support\Facades\Route::getRoutes()->getByName($nombre)?->gatherMiddleware() ?? [];

        expect(in_array('Spatie\Csp\AddCspHeaders:App\Support\Csp\PoliticaDeVistaPrevia', $middleware, true))->toBeTrue("{$nombre} sin PoliticaDeVistaPrevia")
            ->and(in_array('web', $middleware, true))->toBeFalse("{$nombre} no puede llevar sesión");
    }
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/VistaPreviaTest.php`
Expected: FAIL — `Class "App\Support\Plantillas\RuntimeDeVistaPrevia" not found`.

- [ ] **Step 3: Implementación mínima**

Antes de escribir: `search-docs` con `['signed routes relative', 'temporarySignedRoute absolute']` para confirmar `signed:relative` y `absolute: false` en Laravel 13 (verificado en `vendor/laravel/framework/src/Illuminate/Routing/Middleware/ValidateSignature.php`: `relative()` existe).

`app/Support/Csp/PoliticaDeVistaPrevia.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Csp;

use Spatie\Csp\Directive;
use Spatie\Csp\Keyword;
use Spatie\Csp\Policy;
use Spatie\Csp\Preset;
use Spatie\Csp\Scheme;

/**
 * La política del documento de vista previa de una plantilla (spec §9.2, D2).
 * `sandbox allow-scripts` SIN `allow-same-origin`: el documento queda en un
 * origen opaco (sin cookies ni almacenamiento del portal); sin `allow-forms`,
 * el formulario de demostración no se envía; sin popups ni descargas. Fuera
 * de lo propio no carga nada (`default-src 'none'`). `frame-ancestors 'self'`
 * deja que solo el personalizador del propio sitio la enmarque (por
 * especificación, desactiva X-Frame-Options en esta respuesta). El normalizador
 * es la primera capa; esta es la segunda.
 */
final class PoliticaDeVistaPrevia implements Preset
{
    public function configure(Policy $policy): void
    {
        $policy
            ->add(Directive::DEFAULT, Keyword::NONE)
            ->add(Directive::SCRIPT, Keyword::SELF)
            ->add(Directive::STYLE, Keyword::SELF)
            ->add(Directive::IMG, [Keyword::SELF, Scheme::DATA])
            ->add(Directive::FONT, [Keyword::SELF, Scheme::DATA])
            ->add(Directive::CONNECT, Keyword::NONE)
            ->add(Directive::FORM_ACTION, Keyword::NONE)
            ->add(Directive::BASE, Keyword::NONE)
            ->add(Directive::FRAME_ANCESTORS, Keyword::SELF)
            ->add(Directive::SANDBOX, 'allow-scripts');
    }
}
```

`app/Support/Plantillas/RuntimeDeVistaPrevia.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Plantillas;

use RuntimeException;

/**
 * Dónde quedó el runtime de la vista previa en el build de Vite. Se lee del
 * manifest en cada uso (no se memoiza: tras un `npm run build` Octane serviría
 * el hash viejo, frontend-y-assets.md). El documento guardado lleva un token y
 * no el hash, así un deploy no rompe las vistas ya importadas.
 */
final class RuntimeDeVistaPrevia
{
    public const string ENTRADA = 'resources/js/plantillas/vista-previa.js';

    public function __construct(private readonly string $directorioDeBuild) {}

    public function archivo(): string
    {
        $manifiesto = $this->directorioDeBuild.'/manifest.json';
        $datos = is_file($manifiesto) ? json_decode((string) file_get_contents($manifiesto), true) : null;
        $archivo = is_array($datos) ? ($datos[self::ENTRADA]['file'] ?? null) : null;

        if (! is_string($archivo) || preg_match('#^assets/[A-Za-z0-9._-]+\.js$#', $archivo) !== 1) {
            throw new RuntimeException('El runtime de la vista previa no está en el build: corre npm run build.');
        }

        return $archivo;
    }

    public function url(): string
    {
        return '/build/'.$this->archivo();
    }

    public function rutaAbsoluta(): string
    {
        return $this->directorioDeBuild.'/'.$this->archivo();
    }
}
```

`app/Support/Plantillas/DocumentoDeVistaPrevia.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Plantillas;

use App\Enums\VistaDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\NormalizadorDeVistaPrevia;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;

/**
 * Arma el documento que se sirve: resuelve el token del runtime y los de
 * recursos. Publicado → rutas relativas sin firma (cacheables). Borrador →
 * cada recurso con firma relativa de 10 minutos.
 */
final class DocumentoDeVistaPrevia
{
    public function __construct(private readonly RuntimeDeVistaPrevia $runtime) {}

    public function armar(SiteTemplate $plantilla, SiteTemplateVersion $version, VistaDePlantilla $vista, bool $firmar): string
    {
        $html = (string) Storage::disk(SiteTemplateVersion::DISCO)->get($version->carpeta()."/vista/{$vista->value}.html");
        $html = str_replace(NormalizadorDeVistaPrevia::TOKEN_RUNTIME, '<script src="'.e($this->runtime->url()).'" defer></script>', $html);

        return $this->resolverRecursos($html, $plantilla, $version, $firmar, esHtml: true);
    }

    /**
     * En el HTML el token pasa a la ruta del recurso; en un CSS de la misma
     * carpeta, a su nombre a secas (relativo a la hoja) salvo que haya que
     * firmar, porque una URL relativa no lleva la firma.
     */
    public function resolverRecursos(string $contenido, SiteTemplate $plantilla, SiteTemplateVersion $version, bool $firmar, bool $esHtml): string
    {
        $patron = '#'.preg_quote(NormalizadorDeVistaPrevia::TOKEN_RECURSO, '#').'/([a-z0-9-]+\.(?:css|webp))#';

        return (string) preg_replace_callback($patron, function (array $coincidencia) use ($plantilla, $version, $firmar, $esHtml): string {
            $parametros = ['plantilla' => $plantilla->slug, 'version' => $version->uuid, 'archivo' => $coincidencia[1]];

            if (! $firmar && ! $esHtml) {
                return $coincidencia[1];
            }

            $url = $firmar
                ? URL::temporarySignedRoute('sitio.plantillas.vista.recurso', now()->addMinutes((int) config('plantillas.vista_previa.firma_minutos')), $parametros, absolute: false)
                : route('sitio.plantillas.vista.recurso', $parametros, false);

            return $esHtml ? e($url) : $url;
        }, $contenido);
    }
}
```

`app/Http/Controllers/Plantillas/VistaPreviaController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Plantillas;

use App\Enums\VistaDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Support\Plantillas\CatalogoDePlantillas;
use App\Support\Plantillas\DocumentoDeVistaPrevia;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Illuminate\Support\Facades\Storage;
use Laravel\Pennant\Feature;

/**
 * Vista previa de una plantilla en sandbox (spec §9.2). Publicada: cacheable con
 * ETag. Borrador: solo con firma relativa (la firma es la autorización, §9.4),
 * sin caché. Recursos: de la versión vigente publicada, o con firma.
 */
final class VistaPreviaController
{
    public function __construct(private readonly DocumentoDeVistaPrevia $documento) {}

    public function vista(Request $peticion, string $plantilla, string $vista, CatalogoDePlantillas $catalogo): Response
    {
        $tipo = VistaDePlantilla::from($vista);
        $registro = $catalogo->porSlug($plantilla);
        $version = $registro?->currentVersion;

        abort_if($registro === null || $version === null || $version->status !== SiteTemplateVersion::ESTADO_LISTA || ! $version->tieneVista($tipo), 404);

        $html = $this->documento->armar($registro, $version, $tipo, firmar: false);
        $respuesta = $this->documentoHtml($html)->setEtag(hash('xxh128', $html))->setPublic()->setMaxAge(300)->setSharedMaxAge(300);
        $respuesta->isNotModified($peticion);

        return $respuesta;
    }

    public function borrador(string $plantilla, string $version, string $vista): Response
    {
        $tipo = VistaDePlantilla::from($vista);
        $registro = SiteTemplate::query()->where('slug', $plantilla)->first();
        $registroVersion = $registro?->versions()->where('uuid', $version)->where('status', SiteTemplateVersion::ESTADO_LISTA)->first();

        abort_if($registro === null || $registroVersion === null || ! $registroVersion->tieneVista($tipo), 404);

        return $this->documentoHtml($this->documento->armar($registro, $registroVersion, $tipo, firmar: true))
            ->header('Cache-Control', 'private, no-store');
    }

    public function recurso(Request $peticion, string $plantilla, string $version, string $archivo): Response
    {
        $registro = SiteTemplate::query()->where('slug', $plantilla)->first();
        $registroVersion = $registro?->versions()->where('uuid', $version)->where('status', SiteTemplateVersion::ESTADO_LISTA)->first();

        abort_if($registro === null || $registroVersion === null, 404);

        $publico = Feature::active('plantillas')
            && $registro->status === SiteTemplate::ESTADO_PUBLICADA
            && $registro->current_version_id === $registroVersion->id;
        $firmado = ! $publico && $peticion->hasValidRelativeSignature();

        abort_unless($publico || $firmado, 404);

        $disco = Storage::disk(SiteTemplateVersion::DISCO);
        $ruta = $registroVersion->carpeta().'/vista/recursos/'.$archivo;

        abort_unless($disco->exists($ruta), 404);

        $esCss = str_ends_with($archivo, '.css');
        $contenido = (string) $disco->get($ruta);

        if ($esCss) {
            $contenido = $this->documento->resolverRecursos($contenido, $registro, $registroVersion, $firmado, esHtml: false);
        }

        return response($contenido, 200, [
            'Content-Type' => $esCss ? 'text/css; charset=UTF-8' : 'image/webp',
            'X-Content-Type-Options' => 'nosniff',
            'Cache-Control' => $publico ? 'public, max-age=31536000, immutable' : 'private, no-store',
        ]);
    }

    private function documentoHtml(string $html): Response
    {
        return response($html, 200, [
            'Content-Type' => 'text/html; charset=UTF-8',
            'X-Robots-Tag' => 'noindex',
            'X-Content-Type-Options' => 'nosniff',
        ]);
    }
}
```

`routes/plantillas.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\VistaDePlantilla;
use App\Http\Controllers\Plantillas\VistaPreviaController;
use App\Http\Middleware\CabecerasDeEndurecimiento;
use App\Support\Csp\PoliticaDeVistaPrevia;
use Illuminate\Support\Facades\Route;
use Spatie\Csp\AddCspHeaders;

/*
|--------------------------------------------------------------------------
| Vista previa de plantillas (spec 2026-10-10 §9.2) — documento en sandbox
|--------------------------------------------------------------------------
|
| NO va en el grupo «sitio» ni en «web»: sin sesión ni cookies, con su propia
| política (PoliticaDeVistaPrevia: sandbox allow-scripts, origen opaco) y las
| cabeceras de endurecimiento. Las descargas (§10) se agregan acá en la F6.
|
*/
$slug = '[a-z0-9]+(?:-[a-z0-9]+)*';
$uuid = '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}';

Route::middleware([AddCspHeaders::class.':'.PoliticaDeVistaPrevia::class, CabecerasDeEndurecimiento::class])->group(function () use ($slug, $uuid): void {
    Route::get('/plantillas/{plantilla}/vista/{vista}', [VistaPreviaController::class, 'vista'])
        ->where(['plantilla' => $slug, 'vista' => VistaDePlantilla::patronDeRuta()])
        ->middleware('feature:plantillas')
        ->name('sitio.plantillas.vista');

    Route::get('/plantillas/{plantilla}/vista/{version}/recursos/{archivo}', [VistaPreviaController::class, 'recurso'])
        ->where(['plantilla' => $slug, 'version' => $uuid, 'archivo' => '[a-z0-9-]+\.(?:webp|css)'])
        ->name('sitio.plantillas.vista.recurso');

    Route::get('/plantillas/{plantilla}/borrador/{version}/{vista}', [VistaPreviaController::class, 'borrador'])
        ->where(['plantilla' => $slug, 'version' => $uuid, 'vista' => VistaDePlantilla::patronDeRuta()])
        ->middleware('signed:relative')
        ->name('sitio.plantillas.vista.borrador');
});
```

En `bootstrap/app.php`, dentro de `then:`, después de `Route::middleware('sitio')->group(base_path('routes/sitio.php'));`:

```php
            // Vista previa (y descargas) de plantillas: sin sesión, con su propia
            // política; el archivo declara su grupo. Ver routes/plantillas.php.
            Route::group([], base_path('routes/plantillas.php'));
```

En `app/Providers/PlantillasServiceProvider.php`, agregar `use App\Support\Plantillas\RuntimeDeVistaPrevia;` y:

```php
    public function register(): void
    {
        // bind y no singleton: lee el manifest en cada uso (Octane, frontend-y-assets.md).
        $this->app->bind(RuntimeDeVistaPrevia::class, fn (): RuntimeDeVistaPrevia => new RuntimeDeVistaPrevia(public_path('build')));
    }
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/VistaPreviaTest.php tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/PoliticaDeContenidoTest.php tests/Feature/SinCabecerasArtesanalesTest.php`
Expected: PASS. Si `assertHeader('Cache-Control', 'no-store, private')` difiere por el orden que normaliza Symfony, ajustar el test a `toContain('no-store')` y anotarlo.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Support/Csp/PoliticaDeVistaPrevia.php app/Support/Plantillas/RuntimeDeVistaPrevia.php app/Support/Plantillas/DocumentoDeVistaPrevia.php app/Http/Controllers/Plantillas/VistaPreviaController.php routes/plantillas.php tests/Feature/Plantillas/VistaPreviaTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: vista previa servida en sandbox de origen opaco con su propia política, borradores solo con firma relativa y recursos inmutables, como segunda capa sobre el HTML del pack" -- app/Support/Csp/PoliticaDeVistaPrevia.php app/Support/Plantillas/RuntimeDeVistaPrevia.php app/Support/Plantillas/DocumentoDeVistaPrevia.php app/Http/Controllers/Plantillas/VistaPreviaController.php routes/plantillas.php bootstrap/app.php app/Providers/PlantillasServiceProvider.php tests/Feature/Plantillas/VistaPreviaTest.php
```

---

### Task 27: Runtime de la vista previa (guion clásico, sin GSAP)

**Nivel:** estándar · **Reglas:** `.ai/rules/frontend-y-assets.md`, `.ai/rules/sitio-publico.md` (enmienda D1: guion clásico), `CLAUDE.md` («Animación: Motion One … No usar GSAP»), skill `modern-web-guidance`, spec §9.3 «Runtime de la vista sin GSAP»

**Files:**
- Create: `resources/js/plantillas/vista-previa.js`
- Create: `resources/js/plantillas/vista-previa.test.js`
- Modify: `vite.config.js` (entrada nueva)
- Modify: `vitest.config.ts` (`include` suma `resources/js/plantillas/**/*.test.js`)
- Test: `tests/Feature/Plantillas/RuntimeDeVistaPreviaEsClasicoTest.php`

**Interfaces:**
- Consumes: el HTML normalizado (Tarea 14): `[data-marca]`, `.wordmark`, `[data-reveal]`, `#request-dialog`, `#item-dialog`, `#mobile-menu`, `#enquiry`, `#result`, `#notice`, `[data-add]`, `[data-request]`, `[data-close]`, `[data-filter]`, `[data-category]`, `.motion-toggle`, `[data-detail-title]`, `[data-item-close]`, `[data-item-select]`, `[data-discover]`, `[data-discovery-slide]`, `[data-intent]`, `.mobile-menu-toggle`, `[data-menu-close]`, `[data-menu-request]`, `[data-request-download]`, y de las maquetas: `#work-search`, `[data-task]`, `[data-stage]`, `[data-stage-count]`, `[data-stage-select]`, `[data-reply]`, `#reply-form`, `#reply-text`, `#message-thread`, `[data-quote-row]`, `[data-qty]`, `[data-price]`, `[data-line-total]`, `[data-quote-total]`, `[data-quote-note]`, `[data-quote-download]`, `[data-print]`.
- Produces: `globalThis.HefestoVistaPrevia = { leerFragmento(hash: string), aplicarMarca(doc: Document, marca), contraste(a: string, b: string): number, textoSobre(hex: string): string, iniciar(doc: Document, win: Window) }`; fragmento: `#accent=rrggbb&paper=rrggbb&tinta=rrggbb&nombre=…`.

- [ ] **Step 1: Escribir los tests que fallan**

`resources/js/plantillas/vista-previa.test.js`:

```js
import { beforeAll, beforeEach, describe, expect, it } from 'vitest';

let vista;

beforeAll(async () => {
  await import('./vista-previa.js');
  vista = globalThis.HefestoVistaPrevia;
});

beforeEach(() => {
  document.body.innerHTML = `
    <main data-marca><a class="wordmark" href="#">Café de la esquina</a><span class="wordmark">Café de la esquina</span>
      <button class="motion-toggle" aria-pressed="true">Movimiento</button>
      <button data-filter="all" aria-pressed="true">Todo</button><button data-filter="cafe" aria-pressed="false">Café</button>
      <article class="offer-card" data-category="cafe">A</article><article class="offer-card" data-category="pan">B</article>
      <button data-add="Café"><span>Agregar a mi consulta</span></button><span data-count>0</span>
      <button data-request>Consultar</button>
      <dialog id="request-dialog"><button data-close>Cerrar</button><div id="chosen-items"></div>
        <form id="enquiry"><input name="name"><textarea></textarea><button type="submit">Enviar</button></form>
        <p id="result"></p><button data-request-download>Descargar</button></dialog>
      <div id="notice"></div></main>`;
  vista.iniciar(document, window);
});

describe('fragmento de marca', () => {
  it('acepta hex de 6 dígitos y un nombre corto', () => {
    expect(vista.leerFragmento('#accent=FF0000&paper=f3ebde&nombre=Mi%20caf%C3%A9')).toEqual({ acento: 'ff0000', papel: 'f3ebde', nombre: 'Mi café' });
  });

  it('ignora colores inválidos (Review Focus 3)', () => {
    expect(vista.leerFragmento('#accent=zzz&paper=12345&tinta=red')).toEqual({});
  });

  it('trunca el nombre a 40 grafemas y quita caracteres de control (Review Focus 3)', () => {
    const largo = '👩‍🍳'.repeat(60);
    const marca = vista.leerFragmento('#nombre=' + encodeURIComponent(largo + '\u0007'));
    expect([...new Intl.Segmenter('es', { granularity: 'grapheme' }).segment(marca.nombre)].length).toBe(40);
  });
});

describe('aplicar la marca', () => {
  it('cambia variables con CSSOM y el nombre como TEXTO, nunca HTML (Review Focus 3)', () => {
    vista.aplicarMarca(document, vista.leerFragmento('#accent=000000&nombre=' + encodeURIComponent('<img src=x onerror=alert(1)>')));

    const raiz = document.querySelector('[data-marca]');
    expect(raiz.style.getPropertyValue('--accent')).toBe('#000000');
    expect(raiz.style.getPropertyValue('--on-accent')).toBe('#ffffff');
    expect(document.querySelector('.wordmark').textContent).toBe('<img src=x onerror=alert(1)>');
    expect(document.querySelector('img')).toBeNull();
  });

  it('sin nombre en el fragmento vuelve al nombre original', () => {
    vista.aplicarMarca(document, { nombre: 'Otro' });
    vista.aplicarMarca(document, {});
    expect(document.querySelector('.wordmark').textContent).toBe('Café de la esquina');
  });

  it('elige el texto que más contrasta sobre el acento', () => {
    expect(vista.textoSobre('ffffff')).toBe('#000000');
    expect(vista.textoSobre('773922')).toBe('#ffffff');
    expect(vista.contraste('000000', 'ffffff')).toBeCloseTo(21, 0);
  });
});

describe('demostración sin envío', () => {
  it('el formulario no envía nada y lo dice en texto', () => {
    const form = document.querySelector('#enquiry');
    const evento = new Event('submit', { cancelable: true });
    form.dispatchEvent(evento);
    expect(evento.defaultPrevented).toBe(true);
    expect(document.querySelector('#result').textContent).toContain('No se ha enviado información');
  });

  it('el botón de descarga queda oculto: en el sandbox no puede descargar', () => {
    expect(document.querySelector('[data-request-download]').hidden).toBe(true);
  });

  it('agregar a la consulta cuenta y avisa', () => {
    document.querySelector('[data-add]').click();
    expect(document.querySelector('[data-count]').textContent).toBe('1');
    expect(document.querySelector('[data-add]').getAttribute('aria-pressed')).toBe('true');
    expect(document.querySelector('#notice').textContent).toBe('Agregado a tu consulta.');
  });

  it('filtrar oculta las tarjetas de otras categorías', () => {
    document.querySelector('[data-filter="cafe"]').click();
    expect(document.querySelector('[data-category="pan"]').hidden).toBe(true);
    expect(document.querySelector('[data-category="cafe"]').hidden).toBe(false);
  });

  it('pausar el movimiento lo marca en <html> y en el botón', () => {
    document.querySelector('.motion-toggle').click();
    expect(document.documentElement.dataset.movimiento).toBe('pausado');
    expect(document.querySelector('.motion-toggle').getAttribute('aria-pressed')).toBe('false');
  });
});
```

`tests/Feature/Plantillas/RuntimeDeVistaPreviaEsClasicoTest.php`:

```php
<?php

/**
 * El runtime de la vista previa es un guion CLÁSICO (enmienda D1): un módulo
 * pedido desde el origen opaco del sandbox viaja en modo CORS y /build/* no
 * manda Access-Control-Allow-Origin. Y nunca GSAP ni imports.
 */
it('el runtime no importa ni exporta nada, ni nombra GSAP', function () {
    $codigo = (string) file_get_contents(resource_path('js/plantillas/vista-previa.js'));

    expect(preg_match('/^\s*(import|export)\b/m', $codigo))->toBe(0)
        ->and(preg_match('/\bimport\s*\(/', $codigo))->toBe(0)
        ->and(preg_match('/gsap|GreenSock|ScrollTrigger|innerHTML|insertAdjacentHTML|eval\s*\(/i', $codigo))->toBe(0);
});

it('está declarado como entrada propia en vite.config.js', function () {
    expect((string) file_get_contents(base_path('vite.config.js')))->toContain("'resources/js/plantillas/vista-previa.js'");
});
```

- [ ] **Step 2: Correrlos y ver que fallan**

Run (implementador, sin base): `env -C /home/cesar/Dev/hefesto-portal npx vitest run resources/js/plantillas/vista-previa.test.js` y `env -C /home/cesar/Dev/hefesto-portal php vendor/bin/pest tests/Feature/Plantillas/RuntimeDeVistaPreviaEsClasicoTest.php`
Expected: FAIL — el archivo no existe (Vitest además no lo incluye hasta tocar `vitest.config.ts`).

- [ ] **Step 3: Implementación mínima**

`resources/js/plantillas/vista-previa.js`:

```js
/*
 * Runtime de la vista previa de una plantilla (spec 2026-10-10 §9.3).
 *
 * Guion CLÁSICO, sin import/export (enmienda D1): el documento vive en un
 * sandbox de origen opaco y un módulo se pediría en modo CORS. Sin librerías de
 * animación: las entradas al hacer scroll son CSS (marca.css,
 * `animation-timeline: view()` con reduced-motion y pausa). Puerto de
 * `modules/plantillas/src/experience.js` y `system-runtime.js` del módulo de
 * César, sin descargas (el sandbox no las permite) y sin inyectar marcado: todo
 * texto entra con textContent. (RuntimeDeVistaPreviaEsClasicoTest prohíbe que
 * este archivo nombre la librería vetada o la propiedad de marcado, incluso en
 * comentarios.)
 *
 * La marca llega por el FRAGMENTO de la URL (#accent=…&paper=…&nombre=…), que
 * el navegador no envía al servidor: ni logs ni caché la ven.
 */
(function () {
  'use strict';

  var HEX = /^[0-9a-fA-F]{6}$/;
  var MAX_NOMBRE = 40;

  function canal(valor) {
    var c = valor / 255;
    return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
  }

  function luminancia(hex) {
    var r = parseInt(hex.slice(0, 2), 16);
    var g = parseInt(hex.slice(2, 4), 16);
    var b = parseInt(hex.slice(4, 6), 16);
    return 0.2126 * canal(r) + 0.7152 * canal(g) + 0.0722 * canal(b);
  }

  function contraste(a, b) {
    var la = luminancia(a);
    var lb = luminancia(b);
    return (Math.max(la, lb) + 0.05) / (Math.min(la, lb) + 0.05);
  }

  function textoSobre(hex) {
    return contraste(hex, '000000') >= contraste(hex, 'ffffff') ? '#000000' : '#ffffff';
  }

  function grafemas(texto) {
    if (typeof Intl !== 'undefined' && typeof Intl.Segmenter === 'function') {
      return Array.from(new Intl.Segmenter('es', { granularity: 'grapheme' }).segment(texto), function (s) { return s.segment; });
    }
    return Array.from(texto);
  }

  function leerFragmento(hash) {
    var parametros = new URLSearchParams(String(hash || '').replace(/^#/, ''));
    var salida = {};
    var acento = parametros.get('accent');
    var papel = parametros.get('paper');
    var tinta = parametros.get('tinta');
    var nombre = parametros.get('nombre');

    if (acento && HEX.test(acento)) salida.acento = acento.toLowerCase();
    if (papel && HEX.test(papel)) salida.papel = papel.toLowerCase();
    if (tinta && HEX.test(tinta)) salida.tinta = tinta.toLowerCase();
    if (nombre !== null) {
      var limpio = grafemas(nombre.replace(/[\u0000-\u001f\u007f]/g, '').trim()).slice(0, MAX_NOMBRE).join('');
      if (limpio) salida.nombre = limpio;
    }

    return salida;
  }

  function aplicarMarca(doc, marca) {
    var raiz = doc.querySelector('[data-marca]') || doc.documentElement;
    var estilo = raiz.style;

    if (marca.acento) {
      estilo.setProperty('--accent', '#' + marca.acento);
      estilo.setProperty('--on-accent', textoSobre(marca.acento));
    } else {
      estilo.removeProperty('--accent');
      estilo.removeProperty('--on-accent');
    }
    if (marca.papel) estilo.setProperty('--paper', '#' + marca.papel); else estilo.removeProperty('--paper');
    if (marca.tinta) estilo.setProperty('--ink', '#' + marca.tinta); else estilo.removeProperty('--ink');

    doc.querySelectorAll('.wordmark').forEach(function (nodo) {
      if (nodo.dataset.marcaOriginal === undefined) nodo.dataset.marcaOriginal = nodo.textContent || '';
      nodo.textContent = marca.nombre || nodo.dataset.marcaOriginal;
    });
  }

  function iniciar(doc, win) {
    var seleccion = new Set();
    var dialogo = doc.querySelector('#request-dialog');
    var aviso = doc.querySelector('#notice');
    var temporizador;

    if (aviso && !aviso.hasAttribute('role')) aviso.setAttribute('role', 'status');

    function avisar(texto) {
      if (!aviso) return;
      aviso.textContent = texto;
      aviso.classList.add('visible');
      win.clearTimeout(temporizador);
      temporizador = win.setTimeout(function () { aviso.classList.remove('visible'); }, 2600);
    }

    function pintarSeleccion() {
      doc.querySelectorAll('[data-count]').forEach(function (n) { n.textContent = String(seleccion.size); });
      var lista = doc.querySelector('#chosen-items');
      if (lista) {
        lista.replaceChildren();
        if (!seleccion.size) {
          var vacio = doc.createElement('p');
          vacio.textContent = 'Puedes preparar tu consulta sin seleccionar una opción.';
          lista.append(vacio);
        }
        seleccion.forEach(function (item) {
          var fila = doc.createElement('div');
          var etiqueta = doc.createElement('span');
          var quitar = doc.createElement('button');
          etiqueta.textContent = item;
          quitar.type = 'button';
          quitar.textContent = 'Quitar';
          quitar.addEventListener('click', function () { seleccion.delete(item); pintarSeleccion(); });
          fila.append(etiqueta, quitar);
          lista.append(fila);
        });
      }
      doc.querySelectorAll('[data-add]').forEach(function (boton) {
        var agregado = seleccion.has(boton.dataset.add);
        boton.setAttribute('aria-pressed', String(agregado));
        var texto = boton.querySelector('span');
        if (texto) texto.textContent = agregado ? 'Agregado a mi consulta' : 'Agregar a mi consulta';
      });
    }

    function abrirConsulta() {
      if (!dialogo) return;
      pintarSeleccion();
      var resultado = doc.querySelector('#result');
      if (resultado) resultado.textContent = '';
      dialogo.showModal();
    }

    function cerrarAlTocarFuera(d) {
      d.addEventListener('click', function (e) {
        if (e.target !== d) return;
        var r = d.getBoundingClientRect();
        if (e.clientX < r.left || e.clientX > r.right || e.clientY < r.top || e.clientY > r.bottom) d.close();
      });
    }

    doc.querySelectorAll('[data-add]').forEach(function (boton) {
      boton.addEventListener('click', function () {
        var clave = boton.dataset.add;
        if (seleccion.has(clave)) seleccion.delete(clave); else seleccion.add(clave);
        pintarSeleccion();
        avisar(seleccion.has(clave) ? 'Agregado a tu consulta.' : 'Opción retirada.');
      });
    });
    doc.querySelectorAll('[data-request]').forEach(function (b) { b.addEventListener('click', abrirConsulta); });
    doc.querySelectorAll('[data-close]').forEach(function (b) { b.addEventListener('click', function () { if (dialogo) dialogo.close(); }); });
    if (dialogo) cerrarAlTocarFuera(dialogo);

    var formulario = doc.querySelector('#enquiry');
    if (formulario) {
      formulario.addEventListener('submit', function (e) {
        e.preventDefault();
        var resultado = doc.querySelector('#result');
        if (resultado) resultado.textContent = 'Consulta de ejemplo preparada' + (seleccion.size ? ' con ' + seleccion.size + ' opciones' : '') + '. No se ha enviado información.';
      });
    }

    // Sin descargas ni impresión: el sandbox no las permite; no se ofrece lo que no funciona.
    doc.querySelectorAll('[data-request-download], [data-quote-download], [data-print]').forEach(function (b) { b.hidden = true; });

    doc.querySelectorAll('[data-filter]').forEach(function (boton) {
      boton.addEventListener('click', function () {
        doc.querySelectorAll('[data-filter]').forEach(function (x) { x.setAttribute('aria-pressed', String(x === boton)); });
        doc.querySelectorAll('[data-category]').forEach(function (x) { x.hidden = boton.dataset.filter !== 'all' && x.dataset.category !== boton.dataset.filter; });
      });
    });

    var movimiento = doc.querySelector('.motion-toggle');
    var reducido = win.matchMedia ? win.matchMedia('(prefers-reduced-motion: reduce)') : null;
    function pintarMovimiento(activo) {
      doc.documentElement.dataset.movimiento = activo ? 'activo' : 'pausado';
      if (!movimiento) return;
      movimiento.setAttribute('aria-pressed', String(activo));
      var texto = doc.createElement('span');
      texto.textContent = activo ? 'Movimiento activo' : 'Movimiento pausado';
      movimiento.replaceChildren(activo ? 'Ⅱ ' : '▶ ', texto);
    }
    var activo = !(reducido && reducido.matches);
    if (movimiento) {
      pintarMovimiento(activo);
      movimiento.addEventListener('click', function () { activo = !activo; pintarMovimiento(activo); });
    }

    var ficha = doc.querySelector('#item-dialog');
    var tituloElegido = '';
    if (ficha) {
      doc.querySelectorAll('[data-detail-title]').forEach(function (boton) {
        boton.addEventListener('click', function () {
          tituloElegido = boton.dataset.detailTitle || '';
          [['#item-title', 'detailTitle'], ['#item-category', 'detailCategory'], ['#item-description', 'detailDescription'], ['#item-note', 'detailNote']].forEach(function (par) {
            var destino = doc.querySelector(par[0]);
            if (destino) destino.textContent = boton.dataset[par[1]] || '';
          });
          ficha.showModal();
        });
      });
      var cerrarFicha = doc.querySelector('[data-item-close]');
      if (cerrarFicha) cerrarFicha.addEventListener('click', function () { ficha.close(); });
      var elegir = doc.querySelector('[data-item-select]');
      if (elegir) elegir.addEventListener('click', function () { seleccion.add(tituloElegido); pintarSeleccion(); ficha.close(); avisar('Agregado a tu consulta.'); });
      cerrarAlTocarFuera(ficha);
    }

    doc.querySelectorAll('[data-discover]').forEach(function (boton) {
      boton.addEventListener('click', function () {
        doc.querySelectorAll('[data-discover]').forEach(function (b) { b.setAttribute('aria-pressed', String(b === boton)); });
        doc.querySelectorAll('[data-discovery-slide]').forEach(function (panel) { panel.hidden = panel.dataset.discoverySlide !== boton.dataset.discover; });
      });
    });
    doc.querySelectorAll('[data-intent]').forEach(function (boton) {
      boton.addEventListener('click', function () {
        var mensaje = doc.querySelector('#enquiry textarea');
        if (mensaje && !mensaje.value) mensaje.value = 'Me interesa el enfoque: ' + boton.dataset.intent + '.';
        abrirConsulta();
      });
    });

    var menu = doc.querySelector('#mobile-menu');
    var abrirMenu = doc.querySelector('.mobile-menu-toggle');
    if (menu && abrirMenu) {
      abrirMenu.addEventListener('click', function () { menu.showModal(); });
      var cerrarMenu = menu.querySelector('[data-menu-close]');
      if (cerrarMenu) cerrarMenu.addEventListener('click', function () { menu.close(); });
      menu.querySelectorAll('a').forEach(function (a) { a.addEventListener('click', function () { menu.close(); }); });
      var consultaMenu = menu.querySelector('[data-menu-request]');
      if (consultaMenu) consultaMenu.addEventListener('click', function () { menu.close(); abrirConsulta(); });
    }

    doc.querySelectorAll('img').forEach(function (img) {
      function fallar() {
        if (img.dataset.unavailable) return;
        img.dataset.unavailable = 'true';
        img.hidden = true;
        var marcador = doc.createElement('div');
        marcador.className = 'image-unavailable';
        marcador.setAttribute('role', 'img');
        marcador.setAttribute('aria-label', img.alt || 'Imagen no disponible');
        var texto = doc.createElement('span');
        texto.textContent = 'Imagen no disponible · ' + (img.alt || 'Referencia visual');
        marcador.append(texto);
        if (img.parentElement) img.parentElement.append(marcador);
      }
      img.addEventListener('error', fallar);
      if (img.complete && img.naturalWidth === 0 && img.getAttribute('src')) fallar();
    });

    // Maquetas de sistemas (gestión, atención, documentos).
    function tablero() {
      var buscador = doc.querySelector('#work-search');
      var q = ((buscador && buscador.value) || '').trim().toLocaleLowerCase('es');
      doc.querySelectorAll('[data-task]').forEach(function (t) { t.hidden = !(t.dataset.task || '').includes(q); });
      doc.querySelectorAll('[data-stage]').forEach(function (columna) {
        var contador = columna.querySelector('[data-stage-count]');
        if (contador) contador.textContent = String(columna.querySelectorAll('[data-task]:not([hidden])').length);
      });
    }
    doc.querySelectorAll('[data-stage-select]').forEach(function (selector) {
      selector.addEventListener('change', function () {
        var destino = doc.querySelector('[data-stage="' + CSS.escape(selector.value) + '"] .work-tasks');
        var tarea = selector.closest('[data-task]');
        if (destino && tarea) destino.append(tarea);
        tablero();
      });
    });
    var buscadorDeTareas = doc.querySelector('#work-search');
    if (buscadorDeTareas) buscadorDeTareas.addEventListener('input', tablero);

    doc.querySelectorAll('[data-reply]').forEach(function (b) {
      b.addEventListener('click', function () {
        var campo = doc.querySelector('#reply-text');
        if (campo) { campo.value = b.dataset.reply || ''; campo.focus(); }
      });
    });
    var respuesta = doc.querySelector('#reply-form');
    if (respuesta) {
      respuesta.addEventListener('submit', function (e) {
        e.preventDefault();
        var campo = doc.querySelector('#reply-text');
        var hilo = doc.querySelector('#message-thread');
        var texto = campo ? campo.value.trim() : '';
        if (!texto || !hilo) return;
        var mensaje = doc.createElement('div');
        mensaje.className = 'message-out';
        mensaje.textContent = texto;
        hilo.append(mensaje);
        campo.value = '';
        hilo.scrollTop = hilo.scrollHeight;
      });
    }

    var moneda = new Intl.NumberFormat('es-CL', { style: 'currency', currency: 'CLP', maximumFractionDigits: 0 });
    function cotizar() {
      var filas = Array.from(doc.querySelectorAll('[data-quote-row]'));
      var totales = filas.map(function (fila) {
        var cantidad = Number((fila.querySelector('[data-qty]') || {}).value);
        var crudo = (fila.querySelector('[data-price]') || {}).value;
        var precio = crudo === '' || crudo === undefined ? null : Number(crudo);
        var valido = Number.isInteger(cantidad) && cantidad >= 1 && cantidad <= 10000 && precio !== null && Number.isInteger(precio) && precio >= 0 && precio <= 1000000000;
        return valido ? cantidad * precio : null;
      });
      doc.querySelectorAll('[data-line-total]').forEach(function (celda, i) { celda.textContent = totales[i] === null || totales[i] === undefined ? 'Por definir' : moneda.format(totales[i]); });
      var total = totales.some(function (t) { return t !== null; }) ? totales.reduce(function (s, t) { return s + (t || 0); }, 0) : null;
      var celdaTotal = doc.querySelector('[data-quote-total]');
      if (celdaTotal) celdaTotal.textContent = total === null ? 'Por definir' : moneda.format(total);
      var nota = doc.querySelector('[data-quote-note]');
      var pendientes = totales.filter(function (t) { return t === null; }).length;
      if (nota) nota.textContent = pendientes ? pendientes + ' concepto(s) pendiente(s) de un precio o cantidad válidos.' : 'Todos los conceptos tienen un importe. Revisa los datos antes de usar el borrador.';
    }
    doc.querySelectorAll('[data-qty], [data-price]').forEach(function (campo) { campo.addEventListener('input', cotizar); });

    aplicarMarca(doc, leerFragmento(win.location.hash));
    win.addEventListener('hashchange', function () { aplicarMarca(doc, leerFragmento(win.location.hash)); });
  }

  globalThis.HefestoVistaPrevia = { leerFragmento: leerFragmento, aplicarMarca: aplicarMarca, contraste: contraste, textoSobre: textoSobre, iniciar: iniciar };

  if (typeof document !== 'undefined' && document.currentScript) {
    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', function () { iniciar(document, window); });
    } else {
      iniciar(document, window);
    }
  }
})();
```

En `vite.config.js`, dentro de `input`, después de `'resources/js/sitio.js',`:

```js
                // Vista previa de plantillas (enmienda D1): guion CLÁSICO sin
                // import/export, servido dentro de un sandbox de origen opaco.
                'resources/js/plantillas/vista-previa.js',
```

En `vitest.config.ts`, `include` pasa a:

```ts
        include: ['resources/js/consola/**/*.test.{ts,tsx}', 'resources/js/sitio/**/*.test.js', 'resources/js/plantillas/**/*.test.js'],
```

- [ ] **Step 4: Correr y ver verde**

Run: los dos comandos del Step 2, y `env -C /home/cesar/Dev/hefesto-portal npm run build` seguido de:

```bash
grep -cE '^import |^export |import\(' /home/cesar/Dev/hefesto-portal/public/build/assets/vista-previa-*.js
```

Expected: Vitest y Pest en verde; el `grep` imprime `0` (el build no metió imports en el runtime).

- [ ] **Step 5: Commit**

```bash
git -C /home/cesar/Dev/hefesto-portal add resources/js/plantillas/vista-previa.js resources/js/plantillas/vista-previa.test.js tests/Feature/Plantillas/RuntimeDeVistaPreviaEsClasicoTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: runtime de la vista previa sin GSAP como guion clásico, con marca por fragmento aplicada como texto y una demostración que dice que no envía nada" -- resources/js/plantillas/vista-previa.js resources/js/plantillas/vista-previa.test.js vite.config.js vitest.config.ts tests/Feature/Plantillas/RuntimeDeVistaPreviaEsClasicoTest.php
```

---

### Task 28: Vista previa de borradores desde el panel y registro de accesibilidad (D9)

**Nivel:** barato · **Reglas:** `.ai/rules/configuracion.md` (comandos), spec §9.4 y D9

**Files:**
- Modify: `app/Filament/Resources/SiteTemplateResource/RelationManagers/VersionsRelationManager.php` (acción `vista_previa`)
- Create: `app/Console/Commands/RegistrarAccesibilidadDePlantilla.php`
- Test: `tests/Feature/Plantillas/BorradorYAccesibilidadTest.php`

**Interfaces:**
- Consumes: ruta `sitio.plantillas.vista.borrador` (Tarea 26), `SiteTemplateVersion::registrarAccesibilidad()` (Tarea 7).
- Produces: acción `vista_previa` (abre en pestaña nueva la URL firmada relativa de 10 min); `php artisan plantillas:registrar-accesibilidad {version : uuid} {informe : JSON {"vistas":{"editorial":{"graves":0},…}}}`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Filament\Resources\SiteTemplateResource\Pages\EditSiteTemplate;
use App\Filament\Resources\SiteTemplateResource\RelationManagers\VersionsRelationManager;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

it('la acción de vista previa abre el borrador con una firma relativa', function () {
    config()->set('mfa.enabled', false);
    Role::findOrCreate('super_admin', 'web');
    $cesar = User::factory()->create();
    $cesar->assignRole('super_admin');
    $plantilla = SiteTemplate::factory()->conVersionLista()->create(['slug' => 'cafeteria']);
    $version = $plantilla->fresh()->currentVersion;

    Livewire::actingAs($cesar)->test(VersionsRelationManager::class, ['ownerRecord' => $plantilla, 'pageClass' => EditSiteTemplate::class])
        ->assertTableActionVisible('vista_previa', $version)
        ->assertTableActionHasUrl('vista_previa', '/plantillas/cafeteria/borrador/'.$version->uuid.'/editorial?expires=', $version);
})->skip(fn (): bool => ! method_exists(Filament\Tables\Testing\TestsActions::class, 'assertTableActionHasUrl'), 'helper de Filament no disponible en esta versión: verificar a mano en el panel');

it('registra las violaciones graves sumando las vistas', function () {
    $version = SiteTemplateVersion::factory()->create();
    $informe = (string) tempnam(sys_get_temp_dir(), 'axe');
    file_put_contents($informe, json_encode(['vistas' => ['editorial' => ['graves' => 1], 'boutique' => ['graves' => 2], 'directo' => ['graves' => 0]]]));

    $this->artisan('plantillas:registrar-accesibilidad', ['version' => $version->uuid, 'informe' => $informe])
        ->expectsOutputToContain('3 violación(es) grave(s)')
        ->assertExitCode(0);

    expect($version->fresh()->accessibility_serious)->toBe(3)
        ->and($version->fresh()->accesibilidadAprobada())->toBeFalse();
});

it('acepta el slug de la plantilla y usa su versión vigente', function () {
    $plantilla = SiteTemplate::factory()->conVersionLista()->create(['slug' => 'cafeteria']);
    $informe = (string) tempnam(sys_get_temp_dir(), 'axe');
    file_put_contents($informe, json_encode(['vistas' => ['editorial' => ['graves' => 0]]]));

    $this->artisan('plantillas:registrar-accesibilidad', ['version' => 'cafeteria', 'informe' => $informe])->assertExitCode(0);

    expect($plantilla->fresh()->currentVersion->accesibilidadAprobada())->toBeTrue();
});

it('rechaza un informe mal formado o una versión inexistente', function () {
    $informe = (string) tempnam(sys_get_temp_dir(), 'axe');
    file_put_contents($informe, '{"vistas":"nada"}');
    $version = SiteTemplateVersion::factory()->create();

    $this->artisan('plantillas:registrar-accesibilidad', ['version' => $version->uuid, 'informe' => $informe])->assertExitCode(1);
    $this->artisan('plantillas:registrar-accesibilidad', ['version' => '00000000-0000-4000-8000-000000000000', 'informe' => $informe])->assertExitCode(1);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/BorradorYAccesibilidadTest.php`
Expected: FAIL — el comando no existe.

- [ ] **Step 3: Implementación mínima**

En `VersionsRelationManager`, agregar `use Illuminate\Support\Facades\URL;`, sumar `$this->accionVistaPrevia()` a `recordActions([...])` y:

```php
    /** Abre el borrador en sandbox con URL firmada relativa de 10 min (spec §9.4). */
    private function accionVistaPrevia(): Action
    {
        return Action::make('vista_previa')
            ->label('Vista previa')
            ->icon('heroicon-o-eye')
            ->visible(fn (SiteTemplateVersion $record): bool => $record->status === SiteTemplateVersion::ESTADO_LISTA
                && (auth()->user()?->can('view', $this->plantilla()) ?? false))
            ->url(fn (SiteTemplateVersion $record): string => URL::temporarySignedRoute(
                'sitio.plantillas.vista.borrador',
                now()->addMinutes((int) config('plantillas.vista_previa.firma_minutos')),
                ['plantilla' => $this->plantilla()->slug, 'version' => $record->uuid, 'vista' => 'editorial'],
                absolute: false,
            ), shouldOpenInNewTab: true);
    }
```

`app/Console/Commands/RegistrarAccesibilidadDePlantilla.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use Illuminate\Console\Command;
use JsonException;

/**
 * Registra el resultado de axe sobre las vistas de una versión (D9): violaciones
 * graves o críticas bloquean publicar. El informe lo produce la herramienta de
 * e2e (`e2e/tools/plantillas-miniaturas.spec.ts`) fuera de producción.
 */
final class RegistrarAccesibilidadDePlantilla extends Command
{
    protected $signature = 'plantillas:registrar-accesibilidad
        {version : uuid de la versión, o slug de la plantilla (usa su versión vigente)}
        {informe : JSON {"vistas":{"editorial":{"graves":0},…}}}';

    protected $description = 'Registra cuántas violaciones graves de accesibilidad tienen las vistas de una versión';

    public function handle(): int
    {
        $clave = (string) $this->argument('version');
        // Por slug sirve para cargar en producción el informe medido en local,
        // donde los uuids de las versiones importadas son otros.
        $version = SiteTemplateVersion::query()->where('uuid', $clave)->first()
            ?? SiteTemplate::query()->where('slug', $clave)->first()?->currentVersion;

        if ($version === null || $version->status !== SiteTemplateVersion::ESTADO_LISTA) {
            $this->error('No hay una versión lista con ese uuid.');

            return self::FAILURE;
        }

        try {
            $informe = json_decode((string) @file_get_contents((string) $this->argument('informe')), true, 8, JSON_THROW_ON_ERROR);
        } catch (JsonException) {
            $this->error('El informe no es un JSON válido.');

            return self::FAILURE;
        }

        if (! is_array($informe) || ! is_array($informe['vistas'] ?? null)) {
            $this->error('El informe no trae «vistas».');

            return self::FAILURE;
        }

        $graves = 0;

        foreach ($informe['vistas'] as $resultado) {
            if (! is_array($resultado) || ! is_int($resultado['graves'] ?? null) || $resultado['graves'] < 0) {
                $this->error('Cada vista necesita un número entero «graves».');

                return self::FAILURE;
            }

            $graves += $resultado['graves'];
        }

        $version->registrarAccesibilidad($graves);
        $this->info("Versión {$version->version}: {$graves} violación(es) grave(s) registradas.");

        return self::SUCCESS;
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS (el primer caso puede quedar `skipped`; entonces el orquestador abre la acción en el panel y confirma que la URL abre el borrador en una pestaña nueva).

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Console/Commands/RegistrarAccesibilidadDePlantilla.php tests/Feature/Plantillas/BorradorYAccesibilidadTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: vista previa de borradores desde el panel con firma de 10 minutos y registro de axe por versión, para que una vista con violaciones graves no se pueda publicar" -- app/Filament/Resources/SiteTemplateResource/RelationManagers/VersionsRelationManager.php app/Console/Commands/RegistrarAccesibilidadDePlantilla.php tests/Feature/Plantillas/BorradorYAccesibilidadTest.php
```

---

### Task 29: Verificación del sandbox en Chromium, Firefox y WebKit

**Nivel:** estándar · **Reglas:** `.ai/rules/cabeceras-y-csp.md` (listener `securitypolicyviolation` en el mundo principal), spec §9.2 «A verificar en navegador» y §18 (riesgo de motores)

**Files:**
- Create: `e2e/tests/plantillas-vista.spec.ts`
- Modify: `e2e/playwright.config.ts` (proyectos `plantillas-chromium`, `plantillas-firefox`, `plantillas-webkit`)

**Interfaces:**
- Consumes: rutas de la Tarea 26, runtime de la Tarea 27, seeder de la Tarea 25.
- Produces: evidencia de que en los tres motores `'self'` autoriza `/build/…` y los recursos desde el documento en sandbox, `frame-ancestors 'self'` deja enmarcarlo desde el propio sitio, el documento NO alcanza cookies ni `localStorage`, el formulario no se envía y el fragmento cambia la marca.

- [ ] **Step 1: Escribir el E2E**

`e2e/tests/plantillas-vista.spec.ts`:

```ts
import { expect, test, type Frame, type Page } from '@playwright/test';

/**
 * El sandbox de la vista previa en los tres motores (spec §9.2). Se enmarca
 * desde una página del propio sitio (la ficha) para probar frame-ancestors
 * 'self'. Datos: PlantillasDeDemostracionSeeder + feature plantillas encendida.
 */
async function enmarcar(page: Page, fragmento = ''): Promise<Frame> {
  await page.goto('/plantillas/cafeteria');
  await page.evaluate((src) => {
    const marco = document.createElement('iframe');
    marco.setAttribute('sandbox', 'allow-scripts');
    marco.setAttribute('title', 'Vista previa');
    marco.id = 'vista';
    marco.src = src;
    document.body.append(marco);
  }, '/plantillas/cafeteria/vista/editorial' + fragmento);
  const marco = page.frameLocator('#vista');
  await marco.locator('.hefesto-demo-aviso').waitFor();
  const frame = page.frames().find((f) => f.url().includes('/vista/editorial'));
  expect(frame, 'el iframe no cargó').toBeTruthy();
  return frame as Frame;
}

test('el runtime y los recursos cargan dentro del sandbox', async ({ page }) => {
  const frame = await enmarcar(page);

  expect(await frame.evaluate(() => typeof (globalThis as unknown as { HefestoVistaPrevia?: unknown }).HefestoVistaPrevia)).toBe('object');
  expect(await frame.evaluate(() => getComputedStyle(document.querySelector('[data-marca]') as Element).getPropertyValue('--accent').trim())).toBe('#773922');
  expect(await frame.evaluate(() => Array.from(document.images).filter((i) => i.getAttribute('src')?.includes('/recursos/')).every((i) => i.complete && i.naturalWidth > 0))).toBe(true);
});

test('el documento vive en un origen opaco: sin cookies ni almacenamiento', async ({ page }) => {
  const frame = await enmarcar(page);

  expect(await frame.evaluate(() => origin)).toBe('null');
  expect(await frame.evaluate(() => { try { return document.cookie; } catch { return 'bloqueado'; } })).toMatch(/^(bloqueado|)$/);
  expect(await frame.evaluate(() => { try { localStorage.getItem('x'); return 'accesible'; } catch { return 'bloqueado'; } })).toBe('bloqueado');
});

test('el formulario de demostración no navega ni envía', async ({ page }) => {
  const peticiones: string[] = [];
  page.on('request', (r) => { if (r.method() === 'POST') peticiones.push(r.url()); });
  const frame = await enmarcar(page);

  await frame.evaluate(() => (document.querySelector('#enquiry') as HTMLFormElement | null)?.requestSubmit());
  await page.waitForTimeout(500);

  expect(peticiones).toEqual([]);
});

test('el fragmento cambia la marca sin pedir nada al servidor', async ({ page }) => {
  const frame = await enmarcar(page, '#accent=0a7d52&nombre=Mi%20negocio');

  await expect.poll(() => frame.evaluate(() => document.querySelector('.wordmark')?.textContent)).toBe('Mi negocio');
  expect(await frame.evaluate(() => getComputedStyle(document.querySelector('[data-marca]') as Element).getPropertyValue('--accent').trim())).toBe('#0a7d52');
});

test('sin violaciones de CSP en la página que enmarca ni en la vista', async ({ page }) => {
  await page.addInitScript(() => {
    (window as unknown as { __v: string[] }).__v = [];
    document.addEventListener('securitypolicyviolation', (e) => (window as unknown as { __v: string[] }).__v.push(`${e.violatedDirective} ${e.blockedURI}`));
  });
  const frame = await enmarcar(page);

  expect(await page.evaluate(() => (window as unknown as { __v: string[] }).__v)).toEqual([]);
  expect(await frame.evaluate(() => (window as unknown as { __v?: string[] }).__v ?? [])).toEqual([]);
});
```

En `e2e/playwright.config.ts`, dentro de `projects`, agregar (y sumar `/plantillas-vista\.spec\.ts$/` al `testIgnore` de `chromium`, y excluirlo de `sitio`/`webkit-sitio` cambiando su `testMatch` a `/(sitio|plantillas)\.spec\.ts$/`, que ya no lo toma):

```ts
    /*
     * Sandbox de la vista previa de plantillas en los TRES motores (spec §9.2):
     * 'self' y frame-ancestors en un origen opaco se comportan distinto según
     * el navegador. Firefox necesita `npx playwright install firefox` una vez.
     */
    { name: 'plantillas-chromium', testMatch: /plantillas-vista\.spec\.ts$/, use: { ...devices['Desktop Chrome'] } },
    { name: 'plantillas-firefox', testMatch: /plantillas-vista\.spec\.ts$/, use: { ...devices['Desktop Firefox'] } },
    { name: 'plantillas-webkit', testMatch: /plantillas-vista\.spec\.ts$/, use: { ...devices['Desktop Safari'] } },
```

- [ ] **Step 2: 👤 Orquestador: navegador Firefox de Playwright (una vez)**

`env -C /home/cesar/Dev/hefesto-portal/e2e npx playwright install firefox` — descarga el binario del navegador (no toca `package.json` ni el lock). Si César no lo autoriza, el proyecto `plantillas-firefox` se corre en otro equipo y se anota.

- [ ] **Step 3: Correr en los tres motores**

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan db:seed --class=PlantillasDeDemostracionSeeder
env -C /home/cesar/Dev/hefesto-portal php artisan feature plantillas encendida
env -C /home/cesar/Dev/hefesto-portal npm run build
env -C /home/cesar/Dev/hefesto-portal/e2e BASE_URL=http://localhost:8231 npx playwright test plantillas-vista --project=plantillas-chromium --project=plantillas-firefox --project=plantillas-webkit
```

Expected: 5 casos × 3 motores en verde. **Si algún motor no autoriza `/build/…` o los recursos desde el origen opaco, o bloquea el enmarcado** (riesgo §18), se aplica el respaldo del spec: en `PoliticaDeVistaPrevia` se agrega el origen de `config('app.url')` explícito a `script-src`, `style-src`, `img-src`, `font-src` y `frame-ancestors` (junto a `'self'`), con un caso nuevo en `VistaPreviaTest` que lo fije, y se vuelve a correr. Si tampoco alcanza, se para y se le plantea a César D2-b (subdominio propio) — no se improvisa.

- [ ] **Step 4: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal make typecheck
git -C /home/cesar/Dev/hefesto-portal add e2e/tests/plantillas-vista.spec.ts
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: e2e del sandbox de la vista previa en Chromium, Firefox y WebKit, porque 'self' y frame-ancestors en un origen opaco cambian según el motor" -- e2e/tests/plantillas-vista.spec.ts e2e/playwright.config.ts
```

---

# F5 — Personalizador (Inertia + React público, D1)

### Task 30: Grupo `sitio-interactivo`, `HandleInertiaDelSitio`, Data classes y controlador del personalizador

**Nivel:** estándar · **Reglas:** `.ai/rules/sitio-publico.md` (enmienda D1 de la Tarea 1), `.ai/rules/middleware-del-panel.md` y `.ai/rules/proxies-y-limites-por-ip.md` (bootstrap/app.php), `.ai/rules/frontend-y-assets.md`, `CLAUDE.md` («Un modelo Eloquent nunca se pasa a Inertia», «Los tipos se generan»), skill `inertia-react-design`, spec §9.3 «Grupo de rutas y bundle»

**Files:**
- Create: `app/Http/Middleware/HandleInertiaDelSitio.php`
- Create: `routes/sitio-interactivo.php`
- Modify: `bootstrap/app.php` (grupo `sitio-interactivo` + carga del archivo)
- Create: `resources/views/sitio-interactivo.blade.php`
- Create: `resources/js/sitio-interactivo/app.tsx`
- Create: `resources/js/sitio-interactivo/pages/Sitio/Personalizador.tsx` (versión mínima; la completa en la Tarea 32)
- Create: `app/Data/Sitio/{PersonalizadorData,PlantillaResumenData,EstiloData,NivelData,VistaDisponibleData,EnlacesData}.php`
- Create: `app/Http/Controllers/Plantillas/PersonalizadorController.php`
- Modify: `config/inertia.php` (`pages.paths` suma `resource_path('js/sitio-interactivo/pages')`)
- Modify: `vite.config.js`, `tsconfig.json`, `resources/css/sitio.css` (`@source '../js/sitio-interactivo';`)
- Modify: `lang/es/plantillas.php`, `lang/en/plantillas.php` (claves `vistas.*`)
- Modify: `tests/Feature/Consola/FronteraDeLaConsolaTest.php`
- Modify (generado): `resources/js/consola/types/generated.d.ts`
- Test: `tests/Feature/Plantillas/PersonalizadorPublicoTest.php`

**Interfaces:**
- Consumes: `CatalogoDePlantillas`, `TextosLegales`, `Idioma::rutaDePlantilla()`, `Direccion`, `VistaDePlantilla`, `Feature`.
- Produces: rutas `sitio.plantillas.personalizar` (`GET /plantillas/{plantilla}/personalizar`) y `sitio.en.plantillas.personalizar` (`GET /en/templates/{plantilla}/customize`); página Inertia `Sitio/Personalizador` con prop única `personalizador`; tipos TS `App.Data.Sitio.{PersonalizadorData, PlantillaResumenData, EstiloData, NivelData, VistaDisponibleData, EnlacesData}` con estos campos exactos:
  - `PersonalizadorData { idioma: string; plantilla: PlantillaResumenData; estilos: EstiloData[]; niveles: NivelData[]; vistas: VistaDisponibleData[]; enlaces: EnlacesData; estiloInicial: string; nivelInicial: string; vistaInicial: string; anchoInicial: string }`
  - `PlantillaResumenData { slug: string; nombre: string; resumen: string | null; paginas: string[]; modulos: string[]; requisitos: string[]; acentoPorDefecto: string; papelPorDefecto: string; marcaPorDefecto: string }` (colores sin `#`, 6 hex en minúsculas)
  - `EstiloData { codigo: string; nombre: string; descripcion: string | null }`
  - `NivelData { codigo: string; nombre: string; sistemas: string[]; incluyePos: boolean; esMinimo: boolean }`
  - `VistaDisponibleData { codigo: string; nombre: string; sistemaRequerido: string | null; url: string }`
  - `EnlacesData { ficha: string; precios: string; pedir: string | null; descargar: string | null }`
  - `vistaInicial ∈ {'sitio','gestion','atencion','documentos'}`, `anchoInicial ∈ {'escritorio','tableta','movil'}`.

**Vector cubierto:** una página pública con React no hereda sesión, permisos ni rutas internas (middleware propio, `share()` enumerado: `app.nombre` e `idioma`), no emite cookies ni CSRF (sin `web`), no se cachea en proxies con el HTML/JSON mezclado (`no-cache`), y no filtra columnas de modelos (solo Data classes). La query (`estilo`, `nivel`, `vista`, `ancho`) se valida contra listas cerradas.

- [ ] **Step 1: Escribir el test que falla**

`tests/Feature/Plantillas/PersonalizadorPublicoTest.php`:

```php
<?php

use App\Http\Middleware\HandleInertiaDelSitio;
use App\Http\Middleware\HandleInertiaRequests;
use App\Models\SiteTemplate;
use App\Models\SiteTemplatePlanLevel;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Pennant\Feature;
use Spatie\LaravelData\Data;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('app.url', 'https://hefesto-studio.cl');
    Feature::activate('plantillas');
    foreach (['editorial', 'boutique', 'directo'] as $orden => $codigo) {
        App\Models\SiteTemplateStyle::factory()->codigo($codigo)->create(['sort' => $orden]);
    }
    $this->basico = SiteTemplatePlanLevel::factory()->codigo('basico', ['wordpress', 'woocommerce', 'odoo'])->create(['sort' => 1]);
    $this->premium = SiteTemplatePlanLevel::factory()->codigo('premium', ['wordpress', 'odoo', 'chatwoot', 'invoiceninja'])->create(['sort' => 3]);
    $this->plantilla = SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria', 'minimum_plan_level_id' => $this->basico->id]);
});

/** @return array<string, mixed> el JSON del atributo data-page */
function paginaInertia(string $html): array
{
    preg_match('/<script data-page="app" type="application\/json">(.*?)<\/script>/s', $html, $coincidencia);
    expect($coincidencia)->not->toBe([], 'la respuesta no trae el bloque de datos de Inertia');

    return json_decode(html_entity_decode($coincidencia[1]), true, 64, JSON_THROW_ON_ERROR);
}

it('responde la página Inertia sin sesión, sin cookies, sin caché compartida y noindex con canonical a la ficha', function () {
    $respuesta = $this->get('/plantillas/cafeteria/personalizar')->assertOk();
    $html = $respuesta->getContent();

    expect($respuesta->headers->getCookies())->toBe([])
        ->and((string) $respuesta->headers->get('Cache-Control'))->toContain('no-cache')
        ->and($html)->toContain('<meta name="robots" content="noindex,follow">')
        ->and($html)->toContain('<link rel="canonical" href="https://hefesto-studio.cl/plantillas/cafeteria">')
        ->and((string) $respuesta->headers->get('Content-Security-Policy'))->toContain("script-src 'self' 'nonce-")
        ->and((string) $respuesta->headers->get('Content-Security-Policy'))->not->toContain("'unsafe-inline'")
        ->and(preg_match('/<script(?![^>]*\b(type="application\/json"|src=))[^>]*>/', $html))->toBe(0, 'hay un guion ejecutable en línea');
});

it('comparte solo el nombre de la app y el idioma: sin auth, sin Ziggy, sin errores de sesión', function () {
    $pagina = paginaInertia($this->get('/plantillas/cafeteria/personalizar')->getContent());

    expect($pagina['component'])->toBe('Sitio/Personalizador')
        ->and(array_keys($pagina['props']))->toEqualCanonicalizing(['app', 'idioma', 'personalizador'])
        ->and($pagina['props']['personalizador']['plantilla']['slug'])->toBe('cafeteria')
        ->and($pagina['props']['personalizador']['plantilla']['acentoPorDefecto'])->toBe('773922');
});

it('entrega sus props solo como Data classes', function () {
    $espia = Inertia::spy();
    $this->get('/plantillas/cafeteria/personalizar');

    $espia->shouldHaveReceived('render')->withArgs(function (string $componente, array $props): bool {
        foreach ($props as $valor) {
            expect($valor)->toBeInstanceOf(Data::class);
        }

        return $componente === 'Sitio/Personalizador';
    });
});

it('lee el estado inicial de la query solo si es válido', function () {
    $valido = paginaInertia($this->get('/plantillas/cafeteria/personalizar?estilo=boutique&nivel=premium&vista=documentos&ancho=movil')->getContent())['props']['personalizador'];
    $raro = paginaInertia($this->get('/plantillas/cafeteria/personalizar?estilo=%3Cscript%3E&nivel=oro&vista=documentos&ancho=gigante')->getContent())['props']['personalizador'];

    expect([$valido['estiloInicial'], $valido['nivelInicial'], $valido['vistaInicial'], $valido['anchoInicial']])->toBe(['boutique', 'premium', 'sitio', 'movil'])
        ->and([$raro['estiloInicial'], $raro['nivelInicial'], $raro['vistaInicial'], $raro['anchoInicial']])->toBe(['editorial', 'basico', 'sitio', 'escritorio']);
});

it('no ofrece sin precio y no enlaza a pedir con el candado legal cerrado', function () {
    $datos = paginaInertia($this->get('/plantillas/cafeteria/personalizar')->getContent())['props']['personalizador'];

    expect($datos['enlaces']['pedir'])->toBeNull()
        ->and($datos['enlaces']['ficha'])->toBe('/plantillas/cafeteria')
        ->and(json_encode($datos))->not->toContain('price');
});

it('404 con la feature apagada, para un borrador y en inglés sin textos en inglés', function () {
    $this->get('/en/templates/cafeteria/customize')->assertNotFound();
    SiteTemplate::factory()->create(['slug' => 'borrador']);
    $this->get('/plantillas/borrador/personalizar')->assertNotFound();

    Feature::deactivate('plantillas');
    $this->get('/plantillas/cafeteria/personalizar')->assertNotFound();
});

it('el grupo sitio-interactivo no pasa por web ni usa el middleware de la consola', function () {
    foreach (['sitio.plantillas.personalizar', 'sitio.en.plantillas.personalizar'] as $nombre) {
        $middleware = Route::getRoutes()->getByName($nombre)?->gatherMiddleware() ?? [];

        expect($middleware)->toContain('sitio-interactivo')
            ->and($middleware)->not->toContain('web')
            ->and($middleware)->not->toContain(HandleInertiaRequests::class);
    }

    $grupo = app(Illuminate\Foundation\Http\Kernel::class)->getMiddlewareGroups()['sitio-interactivo'] ?? [];
    expect($grupo)->toContain(HandleInertiaDelSitio::class);
});
```

En `tests/Feature/Consola/FronteraDeLaConsolaTest.php`:
1. En el primer caso, `->notName('consola.blade.php')` pasa a `->notName(['consola.blade.php', 'sitio-interactivo.blade.php'])` y se agrega al final del archivo:

```php
it('la vista raíz del sitio interactivo no carga la consola', function () {
    $vista = (string) file_get_contents(resource_path('views/sitio-interactivo.blade.php'));

    expect(str_contains($vista, 'js/consola'))->toBeFalse('sitio-interactivo.blade.php carga el bundle de la consola')
        ->and(str_contains($vista, 'resources/js/sitio-interactivo/app.tsx'))->toBeTrue();
});

it('ninguna ruta del grupo sitio renderiza Inertia y toda ruta con HandleInertiaDelSitio es del sitio interactivo y noindex', function () {
    foreach (Route::getRoutes() as $ruta) {
        $middleware = array_map(fn (mixed $m): string => is_string($m) ? $m : $m::class, $ruta->gatherMiddleware());
        $esDelSitio = in_array('sitio', $middleware, true);
        $esInteractiva = in_array('sitio-interactivo', $middleware, true);

        expect($esDelSitio && $esInteractiva)->toBeFalse("/{$ruta->uri()} mezcla el grupo sitio con Inertia");

        if ($esInteractiva) {
            expect(in_array((string) $ruta->getName(), ['sitio.plantillas.personalizar', 'sitio.en.plantillas.personalizar'], true))
                ->toBeTrue("/{$ruta->uri()} es Inertia público sin estar declarada en routes/sitio-interactivo.php");
        }
    }

    expect((string) file_get_contents(resource_path('views/sitio-interactivo.blade.php')))->toContain('<meta name="robots" content="noindex,follow">');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PersonalizadorPublicoTest.php tests/Feature/Consola/FronteraDeLaConsolaTest.php`
Expected: FAIL — 404 en `/plantillas/cafeteria/personalizar`; la vista raíz no existe.

- [ ] **Step 3: Implementación mínima (backend)**

Antes de escribir: `search-docs` con `['inertia middleware share root view', 'inertia response withViewData']` (inertia-laravel 3) y Context7 `@inertiajs/react` `router.replace` (verificado en `node_modules/@inertiajs/core/types/router.d.ts`: `replace(params: ClientSideVisitOptions)` con `url`, `preserveState`, `preserveScroll`).

`app/Http/Middleware/HandleInertiaDelSitio.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Support\Sitio\Idioma;
use Illuminate\Http\Request;
use Inertia\Middleware;

/**
 * Inertia de las pantallas públicas interactivas (D1). NO es el de la consola:
 * otra vista raíz y un `share()` enumerado a mano con lo mínimo. Sin
 * `parent::share()` (trae `errors`, que mira la sesión), sin auth, sin Ziggy:
 * los enlaces viajan como strings relativos dentro de las Data classes.
 */
final class HandleInertiaDelSitio extends Middleware
{
    protected $rootView = 'sitio-interactivo';

    public function version(Request $request): ?string
    {
        return parent::version($request);
    }

    /** @return array<string, mixed> */
    public function share(Request $request): array
    {
        return [
            'app' => ['nombre' => (string) config('sitio.nombre')],
            'idioma' => Idioma::actual(),
        ];
    }
}
```

En `bootstrap/app.php`: agregar `use App\Http\Middleware\HandleInertiaDelSitio;`; dentro de `withMiddleware`, después del grupo `sitio`:

```php
        // Pantallas públicas interactivas (D1, routes/sitio-interactivo.php):
        // Inertia sin sesión, cookies ni CSRF (sin «web»), con la política del
        // sitio y su propio middleware de Inertia. `no-cache`: Inertia responde
        // HTML o JSON según X-Inertia y esa variación no va a cachés compartidas.
        $middleware->group('sitio-interactivo', [
            NoncePorPeticion::class,
            AddCspHeaders::class,
            CabecerasDeEndurecimiento::class,
            HandleInertiaDelSitio::class,
            'cache.headers:no_cache',
        ]);
```

y dentro de `then:`, después de la línea de `routes/plantillas.php`:

```php
            // Inertia público (D1): solo lo declarado en este archivo.
            Route::middleware('sitio-interactivo')->group(base_path('routes/sitio-interactivo.php'));
```

`routes/sitio-interactivo.php`:

```php
<?php

declare(strict_types=1);

use App\Http\Controllers\Plantillas\PersonalizadorController;
use App\Http\Middleware\IdiomaDelSitio;
use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| Pantallas públicas interactivas (enmienda D1, spec 2026-10-10 §9.3)
|--------------------------------------------------------------------------
|
| Inertia + React público vive SOLO acá. Sin sesión, cookies ni CSRF; noindex
| con canonical a su página Blade; props solo por Data classes
| (PersonalizadorPublicoTest, FronteraDeLaConsolaTest). Nunca reemplazan la
| página SEO.
|
*/
$slug = '[a-z0-9]+(?:-[a-z0-9]+)*';

Route::middleware(['feature:plantillas', IdiomaDelSitio::class.':es'])->group(function () use ($slug): void {
    Route::get('/plantillas/{plantilla}/personalizar', PersonalizadorController::class)
        ->where('plantilla', $slug)
        ->name('sitio.plantillas.personalizar');
});

Route::middleware(['feature:plantillas', IdiomaDelSitio::class.':en'])->prefix('en')->name('sitio.en.')->group(function () use ($slug): void {
    Route::get('/templates/{plantilla}/customize', PersonalizadorController::class)
        ->where('plantilla', $slug)
        ->name('plantillas.personalizar');
});
```

`app/Data/Sitio/EstiloData.php`:

```php
<?php

declare(strict_types=1);

namespace App\Data\Sitio;

use Spatie\LaravelData\Data;

final class EstiloData extends Data
{
    public function __construct(
        public string $codigo,
        public string $nombre,
        public ?string $descripcion,
    ) {}
}
```

`app/Data/Sitio/NivelData.php`:

```php
<?php

declare(strict_types=1);

namespace App\Data\Sitio;

use Spatie\LaravelData\Data;

/** Nivel de la biblioteca (D7: solo nombre y sistemas, sin precio). */
final class NivelData extends Data
{
    /** @param list<string> $sistemas */
    public function __construct(
        public string $codigo,
        public string $nombre,
        public array $sistemas,
        public bool $incluyePos,
        public bool $esMinimo,
    ) {}
}
```

`app/Data/Sitio/VistaDisponibleData.php`:

```php
<?php

declare(strict_types=1);

namespace App\Data\Sitio;

use Spatie\LaravelData\Data;

/** Una vista previa de la versión vigente, con su URL relativa en sandbox. */
final class VistaDisponibleData extends Data
{
    public function __construct(
        public string $codigo,
        public string $nombre,
        public ?string $sistemaRequerido,
        public string $url,
    ) {}
}
```

`app/Data/Sitio/EnlacesData.php`:

```php
<?php

declare(strict_types=1);

namespace App\Data\Sitio;

use Spatie\LaravelData\Data;

/** Enlaces relativos (sin Ziggy). `pedir` null = candado L19 cerrado; `descargar` null = interruptor apagado. */
final class EnlacesData extends Data
{
    public function __construct(
        public string $ficha,
        public string $precios,
        public ?string $pedir,
        public ?string $descargar,
    ) {}
}
```

`app/Data/Sitio/PlantillaResumenData.php`:

```php
<?php

declare(strict_types=1);

namespace App\Data\Sitio;

use Spatie\LaravelData\Data;

/** Lo que el personalizador muestra de la plantilla. Colores sin «#». Sin precios. */
final class PlantillaResumenData extends Data
{
    /**
     * @param  list<string>  $paginas
     * @param  list<string>  $modulos
     * @param  list<string>  $requisitos
     */
    public function __construct(
        public string $slug,
        public string $nombre,
        public ?string $resumen,
        public array $paginas,
        public array $modulos,
        public array $requisitos,
        public string $acentoPorDefecto,
        public string $papelPorDefecto,
        public string $marcaPorDefecto,
    ) {}
}
```

`app/Data/Sitio/PersonalizadorData.php`:

```php
<?php

declare(strict_types=1);

namespace App\Data\Sitio;

use App\Enums\SistemaDePlantilla;
use App\Enums\VistaDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplatePlanLevel;
use App\Models\SiteTemplateStyle;
use App\Models\SiteTemplateVersion;
use App\Support\Sitio\Idioma;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\Route;
use Laravel\Pennant\Feature;
use Spatie\LaravelData\Attributes\DataCollectionOf;
use Spatie\LaravelData\Data;

/** La única prop de `Sitio/Personalizador` (spec §9.3). */
final class PersonalizadorData extends Data
{
    public const array ANCHOS = ['escritorio', 'tableta', 'movil'];

    /**
     * @param  list<EstiloData>  $estilos
     * @param  list<NivelData>  $niveles
     * @param  list<VistaDisponibleData>  $vistas
     */
    public function __construct(
        public string $idioma,
        public PlantillaResumenData $plantilla,
        #[DataCollectionOf(EstiloData::class)]
        public array $estilos,
        #[DataCollectionOf(NivelData::class)]
        public array $niveles,
        #[DataCollectionOf(VistaDisponibleData::class)]
        public array $vistas,
        public EnlacesData $enlaces,
        public string $estiloInicial,
        public string $nivelInicial,
        public string $vistaInicial,
        public string $anchoInicial,
    ) {}

    /**
     * @param  Collection<int, SiteTemplateStyle>  $estilos
     * @param  Collection<int, SiteTemplatePlanLevel>  $niveles
     * @param  array<string, mixed>  $consulta
     */
    public static function desde(SiteTemplate $plantilla, SiteTemplateVersion $version, Collection $estilos, Collection $niveles, string $idioma, bool $pedidoAbierto, array $consulta): self
    {
        $estilosData = $estilos
            ->filter(fn (SiteTemplateStyle $estilo): bool => ($vista = VistaDePlantilla::tryFrom($estilo->code)) !== null && $vista->esEstilo() && $version->tieneVista($vista))
            ->map(fn (SiteTemplateStyle $estilo): EstiloData => new EstiloData($estilo->code, $estilo->nombre($idioma), $estilo->descripcion($idioma)))
            ->values()->all();

        $nivelesData = $niveles
            ->map(fn (SiteTemplatePlanLevel $nivel): NivelData => new NivelData(
                $nivel->code,
                $nivel->nombre($idioma),
                array_map(fn (SistemaDePlantilla $sistema): string => $sistema->value, $nivel->sistemas()),
                $nivel->includes_pos,
                $nivel->id === $plantilla->minimum_plan_level_id,
            ))->values()->all();

        $vistas = [];
        foreach (VistaDePlantilla::cases() as $vista) {
            if ($version->tieneVista($vista)) {
                $vistas[] = new VistaDisponibleData(
                    $vista->value,
                    (string) __("plantillas.vistas.{$vista->value}"),
                    $vista->sistemaRequerido()?->value,
                    route('sitio.plantillas.vista', ['plantilla' => $plantilla->slug, 'vista' => $vista->value], false),
                );
            }
        }

        $codigosDeEstilo = array_map(fn (EstiloData $estilo): string => $estilo->codigo, $estilosData);
        $codigosDeNivel = array_map(fn (NivelData $nivel): string => $nivel->codigo, $nivelesData);
        $minimo = collect($nivelesData)->firstWhere('esMinimo', true)?->codigo ?? ($codigosDeNivel[0] ?? '');

        $estilo = in_array($consulta['estilo'] ?? null, $codigosDeEstilo, true) ? (string) $consulta['estilo'] : ($codigosDeEstilo[0] ?? 'editorial');
        $nivel = in_array($consulta['nivel'] ?? null, $codigosDeNivel, true) ? (string) $consulta['nivel'] : $minimo;

        $sistemasDelNivel = collect($nivelesData)->firstWhere('codigo', $nivel)?->sistemas ?? [];
        $vistaPedida = VistaDePlantilla::tryFrom((string) ($consulta['vista'] ?? ''));
        $vistaInicial = $vistaPedida !== null && ! $vistaPedida->esEstilo() && $version->tieneVista($vistaPedida)
            && in_array($vistaPedida->sistemaRequerido()?->value, $sistemasDelNivel, true)
            ? $vistaPedida->value
            : 'sitio';

        $marca = (array) ($version->pack['brand'] ?? []);

        return new self(
            idioma: $idioma,
            plantilla: new PlantillaResumenData(
                slug: $plantilla->slug,
                nombre: (string) $plantilla->texto('name', $idioma),
                resumen: $plantilla->texto('summary', $idioma),
                paginas: array_values(array_filter((array) ($version->pack['pages'] ?? []), 'is_string')),
                modulos: array_values(array_filter((array) ($version->pack['modules'] ?? []), 'is_string')),
                requisitos: $plantilla->lista('requirements', $idioma),
                acentoPorDefecto: ltrim((string) ($marca['primary'] ?? '#773922'), '#'),
                papelPorDefecto: ltrim((string) ($marca['secondary'] ?? '#f3ebde'), '#'),
                marcaPorDefecto: mb_substr((string) ($marca['name'] ?? $plantilla->name_es), 0, 40),
            ),
            estilos: $estilosData,
            niveles: $nivelesData,
            vistas: $vistas,
            enlaces: new EnlacesData(
                ficha: Idioma::rutaDePlantilla($plantilla->slug, $idioma),
                precios: Idioma::ruta('precios', $idioma),
                pedir: $pedidoAbierto ? route('app.estudio.nuevo', [], false) : null,
                descargar: Route::has('sitio.plantillas.descargar') && Feature::active('plantillas-descargas') && $version->download_path !== null
                    ? Idioma::rutaDePlantilla($plantilla->slug, $idioma, 'descargar')
                    : null,
            ),
            estiloInicial: $estilo,
            nivelInicial: $nivel,
            vistaInicial: $vistaInicial,
            anchoInicial: in_array($consulta['ancho'] ?? null, self::ANCHOS, true) ? (string) $consulta['ancho'] : 'escritorio',
        );
    }
}
```

`app/Http/Controllers/Plantillas/PersonalizadorController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Plantillas;

use App\Data\Sitio\PersonalizadorData;
use App\Support\Legal\TextosLegales;
use App\Support\Plantillas\CatalogoDePlantillas;
use App\Support\Sitio\Direccion;
use App\Support\Sitio\Idioma;
use Illuminate\Http\Request;
use Inertia\Inertia;
use Inertia\Response;

/**
 * Personalizador público (spec §9.3, D1). Solo plantillas publicadas; en inglés
 * solo si tiene inglés. La marca nunca viaja al servidor (va en el fragmento
 * del iframe); la query solo lleva estilo, nivel, vista y ancho, validados.
 */
final class PersonalizadorController
{
    public function __invoke(Request $peticion, string $plantilla, CatalogoDePlantillas $catalogo, TextosLegales $textos): Response
    {
        $idioma = Idioma::actual();
        $registro = $catalogo->porSlug($plantilla);
        $version = $registro?->currentVersion;

        abort_if($registro === null || $version === null || ($idioma !== 'es' && ! $registro->tieneIngles()), 404);

        return Inertia::render('Sitio/Personalizador', [
            'personalizador' => PersonalizadorData::desde($registro, $version, $catalogo->estilos(), $catalogo->niveles(), $idioma, $textos->aprobados(), $peticion->query()),
        ])->withViewData([
            'canonica' => Direccion::absoluta(Idioma::rutaDePlantilla($registro->slug, $idioma)),
        ]);
    }
}
```

`resources/views/sitio-interactivo.blade.php`:

```blade
{{--
    Vista raíz de las pantallas públicas interactivas (D1). Sin guion en línea:
    el tema lo aplica sitio-tema.js (archivo, guion clásico) y el estado inicial
    de Inertia viaja en un bloque JSON que el navegador no ejecuta. noindex con
    canonical a la ficha Blade: el personalizador no compite con su página SEO.
--}}
<!DOCTYPE html>
<html lang="{{ \App\Support\Sitio\Idioma::actual() }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="color-scheme" content="light dark">
    <meta name="robots" content="noindex,follow">
    @isset($canonica)
        <link rel="canonical" href="{{ $canonica }}">
    @endisset
    <title inertia>{{ config('sitio.nombre') }}</title>
    <link rel="icon" type="image/png" sizes="32x32" href="/imagenes/sitio/favicon-32.png">
    @vite(['resources/css/sitio.css', 'resources/js/sitio-tema.js', 'resources/js/sitio-interactivo/app.tsx'])
    <x-inertia::head />
</head>
<body class="min-h-full bg-lienzo font-sans text-tinta antialiased" data-sitio>
    <x-inertia::app />
</body>
</html>
```

`resources/js/sitio-interactivo/app.tsx`:

```tsx
/*
 * Entrada de las pantallas públicas interactivas (D1). Separada de la consola:
 * otra vista raíz, otras páginas, sin Ziggy ni auth. Sin barra de progreso: el
 * personalizador no visita el servidor al cambiar opciones (router.replace).
 */
import { createInertiaApp } from '@inertiajs/react';
import type { ComponentType } from 'react';
import { createRoot } from 'react-dom/client';

type ModuloDePagina = { default: ComponentType<Record<string, unknown>> };

const paginas = import.meta.glob<ModuloDePagina>(['./pages/**/*.tsx', '!./pages/**/*.test.tsx']);

/** Nonce de la política por la PROPIEDAD `.nonce` (los navegadores esconden el atributo). */
function nonceDeLaPolitica(): string | undefined {
    const guion = document.querySelector<HTMLScriptElement>('script[nonce]');

    return guion?.nonce || undefined;
}

void createInertiaApp({
    nonce: nonceDeLaPolitica(),
    progress: false,
    resolve: (nombre: string) => {
        const cargar = paginas[`./pages/${nombre}.tsx`];

        if (!cargar) {
            throw new Error(`La página «${nombre}» no existe en resources/js/sitio-interactivo/pages.`);
        }

        return cargar().then((modulo) => modulo.default);
    },
    setup({ el, App, props }) {
        createRoot(el).render(<App {...props} />);
    },
});
```

`resources/js/sitio-interactivo/pages/Sitio/Personalizador.tsx` (mínima, la reemplaza la Tarea 32):

```tsx
import { Head } from '@inertiajs/react';

type Props = { personalizador: App.Data.Sitio.PersonalizadorData };

export default function Personalizador({ personalizador }: Props) {
    return (
        <main id="contenido">
            <Head title={personalizador.plantilla.nombre} />
            <h1>{personalizador.plantilla.nombre}</h1>
            <a href={personalizador.enlaces.ficha}>{personalizador.idioma === 'en' ? 'Back to the template' : 'Volver a la ficha'}</a>
        </main>
    );
}
```

En `config/inertia.php`, `pages.paths` queda:

```php
        'paths' => [
            resource_path('js/consola/pages'),
            // Pantallas públicas interactivas (D1).
            resource_path('js/sitio-interactivo/pages'),
        ],
```

En `vite.config.js`, después de `'resources/js/consola/app.tsx',`:

```js
                // Pantallas públicas interactivas (D1): otra app Inertia, sin la consola.
                'resources/js/sitio-interactivo/app.tsx',
```

En `tsconfig.json`, `include` pasa a `["resources/js/consola/**/*", "resources/js/sitio-interactivo/**/*", "vitest.config.ts"]`. En `resources/css/sitio.css`, después de `@source '../views/components/cuenta';` se agrega `@source '../js/sitio-interactivo';`.

En `lang/es/plantillas.php` y `lang/en/plantillas.php`, agregar la clave `vistas` (mismas claves):

```php
    // es
    'vistas' => ['editorial' => 'Editorial', 'boutique' => 'Boutique', 'directo' => 'Directo', 'gestion' => 'Gestión', 'atencion' => 'Atención', 'documentos' => 'Documentos'],
```

```php
    // en
    'vistas' => ['editorial' => 'Editorial', 'boutique' => 'Boutique', 'directo' => 'Direct', 'gestion' => 'Management', 'atencion' => 'Customer service', 'documentos' => 'Documents'],
```

- [ ] **Step 4: Generar los tipos y correr**

```bash
env -C /home/cesar/Dev/hefesto-portal npm run types:generate
env -C /home/cesar/Dev/hefesto-portal npm run types:check
```

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/PersonalizadorPublicoTest.php tests/Feature/Consola tests/Feature/Plantillas/SeoDePlantillasTest.php`
Expected: PASS (incluido `TiposGeneradosAlDiaTest`, `InertiaVaSoloEnLaConsolaTest`, `PropsDeLaConsolaSonDataTest` sin cambios); `generated.d.ts` con `namespace Sitio {` y los seis tipos.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Http/Middleware/HandleInertiaDelSitio.php routes/sitio-interactivo.php resources/views/sitio-interactivo.blade.php resources/js/sitio-interactivo app/Data/Sitio app/Http/Controllers/Plantillas/PersonalizadorController.php tests/Feature/Plantillas/PersonalizadorPublicoTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: grupo Inertia público sin sesión ni cookies, con su propio middleware, props solo por Data classes y noindex con canonical a la ficha, según la enmienda D1" -- app/Http/Middleware/HandleInertiaDelSitio.php routes/sitio-interactivo.php bootstrap/app.php resources/views/sitio-interactivo.blade.php resources/js/sitio-interactivo/app.tsx resources/js/sitio-interactivo/pages/Sitio/Personalizador.tsx app/Data/Sitio/PersonalizadorData.php app/Data/Sitio/PlantillaResumenData.php app/Data/Sitio/EstiloData.php app/Data/Sitio/NivelData.php app/Data/Sitio/VistaDisponibleData.php app/Data/Sitio/EnlacesData.php app/Http/Controllers/Plantillas/PersonalizadorController.php config/inertia.php vite.config.js tsconfig.json resources/css/sitio.css lang/es/plantillas.php lang/en/plantillas.php tests/Feature/Consola/FronteraDeLaConsolaTest.php resources/js/consola/types/generated.d.ts tests/Feature/Plantillas/PersonalizadorPublicoTest.php
```

---

### Task 31: Lógica pura del personalizador (contraste, fragmento, textos)

**Nivel:** barato · **Reglas:** skill `inertia-react-design` (sin hex en TSX: los valores de color de la marca viven en `.ts` de lógica, no en estilos), spec §9.3 «Marca» y «Cómo viaja la marca»

**Files:**
- Create: `resources/js/sitio-interactivo/lib/contraste.ts` (+ `contraste.test.ts`)
- Create: `resources/js/sitio-interactivo/lib/fragmento.ts` (+ `fragmento.test.ts`)
- Create: `resources/js/sitio-interactivo/lib/textos.ts`
- Modify: `vitest.config.ts` (`include` suma `resources/js/sitio-interactivo/**/*.test.{ts,tsx}`)

**Interfaces:**
- Consumes: nada.
- Produces: `normalizarHex(valor: string): string | null` (devuelve 6 hex en minúsculas sin `#`); `contraste(a: string, b: string): number`; `textoQueCumple(fondo: string): string` (`'000000'` o `'ffffff'`); `type Marca = { acento: string; papel: string; nombre: string }`; `MAX_NOMBRE = 40`; `recortarNombre(nombre: string): string`; `fragmentoDeMarca(marca: Marca): string`; `urlConMarca(base: string, marca: Marca): string`; `consultaDeEstado(estado: { estilo: string; nivel: string; vista: string; ancho: string }): string`; `textos(idioma: string): Textos` con las claves usadas en la Tarea 32.

- [ ] **Step 1: Escribir los tests que fallan**

`resources/js/sitio-interactivo/lib/contraste.test.ts`:

```ts
import { contraste, normalizarHex, textoQueCumple } from '@/sitio-interactivo/lib/contraste';

describe('contraste', () => {
  it('normaliza hex con o sin #, y rechaza lo demás', () => {
    expect(normalizarHex('#77AA22')).toBe('77aa22');
    expect(normalizarHex('77aa22')).toBe('77aa22');
    expect(normalizarHex('#7a2')).toBeNull();
    expect(normalizarHex('red')).toBeNull();
    expect(normalizarHex('77aa22;background:url(x)')).toBeNull();
  });

  it('calcula la razón WCAG', () => {
    expect(contraste('000000', 'ffffff')).toBeCloseTo(21, 0);
    expect(contraste('777777', 'ffffff')).toBeCloseTo(4.48, 1);
  });

  it('propone el texto que más contrasta', () => {
    expect(textoQueCumple('ffffff')).toBe('000000');
    expect(textoQueCumple('773922')).toBe('ffffff');
  });
});
```

`resources/js/sitio-interactivo/lib/fragmento.test.ts`:

```ts
import { consultaDeEstado, fragmentoDeMarca, recortarNombre, urlConMarca } from '@/sitio-interactivo/lib/fragmento';

describe('fragmento de marca', () => {
  it('va en el fragmento, con el texto sobre el papel ya elegido', () => {
    expect(fragmentoDeMarca({ acento: '773922', papel: 'f3ebde', nombre: 'Mi café' })).toBe('#accent=773922&paper=f3ebde&tinta=000000&nombre=Mi+caf%C3%A9');
  });

  it('cambiar la marca no cambia la ruta del iframe, solo el fragmento', () => {
    const a = urlConMarca('/plantillas/cafeteria/vista/editorial', { acento: '773922', papel: 'f3ebde', nombre: 'A' });
    const b = urlConMarca('/plantillas/cafeteria/vista/editorial', { acento: '0a7d52', papel: 'f3ebde', nombre: 'B' });
    expect(a.split('#')[0]).toBe(b.split('#')[0]);
  });

  it('recorta a 40 grafemas sin partir un emoji compuesto (Review Focus 3)', () => {
    const nombre = recortarNombre('👩‍🍳'.repeat(50));
    expect([...new Intl.Segmenter('es', { granularity: 'grapheme' }).segment(nombre)].length).toBe(40);
  });

  it('la query lleva estilo, nivel, vista y ancho, nunca la marca', () => {
    expect(consultaDeEstado({ estilo: 'boutique', nivel: 'premium', vista: 'sitio', ancho: 'movil' })).toBe('?estilo=boutique&nivel=premium&vista=sitio&ancho=movil');
  });
});
```

- [ ] **Step 2: Correrlos y ver que fallan**

Run (implementador): `env -C /home/cesar/Dev/hefesto-portal npx vitest run resources/js/sitio-interactivo/lib`
Expected: FAIL — no se encuentran los módulos (o Vitest no los incluye hasta tocar `vitest.config.ts`).

- [ ] **Step 3: Implementación mínima**

`resources/js/sitio-interactivo/lib/contraste.ts`:

```ts
/**
 * Contraste WCAG para los colores de marca que elige la persona (spec §9.3).
 * Trabaja con 6 dígitos hex SIN «#» (como viajan en el fragmento). No es
 * estilo de la interfaz: son datos que se le pasan a la vista previa.
 */
const HEX = /^#?([0-9a-fA-F]{6})$/;

export function normalizarHex(valor: string): string | null {
    const coincidencia = HEX.exec(valor.trim());

    return coincidencia ? coincidencia[1].toLowerCase() : null;
}

function canal(valor: number): number {
    const c = valor / 255;

    return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4;
}

function luminancia(hex: string): number {
    const r = parseInt(hex.slice(0, 2), 16);
    const g = parseInt(hex.slice(2, 4), 16);
    const b = parseInt(hex.slice(4, 6), 16);

    return 0.2126 * canal(r) + 0.7152 * canal(g) + 0.0722 * canal(b);
}

export function contraste(a: string, b: string): number {
    const la = luminancia(a);
    const lb = luminancia(b);

    return (Math.max(la, lb) + 0.05) / (Math.min(la, lb) + 0.05);
}

export function textoQueCumple(fondo: string): string {
    return contraste(fondo, '000000') >= contraste(fondo, 'ffffff') ? '000000' : 'ffffff';
}
```

`resources/js/sitio-interactivo/lib/fragmento.ts`:

```ts
import { textoQueCumple } from '@/sitio-interactivo/lib/contraste';

/**
 * La marca viaja en el FRAGMENTO de la URL del iframe: el navegador no lo manda
 * al servidor (ni logs, ni caché, ni datos en el backend, spec §9.3 y §14).
 * Estilo, nivel, vista y ancho sí van en la query de la página, para poder
 * compartir el enlace. La marca, nunca.
 */
export type Marca = { acento: string; papel: string; nombre: string };

export const MAX_NOMBRE = 40;

export function recortarNombre(nombre: string): string {
    const limpio = nombre.replace(/[\u0000-\u001f\u007f]/g, '');
    const grafemas = Array.from(new Intl.Segmenter('es', { granularity: 'grapheme' }).segment(limpio), (s) => s.segment);

    return grafemas.slice(0, MAX_NOMBRE).join('');
}

export function fragmentoDeMarca(marca: Marca): string {
    const parametros = new URLSearchParams({
        accent: marca.acento,
        paper: marca.papel,
        tinta: textoQueCumple(marca.papel),
        nombre: recortarNombre(marca.nombre).trim(),
    });

    return `#${parametros.toString()}`;
}

export function urlConMarca(base: string, marca: Marca): string {
    return `${base.split('#')[0]}${fragmentoDeMarca(marca)}`;
}

export function consultaDeEstado(estado: { estilo: string; nivel: string; vista: string; ancho: string }): string {
    return `?${new URLSearchParams(estado).toString()}`;
}
```

`resources/js/sitio-interactivo/lib/textos.ts`:

```ts
/** Textos del personalizador en los dos idiomas del sitio (mismas claves). */
export type Textos = {
    titulo: (nombre: string) => string;
    estilo: string;
    nivel: string;
    vista: string;
    sitioWeb: string;
    ancho: string;
    anchos: Record<'escritorio' | 'tableta' | 'movil', string>;
    marca: string;
    nombreNegocio: string;
    nombreAyuda: (max: number) => string;
    acento: string;
    papel: string;
    hexInvalido: string;
    contrasteAcento: (razon: string, texto: string) => string;
    contrastePapel: (razon: string, texto: string) => string;
    negro: string;
    blanco: string;
    vistaPrevia: (vista: string) => string;
    cargando: string;
    cargada: (vista: string) => string;
    incluye: string;
    paginas: string;
    modulos: string;
    sistemas: string;
    pos: string;
    si: string;
    no: string;
    requisitos: string;
    pedir: string;
    pedidosCerrados: string;
    descargar: string;
    volver: string;
    precios: string;
    demoEnEspanol: string;
};

const es: Textos = {
    titulo: (nombre) => `Personalizar: ${nombre}`,
    estilo: 'Estilo',
    nivel: 'Nivel',
    vista: 'Vista',
    sitioWeb: 'Sitio web',
    ancho: 'Ancho de pantalla',
    anchos: { escritorio: 'Escritorio', tableta: 'Tableta', movil: 'Móvil' },
    marca: 'Tu marca',
    nombreNegocio: 'Nombre del negocio',
    nombreAyuda: (max) => `Hasta ${max} caracteres. Se queda en tu navegador: no se envía.`,
    acento: 'Color principal',
    papel: 'Color de fondo',
    hexInvalido: 'Escribe un color como #773922.',
    contrasteAcento: (razon, texto) => `Texto sobre el color principal: ${texto} (contraste ${razon}:1).`,
    contrastePapel: (razon, texto) => `Texto sobre el fondo: ${texto} (contraste ${razon}:1).`,
    negro: 'negro',
    blanco: 'blanco',
    vistaPrevia: (vista) => `Vista previa: ${vista}`,
    cargando: 'Cargando la vista previa…',
    cargada: (vista) => `Vista cargada: ${vista}`,
    incluye: 'Qué incluye',
    paginas: 'Páginas',
    modulos: 'Módulos',
    sistemas: 'Sistemas del nivel',
    pos: 'Punto de venta',
    si: 'Sí',
    no: 'No',
    requisitos: 'Requisitos',
    pedir: 'Pedir esta plantilla',
    pedidosCerrados: 'Los pedidos se abren cuando terminemos la revisión legal.',
    descargar: 'Descargar pack',
    volver: 'Volver a la ficha',
    precios: 'Ver precios',
    demoEnEspanol: 'La demostración está en español.',
};

const en: Textos = {
    titulo: (nombre) => `Customize: ${nombre}`,
    estilo: 'Style',
    nivel: 'Level',
    vista: 'View',
    sitioWeb: 'Website',
    ancho: 'Screen width',
    anchos: { escritorio: 'Desktop', tableta: 'Tablet', movil: 'Mobile' },
    marca: 'Your brand',
    nombreNegocio: 'Business name',
    nombreAyuda: (max) => `Up to ${max} characters. It stays in your browser: nothing is sent.`,
    acento: 'Main colour',
    papel: 'Background colour',
    hexInvalido: 'Type a colour like #773922.',
    contrasteAcento: (razon, texto) => `Text on the main colour: ${texto} (contrast ${razon}:1).`,
    contrastePapel: (razon, texto) => `Text on the background: ${texto} (contrast ${razon}:1).`,
    negro: 'black',
    blanco: 'white',
    vistaPrevia: (vista) => `Preview: ${vista}`,
    cargando: 'Loading the preview…',
    cargada: (vista) => `Preview loaded: ${vista}`,
    incluye: 'What is included',
    paginas: 'Pages',
    modulos: 'Modules',
    sistemas: 'Systems in this level',
    pos: 'Point of sale',
    si: 'Yes',
    no: 'No',
    requisitos: 'Requirements',
    pedir: 'Order this template',
    pedidosCerrados: 'Orders open once the legal review is complete.',
    descargar: 'Download pack',
    volver: 'Back to the template',
    precios: 'See pricing',
    demoEnEspanol: 'The demo is in Spanish.',
};

export function textos(idioma: string): Textos {
    return idioma === 'en' ? en : es;
}
```

En `vitest.config.ts`, `include` pasa a:

```ts
        include: ['resources/js/consola/**/*.test.{ts,tsx}', 'resources/js/sitio/**/*.test.js', 'resources/js/plantillas/**/*.test.js', 'resources/js/sitio-interactivo/**/*.test.{ts,tsx}'],
```

- [ ] **Step 4: Correr y ver verde**

Run: el comando del Step 2 y `env -C /home/cesar/Dev/hefesto-portal npm run types:check`. Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git -C /home/cesar/Dev/hefesto-portal add resources/js/sitio-interactivo/lib
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: lógica pura del personalizador (contraste WCAG, marca por fragmento que nunca va al servidor y textos es/en) con sus pruebas" -- resources/js/sitio-interactivo/lib/contraste.ts resources/js/sitio-interactivo/lib/contraste.test.ts resources/js/sitio-interactivo/lib/fragmento.ts resources/js/sitio-interactivo/lib/fragmento.test.ts resources/js/sitio-interactivo/lib/textos.ts vitest.config.ts
```

---

### Task 32: Pantalla `Sitio/Personalizador`

**Nivel:** estándar · **Reglas:** skill `inertia-react-design` (sin `dangerouslySetInnerHTML`, sin hex en TSX, foco, `Esc`, reduced motion), `.ai/rules/sitio-publico.md` (tokens `--hs-*` vía utilidades semánticas), WCAG 2.2 AA, spec §9.3 «Pantalla exacta» y §11 (iframe creado una vez, cero CLS)

**Files:**
- Modify: `resources/js/sitio-interactivo/pages/Sitio/Personalizador.tsx` (reemplazo completo)
- Create: `resources/js/sitio-interactivo/components/GrupoDeOpciones.tsx`
- Create: `resources/js/sitio-interactivo/components/VistaPrevia.tsx`
- Create: `resources/js/sitio-interactivo/components/CampoDeColor.tsx`
- Test: `resources/js/sitio-interactivo/pages/Sitio/Personalizador.test.tsx`

**Interfaces:**
- Consumes: `App.Data.Sitio.PersonalizadorData` (Tarea 30), `lib/contraste`, `lib/fragmento`, `lib/textos` (Tarea 31), `router.replace` de `@inertiajs/react`.
- Produces: `GrupoDeOpciones({ nombre, leyenda, opciones: { valor: string; etiqueta: string; descripcion?: string }[], valor, alCambiar })`; `VistaPrevia({ src: string | null, titulo: string, ancho: 'escritorio' | 'tableta' | 'movil', textoCargando: string, anuncio: string })`; `CampoDeColor({ id, etiqueta, valor, alCambiar, textoInvalido, ayuda? })`.

- [ ] **Step 1: Escribir el test que falla**

`resources/js/sitio-interactivo/pages/Sitio/Personalizador.test.tsx`:

```tsx
import { act, fireEvent, render, screen } from '@testing-library/react';
import { readFileSync } from 'node:fs';
import { resolve } from 'node:path';
import Personalizador from '@/sitio-interactivo/pages/Sitio/Personalizador';

const replace = vi.fn();

vi.mock('@inertiajs/react', () => ({
  Head: () => null,
  router: { replace: (...argumentos: unknown[]) => replace(...argumentos) },
}));

const datos: App.Data.Sitio.PersonalizadorData = {
  idioma: 'es',
  plantilla: { slug: 'cafeteria', nombre: 'Cafetería', resumen: 'Para tu café', paginas: ['Inicio'], modulos: ['website'], requisitos: [], acentoPorDefecto: '773922', papelPorDefecto: 'f3ebde', marcaPorDefecto: 'Café de la esquina' },
  estilos: [
    { codigo: 'editorial', nombre: 'Firma del rubro', descripcion: null },
    { codigo: 'boutique', nombre: 'Editorial expresivo', descripcion: null },
  ],
  niveles: [
    { codigo: 'basico', nombre: 'Básico', sistemas: ['wordpress'], incluyePos: false, esMinimo: true },
    { codigo: 'premium', nombre: 'Premium', sistemas: ['wordpress', 'odoo', 'invoiceninja'], incluyePos: true, esMinimo: false },
  ],
  vistas: [
    { codigo: 'editorial', nombre: 'Editorial', sistemaRequerido: null, url: '/plantillas/cafeteria/vista/editorial' },
    { codigo: 'boutique', nombre: 'Boutique', sistemaRequerido: null, url: '/plantillas/cafeteria/vista/boutique' },
    { codigo: 'gestion', nombre: 'Gestión', sistemaRequerido: 'odoo', url: '/plantillas/cafeteria/vista/gestion' },
  ],
  enlaces: { ficha: '/plantillas/cafeteria', precios: '/precios', pedir: null, descargar: null },
  estiloInicial: 'editorial',
  nivelInicial: 'basico',
  vistaInicial: 'sitio',
  anchoInicial: 'escritorio',
};

function marco(): HTMLIFrameElement {
  return screen.getByTitle(/Vista previa/) as HTMLIFrameElement;
}

beforeEach(() => {
  replace.mockClear();
  vi.useFakeTimers();
});

afterEach(() => vi.useRealTimers());

it('arma los grupos de opciones con nombre accesible', () => {
  render(<Personalizador personalizador={datos} />);

  // Sin @testing-library/jest-dom en el repo: getBy* ya falla si no encuentra.
  expect(screen.getByRole('radiogroup', { name: 'Estilo' })).toBeTruthy();
  expect(screen.getByRole('radiogroup', { name: 'Nivel' })).toBeTruthy();
  expect(screen.getByRole('radiogroup', { name: 'Ancho de pantalla' })).toBeTruthy();
  expect((screen.getByRole('radio', { name: 'Firma del rubro' }) as HTMLInputElement).checked).toBe(true);
});

it('el iframe va en sandbox allow-scripts y cambia de vista al cambiar el estilo', () => {
  render(<Personalizador personalizador={datos} />);

  expect(marco().getAttribute('sandbox')).toBe('allow-scripts');
  expect(marco().getAttribute('src')).toContain('/vista/editorial#accent=773922');

  fireEvent.click(screen.getByRole('radio', { name: 'Editorial expresivo' }));
  act(() => { vi.advanceTimersByTime(60); });

  expect(marco().getAttribute('src')).toContain('/vista/boutique#');
  expect(replace).toHaveBeenLastCalledWith(expect.objectContaining({ url: expect.stringContaining('estilo=boutique'), preserveState: true }));
});

it('la vista de gestión aparece solo si el nivel incluye Odoo', () => {
  render(<Personalizador personalizador={datos} />);
  expect(screen.queryByRole('radio', { name: 'Gestión' })).toBeNull();

  fireEvent.click(screen.getByRole('radio', { name: 'Premium' }));
  expect(screen.getByRole('radio', { name: 'Gestión' })).toBeTruthy();
});

it('cambiar el color solo cambia el fragmento y dice en texto qué color de texto cumple', () => {
  render(<Personalizador personalizador={datos} />);
  const ruta = marco().getAttribute('src')?.split('#')[0];

  fireEvent.change(screen.getByLabelText('Color principal (hex)'), { target: { value: '#777777' } });
  act(() => { vi.advanceTimersByTime(60); });

  // Entre negro y blanco siempre hay uno ≥ 4,58:1 (el peor caso del gris medio):
  // por eso se propone el que cumple en vez de solo avisar.
  expect(marco().getAttribute('src')?.split('#')[0]).toBe(ruta);
  expect(marco().getAttribute('src')).toContain('accent=777777');
  expect(screen.getByText('Texto sobre el color principal: negro (contraste 4,7:1).')).toBeTruthy();
});

it('un hex inválido se dice en texto, asociado al campo, y no llega al iframe', () => {
  render(<Personalizador personalizador={datos} />);
  const campo = screen.getByLabelText('Color principal (hex)');

  fireEvent.change(campo, { target: { value: 'rojo' } });
  act(() => { vi.advanceTimersByTime(60); });

  expect(screen.getByText('Escribe un color como #773922.')).toBeTruthy();
  expect(campo.getAttribute('aria-invalid')).toBe('true');
  expect(marco().getAttribute('src')).toContain('accent=773922');
});

it('el nombre se recorta a 40 y viaja como fragmento (Review Focus 3)', () => {
  render(<Personalizador personalizador={datos} />);

  fireEvent.change(screen.getByLabelText('Nombre del negocio'), { target: { value: 'x'.repeat(60) } });
  act(() => { vi.advanceTimersByTime(60); });

  expect(new URLSearchParams(marco().getAttribute('src')?.split('#')[1]).get('nombre')).toBe('x'.repeat(40));
});

it('anuncia la carga de la vista en una región educada', () => {
  render(<Personalizador personalizador={datos} />);

  fireEvent.load(marco());

  expect(screen.getByRole('status').textContent).toBe('Vista cargada: Editorial');
});

it('con los pedidos cerrados lo dice en texto y no enlaza a un 503', () => {
  render(<Personalizador personalizador={datos} />);

  expect(screen.getByText('Los pedidos se abren cuando terminemos la revisión legal.')).toBeTruthy();
  expect(screen.queryByRole('link', { name: 'Pedir esta plantilla' })).toBeNull();
});

it('ningún componente usa dangerouslySetInnerHTML ni colores hex en estilos', () => {
  for (const archivo of ['pages/Sitio/Personalizador.tsx', 'components/GrupoDeOpciones.tsx', 'components/VistaPrevia.tsx', 'components/CampoDeColor.tsx']) {
    const codigo = readFileSync(resolve(__dirname, '../..', archivo), 'utf8');
    expect(codigo).not.toContain('dangerouslySetInnerHTML');
    expect(/className="[^"]*#[0-9a-fA-F]{3,6}/.test(codigo)).toBe(false);
  }
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (implementador): `env -C /home/cesar/Dev/hefesto-portal npx vitest run resources/js/sitio-interactivo/pages/Sitio/Personalizador.test.tsx`
Expected: FAIL — no hay radiogroups ni iframe en la página mínima.

- [ ] **Step 3: Implementación mínima**

`resources/js/sitio-interactivo/components/GrupoDeOpciones.tsx`:

```tsx
/**
 * Grupo de opciones con radios NATIVOS: el navegador da las flechas, el foco y
 * el anuncio sin código propio. Área táctil ≥ 44 px; la opción elegida se
 * marca con borde y peso, no solo con color.
 */
type Opcion = { valor: string; etiqueta: string; descripcion?: string };

type Props = {
    nombre: string;
    leyenda: string;
    opciones: Opcion[];
    valor: string;
    alCambiar: (valor: string) => void;
};

export function GrupoDeOpciones({ nombre, leyenda, opciones, valor, alCambiar }: Props) {
    const idLeyenda = `leyenda-${nombre}`;

    return (
        <fieldset role="radiogroup" aria-labelledby={idLeyenda} className="flex flex-col gap-2">
            <legend id={idLeyenda} className="mb-1 font-semibold">{leyenda}</legend>
            {opciones.map((opcion) => {
                // La descripción va FUERA de la etiqueta (aria-describedby): el
                // nombre accesible del radio es solo la etiqueta.
                const idDescripcion = opcion.descripcion ? `${nombre}-${opcion.valor}-descripcion` : undefined;

                return (
                    <div
                        key={opcion.valor}
                        className={`rounded-md border px-3 py-2 focus-within:outline focus-within:outline-2 focus-within:outline-offset-2 ${
                            opcion.valor === valor ? 'border-tinta font-semibold' : 'border-borde'
                        }`}
                    >
                        <label className="flex min-h-11 cursor-pointer items-center gap-3">
                            <input
                                type="radio"
                                name={nombre}
                                value={opcion.valor}
                                checked={opcion.valor === valor}
                                aria-describedby={idDescripcion}
                                onChange={() => alCambiar(opcion.valor)}
                                className="size-5"
                            />
                            <span>{opcion.etiqueta}</span>
                        </label>
                        {opcion.descripcion ? (
                            <p id={idDescripcion} className="ps-8 text-sm font-normal text-atenuado">{opcion.descripcion}</p>
                        ) : null}
                    </div>
                );
            })}
        </fieldset>
    );
}
```

`resources/js/sitio-interactivo/components/CampoDeColor.tsx`:

```tsx
import { useId, useState } from 'react';
import { normalizarHex } from '@/sitio-interactivo/lib/contraste';

/**
 * Color con selector nativo + campo hex con etiqueta. Un valor inválido se dice
 * en texto (aria-describedby + aria-invalid) y no se propaga.
 */
type Props = {
    etiqueta: string;
    valor: string;
    alCambiar: (hex: string) => void;
    textoInvalido: string;
    ayuda?: string;
};

export function CampoDeColor({ etiqueta, valor, alCambiar, textoInvalido, ayuda }: Props) {
    const id = useId();
    const [texto, setTexto] = useState(`#${valor}`);
    const invalido = normalizarHex(texto) === null;

    function escribir(nuevo: string) {
        setTexto(nuevo);
        const hex = normalizarHex(nuevo);
        if (hex !== null) alCambiar(hex);
    }

    return (
        <div className="flex flex-col gap-1">
            <span className="font-semibold">{etiqueta}</span>
            <div className="flex items-center gap-3">
                <input
                    type="color"
                    aria-label={etiqueta}
                    value={`#${valor}`}
                    onChange={(evento) => escribir(evento.target.value)}
                    className="size-11 cursor-pointer rounded-md border border-borde"
                />
                <label htmlFor={`${id}-hex`} className="sr-only">{`${etiqueta} (hex)`}</label>
                <input
                    id={`${id}-hex`}
                    type="text"
                    inputMode="text"
                    autoComplete="off"
                    spellCheck={false}
                    value={texto}
                    aria-invalid={invalido}
                    aria-describedby={`${id}-ayuda`}
                    onChange={(evento) => escribir(evento.target.value)}
                    className="min-h-11 w-32 rounded-md border border-borde bg-lienzo px-3 font-mono"
                />
            </div>
            <p id={`${id}-ayuda`} className="text-sm text-atenuado">
                {invalido ? textoInvalido : ayuda}
            </p>
        </div>
    );
}
```

`resources/js/sitio-interactivo/components/VistaPrevia.tsx`:

```tsx
import { useState } from 'react';

/**
 * La vista previa en un iframe en sandbox de ORIGEN OPACO (allow-scripts y nada
 * más), dentro de un contenedor de proporción fija con skeleton a la altura
 * final: cero salto de diseño. El iframe se crea una vez: cambiar color o nombre
 * solo cambia el fragmento (hashchange adentro), cambiar estilo recarga solo
 * el documento del iframe.
 */
type Ancho = 'escritorio' | 'tableta' | 'movil';

const MARCO: Record<Ancho, string> = {
    escritorio: 'aspect-[16/10] w-full',
    tableta: 'aspect-[3/4] w-full max-w-[768px]',
    movil: 'aspect-[9/19] w-full max-w-[390px]',
};

type Props = { src: string | null; titulo: string; ancho: Ancho; textoCargando: string; anuncio: string };

export function VistaPrevia({ src, titulo, ancho, textoCargando, anuncio }: Props) {
    const [cargada, setCargada] = useState(false);
    const [mensaje, setMensaje] = useState('');
    const [ultimaRuta, setUltimaRuta] = useState(src?.split('#')[0] ?? '');
    const ruta = src?.split('#')[0] ?? '';

    if (ruta !== ultimaRuta) {
        setUltimaRuta(ruta);
        setCargada(false);
    }

    return (
        <div className="flex flex-col items-center gap-2">
            <div className={`relative overflow-hidden rounded-lg border border-borde bg-superficie ${MARCO[ancho]}`}>
                {!cargada ? (
                    <div className="absolute inset-0 flex items-center justify-center motion-safe:animate-pulse" aria-hidden="true">
                        <span className="text-atenuado">{textoCargando}</span>
                    </div>
                ) : null}
                {src ? (
                    <iframe
                        src={src}
                        title={titulo}
                        sandbox="allow-scripts"
                        referrerPolicy="no-referrer"
                        loading="eager"
                        className="absolute inset-0 size-full"
                        onLoad={() => {
                            setCargada(true);
                            setMensaje(anuncio);
                        }}
                    />
                ) : null}
            </div>
            <p role="status" aria-live="polite" className="sr-only">{mensaje}</p>
        </div>
    );
}
```

`resources/js/sitio-interactivo/pages/Sitio/Personalizador.tsx`:

```tsx
import { Head, router } from '@inertiajs/react';
import { useEffect, useMemo, useState } from 'react';
import { CampoDeColor } from '@/sitio-interactivo/components/CampoDeColor';
import { GrupoDeOpciones } from '@/sitio-interactivo/components/GrupoDeOpciones';
import { VistaPrevia } from '@/sitio-interactivo/components/VistaPrevia';
import { contraste, textoQueCumple } from '@/sitio-interactivo/lib/contraste';
import { consultaDeEstado, MAX_NOMBRE, recortarNombre, urlConMarca, type Marca } from '@/sitio-interactivo/lib/fragmento';
import { textos } from '@/sitio-interactivo/lib/textos';

type Props = { personalizador: App.Data.Sitio.PersonalizadorData };
type Ancho = 'escritorio' | 'tableta' | 'movil';

const ANCHOS: Ancho[] = ['escritorio', 'tableta', 'movil'];

function esAncho(valor: string): valor is Ancho {
    return (ANCHOS as string[]).includes(valor);
}

/**
 * Personalizador público (spec §9.3): estilo × nivel × vista × ancho × marca,
 * con la vista previa en sandbox. La marca va en el fragmento del iframe (no
 * llega al servidor); estilo, nivel, vista y ancho se reflejan en la query con
 * router.replace (visita del lado del cliente, sin pedir nada al servidor).
 */
export default function Personalizador({ personalizador }: Props) {
    const t = textos(personalizador.idioma);
    const { plantilla, estilos, niveles, vistas, enlaces } = personalizador;

    const [estilo, setEstilo] = useState(personalizador.estiloInicial);
    const [nivel, setNivel] = useState(personalizador.nivelInicial);
    const [vista, setVista] = useState(personalizador.vistaInicial);
    const [ancho, setAncho] = useState<Ancho>(esAncho(personalizador.anchoInicial) ? personalizador.anchoInicial : 'escritorio');
    const [marca, setMarca] = useState<Marca>({ acento: plantilla.acentoPorDefecto, papel: plantilla.papelPorDefecto, nombre: plantilla.marcaPorDefecto });
    const [marcaAplicada, setMarcaAplicada] = useState<Marca>(marca);

    const nivelActual = niveles.find((n) => n.codigo === nivel) ?? niveles[0];
    const vistasDeSistema = useMemo(
        () => vistas.filter((v) => v.sistemaRequerido !== null && (nivelActual?.sistemas ?? []).includes(v.sistemaRequerido)),
        [vistas, nivelActual],
    );
    const vistaVigente = vista === 'sitio' || vistasDeSistema.some((v) => v.codigo === vista) ? vista : 'sitio';

    useEffect(() => {
        const id = window.setTimeout(() => setMarcaAplicada(marca), 50);
        return () => window.clearTimeout(id);
    }, [marca]);

    useEffect(() => {
        router.replace({
            url: window.location.pathname + consultaDeEstado({ estilo, nivel, vista: vistaVigente, ancho }),
            preserveState: true,
            preserveScroll: true,
        });
    }, [estilo, nivel, vistaVigente, ancho]);

    const destino = vistaVigente === 'sitio' ? vistas.find((v) => v.codigo === estilo) : vistas.find((v) => v.codigo === vistaVigente);
    const src = destino ? urlConMarca(destino.url, marcaAplicada) : null;

    const textoSobreAcento = textoQueCumple(marca.acento);
    const razonAcento = contraste(marca.acento, textoSobreAcento);
    const textoSobrePapel = textoQueCumple(marca.papel);
    const razonPapel = contraste(marca.papel, textoSobrePapel);
    const formato = (razon: number) => razon.toLocaleString(personalizador.idioma === 'en' ? 'en' : 'es-CL', { maximumFractionDigits: 1 });
    const nombreDelTexto = (hex: string) => (hex === '000000' ? t.negro : t.blanco);

    return (
        <main id="contenido" className="wrap flex flex-col gap-8 py-8">
            <Head title={t.titulo(plantilla.nombre)} />
            <header className="flex flex-col gap-2">
                <a href={enlaces.ficha} className="underline">{t.volver}</a>
                <h1>{t.titulo(plantilla.nombre)}</h1>
                {plantilla.resumen ? <p className="text-atenuado">{plantilla.resumen}</p> : null}
                {personalizador.idioma !== 'es' ? <p className="text-sm text-atenuado">{t.demoEnEspanol}</p> : null}
            </header>

            <div className="grid grid-cols-1 gap-8 lg:grid-cols-[22rem_1fr]">
                <section aria-label={t.marca} className="flex flex-col gap-6">
                    <GrupoDeOpciones nombre="estilo" leyenda={t.estilo} opciones={estilos.map((e) => ({ valor: e.codigo, etiqueta: e.nombre, descripcion: e.descripcion ?? undefined }))} valor={estilo} alCambiar={setEstilo} />
                    <GrupoDeOpciones
                        nombre="nivel"
                        leyenda={t.nivel}
                        opciones={niveles.map((n) => ({ valor: n.codigo, etiqueta: n.nombre, descripcion: `${t.sistemas}: ${n.sistemas.join(', ')} · ${t.pos}: ${n.incluyePos ? t.si : t.no}` }))}
                        valor={nivel}
                        alCambiar={setNivel}
                    />
                    <GrupoDeOpciones
                        nombre="vista"
                        leyenda={t.vista}
                        opciones={[{ valor: 'sitio', etiqueta: t.sitioWeb }, ...vistasDeSistema.map((v) => ({ valor: v.codigo, etiqueta: v.nombre }))]}
                        valor={vistaVigente}
                        alCambiar={setVista}
                    />
                    <GrupoDeOpciones nombre="ancho" leyenda={t.ancho} opciones={ANCHOS.map((a) => ({ valor: a, etiqueta: t.anchos[a] }))} valor={ancho} alCambiar={(a) => esAncho(a) && setAncho(a)} />

                    <fieldset className="flex flex-col gap-4">
                        <legend className="mb-1 font-semibold">{t.marca}</legend>
                        <div className="flex flex-col gap-1">
                            <label htmlFor="nombre-negocio" className="font-semibold">{t.nombreNegocio}</label>
                            <input
                                id="nombre-negocio"
                                type="text"
                                maxLength={MAX_NOMBRE * 4}
                                value={marca.nombre}
                                aria-describedby="nombre-negocio-ayuda"
                                onChange={(evento) => setMarca({ ...marca, nombre: recortarNombre(evento.target.value) })}
                                className="min-h-11 rounded-md border border-borde bg-lienzo px-3"
                            />
                            <p id="nombre-negocio-ayuda" className="text-sm text-atenuado">{t.nombreAyuda(MAX_NOMBRE)}</p>
                        </div>
                        <CampoDeColor
                            etiqueta={t.acento}
                            valor={marca.acento}
                            alCambiar={(acento) => setMarca({ ...marca, acento })}
                            textoInvalido={t.hexInvalido}
                            ayuda={t.contrasteAcento(formato(razonAcento), nombreDelTexto(textoSobreAcento))}
                        />
                        <CampoDeColor
                            etiqueta={t.papel}
                            valor={marca.papel}
                            alCambiar={(papel) => setMarca({ ...marca, papel })}
                            textoInvalido={t.hexInvalido}
                            ayuda={t.contrastePapel(formato(razonPapel), nombreDelTexto(textoSobrePapel))}
                        />
                    </fieldset>
                </section>

                <section aria-label={t.vistaPrevia(destino?.nombre ?? '')} className="flex flex-col gap-6">
                    <VistaPrevia src={src} titulo={t.vistaPrevia(destino?.nombre ?? '')} ancho={ancho} textoCargando={t.cargando} anuncio={t.cargada(destino?.nombre ?? '')} />

                    <div className="flex flex-wrap items-center gap-4">
                        {enlaces.pedir ? (
                            <a className="btn btn-primary" href={enlaces.pedir} hrefLang="es">{t.pedir}</a>
                        ) : (
                            <p role="note">{t.pedidosCerrados}</p>
                        )}
                        {enlaces.descargar ? <a className="btn" href={enlaces.descargar}>{t.descargar}</a> : null}
                        <a className="underline" href={enlaces.precios}>{t.precios}</a>
                    </div>

                    <section aria-labelledby="incluye" className="grid grid-cols-1 gap-6 md:grid-cols-2">
                        <div>
                            <h2 id="incluye">{t.incluye}</h2>
                            <h3 className="mt-3 font-semibold">{t.paginas}</h3>
                            <ul className="list-disc ps-5">{plantilla.paginas.map((p) => <li key={p}>{p}</li>)}</ul>
                        </div>
                        <div>
                            <h3 className="mt-3 font-semibold">{t.modulos}</h3>
                            <ul className="list-disc ps-5">{plantilla.modulos.map((m) => <li key={m}>{m}</li>)}</ul>
                            <h3 className="mt-3 font-semibold">{t.sistemas}</h3>
                            <p>{(nivelActual?.sistemas ?? []).join(', ')} · {t.pos}: {nivelActual?.incluyePos ? t.si : t.no}</p>
                            {plantilla.requisitos.length > 0 ? (
                                <>
                                    <h3 className="mt-3 font-semibold">{t.requisitos}</h3>
                                    <ul className="list-disc ps-5">{plantilla.requisitos.map((r) => <li key={r}>{r}</li>)}</ul>
                                </>
                            ) : null}
                        </div>
                    </section>
                </section>
            </div>
        </main>
    );
}
```

- [ ] **Step 4: Correr y ver verde**

Run: el comando del Step 2, `env -C /home/cesar/Dev/hefesto-portal npm run types:check` y `env -C /home/cesar/Dev/hefesto-portal npm run build`. Expected: PASS y build sin errores.

- [ ] **Step 5: Verificar en el navegador (orquestador, chrome-devtools)**

Con el seeder de la Tarea 25 y la feature encendida: abrir `/plantillas/cafeteria/personalizar`, recorrer con teclado (Tab y flechas en cada grupo), cambiar color y nombre (el iframe no recarga), cambiar estilo (recarga solo el iframe), capturas escritorio/móvil × claro/oscuro en `docs/capturas/plantillas/personalizador-*.png`, consola sin errores ni violaciones de CSP. Mirar las capturas antes de seguir.

- [ ] **Step 6: Commit**

```bash
git -C /home/cesar/Dev/hefesto-portal add resources/js/sitio-interactivo/components resources/js/sitio-interactivo/pages/Sitio/Personalizador.test.tsx docs/capturas/plantillas
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: pantalla del personalizador con radios nativos, marca con contraste dicho en texto y vista previa en sandbox sin salto de diseño, para probar el rubro antes de pedirlo" -- resources/js/sitio-interactivo/pages/Sitio/Personalizador.tsx resources/js/sitio-interactivo/pages/Sitio/Personalizador.test.tsx resources/js/sitio-interactivo/components/GrupoDeOpciones.tsx resources/js/sitio-interactivo/components/VistaPrevia.tsx resources/js/sitio-interactivo/components/CampoDeColor.tsx docs/capturas/plantillas
```

---

### Task 33: E2E del personalizador (axe, teclado, CSP, INP, capturas)

**Nivel:** estándar · **Reglas:** `.ai/rules/tests.md`, `e2e/tests/consola-accesibilidad.spec.ts` y `interaccion.spec.ts` como modelo, spec §11, §12 y §15 «E2E»

**Files:**
- Create: `e2e/tests/plantillas-personalizador.spec.ts`
- Modify: `e2e/playwright.config.ts` (`sitio` y `webkit-sitio`: `testMatch: /(sitio|plantillas|plantillas-personalizador)\.spec\.ts$/`; `chromium` lo ignora)

**Interfaces:**
- Consumes: rutas y pantalla de las Tareas 30–32, seeder de la Tarea 25.
- Produces: evidencia de WCAG 2.2 AA (claro/oscuro), recorrido por teclado, cero violaciones de CSP en la página y la vista, INP < 200 ms al cambiar opciones, `noindex`.

- [ ] **Step 1: Escribir el E2E**

`e2e/tests/plantillas-personalizador.spec.ts`:

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test, type Page } from '@playwright/test';
import fs from 'node:fs';
import path from 'node:path';

const NORMAS = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];
const RUTA = '/plantillas/cafeteria/personalizar';
const CAPTURAS = path.resolve(__dirname, '../../docs/capturas/plantillas');

async function abrir(page: Page, modo: 'light' | 'dark' = 'light') {
  await page.emulateMedia({ colorScheme: modo });
  const respuesta = await page.goto(RUTA);
  expect(respuesta?.status()).toBe(200);
  await page.getByRole('status').filter({ hasText: /Vista cargada/ }).waitFor({ state: 'attached' });
}

test.describe('personalizador con CSP de prueba relajada (axe)', () => {
  test.use({ bypassCSP: true });

  for (const modo of ['light', 'dark'] as const) {
    test(`axe personalizador en modo ${modo === 'light' ? 'claro' : 'oscuro'}`, async ({ page }) => {
      await abrir(page, modo);
      const resultado = await new AxeBuilder({ page }).withTags(NORMAS).exclude('iframe').analyze();
      const graves = resultado.violations.filter((v) => v.impact === 'serious' || v.impact === 'critical');
      expect(graves, graves.map((v) => `${v.id}: ${v.help}`).join('\n')).toEqual([]);
    });
  }
});

test('teclado: se recorre todo y las flechas cambian el estilo', async ({ page }) => {
  await abrir(page);
  await page.getByRole('radio', { name: /Firma del rubro|Editorial/ }).first().focus();
  await page.keyboard.press('ArrowDown');

  await expect(page.locator('iframe[title^="Vista previa"]')).toHaveAttribute('src', /\/vista\/boutique#/);
  await expect(page).toHaveURL(/estilo=boutique/);

  for (let i = 0; i < 40; i++) {
    await page.keyboard.press('Tab');
    const visible = await page.evaluate(() => {
      const activo = document.activeElement as HTMLElement | null;
      if (!activo || activo === document.body) return true;
      const estilo = getComputedStyle(activo);
      return estilo.outlineStyle !== 'none' || activo.closest('label') !== null;
    });
    expect(visible, 'un elemento con foco no se ve').toBe(true);
  }
});

test('cambiar color o nombre no recarga el iframe ni pide nada al servidor', async ({ page }) => {
  await abrir(page);
  const peticiones: string[] = [];
  page.on('request', (r) => peticiones.push(r.url()));

  await page.getByLabel('Color principal (hex)').fill('#0a7d52');
  await page.getByLabel('Nombre del negocio').fill('Mi negocio');
  await page.waitForTimeout(300);

  expect(peticiones.filter((u) => !u.includes('/build/'))).toEqual([]);
  const marco = page.frameLocator('iframe[title^="Vista previa"]');
  await expect(marco.locator('.wordmark').first()).toHaveText('Mi negocio');
});

test('sin violaciones de CSP, noindex y canonical a la ficha', async ({ page }) => {
  await page.addInitScript(() => {
    (window as unknown as { __v: string[] }).__v = [];
    document.addEventListener('securitypolicyviolation', (e) => (window as unknown as { __v: string[] }).__v.push(`${e.violatedDirective} ${e.blockedURI}`));
  });
  await abrir(page, 'dark');

  expect(await page.evaluate(() => (window as unknown as { __v: string[] }).__v)).toEqual([]);
  await expect(page.locator('meta[name="robots"]')).toHaveAttribute('content', 'noindex,follow');
  await expect(page.locator('link[rel="canonical"]')).toHaveAttribute('href', /\/plantillas\/cafeteria$/);
});

test('INP: cambiar de opción responde en menos de 200 ms', async ({ page }) => {
  await abrir(page);
  await page.evaluate(() => {
    (window as unknown as { __inp: number }).__inp = 0;
    new PerformanceObserver((lista) => {
      for (const e of lista.getEntries()) {
        (window as unknown as { __inp: number }).__inp = Math.max((window as unknown as { __inp: number }).__inp, e.duration);
      }
    }).observe({ type: 'event', buffered: true, durationThreshold: 16 } as PerformanceObserverInit);
  });

  for (const nombre of ['Premium', 'Básico']) {
    await page.getByRole('radio', { name: nombre }).click();
  }
  await page.getByLabel('Nombre del negocio').fill('Prueba de interacción');
  await page.waitForTimeout(500);

  expect(await page.evaluate(() => (window as unknown as { __inp: number }).__inp)).toBeLessThan(200);
});

test('capturas 4× del personalizador', async ({ page }) => {
  fs.mkdirSync(CAPTURAS, { recursive: true });
  for (const modo of ['light', 'dark'] as const) {
    for (const [dispositivo, tamano] of Object.entries({ escritorio: { width: 1440, height: 900 }, movil: { width: 390, height: 844 } })) {
      await page.setViewportSize(tamano);
      await abrir(page, modo);
      await page.screenshot({ path: path.join(CAPTURAS, `personalizador-${dispositivo}-${modo === 'light' ? 'claro' : 'oscuro'}.png`), fullPage: true });
    }
  }
});
```

- [ ] **Step 2: Correr (orquestador, fuera del sandbox)**

```bash
env -C /home/cesar/Dev/hefesto-portal npm run build
env -C /home/cesar/Dev/hefesto-portal php artisan feature plantillas encendida
env -C /home/cesar/Dev/hefesto-portal/e2e BASE_URL=http://localhost:8231 npx playwright test plantillas-personalizador --project=sitio --project=webkit-sitio
```

Expected: verde en Chromium; en WebKit corren los casos que el `grep` del proyecto toma (teclado). Mirar las 4 capturas. Al terminar: `php artisan feature plantillas por-defecto`.

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal make typecheck
git -C /home/cesar/Dev/hefesto-portal add e2e/tests/plantillas-personalizador.spec.ts docs/capturas/plantillas
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: e2e del personalizador con axe en dos modos, teclado, CSP, INP y capturas, porque es la primera pantalla React pública del portal" -- e2e/tests/plantillas-personalizador.spec.ts e2e/playwright.config.ts docs/capturas/plantillas
```

---

# F6 — Descargas (interruptor `plantillas-descargas` apagado)

### Task 34: `ConstruirPackDescargable` (zip determinista, sin GSAP, con licencias, sin Unsplash)

**Nivel:** estándar · **Reglas:** `.ai/rules/octane.md` (jobs), Ley 17.336, spec §10.1, D3, D4

**Files:**
- Create: `app/Services/Plantillas/LicenciasDeTerceros.php`
- Create: `app/Jobs/ConstruirPackDescargable.php`
- Test: `tests/Feature/Plantillas/ConstruirPackDescargableTest.php`

**Interfaces:**
- Consumes: versión `ready` con artefactos (Tarea 15), `RuntimeDeVistaPrevia::rutaAbsoluta()` (Tarea 26), `InspectorDeZip::PATRON_GSAP`, `NormalizadorDeVistaPrevia::{TOKEN_RECURSO, TOKEN_RUNTIME}`.
- Produces: `ConstruirPackDescargable(int $versionId)` (escribe `<carpeta>/descargable.zip` y llena `download_path`, `download_sha256`, `download_size`); `LicenciasDeTerceros::generar(SiteTemplateVersion $version, array $excluidas): string`. Estructura del zip: `hefesto-<slug>/{LEEME.md, LICENCIAS-DE-TERCEROS.md, pack.json, vistas/<vista>.html, recursos/*.css|*.webp|vista-previa.js, blueprints/<sistema>/*}`.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Jobs\ConstruirPackDescargable;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\RegistradorDeVersion;
use App\Support\Plantillas\RuntimeDeVistaPrevia;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Tests\Support\PackDePrueba;

uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('plantillas');
    $build = sys_get_temp_dir().'/build-'.bin2hex(random_bytes(4));
    mkdir($build.'/assets', 0700, true);
    file_put_contents($build.'/manifest.json', json_encode(['resources/js/plantillas/vista-previa.js' => ['file' => 'assets/vista-previa-prueba.js']]));
    file_put_contents($build.'/assets/vista-previa-prueba.js', '(function(){"use strict";})();');
    app()->instance(RuntimeDeVistaPrevia::class, new RuntimeDeVistaPrevia($build));

    $plantilla = SiteTemplate::factory()->create(['slug' => 'cafeteria']);
    $this->version = app(RegistradorDeVersion::class)->registrar($plantilla, PackDePrueba::zip(PackDePrueba::entradas()), SiteTemplateVersion::ORIGEN_SUBIDA, null)->version->fresh();
});

/** @return array<string, string> nombre → contenido */
function entradasDelDescargable(SiteTemplateVersion $version): array
{
    $ruta = Storage::disk('plantillas')->path((string) $version->download_path);
    $zip = new ZipArchive;
    $zip->open($ruta);
    $entradas = [];
    for ($i = 0; $i < $zip->numFiles; $i++) {
        $nombre = (string) $zip->getNameIndex($i);
        $entradas[$nombre] = (string) $zip->getFromIndex($i);
    }
    $zip->close();

    return $entradas;
}

it('arma el descargable con licencias, vistas relativas y el runtime del portal', function () {
    ConstruirPackDescargable::dispatchSync($this->version->id);
    $version = $this->version->fresh();
    $entradas = entradasDelDescargable($version);

    expect($version->download_path)->toBe($version->carpeta().'/descargable.zip')
        ->and($version->download_sha256)->toHaveLength(64)
        ->and($version->download_size)->toBeGreaterThan(0)
        ->and(array_keys($entradas))->toContain(
            'hefesto-cafeteria/LEEME.md',
            'hefesto-cafeteria/LICENCIAS-DE-TERCEROS.md',
            'hefesto-cafeteria/pack.json',
            'hefesto-cafeteria/vistas/editorial.html',
            'hefesto-cafeteria/recursos/marca.css',
            'hefesto-cafeteria/recursos/vista-previa.js',
            'hefesto-cafeteria/blueprints/woocommerce/products.csv',
        )
        ->and($entradas['hefesto-cafeteria/vistas/editorial.html'])->toContain('../recursos/marca.css')
        ->and($entradas['hefesto-cafeteria/vistas/editorial.html'])->toContain('<script src="../recursos/vista-previa.js" defer></script>')
        ->and($entradas['hefesto-cafeteria/LICENCIAS-DE-TERCEROS.md'])->toContain('MIT')
        ->and($entradas['hefesto-cafeteria/LICENCIAS-DE-TERCEROS.md'])->toContain('SIL Open Font License')
        ->and($entradas['hefesto-cafeteria/LEEME.md'])->toContain('Plantilla de ejemplo en borrador');
});

it('ninguna entrada trae firma de GSAP ni referencias a experience.js', function () {
    ConstruirPackDescargable::dispatchSync($this->version->id);

    foreach (entradasDelDescargable($this->version->fresh()) as $nombre => $contenido) {
        expect(preg_match('/GreenSock|gsap\.com|ScrollTrigger|gsap-core/i', $contenido))->toBe(0, "{$nombre} trae GSAP")
            ->and(str_contains($contenido, 'experience.js'))->toBeFalse("{$nombre} nombra experience.js")
            ->and(str_contains($contenido, '__HEFESTO_'))->toBeFalse("{$nombre} quedó con un token sin resolver");
    }
});

it('las fotos de Unsplash se reemplazan por un marcador; las IA viajan (D4)', function () {
    ConstruirPackDescargable::dispatchSync($this->version->id);
    $entradas = entradasDelDescargable($this->version->fresh());
    $disco = Storage::disk('plantillas');
    $carpeta = $this->version->carpeta();

    expect($entradas['hefesto-cafeteria/recursos/coffee.webp'])->not->toBe($disco->get("{$carpeta}/vista/recursos/coffee.webp"))
        ->and($entradas['hefesto-cafeteria/recursos/coffee-editorial.webp'])->toBe($disco->get("{$carpeta}/vista/recursos/coffee-editorial.webp"))
        ->and($entradas['hefesto-cafeteria/LICENCIAS-DE-TERCEROS.md'])->toContain('coffee.webp')
        ->and($entradas['hefesto-cafeteria/LICENCIAS-DE-TERCEROS.md'])->toContain('no se incluye');
});

it('es determinista: dos construcciones dan el mismo sha256', function () {
    ConstruirPackDescargable::dispatchSync($this->version->id);
    $primero = $this->version->fresh()->download_sha256;

    $this->travel(3)->days();
    ConstruirPackDescargable::dispatchSync($this->version->id);

    expect($this->version->fresh()->download_sha256)->toBe($primero);
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ConstruirPackDescargableTest.php`
Expected: FAIL — `Class "App\Jobs\ConstruirPackDescargable" not found`.

- [ ] **Step 3: Implementación mínima**

`app/Services/Plantillas/LicenciasDeTerceros.php`:

```php
<?php

declare(strict_types=1);

namespace App\Services\Plantillas;

use App\Models\SiteTemplateVersion;

/**
 * LICENCIAS-DE-TERCEROS.md del descargable (spec §10.1, Ley 17.336). Lo genera
 * el portal: no se copian los avisos del zip original (nombraban software que
 * el descargable ya no trae). César lo revisa con `plantillas:auditar-packs`
 * antes de encender las descargas, contrastando los textos con los encabezados
 * de licencia de `recursos/components.css` y `recursos/tailwind.css`.
 */
final class LicenciasDeTerceros
{
    /** @param list<string> $excluidas archivos de foto que NO viajan (Unsplash, D4) */
    public function generar(SiteTemplateVersion $version, array $excluidas): string
    {
        $lineas = [
            "# Licencias de terceros — {$version->template->slug} {$version->version}",
            '',
            'Este pack es una plantilla de ejemplo en borrador. Cada recurso conserva su licencia; no se transfieren derechos de terceros.',
            '',
            '## Hojas de estilo',
            '',
            '- Tailwind CSS — Licencia MIT. Copyright (c) Tailwind Labs, Inc.',
            '- daisyUI 5 — Licencia MIT. Copyright (c) 2020 Pouya Saadeghi.',
            '',
            '## Tipografías',
            '',
            '- DM Sans y Cormorant Garamond — SIL Open Font License 1.1 (https://openfontlicense.org). Las declaraciones de copyright van dentro de recursos/fonts.css.',
            '',
            '## Imágenes',
            '',
        ];

        foreach ($version->photo_credits ?? [] as $foto) {
            $lineas[] = match (true) {
                in_array($foto['archivo'], $excluidas, true) => "- {$foto['archivo']}: foto de Unsplash ({$foto['credito']}) que no se incluye; en su lugar va un marcador. Original: {$foto['url']}",
                $foto['licencia'] === 'ia' => "- {$foto['archivo']}: imagen generada con IA (concepto ficticio, no representa productos ni lugares reales).",
                default => "- {$foto['archivo']}: {$foto['credito']} ({$foto['licencia']})".($foto['url'] ? " — {$foto['url']}" : ''),
            };
        }

        return implode("\n", [
            ...$lineas,
            '',
            '## Código',
            '',
            '- recursos/vista-previa.js — Hefesto Studio, propio. No incluye librerías de animación de terceros.',
            '',
            '## Texto de la licencia MIT',
            '',
            'Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:',
            '',
            'The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.',
            '',
            'THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.',
            '',
        ]);
    }
}
```

`app/Jobs/ConstruirPackDescargable.php`:

```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\InspectorDeZip;
use App\Services\Plantillas\LicenciasDeTerceros;
use App\Services\Plantillas\NormalizadorDeVistaPrevia;
use App\Support\Plantillas\RuntimeDeVistaPrevia;
use GdImage;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Support\Facades\Storage;
use RuntimeException;
use ZipArchive;

/**
 * Arma el pack descargable desde los artefactos YA SANEADOS de la versión
 * (spec §10.1): ninguno de los 48 zips originales se publica tal cual porque
 * redistribuyen GSAP. Determinista (orden y fecha fijos) para que el sha256
 * cambie solo si cambia el contenido. Las fotos de Unsplash no viajan (D4).
 */
final class ConstruirPackDescargable implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;

    /** 2026-01-01 00:00:00 UTC: fecha de todas las entradas. */
    public const int FECHA_FIJA = 1767225600;

    public int $tries = 1;

    public int $timeout = 80;

    public function __construct(public readonly int $versionId) {}

    public function handle(RuntimeDeVistaPrevia $runtime, LicenciasDeTerceros $licencias): void
    {
        $version = SiteTemplateVersion::query()->with('template')->find($this->versionId);

        if ($version === null || $version->status !== SiteTemplateVersion::ESTADO_LISTA) {
            return;
        }

        $disco = Storage::disk(SiteTemplateVersion::DISCO);
        $carpeta = $version->carpeta();
        $excluidas = collect($version->photo_credits ?? [])->where('licencia', 'unsplash')->pluck('archivo')->all();
        $entradas = [];

        foreach ($version->views_available ?? [] as $vista) {
            $html = str_replace(NormalizadorDeVistaPrevia::TOKEN_RUNTIME, '<script src="../recursos/vista-previa.js" defer></script>', (string) $disco->get("{$carpeta}/vista/{$vista}.html"));
            $entradas["vistas/{$vista}.html"] = str_replace(NormalizadorDeVistaPrevia::TOKEN_RECURSO.'/', '../recursos/', $html);
        }

        foreach ($disco->files("{$carpeta}/vista/recursos") as $ruta) {
            $nombre = basename($ruta);

            if (in_array($nombre, $excluidas, true)) {
                $entradas["recursos/{$nombre}"] = $this->marcador();

                continue;
            }

            $contenido = (string) $disco->get($ruta);
            $entradas["recursos/{$nombre}"] = str_ends_with($nombre, '.css') ? str_replace(NormalizadorDeVistaPrevia::TOKEN_RECURSO.'/', '', $contenido) : $contenido;
        }

        foreach ($disco->allFiles("{$carpeta}/blueprints") as $ruta) {
            $entradas['blueprints/'.substr($ruta, strlen("{$carpeta}/blueprints/"))] = (string) $disco->get($ruta);
        }

        $entradas['recursos/vista-previa.js'] = (string) file_get_contents($runtime->rutaAbsoluta());
        $entradas['pack.json'] = (string) json_encode($version->pack, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
        $entradas['LEEME.md'] = $this->leeme($version);
        $entradas['LICENCIAS-DE-TERCEROS.md'] = $licencias->generar($version, $excluidas);

        foreach ($entradas as $nombre => $contenido) {
            if (preg_match(InspectorDeZip::PATRON_GSAP, $contenido) === 1 || str_contains($contenido, 'experience.js')) {
                throw new RuntimeException("El descargable de {$version->uuid} traería GSAP o experience.js en {$nombre}.");
            }
        }

        ksort($entradas, SORT_STRING);
        $temporal = (string) tempnam(sys_get_temp_dir(), 'descargable');
        $zip = new ZipArchive;
        $zip->open($temporal, ZipArchive::CREATE | ZipArchive::OVERWRITE);
        $prefijo = 'hefesto-'.$version->template->slug;

        foreach ($entradas as $nombre => $contenido) {
            $zip->addFromString("{$prefijo}/{$nombre}", $contenido);
            $zip->setMtimeName("{$prefijo}/{$nombre}", self::FECHA_FIJA);
        }

        $zip->close();
        $bytes = (string) file_get_contents($temporal);
        @unlink($temporal);

        $destino = "{$carpeta}/descargable.zip";
        $disco->put($destino, $bytes);

        $version->forceFill([
            'download_path' => $destino,
            'download_sha256' => hash('sha256', $bytes),
            'download_size' => strlen($bytes),
        ])->save();
    }

    /** Marcador gris 1200×800 en lugar de una foto que no se redistribuye. */
    private function marcador(): string
    {
        $lienzo = imagecreatetruecolor(1200, 800);

        if (! $lienzo instanceof GdImage) {
            throw new RuntimeException('GD no pudo crear el marcador.');
        }

        imagefill($lienzo, 0, 0, (int) imagecolorallocate($lienzo, 200, 200, 200));
        ob_start();
        imagewebp($lienzo, null, 80);

        return (string) ob_get_clean();
    }

    private function leeme(SiteTemplateVersion $version): string
    {
        return implode("\n", [
            "# {$version->template->name_es} — Hefesto Studio (versión {$version->version})",
            '',
            'Plantilla de ejemplo en borrador: marcas, productos e imágenes son ilustrativos; las fotos de terceros tienen su licencia y crédito; las imágenes generadas con IA están rotuladas; revisa precios, impuestos y textos legales antes de publicar un negocio real.',
            '',
            'Son 48 rubros con 3 tratamientos visuales cada uno, no 144 diseños hechos desde cero.',
            '',
            '## Contenido',
            '',
            '- vistas/: las vistas previas (ábrelas en el navegador).',
            '- recursos/: hojas de estilo, imágenes y el guion de la demostración.',
            '- blueprints/: borradores por sistema (WordPress, WooCommerce, Odoo, Chatwoot, Invoice Ninja, WhatsApp). No se aplican solos: revísalos antes de usarlos.',
            '- pack.json: los datos de la plantilla, sin precios.',
            '- LICENCIAS-DE-TERCEROS.md: licencias y créditos.',
            '',
        ]);
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS (4 casos). Antes de cerrar, el orquestador abre `recursos/components.css` y `recursos/tailwind.css` de un descargable real (Tarea 39) y confirma que los copyright de `LicenciasDeTerceros` coinciden con sus encabezados; si no, corrige el texto (no se inventa un titular).

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Services/Plantillas/LicenciasDeTerceros.php app/Jobs/ConstruirPackDescargable.php tests/Feature/Plantillas/ConstruirPackDescargableTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: pack descargable armado por el servidor desde lo saneado, determinista, con licencias generadas y sin GSAP ni fotos de Unsplash, porque ningún zip original se puede redistribuir tal cual" -- app/Services/Plantillas/LicenciasDeTerceros.php app/Jobs/ConstruirPackDescargable.php tests/Feature/Plantillas/ConstruirPackDescargableTest.php
```

---

### Task 35: `plantillas:auditar-packs` (revisión obligatoria antes de encender descargas)

**Nivel:** barato · **Reglas:** `.ai/rules/configuracion.md`, spec §10.1 «Revisión obligatoria de los 48»

**Files:**
- Create: `app/Console/Commands/AuditarPacksDePlantillas.php`
- Test: `tests/Feature/Plantillas/AuditarPacksTest.php`

**Interfaces:**
- Consumes: `ConstruirPackDescargable` (Tarea 34), `InspectorDeZip::PATRON_GSAP`.
- Produces: `php artisan plantillas:auditar-packs {--construir} {--solo=}`: una línea por plantilla con versión vigente (omitido, fotos por licencia, Unsplash excluidas, licencias revisadas, accesibilidad, descargable y tamaño, referencias prohibidas); sale con 1 si falta un descargable o hay referencias.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\RegistradorDeVersion;
use App\Support\Plantillas\RuntimeDeVistaPrevia;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Tests\Support\PackDePrueba;

uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('plantillas');
    $build = sys_get_temp_dir().'/build-'.bin2hex(random_bytes(4));
    mkdir($build.'/assets', 0700, true);
    file_put_contents($build.'/manifest.json', json_encode(['resources/js/plantillas/vista-previa.js' => ['file' => 'assets/vista-previa-prueba.js']]));
    file_put_contents($build.'/assets/vista-previa-prueba.js', '(function(){})();');
    app()->instance(RuntimeDeVistaPrevia::class, new RuntimeDeVistaPrevia($build));

    $this->plantilla = SiteTemplate::factory()->create(['slug' => 'cafeteria']);
    app(RegistradorDeVersion::class)->registrar($this->plantilla, PackDePrueba::zip(PackDePrueba::entradas()), SiteTemplateVersion::ORIGEN_SUBIDA, null);
});

it('sin descargable lo informa y sale con 1', function () {
    $this->artisan('plantillas:auditar-packs')
        ->expectsOutputToContain('cafeteria 1.0.0')
        ->expectsOutputToContain('sin descargable')
        ->assertExitCode(1);
});

it('con --construir arma lo que falta, informa omisiones y fotos, y sale con 0', function () {
    $this->artisan('plantillas:auditar-packs', ['--construir' => true])
        ->expectsOutputToContain('omitido: assets/experience.js')
        ->expectsOutputToContain('unsplash excluidas: coffee.webp')
        ->expectsOutputToContain('descargable:')
        ->assertExitCode(0);

    expect($this->plantilla->fresh()->currentVersion->download_path)->not->toBeNull();
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/AuditarPacksTest.php`
Expected: FAIL — el comando no existe.

- [ ] **Step 3: Implementación mínima**

`app/Console/Commands/AuditarPacksDePlantillas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Jobs\ConstruirPackDescargable;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use App\Services\Plantillas\InspectorDeZip;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Storage;
use ZipArchive;

/**
 * Informe por pack antes de encender `plantillas-descargas` (spec §10.1): qué
 * se omitió, qué fotos y licencias lleva, si quedó alguna referencia a GSAP o
 * experience.js en el descargable. César lo revisa y marca las licencias.
 */
final class AuditarPacksDePlantillas extends Command
{
    protected $signature = 'plantillas:auditar-packs
        {--construir : Arma el descargable de las versiones vigentes que no lo tengan}
        {--solo= : Slugs separados por coma}';

    protected $description = 'Revisa los packs descargables de las versiones vigentes antes de encender las descargas';

    public function handle(): int
    {
        $solo = array_filter(array_map('trim', explode(',', (string) $this->option('solo'))));
        $problemas = 0;

        $plantillas = SiteTemplate::query()->with('currentVersion')->orderBy('slug')->get()
            ->filter(fn (SiteTemplate $p): bool => $solo === [] || in_array($p->slug, $solo, true));

        foreach ($plantillas as $plantilla) {
            $version = $plantilla->currentVersion;

            if ($version === null || $version->status !== SiteTemplateVersion::ESTADO_LISTA) {
                $this->warn("{$plantilla->slug}: sin versión lista");
                $problemas++;

                continue;
            }

            if ($this->option('construir') && $version->download_path === null) {
                ConstruirPackDescargable::dispatchSync($version->id);
                $version->refresh();
            }

            $fotos = collect($version->photo_credits ?? []);
            $partes = [
                'omitido: '.(collect($version->omitted ?? [])->pluck('archivo')->implode(', ') ?: 'nada'),
                'fotos: '.$fotos->count(),
                'unsplash excluidas: '.($fotos->where('licencia', 'unsplash')->pluck('archivo')->implode(', ') ?: 'ninguna'),
                'ia: '.($fotos->where('licencia', 'ia')->pluck('archivo')->implode(', ') ?: 'ninguna'),
                'licencias revisadas: '.($version->licenciasRevisadas() ? 'sí' : 'no'),
                'accesibilidad: '.($version->accessibility_checked_at === null ? 'sin revisar' : "{$version->accessibility_serious} graves"),
            ];

            if ($version->download_path === null) {
                $partes[] = 'sin descargable';
                $problemas++;
            } else {
                $partes[] = 'descargable: '.number_format((int) $version->download_size / 1024, 0, ',', '.').' KB';
                $referencias = $this->referenciasProhibidas($version);

                if ($referencias !== []) {
                    $partes[] = 'REFERENCIAS PROHIBIDAS en '.implode(', ', $referencias);
                    $problemas++;
                }
            }

            $this->line("{$plantilla->slug} {$version->version}: ".implode('; ', $partes));
        }

        return $problemas === 0 ? self::SUCCESS : self::FAILURE;
    }

    /** @return list<string> entradas del descargable con GSAP o experience.js */
    private function referenciasProhibidas(SiteTemplateVersion $version): array
    {
        $zip = new ZipArchive;
        $zip->open(Storage::disk(SiteTemplateVersion::DISCO)->path((string) $version->download_path), ZipArchive::RDONLY);
        $encontradas = [];

        for ($i = 0; $i < $zip->numFiles; $i++) {
            $contenido = (string) $zip->getFromIndex($i);

            if (preg_match(InspectorDeZip::PATRON_GSAP, $contenido) === 1 || str_contains($contenido, 'experience.js')) {
                $encontradas[] = (string) $zip->getNameIndex($i);
            }
        }

        $zip->close();

        return $encontradas;
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Console/Commands/AuditarPacksDePlantillas.php tests/Feature/Plantillas/AuditarPacksTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: auditoría de packs descargables con omisiones, fotos, licencias y referencias prohibidas, como paso obligatorio antes de encender las descargas" -- app/Console/Commands/AuditarPacksDePlantillas.php tests/Feature/Plantillas/AuditarPacksTest.php
```

---

### Task 36: Rutas de descarga, límites por IP y global, contador agregado

**Nivel:** estándar · **Reglas:** `.ai/rules/proxies-y-limites-por-ip.md` (IP fiable solo con `TrustProxies` acotado), `.ai/rules/middleware-del-panel.md` (AppServiceProvider), skill `auditoria-seguridad`, spec §10.2, §14, D3

**Files:**
- Create: `app/Http/Controllers/Plantillas/DescargaController.php`
- Modify: `routes/plantillas.php`
- Modify: `app/Providers/AppServiceProvider.php` (`definirLimitadoresDelPortal()`)
- Test: `tests/Feature/Plantillas/DescargasDePlantillasTest.php`

**Interfaces:**
- Consumes: `CatalogoDePlantillas::porSlug()`, `SiteTemplateDownloadStat::registrar()`, `PoliticaDeDescarga`, config `plantillas.descargas.*`.
- Produces: rutas `sitio.plantillas.descargar` (`GET /plantillas/{plantilla}/descargar`), `sitio.en.plantillas.descargar` (`GET /en/templates/{plantilla}/download`), `plantillas.descarga.archivo` (`GET /descargas/plantillas/{version}`, `signed:relative`); limitadores `plantillas-descarga` (por IP, huella sha1) y `plantillas-descarga-global`.

**Vector cubierto:** abuso de ancho de banda y hotlink: el archivo solo se alcanza tras el límite y el contador (doble salto), con URL firmada relativa de 5 minutos; se sirve como `attachment` + `nosniff` + CSP sandbox desde un disco sin `serve`. Ningún dato de quien descarga se guarda: la IP vive solo como clave del limitador en Redis mientras dura la ventana.

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

beforeEach(function () {
    Storage::fake('plantillas');
    Feature::activate('plantillas');
    Feature::activate('plantillas-descargas');
    $this->plantilla = SiteTemplate::factory()->publicada()->create(['slug' => 'cafeteria']);
    $this->version = $this->plantilla->fresh()->currentVersion;
    Storage::disk('plantillas')->put($this->version->carpeta().'/descargable.zip', 'PK-contenido');
    SiteTemplateVersion::query()->whereKey($this->version->id)->update(['download_path' => $this->version->carpeta().'/descargable.zip', 'download_size' => 12]);
});

it('con el interruptor apagado no existe', function () {
    Feature::deactivate('plantillas-descargas');

    $this->get('/plantillas/cafeteria/descargar')->assertNotFound();
});

it('cuenta la descarga sin datos de la persona y redirige a una URL firmada relativa', function () {
    $respuesta = $this->get('/plantillas/cafeteria/descargar')->assertStatus(302);

    expect((string) $respuesta->headers->get('Location'))->toStartWith("/descargas/plantillas/{$this->version->uuid}?expires=")
        ->and($respuesta->headers->getCookies())->toBe([])
        ->and((int) DB::table('site_template_download_stats')->where('site_template_version_id', $this->version->id)->value('downloads'))->toBe(1);
});

it('sirve el archivo como descarga con nombre propio, nosniff, sandbox y sin caché', function () {
    $ubicacion = (string) $this->get('/plantillas/cafeteria/descargar')->headers->get('Location');

    $archivo = $this->get($ubicacion)->assertOk();

    expect((string) $archivo->headers->get('Content-Disposition'))->toContain('attachment')->toContain('hefesto-cafeteria-1.0.0.zip')
        ->and($archivo->headers->get('X-Content-Type-Options'))->toBe('nosniff')
        ->and((string) $archivo->headers->get('Content-Security-Policy'))->toContain('sandbox')
        ->and((string) $archivo->headers->get('Cache-Control'))->toContain('no-store');
});

it('el archivo sin firma, con firma vencida o con la feature apagada no se sirve', function () {
    $this->get("/descargas/plantillas/{$this->version->uuid}")->assertForbidden();

    $firmada = URL::temporarySignedRoute('plantillas.descarga.archivo', now()->addMinutes(5), ['version' => $this->version->uuid], absolute: false);
    $this->travel(6)->minutes();
    $this->get($firmada)->assertForbidden();

    $vigente = URL::temporarySignedRoute('plantillas.descarga.archivo', now()->addMinutes(5), ['version' => $this->version->uuid], absolute: false);
    Feature::deactivate('plantillas-descargas');
    $this->get($vigente)->assertNotFound();
});

it('pasado el límite por IP responde 429 y no cuenta', function () {
    config()->set('plantillas.descargas.por_ip', 2);

    $this->get('/plantillas/cafeteria/descargar')->assertStatus(302);
    $this->get('/plantillas/cafeteria/descargar')->assertStatus(302);
    $this->get('/plantillas/cafeteria/descargar')->assertStatus(429);

    expect((int) DB::table('site_template_download_stats')->value('downloads'))->toBe(2);
});

it('el límite global frena aunque cambie la IP', function () {
    config()->set('plantillas.descargas.global', 1);

    $this->withServerVariables(['REMOTE_ADDR' => '10.0.0.1'])->get('/plantillas/cafeteria/descargar')->assertStatus(302);
    $this->withServerVariables(['REMOTE_ADDR' => '10.0.0.2'])->get('/plantillas/cafeteria/descargar')->assertStatus(429);
});

it('una plantilla en borrador o sin descargable da 404', function () {
    SiteTemplate::factory()->create(['slug' => 'borrador']);
    $this->get('/plantillas/borrador/descargar')->assertNotFound();

    SiteTemplateVersion::query()->whereKey($this->version->id)->update(['download_path' => null]);
    $this->get('/plantillas/cafeteria/descargar')->assertNotFound();
});

it('la ficha ofrece descargar solo con el interruptor encendido y el descargable listo', function () {
    $this->get('/plantillas/cafeteria')->assertSee('Descargar pack');

    Feature::deactivate('plantillas-descargas');
    $this->get('/plantillas/cafeteria')->assertDontSee('Descargar pack');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/DescargasDePlantillasTest.php`
Expected: FAIL — 404 en `/plantillas/cafeteria/descargar` con todo encendido.

- [ ] **Step 3: Implementación mínima**

`app/Http/Controllers/Plantillas/DescargaController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Plantillas;

use App\Models\SiteTemplateDownloadStat;
use App\Models\SiteTemplateVersion;
use App\Support\Plantillas\CatalogoDePlantillas;
use Illuminate\Http\Response;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;
use Laravel\Pennant\Feature;
use Symfony\Component\HttpFoundation\StreamedResponse;

/**
 * Descarga de un pack (spec §10.2), en dos saltos: (1) tras los dos límites,
 * suma 1 al contador agregado (versión, día) y redirige a (2) una URL firmada
 * relativa de 5 minutos que sirve el archivo como `attachment`. El `Location`
 * es relativo: no depende del Host de la petición.
 */
final class DescargaController
{
    public function redirigir(string $plantilla, CatalogoDePlantillas $catalogo): Response
    {
        $version = $catalogo->porSlug($plantilla)?->currentVersion;

        abort_if($version === null || $version->status !== SiteTemplateVersion::ESTADO_LISTA || $version->download_path === null, 404);

        SiteTemplateDownloadStat::registrar($version);

        $firmada = URL::temporarySignedRoute(
            'plantillas.descarga.archivo',
            now()->addMinutes((int) config('plantillas.descargas.firma_minutos')),
            ['version' => $version->uuid],
            absolute: false,
        );

        return response('', 302, ['Location' => $firmada]);
    }

    public function servir(string $version): StreamedResponse
    {
        $registro = SiteTemplateVersion::query()->with('template')
            ->where('uuid', $version)
            ->where('status', SiteTemplateVersion::ESTADO_LISTA)
            ->whereNotNull('download_path')
            ->first();

        abort_if($registro === null || ! Feature::active('plantillas-descargas'), 404);

        return Storage::disk(SiteTemplateVersion::DISCO)->download(
            (string) $registro->download_path,
            "hefesto-{$registro->template->slug}-{$registro->version}.zip",
            ['Content-Type' => 'application/zip', 'X-Content-Type-Options' => 'nosniff', 'Cache-Control' => 'private, no-store'],
        );
    }
}
```

En `routes/plantillas.php`, agregar `use App\Http\Controllers\Plantillas\DescargaController;`, `use App\Http\Middleware\IdiomaDelSitio;`, `use App\Support\Csp\PoliticaDeDescarga;` y al final:

```php
/*
| Descargas (spec §10.2, D3): detrás de `plantillas-descargas` (nace apagada),
| con límite por IP y global, contador agregado sin datos de personas y doble
| salto a una URL firmada relativa de 5 minutos.
*/
Route::middleware(['feature:plantillas', 'feature:plantillas-descargas', 'throttle:plantillas-descarga', 'throttle:plantillas-descarga-global', 'sin-cache', CabecerasDeEndurecimiento::class])
    ->group(function () use ($slug): void {
        Route::get('/plantillas/{plantilla}/descargar', [DescargaController::class, 'redirigir'])
            ->where('plantilla', $slug)->middleware(IdiomaDelSitio::class.':es')->name('sitio.plantillas.descargar');
        Route::get('/en/templates/{plantilla}/download', [DescargaController::class, 'redirigir'])
            ->where('plantilla', $slug)->middleware(IdiomaDelSitio::class.':en')->name('sitio.en.plantillas.descargar');
    });

Route::get('/descargas/plantillas/{version}', [DescargaController::class, 'servir'])
    ->where('version', $uuid)
    ->middleware(['signed:relative', AddCspHeaders::class.':'.PoliticaDeDescarga::class, 'sin-cache', CabecerasDeEndurecimiento::class])
    ->name('plantillas.descarga.archivo');
```

En `app/Providers/AppServiceProvider.php`, al final de `definirLimitadoresDelPortal()`:

```php
        // Descargas de plantillas (spec 2026-10-10 §10.2): por IP (huella, no la IP
        // en claro) y para todo el sitio, para frenar a quien rota IPs. La IP es
        // fiable porque TRUSTED_PROXIES se fija arriba (proxies-y-limites-por-ip.md).
        RateLimiter::for('plantillas-descarga', fn (Request $request): Limit => Limit::perHour((int) config('plantillas.descargas.por_ip'))
            ->by('plantillas-descarga:'.sha1((string) $request->ip())));
        RateLimiter::for('plantillas-descarga-global', fn (): Limit => Limit::perHour((int) config('plantillas.descargas.global'))
            ->by('plantillas-descarga-global'));
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/DescargasDePlantillasTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/Plantillas/FichaDePlantillaTest.php`
Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Http/Controllers/Plantillas/DescargaController.php tests/Feature/Plantillas/DescargasDePlantillasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: descargas con doble salto, límite por IP y global y contador agregado sin datos de personas, todo detrás del interruptor apagado hasta revisar licencias" -- app/Http/Controllers/Plantillas/DescargaController.php routes/plantillas.php app/Providers/AppServiceProvider.php tests/Feature/Plantillas/DescargasDePlantillasTest.php
```

---

# F7 — Contenido y operación

### Task 37: Comandos de apoyo a las miniaturas: enlaces de borrador y carga de capturas

**Nivel:** estándar · **Reglas:** `.ai/rules/configuracion.md`, spec §6.4 «Miniaturas» y D12 (capturas fuera de producción)

**Files:**
- Create: `app/Console/Commands/EnlacesDeBorradorDePlantillas.php`
- Create: `app/Console/Commands/CargarMiniaturasDePlantillas.php`
- Test: `tests/Feature/Plantillas/ComandosDeMiniaturasTest.php`

**Interfaces:**
- Consumes: ruta `sitio.plantillas.vista.borrador`, `AlmacenDeImagenesDePlantilla::guardar()`, `SiteTemplateStyle`.
- Produces: `php artisan plantillas:enlaces-de-borrador {salida} {--minutos=60}` (se niega en producción; escribe `[{slug, vista, url}]` con URLs firmadas relativas de cada estilo de la versión vigente); `php artisan plantillas:cargar-miniaturas {carpeta}` (archivos `<slug>--<estilo>.png`: reemplaza la miniatura de ese estilo y, si la plantilla no tiene portada, usa la editorial como portada).

- [ ] **Step 1: Escribir el test que falla**

```php
<?php

use App\Models\SiteTemplate;
use App\Models\SiteTemplateImage;
use App\Models\SiteTemplateStyle;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

it('escribe enlaces firmados a las vistas de estilo de cada versión vigente', function () {
    SiteTemplate::factory()->conVersionLista()->create(['slug' => 'cafeteria']);
    $salida = sys_get_temp_dir().'/enlaces-'.bin2hex(random_bytes(4)).'.json';

    $this->artisan('plantillas:enlaces-de-borrador', ['salida' => $salida])->assertExitCode(0);
    $enlaces = json_decode((string) file_get_contents($salida), true);

    expect(array_column($enlaces, 'vista'))->toBe(['editorial', 'boutique', 'directo'])
        ->and($enlaces[0]['slug'])->toBe('cafeteria')
        ->and($enlaces[0]['url'])->toStartWith('/plantillas/cafeteria/borrador/')->toContain('signature=');
});

it('no corre en producción', function () {
    app()->detectEnvironment(fn () => 'production');

    $this->artisan('plantillas:enlaces-de-borrador', ['salida' => sys_get_temp_dir().'/x.json'])->assertExitCode(1);
});

it('carga las capturas como miniaturas por estilo y la editorial como portada si falta', function () {
    Storage::fake('public');
    $plantilla = SiteTemplate::factory()->create(['slug' => 'cafeteria', 'name_es' => 'Cafetería']);
    SiteTemplateStyle::factory()->codigo('editorial')->create(['name_es' => 'Firma del rubro']);
    SiteTemplateStyle::factory()->codigo('boutique')->create();
    $carpeta = sys_get_temp_dir().'/capturas-'.bin2hex(random_bytes(4));
    mkdir($carpeta);
    foreach (['editorial', 'boutique'] as $estilo) {
        $imagen = imagecreatetruecolor(1440, 900);
        imagepng($imagen, "{$carpeta}/cafeteria--{$estilo}.png");
    }

    $this->artisan('plantillas:cargar-miniaturas', ['carpeta' => $carpeta])->assertExitCode(0);
    $this->artisan('plantillas:cargar-miniaturas', ['carpeta' => $carpeta])->assertExitCode(0);

    $imagenes = $plantilla->images()->get();
    expect($imagenes->where('role', SiteTemplateImage::ROL_MINIATURA))->toHaveCount(2)
        ->and($imagenes->where('role', SiteTemplateImage::ROL_PORTADA))->toHaveCount(1)
        ->and($imagenes->firstWhere('role', SiteTemplateImage::ROL_MINIATURA)->alt_es)->toContain('Cafetería');
});
```

- [ ] **Step 2: Correrlo y ver que falla**

Run (orquestador): `…vendor/bin/pest tests/Feature/Plantillas/ComandosDeMiniaturasTest.php`
Expected: FAIL — los comandos no existen.

- [ ] **Step 3: Implementación mínima**

`app/Console/Commands/EnlacesDeBorradorDePlantillas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Enums\VistaDePlantilla;
use App\Models\SiteTemplate;
use App\Models\SiteTemplateVersion;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\URL;

/**
 * Enlaces firmados a las vistas de estilo de cada versión vigente, para que la
 * herramienta de e2e capture miniaturas y corra axe (D9, D12). Solo fuera de
 * producción: ahí no hay navegador sin cabeza ni debe haberlo.
 */
final class EnlacesDeBorradorDePlantillas extends Command
{
    protected $signature = 'plantillas:enlaces-de-borrador {salida : Archivo JSON a escribir} {--minutos=60}';

    protected $description = 'Escribe enlaces firmados a las vistas previas (solo fuera de producción)';

    public function handle(): int
    {
        if (app()->isProduction()) {
            $this->error('Este comando no corre en producción.');

            return self::FAILURE;
        }

        $enlaces = [];
        $vence = now()->addMinutes(max(1, (int) $this->option('minutos')));

        foreach (SiteTemplate::query()->with('currentVersion')->orderBy('slug')->get() as $plantilla) {
            $version = $plantilla->currentVersion;

            if ($version === null || $version->status !== SiteTemplateVersion::ESTADO_LISTA) {
                continue;
            }

            foreach (VistaDePlantilla::estilos() as $vista) {
                if ($version->tieneVista($vista)) {
                    $enlaces[] = [
                        'slug' => $plantilla->slug,
                        'vista' => $vista->value,
                        'url' => URL::temporarySignedRoute('sitio.plantillas.vista.borrador', $vence, ['plantilla' => $plantilla->slug, 'version' => $version->uuid, 'vista' => $vista->value], absolute: false),
                    ];
                }
            }
        }

        file_put_contents((string) $this->argument('salida'), (string) json_encode($enlaces, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES));
        $this->info(count($enlaces).' enlaces escritos.');

        return self::SUCCESS;
    }
}
```

`app/Console/Commands/CargarMiniaturasDePlantillas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Models\SiteTemplate;
use App\Models\SiteTemplateImage;
use App\Models\SiteTemplateStyle;
use App\Services\Plantillas\AlmacenDeImagenesDePlantilla;
use App\Services\Uploads\ArchivoRechazado;
use Illuminate\Console\Command;
use Illuminate\Http\UploadedFile;

/**
 * Carga las capturas `<slug>--<estilo>.png` como miniaturas (reemplaza la de
 * ese estilo) y, si la plantilla no tiene portada, usa la editorial (D12). Pasan
 * por la misma validación por contenido que una subida del panel.
 */
final class CargarMiniaturasDePlantillas extends Command
{
    protected $signature = 'plantillas:cargar-miniaturas {carpeta : Carpeta con <slug>--<estilo>.png}';

    protected $description = 'Carga capturas de las vistas como miniaturas y portada de las plantillas';

    public function handle(AlmacenDeImagenesDePlantilla $imagenes): int
    {
        $archivos = glob(rtrim((string) $this->argument('carpeta'), '/').'/*--*.png') ?: [];
        $fallas = 0;

        foreach ($archivos as $ruta) {
            if (preg_match('/^([a-z0-9-]+)--([a-z0-9-]+)\.png$/', basename($ruta), $partes) !== 1) {
                continue;
            }

            $plantilla = SiteTemplate::query()->where('slug', $partes[1])->first();
            $estilo = SiteTemplateStyle::query()->where('code', $partes[2])->first();

            if ($plantilla === null || $estilo === null) {
                $this->warn(basename($ruta).': no existe la plantilla o el estilo');
                $fallas++;

                continue;
            }

            try {
                $plantilla->images()->where('role', SiteTemplateImage::ROL_MINIATURA)->where('site_template_style_id', $estilo->id)->delete();
                $imagenes->guardar(new UploadedFile($ruta, basename($ruta), 'image/png', null, true), $plantilla, [
                    'role' => SiteTemplateImage::ROL_MINIATURA,
                    'site_template_style_id' => $estilo->id,
                    'alt_es' => "Vista del estilo {$estilo->name_es} de la plantilla {$plantilla->name_es}",
                    'license' => 'propia',
                ]);

                if ($estilo->code === 'editorial' && $plantilla->cover()->doesntExist()) {
                    $imagenes->guardar(new UploadedFile($ruta, basename($ruta), 'image/png', null, true), $plantilla, [
                        'role' => SiteTemplateImage::ROL_PORTADA,
                        'alt_es' => "Portada de la plantilla {$plantilla->name_es}",
                        'license' => 'propia',
                    ]);
                }

                $this->line(basename($ruta).': cargada');
            } catch (ArchivoRechazado $rechazo) {
                $this->warn(basename($ruta).": rechazada ({$rechazo->getMessage()})");
                $fallas++;
            }
        }

        return $fallas === 0 ? self::SUCCESS : self::FAILURE;
    }
}
```

- [ ] **Step 4: Correr y ver verde**

Run (orquestador): el comando del Step 2. Expected: PASS.

- [ ] **Step 5: Pint, PHPStan y commit**

```bash
env -C /home/cesar/Dev/hefesto-portal vendor/bin/pint --dirty --format agent
env -C /home/cesar/Dev/hefesto-portal php -d memory_limit=2G vendor/bin/phpstan analyse --no-progress
git -C /home/cesar/Dev/hefesto-portal add app/Console/Commands/EnlacesDeBorradorDePlantillas.php app/Console/Commands/CargarMiniaturasDePlantillas.php tests/Feature/Plantillas/ComandosDeMiniaturasTest.php
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: comandos para capturar miniaturas fuera de producción y cargarlas por la misma validación del panel, porque el zip solo trae iframes vivos que romperían el LCP" -- app/Console/Commands/EnlacesDeBorradorDePlantillas.php app/Console/Commands/CargarMiniaturasDePlantillas.php tests/Feature/Plantillas/ComandosDeMiniaturasTest.php
```

---

### Task 38: Herramienta Playwright de miniaturas y axe de las vistas (fuera de producción)

**Nivel:** estándar · **Reglas:** `.ai/rules/tests.md` (e2e), spec §6.4 «Miniaturas», §12 (axe de las 3 vistas antes de publicar), D9, D12

**Files:**
- Create: `e2e/tools/plantillas-miniaturas.spec.ts`
- Modify: `e2e/playwright.config.ts` (proyecto `herramientas-plantillas`, solo a mano)

**Interfaces:**
- Consumes: `PLANTILLAS_ENLACES` (JSON de `plantillas:enlaces-de-borrador`) y `PLANTILLAS_SALIDA` (carpeta), `BASE_URL`.
- Produces: `<salida>/<slug>--<estilo>.png` (1440×900) y `<salida>/<slug>.json` con `{"vistas":{"<estilo>":{"graves":n}}}` para `plantillas:registrar-accesibilidad <slug> <json>`.

- [ ] **Step 1: Escribir la herramienta**

`e2e/tools/plantillas-miniaturas.spec.ts`:

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';
import fs from 'node:fs';
import path from 'node:path';

/**
 * Herramienta de desarrollo (no es una prueba de la suite): captura cada vista
 * de estilo a 1440×900 y corre axe sobre ella. `bypassCSP` es necesario para
 * inyectar axe en el documento (y desactiva el sandbox SOLO en este navegador
 * de herramienta). Uso:
 *   php artisan plantillas:enlaces-de-borrador $TMPDIR/enlaces.json
 *   PLANTILLAS_ENLACES=$TMPDIR/enlaces.json PLANTILLAS_SALIDA=$TMPDIR/capturas \
 *     BASE_URL=http://localhost:8231 npx playwright test --project=herramientas-plantillas
 */
type Enlace = { slug: string; vista: string; url: string };

const NORMAS = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];

test.use({ bypassCSP: true, viewport: { width: 1440, height: 900 } });

test('capturas y axe de las vistas de estilo', async ({ page }) => {
  const archivo = process.env.PLANTILLAS_ENLACES;
  const salida = process.env.PLANTILLAS_SALIDA;
  test.skip(!archivo || !salida, 'faltan PLANTILLAS_ENLACES y PLANTILLAS_SALIDA');
  test.setTimeout(30 * 60_000);

  const enlaces = JSON.parse(fs.readFileSync(archivo as string, 'utf8')) as Enlace[];
  fs.mkdirSync(salida as string, { recursive: true });
  const informes: Record<string, { vistas: Record<string, { graves: number }> }> = {};

  for (const enlace of enlaces) {
    const respuesta = await page.goto(enlace.url);
    expect(respuesta?.status(), `${enlace.slug}/${enlace.vista}`).toBe(200);
    await page.waitForLoadState('networkidle');

    await page.screenshot({ path: path.join(salida as string, `${enlace.slug}--${enlace.vista}.png`) });

    const alto = await page.evaluate(() => document.documentElement.scrollHeight);
    for (let y = 0; y <= alto; y += 600) {
      await page.evaluate((y) => window.scrollTo(0, y), y);
      await page.waitForTimeout(30);
    }

    const resultado = await new AxeBuilder({ page }).withTags(NORMAS).analyze();
    const graves = resultado.violations.filter((v) => v.impact === 'serious' || v.impact === 'critical').length;
    informes[enlace.slug] ??= { vistas: {} };
    informes[enlace.slug].vistas[enlace.vista] = { graves };
  }

  for (const [slug, informe] of Object.entries(informes)) {
    fs.writeFileSync(path.join(salida as string, `${slug}.json`), JSON.stringify(informe, null, 2));
  }
});
```

En `e2e/playwright.config.ts`, agregar el proyecto (el directorio `tools/` queda fuera de `testDir` por defecto, así que se declara con su propio `testDir`):

```ts
    /*
     * Herramienta de miniaturas y axe de plantillas (D9, D12). No es parte de la
     * suite: se corre a mano, fuera de producción, con los enlaces firmados de
     * `plantillas:enlaces-de-borrador`.
     */
    { name: 'herramientas-plantillas', testDir: './tools', testMatch: /plantillas-miniaturas\.spec\.ts$/, use: { ...devices['Desktop Chrome'] } },
```

y en los proyectos de la suite (`chromium`, `sitio`, `webkit-sitio`, `plantillas-*`) nada cambia: su `testDir` sigue siendo `./tests`.

- [ ] **Step 2: Probarla en local (orquestador)**

```bash
env -C /home/cesar/Dev/hefesto-portal php artisan plantillas:enlaces-de-borrador "$TMPDIR/enlaces.json"
env -C /home/cesar/Dev/hefesto-portal/e2e PLANTILLAS_ENLACES="$TMPDIR/enlaces.json" PLANTILLAS_SALIDA="$TMPDIR/capturas" BASE_URL=http://localhost:8231 npx playwright test --project=herramientas-plantillas
ls "$TMPDIR/capturas"
```

Expected (con el seeder de la Tarea 25): `cafeteria--editorial.png`, `cafeteria--boutique.png`, `cafeteria--directo.png`, `peluqueria--*.png`, `cafeteria.json`, `peluqueria.json`. Mirar dos capturas.

- [ ] **Step 3: Commit**

```bash
env -C /home/cesar/Dev/hefesto-portal make typecheck
git -C /home/cesar/Dev/hefesto-portal add e2e/tools/plantillas-miniaturas.spec.ts
git -C /home/cesar/Dev/hefesto-portal commit --only -m "Plantillas: herramienta Playwright que captura las miniaturas y mide axe de cada vista fuera de producción, para alimentar las imágenes de la landing y el bloqueo D9" -- e2e/tools/plantillas-miniaturas.spec.ts e2e/playwright.config.ts
```

---

### Task 39: Operación: importar las 48, contenido, revisión y encendido (👤 César + orquestador)

**Nivel:** operación (no código) · **Reglas:** `CLAUDE.md` del usuario (migraciones nunca automáticas en producción; push y merge solo si César lo pide), spec F7

Sin archivos de código. Cada paso deja evidencia (salida del comando o captura). El orquestador prepara y verifica; César ejecuta en producción.

- [ ] **Step 1: 👤 César aplica el SQL** de `docs/migraciones/2026-10-10-plantillas.sql` en la base de producción, después de revisarlo (y tras el merge que él pida). El orquestador comprueba antes que el SQL coincide con las migraciones (`make migraciones-sql DESDE=2026_10_10 SALIDA=$TMPDIR/control.sql` y `diff`).
- [ ] **Step 2: Orquestador** extrae `~/Dev/hefesto-studio-docker.zip` en `$TMPDIR/hefesto-zip/` (nunca dentro del repo) y corre en local `php artisan plantillas:importar "$TMPDIR/hefesto-zip/hefesto-studio/dist/plantillas" --dry-run`: 48 líneas «crearía…», ninguna «rechazaría».
- [ ] **Step 3: 👤 César** copia la carpeta `dist/plantillas` al servidor (a un temporal) y corre `php artisan plantillas:importar <ruta> --dry-run` y luego sin `--dry-run`. Exit 0; 48 plantillas en borrador.
- [ ] **Step 4: Orquestador** genera en local las miniaturas y los informes de axe (Tarea 38) sobre la misma importación; revisa los `<slug>.json`: las vistas con violaciones graves se listan para César con el detalle de axe (no se publican hasta corregir, D9).
- [ ] **Step 5: 👤 César** copia `$TMPDIR/capturas` al servidor y corre `php artisan plantillas:cargar-miniaturas <carpeta>` y `for f in <carpeta>/*.json; do php artisan plantillas:registrar-accesibilidad "$(basename "$f" .json)" "$f"; done`.
- [ ] **Step 6: 👤 César** reescribe en el panel los textos autogenerados (nombre, resumen, descripción, SEO) de las plantillas que va a publicar, y traduce primero las destacadas (D6).
- [ ] **Step 7: 👤 César** revisa en el gestor «Versiones» de cada plantilla las omisiones y los créditos y marca «Licencias revisadas»; luego **Publicar** (el modelo rechaza en texto lo que falte).
- [ ] **Step 8: 👤 César** enciende la landing: `php artisan feature plantillas encendida`. Orquestador verifica `/plantillas`, una ficha, el personalizador y el sitemap en producción (capturas 4× y `curl -I` con `Cache-Control`, `ETag`, CSP).
- [ ] **Step 9: Orquestador** corre en producción (lectura) `php artisan plantillas:auditar-packs --construir` y le entrega a César el informe. **👤 César** revisa licencias de los packs descargables (texto de `LICENCIAS-DE-TERCEROS.md` contra los encabezados de `components.css`/`tailwind.css`, fotos IA rotuladas, Unsplash fuera) y solo entonces: `php artisan feature plantillas-descargas encendida` (D3).

---

### Task 40: Cierre de rama y review final

**Nivel:** el más capaz · **Reglas:** `CLAUDE.md` del usuario («Reviews y automatización»), skill `superpowers:finishing-a-development-branch`

- [ ] **Step 1:** Suite completa por el orquestador (comando de «Cómo se ejecuta» sin archivo), `npm run types:check`, `npm run test:js`, `npm run build`, Pint (`--dirty`), PHPStan. Único rojo aceptado: `CacheDeLaPortadaTest` sin registro.
- [ ] **Step 2:** `revisor-rama` (modelo más capaz) sobre `develop..HEAD` con el spec y este plan: spec cumplido tarea por tarea, D1–D13, Review Focus con su test, decisiones derivadas 1–5 anotadas en la descripción para César.
- [ ] **Step 3:** `/code-review high` sobre `develop..HEAD`, luego `/simplify`. La rama toca subida de archivos, endpoints públicos y CSP → además `/security-review` y `codex review --base develop` (segunda opinión). Cada hallazgo se verifica con `superpowers:receiving-code-review` antes de corregir; cada corrección con su test.
- [ ] **Step 4:** Avisar a César: el merge a `main` de esta rama publica superficie nueva (subidas de zip, sandbox, Inertia público); **sugerir** que evalúe gastar un run de `/code-review ultra` (él lo lanza; Claude no). Recordar prerrequisitos del runbook: SQL revisado (Task 39 Step 1), `.env.example` con las dos claves nuevas, `npm run build` en el despliegue (el runtime de la vista previa vive en el manifest), `storage/app/private/plantillas` con permisos de `www-data`.
- [ ] **Step 5:** Sin push ni merge: solo cuando César lo pida.

---

## Autochequeo del plan (2026-10-10)

**1. Cobertura del spec** (sección → tarea):
§1 objetivo y §5 arquitectura → Tareas 1–40 · §2 no-objetivos → Global Constraints (sin precios, sin formularios, sin motor de diseño, sin aplicar a sistemas reales, sin migración automática) · §6.1 i18n → 3, 4, 20–22 · §6.2 tablas → 3 (+ decisiones derivadas 4–5) · §6.3 estados → 5, 7, 10 · §6.4 importación, conservación, miniaturas → 15, 18, 37, 38 · §7.1 entrada → 11, 16, 17 · §7.2 inspector → 12, 13 · §7.3 cola → 15 · §8.1 recursos → 8, 9, 16, 17 · §8.2 requisitos → 7 · §8.3 permisos y candados → 6, 8, 9, 10 · §8.4 barreras → 5 · §9.1 Blade, SEO, sitemap, caché → 19–24 · §9.2 vista previa → 14, 26, 29 · §9.3 personalizador y D1 → 1, 27, 30–33 · §9.4 borradores → 26, 28 · §10.1 construcción y auditoría → 34, 35 · §10.2 rutas y límites → 36 · §10.3 avisos → 22 (ficha), 34 (LEEME) · §11 rendimiento → 17, 21, 22, 24, 25, 32, 33 · §12 accesibilidad → 9, 21, 22, 25, 28, 32, 33, 38 · §13 seguridad → 11, 13, 14, 26, 30, 36 · §14 Ley 21.719 → 3 (esquema), 27/31 (fragmento), 36 · §15 pruebas → cada tarea · §16 fases → F0–F7 · §17 D1–D13 → 1, 26, 36/39, 34, 6, 20/39, 22/30, 15, 7/28/38, 22, 3, 37/38, 20 · §18 riesgos → 14 (contenido oculto), 29 (motores), 38/39 (calidad de vistas), 34/35/39 (licencias), 1 (deriva de reglas), 6 (shield:generate), 22/10 (caché 300 s dicha en texto).

**2. Placeholders:** sin «TBD», «TODO», «similar a la Tarea N» ni «agregar validación» sin código. Los únicos condicionales son verificaciones explícitas con su respaldo escrito: nombre del helper de Filament (Tarea 9), formato de `calls` de Livewire (Tarea 10), cifrado de libzip (Tarea 13), listener del doble registro (Tarea 15), comportamiento del sandbox por motor (Tarea 29, respaldo del spec y escalamiento a D2-b).

**3. Consistencia de nombres:** verificados contra el Mapa de nombres: `SiteTemplate::{publicar, despublicar, usarVersion, requisitosPendientes, tieneIngles, fuePublicada, texto, lista, parrafos}`, `SiteTemplateVersion::{carpeta, tieneVista, licenciasRevisadas, accesibilidadAprobada, marcarLicenciasRevisadas, registrarAccesibilidad, sinPrecios}`, `InspectorDeZip::{leerIdentidad, inspeccionar, PATRON_GSAP, AVISOS, IMAGENES_GENERADAS}`, `NormalizadorDeVistaPrevia::{normalizar, sanearCss, marcaCss, TOKEN_RECURSO, TOKEN_RUNTIME}`, `RegistradorDeVersion::registrar(…, bool $enCola = true)`, `ResultadoDeRegistro::{CREADA, SIN_CAMBIOS}`, `CatalogoDePlantillas::{publicadas, porSlug, destacadas, porCategoria, niveles, estilos}`, `Idioma::rutaDePlantilla(slug, idioma, accion)`, `RuntimeDeVistaPrevia::{archivo, url, rutaAbsoluta}`, `DocumentoDeVistaPrevia::{armar, resolverRecursos}`, rutas `sitio.plantillas.{ver,vista,vista.recurso,vista.borrador,personalizar,descargar}` y sus `sitio.en.*`, `plantillas.descarga.archivo`, permisos `publish_site_template` / `upload_version_site_template`, prop `personalizador` y tipos `App.Data.Sitio.*`.

**4. Review Focus con test por línea:** (1) vistas faltantes → Tarea 15 «sin preview-boutique» + Tarea 26 «un estilo que el pack no trae da 404»; (2) doble envío → Tarea 15 «dos registros simultáneos»; (3) fragmento hostil/largo → Tarea 27 (runtime: color inválido, 40 grafemas, `textContent`) + Tareas 31–32 (lib y pantalla: recorte a 40); (4) carpeta raíz distinta → Tarea 13; (5) categoría con acentos → Tarea 18.






