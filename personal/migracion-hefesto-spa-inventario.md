# Migración buguenocesar92 → Hefesto-spa: inventario (3-dic-2026)

Solo nombres, nunca valores. Lectura con la cuenta personal. Alcance según César (vía Brain).

## Resumen
- A mover: 132 repos (44 privados, 88 públicos; 1 archivado: hefesto-arcop-open-gen-auditor).
- 119 no tienen nada fuera de la variable RUNNER_CI (o nada).
- Sin webhooks ni deploy keys en ninguno.
- Pages: solo portafolio (workflow, dominio propio cesarbugueno.dev; hay que revisar el dominio tras transferir).
- Secretos de repo (viajan con el repo): COMPOSER_GH_TOKEN (calify-fit-api, hefesto-cotizador, hefesto-scaffold), HEFESTO_READ_TOKEN (laravel-acceso, laravel-arcop-panel, laravel-mfa, laravel-ui, portal), CLOUDFLARE_API_TOKEN (calify-fit), IDENTIDAD_CANDADO_SAL (scaffold). Dependabot: COMPOSER_GH_TOKEN (calify-fit-api, cotizador).
- Environments: e2e-n8n (hefesto-bundle, secreto REGISTRO_READ_TOKEN), produccion (lead-finder, portal, registro), github-pages (portafolio).
- Variables: RUNNER_CI (mayoría), DESPLIEGUE_ISLA (portal, registro), CLOUDFLARE_ACCOUNT_ID (calify-fit).
- GHCR: no listado. La cuenta personal no tiene read:packages. En el código aparecen ghcr.io/buguenocesar92/hefesto-pos y hefesto-hermes; otros workflows usan ${{ github.repository }} (cambia solo al transferir, en minúsculas).
- Sin clasificar: spaudit-corregido (privado); César solo nombró spaudit-corregido-limpio.

## Repos con algo además de RUNNER_CI
| repo | visibilidad | secretos | dependabot | variables | environments | webhooks (host) | deploy keys | pages |
|---|---|---|---|---|---|---|---|---|
| arcop-open-gen-auditor-sistema-completo | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| calify-fit-api | PRIVATE | COMPOSER_GH_TOKEN | COMPOSER_GH_TOKEN | RUNNER_CI | - | - | - | - |
| calify-fit | PRIVATE | CLOUDFLARE_API_TOKEN | - | CLOUDFLARE_ACCOUNT_ID,RUNNER_CI | - | - | - | - |
| hefesto-arcop-open-gen-auditor | PRIVATE arch | - | - | RUNNER_CI | - | - | - | - |
| hefesto-bundle | PRIVATE | - | - | - | e2e-n8n[s:REGISTRO_READ_TOKEN v:]  | - | - | - |
| hefesto-cotizador | PRIVATE | COMPOSER_GH_TOKEN | COMPOSER_GH_TOKEN | RUNNER_CI | - | - | - | - |
| hefesto-home-sentinel | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-acceso | PRIVATE | HEFESTO_READ_TOKEN | - | - | - | - | - | - |
| hefesto-laravel-arcop-panel | PRIVATE | HEFESTO_READ_TOKEN | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-candados | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-mfa | PRIVATE | HEFESTO_READ_TOKEN | - | - | - | - | - | - |
| hefesto-laravel-panel-base | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-shared | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-ui | PRIVATE | HEFESTO_READ_TOKEN | - | - | - | - | - | - |
| hefesto-lead-finder | PRIVATE | - | - | - | produccion[s: v:]  | - | - | - |
| hefesto-portal | PRIVATE | HEFESTO_READ_TOKEN | - | DESPLIEGUE_ISLA | produccion[s: v:]  | - | - | - |
| hefesto-registro | PRIVATE | - | - | DESPLIEGUE_ISLA | produccion[s: v:]  | - | - | - |
| hefesto-scaffold | PRIVATE | COMPOSER_GH_TOKEN,IDENTIDAD_CANDADO_SAL | - | - | - | - | - | - |
| infra-contabo | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| patron-oportuno | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| portafolio | PUBLIC | - | - | - | github-pages[s: v:]  | - | - | workflow |

