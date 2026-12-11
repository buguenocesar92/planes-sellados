# Brechas frente a la Especificación Maestra Motor Hefesto v2026.11

Fecha: 2026-11-14. Auditoría de solo lectura contra
`~/Dev/reports/personal/motor-hefesto-especificacion-maestra-v2026.11.md` (versión con el principio 4 y la
sección 3 de Docker Rootless e islas de red). Entidad: Hefesto / KraftDo SpA.

Refs auditados (todos con `git fetch` del 2026-11-14; se leyó el árbol del ref remoto, no el working tree):

| Repo | Ref | Commit |
|---|---|---|
| `hefesto-scaffold` | `origin/develop` | `354c6ee` |
| `infra-contabo` | `origin/main` | `dafe306` |
| `hefesto-portal` | `origin/develop` | `79059b0` |
| `calify-fit-api` | `origin/feature/backend-api` | `f3ba15b` |
| `hefesto-pos` | `origin/main` | `81d6749` |
| `hefesto-lead-finder` | `origin/bugfix/coolify-supabase-integracion` | `7682912` |
| `hefesto-hermes` | ver sección 7 | ver sección 7 |

Límites de esta auditoría: no se abrió ningún `.env`, llave ni archivo sops; no hubo conexión a servidores ni a
contenedores. Todo lo que se afirma sobre producción sale de plantillas y código, no del estado real del VPS.
Las citas son `ruta:línea` del ref indicado. «No verificado» marca lo que no se pudo leer o comprobar.

## Resumen

La spec describe un destino; el código implementa otra regla anterior (monolito Laravel con Blade, Inertia y
MariaDB). Casi todo lo que la spec pide existe como pieza suelta y casi nada está cableado: el núcleo Rust y el
gateway Go están construidos y probados, pero ningún sistema los consume ni los tiene delante.

Lo urgente no es la arquitectura sino tres exposiciones concretas: la consola de operador de lead-finder y la
`/consola` del portal alcanzables desde internet, Odoo entero bajo el comodín público, y todas las bases y
Redis de producción en una red con salida a internet.

Cerrar el mínimo son **35 planes**; la letra completa, entre 56 y 61. Antes de sellar cualquiera hay que
decidir MariaDB frente a PostgreSQL y Blade/Inertia frente a Astro: la spec contradice el `CLAUDE.md` global del
dueño en ambos puntos.

## Tabla maestra

Estado: cumple · parcial · no cumple. Los planes se detallan en 8.2; el detalle y el resto de las citas, en la
sección indicada.

