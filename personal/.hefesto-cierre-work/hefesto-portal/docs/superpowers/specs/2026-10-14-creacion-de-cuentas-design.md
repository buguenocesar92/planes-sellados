# Creación de cuentas (signup público cliente): diseño

- **Fecha:** 2026-10-14
- **Rama:** `feature/cuenta-cliente`
- **Estado:** borrador para aprobación de César. **No hay plan de implementación todavía**: se escribe
  después de que César apruebe este spec y cierre las decisiones de la §15.
- **Origen:** el portal ya tiene una puerta pública de cliente (`/registro`, `/ingresar`, recuperación,
  verificación de correo) que sostiene al producto desde el primer deploy, pero (1) la MFA **del cliente** —
  optativa, recomendada por pares— nunca se cerró: el portal expone la pantalla `VerificarMfa` del panel
  para el ingreso de administradores, no para clientes; `bacon/bacon-qr-code` está en `composer.json` desde
  el principio del repo y sin un solo `use`. (3) La batería no cubre el flujo de cliente extremo a extremo
  (`UnaSolaPuertaDeAccesoTest` vigila la retirada de `/login`, no el alta). (4) El MFa opt-in vive hoy en el
  panel; lo que se diseña acá es la pieza que falta para que el cliente pueda decidir su segundo factor
  desde `/app` o desde una pantalla equivalente.

Reglas leídas para este spec (y que el plan tendrá que citar por tarea): `CLAUDE.md`,
`.ai/rules/{index,cabeceras-y-csp,middleware-del-panel,policies,proxies-y-limites-por-ip,sitio-publico,tests,configuracion,octane}.md`,
skills `blade-livewire-design` y `auditoria-seguridad`.
Patrones existentes tomados como modelo: `RegistroController` (alta con Turnstile, anti-enumeración,
`Timebox`), `IngresoController` (candado por cuenta y por origen, hash ficticio, mensaje genérico),
`VerificacionDeCorreoController` (enlace firmado 60 min, `hash_equals`), `RecuperacionDeClaveController`
(broker de Laravel + corte de sesiones, sin sesión al terminar), `RegistroPublicoHabilitado` (candado L19
como middleware, no como variable), `Antibots` + `TurnstileRule` + `PoliticaConTurnstile` (mismo patrón
que el formulario de contacto), `Consent::registrar()` (vínculo legal Ley 21.719), `Consent` append-only
con triggers, `RegistrationDraft` (caducidad 24 h), `LoginDraft`/`alta el Asistente de alta` (mismo flujo
por pasos), `VerificarMfa` (TOTP-ish por código de seis dígitos al correo), `AcotarVidaDeSesion`
(12 h, persistente en Livewire), `spatie/laravel-activitylog` (en `User` ya se anotan `name`/`email`).

---

## 1. Objetivo

Cerrar la pieza que falta del alta de cuentas de cliente del portal y dejarla endurecida al nivel del resto:

1. Hoy hay una sola puerta (`/admin/login`, Filament Shield) con MFA obligatoria al correo. Los clientes
   del portal entran por `/ingresar` sin segundo factor: este spec **agrega MFA optativa para clientes**
   (TOTP con `bacon/bacon-qr-code` + códigos de rescate), detrás del mismo `mfa.enabled` global — apagado
   en local y en CI, encendido en producción.
2. Cubre el flujo **MFA enroll → challenge al siguiente ingreso → disable** desde una pantalla propia
   (Blade, no Inertia: el cliente ya está en `/app` si quiere SPA, pero el alta la decide el propio
   `RegistroController`, no `/app`). Decide además si el challenge aplica solo al ingreso o también a
   acciones sensibles (cambio de contraseña, MFA enable/disable, baja).
3. Cubre **la baja de la cuenta** del cliente, hoy sin cerrar (derecho de supresión de la Ley 21.719,
   columna vertebral del flujo).
4. Cubre los **tests Pest** del alta, ingreso, verificación y recuperación que faltan: el código existe,
   los tests no.

## 2. No-objetivos

- **No** se instala `laravel/fortify`. Los controladores propios (`RegistroController`,
  `IngresoController`, `VerificacionDeCorreoController`, `RecuperacionDeClaveController`) ya cumplen lo
  que el spec pide, están probados por el ecosistema y agregarlo duplica el problema (dos puertas dan el
  doble de superficie que mantener igual de dura). Si en algún momento Fortify pasa a ser estándar del
  scaffold, **se migra todo a Fortify**, no se mezcla.
- **No** se reescribe el panel de Filament. La MFA del panel es Filament Shield y se queda donde está.
  Lo que se diseña es la MFA del cliente.
- **No** se cambia la cookie de sesión ni el `Gate::before` de Shield. La MFA optativa del cliente es un
  reto adicional *después* de la sesión: igual que el ingreso actual.
- **No** se mete OAuth/SSO (Google, GitHub, etc.). Es otro sub-proyecto (`2026-10-14-login-redes-sociales`).
- **No** se rediseña la pantalla de ingreso para que el cliente «elija método». Hoy hay un solo método
  (correo + contraseña). Se agrega el MFA optativa después.
- **No** se hace portabilidad de MFA desde SMS. El canal es TOTP (RFC 6238) más códigos de rescate.
- **No** se aplica una migración automáticamente: `docs/migraciones/<fecha>.sql` se entrega aparte y César
  la aplica (`MigracionesNoSeAplicanSolasEnProduccionTest`).
- **No** se crean formularios de onboarding de clientes aquí. Eso es `RegistrationDraft` y el
  `Asistente` (que viven en `routes/app.php`); este spec solo cierra lo que les falta para existir.

## 3. Descomposición: este spec

| # | Pieza | Estado | Depende de |
|---|---|---|---|
| **A** | **MFA TOTP del cliente** (enroll, challenge, disable, códigos de rescate) | **en diseño** (este documento) | — |
| B | **Baja de la cuenta del cliente** (derecho de supresión, Ley 21.719) | en diseño | A (la baja exige re-ingreso con MFA si está habilitada) |
| C | **Tests Pest** del alta, ingreso, verificación y recuperación del cliente | en diseño | los existentes |
| D | Endurecimiento de las cabeceras en `/cuenta/revisa-tu-correo` (CSP del sitio vs CSP del panel) | pendiente | A |
| E | Flujo de "olvidé mi correo" para clientes (sin el correo nadie puede pedir el enlace) | fuera de alcance | requiere decisión legal |

C cierra lo que el código ya tiene pero la suite no prueba; A y B son lo que falta construir.

---

## 4. Qué hay hoy (estado verificado, 2026-10-14)

Lectura directa de los archivos: lo que ya está y lo que se preserva tal cual.

### 4.1 Rutas (`routes/web.php`)

| Ruta | Nombre | Middleware | Estado |
|---|---|---|---|
| `GET /registro` | `cuenta.registro` | `guest`, `sin-cache`, `RegistroPublicoHabilitado`, CSP Turnstile | existe |
| `POST /registro` | `cuenta.registrar` | id. + `throttle:registro` | existe |
| `GET /registro/revisa-tu-correo` | `cuenta.revisa-correo` | `guest`, sin-cache | existe |
| `GET /ingresar` | `ingresar` | `guest`, sin-cache | existe |
| `POST /ingresar` | `ingresar.intentar` | `guest`, sin-cache | existe |
| `POST /cuenta/salir` | `cuenta.salir` | `auth` | existe |
| `GET /correo/verificar` | `verification.notice` | `auth`, sin-cache | existe |
| `GET /correo/verificar/{id}/{hash}` | `verification.verify` | `signed`, `throttle:6,1` | existe |
| `POST /correo/verificar/reenviar` | `verification.send` | `auth`, `throttle:6,1` | existe |
| `POST /olvide-contrasena` | (Filament, dentro del panel) | (panel) | existe |
| `GET /verificar-mfa` | `mfa.verify` | `auth`, `sesion.acotada`, sin-cache, CSP del panel | **solo panel**, falta cliente |
| `POST /logout` | `salir` | sin auth (cierra sin CSRF) | existe |

### 4.2 Candados ya en producción

