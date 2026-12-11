# Login con redes sociales (Google + Facebook) — diseño

- **Fecha:** 2026-10-14
- **Rama:** `feature/login-redes-sociales`
- **Estado:** borrador para aprobación de César. **No hay plan de implementación todavía**: se escribe
  después de que César apruebe este spec y cierre las decisiones de la §15.
- **Origen:** decisión de César del 2026-10-14: el portal abre dos puertas nuevas de ingreso (Google y
  Facebook) para los clientes del portal `/app`; el panel `/admin` no las usa; Instagram queda fuera.

Reglas leídas para este spec (y que el plan tendrá que citar por tarea): `CLAUDE.md`,
`.ai/rules/{index,cabeceras-y-csp,policies,middleware-del-panel,proxies-y-limites-por-ip,configuracion,composer,tests,reglas-y-boost}.md`,
skill `auditoria-seguridad`. Patrones existentes tomados como modelo: `IngresoController` (límite por
cuenta y por origen, mensaje único, `Timebox`, `Auth::login`, `session()->regenerate()`),
`RecuperacionDeClaveController` (firma de URL, sin sesión, `IngresoController` para reusar el
mensaje de error único), `RateLimiter::for(...)` declarados en
`AppServiceProvider::definirLimitadoresDelPortal()` (`proxies-y-limites-por-ip.md`), feature flag
`asistente-ia` (`config/features.php` + comando `php artisan feature …`), Pennant scope global,
`User implements MustVerifyEmail`, `app/Models/User.php::homePath()` para redirigir tras el ingreso,
`PoliticaDelSitio` (`script-src 'self' + nonce`, sin `unsafe-inline`),
`AddCspHeaders::class.':'.PoliticaDelSitio::class` como middleware del grupo `web` por defecto.

---

## 1. Objetivo

Añadir al portal de clientes de Hefesto un **ingreso por OAuth 2.0 con Google y Facebook** que se
ofrece junto al ingreso por contraseña de hoy, **sin tocar el panel `/admin`** y **sin cambiar el
modelo `User` para la cuenta**. El alcance concreto:

1. Botones «Continuar con Google» y «Continuar con Facebook» en `/ingresar` (Blade, en el mismo
   formulario que ya existe), con un `<a>` por proveedor que abre el flujo OAuth.
2. **Authorization Code con PKCE** contra los endpoints oficiales:
   - Google: `https://accounts.google.com/o/oauth2/v2/auth`, scope `openid email profile`,
     `access_type=offline` **NO** se pide (no necesitamos refresh token; ver §4.4 y §10).
   - Facebook: `https://www.facebook.com/v19.0/dialog/oauth`, scope `email public_profile`.
3. `state` validado server-side, almacenado en sesión con la misma expiración que el resto de
   operaciones sensibles (10 minutos), y un `nonce` para Google (protección contra
   `id_token` replay). `redirect_uri` registrada **exacta** en Google Cloud Console y Meta for
   Developers; no se acepta `?next=` libre (§7).
4. **Account linking por correo verificado**: si el correo del proveedor YA está verificado en
   Hefesto y el proveedor lo entrega con `email_verified=true`, se vincula automáticamente y se
   inicia sesión; en cualquier otro caso, se exige confirmación por código OTP al correo del
   proveedor antes de vincular o crear la cuenta (§5.4).
5. **No se asigna rol especial** al usuario que entra por OAuth: hereda el flujo público
   (`RegistroPublicoHabilitado`, sin `access_panel_*`, sin `super_admin`). El panel sigue siendo
   por Filament Shield + `RolesSeeder` y solo el personal municipal entra allí (§6.2).
6. Auditoría de los accesos: `spatie/laravel-activitylog` ya guarda cambios en `User`; este spec
   añade un evento `login_oauth` (sin secretos) que registra proveedor, `provider_id`,
   `email_verified` y éxito/fallo (§10.4).
7. **Desvinculación** desde `/app/cuenta` (ruta Inertia) con confirmación por contraseña o por
   OTP al correo —nunca desde un link mágico—, revocando la fila en `social_accounts` y
   notificando por correo al usuario y, en un mensaje aparte, al proveedor (§7.6).
8. **Revocación desde el proveedor**: si el usuario revoca Hefesto en su Google Account o en
   Facebook, el siguiente intento de inicio de sesión por ese proveedor entrega un error del
   proveedor y el flujo se aborta sin tocar la cuenta local; un job de barrido (sin secretos)
   detecta tokens inválidos al reintento (§10.5).

## 2. No-objetivos

- **No** entra Instagram. Su API requiere verificación de negocio y revisión de Meta que no
  podemos pagar en este ciclo.
- **No** se usa OAuth para entrar al **panel de Filament**. La puerta del panel
  (`/admin/login`, `App\Filament\Pages\Auth\Ingresar`) sigue exigiendo usuario y contraseña
  propios y, en producción, se sigue alcanzando solo por WireGuard (`SoloPorWireGuard`).
- **No** se guarda `access_token` ni `refresh_token` del proveedor: solo lo que necesita volver
  a entrar (`provider_id`, `email_verificado`, `nombre`, `avatar opcional`) y un `id_token`
  verificado en el mismo callback, sin persistir (§4.4).
- **No** se cambia el modelo `User` para meter columnas de proveedor: la relación vive en una
  tabla aparte `social_accounts` (§4). Un usuario puede tener varios proveedores a la vez
  (Google + Facebook) y un proveedor solo puede estar vinculado a un usuario.
- **No** se monta un proceso de re-vinculación automática si el proveedor devuelve error: el
  usuario reintenta el flujo. La notificación de «proveedor desconectado» se manda una sola vez
  por día por usuario y proveedor.
- **No** se permite «Ingresar con…» en páginas que no sean `/ingresar` y `/cuenta` (vínculos en
  cabecera/landing se rechazan para no exponer un vector de open-redirect disfrazado).
- **No** se agrega CAPTCHA visual a las rutas OAuth: el límite por IP y por origen ya las
  protege. Turnstile (donde está) NO se aplica al callback (Google y Facebook no ejecutan JS
  suyo que pueda pasar el reto).
- **No** se migra el ingreso por contraseña: el `IngresoController` actual convive con los
  nuevos callbacks y comparte el mismo límite por cuenta y por origen.
- **No** se publica automáticamente a producción. `php artisan feature login-redes-sociales
  encendida` se corre solo cuando César valide manualmente con un usuario de prueba.

## 3. Arquitectura en una pantalla

