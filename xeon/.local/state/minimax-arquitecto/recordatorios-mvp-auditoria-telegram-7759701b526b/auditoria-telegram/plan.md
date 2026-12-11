# Auditoría 2026-12-01 · recordatorios-mvp · vínculo de Telegram (M-01 y M-02)

- Rama: `fix/auditoria-telegram`
- Base: `origin/main` @ `82519cae4bf220f2528c2501ae451ad28a238d39` (el repo no tiene `origin/develop`)
- Worktree: `/home/cesar/ai-worktrees/recordatorios-mvp-auditoria-telegram`
- Informe: `~/Dev/reports/personal/auditoria-hefesto-recordatorios-mvp-20261201.md`
- Hallazgos que cubre: **M-01** (fijación del vínculo de Telegram) y **M-02** (vincular/desvincular sin aal2).
- Fuera: M-03 (clave HS256 compartida, pendiente G1) y todo lo demás del informe.

> **Verificación ajustada 2-dic: sin Xeon; evidencia remota (gh pr checks) donde hace falta base de datos.**
> Regla de César (2-dic): en el Xeon solo código y tests puntuales livianos; nada de docker, suites completas, E2E ni
> builds pesados. Salen del local `db-reset-local.sh`, `test-db.sh` (pgTAP), `gen-types.sh`, `test-functions.sh`
> (Deno), `stack.sh`, la CLI de Supabase, `local-secrets.mjs` y `npm test` completo: **todos usan docker o son la
> suite entera**. Alcance, archivos y tests de aceptación **no cambian**.
> - **Local (host, sin contenedor):** Vitest puntual de T3 (`apps/web`, `account.data.test.ts`) y T4 (`packages/core`,
>   `messages.test.ts`), `typecheck`/`lint` de esos workspaces, `bash scripts/guardrails.sh`, los escáneres estáticos.
> - **Remota:** `.github/workflows/ci.yml` corre en todo `pull_request` (`:10`) en `ubuntu-24.04` fijo (`:22,47,69`;
>   no usa `RUNNER_CI` ni el Xeon). El job `integracion` (`:67-102`, `needs: [candados, unitarias]`) corre en orden
>   db-reset, pgTAP, `gen-types --check`, gateway, Deno, worker, web y restauración. Consecuencias que deciden el orden:
>   - un paso rojo corta los siguientes: el rojo de Deno (T2) solo se ve si pgTAP y `gen-types --check` pasan, así que
>     no puede ir en el mismo push que el rojo de pgTAP (T1);
>   - si `unitarias` (Vitest, tipos, lint) falla, `integracion` ni arranca: ningún push lleva un Vitest en rojo
>     (los rojos de T3 y T4 son locales).
> - **Tipos (`apps/web/src/types/database.ts`)**: `gen-types.sh` necesita el stack en docker (`scripts/gen-types.sh:18-21`),
>   así que no se puede regenerar en el Xeon, y `--check` en CI no imprime el contenido (`:28-29`). La migración solo
>   añade dos funciones a `public` (`confirm_telegram_link(text) → text`, `unlink_telegram() → void`); `consume` y la
>   tabla de tokens viven en `private`, que no se genera. Se aplica el **único desvío declarado** de la regla «nunca a
>   mano»: el constructor transcribe esas dos entradas copiando la forma exacta de sus gemelas del mismo archivo
>   (ver Tarea 1), y `gen-types.sh --check` del job `integracion` lo verifica **byte a byte** contra la salida real de
>   la CLI fijada. Si `--check` falla, no se retoca a ciegas: `bloqueo.md` y decide la coordinación (alternativa:
>   que `gen-types.sh --check` imprima `diff -u`, cambio fuera de este alcance).
> - **Pushes previstos: tres** (PR hacia `main`; el repo no tiene `develop`). Push 1: T4 completa + test de T1 → rojo
>   de T1 (pgTAP). Push 2: implementación de T1 (con los tipos) + T3 completa + test de T2 → rojo de T2 (Deno) y, de
>   paso, pgTAP y `gen-types --check` en verde. Push 3: implementación de T2 → verde de todo y final. Cada push corre
>   los tres jobs (~80 min de runner como máximo); `ci.yml` no tiene filtros de ruta y no se añaden (sin matrices nuevas).
>   No empujar entre medio: `cancel-in-progress` (`:15-17`) cancelaría el run anterior.
> - El constructor **no empuja ni abre PR**: se detiene en cada «PUNTO DE CONTROL N: esperar al orquestador».
> - **Dependencia:** el carril `fix/sin-identidad-muni` (worktree `recordatorios-mvp-sin-identidad-muni`, commits
>   `2388806` y `471188f`, sin push) amplía `scripts/guardrails.sh` a todo el árbol. Conviene integrarlo a `main`
>   antes del push 1: el CI de un PR corre sobre el merge con `main`, así que los textos nuevos de este carril
>   (`docs/graduacion.md`, `docs/v0-pendiente.md`, mensajes del bot) quedan probados contra el candado ampliado.

## Estado heredado del worktree (2-dic) y PUNTO DE CONTROL 0

Un intento anterior (log `construccion-1.log`: `MiniMax-M3` no reconocido por la CLI) no dejó `verificacion.txt` ni
commits: no hay `### VERIFICAR inicio` sin `fin`, así que el plan se ajusta aquí y no se abre `auditoria-telegram-r2`.
Pero el árbol tiene cambios sin commitear del 1-dic 20:01-20:03: `supabase/tests/062_telegram_vinculo.test.sql`
(nuevo), `supabase/tests/060_funciones.test.sql`, `docs/graduacion.md` y `apps/worker/test/integration/mantencion.test.ts`.
El de `060` se aparta del «Ajuste exacto» (cambia además el `insert` de `:37`, y ese archivo solo admite el ajuste
definido) y el de `mantencion.test.ts` está fuera de los archivos del plan (un `insert` posicional con menos valores
que columnas es válido en PostgreSQL: rellena las primeras N y el resto toma su valor por omisión).

**PUNTO DE CONTROL 0 (orquestador, antes de lanzar al constructor):**
1. `sesion estado .` y `git status`; confirmar que no hay constructor vivo en este worktree.
2. Guardar lo heredado sin perderlo: `git diff > .superpowers/minimax/auditoria-telegram/heredado-20261201.patch` y
   `cp supabase/tests/062_telegram_vinculo.test.sql .superpowers/minimax/auditoria-telegram/heredado-062.sql`.
3. Dejar el árbol en la base: `git checkout -- supabase/tests/060_funciones.test.sql docs/graduacion.md apps/worker/test/integration/mantencion.test.ts`
   y `rm supabase/tests/062_telegram_vinculo.test.sql`. `git status --porcelain` debe quedar vacío.
4. El constructor parte de cero con este plan; no reutiliza el parche.

## Preparación única (antes de la Tarea 1; no es verificación)

Todo desde la raíz del worktree:

```bash
~/bin/carga-segura rmvp-tg-npm -- npm ci --no-audit --no-fund
```