- **L19 (candado legal):** `RegistroPublicoHabilitado` retorna 503 con la vista `cuenta.proximamente`
  mientras alguna versión vigente de `legal_documents` no tenga aprobación del abogado. Falla cerrado.
  Cubre también el envío directo sin Turnstile operativo.
- **Anti-enumeración (A8):** `RegistroController::store` hace la misma redirección a
  `cuenta.revisa-correo` exista o no el correo, y dispara `Hash::make` en los dos caminos. Cuando el
  correo ya tiene cuenta, manda `IntentoDeRegistroNotification` al dueño (tope 24 h por correo) y
  omite los datos del intento (ni IP ni nombre del que escribió).
- **Anti-enumeración de ingreso:** `IngresoController::usuarioDeClientes` calcula siempre un hash
  ficticio del mismo costo cuando el correo no existe. `Timebox` iguala el tiempo de "no existe" y
  "contraseña mala". Mensaje único: «Correo o contraseña incorrectos».
- **Lockout por cuenta + por origen:** `IngresoController::agotado` consulta
  `intentos_por_cuenta` (5 por defecto) y `intentos_por_origen` (20 por defecto) en
  `config('seguridad.*')`. Solo los fallos gastan cupo. Las llaves viven en Redis lo que dura la
  ventana.
- **Verificación de correo obligatoria:** `User` implementa `MustVerifyEmail`; el registro no abre
  sesión. El enlace llega firmado por `URL::temporarySignedRoute` con expiración 60 min, validado
  por la ruta con `signed`. `hash_equals` en `VerificacionDeCorreoController::verificar`. Reenvío
  con `throttle:6,1` por sesión.
- **Recuperación de contraseña:** broker de Laravel con `password_reset_tokens` (testigo hasheado,
  60 min). Corte de sesiones del usuario al restablecer (`DB::table('sessions')`).
  Anti-enumeración de cuenta inexistente. Las cuentas del panel se quedan fuera del flujo del portal
  (`(canAccessPanel(Filament::getPanel('admin')))` → testigo descartado).
- **Consentimiento (Ley 21.719):** `Consent::registrar($usuario, 'privacy', $request->ip(),
  $request->userAgent())` se llama al crear la cuenta. Tabla `consents` con triggers
  `BEFORE UPDATE / BEFORE DELETE` que lanzan SQLSTATE 45000 (append-only). Decisión 6a: si la versión
  vigente no está aprobada, `RegistroPublicoHabilitado` cierra la puerta y no se crea el
  consentimiento — la trazabilidad no registra un alta que no ocurrió.
- **Turnstile:** `Antibots::estado()` decide entre `APAGADO` (local/CI), `LISTO` (con claves), y
  `NO_DISPONIBLE` (sin claves, falla cerrado). La regla `TurnstileRule('registro')` valida el
  token. La CSP `PoliticaConTurnstile` autoriza `https://challenges.cloudflare.com` solo en
  `/registro`, `/ingresar`, `/contacto`, `/contact` y la app Inertia (donde se necesite).
- **Rate limiters en `AppServiceProvider::definirLimitadoresDelPortal()`:** `registro` (5/min por
  IP + 5/min por correo), `recuperar-clave` (5/min por IP + 10/h por correo).
- **Cabeceras de seguridad:** `routes/web.php` ya tiene `web` con `IgnorarCookieDeRecordar`,
  `AsignarIdDePeticion`, `NoncePorPeticion`, `AddCspHeaders`, `CabecerasDeEndurecimiento`.
- **Auditoría:** `User::getActivitylogOptions()` registra `name` y `email` (no la contraseña, no el
  código de MFA). `LogsActivity` está en el trait del modelo.
- **Anonimización (`User::anonimizar`):** ya existe, fuerza `name='Cuenta suprimida'`, email
  `suprimida-<id>@invalid.invalid`, contraseña aleatoria de 64, `email_verified_at`/`remember_token`/
  `two_factor_*` a null, sesiones y membresías borradas, historial con `properties=
  json_encode(['suprimido' => true])`. Lo que falta: una ruta y un formulario que la invoquen
  (`/cuenta/baja` con confirmación por correo).

### 4.3 Lo que falta construir

- **A. MFA TOTP del cliente:** sin esto, el segundo factor no existe para clientes (solo para
  administradores del panel). El código actual (`VerificarMfa` con código al buzón) es el patrón
  para el **challenge** post-login; lo nuevo es el **enroll** y los **códigos de rescate**.
- **B. Baja de cuenta del cliente:** `User::anonimizar` existe como método del modelo; falta la
  pantalla, la ruta, el consentimiento y la prueba del efecto.
- **C. Tests Pest** del flujo existente: una automatización que entra y sale varias veces bloquea
  el sistema; los tests del candado no están.
- **D. CSP de `/cuenta/revisa-tu-correo`:** está en el grupo `web` con la política estricta del
  sitio, pero la pantalla hoy solo tiene texto — verificar que la CSP no rompa nada si en algún
  momento lleva un JSON-LD de analytics.
- **E. Olvidé mi correo:** fuera de alcance.

---

## 5. Arquitectura en una pantalla

### 5.1 Flujo de MFA del cliente (pieza A)

```
Cliente ── GET /ingresar ──► IngresoController::create ──► cuenta.ingresar (Blade)
   │                                                                       │
   │  POST /ingresar                                                       │
   ▼                                                                       │
IngresoController::store                                                  │
   │  throttle:ingreso (cuenta + origen, 5/20)                              │
   │  Timebox (≥ 300 ms)                                                   │
   │  hash_equals contra hash ficticio si no existe                        │
   │  regenera sesión                                                      │
   ▼                                                                       │
Auth::guard('web')->login($usuario)                                       │
   │                                                                       │
   ▼                                                                       │
Sesion.mfa_verificada = false                                             │
   │                                                                       │
   ▼                                                                       │
Redirect /mfa/cliente  ◄─── middleware mfa.cliente                        │
   │                                                                       │
   ▼                                                                       │
MfaDelCliente (Livewire Blade)                                            │
   │  lee código de seis dígitos del correo                                │
   │  POST /mfa/cliente/verificar (throttle:mfa-verificar, 6/min)          │
   │  hash_equals con dos códigos en User (el vigente + el anterior 60 s)  │
   │  Sesion.mfa_verificada = true                                          │
   │                                                                       │
   ▼                                                                       │
Redirect route('app.mi-sistema')                                          │
```

### 5.2 Enroll y disable (pieza A)

```
Cliente autenticado, /app/cuenta/seguridad  (o /cuenta/seguridad si vive fuera de /app)
   │
   ▼  GET /cuenta/mfa/habilitar
Cuenta\MfaController::habilitar (Blade + Livewire)
   │  genera secreto TOTP (32 chars base32, 160 bits)
   │  guarda hash bcrypt($secreto) en users.two_factor_secret
   │  guarda recovery_codes (8 códigos, hash bcrypt cada uno)
   │  arma otpauth://totp/hefesto:correo?secret=...&digits=6&period=30&algorithm=SHA1
   │  pasa el QR a BaconQrCode (Render::PNG)
   │  pide un código TOTP para confirmar (challenge antes de habilitar)
   │  throttle:mfa-habilitar 6/min por usuario
   │
   ▼  GET /cuenta/mfa/deshabilitar
Cuenta\MfaController::deshabilitar (Blade)
   │  pide contraseña + un código TOTP vigente
   │  borra users.two_factor_secret y users.two_factor_recovery_codes
   │  activity log
```

### 5.3 Baja de cuenta (pieza B)

```
Cliente autenticado, /cuenta/baja
   │
   ▼  GET /cuenta/baja
Cuenta\BajaController::confirmar (Blade)
   │  lee texto legal y muestra qué se va a borrar
   │  pide contraseña (re-auth)
   │  pide confirmación textual ("ELIMINAR")
   │
   ▼  POST /cuenta/baja
Cuenta\BajaController::ejecutar
   │  throttle:baja 3/día por usuario
   │  re-ingreso si MFA está habilitada (mismo middleware mfa.cliente)
   │  Consent::registrar($usuario, 'deletion', ip, ua)  ← antes del primer día
   │  $usuario->anonimizar() (ya existe)
   │  Auth::guard('web')->logout(); $request->session()->invalidate();
   │  redirect /cuenta/baja/listo
```

