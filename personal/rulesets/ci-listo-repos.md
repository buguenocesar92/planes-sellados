# Repos de Hefesto-spa y el job «CI listo» (6-dic-2026)

Fuente: workflows de develop y main (clon superficial del barrido de Política) y check-runs de la cabeza de cada rama, por API. En todos, el contexto del check es exactamente `CI listo` y la app es GitHub Actions (integration_id 15368). Ninguno lo restringe por `paths`. Los filtros `branches` que hay son main y develop, igual que el ruleset.

## Lo tienen en todas sus ramas protegidas: entran al ruleset (32)

- calify-fit
- calify-fit-api
- hefesto-app-agencia-viajes
- hefesto-app-almacen
- hefesto-app-clinica-dental
- hefesto-app-clinica-salud
- hefesto-app-colegio
- hefesto-app-control-obras
- hefesto-app-escuela-musica
- hefesto-app-flota-vehiculos
- hefesto-app-fotografia
- hefesto-app-gimnasio
- hefesto-app-guarderia
- hefesto-app-imprenta
- hefesto-app-inmobiliaria
- hefesto-app-peluqueria
- hefesto-app-portal-autoservicio
- hefesto-app-portal-onboarding
- hefesto-app-psicologia
- hefesto-app-restaurante
- hefesto-app-veterinaria
- hefesto-cotizador
- hefesto-home-sentinel
- hefesto-laravel-acceso
- hefesto-laravel-candados
- hefesto-laravel-mfa
- hefesto-laravel-panel-base
- hefesto-laravel-ui
- hefesto-portal
- hefesto-scaffold
- portafolio
- portafolio-backend

## Lo tienen solo en parte: quedan FUERA por ahora

