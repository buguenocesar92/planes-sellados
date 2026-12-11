# Plantillas dinámicas (sub-proyecto 1 del reemplazo de hefesto-studio.cl): diseño

- **Fecha:** 2026-10-10
- **Rama:** `feature/sitio-studio`
- **Estado:** borrador para aprobación de César. **No hay plan de implementación todavía**: se escribe
  después de que César apruebe este spec y cierre las decisiones de la §17.
- **Origen:** decisión de César del 2026-10-10: Hefesto es el proyecto principal y reemplaza «con todo» el
  sitio actual de ChatGPT Sites en `hefesto-studio.cl`. Sobre cómo traer las 48 plantillas del zip
  `~/Dev/hefesto-studio-docker.zip`, su respuesta textual: «tiene que ser dinámico como base de datos, debe
  ser un sistema completo desde Filament: subir las plantillas y que se muestre en la landing, todas las
  rutas dinámicas con Inertia y React, y Blade para las páginas que necesiten SEO».

Reglas leídas para este spec (y que el plan tendrá que citar por tarea): `CLAUDE.md`,
`.ai/rules/{index,sitio-publico,cabeceras-y-csp,frontend-y-assets,policies,configuracion,middleware-del-panel,proxies-y-limites-por-ip,tests}.md`,
skills `inertia-react-design`, `blade-livewire-design` y `auditoria-seguridad`, `docs/FRONTEND-INERTIA-REACT.md`.
Patrones existentes tomados como modelo: `StudioCatalogItem` + `StudioCatalogSeeder` (catálogo idempotente
desde JSON), `LegalDocument` (invariantes en el modelo, versiones inmutables), `AlmacenDeSubidas` +
`UploadValidator` (subida validada por contenido), `RespuestaPublica::conEtag` (ETag sin nonce),
`Sitemap::agregar`, `routes/app.php` y `routes/consola.php` (Inertia + Data classes + tipos generados),
`UploadsController` + `PoliticaDeDescarga` (descarga firmada en sandbox).

---

## 1. Objetivo

Un **módulo de plantillas web por rubro, administrado entero desde Filament y guardado en base de datos**,
que reemplace la galería estática del zip:

1. César (o quien tenga el permiso) **sube un pack** (zip de un rubro) desde el panel, o importa el lote
   inicial de 48 con un comando artisan idempotente.
2. El pack se **inspecciona, sanea y versiona**. Queda en **borrador** hasta que alguien con permiso lo
   **publica**.
3. Lo publicado aparece en la landing: **`/plantillas` y `/plantillas/{slug}` en Blade** (SEO, cacheable,
   sin JavaScript, JSON-LD, hreflang, sitemap), más un bloque de destacadas en la portada.
4. La parte interactiva —**personalizador con vista previa en vivo** (estilo × nivel de plan × colores y
   nombre de marca × ancho de pantalla)— es **una página Inertia + React + TypeScript**.
5. Opcionalmente (detrás de un interruptor), **descarga del pack** desde almacenamiento privado, con URL
   firmada temporal, límite por IP y un contador sin datos personales. **Sin GSAP**.

## 2. No-objetivos (de este sub-proyecto)

- **No** se porta el motor de diseño del zip (`design-engine.js`, 12 familias) a Blade ni a React: las
  vistas previas siguen siendo los HTML que trae cada pack, saneados y servidos en sandbox (§9). Portarlo es
  trabajo aparte si algún día se quiere editar el diseño desde el panel.
- **No** se aplica una plantilla a ningún sistema real (WordPress, WooCommerce, Odoo, Chatwoot,
  InvoiceNinja, WhatsApp). El zip trae blueprints y el propio `integration/README.md` dice que no
  implementa adaptadores, cola, respaldo ni rollback. Eso pertenece al flujo del Estudio o del registro.
- **No** se muestran precios en el módulo: los montos siguen saliendo **solo** del registro
  (`CatalogoPublico`) y del catálogo del Estudio. Los `items` del pack (todos con `price: null`,
  `published: false`) nunca se pintan como oferta.
- **No** se crean formularios públicos, cookies, analítica ni sesión en el sitio.
- **No** se toca `/app` (salvo, como mucho, un enlace a `/app/estudio/nuevo`; el prellenado queda fuera, §17 D10).
- **No** entran los legales, proyectos, ecosistema ni el asistente del zip: son los sub-proyectos 2–5 (§3).
- **No** se aplica ninguna migración automática a producción: se genera el SQL (`make migraciones-sql` →
  `docs/migraciones/<fecha>.sql`) y César lo aplica (`MigracionesNoSeAplicanSolasEnProduccionTest`).

## 3. Descomposición: este spec es el sub-proyecto 1

El reemplazo «con todo» del sitio de ChatGPT Sites es demasiado grande para un solo spec. Orden propuesto
(cada uno con su propio ciclo spec → plan → ejecución):

| # | Sub-proyecto | Estado | Depende de |
|---|---|---|---|
| **1** | **Plantillas dinámicas** (este documento) | en diseño | — |
| 2 | Proyectos / Ecosistema / KraftDo dinámicos (`content/{products,ecosystem,kraftdo,additional-projects}.json` del zip) con el mismo patrón: tablas + Filament + Blade SEO | pendiente | patrones de 1 (modelo, caché, sitemap, imágenes) |
| 3 | Legales del zip (`dist/legal/*`: accesibilidad, aviso legal, cookies, privacidad, protección de datos, términos) cargados como `LegalDocument` en **borrador sin aprobar**. El candado L19 sigue cerrado hasta que el abogado apruebe; hoy `LegalDocument::TIPOS` solo admite `tos`, `privacy`, `logo_notice`, así que sumar tipos es parte de ese spec | pendiente | — (puede ir en paralelo a 2) |
| 4 | Asistente con n8n (comandos firmados, como el resto de la integración n8n del portal) | pendiente | 1 (puede recomendar plantillas), 3 (avisos legales) |
| 5 | Cutover del apex `hefesto-studio.cl` al portal (DNS, Caddy, redirecciones 301 desde las URLs viejas, purga de caché, verificación de indexación) | pendiente | 1, 2 y 3 publicados |

## 4. Qué trae el zip (verificado leyendo el archivo, 2026-10-10)

Leído con `unzip -l`/`unzip -p` y extraído solo a `$TMPDIR` para analizarlo.

- `dist/plantillas/catalog.json` (`schema_version` 1.0.0, `release` 2026-10-06, `status`
  `draft-library`, `design_version` 4.1.0):
  - `styles`: **3** (`editorial` «Firma del rubro», `boutique` «Editorial expresivo», `directo` «Esencial»).
  - `plans`: **3** niveles (`basico`, `intermedio`, `premium`), cada uno con `label`, `systems` y `pos`.
    Básico: wordpress, woocommerce, odoo. Intermedio: + chatwoot, whatsapp, POS. Premium: + invoiceninja.
  - `packs`: **48**, todos con las mismas 20 claves: `id`, `version` (1.0.0), `name`, `category` (8
    categorías × 6 rubros), `origin` (`owner` en los 48), `status` (`draft` en los 48), `featured`,
    `layout` (service 15, booking 12, shop 10, course 6, menu 4, property 1), `minimum_plan` (`basico` en
    los 48), `tags`, `brand` (`name`, `headline`, `primary`, `secondary` en hex, `logo` null), `cta`,
    `categories`, `items` (precio null, no publicados), `stages`, `pages`, `modules`, `requirements`,
    `systems` (metadatos por sistema), `design` (`family`, `version`, `motion: "gsap"` **en los 48**,
    `threejs` true en 10, `photo` en 21, `illustration`). Pack más grande: ~4,4 KB de JSON.
  - **Todo está solo en español.** No hay textos en inglés ni resumen/descripción de venta por plantilla.
- `dist/plantillas/packs/<id>/`: `pack.json`, `LEEME.md`, `selection-example.json`, vistas
  `preview-{editorial,boutique,directo}.html` (~97 KB c/u) y `preview-{gestion,atencion,documentos}.html`
  (maquetas de Odoo, Chatwoot e InvoiceNinja, 4–5 KB), más blueprints por sistema (`wordpress/`,
  `woocommerce/products.csv`, `odoo/`, `chatwoot/`, `invoiceninja/`, `whatsapp/`).