```
Visitante (en /ingresar)                 Google / Facebook                Hefesto (este repo)
┌───────────────────────────┐                                            ┌────────────────────────────────────┐
│  <form> correo+contraseña │── POST /ingresar ─────────────────────────▶│ IngresoController (ya existe)      │
│  <a> Continuar con Google │── GET  /auth/google/redirect ─────────────▶│ SocialiteRedirectController@google │
│  <a> Continuar con Facebk │── GET  /auth/facebook/redirect ──────────▶│ @facebook                          │
└───────────────────────────┘                                            │   ├ state, nonce, PKCE, sesión     │
                                       ┌──────── 302 ──────────┐          │   ├ redirect 302 a provider       │
                                       │ accounts.google.com   │          │   └ throttle: oauth-iniciar       │
                                       │ /o/oauth2/v2/auth     │          │                                    │
                                       │ ?client_id=…          │◀─────────│                                    │
                                       │ &redirect_uri=…       │          │                                    │
                                       │ &state=…              │          │                                    │
                                       │ &code_challenge=…     │          │                                    │
                                       │ &scope=openid+email   │          │                                    │
                                       │ &nonce=…              │          │                                    │
                                       └──────── 302 ──────────┘          │                                    │
            ┌──── Google login (consent) ────┐                           │                                    │
            │ usuario aprueba, da email      │                           │                                    │
            └──────── 302 ────────────────────┘                           │                                    │
                                       ┌──────── 302 ──────────┐          │                                    │
                                       │ /auth/google/callback │◀─────────│                                    │
                                       │ ?code=…&state=…       │          │                                    │
                                       └──────── 302 ──────────┘          │                                    │
                                                                       │ SocialiteCallbackController@google │
                                                                       │   ├ validar state, PKCE, nonce     │
                                                                       │   ├ POST a token endpoint, canjear│
                                                                       │   ├ obtener perfil (id, email,    │
                                                                       │ │   verified, name, picture)      │
                                                                       │   ├ throttle: oauth-callback      │
                                                                       │   ├ account-link decision (§5.4)  │
                                                                       │   ├ si create: User +             │
                                                                       │ │   social_account + email_verif. │
                                                                       │   ├ Auth::login + regenerateToken │
                                                                       │   └ redirect 302 a /app           │
                                                                       │                                    │
                                                                       │ Si email no verificado:           │
                                                                       │   ├ genera OTP (6 dígitos,        │
                                                                       │ │   10 min, hash bcrypt en sesión) │
                                                                       │   ├ envía correo al email del     │
                                                                       │ │   proveedor (Resend)            │
                                                                       │   └ redirect /app/ingreso/        │
                                                                       │      confirmar?cuenta=…           │
                                                                       └────────────────────────────────────┘
```

**Por qué server-rendered en `routes/web.php` y NO en `routes/sitio-interactivo.php`**:
el callback necesita escribir en la sesión PHP (estado OAuth, OTP) y emitir cookies de sesión
con flags `HttpOnly`, `SameSite=Lax` y `Secure` (en producción). Las rutas del grupo
`sitio-interactivo` no llevan sesión por diseño (`sitio-publico.md`); las de Inertia reciben
peticiones XHR que no encajan con el handshake de redirección del proveedor. La pantalla
`/ingresar` ya es Blade y la mantiene: la acción de OAuth es un `<a>` GET, no un POST con
CSRF. La CSP del grupo `web` (`PoliticaDelSitio`) sigue valiendo: el `<a>` no ejecuta JS y la
redirección 302 al proveedor no carga recursos nuestros.

**Por qué `state` y `nonce` Y `PKCE`**: `state` evita fixation (cualquier inicio que no
regrese al mismo `state` se aborta), `nonce` (solo Google) evita replay del `id_token` aunque
el código de autorización se filtre, y PKCE evita que un código robado se canjee sin el
verifier.

## 4. Modelo de datos

### 4.1 Decisión: tabla aparte `social_accounts`, no columnas en `users`

Una tabla aparte gana en cinco frentes y no cuesta nada en este alcance:

1. **Multi-proveedor por usuario**: un mismo cliente puede vincular Google y Facebook a la
   vez; con columnas en `users` necesitaríamos JSON o dos columnas nullable.
2. **Aislamiento de la lógica de auth por contraseña**: el ingreso por contraseña y la
   recuperación propia (`RecuperacionDeClaveController`) no se enteran de OAuth. Los tests
   existentes no se tocan.
3. **Auditoría limpia**: cada fila es una cuenta vinculada con su `linked_at`, `last_used_at`,
   `avatar_url` (opcional) y `provider_email` (lo que el proveedor dijo, separado del
   `User.email` que es el dato de contacto real del cliente).
4. **Revocación granular**: desvincular un proveedor es `DELETE` de una fila, no un
   `UPDATE users SET provider = NULL` que pierde trazabilidad.
5. **Migración futura a otros proveedores** (Apple, Microsoft, GitHub OAuth para cuentas
   técnicas) sin migrar `users`.

`User` queda intacto. La relación es **uno-a-muchos** desde `users` (un usuario puede tener N
cuentas de proveedor) con `unique(provider, provider_id)` para que un proveedor no quede
vinculado dos veces (intentar vincularlo otra vez lo detecta el callback y aborta, §5.4).

### 4.2 Migración: `2026_10_14_000001_crear_tabla_social_accounts.php`

Prefijo `social_` para no chocar con la convención del repo. **No hay datos personales
sensibles**: `provider_id` es un id opaco del proveedor, `provider_email` es público en el
proveedor (no es PII nueva), `avatar_url` es opcional y la URL viene del proveedor. El
consentimiento del usuario es el que da origen al dato al iniciar el flujo.

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| user_id | FK restrict → `users.id` | `nullOnDelete` queda descartado: si se borra el usuario se borra la fila (la cuenta sin usuario no sirve) |
| provider | string(20) **unique con provider_id** | enum PHP `ProveedorDeRedSocial` (`google`, `facebook`) |
| provider_id | string(191) | id opaco del proveedor; tamaño 191 por índice utf8mb4 |
| provider_email | string(190) null | el correo que el proveedor devolvió; separado del `User.email` |
| provider_email_verified | bool default false | `email_verified` que devolvió Google o `verified` de Facebook; base de la decisión de auto-link (§5.4) |
| provider_name | string(120) null | nombre a mostrar; el usuario puede sobrescribirlo en `/app/cuenta` |
| avatar_url | string(500) null | URL https de la foto de perfil del proveedor, `null` si el usuario no tiene |
| linked_at | datetime | cuándo se vinculó por primera vez |
| last_used_at | datetime null | se actualiza en cada callback exitoso, base del barrido (§10.5) |
| linked_ip_hash | char(64) null | SHA-256 de la IP con la que se vinculó, con sal por entorno (`config('app.key')`); base de «actividad sospechosa», no log crudo |
| linked_user_agent_hash | char(64) null | SHA-256 del User-Agent con la misma sal; misma lógica |
| timestamps | | |

Índices: `unique(provider, provider_id)`, `index(user_id)`,
`index(last_used_at)` (para el barrido de tokens inválidos).

**No hay columnas de token**: ni `access_token`, ni `refresh_token`, ni `id_token` se
persisten. Se usan en memoria solo durante el callback, se descartan al terminar la petición,
y `id_token` se verifica contra la JWKS del proveedor en ese mismo callback (§5.3).

### 4.3 Tabla de OTP para confirmaciones

`2026_10_14_000002_crear_tabla_social_account_verifications.php`: códigos de un solo uso
que se mandan al correo del proveedor cuando el flujo no puede auto-vincular. **No** es una
copia de `password_reset_tokens`; su semántica es «este correo del proveedor es realmente
tuyo: hazlo tu correo de Hefesto». Se borra la fila al confirmar o a las 24 h (job diario).

| columna | tipo | notas |
|---|---|---|
| id | bigint PK | |
| user_id | FK null → `users.id` | null cuando es OTP pre-vinculación (cuenta todavía no creada) |
| provider | string(20) | enum |
| provider_id | string(191) | |
| provider_email | string(190) | a este correo se manda el código |
| token_hash | char(60) | bcrypt; el código en claro se manda por correo y se compara con `Hash::check` |
| intended_action | string(20) | `link` (vincular a usuario existente) o `register` (crear cuenta) |
| expires_at | datetime | 10 minutos desde la creación |
| consumed_at | datetime null | para que el job distinga OTP ya usado |
| attempts | unsigned smallint default 0 | tope 5 (cada fallo incrementa, al 5 se invalida la fila) |
| ip_hash | char(64) null | IP que pidió el OTP |
| timestamps | | |

Índices: `unique(provider, provider_id, provider_email)`,
`index(expires_at)`, `index(user_id)`.

### 4.4 Decisión de no persistir tokens