---

## 6. Modelo de datos

### 6.1 Columnas nuevas en `users`

Sin migración automática en producción (`docs/migraciones/<fecha>.sql` aparte).

| columna | tipo | notas |
|---|---|---|
| `two_factor_secret` | `string(255) null` | hash bcrypt del secreto TOTP en base32 (160 bits). **Nunca en claro en ningún log, vista, dump ni serialización Eloquent**; `protected $hidden` |
| `two_factor_recovery_codes` | `text null` | JSON con **hashes bcrypt** de 8 códigos de un solo uso; los códigos que se le muestran al usuario se borran del output una vez confirmados (`Session::flash`, no en cookie). El JSON de hashes se cifra con `Crypt::encryptString` porque aunque sean hashes no son lo que el usuario escribió: «8 códigos por cuenta» es la cardinalidad y eso ya es dato personal |
| `two_factor_confirmed_at` | `timestamp null` | momento en que el usuario confirmó el enroll con un código TOTP válido (no basta con escanear el QR; sin challenge previo no se exige MFA) |
| `two_factor_enabled_at` | `timestamp null` | momento en que el sistema pasó a exigir MFA (puede ser distinto de `confirmed_at` si una opción global lo enciende para todos retroactivamente) |
| `last_mfa_used_at` | `timestamp null` | último challenge exitoso; útil en logs de soporte y para el timeline del cliente |

Índices: ya existen (`users.email` es único por convención del scaffold).

### 6.2 Tablas nuevas: ninguna

- **No** se crea tabla de códigos de MFA vigentes: el código es un derivado del `two_factor_secret`
  + la hora actual (TOTP, RFC 6238), sin estado.
- **No** se crea tabla de testigos de MFA al correo: el sistema actual no usa MFA al correo para
  clientes (es solo para el panel; el cliente usa TOTP).
- **No** se crea tabla de webauthn: el cliente ya tiene TOTP. WebAuthn es otro sub-proyecto.

### 6.3 Eventos del modelo `User`

| Evento | Efecto | Razón |
|---|---|---|
| `saving` cuando `two_factor_secret` se llena por primera vez | exige `two_factor_confirmed_at` no nulo antes del primer challenge | enroll a medias nunca protege |
| `saving` cuando `two_factor_enabled_at` cambia | no exige `two_factor_secret` no nulo | la base legal es «optativa»: la operadora del sistema puede forzar la MFA para todos sin pedir el QR por cada uno (Fase 6) |
| `deleting` cuando `two_factor_secret` o `two_factor_recovery_codes` están seteados y el borrado no es `anonimizar()` | borra primero esos campos | sin esto, el secreto viaja en `archivos de eventos` aunque la fila quede anonimizada |

`User::anonimizar()` se extiende para fijar los nuevos campos a `null` además de los actuales.

### 6.4 `two_factor_code` y `two_factor_expires_at` que ya existen

El código al correo (panel, seis dígitos, diez minutos) sigue funcionando exactamente como hoy
(`VerificarMfa`). No se quita: es el segundo factor del **panel**. Lo que se agrega es el TOTP del
**cliente**, con su propio par `secret`/`recovery_codes`/`confirmedAt`/`enabledAt`/`lastUsedAt`. El
código al correo del panel **no se reutiliza** para clientes: la pantalla es distinta, el reto es
distinto y el formato es distinto.

---

## 7. Rutas y controladores

### 7.1 Rutas nuevas

Se agregan a `routes/web.php` en un grupo dedicado para que el `mfa.cliente` middleware tenga un solo
sitio donde mirar.

| Ruta | Nombre | Middleware | Bajo |
|---|---|---|---|
| `GET /mfa/cliente` | `cuenta.mfa.challenge` | `auth`, `mfa.cliente`, sin-cache, CSP del sitio | `MfaDelCliente` (Livewire) |
| `POST /mfa/cliente/verificar` | `cuenta.mfa.verificar` | id. + `throttle:mfa-verificar,6,1` | ambos |
| `POST /mfa/cliente/reenviar` | `cuenta.mfa.reenviar` | id. + `throttle:mfa-reenviar,3,5` (3 cada 5 min por usuario) | ambos |
| `GET /cuenta/mfa/habilitar` | `cuenta.mfa.habilitar` | `auth`, sin-cache, CSP del sitio | `Cuenta\MfaController::habilitar` |
| `POST /cuenta/mfa/habilitar` | `cuenta.mfa.habilitar.guardar` | id. + `throttle:mfa-habilitar,6,1` | ambos |
| `GET /cuenta/mfa/deshabilitar` | `cuenta.mfa.deshabilitar` | id. | `Cuenta\MfaController::deshabilitar` |
| `POST /cuenta/mfa/deshabilitar` | `cuenta.mfa.deshabilitar.guardar` | id. + `throttle:mfa-deshabilitar,3,1` (3 por minuto por usuario) | ambos |
| `GET /cuenta/baja` | `cuenta.baja` | `auth`, sin-cache, CSP del sitio | `Cuenta\BajaController::confirmar` |
| `POST /cuenta/baja` | `cuenta.baja.ejecutar` | id. + `throttle:baja,3,1440` (3 por día por usuario) | ambos |
| `GET /cuenta/baja/listo` | `cuenta.baja.listo` | sin-cache, CSP del sitio | `Cuenta\BajaController::listo` |

### 7.2 `mfa.cliente` middleware

`App\Http\Middleware\MfaDeCliente` (nuevo). Decisión explícita:

- **Optativa por defecto**: `Feature::active('mfa-cliente')` o un solo gate `mfa.enabled` global
  (mismo que el panel hoy). Apagado en local y en CI. Encendido en producción a discreción de
  César (D3).
- **Habilitada por usuario**: si el usuario tiene `two_factor_enabled_at` no nulo y el flag global
  está encendido, exige el reto. Sin el flag global encendido, **nadie** ve la pantalla — incluso
  si la columna está llena.
- **Exenciones**: el reto es la propia pantalla (`cuenta.mfa.challenge`), el enroll/disable de
  MFA (que ya exige contraseña + código TOTP para confirmar), y la salida. **No** se exime a
  Livewire (mismo razonamiento que `TwoFactorAuthentication` del panel, regla
  `middleware-del-panel.md`).
- **Sesión recordada**: igual que el panel, `IgnorarCookieDeRecordar` ya descarta la cookie al
  inicio del grupo `web`; el middleware de MFA exige `Sesion.mfa_verificada = true` por
  sesión, no por cookie. Esto ya está en el flujo.

### 7.3 Controladores nuevos

- `App\Http\Controllers\Cuenta\MfaController` (nuevo). Acciones:
  - `habilitar(Request $request, TOTP $totp)`: GET muestra el QR; POST valida un código TOTP antes de
    confirmar el enroll y guardar los códigos de rescate. El secreto se genera con
    `App\Services\Auth\TOTP::generarSecreto()` (servicio nuevo, abajo) y se hashea con `bcrypt` antes
    de guardarse.
  - `deshabilitar(Request $request)`: pide contraseña + un código TOTP vigente; `bcrypt($secreto)`
    debe coincidir con `two_factor_secret` para verificar el código. Borra los campos.
- `App\Http\Controllers\Cuenta\BajaController` (nuevo). Acciones:
  - `confirmar(Request $request)`: muestra el texto legal y el formulario con contraseña + campo
    de confirmación textual.
  - `ejecutar(Request $request)`: throttle 3/día por usuario; re-auth con contraseña;
    `Consent::registrar($usuario, 'deletion', $request->ip(), $request->userAgent())` antes de
    cualquier borrado; `$usuario->anonimizar()`; logout + `session()->invalidate()`.
  - `listo()`: vista estática con texto de cierre.
- `App\Livewire\MfaDelCliente` (nuevo, gemelo de `VerificarMfa` pero para clientes). Usa el flujo
  TOTP + códigos de rescate (no código al correo). Lee `User::two_factor_secret` y verifica el
  código con `App\Services\Auth\TOTP::verificar($secreto, $codigo, ventana: 1)`. Acepta también
  cualquier código de `two_factor_recovery_codes`; al usarlo lo borra del JSON.