- `dist/plantillas/downloads/<id>.zip` (48 + `hefesto-packs.zip` de 9 MB + `hefesto-wordpress-patterns.zip`):
  revisados con `zipfile` de Python: sin rutas absolutas ni `..`, 26 entradas y ~1,5 MB descomprimidos por
  rubro. **Los 48 incluyen `assets/experience.js` (622 KB)**, que empaqueta **GSAP 3.13 + ScrollTrigger
  (GreenSock Standard License)** y three.js 0.180 (`experience.js.LEGAL.txt`).
- Cada vista previa carga `../../assets/experience.js` (único `<script>`), `tailwind.css`,
  `components.css` (daisyUI 5.7.47, MIT) y `fonts.css` (121 KB, DM Sans y Cormorant Garamond embebidas,
  OFL). Tiene **un** atributo `style="--accent:…;--paper:…;--ink:…;--on-accent:…"` (la marca entera en 4
  variables CSS), elementos `data-reveal` (entradas animadas con GSAP), tres `<dialog>`, un `<form id="enquiry">`
  de demostración y el nombre de marca en elementos `.wordmark`.
- `assets/photos/*.webp` (11): 8 fotos de **Unsplash** con crédito en `THIRD-PARTY-NOTICES.md` y 3
  **generadas con IA** (prompts en `GENERATED-IMAGES.md`).
- `modules/plantillas/src/experience.js` (10,6 KB fuente): ~19 llamadas a GSAP (`from`, `fromTo`, `to`,
  `context`, `ScrollTrigger.refresh`) y `import('./three-scene.js')`. Es **portable** sin GSAP.
- `thumbs/*.html`: las miniaturas de la galería original son **iframes vivos** de 84 KB + el bundle de
  622 KB cada uno. No sirven como miniaturas de una página con presupuesto de LCP.

## 5. Arquitectura en una pantalla

```
Panel Filament (/admin, solo por WireGuard)            Sitio público (sin sesión, sin cookies)
┌──────────────────────────────────────┐               ┌─────────────────────────────────────────────┐
│ SiteTemplateResource                 │  publica      │ Blade (grupo «sitio», cacheable + ETag)      │
│  ├ editar textos es/en, SEO, orden   │──────────────▶│  /plantillas  ·  /plantillas/{slug}          │
│  ├ subir pack (zip) → versión        │               │  /en/templates · /en/templates/{slug}        │
│  ├ imágenes (portada, miniaturas)    │               │  portada: bloque «destacadas»; sitemap       │
│  └ publicar / despublicar            │               ├─────────────────────────────────────────────┤
│ Estilos · Niveles · Categorías       │               │ Inertia + React (grupo nuevo «sitio-interactivo»,│
└──────────────┬───────────────────────┘               │  sin sesión, noindex)                        │
               │ cola (ShouldQueue)                    │  /plantillas/{slug}/personalizar             │
               ▼                                       │   └ <iframe sandbox> ─────────────┐          │
 ProcesarVersionDePlantilla                            ├───────────────────────────────────┼──────────┤
  InspectorDeZip → NormalizadorDeVistaPrevia           │ Vista previa (CSP sandbox, noindex)▼          │
  → disco privado «plantillas»                         │  /plantillas/{slug}/vista/{vista}            │
 ConstruirPackDescargable (sin GSAP, con licencias)    │ Descarga (interruptor, throttle, firma)      │
                                                       │  /plantillas/{slug}/descargar → archivo firmado│
                                                       └─────────────────────────────────────────────┘
```

## 6. Modelo de datos

Prefijo `site_template_` para no chocar con nada genérico («Template»). Nombres en inglés como el resto de
`app/Models`. **Datos personales: ninguno.** Las únicas referencias a personas son ids de cuentas del
personal (`published_by_user_id`, `imported_by_user_id`, `licenses_reviewed_by_user_id`) para trazabilidad
interna, con `nullOnDelete`.

### 6.1 i18n

Dos idiomas fijos (`es`, `en`; regla de `sitio-publico.md`) → **columnas pareadas `_es` / `_en`**, sin
paquete nuevo (`composer.json` no trae `spatie/laravel-translatable` y agregar dependencias requiere
aprobación). `_es` obligatorio para publicar; `_en` opcional. La versión inglesa de una plantilla existe
solo si sus campos `_en` obligatorios están completos (`SiteTemplate::tieneIngles()`); si no, `/en/templates/{slug}`
da 404 y no se anuncia `hreflang="en"`. Alternativa descartada por ahora: tabla de traducciones (más joins y
riesgo de N+1 para dos idiomas) — ver §17 D11.

### 6.2 Tablas

**`site_template_categories`** (las 8 del catálogo)

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| code | string(40) **unique** | slug del nombre: `alimentos`, `servicios-profesionales`… |
| name_es / name_en | string(60) / string(60) null | |
| sort | unsigned smallint default 0 | orden de secciones en `/plantillas` |
| timestamps | | |

**`site_template_styles`** (los 3 estilos)

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| code | string(32) **unique** | `editorial`, `boutique`, `directo` (lista blanca en la ruta de vista previa) |
| name_es / name_en | string(60) / null | |
| description_es / description_en | string(200) null | |
| sort, is_active | smallint, bool | |
| timestamps | | |

**`site_template_plan_levels`** (los 3 niveles de la biblioteca; **no son los planes del registro**, §17 D7)

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| code | string(32) **unique** | `basico`, `intermedio`, `premium` |
| name_es / name_en | string(60) / null | |
| systems | json | lista; cada valor en el enum PHP `SistemaDePlantilla` (`wordpress`, `woocommerce`, `odoo`, `chatwoot`, `whatsapp`, `invoiceninja`) |
| includes_pos | bool | |
| sort | smallint | |
| timestamps | | |

**`site_templates`** (una fila por rubro)

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| uuid | uuid **unique** | referencia interna (rutas de archivos, nunca el id) |
| slug | string(60) **unique** | = `pack.id` (`cafeteria`). Regex `^[a-z0-9]+(-[a-z0-9]+)*$`. **Inmutable desde la primera publicación** (barrera en el modelo, §8.4): una URL indexada no cambia |
| site_template_category_id | FK restrict | |
| minimum_plan_level_id | FK restrict | |
| layout | string(16) | enum PHP `DisposicionDePlantilla` (service, booking, shop, course, menu, property) |
| design_family | string(32) | `espresso`, `atelier`… (solo informativo) |
| status | string(16) default `draft` | `draft` \| `published` |
| featured | bool default false | portada |
| sort | unsigned smallint default 0 | |
| current_version_id | FK null → `site_template_versions` | la versión que se muestra |
| published_at / published_by_user_id | datetime null / FK null | |
| licenses_reviewed_at / licenses_reviewed_by_user_id | datetime null / FK null | requisito para publicar (§12) |
| name_es / name_en | string(80) / null | |
| summary_es / summary_en | string(200) / null | tarjeta y `og:description` por defecto |
| description_es / description_en | text / null | **texto plano** (párrafos por línea en blanco), nunca HTML |
| cta_es / cta_en | string(60) / null | |
| seo_title_es / seo_title_en | string(70) null | si falta, `name` |
| seo_description_es / seo_description_en | string(170) null | si falta, `summary` |
| tags_es / tags_en | json | lista ≤ 8 de string ≤ 30 |
| requirements_es / requirements_en | json | lista ≤ 6 de string ≤ 200 (p. ej. «Agenda y reservas requieren un módulo adicional…») |
| timestamps | | |

Índices: `unique(slug)`, `unique(uuid)`, `index(status, sort)`, `index(site_template_category_id)`,
`index(featured, status)`.

**`site_template_versions`** (una fila por versión de pack subida)

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| uuid | uuid unique | carpeta en el disco privado |
| site_template_id | FK restrict | |
| version | string(20) | semver del `pack.json` |
| source_sha256 | char(64) | del zip o del árbol importado |
| source_kind | string(16) | `catalog_import` \| `zip_upload` |
| status | string(16) | `processing` \| `ready` \| `rejected` |
| rejection_reason | string(300) null | mensaje técnico sin datos personales |
| pack | json | lo técnico del `pack.json` validado: `brand` (defaults del personalizador, hex validados), `pages`, `modules`, `stages`, `categories`, `items` (forzados a no publicados y sin precio), `systems` (metadatos), `design` (sin `motion`), `schema_version`, `design_version` |
| views_available | json | subconjunto de `editorial, boutique, directo, gestion, atencion, documentos` que pasó la normalización |
| omitted | json | lo que se quitó y por qué (`experience.js` por GSAP, escena three.js, scripts, URLs externas), para mostrarlo en el panel |
| download_path / download_sha256 / download_size | string null / char(64) null / uint null | pack descargable construido por el servidor (§10) |
| imported_by_user_id | FK null | |
| timestamps | | |