`node_modules` no existe en el worktree recién creado. La CLI de Supabase (`.tools`) y `scripts/local-secrets.mjs`
solo servían al stack local: **ya no se instalan ni se corren**. `.superpowers/` está ignorado (`.gitignore:10`): no
se commitea nada de ahí. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Evidencia remota (la registra **solo el orquestador**; literal de la coordinación 2-dic):
- Rojo: `bash $S/verificar.sh auditoria-telegram <N> --rojo 'gh pr checks 7 -R buguenocesar92/recordatorios-mvp --watch --interval 300'`
- Verde y final: `bash $S/verificar.sh auditoria-telegram <N|final> 'gh pr checks 7 -R buguenocesar92/recordatorios-mvp --watch --interval 300 && test "$(gh pr view 7 -R buguenocesar92/recordatorios-mvp --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 7 -R buguenocesar92/recordatorios-mvp --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
- `7` lo reemplaza el orquestador al re-sellar tras abrir el PR borrador (`--draft --base main`).
- Justo después de cada push, «no checks reported» sale distinto de 0: esperar a que aparezcan los checks antes de
  correr `verificar.sh`. Ese mensaje **no** vale como rojo, ni un check pendiente: el rojo es solo con checks
  registrados y terminados.
- Un rojo remoto solo vale si falla el paso esperado del job `integracion` por el test de la tarea (pgTAP para T1,
  «Edge Functions (Deno)» para T2) y `candados` y `unitarias` pasaron. El orquestador lo comprueba con
  `gh run view <id> -R buguenocesar92/recordatorios-mvp --log-failed`. Si no, el rojo no vale: se diagnostica y se
  vuelve a empujar.

## Diagnóstico (verificado en la base `82519ca`)

### M-01: confirmado

1. `supabase/migrations/20261005000600_cuenta_y_canales.sql:38-47` (`public.create_telegram_link_token`): el token
   solo queda ligado a `auth.uid()`. Nada lo liga al chat que lo va a usar.
2. `supabase/migrations/20261005000600_cuenta_y_canales.sql:50-64` (`private.consume_telegram_link_token`): cualquier
   chat que presente el token queda vinculado **de inmediato** a la cuenta que generó el token. En `:59`
   (`delete from public.telegram_links where chat_id_hash = p_chat_id_hash and user_id <> v_user`) borra sin aviso
   el vínculo que ese mismo chat tenía con **otra** cuenta, la de la víctima.
3. `supabase/functions/telegram-webhook/handler.ts:52-55`: cualquier chat privado que mande `/start <token>` llama a
   `consume` y recibe «Listo, vuelve a la app». No pide confirmación.
4. `apps/worker/src/ticks/dispatch.ts:80-88` (`porTelegram`) envía al chat vinculado al dueño de la obligación, y
   `:54-60` arma el texto con `renderReminder`, que incluye el `alias` del dueño. El alias pasa por
   `packages/core/src/messages.ts:20-30` (`scrubAlias`), que quita RUT, patentes, montos y números de 3 dígitos o
   más, pero **deja dominios, URLs y @usuarios**. Por ejemplo, «paga en tgr-pago.cl» sobrevive y llega en
   `:42-46` como «Recordatorio: Permiso de circulación (paga en tgr-pago.cl) vence el …». La CHECK de la base
   (`20261005000300_obligaciones.sql:10-12`) tampoco los filtra.
5. Vector completo: el atacante genera su token y le manda a la víctima el enlace `t.me/<bot>?start=<token>`. La
   víctima pulsa «Iniciar» y su chat queda unido a la cuenta del atacante, que desde ahí hace que el bot oficial le
   escriba con el texto que él elige. Si la víctima ya tenía el bot vinculado a su propia cuenta, ese vínculo se
   borra (punto 2) y la víctima deja de recibir sus recordatorios reales sin enterarse.

**Por qué no sirve «confirmar desde la sesión de quien generó el token».** En este ataque, quien generó el token es
el atacante: confirmar en su propia sesión no prueba nada. Lo que hay que probar es que **la misma persona** controla
el chat y la cuenta. Por eso la prueba va al revés:

- El bot le da al chat un código de un solo uso que solo ve el dueño del chat.
- Ese código hay que escribirlo en la app, con la sesión del dueño del token.

El atacante no ve el código, porque llega al chat de la víctima. Si la víctima escribe el código en su propia cuenta,
no pasa nada, porque el token es del atacante. Lo que queda abierto es que la víctima le dicte el código al atacante.
Para cubrirlo, el mensaje del bot dice «no lo compartas», y un chat que ya está vinculado a otra cuenta activa nunca
se mueve: para moverlo, su dueño primero manda `/stop`.

### M-02: confirmado

- `20261005000600_cuenta_y_canales.sql:42`: `create_telegram_link_token` solo exige `auth.uid()`.
- `:26` y `:28`: `authenticated` tiene `delete` directo sobre `public.telegram_links` y la política `tl_delete` no
  pasa por `private.receipts_mfa_ok()`.
- En cambio, `20261005001000_arcop_mfa.sql:18,34` sí lo exige para borrar la cuenta y para exportar.
- `private.receipts_mfa_ok()` está en `20261005000500_receipts.sql:30-34`: es aal2 si la cuenta tiene un factor
  verificado o MFA exigido en el perfil.
- El cliente borra por la tabla: `apps/web/src/data/account.data.ts:36-39` (`desvincularTelegram`). Una política RLS
  que niega el borrado no da error en PostgREST, solo borra 0 filas, así que la app no podría avisar «requiere
  segundo factor». Por eso el borrado pasa a una RPC que lanza `requiere_aal2`, y se retira el `delete` directo.

### Contexto que el constructor necesita

- Las migraciones se numeran `20261005000000` … `20261005001100_auth_arcop.sql` (la última). La nueva es
  **`supabase/migrations/20261005001200_telegram_vinculo_confirmado.sql`**.
- pgTAP:
  - Archivos `supabase/tests/NNN_*.test.sql`.
  - Ayudas en `supabase/seed.sql:35-59`: `tests.as_user(uid, aal default 'aal1')`, `tests.as_role`, `tests.as_owner`
    y `tests.create_consented_user`.
  - Runner: `scripts/test-db.sh [archivo…]`, que exige que `plan(N)` coincida con las aserciones (ajuste 2-dic: solo
    lo corre el job `integracion` del CI; en el host está prohibido).
  - Modelos: `supabase/tests/060_funciones.test.sql:21-50` (token y `edge_fn`) y `supabase/tests/070_arcop_mfa.test.sql:10-18`
    (factor TOTP verificado, `requiere_aal2`).
- El invariante «`edge_fn` ejecuta exactamente tres funciones» (`060_funciones.test.sql:12-17`, `docs/decisiones.md:45`)
  se conserva: `private.consume_telegram_link_token(text, bytea, text)` mantiene el nombre y los argumentos y solo
  cambia lo que devuelve (de `boolean` a `text`).
- Deno (Edge Functions): `scripts/test-functions.sh` corre todo `supabase/functions/tests/` en la imagen fijada (en
  docker: ajuste 2-dic, solo en CI).
  Modelo: `supabase/functions/tests/telegram-webhook.test.ts`.
- Vitest: `apps/web` (`src/data/account.data.test.ts`, cliente falso en `src/test/fake-supabase.ts`, donde las RPC se
  responden con la clave `rpc:<fn>:call`) y `packages/core` (`src/messages.test.ts`).
- Tipos de la base: `apps/web/src/types/database.ts` se **genera** con `scripts/gen-types.sh` y nunca se edita a
  mano. CI lo comprueba con `--check` (`.github/workflows/ci.yml:85-86`). Excepción única de este plan (ajuste 2-dic):
  las dos entradas de la Tarea 1, Fase 2, paso 5.
- No hay pantalla que use Telegram todavía. `apps/web` solo tiene la capa de datos, y la pantalla F7-canales es
  **[PUNTO DE CONTROL v0]** (`docs/v0-pendiente.md:31`). Este plan no toca UI: actualiza el contrato de F7 en ese doc.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa en un solo flujo: un paso más de
  confirmación en dos funciones SQL, una RPC nueva y un mensaje del bot. No hay tres casos que varíen ni un
  acoplamiento probado que un patrón resuelva.

## Tarea 1: Base de datos: vínculo en dos pasos con código, sin robar chats, y aal2 (M-01 + M-02)

**Archivos**

- nuevo `supabase/migrations/20261005001200_telegram_vinculo_confirmado.sql`
- nuevo `supabase/tests/062_telegram_vinculo.test.sql` (test de aceptación, copiar tal cual)
- `supabase/tests/060_funciones.test.sql`: ajuste obligado por el cambio de contrato, exacto más abajo
- `apps/web/src/types/database.ts`: las dos entradas de funciones que fija la Fase 2, paso 5 (ajuste 2-dic; verificadas
  por `gen-types.sh --check` en CI)
- `docs/graduacion.md`: filas `:24-25` y `:67`

**Contrato nuevo**

| Función | Quién | Qué hace |
|---|---|---|
| `private.consume_telegram_link_token(p_token_hash text, p_chat_id_enc bytea, p_chat_id_hash text) returns text` | `edge_fn` (solo) | Si el token está vigente, sin usar y **sin chat reclamado**, guarda en el token el chat cifrado, su HMAC y el sha256 de un código nuevo de 8 caracteres (alfabeto `ABCDEFGHJKMNPQRSTUVWXYZ23456789`), y devuelve el código. Si no, devuelve `null`. **No toca `public.telegram_links`.** |
| `public.confirm_telegram_link(p_code text) returns text` | `authenticated` | `no_autenticado` / `requiere_aal2` como excepción `42501`. Normaliza el código (mayúsculas, sin espacios ni guiones). Busca el token pendiente de `auth.uid()` (vigente, sin usar, con chat reclamado). Devuelve, en este orden: `'sin_solicitud'` si no hay; `'codigo_invalido'` si no coincide (suma 1 a `attempts`, y al llegar a 5 invalida el token); `'chat_vinculado_a_otra_cuenta'` si ese chat está vinculado a otra cuenta y **no** está detenido (`blocked_at is null`), sin consumir el token; `'ok'` en otro caso, después de borrar el vínculo detenido que ese chat tenía con otra cuenta, crear o actualizar el propio y marcar el token usado. |
| `public.create_telegram_link_token()` | `authenticated` | Igual que antes, más `requiere_aal2` (`42501`) si `not private.receipts_mfa_ok()`. |
| `public.unlink_telegram() returns void` | `authenticated` | `no_autenticado` / `requiere_aal2` (`42501`); borra el vínculo propio. |
| tabla `public.telegram_links` | — | Se retira `delete` a `authenticated` y la política `tl_delete`: desvincular es solo por `unlink_telegram()`. |

**Migración (contenido exigido; los comentarios pueden variar, la lógica no)**

```sql
-- Auditoría 2026-12-01, M-01 y M-02. El bot ya no vincula: reclama el token para el chat y le devuelve un
-- código de un uso que solo ve el dueño del chat; el vínculo nace cuando el dueño del TOKEN escribe ese
-- código en la app (prueba de que chat y cuenta son de la misma persona). Un chat vinculado a otra cuenta
-- activa nunca se mueve (antes se borraba en silencio): su dueño primero manda /stop. Vincular, confirmar
-- y desvincular exigen aal2 si la cuenta tiene MFA (como ARCOP, 20261005001000).

