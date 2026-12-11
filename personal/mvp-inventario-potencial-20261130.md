# Inventario de los 83 MVP, estado de las herramientas Hefesto y piloto (30-nov-2026)

Entidad: Hefesto (cuenta personal). Informe de solo lectura: no se editó ningún repo, no se instaló nada ni se corrió
ninguna suite, build ni Docker (Xeon con carga ~32). Marcas: **[V]** verificado en archivos/git hoy; **[I]** inferencia
mía (mercado, licencias upstream de memoria, esfuerzo).

## 0. Hallazgos que cambian el plan

1. **Ninguno de los 83 MVP es un proyecto scaffold** (`scaffold.json`/`mvp.json`: 0 hallazgos) [V]. `scaffold graduar` v1 solo
   acepta proyectos scaffold sobre Postgres de Supabase; los demás los marca `rechazado`. Hoy no puede graduar nada de esta carpeta.
2. **El «transcriptor/traductor de código» no existe como herramienta** [V]. Lo más parecido es `scaffold import` (compilador
   de esquema a módulo, sin LLM que escriba código). El «compilador cas-to-hefesto» (VB6/SQL Server → Hefesto) es solo un
   documento de arquitectura en `~/Dev/proyectos/` (no hay `--source=cas` en ninguna rama) y es municipal (Graneros): no mezclar.
   `transcriptor-plan` es un subagente de Claude Code, no producto.
3. **Los 5 MVP «supabase-odoo» (reservas, cotizaciones, arriendos, soporte, taller) y pos-source guardan todo el negocio en un
   `state jsonb`** (2 tablas, una de sesiones) [V en los 7: reservas, cotizaciones, arriendos, soporte, taller, pos-source y distribuidora/mantenciones].
   `scaffold import` lee DDL/ORM: sacaría un IR casi vacío. Su dominio está en `lib/domain.ts` (TypeScript) y no hay parser de dominio.
4. **53 de 83 son empaquetado de software libre (B)**: no se traducen; se despliegan (Coolify / `hefesto desplegar`, aún en spec).
5. El único candidato limpio para `import` es **app-veterinaria** (Laravel, 18 migraciones, 16 modelos) [V].

## 1. Herramientas de Hefesto: qué hacen y en qué estado están

Repo `~/Dev/personal/hefesto-scaffold`. `origin/develop` = a62d497a (28-nov); el checkout local de `main/develop` está atrasado [V].

### 1.1 `scaffold import` y `scaffold module`
- Estado: rama `feature/scaffold-import` (07da5036, 27-nov) **empujada a origin; PR #141 ABIERTO**, no mergeado a develop [V].
  Informe de aprobación (26-nov): todos los carriles APROBADOS por Opus, suites y PHPStan 8 verdes sobre 8b19ff4; luego se
  sumaron OpenAPI, endurecimiento, módulo `.tsp` (ramas `feature/import-*`, todas en origin). El informe pendiente dice: sin
  push al aprobarse, `develop` con 3 fallos previos (ya hay PRs #148/#149 mergeados que arreglan MariaDB y `tainted-filename`; 7 avisos de composer audit sin cerrar al 26-nov) [V parcial].
  Memoria: #141 esperaba el arreglo de `COMPOSER_GH_TOKEN` (404 en paquetes privados) [V en memoria, no re-comprobado hoy].
- Entrada aceptada: un directorio (o `https://github.com/<owner>/<repo>`) con **esquema declarado**: SQL DDL (incl.
  `supabase/migrations`), Prisma, TypeORM, Drizzle, Django, SQLAlchemy, **Laravel (migraciones/modelos)**, OpenAPI.
  Nunca ejecuta el código ni lee `.env`, dumps con datos ni `vendor/node_modules`. LLM solo opcional (`--llm`), solo sobre el resumen estructural.
- Salida: IR validado (`modulo-ir-v1`) → módulo portable `presets/modulos/<slug>/` con migraciones (PG y MariaDB), modelos con
  `EncryptedSeguro` + hash de búsqueda para PII, scope de tenant (+RLS en PG), Policies, Resources Filament 5, tests y un
  módulo FastAPI; `scaffold module add|list|verify` lo instala en un proyecto. Determinista (mismo IR, mismos bytes).
- Qué no hace: no traduce lógica de negocio (solo overlay LLM acotado), no genera `frontend/`, ni Rust, ni paneles B2B; el step-up MFA y el panel ARCOP son contratos «fail-closed» porque esos paquetes no existen [V, informe].
- Falta para usarla de verdad: mergear #141 a develop (CI al Xeon), un caso real que no sea fixture (hoy solo fixtures y el módulo
  `veterinaria`), y decidir qué pasa con el frontend de cada MVP.