Índices: `unique(site_template_id, version)`, `index(site_template_id, status)`. **Inmutable una vez
`ready`** (salvo `download_*`, que se llenan después), igual que `LegalDocument`: un cambio es una versión
nueva.

**`site_template_images`** (imágenes públicas de la landing; las fotos de las vistas previas son artefactos
de la versión, no van acá)

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| site_template_id | FK cascade | |
| site_template_style_id | FK null | miniatura de ese estilo |
| role | string(16) | `cover` \| `thumbnail` \| `gallery` |
| path | string | disco `public`, `plantillas/<sha256>.webp` (nombre por contenido) |
| variants | json | `[{w: 480, path}, {w: 960, path}]` para `srcset` |
| width / height | uint / uint | reales del archivo (los exige `<x-imagen>`) |
| bytes / sha256 | uint / char(64) | |
| alt_es / alt_en | string(150) / null | obligatorio `alt_es` salvo decorativa |
| license | string(16) | `propia` \| `unsplash` \| `ia` \| `otra` |
| credit / credit_url | string(200) null / string(300) null | `credit_url` solo `https://` |
| sort | smallint | |
| timestamps | | |

Índice `index(site_template_id, role, sort)`.

**`site_template_download_stats`** (contador agregado, sin personas)

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| site_template_version_id | FK cascade | |
| day | date | |
| downloads | unsigned int | `upsert` con incremento |

`unique(site_template_version_id, day)`. **No hay columnas de IP, agente ni referer**; un test de esquema lo
fija (§15).

### 6.3 Estados y publicación

- `draft` → `published` solo con la acción **Publicar** (permiso propio, §8.3) y si se cumple la lista de
  la §8.2. `published` → `draft` con **Despublicar** (no borra nada; la URL pasa a 404).
- Una plantilla publicada no se borra (evento `deleting` en el modelo devuelve `false`): se despublica.
  Regla en el **modelo**, no en la policy (`policies.md`: el `Gate::before` de `super_admin` se salta la policy).
- Cambiar la versión vigente de una publicada = acción **Usar esta versión** sobre una versión `ready`;
  cambia `current_version_id` en una transacción.

### 6.4 Correspondencia con `catalog.json` e importación idempotente

Comando: `php artisan plantillas:importar {ruta} [--dry-run] [--solo=slug,slug]`, donde `{ruta}` es la
carpeta `dist/plantillas` **ya extraída por el operador en un directorio temporal** (nunca dentro del repo).
Corre a mano; **no** se agrega al entrypoint (a diferencia de `StudioCatalogSeeder`). Respeta
`configuracion.md` (lee configuración de `config/plantillas.php` con todas sus claves fijadas).

| `catalog.json` | Destino | Regla |
|---|---|---|
| `styles[]` | `site_template_styles` | crea por `code` si falta; **no** pisa nombres editados en el panel |
| `plans{}` | `site_template_plan_levels` | ídem; `systems` validados contra el enum |
| `packs[].category` | `site_template_categories` | crea por `code` = slug del nombre |
| `packs[].id` | `site_templates.slug` | clave de idempotencia de la plantilla |
| `name`, `cta`, `tags`, `requirements` | `name_es`, `cta_es`, `tags_es`, `requirements_es` | **solo al crear**; después manda el panel |
| `featured`, `layout`, `minimum_plan`, `design.family` | columnas homónimas | solo al crear (o mientras la plantilla nunca se publicó) |
| `origin`, `status` | — | se ignoran: todo entra como `draft`; publicar es humano |
| `version` + archivos del pack | `site_template_versions` | ver abajo |
| `brand`, `pages`, `modules`, `stages`, `categories`, `items`, `systems`, `design` | `versions.pack` | validados; `items` forzados a `published:false, price:null`; `design.motion` descartado |
| `design.threejs: true` | `versions.omitted` | «escena 3D omitida» (§17 D8) |
| `schema_version`, `release`, `design_version` | `versions.pack` | trazabilidad |
| — (no existe) | `summary_es`, `description_es`, `seo_*` | se prellenan con un texto **fáctico** armado de los datos («Plantilla web para Cafetería: Inicio, Catálogo, Nosotros, Contacto…») marcado como autogenerado; César lo reescribe antes de publicar |

**Versiones:** por cada pack, la unidad de importación es `downloads/<id>.zip` (trae `pack.json`, vistas,
blueprints y `assets/photos`), procesada por **el mismo** `ProcesarVersionDePlantilla` que usa el panel
(§7.2). Idempotencia por `(slug, version, source_sha256)`:

- misma versión y mismo hash → **no hace nada** (informa «sin cambios»);
- misma versión, hash distinto → **rechaza** ese pack («versión inmutable: sube la versión del pack») y sigue
  con los demás;
- versión nueva → crea la versión; si la plantilla **nunca se publicó**, pasa a ser la vigente; si está
  publicada, queda lista para que alguien elija **Usar esta versión**.

Correr el comando dos veces deja la base igual (mismos conteos y mismos `updated_at`): es el test de
idempotencia (§15). `--dry-run` imprime qué crearía/rechazaría sin escribir.

**Conservación de imágenes y zips:**

- El zip original se guarda tal cual en el disco privado nuevo `plantillas`
  (`storage/app/private/plantillas`, `serve: false`, `throw: true`, como `uploads`) en
  `<template-uuid>/<version-uuid>/origen.zip` con su sha256. **Nunca se sirve**: es evidencia de qué se subió.
- Los artefactos saneados (vistas normalizadas, CSS del pack, fotos re-codificadas, `marca.css`) viven en
  `<template-uuid>/<version-uuid>/vista/`.
- El pack descargable lo **construye el servidor** (§10) en `<template-uuid>/<version-uuid>/descargable.zip`.
- Las imágenes públicas (portada y miniaturas) van al disco `public` con nombre por contenido.
- El directorio del disco `plantillas` debe quedar incluido en los respaldos (`spatie/laravel-backup` ya
  está instalado; el plan verifica que su configuración cubra `storage/app/private/plantillas`).

**Miniaturas:** el zip no trae imágenes de miniatura (solo iframes vivos). Se generan **una vez, fuera de
producción**, con una herramienta de desarrollo en `e2e/` (Playwright: captura 1440×900 de cada
`preview-<estilo>.html` ya saneado, a webp) y se suben/importan como `site_template_images` (§17 D12).
En el contenedor de producción no hay navegador sin cabeza ni debe haberlo.

## 7. Subida segura e inspección del pack

### 7.1 Entrada

- Panel: acción **Subir versión (zip)** en la ficha de la plantilla (o **Nueva plantilla desde zip**).
  `FileUpload` de Filament con `->acceptedFileTypes(['application/zip'])`, tope **15 MB** (por debajo del
  tope temporal de Livewire; los zips por rubro pesan 0,35–1,2 MB). El archivo temporal pasa por
  `AlmacenDeSubidas::preparar()` con un **tipo nuevo** `UploadValidator::PACK_PLANTILLA` (zip por firma
  `PK\x03\x04` + finfo, escaneo con `EscanerDeMalware`), y después por el inspector.
- Imágenes: tipo nuevo `UploadValidator::IMAGEN_PLANTILLA` (png, jpeg, **webp**; hoy el validador no
  reconoce webp: hay que sumar la firma `RIFF….WEBP` + finfo; `ImageReencoder` ya escribe webp). Se
  re-codifican (fuera EXIF), con tope de píxeles existente. Variantes 480/960 en un job
  (`GenerarVariantesDeImagenDePlantilla`, ShouldQueue), como `GenerarVariantesDeLogo`.
- La subida temporal y su vista previa en Filament ya tienen su middleware propio
  (`middleware-del-panel.md`): no se toca. El panel solo es alcanzable por WireGuard.

### 7.2 `InspectorDeZip` (servicio nuevo, `app/Services/Plantillas/`)

Falla cerrado. Nunca usa `ZipArchive::extractTo()`. Lee cada entrada por stream contando los bytes reales
(no confía en los tamaños declarados en la cabecera).

