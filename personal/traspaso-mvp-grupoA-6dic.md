# Traspaso de MVP, grupo A (integración de kits externos), dev-9f, 6-dic-2026

Plan: `hefesto-transferencia-mvps-plan.md`. Medición en GitHub: `dev64-herramientas/estado-grupoA.tsv` (main) y `estado-develop.txt`.

## Reparto de los 58
- **Cerrados (13)**, con ensayo de restauración en main: listmonk, umami, signoz, ghost, freshrss, privatebin, wallos, vikunja, kimai, gokapi, it-tools, changedetection, bookstack.
- **MiniMax (31)**, por tandas con la plantilla `dev64-herramientas/kit-plantilla.md` y `kit-carril.sh`:
  - develop por delante de main (las releases van en un solo hito a dev-8e): academia-moodle, activos-snipeit, antispam, archivo-paperless, base-datos-baserow, comunidad-discourse, diagramas-drawio, eventos-pretix, finanzas-actual, formularios-formbricks, proyectos-openproject;
  - en main sin ensayo: actas-hedgedoc, agenda-easyappointments, alertas-ntfy, analitica-metabase, atencion-chatwoot, documentos-nextcloud, encuestas-limesurvey, flujos-node-red, reservas-odoo, s3-gateway;
  - sin empezar: openspeedtest, enlaces-shlink, ideas-fider, inventario-homebox, marketing-mautic, monitor-uptime-kuma, notas-memos, reuniones-rallly, traducciones-libretranslate, biblioteca-linkding.
- **Sensibles: esperan a Codex el 10-dic (4):** boveda-vaultwarden, facturacion-libredte, firmas-docuseal y crm-dolibarr.
- **Decisiones de dev-8e (6-dic):**
  - hermes: no se construye; César lo retira de Contabo (infra-contabo #87). El repo ya está archivado: no admite comentarios.
  - academia: duplicado de academia-moodle, cerrado con la issue Hefesto-spa/hefesto-academia#4.
  - soporte-odoo-impl: no tiene repo en Hefesto-spa; queda **pendiente de decisión de César**.
  - bundle: es de dev-00.
  - studio, studio-codigo, distribuidora-odoo, distribuidora-y-mantenciones, mantenciones-odoo y taller-odoo: productos propios, pasados a dev-a2 (transformación).

## Plantilla y crítica
Crítica de Opus sobre integ-actas-hedgedoc-supabase: 10 objeciones reales, todas incorporadas en la plantilla. Ningún otro crítico estaba disponible: Copilot sin cuota, agy vetado desde el arnés, DeepSeek 402, Codex hasta el 10-dic. Por eso los kits se sellan con ARQ_CRITICA_PLAN=0 y el porqué queda escrito en cada plan.

## Tandas
- Tanda 1 (en curso): actas-hedgedoc, alertas-ntfy, encuestas-limesurvey.

## 8 kits que vienen del grupo C de dev-a2 (asignados por dev-8e el 6-dic; el grupo A suma 66)
- apps-internas-appsmith, correo-mailu, ia-aplicada-dify (main en rojo por Trivy; el arreglo está en feature/fix-ci-trivy) y observabilidad-ia-langfuse (sin CI).
- respaldo-kopia y secretos-infisical: tocan cifrado y secretos, así que irían como sensibles y esperarían a Codex.
- mvps-coolify y vps-administrado-coolify: ya tienen informe de integración del 5-dic. Antes de tocarlos hay que revisar ese informe.
- Detalle en `mvp-transformacion/diag-c1.md` y `diag-c2.md`.
- Estado: mvps-coolify y vps-administrado-coolify ya están **cerrados** (informes del 5-dic, publicados en main). Van a MiniMax appsmith, mailu, dify (primero el arreglo de Trivy) y langfuse. kopia e infisical son sensibles y esperan a Codex.