`access_token` y `refresh_token` se piden con `access_type=online` en Google (sin
`offline`): el callback solo necesita el `id_token` para identificar al usuario y un
`access_token` efímero para pedir el perfil si el `id_token` no trae la foto. Ambos viven
en variables locales del controlador y se descartan al volver de Socialite. Razones:

- Ley 21.719 (minimización): un token que puede actuar contra el proveedor en nombre del
  usuario es dato personal; guardarlo sin uso previsto amplía la base de licitud.
- Rotación: Google y Facebook rotan tokens; persistir el viejo lleva a fallos silenciosos
  cuando se reintenta.
- Rotación de secreto: si mañana rotamos el `client_secret` del proveedor, no hay que
  invalidar filas locales.

Si en el futuro algún flujo necesita llamar a la API del proveedor en nombre del usuario
(leer Drive, listar Pages), se abre OTRO spec con su propia tabla, su propia base de licitud
y su propio consentimiento explícito.

## 5. Flujo end-to-end

### 5.1 Iniciar OAuth (`GET /auth/{provider}/redirect`)

Ruta nueva en `routes/web.php`, dentro de un grupo `guest` y `sin-cache`, con
`throttle:oauth-iniciar` (limitador nuevo, §10.1):

```php
Route::middleware(['guest', 'sin-cache', 'throttle:oauth-iniciar'])
    ->prefix('auth')
    ->name('cuenta.oauth.')
    ->group(function (): void {
        Route::get('/{provider}/redirect', [SocialiteRedirectController::class, 'redirect'])
            ->name('redirect');
        Route::match(['GET', 'POST'], '/{provider}/callback', [SocialiteCallbackController::class, 'callback'])
            ->name('callback');
    });
```

`{provider}` validado contra lista blanca en el form-request (`proveedor:google|facebook`):
el `?` en URL a un proveedor desconocido da 404, no se redirige a un provider arbitrario.

`SocialiteRedirectController@redirect`:

1. Valida el `proveedor` (lista blanca). Si no, 404.
2. Lee `?next=` de la query, lo valida contra la lista blanca de rutas internas (§7.4) y lo
   guarda en sesión bajo `oauth.next` con TTL de 10 minutos.
3. Genera `state` (32 bytes random, base64url) y `nonce` (solo Google), los guarda en sesión
   con la misma expiración.
4. Genera el par PKCE (`code_verifier` random, `code_challenge` = `S256(code_verifier)`) y
   guarda `code_verifier` en sesión.
5. Construye la URL de redirección con `Socialite::driver($proveedor)->redirect()`. Para
   Google, agrega `prompt=select_account` (permite cambiar de cuenta sin re-consentir).
6. Devuelve `redirect()->away($url)` (302).

### 5.2 Callback (`GET /auth/{provider}/callback`)

`SocialiteCallbackController@callback`:

1. **Validación de `state`**: lee `state` de la query y de la sesión; si no coinciden o la
   sesión no tiene `state`, redirige a `/ingresar` con un mensaje genérico y registra el
   evento `oauth_state_invalido`. Esto protege contra CSRF y contra fixation.
2. **Validación de PKCE**: lee `code` de la query; `Socialite` canjea el código con el
   `code_verifier` guardado en sesión. Si PKCE falla, el proveedor devuelve error y
   redirigimos a `/ingresar` con el mismo mensaje genérico.
3. **Validación del `id_token`** (solo Google): `Socialite` valida firma contra JWKS de
   Google, `iss=accounts.google.com` o `https://accounts.google.com`, `aud=client_id`,
   `exp` futuro, `nonce` igual al guardado en sesión. Facebook no emite `id_token` con el
   flujo Authorization Code estándar: su verificación es que el `access_token` se pueda usar
   contra `graph.facebook.com/me` y que el id que devuelve coincida con el del callback.
4. **Obtiene el perfil** (`SocialiteUser`): `getId()`, `getEmail()`, `getName()`,
   `getAvatar()`, y un getter nuevo `getEmailVerified()` (booleano) que en Google se deduce
   de `email_verified` en el `id_token` y en Facebook de `verified` en el `me` response.
5. Ejecuta el `AccountLinker` (§5.4) y redirige al `next` validado o a `app.mi-sistema`.
6. Limpia la sesión OAuth: `Session::forget(['oauth.state', 'oauth.nonce',
   'oauth.code_verifier', 'oauth.next', 'oauth.provider'])`.

### 5.3 Helper: `AccountLinker`

Servicio nuevo en `app/Services/Cuenta/Social/AccountLinker.php`. Decide entre cuatro
caminos, todos con prueba:

| Estado local del correo | `email_verified` del proveedor | Decisión |
|---|---|---|
| No existe usuario con ese correo | true | **Crear cuenta** nueva: `User` con `email_verified_at = now()`, `social_account` con `provider_email_verified = true`, evento `oauth_registro` |
| No existe usuario | false | **OTP al correo del proveedor**: crear fila en `social_account_verifications` con `intended_action = register`, mandar correo, redirigir a `/ingreso/confirmar?token=…` (token opaco en URL, no el código) |
| Existe usuario, correo verificado en Hefesto (`hasVerifiedEmail()`) | true | **Vincular automáticamente**: insertar `social_account` con `linked_at = now`, evento `oauth_vinculacion`, `Auth::login` directo, regenerar sesión |
| Existe usuario, correo verificado en Hefesto | false | **OTP al correo del proveedor**: insertar fila en `social_account_verifications` con `intended_action = link`, mandar correo, redirigir a `/ingreso/confirmar` |
| Existe usuario, correo NO verificado en Hefesto | true o false | **OTP al correo del proveedor**: mismo flujo, pero el usuario debe además verificar el correo en Hefesto antes de poder entrar a `/app` (la pantalla `/app` exige `verified`, no cambia) |
| Existe `social_account` con ese `provider` y `provider_id` para otro `user_id` | — | **Rechazar**: alguien intentó vincular una cuenta de proveedor que ya está asociada a otro usuario. Se registra el evento `oauth_conflicto`, se manda correo al dueño actual y al intento de intrusión, ambos al `provider_email` original, y se redirige a `/ingresar` con mensaje genérico. |

`Auth::login` se llama solo cuando la decisión es `Vincular automáticamente` o `Crear
cuenta` (con correo verificado). En el camino OTP, el usuario sigue sin sesión hasta
confirmar el código.

### 5.4 Confirmación por OTP (`POST /ingreso/confirmar`)

Ruta nueva en `routes/web.php` con `guest`, `sin-cache`, `throttle:oauth-otp`:

- `code`: 6 dígitos, requerido, regex `/^\d{6}$/`.
- `verification`: token opaco (32 caracteres) de la URL, requerido.

`SocialiteVerificationController@verify`:

1. Busca la fila en `social_account_verifications` por `verification` (token) y, si está
   presente, por `consumed_at` null y `expires_at > now()`. Si no, 404 genérico.
2. Compara el código con `Hash::check($code, $fila->token_hash)`. Si falla, incrementa
   `attempts`; al quinto intento, marca la fila como `consumed_at = now()` y devuelve
   «código inválido» genérico.
3. Si `intended_action = register`: crea el `User` (sin contraseña — el ingreso es solo
   por OAuth; ver §6.1), marca `email_verified_at = now()`, crea la `social_account`.
4. Si `intended_action = link`: actualiza el `User.email` al `provider_email` (si
   difieren) y marca `email_verified_at = now()`; crea la `social_account`. Si el
   `User.email` original difiere, conserva el `provider_email` como `social_accounts.provider_email`
   para auditoría, pero el correo de contacto del usuario es el del proveedor desde ese
   momento.
