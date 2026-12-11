# Inventario de los 146 repos no archivados de `buguenocesar92` (2026-11-14)

Solo lectura. Fuente: `gh repo list` (146 no archivados) + checkout local en `~/Dev/personal` (98 repos) + API de GitHub para el resto (listado raíz, README, `package.json`/`composer.json` de `web/` y `api/` en los 32 repos de apps Hefesto Studio). No se clonó, no se leyó `.env`/llaves/sops ni nada de `~/Dev/muni`. Todo lo que no se leyó figura como «no verificado». Los greps de «lógica que duplica el núcleo» son heurísticos (patrones de RUT, IVA, hash, cifrado) sobre código fuente sin `node_modules`/`vendor`/docs/tests; sirven para ubicar, no prueban ausencia.

## 1. Resumen por categoría

| Cat. | Qué es | Repos |
|---|---|---|
| A | Sistema propio con interfaz | 45 |
| B | Servicio/API propio sin interfaz | 4 |
| C | Paquete, librería, scaffold o herramienta | 13 |
| D | Kit de despliegue de software de terceros (incluye 4 ports a Odoo) | 59 |
| E | Infraestructura, docs, config, personal | 9 |
| F | Duplicado o variante de otro repo | 12 |
| — | Otra entidad (municipal): no analizados | 4 |
| | **Total** | **146** |


Dentro de A (45): 27 apps verticales Nuxt/Vue + Laravel API; 8 Next.js; 3 Astro+React; 3 Laravel (Filament/Livewire o Inertia); 3 React+Vite; 1 JS vanilla.

## 2. Categoría A: sistemas propios con interfaz

Las 27 apps `hefesto-app-*` van agrupadas al final de la tabla porque comparten estructura (`web/` Nuxt + `api/` Laravel + `deploy/` + `docs/`). Verificado por API en los 27: `web/nuxt.config.ts`, dependencia `vue` (en `portal-onboarding` no aparece `vue` en el `package.json`, pero sí `nuxt.config.ts`) y `api/composer.json` con `laravel/framework`. Varias llevan en su README «código escrito, sin ejecutar» (leído en `flota-vehiculos`; en el resto no verificado).