| Control | Límite / regla |
|---|---|
| Apertura | `ZipArchive::RDONLY` + `CHECKCONS`; error → rechazo |
| Cantidad de entradas | ≤ 200 |
| Nombre | sin `/` inicial, sin `\`, sin segmentos `..` o `.`, sin `:`, sin NUL, ≤ 255 bytes, UTF-8 válido; todas bajo un único prefijo `<slug>/` |
| Enlaces simbólicos | atributos externos con `S_IFLNK` → rechazo |
| Cifrado | cualquier entrada cifrada → rechazo |
| Zip anidado | entradas `.zip`/`.gz`/`.7z`… → rechazo |
| Extensiones | lista blanca: `html`, `css`, `json`, `csv`, `md`, `txt`, `webp`, `png`, `jpg`. **Ningún `.js`**: el JavaScript de las vistas lo pone el portal (§9.3) |
| Tamaño | ≤ 15 MB por entrada, ≤ 60 MB descomprimido en total, razón de compresión ≤ 100:1 por entrada |
| GSAP | cualquier entrada cuyo contenido coincida con `/GreenSock|gsap\.com|ScrollTrigger|gsap-core/i` → se omite y se registra en `omitted`; si es un `.html` o `.css`, **rechazo** del pack |
| `pack.json` | obligatorio, ≤ 64 KB, JSON con profundidad acotada, validado contra un esquema PHP (claves y tipos del §4); `id` = prefijo del zip; `version` semver |
| Avisos | `assets/THIRD-PARTY-NOTICES.md` obligatorio (se usa para el aviso de licencias, §10) |

Las entradas aceptadas se escriben con nombres que decide el servidor en un directorio temporal nuevo y se
procesan desde ahí.

### 7.3 Proceso en cola

`ProcesarVersionDePlantilla` (ShouldQueue, `tries=1`, `timeout` acotado, `WithoutOverlapping` por
plantilla): inspecciona → normaliza vistas (§9.2) → re-codifica fotos → escribe artefactos → marca `ready`
o `rejected` con motivo. El panel muestra el estado con sondeo y, si se rechazó, el motivo en texto. Un
fallo deja la versión `rejected` y borra los artefactos a medias (como `AlmacenDeSubidas::descartar`).

## 8. Filament

### 8.1 Recursos

Grupo de navegación **«Sitio»**.

- **`SiteTemplateResource`** («Plantillas»):
  - **Listado:** miniatura, nombre, categoría, estado (insignia con texto, no solo color), destacada, versión
    vigente, actualizada. Filtros por estado y categoría. **Orden por arrastre** con `->reorderable('sort')`
    (Filament ofrece además los botones de mover, alternativa por teclado; verificarlo en el panel —WCAG
    2.2 «arrastrar siempre con alternativa»).
  - **Formulario** en pestañas: *General* (slug —solo lectura una vez publicada—, categoría, nivel mínimo,
    disposición, destacada), *Español*, *English*, *SEO* (contadores de caracteres), *Imágenes* (portada +
    una miniatura por estilo, con `alt` y licencia/crédito), *Licencias* (casilla «revisé los avisos de
    terceros de la versión vigente», que fija `licenses_reviewed_*`).
  - **Gestor de relación «Versiones»:** versión, estado, origen, qué se omitió, fecha; acciones *Subir versión
    (zip)*, *Usar esta versión*, *Vista previa* (abre la vista en sandbox con URL firmada de 10 minutos, §9.4).
  - **Acciones de cabecera:** *Publicar* / *Despublicar* con confirmación; *Publicar* muestra la lista de
    requisitos pendientes en texto si no se cumplen.
- **`SiteTemplateStyleResource`**, **`SiteTemplatePlanLevelResource`**, **`SiteTemplateCategoryResource`**:
  recursos «simples» (solo `index` con edición en modal, `frontend-y-assets.md`: sin páginas crear/editar para
  que el modal sea modal). Sin borrar si hay plantillas que los usan (barrera en el modelo).

Las vistas Blade del panel siguen `blade-livewire-design`. Nada de React dentro de Filament.

### 8.2 Requisitos para publicar (comprobados en el modelo, no en la UI)

`SiteTemplate::publicar(User $quien)` lanza si falta algo; la acción solo lo llama y muestra el mensaje:
`name_es`, `summary_es`, `description_es` no vacíos y **no** marcados como autogenerados; versión vigente
`ready` con al menos la vista `editorial`; portada con `alt_es`; `licenses_reviewed_at` posterior a la
creación de la versión vigente; si se decide en §17 D9, sin violaciones graves de accesibilidad registradas.

### 8.3 Permisos (Shield 4.2, fijado)

- Una **Policy por modelo** en `app/Policies/` (sin policy Filament permite todo). Verificado en
  `vendor/bezhansalleh/filament-shield/src/Concerns/HasEntityTransformers.php`: `resources.manage` de
  `config/filament-shield.php` admite métodos propios por recurso. Para `SiteTemplateResource`:
  `viewAny, view, create, update, delete, reorder, publish`. El nombre exacto del permiso de `publish`
  (esperado `publish_site_template`, nomenclatura v4) se comprueba con `FilamentShield::getResources()` antes
  de escribirlo (`NomenclaturaPermisosShieldTest`, `ConvencionPermisosPanelTest`).
- **Cuidado conocido** (`policies.md`): `shield:generate` borra los métodos propios de las policies. Tras
  cualquier `shield:generate`, revisar el diff de `app/Policies/` y que el test de `publish` siga en verde.
- **Quién puede qué** (recomendación, §17 D5):

| Acción | super_admin | administrator | user |
|---|---|---|---|
| Ver listado y fichas | sí | sí | no |
| Crear, editar textos, imágenes, orden | sí | sí | no |
| Subir versión (zip) / importar | sí | **no** (es código que termina en el apex) | no |
| Publicar / despublicar / usar versión | sí | **no** | no |
| Borrar (solo borradores nunca publicados) | sí | no | no |
| Estilos, niveles, categorías | sí | ver | no |

  `RolesSeeder` asigna a `administrator` lo suyo; `NingunPermisoHuerfanoTest` y `PoliciesCubrenTodoTest`
  siguen en verde.
- **Test candado** (CLAUDE.md del repo): usuario **sin** `view_any_site_template` no ve «Plantillas» en el
  menú **y** recibe 403 en listado y ficha; **con** el permiso sí lo ve; sin `publish` la acción no aparece
  **y** llamarla directamente (Livewire con `postJson` a la ruta real, no `Livewire::test`, que salta el
  middleware — `tests.md`) no cambia el estado. Las reglas de negocio (no borrar publicada, slug inmutable) se
  prueban por **efecto** con `super_admin`.
- Historial: los modelos registran cambios con `spatie/laravel-activitylog` (ya instalado) para saber quién
  publicó o cambió la versión.

### 8.4 Barreras en el modelo

`slug` inmutable si `published_at` alguna vez se fijó; `deleting` devuelve `false` si está publicada o tuvo
alguna publicación; `site_template_versions` inmutable en `ready` (salvo `download_*`); `items` del pack nunca
con precio. Valen vengan del botón, de un comando o de tinker.

## 9. Rutas públicas

### 9.1 Blade SEO (grupo `sitio`, `routes/sitio.php`)

| Ruta | Nombre | Idioma |
|---|---|---|
| `GET /plantillas` | `sitio.plantillas` | es |
| `GET /plantillas/{plantilla}` | `sitio.plantillas.ver` | es |
| `GET /en/templates` | `sitio.en.plantillas` | en |
| `GET /en/templates/{plantilla}` | `sitio.en.plantillas.ver` | en |

- `{plantilla}` con `->where('plantilla', '[a-z0-9]+(?:-[a-z0-9]+)*')`; el **mismo slug** en los dos idiomas
  (§17 D13). Se resuelve solo entre publicadas: un borrador da **404** (no 403: no se confirma que existe).
- Todo detrás de la feature Pennant **`plantillas`** (nace `false` en `config/features.php`): apagada → 404
  (`feature:plantillas`). Se enciende con `php artisan feature plantillas encendida`.
- Cumple `sitio-publico.md` entero: completo sin JavaScript, sin sesión ni cookies, enlaces relativos con
  `Idioma::ruta()`, direcciones absolutas solo desde `Direccion`, colores desde tokens `--hs-*`, un solo
  `<h1>`, skip link, landmarks con nombre.
- **`/plantillas`:** secciones por categoría (`<h2>` por categoría, índice de anclas arriba), tarjetas con
  miniatura (`<x-imagen>` con `width/height`, `srcset` 480/960, `loading="lazy"` salvo la primera fila),
  nombre, resumen y nivel mínimo **por nombre, sin precio**. Sin filtros con JavaScript: la navegación por
  anclas cubre 48 elementos. La versión inglesa lista solo las plantillas con inglés completo; si no hay
  ninguna, dice en texto que por ahora están en español y enlaza a `/plantillas` con `hreflang="es"`.
- **`/plantillas/{slug}`:** `<h1>` nombre, resumen, portada (`prioritaria`: es el LCP), descripción en
  párrafos escapados (`{{ }}`, nunca `{!! !!}`), miniaturas de los 3 estilos, «qué incluye» (páginas,
  módulos), tabla de niveles con los sistemas que habilita cada uno (texto + icono, nunca solo color),
  requisitos, avisos (§10.3), créditos de fotos, y las llamadas: **Personalizar y ver demo** (Inertia, §9.3),
  **Pedir esta plantilla** (`x-sitio.consulta` → `/app/estudio/nuevo` o `/registro`, con el candado L19 dicho
  en texto si está cerrado) y **Descargar pack** solo si el interruptor de descargas está encendido.
- **Portada:** bloque «Plantillas destacadas» (≤ 6, `featured` y publicadas) y enlace en la cabecera. Cambia
  el HTML de la portada → cambia su ETag (ya calculado del HTML).
- **SEO:** `<x-sitio.seo>` gana dos props opcionales: `alternativas` (para pasar idiomas por plantilla:
  `Idioma::alternativas()` hoy solo conoce `PAGINAS_BILINGUES` sin parámetros) y `datos` (JSON-LD extra). En
  el índice: `CollectionPage` + `ItemList`; en el detalle: `CreativeWork` (sin `offers`: no hay precio que
  declarar) + `BreadcrumbList`. Mismo `json_encode` con `JSON_HEX_TAG|JSON_HEX_AMP|JSON_HEX_APOS|JSON_HEX_QUOT`
  y `@cspNonce` (sigue siendo el único `<script>` en línea, y es un dato). `og:image` = portada. Canonical =
  la propia ruta (sin parámetros). `hreflang` es/en + `x-default` solo cuando existe la versión inglesa.
- **Sitemap:** `Sitemap::agregar()` desde un provider con un cierre perezoso que lista las publicadas
  (`lastmod` = mayor entre `published_at` y `updated_at`), la versión `/en/…` solo si tiene inglés. Más
  `/plantillas` y `/en/templates`. Con la feature `plantillas` apagada el cierre no devuelve nada (no se
  anuncian URLs que dan 404). `SitemapTest`.
- **Caché e invalidación:** respuestas con `RespuestaPublica::conEtag()` (ETag del HTML sin nonce; el grupo
  ya pone `public, max-age=300, s-maxage=300`). Los datos se leen con una consulta con eager loading
  (categoría, nivel, imágenes de portada/miniatura, versión) — sin N+1 — y se cachean en Redis bajo
  `plantillas:catalogo:v{n}`; `n` es un contador `plantillas:version` que se incrementa en los eventos
  `saved`/`deleted` de plantillas, versiones, imágenes, estilos, niveles y categorías. Esos mismos eventos
  hacen `Cache::forget('sitio:sitemap')`. Consecuencia aceptada y escrita: un navegador o proxy puede seguir
  mostrando lo anterior hasta 300 s tras despublicar (si en el cutover hay Cloudflare delante, la purga va
  en el runbook del sub-proyecto 5).

### 9.2 Vista previa en sandbox

| Ruta | Nombre |
|---|---|
| `GET /plantillas/{plantilla}/vista/{vista}` | `sitio.plantillas.vista` |
| `GET /plantillas/{plantilla}/vista/{version}/recursos/{archivo}` | `sitio.plantillas.vista.recurso` |
| `GET /plantillas/{plantilla}/borrador/{version}/{vista}` (firmada, 10 min) | `sitio.plantillas.vista.borrador` |

- `{vista}` ∈ lista blanca (`editorial|boutique|directo|gestion|atencion|documentos`) y además en
  `views_available`; `{archivo}` `^[a-z0-9-]+\.(webp|css)$`; `{version}` uuid. Solo publicadas (o borrador con
  firma válida). Contenido en español siempre (se rotula así desde `/en`).
- **No va en el grupo `sitio`**: middleware propio (`AddCspHeaders::class.':'.PoliticaDeVistaPrevia::class`,
  `CabecerasDeEndurecimiento`, caché pública con ETag; los recursos versionados con
  `max-age=31536000, immutable`). Sin sesión.
- **`PoliticaDeVistaPrevia`** (preset nuevo en `app/Support/Csp/`, regla `cabeceras-y-csp.md`):
  `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self' data:;
  connect-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'self'; sandbox allow-scripts`.
  Sin `allow-same-origin`, `allow-forms`, `allow-popups` ni `allow-downloads`: el documento queda en un
  **origen opaco**, sin acceso a cookies ni almacenamiento del portal, y el formulario de demostración no
  puede enviarse. `X-Robots-Tag: noindex`. El iframe del personalizador repite `sandbox="allow-scripts"`.
  **A verificar en navegador** (Chromium, Firefox, WebKit) antes de cerrar la fase: que `'self'` siga
  autorizando `/build/…` y los recursos desde el documento en sandbox, y que `frame-ancestors 'self'` (que
  por especificación desactiva `X-Frame-Options` en esa respuesta) permita el iframe del personalizador. Si
  algún motor no lo hace, el respaldo es declarar el origen de `app.url` explícito en esas directivas.
- **`NormalizadorDeVistaPrevia`** (al importar, no al servir), con `DOMDocument`:
  - quita **todo** `<script>`, atributos `on*`, `javascript:`/`data:` en `href`/`src` (salvo imágenes
    `data:` inofensivas), `<iframe>`, `<object>`, `<embed>`, `<base>`, `<meta http-equiv>`, `<link>` que no sea
    a una hoja del propio pack, toda URL absoluta (`http(s)://`, `//`) en `src`, `href`, `srcset`, `poster` y
    `url()` de CSS;
  - quita `action` y `method` de formularios;
  - extrae el `style="--accent…"` a un `marca.css` por versión generado desde los hex validados
    (`^#[0-9a-f]{6}$`), para no necesitar `'unsafe-inline'`;
  - reescribe rutas relativas a `sitio.plantillas.vista.recurso`;
  - inserta **un** `<script src>` al runtime del portal (§9.3) y una franja visible «Demostración: nada de
    lo que escribas aquí se envía»;
  - deja visibles por defecto los elementos `data-reveal` (sin JS no puede quedar contenido oculto: hoy los
    oculta GSAP).
  La CSP en sandbox es la segunda capa; el normalizador es la primera.