### 1.2 «Graduar» (G1–G5): MVP → producción
- Spec APROBADA por César (28-nov): `bin/scaffold graduar <ruta> [--motor=postgres|mariadb] [--plan] [--canal] [--verificacion|--corte]`.
  Decisiones: Postgres por omisión (MariaDB opcional), datos reales solo con aprobación del cliente registrada (Ley 21.719),
  sin E2E no se gradúa, público Astro+islas React+Sanctum [V].
- **Entrada v1: solo proyectos scaffold con `scaffold.json`+`mvp.json` y E2E aprobados sobre Postgres de Supabase.** MVP Supabase-puro
  (sin scaffold) quedó **fuera de v1** (v2) [V]. La entrada la produce `hefesto mvp` (fábrica, dev-1b), que **sigue en spec** [V memoria].
- Carriles: G1 núcleo, G2 datos (anonimizador, copia PG→PG), G3 compuerta, G4 corte (aprobación cliente, cifrado age, volcado),
  G5 MariaDB. Estado hoy: `feature/graduar` = 6ed72b39 (integra G4: APROBADO Fable r5 + Codex r6, 1178 tests, PHPStan 0) en origin;
  `feature/graduar-g5` local 5bc8a456 va **10 commits por delante de su remoto** (1ac07617), es decir sin empujar [V]. Sin PR de graduar abierto [V: la lista de PR no lo muestra].
  Pendientes: graduar-contrato-v1 (schema canónico en infra-contabo), graduar-datos-demo, G2 endurecimiento, spec evidencia-21719 (E1/E2/E4/E6) [V avance 29-nov].
- Falta para usarla: mergear la cadena a develop, tener un MVP scaffold de verdad (fábrica), E2E Playwright (ningún MVP los tiene), `hefesto desplegar` (spec, infra-contabo) y el corte necesita la aprobación del cliente.

### 1.3 Otras piezas relacionadas
- `hefesto mvp` (fábrica): spec aprobada, anexo (d) 29-nov; F1 catálogo y F2 exportar en ramas. Sin construir lo central [V ramas].
- «Rescatar mi sitio» (R3/R4, motor de import para WordPress/Woo/Odoo): spec en escritura; es lo que sí migraría Odoo→núcleo [V avance 29-nov].
- `hefesto-mvps-coolify`: despliega `apps.tsv` (54 apps MVP) en Coolify: el camino real de los kits B hoy.

## 2. Inventario de los 83 MVP (`~/Dev/personal/mvp`)

Tipos: **A** código propio de negocio · **B** empaquetado de software libre de terceros · **C** módulos Odoo (o Odoo+Supabase).
«Archivos» = `git ls-files` (los marcados «sin git» son carpetas sin repositorio: conteo del sistema de archivos). Último commit = fecha.
«¿Lo toma la herramienta?» refiere a `import`/`graduar`. Licencia B = **[I] de memoria sobre el upstream**; solo la nota «local» es lo que dice un LICENSE del repo (suele ser la licencia de la configuración de despliegue, no la del software).
Duplicados: `academia` y `academia-moodle-supabase` (mismo kit); 4 carpetas `soporte-odoo*` son worktrees del mismo repo; `lead-finder-coolify` ya volvió al núcleo.
`MOVIDOS.tsv` (83 filas): mapea ruta antigua `~/Dev/personal/hefesto-*` a `mvp/hefesto-*`; sin otras columnas.