| Repo | Frontend actual | Backend | ¿Next? | Qué duplicaría del núcleo | Último push |
|---|---|---|---|---|---|
| hefesto-pos | Next.js (app router) + Tailwind | Route handlers de Next + Cloudflare D1, sync Odoo 19 JSON-2 | SI | `lib/odoo/partners.ts` toca RUT (no se leyó si valida DV); `middleware.ts` hace sha256 + comparación en tiempo constante; totales en `lib/pos.ts`/`lib/advanced.ts` (reglas monetarias; IVA no hallado por grep) | 2026-11-14 |
| hefesto-arriendos-supabase-odoo | Next.js + React + Vite (cliente compilado) | `portable/server.mjs` Node, SQLite/Supabase/D1 | SI | `portable/server.mjs`: scrypt + sha256 + randomBytes + timingSafeEqual para el login (hash de contraseña propio); IVA/RUT no hallados por grep | 2026-10-27 |
| hefesto-cotizaciones-supabase-odoo | Next.js + React + Vite | `portable/server.mjs` Node, Supabase | SI | `lib/domain.ts` `totals()` con `taxRate:19` (IVA y totales propios); `portable/server.mjs` scrypt/sha256 propio | 2026-10-27 |
| hefesto-reservas-supabase-odoo | Next.js + React + Vite | `portable/server.mjs` Node, Supabase | SI | `portable/server.mjs` scrypt/sha256 propio; IVA/RUT no hallados por grep | 2026-10-27 |
| hefesto-soporte-supabase-odoo | Next.js + React + Vite | `portable/server.mjs` Node, Supabase | SI | `portable/server.mjs` scrypt/sha256 propio; IVA/RUT no hallados por grep | 2026-10-27 |
| hefesto-taller-v2.1-supabase-odoo | Next.js + React + Vite | `portable/server.mjs` Node, Supabase; ya portado a Odoo (`hefesto-taller-odoo`) | SI | `lib/workshop-v1.ts`: `total = round(suma*1.19)` (IVA a mano); `portable/server.mjs` scrypt/sha256 propio | 2026-10-27 |
| hefesto-distribuidora-y-mantenciones | 2 apps Next.js (`hefesto-distribuidora/`, `hefesto-mantenciones/`) | `portable/server.mjs` Node, Supabase; ya portadas a Odoo (`-distribuidora-odoo`, `-mantenciones-odoo`) | SI (2 apps) | `hefesto-distribuidora/lib/domain.ts`: `total = round(net*1.19)`; scrypt/sha256 propio en ambas `portable/server.mjs` | 2026-10-20 |
| ordenia-docker-coolify-supabase | Next.js + React + Tailwind | Supabase Auth + Postgres; gateway WhatsApp Node | SI | `lib/hash.ts` sha256 por WebCrypto; RUT/IVA no hallados por grep | 2026-11-01 |
| hefesto-portal | Inertia + React (`@inertiajs/react`) + landing Blade | Laravel + Filament (panel privado) | no | `app/Rules/Rut.php` (RUT módulo 11 propio en PHP); hash de clave y cifrado vía Laravel (`Hash`, casts `encrypted`) | 2026-11-14 |
| calify-fit-api | Filament (panel admin) + Blade; sirve a la PWA `calify-fit` | Laravel + Sanctum + Filament | no | casts `encrypted` en 7 modelos (MealRecord, JournalEntry, WeightEntry...); sin RUT ni IVA | 2026-11-14 |
| recordatorios | Filament + Livewire (Blade) | Laravel + Filament | no | `app/Casts/EncryptedSeguro.php` (cifrado propio); sin RUT/IVA hallados | 2026-11-11 |
| calify-fit | Astro + React (`@astrojs/react`) PWA | consume `calify-fit-api` | no (ya Astro+React) | `src/services/secureStore.ts` y `photoVault.ts`: AES-GCM 256 + PBKDF2 en el navegador (cripto del cliente propia) | 2026-11-14 |
| portafolio | Astro + React + Tailwind | ninguno (estático) | no (ya Astro+React) | nada | 2026-11-01 |
| hefesto-studio-docker | Astro + React | Node 24 `portable/` + PostgreSQL 17 | no (ya Astro+React) | `portable/auditoria.mjs` hash; sin RUT/IVA hallados | 2026-10-29 |
| recordatorios-mvp | React 19 + Vite (`apps/web`) | `apps/worker` Node + Supabase | no (React+Vite, no Astro) | `apps/worker/src/ticks/receipts.ts` sha256 de comprobantes; sin RUT/IVA hallados | 2026-11-14 |
| hefesto-lead-finder | React 19 + Vite (`frontend/`) | FastAPI + Celery + Alembic (Python) | no (React+Vite, no Astro) | `backend/app/services/auth/passwords.py` argon2id; cifrado en `services/meta/oauth.py`; sin RUT/IVA | 2026-11-14 |
| hefesto-arcop-open-gen-auditor | React 19 + Vite (`apps/gen-auditor/web`) | Express 5 + SQL (+ paquete Composer en la raíz) | no (React+Vite, no Astro) | `apps/gen-auditor/server/domain.js` hash/cifrado propio; sin RUT/IVA hallados | 2026-11-04 |
| hefesto-probanza | JS vanilla (`panel/` HTML+JS) | Node `server/index.mjs`, `nucleo/` (hash canónico, recibos) | no | `nucleo/canonica.mjs`, `recibo.mjs`: hashing de evidencia propio | 2026-10-27 |
| hefesto-app-agencia-viajes | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-almacen | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-clinica-dental | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-clinica-salud | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-colegio | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-control-obras | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-escuela-musica | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-estudio-abogados | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-ferreteria | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-flota-vehiculos | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-fotografia | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-gimnasio | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-guarderia | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-imprenta | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-inmobiliaria | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-notaria | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-optica | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-panaderia | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-panel-operacion-cliente | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-parqueadero | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-peluqueria | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-portal-autoservicio | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-portal-onboarding | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-psicologia | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-restaurante | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-18 |
| hefesto-app-veterinaria | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |
| hefesto-app-vina | Nuxt (Vue) en `web/` | Laravel (`api/`) + PostgreSQL | no (Nuxt/Vue) | no verificado (no se grepeó el código; son repos remotos). Ver nota sobre Vue | 2026-10-22 |

