# MVP → núcleo de Hefesto: inventario y clasificación (01-dic-2026)

Entidad: Hefesto (cuenta personal). Informe **de solo lectura**: no edité ningún repo ni corrí Docker, builds, suites ni
`fetch`. El núcleo se comparó contra `hefesto-scaffold` `origin/develop` = `a62d497a` (28-nov). Las ramas sin mergear
se citan aparte. Marcas: **[V]** lo verifiqué hoy en archivos o en git · **[I]** es inferencia mía (tamaño, valor de venta).

Base previa: `mvp-inventario-potencial-20261130.md` (tipos y licencias) y la spec `servicios-gestionados` (55 empaquetados,
dev-34). Este informe reclasifica según la orden «todo al núcleo» y agrega qué hay que portar, contra qué y en qué orden.

## 0. Hallazgos que condicionan el portado

1. **`origin/develop` no tiene ningún módulo de negocio** [V]. Trae plataforma: presets (`inertia-react`, `astro-react`,
   `python-fastapi`, `mvp-supabase`, `terreno`, `rust-wasm`…), el motor declarativo (`schemas/core/hefesto-ui*`,
   3 manifiestos dorados: `remate_cierre`, `onboarding_hogar` y `ficha_comercio`), `hefesto-statemachine` y el crate
   **`hefesto-chile`** (`rut`, `iva`, `dte` (cuadratura), `sale`, `checkout` e `indices`, también en Wasm), `hefesto-crypto`
   (`merkle`, `blind_index`, `vault`), `app/Models/Persona.php` + `Privacidad/BuscadorDePersonas`, auditoría
   (`ActivityResource`) y el *outbox* headless. No hay clientes, catálogo, inventario, agenda, cotización, caja ni PDF.
   **Por eso la categoría C (ya cubierto) queda vacía**. Hay coberturas parciales y van anotadas fila por fila.