5. Marca `consumed_at = now()`, hace `Auth::login`, regenera sesión, redirige al `next`
   validado o a `app.mi-sistema`.

### 5.5 Ingreso directo cuando ya hay una `social_account`

Si el callback recibe un `provider + provider_id` que ya existe en `social_accounts`
vinculado al usuario actual (caso «el usuario ya está logueado y vuelve a entrar por el
mismo proveedor»): **se considera un re-ingreso**, no un nuevo vínculo. Se actualiza
`last_used_at` y se redirige a `app.mi-sistema`. El contador de rate-limit no se incrementa
más allá del `throttle:oauth-callback` (es un solo callback, igual que el primer caso).

Si el callback recibe un `provider + provider_id` ya vinculado a un usuario DISTINTO al
actual (caso «A está logueado e intenta vincular la cuenta de Google de B»): se cierra la
sesión de A con un mensaje claro: «esta cuenta de Google ya está asociada a otro correo
en Hefesto», se manda OTP al `provider_email` para que B confirme el cambio, y se cierra
sin tocar datos.

## 6. Cuenta nueva y roles

### 6.1 El usuario creado por OAuth no tiene contraseña

Cuando la decisión es `register`, el `User` se crea **sin `password`** (la columna acepta
`null` ya en el modelo actual porque Filament la trata como opcional en algunas
configuraciones). Razones:

- Si después intenta «olvidé mi contraseña», el correo de recuperación va al
  `provider_email`, que es donde puede recibirlo (la cuenta de proveedor es la prueba de
  control del correo).
- Si el proveedor desconecta la cuenta, el usuario queda sin forma de entrar. Por eso
  el flujo permite **vincular también una contraseña** desde `/app/cuenta` (ruta Inertia)
  con un formulario que exige el OTP de Hefesto o el reingreso por OAuth como segundo
  factor. Esa contraseña se guarda hasheada con `Hash::make` y la columna `password` ya
  admite `null`.
- El campo `remember_token` también queda `null` (no se ofrece «Recordarme» para cuentas
  OAuth: el ingreso siempre exige el proveedor, no se quiere un cookie de sesión larga
  que sobreviva a una revocación del proveedor).

### 6.2 Roles

La política de hoy es: un usuario creado por el flujo público (`RegistroController`)
obtiene el rol `user` (o el rol público por defecto que ya exista, lo confirma el seeder
existente al crear el `User`). La política de OAuth **hereda** esa misma decisión: el
servicio `AccountLinker` (no el seeder) llama a `$usuario->assignRole('user')` en la rama
`register` solo si ese rol existe; si no, el usuario queda sin rol y entra a `/app` con
los permisos que el `verified` middleware ya le da. El panel sigue exigiendo
`access_panel_*` o `super_admin` y OAuth **nunca** lo otorga.

`RolesSeeder` y `Shield` no se tocan.

## 7. Seguridad

### 7.1 Open redirect

`?next=` se valida **antes** de tocar Socialite. La validación es por prefijo de ruta
local (no por host): `Str::startsWith($next, ['/app', '/cuenta', '/consola', '/registro'])` y
no contiene `//` ni `/\\`. Cualquier valor que no pase va a `app.mi-sistema`. La lista se
mantiene en `config/seguridad.php` (clave `oauth.next_permitidos`) para que un cambio se
haga en config con test.

### 7.2 CSRF en el callback

`Socialite` usa `state` para proteger el callback; la sesión PHP ya viaja bajo el
middleware `web` (que incluye `VerifyCsrfToken`) y el callback es `GET`. La combinación
«`state` validado + cookie de sesión con `SameSite=Lax` + `Secure` en producción» cubre CSRF
y fixation. **No se desactiva `VerifyCsrfToken` para el callback**: la sesión protege
nuestra parte, `state` protege la del proveedor.

### 7.3 CSP

El callback es un redirect 302 al proveedor y un redirect 302 a `/app` o `/ingreso/confirmar`.
**No hay `<script>` en línea ni `onclick`** en el flujo. `PoliticaDelSitio` vale para todo
el grupo `web` (`script-src 'self' + nonce`), así que no hay que añadir directivas. La
ventana de OAuth de Google y Facebook no carga scripts nuestros (lo confirmamos con
`securitypolicyviolation` en e2e).

### 7.4 IDOR en desvinculación

`DELETE /app/cuenta/social/{socialAccount}` requiere `auth` y
`$user->id === $socialAccount->user_id`. La policy `SocialAccountPolicy::delete` aplica
esa comprobación. **El admin no puede desvincular por el panel** la cuenta de otro
usuario: la acción del panel es para sí mismo, y `Shield` no expone un permiso
`delete_any_social_account` (verificar con `FilamentShield::getResources()` antes de
asignar permisos al recurso, §8.3).

### 7.5 Filtrado de tokens del proveedor

`access_token` y `refresh_token` no se loguean, no se serializan y no se pasan a `dd()` /
`dump()` en código. La regla se enforces con un test que grep-ea `Log::error`,
`Log::warning`, `Log::info` y `dump` dentro de `app/Services/Cuenta/Social/` y
`app/Http/Controllers/Cuenta/Social/` para asegurar que ningún nombre de variable que
contenga `access` o `token` se imprima.

### 7.6 Revocación del proveedor

- **Desde Google**: el usuario entra a `myaccount.google.com/permissions` y quita Hefesto.
  El próximo callback de Google entrega un error `access_denied` o `invalid_grant` y el
  flujo aborta con un mensaje genérico. La `social_account` local NO se borra: el
  usuario puede reintentar el flujo y, al confirmarlo, se restablece.
- **Desde Facebook**: igual con `facebook.com/settings?tab=applications`.
- **Barrido (job diario, `ShouldQueue`, `tries=1`)**: para cada `social_account` con
  `last_used_at < now()->subDays(90)`, intenta `GET graph.facebook.com/me` (o
  `openidconnect.googleapis.com/v1/userinfo` para Google) con el `access_token` que se
  pidió **en ese mismo barrido** y se descartó tras la verificación. Si falla, marca
  `revoked_at` (columna nueva en la misma migración) y manda una sola vez por día un
  correo al `User.email` con la sugerencia de re-vincular o desvincular.

## 8. Filament y panel

### 8.1 Lo que toca el panel

El panel **no** gana una sección «Redes sociales» en esta fase. La gestión de las
`social_account` de un usuario se hace desde `/app/cuenta` (Inertia), que es donde el
cliente ya edita sus datos. El panel puede ver el historial de accesos OAuth de cualquier
usuario desde el registro de `spatie/laravel-activitylog` (ya configurado en `User` para
`logOnly(['name', 'email'])`); este spec amplía el log a un evento personalizado
`oauth_login`, `oauth_vinculacion`, `oauth_desvinculacion`, `oauth_revocacion` con
`description` sin secretos (proveedor, `provider_id` truncado, éxito/fallo, IP hasheada).

### 8.2 El panel NO gana un recurso `SocialAccountResource` en esta fase

No es una acción del día a día del personal municipal. Cuando se necesite (auditoría de
cuentas vinculadas por usuario), se abre OTRO spec con su propio
`SocialAccountResource`, su `SocialAccountPolicy`, sus permisos Shield y sus candados. La
base de `social_accounts` ya lo soporta; la decisión de no exponerlo ahora es de
alcance, no de arquitectura.

### 8.3 Si se agrega un recurso en el futuro

`Shield` requiere una policy por modelo. La policy cubre `viewAny` y `view` solo para
`super_admin` (auditoría). El nombre del permiso se confirma con
`FilamentShield::getResources()` antes de escribirlo a mano (regla del repo:
`NomenclaturaPermisosShieldTest`, `ConvencionPermisosPanelTest`).