## 3.B Servicios sin interfaz

- `ai-core` (2026-11-03): daemons Python de Xeon (cve_watcher, tech_radar, jobs); solo vista del listado raíz, no verificado en detalle
- `hefesto-anonimizador` (2026-10-29): servicio FastAPI de anonimización/pseudonimización (`pyproject.toml`, Dockerfile)
- `hefesto-hermes` (2026-10-30): bridge Discord/Telegram para Hermes Agent (Python, socket Unix, HMAC)
- `laya-local` (2026-10-10): servicio Node local (`server.mjs`) que expone el modelo Laya para clasificar sin sacar texto del Xeon

## 3.C Paquetes, librerías, scaffolds, herramientas

- `hefesto-laravel-acceso` (2026-11-04): paquete: formulario de acceso con dos limitadores
- `hefesto-laravel-arcop-panel` (2026-11-05): paquete: ciclo ARCOP Ley 21.719 como panel Blade (descripción casi idéntica a `laravel-arcop-panel`, que es fork de muni: ver dudas)
- `hefesto-laravel-candados` (2026-11-04): paquete: tests heredables ("candados") del ecosistema
- `hefesto-laravel-centinela` (2026-10-29): paquete: detección de fricción en paneles
- `hefesto-laravel-mfa` (2026-11-04): paquete: segundo factor por correo (Filament/Livewire)
- `hefesto-laravel-onboarding` (2026-10-27): paquete: onboarding guiado
- `hefesto-laravel-panel-base` (2026-10-27): paquete: escritorio y accesibilidad para paneles Filament
- `hefesto-laravel-shared` (2026-11-04): paquete: base compartida (privacidad Ley 21.719, correo Graph, cifrado)
- `hefesto-laravel-ui` (2026-11-04): paquete: sistema de diseño Blade (tokens oklch)
- `hefesto-scaffold` (2026-11-14): generador de sistemas Hefesto (Laravel 13 + Filament 5 + FrankenPHP); no es un sistema
- `hefesto-bundle` (2026-11-04): plantilla de bundle por tenant (WordPress+WooCommerce y Odoo 19); nada desplegable aún
- `hefesto-mvps-coolify` (2026-10-19): herramienta que despliega las 54 apps MVP de `apps.tsv` en Coolify
- `spaudit-corregido` (2026-10-19): herramienta Python de auditoría de cumplimiento (CLI + PowerShell)

## 3.D Kits de despliegue de terceros

Todos son compose/scripts/README para levantar software ajeno en Coolify/VPS (verificado por listado de raíz: `compose*.yaml`, `Dockerfile`, README; contenido de cada software no revisado). Sin frontend propio que convertir.