alter table private.telegram_link_tokens
  add column chat_id_enc bytea,
  add column chat_id_hash text check (chat_id_hash ~ '^[0-9a-f]{64}$'),
  add column code_hash text check (code_hash ~ '^[0-9a-f]{64}$'),
  add column attempts smallint not null default 0;

create or replace function public.create_telegram_link_token() returns text language plpgsql security definer
set search_path = '' as $$
declare v_token text := rtrim(translate(encode(extensions.gen_random_bytes(32), 'base64'), '+/', '-_'), '=');
begin
  if auth.uid() is null then raise exception 'no_autenticado' using errcode = '42501'; end if;
  if not private.receipts_mfa_ok() then raise exception 'requiere_aal2' using errcode = '42501'; end if;
  delete from private.telegram_link_tokens where user_id = auth.uid();
  insert into private.telegram_link_tokens (token_hash, user_id, expires_at)
  values (encode(extensions.digest(v_token, 'sha256'), 'hex'), auth.uid(), now() + interval '15 minutes');
  return v_token;
end $$;

drop function private.consume_telegram_link_token(text, bytea, text);
create function private.consume_telegram_link_token(p_token_hash text, p_chat_id_enc bytea, p_chat_id_hash text)
returns text language plpgsql security definer set search_path = '' as $$
declare
  v_alfabeto constant text := 'ABCDEFGHJKMNPQRSTUVWXYZ23456789';
  v_bytes bytea := extensions.gen_random_bytes(8);
  v_codigo text := '';
begin
  if p_chat_id_hash is null or p_chat_id_hash !~ '^[0-9a-f]{64}$' or p_chat_id_enc is null then return null; end if;
  for i in 0..7 loop
    v_codigo := v_codigo || substr(v_alfabeto, get_byte(v_bytes, i) % 31 + 1, 1);
  end loop;
  update private.telegram_link_tokens
     set chat_id_enc = p_chat_id_enc, chat_id_hash = p_chat_id_hash,
         code_hash = encode(extensions.digest(v_codigo, 'sha256'), 'hex')
   where token_hash = p_token_hash and used_at is null and expires_at > now() and chat_id_hash is null;
  if not found then return null; end if;
  return v_codigo;
end $$;

create function public.confirm_telegram_link(p_code text) returns text language plpgsql security definer
set search_path = '' as $$
declare
  v_uid uuid := auth.uid();
  v_tok private.telegram_link_tokens%rowtype;
  v_codigo text := upper(regexp_replace(coalesce(p_code, ''), '[[:space:]-]', '', 'g'));
begin
  if v_uid is null then raise exception 'no_autenticado' using errcode = '42501'; end if;
  if not private.receipts_mfa_ok() then raise exception 'requiere_aal2' using errcode = '42501'; end if;
  select * into v_tok from private.telegram_link_tokens
   where user_id = v_uid and used_at is null and expires_at > now() and chat_id_hash is not null
   for update;
  if not found then return 'sin_solicitud'; end if;
  if v_tok.code_hash is distinct from encode(extensions.digest(v_codigo, 'sha256'), 'hex') then
    update private.telegram_link_tokens
       set attempts = attempts + 1, used_at = case when attempts + 1 >= 5 then now() end
     where token_hash = v_tok.token_hash;
    return 'codigo_invalido';
  end if;
  if exists (select 1 from public.telegram_links
              where chat_id_hash = v_tok.chat_id_hash and user_id <> v_uid and blocked_at is null) then
    return 'chat_vinculado_a_otra_cuenta';
  end if;
  delete from public.telegram_links where chat_id_hash = v_tok.chat_id_hash and user_id <> v_uid;
  insert into public.telegram_links (user_id, chat_id_enc, chat_id_hash) values (v_uid, v_tok.chat_id_enc, v_tok.chat_id_hash)
  on conflict (user_id) do update set chat_id_enc = excluded.chat_id_enc, chat_id_hash = excluded.chat_id_hash,
                                      linked_at = now(), blocked_at = null;
  update private.telegram_link_tokens set used_at = now() where token_hash = v_tok.token_hash;
  return 'ok';
end $$;

create function public.unlink_telegram() returns void language plpgsql security definer set search_path = '' as $$
begin
  if auth.uid() is null then raise exception 'no_autenticado' using errcode = '42501'; end if;
  if not private.receipts_mfa_ok() then raise exception 'requiere_aal2' using errcode = '42501'; end if;
  delete from public.telegram_links where user_id = auth.uid();
end $$;

drop policy tl_delete on public.telegram_links;
revoke delete on public.telegram_links from authenticated;

revoke execute on function public.confirm_telegram_link(text), public.unlink_telegram() from public, anon;
grant execute on function public.confirm_telegram_link(text), public.unlink_telegram() to authenticated;
revoke execute on function private.consume_telegram_link_token(text, bytea, text) from public, anon, authenticated;
grant execute on function private.consume_telegram_link_token(text, bytea, text) to edge_fn;
```

**Ajuste exacto de `supabase/tests/060_funciones.test.sql`.** El contrato de `consume` cambió y ya no vincula. Es el
único cambio permitido en ese archivo:

- `:3`: `select plan(28);` pasa a `select plan(29);`
- `:31-35` (desde `select tests.as_role('edge_fn');` hasta `false, 'la segunda vez devuelve false');`) se reemplazan
  por:

```sql
select tests.as_role('edge_fn');
select private.consume_telegram_link_token(encode(extensions.digest(:'tok', 'sha256'), 'hex'), '\x0102'::bytea, repeat('c', 64)) as cod \gset
select ok(:'cod' ~ '^[A-HJKMNP-Z2-9]{8}$', 'edge_fn reclama el token una vez y recibe el código');
select is(private.consume_telegram_link_token(encode(extensions.digest(:'tok', 'sha256'), 'hex'), '\x0102'::bytea, repeat('c', 64)),
          null, 'la segunda vez devuelve null');