### 7.4 Servicios nuevos

- `App\Services\Auth\TOTP` (nuevo):
  - `generarSecreto(): string` — 32 caracteres base32 (`random_bytes(20)` + `Base32::encode()` de
    `bacon/bacon-qr-code`, que ya está en `composer.json`).
  - `verificar(string $secretoHasheado, string $codigo, int $ventana = 1): bool` — hashea un
    código fijo (placeholder del tamaño) si el secreto guardado es `null`, para igualar el tiempo
    del "no corresponde" con "corresponde". Compara en `hash_equals` (constante, sin
    oráculo). Acepta el código del período anterior y el siguiente (ventana ±1) para tolerar
    drift del reloj del cliente.
  - `otauth(string $correo, string $secretoEnClaro): string` — arma `otpauth://...` para el QR.
    El secreto **solo** se pasa en claro al servicio de QR (que lo escribe en el PNG) — nunca se
    serializa en una vista Blade en texto plano (ver §11.4).

### 7.5 Limitadores nuevos (`AppServiceProvider::definirLimitadoresDelPortal`)

| Llave | Límite | Por |
|---|---|---|
| `mfa-verificar` | 6/min | usuario |
| `mfa-reenviar` | 3/5 min | usuario (sin este, recargar = manguera de códigos) |
| `mfa-habilitar` | 6/min | usuario |
| `mfa-deshabilitar` | 3/min | usuario |
| `baja` | 3/día | usuario |

Las llaves llevan hash: la IP y el id son personales (los límites existentes ya lo hacen con
`sha1`).

---

## 8. Reglas de validación (Form Request nuevos)

### 8.1 `MfaHabilitarRequest`

- `codigo`: required, string, regex `/^\d{6}$/`, válido contra `TOTP::verificar()` con el secreto
  pendiente (en sesión, no en BD hasta confirmar).
- Sin pantalla adicional, sin honeypot extra: ya está el de la página de cuenta.

### 8.2 `MfaDeshabilitarRequest`

- `password`: required, string, current_password del guard `web`.
- `codigo`: required, string, regex `/^\d{6}$/`, válido contra `TOTP::verificar()`.

### 8.3 `BajaRequest`

- `password`: required, current_password del guard `web` (re-auth).
- `confirmacion`: required, string, in:ELIMINAR (texto exacto, no `equals` con `Str::lower` — se
  exige literal para que copiar-pegar y/o el autocompletado no se cuelen).
- Honeypot (`hp_empresa`): ya lo trae `Antibots`; la pantalla lo incluye.

---

## 9. Casos de borde

| # | Caso | Comportamiento |
|---|---|---|
| C.1 | Usuario intenta registrarse con un correo que ya tiene cuenta | Misma redirección a `cuenta.revisa-correo`; el dueño real recibe `IntentoDeRegistroNotification` (tope 24 h por correo). Sin diferencia visible. |
| C.2 | Usuario intenta registrarse con un correo del panel | Misma redirección. Pero: `IntentoDeRegistroNotification` se omite para cuentas que pasan `canAccessPanel(Filament::getPanel('admin'))` — su recuperación es la del panel. |
| C.3 | Usuario intenta registrarse desde una IP que ya agotó `registro:ip` | 429 genérico; sin distinción entre IP y correo. |
| C.4 | Usuario intenta recuperar contraseña con un correo del panel | El testigo se descarta y la respuesta es la misma (`MENSAJE_ENVIADO`); el dueño no recibe correo. |
| C.5 | Usuario con MFA habilitada pierde el dispositivo | Pantalla `/mfa/cliente` acepta un código de rescate (8, de un solo uso). Si los 8 están usados, la pantalla lo dice y ofrece `/cuenta/mfa/deshabilitar` con verificación por correo (ver §9.6). |
| C.6 | Usuario con MFA habilitada quiere deshabilitar pero perdió el dispositivo | Igual que C.5: pide un código de rescate, o el flujo de correo (ver §9.6). |
| C.7 | Usuario deshabilita MFA y la vuelve a habilitar el mismo día | Permitido; no hay tope más allá del `mfa-habilitar` (6/min). El secreto anterior se sobrescribe. |
| C.8 | Usuario autenticado intenta `anonimizar()` sin re-ingresar con MFA si la tiene habilitada | El middleware `mfa.cliente` exige el reto antes; sin reto, el `POST /cuenta/baja` cae al challenge. |
| C.9 | Usuario autenticado quiere dar de baja pero ya consumió los 8 códigos de rescate | El formulario lo dice en texto; ofrece el flujo de recuperación por correo: pedir un código de un solo uso que llegue al buzón (ver §9.6). |
| C.10 | Usuario en la pantalla de MFA (cliente) sin querer recarga la página 30 veces | `mfa-reenviar` es 3/5 min y `mfa-verificar` es 6/min; el throttle cubre la escena. |
| C.11 | Administrador del panel intenta entrar por `/ingresar` (la puerta del cliente) | El `IngresoController` ya excluye cuentas con `canAccessPanel(Filament::getPanel('admin'))` — reciben el mismo rechazo genérico y nunca abren sesión de cliente. Su MFA es la del panel. |
| C.12 | Usuario con MFA habilitada entra desde dos navegadores a la vez | Ambos retos funcionan en paralelo; el `Sesion.mfa_verificada` es por sesión, no por usuario. Aceptado (es el patrón del panel y es razonable). |
| C.13 | Reloj del cliente drift ±30 s | La ventana `±1` (60 s antes y 60 s después) cubre el drift normal sin permitir replay infinito. |
| C.14 | Reloj del cliente drift > 60 s | El código no valida; la pantalla lo dice en texto y ofrece abrir un caso de soporte (no se auto-corrige: la deriva grande es síntoma de algo más). |
| C.15 | Usuario intenta baja con la contraseña mal | `ValidationException` con `password` (genérico); el throttle `baja,3,1440` cubre el martilleo. |
| C.16 | El `cfg(seguridad.filtraciones.modo)` es `cerrado` y Have I Been Pwned está caído | El alta falla con mensaje claro (ya implementado en `Password::defaults()`); el spec **no** lo cambia — es del flujo de contraseña, no del de MFA. |

### 9.6 Flujo de MFA al correo como recuperación de "perdí el dispositivo"

Decisión explícita (D1): cuando un cliente con MFA habilitada pierde los códigos de rescate y el
dispositivo, **se ofrece un código al correo** (mismo canal que el panel hoy). Es un código de un
solo uso, con TTL 30 min, tope 3/día por correo, y exige confirmar con la contraseña. **No** es un
atajo para deshabilitar MFA: **deshabilitar MFA exige un código TOTP vigente o un código de
rescate vigente**. El código al correo sirve solo para restablecer el **acceso** y dar tiempo a
deshabilitar con calma. La ruta es:

1. `GET /cuenta/mfa/deshabilitar` (autenticado).
2. Si no tiene códigos de rescate ni TOTP vigente, el botón «Pedir código al correo» abre
   `/cuenta/mfa/codigo-de-rescate` (autenticado, con `auth`).
3. `POST /cuenta/mfa/codigo-de-rescate` (autenticado, throttle 3/día por usuario): genera un
   código de seis dígitos, lo guarda en `users.two_factor_code` (reutiliza la columna del panel
   — **mismo campo, dos contextos**: el panel y el cliente; se documenta), TTL 30 min,
   `MfaCodeDelClienteNotification` por correo.
4. La pantalla del código de rescate (`MfaCodigoDeRescate`, Livewire) acepta el código + la
   contraseña; al validar, marca un flag `seyatus.permite_deshabilitar_mfa = true` por 10 min.
5. Volver a `deshabilitar` dentro de esa ventana permite hacerlo solo con la contraseña (sin otro
   código TOTP). Es la **única** exención al reto TOTP para deshabilitar.

Si D1 se rechaza, el spec no escapa esta rama: sin código al correo, perder los códigos y el
dispositivo es un caso de soporte humano (el equipo crea un código de un solo uso vía un comando
artisan dedicado, `panel:codigo-de-rescate` ya existe para el panel).

---

## 10. Seguridad

### 10.1 Anti-enumeración