### 9.3 Personalizador (Inertia + React + TS)

**Pantalla exacta:** `/plantillas/{slug}/personalizar` (es) y `/en/templates/{slug}/customize` (en),
página `Sitio/Personalizador`:

- radiogroup **Estilo** (3), radiogroup **Nivel** (3, con lo que habilita cada uno en texto), selector
  **Vista** (sitio web; y gestión/atención/documentos solo si el nivel incluye el sistema correspondiente:
  odoo → gestión, chatwoot → atención, invoiceninja → documentos), **Ancho** (escritorio / tableta / móvil);
- **Marca:** nombre del negocio (≤ 40 caracteres) y dos colores (`<input type="color">` + campo hex con
  etiqueta). El contraste se calcula en el cliente (texto sobre acento y sobre fondo) y, si baja de 4,5:1, se
  dice en texto y se propone el color de texto que sí cumple;
- la vista previa en `<iframe sandbox="allow-scripts" title="Vista previa: …">` con contenedor de proporción
  fija (sin salto de diseño) y skeleton de la altura final mientras carga; región `aria-live` que anuncia
  «Vista cargada: Editorial»;
- panel «Qué incluye» (páginas, módulos, sistemas del nivel, POS, requisitos) y las mismas llamadas de la
  ficha Blade, más «Volver a la ficha».

**Cómo viaja la marca:** por el **fragmento** de la URL del iframe (`#accent=773922&paper=f3ebde&nombre=…`),
que el navegador **no envía al servidor**: ni logs, ni caché, ni datos personales en el backend. El runtime
de la vista (`resources/js/plantillas/vista-previa.js`, entry aislado en `vite.config.js`) escucha
`hashchange`, valida (hex de 6 dígitos, nombre ≤ 40, texto vía `textContent` sobre los elementos de marca
que el normalizador identificó, p. ej. `.wordmark`) y aplica con `style.setProperty()` (CSSOM, no lo bloquea
`style-src`). Estilo, nivel, vista y ancho se reflejan en la query de la página para poder compartir el
enlace, sin visita al servidor en cada cambio (mecanismo exacto de Inertia 3 a confirmar con `search-docs` en
el plan; si no hay uno limpio, `history.replaceState`). La marca **no** va en la query.