- `hefesto-academia-moodle-supabase` (2026-10-27)
- `hefesto-acceso-remoto-wireguard` (2026-10-18)
- `hefesto-actas-hedgedoc-supabase` (2026-10-30)
- `hefesto-activos-snipeit-mariadb` (2026-10-30)
- `hefesto-agenda-easyappointments-mariadb` (2026-10-30)
- `hefesto-alertas-ntfy-supabase` (2026-10-27)
- `hefesto-analitica-metabase-supabase` (2026-10-27)
- `hefesto-antispam-rspamd` (2026-10-30)
- `hefesto-apps-internas-appsmith` (2026-10-30)
- `hefesto-archivo-paperless-supabase` (2026-10-30)
- `hefesto-atencion-chatwoot-supabase` (2026-10-27)
- `hefesto-base-datos-baserow` (2026-10-30)
- `hefesto-biblioteca-linkding-supabase` (2026-10-30)
- `hefesto-boletines-listmonk-supabase` (2026-10-27)
- `hefesto-boveda-vaultwarden-sqlite` (2026-10-30)
- `hefesto-comunidad-discourse` (2026-10-30)
- `hefesto-correo-mailu` (2026-10-30)
- `hefesto-crm-dolibarr-mariadb` (2026-10-27)
- `hefesto-diagnostico-red-openspeedtest` (2026-10-27)
- `hefesto-diagramas-drawio` (2026-10-30)
- `hefesto-dify-ia-aplicada` (2026-10-18)
- `hefesto-distribuidora-odoo` (2026-10-17): Odoo 19 CE; reemplaza a la Next `hefesto-distribuidora`
- `hefesto-encuestas-limesurvey-mariadb` (2026-10-30)
- `hefesto-enlaces-shlink-supabase` (2026-10-27)
- `hefesto-eventos-pretix-supabase` (2026-10-30)
- `hefesto-facturacion-chile-libredte` (2026-10-20)
- `hefesto-finanzas-actual-budget` (2026-10-30)
- `hefesto-firmas-docuseal-supabase` (2026-10-30)
- `hefesto-flujos-node-red` (2026-10-27)
- `hefesto-formularios-formbricks` (2026-10-30)
- `hefesto-ideas-fider-supabase` (2026-10-27)
- `hefesto-identidad-authentik` (2026-10-18)
- `hefesto-inventario-homebox-supabase` (2026-10-20)
- `hefesto-mantenciones-odoo` (2026-10-17): Odoo 19 CE; reemplaza a la Next `hefesto-mantenciones`
- `hefesto-marketing-mautic-mysql` (2026-10-27)
- `hefesto-metricas-umami-supabase` (2026-10-30)
- `hefesto-monitor-uptime-kuma` (2026-10-27)
- `hefesto-notas-memos-supabase` (2026-10-27)
- `hefesto-observabilidad-ia-langfuse` (2026-10-27)
- `hefesto-observabilidad-signoz` (2026-10-30)
- `hefesto-publicaciones-ghost-mysql` (2026-10-30)
- `hefesto-radar-freshrss-supabase` (2026-10-30)
- `hefesto-respaldo-kopia` (2026-10-27)
- `hefesto-reuniones-rallly-supabase` (2026-10-27)
- `hefesto-secretos-infisical` (2026-10-18)
- `hefesto-secretos-privatebin-supabase` (2026-10-30)
- `hefesto-seguridad-crowdsec` (2026-10-18)
- `hefesto-soporte-odoo` (2026-10-17): port Odoo de soporte (HANDOFF, subdominio soporte.hefesto.cl); sin README
- `hefesto-suscripciones-wallos-sqlite` (2026-10-30)
- `hefesto-taller-odoo` (2026-10-27): módulo Odoo 18; port de `hefesto-taller-v2.1`
- `hefesto-tareas-vikunja-supabase` (2026-10-30)
- `hefesto-tiempo-kimai-mariadb` (2026-10-30)
- `hefesto-traducciones-libretranslate` (2026-10-27)
- `hefesto-transferencias-gokapi-sqlite` (2026-10-30)
- `hefesto-utilidades-it-tools` (2026-10-30)
- `hefesto-vault-onedrive-api-2fa-v3` (2026-10-27)
- `hefesto-vigilancia-changedetection` (2026-10-30)
- `hefesto-vps-administrado-coolify` (2026-10-27)
- `hefesto-wiki-bookstack-mariadb` (2026-10-30)

## 3.E Infraestructura, docs, config, personal

- `ci-xeon` (2026-10-29): CI propio del Xeon (despachador, tren de PR, bot Telegram)
- `configsync` (2026-10-20): sincroniza la configuración personal entre equipos
- `infra-contabo` (2026-11-14): endurecimiento del VPS Contabo (Ansible + SOPS)
- `scripts` (2026-11-04): scripts sueltos (`publicar-ramas`)
- `ecosistema-obsidian` (2026-10-11): genera el vault Obsidian del ecosistema
- `notion-obsidian` (2026-09-14): sincroniza Notion hacia Obsidian
- `prompts-contabo` (2026-10-17): prompts y especificaciones de diseño (txt/md), sin código de aplicación; PLpgSQL solo por un esquema
- `hefesto-registro` (2026-10-27): esquema PostgreSQL del registro de tenants + `isla-control`
- `l2farm` (2026-10-17): autofarm por visión para Lineage 2: proyecto personal sin relación con el negocio

