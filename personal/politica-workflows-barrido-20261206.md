# Barrido de la política de workflows (checker canónico de hefesto-scaffold develop), 6-dic-2026

Checker: `tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop (blob ed5936f9), corrido sobre `.github/workflows` de los 147 repos activos de Hefesto-spa, ramas develop y main (clon superficial; sin ejecutar nada del repo).

- Repos con workflows: 118. Pasan en todas sus ramas: 44. Fallan en alguna: 74.
- El checker solo corre en CI en 4 repos (calify-fit-api, cotizador, scaffold, portafolio-backend), con 4 versiones distintas del script. Con el canónico pasan 3; **cotizador falla** (`astro-cloudflare-pages.yml`: despliegue con cancel-in-progress) aunque su copia local, más vieja, pasa.

## Fallos por regla (develop + main)
```
    407 contiene una action sin SHA inmutable
    224 tiene un job sin timeout-minutes válido
    122 se dispara en pull_request y no declara concurrency con cancel-in-progress
     12 no declara permisos por defecto.
      4 es de despliegue o migración y no declara concurrency.
      4 es de despliegue o migración y cancela en curso
      2 usa permisos globales read-all/write-all.
```

## Repos que fallan (develop / main: nº de fallos)
| Repo | develop | main |
|---|---|---|
| arcop-open-gen-auditor-sistema-completo | 5 | 5 |
| calify-fit | sin-rama | 3 |
| demo-engine | sin-rama | 4 |
| hefesto-academia | 4 | sin-workflows |
| hefesto-academia-moodle-supabase | 3 | sin-workflows |
| hefesto-actas-hedgedoc-supabase | 7 | 7 |
| hefesto-activos-snipeit-mariadb | 7 | 7 |
| hefesto-agenda-easyappointments-mariadb | 7 | 7 |
| hefesto-alertas-ntfy-supabase | 5 | 5 |
| hefesto-analitica-metabase-supabase | 3 | 3 |
| hefesto-anonimizador | 9 | 9 |
| hefesto-antispam-rspamd | 3 | sin-workflows |
| hefesto-apps-internas-appsmith | 3 | sin-workflows |
| hefesto-archivo-paperless-supabase | 7 | 7 |
| hefesto-atencion-chatwoot-supabase | 3 | 3 |
| hefesto-base-datos-baserow | 7 | sin-workflows |
| hefesto-biblioteca-linkding-supabase | 7 | 7 |
| hefesto-boletines-listmonk-supabase | 3 | 3 |
| hefesto-boveda-vaultwarden-sqlite | 7 | 7 |
| hefesto-bundle | 2 | 2 |
| hefesto-comunidad-discourse | 7 | sin-workflows |
| hefesto-correo-mailu | 7 | 7 |
| hefesto-cotizador | 1 | 1 |
| hefesto-diagramas-drawio | 7 | 7 |
| hefesto-distribuidora-odoo | sin-rama | 7 |
| hefesto-documentos-nextcloud-supabase | 5 | 5 |
| hefesto-encuestas-limesurvey-mariadb | 7 | 7 |
| hefesto-eventos-pretix-supabase | 7 | 7 |
| hefesto-finanzas-actual-budget | 7 | 7 |
| hefesto-firmas-docuseal-supabase | 7 | 7 |
| hefesto-formularios-formbricks | 1 | 1 |
| hefesto-ia-aplicada-dify | 6 | 6 |
| hefesto-laravel-acceso | 4 | 4 |
| hefesto-laravel-arcop-panel | 4 | 4 |
| hefesto-laravel-candados | 3 | 3 |
| hefesto-laravel-centinela | 1 | 1 |
| hefesto-laravel-mfa | 1 | 1 |
| hefesto-laravel-onboarding | 3 | sin-workflows |
| hefesto-laravel-panel-base | 2 | 2 |
| hefesto-laravel-shared | 10 | 10 |
| hefesto-laravel-ui | 3 | 3 |
| hefesto-lead-finder | 5 | 5 |
| hefesto-metricas-umami-supabase | 7 | 7 |
| hefesto-mvps-coolify | 3 | 3 |
| hefesto-observabilidad-signoz | 7 | 7 |
| hefesto-portal | 15 | 15 |
| hefesto-pos | 10 | 10 |
| hefesto-proyectos-openproject-postgresql-supabase | 4 | 6 |
| hefesto-publicaciones-ghost-mysql | 7 | 7 |
| hefesto-radar-freshrss-supabase | 7 | 7 |
| hefesto-registro | 3 | 3 |
| hefesto-reservas-odoo | 5 | 5 |
| hefesto-s3-gateway-rclone-gdrive | 2 | 2 |
| hefesto-secretos-infisical | 2 | 2 |
| hefesto-secretos-privatebin-supabase | 7 | 7 |
| hefesto-signudoc | 17 | 17 |
| hefesto-studio | 4 | 4 |
| hefesto-studio-codigo | 4 | sin-workflows |
| hefesto-studio-docker | 2 | 2 |
| hefesto-suscripciones-wallos-sqlite | 7 | 7 |
| hefesto-taller-odoo | sin-rama | 11 |
| hefesto-tareas-vikunja-supabase | 7 | 7 |
| hefesto-tiempo-kimai-mariadb | 7 | 7 |
| hefesto-transferencias-gokapi-sqlite | 7 | 7 |
| hefesto-utilidades-it-tools | 7 | 7 |
| hefesto-vigilancia-changedetection | 7 | 7 |
| hefesto-vps-administrado-coolify | 7 | 7 |
| hefesto-wiki-bookstack-mariadb | 7 | 7 |
| infra-contabo | sin-rama | 4 |
| ordenia-docker-coolify-supabase | 2 | 2 |
| portafolio | 15 | 15 |
| recordatorios | 14 | 14 |
| spaudit-corregido-limpio | 4 | 4 |
| storage-onedrive-docker-2fa | 2 | 2 |

## Detalle
```
hefesto-laravel-candados develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-candados develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-candados develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-laravel-candados main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-candados main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-candados main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-laravel-ui develop: FALLO: .github/workflows/bancos-navegador.yml tiene un job sin timeout-minutes válido (entero 1..60): bancos
hefesto-laravel-ui develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-ui develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-ui main: FALLO: .github/workflows/bancos-navegador.yml tiene un job sin timeout-minutes válido (entero 1..60): bancos
hefesto-laravel-ui main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-ui main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-mariadb
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-pgsql
hefesto-laravel-shared develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-mariadb
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-pgsql
hefesto-laravel-shared main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v7
hefesto-portal develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal develop: FALLO: .github/workflows/consola.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal develop: FALLO: .github/workflows/consola.yml contiene una action sin SHA inmutable: actions/setup-node@v7
hefesto-portal develop: FALLO: .github/workflows/consola.yml tiene un job sin timeout-minutes válido (entero 1..60): consola
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v7
hefesto-portal main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal main: FALLO: .github/workflows/consola.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-portal main: FALLO: .github/workflows/consola.yml contiene una action sin SHA inmutable: actions/setup-node@v7
hefesto-portal main: FALLO: .github/workflows/consola.yml tiene un job sin timeout-minutes válido (entero 1..60): consola
hefesto-cotizador develop: FALLO: .github/workflows/astro-cloudflare-pages.yml es de despliegue o migración y cancela en curso (cancel-in-progress distinto de false o de la expresión de pull_request).
hefesto-cotizador main: FALLO: .github/workflows/astro-cloudflare-pages.yml es de despliegue o migración y cancela en curso (cancel-in-progress distinto de false o de la expresión de pull_request).
hefesto-registro develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-registro develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-registro develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-registro main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-registro main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-registro main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-boletines-listmonk-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-boletines-listmonk-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-boletines-listmonk-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-boletines-listmonk-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-boletines-listmonk-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-boletines-listmonk-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-analitica-metabase-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-analitica-metabase-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-analitica-metabase-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-analitica-metabase-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-analitica-metabase-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-analitica-metabase-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-reservas-odoo develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-reservas-odoo develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-reservas-odoo develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-reservas-odoo develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-reservas-odoo develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-reservas-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-reservas-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-reservas-odoo main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-reservas-odoo main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-reservas-odoo main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-documentos-nextcloud-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-documentos-nextcloud-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-documentos-nextcloud-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-documentos-nextcloud-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-documentos-nextcloud-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-documentos-nextcloud-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-documentos-nextcloud-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-documentos-nextcloud-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-documentos-nextcloud-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-documentos-nextcloud-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-firmas-docuseal-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-firmas-docuseal-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-firmas-docuseal-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-firmas-docuseal-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-firmas-docuseal-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-firmas-docuseal-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-firmas-docuseal-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-firmas-docuseal-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-firmas-docuseal-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-firmas-docuseal-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-firmas-docuseal-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-firmas-docuseal-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-firmas-docuseal-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-firmas-docuseal-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-encuestas-limesurvey-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-encuestas-limesurvey-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-encuestas-limesurvey-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-encuestas-limesurvey-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-encuestas-limesurvey-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-encuestas-limesurvey-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-encuestas-limesurvey-mariadb develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-encuestas-limesurvey-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-encuestas-limesurvey-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-encuestas-limesurvey-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-encuestas-limesurvey-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-encuestas-limesurvey-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-encuestas-limesurvey-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-encuestas-limesurvey-mariadb main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-acceso develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-acceso develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-mariadb
hefesto-laravel-acceso develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-pgsql
hefesto-laravel-acceso develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-acceso main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-acceso main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-mariadb
hefesto-laravel-acceso main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test-pgsql
hefesto-laravel-acceso main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-formularios-formbricks develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-formularios-formbricks main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-finanzas-actual-budget develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-finanzas-actual-budget develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-finanzas-actual-budget develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-finanzas-actual-budget develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-finanzas-actual-budget develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-finanzas-actual-budget develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-finanzas-actual-budget develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-finanzas-actual-budget main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-finanzas-actual-budget main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-finanzas-actual-budget main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-finanzas-actual-budget main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-finanzas-actual-budget main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-finanzas-actual-budget main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-finanzas-actual-budget main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-diagramas-drawio develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-diagramas-drawio develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-diagramas-drawio develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-diagramas-drawio develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-diagramas-drawio develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-diagramas-drawio develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-diagramas-drawio develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-diagramas-drawio main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-diagramas-drawio main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-diagramas-drawio main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-diagramas-drawio main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-diagramas-drawio main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-diagramas-drawio main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-diagramas-drawio main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-eventos-pretix-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-eventos-pretix-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-eventos-pretix-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-eventos-pretix-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-eventos-pretix-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-eventos-pretix-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-eventos-pretix-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-eventos-pretix-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-eventos-pretix-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-eventos-pretix-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-eventos-pretix-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-eventos-pretix-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-eventos-pretix-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-eventos-pretix-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-agenda-easyappointments-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-agenda-easyappointments-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-agenda-easyappointments-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-agenda-easyappointments-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-agenda-easyappointments-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-agenda-easyappointments-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-agenda-easyappointments-mariadb develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-agenda-easyappointments-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-agenda-easyappointments-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-agenda-easyappointments-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-agenda-easyappointments-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-agenda-easyappointments-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-agenda-easyappointments-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-agenda-easyappointments-mariadb main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-actas-hedgedoc-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-actas-hedgedoc-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-actas-hedgedoc-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-actas-hedgedoc-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-actas-hedgedoc-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-actas-hedgedoc-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-actas-hedgedoc-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-actas-hedgedoc-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-actas-hedgedoc-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-actas-hedgedoc-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-actas-hedgedoc-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-actas-hedgedoc-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-actas-hedgedoc-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-actas-hedgedoc-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-mvps-coolify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-mvps-coolify develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-mvps-coolify develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-mvps-coolify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-mvps-coolify main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-mvps-coolify main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-alertas-ntfy-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-alertas-ntfy-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-alertas-ntfy-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-alertas-ntfy-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): secrets
hefesto-alertas-ntfy-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-alertas-ntfy-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-alertas-ntfy-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-alertas-ntfy-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-alertas-ntfy-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): secrets
hefesto-alertas-ntfy-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-observabilidad-signoz develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-observabilidad-signoz develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-observabilidad-signoz develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-observabilidad-signoz develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-observabilidad-signoz develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-observabilidad-signoz develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-observabilidad-signoz develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-observabilidad-signoz main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-observabilidad-signoz main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-observabilidad-signoz main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-observabilidad-signoz main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-observabilidad-signoz main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-observabilidad-signoz main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-observabilidad-signoz main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-suscripciones-wallos-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-suscripciones-wallos-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-suscripciones-wallos-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-suscripciones-wallos-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-suscripciones-wallos-sqlite develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-suscripciones-wallos-sqlite develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-suscripciones-wallos-sqlite develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-suscripciones-wallos-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-suscripciones-wallos-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-suscripciones-wallos-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-suscripciones-wallos-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-suscripciones-wallos-sqlite main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-suscripciones-wallos-sqlite main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-suscripciones-wallos-sqlite main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-publicaciones-ghost-mysql develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-publicaciones-ghost-mysql develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-publicaciones-ghost-mysql develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-publicaciones-ghost-mysql develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-publicaciones-ghost-mysql develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-publicaciones-ghost-mysql develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-publicaciones-ghost-mysql develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-publicaciones-ghost-mysql main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-publicaciones-ghost-mysql main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-publicaciones-ghost-mysql main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-publicaciones-ghost-mysql main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-publicaciones-ghost-mysql main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-publicaciones-ghost-mysql main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-publicaciones-ghost-mysql main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-secretos-privatebin-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-secretos-privatebin-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-secretos-privatebin-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-secretos-privatebin-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-secretos-privatebin-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-secretos-privatebin-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-secretos-privatebin-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-secretos-privatebin-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-secretos-privatebin-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-secretos-privatebin-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-secretos-privatebin-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-secretos-privatebin-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-secretos-privatebin-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-secretos-privatebin-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-radar-freshrss-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-radar-freshrss-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-radar-freshrss-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-radar-freshrss-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-radar-freshrss-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-radar-freshrss-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-radar-freshrss-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-radar-freshrss-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-radar-freshrss-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-radar-freshrss-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-radar-freshrss-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-radar-freshrss-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-radar-freshrss-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-radar-freshrss-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-tareas-vikunja-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tareas-vikunja-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-tareas-vikunja-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tareas-vikunja-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-tareas-vikunja-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-tareas-vikunja-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-tareas-vikunja-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-tareas-vikunja-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tareas-vikunja-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-tareas-vikunja-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tareas-vikunja-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-tareas-vikunja-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-tareas-vikunja-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-tareas-vikunja-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-metricas-umami-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-metricas-umami-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-metricas-umami-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-metricas-umami-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-metricas-umami-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-metricas-umami-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-metricas-umami-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-metricas-umami-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-metricas-umami-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-metricas-umami-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-metricas-umami-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-metricas-umami-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-metricas-umami-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-metricas-umami-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-wiki-bookstack-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-wiki-bookstack-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-wiki-bookstack-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-wiki-bookstack-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-wiki-bookstack-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-wiki-bookstack-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-wiki-bookstack-mariadb develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-wiki-bookstack-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-wiki-bookstack-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-wiki-bookstack-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-wiki-bookstack-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-wiki-bookstack-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-wiki-bookstack-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-wiki-bookstack-mariadb main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-vigilancia-changedetection develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vigilancia-changedetection develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-vigilancia-changedetection develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vigilancia-changedetection develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-vigilancia-changedetection develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-vigilancia-changedetection develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-vigilancia-changedetection develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-vigilancia-changedetection main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vigilancia-changedetection main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-vigilancia-changedetection main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vigilancia-changedetection main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-vigilancia-changedetection main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-vigilancia-changedetection main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-vigilancia-changedetection main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-utilidades-it-tools develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-utilidades-it-tools develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-utilidades-it-tools develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-utilidades-it-tools develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-utilidades-it-tools develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-utilidades-it-tools develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-utilidades-it-tools develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-utilidades-it-tools main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-utilidades-it-tools main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-utilidades-it-tools main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-utilidades-it-tools main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-utilidades-it-tools main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-utilidades-it-tools main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-utilidades-it-tools main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-mfa develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-laravel-mfa main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-laravel-arcop-panel develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-arcop-panel develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-arcop-panel develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-arcop-panel develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-arcop-panel main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-laravel-arcop-panel main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
hefesto-laravel-arcop-panel main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-laravel-arcop-panel main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-transferencias-gokapi-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-transferencias-gokapi-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-transferencias-gokapi-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-transferencias-gokapi-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-transferencias-gokapi-sqlite develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-transferencias-gokapi-sqlite develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-transferencias-gokapi-sqlite develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-transferencias-gokapi-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-transferencias-gokapi-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-transferencias-gokapi-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-transferencias-gokapi-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-transferencias-gokapi-sqlite main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-transferencias-gokapi-sqlite main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-transferencias-gokapi-sqlite main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-tiempo-kimai-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tiempo-kimai-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-tiempo-kimai-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tiempo-kimai-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-tiempo-kimai-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-tiempo-kimai-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-tiempo-kimai-mariadb develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-tiempo-kimai-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tiempo-kimai-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-tiempo-kimai-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-tiempo-kimai-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-tiempo-kimai-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-tiempo-kimai-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-tiempo-kimai-mariadb main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-secretos-infisical develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-secretos-infisical develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-secretos-infisical main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-secretos-infisical main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-s3-gateway-rclone-gdrive develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-s3-gateway-rclone-gdrive develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-s3-gateway-rclone-gdrive main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-s3-gateway-rclone-gdrive main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-atencion-chatwoot-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-atencion-chatwoot-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-atencion-chatwoot-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-atencion-chatwoot-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-atencion-chatwoot-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-atencion-chatwoot-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-bundle develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-bundle develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-bundle main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-bundle main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-base-datos-baserow develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-base-datos-baserow develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-base-datos-baserow develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-base-datos-baserow develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-base-datos-baserow develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-base-datos-baserow develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-base-datos-baserow develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-biblioteca-linkding-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-biblioteca-linkding-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-biblioteca-linkding-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-biblioteca-linkding-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-biblioteca-linkding-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-biblioteca-linkding-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-biblioteca-linkding-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-biblioteca-linkding-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-biblioteca-linkding-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-biblioteca-linkding-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-biblioteca-linkding-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-biblioteca-linkding-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-biblioteca-linkding-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-biblioteca-linkding-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-antispam-rspamd develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-antispam-rspamd develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): integracion
hefesto-antispam-rspamd develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-apps-internas-appsmith develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-apps-internas-appsmith develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): integracion
hefesto-apps-internas-appsmith develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-archivo-paperless-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-archivo-paperless-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-archivo-paperless-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-archivo-paperless-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-archivo-paperless-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-archivo-paperless-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-archivo-paperless-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-archivo-paperless-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-archivo-paperless-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-archivo-paperless-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-archivo-paperless-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-archivo-paperless-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-archivo-paperless-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-archivo-paperless-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-academia develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-academia develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-academia develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-academia develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-academia-moodle-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-academia-moodle-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-academia-moodle-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-vps-administrado-coolify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vps-administrado-coolify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-vps-administrado-coolify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vps-administrado-coolify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-vps-administrado-coolify develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-vps-administrado-coolify develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-vps-administrado-coolify develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-vps-administrado-coolify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vps-administrado-coolify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-vps-administrado-coolify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-vps-administrado-coolify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-vps-administrado-coolify main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-vps-administrado-coolify main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-vps-administrado-coolify main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
portafolio develop: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/checkout@v4
portafolio develop: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/setup-node@v4
portafolio develop: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/upload-pages-artifact@v4
portafolio develop: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: cloudflare/wrangler-action@v3
portafolio develop: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/deploy-pages@v4
portafolio develop: FALLO: .github/workflows/deploy.yml tiene un job sin timeout-minutes válido (entero 1..60): build
portafolio develop: FALLO: .github/workflows/deploy.yml tiene un job sin timeout-minutes válido (entero 1..60): deploy
portafolio develop: FALLO: .github/workflows/deploy.yml es de despliegue o migración y cancela en curso (cancel-in-progress distinto de false o de la expresión de pull_request).
portafolio develop: FALLO: .github/workflows/dossier-preview.yml contiene una action sin SHA inmutable: actions/checkout@v7
portafolio develop: FALLO: .github/workflows/dossier-preview.yml contiene una action sin SHA inmutable: actions/setup-node@v4
portafolio develop: FALLO: .github/workflows/dossier-preview.yml contiene una action sin SHA inmutable: actions/upload-artifact@v4
portafolio develop: FALLO: .github/workflows/dossier-preview.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
portafolio develop: FALLO: .github/workflows/quality.yml contiene una action sin SHA inmutable: actions/checkout@v7
portafolio develop: FALLO: .github/workflows/quality.yml contiene una action sin SHA inmutable: actions/setup-node@v4
portafolio develop: FALLO: .github/workflows/quality.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
portafolio main: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/checkout@v4
portafolio main: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/setup-node@v4
portafolio main: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/upload-pages-artifact@v4
portafolio main: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: cloudflare/wrangler-action@v3
portafolio main: FALLO: .github/workflows/deploy.yml contiene una action sin SHA inmutable: actions/deploy-pages@v4
portafolio main: FALLO: .github/workflows/deploy.yml tiene un job sin timeout-minutes válido (entero 1..60): build
portafolio main: FALLO: .github/workflows/deploy.yml tiene un job sin timeout-minutes válido (entero 1..60): deploy
portafolio main: FALLO: .github/workflows/deploy.yml es de despliegue o migración y cancela en curso (cancel-in-progress distinto de false o de la expresión de pull_request).
portafolio main: FALLO: .github/workflows/dossier-preview.yml contiene una action sin SHA inmutable: actions/checkout@v7
portafolio main: FALLO: .github/workflows/dossier-preview.yml contiene una action sin SHA inmutable: actions/setup-node@v4
portafolio main: FALLO: .github/workflows/dossier-preview.yml contiene una action sin SHA inmutable: actions/upload-artifact@v4
portafolio main: FALLO: .github/workflows/dossier-preview.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
portafolio main: FALLO: .github/workflows/quality.yml contiene una action sin SHA inmutable: actions/checkout@v7
portafolio main: FALLO: .github/workflows/quality.yml contiene una action sin SHA inmutable: actions/setup-node@v4
portafolio main: FALLO: .github/workflows/quality.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-signudoc develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v6
hefesto-signudoc develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v6
hefesto-signudoc develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v6
hefesto-signudoc develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v6
hefesto-signudoc develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v6
hefesto-signudoc develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): check
hefesto-signudoc develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): e2e
hefesto-signudoc develop: FALLO: .github/workflows/codeql.yml tiene un job sin timeout-minutes válido (entero 1..60): analyze
hefesto-signudoc develop: FALLO: .github/workflows/codeql.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-signudoc develop: FALLO: .github/workflows/dependency-audit.yml tiene un job sin timeout-minutes válido (entero 1..60): review
hefesto-signudoc develop: FALLO: .github/workflows/dependency-audit.yml tiene un job sin timeout-minutes válido (entero 1..60): audit
hefesto-signudoc develop: FALLO: .github/workflows/dependency-audit.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-signudoc develop: FALLO: .github/workflows/release-artifacts.yml tiene un job sin timeout-minutes válido (entero 1..60): artifacts
hefesto-signudoc develop: FALLO: .github/workflows/release-artifacts.yml es de despliegue o migración y no declara concurrency.
hefesto-signudoc develop: FALLO: .github/workflows/scorecard.yml usa permisos globales read-all/write-all.
hefesto-signudoc develop: FALLO: .github/workflows/scorecard.yml tiene un job sin timeout-minutes válido (entero 1..60): analysis
hefesto-signudoc develop: FALLO: .github/workflows/update-signudoc.yml contiene una action sin SHA inmutable: actions/checkout@v6
hefesto-signudoc main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v6
hefesto-signudoc main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v6
hefesto-signudoc main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v6
hefesto-signudoc main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v6
hefesto-signudoc main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v6
hefesto-signudoc main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): check
hefesto-signudoc main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): e2e
hefesto-signudoc main: FALLO: .github/workflows/codeql.yml tiene un job sin timeout-minutes válido (entero 1..60): analyze
hefesto-signudoc main: FALLO: .github/workflows/codeql.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-signudoc main: FALLO: .github/workflows/dependency-audit.yml tiene un job sin timeout-minutes válido (entero 1..60): review
hefesto-signudoc main: FALLO: .github/workflows/dependency-audit.yml tiene un job sin timeout-minutes válido (entero 1..60): audit
hefesto-signudoc main: FALLO: .github/workflows/dependency-audit.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-signudoc main: FALLO: .github/workflows/release-artifacts.yml tiene un job sin timeout-minutes válido (entero 1..60): artifacts
hefesto-signudoc main: FALLO: .github/workflows/release-artifacts.yml es de despliegue o migración y no declara concurrency.
hefesto-signudoc main: FALLO: .github/workflows/scorecard.yml usa permisos globales read-all/write-all.
hefesto-signudoc main: FALLO: .github/workflows/scorecard.yml tiene un job sin timeout-minutes válido (entero 1..60): analysis
hefesto-signudoc main: FALLO: .github/workflows/update-signudoc.yml contiene una action sin SHA inmutable: actions/checkout@v6
hefesto-studio-docker develop: FALLO: .github/workflows/docker.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-studio-docker develop: FALLO: .github/workflows/docker.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-studio-docker main: FALLO: .github/workflows/docker.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-studio-docker main: FALLO: .github/workflows/docker.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-onboarding develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-laravel-onboarding develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): mariadb
hefesto-laravel-onboarding develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): postgres
infra-contabo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
infra-contabo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
infra-contabo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
infra-contabo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-lead-finder develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): backend
hefesto-lead-finder develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): frontend
hefesto-lead-finder develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): secretos
hefesto-lead-finder develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas-docker
hefesto-lead-finder develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-lead-finder main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): backend
hefesto-lead-finder main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): frontend
hefesto-lead-finder main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): secretos
hefesto-lead-finder main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas-docker
hefesto-lead-finder main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-correo-mailu develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-correo-mailu develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-correo-mailu develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-correo-mailu develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-correo-mailu develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-correo-mailu develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-correo-mailu develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-correo-mailu main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-correo-mailu main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-correo-mailu main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-correo-mailu main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-correo-mailu main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-correo-mailu main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-correo-mailu main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-panel-base develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): tests
hefesto-laravel-panel-base develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-panel-base main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): tests
hefesto-laravel-panel-base main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-laravel-centinela develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-laravel-centinela main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
storage-onedrive-docker-2fa develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
storage-onedrive-docker-2fa develop: FALLO: .github/workflows/codeql.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
storage-onedrive-docker-2fa main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
storage-onedrive-docker-2fa main: FALLO: .github/workflows/codeql.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-studio-codigo develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-studio-codigo develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v4
hefesto-studio-codigo develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-studio-codigo develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-studio develop: FALLO: .github/workflows/docker.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-studio develop: FALLO: .github/workflows/docker.yml contiene una action sin SHA inmutable: actions/setup-node@v4
hefesto-studio develop: FALLO: .github/workflows/docker.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-studio develop: FALLO: .github/workflows/docker.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-studio main: FALLO: .github/workflows/docker.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-studio main: FALLO: .github/workflows/docker.yml contiene una action sin SHA inmutable: actions/setup-node@v4
hefesto-studio main: FALLO: .github/workflows/docker.yml tiene un job sin timeout-minutes válido (entero 1..60): validate
hefesto-studio main: FALLO: .github/workflows/docker.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-proyectos-openproject-postgresql-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-proyectos-openproject-postgresql-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-proyectos-openproject-postgresql-supabase develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-proyectos-openproject-postgresql-supabase develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-proyectos-openproject-postgresql-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-proyectos-openproject-postgresql-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-proyectos-openproject-postgresql-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@0.28.0
hefesto-proyectos-openproject-postgresql-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-proyectos-openproject-postgresql-supabase main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-proyectos-openproject-postgresql-supabase main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-ia-aplicada-dify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-ia-aplicada-dify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-ia-aplicada-dify develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-ia-aplicada-dify develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-ia-aplicada-dify develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-ia-aplicada-dify develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-ia-aplicada-dify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-ia-aplicada-dify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-ia-aplicada-dify main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@0.28.0
hefesto-ia-aplicada-dify main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-ia-aplicada-dify main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-ia-aplicada-dify main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
recordatorios develop: FALLO: .github/workflows/ci.yml no declara permisos por defecto.
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v7
recordatorios develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios develop: FALLO: .github/workflows/desplegar.yml no declara permisos por defecto.
recordatorios develop: FALLO: .github/workflows/desplegar.yml contiene una action sin SHA inmutable: actions/checkout@v4
recordatorios main: FALLO: .github/workflows/ci.yml no declara permisos por defecto.
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/cache@v6
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v7
recordatorios main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
recordatorios main: FALLO: .github/workflows/desplegar.yml no declara permisos por defecto.
recordatorios main: FALLO: .github/workflows/desplegar.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-pos develop: FALLO: .github/workflows/ci.yml no declara permisos por defecto.
hefesto-pos develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): build
hefesto-pos develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-pos develop: FALLO: .github/workflows/docker-publish.yml no declara permisos por defecto.
hefesto-pos develop: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-pos develop: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: docker/setup-buildx-action@v3
hefesto-pos develop: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: docker/login-action@v3
hefesto-pos develop: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: docker/build-push-action@v5
hefesto-pos develop: FALLO: .github/workflows/docker-publish.yml tiene un job sin timeout-minutes válido (entero 1..60): publish
hefesto-pos develop: FALLO: .github/workflows/docker-publish.yml es de despliegue o migración y no declara concurrency.
hefesto-pos main: FALLO: .github/workflows/ci.yml no declara permisos por defecto.
hefesto-pos main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): build
hefesto-pos main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-pos main: FALLO: .github/workflows/docker-publish.yml no declara permisos por defecto.
hefesto-pos main: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-pos main: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: docker/setup-buildx-action@v3
hefesto-pos main: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: docker/login-action@v3
hefesto-pos main: FALLO: .github/workflows/docker-publish.yml contiene una action sin SHA inmutable: docker/build-push-action@v5
hefesto-pos main: FALLO: .github/workflows/docker-publish.yml tiene un job sin timeout-minutes válido (entero 1..60): publish
hefesto-pos main: FALLO: .github/workflows/docker-publish.yml es de despliegue o migración y no declara concurrency.
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v6
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v6
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): lint
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-anonimizador develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v6
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v6
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): lint
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-anonimizador main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-boveda-vaultwarden-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-boveda-vaultwarden-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-boveda-vaultwarden-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-boveda-vaultwarden-sqlite develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-boveda-vaultwarden-sqlite develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-boveda-vaultwarden-sqlite develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-boveda-vaultwarden-sqlite develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-boveda-vaultwarden-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-boveda-vaultwarden-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-boveda-vaultwarden-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-boveda-vaultwarden-sqlite main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-boveda-vaultwarden-sqlite main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-boveda-vaultwarden-sqlite main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-boveda-vaultwarden-sqlite main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
ordenia-docker-coolify-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
ordenia-docker-coolify-supabase develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v4
ordenia-docker-coolify-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
ordenia-docker-coolify-supabase main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v4
calify-fit main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): build
calify-fit main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
calify-fit main: FALLO: .github/workflows/pages.yml tiene un job sin timeout-minutes válido (entero 1..60): deploy-cloudflare
hefesto-activos-snipeit-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-activos-snipeit-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-activos-snipeit-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-activos-snipeit-mariadb develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-activos-snipeit-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-activos-snipeit-mariadb develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-activos-snipeit-mariadb develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-activos-snipeit-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-activos-snipeit-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-activos-snipeit-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-activos-snipeit-mariadb main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-activos-snipeit-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-activos-snipeit-mariadb main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-activos-snipeit-mariadb main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
spaudit-corregido-limpio develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
spaudit-corregido-limpio develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
spaudit-corregido-limpio develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
spaudit-corregido-limpio develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
spaudit-corregido-limpio main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
spaudit-corregido-limpio main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
spaudit-corregido-limpio main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): pruebas
spaudit-corregido-limpio main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
arcop-open-gen-auditor-sistema-completo develop: FALLO: .github/workflows/ci.yml no declara permisos por defecto.
arcop-open-gen-auditor-sistema-completo develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
arcop-open-gen-auditor-sistema-completo develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
arcop-open-gen-auditor-sistema-completo develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
arcop-open-gen-auditor-sistema-completo develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
arcop-open-gen-auditor-sistema-completo main: FALLO: .github/workflows/ci.yml no declara permisos por defecto.
arcop-open-gen-auditor-sistema-completo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
arcop-open-gen-auditor-sistema-completo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: shivammathur/setup-php@v2
arcop-open-gen-auditor-sistema-completo main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): test
arcop-open-gen-auditor-sistema-completo main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-comunidad-discourse develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-comunidad-discourse develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-comunidad-discourse develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-comunidad-discourse develop: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: aquasecurity/trivy-action@v0.36.0
hefesto-comunidad-discourse develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): validacion
hefesto-comunidad-discourse develop: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): trivy
hefesto-comunidad-discourse develop: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/upload-artifact@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-taller-odoo main: FALLO: .github/workflows/ci.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
hefesto-distribuidora-odoo main: FALLO: .github/workflows/tests.yml no declara permisos por defecto.
hefesto-distribuidora-odoo main: FALLO: .github/workflows/tests.yml contiene una action sin SHA inmutable: actions/checkout@v4
hefesto-distribuidora-odoo main: FALLO: .github/workflows/tests.yml contiene una action sin SHA inmutable: actions/setup-python@v5
hefesto-distribuidora-odoo main: FALLO: .github/workflows/tests.yml contiene una action sin SHA inmutable: actions/cache@v4
hefesto-distribuidora-odoo main: FALLO: .github/workflows/tests.yml contiene una action sin SHA inmutable: actions/upload-artifact@v4
hefesto-distribuidora-odoo main: FALLO: .github/workflows/tests.yml tiene un job sin timeout-minutes válido (entero 1..60): test
hefesto-distribuidora-odoo main: FALLO: .github/workflows/tests.yml se dispara en pull_request y no declara concurrency con cancel-in-progress (true o la expresión de pull_request).
demo-engine main: FALLO: .github/workflows/ci.yml no declara permisos por defecto.
demo-engine main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/checkout@v7
demo-engine main: FALLO: .github/workflows/ci.yml contiene una action sin SHA inmutable: actions/setup-node@v7
demo-engine main: FALLO: .github/workflows/ci.yml tiene un job sin timeout-minutes válido (entero 1..60): tests
```