| # | Regla de la spec | Sistema | Estado | Evidencia | Qué falta | Planes |
|---|---|---|---|---|---|---|
| 1 | Reglas una sola vez en Rust (`hefesto-core`) | scaffold `core-rs/` | Parcial | `core-rs/crates/hefesto-chile/src/`, `hefesto-crypto/src/`; nadie lo consume (`docs/superpowers/arquitectura/nucleo-v6.md:7-11`) | Consumidores reales; RUT sigue triplicado en PHP y duplicado en `hefesto-pos: lib/rut.ts:15-31` | N4, cliente POS |
| 2 | Vectores JSON compartidos en CI | scaffold | Parcial | Solo venta: `core-rs/crates/hefesto-chile/tests/vectors/venta.json`, leído por Rust (`core-rs/crates/hefesto-wasm-bindings/tests/paridad_venta.rs:15`) y Node (`core-rs/npm/core-wasm/test/vectores-venta.mjs:7`) | RUT, IVA e índice ciego en JSON; lado PHP; job de paridad | N1, N3 |
| 3 | Sin FFI; PHP nativo contra los mismos vectores | scaffold | Parcial | Sin FFI: cumple (`nucleo-v6.md:457`). PHP contra vectores: no existe | Paquete PHP | N2 |
| 4 | Paquete `hefesto-php`, namespace `Hefesto\Chile` | scaffold | No cumple | No existe; plan en redacción lo llama `hefesto/laravel-nucleo` con `Hefesto\Nucleo\` (plan B, líneas 102, 127) | Renombrar antes de sellar (1.2); conectarlo | N2, N3 |
| 5 | `@hefesto/wasm` | scaffold | Parcial | Se llama `@hefesto/core-wasm`, `private`, sin registro (`core-rs/npm/core-wasm/package.json:2-4`) | Renombre, canal de consumo, usarlo en Astro | N5 |
| 6 | Cliente público Astro + React + Wasm | scaffold (generador) | No cumple | Por omisión `livewire` (`generador/Manifiesto/Manifiesto.php:13`); Astro es preset opcional de SSG | Perfil `motor` | N6b |
| 6 | | pos | No cumple | Next.js + React (`package.json:23-31`; `app/page.tsx:1`), sin Wasm | Migración a Astro (en rama) y Wasm | 2 |
| 6 | | portal | No cumple | Blade público (`routes/sitio.php:39-62`) e Inertia para clientes (`routes/app.php:56-231`) | Reescritura o excepción | 0 o 6-8 |
| 6 | | calify | No verificado | El cliente PWA está en otro repo | — | — |
| 7 | API pública solo `/api/v1/*`, sin estado | calify | Parcial | `routes/api.php:111-157`; con estado (`bootstrap/app.php:121`) | Decidir cookie o token | Decisión |
| 7 | | pos | No cumple | Un RPC `POST /api/pos` (`app/api/pos/route.ts:77-108`) | `/api/v1/sales` + catálogo | Con B1 |
| 7 | | portal | No cumple | `/api` vacío (`routes/api.php:19-21`) | Solo si se migra la cara pública | — |
| 8 | Gateway Go delante de `/api/v1/*` | todos | No cumple | Apagado (`infra-contabo: roles/islas/defaults/main.yml:101`); sin `handle /api/v1/*` | Despliegue por ruta | G3 |
| 9 | Firma HMAC por petición | gateway | Parcial | `gateway-go/internal/auth/hmac.go:115-125`; un secreto único, inservible para navegadores | Clave por sesión, id de clave | G1, G2 |
| 10 | Anti-replay con nonce y timestamp | gateway | Parcial | Ventana ±300 s (`gateway-go/internal/server/server.go:17`); caché en memoria (`hmac.go:35`, `:139-163`); sin nonce | Nonce; estado en Redis | G1 |
| 11 | Límite de tasa distribuido en Redis por IP y `/64` | gateway | No cumple | Clave por IP y `/64`: sí (`gateway-go/internal/ratelimit/ratelimit.go:48-66`). En memoria del proceso (`:22-30`) | Redis | G1 |
| 12 | `/admin` y Odoo solo por VPN o Access, bloqueados en el proxy | infra (portal) | No cumple | `/admin` llega a la app; la corta la app (`infra-contabo: roles/islas/templates/isla.caddy.j2:14-19`) | `rutas_privadas` en Caddy | P1 |
| 12 | | infra (Odoo) | No cumple | Bajo el comodín público (`roles/islas/templates/islas-sitios.caddy.j2:67-72`) | `solo_vpn` o fuera del comodín | P2 |
| 12 | | infra (n8n, Supabase Studio, Coolify, Kuma) | Cumple | `isla.caddy.j2:8-12`; `roles/coolify_prerrequisitos/templates/docker-compose.custom.yml.j2:12-15` | — | — |
| 13 | Backoffice solo en Filament; sin REST ni React administrativos | pos | No cumple | `app/page.tsx:56-62`; `components/operations.tsx:23-26` | Filament o excepción | 0 o 3 |
| 13 | | lead-finder | No cumple | 22 pantallas React y ~95 rutas (`frontend/src/router.tsx:61-83`); pública (`deploy/coolify/docker-compose.yml:17`) | VPN + excepción | P1 (o 4-6) |
| 13 | | portal | No cumple | `/consola` React sin candado de red (`routes/consola.php:158-176`) | Borrarla | 1 |
| 13 | | scaffold, calify | Parcial | CRUD REST genérico sobre recursos Filament (`routes/api.php:45-57` y `:57-69`) | Quitar escrituras | N6b, 1 |
| 14 | `TenantScope` obligatorio, fail-closed | portal | No cumple | Scope local opt-in (`app/Models/Concerns/AcotadoAlTenant.php:27-36`) | Scope global | 1 |
| 14 | | scaffold, calify, pos, lead-finder | No cumple | Sin `tenant_id` | Perfil del generador; excepción donde es mono-tenant | N6a |
| 15 | PostgreSQL con RLS y `SET LOCAL app.current_tenant_id` | portal, calify, scaffold | No cumple | MariaDB (`hefesto-portal: docker-compose.prod.yml:54`; `calify-fit-api: config/database.php:26`; `generador/Manifiesto/Manifiesto.php:17`) | Decisión de motor | N6a, 1, 0 o 3-4 |
| 15 | | pos, lead-finder | No cumple | Postgres sin RLS (`hefesto-pos: db/schema.ts:3-7`; `hefesto-lead-finder: deploy/coolify/supabase-roles.sql:62`) | Excepción razonable | 0 |
| 16 | Dinero en `BIGINT`, sin float | pos | Parcial | Enteros validados (`lib/money.ts:12-24`); float en `lib/advanced.ts:11`, `:24`, `lib/odoo/sales.ts:62`; todo dentro de un JSON en `TEXT` | Normalizar; quitar float | 3 |
| 16 | | lead-finder | No cumple | `Float` (`backend/app/models.py:242`) | Micro-USD | 1 |
| 16 | | portal | Parcial | CLP entero `unsignedInteger`; `decimal` en USD de IA | Menor | 0-1 |
| 17 | Blobs de salud opacos, cifrados en el dispositivo | calify | No cumple | Cifrado en servidor (`app/Models/WeightEntry.php:39`); metadatos en claro (`database/migrations/2026_11_12_100000_create_calify_tables.php:28-29`, `:52-58`) | Blobs de cliente | 1-2 |
| 18 | Colas `pos-critical`, `odoo-sync`, `backoffice-reports` | todos | No cumple | Cero apariciones; hay `default`, `rebuilds`, `high/normal/low` | Definirlas donde apliquen | N6a + portal y calify (bloque Redis) |
| 19 | Claves de Redis con HMAC, sin PII | lead-finder | Parcial | HMAC en correo e IP (`backend/app/core/ratelimit.py:147-178`); residuo en `backend/app/services/cache.py:24-41` | Una clave | Con micro-USD |
| 19 | | portal, calify | No cumple | SHA-1 sin clave (`app/Filament/Pages/Auth/Ingresar.php:223`, `:236`; `hefesto-portal: app/Providers/AppServiceProvider.php:451-540`) | Helper HMAC | R1 + 2 |
| 19 | | pos | No cumple | IP en claro en memoria y en el log (`middleware.ts:85-87`; `lib/auditoria.ts:46`) | Con el worker | 1 |
| 20 | Un único worker dueño de Odoo, con idempotencia | pos | Parcial | Idempotencia sí (`lib/odoo/sales.ts:43-49`); dueño = `Set` en memoria del proceso web (`lib/odoo/sweep.ts:51-67`) | Worker aparte | 1 |
| 21 | Demonio rootless, sin `docker.sock` ni `privileged` | islas | Cumple | `infra-contabo: roles/islas/tasks/isla.yml:272-280` | — | — |
| 21 | | Coolify, borde, kuma, rol POS | No cumple | Docker de root; socket en Traefik (`roles/coolify_prerrequisitos/templates/proxy-compose.yml.j2:27`) | Excepción escrita; POS a isla | C2 |
| 22 | `user` no-root, `read_only`, `cap_drop`, NNP, tmpfs | scaffold, portal, calify | No cumple | `user: "root"` (`docker-compose.prod.yml:43`, `:47`, `:43`) y nada más | Plantilla común | C3, C5, C6 |
| 22 | | lead-finder | Parcial | `x-seguridad` (`docker-compose.prod.yml:23-27`) | tmpfs con opciones | C8 |
| 22 | | pos | No cumple | `docker/docker-compose.yml:2`, `:18` | Todo | C7 |
| 23 | Secretos como archivo de solo lectura | todos | Parcial | Archivo en POS y `anonimizador`; `env_file` en el resto (`infra-contabo: README.md:1693`) | Directorio de secretos por isla | C1 |
| 24 | Cinco redes; datos en red `internal` sin salida a internet | todos | No cumple | Una red plana por compose; ninguna base en red interna (7.9) | Bloque `networks` común | C1, C3, C5-C8 |
| 25 | Fail-closed | gateway | Cumple | `gateway-go/internal/server/server.go:136-144` | — | — |
| 25 | | portal (tenant) | No cumple | Contexto `null` sin membresía (`app/Http/Middleware/ResolverTenantContext.php:31-38`) | Con la fila 14 | — |

Las rutas sin prefijo de repo en una fila son del sistema nombrado en esa fila.

## 1. Núcleo (`hefesto-scaffold`)

### 1.1 Paquete Wasm: nombre y publicación

- **Hoy se llama `@hefesto/core-wasm`**, versión `0.1.0`, `"private": true`, licencia `UNLICENSED`
  (`core-rs/npm/core-wasm/package.json:2-6`). La spec lo nombra `@hefesto/wasm`.
- **No se publica en ningún registro.** Se consume copiando el árbol: el preset `rust-wasm` copia `core-rs/`
  completo al proyecto generado y el `.wasm` se construye ahí con `scripts/build.sh`
  (`presets/rust-wasm/preset.json`, descripción; `docs/superpowers/arquitectura/nucleo-v6.md:7-11`, `:86`).
- **Nadie lo consume todavía.** El frontend Astro del preset no lo declara como dependencia
  (`presets/astro-react/archivos/frontend-astro/package.json`: la única coincidencia de «hefesto» es su propio
  nombre, línea 2) y la app Laravel tampoco (`nucleo-v6.md:8-10`).
- **Superficie expuesta:** RUT, IVA, bóveda y, desde el PR #93, caja y cuadratura de documentos
  (`core-rs/crates/hefesto-wasm-bindings/src/checkout.rs:1-6`). El documento `nucleo-v6.md:42-45` quedó atrás en
  este punto (dice que solo enlaza `rut` e `iva`).
- **Tamaño:** la spec dice 72–80 KB comprimido; el test solo fija un tope de 128 KiB con gzip
  (`nucleo-v6.md:355-356`). Tamaño real: no verificado (no se construyó).

Qué falta para cumplir:

1. Renombrar a `@hefesto/wasm`: `package.json:2`, los nombres `hefesto_core_wasm*` de `exports` y `files`
   (`package.json:12-21`) si se quiere coherencia, `scripts/build.sh`, `README.md`, el comentario de
   `core-rs/crates/hefesto-wasm-bindings/src/lib.rs:2`, la descripción de `presets/rust-wasm/preset.json` y los
   tests que fijan cadenas (`test/contrato.test.mjs`, `tests/Generador/DescripcionesDelNucleoRustTest.php`).
2. Elegir un canal de consumo. No hay registro y la cuenta es de usuario, no organización: en GitHub Packages el
   scope tiene que ser el dueño (`@buguenocesar92/...`), así que `@hefesto/wasm` no cabe ahí. Lo mínimo que
   funciona para un solo ingeniero: `npm pack` en `core-wasm.yml` y subir el `.tgz` como artefacto de release;
   los consumidores (`frontend-astro/`, `hefesto-pos`, `calify-fit`) lo fijan por URL con el hash de integridad
   del lockfile. Dentro de un proyecto generado alcanza con `"@hefesto/wasm": "file:../core-rs/npm/core-wasm"`.
   Si el dueño es dueño del scope `@hefesto` en npmjs: no verificado.
3. Cablearlo en el preset `astro-react` (dependencia, carga en Web Worker, `'wasm-unsafe-eval'` en la CSP).

### 1.2 Paquete PHP: `hefesto-php` y namespace `Hefesto\Chile`

- **No existe en `origin/develop`.** No hay `packages/`, ni `Hefesto\Chile`, ni `hefesto-php`. Lo que hay es
  `App\Helpers\RutHelper` (`app/Helpers/RutHelper.php:11`), usado por `app/Rules/RutValido.php:16` y
  `app/DTOs/PersonaDTO.php:34`, y su gemelo `Hefesto\Shared\RutHelper` en otro repositorio
  (`tools/usar-paquete-compartido.php:191`). El crate declara paridad con ese helper
  (`core-rs/crates/hefesto-chile/src/rut.rs:3-5`) pero ningún test la ejecuta.
- **Hay dos planes en redacción, sin integrar:**
  - `nucleo-vectores-canonicos` (carril A): crea `core-rs/vectores/v1/{rut,iva,sale,dte,blind_index}.json`, 781
    casos, ejecutados por Rust y Wasm (plan, líneas 29 y 88).
  - `laravel-nucleo-v01` (carril B): paquete `hefesto/laravel-nucleo` en `packages/laravel-nucleo/`, PSR-4
    `Hefesto\Nucleo\` (plan, líneas 102 y 127), con clases `Hefesto\Nucleo\Chile\{Rut,Iva,Sale,Breakdown}` y
    `Hefesto\Nucleo\Crypto\{BlindIndex,KeyRing}`. Porta 687 vectores; los 94 de `dte` quedan sin portar
    (plan, línea 22). No se conecta al `composer.json` del scaffold ni viaja al proyecto generado (plan,
    líneas 40 y 1459): eso queda para un tercer plan, `paridad-nucleo-ci`.

Qué hay que renombrar en el plan B para cumplir la spec (antes de sellarlo; después cuesta una ronda entera):

| Hoy en el plan | Para cumplir |
|---|---|
| Directorio `packages/laravel-nucleo/` | `packages/hefesto-php/` |
| `"name": "hefesto/laravel-nucleo"` (línea 102) | `hefesto/hefesto-php` (Composer exige `vendor/nombre`; la spec solo dice `hefesto-php`) |
| PSR-4 `"Hefesto\\Nucleo\\": "src/"` (línea 127) | Dos prefijos: `"Hefesto\\Chile\\": "src/Chile/"` y `"Hefesto\\Crypto\\": "src/Crypto/"`; lo transversal (`NucleoError`, `NucleoException`, `NucleoServiceProvider`) puede quedarse en `Hefesto\\Nucleo\\` |
| `Hefesto\Nucleo\Chile\Rut`, `Iva`, `Sale`, `Breakdown` | `Hefesto\Chile\Rut`, `Iva`, `Sale`, `Breakdown` |
| `Hefesto\Nucleo\Crypto\BlindIndex`, `KeyRing` | `Hefesto\Crypto\BlindIndex`, `KeyRing` |
| Tests que fijan el nombre (líneas 513-515, 620, 637-650, 1410) y el README hermano | Mismas cadenas con el nombre nuevo |
| Regla de exclusión del generador para `packages/laravel-nucleo/` (línea 620) | `packages/hefesto-php/` |

No mapear `Hefesto\\` entero a `src/`: `Hefesto\Shared\` ya pertenece a otro paquete.

Lo que el renombre no resuelve: la spec exige que la API «valide payloads con `hefesto-php`» y que el RUT viva
en un solo lugar. Hoy hay tres implementaciones PHP en camino (`App\Helpers\RutHelper`,
`Hefesto\Shared\RutHelper`, y la del paquete), con cinco divergencias documentadas frente al crate (plan B,
líneas 1443-1450; una devuelve en silencio el dígito verificador de otro número). El plan
`rut-una-sola-implementacion` está nombrado y no existe.

### 1.3 Vectores JSON compartidos en CI

| Dominio | ¿Vector JSON compartido? | ¿Quién lo ejecuta en CI? | Estado |
|---|---|---|---|
| Venta, caja, cuadratura DTE | Sí: `core-rs/crates/hefesto-chile/tests/vectors/venta.json` | Rust nativo (`core-rs/crates/hefesto-wasm-bindings/tests/paridad_venta.rs:15`, job `core-rs.yml:98`) y Wasm en Node (`core-rs/npm/core-wasm/test/vectores-venta.mjs:7`, job `core-wasm.yml:91`) | Parcial: falta PHP |
| RUT, IVA | No: vectores en línea en cada test (`tests/rut.rs`, `tests/iva.rs`, `test/rut.test.mjs`, `test/iva.test.mjs`) | Cada lado los suyos | No cumple |
| Índice ciego | No: en línea en `core-rs/crates/hefesto-crypto/tests/blind_index.rs` | Solo Rust | No cumple |
| Argon2id | No es vector: prueba cruzada `interop_php.sh` | Sí, `core-rs.yml:120-123` | Cumple (por interoperabilidad) |
| AES-256-GCM, bóveda | Vectores fijos en tests de Rust y Node; sin lado PHP (y no lo necesita: el servidor guarda blobs opacos) | Rust y Node | Cumple en lo que aplica |

Falta: integrar el plan A (lleva los vectores a `core-rs/vectores/v1/`), el plan B (PHP los ejecuta) y el job
`paridad-nucleo` que corra los tres en el mismo commit. Hoy la suite del paquete PHP no entraría a CI ni con el
plan B aprobado (plan B, línea 42).

### 1.4 ¿El generador produce la frontera de la spec?

No. Genera un monolito Laravel con landing Blade y panel Filament, sobre MariaDB, y la mitad pública de la spec
es un preset opcional que hoy sirve para otra cosa.

| Pregunta | Evidencia | Veredicto |
|---|---|---|
| Frontend por omisión | `livewire` (`generador/Manifiesto/Manifiesto.php:13`, `:86`; `generador/Consola/ComandoNew.php:123`) | No cumple |
| Base por omisión | `mariadb` (`generador/Manifiesto/Manifiesto.php:17`, `:91`; `ComandoNew.php:57`, `:124`); `postgres` existe como opción «de un MVP que nació en Supabase» (`generador/Manifiesto/Esquema.php:29`) | No cumple |
| Cara pública | Landing Blade en `/` dentro del mismo Laravel (`presets/completo/preset.json`, descripción) | No cumple (la spec pide Astro + React) |
| App Astro + React | Preset `astro-react`, tipo `frontend`, en `frontend-astro/` del mismo repo, para Cloudflare Pages (`presets/astro-react/preset.json`) | Parcial: existe, es opcional |
| Qué consume ese Astro | La «Headless API» en tiempo de compilación (SSG), por VPN o túnel con Service Token + Bearer `read:ssg` (misma descripción). No es una API pública para el navegador del cliente final | No cumple |
| `/api/v1` | `routes/api.php:45-57`: CRUD genérico sobre los recursos de Filament (`AutoFilamentApiController`: `index`, `show`, `store`, `update`, `destroy`), con token de servicio y frontera de red (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:57-113`) | No cumple: es REST para CRUD administrativo, justo lo que la spec prohíbe, aunque hoy no sea público |
| Filament | Panel `admin` en `/admin` (`app/Providers/Filament/AdminPanelProvider.php:51-52`), con candado de red en la aplicación: `headless.vpn_only_admin` activo por omisión (`config/headless.php:29`, `EnsureVpnOrTunnelAccess.php:41-53`) | Parcial: el bloqueo es de la app, no del proxy |
| Consola de operador | Preset `inertia-react`: consola React en `/consola` (`presets/inertia-react/preset.json`; `presets/inertia-react/archivos/routes/consola.php`) | No cumple: la spec prohíbe React para el operador interno |
| Gateway delante de `/api/v1` | Preset opcional `go-gateway` que solo copia el árbol; «no se publica ni se conecta solo» (`presets/go-gateway/preset.json`); ningún compose lo levanta (`nucleo-v6.md:10`) | No cumple |
| `TenantScope` / `tenant_id` | Cero apariciones en `app/` y `config/` | No cumple |
| Colas | `default,rebuilds` (`config/headless.php:66`, `app/Services/HeadlessApi/ProcessRebuildOutbox.php:30`, `nucleo-v6.md:453`) | No cumple (ninguna de las tres de la spec) |

Tests del generador que lo confirman: `tests/Generador/GeneradorEligeFrontendTest.php`,
`tests/Generador/FrontendAstroReactTest.php` y `tests/Generador/CmsAstroContractTest.php` fijan Astro como
frontend elegible y su contrato con el CMS, no como frontera por omisión.

Conflicto de reglas que hay que resolver antes de tocar el generador (decisión del dueño):

- Su `CLAUDE.md` global (2026-09-11) pide tres capas: landing **Blade**, app pública **Inertia + React** y
  paneles Filament, sobre **MariaDB**.
- La spec pide cara pública **Astro + React** contra REST, operador solo en Filament y **PostgreSQL con RLS**.
- El generador implementa la primera regla. La consola `/consola` del preset `inertia-react` es además una
  consola de **operador**, que ninguna de las dos reglas ubica bien.

Lo mínimo para cumplir, sin rehacer el generador: un perfil nuevo (por ejemplo `--perfil=motor`) que fije
`--db=postgres`, `--frontend=astro-react`, `--with-rust-wasm`, `--with-go-gateway`, agregue un grupo de rutas
`/api/v1` de cliente final separado de la Headless API (que pasa a llamarse lo que es: API de construcción del
sitio, privada), un `TenantScope` con migración RLS y las tres colas. El resto del generador no cambia.

## 2. Gateway Go (`gateway-go/`)

### 2.1 Qué hay

| Exigencia de la spec | Qué hay | Evidencia | Estado |
|---|---|---|---|
| Firma HMAC por petición | HMAC-SHA256 sobre `{t}.{MÉTODO}.{RequestURI}.{hex(sha256(cuerpo))}`, comparación en tiempo constante, cuerpo acotado | `gateway-go/internal/auth/hmac.go:115-125` | Cumple, con **un único secreto compartido** para todos los clientes (`gateway-go/internal/config/config.go:32`, `:101-109`) |
| Ventana por timestamp | ±300 s | `gateway-go/internal/server/server.go:17`; `hmac.go:77-84` | Cumple |
| Anti-replay | Caché en memoria `map[string]time.Time`, clave `t:firma`, vida 2 × tolerancia, tope de 100 000 entradas | `hmac.go:25`, `:35`, `:127`, `:139-163` | Parcial |
| Nonce | No existe. La unicidad sale de `t` + firma | `hmac.go:117`, `:127` | No cumple |
| Límite de tasa por IP y `/64` | Cubo de fichas por clave; IPv4 completa o prefijo `/64` | `gateway-go/internal/ratelimit/ratelimit.go:48-66`, `:77-115` | Cumple en la clave |
| Límite **distribuido en Redis** | No. `map[string]*clientLimiter` del proceso; `go.mod` no trae cliente de Redis y ninguna variable `HEFESTO_GW_*` apunta a Redis | `ratelimit.go:22-30`; `gateway-go/internal/config/config.go:29-40` | No cumple |
| Delante de `/api/v1/*` | No está desplegado delante de nada | `nucleo-v6.md:10`, `:617` | No cumple |
| Fallo cerrado | Sin factores no arranca | `server.go:136-144`; `nucleo-v6.md:52` | Cumple |

Confirmado: **el límite de tasa es en memoria por proceso** (`ratelimit.go:27-28`). Dos réplicas duplican la
cuota y un reinicio la borra.

¿El anti-replay sobrevive a un reinicio o a dos réplicas? **No.** El mapa `seen` vive en la estructura `HMAC`
(`hmac.go:35`) y nace vacío en `NewHMAC` (`hmac.go:52`). Tras un reinicio, o contra la otra réplica, una firma
capturada vuelve a valer mientras siga dentro de los ±300 s. El propio documento del núcleo lo reconoce
(`nucleo-v6.md:492`). No se probó con dos instancias.

Dos defectos adicionales, leídos del código:

1. **Falso replay legítimo.** Sin nonce, dos peticiones idénticas (mismo método, URI y cuerpo) firmadas en el
   mismo segundo producen la misma clave `t:firma` y la segunda se rechaza con `ErrReplay` (`hmac.go:127`,
   `:149-151`). Un `GET` repetido por un reintento del cliente cae aquí.
2. **Caché llena = rechazo general.** Con 100 000 firmas vivas, toda petición nueva recibe `ErrReplay`
   (`hmac.go:152-158`). Con un secreto en manos de un cliente abusivo es una denegación de servicio para todos.

### 2.2 Qué falta

- Estado en Redis para las dos cosas: `SET nonce NX EX <2×tolerancia>` para el anti-replay y un contador o cubo
  por clave (script Lua corto o `INCR` + `EXPIRE` por ventana) para la tasa. Un cliente de Redis es la única
  dependencia nueva. Si Redis no responde: rechazar (fail-closed), que es lo que la spec pide.
- La clave de Redis para la tasa no puede llevar la IP en claro (regla «cero PII en nombres de claves»):
  `rl:{hmac(clave_servidor, ip_o_/64)}`.
- Nonce explícito en la cabecera y dentro de la cadena firmada: `t=<unix>,n=<nonce>,v1=<hex>`.
- Identificador de clave en la cabecera (`k=<id>`), para dejar de depender de un secreto único.
- Despliegue: `handle /api/v1/*` en Caddy hacia el gateway (ver sección 3) y su servicio en el compose.

### 2.3 El problema de fondo: quién firma

Hoy el diseño es **máquina a máquina**. El secreto es un archivo en el servidor
(`HEFESTO_GW_HMAC_SECRET_FILE`, `config.go:101-109`) y quien firma tiene que tener el mismo archivo: el
ejemplo del README firma con `openssl` desde una shell (`gateway-go/README.md:47-60`). Los clientes previstos
son el build de Astro, el webhook del CMS, un servicio contra otro. No hay ningún camino para un navegador: un
secreto embebido en el JavaScript o en el Wasm es público para cualquiera que abra las herramientas de
desarrollo (el propio README del Wasm admite que su memoria es legible desde la página, `nucleo-v6.md:484`).

La spec, en cambio, pone el gateway delante de `/api/v1/*`, que es justo lo que llaman los clientes de
navegador (PWA de calify-fit, caja del POS, portal). Con el gateway actual, activar el factor HMAC ahí deja
fuera a todos los navegadores, o tienta a embeber el secreto.

Esquema mínimo coherente con la spec, sin un sistema de identidad nuevo. La identidad sigue siendo la de
Laravel (Sanctum, que ya está); lo único nuevo es una clave de firma efímera por sesión:

1. **Login.** `POST /api/v1/auth/login` pasa por el gateway **sin firma** (lista corta de rutas exentas:
   login, refresh, catálogos públicos), solo con el límite de tasa por IP y `/64`. Laravel autentica como hoy.
2. **Emisión de la clave de sesión.** Laravel genera `sid` (aleatorio, opaco) y `k_s` (32 bytes aleatorios),
   guarda en Redis `gw:sess:{sid}` → `{k_s, user_id, tenant_id}` con TTL igual al de la sesión, y devuelve
   `sid` y `k_s` una sola vez en la respuesta del login, por TLS. Es exactamente una fila de Redis por sesión.
3. **Firma en el cliente.** El navegador guarda `k_s` como `CryptoKey` **no extraíble** de WebCrypto
   (`importKey('raw', …, {name:'HMAC', hash:'SHA-256'}, false, ['sign'])`) en IndexedDB y firma cada petición:
   `X-Hefesto-Gateway-Signature: k=<sid>,t=<unix>,n=<nonce>,v1=<hmac>`, con la misma cadena firmada de hoy
   más el nonce. No hace falta Wasm para esto.
4. **Verificación en el gateway.** Lee `gw:sess:{sid}` de Redis, verifica la firma con `k_s`, comprueba la
   ventana, registra el nonce con `SET NX EX` y aplica la tasa por `sid` además de por IP. Pasa al upstream
   `X-Hefesto-User` y `X-Hefesto-Tenant` (borrando los que traiga el cliente, como ya hace con
   `X-Forwarded-*`, `nucleo-v6.md:406-408`). Sin fila en Redis: 401.
5. **Revocación.** Cerrar sesión borra la fila. Rotar es volver a entrar.
6. **Máquina a máquina.** Sigue como hoy, con `k=<id-de-servicio>` y el secreto en archivo.

Qué da y qué no da, dicho sin adornos: liga cada petición a una sesión, corta la repetición y la manipulación
de método, ruta y cuerpo, y permite revocar y limitar por sesión. **No** protege de un XSS: un script en la
página no puede leer la clave pero sí pedirle firmas mientras la página esté abierta. Y **no** reemplaza a la
autenticación: es integridad y anti-replay encima de ella. Si el dueño considera que eso no justifica la
pieza para clientes de navegador, la alternativa honesta es que el gateway exija solo el token de sesión más
tasa en Redis para navegadores, y reserve HMAC para máquina a máquina; pero eso se aparta de la letra de la
spec («firma HMAC por petición») y es una decisión suya.

## 3. Perímetro privado (`infra-contabo`, `origin/main`)

### 3.1 Qué existe

- **WireGuard propio (`wg0`)** con un `/32` por peer (`roles/wireguard/templates/wg0.conf.j2:3-12`). Es la única
  frontera privada. **Tailscale se retiró** el 2026-09-28 (`docs/inventario-servicios.md:12-14`).
- **Cloudflare Tunnel y Access: no existen** en este repo. No hay `cloudflared` ni validación de
  `Cf-Access-Jwt-Assertion` en ningún proxy. (El scaffold sí trae un `cloudflared` en el preset `astro-react`,
  `presets/astro-react/archivos/cloudflared/config.yml`, pero infra no lo despliega.)
- **Firewall:** deny de entrada y de ruteo (`roles/firewall/tasks/main.yml:42-44`); abiertos a internet solo
  80/tcp, 443/tcp, 443/udp (`group_vars/all/vars.yml:7-10`) y el UDP de WireGuard (`tasks/main.yml:57-61`).
  SSH solo por `wg0` (`tasks/main.yml:65-71`). Los puertos que publique Docker se cortan en `eth0` salvo los
  públicos (`roles/firewall/templates/docker-user.rules.j2:5-9`).
- **Borde:** un Caddy (`vps-ingress`) dueño único de 80/443 (rol `borde`). Confía solo en los rangos de
  Cloudflare como proxy (`roles/borde/templates/global.caddy.j2:10-11`).
- **Mecanismo `solo_vpn` por nombre de host:** el bloque Caddy responde 403 si el par directo no está en la
  subred de la VPN (`roles/islas/templates/isla.caddy.j2:8-12`; `roles/islas/templates/islas-sitios.caddy.j2:17-21`).
  Usa `remote_ip` (par TCP), no `X-Forwarded-For`. Esto **sí** es el «bloqueo en el proxy inverso por interfaz
  VPN» que pide la spec, pero solo para hosts enteros, no para rutas.

### 3.2 Qué publica cada isla a internet

Citas de `group_vars/contabo/vars.yml` salvo indicación.

| Servicio | Host | Qué llega desde internet | Restricción en el proxy | Cumple |
|---|---|---|---|---|
| portal | `hefesto-studio.cl` (`:52`) | **Todas las rutas**, incluidas `/admin`, `/livewire`, `/consola` | Ninguna (`isla.caddy.j2:14-19`). `/admin` lo corta la aplicación (`ADMIN_ALLOWED_CIDRS`, `:63`; `SoloPorWireGuard` en `hefesto-portal`, `app/Providers/Filament/AdminPanelProvider.php:154`) | No: el bloqueo no está en el proxy |
| maquetas | `maquetas.` (`:186`) | Solo `/v/*`; el resto 404 (`islas-sitios.caddy.j2:44-53`) | Por ruta | Sí |
| control / webhooks | `hooks.` (`:103`) | Todo hacia la «puerta» | Filtro `/webhook/*` en otro repo: no verificado | No verificado |
| n8n (editor) | `n8n.` (`:96`) | Nada | `solo_vpn` | Sí |
| Supabase API | `supabase.` (`:174-175`) | Solo rutas `/…/v1/*` (`islas-sitios.caddy.j2:22-29`) | Por ruta | Sí |
| Supabase Studio | `supabase-studio.` (`:177`) | Nada | `solo_vpn` | Sí |
| lead-finder, ordenia | (`:179-180`) | **Todas las rutas**: la consola de operador de lead-finder queda pública | Ninguna | No |
| comodín | `*.hefesto-studio.cl` (`:197`) | Todo hacia Traefik de Coolify (`islas-sitios.caddy.j2:67-72`) | Ninguna | No |
| tenants Odoo (en Coolify) | FQDN bajo el comodín | Odoo entero (`/web`, `/web/database`) si el tenant tiene FQDN | Ninguna en el proxy; `list_db = False` es mitigación de la app (`README.md:857`). Plantilla del tenant en otro repo: no verificado | No |
| Coolify (panel) | sin dominio | Nada: 8000/6001/6002 en la IP de WireGuard (`roles/coolify_prerrequisitos/templates/docker-compose.custom.yml.j2:12-15`) | Interfaz VPN | Sí |
| Uptime Kuma | sin dominio | Nada: IP de WireGuard (`roles/monitoreo/templates/compose.yml.j2:24`) | Interfaz VPN | Sí |
| hermes | sin dominio (`:139-141`) | Nada | — | Sí |
| POS | sin bloque Caddy ni `ports` | Nada, porque **no es desplegable hoy**: `hosts: contabo_isla` no existe en el inventario (`playbooks/hefesto-pos-deploy.yml:3`) y el handler recarga un `caddy` de host que no existe (`roles/hefesto-pos/handlers/main.yml:3-5`) | — | No aplica |
| calify-fit-api | Sin isla en `islas_lista` | No verificado: no aparece en las plantillas leídas | — | No verificado |

Rutas internas de Laravel (`/livewire`, `/horizon`, `/telescope`, `/pulse`): ninguna plantilla las menciona;
quedan alcanzables si la app las registra. No verificado qué registra cada app en producción.

`handle /api/v1/*`: no existe en ninguna plantilla. El gateway `hefesto-gw` está soportado y apagado
(`roles/islas/defaults/main.yml:101`); va delante de **toda** la isla, no de una ruta, y el runbook lo prohíbe
delante del portal (`docs/runbook-v6-doctor-gw.md:30-31`). No verificado que la imagen sea el `gateway-go` del
scaffold.

### 3.3 Respuesta directa

¿Existe hoy la separación de la spec? **A medias.** Lo que es un host entero de administración (n8n, Supabase
Studio, Coolify, Kuma) ya está solo en VPN y bloqueado en el proxy o por interfaz. Lo que comparte host con
algo público **no**: `/admin` del portal llega a la aplicación desde internet y es la aplicación la que
responde 404; Odoo bajo el comodín y la consola de lead-finder quedan públicos enteros.

### 3.4 Qué cambiar

1. `roles/islas/templates/isla.caddy.j2`: campo opcional `rutas_privadas` por isla que responda 403 con
   `not remote_ip <vpn>` para `/admin*`, `/consola*`, `/horizon*`, `/telescope*`, `/pulse*`. `/livewire*` solo
   se puede cerrar si el sitio público no usa Livewire (en el portal, `/verificar-mfa` es Livewire y la usan
   clientes: ahí no se puede sin separar antes).
2. `roles/islas/tasks/validar.yml` y `tests/islas.bats`: validar el campo y probarlo con Caddy real.
3. `group_vars/contabo/vars.yml`: activarlo en `portal`; pasar `leads` a `solo_vpn` (su consola es de operador).
4. Odoo: `solo_vpn` para los tenants, o sacarlos del comodín fijando `tenants_host_dominio_base`
   (`roles/tenants_host/defaults/main.yml:65`) en una zona que el comodín no cubra; bloquear `/web/database*`.
5. `handle /api/v1/*` hacia el gateway con puerto propio (`ISLA_PUERTO_API`) y rehacer el POS como isla de
   `islas_lista`.

Cloudflare Access no hace falta para cumplir: la spec dice «VPN **o** Cloudflare Tunnel + Access», y WireGuard
con `remote_ip` ya es la primera. Validar el JWT de Access en Caddy exige un plugin; es una pieza más que
mantener. Decisión del dueño.

## 4. Persistencia

| Sistema | Base hoy | `tenant_id` | RLS | Dinero | Evidencia | Estado |
|---|---|---|---|---|---|---|
| scaffold (lo que genera) | **MariaDB 11** por omisión; Postgres 17 con `--db=postgres` | No | No | Sin tablas de dinero | `generador/Manifiesto/Manifiesto.php:17`, `:91`; `presets/completo/preset.json` | No cumple |
| `hefesto-portal` | **MariaDB 11** (`.env.example:73`, `docker-compose.prod.yml:54`). Lee un Postgres ajeno (`registry`) con rol de solo lectura (`config/database.php:33-46`) | `tenant_uuid`, no `tenant_id` (`database/migrations/2026_10_02_200000_create_tenant_memberships_table.php:18`) | **Imposible en MariaDB.** El `politicas-rls.sql` es una propuesta para el Postgres de `hefesto-registro`, no del portal (`database/registry/politicas-rls.sql:13`, `:20`); sin `FORCE`, con variable `app.tenant_uuid` (`:100`) | CLP en `unsignedInteger`; `decimal` solo en costos de IA en USD (`2026_10_05_110000_create_logo_generations_table.php:31`) | — | No cumple |
| `calify-fit-api` | **MariaDB 11** (`config/database.php:26`, `docker-compose.prod.yml:51`) | No; aislamiento por `user_id` en la app (`app/Http/Controllers/.../Concerns/ResolvesPatient.php:16-22`) | No | No hay dinero | — | No cumple |
| `hefesto-pos` | **Postgres 16** (`docker/docker-compose.yml:3`), una fila `id='main'` con `payload` **TEXT** (JSON serializado, no JSONB) (`db/schema.ts:3-7`; `app/api/pos/route.ts:44`, `:132`) | No | No | `number` de JS dentro del JSON; línea en milésimas enteras (`lib/money.ts:12-24`), con float residual (`lib/advanced.ts:11`, `:24`; `lib/odoo/sales.ts:62`) | — | No cumple |
| `hefesto-lead-finder` | SQLite por omisión, Postgres de Supabase en Coolify (`backend/app/core/config.py:10`; `deploy/coolify/docker-compose.yml:47`) | No (mono-tenant) | No; el rol es `NOBYPASSRLS` pero dueño de la base (`deploy/coolify/supabase-roles.sql:62`, `:73`) | `Float` en costos de proveedores (`backend/app/models.py:242`); `HINCRBYFLOAT` (`backend/app/services/budget.py:149`) | — | No cumple |

Corrección a la premisa del encargo: en el portal **no hay «RLS escrito sin aplicar» sobre su propia base**. Lo
escrito es para el registro (otro repo). El único punto donde el portal fija el tenant en la sesión de Postgres
es al leer el registro (`app/Registry/PgRegistryReader.php:284-287`). Si esas políticas están aplicadas en el
registro real: no verificado. El test que existe solo comprueba el texto del `.sql`
(`tests/Feature/Registry/PoliticasDelRegistroTest.php:27-70`).

El portal tampoco falla cerrado: `AcotadoAlTenant` es un scope local que hay que acordarse de llamar
(`app/Models/Concerns/AcotadoAlTenant.php:27-36`) y sin membresía el contexto queda `null`
(`app/Http/Middleware/ResolverTenantContext.php:31-38`).

Blobs de salud en calify: la spec pide blobs opacos cifrados en el dispositivo. Hoy son columnas `text` con el
cast `encrypted` de Laravel, es decir, **cifrado en servidor con una clave que el servidor tiene**
(`app/Models/WeightEntry.php:39`, `JournalEntry.php:39`, `PanicEvent.php:37`, `MealRecord.php:39`), con
`steps`, `walk_minutes`, `status`, `source` y la hora de cada evento de pánico en claro
(`database/migrations/2026_11_12_100000_create_calify_tables.php:28-29`, `:52-58`, `:64`, `:73`). No es
zero-knowledge. Existen ramas `feature/codex-sync-opaco` y `feature/codex-consentimiento-salud` sin integrar:
no auditadas aquí.

Costo de cerrar (planes de 6 tareas o menos):

| Sistema | Brecha | Planes | Alcance |
|---|---|---|---|
| scaffold | Postgres + RLS + `TenantScope` como perfil | 1 | `TenantScope` global que lanza sin contexto, middleware `SET LOCAL app.current_tenant_id`, migración con `ENABLE` + `FORCE`, rol de la app sin `BYPASSRLS`, test contra Postgres real. Lo heredan los sistemas nuevos |
| portal | Scope global fail-closed | 1 | Convertir `AcotadoAlTenant` en scope global; test que barra los modelos con `tenant_uuid` |
| portal | Migrar a Postgres con RLS | 3-4 | 35 migraciones con columnas generadas y CHECK propios de MariaDB, datos y despliegue. Solo si el dueño lo decide |
| registro (otro repo) | Aplicar RLS con `FORCE` y renombrar la variable | 1 | Fuera del alcance leído |
| calify | Postgres + RLS por usuario | 1 | Las migraciones ya se declaran portables; RLS por `user_id` (no hay tenant) |
| calify | Blobs opacos de cliente | 1-2 | Depende de `feature/codex-sync-opaco`; mover `steps`, `walk_minutes`, `status`, `source` dentro del blob |
| pos | Normalizar el blob a tablas con `BIGINT` | 1-2 | `sales`, `sale_lines`, `products`…, migración desde el JSON, escritura transaccional |
| pos | Quitar los float | 1 | Stock en milésimas enteras; costo promedio y prorrateo con `allocate` del núcleo |
| lead-finder | Costos en micro-USD `BIGINT` | 1 | Y `HINCRBY` en vez de `HINCRBYFLOAT` |
| lead-finder | `tenant_id` + RLS | 0 o 2 | Es mono-tenant interno: excepción escrita recomendada |

**Decisión a confirmar por el dueño.** Su `CLAUDE.md` global dice «MariaDB (VECTOR nativo donde aplique)» y el
scaffold lo implementa: tres de los cinco sistemas están en MariaDB **por cumplir esa regla**. La spec dice
«PostgreSQL / MariaDB» en el título de la capa, pero exige RLS, que solo existe en PostgreSQL. No se pueden
cumplir las dos. El propio núcleo lo dejó anotado como pendiente del dueño (`nucleo-v6.md:582`). Hasta que se
decida, lo único que conviene hacer en MariaDB es el scope global fail-closed, que sirve en cualquier motor.

Honestidad sobre el POS: es un comercio y una caja. RLS multi-tenant ahí no aporta hoy; una columna `tenant_id`
fija al normalizar deja la puerta abierta sin costo.

## 5. Redis

Ningún sistema tiene las colas `pos-critical`, `odoo-sync` ni `backoffice-reports`: cero apariciones en los
seis repos.

| Sistema | Colas hoy | Claves con dato personal | Evidencia | Qué falta |
|---|---|---|---|---|
| scaffold | `default`, `rebuilds` | `throttle` de Laravel (sha1 sin clave, vendor: no verificado) | `config/headless.php:66`; `nucleo-v6.md:453` | Las tres colas en el perfil nuevo; helper HMAC para claves |
| portal | Solo `default`; sin `config/queue.php` publicado ni Horizon; worker sin `--queue` (`docker-compose.prod.yml:120`) | Unas 20 claves con **SHA-1 sin clave** de IP o correo: `app/Providers/AppServiceProvider.php:451-452`, `:460-461`, `:469`-`:540`; `routes/consola.php:155`; `app/Filament/Pages/Auth/Ingresar.php:223`, `:236`; `app/Http/Controllers/Cuenta/IngresoController.php:47`, `:87`; `ContactoController.php:49`; `RegistroController.php:102`. Ya correctas con HMAC: `AppServiceProvider.php:529`, `:531`; `app/Support/Seguridad/LlaveDeConexion.php:32` | — | `backoffice-reports` para los jobs de generación; reemplazo mecánico con el helper que ya existe |
| calify | `rebuilds` sin consumidor (worker sin `--queue`, `docker-compose.prod.yml:90`, `docker/supervisord.conf:14`) | `sha1(ip)` y `sha1(email)` (`app/Filament/Pages/Auth/Ingresar.php:223`, `:236`); `md5(dirección)` (`app/Support/Geocoder.php:84`, `:101`); id de usuario en claro en MFA (`app/Livewire/VerificarMfa.php:87`, `:183`, `:233`). Sesión en base con `ip_address` en claro | — | `config/queue.php`, `--queue`, helper HMAC |
| pos | **No usa Redis.** Límite de tasa en un `Map` en memoria con la IP en claro (`middleware.ts:85-87`, `:133`, `:152`); IP en claro en el log (`lib/auditoria.ts:46`) | — | — | `pos-critical` y `odoo-sync`, o excepción escrita (ver abajo) |
| lead-finder | `high`, `normal`, `low` (`backend/app/worker.py:46`, `:60-69`) | Correo e IP **ya van con HMAC** por propósito (`backend/app/core/ratelimit.py:147-178`; `backend/app/core/crypto.py:105-139`). Residuo: el texto de búsqueda en claro en la clave de caché (`backend/app/services/cache.py:24-41`) | — | Hashear esa clave; mapear nombres de colas o documentar que no aplican |
| gateway | No usa Redis | — | `gateway-go/internal/ratelimit/ratelimit.go:22-30` | Sección 2.2 |

Dos observaciones:

- `Ingresar.php:223` y `:236` son el mismo archivo en portal y calify: viene del molde del scaffold. Se arregla
  una vez en el origen (scaffold o `hefesto-laravel-shared`) y se propaga.
- SHA-1 sin clave no es «en claro», pero no cumple «hasheadas con HMAC»: el espacio de IPv4 se recorre entero en
  segundos y un correo sale por diccionario.

Odoo en el POS: la sincronización corre dentro del proceso web (`app/api/pos/route.ts:145`;
`instrumentation.ts:6-10`; `lib/odoo/sweep.ts:140-158`) y el «dueño único» es un `Set` en memoria
(`lib/odoo/sweep.ts:51-67`): vale con un solo proceso Node. La idempotencia sí existe, por buscar antes de crear
(`lib/odoo/sales.ts:43-49`, `:71`; `lib/odoo/payments.ts:70`, `:89`; `lib/odoo/stock.ts:43`, `:144`), y no es
atómica. Que Odoo tenga una restricción `UNIQUE`: no verificado. Con una instancia, una tabla de pendientes con
`FOR UPDATE SKIP LOCKED` y un proceso worker aparte cumple el objetivo de la spec sin Redis; adoptar Redis solo
para llamarle `odoo-sync` a la cola es una pieza más. Decisión del dueño.

## 6. Backoffice servido por REST o React

| # | Sistema | Caso | Evidencia | Protección hoy | Corrección |
|---|---|---|---|---|---|
| B1 | pos | **Toda la administración es React + un RPC**: productos, inventario, caja, clientes, ventas, Odoo, configuración, proveedores, compras, devoluciones, reportes | `app/page.tsx:56-62`; `components/operations.tsx:23-26`; `POST /api/pos` (`app/api/pos/route.ts:77-108`); acciones en `lib/pos.ts:191-200` y `lib/advanced.ts:21-28` | Un Bearer compartido, sin roles (`SECURITY.md:22-44`), inyectado con una extensión del navegador (`docs/runbook-piloto.md:176`) | Mover catálogo, caja, compras, reportes y configuración a Filament; dejar en `/api/v1` solo crear venta y leer catálogo. O excepción escrita «piloto de un actor tras VPN» |
| B2 | pos | `GET /api/pos` devuelve el estado completo, con RUT, correo y crédito de clientes | `app/api/pos/route.ts:57-75` | El mismo Bearer | Igual que B1; mientras tanto, solo por VPN |
| B3 | lead-finder | **Todo el sistema es consola de operador React + ~95 rutas REST**: usuarios, auditoría, campañas, supresiones, retención, exportaciones | `frontend/src/router.tsx:61-83`; `backend/app/api/__init__.py:30-49` | Sesión en Redis, TOTP, roles (`backend/app/api/auth.py:92-150`). **Publicada por FQDN sin VPN** (`deploy/coolify/docker-compose.yml:17`, `:98`) | Dejarla tras VPN (`solo_vpn`) con excepción escrita. Portar 22 pantallas a Filament serían 4-6 planes y no elimina el REST interno contra Python |
| B4 | portal | Consola de operador Inertia + React en `/consola`, **sin** `SoloPorWireGuard` | `routes/consola.php:158-176`; `app/Http/Controllers/Consola/EscritorioController.php:56`; `EventosController.php:67` | auth + MFA + Gate; alcanzable desde internet | Borrarla: Filament ya tiene `app/Filament/Pages/Escritorio.php` y `ActivityResource.php`. Parche de una línea mientras tanto: `SoloPorWireGuard` en el grupo |
| B5 | scaffold | CRUD REST genérico sobre recursos de Filament (`store`, `update`, `destroy`) | `routes/api.php:45-57` | Red (VPN o Service Token) + `HeadlessApiToken` con scope (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:57-113`) | Quitar las escrituras o dejarlas como excepción escrita; es el molde, así que se hereda |
| B6 | calify | El mismo CRUD heredado del scaffold | `routes/api.php:57-69` | Igual; mitigado porque `allowed_resources => []` (`config/headless.php:49`) | Igual que B5 |
| B7 | scaffold | Preset `inertia-react`: consola de operador React en `/consola` | `presets/inertia-react/preset.json`; `presets/inertia-react/archivos/routes/consola.php` | auth + MFA + throttle | Retirar el preset o marcarlo fuera de la spec; es el origen de B4 |
| B8 | scaffold, calify | `/api/onboarding/*` del panel por REST, fuera de `/v1` | `routes/api.php:26-33` (scaffold); `routes/api.php:37-44` (calify) | Sesión web + MFA | Menor: acción Livewire |
| B9 | calify, scaffold | `/api/health/ready`, `/api/observability/metrics` | `routes/api.php:80-90` (calify) | VPN + token | Excepción escrita (operación, no CRUD) |

Lo que **sí** cumple: `/admin` de portal y calify es Filament + Livewire con candado de red y MFA
(`hefesto-portal: app/Providers/Filament/AdminPanelProvider.php:47`, `:154`;
`calify-fit-api: app/Providers/Filament/AdminPanelProvider.php:52-53`, `:213`, `:252`). La API de cliente final
de calify está bien ubicada en `/api/v1` (`routes/api.php:111-157`), aunque es **con estado** (cookie y CSRF de
Sanctum, `bootstrap/app.php:121`) y la spec dice «sin estado».

Fuera de la letra pero no backoffice: la cara de cliente del portal es Inertia + React con sesión (`routes/app.php:56-231`)
y la pública es Blade (`routes/sitio.php:39-62`), no Astro + REST. Reescribirla son 6-8 planes; no se recomienda
para un solo ingeniero sin una razón de negocio.

## 7. Contenedores e islas de red

Ningún repo cumple la sección 3 de la spec completa. Lo que sí vale en los siete: **ningún compose monta
`docker.sock` ni usa `privileged` ni `network_mode`**, con la excepción de Coolify (7.2). El demonio rootless
solo se puede afirmar desde `infra-contabo`; desde los repos de aplicación consta en comentarios y workflows
(`unix:///run/user/*/docker.sock`), no verificado en el servidor.

Columnas: U = `user` no-root explícito · RO = `read_only: true` · CD = `cap_drop: ["ALL"]` ·
NNP = `no-new-privileges` · TM = tmpfs con `noexec,nosuid,nodev` · «env» = variable plana o `env_file`.

### 7.1 El modelo de «islas rootless» de `infra-contabo` frente a las cinco redes

Qué es una isla aquí: un usuario Unix `isla-<slug>` sin login ni grupo `docker` (`roles/islas/tasks/isla.yml:22-32`),
con subuid propios (`:42-51`) y **su propio `dockerd` rootless** (`:272-280`), red por slirp4netns
(`roles/islas/templates/docker-isla.conf.j2:4-6`) y tope de recursos por slice (`isla.yml:66-74`). Un runner de
GitHub ejecuta `docker compose` contra el socket de la isla (`README.md:1400`, `:1684-1692`). El compose publica
un único puerto en `172.31.251.1`, la IP del puente `br-islas`, que es una red `--internal` del Docker de root
(`roles/islas/tasks/main.yml:112-117`); el Caddy del borde entra por ahí (`roles/borde/templates/compose.yml.j2:28`).
El tráfico isla→isla pasa por una lista de permitidos por uid y puerto
(`roles/firewall/templates/islas-salida.rules.j2:9-23`).

Lo que aísla: una isla de otra, del host y de Coolify (demonio, espacio de red, uid y cgroup separados). Es
**más fuerte** que la spec entre sistemas.

Lo que no aísla: **el interior de la isla.** El contrato solo regula `ports:` y deja Redis, base y workers en
«la red del compose» (`README.md:1690-1691`). Ningún rol valida redes ni endurecimiento del compose, y los
vigías del host no ven los contenedores de las islas (`README.md:1675`). La salida a internet se filtra por el
uid de la isla entera (`islas-salida.rules.j2:28-37`): bloquea el host y las redes privadas, **deja salir a
internet**. El host no puede distinguir la base de la app porque todo lleva el mismo uid; una base solo queda
sin salida si su compose declara `internal: true`.

| Red de la spec | Qué hay hoy | Dónde difiere |
|---|---|---|
| `net-public-edge` | Red `borde` de `vps-ingress` (`roles/borde/templates/compose.yml.j2:26`, `:34`) | El proxy está además en `islas` y en `coolify`. No hay Astro. El gateway Go es opcional, está apagado y viviría dentro de la isla, no en el borde |
| `net-api-core` | Nada | Lo más parecido es `br-islas` (interna, solo borde → puerto publicado). Dentro de la isla, gateway y app compartirían la red por omisión: Astro o cualquier servicio de la isla puede saltarse el gateway |
| `net-private-admin` | Nada como red | Es control lógico: `remote_ip` en Caddy por host (`roles/islas/templates/isla.caddy.j2:8-11`), CIDR en la app y panel de Coolify en la IP de WireGuard. Filament vive en el mismo contenedor que la app pública. Odoo corre en Coolify, sobre Docker de root |
| `net-data-vault` | No definida en este repo. Única evidencia: una red `datos` en la isla `control` (`README.md:1617`) | Aun ahí, Postgres se expone a la isla `portal` por un proxy en `172.31.251.1:18004` (`group_vars/contabo/vars.yml:98-101`). El POS tiene una red llamada `internal` que no lo es |
| `net-workers` | Nada | Los workers comparten la red del compose |

Conclusión: «una red por isla» **no** equivale a las cinco redes. Cubre el aislamiento entre sistemas, no la
segmentación dentro de cada sistema, que es lo que la sección 3.2 de la spec pide. El remedio va en el compose
de cada aplicación, no en el rol.

### 7.2 `infra-contabo` (`origin/main`)

| Servicio (archivo:línea) | Rootless | U | RO | CD | NNP | TM | Secretos | Redes · ¿interna? | Puertos al host | Falta |
|---|---|---|---|---|---|---|---|---|---|---|
| borde · `ingress` (`roles/borde/templates/compose.yml.j2:4-31`) | No (Docker de root) | No | No | Sí, más `NET_BIND_SERVICE` | Sí | No | Certificados en directorio `:ro` | `borde`, `islas` (interna), `coolify` | **0.0.0.0**: 80, 443, 443/udp | `read_only` + tmpfs; excepción escrita por 80/443 y la capacidad |
| monitoreo · `uptime-kuma` (`roles/monitoreo/templates/compose.yml.j2:8-26`) | No | Sí | Sí | Sí | Sí | Parcial (`/tmp` sin opciones) | Ninguno | Por omisión · no | IP de WireGuard | Opciones del tmpfs |
| Coolify · `coolify` (`roles/coolify_prerrequisitos/templates/docker-compose.custom.yml.j2:11-18`) | No | No verificado | No verificado | No verificado | No verificado | No verificado | No verificado | `coolify` · no | IP de WireGuard: 8000, 6001, 6002 | Ver nota |
| Coolify · `coolify-proxy` (`roles/coolify_prerrequisitos/templates/proxy-compose.yml.j2:11-44`) | No | No | No | No | No | No | — | `coolify` · no | — | **Monta `docker.sock` `:ro` (`:27`)** |
| Coolify · `coolify-sentinel` (no definido aquí; `README.md:243`) | No | No verificado | — | — | — | — | — | — | — | **Monta `docker.sock` y PID del host** |
| POS · `postgres` (`roles/hefesto-pos/templates/docker-compose.yml.j2:2-19`) | **No**: usa el Docker de root (`roles/hefesto-pos/meta/main.yml:5-8`) | No | No | No | No | No | Archivo (`:11`) | `internal`, **que no lo es** (`:69-71`) | Ninguno | Todo; la base tiene salida a internet |
| POS · `hefesto-pos` (`:21-63`) | No | No | Sí | Sí | Sí | Parcial (falta `noexec`, `:29`) | Archivos, más `DATABASE_URL` plana con la clave (`:42`) | `internal`, `edge` · no | Ninguno | `user`, `noexec`, clave por archivo, ser isla |
| rol `n8n` (`roles/n8n/templates/docker-compose.yml.j2:5-62`) | No verificado | Sí `1000:1000` | Sí | Sí | Sí | Parcial (falta `noexec`, `:11`) | Archivo `0640` (`roles/n8n/tasks/secretos.yml:18-24`) | `islas-edge` · no | Ninguno | Es código huérfano: no está en `playbooks/site.yml` y su `compose up` iría al Docker de root (`roles/n8n/tasks/compose.yml:35-40`). Borrar o corregir |
| plantilla `hefesto-gw` (`docs/plantillas/isla/hefesto-gw.compose.yml:7-26`) | Sí | No | Sí | Sí | Sí | No | Hash del token en variable plana (`:21`) | Por omisión · no | `ISLA_BIND_IP:ISLA_PUERTO` | `user`, tmpfs, redes edge + api, hash por archivo |
| plantilla `x-seguridad` (`docs/plantillas/servicio-seguro.yml:13-24`) | — | No | Sí | Sí | Sí | Parcial | — | — | — | Es el germen de la plantilla común: completarla |
| isla `portal` | Sí (`group_vars/contabo/vars.yml:48-51`) | Ver 7.4 | | | | | `env_file` de `app.env` (`README.md:1693`) | Ver 7.4 | `172.31.251.1:18001` | Ver 7.4 |
| isla `control` (repo `hefesto-registro`) | Sí (`vars.yml:91-102`) | No verificado | | | | | `env_file` | `datos` interna para la base; resto no verificado | `172.31.251.1`: 18002-18005 | Repo no auditado |
| tenants en Coolify (WordPress, Odoo, Chatwoot) | No | No verificado | | | | | No verificado | No verificado | Por Traefik | Plantillas en otro repo |

Docker de root: sin `userns-remap`, con `icc: false` y `no-new-privileges` global apagado
(`roles/docker/defaults/main.yml:1-4`, `:10`, `:22`).

**Coolify es incompatible con la regla por diseño**: corre sobre Docker de root, Traefik monta el socket y
Sentinel monta socket y PID del host. No se puede pasar a rootless. Hoy despliega los MVP (`leads`, `ordenia`,
el comodín), Supabase y los tenants de clientes (`group_vars/contabo/vars.yml:172-197`;
`docs/lista-produccion-hefesto.md:100-102`). Tiene controles compensatorios (panel solo por VPN, vigías, lista
de contenedores permitidos). Lo sensato es una **excepción escrita**, no una migración. Queda una decisión: la
spec pone Odoo en `net-private-admin` y hoy es un tenant de Coolify.

### 7.3 `hefesto-scaffold` (`origin/develop`)

`docker-compose.prod.yml` (lo que hereda cada sistema generado):

| Servicio | U | RO | CD | NNP | TM | Secretos | Red | Puerto | Falta |
|---|---|---|---|---|---|---|---|---|---|
| `app` (`:72`, ancla `:28`) | **No: `user: "root"` (`:43`)**, baja con su-exec en el entrypoint | No | No | No | No | `env_file` (`:45`) + env; secreto de build sí (`:37`) | Por omisión | `${ISLA_BIND_IP}:${ISLA_PUERTO}` (`:77`) | Todo |
| `worker` (`:88`), `scheduler` (`:104`) | Ídem | No | No | No | No | Ídem | Por omisión | — | Todo |
| `db` (`:118`) | No | No | No | No | No | env (`:127-128`) | Por omisión | — | Todo; **con salida a internet** |
| `redis` (`:142`) | No | No | No | No | No | env (`:150`) | Por omisión | — | Todo; **con salida a internet** |

`docker-compose.yml` (desarrollo): `user: "1000:1000"` en `app` y `worker` (`:8`, `:61`); una red bridge plana
`scaffold_network` (`:143-145`); puertos en `127.0.0.1` (`:27`, `:120`); `db` (`:98`) y `redis` (`:133`) sin
endurecer.

Presets:

| Servicio (archivo) | U | RO | CD | NNP | TM | Secretos | Falta |
|---|---|---|---|---|---|---|---|
| `automation` (`presets/python-fastapi/archivos/services/automation/docker-compose.yml:2`) | Solo `USER nobody` en el Dockerfile (`:11`) | Sí (`:20`) | No | Sí (`:23`) | Parcial (`:21`) | env `AEGIS_API_TOKEN` (`:7`) | `cap_drop`, `user`, opciones de tmpfs, secreto por archivo |
| `redis` del mismo preset (`:26`) | No | Sí (`:34`) | No | No | Parcial (`:35`) | — | `user`, `cap_drop`, NNP |
| `tailscale` (`presets/astro-react/archivos/docker-compose.tunnel.yml:27`) | No | No | No | No | No | env `TS_AUTHKEY` (`:32`) | Todo |
| `cloudflared` (mismo archivo, `:42`) | No | No | No | No | No | Archivo `:ro` (`:47`), sí | Endurecimiento |
| `tailscale` y `cloudflared` de `presets/terreno/archivos/docker-compose.tunnel.yml` (`:16`, `:31`) | No | No | No | No | No | env (`:21`, `:36`); imágenes `:stable` y `:latest` (`:17`, `:32`) | Todo, y fijar versión |

Dockerfiles: todos terminan en usuario no-root (`Dockerfile:276` `www-data`; `docker/base/php-runtime:22`;
`docker/base/data-runtime:28`; `docker/base/kernel-build:30`; `gateway-go/Dockerfile:15` `nonroot`; preset
`automation:11` `nobody`). Imágenes fijadas por digest salvo `composer:2` (`Dockerfile:8`), `node:26-alpine`
(`Dockerfile:99`) y la del preset `automation` (`:1`). `tools/aplicar-motor-db.php:107`, `:166` genera el
servicio Postgres del compose: es otra plantilla que endurecer (no se leyó completa).

Redes: una sola por compose. Faltan las cinco. Ningún compose incluye el gateway ni Astro.

Nudo técnico: `user: root` + su-exec es incompatible con `cap_drop: ALL` (necesita `SETUID`, `SETGID`, `CHOWN`).
Hay que sacar el `chown` de `storage/` del entrypoint y llevarlo al rol de islas.

### 7.4 `hefesto-portal` (`origin/develop`, `docker-compose.prod.yml`)

| Servicio | U | RO | CD | NNP | TM | Secretos | Redes | Puerto | Falta |
|---|---|---|---|---|---|---|---|---|---|
| `app` (`:102`) | No: root (`:47`) | No | No | No | No | `env_file` (`:49`) + env | Por omisión, `asistente`, `antivirus` (`:91-94`) | `${ISLA_BIND_IP}` (`:107`) | Todo |
| `worker` (`:118`), `scheduler` (`:133`) | Ídem | No | No | No | No | Ídem | Ídem | — | Todo |
| `anonimizador` (`:149`) | Sí `10001` (`:160`) | Sí (`:157`) | Sí (`:161`) | Sí (`:163`) | Sí (`:159`) | Secret + `_FILE` (`:165-167`) | `asistente`, **interna** (`:252-253`) | — | **Cumple todo: es el modelo a copiar** |
| `clamav` (`:185`) | No | No | No | No | No | — | `antivirus` (interna, `:255-256`) + por omisión | — | Endurecimiento |
| `db` (`:204`) | No | No | No | No | No | env (`:213-214`) | Por omisión | — | Todo; **con salida a internet** |
| `redis` (`:227`) | No | No | No | No | No | env (`:235`) | Por omisión | — | Todo; **con salida a internet** |

`Dockerfile`: FrankenPHP 1.13.2 (`:155`) sin digest y **sin `USER` final** (la imagen queda en root).
Desarrollo: claves literales de prueba en el compose (`docker-compose.yml:46`, `:56`, `:146`), bridge plana
(`:224-226`), puertos en `127.0.0.1`.

### 7.5 `calify-fit-api` (`origin/feature/backend-api`)

Es copia del scaffold: misma tabla que 7.3. `app` (`docker-compose.prod.yml:72`), `worker` (`:88`), `scheduler`
(`:103`), `db` (`:117`), `redis` (`:141`); `user: "root"` (`:43`); `env_file` (`:45`); puerto (`:77`); claves
en env (`:126-127`, `:149`); una sola red por omisión. `Dockerfile`: FrankenPHP 1.13.4 (`:151`) sin digest,
`USER www-data` (`:271`). La base que guardará datos de salud comparte red con la app publicada y tiene salida
a internet.

### 7.6 `hefesto-pos` (`origin/main`, `docker/docker-compose.yml`)

| Servicio | U | RO | CD | NNP | TM | Secretos | Redes | Puerto | Falta |
|---|---|---|---|---|---|---|---|---|---|
| `postgres` (`:2`) | No | No | No | No | No | `POSTGRES_PASSWORD_FILE` (`:8`), sí | `internal` (`:16`) | — | Endurecimiento; `internal: true` |
| `hefesto-pos` (`:18`) | Solo `USER hefesto` en el Dockerfile (`:47`) | No | No | No | No | `_FILE` y secrets (`:39-44`), pero `DATABASE_URL` en env (`:29`) | `internal`, `edge` (`:45`) | Ninguno | Endurecimiento; `user` explícito |

- La red `internal` **no declara `internal: true`** (`:50-52`): Postgres tiene salida a internet.
- Posible defecto: `DATABASE_URL` (`:29`) contiene `$(cat /run/secrets/postgres_password)`; Compose no ejecuta
  sustitución de comandos y `entrypoint.sh:10` usa la variable tal cual. No ejecutado: hay que confirmarlo.
- Este compose y el del rol de infra (`roles/hefesto-pos/templates/docker-compose.yml.j2`) son dos plantillas
  distintas del mismo sistema, y la de infra sí lleva `read_only`, `cap_drop` y NNP. Hay que dejar una.
- `Dockerfile`: `node:22-slim` sin digest (`:6`, `:13`, `:24`).

### 7.7 `hefesto-lead-finder` (`origin/bugfix/coolify-supabase-integracion`)

El más cercano a cumplir. `docker-compose.prod.yml`, ancla `x-seguridad` (`:23-27`):

| Servicio | U | RO · CD · NNP | TM | Secretos | Puerto | Falta |
|---|---|---|---|---|---|---|
| `frontend` (`:61`) | Sí `10001` (`:66`) | Sí | Parcial (`:77`) | — | `${ISLA_BIND_IP}` (`:75`) | Opciones del tmpfs; red edge |
| `backend` (`:94`), `worker` (`:113`), `beat` (`:130`) | Sí (`:35`) | Sí | Parcial (`:57`) | `env_file` (`:36`) + env (`:43`, `:45`) | — | tmpfs; secretos por archivo; redes |
| `postgres` (`:148`) | Sí `70:70` (`:152`) | Sí | Parcial (`:158`) | env (`:157`) | — | Red de datos interna |
| `redis` (`:171`) | Sí `999:1000` (`:174`) | Sí | No tiene | env (`:178`) | — | Ídem |
| `db-init` (`:194`), `listmonk` (`:221`) | Sí | Sí | Parcial | env | — | Ídem |

Una sola red plana en producción, ninguna `internal`. El compose de Coolify
(`deploy/coolify/docker-compose.yml`) lleva el mismo endurecimiento (`:29-33`), redes por omisión + `supabase`
externa (`:241-245`) y todos los secretos en env (`:48-79`). Imágenes sin digest salvo Caddy.

### 7.8 `hefesto-hermes` (`origin/main`, `5f267a4`)

No tiene `Dockerfile` ni compose; corre en el host sin Docker ni dominio (rol `islas-hermes`). La regla no tiene
nada que evaluar. Que `main` sea la rama por omisión: no verificado (no hay `origin/HEAD` local).

### 7.9 Resumen y qué falta

| Pregunta | Respuesta |
|---|---|
| ¿Red bridge plana compartida entre lo público y los datos? | **Sí en todos** los sistemas con base propia: scaffold, portal, calify, lead-finder. En el POS hay dos redes, pero la de datos no es interna |
| ¿La base y Redis tienen salida a internet? | **Sí en todos.** Ninguna base de producción está en una red `internal: true` (única excepción parcial: `datos` en la isla `control`, no auditada) |
| ¿Publican puertos al host? | Solo la app, y en la IP de `br-islas` o en loopback. Ninguna base ni Redis publica puerto. Esto sí cumple |
| ¿`docker.sock` o `privileged`? | Solo Coolify |
| ¿Secretos como archivo? | Parcial en POS y en `anonimizador`; el resto, `env_file` y variables |
| ¿Quién ya cumple el endurecimiento? | `anonimizador` (portal) entero; lead-finder salvo tmpfs y secretos; kuma casi |

Dos tensiones de la propia spec, que hay que decidir antes de sellar planes:

1. **`net-workers` con `internal: true`** deja sin salida a los workers que llaman afuera: correo, Odoo,
   proveedores de lead-finder, firmas de ClamAV. Hace falta un egreso controlado (un proxy de salida en una red
   no interna) o aceptar que esa red no sea interna.
2. **`net-private-admin` separada de `net-api-core`** choca con la capa 3 de la misma spec, que quiere Filament
   «dentro del mismo proyecto Laravel»: hoy es el mismo contenedor. Salida barata: la misma imagen levantada
   dos veces, `app` (panel deshabilitado por variable, en edge + api-core + data) y `admin` (solo en
   private-admin + data), con Caddy mandando `/admin*` al segundo y solo desde la VPN. Partir el código no hace
   falta.

Además, con `user` no-root dentro de un Docker rootless, un secreto `0400` del uid de la isla puede no ser
legible por el proceso (ese uid se mapea a root del contenedor): hay que ensayarlo en la VM antes de sellar.

Costo: una plantilla común (`x-endurecido` + bloque `networks` con las cinco redes + `secrets`) resuelve casi
todo. Ya hay dos gérmenes: `docs/plantillas/servicio-seguro.yml` en infra y `x-seguridad` en lead-finder.

| Plan | Repo | Alcance |
|---|---|---|
| C1 | infra-contabo | Completar la plantilla, exigirla en el contrato de islas, secretos por archivo en el rol, verificador por isla (`docker inspect`) |
| C2 | infra-contabo | Docker de root: `ingress` y kuma; decidir POS (isla real o retiro del rol); borrar el rol `n8n`; NNP global; excepción escrita de Coolify |
| C3 | scaffold | `docker-compose.prod.yml` + `tools/aplicar-motor-db.php` + test de contrato; quitar root + su-exec |
| C4 | scaffold | Presets de túnel y `python-fastapi`, compose de desarrollo, digests |
| C5 | portal | Propagar C3; `USER` y digest en el Dockerfile |
| C6 | calify | Propagar C3 |
| C7 | pos | `internal: true`, endurecer, una sola plantilla, confirmar `DATABASE_URL` |
| C8 | lead-finder | Ampliar `x-seguridad`: tmpfs, redes, secretos |
| — | hefesto-registro | No auditado: al menos 1 plan |

## 8. Cierre

### 8.1 Orden recomendado

Primero lo que reduce exposición hoy con poco código, después lo que desbloquea a otros.

1. **Perímetro (P1, P2).** `rutas_privadas` en el Caddy de las islas, `leads` a `solo_vpn`, `/consola` del
   portal fuera de internet, Odoo fuera del comodín. Es configuración, cierra las tres exposiciones reales que
   se encontraron (B3, B4, Odoo) y no depende de nada.
2. **Datos sin salida a internet (C1, luego C3 y su propagación C5-C8).** La plantilla de infra primero, el
   scaffold después, y de ahí a portal, calify, POS y lead-finder. Si hay que elegir una sola línea por repo:
   `internal: true` en la red de la base y de Redis.
3. **Decisión de base de datos** (8.3, punto 1). Bloquea el perfil del generador y las migraciones de portal y
   calify. Mientras tanto, el scope global fail-closed del portal (sirve en cualquier motor).
4. **Cadena del núcleo (N1 → N2 → N3 → N4, y N5 en paralelo).** Vectores canónicos, `hefesto-php` con el nombre
   correcto **antes de sellar**, paridad en CI, una sola implementación de RUT; `@hefesto/wasm` con canal de
   consumo. Desbloquea el POS en Astro y la validación de payloads en las API.
5. **Gateway (G1 → G2 → G3).** Redis para tasa y anti-replay, clave por sesión si el dueño la aprueba, y
   despliegue delante de `/api/v1`. No antes de C1: el gateway necesita su red.
6. **Claves de Redis con HMAC y colas** (R1 en el molde, luego portal y calify).
7. **Persistencia por sistema**: POS (normalizar y quitar float), calify (Postgres + RLS, blobs opacos),
   lead-finder (micro-USD).
8. **Backoffice restante** y **perfil `motor` del generador** (N6), que consolida todo lo anterior para los
   sistemas nuevos.
9. **C2 y C4**, que son higiene.

### 8.2 Total de planes

Planes de 6 tareas o menos. «Mínimo» supone que el dueño firma las excepciones de 8.3.

| Bloque | Planes | Cuáles |
|---|---|---|
| Perímetro | 2 | P1 rutas privadas y `solo_vpn`; P2 Odoo y comodín |
| Gateway | 3 | G1 Redis (tasa, nonce, id de clave); G2 clave por sesión; G3 despliegue `/api/v1` y POS como isla |
| Núcleo | 7 | N1 vectores; N2 `hefesto-php`; N3 paridad en CI; N4 RUT único; N5 `@hefesto/wasm`; N6a perfil Postgres + RLS + `TenantScope` + colas; N6b Astro + `/api/v1` de cliente + retirar CRUD y consola React del molde |
| Persistencia | 7 | portal scope global (1); calify Postgres + RLS (1) y blobs opacos (1); POS normalizar (2) y float (1); lead-finder micro-USD y clave de caché (1) |
| Redis y Odoo | 4 | R1 helper HMAC en el molde; portal colas y claves; calify colas y claves; POS worker único de Odoo |
| Backoffice | 2 | portal borrar `/consola`; calify quitar escrituras heredadas y onboarding |
| Cliente POS | 2 | Terminar Astro (etapa 1 ya en rama); reemplazar `lib/rut.ts` y `lib/money.ts` por el Wasm |
| Contenedores | 8 | C1 a C8 |
| **Total mínimo** | **35** | |

Si no se firman las excepciones, la letra completa suma entre 21 y 26 planes más (total **56 a 61**): portal a
PostgreSQL (3-4), RLS con `FORCE` en `hefesto-registro` (1) y su compose (1), `tenant_id` + RLS en lead-finder
(2), POS a Filament (3), consola de lead-finder a Filament (4-6), cara de cliente del portal a Astro + REST
(6-8), blobs de calify si la rama existente no alcanza (1).

### 8.3 Decisiones que solo puede tomar el dueño

1. **MariaDB o PostgreSQL con RLS.** Su `CLAUDE.md` global y el scaffold dicen MariaDB (con `VECTOR` nativo);
   la spec exige RLS, que solo existe en PostgreSQL. Tres de cinco sistemas están en MariaDB. Incluye qué pasa
   con las funciones `VECTOR`.
2. **Cara pública: Astro + React (spec) o landing Blade + app Inertia + React (su regla del 2026-09-11).** Y el
   destino del preset `inertia-react`, que genera una consola de **operador** en React.
3. **HMAC por petición desde el navegador:** aprobar la clave por sesión (2.3) o reservar HMAC para máquina a
   máquina y apartarse de la letra de la spec.
4. **Cloudflare Tunnel + Access:** adoptarlo o quedarse con WireGuard y `remote_ip`, que ya cumple.
5. **Excepciones escritas:** consola React de lead-finder tras VPN; POS como piloto de un actor tras VPN;
   `/app` del portal en Inertia; Coolify sobre Docker de root con `docker.sock`; lead-finder mono-tenant sin RLS.
6. **Odoo:** se queda como tenant de Coolify (excepción) o pasa a una isla con red privada.
7. **Las dos tensiones de la sección 3 de la spec:** egreso de `net-workers`, y `net-private-admin` frente al
   monolito (mismo contenedor, o la misma imagen dos veces).
8. **Nombres y canal:** `hefesto/hefesto-php` como nombre Composer; canal de `@hefesto/wasm` (tarball de
   release, `file:`, o registro).
9. **Redis en el POS** o tabla de pendientes en Postgres; y si los nombres `pos-critical`, `odoo-sync`,
   `backoffice-reports` se exigen también donde no hay POS ni Odoo (portal, calify, lead-finder).
10. **API «sin estado»:** calify usa cookie y CSRF de Sanctum; aceptar o pasar a tokens.
11. **Revisión criptográfica externa** antes de que el núcleo proteja datos de salud reales: sigue pendiente y
    el propio código lo exige (`nucleo-v6.md:470-474`).

### 8.4 No verificado

- Estado real del VPS: qué está desplegado, políticas RLS aplicadas en el registro, reglas de firewall en vivo.
- Repos fuera del alcance: `hefesto-registro` (isla `control`), las plantillas de tenants Odoo/WordPress, el
  cliente PWA de `calify-fit`, `hefesto-laravel-shared`.
- Ramas sin integrar: `feature/codex-sync-opaco` y `feature/codex-consentimiento-salud` (calify),
  `feature/codex-astro-etapa-1` (POS), los dos worktrees de planes del núcleo (solo se leyeron los `plan.md`).
- Tamaño real del `.wasm`; comportamiento del gateway con dos réplicas; el posible defecto de `DATABASE_URL`
  en el POS; restricciones `UNIQUE` en Odoo; el hash de `throttle` de Laravel (vendor no versionado).
- No se ejecutó ningún test ni build: todo sale de leer código.