- patron-oportuno: está en develop (PR #17) y no en main hasta la release. Si lo exigiéramos ahora, un hotfix desde main no reportaría el check y quedaría bloqueado. Se agrega después de la release.
- hefesto-bolsillo: el job está en el YAML de develop, pero la cabeza no tiene check-run «CI listo» (el workflow no corrió o falla al cargar). Hay que revisarlo antes de incluirlo.
- infra-contabo: excluido a propósito, porque tiene su propio ruleset de repo (28886246, «CI obligatorio»). Su PR #94 agrega «CI listo».

## En curso (PR abiertos que agregan «CI listo»): se suman cuando se fusionen

- hefesto-laravel-arcop-panel (#14)
- ytm-curator-d (PR por abrir)
- hefesto-arcop-open-gen-auditor (#4)

## Con workflows y SIN «CI listo» (84)

- arcop-open-gen-auditor-sistema-completo
- cotizador-stealth
- cumplimiento-abierto
- demo-engine
- hefesto-academia
- hefesto-academia-moodle-supabase
- hefesto-actas-hedgedoc-supabase
- hefesto-activos-snipeit-mariadb
- hefesto-agenda-easyappointments-mariadb
- hefesto-alertas-ntfy-supabase
- hefesto-analitica-metabase-supabase
- hefesto-anonimizador
- hefesto-antispam-rspamd
- hefesto-app-estudio-abogados
- hefesto-app-ferreteria
- hefesto-app-notaria
- hefesto-app-optica
- hefesto-app-panaderia
- hefesto-app-panel-operacion-cliente
- hefesto-app-parqueadero
- hefesto-apps-internas-appsmith
- hefesto-archivo-paperless-supabase
- hefesto-arriendos-supabase-odoo
- hefesto-atencion-chatwoot-supabase
- hefesto-base-datos-baserow
- hefesto-biblioteca-linkding-supabase
- hefesto-boletines-listmonk-supabase
- hefesto-boveda-vaultwarden-sqlite
- hefesto-bundle
- hefesto-comunidad-discourse
- hefesto-correo-mailu
- hefesto-cotizaciones-supabase-odoo
- hefesto-diagramas-drawio
- hefesto-distribuidora-odoo
- hefesto-documentos-nextcloud-supabase
- hefesto-encuestas-limesurvey-mariadb
- hefesto-eventos-pretix-supabase
- hefesto-finanzas-actual-budget
- hefesto-firmas-docuseal-supabase
- hefesto-formularios-formbricks
- hefesto-ia-aplicada-dify
- hefesto-laravel-arcop-panel
- hefesto-laravel-centinela
- hefesto-laravel-onboarding
- hefesto-laravel-shared
- hefesto-lead-finder
- hefesto-mantenciones-odoo
- hefesto-metricas-umami-supabase
- hefesto-mvps-coolify
- hefesto-observabilidad-signoz
- hefesto-pos
- hefesto-proyectos-openproject-postgresql-supabase
- hefesto-publicaciones-ghost-mysql
- hefesto-radar-freshrss-supabase
- hefesto-registro
- hefesto-reservas-odoo
- hefesto-reservas-supabase-odoo
- hefesto-s3-gateway-rclone-gdrive
- hefesto-secretos-infisical
- hefesto-secretos-privatebin-supabase
- hefesto-signudoc
- hefesto-soporte-supabase-odoo
- hefesto-studio
- hefesto-studio-codigo
- hefesto-studio-docker
- hefesto-suscripciones-wallos-sqlite
- hefesto-taller-odoo
- hefesto-taller-v2.1-supabase-odoo
- hefesto-tareas-vikunja-supabase
- hefesto-tiempo-kimai-mariadb
- hefesto-transferencias-gokapi-sqlite
- hefesto-utilidades-it-tools
- hefesto-vigilancia-changedetection
- hefesto-vps-administrado-coolify
- hefesto-wiki-bookstack-mariadb
- infra-contabo
- ordenia-docker-coolify-supabase
- portafolio-nicolas-bugueno
- recordatorios
- recordatorios-mvp
- spaudit-corregido-limpio
- storage-onedrive-docker-2fa
- umbral-codigo
- ytm-curator-d

## Sin workflows en develop ni en main (29)

- hefesto-acceso-remoto-wireguard
- hefesto-app-vina
- hefesto-arriendos-odoo
- hefesto-auditoria-saint-patrick
- hefesto-coolify-vps-gestionado
- hefesto-cotizaciones-odoo
- hefesto-crm-dolibarr-mariadb
- hefesto-diagnostico-red-openspeedtest
- hefesto-dify-ia-aplicada
- hefesto-distribuidora-y-mantenciones
- hefesto-enlaces-shlink-supabase
- hefesto-facturacion-chile-libredte
- hefesto-flujos-node-red
- hefesto-ideas-fider-supabase
- hefesto-identidad-authentik
- hefesto-inventario-homebox-supabase
- hefesto-laravel-mfa-oss
- hefesto-libredte-facturacion
- hefesto-marketing-mautic-mysql
- hefesto-monitor-uptime-kuma
- hefesto-notas-memos-supabase
- hefesto-observabilidad-ia-langfuse
- hefesto-probanza
- hefesto-respaldo-kopia
- hefesto-reuniones-rallly-supabase
- hefesto-seguridad-crowdsec
- hefesto-soporte-odoo
- hefesto-traducciones-libretranslate
- hefesto-vault-onedrive-api-2fa-v3

## Notas para Brain

- No hay custom properties en la org (`GET /orgs/Hefesto-spa/properties/schema` = `[]`), así que va la lista explícita en `repository_name.include`. Un repo nuevo no queda cubierto hasta agregarlo a mano.
- `strict: true` obliga a tener la rama al día con la base antes de fusionar.
- `bypass_actors` está vacío: si Brain necesita un bypass de admin para emergencias, hay que agregarlo.
- No pude leer el ruleset 28756283 (404 sin `admin:org`), así que no verifiqué si choca con él. Los dos se suman: GitHub exige las reglas de ambos.
- Aplicarlo: `gh api -X POST orgs/Hefesto-spa/rulesets --input org-ci-listo.json` con la cuenta admin.

## Aplicado

- Ruleset 28886390 «CI listo obligatorio (org)», activo en los 32 repos de arriba. Lo aplicó Brain el 6-dic.
- Altas: se verifican con `~/Dev/reports/personal/rulesets/altas-ci-listo.sh <repo>...`, que exige el check-run real en la cabeza de main y develop. Las altas van agrupadas a dev-8e, y el PATCH lo hace Brain.
- Altas pendientes de verificar: patron-oportuno (falta la release a main), hefesto-bolsillo, hefesto-laravel-arcop-panel (#14), ytm-curator-d, hefesto-arcop-open-gen-auditor (#4).