select tests.as_user(:'a');
select is(public.confirm_telegram_link(:'cod'), 'ok', 'el dueño del token confirma con el código y queda vinculado');
```

- `:39` (token vencido) pasa a:
  `select is(private.consume_telegram_link_token(repeat('d', 64), '\x03'::bytea, repeat('e', 64)), null, 'token vencido devuelve null');`

  La línea de `:38` (`select tests.as_role('edge_fn');`) se queda. Antes de ella ahora el rol es `as_owner`, por el
  insert de `:37`: no cambia.

**Test de aceptación: `supabase/tests/062_telegram_vinculo.test.sql` (copiar tal cual)**

```sql
-- Vínculo de Telegram en dos pasos (auditoría 2026-12-01, M-01 y M-02). El bot reclama el token para el
-- chat y le da un código que solo ve el dueño del chat; el vínculo nace cuando el dueño del TOKEN lo
-- escribe en la app. Un chat vinculado a otra cuenta activa nunca se mueve. Vincular, confirmar y
-- desvincular exigen aal2 si la cuenta tiene MFA.
begin;
select plan(25);
select tests.as_owner();
select tests.create_consented_user('v@example.test') as v \gset
select tests.create_consented_user('a@example.test') as a \gset
select tests.create_consented_user('x@example.test') as x \gset
select tests.create_consented_user('y@example.test') as y \gset
select tests.create_consented_user('v2@example.test') as v2 \gset
select tests.create_consented_user('m@example.test') as m \gset
insert into auth.mfa_factors (id, user_id, friendly_name, factor_type, status, created_at, updated_at)
values (gen_random_uuid(), :'m', 'totp', 'totp', 'verified', now(), now());
insert into public.telegram_links (user_id, chat_id_enc, chat_id_hash) values (:'m', '\x0e'::bytea, repeat('e', 64));

-- 1. La víctima vincula su propio chat (b…b) en dos pasos.
select tests.as_user(:'v');
select public.create_telegram_link_token() as tok_v \gset
select tests.as_role('edge_fn');
select private.consume_telegram_link_token(encode(extensions.digest(:'tok_v', 'sha256'), 'hex'), '\x0b'::bytea, repeat('b', 64)) as cod_v \gset
select ok(:'cod_v' ~ '^[A-HJKMNP-Z2-9]{8}$', 'el bot recibe un código de 8 caracteres sin ambiguos');
select tests.as_owner();
select is((select count(*)::int from public.telegram_links where chat_id_hash = repeat('b', 64)), 0,
          'reclamar el token NO vincula todavía');
select is((select code_hash from private.telegram_link_tokens where token_hash = encode(extensions.digest(:'tok_v', 'sha256'), 'hex')),
          encode(extensions.digest(:'cod_v', 'sha256'), 'hex'), 'solo se guarda el sha256 del código');
select tests.as_user(:'v');
select is(public.confirm_telegram_link(' ' || lower(:'cod_v') || ' '), 'ok', 'el dueño del token confirma (sin distinguir mayúsculas ni espacios)');
select tests.as_owner();
select is((select user_id from public.telegram_links where chat_id_hash = repeat('b', 64)), :'v'::uuid, 'el chat b quedó con v');

-- 2. Ataque M-01: a genera su token y el chat de v pulsa el enlace.
select tests.as_user(:'a');
select public.create_telegram_link_token() as tok_a \gset
select tests.as_role('edge_fn');
select private.consume_telegram_link_token(encode(extensions.digest(:'tok_a', 'sha256'), 'hex'), '\x0b'::bytea, repeat('b', 64)) as cod_a \gset
select tests.as_owner();
select is((select user_id from public.telegram_links where chat_id_hash = repeat('b', 64)), :'v'::uuid,
          'pulsar el enlace del atacante no toca el vínculo de la víctima');
select tests.as_role('edge_fn');
select is(private.consume_telegram_link_token(encode(extensions.digest(:'tok_a', 'sha256'), 'hex'), '\x0c'::bytea, repeat('c', 64)),
          null, 'un token ya reclamado por un chat no lo reclama otro');
select tests.as_user(:'a');
select is(public.confirm_telegram_link('ZZZZZZZZ'), 'codigo_invalido', 'sin el código el atacante no vincula');
select is(public.confirm_telegram_link(:'cod_a'), 'chat_vinculado_a_otra_cuenta',
          'aunque obtenga el código, un chat vinculado a otra cuenta activa no se mueve');
select tests.as_owner();
select is((select user_id from public.telegram_links where chat_id_hash = repeat('b', 64)), :'v'::uuid,
          'el vínculo de la víctima sigue intacto');

-- 3. El código solo vale para el dueño del token.
select tests.as_user(:'x');
select is(public.confirm_telegram_link(:'cod_a'), 'sin_solicitud', 'otra cuenta no usa un código ajeno');

-- 4. Cinco códigos errados invalidan la solicitud.
select tests.as_user(:'y');
select public.create_telegram_link_token() as tok_y \gset
select tests.as_role('edge_fn');
select private.consume_telegram_link_token(encode(extensions.digest(:'tok_y', 'sha256'), 'hex'), '\x0d'::bytea, repeat('d', 64)) as cod_y \gset
select tests.as_user(:'y');
select results_eq($$select public.confirm_telegram_link('ZZZZZZZZ') from generate_series(1, 5)$$,
                  array['codigo_invalido', 'codigo_invalido', 'codigo_invalido', 'codigo_invalido', 'codigo_invalido']::text[],
                  'cinco intentos errados');
select is(public.confirm_telegram_link(:'cod_y'), 'sin_solicitud', 'tras 5 intentos errados ni el código correcto sirve');

-- 5. Con /stop el dueño del chat libera el vínculo y puede moverlo a otra cuenta suya con el código.
select tests.as_role('edge_fn');
select private.mark_channel_event('telegram_stopped', repeat('b', 64));
select tests.as_user(:'v2');
select public.create_telegram_link_token() as tok_v2 \gset
select tests.as_role('edge_fn');
select private.consume_telegram_link_token(encode(extensions.digest(:'tok_v2', 'sha256'), 'hex'), '\x0b'::bytea, repeat('b', 64)) as cod_v2 \gset
select tests.as_user(:'v2');
select is(public.confirm_telegram_link(:'cod_v2'), 'ok', 'con el vínculo anterior detenido por /stop, el código mueve el chat');
select tests.as_owner();
select is((select user_id from public.telegram_links where chat_id_hash = repeat('b', 64)), :'v2'::uuid, 'el chat b quedó con v2');
select is((select count(*)::int from public.telegram_links where user_id = :'v'), 0, 'y v ya no lo tiene');

-- 6. M-02: con TOTP verificado, aal1 no vincula, no confirma ni desvincula.
select tests.as_user(:'m');
select throws_ok('select public.create_telegram_link_token()', '42501', 'requiere_aal2', 'aal1 con TOTP no genera el enlace');
select throws_ok($$select public.confirm_telegram_link('ZZZZZZZZ')$$, '42501', 'requiere_aal2', 'aal1 con TOTP no confirma');
select throws_ok('select public.unlink_telegram()', '42501', 'requiere_aal2', 'aal1 con TOTP no desvincula');
select tests.as_owner();
select is((select count(*)::int from public.telegram_links where user_id = :'m'), 1, 'el intento aal1 no borró nada');
select tests.as_user(:'m', 'aal2');
select lives_ok('select public.create_telegram_link_token()', 'aal2 con TOTP genera el enlace');
select lives_ok('select public.unlink_telegram()', 'aal2 con TOTP desvincula');
select tests.as_owner();
select is((select count(*)::int from public.telegram_links where user_id = :'m'), 0, 'el vínculo de m se borró');

