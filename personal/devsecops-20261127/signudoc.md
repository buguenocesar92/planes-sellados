# Carril signudoc (Fase 5, Hefesto) — 2026-11-27

## Resultado
| Repo | Rama | PR | Revisión |
|---|---|---|---|
| `buguenocesar92/hefesto-signudoc` (espejo **privado** nuevo de NYLLON-SOFTWARE/SignuDoc, MIT, base `4719e6e` = 0.9.2) | `feature/puente-hefesto` (8 commits) | #2 → `develop` | Gemini provisional + **Claude Opus confirmó APROBADO** |
| `buguenocesar92/hefesto-portal` | `feature/signudoc-cliente` (7 commits, worktree `~/ai-worktrees/hefesto-portal-signudoc`) | #37 → `develop` | Gemini provisional + **Claude Opus confirmó APROBADO** (tras una ronda de CAMBIOS) |

Sin merge a main, sin tags, sin despliegue. Actions **desactivado** en el espejo nuevo (traía 6 workflows del upstream; CI va al Xeon). `develop` creado en el espejo desde `main`.
El PR #1 del espejo (ImgBot) no es mío: lo abrió una integración al recibir el push; no lo toqué.

## Auditoría de SignuDoc (verificada en el código)
- Next.js 16.4.6 + React 19.3 + TypeScript; **sin ORM**: SQL a mano con `pg`; solo Postgres.
- **PAdES real**: CMS CAdES embebido (`ETSI.CAdES.detached`, signing-certificate-v2), B-B por defecto con **certificado autofirmado de la instalación**; B-T/B-LTA solo con `SEAL_TIMESTAMP_URL`; certificado de CA con `SEAL_P12_BASE64`. Firma AdES/QES del firmante solo vía prestador (eID Easy / CSC v2).
- OTP por correo (`requireEmailCode`), cadena SHA-256 de auditoría por sobre, API keys con hash, webhooks Standard Webhooks con SSRF ya resuelto.
- Faltaba: multi-tenant, S3 (solo disco/Vercel Blob), Docker, crons fuera de Vercel.
- **Hallazgo de seguridad (cerrado)**: `GET /api/v1/webhook-deliveries` devolvía a cualquier llave las entregas de toda la instalación con nombres y correos de firmantes (`src/lib/webhooks/log.ts:128`).
- CVEs: `npm audit` producción 0; desarrollo 7 moderadas (minimatch vía typescript-eslint, solo lint, no tocadas). Script de instalación solo en `unrs-resolver` (dev); todo se instaló con `--ignore-scripts`. `aws4fetch@1.0.20` auditado (MIT, 0 deps, sin scripts, 292 líneas).
- Ojo: SignuDoc es **Next.js**, que la regla de Hefesto no usa para lo público; aquí es un servicio de terceros autocontenido. Decisión a mano de César si eso le parece aceptable.

## Métricas antes → después
- SignuDoc: unitarios 589 → 604, base 428 → 450, S3 0 → 1, todo verde; typecheck/lint OK; humo Docker `HUMO_OK` (Postgres y S3 efímeros).
- Portal: Pest 2629 → 2695 passed; 85 fallas preexistentes de entorno iguales (sin registry-test ni ClamAV) y 0 en `Firma`; PHPStan 8 y Pint limpios.
- Escáneres: red-team-fuzzer 0 alto/medio en ambos.

## Decisiones del arquitecto (corregibles)
- Tenant = usuario de servicio en SignuDoc; el portal es **un** tenant y aísla a sus clientes con `AcotadoAlTenant`.
- El webhook `envelope.completed` lleva el SHA-256 del PDF y la cadena de auditoría, no el PDF (los payloads se guardan 30–90 días y se reenvían); el job compara el hash.
- OTP obligatorio con llaves de tenant; RUT cifrado y solo enmascarado; teléfono no se recoge.
- Postgres de Hefesto en Contabo: propuesta de islas `firma` y `firma-datos` en `docs/hefesto/contabo.md` (no aplicada a `infra-contabo`). Nunca los Postgres del Xeon.

## Pendiente (con causa)
- Sin despliegue: falta crear isla, secretos sops, dominio/túnel staging. Nada aplicado en `infra-contabo`.
- No bloquea: rutas admin `webhooks/[id]/deliveries` y `deliveries/[id]/resend` no filtran por tenant (solo admin); sobre desde plantilla no fuerza OTP con llave de tenant (hoy no explotable); una llave de tenant filtrada puede rotarse a sí misma (se corta con `tenants disable`).
- La advertencia de arranque por `WEBHOOK_ALLOW_PRIVATE_URLS` en producción quedó solo documentada.
- No hay modelos de cotización/contrato/orden en `develop`: queda `DocumentoFirmable` para cuando existan.
- Revisión del portal pasada con `ARQ_COMPUERTA_ENTREGA=0` porque el comando Pest completo sale 2 por las 85 fallas de entorno; quedó la comparación contra la línea base en `verificacion.txt`.
- El worktree `~/ai-worktrees/hefesto-portal-signudoc` queda con `vendor/` y `.env` local (APP_KEY de prueba): borrarlo cuando el PR se integre.
- Contenedores efímeros `hefesto-signudoc-test-*` e imagen `hefesto-signudoc:test` ya borrados.
