# Auditoría recordatorios-mvp (1-dic-2026)
Rama y commit auditados: `origin/main` @ `82519cae4bf2` (2026-11-05, «Merge pull request #4 … bugfix/strix-pin-20261030»; no existe `origin/develop`) · Worktree: `~/ai-worktrees/auditoria-20261201/recordatorios-mvp`
Stack: monorepo npm (Node ≥22.12, TS 6): SPA React + react-router + supabase-js (PKCE) en `apps/web`; worker Node (`apps/worker`: envíos por correo/Resend y Telegram, saneo de comprobantes, ARCOP); Supabase autohospedado (GoTrue v2.196, PostgREST, Storage, Edge Functions Deno) tras Envoy y Caddy; Postgres con RLS · Qué hace: app de recordatorios de vencimientos (contribuciones, permiso de circulación, SOAP, patentes) con comprobantes cifrados y avisos por correo/Telegram.
Toca: auth (GoTrue + TOTP/aal2) **sí** · cobro **no** (prohibido por diseño: solo «Ir al sitio oficial»; no hay pasarela) · datos personales **sí** (correo, chat_id de Telegram cifrado, comprobantes de pago cifrados, IP seudonimizada).

Alcance leído: las 13 migraciones (lockdown, perfil/consentimiento, obligaciones, reminder_sends, receipts + Storage, cuenta y canales, topes, arcop/mfa, auth_arcop) en sus políticas y funciones `security definer`; Edge Functions `telegram-webhook`, `resend-webhook`, `receipt-download`, `export-download`, `_shared/http.ts`, `_shared/servicios.ts`; worker `ticks/dispatch.ts`, `channels/telegram.ts` (envío), `sanitize.ts`; `packages/core/src/messages.ts` y `validators.ts`; configuración de GoTrue y reparto de `JWT_SECRET` en `deploy/compose.yml`; cabeceras de `deploy/web/Caddyfile`; SPA `routes.tsx`, `AppShell.tsx`, `Pendiente.tsx`, `AppLink.tsx`, `lib/supabase.ts`, `styles.css`, `index.html`. gitleaks sobre todo el historial (57 commits): sin hallazgos.
No se leyó: `ticks/plan.ts`, `receipts.ts`, `arcop.ts`, `maintenance.ts`, `heartbeat.ts`, `channels/email.ts` en detalle, `crypto-box`/`crypto-stream`/`rcps1`/`rcpt1` (criptografía propia: merece revisión aparte), Envoy (`lds.template.yaml`, `envoy.yaml`) salvo la línea de X-Real-IP, `api.caddy`, `functions/main/index.ts`, scripts de respaldo/restauración, `data/*.csv`, tests. Las pantallas de la SPA son todavía marcadores `Pendiente` (punto de control v0): no hay formularios que auditar. Nada se ejecutó ni se verificó en navegador.

## Hallazgos

### [MEDIA] M-01 Fijación de vínculo de Telegram: un tercero hace que el bot oficial le escriba a la víctima con texto suyo, y desconecta los avisos propios de la víctima
- Categoría: seguridad
- Dónde: `supabase/migrations/20261005000600_cuenta_y_canales.sql:38-47` (`create_telegram_link_token`: el token no queda ligado a ningún chat ni a confirmación en la app) y `:50-64` (`consume_telegram_link_token`; en `:59` borra el vínculo que el MISMO chat tenía con otra cuenta); `supabase/functions/telegram-webhook/handler.ts:52-55` (cualquier chat privado que mande `/start <token>` vincula); `apps/worker/src/ticks/dispatch.ts:54-60` y `:80-88` (envía al chat vinculado); el texto lleva el `alias` del atacante, `packages/core/src/messages.ts:20-30,42-43` (`scrubAlias` quita RUT, patentes, montos y números de ≥3 dígitos, pero deja dominios y palabras: «paga en tgr-pago.cl» sobrevive, y Telegram autoenlaza dominios aunque `link_preview` esté desactivado).
- Vector: el atacante crea una cuenta, pide su token de vinculación y le manda a la víctima el enlace profundo `https://t.me/<bot>?start=<token>` («activa tus avisos de permiso de circulación»). La víctima pulsa «Iniciar»; el bot responde «Listo, vuelve a la app» y su chat queda unido a la cuenta del atacante. Desde ahí el atacante, creando obligaciones y vencimientos con fechas a su gusto, hace que el bot oficial le mande a la víctima «Recordatorio: Permiso de circulación (paga en <dominio-del-atacante>) vence el …» con la apariencia legítima del servicio. Si la víctima ya tenía el bot vinculado a su propia cuenta, ese vínculo se borra en silencio (`:59`) y deja de recibir sus recordatorios reales. Sin cuenta de la víctima ni acceso privilegiado; requiere un clic (ingeniería social).
- Test que lo reproduce (pgTAP, en `supabase/tests/060_funciones.test.sql`):
```sql
-- A (atacante) genera token; el chat de B (víctima), ya vinculado a B, lo consume.
select set_config('request.jwt.claims', json_build_object('sub', :'uid_b', 'role', 'authenticated')::text, true);
-- … B vinculado con chat_id_hash = repeat('b',64)
select set_config('request.jwt.claims', json_build_object('sub', :'uid_a', 'role', 'authenticated')::text, true);
select public.create_telegram_link_token() as tok \gset
set role edge_fn;
select is(private.consume_telegram_link_token(encode(extensions.digest(:'tok','sha256'),'hex'), '\x01', repeat('b',64)),
          false, 'un chat ya vinculado no se re-vincula a otra cuenta sin confirmación');  -- hoy: true
reset role;
select is((select user_id from public.telegram_links where chat_id_hash = repeat('b',64)), :'uid_b'::uuid,
          'el vínculo de la víctima sigue intacto');  -- hoy: pasa a uid_a
```
- Arreglo sugerido: vinculación en dos pasos (el bot devuelve un código corto que hay que escribir en la app con la sesión del dueño, o la app muestra «¿vincular el chat de @usuario?» antes de activar), nunca robar un chat ya vinculado sin esa confirmación; y en `scrubAlias` quitar también dominios/URLs (`\b[\w-]+(\.[\w-]+)+\b`), igual que la CHECK de la base.

### [BAJA] M-02 Vincular Telegram (y desvincularlo) no exige aal2 aunque la cuenta tenga TOTP
- Categoría: seguridad
- Dónde: `supabase/migrations/20261005000600_cuenta_y_canales.sql:38-47` (`create_telegram_link_token` solo comprueba `auth.uid()`), `:26-28` (`delete` sobre `telegram_links` sin `receipts_mfa_ok()`). Contrasta con `20261005001000_arcop_mfa.sql:18,34`, donde borrado de cuenta y exportación sí exigen aal2.
- Vector: con una sesión aal1 robada (contraseña filtrada, sin el TOTP), el atacante redirige los recordatorios al Telegram propio y ve tipo de obligación, alias depurado y fechas de la víctima (datos de bajo impacto), o los corta borrando el vínculo.
- Test que lo reproduce (pgTAP):
```sql
-- usuario con factor TOTP verificado y JWT aal1
select set_config('request.jwt.claims', json_build_object('sub', :'uid', 'role','authenticated','aal','aal1')::text, true);
set role authenticated;
select throws_ok('select public.create_telegram_link_token()', '42501', 'requiere_aal2');  -- hoy: devuelve token
```
- Arreglo sugerido: `if not private.receipts_mfa_ok() then raise exception 'requiere_aal2'` en `create_telegram_link_token`, y añadir `receipts_mfa_ok()` a la política `tl_delete`.

### [BAJA] M-03 `JWT_SECRET` simétrico (HS256) compartido por cuatro contenedores, contra lo que declara el CLAUDE.md
- Categoría: seguridad
- Dónde: `deploy/compose.yml:89` (auth), `:147` (rest), `:180` (storage), `:216` (api-gw). `CLAUDE.md` (tabla de secretos) dice «Clave privada de firma de JWT: solo `auth`»; `docs/decisiones.md:140-141` reconoce que se usa el HS256 legado y que las claves asimétricas quedan para G1.
- Vector: quien obtenga lectura del entorno de rest, storage o el gateway (RCE o fuga de variables en cualquiera de ellos) puede firmar un JWT `service_role` o de cualquier usuario y leer todo vía PostgREST interno, saltando RLS. No es explotable desde fuera por sí solo.
- Test que lo reproduce (política de compose, en `deploy/policy/compose-policy.test.sh`):
```bash
@test "solo auth conoce la clave que FIRMA JWT" {
  run yq '.services | to_entries | map(select(.value.environment | has("JWT_SECRET") or has("PGRST_JWT_SECRET") or has("AUTH_JWT_SECRET") or has("GOTRUE_JWT_SECRET"))) | length' deploy/compose.yml
  [ "$output" -eq 1 ]   # hoy: 4
}
```
- Arreglo sugerido: cerrar G1 antes de producción: GoTrue con clave asimétrica (ES256/RS256) y que rest/storage/api-gw reciban solo el JWKS público.

## Por confirmar
- Criptografía propia (`packages/core/src/crypto-box.ts`, `crypto-stream.ts`, `supabase/functions/_shared/rcpt1.ts`, `rcps1.ts`): no se revisó (nonces, AAD con id de fila/usuario para impedir intercambiar blobs entre registros, rotación por `key_id`). Es la pieza que protege los comprobantes; merece una revisión dedicada.
- `resend-webhook`: la firma Svix se verifica bien (HMAC, ventana de 5 min, tiempo constante), pero no hay deduplicación por `svix-id`. Hoy es inocuo porque las marcas son idempotentes (`coalesce`), y el formato exacto del payload de Resend figura como «NO VERIFICADO» en el propio código (`handler.ts:4,47`): confirmarlo en staging.
- `telegram-webhook` lee `req.json()` sin tope de tamaño (`handler.ts:46`); solo llega tras pasar ruta + cabecera secretas, así que el riesgo es bajo, pero conviene reutilizar `cuerpoAcotado`.
- GoTrue: `GOTRUE_SECURITY_CAPTCHA_ENABLED` por omisión `true` con `TURNSTILE_SECRET` por omisión vacío (`deploy/compose.yml:98-101`): confirmar que GoTrue falla cerrado (rechaza registro/ingreso) y no abierto con secreto vacío; el proveedor «turnstile» está marcado «NO VERIFICADO» en el propio compose.
- `ticks/plan.ts` y los topes de envío por usuario (`POR_USUARIO`) no se leyeron: confirmar que un usuario no puede forzar muchos envíos el mismo día a su propio correo (costo de Resend/reputación del dominio).

## Lo que está bien (breve)
- RLS en todas las tablas públicas con `auth.uid() = user_id`, FK compuestas `(id, user_id)` contra IDOR al colgar filas de recursos ajenos, `revoke` por defecto a `anon`/`authenticated`/`public` y `pg_graphql` eliminado; funciones `security definer` con `search_path = ''` y sin parámetros-oráculo.
- Destinatario y contenido de los avisos: el correo sale de `auth.users` (solo confirmado) y el chat de `telegram_links` del propio usuario; la URL de pago viene siempre del catálogo y se exige `https:`; texto plano sin `parse_mode`; los workers sin `BYPASSRLS` y con permisos por columna.
- Webhooks: Telegram con segmento de ruta + cabecera secretos comparados en tiempo constante y arranque que exige ≥32 caracteres; Resend con firma Svix y tope de cuerpo leído en flujo.
- Descargas: JWT verificado contra GoTrue y `sub` coincidente; lectura con el JWT del usuario (RLS + aal2); sin URL firmada ni `service_role` en las funciones; `attachment`, `nosniff`, `CSP: sandbox`, `no-store`; exportación de descarga única.
- Comprobantes: tipo por magic bytes, PDF siempre rasterizado en un proceso hijo con `ulimit` y sin entorno, imágenes re-codificadas sin metadatos; topes de cantidad y espacio con candado por usuario.
- aal2 obligatorio para leer comprobantes, exportar, programar el borrado y desactivar la protección MFA; secreto TOTP cifrado en reposo; rotación de refresh tokens y re-autenticación para cambiar contraseña; `X-Real-IP` lo fija Envoy (no el cliente).
- SPA: CSP estricta sin `unsafe-inline`, PKCE, `detectSessionInUrl: false`; base de accesibilidad correcta (salto al contenido, `:focus-visible` de 3 px, `scroll-padding-top` para la cabecera fija, `prefers-reduced-motion`, tokens claro/oscuro, objetivos `min-h-11`, `NavLink` con `aria-current`). El contraste de los tokens no se midió (el propio CSS lo deja para F9).
- Rendimiento: índices en `user_id`/`(user_id, due_date)`/colas, reclamos con `SKIP LOCKED` y reparto por usuario, exportaciones en flujo.