**Runtime de la vista sin GSAP:** puerto de `modules/plantillas/src/experience.js` + `system-runtime.js` del
zip a un entry propio del portal (filtros, ficha, diálogos con foco atrapado y `Esc`, menú móvil). Las
entradas con scroll se hacen con `animation-timeline: view()` dentro de `@supports` y
`prefers-reduced-motion: no-preference`, igual que ya se hizo en la landing; si algo necesita JS, **Motion**
(`motion` ^13, ya en `package.json`, MIT). La escena three.js de 10 rubros se omite en esta fase (§17 D8).
Código de terceros portado = se audita (Ley 17.336; el origen es el propio módulo de César).

**Grupo de rutas y bundle:**

- Archivo nuevo `routes/sitio-interactivo.php`, cargado desde `bootstrap/app.php` como `consola.php` y
  `app.php`. Grupo `sitio-interactivo`: `NoncePorPeticion`, `AddCspHeaders` (política del sitio),
  `CabecerasDeEndurecimiento`, `HandleInertiaDelSitio`, `feature:plantillas`. **Sin `web`**: sin sesión,
  cookies ni CSRF (no hay nada que enviar). Verificado en `vendor/inertiajs/inertia-laravel/src/Middleware.php`
  y `ResponseFactory.php`: errores, flash y URL previa se protegen con `hasSession()`, así que Inertia funciona
  sin sesión. Caché: `Cache-Control: no-cache` (Inertia responde HTML o JSON según `X-Inertia`, y no se quiere
  esa variación en cachés compartidas).
- `HandleInertiaDelSitio` (middleware nuevo, **no** el de la consola): `rootView = 'sitio-interactivo'`,
  `share()` enumerado a mano con solo `app.nombre` e `idioma`; sin `auth`, sin Ziggy (los enlaces vienen como
  strings relativos en la Data). La vista raíz carga `sitio.css` (tokens `--hs-*`, misma identidad que la
  landing), el guion clásico `sitio-tema.js` (archivo, sin guion en línea) y el entry
  `resources/js/sitio-interactivo/app.tsx`. `<meta name="robots" content="noindex,follow">` y canonical a la
  ficha Blade: el personalizador no compite en buscadores con su página SEO.
- **Data classes** en `app/Data/Sitio/` (`PersonalizadorData`, `PlantillaResumenData`, `EstiloData`,
  `NivelData`, `VistaDisponibleData`, `EnlacesData`): lo **único** que llega a `Inertia::render`. Tipos
  generados por `npm run types:generate` en el `generated.d.ts` existente (`App.Data.Sitio.*`), nunca a mano;
  `TiposGeneradosAlDiaTest`. Un test del grupo nuevo intercepta `Inertia::render` como
  `PropsDeLaConsolaSonDataTest` y falla si llega algo que no sea `Data`.
- Componentes y convenciones de `inertia-react-design` (sin `dangerouslySetInnerHTML`, sin hex en TSX, foco,
  `Esc`, reduced motion). Una dependencia npm nueva no entra sin auditoría (no se prevé ninguna).

**DECISIÓN PARA CÉSAR (D1) — enmienda mínima a las reglas.** Hoy chocan tres textos: `CLAUDE.md` dice
«Inertia + React sólo en la consola de operador (`/consola`)» (ya desactualizado: `/app` es Inertia),
`sitio-publico.md` limita el JS del sitio a dos entries, y `FronteraDeLaConsolaTest` vigila la frontera.
Propuesta de redacción, a aplicar en `CLAUDE.md` (sección «Restricciones que no se negocian») y en
`.ai/rules/sitio-publico.md` (con `record-rule` para el índice):

> Inertia + React vive en tres lugares: `/consola` (operador), `/app` (cliente autenticado) y las
> **pantallas públicas interactivas** declaradas en `routes/sitio-interactivo.php`. Estas últimas: sin
> sesión, cookies ni CSRF; `noindex` con canonical a su página Blade; props solo por Data classes; política
> del sitio sin excepciones; nunca reemplazan la página SEO (toda URL indexable sigue siendo Blade y
> completa sin JavaScript). La vista previa de una plantilla es un documento en sandbox de origen opaco con
> su propia política (`PoliticaDeVistaPrevia`) y su runtime aislado (`resources/js/plantillas/vista-previa.js`).

`FronteraDeLaConsolaTest` (o uno hermano) pasa a exigir que ninguna ruta del grupo `sitio` renderice
Inertia y que toda ruta de `sitio-interactivo` lleve `noindex`.

### 9.4 Vista previa de borradores desde el panel

La acción *Vista previa* de una versión genera `URL::temporarySignedRoute('sitio.plantillas.vista.borrador',
now()->addMinutes(10), …, absolute: false)` y la ruta exige `signed:relative` (sin depender del host; la
variante relativa se confirma con `search-docs`). Sin sesión: la firma es la autorización. Riesgo aceptado:
quien reciba el enlace ve el borrador 10 minutos.

## 10. Descargas de packs

### 10.1 Construcción del zip (servidor, sin GSAP)

**Ningún zip de los 48 del archivo original se publica tal cual: los 48 redistribuyen GSAP** dentro de
`assets/experience.js`. El pack descargable lo arma `ConstruirPackDescargable` (ShouldQueue) desde los
artefactos ya saneados de la versión:

- incluye: `LEEME.md` (texto del portal, no el del zip), `pack.json` (versión saneada), vistas normalizadas,
  CSS del pack, `marca.css`, el runtime del portal (archivo del build, sin GSAP), blueprints
  (`wordpress/`, `woocommerce/products.csv`, `odoo/`, `chatwoot/`, `invoiceninja/`, `whatsapp/`) y
  `LICENCIAS-DE-TERCEROS.md` generado (Tailwind MIT, daisyUI MIT con su texto, fuentes OFL, créditos de
  fotos, aviso de imágenes IA);
- **excluye** cualquier archivo con firma de GSAP (el inspector ya no los deja entrar), la escena three.js y,
  según §17 D4, las fotos de Unsplash (reemplazadas por un marcador de posición);
- es determinista (orden y fechas fijas) y se guarda con sha256 y tamaño en la versión.
- **Revisión obligatoria de los 48:** antes de encender descargas, `plantillas:auditar-packs` lista por pack
  qué se omitió, qué fotos y licencias lleva y si quedó alguna referencia a `experience.js`. César revisa ese
  informe y marca la casilla de licencias (§8.2). Si alguna vez se quisiera GSAP de vuelta, no es una
  decisión técnica: `sitio-publico.md` y `CLAUDE.md` lo vetan.

### 10.2 Rutas

| Ruta | Middleware | Qué hace |
|---|---|---|
| `GET /plantillas/{plantilla}/descargar` (+ `/en/templates/{plantilla}/download`) | `feature:plantillas`, `feature:plantillas-descargas`, `throttle:plantillas-descarga`, `throttle:plantillas-descarga-global`, `sin-cache`, cabeceras | publicada + versión con `download_path` → suma 1 en `site_template_download_stats` (versión, día) → **302** a la URL firmada |
| `GET /descargas/plantillas/{version}` | `signed:relative` (5 min), `AddCspHeaders:PoliticaDeDescarga`, `sin-cache` | sirve `descargable.zip` desde el disco privado con `Content-Disposition: attachment; filename="hefesto-<slug>-<version>.zip"`, `nosniff` |

- La feature **`plantillas-descargas`** nace `false` y se enciende solo tras §10.1.
- Límites en `AppServiceProvider::definirLimitadoresDelPortal()`: por IP **10/hora**, global **500/hora**
  (valores en `config/plantillas.php`). La IP resuelta depende de `TrustProxies` acotado (`proxies-y-limites-por-ip.md`);
  la clave del limitador vive en Redis solo lo que dura la ventana.
- El salto doble existe para que el archivo no se pueda enlazar directamente sin pasar por el límite y el
  contador, y para que la URL del archivo caduque.
- Registro de descargas: **solo** el conteo por versión y día. Sin IP, agente, referer ni usuario.

### 10.3 Avisos

En la ficha y dentro del zip: «Plantilla de ejemplo en borrador: marcas, productos e imágenes son
ilustrativos; las fotos de terceros tienen su licencia y crédito; las imágenes generadas con IA están
rotuladas; revisa precios, impuestos y textos legales antes de publicar un negocio real». Las 144
combinaciones se presentan como lo que son —48 rubros × 3 tratamientos visuales— y no como 144 diseños hechos
desde cero (el propio `integration/README.md` lo advierte).

## 11. Rendimiento