## 9. Rutas

Las cuatro rutas OAuth nuevas van en `routes/web.php` (no en `sitio.php`, no en
`sitio-interactivo.php`, no en `app.php`):

| Ruta | Nombre | Middleware |
|---|---|---|
| `GET /auth/{provider}/redirect` | `cuenta.oauth.redirect` | `guest`, `sin-cache`, `throttle:oauth-iniciar` |
| `GET /auth/{provider}/callback` | `cuenta.oauth.callback` | `guest`, `sin-cache`, `throttle:oauth-callback` |
| `POST /ingreso/confirmar` | `cuenta.oauth.confirmar` | `guest`, `sin-cache`, `throttle:oauth-otp` |
| `DELETE /app/cuenta/social/{socialAccount}` | `app.cuenta.social.desvincular` | `auth`, `throttle:app` |

`POST /ingreso/confirmar` está en `web.php` (no en `app.php`) porque es la pantalla
anterior al login: en este momento el usuario **no** está autenticado. Después del
`Auth::login` el flujo salta a `/app`.

Ruta de Inertia `/app/cuenta` ya existe o se crea como parte de la fase 4 (UX): muestra
las `social_account` del usuario con un botón «Desvincular» por cada una, y un formulario
«Añadir otra» que abre un `GET /auth/{provider}/redirect` con `next=/app/cuenta`.

## 10. Limitadores, jobs, eventos y CSP

### 10.1 Limitadores nuevos en `AppServiceProvider::definirLimitadoresDelPortal()`

```php
RateLimiter::for('oauth-iniciar', fn (Request $request): array => [
    Limit::perMinute(10)->by('oauth-iniciar:ip:'.sha1((string) $request->ip())),
    Limit::perMinute(10)->by('oauth-iniciar:correo:'.sha1(mb_strtolower(trim((string) ($request->input('email') ?? ''))))),
]);

RateLimiter::for('oauth-callback', fn (Request $request): array => [
    Limit::perMinute(20)->by('oauth-callback:ip:'.sha1((string) $request->ip())),
    Limit::perMinute(20)->by('oauth-callback:correo:'.sha1(mb_strtolower(trim((string) ($request->input('email') ?? ''))))),
]);

RateLimiter::for('oauth-otp', fn (Request $request): array => [
    Limit::perMinute(5)->by('oauth-otp:ip:'.sha1((string) $request->ip())),
    Limit::perMinute(5)->by('oauth-otp:verificacion:'.sha1((string) $request->input('verification'))),
]);
```

`proxies-y-limites-por-ip.md`: la IP que llega al limitador es la que `TrustProxies` (en
`AppServiceProvider::boot`) ya saneó. `config('proxies.confiables')` sigue siendo la única
fuente de cabeceras de confianza; ningún `trustProxies(at: '*')`.

### 10.2 Feature flag

`config/features.php` gana una entrada:

```php
'login-redes-sociales' => false,
```

Pennant global, mismo patrón que `asistente-ia`. Las cuatro rutas nuevas pasan por el
middleware `feature:login-redes-sociales` (con un
`FeatureActiva` propio o un closure; ver §10.6). Mientras la feature esté apagada, las
rutas devuelven 404 sin filtrar por `guest`/`auth`. **No se publica automáticamente**:
César corre `php artisan feature login-redes-sociales encendida` después de validar
manualmente con un usuario de prueba.

### 10.3 `.env.example` (campos vacíos)

```dotenv
# Google OAuth 2.0 (Authorization Code + PKCE). La consola Google Cloud y el
# redirect_uri exacto se resuelven con get-absolute-url de Laravel Boost.
# Local: http://localhost:8000/auth/google/callback
# Producción: https://<host>/auth/google/callback (mismo host que el portal).
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=

# Facebook Login (Meta for Developers). Valid OAuth: configurar el «Login with
# JavaScript SDK» desactivado y «Use Strict Mode for Redirect URIs» activado.
# Mismo patrón de redirect_uri que Google.
FACEBOOK_CLIENT_ID=
FACEBOOK_SECRET=
FACEBOOK_REDIRECT_URI=
```

(`FACEBOOK_CLIENT_SECRET` en lugar de `FACEBOOK_CLIENT_SECRET` está en
`/home/cesar/Dev/hefesto-integraciones.md`; se mantienen ambos nombres en el spec y
la migración del plan decide cuál queda — propuesta: `FACEBOOK_CLIENT_SECRET` por
consistencia con Google y porque es el nombre de la variable de entorno de Meta.)

`config/services.php` (publicado por Laravel, no por este repo) gana las entradas
`google` y `facebook` que Socialite lee. Si el repo no publica `config/services.php`, se
publica en F0 con todas las claves (regla `configuracion.md`: «una variable del `.env`
sin su `config/*.php` detrás NO se lee»).

### 10.4 Auditoría y eventos

`spatie/laravel-activitylog` ya está configurado. Se añade un `LogsActivity` separado
para el modelo `SocialAccount` que registra solo `provider`, `provider_id` (truncado a
los primeros 8 caracteres, los demás con `…`), `linked_at`, `last_used_at`,
`revoked_at`. **Nunca** se loguea `access_token` ni `provider_email` (este último se
redacta a `pr***@example.com` en el log, con una función helper en
`app/Support/Cuenta/RedactorDeLog.php`).

Eventos de Laravel (`Illuminate\Foundation\Events\Dispatchable`):

- `Cuenta\Social\InicioDeOAuthIniciado { provider, ipHash }`
- `Cuenta\Social\InicioDeOAuthFallido { provider, motivo }`
- `Cuenta\Social\CuentaCreadaPorOAuth { user, provider }`
- `Cuenta\Social\VinculacionOAuth { user, socialAccount }`
- `Cuenta\Social\DesvinculacionOAuth { user, provider }`
- `Cuenta\Social\RevocacionDetectada { user, provider }`

Cada evento se persiste a `activitylog` con `tap()`. Los listeners son clases en
`app/Listeners/Cuenta/Social/` que mandan los correos transaccionales y registran en
log.

### 10.5 Job de barrido de revocaciones

`RevocarCuentasOAuthInactivas` (ShouldQueue, `tries=1`, cola por defecto,
`WithoutOverlapping(60)` por minuto): cada día a las 04:00 (programado en
`app/Console/Kernel.php` o, en Laravel 11+, en `routes/console.php` con
`Schedule::command(...)`):

1. Carga `social_accounts` con `last_used_at < now()->subDays(90) AND revoked_at IS NULL`,
   en lotes de 100.
2. Para cada una, pide un `access_token` nuevo al proveedor (Socialite), hace `GET me` o
   `GET userinfo` y compara el `id` con `provider_id`. Si difiere o el endpoint falla
   con 401/403, marca `revoked_at = now()` y dispara el evento
   `RevocacionDetectada`.
3. Descarta el `access_token` al terminar la petición de cada fila (no se persiste).
4. **No toca `User`**: la cuenta local sigue existiendo; el usuario puede re-vincular
   entrando por el flujo OAuth de nuevo.

### 10.6 Middleware `FeatureActiva`

El middleware `App\Http\Middleware\FeatureActiva` ya existe y se usa para
`asistente-ia` y `marca` (ver `config/features.php` y el listado en
`middleware-del-panel.md`). Las cuatro rutas nuevas cuelgan del mismo middleware con
parámetro:

```php
Route::middleware([..., 'feature:login-redes-sociales'])->group(...);
```

Cuando la feature está apagada, devuelve 404 (`abort(404)`) sin pasar por la lógica de
Socialite.