- Alta: mismo mensaje y misma redirección exista o no el correo (ya está).
- Ingreso: «Correo o contraseña incorrectos» sin distinción; `Timebox` ≥ 300 ms; hash ficticio del
  mismo costo cuando el correo no existe (ya está).
- Verificación: si el id del enlace no existe o el hash no coincide, `abort(403)` sin decir cuál
  (ya está).
- MFA challenge: «Código incorrecto» sin decir si era un código TOTP o un código de rescate, ni
  cuántos códigos quedan.
- Recuperación de contraseña: mensaje único `MENSAJE_ENVIADO` (ya está).

### 10.2 Timing attacks

- Verificación de tokens: `hash_equals` (ya está en `VerificacionDeCorreoController`).
- Verificación de TOTP: `hash_equals` del código de seis dígitos contra el placeholder cuando el
  secreto es null (mismo costo que contra el código real). **No** se usa `===`.
- Comparación de códigos de rescate: `Hash::check($codigo, $hash)` (constante por construcción
  de bcrypt).

### 10.3 Almacenamiento

- `password`: bcrypt cost 12 (default de Laravel 13). Verificación de filtraciones:
  `config('seguridad.filtraciones.modo')` — `cerrado` por defecto fuera de local y tests, `apagado`
  en local/tests. Sin conexión a internet: `apagado` y se documenta (ya está).
- TOTP secret: bcrypt cost 12. Nunca en claro en BD. Nunca en logs.
- Recovery codes: bcrypt uno a uno, guardados en `two_factor_recovery_codes` cifrado con
  `Crypt::encryptString` (mismo `app.key`). La cardinalidad de 8 códigos es dato personal.
- `two_factor_code` (panel + cliente rescate): bcrypt cost 12 (ya está en el panel; en el cliente
  usa la misma columna). TTL 30 min para el cliente, 10 min para el panel (constantes distintas).

### 10.4 Sesión fixation

- `Auth::guard('web')->login($usuario)` + `$request->session()->regenerate()` en el ingreso (ya
  está).
- `Auth::guard('web')->logout()` + `$request->session()->invalidate()` +
  `$request->session()->regenerateToken()` en la salida (ya está).
- Alta: la sesión no se abre en el alta (ya está). La sesión se abre al primer ingreso
  verificado.
- MFA challenge: la sesión ya está abierta; el reto solo fija `Sesion.mfa_verificada`. El id
  de sesión **no** se regenera al pasar el reto (es la misma sesión, distinta marca).

### 10.5 CSRF

- Todos los formularios del cliente llevan `@csrf`. El grupo `web` ya tiene el middleware CSRF
  global (ya está).
- Las rutas `GET` no invalidan CSRF (no llevan formulario).
- La ruta `GET /mfa/cliente` no invalida CSRF; `POST /mfa/cliente/verificar` sí.

### 10.6 CSP

- Las pantallas del cliente (`/mfa/cliente`, `/cuenta/mfa/habilitar`, `/cuenta/mfa/deshabilitar`,
  `/cuenta/baja`) van con `PoliticaDelSitio` (la estricta, `script-src 'self' + nonce`).
- El QR de TOTP se genera con `BaconQrCode` (PNG, binario). La CSP no necesita autorizar nada
  externo para mostrar un `<img>` desde un `data:image/png;base64,…` que el servidor escribe en
  línea (la política `img-src 'self' data:` del sitio lo cubre — verificarlo antes de cerrar la
  fase con `PoliticaDeContenidoTest`).
- **No** se carga ningún `<script>` externo para MFA; el Livewire ya carga con el nonce del
  grupo.
- `nonce-` no se aplica a `script-src` del panel por la regla de Filament (regla
  `cabeceras-y-csp.md`). Para el cliente se mantiene el nonce.

### 10.7 IDOR

- `/cuenta/mfa/*` y `/cuenta/baja` exigen `auth`. Sin sesión, 401. Sin pertenecer al recurso, no
  existe la ruta: la URL no lleva id.
- `MfaController::deshabilitar` recibe el `User` desde `Auth::user()`, no desde la URL. No hay
  forma de pasar `user_id`.
- `BajaController::ejecutar` opera sobre `Auth::user()`, no sobre un id de la URL.

### 10.8 Brute-force lockout

- Ingreso: `intentos_por_cuenta` 5 y `intentos_por_origen` 20, ventana 60 s (ya está).
- MFA challenge: `mfa-verificar` 6/min por usuario.
- MFA reenviar (panel): 3 cada 5 min por usuario (ya está, mismo patrón).
- MFA habilitar: 6/min por usuario.
- MFA deshabilitar: 3/min por usuario.
- Baja: 3/día por usuario.

Los mensajes son genéricos y no distinguen cuenta/origen/código malo.

### 10.9 Auditoría

`spatie/laravel-activitylog` ya anota `name` y `email` en `User`. **No** anota la contraseña, el
secreto TOTP, los códigos de rescate ni el código de verificación. Eventos adicionales:

- `mfa.habilitada` (con `causer` = el propio usuario).
- `mfa.deshabilitada` (con `causer` = el propio usuario).
- `mfa.codigo-de-rescate.usado` (sin distinguir si era TOTP o recuperación).
- `cuenta.eliminada` (con `causer` = el propio usuario).
- `cuenta.eliminada.anonimizador` (cuando el comando artisan la ejecuta).

Los códigos de un solo uso y los secretos no se loggean nunca.

### 10.10 Contraseñas

La política de contraseñas (`Password::defaults()`) **no se cambia en este spec**: `min(12)` con
letras y números, `uncompromised()` cuando el verificador de filtraciones está encendido. Es la
misma política del alta actual.

---

## 11. Accesibilidad (WCAG 2.2 AA)

- Skip link primero, landmarks con nombre (`<main>`, `<nav>`, `<aside>` si los hay), un solo
  `<h1>` por pantalla.
- Foco visible de 2 px (`.focus-visible:ring-2 ring-acento-fuerte`), área táctil ≥ 44×44 px
  (regla `blade-livewire-design`).
- Etiquetas asociadas, errores con `aria-describedby` al campo correspondiente y mensaje de
  error en texto (no solo color).
- El código de seis dígitos se ingresa en un input con `inputmode="numeric"`, `pattern="[0-9]{6}"`,
  `autocomplete="one-time-code"` (algunos navegadores sugieren el código del SMS; para TOTP no
  aplica, pero el atributo no molesta).
- Los códigos de rescate se muestran una vez al usuario. La pantalla dice en texto «Guárdalos
  en un gestor de contraseñas; no los volveremos a mostrar». El botón «Ya los guardé» requiere
  confirmación por checkbox obligatorio (no se avanza sin marcarlo).
- Reduced motion: las transiciones del Livewire (`wire:transition`) ya respetan
  `prefers-reduced-motion: no-preference` por convención.
- Contraste ≥ 4,5:1 texto y 3:1 UI en claro y oscuro. La paleta del sitio (sitio.css, `--hs-*`)
  ya mide.
- Insignias (regex de citas de MFA habilitada, cuenta verificada) con texto, no solo color.
- Skip del QR: alternativa textual con el `otpauth://…` y un botón «No puedo escanear el QR» que
  muestra el secreto y los códigos de rescate como texto seleccionable.
- Lectores de pantalla: la pantalla del challenge anuncia cuántos intentos quedan (un `aria-live`
  educado) y, cuando queda 1 código de rescate, lo dice en texto sin sonido intrusivo.

---

## 12. Rendimiento

- LCP < 2,5 s en `/mfa/cliente` y `/cuenta/mfa/habilitar`: el LCP es el título + el campo del
  código (sin imagen grande). El QR del enroll **no** es el LCP — está después del bloque de
  instrucciones y se carga lazy.
- INP < 200 ms (objetivo 150): las pantallas son Livewire simples (un campo, un botón). El reto
  es un POST pequeño; el throttle ya cubre el martilleo.
- CLS < 0,1: el QR se inserta con dimensiones declaradas (`width="240" height="240"`) o un
  `aspect-ratio` desde el primer render. Sin reflow.
- Sin N+1: el `User` se carga una vez en cada pantalla; los `Activity` del log se leen con
  eager loading en el panel (no aplica al cliente).