Resumen: B 53 + 2 mixtos · A 17 · C 10 · vacío 1.

| MVP | Tipo | Stack | Archivos | Último commit | ¿Lo toma la herramienta? | Licencia |
|---|---|---|---|---|---|---|
| `academia` | B | Compose + imagen oficial/propia de un tercero | 26 | 2026-10-19 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (Moodle) [local: MIT License Copyright ] |
| `academia-moodle-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 41 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (Moodle) [local: MIT License Copyright ] |
| `actas-hedgedoc-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 34 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (HedgeDoc; archivo local AGPL) [local: GNU AFFERO GENERAL PUB] |
| `activos-snipeit-mariadb` | B | Compose + imagen oficial/propia de un tercero (MariaDB) | 33 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Snipe-IT) |
| `agenda-easyappointments-mariadb` | B | Compose + imagen oficial/propia de un tercero (MariaDB) | 30 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (Easy!Appointments) |
| `alertas-ntfy-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 37 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2/GPL-2 (ntfy) |
| `analitica-metabase-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 35 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Metabase OSS) |
| `antispam-rspamd` | B | Compose + imagen oficial/propia de un tercero | 26 | 2026-10-18 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2 (Rspamd) |
| `apps-internas-appsmith` | B | Compose + imagen oficial/propia de un tercero | 31 | 2026-10-17 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2 (Appsmith CE) |
| `app-veterinaria` | A | Laravel (api) + Nuxt/Vue (web), PG, Redis, Authentik | 157 | 2026-10-22 | SÍ (el mejor): parser php_laravel sobre 18 migraciones y 16 modelos; el front Nuxt no se traduce (Vue vetado), se rehace en Inertia/React o Astro | propia (sin LICENSE) |
| `archivo-paperless-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 32 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (Paperless-ngx) |
| `arriendos-odoo` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 4 (sin git) | sin git | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `arriendos-supabase-odoo` | A + C (puente Odoo) | Next 16 + React 19 + Drizzle (D1) + Supabase (1 migración, 2 tablas: `state jsonb` + sesiones) + módulo Odoo | 152 | 2026-10-26 | PARCIAL/NO: esquema = contenedor JSONB (IR casi vacío); dominio en lib/domain.ts sin parser; no es proyecto scaffold (graduar v1 lo rechaza) | propia (sin LICENSE) |
| `atencion-chatwoot-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 34 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Chatwoot CE) |
| `base-datos-baserow` | B | Compose + imagen oficial/propia de un tercero | 22 | 2026-10-17 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Baserow core) |
| `biblioteca-linkding-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 31 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Linkding) |
| `boletines-listmonk-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 37 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (listmonk) |
| `boveda-vaultwarden-sqlite` | B | Compose + imagen oficial/propia de un tercero | 27 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Vaultwarden) |
| `bundle` | A (infra interna) | Python, plantilla de bundle por tenant WP+Woo+Odoo | 255 | 2026-10-26 | NO: tooling; nada desplegable aún | propia (sin LICENSE) |
| `comunidad-discourse` | B | Compose + imagen oficial/propia de un tercero | 22 | 2026-10-17 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-2 (Discourse; archivo local GPL) [local: GNU GENERAL PUBLIC LIC] |
| `correo-mailu` | B | Compose + imagen oficial/propia de un tercero | 38 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Mailu) |
| `cotizaciones-odoo` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 4 (sin git) | sin git | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `cotizaciones-supabase-odoo` | A + C (puente Odoo) | Next 16 + React 19 + Drizzle (D1) + Supabase (1 migración, 2 tablas: `state jsonb` + sesiones) + módulo Odoo | 152 | 2026-10-26 | PARCIAL/NO: esquema = contenedor JSONB (IR casi vacío); dominio en lib/domain.ts sin parser; no es proyecto scaffold (graduar v1 lo rechaza) | propia (sin LICENSE) |
| `crm-dolibarr-mariadb` | B | Compose + imagen oficial/propia de un tercero (MariaDB) | 19 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (Dolibarr) |
| `diagnostico-red-openspeedtest` | B | Compose + imagen oficial/propia de un tercero | 27 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (OpenSpeedTest; archivo local MIT) [local: MIT License Copyright ] |
| `diagramas-drawio` | B | Compose + imagen oficial/propia de un tercero | 28 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2 (draw.io) |
| `distribuidora-odoo` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 22 | 2026-10-14 | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `distribuidora-y-mantenciones` | A (+puente Odoo) | Next + Drizzle/D1 x2 apps (distribuidora, mantenciones) | 281 | 2026-10-18 | PARCIAL/NO: mismo patrón de estado agregado; 2 apps en un repo | propia (sin LICENSE) |
| `documentos-nextcloud-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 39 (sin git) | sin git | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Nextcloud); config MIT local [local: MIT License - deployme] |
| `encuestas-limesurvey-mariadb` | B | Compose + imagen oficial/propia de un tercero (MariaDB) | 32 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-2 (LimeSurvey) |
| `enlaces-shlink-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 40 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Shlink) |
| `eventos-pretix-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 46 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3/Apache-2 (pretix; archivo local de licencias) [local: Licensing of pretix ==] |
| `facturacion-chile-libredte` | B | Compose + imagen oficial/propia de un tercero | 37 | 2026-10-19 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (LibreDTE; archivo local AGPL) [local: GNU AFFERO GENERAL PUB] |
| `finanzas-actual-budget` | B | Compose + imagen oficial/propia de un tercero | 34 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Actual Budget; archivo local MIT) [local: Copyright James Long P] |
| `firmas-docuseal-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 28 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (DocuSeal) |
| `flujos-node-red` | B | Compose + imagen oficial/propia de un tercero | 19 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2 (Node-RED) [local: Copyright OpenJS Found] |
| `formularios-formbricks` | B | Compose + imagen oficial/propia de un tercero | 31 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 con módulos EE (Formbricks) [local: Copyright (c) 2024 For] |
| `hermes` | A (herramienta interna) | Python, bridge Discord/Telegram | 41 | 2026-10-20 | NO: no es app de negocio | propia (sin LICENSE) |
| `home-sentinel` | A (spec, sin código) | — | 4 | 2026-11-22 | NO: solo diseño; personal/hogar | propia (sin LICENSE) |
| `ia-aplicada-dify` | B | Compose + imagen oficial/propia de un tercero | 39 (sin git) | sin git | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2 modificada con restricciones multi-tenant (Dify) [verificar] |
| `ideas-fider-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 31 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Fider) |
| `inventario-homebox-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 28 | 2026-10-18 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Homebox; archivo local AGPL) [local: GNU AFFERO GENERAL PUB] |
| `lead-finder-coolify` | A | Python (FastAPI) + PostgreSQL, 379 archivos de código | 492 | 2026-10-29 | PARCIAL: el parser python_orm podría extraer el esquema, pero ya se devolvió al núcleo (29-nov, R11): no es MVP a graduar | propia (sin LICENSE) |
| `mantenciones-odoo` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 22 | 2026-10-14 | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `marketing-mautic-mysql` | B | Compose + imagen oficial/propia de un tercero | 26 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (Mautic) [local: Configuracion y docume] |
| `metricas-umami-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 34 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Umami) |
| `monitor-uptime-kuma` | B | Compose + imagen oficial/propia de un tercero | 27 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Uptime Kuma) |
| `mvps-coolify` | A (infra interna) | Herramienta que despliega apps.tsv en Coolify | 83 | 2026-10-18 | NO: es el desplegador de los MVP, no un MVP | propia (sin LICENSE) |
| `notas-memos-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 34 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Memos; archivo local MIT) [local: MIT License Copyright ] |
| `observabilidad-ia-langfuse` | B | Compose + imagen oficial/propia de un tercero | 25 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Langfuse) |
| `observabilidad-signoz` | B | Compose + imagen oficial/propia de un tercero | 44 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT + carpeta ee (SigNoz) |
| `pos-source` | A | Next 16 + Drizzle/D1, estado agregado | 121 | 2026-10-17 | PARCIAL: Drizzle con 2 tablas (agregado JSON); el dominio vive en lib/*.ts, sin parser de dominio; reescritura guiada por spec | propia (sin LICENSE) |
| `probanza` | A | Node (.mjs), sin dependencias; panel de evidencia ARCOP | 52 | 2026-10-18 | NO: no tiene esquema de BD que importar; es producto del núcleo (probanza), se integra a mano | propia (sin LICENSE) |
| `proyectos-openproject-postgresql-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 46 (sin git) | sin git | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (OpenProject) [local: Configuracion y docume] |
| `publicaciones-ghost-mysql` | B | Compose + imagen oficial/propia de un tercero | 26 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (Ghost) |
| `radar-freshrss-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 31 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (FreshRSS) |
| `reservas-odoo` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 49 (sin git) | sin git | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `reservas-supabase-odoo` | A + C (puente Odoo) | Next 16 + React 19 + Drizzle (D1) + Supabase (1 migración, 2 tablas: `state jsonb` + sesiones) + módulo Odoo | 152 | 2026-10-26 | PARCIAL/NO: esquema = contenedor JSONB (IR casi vacío); dominio en lib/domain.ts sin parser; no es proyecto scaffold (graduar v1 lo rechaza) | propia (sin LICENSE) |
| `respaldo-kopia` | B | Compose + imagen oficial/propia de un tercero | 40 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2 (Kopia) |
| `reuniones-rallly-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 35 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Rallly; archivo local AGPL) [local: GNU AFFERO GENERAL PUB] |
| `s3-gateway-rclone-gdrive` | A (infra) | rclone + scripts, sin git | 8 (sin git) | sin git | NO | propia (sin LICENSE) |
| `secretos-infisical` | B | Compose + imagen oficial/propia de un tercero | 22 (sin git) | sin git | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT + ee (Infisical) |
| `secretos-privatebin-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 37 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | zlib/libpng (PrivateBin) [local: # License PrivateBin c] |
| `soporte-odoo` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 5 | 2026-10-14 | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `soporte-odoo-docs` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 8 | 2026-10-14 | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `soporte-odoo-extract` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 9 | 2026-10-14 | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `soporte-odoo-impl` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 25 | 2026-10-14 | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `soporte-supabase-odoo` | A + C (puente Odoo) | Next 16 + React 19 + Drizzle (D1) + Supabase (1 migración, 2 tablas: `state jsonb` + sesiones) + módulo Odoo | 152 | 2026-10-26 | PARCIAL/NO: esquema = contenedor JSONB (IR casi vacío); dominio en lib/domain.ts sin parser; no es proyecto scaffold (graduar v1 lo rechaza) | propia (sin LICENSE) |
| `studio` | A (sitio web) | Sitio Hefesto Studio (dist, modules, Docker), sin git | 2089 (sin git) | sin git | NO: web de marca, no módulo de negocio | propia (sin LICENSE) |
| `studio-codigo` | A (sitio web) | Web unificada, sin git | 1935 (sin git) | sin git | NO | propia (sin LICENSE) |
| `suscripciones-wallos-sqlite` | B | Compose + imagen oficial/propia de un tercero | 28 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (Wallos; archivo local GPL) [local: GNU GENERAL PUBLIC LIC] |
| `taller-odoo` | C | Módulo(s) Odoo 18/19 CE (Python) + compose; datos semilla | 35 | 2026-10-26 | NO: es Odoo; el camino inverso («Rescatar Gestión») aún no existe | Odoo CE (LGPL-3) + código propio |
| `taller-v2.1-supabase-odoo` | A + C (puente Odoo) | Next 16 + React 19 + Drizzle (D1) + Supabase (1 migración, 2 tablas: `state jsonb` + sesiones) + módulo Odoo | 168 | 2026-10-26 | PARCIAL/NO: esquema = contenedor JSONB (IR casi vacío); dominio en lib/domain.ts sin parser; no es proyecto scaffold (graduar v1 lo rechaza) | propia (sin LICENSE) |
| `tareas-vikunja-supabase` | B | Compose + imagen oficial/propia de un tercero (Supabase como BD) | 28 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Vikunja) |
| `tiempo-kimai-mariadb` | B | Compose + imagen oficial/propia de un tercero (MariaDB) | 26 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Kimai) |
| `traducciones-libretranslate` | B | Compose + imagen oficial/propia de un tercero | 24 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (LibreTranslate; archivo local AGPL) [local: GNU AFFERO GENERAL PUB] |
| `transferencias-gokapi-sqlite` | B | Compose + imagen oficial/propia de un tercero | 24 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | AGPL-3 (Gokapi) |
| `utilidades-it-tools` | B | Compose + imagen oficial/propia de un tercero | 26 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | GPL-3 (fork IT-Tools; archivo local GPL) [local: GNU GENERAL PUBLIC LIC] |
| `vault-onedrive-api-2fa-v3` | B/A | Compose OneDrive+rclone+File Browser+Authelia + API pequeña | 44 | 2026-10-17 | NO: infraestructura, no modelo de datos | ? |
| `verticales` | vacío | solo .git, sin archivos | 0 | 2026-11-14 | NO | Odoo CE (LGPL-3) + código propio |
| `vigilancia-changedetection` | B | Compose + imagen oficial/propia de un tercero | 26 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | Apache-2 (changedetection.io) [local: Apache License] |
| `vps-administrado-coolify` | B/servicio | Kit de operación Coolify | 23 | 2026-10-17 | NO: servicio gestionado | ? |
| `wiki-bookstack-mariadb` | B | Compose + imagen oficial/propia de un tercero (MariaDB) | 29 | 2026-10-26 | NO: código ajeno (ni está en el repo); va por Coolify/desplegar | MIT (BookStack) |

Observaciones del inventario [V]: los 53 B usan imágenes oficiales fijadas por digest, sin código del tercero en el repo.
Los 5 `*-supabase-odoo` comparten la misma plantilla (152–168 archivos; Next 16, React 19, Drizzle 0.45, vite 8) y solo cambian el
dominio. Los `*-odoo` sin git (arriendos, cotizaciones, reservas) son 4–49 archivos de plantillas/semillas. Casi todo se commiteó
en octubre; nada de la carpeta tiene CI propio útil (0–1 archivos en `.github`) ni E2E Playwright.

**Licencias de los B (alerta [I])**: AGPL-3 (Nextcloud, Metabase OSS, Vaultwarden, listmonk, Snipe-IT, HedgeDoc, Formbricks, DocuSeal,
Kimai, Vikunja, FreshRSS, Homebox, Rallly, LibreTranslate, Gokapi, LibreDTE, pretix parcial, Fider) y GPL (Moodle, Dolibarr, Mautic,
OpenProject, LimeSurvey, Discourse, Paperless, Wallos, IT-Tools). Ofrecerlos **como servicio gestionado sin modificar el código** es el
modelo previsto y no obliga a liberar nada propio; **incrustar su código en el núcleo Hefesto, o venderlo modificado como producto**,
sí dispara copyleft (AGPL: también por uso en red). Regla: no embeber; hablarles por API (el benchmark ya lo dice para LibreDTE);
cualquier parche propio a un AGPL debe publicarse. Dify tiene licencia «modificada» con restricciones de multi-tenant: leerla antes de revender. Verificar cada LICENSE real antes de vender.

## 3. Potencial de venta (pymes chilenas)

Base: benchmark global (29-nov) y precios de rescate (29-nov). Estudio de mercado propio: no hay; los puntajes son **[I]**
míos. Criterios, 1 a 5 (5 = mejor para vender): **Dolor** (necesidad real y frecuente), **Pago** (disposición a pagar recurrente),
**Compet.** (5 = poca competencia/barata de superar), **Falta** (5 = poco para producción), **Núcleo** (encaje con el núcleo Hefesto
y el plan Básico/Intermedio/Premium), **Chile** (SII, Webpay, WhatsApp, Ley 21.719). Total sobre 30; empates por Dolor.

| # | MVP | Dolor | Pago | Compet. | Falta | Núcleo | Chile | Total | Por qué (y qué lo frena) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `pos-source` (Hefesto POS 2.1) | 5 | 4 | 2 | 2 | 5 | 4 | 22 | Ventas, caja, stock, fiados, compras: es el corazón del plan Básico/Intermedio. Compite con Bsale/Defontana/eleventa. Frena: sin boleta/factura SII ni Webpay (benchmark brecha #5, crítica), estado JSONB en D1, sin multi-bodega. |
| 2 | `facturacion-chile-libredte` (DTE como servicio) | 5 | 4 | 2 | 3 | 3 | 5 | 22 | Sin DTE no hay venta formal. Frena: AGPL (solo servicio/API, no embeber), el benchmark prefiere proveedor (OpenFactura/Bsale) antes que SII directo; certificación SII y custodia de certificados digitales de clientes. |
| 3 | `taller-v2.1-supabase-odoo` | 4 | 4 | 4 | 3 | 4 | 3 | 22 | Vertical con flujo completo (recepción, presupuesto, repuestos, garantías, caja); pocos rivales a precio pyme [I]. Frena: JSONB, sin DTE, hay que rehacerlo en el núcleo. |
| 4 | `app-veterinaria` | 4 | 4 | 3 | 3 | 5 | 3 | 22 | Ya es Laravel (única apta para `import`); fichas, vacunas, agenda, venta. Frena: front Nuxt/Vue (vetado), tutores = datos personales (Ley 21.719), «Lo que el sistema NO hace» sin revisar. |
| 5 | `atencion-chatwoot-supabase` | 4 | 3 | 3 | 4 | 4 | 4 | 22 | Es el «atención WhatsApp y redes» del plan Intermedio (MIT, sin copyleft). Kit listo; falta conectar WhatsApp Cloud API (cobro por mensaje) y marca. |
| 6 | `reservas-supabase-odoo` (+ `agenda-easyappointments`) | 4 | 4 | 2 | 3 | 4 | 4 | 21 | Agenda y abonos para servicios; los recordatorios por WhatsApp (brecha #9) y el abono Webpay lo hacen vendible. Competencia fuerte (Agendapro y similares [I]). |
| 7 | `respaldo-kopia` + `monitor-uptime-kuma` | 4 | 3 | 3 | 4 | 3 | 3 | 20 | Servicio gestionado recurrente (respaldo, estado público; benchmark #8). Margen alto, poco desarrollo; cuesta vender «lo invisible». |
| 8 | `firmas-docuseal-supabase` | 3 | 3 | 3 | 4 | 3 | 4 | 20 | Contratos firmados; firma simple (Ley 19.799) basta a muchas pymes, la avanzada exige certificadora. AGPL: solo servicio. Hay competencia local barata [I]. |
| 9 | `cotizaciones-supabase-odoo` | 4 | 3 | 2 | 3 | 4 | 3 | 19 | Dolor común, pero hay muchas alternativas gratuitas; sirve como pieza del paquete de gestión, no como producto aislado. |
| 10 | `distribuidora-y-mantenciones` | 4 | 4 | 3 | 2 | 3 | 3 | 19 | B2B mayorista y servicios preventivos: nicho con dolor real; 2 apps en 1 repo, sin README, mucho por revisar [V parcial]. |

Orden: por total y, en empate, por Dolor. Cifras de precio de referencia: Rescate Sitio 8 UF, Tienda 18 UF, Gestión desde 30 UF;
planes 1,5 / 3 / 7+ UF al mes (propuestos, sin aprobar en detalle). Nada de esto está validado con clientes.
**Fuera del ranking a propósito**: lead-finder (ya en el núcleo, es el embudo), probanza (eje de cumplimiento del núcleo), studio (sitio de marca).

## 4. Piloto propuesto: 3 MVP

Lo que se mide es la herramienta, no solo el MVP. Orden pensado para fallar barato y aprender:

1. **`app-veterinaria`** (positivo). `scaffold import <ruta> --module-version 0.1.0` (parser php_laravel) → `scaffold module verify` →
   proyecto scaffold nuevo (`entidad: hefesto`, Postgres) + `module add`. Dominio vendible (#4).
2. **`reservas-supabase-odoo`** (control negativo/borde, el más pequeño de los 5 Next). Correr `import` sobre el SQL y sobre
   `docs/API.md` si hay OpenAPI; registrar cuánto del dominio sale. Resultado esperado [I]: IR casi vacío → decide si vale construir un
   parser de dominio TS o si todos los `*-supabase-odoo` van por spec nueva (`reqs`) y reescritura. Dominio vendible (#6).
3. **`pos-source`** (el de mayor potencial, #1). No por import: por spec + módulo sobre el núcleo, usando el MVP como fuente de reglas
   (`lib/*.ts`) y las reglas monetarias como casos de prueba. Mide el costo real de «reescritura guiada» de un MVP JSONB.

Los B (libredte, chatwoot…) no entran al piloto de import: van por `hefesto-mvps-coolify`/`desplegar` y su criterio es «arranca y pasa humo».

**Criterio «funciona» (medible, por MVP; todo en worktree y por `carga-segura`, cuando el Xeon baje de carga):**
- Import: sale con código 0; `module verify <slug>` ok; ≥90 % de tablas/modelos del origen aparecen en el IR (conteo automático);
  100 % de columnas PII clasificadas en `encrypted_seguro`; el mismo origen dos veces da los mismos bytes.
- Calidad: Pest del proyecto resultante en verde, PHPStan nivel 8 `[OK]`, Pint 0, `registro:tratamiento --estricto`, migraciones en PG y MariaDB (`MigracionesPortablesTest`).
- Arranque: `docker compose up` sano, `/up` responde, migraciones + semillas sin error.
- Flujo principal en navegador (Playwright, roles accesibles): veterinaria = crear tutor+mascota → agendar → ficha → vacuna → venta;
  reservas = crear servicio → reservar → cobrar abono; pos = abrir caja → vender → devolución → cierre. WCAG 2.2 AA sin críticos.
- Graduar (solo si hay proyecto scaffold): `graduar --verificacion` termina `aprobado` con volcado anonimizado y conteos iguales.
- Registro de lo que NO tradujo la herramienta (reglas, front, integraciones) con horas humanas por MVP: es la métrica que decide si sigue el programa.

Prerrequisitos que hay que resolver antes: (a) mergear #141 y la cadena graduar a `develop` (o trabajar sobre un worktree de la rama integradora),
(b) Xeon bajo de carga, (c) para veterinaria, decidir front (Inertia/React o Astro) antes de que alguien lo construya,
(d) E2E Playwright de cada MVP no existen: se escriben en el piloto.

## 5. Qué NO verifiqué

- No ejecuté ninguna herramienta ni suite (orden de solo lectura y carga ~32): todo lo de §1 viene de informes, specs, ramas y `git`, no de correr `scaffold import`.
- No re-comprobé hoy el estado de CI de #141 ni si `COMPOSER_GH_TOKEN` se arregló; ni el contenido de PRs de graduar más allá de los primeros 15 PR listados.
- «Transcriptor»: busqué en `hefesto-scaffold`, `~/Dev/personal`, `~/Dev/proyectos`, reports y memoria; no apareció una herramienta con ese nombre. Si César se refiere a otra cosa (p. ej. el compilador CAS), hay que confirmarlo.
- Inventario: tipo y encaje salen de nombres, README, estructura y `package.json`/migraciones; abrí en detalle solo 6 repos A. No verifiqué que cada kit B arranque ni que sus imágenes existan; `distribuidora-y-mantenciones` no tiene README.
- Licencias upstream de §2: de memoria; solo las anotadas «local» vienen de un LICENSE del repo. Verificar antes de vender.
- Puntajes de §3: criterio mío; sin datos de mercado propios ni validación con clientes; precios de competencia solo los que cita el informe de precios.
- No miré worktrees de `~/ai-worktrees` más allá de ramas/commits vía git (no leí código de graduar ni del importador).