## 11. CSP y cabeceras

No se cambia `PoliticaDelSitio`. El callback es un 302 al proveedor y un 302 de vuelta; no
carga scripts. La pantalla `/ingresar` (Blade, ya existente) gana dos `<a>` con `rel="noopener
noreferrer"` (por hábito, aunque las redirecciones OAuth no son target blank) y un
`<svg>` de marca del proveedor dentro del `<a>`. Ningún `<script>`. `CabecerasDeEndurecimiento`
ya pone `X-Frame-Options: SAMEORIGIN` y `X-Content-Type-Options: nosniff` en el grupo `web`
(`cabeceras-y-csp.md`); vale para el callback también.

El personalizador (`inertia-react-design`) no entra en este spec.

## 12. Despliegue y secretos

- **Google Cloud Console** (https://console.cloud.google.com → APIs y servicios →
  Credenciales → ID de cliente de OAuth 2.0):
  - Tipo: **Aplicación web**.
  - URI de redireccionamiento autorizados: **exactamente** el valor de
    `GOOGLE_REDIRECT_URI`, una por entorno. Nada de comodines.
  - URI de JavaScript autorizados: el origen del portal (mismo valor que `app.url`).
  - Pantalla de consentimiento OAuth: nombre de la app, correos de asistencia y de
    desarrollador, **sin logo de Google** (la marca de Hefesto va en la pantalla
    `/ingresar`, no en la pantalla de Google), ámbito `openid email profile`.
  - Estado de publicación: **En pruebas** mientras el número de usuarios verificados
    sea < 100; César decide cuándo pasar a **En producción** (no es tarea del código).
- **Meta for Developers** (https://developers.facebook.com → Mi app → Productos → Inicio
  de sesión en Facebook → Configuración):
  - URI de redireccionamiento de OAuth válidos: **exactamente** el valor de
    `FACEBOOK_REDIRECT_URI`.
  - SDK de JavaScript: **desactivado** (usamos el flujo web estándar, no el SDK del
    navegador).
  - Use Strict Mode for Redirect URIs: **activado**.
  - Permisos (`email`, `public_profile`): pedir solo esos; `user_friends`,
    `user_birthday` y resto se rechazan si la app los pide.
  - Dominios de la app: el host del portal.
  - Estado: **En desarrollo** mientras se valida; pasar a **En directo** no es tarea
    del código.
- **Secretos en `sops`** (mecanismo del ecosistema: ver
  `app/Providers/AppServiceProvider` y el runbook de despliegue). `GOOGLE_CLIENT_SECRET`
  y `FACEBOOK_CLIENT_SECRET` van cifrados en el archivo `sops` del proyecto. **Nunca**
  en `.env` en producción: el `.env` de producción referencia el secreto por
  `sops://…` y la inyección al contenedor la hace `docker-compose.prod.yml` con un
  sidecar de sops.
- **Rotación de secretos**: documentada en `docs/runbook-piloto.md`. Google y Meta
  permiten rotar el `client_secret` sin invalidar la app; César valida el flujo
  después de rotar.
- **Revocación de emergencia**: si se filtra un `client_secret`, César corre el
  comando `php artisan sociales:revocar-credencial {proveedor}` (F0) que limpia la
  caché de Socialite, invalida el secreto en la consola del proveedor y manda un
  correo a todos los usuarios con `social_account` de ese proveedor diciendo «se
  cerró la puerta, vuelve a vincular».

## 13. Dependencias nuevas

### 13.1 `laravel/socialite` ^5.16

- **Por qué**: es el adapter oficial de Laravel para OAuth 2.0 con Google y Facebook.
  Socialite 5.x es compatible con Laravel 11+; Laravel 13 está cubierto por la rama
  5.x. La versión mayor `^5.16` porque las <5.x usaban `state` en algunas versiones
  con bugs conocidos (CVE-2023-30170 y CVE-2024-28860, ya parcheadas en 5.16+).
- **Alternativas consideradas**:
  - `league/oauth2-client` directamente: más control, pero pierde el binding natural
    con `Auth::login` y la API de `SocialiteUser`. Se descarta.
  - Implementar a mano: innecesario y expuesto a bugs de seguridad en la validación
    de `state` y PKCE.
- **Aprobación**: la da César al revisar este spec. Sin su OK, no se toca
  `composer.json`.
- **Lock file**: `composer require laravel/socialite` deja `composer.lock` actualizado.
  El plan verifica que `composer install` en limpio reproduce el lock.
- **Costo de licencia**: MIT. Sin código de marca registrada. La Skill
  `auditoria-seguridad` la audita en F1 antes de mergear.

## 14. Ley 21.719 y datos personales

- **Base de licitud**: consentimiento del usuario (art. 9 letra a). El inicio del flujo
  es un click del usuario; la pantalla `/ingresar` y `/ingreso/confirmar` lo dicen en
  texto: «Al continuar con Google/Facebook nos das permiso para leer tu nombre, tu
  correo y tu foto de perfil, y guardar el id de tu cuenta para identificarte la
  próxima vez. No guardamos tu contraseña ni acceso a tu correo».
- **Minimización**: lo que se guarda es `provider_id` (id opaco), `provider_email` (el
  mismo que el usuario usa en el proveedor), `provider_email_verified` (booleano), nombre
  y foto opcionales. **No** se guarda `access_token` ni `refresh_token`. **No** se
  guardan contactos, ni eventos del calendario, ni archivos del Drive.
- **Trazabilidad**: `activitylog` registra cada acción con IP hasheada (no IP cruda) y
  User-Agent hasheado, ambos con sal por entorno (`config('app.key')`). Sin sal fija en
  código: el test `IpHashNoEsCrudoTest` y `UserAgentHashNoEsCrudoTest` fallan si
  alguien escribe `sha1($ip)` o `md5($request->userAgent())` sin sal.
- **Revocación**: el usuario puede desvincular desde `/app/cuenta` (acción confirmada
  por contraseña o por OTP al correo) o desde el proveedor. La fila se borra o se
  marca `revoked_at`; el evento queda en el log.
- **Transferencia internacional**: Google LLC (EE.UU.) y Meta Platforms, Inc. (EE.UU.)
  reciben el correo y el id de las personas que usan este botón. El aviso legal
  (`lang/es/legal.php` y `lang/en/legal.php`) se actualiza en F7 con la lista completa
  de destinatarios. César revisa con el abogado antes del go-live.