## 3.F Duplicados o variantes

- `flota-vehiculos` (2026-10-18): README idéntico (hash) a `hefesto-app-flota-vehiculos`
- `fotografia` (2026-10-18): README idéntico a `hefesto-app-fotografia`
- `gimnasio` (2026-10-18): README idéntico a `hefesto-app-gimnasio`
- `guarderia` (2026-10-18): README idéntico a `hefesto-app-guarderia`
- `imprenta` (2026-10-18): README idéntico a `hefesto-app-imprenta`
- `hefesto-pos-source` (2026-10-17): POS 2.1 de demostración; antecesor de `hefesto-pos` (README distinto, misma estructura Next)
- `hefesto-academia` (2026-10-27): mismo kit Moodle que `hefesto-academia-moodle-supabase` (README distinto, mismo título)
- `hefesto-libredte-facturacion` (2026-10-18): mismo kit LibreDTE que `hefesto-facturacion-chile-libredte` (mismo encabezado, hash distinto)
- `hefesto-coolify-vps-gestionado` (2026-10-18): README idéntico (hash) a `hefesto-vps-administrado-coolify`
- `hefesto-auditoria-saint-patrick` (2026-10-18): README idéntico en encabezado a `spaudit-corregido` (versión HTML de la misma auditoría)
- `arcop-open-gen-auditor-sistema-completo` (2026-11-05): mismo README que `hefesto-arcop-open-gen-auditor` (empujado un día después; cuál es canónico, no verificado)
- `storage-onedrive-docker-2fa` (2026-10-17): probable antecesor de `hefesto-vault-onedrive-api-2fa-v3` (mismo stack OneDrive+Rclone+Authelia; no verificado)

## 3.X Otra entidad (no analizados)

- `demo-engine` (2026-10-10): fork de `muni-graneros/demo-engine` (API de GitHub, campo parent)
- `laravel-anonimizacion` (2026-10-10): fork de `muni-graneros/laravel-anonimizacion`
- `laravel-arcop-panel` (2026-10-16): fork de `muni-graneros/laravel-arcop-panel`
- `venta-puestos` (2026-10-26): README: sistema municipal de ferias de la Municipalidad de Graneros (marcado OBSOLETO)

## 4. Qué significa «convertir» y «conectar»

**El número real no es 148.** Con interfaz propia que un usuario usa hay 45 repos; de ellos 27 son las apps verticales de Hefesto Studio (Nuxt/Vue) y solo 18 son sistemas de otro tipo. Los otros 101 no tienen interfaz que migrar.

### Convertir a Astro + React

| Situación | Repos | Detalle |
|---|---|---|
| Next.js que migraría a Astro+React | 8 repos (9 apps) + 1 variante (`hefesto-pos-source`, F) | pos, arriendos, cotizaciones, reservas, soporte-supabase-odoo, taller-v2.1, distribuidora-y-mantenciones (2 apps), ordenia. Cuatro de ellas (taller, distribuidora, mantenciones, soporte) ya tienen un port a Odoo cuyos README dicen que «la lógica de la Next.js se descarta»: convertirlas duplicaría lo que Odoo ya reemplaza |
| Ya Astro+React | 3 | calify-fit, portafolio, hefesto-studio-docker |
| Nuxt/Vue (vetado por la política: Vue sin excepción) | 27 | las 27 `hefesto-app-*`; requieren reescribir el frontend a React/Inertia o Blade, no «convertir» una app Next; backend Laravel ya existe |
| React+Vite (no Astro) | 3 | recordatorios-mvp, hefesto-lead-finder, hefesto-arcop-open-gen-auditor; funcionan con React, migrar a Astro es opcional y no aporta si son SPAs tras login |
| Laravel Filament/Livewire o Inertia | 3 | calify-fit-api, recordatorios, hefesto-portal; por política (tres capas) no pasan a Astro: el panel privado es Filament y la app pública es Inertia+React |
| JS vanilla | 1 | hefesto-probanza |
| Nada que convertir | 101 | B, C, D, E, F y otra entidad |

### Conectar al núcleo (Rust/Wasm, gateway Go, módulo Python)