Presupuesto: **LCP < 2,5 s**, **INP < 200 ms (objetivo 150)**, **CLS < 0,1**.

- Blade: sin JS propio nuevo; portada del detalle como LCP con `fetchpriority="high"` y webp ≤ ~120 KB a
  960 px; tarjetas con `srcset`/`sizes`, `loading="lazy"` salvo la primera fila, dimensiones reales vía
  `<x-imagen>` (falla al compilar si faltan); una consulta con eager loading y caché en Redis.
- Imágenes públicas con nombre por contenido → se propone agregar `/storage/plantillas/*` a la regla de
  estáticos sellados de `docker/caddy/estaticos.caddyfile` (`immutable`), con su caso en `CacheDeEstaticosTest`.
- Personalizador: el iframe se crea una sola vez; cambiar color/nombre es un `hashchange` sin recarga
  (rebotado ~50 ms); cambiar estilo recarga solo el iframe (~100 KB HTML; `fonts.css` y CSS quedan en caché
  inmutable). Contenedor de proporción fija y skeleton: cero CLS. Se mide con `e2e … interaccion`.
- `fonts.css` de los packs pesa 121 KB (fuentes en base64): aceptable dentro de la vista previa, nunca en las
  páginas Blade.

## 12. Accesibilidad (WCAG 2.2 AA)

- Páginas Blade: las de `sitio-publico.md` (skip link, landmarks, un `<h1>`, foco de 2 px, área táctil ≥ 44
  px, contraste medido en claro y oscuro, movimiento solo con `no-preference`). Insignias y niveles con
  texto, nunca solo color. Créditos y avisos legibles.
- Personalizador: radiogroups nativos o con roles correctos y flechas; etiquetas asociadas; errores y avisos
  de contraste en texto con `aria-describedby`; foco visible; nada se abre sin atrapar foco y cerrar con
  `Esc`; `aria-live` educado; respeta `prefers-reduced-motion`.
- Vistas previas: el runtime portado debe mantener diálogos accesibles y menú con teclado. El HTML de las
  vistas lo generó otra herramienta y no está auditado: se corre axe sobre las 3 vistas de cada plantilla
  antes de publicarla (§17 D9).
- Verificación: axe (`wcag2a`→`wcag22aa`) en claro y oscuro, recorrido completo por teclado, capturas 1440 y
  390 px, contraste por píxel. `bypassCSP` en el navegador de pruebas (lección de la consola).

## 13. Seguridad (vectores cubiertos)

| Vector | Dónde | Cobertura |
|---|---|---|
| Zip slip / symlink | subida e importación | `InspectorDeZip`: nombres saneados, sin `extractTo`, rechazo de enlaces y prefijo único |
| Zip bomb | ídem | conteo real de bytes por stream, topes por entrada/total, razón 100:1, máx. 200 entradas, sin zips anidados |
| Archivo malicioso disfrazado | ídem | `UploadValidator` por contenido (firma + finfo), `EscanerDeMalware`, lista blanca de extensiones, ningún `.js` del pack |
| XSS almacenado (HTML del pack) | vista previa | normalizador DOM (primera capa) + CSP `sandbox allow-scripts` en origen opaco, `default-src 'none'`, sin formularios ni popups (segunda capa) |
| XSS en textos del panel | Blade y JSON-LD | todo texto plano escapado con `{{ }}`; descripción sin HTML; JSON-LD con `JSON_HEX_*`; `credit_url` solo `https://` con `rel="noopener nofollow"` |
| XSS en el personalizador | React | sin `dangerouslySetInnerHTML`; marca validada en cliente y aplicada con `textContent`/`setProperty` |
| IDOR / enumeración | rutas públicas | solo publicadas; borradores 404; slug en lista blanca de regex; versiones y archivos por uuid; borrador solo con firma |
| Descarga directa / hotlink | descargas | URL firmada relativa de 5 min tras límite y contador; disco sin `serve`; `attachment` + `nosniff` + `PoliticaDeDescarga` |
| Abuso de ancho de banda | descargas | `throttle` por IP y global; interruptor para apagar sin redeploy |
| SSRF | todo | el servidor nunca descarga nada por URL: importa desde disco local; ningún campo admite URL a buscar |
| Envenenamiento de caché por `Host` | Blade | rutas relativas, `Direccion` desde `app.url`, `Vite::createAssetPathsUsing` existente |
| Cookie/sesión en caché compartida | grupos públicos | sin `web`; `SinCacheCompartidaConCookies` sigue al frente del grupo `sitio` |
| Escalada en el panel | Filament | policies + Shield + barreras en el modelo; importar/publicar solo `super_admin` (D5); panel solo por WireGuard |
| Código de terceros | runtime y CSS del pack | runtime reescrito en el repo y auditado; CSS del pack solo en el sandbox |
| Licencias (Ley 17.336) | zips | sin GSAP; avisos generados; Unsplash según D4; revisión obligatoria antes de encender descargas |

## 14. Ley 21.719

**El módulo no trata datos personales de visitantes.** No hay formularios, cookies, analítica ni sesión en
las rutas nuevas; lo que se escribe en el personalizador queda en el navegador (fragmento de URL, que no llega
al servidor ni a los logs de Caddy); el formulario de demostración de las vistas no puede enviarse (sandbox
sin `allow-forms`); el contador de descargas es agregado por día. La IP solo existe de forma transitoria como
clave del limitador en Redis (interés legítimo de seguridad, se borra al vencer la ventana). Las referencias
a cuentas del personal en auditoría son internas y mínimas. Si el sub-proyecto 4 (asistente) llega a usar
plantillas, ese spec revisa de nuevo la base de licitud.

## 15. Estrategia de pruebas

Pest contra MariaDB, con `tools/dev/test-aislado.sh plantillas` (hay otras sesiones en este checkout).

- **Modelo:** slug inmutable tras publicar, no borrar publicada (por efecto, con `super_admin`), versión
  inmutable en `ready`, `items` sin precio, `publicar()` rechaza cada requisito faltante.
- **Importación:** fixture con un `catalog.json` recortado (2 packs) y zips armados en el test con `ZipArchive`;
  mapeo de cada campo de la §6.4; **correr dos veces = misma base**; hash distinto en misma versión → rechazo;
  no pisa textos editados; `--dry-run` no escribe.