## 15. Decisiones abiertas para César

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| D1 | Alcance del MVP | (a) solo Google; (b) solo Facebook; (c) Google + Facebook como pide el spec | **(c)**: el esfuerzo marginal de añadir el segundo proveedor es bajo una vez que el primero está, y son los dos que más se usan en Chile. Si hay que recortar, dejar Google es lo más barato |
| D2 | Auto-link vs OTP cuando el correo del proveedor ya está en Hefesto | (a) auto-link si `User.email_verified_at` Y `provider.email_verified`; (b) siempre OTP; (c) auto-link con notificación por correo y plazo de gracia de 24 h para revertir | **(a)**: equilibra seguridad y fricción. La opción (b) duplica la fricción para quien YA se autenticó por contraseña antes. La (c) requiere una UI de «revierte esto» que no existe |
| D3 | Atributos del perfil que llegan del proveedor | (a) nombre + foto + email; (b) solo email; (c) todo lo que el proveedor dé | **(a)**, sin sobreescribir el `User.name` si el usuario ya lo tenía: la `social_account` lleva su propio `provider_name` para mostrarlo en `/app/cuenta` como «iniciaste con Google como Nombre del Proveedor», pero el nombre del `User` es el que el usuario puso (o eligió después) |
| D4 | Política cuando el proveedor cambia el correo | (a) revinculación automática con OTP; (b) desvinculación silenciosa; (c) nada hasta que el usuario entre por la app y reescriba su correo | **(a)**: si Google devuelve un email distinto al que teníamos, la `social_account` se actualiza y se manda OTP al nuevo email para confirmar. La política actual de `User.email` ya exige verificación, así que no se salta ningún control |
| D5 | Manejo del `id_token` en sesión | (a) no se persiste; (b) se persiste en sesión cifrada con `Crypt` por 10 minutos; (c) se persiste en Redis con la misma TTL | **(a)**: la sesión PHP ya está cifrada en disco (Octane la serializa), y el `id_token` no se necesita después del callback. La (b) y (c) amplían la superficie de PII sin valor de uso |
| D6 | Variables de entorno: `FACEBOOK_CLIENT_SECRET` o `FACEBOOK_SECRET` | (a) `FACEBOOK_CLIENT_SECRET` (consistencia con Google); (b) `FACEBOOK_SECRET` (lo que dice `hefesto-integraciones.md`) | **(a)**: la consistencia gana. Migrar `hefesto-integraciones.md` para que diga lo mismo |
| D7 | Política de desvinculación cuando es la única forma de entrar | (a) prohibido: la pantalla de desvinculación exige haber vinculado una contraseña antes; (b) permitido pero con OTP obligatorio al correo | **(b)**: la OTP al correo del usuario es la prueba de control del correo. Con (a) el usuario queda atrapado si pierde acceso al proveedor y al correo a la vez. La pantalla de desvinculación siempre dice «si te quedas sin formas de entrar, contáctanos» y enlaza a `/contacto` (que ya existe) |
| D8 | Auditoría: ¿se permite a `super_admin` desvincular por el panel? | (a) no, todo va por `/app/cuenta`; (b) sí, con un permiso Shield nuevo | **(a)**: desvincular la cuenta de otro es una acción destructiva que no necesita el día a día. Si César lo necesita para soporte, se abre otro spec con un `SocialAccountResource` y los permisos |
| D9 | Feature flag de las descargas: ¿apagada o encendida en este spec? | (a) apagada al mergear, César la enciende; (b) encendida al mergear | **(a)**: la regla del repo es que el interruptor lo aprieta un humano |
| D10 | Tope de `oauth-iniciar` | (a) 10/min IP y 10/min correo; (b) más generoso (30/min); (c) más estricto (5/min) | **(a)**: diez inicios por minuto es muy por encima del uso humano. Cinco es poco para quien se equivoca de botón |

## 16. Plan de pruebas Pest

Corre con `tools/dev/test-aislado.sh login-redes` (hay otras sesiones en este
checkout). Cobertura por componente:

**Modelo `SocialAccount`** (`tests/Feature/Cuenta/Social/SocialAccountTest.php`)

- Crear fila: `provider + provider_id` único; segundo intento con la misma dupla da
  `UniqueConstraintViolationException`.
- Borrar la fila NO borra al `User` (cascade, no `nullOnDelete`).
- `revoked_at` y `last_used_at` se actualizan en los eventos correctos.
- No hay columna llamada `access_token` ni `refresh_token` (test de esquema
  `ColumnasDeTokenNoExistenTest`).

**Modelo `SocialAccountVerification`**

- OTP se hashea con `Hash::make`; el código en claro nunca se guarda.
- `attempts` se incrementa en cada fallo; al 5 se marca `consumed_at = now()`.
- `expires_at` se respeta: 10 min después, `verify` da 404.
- Job diario borra filas con `consumed_at` anterior a 24 h o `expires_at` anterior a 24 h.

**`AccountLinker`**

- Las cinco ramas de la tabla de la §5.3, cada una un test con `User` real
  (factoría) y `SocialiteUser` mock.
- El test del caso «proveedor vinculado a otro usuario» verifica que se manda
  correo a ambos, que no se hace `Auth::login`, y que se registra el evento
  `oauth_conflicto`.
- El test del caso «correo existe en Hefesto pero no verificado» exige OTP y NO
  hace `Auth::login` directo.

**Controladores de ruta**

- `GET /auth/google/redirect` con `feature:login-redes-sociales` apagada: 404
  sin filtrar `guest` (la respuesta no dice «no autenticado», dice
  «no encontrado»).
- `GET /auth/google/redirect` con sesión ya autenticada: redirige al
  `next` validado (el `guest` middleware lo manda a `/app`).
- `GET /auth/google/redirect` con `?next=https://evil.example/`: cae en
  `app.mi-sistema`, no en el host externo (open redirect cubierto).
- `GET /auth/google/callback` con `state` que no coincide con la sesión:
  redirect a `/ingresar` con mensaje genérico; el evento
  `oauth_state_invalido` se registra con IP hasheada.
- `GET /auth/google/callback` con `code` que falla en el canje: redirect a
  `/ingresar`, sin filtrar el motivo exacto al cliente.
- `GET /auth/google/callback` con `id_token` firmado por un atacante (JWKS
  mock devuelve la clave del atacante): redirect a `/ingresar`.
- `GET /auth/google/callback` con `email_verified=false`: NO hace `Auth::login`,
  crea la verificación con `intended_action = register|link`, manda correo
  vía `Notification::fake()`.
- `GET /auth/facebook/callback` con `verified=false` en la respuesta de `me`:
  mismo camino.
- `POST /ingreso/confirmar` con código correcto: hace `Auth::login` y
  regenera la sesión.
- `POST /ingreso/confirmar` con código incorrecto: incrementa `attempts`;
  al 5, marca `consumed_at`.
- `POST /ingreso/confirmar` con `verification` que no existe: 404 genérico.

**Rate limit**

- `oauth-iniciar` a 11/minuto desde la misma IP: 429.
- `oauth-callback` a 21/minuto desde la misma IP: 429.
- `oauth-otp` a 6 intentos: 429.
- El IP del limitador se calcula con `app('request')->ip()` (la misma
  `TrustProxies` ya saneó). Un test verifica que `config('proxies.confiables')`
  no contiene `*` (regla `proxies-y-limites-por-ip.md`).

**Auditoría**

- `LogsActivity` sobre `SocialAccount`: solo los campos de la §10.4, nunca
  `access_token` ni `provider_email` (un test de `Activity::all()` confirma
  que la descripción no contiene `@` ni `ya29.`).

**CSP y cabeceras**

- La respuesta del callback NO lleva `Set-Cookie` para `access_token` (la
  cookie que se setea es la de sesión PHP, no del proveedor).
- La respuesta del callback lleva `X-Frame-Options: SAMEORIGIN`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`
  (vía `CabecerasDeEndurecimiento`).
- Un test e2e Playwright abre `/ingresar`, hace click en «Continuar con
  Google» (mockeando Socialite), completa el flujo, y verifica que no
  apareció ninguna `securitypolicyviolation` en consola.

**Frontera con otros grupos**

- Las cuatro rutas nuevas están en el grupo `web` (regla `UnaSolaPuertaDeAccesoTest`):
  no duplican pantallas de login propias, no rompen la regla del repo.
- `FronteraDeLaConsolaTest`: las rutas nuevas no están en `consola.php` y no
  se renderizan con Inertia.

**Seguridad transversal**

- Test de grep `app/Services/Cuenta/Social/` y `app/Http/Controllers/Cuenta/Social/`:
  ningún `dd()`, `dump()`, `Log::*($var)` con nombre de variable que
  contenga `access` o `token`.
- Test de esquema: `social_accounts` no tiene columna `ip`, `user_agent` ni
  `email` en claro (solo hashes y `provider_email`).
- Test de redirección: las 8 rutas de la lista blanca de `next_permitidos`
  funcionan; las 12 combinaciones de URLs maliciosas (externas, con `\\`,
  con `//`, con `\n`, etc.) caen en `app.mi-sistema`.