2. **Lo que se aproxima a un módulo está en ramas, no en develop** [V]: `feature/scaffold-import` (PR #141) trae
   `presets/modulos/veterinaria/` (51 archivos, generado por `import`). `feature/req-nucleo` fija el formato
   `presets/modulos/<slug>/` (migraciones, `statemachine`, `src/`). Hay specs sin código de DTE intercambiable (R2,
   `presets/modulos/dte`), cobro recurrente (R1), WhatsApp transaccional (R7), cuenta de cliente (U7), cumplimiento,
   «rescatar mi sitio» (motor de importación desde WP, Woo y Odoo) y multicourier (R9).
3. **Los 7 MVP Next (5 `*-supabase-odoo` y los 2 de `distribuidora-y-mantenciones`) y `pos-source` no tienen esquema**
   [V]: guardan todo el negocio en `hefesto_<x>_states.state jsonb` (2 tablas: estado y sesiones). Las reglas están
   en `lib/domain.ts` o `lib/workshop*.ts` (de 10 a 14 KB, TypeScript muy compacto) y las pantallas en `app/page.tsx`
   (25 a 40 KB). Los generó ChatGPT Sites (`chatgpt-auth.ts`, `.openai/hosting.json`, D1). `scaffold import` saca de ahí
   un IR casi vacío. **Su portado es una reescritura guiada por spec** que usa `domain.ts` como fuente de reglas y casos
   de prueba. Ventaja: los 7 comparten plantilla y formato de estado (`format`, `schemaVersion`, `seed()`), así que **un
   solo importador «estado JSON → tablas» sirve para todos**.
4. **Odoo cambió de rol** [V memoria 29-nov]: ahora es *origen de migración*, ya no destino. Los repos `*-odoo` (módulos
   y mapeos hacia Odoo 18/19) quedan obsoletos como producto. Sirven como referencia de modelo (p. ej. los 7 modelos de
   `reservas-odoo`) y como semilla demo.
5. **Dos fuentes A viven fuera de `mvp/`** [V]: `~/Dev/personal/hefesto-pos` es la evolución de `pos-source` (agrega
   `lib/odoo/` con JSON-2, `auditoria.ts` e `ip.ts`). `~/Dev/personal/hefesto-lead-finder` es el canónico de `lead-finder-coolify`
   (difieren en `integrations.py`, `suppressions.py` y `config.py`). **Hay que portar desde los canónicos.**

## 1. Tabla por carpeta (84 entradas: 83 carpetas + `MOVIDOS.tsv`)

Categorías: **A** código propio que se porta · **B** software libre empaquetado → servicios gestionados (dev-34) ·
**C** ya cubierto por el núcleo · **D** duplicado, obsoleto o fuera de alcance.
Tamaño [I]: **S** ≤ 3 días · **M** 1–2 semanas · **L** ≥ 3 semanas (portado al núcleo con tests, sin contar QA visual).

### 1.1 Categoría A (11)

| Carpeta | Cat. | Código propio (entidades · pantallas · integraciones) | Coincide en el núcleo con | Tam. | Dependencias |
|---|---|---|---|---|---|
| `pos-source` (canónico: `~/Dev/personal/hefesto-pos`) | A | Ventas, caja (apertura y cierre), catálogo, stock, fiados, compras, proveedores, devoluciones, informes. `lib/pos.ts`, `advanced.ts`, `recovery.ts`, `components/operations.tsx`. El canónico agrega sync con Odoo 19 JSON-2. Estado JSON en D1 | `hefesto-chile` `sale`, `checkout`, `iva`, `rut` y `dte` (cálculo, también Wasm), `Persona`, auditoría | L | Piezas comunes 1–5, DTE R2 (boleta), cobro R1. Odoo solo como origen (rescatar) |
| `cotizaciones-supabase-odoo` | A | Clientes, catálogo, cotizaciones con líneas (descuento por línea, impuesto configurable, vigencia, duplicar, aceptación manual), tareas, cobros. Estados Borrador→Enviada→Aceptada/Rechazada/Anulada. Impresión a PDF desde el navegador. CSV para Odoo | `hefesto-chile` `iva`, `hefesto-statemachine` | M | Clientes, catálogo, PDF, estados |
| `reservas-supabase-odoo` | A | Clientes, profesionales con jornadas, servicios (duración y *buffer*), bloqueos, reservas, lista de espera, abonos y reembolsos manuales. CLP y zona America/Santiago | — (sin agenda en el núcleo) | M | Agenda (pieza), pagos, WhatsApp R7 (recordatorios), cuenta cliente U7 (portal público) |
| `taller-v2.1-supabase-odoo` | A | Recepción, diagnóstico, presupuestos, repuestos, pagos, fotos, clientes, agenda, tareas y tiempos, garantías, compras parciales, proveedores, caja (`expectedCash`), auditoría. `lib/workshop*.ts`, `app/advanced.tsx`. Trae módulo Odoo 18 de recepción | `hefesto-chile`, `statemachine`, auditoría | L | Cotización (presupuesto), inventario, caja, agenda, archivos/fotos, DTE |
| `app-veterinaria` | A (C parcial en rama) | **Laravel 13** (API): 16 modelos (Clinica, Tutor, Mascota, Cita, Consulta, Control, Prescripcion, EsquemaVacunacion, Vacuna, Producto, Venta, VentaItem, AccesoFicha…), 18 migraciones con RLS, Authentik y Socialite. Web en **Nuxt 4 + Vue** (vetado) | `presets/modulos/veterinaria` en `feature/scaffold-import` (no en develop) | M | Merge de #141, agenda, venta (POS), front Inertia/React desde cero |
| `arriendos-supabase-odoo` | A | Clientes, equipos individuales por código, disponibilidad por días, reservas→entrega→devolución→cierre, mantenimiento, garantías separadas, cargos extra, cobros y devoluciones, fichas imprimibles | `statemachine` | M | Inventario serializado, agenda por días, pagos, PDF |
| `soporte-supabase-odoo` | A | Tickets, responsables, SLA (primera respuesta y resolución), conversaciones, notas internas, contratos con bolsa mensual de horas, registro y anulación de tiempo, procedimientos (KB), informes | — | M | Clientes, estados, notificaciones in-app (spec), correo |
| `distribuidora-y-mantenciones` (2 apps) | A | **Distribuidora**: catálogo, listas de precio por cliente, pedidos (Borrador→…→En ruta→Entregado), cobranza, rutas, inventario, compras parciales, proveedores. **Mantenciones**: clientes, técnicos, equipos (activos), visitas preventivas y correctivas, checklists, incidentes, informes con QR. Sin README raíz (sí `EMPEZAR-AQUI.txt`) | — | L (M + M) | Catálogo, inventario, clientes, agenda, PDF/QR, multicourier R9 (rutas) |
| `lead-finder-coolify` (canónico: `~/Dev/personal/hefesto-lead-finder`) | A | **FastAPI + PostgreSQL (Alembic) + React 19/Vite**, unas 67 000 líneas: proveedores Google Places, Overpass y búsqueda web; crawler; extractores; deduplicación; scoring; campañas (listmonk); supresión; retención; TOTP; roles; auditoría. Ya decidido que «vuelve al núcleo» (R11) | Preset `python-fastapi`, `data-py` (`hefesto_data` connectors) | L | Pieza clientes/CRM (embudo), correo, cumplimiento (base de licitud) |
| `probanza` | A | Node `.mjs` sin dependencias, unas 7 000 líneas: cadena de recibos, `merkle`/ancla, verificador, salida auditada, panel. Une consentimientos ARCOP con las salidas del anonimizador. Trae `vendor/hefesto-anonimizador` | `hefesto-crypto` `merkle`, `Privacidad/BuscadorDePersonas`, spec Cumplimiento y registro-21719 | M | Módulo Cumplimiento (spec), anonimizador |
| `studio` | A (contenido) | Sitio de marca (`dist/`, unos 67 MB) más la biblioteca de 48 rubros (`modules/plantillas`: design-engine, system-engine). Servidor `portable/` (Node + PG) con solicitud de cotización, conector n8n e Invoice Ninja | Preset `astro-react` (público). Los 48 rubros encajan como manifiestos del motor declarativo | S–M | Portal (`~/Dev/personal/hefesto-portal`), motor declarativo |

### 1.2 Categoría B → servicios gestionados (55; no se portan, los lleva dev-34)

Todos son compose con imagen oficial fijada por digest, más scripts de configuración, respaldo y restauración, docs y
tests bats [V muestra: `agenda-easyappointments`, cuyo único código propio es `scripts/*.py` y `container/configure.php`].
El «código propio» de cada fila es siempre esa capa de operación. No tienen entidades ni pantallas propias. Licencias
upstream: ver §3.1.

| Carpeta | Cat. | Producto upstream · lo propio | Coincide en el núcleo con | Tam. | Dependencias |
|---|---|---|---|---|---|
| `academia-moodle-supabase` | B | Moodle 5.3 · config, SQL Supabase, tema Boost | — | — | Postgres dedicado |
| `actas-hedgedoc-supabase` | B | HedgeDoc · ops | — | — | — |
| `activos-snipeit-mariadb` | B | Snipe-IT · ops, CSV demo | — | — | MariaDB |
| `agenda-easyappointments-mariadb` | B | Easy!Appointments 1.6.0 · `configure.php`, respaldo | Se pisa con `reservas` (A): decidir cuál se ofrece | — | MariaDB, SMTP |
| `alertas-ntfy-supabase` | B | ntfy · ops | — | — | — |
| `analitica-metabase-supabase` | B | Metabase OSS · ops | — | — | pesado |
| `antispam-rspamd` | B | Rspamd · ops | — | — | correo |
| `apps-internas-appsmith` | B | Appsmith CE · ops | — | — | pesado |
| `archivo-paperless-supabase` | B | Paperless-ngx · ops | — | — | pesado |
| `atencion-chatwoot-supabase` | B | Chatwoot · ops | WhatsApp R7 (spec) | — | WhatsApp Cloud API |
| `base-datos-baserow` | B | Baserow · ops | — | — | pesado |
| `biblioteca-linkding-supabase` | B | Linkding · ops | — | — | — |
| `boletines-listmonk-supabase` | B | listmonk · ops | Lo usa lead finder (campañas) | — | SMTP |
| `boveda-vaultwarden-sqlite` | B | Vaultwarden · ops | Studio lo usa para Send | — | — |
| `comunidad-discourse` | B | Discourse · ops | — | — | fuera de Coolify |
| `correo-mailu` | B | Mailu · ops | — | — | fuera de Coolify |
| `crm-dolibarr-mariadb` | B | Dolibarr · ops, CSV demo | Se pisa con clientes/CRM (pieza) | — | — |
| `diagnostico-red-openspeedtest` | B | OpenSpeedTest · ops | — | — | — |
| `diagramas-drawio` | B | draw.io · ops | — | — | — |
| `documentos-nextcloud-supabase` | B | Nextcloud · ops | — | — | sin git |
| `encuestas-limesurvey-mariadb` | B | LimeSurvey · ops | — | — | — |
| `enlaces-shlink-supabase` | B | Shlink · ops | — | — | — |
| `eventos-pretix-supabase` | B | pretix · ops | — | — | pesado |
| `facturacion-chile-libredte` | B | LibreDTE Slim **beta v0.1.0b1** · ops. **No envía boletas y su API no emite** [V README] | Spec DTE intercambiable R2: LibreDTE queda solo como proveedor posible | — | **24 archivos sin commitear** [V] |
| `finanzas-actual-budget` | B | Actual Budget · ops | — | — | — |
| `firmas-docuseal-supabase` | B | DocuSeal · ops | — | — | — |
| `flujos-node-red` | B | Node-RED · ops | — | — | — |
| `formularios-formbricks` | B | Formbricks · ops | — | — | pesado |
| `ia-aplicada-dify` | B | Dify · ops | — | — | licencia modificada |
| `ideas-fider-supabase` | B | Fider · ops | — | — | — |
| `inventario-homebox-supabase` | B | Homebox · ops | Se pisa con la pieza inventario (A) | — | — |
| `marketing-mautic-mysql` | B | Mautic · ops | — | — | pesado |
| `metricas-umami-supabase` | B | Umami · ops | — | — | — |
| `monitor-uptime-kuma` | B | Uptime Kuma · ops | spec observabilidad | — | — |
| `notas-memos-supabase` | B | Memos · ops | — | — | — |
| `observabilidad-ia-langfuse` | B | Langfuse · ops | — | — | pesado |
| `observabilidad-signoz` | B | SigNoz · ops | spec observabilidad | — | pesado |
| `proyectos-openproject-postgresql-supabase` | B | OpenProject · ops | — | — | sin git |
| `publicaciones-ghost-mysql` | B | Ghost · ops | — | — | — |
| `radar-freshrss-supabase` | B | FreshRSS · ops | — | — | — |
| `respaldo-kopia` | B | Kopia · ops | Pantalla `Respaldos` del núcleo | — | — |
| `reuniones-rallly-supabase` | B | Rallly · ops | — | — | — |
| `secretos-infisical` | B | Infisical · ops | — | — | sin git |
| `secretos-privatebin-supabase` | B | PrivateBin · ops | — | — | — |
| `suscripciones-wallos-sqlite` | B | Wallos · ops | — | — | — |
| `tareas-vikunja-supabase` | B | Vikunja · ops | — | — | — |
| `tiempo-kimai-mariadb` | B | Kimai · ops | — | — | — |
| `traducciones-libretranslate` | B | LibreTranslate · ops | — | — | pesado |
| `transferencias-gokapi-sqlite` | B | Gokapi · ops | — | — | — |
| `utilidades-it-tools` | B | IT-Tools (fork) · ops | — | — | — |
| `vigilancia-changedetection` | B | changedetection.io · ops | — | — | — |
| `wiki-bookstack-mariadb` | B | BookStack · ops | — | — | — |
| `vault-onedrive-api-2fa-v3` | B (mixto) | rclone, File Browser, Authelia y Caddy, más una API propia pequeña (`api/server.py`, unas 700 líneas, OpenAPI) y una UI | — | — | Cuentas OneDrive (FUSE), fuera de Coolify |
| `s3-gateway-rclone-gdrive` | B (infra) | rclone S3 sobre Google Drive, `src/s3Client.ts`, scripts de despliegue a Contabo, `.sops.yaml`. Sin git | — | — | Drive personal |
| `vps-administrado-coolify` | B (servicio) | Kit de operación de Coolify (4 scripts, units systemd, docs) | — | — | — |

### 1.3 Categoría C (0)

Ninguna carpeta queda cubierta por `origin/develop`. Coberturas parciales: `app-veterinaria` (módulo generado en la
rama de import), `pos-source` (cálculo de venta, IVA y DTE en `hefesto-chile`), `probanza` (`merkle` en `hefesto-crypto`)
y `mvps-coolify` (lo reemplaza `hefesto desplegar`, que vive en infra-contabo y no en el núcleo).

### 1.4 Categoría D (17 + `MOVIDOS.tsv`)

| Carpeta | Cat. | Qué tiene | Por qué D | Tam. | Qué rescatar |
|---|---|---|---|---|---|
| `academia` | D | Mismo kit Moodle (variante anterior) | Duplicado de `academia-moodle-supabase` | — | nada |
| `arriendos-odoo` | D | Solo `docs/` (SPEC, MAPPING, plan). Sin git | Odoo ya no es destino; sin código | — | MAPPING como referencia |
| `cotizaciones-odoo` | D | Igual: solo docs. Sin git | ídem | — | ídem |
| `distribuidora-odoo` | D | Importador Python hacia Odoo 19, seed | ídem. El README dice que descarta la lógica Next | — | `seed/distribuidora.state.json` como demo |
| `mantenciones-odoo` | D | Importador hacia Odoo 19, seed | ídem | — | seed demo |
| `reservas-odoo` | D | Módulo Odoo 19 `hefesto_reservas` (7 modelos: service, professional, block, booking, payment, waitlist y snapshot; reglas multiempresa), unas 1 750 líneas. Sin git | Odoo ya no es destino | — | **Modelo normalizado y reglas `company_id`**: la mejor referencia de esquema para portar `reservas` |
| `taller-odoo` | D | Addon Odoo 18 `hefesto_taller_core` (unas 870 líneas), spec de isla `taller.hefesto.cl` (nunca implementada) | Odoo ya no es destino | — | Modelo de OT y wizard de importación como referencia |
| `soporte-odoo` | D | Repo principal: plan y HANDOFF. Ramas `wt/docs`, `wt/extract-seed` y `wt/impl` | Odoo ya no es destino | — | — |
| `soporte-odoo-docs` | D | Worktree de `soporte-odoo` | Duplicado | — | — |
| `soporte-odoo-extract` | D | Worktree (seed) | Duplicado | — | seed demo |
| `soporte-odoo-impl` | D | Worktree: módulo `hefesto_soporte` (unas 770 líneas) | Duplicado y Odoo | — | modelo de bolsa de horas |
| `studio-codigo` | D | Copia anterior de `studio` (le faltan `ecosystem.*`, `assistant-knowledge.js` y `kraftdo-feature.*`) | Duplicado | — | nada |
| `verticales` | D | Solo `.git`, sin archivos | Vacío | — | — |
| `bundle` | D | Plantilla de bundle por tenant WP+Woo+Odoo (Python/bash, unas 9 000 líneas, render de compose, n8n, SOPS) | La decisión del 29-nov convierte WP/Woo/Odoo en origen. Lo reemplazan plataforma unificada y rescatar mi sitio | — | Validación de `CLIENT_ID`/slug y tests de secretos |
| `mvps-coolify` | D | Desplegador de `apps.tsv` (54 apps) en Coolify | Lo reemplazan `hefesto desplegar` y servicios gestionados | — | Clasificación liviana/media/pesada para dev-34 |
| `hermes` | D (fuera de alcance) | Puente Discord/Telegram para Hermes Agent (Python, unas 6 200 líneas) | Herramienta interna, no producto de cliente | — | — |
| `home-sentinel` | D (fuera de alcance) | Solo spec y contratos (seguridad del hogar) | Proyecto personal sin código | — | — |
| `MOVIDOS.tsv` | — | Mapa de rutas viejas a `mvp/` (no es carpeta) | — | — | — |

**Resumen:** A 11 · B 55 · C 0 · D 17 (más `MOVIDOS.tsv`). Suma 83 carpetas.

## 2. Categoría A: orden de portado y piezas comunes

### 2.1 Piezas comunes que conviene extraer primero (`presets/modulos/<slug>`, formato de `req-nucleo`)

| # | Pieza | La usan | Base existente | Tam. |
|---|---|---|---|---|
| P1 | **Clientes/contactos** con RUT validado, PII con `EncryptedSeguro` + hash de búsqueda, multiempresa (tenant) | los 11 | `Persona`, `BuscadorDePersonas`, `hefesto-chile::rut`, `blind_index` | S–M |
| P2 | **Catálogo y precios** (productos/servicios, IVA, listas por cliente) | POS, cotizaciones, taller, distribuidora, veterinaria, reservas | `hefesto-chile::iva`/`sale` | M |
| P3 | **Pagos manuales y caja** (abono, reembolso, sesión de caja, cuadratura de efectivo) | POS, taller, reservas, arriendos, cotizaciones, veterinaria | `hefesto-chile::checkout` | M |
| P4 | **Inventario** (stock por bodega, movimientos, ítems serializados por código, compras parciales y proveedores) | POS, taller, distribuidora, arriendos, veterinaria | — | M |
| P5 | **Agenda** (recursos/profesionales, jornadas, duración + *buffer*, bloqueos, lista de espera, disponibilidad por día) | reservas, veterinaria, taller, mantenciones, arriendos | — | M |
| P6 | **Documento imprimible** (cotización, OT, ficha de arriendo, informe de visita, QR) en PDF del servidor | cotizaciones, taller, arriendos, mantenciones, soporte | — | S |
| P7 | **Importador «estado JSON → tablas»**: una sola herramienta para el formato `{format, schemaVersion, …}` de los 7 MVP Next, idempotente por id externo | los 7 Next + POS | `data-py` (pipelines, reconcile) | M |
| P8 | **Ciclos de vida como máquinas** (`stages`/`statuses` de cada `domain.ts` → `*.machine.json`) | todos | `hefesto-statemachine` | S por dominio |
| Transv. | DTE R2, cobro R1, WhatsApp R7, cuenta de cliente U7 y notificaciones in-app (specs ya escritas, sin código) | POS, taller, reservas, veterinaria | specs en ramas | — |

### 2.2 Orden propuesto [I] (valor de venta × reutilización × riesgo)

1. **P1 + P8 + P7** (cimiento): sin clientes, estados ni importador, cada dominio reinventa lo mismo.
2. **Cotizaciones** (M): el más chico y el que más reutiliza (P1, P2, P6). Es la pieza de presupuesto que luego usan
   taller y distribuidora. Venta rápida dentro del plan Básico.
3. **POS** desde `hefesto-pos` (L): mayor valor (corazón del plan Básico/Intermedio). Consolida P2, P3 y P4. Para venta
   formal necesita DTE R2. Las reglas monetarias de `lib/pos.ts` y sus 3 suites de tests pasan a ser casos de aceptación.
4. **Reservas** (M): consolida P5. Valor alto con recordatorios por WhatsApp (R7) y abono. Esquema de referencia:
   `reservas-odoo` (7 modelos normalizados).
5. **Taller** (L): vertical completo que casi solo recombina P2–P6 y cotización (presupuesto). Pocos rivales a precio de pyme.
6. **Veterinaria** (M): el backend ya sale de `import` (merge de #141). Usa P5 y venta del POS. El costo está en el front
   (Nuxt vetado → Inertia/React con parada de diseño ante César).
7. **Arriendos** (M): P4 serializado + P5 por días.
8. **Mantenciones** (M) y **distribuidora** (M): se separan las 2 apps. Mantenciones reutiliza P5 y P6 (QR).
   Distribuidora, P2 (listas por cliente) y P4. Las rutas esperan a R9.
9. **Soporte** (M): poco valor de venta, pero Hefesto lo usaría para su propia mesa de ayuda (bolsas de horas).
10. **Lead finder** (L, carril paralelo en Python): ya está decidido (R11). Va como servicio del preset `python-fastapi` con panel
    Filament. Es el embudo comercial, así que puede adelantarse si se prioriza la venta. No comparte casi nada con 2–9.
11. **Probanza → módulo Cumplimiento** (M): se integra cuando esté aprobada la spec de cumplimiento.
12. **Studio** (S–M): portada y legales al portal Astro. Los 48 rubros, como manifiestos del motor declarativo (fichas de rubro).

## 3. Riesgos

### 3.1 Licencias
- **B (no portar, nunca embeber):** AGPL-3 en HedgeDoc, Snipe-IT, Metabase OSS, listmonk, Vaultwarden, Nextcloud, pretix (parcial), LibreDTE,
  DocuSeal, Formbricks, Fider, Homebox, FreshRSS, Rallly, Vikunja, Kimai, LibreTranslate y Gokapi. GPL en Moodle,
  Easy!Appointments, Dolibarr, Mautic, OpenProject, LimeSurvey, Discourse, Paperless, Wallos e IT-Tools. Dify tiene una licencia modificada que
  restringe el multi-inquilino. **Copiar código o esquemas de estos productos al núcleo arrastra el copyleft** (AGPL también
  por uso en red). Integrarse solo por API u OIDC, como define la spec de servicios gestionados. Las licencias salen del
  inventario del 30-nov (de memoria, salvo las que tienen LICENSE local): hay que verificar contra upstream antes de vender.
- **A:** todos son código propio sin LICENSE (`probanza`: `UNLICENSED`). Lo de terceros que traen es shadcn/ui
  (MIT, `vendor/shadcn-tailwind-*.LICENSE.md`) y dependencias npm/composer normales.
  `pos-source` declara que no trae código de eleventa [V README].
- **`probanza/vendor/hefesto-anonimizador`** declara ser equivalente a `muni-graneros/laravel-anonimizacion` («mismo algoritmo»)
  y usa `tenant 'municipalidad'` en demo y tests [V]. Desde el 29-nov se permite reutilizar código entre muni y
  Hefesto, pero ARCOP nació como paquete propietario de Graneros (`laravel-arcop-panel`). Antes de vender, confirmar
  que al portarlo se use la versión reescrita en sala limpia (23-nov) y quitar el escenario «municipalidad».
- `taller-odoo` fija addons OCA (AGPL-3). Pierde relevancia porque es D, pero no reutilizar nada de esos addons.
- Los 7 MVP Next salieron de ChatGPT Sites (`.openai/hosting.json`, `chatgpt-auth.ts`). Al portar, descartar el adaptador de
  identidad de Sites y no publicar bajo ese ID de Site.

### 3.2 Credenciales y datos dentro de las carpetas (solo ubicación; no abrí ni copié valores)
- **`lead-finder-coolify/deploy/prueba.env` está versionado en git** y sus claves de contraseña y token (`APP_KEY`,
  `DB_PASSWORD`, `REDIS_PASSWORD`, `API_TOKEN`, `LISTMONK_*`) tienen valor, no marcador [V solo por clasificación de claves].
  El mismo archivo está versionado en `~/Dev/personal/hefesto-lead-finder`. **Comprobar si son valores de prueba**
  y si alguno de esos repos es público (el 17-oct se publicaron 62 repos). Si alguno sirve, rotarlo.
- `mvps-coolify/envs/*.tpl` (modo 600, versionados): varias plantillas tienen claves sin `{{marcador}}`. Probablemente
  sea configuración no secreta. Pasar gitleaks. Hay además un directorio llamado `:` y un `.tmp/` con un compose (ignorado).
- Correos personales: `studio/dist/legal/*` (6 páginas legales publican una dirección @gmail como contacto) y los logs
  `.superpowers/minimax/coolify/*.log` / `verificacion.txt` de `agenda-easyappointments`, `archivo-paperless` y
  `reservas-supabase-odoo`. No copiarlos al núcleo. Para el responsable de datos, usar un correo de dominio.
- `bundle/.sops.yaml` y `s3-gateway-rclone-gdrive/.sops.yaml` contienen claves públicas age, que no son secretas. Las coincidencias
  de patrones de llave privada son fixtures de tests y reglas `.gitleaks.toml` (`bundle`, `hermes`, `taller-odoo`, `facturacion`, `infisical`).
- Semillas y CSV de ejemplo (`seed/*.state.json`, `examples/*.csv`): 0 correos de proveedores reales y 0 RUT con formato [V].
  Los datos demo usan `example.com`. Al importarlos, marcarlos como demo (`@demo.invalid`, acuerdo C1 de graduar).
- `facturacion-chile-libredte` tiene 24 archivos sin commitear [V]: no perderlos al mover carpetas.

### 3.3 Ley 21.719
- **Lead finder (el más alto):** recolecta contactos de terceros desde la web, enriquece con Instagram y hace campañas.
  Necesita base de licitud documentada (interés legítimo con ponderación), deber de información en el primer contacto, supresión
  (ya existe y guarda solo el hash), retención y registro de tratamiento. Sin eso no se vende.
- **Veterinaria:** tutores (identificación y contacto) e historial clínico del animal. Su propio README cita la Ley 19.628, ya derogada en lo pertinente:
  hay que actualizar a la 21.719. Exige designar un encargado, un acuerdo de tratamiento con cada clínica y control de acceso a la ficha (`AccesoFicha`).
- **POS (fiados), taller, reservas, arriendos, soporte y distribuidora:** clientes con RUT, teléfono y dirección, deudas y garantías.
  En el portado: PII con `EncryptedSeguro` y hash de búsqueda, `registro:tratamiento --estricto`, exportación y supresión ARCOP por
  cliente (P1 debe nacer con eso), aislamiento por tenant y RLS en Postgres.
- **Probanza:** es el instrumento de cumplimiento. Su demo debe seguir siendo ficticia.
- **Datos reales de clientes:** hoy no hay ninguno en las carpetas [V muestra]. Cuando lleguen (importador P7), solo con la aprobación
  del cliente registrada, como define graduar.

## 4. Qué no verifiqué
- No corrí `scaffold import` ni ninguna suite, build ni Docker. Los tamaños S/M/L y el orden son estimaciones [I].
- No hice `git fetch`: `origin/develop` puede estar atrasado respecto de GitHub. Las ramas locales del 01-dic (`req-*` y `traductor-*`)
  no las revisé por dentro.
- No leí completos los `domain.ts`: las entidades salen de los README y de las claves del estado (`customers`, `bookings`, `quotes`…).
- No abrí los valores de ningún `.env` ni `.tpl`. Lo de `prueba.env` sale solo de si cada clave tiene marcador o valor.
- Las licencias B no se verificaron hoy contra upstream.