## Todos los repos a mover
| repo | visibilidad | secretos | dependabot | variables | environments | webhooks (host) | deploy keys | pages |
|---|---|---|---|---|---|---|---|---|
| arcop-open-gen-auditor-sistema-completo | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| calify-fit-api | PRIVATE | COMPOSER_GH_TOKEN | COMPOSER_GH_TOKEN | RUNNER_CI | - | - | - | - |
| calify-fit | PRIVATE | CLOUDFLARE_API_TOKEN | - | CLOUDFLARE_ACCOUNT_ID,RUNNER_CI | - | - | - | - |
| hefesto-academia-moodle-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-academia | PUBLIC | - | - | - | - | - | - | - |
| hefesto-acceso-remoto-wireguard | PRIVATE | - | - | - | - | - | - | - |
| hefesto-actas-hedgedoc-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-activos-snipeit-mariadb | PRIVATE | - | - | - | - | - | - | - |
| hefesto-agenda-easyappointments-mariadb | PUBLIC | - | - | - | - | - | - | - |
| hefesto-alertas-ntfy-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-analitica-metabase-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-anonimizador | PRIVATE | - | - | - | - | - | - | - |
| hefesto-antispam-rspamd | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-agencia-viajes | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-almacen | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-clinica-dental | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-clinica-salud | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-colegio | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-control-obras | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-escuela-musica | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-estudio-abogados | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-ferreteria | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-flota-vehiculos | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-fotografia | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-gimnasio | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-guarderia | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-imprenta | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-inmobiliaria | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-notaria | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-optica | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-panaderia | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-panel-operacion-cliente | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-parqueadero | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-peluqueria | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-portal-autoservicio | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-portal-onboarding | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-psicologia | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-restaurante | PUBLIC | - | - | - | - | - | - | - |
| hefesto-apps-internas-appsmith | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-veterinaria | PUBLIC | - | - | - | - | - | - | - |
| hefesto-app-vina | PUBLIC | - | - | - | - | - | - | - |
| hefesto-archivo-paperless-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-arcop-open-gen-auditor | PRIVATE arch | - | - | RUNNER_CI | - | - | - | - |
| hefesto-arriendos-supabase-odoo | PUBLIC | - | - | - | - | - | - | - |
| hefesto-atencion-chatwoot-supabase | PRIVATE | - | - | - | - | - | - | - |
| hefesto-auditoria-saint-patrick | PRIVATE | - | - | - | - | - | - | - |
| hefesto-base-datos-baserow | PUBLIC | - | - | - | - | - | - | - |
| hefesto-biblioteca-linkding-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-boletines-listmonk-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-boveda-vaultwarden-sqlite | PUBLIC | - | - | - | - | - | - | - |
| hefesto-bundle | PRIVATE | - | - | - | e2e-n8n[s:REGISTRO_READ_TOKEN v:]  | - | - | - |
| hefesto-comunidad-discourse | PUBLIC | - | - | - | - | - | - | - |
| hefesto-coolify-vps-gestionado | PUBLIC | - | - | - | - | - | - | - |
| hefesto-correo-mailu | PUBLIC | - | - | - | - | - | - | - |
| hefesto-cotizaciones-supabase-odoo | PUBLIC | - | - | - | - | - | - | - |
| hefesto-cotizador | PRIVATE | COMPOSER_GH_TOKEN | COMPOSER_GH_TOKEN | RUNNER_CI | - | - | - | - |
| hefesto-crm-dolibarr-mariadb | PUBLIC | - | - | - | - | - | - | - |
| hefesto-diagnostico-red-openspeedtest | PUBLIC | - | - | - | - | - | - | - |
| hefesto-diagramas-drawio | PUBLIC | - | - | - | - | - | - | - |
| hefesto-dify-ia-aplicada | PUBLIC | - | - | - | - | - | - | - |
| hefesto-distribuidora-odoo | PRIVATE | - | - | - | - | - | - | - |
| hefesto-distribuidora-y-mantenciones | PUBLIC | - | - | - | - | - | - | - |
| hefesto-encuestas-limesurvey-mariadb | PRIVATE | - | - | - | - | - | - | - |
| hefesto-enlaces-shlink-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-eventos-pretix-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-facturacion-chile-libredte | PUBLIC | - | - | - | - | - | - | - |
| hefesto-finanzas-actual-budget | PUBLIC | - | - | - | - | - | - | - |
| hefesto-firmas-docuseal-supabase | PRIVATE | - | - | - | - | - | - | - |
| hefesto-flujos-node-red | PUBLIC | - | - | - | - | - | - | - |
| hefesto-formularios-formbricks | PUBLIC | - | - | - | - | - | - | - |
| hefesto-hermes | PRIVATE | - | - | - | - | - | - | - |
| hefesto-home-sentinel | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-ideas-fider-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-identidad-authentik | PUBLIC | - | - | - | - | - | - | - |
| hefesto-inventario-homebox-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-laravel-acceso | PRIVATE | HEFESTO_READ_TOKEN | - | - | - | - | - | - |
| hefesto-laravel-arcop-panel | PRIVATE | HEFESTO_READ_TOKEN | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-candados | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-centinela | PRIVATE | - | - | - | - | - | - | - |
| hefesto-laravel-mfa | PRIVATE | HEFESTO_READ_TOKEN | - | - | - | - | - | - |
| hefesto-laravel-onboarding | PRIVATE | - | - | - | - | - | - | - |
| hefesto-laravel-panel-base | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-shared | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| hefesto-laravel-ui | PRIVATE | HEFESTO_READ_TOKEN | - | - | - | - | - | - |
| hefesto-lead-finder | PRIVATE | - | - | - | produccion[s: v:]  | - | - | - |
| hefesto-libredte-facturacion | PUBLIC | - | - | - | - | - | - | - |
| hefesto-mantenciones-odoo | PRIVATE | - | - | - | - | - | - | - |
| hefesto-marketing-mautic-mysql | PUBLIC | - | - | - | - | - | - | - |
| hefesto-metricas-umami-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-monitor-uptime-kuma | PUBLIC | - | - | - | - | - | - | - |
| hefesto-mvps-coolify | PUBLIC | - | - | - | - | - | - | - |
| hefesto-notas-memos-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-observabilidad-ia-langfuse | PUBLIC | - | - | - | - | - | - | - |
| hefesto-observabilidad-signoz | PUBLIC | - | - | - | - | - | - | - |
| hefesto-portal | PRIVATE | HEFESTO_READ_TOKEN | - | DESPLIEGUE_ISLA | produccion[s: v:]  | - | - | - |
| hefesto-pos | PRIVATE | - | - | - | - | - | - | - |
| hefesto-pos-source | PRIVATE | - | - | - | - | - | - | - |
| hefesto-probanza | PRIVATE | - | - | - | - | - | - | - |
| hefesto-publicaciones-ghost-mysql | PUBLIC | - | - | - | - | - | - | - |
| hefesto-radar-freshrss-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-registro | PRIVATE | - | - | DESPLIEGUE_ISLA | produccion[s: v:]  | - | - | - |
| hefesto-reservas-supabase-odoo | PUBLIC | - | - | - | - | - | - | - |
| hefesto-respaldo-kopia | PUBLIC | - | - | - | - | - | - | - |
| hefesto-reuniones-rallly-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-scaffold | PRIVATE | COMPOSER_GH_TOKEN,IDENTIDAD_CANDADO_SAL | - | - | - | - | - | - |
| hefesto-secretos-infisical | PUBLIC | - | - | - | - | - | - | - |
| hefesto-secretos-privatebin-supabase | PRIVATE | - | - | - | - | - | - | - |
| hefesto-seguridad-crowdsec | PUBLIC | - | - | - | - | - | - | - |
| hefesto-signudoc | PRIVATE | - | - | - | - | - | - | - |
| hefesto-soporte-odoo | PRIVATE | - | - | - | - | - | - | - |
| hefesto-soporte-supabase-odoo | PUBLIC | - | - | - | - | - | - | - |
| hefesto-studio-docker | PRIVATE | - | - | - | - | - | - | - |
| hefesto-suscripciones-wallos-sqlite | PUBLIC | - | - | - | - | - | - | - |
| hefesto-taller-odoo | PRIVATE | - | - | - | - | - | - | - |
| hefesto-taller-v2.1-supabase-odoo | PUBLIC | - | - | - | - | - | - | - |
| hefesto-tareas-vikunja-supabase | PUBLIC | - | - | - | - | - | - | - |
| hefesto-tiempo-kimai-mariadb | PUBLIC | - | - | - | - | - | - | - |
| hefesto-traducciones-libretranslate | PUBLIC | - | - | - | - | - | - | - |
| hefesto-transferencias-gokapi-sqlite | PUBLIC | - | - | - | - | - | - | - |
| hefesto-utilidades-it-tools | PUBLIC | - | - | - | - | - | - | - |
| hefesto-vault-onedrive-api-2fa-v3 | PUBLIC | - | - | - | - | - | - | - |
| hefesto-verticales | PRIVATE | - | - | - | - | - | - | - |
| hefesto-vigilancia-changedetection | PUBLIC | - | - | - | - | - | - | - |
| hefesto-vps-administrado-coolify | PUBLIC | - | - | - | - | - | - | - |
| hefesto-wiki-bookstack-mariadb | PUBLIC | - | - | - | - | - | - | - |
| infra-contabo | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| ordenia-docker-coolify-supabase | PUBLIC | - | - | - | - | - | - | - |
| patron-oportuno | PRIVATE | - | - | RUNNER_CI | - | - | - | - |
| portafolio-backend | PRIVATE | - | - | - | - | - | - | - |
| portafolio | PUBLIC | - | - | - | github-pages[s: v:]  | - | - | workflow |
| recordatorios-mvp | PRIVATE | - | - | - | - | - | - | - |
| recordatorios | PRIVATE | - | - | - | - | - | - | - |

## Estado (4-dic-2026, madrugada)
- 130/132 transferidos a Hefesto-spa con la cuenta personal (admin de la org); remotos locales con set-url.
- Faltan hefesto-scaffold y recordatorios: esperan la republicación de sus imágenes en ghcr.io/hefesto-spa (la hace Brain).
- Runners de isla (portal, registro) y environments viajaron con el repo; Pages de portafolio sigue en cesarbugueno.dev.
- Deploys detenidos por `if: github.repository == 'buguenocesar92/…'` en portal, registro, calify-fit-api, cotizador.
- Referencias fijas a buguenocesar92 en 17 repos (infra-contabo, studio-docker, scaffold…): pendiente plan sellado, Codex construye.
- Secretos de org COMPOSER_GH_TOKEN / HEFESTO_READ_TOKEN: pedidos a Brain; luego borrar los homónimos de repo.
- Contabo: gh_lectura_buguenocesar92 (sops) probablemente sin acceso a la org; César debe cargar uno de Hefesto-spa.