- Cola para notificaciones: todas las notificaciones del flujo son `ShouldQueue` (verificación,
  MFA al correo, intento de registro). El hash de la contraseña y el hash del código MFA no
  van a la cola (se calculan en el job, sin PII en el payload).

---

## 13. Despliegue

- Variables nuevas (ninguna obligatoria; los interruptores caen al default documentado):
  - `MFA_ENABLED` (default `true` en producción, `false` en local y CI): el mismo flag que el
    panel hoy. Apagado deshabilita la MFA del cliente por completo — ningún cliente ve la
    pantalla, ningún cliente tiene el flag `two_factor_enabled_at` poblado.
  - `MFA_HUB_FORZADO` (default `false`): interruptor para encender la MFA de cliente retroactivamente
    sin pedir QR por cada uno (D3). El comando `php artisan mfa:habilitar-todos` opera con este
    flag encendido.
- Variables que ya están y se siguen usando: `TURNSTILE_*`, `RESEND_API_KEY`, `MAIL_FROM_*`,
  `SESSION_*`, `SEGURIDAD_LIMITAR_INTENTOS`, `SEGURIDAD_INTENTOS_POR_CUENTA`,
  `SEGURIDAD_INTENTOS_POR_ORIGEN`, `SEGURIDAD_FILTRACIONES`.
- sops: `RESEND_API_KEY`, `TURNSTILE_SECRET` viven en sops; `TURNSTILE_SITE_KEY` puede ir en
  `.env` (es pública). `SESSION_ENCRYPT=true` queda como hoy.
- Cola: el worker de Redis ya existe; las notificaciones nuevas son `ShouldQueue`. Sin
  dependencia adicional.
- Pennant: el interruptor **`mfa-cliente`** nace `false` en `config/features.php`; se enciende
  con `php artisan feature mfa-cliente encendida`. La pieza A no se ejecuta en producción hasta
  que César apruebe el spec y encienda el flag.
- Migración: `ALTER TABLE users ADD COLUMN two_factor_secret VARCHAR(255) NULL, ADD COLUMN
  two_factor_recovery_codes TEXT NULL, ADD COLUMN two_factor_confirmed_at TIMESTAMP NULL, ADD
  COLUMN two_factor_enabled_at TIMESTAMP NULL, ADD COLUMN last_mfa_used_at TIMESTAMP NULL;`
  Generada aparte en `docs/migraciones/<fecha>.sql` y aplicada por César
  (`MigracionesNoSeAplicanSolasEnProduccionTest`).
- `composer show --direct`: sin cambios (`bacon/bacon-qr-code` ya está). **No** se agrega
  `laravel/fortify`.
- Rollback: si la MFA del cliente rompe algo en producción, `php artisan feature mfa-cliente
  apagada` lo desactiva sin redeploy (mismo mecanismo que las features Pennant hoy, §13 del
  CLAUDE.md).

---

## 14. Dependencias

- **Ninguna nueva.** `bacon/bacon-qr-code ^3.1` (composer.json línea 12) ya está y es lo que
  `TOTP::otauth()` usa para el PNG del QR.
- `laravel/fortify` **no se agrega**. Hay una sola puerta de cliente y está construida con los
  mismos patrones del panel (Timebox, hash ficticio, throttle por cuenta y origen, mensajes
  genéricos, sesión regenerada). Traer Fortify duplicaría el problema y arrastraría el cambio
  al próximo año cuando el scaffold lo adopte.
- `pragmarx/google2fa-laravel` o `spatie/laravel-google2fa` **no se agregan**. El servicio
  `App\Services\Auth\TOTP` se apoya en `bacon/bacon-qr-code` para el QR y en
  `hash_equals` + `random_bytes` para el código. Son ~120 líneas y ya hay test que la cubre.
- `spatie/laravel-recovery` no se agrega (los códigos de rescate son un JSON cifrado, no un
  paquete).

---

## 15. Decisiones abiertas para César

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| D1 | MFA al correo como recuperación cuando se pierden los códigos de rescate | (a) sí, con TTL 30 min, tope 3/día y exige contraseña; (b) no, caso de soporte humano vía comando artisan dedicado | **(a)**: la experiencia de perder el dispositivo y los códigos es real y frecuente; pedir soporte humano para el 1 % es aceptable, pero el otro 99 % se cubre solo. La rama `rescate` solo sirve para **restablecer el acceso**, no para deshabilitar MFA sin TOTP/recuperación vigente |
| D2 | MFA obligatoria para nuevos clientes | (a) optativa con recomendación explícita en el alta; (b) obligatoria al alta | **(a)**: la fricción de una MFA obligatoria reduce conversión sin un riesgo claro (los datos del cliente son del cliente, no del panel). El optativa sigue NIST y no expone datos personales; el optativa con TOTP es lo que recomienda `auditoria-seguridad` |
| D3 | Forzar MFA retroactivamente para todos los clientes existentes | (a) interruptor Pennant + comando artisan; (b) dejar que cada cliente la habilite cuando quiera; (c) combinar: el operador la enciende y se aplica en el siguiente ingreso | **(c)**: el comando `mfa:habilitar-todos` setea `two_factor_enabled_at = now()` en todos los usuarios sin pasar por el QR; los que ya tenían TOTP habilitado conservan su secreto. El siguiente ingreso de cada uno exige el reto (sin enroll previo no tienen TOTP, así que se les ofrece el QR en la primera visita) |
| D4 | Reusar `two_factor_code`/`two_factor_expires_at` para el código de rescate del cliente | (a) sí, mismo campo, dos contextos (panel y cliente); (b) columnas separadas | **(a)**: el campo ya está, el throttle ya está, la columna ya tiene test. Duplicar suma superficie sin valor |
| D5 | Baja de cuenta — conservación de la cuenta tras la baja | (a) `anonimizar()` ya existe y deja `email = suprimida-<id>@invalid.invalid`; el `id` se conserva para la trazabilidad; (b) borrado físico + cascade | **(a)**: la Ley 21.719 exige trazabilidad (QUE existió la cuenta, no QUIÉN era). El borrado físico rompería la integridad referencial con `consents`, `activity_log`, `tenant_memberships` |
| D6 | MFA en `/app/alta` (el flujo por pasos del `Asistente`) | (a) exigirla al terminar el alta; (b) ofrecerla al terminar el alta; (c) dejarla para `/app/cuenta/seguridad` | **(c)**: el `Asistente` ya tiene 6+ pasos; sumarle uno más sube la fricción. La pantalla de seguridad vive aparte y se llega por un enlace |
| D7 | Forzar MFA al cambiar contraseña o al cambiar el correo | (a) sí, exige código TOTP vigente; (b) no, basta con la contraseña actual | **(a)** si la MFA está habilitada; **(b)** si no. El cambio de correo sin reto cuando hay MFA habilitada es un vector de takeover por robo de cookie de sesión |
| D8 | Bloquear la cuenta después de N códigos MFA incorrectos | (a) `mfa.enabled` + `seguridad.mfa.fallos_por_dia` (ya existe, 20/día); (b) pedir el código de rescate o el código al correo | **(a)**: el umbral de 20/día está heredado del panel; subirlo o bajarlo es una decisión de producto, no de seguridad |
| D9 | Notificación al dueño del correo cuando alguien intenta registrar de nuevo | (a) sí, `IntentoDeRegistroNotification` (ya está, tope 24 h por correo); (b) no | **(a)**: ya está y se queda |

---

## 16. Plan de pruebas Pest

Pest contra MariaDB, con `tools/dev/test-aislado.sh cuenta-cliente` (hay otras sesiones en este
checkout; `make test` usa `sistema_test` y monta el checkout principal — `tools/dev/test-aislado.sh`
corre en `docker run --rm` con base propia).

### 16.1 Alta (existente)

- Alta exitosa: nombre, correo válido, contraseña válida, Turnstile con token válido → 302 a
  `cuenta.revisa-correo`, `User` creado con `email_verified_at = null`, `Consent` registrado para
  `privacy`, `Notification::fake()` registra `VerificarCorreoNotification` en cola.
- Correo repetido: misma redirección, **sin** crear `User` ni `Consent`, `Notification::fake()`
  registra `IntentoDeRegistroNotification` para el dueño (solo si no es del panel).