- **Inspector (un caso por control):** `../`, ruta absoluta, `\`, symlink, cifrado, zip anidado, 201
  entradas, razón > 100:1, tamaño real mayor al declarado, extensión `.js`/`.php`, firma de GSAP en `.html` y en
  `.css`, `pack.json` ausente o inválido, falta `THIRD-PARTY-NOTICES.md`.
- **Normalizador:** desaparecen scripts, `on*`, `javascript:`, iframes, `<base>`, URLs externas en
  atributos y en `url()`; `style` de marca pasa a `marca.css`; hex inválido rechazado; `data-reveal` visible.
- **Rutas Blade:** 200 publicada / 404 borrador / 404 con feature apagada; ETag estable y 304; sin
  `Set-Cookie` ni sesión; CSP del sitio; `hreflang` solo con inglés; JSON-LD parseable y con `</script>` en un
  nombre escapado; sitemap con solo publicadas y que se refresca al publicar (`Cache::forget`); índice inglés
  vacío con el aviso.
- **Vista previa:** cabecera con `sandbox allow-scripts` y sin `allow-same-origin`; `X-Robots-Tag: noindex`;
  vista fuera de lista blanca 404; borrador con firma válida 200, vencida 403.
- **Descargas:** feature apagada 404; 429 al pasar el límite; archivo sin firma 403; contador sube; **test de
  esquema: `site_template_download_stats` no tiene columnas tipo ip/agent/referer/user**; el zip construido
  no contiene ninguna firma de GSAP y sí `LICENCIAS-DE-TERCEROS.md`.
- **Inertia público:** props solo `Data`; `share()` sin auth; sin cookie de sesión; `noindex` + canonical a la
  ficha; ninguna ruta del grupo `sitio` renderiza Inertia.
- **Panel (candados):** sin permiso no se ve «Plantillas» ni en el menú y 403; con permiso sí; sin `publish`
  la acción no aparece y su llamada real no publica; `administrator` no sube zips ni publica (si D5 se
  aprueba así); `NingunPermisoHuerfanoTest`, `PoliciesCubrenTodoTest`, `GateBeforeUnicoTest` en verde.
- **Frontend:** Vitest (cálculo de contraste, serialización/validación del fragmento, radiogroups),
  `npm run types:check`, `npm run build`.
- **E2E (Playwright):** `/plantillas` y una ficha **sin JavaScript**; axe claro/oscuro en índice, ficha y
  personalizador; recorrido por teclado del personalizador (incluido `Esc` y devolución de foco); listener de
  `securitypolicyviolation` en el mundo principal: cero violaciones en ficha, personalizador y vista; proyecto
  WebKit acotado; `rendimiento` (LCP/CLS) en índice y ficha; `interaccion` (INP) en el personalizador.

## 16. Plan de entrega (fases chicas, todo detrás de `plantillas` apagada)

| Fase | Entrega | Se puede mergear sola porque |
|---|---|---|
| F0 | Decisiones de la §17 cerradas; enmienda de reglas (D1) en `CLAUDE.md` y `.ai/rules`; features `plantillas` y `plantillas-descargas` en `config/features.php`; `config/plantillas.php` | no hay rutas nuevas |
| F1 | Migraciones (+ SQL en `docs/migraciones/`), modelos con barreras, factories, policies, Shield, recursos Filament de estilos/niveles/categorías y edición básica de plantillas, candados | panel solamente |
| F2 | `UploadValidator` (zip y webp), `InspectorDeZip`, `NormalizadorDeVistaPrevia`, disco `plantillas`, versiones, job, acción *Subir versión*, `plantillas:importar` idempotente | sin superficie pública |
| F3 | Blade `/plantillas` y ficha (es/en), destacadas en portada, cabecera, SEO, sitemap, caché e invalidación, e2e sin JS y axe | feature apagada en producción |
| F4 | Ruta de vista previa en sandbox, `PoliticaDeVistaPrevia`, runtime sin GSAP (entry aislado), vista previa de borradores desde el panel, verificación en los tres motores | ídem |
| F5 | Grupo `sitio-interactivo`, `HandleInertiaDelSitio`, Data classes, tipos, página `Sitio/Personalizador`, e2e | ídem |
| F6 | `ConstruirPackDescargable`, `plantillas:auditar-packs`, rutas de descarga, límites, contador | `plantillas-descargas` apagada |
| F7 | Contenido: capturas de miniaturas (herramienta e2e), importación de las 48, redacción de textos/SEO, traducciones prioritarias, revisión de licencias y a11y; César publica y enciende | operación, no código |

Cada fase cierra con `make test` (o el script aislado), Pint, PHPStan nivel 8, `types:check` cuando toque
frontend, y capturas escritorio/móvil × claro/oscuro cuando toque UI.

## 17. Decisiones abiertas para César

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| D1 | Inertia público | (a) enmienda de §9.3: grupo `sitio-interactivo` sin sesión, noindex; (b) personalizador solo dentro de `/app` (exige cuenta y hoy el registro está cerrado por L19) | **(a)** |
| D2 | Aislamiento de las vistas previas | (a) mismo origen con CSP `sandbox` (origen opaco); (b) subdominio propio para vistas (aislamiento más fuerte, requiere DNS + Caddy) | **(a) ahora**, (b) evaluarlo en el cutover (sub-proyecto 5) |
| D3 | Descargas | (a) públicas anónimas con límite; (b) solo con cuenta en `/app`; (c) sin descargas en este sub-proyecto | **(a)**, con el interruptor apagado hasta terminar §10.1 |
| D4 | Fotos de Unsplash e imágenes IA en los zips descargables | (a) excluir Unsplash del zip (marcador) y mantenerlas en la vista previa con crédito; (b) incluirlas con crédito | **(a)**: la licencia de Unsplash limita revender las fotos sin modificar y compilarlas en un servicio parecido; un zip descargable de plantillas se acerca a eso. Las 3 imágenes IA pueden ir, rotuladas |
| D5 | Quién publica e importa | (a) solo `super_admin`; (b) también `administrator` | **(a)**: un pack es código que termina en el dominio principal |
| D6 | Inglés | (a) publicar en español y traducir primero las destacadas; (b) esperar las 48 traducidas | **(a)** |
| D7 | Niveles de plantilla vs planes del registro | (a) mostrar solo el nombre del nivel y enlazar a `/precios`; (b) mapear cada nivel a un `tier` del registro y mostrar «desde $» | **(a)**: no hay correspondencia verificada entre «básico/intermedio/premium» de la biblioteca y los planes reales, y un precio inventado es peor que ninguno |
| D8 | Escenas three.js (10 rubros) | (a) omitirlas; (b) portarlas con las cuatro guardas del sitio | **(a)** en este sub-proyecto |
| D9 | Accesibilidad de las vistas previas | (a) violaciones graves/críticas de axe bloquean publicar esa plantilla; (b) solo informar | **(a)** |
| D10 | «Pedir esta plantilla» | (a) solo enlace al flujo del Estudio; (b) prellenar el pedido con la plantilla elegida | **(a)**; (b) en un cambio aparte de `/app` |
| D11 | i18n | (a) columnas `_es/_en`; (b) `spatie/laravel-translatable` (dependencia nueva) | **(a)** |
| D12 | Miniaturas | (a) capturadas con herramienta de desarrollo (Playwright) y subidas; (b) subidas a mano una por una | **(a)** |
| D13 | Slug en inglés | (a) mismo slug en los dos idiomas; (b) slug traducido | **(a)**: una sola clave estable, menos redirecciones |

## 18. Riesgos

- **Contenido oculto sin GSAP:** las vistas usan `data-reveal` animado por GSAP; si el CSS del pack las
  oculta de entrada, sin el runtime quedarían invisibles. Mitigado en el normalizador y probado sin JS.
- **Comportamiento del sandbox entre navegadores** (`'self'` y `frame-ancestors` en origen opaco): se
  verifica en F4 en los tres motores antes de seguir; hay respaldo (origen explícito) y alternativa (D2-b).
- **Calidad de las 144 vistas:** HTML generado por otra herramienta, sin revisión visual en navegador real
  según su propio README; puede haber fallos de a11y o de diseño. D9 y la revisión de F7.
- **Licencias:** GSAP (resuelto por exclusión y candado), Unsplash (D4), fuentes OFL y daisyUI MIT
  (avisos generados). Un zip publicado con un archivo indebido es difícil de «despublicar» de quien ya lo bajó.
- **Deriva de reglas:** `CLAUDE.md` ya contradice el código (`/app` es Inertia). Si D1 no se escribe en las
  reglas, el próximo agente «corregirá» el personalizador.
- **`shield:generate` borra `publish()` de la policy:** candado de test y revisión del diff.
- **Caché de 300 s tras despublicar** (y Cloudflare en el cutover): documentado; purga en el runbook del 5.
- **Crecimiento de almacenamiento:** cada versión guarda origen + artefactos + descargable (~3 MB por versión
  por rubro); las versiones viejas no vigentes podrían purgarse en una fase posterior.
- **Alcance:** la tentación de portar `design-engine.js` para «editar el diseño desde el panel» duplica este
  sub-proyecto. Queda fuera (§2).

## 19. Autochequeo del spec (2026-10-10)

- **Placeholders:** sin «TBD». Lo que depende de verificar una API concreta está señalado como tal y con
  la herramienta para hacerlo (`search-docs`, `FilamentShield::getResources()`, navegador): firma relativa de
  URLs, mecanismo de Inertia 3 para actualizar la URL sin visita, nombre exacto del permiso `publish`,
  sandbox entre motores.
- **Contradicciones revisadas:** (1) «Inertia solo en /consola» vs personalizador público → planteado como
  D1 con texto de enmienda, no asumido. (2) «Nada simulado / sin formularios en la landing» → la landing Blade
  no gana formularios; la demostración vive en un documento en sandbox rotulado y que no puede enviar.
  (3) «ETag imposible con `<script @cspNonce>` ejecutable» → el personalizador no usa ETag (`no-cache`) y su
  vista raíz no tiene guion en línea; las Blade siguen con solo JSON-LD. (4) Catálogo del Estudio desde
  archivo vs plantillas desde el panel → aquí la fuente de verdad es la base; el comando solo siembra lo que
  falta y no pisa lo editado. (5) GSAP: se veta en vista previa y en zips, y el inspector lo bloquea.
- **Alcance:** un solo sub-proyecto (plantillas); legales, proyectos, asistente y cutover quedan listados en
  la §3 sin diseño aquí. No se escribe plan de implementación.
- **Ambigüedades resueltas en el texto:** slug igual en es/en (D13); niveles de plantilla ≠ planes del
  registro (D7); descripción en texto plano, no Markdown ni HTML; el comando lee una carpeta extraída en un
  temporal, no el zip de 75 MB entero; miniaturas fuera de producción (D12).
