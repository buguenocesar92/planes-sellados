# Decisión: ¿migrar atencionvecino y ferias-api-graneros a laravel-muni-mfa v1.25.2?

Fecha: 2026-11-17. Investigación de solo lectura. Nada editado ni commiteado.

**Base del análisis.** `origin/main` local: atencionvecino `555c303` (2026-11-16, PR #169) y ferias-api-graneros
`c6e1dc2` (2026-11-16, PR #82). Los dos `git fetch` fallaron (no se resolvía github.com desde git; `gh api` sí funcionó).
**Verificado** que producción corre exactamente esos commits: las imágenes `ghcr.io/...:555c303d…` y `:c6e1dc28…`
están en `docker ps` de las islas. Paquete: etiqueta `v1.25.2` de `/home/cesar/Dev/muni/laravel-muni-mfa`.

Leyenda: **[V]** verificado (código leído o consulta ejecutada) · **[I]** inferido.

---

## 1. atencionvecino

### Cómo funciona hoy [V]
- **Stack:** Laravel ^13, PHP ^8.4. **Sin Filament y sin Livewire** (ni en `composer.json` ni en `composer.lock`).
  Panel de funcionarios con controladores y Blade. `pragmarx/google2fa ^9.1` + `bacon/bacon-qr-code`.
- **Motor TOTP:** `app/Services/MfaService.php` envuelve Google2FA con los valores por defecto (SHA1, 6 dígitos, 30 s).
  Ventana ±1 (`:27`), secreto base32 de 32 caracteres (`:29`, `:35`), anti-replay por código en caché 180 s (`:61`).
  QR SVG local. Titular del otpauth = RUT; emisor `config('mfa.emisor')`.
- **Secreto:** `users.mfa_secreto` (TEXT, cast `encrypted` de Laravel → `Crypt::encryptString` con la APP_KEY) +
  `users.mfa_confirmado_en`. Migración `database/migrations/2026_08_31_100000_agregar_mfa_a_users_table.php`; el modelo
  oculta el secreto (`app/Models/User.php:72`) y lo castea (`:90`). `tieneMfaConfirmada()` en `:206`.
  (Antes existió `google2fa_secret`, borrado en `2026_08_10_114400_...`.)
- **Códigos de respaldo:** tabla `mfa_codigos_respaldo` (`user_id`, `codigo_hash` CHAR(64) = **SHA-256 sin sal**,
  `usado_en`) — `app/Services/CodigosRespaldoService.php:137`.
- **Flujo:** `MfaController` (enrolar → secreto pendiente en sesión `:61`, confirma y guarda `:86`; verificar `:111`;
  rescate `:159`); `CodigosRespaldoController` (mostrar/confirmar/regenerar con TOTP vigente/usar respaldo);
  `FrenoIntentosMfa` (tope por minuto y diario); `MarcaSesionVerificada` (marca `mfa.verificado_en` + regenera id).
- **Middleware:** `app/Http/Middleware/VerificarMfa.php`, agregado al grupo **`web`** completo
  (`bootstrap/app.php:74`): corta cuentas inactivas, sesiones «recordarme», compara `credenciales_cambiadas_en`
  con la hora de verificación (corte de sesiones propio) y manda a `mfa.verificar`/`mfa.enrolar`. Exentas: `logout`, `mfa.*`.
- **Rutas:** `routes/web.php:126-137` (`/mfa/enrolar|verificar|codigos|codigos/regenerar|respaldo`, con `auth`,
  `sin-cache`, `throttle:20,1`). Panel en `:139+`.
- **Pantallas:** Blade `resources/views/auth/mfa-{enrolar,verificar,codigos,regenerar,respaldo}.blade.php`.
- **Rescate/recuperación:** `usuarios:reiniciar-mfa {rut}` (`app/Console/Commands/ReiniciarMfaCommand.php:49`, borra
  secreto → reenrola), `CodigoDeRescateCommand` + `app/Support/RescateDelSegundoFactor.php` (código de un uso, rota
  contraseña y corta sesión). Auditoría en `auditoria_eventos` (`sesion.mfa_*`, `cuenta.mfa_*`).
- **Interruptor:** `config/mfa.php` (`MFA_ENABLED`, variable vacía = encendido).
- **Tests:** 15 archivos Feature dedicados, **97 casos** (MfaCodigoDeRescate 22, VerificarMfaMiddleware 12,
  MfaService 9, MfaEnrolamiento 7, MfaVerificacion 7, CodigosRespaldo* 25, frenos 10, Reiniciar 3, StrixMfaQr 2),
  más referencias en ~10 tests de sesión/recuperación de clave.

### Compatibilidad con el paquete v1.25.2 [V]
El paquete exige `filament/filament ^5.10`, `livewire/livewire ^4.0`, `laravel-muni-ui ^0.19–0.22`,
`laravel-muni-shared ^1.23`, `spatie/laravel-passkeys ^1.8`, `web-auth/webauthn-lib ^5.3.1`. Laravel 13 y
muni-shared 1.24 sí calzan; **Filament, Livewire y muni-ui no están**. Además el método TOTP del paquete usa
`Filament\Auth\MultiFactor\App\AppAuthentication`, cuyo `verifyCode(..., shouldPreventCodeReuse: true)` llama a
`Filament::auth()->user()` (necesita un panel Filament registrado) y el middleware `ExigirSegundoFactor` redirige con
`Filament::getLoginUrl()`. **Adoptar el paquete en atencionvecino = meter Filament + Livewire en un sistema
Blade**, lo que el CLAUDE.md global solo permite si César pide migrar el stack.

### Producción (conteos por tinker, sin secretos ni PII) [V]
| Dato | Valor |
|---|---|
| Cuentas | 32 (todas activas) |
| Con TOTP confirmado (`mfa_secreto` y `mfa_confirmado_en` no nulos) | **14** |
| Activas sin enrolar (nunca pasaron por el MFA) | 18 |
| Con códigos de respaldo vigentes | 14 |
| Cuentas que verificaron MFA en 30 días / eventos | **7** / 106 |
| Enrolamientos en 30 días | 0 |
| Respaldos usados / rescates emitidos / reinicios (histórico) | 0 / 0 / 2 |
| Roles | encargado_area 23, superadmin 3, director_departamento 3, apoyo 2, encargado 1 |
| Columna `app_authentication_secret` | no existe |

Solo funcionarios: los vecinos no tienen cuenta (ingresan requerimientos sin login). [V por roles; I sobre el portal]

### ¿Migrar secretos sin reinscripción? Sí, técnicamente [V]
- Ambos lados usan **pragmarx/google2fa** con SHA1 / 6 dígitos / 30 s. Filament genera 16 caracteres base32,
  atencionvecino 32; `verifyKey` acepta cualquier largo base32 válido, así que un secreto de 32 sirve igual
  (Filament 5.10.1, `AppAuthentication.php:132,173-181`; pragmarx 9.1.0 `Google2FA.php:21,28,35`).
- Ventana: Filament trae `codeWindow = 8` por defecto, pero el paquete lo fija en **1**
  (`MuniMfaServiceProvider.php:67`), igual que hoy.
- Cifrado: los dos usan el cast `encrypted` (`Crypt::encryptString`, APP_KEY de la app). Con la misma APP_KEY el
  texto cifrado se puede **copiar tal cual**: `UPDATE users SET app_authentication_secret = mfa_secreto WHERE
  mfa_confirmado_en IS NOT NULL` (migración de datos, sin descifrar). Más prudente: en PHP, por fila,
  `decryptString` → comprobar base32 → `saveAppAuthenticationSecret()`, sin imprimir nada.
- Prueba sin exponer secretos: test Pest que siembra un secreto conocido de prueba en `mfa_secreto`, corre la
  migración y verifica `Totp::verificar($u, $google2fa->getCurrentOtp($secreto))`; en producción, conteo antes/después
  (`whereNotNull('mfa_secreto')` = `whereNotNull('app_authentication_secret')` = 14) y un funcionario real
  entrando con su app de siempre.
- **No migrables:** los códigos de respaldo (SHA-256 sin sal vs `Hash::make` bcrypt en `mfa_recovery_codes`; un hash
  no se convierte). Los 14 tendrían que **regenerar sus códigos de respaldo** (no reinscribir el TOTP), o el paquete
  tendría que aceptar el formato legado. Tampoco el corte de sesiones: hoy es `credenciales_cambiadas_en`; el paquete
  pide `sesiones_validas_desde` (BIGINT µs).

### Costo y riesgo
- **Costo: GRANDE, ~8–10 tareas** [I]: (1) agregar Filament 5 + Livewire 4 + muni-ui + passkeys y un panel mínimo
  solo para auth (o reescribir el panel); (2) User `HasAppAuthentication`/`HasPasskeys`; (3) migraciones del paquete
  (TOTP, passkeys, recovery, sesiones_validas_desde + µs, respaldo) + migración de datos del secreto; (4) reemplazar
  `VerificarMfa` en grupo `web` (cubre también las rutas de `laravel-arcop-panel`) por `ExigirSegundoFactor` sin
  perder los cortes de inactivos/«recordarme»/cambio de clave; (5) rutas `login` vs login de Filament; (6) rescate y
  reinicio → comando del paquete; (7) CSP para el JS de passkeys; (8) reescribir/retirar ~97 tests; (9) a11y y
  capturas de las pantallas nuevas; (10) runbook. ~40 archivos tocados.
- **Riesgo para usuarios:** con migración de datos bien hecha, 0 reinscripciones de TOTP; 14 regeneran respaldos;
  las 18 sin enrolar enrolan igual que hoy. Riesgo real: introducir Filament/Livewire en un panel Blade estable con
  datos de vecinos, y una ventana donde el MFA quede mal montado sobre rutas ARCOP. Lo que se gana: passkeys y
  código por correo, que hoy no tiene.
- **Recomendación: NO MIGRAR ahora** (y probablemente nunca con este paquete tal cual). El TOTP propio es correcto,
  cifrado, auditado y con 97 tests; el costo es un cambio de stack. Si el objetivo es «MFA uniforme», la alternativa
  barata es portar al sistema solo lo que falte (p. ej. passkey) o extraer del paquete un núcleo sin Filament — eso
  es una decisión de diseño del paquete, no una migración.

---

## 2. ferias-api-graneros

### Cómo funciona hoy [V]
- **Stack:** Laravel ^13, PHP ^8.5, Filament ^5.10 (Livewire 4 vía Filament), muni-ui ^0.19, muni-shared ^1.24,
  Sanctum, spatie/activitylog. **Compatible con los `require` del paquete v1.25.2.**
- **Método único: código de 6 dígitos por correo** (no TOTP). No hay secreto persistente.
  `app/Livewire/VerificarMfa.php`: genera `random_int` (`:135`), guarda **huella HMAC-SHA256 con la APP_KEY**
  (`app/Support/HuellaMfa.php:27-35`, `'mfa:'.id.':'.codigo`) en `users.two_factor_code` + `two_factor_expires_at`
  (10 min, `:22`), envía `MfaCodeNotification`, `reenviar()` `:176`, `verificar()` `:226`, marca de sesión
  `auth.two_factor_verified` = id de cuenta (`:324`).
- **Middleware:** `app/Http/Middleware/TwoFactorAuthentication.php` (alias `mfa`, `bootstrap/app.php:160`; en
  `authMiddleware` del panel tras `sesion.acotada`, `AdminPanelProvider.php:242-251`; persistente en Livewire,
  `AppServiceProvider.php:408`). Deja pasar `FirebaseIdentity` (token Sanctum emitido solo si el ID token de Firebase
  trae segundo factor: `ApiAuthenticationController.php:48,145`). Exentas: `mfa.verify`, `logout`.
- **Rutas:** `/verificar-mfa` → `mfa.verify` (`routes/web.php:76-83`); rutas firmadas con `['auth','mfa',…]` (`:97`);
  API de formularios con `auth:sanctum` + `mfa` (`routes/ferias.php:544,563`).
- **Rescate:** `panel:codigo-de-rescate` (`app/Console/Commands/CodigoDeRescate.php` + `app/Support/RescateMfa.php`):
  rota contraseña, escribe `users.sesiones_validas_desde` (migración propia `2026_10_08_120000_…`, **TIMESTAMP**),
  `CerrarSesionesRevocadas` corta sesiones. Sin códigos de recuperación, sin TOTP, sin passkey.
- **Pantalla:** Livewire + Blade `resources/views/livewire/verificar-mfa.blade.php`.
- **Tests:** ~12 dedicados (`MfaEndurecido`, `MfaFuerzaBruta`, `MfaProtegeAcciones`, `MfaExenciones`,
  `MfaReenvioDeCodigo`, `MfaLimiteReenvio`, `MfaCodigoEnPantalla`, `MfaCorreoEnmascarado`, `CodigoMfaHasheado`,
  `RescateDelSegundoFactor`, `CodigoDeRescate`, `ApiExigeSegundoFactor`) más ~50 que lo tocan de paso.
- Nota: «solo trae del paquete la migración del corte de sesiones» — en realidad la migración es **propia** y en
  formato TIMESTAMP; la del paquete 1.24+ la pasa a BIGINT µs (`sesiones_validas_desde_en_microsegundos`). [V]

### Producción [V]
| Dato | Valor |
|---|---|
| Cuentas del panel | **2** (ambas `super_admin`) |
| Ingresaron en 30 días / ingresos | 2 / 14 |
| Códigos pendientes / no-huella | 0 / 0 |
| Corte de sesiones usado | 0 · tipo columna `timestamp` |
| Rescates (histórico) | 0 |
| `FirebaseIdentity` (API, Firebase; no usan el MFA web) | 5 |
| `app_authentication_secret` / tabla `passkeys` | no / no |

Los ciudadanos (feriantes) se autentican en Firebase, no en este panel: **no los toca la migración**. [V]

### ¿Migrar secretos? No hay secretos que migrar [V]
El método de hoy es correo con código efímero; el `Email` del paquete usa **la misma huella**
(`CodigoPendiente::huella`, `hash_hmac('sha256','mfa:'.id.':'.codigo, app.key)`), así que incluso un código en vuelo
sobreviviría. **Cero reinscripciones**; TOTP/passkey/recuperación serían altas nuevas y opcionales para 2 personas.

### Costo y riesgo
- **Costo: CHICO, ~4–5 tareas** [I]: (1) `composer require laravel-muni-mfa:^1.25.2` (repo vcs) + User
  `HasAppAuthentication`/`HasPasskeys`; (2) publicar migraciones (TOTP, passkeys, recovery, respaldo y
  **`sesiones_validas_desde_en_microsegundos`** para convertir la columna TIMESTAMP existente — no republicar la de
  creación); (3) borrar lo local (Livewire `VerificarMfa`+vista, `TwoFactorAuthentication`, `MfaCodeNotification`,
  `HuellaMfa`, `RescateMfa`, comando de rescate, alias `mfa`, persistent middleware, `config/mfa.php`, ruta
  `mfa.verify`) y poner `ExigirSegundoFactor` en `authMiddleware`; (4) **API Firebase**: activar
  `muni-mfa.eximir_tokens_personales=true` (cubre `FirebaseIdentity` con `HasApiTokens`) y adaptar el candado de
  rutas `api/` que exige el alias `mfa` (el alias lo registra el paquete con el mismo nombre); `redirectGuestsTo`
  `/admin/login`; CSP del panel para el JS de passkeys; (5) migrar/reescribir los ~12 tests y `ArranqueDeProduccion`
  (lee `mfa.*` → `muni-mfa.*`, muni-shared ≥1.23 ya lo reconoce). ~25–30 archivos.
- **Riesgo:** bajo para usuarios (2 cuentas, sin reinscripción). Riesgo técnico medio en un punto: que la exención de
  la API Sanctum/Firebase no quede igual y o bien se rompa la app de formularios, o bien la API quede sin exigencia.
  Ferias está en temporada (memoria del 6/9-nov: despliegues delicados, Firebase solo por workflow_dispatch).
- **Recomendación: MIGRAR, pero DESPUÉS** de la temporada/corte de ferias en curso (no antes de estabilizar las
  reglas de integración pendientes). Es barato, cierra la divergencia, da TOTP/passkey/recuperación a los 2
  administradores y no afecta a ciudadanos. Si César lo quiere ya, es el candidato correcto para «terminar las MFA».

---

## 3. Prerrequisitos de despliegue (ambos) [V salvo indicación]
- `APLICAR_MIGRACIONES=false` en los dos repos (variable de repo). Las migraciones del paquete exigen ponerla en
  `true` en el despliegue que las lleva (o aplicarlas a mano con el SQL publicado en `docs/migraciones/`).
- Secretos de repo: atencionvecino `COMPOSER_GH_TOKEN`, `RESPALDO_CLAVE`; ferias `COMPOSER_GH_TOKEN`. El paquete es
  privado (repo vcs `muni-graneros/laravel-muni-mfa`): **[I]** `COMPOSER_GH_TOKEN` probablemente ya lo lee, porque
  dispositivos-graneros usa el mismo nombre de secreto y consume el paquete; no se puede verificar sin leer el valor —
  confirmar con un build de CI antes del merge. Ferias no tiene `RESPALDO_CLAVE` (no aplica o falta; revisar runbook).
- `composer.json` de ferias debe sumar el repositorio vcs de `laravel-muni-mfa` (hoy tiene shared, ui, candados).
- Merge a `main` despliega (CI → imagen → compose); `mavis-main-gate` pide `AUTORIZAR_MAIN=1`.
- Respaldo de la base antes de la migración de datos (en atencionvecino, si algún día se hace, la copia
  `mfa_secreto → app_authentication_secret` debe ir sin borrar la columna vieja en el mismo despliegue).

## Resumen
| Sistema | Hoy | Cuentas afectadas | Secretos migrables | Costo | Riesgo | Recomendación |
|---|---|---|---|---|---|---|
| atencionvecino | TOTP propio (google2fa), Blade, sin Filament | 32 funcionarios; 14 con TOTP; 7 activos en 30 d | Sí (mismo algoritmo y cifrado); respaldos no (14 regeneran) | Grande, 8–10 tareas | Medio-alto (cambio de stack) | No migrar ahora |
| ferias-api-graneros | Código por correo propio, Filament 5 | 2 super_admin; ciudadanos no (Firebase) | No hay secretos; huella idéntica | Chico, 4–5 tareas | Bajo usuarios / medio API | Migrar después de la temporada |