- Correo del panel repetido: misma redirección, **sin** `IntentoDeRegistroNotification` al dueño.
- Turnstile con token inválido: 422 con error en `cf-turnstile-response`.
- Turnstile `NO_DISPONIBLE`: 503 directo al middleware `RegistroPublicoHabilitado` (sin pasar por
  el formulario).
- Candado L19: 503 con vista `cuenta.proximamente` cuando ninguna versión vigente de
  `legal_documents` está aprobada.
- Rate limit `registro:ip`: 6º intento en 1 min → 429.
- Rate limit `registro:correo`: 6º intento en 1 min para el mismo correo → 429.
- Anti-enumeración: `Carbon::setTestNow()` antes y después del alta con correo nuevo vs correo
  repetido, tiempo total dentro de `±50 ms` (mismo costo de `Hash::make`).
- Honeypot: envío con `hp_empresa` lleno → 422.
- Validación de contraseña: `Password::defaults()` (12+, letras y números); bajo ese largo →
  422 con mensaje.
- Filtraciones: `Hash::make` igual con `uncompromised()` apagado y encendido (modo `apagado`).

### 16.2 Verificación (existente)

- Verificación con token firmado y hash válido → 302 a `ingresar` con mensaje, `email_verified_at`
  poblado, evento `Verified` disparado.
- Verificación con firma inválida → 403.
- Verificación con hash del correo incorrecto → 403.
- Reenvío: 6º intento en 1 min → 429.
- Reenvío: ya verificado → no manda correo.

### 16.3 Ingreso (existente)

- Ingreso correcto sin MFA → 302 a `app.mi-sistema`.
- Ingreso correcto con `canAccessPanel` → mismo rechazo genérico (no abre sesión de cliente).
- Ingreso con contraseña mala → 422 con mensaje genérico; `RateLimiter::hit` para cuenta y origen.
- Ingreso con correo inexistente → 422 con el mismo mensaje; `RateLimiter::hit` para cuenta y origen.
- Ingreso con cuenta bloqueada → 422 con «Demasiados intentos» (genérico, sin distinción).
- Ingreso con `Timebox` ≥ 300 ms: `Timebox::setDuration(50_000)` y verificar que la diferencia
  entre "no existe" y "contraseña mala" no es detectable.
- Sesión regenerada al ingresar: `assertNotEquals($sessionIdAntes, $sessionIdDespues)`.

### 16.4 Recuperación (existente)

- Pedir enlace para correo del portal → `MENSAJE_ENVIADO`, testigo guardado, `Notification::fake()`
  registra `RecuperarClaveDelPortalNotification`.
- Pedir enlace para correo del panel → `MENSAJE_ENVIADO`, testigo descartado, **sin**
  notificación.
- Restablecer con testigo válido y nueva contraseña → 302 a `ingresar`, `password` actualizado,
  `remember_token` rotado, sesiones del usuario borradas, evento `PasswordReset` disparado,
  `email_verified_at` poblado si no lo estaba.
- Restablecer con testigo vencido → `MENSAJE_INVALIDO`.
- Rate limit `recuperar-clave:ip`: 6º intento → 429.
- Rate limit `recuperar-clave:correo`: 11º intento en 1 h → 429.

### 16.5 MFA enroll (nuevo)

- GET `/cuenta/mfa/habilitar` sin sesión → 302 a `ingresar`.
- POST con código TOTP correcto → 302 a `/app/cuenta/seguridad` con mensaje, `two_factor_secret`
  hasheado presente, `two_factor_confirmed_at` no nulo, `two_factor_enabled_at` poblado,
  `Activity` con evento `mfa.habilitada`.
- POST con código TOTP incorrecto → 422, sin guardar el secreto.
- POST con `two_factor_confirmed_at` poblado y reintento → sobrescribe el secreto anterior, rota
  los códigos de rescate, registra `mfa.habilitada`.
- POST con throttle `mfa-habilitar` 6/min → 7º intento → 429.
- El secreto nunca aparece en claro en la respuesta HTTP: `assertStringNotContainsString($secreto,
  $response->getContent())`.
- El secreto nunca aparece en los logs: `Log::spy()` y `assertNotLogged` con el secreto.

### 16.6 MFA challenge (nuevo)

- GET `/mfa/cliente` sin sesión → 302 a `ingresar`.
- GET `/mfa/cliente` con sesión pero `mfa.enabled=false` → 302 a `app.mi-sistema` (mismo
  comportamiento que el panel).
- GET con sesión y `two_factor_enabled_at = null` → 302 a `app.mi-sistema`.
- POST con código TOTP correcto → 302 a `app.mi-sistema`, `Sesion.mfa_verificada = true`,
  `last_mfa_used_at` actualizado, `Activity` con evento `mfa.codigo-de-rescate.usado`.
- POST con código TOTP incorrecto → 422 con «Código incorrecto».
- POST con código TOTP del período anterior (ventana -1) → 200.
- POST con código TOTP del período +2 (fuera de ventana) → 422.
- POST con código de rescate correcto (uno de los 8) → 302, código removido del JSON, queda con
  7.
- POST con los 8 códigos de rescate usados → la pantalla lo muestra y ofrece el flujo de
  rescate por correo (D1).
- POST con throttle `mfa-verificar` 6/min → 7º → 429.
- POST con throttle `mfa-reenviar` 3 cada 5 min → 4º → 429 (mismo patrón que el panel, ya está
  testeado en `MfaReenvioDeCodigoTest`).
- Anti-enumeración: «código incorrecto» sin distinguir TOTP vs código de rescate, sin decir
  cuántos quedan.

### 16.7 MFA disable (nuevo)

- GET sin sesión → 302 a `ingresar`.
- POST con contraseña correcta + código TOTP vigente → 302, `two_factor_secret`,
  `two_factor_recovery_codes`, `two_factor_enabled_at`, `two_factor_confirmed_at`,
  `last_mfa_used_at` todos a `null`, `Activity` con evento `mfa.deshabilitada`.
- POST con contraseña correcta pero código TOTP incorrecto → 422.
- POST con contraseña incorrecta → 422 con error en `password` (genérico).
- POST con código de rescate válido → 200 (sin TOTP, con un rescate usado).
- POST con throttle `mfa-deshabilitar` 3/min → 4º → 429.
- **IDOR**: pasar `user_id` por la URL no tiene efecto (la ruta no lo lee).

### 16.8 Rescate al correo (nuevo, rama D1)

- GET `/cuenta/mfa/codigo-de-rescate` sin sesión → 302 a `ingresar`.
- POST con sesión y código al correo correcto → `Sesion.permite_deshabilitar_mfa` por 10 min,
  `Activity` con evento `mfa.codigo-de-rescate.usado`, código borrado.
- POST con código al correo incorrecto → 422.
- POST con código vencido (>30 min) → 422.
- POST con throttle 3/día por usuario → 4º → 429.

### 16.9 Baja de cuenta (nuevo)

- GET `/cuenta/baja` sin sesión → 302 a `ingresar`.
- GET con sesión → 200, vista con texto de legal y formulario.
- POST con `password` correcto + `confirmacion = 'ELIMINAR'` → 302 a `cuenta.baja.listo`,
  `Consent` registrado para `deletion`, `User` anonimizado (nombre `'Cuenta suprimida'`,
  email `suprimida-<id>@invalid.invalid`, `password` aleatoria, `two_factor_*` a null,
  `remember_token` rotado), sesiones borradas, `Activity` con evento `cuenta.eliminada`,
  `Auth::guard('web')->logout()`.
- POST con `password` incorrecto → 422 con error en `password` (genérico).
- POST con `confirmacion = 'ELIMINAR '` (con espacio) o `'eliminar'` (minúscula) → 422 con error en
  `confirmacion`.
- POST con throttle `baja` 3/día → 4º → 429.
- Reingreso posterior con el correo anonimizado: «Cuenta inexistente» (mismo mensaje que
  cualquier correo que no existe; sin distinción).
- Reingreso con la contraseña vieja: «Correo o contraseña incorrectos» (la contraseña fue
  rotada).
- Re-petición del enlace de verificación con el correo anonimizado: el correo no existe, sin
  distinguir.