Lógica hallada hoy que el núcleo reemplazaría, por greps (verificada solo donde se cita archivo):

- **IVA/totales a mano:** `hefesto-cotizaciones-supabase-odoo` (`lib/domain.ts`, `taxRate:19`), `hefesto-taller-v2.1-supabase-odoo` (`lib/workshop-v1.ts`, `*1.19`), `hefesto-distribuidora-y-mantenciones` (`hefesto-distribuidora/lib/domain.ts`, `*1.19`). Tres repos, y dos de ellos ya tienen sustituto Odoo.
- **RUT:** solo `hefesto-portal` (`app/Rules/Rut.php`, PHP) tiene validación con módulo 11 hallada; `hefesto-pos/lib/odoo/partners.ts` menciona RUT (no leído si valida). En las Next restantes no se halló.
- **Hash de contraseñas propio en Node:** las 5 Next `*-supabase-odoo` y `distribuidora-y-mantenciones` (2 apps) en `portable/server.mjs` (scrypt + sha256 + timingSafeEqual); `hefesto-pos/middleware.ts` y `ordenia/lib/hash.ts` (sha256). `hefesto-lead-finder` usa argon2id en Python.
- **Cifrado propio:** `calify-fit` (AES-GCM+PBKDF2 en el navegador; encaja en Wasm), `recordatorios` (`EncryptedSeguro`), `calify-fit-api` (casts `encrypted`); en Laravel ya viene de `hefesto/laravel-shared`, así que el núcleo Rust no lo reemplazaría sin otra capa.
- **Índice ciego:** no se halló ninguna implementación (grep `blind_index|blindIndex`: 0).
- **DTE:** ningún sistema propio emite DTE; la facturación está en el kit LibreDTE (D). Por tanto el módulo DTE del núcleo no tiene consumidor hoy entre los repos.
- **Apps Nuxt+Laravel (27):** no verificado; el backend Laravel ya usa `hefesto/laravel-shared`? No leído.

Resumen de «conectar»: consumidores reales hoy = como máximo los 8 repos Next (IVA/hash) + `hefesto-portal` (RUT) + `calify-fit` (cripto cliente); la gran mayoría (B, C, D, E, F, kits Odoo) no tiene qué conectar. Los 27 Nuxt/Vue no verificados pueden cambiar la cifra.

## 5. Dudas y puntos no verificados

- Los 27 `hefesto-app-*` no se grepearon (no hay checkout; llamadas de API acotadas). Son frontend Nuxt/Vue, vetado por la política; queda por decidir si se reescriben y a qué.
- `demo-engine`, `laravel-anonimizacion`, `laravel-arcop-panel` son forks de repos de `muni-graneros` dentro de la cuenta personal, y `venta-puestos` es municipal: mezcla de entidades. No se analizaron.
- `hefesto-laravel-arcop-panel` tiene descripción casi igual a `laravel-arcop-panel` (muni): no se comparó el código para no entrar en la otra entidad; posible reetiquetado.
- Cuál de `recordatorios` (Laravel) y `recordatorios-mvp` (React+Vite+Supabase) es el canónico: no verificado; ambos son A.
- `hefesto-arcop-open-gen-auditor` vs `arcop-open-gen-auditor-sistema-completo`: mismo README; no se comparó el árbol.
- `hefesto-vault-onedrive-api-2fa-v3` tiene consola web propia (README); se clasificó D, pero podría ser A. No se leyó su UI.
- `hefesto-auditoria-saint-patrick` / `spaudit-corregido`: parecen trabajo para un colegio; no verificado de qué entidad.
- `l2farm` no tiene relación con el negocio; `prompts-contabo` y `hefesto-soporte-odoo` (sin lenguaje ni README) son candidatos a archivar.
- Sin checkout local: 48 repos (los `hefesto-app-*`, 5 duplicados, `ai-core`, `ci-xeon`, etc.); para ellos solo hay listado raíz y README. Versiones de Next/Astro no verificadas.
- Ningún repo declara un núcleo Rust/Wasm, gateway Go o módulo Python compartido en sus dependencias; no se halló dónde viviría ese núcleo.
