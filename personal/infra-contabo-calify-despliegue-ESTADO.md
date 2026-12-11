# Producción Contabo — estado al pausar (2026-12-06)

## Calify (actualización c2517e4 → 52baa55): NO iniciada, producción intacta
- Corre c2517e4 con gateway buguenocesar92/hefesto-gw:8bbed33 desde hace 13 días, todo healthy. Sin apply ni build.
- Datos: users=1 (super_admin, 2026-11-23), calify_vault_records=0: sin usuarios reales ni datos de salud.
- Hecho: pg_dump 0600 /srv/islas/calify/datos/volcados/sistema-pre-52baa55-20261206T164456.dump (sha256 254ab507…,
  pg_restore --list: 98 TABLE / 49 TABLE DATA). Solo lectura sobre la base.
- Pendiente (orden): #92 fusionado → make apply TAGS=islas VIA=vpn → build 52baa55 con COMPOSER_GH_TOKEN (vigente,
  vence 2027-03-06) → migrate --pretend (PARAR ante DROP/borrado) → APLICAR_MIGRACIONES=true solo ese despliegue →
  isla-desplegar 52baa55 → curl /legal/terminos y /legal/privacidad 200 «en revisión», /legal/terminos/v1 404,
  readyz api/backoffice, gateway desde hefesto-spa. No correr legal:cargar-borradores.
- No se abre a usuarios hasta respaldos restic con restauración probada (carril respaldos-contabo).

## hefesto-registro (isla control): NO migrada, consistente
- hefesto_registry vacía (sin esquema registry); 0001-0020 pendientes. Único cambio: public.schema_migrations vacía
  (CREATE IF NOT EXISTS de `bin/migrar estado`).
- Falta la confirmación DIRECTA de César en el chat de dev-71 para aplicar 0001-0020 con pg_dump previo.

## Pendientes de César
- Credenciales R2 principal (hefesto-servidor-respaldos) en el worktree infra-contabo-respaldos (comando en el chat de Brain).
- Single Redirect calify.cesarbugueno.dev → calify.hefesto-studio.cl (opción A, dashboard); verificar con curl.

## Prerrequisito nuevo (6-dic 18:58): plan calify-secretos-archivo
- El compose de calify-fit-api 52baa55 monta `app/resend_api_key`, que la isla calify no declara en
  `secretos_archivos`: el primer up de 52baa55 fallaría cerrado (SecretosDeArchivo). Plan chico
  `calify-secretos-archivo` (infra-contabo, worktree infra-contabo-calify-secretos) con test de contrato
  compose↔isla. Debe estar fusionado y aplicado ANTES de desplegar 52baa55.
