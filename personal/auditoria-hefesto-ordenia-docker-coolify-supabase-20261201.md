# Auditoría ordenia-docker-coolify-supabase (1-dic-2026)
Rama y commit auditados: `origin/main` @ `8dd1810` (worktree `~/ai-worktrees/auditoria-20261201/ordenia-docker-coolify-supabase`).
· Stack: Next.js 16.4.3 + React 19.2 + Supabase Auth + Postgres (Drizzle/pg) + gateway WhatsApp y bridge Bitwarden en Node.
· Qué hace: despliegue Docker/Coolify + Supabase de Ordenia (captura y clasificación de notas, tareas y eventos).
· Toca: auth sí / cobro no / datos personales sí.

**Mismo repo que `ordenia`.** Los checkouts `~/Dev/personal/ordenia` y `~/Dev/personal/ordenia-docker-coolify-supabase`
apuntan al mismo remoto (`buguenocesar92/ordenia-docker-coolify-supabase`) y el árbol de `8dd1810` es idéntico
(`git ls-tree -r` sin diferencias). Los hallazgos, el alcance leído, las pruebas y los arreglos están en
`~/Dev/reports/personal/auditoria-hefesto-ordenia-20261201.md`; aplican tal cual aquí. Se recomienda archivar uno de los
dos checkouts para no auditar ni parchear dos veces.

## Hallazgos (mismo detalle en el informe de ordenia)
- [MEDIA] ORD-01 Sin límite de uso en `/api/classify`, `/api/vault`, `/api/connections`, `/api/entries` con registro abierto (`app/api/classify/route.ts:2`, `app/organizer.ts:12`)
- [MEDIA] ORD-02 Login por server action: el límite por IP de GoTrue ve la IP del servidor; sin throttle propio ni MFA (`app/login/actions.ts:4-8`)
- [MEDIA] ORD-03 Datos personales y de salud en claro, sin FK/cascade a `auth.users` ni borrado/exportación de cuenta (`supabase/migrations/001_ordenia.sql:3-14`)
- [MEDIA] ORD-04 Contraste insuficiente y foco < 3:1; `outline:0` en el campo de captura y el buscador (`app/globals.css:2`)
- [MEDIA] ORD-05 Modales sin trampa de foco; dos sin `Esc` (`app/dashboard.tsx:31`, `app/secure-capture.tsx:3`)
- [BAJA] ORD-06 Sin CSP/HSTS/anti-framing (`next.config.ts:2`)
- [BAJA] ORD-07 `?message=` arbitrario reflejado en login/reset (`app/login/page.tsx:3`)
- [BAJA] ORD-08 Cambio de contraseña sin reautenticación (`app/login/actions.ts:10`)
- [BAJA] ORD-09 Webhook WhatsApp síncrono y verify token sin comparación constante (`integrations/whatsapp-gateway.mjs:6`)
- [BAJA] ORD-10 Bridge Bitwarden pasa todo su entorno (sesiones de todos) a `bw` (`integrations/bitwarden-bridge.mjs:8`)
- [BAJA] ORD-11 App con rol dueño de Postgres: RLS sin efecto, aislamiento solo por código (`db/index.ts:4`)
- [BAJA] ORD-12 Listados sin paginar y `folderResolver` escanea todas las entradas en cada escritura (`app/api/entries/route.ts:8`, `app/folders.ts:2`)
- [BAJA] ORD-13 Botones de icono sin nombre y áreas táctiles < 24×24 (`app/dashboard.tsx:24`, `app/globals.css:2`)

## Por confirmar
Ver informe de ordenia (flujo n8n fuera del repo, límites de GoTrue, cadenas de prueba en el historial).

## Lo que está bien (breve)
Sin IDOR (todas las consultas filtran por `userId`), esquema revocado a `anon`/`authenticated`, sin claves privadas en el
cliente, CSRF por `Origin`, webhooks con Bearer/HMAC y dedupe transaccional, sin SSRF.