- MFA habilitada: el POST exige reto vigente o `decoy` reciente; sin reto → 302 a
  `/mfa/cliente`.

### 16.10 Cabeceras y CSP

- `/mfa/cliente`, `/cuenta/mfa/habilitar`, `/cuenta/mfa/deshabilitar`, `/cuenta/baja`:
  `CabecerasDeEndurecimientoTest` exige X-Frame-Options, nosniff, HSTS, Referrer-Policy,
  Permissions-Policy, X-Content-Type-Options, COOP, X-Robots-Tag.
- `PoliticaDeContenidoTest` exige `script-src 'self'` con nonce en estas rutas (no en el panel).
- Ninguna ruta del cliente lleva `'unsafe-inline'` en script-src.
- El QR de TOTP se sirve como `data:image/png;base64,…` en línea: `PoliticaDeContenidoTest`
  exige `img-src 'self' data:` en la política del sitio.

### 16.11 e2e (Playwright)

- `interaccion`: en `/mfa/cliente`, INP del POST de verificación (objetivo < 200 ms).
- `accesibilidad`: axe claro/oscuro en `/mfa/cliente`, `/cuenta/mfa/habilitar` (con el QR
  presente), `/cuenta/mfa/deshabilitar`, `/cuenta/baja`. Recorrido por teclado completo: skip
  link → campo del código → botón de verificar → enlace de reenviar → enlace de "¿perdiste el
  dispositivo?". Foco visible en cada paso. Contraste de los códigos de rescate en pantalla.
- `rendimiento`: LCP y CLS en `/mfa/cliente` y `/cuenta/mfa/habilitar` con la imagen QR.
- `movil`: área táctil del QR, del botón de verificar y del botón de pegar código.

---

## 17. Estrategia de entrega (fases chicas, todo detrás del flag Pennant apagado)

| Fase | Entrega | Se puede mergear sola porque |
|---|---|---|
| F0 | Decisiones de la §15 cerradas; columna `two_factor_secret` y compañía en migración SQL; `config/features.php` con `mfa-cliente => false`; `AppServiceProvider` con los limitadores nuevos; comandos artisan `mfa:habilitar-todos` y `mfa:deshabilitar-todos` | sin superficie nueva |
| F1 | Migraciones + columnas en `User`; `User::anonimizar()` extendido; `MfaController` con enable/disable; pruebas de §16.5 y §16.7 | sin superficie nueva |
| F2 | `App\Services\Auth\TOTP`; `MfaDelCliente` (Livewire); ruta `/mfa/cliente`; `mfa.cliente` middleware; pruebas de §16.6 | flag apagado |
| F3 | Flujo de rescate por correo (D1): ruta `/cuenta/mfa/codigo-de-rescate`; `MfaCodigoDeRescate` (Livewire); pruebas de §16.8 | flag apagado |
| F4 | `BajaController`; `Consent::registrar($usuario, 'deletion', …)`; ruta `/cuenta/baja`; pruebas de §16.9 | sin superficie nueva |
| F5 | Tests del flujo existente que faltan: §16.1 a §16.4; cabecera CSP y endurecimiento (§16.10) | sin cambios en runtime |
| F6 | E2E (§16.11); accesibilidad; rendimiento | sin cambios en runtime |
| F7 | Operación: César enciende `mfa-cliente` global; César decide si quiere forzar retroactivamente (D3); manuales y catálogo | no hay código |

Cada fase cierra con `make test` (o el script aislado), Pint, PHPStan nivel 8.

---

## 18. Riesgos

- **Tiempo del alta con `Hash::make`** + verificación de filtraciones: si el verificador de HIB
  está caído en modo `cerrado`, el alta falla con mensaje claro. Sin la garantía, no se da el alta.
  Aceptado: ya está implementado en `Password::defaults()` y en
  `App\Support\VerificadorDeFiltraciones`.
- **Drift de reloj** > 60 s entre cliente y servidor: el código TOTP no valida y el cliente queda
  fuera. Mitigado con un mensaje claro y un caso de soporte (no auto-corrección: la deriva
  grande es síntoma de algo más).
- **Pérdida de dispositivo + códigos de rescate**: cubierto por D1 (correo) o, si D1 se rechaza,
  por un comando artisan `panel:codigo-de-rescate` que ya existe (panel). Para el cliente, sin
  D1, sería un caso de soporte humano.
- **`two_factor_code` reusado para cliente y panel (D4)**: si el operador ejecuta
  `panel:codigo-de-rescate` con un id de cliente, no funciona (la columna es del modelo `User`,
  mismo código, pero el contexto es el panel). Hay que distinguir en el comando por el guard.
- **`User::anonimizar()` revocado** por un futuro `User::delete()`: la barrera va en el evento
  `deleting` del modelo, no en el método, igual que las plantillas (regla `policies.md`).
- **Pennant `mfa-cliente` no se ve en el cambio**: igual que las features hoy (CLAUDE.md §13),
  el cambio surte efecto en la petición siguiente **sin reiniciar Octane**. Si alguna vez no se
  ve, lo primero es mirar que el listener siga registrado.
- **Cache de 5 min en Cloudflare** delante del sub-proyecto 5: las pantallas de MFA no se cachean
  (van con `sin-cache`). Sin riesgo.
- **CSP del panel vs. el sitio**: el panel usa `PoliticaDelPanel` con `'unsafe-eval'` y
  `'unsafe-inline'` (regla `cabeceras-y-csp.md`); el cliente usa `PoliticaDelSitio` estricta. Las
  dos coexisten: cada ruta lleva la suya.

---

## 19. Autochequeo del spec (2026-10-14)

- **Placeholders:** sin «TBD». Lo que depende de verificar una API concreta está señalado como
  tal y con la herramienta para hacerlo (`search-docs`, `FilamentShield::getResources()`,
  navegador): nombre exacto del permiso `mfa.habilitar`, expiración de `URL::temporarySignedRoute`
  para `verification.verify`, bytes del PNG de BaconQrCode con un secreto de 32 chars base32,
  CSP del sitio con `img-src data:` ya cubre el QR inline.
- **Contradicciones revisadas:**
  1. «MFA obligatoria para clientes» vs fricción del alta → D2 optativa con recomendación.
  2. «No MFA en el cliente» (lo que dice el código) vs MFA optativa que necesita el panel para
     parecerse → se diseña la pieza que falta, sin tocar la MFA del panel.
  3. «Una sola puerta de acceso» (regla del CLAUDE.md) vs MFA del cliente con su propia ruta
     `/mfa/cliente` → la MFA es post-login, no una puerta de acceso: misma cuenta, misma sesión,
     reto adicional.
  4. `laravel/fortify` recomendado por defecto vs código existente equivalente → se argumenta en
     §2 y §14 por qué no se agrega.
  5. `two_factor_code` compartido con el panel (D4) → justificado por la misma columna y la
     misma lógica de throttle.
- **Alcance:** un solo sub-proyecto; la MFA optativa del cliente, la baja de cuenta y los tests
  que faltan. OAuth/SSO, WebAuthn y SMS quedan listados en §2 sin diseño aquí.
- **Ambigüedades resueltas en el texto:** MFA optativa con recomendación (D2); reusar la columna
  `two_factor_code` (D4); `anonimizar()` en lugar de borrado físico (D5); ventana TOTP ±1 período;
  códigos de rescate hasheados uno a uno en JSON cifrado; secreto TOTP en `bcrypt`; throttle por
  usuario con sha1 del id.
- **Reglas consultadas que aplican a este spec:** `cabeceras-y-csp.md` (CSP del sitio vs panel),
  `middleware-del-panel.md` (exenciones, persistente en Livewire, `AcotarVidaDeSesion` 12 h),
  `policies.md` (barrera en el modelo, no en policy; un solo `Gate::before`),
  `proxies-y-limites-por-ip.md` (no `trustProxies(at: '*')`; IPs con `sha1` en limitadores),
  `sitio-publico.md` (sin sesión en `/sitio`; las pantallas del cliente van en `web`),
  `tests.md` (`Livewire::test()` deshabilita middleware; probar con `$this->postJson()`; probar
  efecto, no permiso; `travelTo()` en vez de `now()`).