-- 7. Desvincular es solo por la RPC: el borrado directo de la tabla queda cerrado.
select tests.as_user(:'v2');
select throws_ok('delete from public.telegram_links', '42501', null, 'authenticated ya no borra la tabla directo');
select tests.as_user(:'x');
select lives_ok('select public.unlink_telegram()', 'sin MFA y sin vínculo, desvincular no falla');
select * from finish();
rollback;
```

Son 25 aserciones: ok, is ×4 en el bloque 1; is ×5 en el bloque 2; is en el 3; results_eq e is en el 4; is ×3 en
el 5; throws_ok ×3, is, lives_ok ×2 e is en el 6; throws_ok y lives_ok en el 7.

**Pasos TDD**

(Ajuste 2-dic: pgTAP y los tipos se prueban solo en el job `integracion`. Orden: la Tarea 4 entera va antes, en la
Fase 1.)

Fase 1 (constructor), después de terminar la Tarea 4:
1. Escribir `062_telegram_vinculo.test.sql` y el ajuste de `060`, **sin** la migración.
2. `bash $S/verificar.sh auditoria-telegram 1 'git diff --check -- supabase/tests/060_funciones.test.sql && grep -c "^select" supabase/tests/062_telegram_vinculo.test.sql'`
   → salida 0 (sin espacios sobrantes; el archivo nuevo existe y tiene sentencias). No es el rojo: el rojo es remoto.
3. Commit **solo de los tests**:
   `git commit --only -- supabase/tests/062_telegram_vinculo.test.sql supabase/tests/060_funciones.test.sql -m "test(telegram): vínculo en dos pasos con código y aal2, en rojo"`.
4. **PUNTO DE CONTROL 1: esperar al orquestador.**

PUNTO DE CONTROL 1 (orquestador):
1. `git log --oneline 82519ca..HEAD`: solo el commit de la Tarea 4 y el de tests de la Tarea 1.
2. Empujar `fix/auditoria-telegram`, abrir el PR borrador hacia `main`, reemplazar `7` en este plan y re-sellar
   (`base.txt` tras re-sellar).
3. Esperar a que aparezcan los checks y registrar
   `bash $S/verificar.sh auditoria-telegram 1 --rojo 'gh pr checks 7 -R buguenocesar92/recordatorios-mvp --watch --interval 300'`.
4. Confirmar con `--log-failed` que `candados` y `unitarias` pasaron y que `integracion` falla en el paso «pgTAP» por
   `062_telegram_vinculo` (hoy `consume` devuelve `t` y `confirm_telegram_link` no existe) y por el ajuste de `060`.
5. Indicar al constructor que siga con la Fase 2.

Fase 2 (constructor):
4. Escribir la migración.
5. Tipos: en `apps/web/src/types/database.ts`, dentro de `Functions` de `public` y en orden alfabético, añadir
   exactamente dos entradas con la forma de sus gemelas del mismo archivo (es la salida de la CLI fijada; la verifica
   `gen-types.sh --check` en CI):
   - `"confirm_telegram_link"` entre `"cancel_account_deletion"` y `"consume_my_data_export"`, con la forma de
     `"consume_my_data_export"` (`{ Args: { "p_code": string }; Returns: string`, misma sangría y cierre).
   - `"unlink_telegram"` después de `"request_data_export"` (que gana la coma), con la forma de `"accept_consent"`
     (`{ Args: Record<PropertyKey, never>; Returns: undefined`); queda última, sin coma.
   Nada más del archivo cambia (`private` no se genera; `telegram_links` no cambia de columnas). Es el único desvío de
   «solo con `scripts/gen-types.sh`» y solo para estas dos entradas.
6. `bash $S/verificar.sh auditoria-telegram 1 'npm run typecheck --workspace @rmvp/web'` → salida 0.
7. `docs/graduacion.md`:
   - `:24`: añadir «; exige aal2 si hay MFA».
   - `:25`: describir que reclama el token para el chat y devuelve un código de un uso, sin vincular.
   - Nuevas filas para `public.confirm_telegram_link` (Laravel: «acción `ConfirmarVinculoTelegram` con el código,
     2FA confirmado, nunca mueve un chat vinculado activo») y `public.unlink_telegram` («acción
     `DesvincularTelegram`, 2FA confirmado»).
   - `:67`: la fila queda `| \`tl_select\`, \`tl_delete\` | \`TelegramLinkPolicy\` (\`tl_delete\` retirada en 20261005001200: desvincular va solo por la RPC \`unlink_telegram\`) |`.
     **Enmienda del arquitecto (2-dic, tras el push 2):** `scripts/graduacion-al-dia.sh` exige por nombre toda política
     que alguna migración cree, y `tl_delete` sigue creada en `20261005000600_cuenta_y_canales.sql:28` (la nueva solo
     la borra). Quitarla de la fila dejó el job «Probidad» en rojo y el run no llegó a Deno: el rojo de la Tarea 2 de
     ese push NO vale. Corrección: commit aparte solo de `docs/graduacion.md`
     (`git commit --only -m "docs(graduacion): tl_delete queda anotada como retirada" -- docs/graduacion.md`), comprobado
     con `bash $S/verificar.sh auditoria-telegram 1 'bash scripts/graduacion-al-dia.sh'` → salida 0, y PUNTO DE
     CONTROL 2b: el orquestador empuja y registra de nuevo el rojo de la Tarea 2 (paso 3 del PUNTO DE CONTROL 2).
8. El commit de abajo (los tests ya están commiteados) y seguir con la Tarea 3 (entera, local) y la Fase 2 de la
   Tarea 2.

El verde de la Tarea 1 lo registra el orquestador en el PUNTO DE CONTROL 3 (ver Tarea 2), con el literal verde de
«Preparación»: el job `integracion` corre la suite pgTAP completa (`000_lockdown`, `060`, `070` y `062`) y
`gen-types.sh --check`. En el PUNTO DE CONTROL 2 el orquestador ya comprueba en el log que esos dos pasos pasaron
(el run sale rojo por Deno, a propósito); si no pasaron, el rojo de T2 no vale y se corrige primero T1.

**Commit** (de implementación, Fase 2)

```
git commit --only -- supabase/migrations/20261005001200_telegram_vinculo_confirmado.sql apps/web/src/types/database.ts docs/graduacion.md -m "fix(telegram): vínculo en dos pasos con código y aal2

Con /start <token> cualquier chat quedaba unido a la cuenta del token y se borraba en
silencio el vínculo previo de ese chat (auditoría M-01). Ahora el bot solo reclama el
token y entrega un código que el dueño del token debe escribir en la app; un chat
vinculado a otra cuenta activa nunca se mueve. Vincular, confirmar y desvincular exigen
aal2 si la cuenta tiene MFA (M-02)."
```

## Tarea 2: Webhook: `/start <token>` responde el código, no «Listo»

**Archivos:** `supabase/functions/telegram-webhook/handler.ts`, `supabase/functions/telegram-webhook/index.ts` y
`supabase/functions/tests/telegram-webhook.test.ts`.

**Comportamiento**

- `Deps.consume(tokenHash, chatIdEnc, chatIdHash): Promise<string | null>`, con el código o `null`.
- En `handler.ts`:
  - se añade `const CODIGO = /^[A-HJKMNP-Z2-9]{8}$/;`;
  - si `consume` devuelve un string que cumple `CODIGO`, responde `TEXTOS.codigo(codigo)`;
  - con cualquier otro valor (`null`, vacío o algo con otro formato, como defensa en profundidad para que la base
    nunca le dicte texto libre al bot) responde `TEXTOS.generico`;
  - `TEXTOS.listo` se elimina.
- Texto exacto:

  ```ts
  codigo: (c: string) => `Tu código para terminar de vincular Telegram es ${c}. Escríbelo en la app Recordatorios, en Canales de aviso, con la misma cuenta desde la que pediste el enlace. No lo compartas con nadie: nunca te lo pediremos. Si no pediste vincular Telegram, ignora este mensaje.`
  ```

  El objeto `TEXTOS` deja de llevar `as const` implícito si hace falta, para admitir la función. `responder` no
  cambia: texto plano, sin `parse_mode`, con `link_preview_options.is_disabled`.
- En `index.ts`, la consulta pasa a `select private.consume_telegram_link_token(${h}, ${enc}, ${chatHash}) as codigo`
  y se devuelve `typeof r[0]?.codigo === 'string' ? r[0].codigo : null`.

**Test de aceptación.** Editar `supabase/functions/tests/telegram-webhook.test.ts` exactamente así:

- `:12`: `consume: async (...a) => { llamadas.push(['consume', ...a]); return 'ABCD2345'; },`
- Reemplazar el test de `:50-62` por:

```ts
Deno.test('/start <token> reclama el token con su hash, el chat cifrado y su HMAC, y responde el código (no vincula)', async () => {
  let args: [string, Uint8Array, string] | null = null;
  const { d } = deps({ consume: async (h, enc, ch) => { args = [h, enc, ch]; return 'ABCD2345'; } });
  const res = await makeHandler(d)(post(update(`/start ${TOKEN}`)));
  const cuerpo = await res.json();
  assertEquals(cuerpo.method, 'sendMessage');
  assert(cuerpo.text.includes('ABCD2345'));
  assert(cuerpo.text.includes('Escríbelo en la app'));
  assert(cuerpo.text.includes('No lo compartas'));
  assert(!cuerpo.text.startsWith('Listo'));
  assertEquals(cuerpo.parse_mode, undefined);
  assertEquals(cuerpo.link_preview_options, { is_disabled: true });
  const [h, enc, ch] = args!;
  assertEquals(h, await sha256Hex(TOKEN));
  assertEquals(new TextDecoder().decode(open(kr, enc)), '42');
  assert(/^[0-9a-f]{64}$/.test(ch));
});

Deno.test('si la base devuelve algo que no es un código válido, el bot no lo repite', async () => {
  for (const raro of ['', 'hola <b>x</b>', 'ABCD234', 'abcd2345', 'ABCD23450', 'ABCD1234']) {
    const { d } = deps({ consume: async () => raro });
    const cuerpo = await (await makeHandler(d)(post(update(`/start ${TOKEN}`)))).json();
    assert(cuerpo.text.startsWith('El enlace no es válido'), raro);
    assert(!cuerpo.text.includes(raro) || raro === '', raro);
  }
});
```

- `:65`: `const { d } = deps({ consume: async () => null });`

Los demás tests del archivo no cambian.

**Pasos TDD**

(Ajuste 2-dic: Deno corre en docker, `scripts/test-functions.sh:7-8`; su rojo y su verde son remotos.)

Fase 2 (constructor), después de la implementación de T1 y de la Tarea 3:
1. Editar `supabase/functions/tests/telegram-webhook.test.ts` como arriba, **sin** tocar `handler.ts` ni `index.ts`.
2. `bash $S/verificar.sh auditoria-telegram 2 'git diff --check -- supabase/functions/tests/telegram-webhook.test.ts'` → salida 0.
3. Commit **solo del test**:
   `git commit --only -- supabase/functions/tests/telegram-webhook.test.ts -m "test(telegram): el bot entrega el código y no repite texto libre, en rojo"`.
4. **PUNTO DE CONTROL 2: esperar al orquestador.**

PUNTO DE CONTROL 2 (orquestador):
1. Empujar (implementación de T1, T3 completa y test de T2 en un solo push) y esperar a que aparezcan los checks.
2. Registrar `bash $S/verificar.sh auditoria-telegram 2 --rojo 'gh pr checks 7 -R buguenocesar92/recordatorios-mvp --watch --interval 300'`.
3. Con `--log-failed`, confirmar que `candados` y `unitarias` pasaron, que en `integracion` pasaron «pgTAP» y «Tipos
   generados al día» (si este falla, `bloqueo.md`: los tipos transcritos no coinciden con la CLI; ver la cabecera) y
   que el paso que falla es «Edge Functions (Deno)», por el chequeo de tipos (`consume` devuelve `string`) o por las
   aserciones nuevas.
4. Indicar al constructor que siga con la Fase 3.

Fase 3 (constructor):
1. `handler.ts` e `index.ts` como arriba.
2. `bash $S/verificar.sh auditoria-telegram 2 'git diff --check -- supabase/functions/telegram-webhook/handler.ts supabase/functions/telegram-webhook/index.ts'` → salida 0.
3. El commit de abajo (sin el test, ya commiteado).
4. Puntos locales de «Verificación final» y **PUNTO DE CONTROL 3: esperar al orquestador.**

PUNTO DE CONTROL 3 (orquestador):
1. Empujar y esperar a que aparezcan los checks.
2. Registrar el verde de las tareas 1 y 2 y el final, con el literal verde de «Preparación» (el mismo run; HEAD = el
   último commit empujado):
   `bash $S/verificar.sh auditoria-telegram 2 'gh pr checks 7 -R buguenocesar92/recordatorios-mvp --watch --interval 300 && test "$(gh pr view 7 -R buguenocesar92/recordatorios-mvp --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 7 -R buguenocesar92/recordatorios-mvp --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
   y el mismo literal con `1` y con `final`.
3. Anotar en el informe que en el log de `integracion` aparecen la última línea de pgTAP
   (`pgTAP: N aserciones, 0 fallidas, 0 archivos con fallas`), «gen-types: tipos al día» y `ok | N passed | 0 failed`
   de Deno.

**Commit** (de implementación, Fase 3)

```
git commit --only -- supabase/functions/telegram-webhook/handler.ts supabase/functions/telegram-webhook/index.ts -m "fix(telegram): el bot entrega el código de vinculación en vez de vincular

El webhook ya no da por vinculado el chat al recibir /start <token>: responde un código
de un uso que solo ve el dueño del chat y que hay que escribir en la app (auditoría M-01).
Solo repite un código con el formato esperado."
```

## Tarea 3: SPA (capa de datos): confirmar con código, desvincular por RPC y errores de aal2

**Archivos:** `apps/web/src/data/account.data.ts`, `apps/web/src/data/account.data.test.ts`,
`apps/web/src/i18n/es-CL.ts` y `docs/v0-pendiente.md` (fila F7-canales, `:31`).

**Comportamiento**

- `enlaceTelegram`: si `error?.message === 'requiere_aal2'`, lanza `t.errores.requiereAal2`. Reusar
  `errorArcop`; se puede renombrar a `errorAal2` si se actualizan todos sus usos. El resto no cambia.
- `confirmarTelegram(c: Cliente, codigo: string): Promise<void>`:
  - normaliza con `codigo.replace(/[\s-]/g, '').toUpperCase()`;
  - si no cumple `/^[A-HJKMNP-Z2-9]{8}$/`, lanza `t.errores.telegramCodigo` **sin llamar al servidor**;
  - si cumple, llama a `c.rpc('confirm_telegram_link', { p_code })`;
  - según la respuesta:

    | Respuesta | Qué hace |
    |---|---|
    | `error` con `requiere_aal2` | lanza `t.errores.requiereAal2` |
    | otro error | lanza `t.errores.generico` |
    | `'ok'` | resuelve |
    | `'codigo_invalido'` | lanza `t.errores.telegramCodigo` |
    | `'sin_solicitud'` | lanza `t.errores.telegramSinSolicitud` |
    | `'chat_vinculado_a_otra_cuenta'` | lanza `t.errores.telegramChatAjeno` |
    | cualquier otra cosa | lanza `t.errores.generico` |

- `desvincularTelegram(c: Cliente): Promise<void>`: llama a `c.rpc('unlink_telegram')`; con `requiere_aal2` lanza
  `t.errores.requiereAal2`, y con otro error, `t.errores.generico`. **Cambio de firma**: se quita el parámetro
  `userId`. Hoy no hay llamadores (comprobado con `grep -rn desvincularTelegram apps/web/src`).
- `es-CL.ts`, en `errores`, se añaden exactamente:
  - `telegramCodigo: 'El código no es correcto. Revisa el mensaje del bot (8 letras y números) e intenta de nuevo.'`
  - `telegramSinSolicitud: 'No hay una vinculación pendiente o ya venció. Genera un enlace nuevo y ábrelo en Telegram.'`
  - `telegramChatAjeno: 'Ese chat de Telegram ya recibe avisos de otra cuenta. Para moverlo, envía /stop al bot desde ese chat y vuelve a intentarlo.'`
- `docs/v0-pendiente.md:31` (F7-canales): al contrato se añaden `onConfirmarCodigo(codigo: string)` y un campo de
  código (8 caracteres, con label y error en texto) que se muestra después de abrir el enlace. La fuente pasa a ser
  `account.data.ts › enlaceTelegram, confirmarTelegram, desvincularTelegram`. También se anota que vincular y
  desvincular piden segundo factor si hay MFA (`t.errores.requiereAal2`).

**Test de aceptación.** En `apps/web/src/data/account.data.test.ts`:

- cambiar el import de `:2` por
  `import { confirmarTelegram, desvincularTelegram, enlaceTelegram, pedirBorrado, pedirExportacion } from './account.data';`
- añadir `import { t } from '../i18n/es-CL';`
- agregar estos casos dentro del `describe('cuenta', …)`:

```ts
  it('confirmar Telegram manda el código normalizado y acepta ok', async () => {
    const f = fakeSupabase({ 'rpc:confirm_telegram_link:call': { data: 'ok', error: null } });
    await confirmarTelegram(f.cliente as unknown as Cliente, ' abcd-2345 ');
    expect(f.llamadas.map((l) => [l.tabla, l.args[0]])).toEqual([['rpc:confirm_telegram_link', { p_code: 'ABCD2345' }]]);
  });
  it('un código con formato inválido no llega al servidor', async () => {
    const f = fakeSupabase();
    for (const malo of ['', '12', 'ABCD234', 'ABCD23456', 'ABCD1234', 'ABCDO234']) {
      await expect(confirmarTelegram(f.cliente as unknown as Cliente, malo)).rejects.toThrow(t.errores.telegramCodigo);
    }
    expect(f.llamadas).toHaveLength(0);
  });
  it.each([
    ['codigo_invalido', t.errores.telegramCodigo],
    ['sin_solicitud', t.errores.telegramSinSolicitud],
    ['chat_vinculado_a_otra_cuenta', t.errores.telegramChatAjeno],
    ['otra_cosa', t.errores.generico],
  ])('respuesta %s → mensaje en texto', async (estado, mensaje) => {
    const f = fakeSupabase({ 'rpc:confirm_telegram_link:call': { data: estado, error: null } });
    await expect(confirmarTelegram(f.cliente as unknown as Cliente, 'ABCD2345')).rejects.toThrow(mensaje);
  });
  it('vincular, confirmar y desvincular sin segundo factor piden verificarlo', async () => {
    const e = { data: null, error: { message: 'requiere_aal2', code: '42501' } };
    const f = fakeSupabase({ 'rpc:create_telegram_link_token:call': e, 'rpc:confirm_telegram_link:call': e,
                             'rpc:unlink_telegram:call': e });
    const c = f.cliente as unknown as Cliente;
    await expect(enlaceTelegram(c, env(true))).rejects.toThrow(/segundo factor/);
    await expect(confirmarTelegram(c, 'ABCD2345')).rejects.toThrow(/segundo factor/);
    await expect(desvincularTelegram(c)).rejects.toThrow(/segundo factor/);
  });
  it('desvincular va por la RPC, nunca por la tabla', async () => {
    const f = fakeSupabase({ 'rpc:unlink_telegram:call': { data: null, error: null } });
    await desvincularTelegram(f.cliente as unknown as Cliente);
    expect(f.llamadas.map((l) => l.tabla)).toEqual(['rpc:unlink_telegram']);
  });
```

**Pasos TDD**

(Ajuste 2-dic: entera local, en la Fase 2, después del commit de implementación de T1 y antes del test de T2. Viaja
en el push 2; no tiene punto de control propio.)
- Rojo: `bash $S/verificar.sh auditoria-telegram 3 --rojo 'npm test --workspace @rmvp/web -- src/data/account.data.test.ts'`
- Verde:
  - `bash $S/verificar.sh auditoria-telegram 3 'npm test --workspace @rmvp/web -- src/data/account.data.test.ts'`
  - `bash $S/verificar.sh auditoria-telegram 3 'npm run typecheck --workspace @rmvp/web && npm run lint --workspace @rmvp/web'`
  - El typecheck depende de las dos entradas de `database.ts` de la Tarea 1 (Fase 2, paso 5).

**Commit**

```
git commit --only -- apps/web/src/data/account.data.ts apps/web/src/data/account.data.test.ts apps/web/src/i18n/es-CL.ts docs/v0-pendiente.md -m "fix(web): confirmar Telegram con el código del bot y desvincular por RPC

La capa de datos de Canales manda el código que el bot le dio al chat (auditoría M-01),
desvincula con unlink_telegram en vez de borrar la tabla y traduce requiere_aal2 a pedir
el segundo factor (M-02). Actualiza el contrato de F7 para la pantalla de v0."
```

## Tarea 4: El alias no lleva enlaces, dominios ni @usuarios al aviso (M-01, contenido)

**Archivos:** `packages/core/src/messages.ts` (`scrubAlias`) y `packages/core/src/messages.test.ts`.

**Comportamiento.** En `scrubAlias`, justo **después** de la línea de caracteres de control y **antes** de RUT,
patente, montos y números, se añaden en este orden:

```ts
    .replace(/(?:https?:\/\/)?(?:[\p{L}\p{N}_-]+\.)+[\p{L}\p{N}_-]+(?:[/?#]\S*)?/giu, '…')
    .replace(/@[\p{L}\p{N}_]+/gu, '…')
```

Primero se quitan las URL y los dominios, y después los @usuarios: así «x@y.cl» no deja «y.cl». Lo demás no cambia,
incluido el `slice(0, 40)` final. Los tests existentes de `messages.test.ts` deben seguir en verde: «12.345.678-5» y
«$45.000» ya no aparecen; «Av. Siempre» se conserva porque después del punto viene un espacio.

**Test de aceptación.** Agregar al final de `packages/core/src/messages.test.ts` (el import de `:2` ya trae
`renderReminder` y `scrubAlias`):

```ts
describe('scrubAlias: sin enlaces, dominios ni @usuarios que dicte el dueño (auditoría M-01)', () => {
  it.each([
    ['paga en tgr-pago.cl', 'tgr-pago.cl'],
    ['ver https://evil.example/x?y=1', 'evil.example'],
    ['www.pagos-chile.com urgente', 'pagos-chile.com'],
    ['escribe a @soporte_pagos', '@soporte_pagos'],
    ['ir a t.me/falso_bot', 't.me'],
    ['correo x@y.cl', 'y.cl'],
    ['PAGA EN SII-CL.NET', 'SII-CL.NET'],
  ])('«%s» no deja «%s» ni en el alias ni en el aviso', (alias, prohibido) => {
    expect(scrubAlias(alias)).not.toContain(prohibido);
    const m = renderReminder({ typeName: 'SOAP', alias, dueDate: '2026-03-31', officialUrl: null,
                               appUrl: 'https://app.example/x', verified: true });
    expect(m.text).not.toContain(prohibido);
  });
  it('conserva un alias normal', () => {
    expect(scrubAlias('auto de la casa')).toBe('auto de la casa');
    expect(scrubAlias('depto. Ñuñoa')).toBe('depto. Ñuñoa');
  });
});
```

**Pasos TDD**

(Ajuste 2-dic: entera local y **primera** de todas, en la Fase 1, antes del test de la Tarea 1. Viaja en el push 1.
El verde pasa de la suite del workspace al archivo tocado; la suite completa la corre `unitarias` en cada push.)
- Rojo: `bash $S/verificar.sh auditoria-telegram 4 --rojo 'npm test --workspace @rmvp/core -- src/messages.test.ts'`
- Verde:
  - `bash $S/verificar.sh auditoria-telegram 4 'npm test --workspace @rmvp/core -- src/messages.test.ts'`
  - `bash $S/verificar.sh auditoria-telegram 4 'npm run typecheck --workspace @rmvp/core'`
- Al terminar, seguir con la Fase 1 de la Tarea 1.

**Commit**

```
git commit --only -- packages/core/src/messages.ts packages/core/src/messages.test.ts -m "fix(core): el alias del aviso ya no lleva enlaces, dominios ni @usuarios

El alias lo escribe el dueño de la obligación y viaja en el texto del bot oficial;
«paga en dominio-falso.cl» sobrevivía al depurado y Telegram autoenlaza dominios
(auditoría M-01). Se reemplazan por «…» igual que RUT, patentes y montos."
```

## Reglas para el constructor

- TDD por tarea: primero el test del plan (rojo), después lo mínimo, y al final verde. Los rojos y verdes **locales**
  (T3, T4) los registras tú con `verificar.sh`; los **remotos** (T1, T2 y el final) los registra solo el orquestador:
  tú commiteas y te detienes en el «PUNTO DE CONTROL». Orden (ajuste 2-dic): **Fase 1** T4 completa → test de T1 →
  PUNTO DE CONTROL 1. **Fase 2** implementación de T1 (con los tipos) → T3 completa → test de T2 → PUNTO DE CONTROL 2.
  **Fase 3** implementación de T2 → verificación final local → PUNTO DE CONTROL 3. Commits locales con
  `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA ni `Co-Authored-By`; T1 y T2 se parten en
  commit de test y commit de implementación (el mensaje del plan va en el de implementación).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Los comandos de verificación se registran **siempre**
  con `bash $S/verificar.sh auditoria-telegram <N|final> [--rojo] '<comando>'`, con el comando literal del plan.
- `npm ci` va por `~/bin/carga-segura <nombre> -- <comando>`, **un trabajo a la vez**. No exportar variables `CARGA_*`
  ni subir cupos. **Prohibido en el host (regla del 2-dic):** `scripts/stack.sh`, `db-reset-local.sh`, `test-db.sh`,
  `gen-types.sh`, `test-functions.sh`, `test-worker.sh`, `test-gateway.sh`, `test-web.sh`, `restore-test.sh`,
  `local-secrets.mjs`, la CLI de Supabase, `npm test` sin workspace ni archivo, y cualquier `docker`.
- No tocar `.env`, `deploy/local/secrets/`, `.githooks` ni `scripts/hooks`. No push, merge, rebase, PR ni cambio de
  rama: **el constructor no empuja ni abre PR** (lo hace el orquestador en los puntos de control).
  No editar este plan ni los tests de aceptación para hacerlos pasar. El único cambio permitido en
  `060_funciones.test.sql` es el que define la Tarea 1.
- `apps/web/src/types/database.ts` solo con `scripts/gen-types.sh`, salvo las dos entradas que transcribe la Tarea 1
  (Fase 2, paso 5), únicas y verificadas por `gen-types.sh --check` en CI.
- Nada de credenciales, chat_id reales ni tokens en código, tests o logs.
- No aplicar migraciones contra producción. Las aplica César con `scripts/migraciones-pendientes.sh` (CLAUDE.md,
  «Reglas de trabajo»).

## Verificación final

Ajuste 2-dic: `db-reset-local`, pgTAP, `gen-types --check`, Deno, `npm test` completo, `typecheck`/`lint` de todos
los workspaces, el gateway, el worker, la imagen web y la restauración salen del host; los corren los jobs
`unitarias` e `integracion` de `ci.yml`, y su evidencia es el verde remoto del orquestador.

Constructor, en la Fase 3 tras el último commit y antes del PUNTO DE CONTROL 3, con
`bash $S/verificar.sh auditoria-telegram final '<comando>'`, cada uno por separado:

```bash
bash $S/verificar.sh auditoria-telegram final 'npm run typecheck --workspace @rmvp/web --workspace @rmvp/core && npm run lint --workspace @rmvp/web'
bash $S/verificar.sh auditoria-telegram final 'bash scripts/guardrails.sh'
bash $S/verificar.sh auditoria-telegram final 'red-team-fuzzer .'
bash $S/verificar.sh auditoria-telegram final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh auditoria-telegram final 'test -z "$(git status --porcelain)"'
```

Orquestador, en el PUNTO DE CONTROL 3, tras los verdes de las tareas 1 y 2 (mismo run):

```bash
bash $S/verificar.sh auditoria-telegram final 'gh pr checks 7 -R buguenocesar92/recordatorios-mvp --watch --interval 300 && test "$(gh pr view 7 -R buguenocesar92/recordatorios-mvp --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 7 -R buguenocesar92/recordatorios-mvp --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Ese verde cubre `candados` (guardrails, gitleaks, fijaciones, política del compose), `unitarias` (`npm ci`,
`typecheck`, `lint`, `npm test` completo con `node --test scripts/*.test.ts`, catálogos, build de la SPA) e
`integracion` (pgTAP completo, `gen-types --check`, gateway, Deno, worker con `mantencion`, `telegram` y `arcop`, imagen
web y restauración). Las pruebas de integración del worker (`scripts/test-worker.sh`) no cambian de comportamiento:
insertan `telegram_links` como administrador (`apps/worker/test/integration/telegram.test.ts:25`, `arcop.test.ts:42`).

## Compatibilidad y despliegue (para César)

- **Contrato que cambia:**
  - `private.consume_telegram_link_token` devuelve `text` (el código) en vez de `boolean`.
  - `authenticated` pierde `delete` sobre `public.telegram_links`.
  - `desvincularTelegram` pierde el parámetro `userId`.
  - Los tokens ya emitidos y sin usar siguen sirviendo con el flujo nuevo.
- **Orden de despliegue:** migración y funciones juntas.
  - Si queda migración nueva con la función vieja, el webhook compara `ok === true` contra un string y contesta «El
    enlace no es válido». Falla cerrado: nunca vincula mal.
  - Si queda SPA vieja con la migración nueva, desvincular por la tabla da `42501`, que se ve como error genérico. Hoy
    no hay pantalla de Canales, así que en la práctica no afecta a nadie.
- La pantalla F7-canales (v0) tiene que incluir el campo del código. Sin él, nadie puede terminar la vinculación con
  Telegram, pero tampoco existe hoy una pantalla que la inicie.

## Aislamiento del constructor (regla obligatoria, 1-dic; ajuste 2-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`) y
  también los scripts del repo que los usan por dentro (lista en «Reglas para el constructor»). Tampoco inspeccionar
  contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`), ni leer el entorno, los
  `.env`, `deploy/local/secrets/`, los secretos o las credenciales de otros repos, contenedores o sesiones.
- **El constructor no empuja ni abre PR** y no corre `gh`: se detiene en «PUNTO DE CONTROL N: esperar al orquestador».
  El push, el PR borrador, el re-sellado con `7` y los `verificar.sh` con `gh pr checks` son del orquestador.
- **Motor fijado de este plan:** en el host solo Vitest puntual, `typecheck`/`lint` por workspace,
  `git diff --check`, `grep`, `guardrails.sh` y los escáneres estáticos, con el comando literal del plan. La base de
  datos y Deno se prueban solo en CI. Si algo local no arranca o necesita algo fuera de lo escrito: **`bloqueo.md`**
  con el error literal, sin buscar rodeos, y se sigue con lo que no lo necesite.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ`, `CARGA_` y los nombres de los scripts prohibidos en el
  diff, en los logs y en `verificacion.txt`. Cualquier aparición rechaza la entrega.

## Fuera de alcance

- M-03 (`JWT_SECRET` HS256 compartido; pendiente G1) y cualquier otro hallazgo del informe.
- Endurecer la CHECK de `public.obligations.alias` en la base para rechazar dominios: cambiaría datos existentes y es
  decisión de César. El arreglo de este plan depura en el render, que es lo que llega al bot y al correo.
- La pantalla F7-canales (punto de control v0); este plan solo deja la capa de datos y el contrato.
- Límite de frecuencia de `/start` por chat en el webhook y CAPTCHA: el código de un uso con 5 intentos y el token
  de 15 minutos bastan para este hallazgo.
- Cambios en el worker (`dispatch.ts`): sigue enviando al vínculo vigente, que ahora solo nace confirmado.

PLAN_LISTO