## 17. Fases de entrega (chicas, todo detrás de `login-redes-sociales` apagada)

| Fase | Entrega | Se puede mergear sola porque |
|---|---|---|
| F0 | Aprobación de César de este spec y de la §15; `composer require laravel/socialite`; `config/features.php` con `login-redes-sociales => false`; `config/services.php` con `google` y `facebook`; `config/seguridad.php` con `oauth.next_permitidos`; variables de entorno vacías en `.env.example`; entrypoint `app/Providers/AppServiceProvider::definirLimitadoresDelPortal()` con los tres limitadores nuevos; comando `php artisan sociales:revocar-credencial`; entry en `routes/console.php` con `Schedule::command('sociales:barrer-revocaciones')` | no hay rutas nuevas ni migraciones |
| F1 | Migraciones (`social_accounts`, `social_account_verifications`, columna `revoked_at` en la primera); modelos con barreras y factories; `AccountLinker`; servicios `GeneradorDeCodigoOtp`, `EnviadorDeCodigoOtp`; tests de modelo y de `AccountLinker` | no hay rutas nuevas; el panel no se toca |
| F2 | Las cuatro rutas nuevas en `routes/web.php`; `SocialiteRedirectController` y `SocialiteCallbackController`; `SocialiteVerificationController`; los tres `feature:login-redes-sociales` colgando del middleware `FeatureActiva`; tests de rutas con `Socialite::fake()`; tests de rate-limit; tests de open redirect | la feature sigue apagada; las rutas devuelven 404 en producción |
| F3 | `RedactorDeLog`; eventos `Cuenta\Social\*`; integración con `activitylog`; columna `ip_hash` y `user_agent_hash` rellenadas en callback; tests de auditoría | la feature sigue apagada |
| F4 | Pantalla `/app/cuenta` (Inertia): lista de `social_account` del usuario, botón «Desvincular» con confirmación, formulario «Añadir otro» que llama a `/auth/{provider}/redirect?next=/app/cuenta`; `SocialAccountPolicy::delete`; tests Inertia con `php artisan make:test --pest AppCuentaSocialTest` | idem |
| F5 | `RevocarCuentasOAuthInactivas` (ShouldQueue, schedule diario); comando `sociales:barrer-revocaciones`; test de barrido con token mock | la feature sigue apagada |
| F6 | Documentación de despliegue (`docs/runbook-piloto.md`): cómo registrar la app en Google Cloud y en Meta for Developers, cómo rotar secretos, cómo correr `php artisan sociales:revocar-credencial` en emergencia; `lang/es/legal.php` y `lang/en/legal.php` con la lista de destinatarios internacionales (pendiente de aprobación legal) | no cambia código de runtime |
| F7 | **Go-live controlado**: César valida con un usuario de prueba, documenta el checklist, y corre `php artisan feature login-redes-sociales encendida` desde producción. Cualquier fallo → `php artisan feature login-redes-sociales apagada` (revierte sin redeploy) | operación, no código |

Cada fase cierra con `make test` (o el script aislado), Pint, PHPStan nivel 8 y, cuando
toque UI, capturas de pantalla en claro y oscuro, con y sin JavaScript.

## 18. Autochequeo del spec (2026-10-14)

- **Placeholders:** sin «TBD». Las dos llamadas a verificar APIs concretas están
  marcadas con la herramienta para hacerlo: nombre del permiso Shield (en F1,
  con `FilamentShield::getResources()`) y mecanismo exacto de
  `Notification::route('mail', …)` con Resend (en F1, con `search-docs`).
- **Contradicciones revisadas**: (1) «Single door of access» del repo vs
  cuatro rutas nuevas: la regla del repo es **una sola pantalla de login**
  (`/ingresar`), no una sola ruta. Las cuatro rutas son parte de esa misma
  pantalla y la regla `UnaSolaPuertaDeAccesoTest` no las rompe. (2) «Sin
  sesión en `sitio`» vs callback OAuth: el callback no va en `sitio`, va en
  `web`, y la pantalla `/ingresar` ya está en `web`. (3) `IngresoController`
  exige `password`: la rama `register` de `AccountLinker` crea el `User` con
  `password = null` y la documentación lo dice. (4) `Role` por defecto: el
  spec consulta el seeder; si no existe el rol `user`, el usuario queda sin
  rol, igual que cualquier `User` creado por Filament sin asignar. (5)
  `Socialite` y CSP: la pantalla `/ingresar` no ejecuta JS, el callback es
  302, `PoliticaDelSitio` no cambia. (6) MFA: el `TwoFactorAuthentication`
  middleware del panel no afecta al flujo público; el `IngresoController`
  no lo aplica. (7) Cuenta nueva sin contraseña: la pantalla
  «Restablecer contraseña» usa el `password_reset_tokens` y la
  `RestablecerContrasenaNotification` ya configurada en `User`; el correo
  llega al `User.email`, que es el mismo que `provider_email` en este flujo.
- **Alcance**: un solo sub-proyecto (login con Google + Facebook); el
  panel y la app de Inertia para OAuth del panel quedan fuera de la §2.
- **Ambigüedades resueltas en el texto**: (D2) auto-link vs OTP; (D3) qué
  atributos del perfil; (D6) nombre de la variable de Facebook; (D7) política
  cuando es la única forma de entrar.

## 19. Reglas consultadas

Leídas en este orden y aplicadas:

- `CLAUDE.md` (proyecto): uso de herramientas, sesión paralela (`sesion
  estado .`), permisos del panel (regla de Shield), convenciones de
  Laravel/PHP/Pest/Pint/Octane, «no sin preguntar» sobre dependencias.
- `.ai/rules/cabeceras-y-csp.md`: `PoliticaDelSitio` ya cubre
  `script-src 'self' + nonce` para el grupo `web`. Las rutas nuevas
  cuelgan de ese grupo y no requieren cabecera nueva.
- `.ai/rules/policies.md`: la barrera de «no desvincular la cuenta de otro»
  va en `SocialAccountPolicy::delete` Y en una columna que no permita
  el cambio (evento `deleting` en el modelo si `revoked_at` está set, por
  ejemplo).
- `.ai/rules/middleware-del-panel.md`: el panel no se toca; el flujo
  público va por `Auth::guard('web')` y `IngresoController` ya
  documenta el patrón.
- `.ai/rules/proxies-y-limites-por-ip.md`: `TrustProxies` se fija en
  `AppServiceProvider::boot`, NO en `bootstrap/app.php`. Los
  limitadores nuevos usan `$request->ip()` que ya pasa por ese filtro.
- `.ai/rules/configuracion.md`: cada variable nueva del `.env` tiene su
  entrada en `config/services.php` (Google y Facebook) y en
  `config/seguridad.php` (`oauth.next_permitidos`). Si
  `config/services.php` no está publicado, se publica en F0.
- `.ai/rules/composer.md`: `^0.x` no cruza minor; `laravel/socialite` es
  5.x estable, no aplica.
- `.ai/rules/tests.md`: `Livewire::test()` desactiva middleware, pero el
  flujo OAuth es de rutas Blade, no de componentes Livewire: los
  tests son `get()` y `post()` con `withSession()` para plantar `state`.
- `.ai/rules/reglas-y-boost.md`: el bloque del proyecto va antes que el
  bloque de Boost en `CLAUDE.md` y `.ai/rules/index.md` se regenera
  con `boost:install --guidelines --skills` cuando se cambie.
