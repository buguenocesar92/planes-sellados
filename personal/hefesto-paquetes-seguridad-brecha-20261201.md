# Paquetes de seguridad de Hefesto: brecha frente a lo mejor del rubro (1-dic-2026)

Paquetes: `hefesto-laravel-acceso`, `hefesto-laravel-mfa` y `hefesto-laravel-candados`. Este documento es solo investigación y spec: no hay código, commits ni push.

**Método:**
- Un subagente por paquete, con lectura de código y archivo:línea, más uno de investigación externa (NIST, OWASP, W3C, Diario Oficial, documentación de productos, Packagist y context7).
- El detalle de cada ítem, con su evidencia completa, está en los Anexos A–D al final.

**Qué queda fuera (ya está en curso y no se repite aquí):**
- acceso: 0.2.1 (SSO) y 0.2.2 (ACC-01/02/03 y coexistencia).
- mfa: 0.3.0 (canales, TOTP, passkeys, UI de métodos), MFA-01/02 y la adopción en el núcleo.
- candados: H-01..H-08.
- Los tres: la migración a Filament 5.12.2.

El mfa se analizó contra el estado que dejará la 0.3.0, no contra el actual.

---

## 1. Resumen ejecutivo

**Dónde estamos.** Los tres paquetes ya hacen bien lo básico:
- La sesión se regenera al entrar y tras el 2.º factor.
- La enumeración de cuentas está cubierta por el `Timebox` de Filament.
- Los campos tienen `autocomplete` y permiten pegar.
- El OTP va hasheado, encolado y cifrado.
- La IP se guarda reducida a prefijo.
- La 0.3.0 de mfa trae TOTP con anti-reuso, passkeys con verificación de usuario y cookie `__Host-`.

**Lo que falta para estar «a nivel mundial»** (Auth0, Clerk, WorkOS, Keycloak, Kratos, NIST SP 800-63B-4 y OWASP ASVS 5.0) se concentra en seis frentes:

1. **Un defecto que la 0.3.0 está a punto de introducir.** El plan sellado `mfa-canales` T2a cambia los códigos de recuperación de Hefesto por los de muni:
   - Hefesto hoy: 256 bits y una sola búsqueda (`MfaRecoveryCodeManager.php:48,86`).
   - Muni: `Str::random(4).'-'.Str::random(4)`, unos 41 bits, con hasta 8 bcrypt por intento (`CodigosDeRecuperacion.php:19,43`).
   - NIST 800-63B-4 §4.2 exige al menos 64 bits.
   - **Hay que corregirlo antes de construir T2a.** Es el ítem n.º 1.
2. **Observabilidad y trazabilidad.**
   - acceso no emite eventos, ni siquiera el `Lockout` de Laravel (`Ingresar.php:166-176`). mfa solo emite `MetodoMfaAgregado`.
   - No hay rastro de auditoría exportable ni retención.
   - Es la base de los avisos, de la detección y de la Ley 21.719.
3. **Sesiones y reautenticación** (ASVS 7.5.1/7.5.2, NIST §5):
   - Falta la pantalla «tus sesiones / cerrar las demás».
   - Falta el «sudo» (reautenticación) antes de acciones sensibles.
   - Faltan los plazos AAL2 de NIST: 24 h de vida total y 1 h de inactividad. La marca de MFA no guarda la fecha.
4. **Contraseñas y fuerza bruta:**
   - No hay `Password::uncompromised()` (HIBP con k-anonimato) ni política NIST: 15/8 caracteres mínimo, 64 máximo, sin reglas de composición.
   - El bloqueo es solo por cuenta (5 intentos en 60 s), así que cualquiera puede dejar fuera a una administradora a propósito. Faltan cookies de dispositivo (OWASP) y suspender el método tras 100 fallos (NIST §3.2.2).
5. **candados no tiene ningún candado de seguridad de aplicación.** No revisa CSRF, `auth`, throttle, asignación masiva, cookies, cabeceras, subidas ni PII. Su valor diferencial frente a Psalm, Semgrep y Larastan es inspeccionar la **app arrancada**: rutas con su middleware real, configuración resuelta, policies, cabeceras servidas. El análisis de flujo de datos contaminados (taint) se integra desde Psalm o Semgrep, no se reescribe.
6. **Ejes transversales:**
   - i18n: hay cero `__()` en mfa y acceso, y no existe `lang/`.
   - WCAG 2.2 AA:
     - El enlace de recuperación del login tiene `tabindex="-1"`.
     - El campo de correo no usa `autocomplete="username"`.
     - El código se envía solo al sexto dígito.
     - Hay errores que no están asociados a su campo.
   - Documentación desalineada (el README de acceso contradice `config/acceso.php`).
   - Rendimiento: Telegram y WhatsApp se envían de forma síncrona, hasta 5 s, lo que daña el INP en Octane.

**Correcciones al encargo, verificadas en las fuentes oficiales:**
- **Ley 21.719 (VERIFICADO: Ley 21.855, BCN idNorma 1230520. Entra en vigencia el 15-oct-2027; hasta entonces rige la 19.628. Texto aprobado: «estamos preparados para la 21.719, que entra en vigencia el 15 de octubre de 2027»; nunca «ya rige»):** la Ley 21.855 (DO 23-nov-2026) postergó su entrada en vigencia del 1-dic-2026 al **15-oct-2027**. Hay margen, pero la auditoría y los derechos ARCOP deben estar listos antes de esa fecha.
- **NIST 800-63B-4 está en versión final (jul-2025):**
  - AAL2 se reautentica a las 24 h de vida o a 1 h de inactividad. Los valores 12 h / 15 min son de AAL3.
  - El límite es de 100 fallos **consecutivos** por autenticador, no «100 en 30 días».
  - El correo no es un canal válido fuera de banda (§3.1.3).
- **Fortify v1.44 ya trae passkeys** (`laravel/passkeys ^0.3`, todavía en 0.x). La 0.3.0 usa `spatie/laravel-passkeys`. No conviene cambiarlo ahora; queda anotado para revisarlo en la 0.5.0.
- **enlightn está abandonado** (repo archivado, última versión en abril de 2024). No se adopta.

**Decisiones de César que destraban más ítems:**
1. Llamada saliente a HIBP en el login o en el cambio de contraseña.
2. Plazo de retención de la auditoría de autenticación.
3. Pantallas nuevas: sesiones, «sudo», recuperación asistida y gracia de enrolamiento.
4. AAL por rol, y si el correo deja de servir como factor cuando la cuenta ya tiene passkey o TOTP.
5. Taint: Psalm (lo mantiene una sola persona) o Semgrep (reglas con licencia Commons Clause).
6. Si el inglés es parte del producto.

---

## 2. Tabla priorizada (los tres paquetes)

Columnas:
- **Pant.** = pantalla nueva; requiere la parada con César.
- **Alc.** = cambio de alcance; requiere a César.
- **Ya** = puede empezar sin César: no es pantalla ni cambio de alcance y no choca con un carril en curso. Puede llevar una condición de orden.

Ids: `ACC-Wnn`, `MFA-Wnn` y `CAN-Wnn` (Anexos A, B y C).

| # | Id | Mejora | Evidencia clave | Fuente externa | Impacto | Esf. | Pant. | Alc. | Versión | Ya |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | MFA-W01 | Códigos de recuperación de ≥64 bits y una sola búsqueda | plan `mfa-canales/plan.md:230,234`; muni `CodigosDeRecuperacion.php:19,43` | NIST 800-63B-4 §4.2 | Alto | S | no | no | 0.3.0 | **Enmienda del arquitecto a T2a antes de construir** (no César) |
| 2 | CAN-W01 | Rutas `web` que modifican datos sin CSRF y rutas no públicas sin `auth` (sobre las rutas registradas) | ausente en `src/` | ASVS 5 V8.2.1, V3 (CSRF) | Alto | M | no | no | candados 0.3.0 | **sí** |
| 3 | ACC-W01 + MFA-W09 | Eventos de dominio (`Lockout`, ingreso, cierre, 2FA superado o fallido, método suspendido) y métricas | `Ingresar.php:166-176`, `CierraLaSesion.php:19-26`; mfa solo emite `MetodoMfaAgregado` | ASVS 5 V16 (registro); eventos de Laravel 13 | Alto (base de 5 ítems) | S-M | no | no | acceso 0.3.0 / mfa 0.3.1 | sí, **después** de 0.2.2 y 0.3.0 |
| 4 | MFA-W11 + MFA-W16 | Suspender el método tras 100 fallos consecutivos; anti-reuso de TOTP en base de datos, no en caché | ventanas actuales ≈3.000 intentos/mes sobre TOTP | NIST §3.2.2 | Alto | S-M | no | no | mfa 0.3.1 | sí, **después** de 0.3.0 |
| 5 | ACC-W03 | Política de contraseña NIST (`Password::defaults`) + `uncompromised()` (HIBP) + candado | `grep "uncompromised\|Password::"` sin resultados | NIST §3.1.1.2; ASVS 6.2.1/6.2.5/6.2.12; Kratos y Clerk lo traen por defecto | Alto | S/M | no | **sí** (HIBP) | acceso 0.3.0 | la regla sí; HIBP espera a César |
| 6 | CAN-W02 | Throttle en rutas públicas POST y de autenticación | ausente | ASVS 6.3.1 | Alto | S-M | no | no | candados 0.3.0 | sí, después de H-04 |
| 7 | CAN-W03 + CAN-W04 | Asignación masiva por reflexión (`$guarded=[]`, `unguard`) y `Model::shouldBeStrict` fuera de producción | scaffold `AppServiceProvider.php:277` (solo lazy loading) | Semgrep `laravel-unsafe-validator`/mass-assignment | Medio-alto | S | no | no | candados 0.3.0 | **sí** |
| 8 | MFA-W02 + MFA-W03 + MFA-W04 | Marca de MFA con fecha (24 h / 1 h), step-up `hefesto-mfa.reciente:N`, AAL por rol o ruta, sin correo si hay factor fuerte | `PoliticaDeMfa` sin AAL | NIST §2.2.2, §5; ASVS 7.5.1; Keycloak ACR→LoA; Kratos `privileged_session_max_age` | Alto | M | no | **sí** | mfa 0.3.1 | no |
| 9 | ACC-W05 + ACC-W06 + ACC-W07 | Sesiones y dispositivos («cerrar las demás»), «sudo» antes de acciones sensibles, aviso de ingreso nuevo con «No fui yo» | `grep "logoutOtherDevices\|password.confirm"` sin resultados | ASVS 7.4.3/7.5.1/7.5.2; Clerk, Keycloak, Breezy | Alto | M | **sí** | **sí** | acceso 0.4.0 | no |
| 10 | ACC-W02 + ACC-W19 + MFA-W10 | Auditoría de autenticación exportable con retención; ARCOP (exportar y olvidar factores, sesiones y rastro) | no existe en develop; la rama `plan/` guarda la IP completa | Ley 21.719 arts. 3, 4, 11, 14 quinquies (vigente desde el 15-oct-2027, Ley 21.855, BCN idNorma 1230520) | Alto | M | no | **sí** (plazo) | acceso 0.3.0 / mfa 0.3.1 | no |
| 11 | ACC-W08 | Cookies de dispositivo contra el bloqueo dirigido + retroceso progresivo | `config/acceso.php:52-54`, `Ingresar.php:161-176` | OWASP «Slow Down Online Guessing / Device Cookies» | Alto | M | no | no | acceso 0.3.x | sí, **después** de ACC-01 |
| 12 | MFA-W08 + MFA-W17 | Avisos de rescate, dispositivo confiado o revocado, tope, códigos regenerados, quedan ≤2; borrar la marca al hacer `Logout` | sin listener de `Logout` | NIST §4.5/§4.6; ASVS 6.3.7 | Medio | S | no | no | mfa 0.3.1 | sí, **después** de 0.3.0 |
| 13 | CAN-W07 | Cabeceras de seguridad y CSP servidas de verdad (sin `unsafe-*` ni `*`) | amplía H-09 (no está en curso) | OWASP Secure Headers | Medio-alto | S-M | no | no | candados 0.3.0 | **sí** |
| 14 | CAN-W14 + CAN-W15 | Metacandado de herramientas conectadas (Larastan ≥8 con `env()` activo, `composer audit`, `abandoned: fail`) y presets de Pest expuestos | ausente | Larastan 3.x, Composer 2.9/2.10, Pest arch | Medio | S | no | no | candados 0.3.0 | **sí** |
| 15 | CAN-W06 (+ACC-W16) | Configuración resuelta como en producción: sesión `secure`, `http_only`, `same_site`, `lifetime`, debug apagado, rondas de hashing | `grep session.secure` sin resultados en ambos paquetes | ASVS V7; NIST §5 | Medio-alto | M | no | no | candados 0.4.0 | sí, después de H-04 |
| 16 | ACC-W10 + ACC-W09 | CSP con nonce en las vistas de acceso; mostrar el motivo del cierre de sesión | `layouts/seguridad.blade.php:28-35`, `verificar-mfa.blade.php:77-176`, `CierraLaSesion.php:26` | `Vite::cspNonce` | Medio | S | no | no | acceso 0.3.0 | sí, **después** de 0.2.2 |
| 17 | ACC-W11 + MFA-W14 | WCAG 2.2: `tabindex="-1"` en el enlace de recuperación, `autocomplete="username"`, sin autoenvío al sexto dígito, aviso antes de que venza el código, error asociado al campo, «Copiar clave» | vendor `Login.php:346`; MFA-07/08 | WCAG 2.1.1, 1.3.5, 3.3.8 (F109), 2.2.1, 4.1.3 | Medio | S | no | no | acceso 0.3.0 / mfa 0.3.1 | sí, **después** de ACC-01 y ui-metodos |
| 18 | MFA-W12 + MFA-W13 + ACC-W13 | Encolar Telegram y WhatsApp (hoy hasta 5 s síncronos), tope diario compartido entre canales, salud de la cola del OTP | plan de canales débiles; `CodigoDeAcceso.php:15-18` | Core Web Vitals (INP) | Medio | S-M | no | no | mfa 0.3.1 / acceso 0.3.x | sí, **después** de canales débiles |
| 19 | CAN-W08 + CAN-W09 | Pages, Widgets y Clusters de Filament sin `canAccess()`; propiedades públicas de Livewire con ids sin `#[Locked]` (riesgo de acceso a registros ajenos) | ausente | ASVS 8.2.2 | Medio-alto | M | no | no | candados 0.4.0 | sí, después de H-01 |
| 20 | CAN-W12 + CAN-W13 | PII o secretos en logs (`#[\SensitiveParameter]`); subidas sin tipos aceptados ni tamaño máximo | ausente | ASVS V16, V5; Ley 21.719 art. 14 quinquies | Medio | S-M | no | no | candados 0.4.0 | **sí** |
| 21 | MFA-W06 | Enrolamiento obligatorio con período de gracia | la oferta sale una vez y se puede saltar | Filament `isRequired`; Clerk | Medio-alto | M | **sí** | **sí** | mfa 0.3.1 | no |
| 22 | MFA-W07 + ACC-W04 | Recuperación de cuenta asistida (aprobación por otra persona, espera, avisos) y reset endurecido (cierre de sesiones + 2FA + aviso) | README:42 (fuera de alcance); hoy solo hay consola | NIST §4.2; ASVS 6.4.4 | Alto | L | **sí** | **sí** | 0.4.0 | no |
| 23 | MFA-W05 | Passkeys: sincronizadas o físicas, lista de modelos permitidos (attestation/AAGUID), `allowCredentials` | sin verificar en vendor (webauthn-lib no instalado) | NIST §3.1.7 (sincronizadas prohibidas en AAL3) | Medio | M | no | **sí** | mfa 0.4.0 | no |
| 24 | CAN-W05 | Taint integrado (Psalm + plugin-laravel 4.24 o Semgrep `p/laravel`) + candado que exige que corra | ausente | psalm.dev security analysis; semgrep-rules | Alto | M/L | no | **sí** | candados 0.4.0 | no |
| 25 | CAN-W11 + CAN-W10 + CAN-W16 + CAN-W19 | PII cifrada en reposo; Eloquent hacia Inertia sin Data class (regla PHPStan); `strictAuthorization()` obligatorio; niveles | — | Ley 21.719; regla del ecosistema | Medio-alto | M-L | no | **sí** | 0.4–0.5 | no |
| 26 | ACC-W12 + MFA-W15 | i18n es-CL + en | cero `__(`; `lang="es"` fijo en `layouts/seguridad.blade.php:18` | — | Medio | M-L | no | **sí** | 0.4.0 | no |
| 27 | ACC-W14 | «Reenviar código» y cuenta regresiva accesible | `VerificarMfa.php:80-82` | WCAG 2.2.1 | Medio | S | no | no | acceso 0.3.x | depende de la coexistencia (puede pasar a mfa) |
| 28 | ACC-W15 | Passkey como factor primario (sin contraseña, *conditional UI*) | ausente | NIST §3.1.7; Clerk, Kratos, Keycloak | Alto a mediano plazo | L | **sí** | **sí** | 0.5.0 | no |
| 29 | ACC-W18 | Riesgo adaptativo (señales que piden step-up o bloquean) | solo `vigilar_red`, todo o nada (`AcotarVidaDeSesion.php:78-80`) | Auth0 Adaptive MFA, WorkOS Radar, Okta ThreatInsight | Medio | L | no | **sí** (perfilamiento, Ley 21.719) | 0.5.0 | no |
| 30 | CAN-W17 + W18 + W20; ACC-W17; MFA-W18 | Ids de regla estables, excepciones con motivo y vencimiento, SARIF/JSON, tiempo en CI; docs alineadas y documento de cumplimiento NIST/ASVS | README:21,231-235 vs `config/acceso.php:89-90` | — | Medio | S-M | no | no | 0.3.x–0.5.0 | docs sí; SARIF después de H-01..H-08 |

---

## 3. Carriles propuestos (en orden)

**Prerrequisitos de higiene (los resuelve el arquitecto, no César):**
- **P1.** El checkout de `~/Dev/personal/hefesto-laravel-candados` está en `plan/hefesto-laravel-candados` con un commit sin publicar (`9cff533`: `LaBateriaSeEjecuta`, `composer.lock`). `origin/develop` no trae lock, y el plan H-01..H-03 da por hecho que el lock no está versionado. Hay que reconciliarlos antes de abrir carriles nuevos en candados.
- **P2.** acceso y mfa:
  - Los checkouts principales están desfasados respecto de develop y de la 0.3.0.
  - La rama `plan/hefesto-laravel-acceso` trae un `RegistroDeAccesos` que nunca llegó a develop y guarda la IP completa.
  - Todo carril nuevo debe partir en un worktree desde `origin/develop`, nunca desde el checkout.
- **P3.**
  - acceso 0.2.2 no tiene `plan.md`, solo la rama `feature/acceso-022-seguridad`.
  - candados H-04..H-08 tampoco: su alcance está solo en `siguientes.md`.
  - Mientras no estén sellados, no se puede descartar un choque en `Ingresar.php`, `VerificarMfa.php` ni en las vistas de acceso.

| Orden | Slug | Paquete | Ítems | Esf. | Ya sin César | Condición |
|---|---|---|---|---|---|---|
| 0 | `mfa-recuperacion-64bits` | mfa | MFA-W01 | S | **sí (urgente)** | Es una enmienda al carril sellado `mfa-canales` T2a. La decide su arquitecto como tarea explícita (re-sellado formal, no edición silenciosa). |
| 1 | `candados-rutas-csrf-auth` | candados | CAN-W01 | M | **sí** | Ninguna |
| 2 | `candados-modelos-estrictos` | candados | CAN-W03, CAN-W04 | S | **sí** | Ninguna |
| 3 | `candados-cabeceras-csp` | candados | CAN-W07 | S-M | **sí** | Ninguna (H-09 no está en curso) |
| 4 | `candados-metacandado-herramientas` | candados | CAN-W14, CAN-W15 | S | **sí** | Ninguna |
| 5 | `candados-logs-subidas` | candados | CAN-W12, CAN-W13 | S-M | **sí** | Ninguna |
| 6 | `candados-throttle-config-prod` | candados | CAN-W02, CAN-W06 (+ACC-W16) | M | sí | Después de H-04 (misma técnica que ProxiesDeConfianza) |
| 7 | `candados-filament-livewire-authz` | candados | CAN-W08, CAN-W09 | M | sí | Después de H-01 |
| 8 | `mfa-eventos-avisos-intentos` | mfa | MFA-W09, W08, W17, W11, W16 | M | sí | Partir de la 0.3.0 integrada en develop |
| 9 | `mfa-canales-cola-tope` | mfa | MFA-W12, W13 | S-M | sí | Después de `mfa-canales-debiles` |
| 10 | `mfa-a11y-codigo` | mfa | MFA-W14 | S | sí | Después de `mfa-ui-metodos` |
| 11 | `acceso-eventos-csp-a11y` | acceso | ACC-W01, W09, W10, W11, W17 | S-M | sí | Después de la 0.2.2 integrada (toca `Ingresar.php`, igual que ACC-01) |
| 12 | `acceso-contrasena-nist` | acceso | ACC-W03 (regla, sin HIBP) | S | sí | Después de 0.2.2; HIBP queda detrás de un flag apagado hasta que decida César |
| 13 | `acceso-bloqueo-dispositivo` | acceso | ACC-W08, W13 | M | sí | Después de ACC-01 |
| 14 | `mfa-aal-reautenticacion` | mfa | MFA-W02, W03, W04 | M | **no**: AAL por rol, correo como factor | — |
| 15 | `auth-auditoria-arcop` | acceso + mfa | ACC-W02, W19, MFA-W10 | M | **no**: plazo de retención y destino de la rama `plan/` | Depende de 8 y 11. Antes del 15-oct-2027 (Ley 21.855, BCN idNorma 1230520) |
| 16 | `acceso-sesiones-sudo-avisos` | acceso | ACC-W05, W06, W07 | M-L | **no**: pantallas nuevas | Depende de 11 |
| 17 | `mfa-enrolamiento-gracia` | mfa | MFA-W06 | M | **no**: pantalla y política | — |
| 18 | `auth-recuperacion-asistida` | acceso + mfa | ACC-W04, MFA-W07 | L | **no**: pantalla y alcance | Depende de 15 |
| 19 | `candados-taint` | candados | CAN-W05 | M-L | **no**: Psalm o Semgrep | — |
| 20 | `candados-politica-datos` | candados | CAN-W11, W10, W16, W19 | M-L | **no** | — |
| 21 | `auth-i18n-en` | acceso + mfa | ACC-W12, MFA-W15 | L | **no**: ¿el inglés es parte del producto? | Después de 11 (todas las vistas) |
| 22 | `mfa-passkeys-politica` | mfa | MFA-W05 | M | **no** | — |
| 23 | `acceso-passkey-primario` | acceso + mfa | ACC-W15 (+ revisar `laravel/passkeys` frente a spatie) | L | **no** | 0.5.0 |
| 24 | `acceso-riesgo-adaptativo` | acceso | ACC-W18 | L | **no**: perfilamiento | Depende de 8, 11 y 13 |
| 25 | `candados-sarif-reglas-docs` | candados | CAN-W17, W18, W20 | M | sí | Después de H-01..H-08 (toca todos los mensajes) |

**Pueden arrancar hoy, sin César y sin esperar a otro carril:** 0 (como enmienda), 1, 2, 3, 4 y 5. Los seis están en candados, salvo el 0.

**Sin César, pero esperan a que se integre un carril en curso:** 6–13 y 25.

**Requieren a César:** 14–24.

---

## 4. Riesgos y avisos

- **MFA-W01 es un riesgo de seguridad real y próximo:** si T2a se construye tal como está sellado, Hefesto pierde fuerza en los códigos de recuperación.
  - La regla «no rebatir al revisor editando el plan» no aplica aquí. Es un defecto del plan, y su arquitecto debe re-sellarlo con la tarea añadida.
  - Muni recibe el arreglo en el portado de vuelta, desde una sesión municipal; datos y credenciales nunca cruzan.
- **HIBP (ACC-W03):** envía al exterior los primeros 5 caracteres del SHA-1 de la contraseña (k-anonimato). Es una salida de red desde el servidor hacia un host fijo, no elegido por el cliente.
  - Bajo la Ley 21.719 es un tratamiento con proveedor externo y hay que declararlo.
  - Por eso queda detrás de un flag hasta que decida César.
- **Riesgo adaptativo (ACC-W18) y geolocalización por IP (ACC-W07):** son perfilamiento de personas. Requieren una base de licitud explícita y minimización.
- **Psalm** lo mantiene una sola persona. **Semgrep** distribuye sus reglas con licencia Commons Clause (más LGPL): revisarla antes de copiar reglas al paquete (Ley 17.336).
- **El gemelo `laravel-muni-candados`** necesita el mismo análisis desde una sesión municipal. Este informe no lo cubre ni debe usarse allá sin esa sesión.
- **Sin verificar:**
  - Propiedades de webauthn-lib 5.x (MFA-W05).
  - Políticas adaptativas de Okta.
  - Chequeo HIBP nativo de Keycloak.
  - «Active devices» de Clerk en su documentación oficial.
  - Comportamiento de Filament 5.12.x en W09 y W11 (el vendor leído es 5.10.1). Hay que confirmarlo en el navegador antes de planificar.

---


## Anexo A — hefesto-laravel-acceso (detalle)

### Brecha «a nivel mundial» — hefesto/laravel-acceso (1-dic-2026)

**Base analizada:** `origin/develop` @ `93df29d` (release 0.2.0), extraída con `git archive` (solo lectura). El checkout local
`~/Dev/personal/hefesto-laravel-acceso` está en `plan/hefesto-laravel-acceso` (26-oct), **detrás** de develop y con un intento
de auditoría que nunca llegó a develop (`src/Auditoria/RegistroDeAccesos.php`, commit `81f0679`). Las líneas citadas son de develop salvo
que diga «rama plan».
**Stack real (composer.json de develop):** PHP ^8.4, `illuminate/*` ^13.0, `filament/filament` ^5.12.2, `livewire/livewire` ^4.4.8.
En develop **no** está `spatie/laravel-activitylog` (sí en la rama plan). No hay `CLAUDE.md` en el repo.
Vendor instalado en el checkout: Filament 5.10.1, Laravel 13.38.0 (lo usé solo para leer la API de Filament/Laravel).

**Excluido (en curso, solo dependencia):** 0.2.1 SSO-MFA (`~/ai-worktrees/hefesto-laravel-acceso-sso-mfa`), 0.2.2 ACC-01/02/03 + coexistencia
con `hefesto-laravel-mfa` (worktree `-022`, sin plan escrito todavía: solo la rama `feature/acceso-022-seguridad` y `siguientes.md` del carril SSO),
migración Filament 5.12.2 (ya en 0.2.0) y toda la auditoría del 1-dic (ACC-01..07 + «Por confirmar»: comodines en exentos, TrustProxies,
aviso de privacidad de la cookie del correo). MFA (TOTP, passkeys como 2.º factor, canales, códigos de recuperación, dispositivos de confianza,
`MfaStepUp`) es de `hefesto-laravel-mfa`.

**Lo que ya está a nivel mundial (verificado por lectura):** regeneración de sesión al entrar (Filament `Login.php:177`) y al completar el
2.º factor (`VerificarMfa.php:163`); `invalidate()`+`regenerateToken()` en cierres forzados (`CierraLaSesion.php:21-24`); cookie de recordar
neutralizada; enumeración por tiempo cubierta por el `Timebox` de Filament (vendor `Auth/Pages/Login.php:85-112`) y llave de cuenta
independiente de la existencia; `autocomplete="current-password"` (vendor `Login.php:349`) y `one-time-code` + «puedes pegar»
(`verificar-mfa.blade.php:41,49`); OTP hasheado, en cola y cifrado; red minimizada a prefijo (`PrefijoDeRed`).

**Fuentes:** NIST SP 800-63B-4 (§3.1.1 contraseñas, §3.2.2 limitación de intentos, §2.x reautenticación/timeouts por AAL, §4 gestión del
autenticador/recuperación); OWASP ASVS 5.0 cap. V6 (autenticación) y V7 (sesión); OWASP Cheat Sheets «Authentication», «Session Management»,
«Forgot Password», «Credential Stuffing Prevention» y el artículo OWASP «Slow Down Online Guessing Attacks with Device Cookies»; docs de
Laravel 13 (Validation › Password rule `uncompromised()`, Authentication › «Invalidating Sessions on Other Devices» `logoutOtherDevices`,
«Password Confirmation» `password.confirm`, Events `Lockout`); WCAG 2.2 (SC 3.3.8, 1.3.5, 2.1.1, 4.1.3); Ley 21.719. **No re-verifiqué
en línea** los números exactos de requisito ASVS 5.0 ni los timeouts por AAL de 800-63B-4: los cito por capítulo/sección; confirmar antes
de pegarlos en un spec.

---

#### Ítems (ordenados por prioridad)

##### ACC-W01 — Eventos de dominio propios + `Lockout` de Laravel (base de toda la observabilidad)
- **Evidencia:** develop no emite ningún evento: `grep -rnE "event\(|Event::|Lockout|dispatch\(" src` solo devuelve `$this->dispatch('mfa-fallido')`
  (evento de navegador, `VerificarMfa.php:122,140,182`). El bloqueo de `Ingresar::puedeSeguirIntentando` (`Ingresar.php:166-176`) no dispara
  `Illuminate\Auth\Events\Lockout`; los cierres de `CierraLaSesion::cerrar` (`:19-26`) y el código emitido/verificado/agotado tampoco.
- **Fuente:** ASVS 5.0 V6/V7 y cap. de registro de seguridad (eventos de auth registrables); Laravel Events (`Lockout`); Fortify/Breeze disparan `Lockout`.
- **Propuesta:** `AccesoBloqueado{cuenta|origen}`, `SesionCerradaPorPolitica{motivo}`, `CodigoEmitido`, `CodigoRechazado`, `SegundoFactorCompletado`, `TopeDeEnviosAlcanzado`
  + `Lockout` estándar. Sin PII en el payload (llave hasheada, id de cuenta).
- **Impacto:** alto (sin esto W02, W07, W08, W13 no tienen de dónde colgarse). **Esfuerzo:** S. **Pantalla:** no. **César:** no.
- **Choca:** 0.2.2 toca `Ingresar.php` (ACC-01): hacerlo después o en la misma rama. **Versión:** 0.3.0.

##### ACC-W02 — Rastro de auditoría de autenticación exportable, con retención (Ley 21.719)
- **Evidencia:** ausente en develop (`grep -rn "activity\|activitylog" src composer.json` sin resultados). El intento de la rama plan
  (`src/Auditoria/RegistroDeAccesos.php`, `81f0679`) quedó huérfano y es débil: guarda la **IP completa** (`Ingresar.php` rama plan,
  `'origen' => (string) request()->ip()`) pese a que su docblock promete contexto reducido, vuelve `activitylog` obligatorio y lanza
  `RuntimeException` en `register()` si falta, y no cubre 2.º factor, salidas ni retención.
- **Fuente:** Ley 21.719 (trazabilidad, minimización, plazo de conservación, derechos ARCOP); ASVS 5.0 (registro de eventos de autenticación sin secretos);
  Auth0/Okta/WorkOS ofrecen «audit log» con exportación y streaming.
- **Propuesta:** listener opcional sobre W01 → `activitylog` si está instalado (como hace `hefesto-laravel-mfa` `Support/Auditoria::disponible()`), IP como
  prefijo o HMAC con clave rotada, UA reducido a familia; `acceso:purgar-rastro --dias=N` programable; export por cuenta (ARCOP acceso) y
  supresión/seudonimización al borrar la cuenta.
- **Impacto:** alto (obligación legal y forense; hoy no se puede responder «¿quién entró y cuándo?» desde el paquete). **Esfuerzo:** M.
  **Pantalla:** no (export por comando/API; la vista la da cada panel). **César:** sí — decidir plazo de retención y si se reflota o se
  descarta la rama plan. **Choca:** no (después de W01). **Versión:** 0.3.0.

##### ACC-W03 — Política de contraseña NIST como regla exportada + verificación contra filtradas (HIBP k-anonymity) + candado
- **Evidencia:** ausente: `grep -rnE "uncompromised|Password::|Rules\\\\Password|pwned" src config` sin resultados. El paquete no
  fija reglas porque no trae registro/cambio de contraseña (README «Qué NO hace»), pero los paneles que activan `->passwordReset()` o
  `->profile()` de Filament usan las reglas de Filament/`Password::defaults()` sin que ningún candado lo compruebe.
- **Fuente:** NIST 800-63B-4 §3.1.1.2 (mín. 15 si la contraseña es factor único / 8 con MFA, máx. ≥ 64, sin reglas de composición,
  sin rotación periódica, comparar contra lista de comprometidas); Laravel Validation › `Password::min()->max()->uncompromised()`
  (vendor `Rules/Password.php:235,246,259`); Auth0 «Breached Password Detection», Clerk e Okta lo traen.
- **Propuesta:** `Acceso::reglaDeContrasena()` / `Password::defaults()` en el provider (opt-out): `min(8)` con MFA obligatoria, `min(15)` si
  `mfa.activa=false`, `max(128)`, `uncompromised()`, sin `mixedCase/symbols`. Candado `contrasenasConPoliticaNist()` que valida el formulario de
  reset/perfil del panel. Opcional: chequeo k-anonymity en el login exitoso (encolado) que marca «debe cambiarla». Avisar del límite de 72 bytes
  de bcrypt con contraseñas largas multibyte (no verifiqué si Laravel 13 lo valida; comprobar).
- **Impacto:** alto (contraseñas filtradas son el vector n.º 1 de credential stuffing). **Esfuerzo:** S (regla+candado) / M (chequeo en login).
  **Pantalla:** no. **César:** sí — el chequeo en login hace una llamada saliente a api.pwnedpasswords.com (solo 5 hex del SHA-1; igual es
  tercero externo → decidir y anotar base de licitud). **Choca:** no. **Versión:** 0.3.0 (regla+candado), 0.3.x (en login).

##### ACC-W04 — Recuperación de cuenta endurecida (cuando el panel usa `passwordReset()` de Filament)
- **Evidencia:** README:42 «No trae … la recuperación de contraseña»; el 2.º factor por correo llega al mismo buzón que el enlace de reset
  (`VerificarMfa.php:24-29`, README:228-230): con reset + OTP por correo, el buzón es **factor único**. No hay candado que pruebe que tras un
  reset (a) se cierran las demás sesiones, (b) se sigue exigiendo el 2.º factor, (c) se notifica a la persona, (d) el pedido tiene tope y
  respuesta genérica.
- **Fuente:** NIST 800-63B-4 §4 (recuperación no debe rebajar el AAL; notificar eventos de la cuenta); OWASP Forgot Password Cheat Sheet;
  ASVS 5.0 V6 (recuperación sin bypass del MFA).
- **Propuesta:** candados `recuperacionNoSaltaElSegundoFactor()`, `resetCierraOtrasSesiones()`, `resetResponderGenerico()`; listener sobre
  `PasswordReset` que invalida sesiones (vía `AuthenticateSession`/hash) y envía aviso. Si la cuenta tiene TOTP/passkey (mfa 0.3.0), el reset
  exige ese factor, no el correo.
- **Impacto:** alto. **Esfuerzo:** M. **Pantalla:** no. **César:** sí — amplía el alcance declarado en README («Qué NO hace»). **Choca:**
  frontera con mfa 0.3.0 (qué factor exige el reset). **Versión:** 0.4.0.

##### ACC-W05 — Listar y cerrar sesiones / dispositivos («Cerrar las demás sesiones»)
- **Evidencia:** ausente: `grep -rnE "logoutOtherDevices|otras sesiones|sessions" src` solo encuentra comentarios sobre `AuthenticateSession`
  (`HefestoAcceso.php:20`, `CandadosDeAcceso.php:412-421`). Nadie puede ver ni revocar una sesión robada salvo cambiando la contraseña.
- **Fuente:** Laravel Authentication › «Invalidating Sessions on Other Devices» (`Auth::logoutOtherDevices`, requiere `AuthenticateSession`,
  que el panel ya tiene); Jetstream «Browser Sessions», Filament Breezy, Clerk/Auth0/Okta «active sessions»; ASVS 5.0 V7 (ver y terminar sesiones activas).
- **Propuesta:** componente Livewire/página Filament «Sesiones activas» (driver `database`: dispositivo por familia de UA, prefijo de red, última actividad) con
  «cerrar esta» y «cerrar todas las demás» (pide contraseña → W06). Degradar a solo «cerrar las demás» con otros drivers.
- **Impacto:** alto. **Esfuerzo:** M. **Pantalla:** sí. **César:** sí (pantalla nueva; implica guardar UA/IP en `sessions` → retención Ley 21.719).
  **Choca:** frontera con «dispositivos de confianza» de mfa (`DispositivosMfa`): una sola pantalla de «seguridad de la cuenta» o dos enlazadas. **Versión:** 0.4.0.

##### ACC-W06 — Reautenticación (modo «sudo») antes de acciones sensibles
- **Evidencia:** ausente: `grep -rnE "password\.confirm|RequirePassword|reautentic" src` sin resultados; Filament 5 no trae confirmación de
  contraseña por acción (solo `EditProfile` pide la actual). `MfaStepUp` de mfa es «dos canales al entrar», no reautenticación por acción.
- **Fuente:** NIST 800-63B-4 (reautenticación por AAL y antes de operaciones sensibles); ASVS 5.0 V6/V7 (reautenticar antes de cambiar
  credenciales/datos de recuperación); Laravel `password.confirm` + `auth.password_timeout`; GitHub/WorkOS «sudo mode».
- **Propuesta:** middleware `acceso.reconfirmar` + trait para `Action` de Filament (`->requiereReconfirmar()`), ventana configurable
  (p. ej. 15 min), con contraseña o con el factor fuerte vía contrato que implemente mfa.
- **Impacto:** alto (una sesión robada no puede cambiar correo, contraseña, roles ni exportar datos). **Esfuerzo:** M. **Pantalla:** sí (modal).
  **César:** sí (qué acciones son sensibles es política por sistema). **Choca:** frontera mfa 0.3.0 (re-desafío del factor). **Versión:** 0.4.0.

##### ACC-W07 — Aviso de ingreso desde dispositivo nuevo, con «No fui yo» que revoca
- **Evidencia:** ausente. Hoy el único aviso es el propio correo del OTP (`CodigoDeAcceso.php:53,62`), que deja de llegar si el sistema usa TOTP,
  passkey o dispositivo de confianza (mfa), y su «avisa a quien administra» no ofrece acción.
- **Fuente:** NIST 800-63B-4 §4 (notificar eventos relevantes de la cuenta); Auth0/Clerk/Okta «new device sign-in notification».
- **Propuesta:** cookie de dispositivo firmada (la misma de W08) → si es nuevo, notificación encolada con fecha, familia de UA y región gruesa, y enlace
  firmado de un solo uso «No fui yo» que cierra todas las sesiones y fuerza cambio de contraseña.
- **Impacto:** medio-alto. **Esfuerzo:** M. **Pantalla:** no (correo + página de confirmación mínima). **César:** sí (geolocalización de IP = dato
  derivado; decidir si se muestra región). **Choca:** depende de W01, W05. **Versión:** 0.4.0.

##### ACC-W08 — Cookies de dispositivo contra el bloqueo dirigido + retroceso progresivo
- **Evidencia:** `Ingresar.php:161-176` + `config/acceso.php:52-54`: 5 fallos/60 s por cuenta bloquean a **cualquiera**, también a la dueña: con 5
  peticiones por minuto un tercero deja fuera indefinidamente a una administradora conocida (DoS dirigido). Ventana fija, sin crecimiento. (El tope
  diario de ACC-01 baja el ritmo de adivinación pero agrava este DoS.)
- **Fuente:** OWASP «Slow Down Online Guessing Attacks with Device Cookies»; OWASP Credential Stuffing Prevention; NIST 800-63B-4 §3.2.2 (limitar
  intentos sin habilitar DoS; alternativas basadas en riesgo).
- **Propuesta:** cookie firmada por (cuenta, dispositivo) emitida tras un acceso exitoso; con cookie válida el intento usa un cupo propio y no
  cae en el bloqueo de la cuenta. Ventana creciente (1, 5, 15, 60 min) en el cupo «sin dispositivo».
- **Impacto:** alto (disponibilidad del panel de administración). **Esfuerzo:** M. **Pantalla:** no. **César:** no (es endurecimiento; avisar que
  añade una cookie más → aviso de privacidad). **Choca:** **sí, ACC-01 (0.2.2)**: hacer después, sobre el «hit primero». **Versión:** 0.3.x.

##### ACC-W09 — El motivo del cierre de sesión nunca se muestra
- **Evidencia:** `CierraLaSesion.php:26` hace `->with('status', $aviso)` («Tu sesión superó las N horas…», «…se usó desde otra red», `AcotarVidaDeSesion.php:75,79`;
  `RechazarSesionRecordada::AVISO`), pero ni `Ingresar` ni la vista de login de Filament leen `status` (`grep -rn "status" vendor/filament/filament/src/Auth
  vendor/filament/filament/resources/views/auth` sin resultados). La persona ve el formulario vacío sin saber por qué la sacaron.
- **Fuente:** WCAG 2.2 SC 4.1.3 (mensajes de estado) y 3.3.1; ASVS V7 (informar terminación de sesión).
- **Propuesta:** `Ingresar::mount()` lee `session('status')` y lo envía como `Notification` persistente o lo pinta en la cabecera con `role="status"`; test.
- **Impacto:** medio (soporte y confianza; hoy parece un fallo). **Esfuerzo:** S. **Pantalla:** no. **César:** no. **Choca:** no. **Versión:** 0.3.0.
  (Por lectura; no lo vi en navegador.)

##### ACC-W10 — CSP: `<script>` y `<style>` en línea sin nonce
- **Evidencia:** `layouts/seguridad.blade.php:28-35` (script de tema) y `:38-…` (style), `verificar-mfa.blade.php:77-176` (style en el cuerpo): sin
  `nonce` (`grep -rn "nonce\|Vite::" resources` sin resultados). Un sistema con CSP estricta (`script-src 'nonce-…'`) rompe la pantalla del
  código o tiene que abrir `'unsafe-inline'`.
- **Fuente:** ASVS 5.0 (capítulo de seguridad del frontend/CSP); Laravel `Vite::useCspNonce()` / `Vite::cspNonce()`.
- **Propuesta:** `nonce="{{ Vite::cspNonce() }}"` cuando exista, o mover el CSS a un archivo servido por el paquete; candado que renderiza la vista con una CSP estricta.
- **Impacto:** medio (bloquea adoptar CSP estricta en todo el ecosistema). **Esfuerzo:** S. **Pantalla:** no. **César:** no. **Choca:** no. **Versión:** 0.3.0.

##### ACC-W11 — Accesibilidad del login (WCAG 2.2 AA): enlace de recuperación fuera del teclado y propósito del correo
- **Evidencia:** `Ingresar` hereda los campos de Filament sin tocarlos. En vendor `Auth/Pages/Login.php:346` el enlace «¿Olvidaste tu contraseña?» va con
  `tabindex="-1"` → inalcanzable con teclado cuando el panel activa `passwordReset()` (SC 2.1.1). El correo usa `->autocomplete()` (`:338`, valor
  genérico `true`), no `username`/`email` (SC 1.3.5) ni `webauthn` (necesario para W15). `revealable` depende de cada panel. Sin candado de
  accesibilidad del formulario (las baterías no comprueban atributos).
- **Fuente:** WCAG 2.2 SC 2.1.1, 1.3.5, 3.3.8 (Autenticación accesible: permitir gestores de contraseñas y pegar); Decreto 1/2015 para muni si se reutiliza.
- **Propuesta:** sobrescribir `getEmailFormComponent()` (`autocomplete="username"`) y `getPasswordFormComponent()` (enlace con foco, `revealable(true)`);
  caso en `CandadosDeAcceso` que verifica `autocomplete`, ausencia de `onpaste`/`tabindex=-1` y `role="alert"` en errores.
- **Impacto:** medio. **Esfuerzo:** S. **Pantalla:** no. **César:** no. **Choca:** toca `Ingresar.php` como ACC-01 (0.2.2): secuenciar. **Versión:** 0.3.0.
  (Por lectura de vendor 5.10.1; confirmar en 5.12.2 y en navegador.)

##### ACC-W12 — Internacionalización: `lang/` es (es-CL) + en
- **Evidencia:** ausente: no existe `lang/`; `grep -rnE "__\(|trans\(|@lang" src resources` sin resultados. Todo el texto está fijo en español
  (`AcotarVidaDeSesion.php:75,79`, `RechazarSesionRecordada::AVISO`, `VerificarMfa.php:121,139,178,257`, `CodigoDeAcceso.php:51-62`, vistas) y
  `layouts/seguridad.blade.php:18` fija `lang="es"`.
- **Fuente:** Laravel Localization (`loadTranslationsFrom`, namespaces de paquete); WCAG 3.1.1 (idioma de la página correcto). Todos los competidores
  (Breezy, Clerk, Auth0) son multilenguaje.
- **Propuesta:** `lang/es/acceso.php` (es-CL como base, tuteo actual), `lang/en/acceso.php`, `loadTranslationsFrom(…, 'hefesto-acceso')`,
  `lang="{{ str_replace('_','-',app()->getLocale()) }}"`, correo con `->locale()` de la cuenta (`HasLocalePreference`).
- **Impacto:** medio (bloquea vender Hefesto fuera de Chile; hoy un panel en inglés muestra la pantalla del código en español). **Esfuerzo:** M.
  **Pantalla:** no. **César:** sí (¿en es parte del producto?). **Choca:** coexistencia 0.2.2: si acceso delega el 2.º factor a mfa, traducir solo login/sesión. **Versión:** 0.3.x.

##### ACC-W13 — Disponibilidad del OTP por correo: «worker caído = nadie entra»
- **Evidencia:** `CodigoDeAcceso.php:15-18` lo asume («con el worker caído no entra nadie»); va a la cola por omisión sin cola dedicada ni prioridad,
  sin señal si el envío falla (`failed()` no implementado) y sin métrica de latencia. README:231-234 además dice que «el código viaja en claro en el
  payload», ya falso desde 0.2.0 (ver W17).
- **Fuente:** ASVS 5.0 (disponibilidad de los mecanismos de autenticación); Laravel Queues (`onQueue`, `failed()`), Horizon (colas con prioridad).
- **Propuesta:** `->onQueue(config('acceso.mfa.cola','acceso'))`, `afterCommit()`, `failed()` que emite evento (W01) y alerta; candado/health check
  `acceso:salud` que verifica que hay worker para esa cola; métrica tiempo emisión→verificación.
- **Impacto:** medio (un incidente de cola deja sin panel a toda la organización). **Esfuerzo:** S. **Pantalla:** no. **César:** no.
  **Choca:** coexistencia 0.2.2 (si el 2.º factor pasa a mfa, va allá). **Versión:** 0.3.x.

##### ACC-W14 — Pantalla del código: «Reenviar código» y cuenta regresiva accesible
- **Evidencia:** no hay acción de reenvío en la vista (`verificar-mfa.blade.php:24-75`); `mount()` solo emite si el código **venció**
  (`VerificarMfa.php:80-82`), así que si el correo se perdió, recargar no reenvía y la persona espera hasta 10 min. El vencimiento solo se dice en texto
  estático (`:21`).
- **Fuente:** WCAG 2.2 SC 2.2.1 (límites de tiempo ajustables / aviso), 4.1.3; patrón de Clerk/Auth0 (reenviar con enfriamiento).
- **Propuesta:** botón «Reenviar código» con enfriamiento (reusa `mfa-envio:{id}`), región `aria-live="polite"` con el tiempo restante, invalidar el código anterior al reenviar.
- **Impacto:** medio (UX y soporte). **Esfuerzo:** S. **Pantalla:** no (misma pantalla). **César:** no.
  **Choca:** **sí, coexistencia 0.2.2**: si se decide que acceso delega la pantalla a mfa, este ítem va a mfa o se descarta. **Versión:** 0.3.x (condicional).

##### ACC-W15 — Passkey como factor primario (ingreso sin contraseña, «conditional UI»)
- **Evidencia:** ausente en acceso (`grep -rni "passkey\|webauthn" src` sin resultados). mfa 0.3.0 trae passkeys como **segundo** factor; el ingreso
  sin contraseña necesita que `Ingresar` ofrezca la passkey en el campo de correo (`autocomplete="username webauthn"`) y que el middleware `mfa`
  reconozca que una passkey con verificación de usuario ya es multifactor (AAL2) y no pida el código.
- **Fuente:** NIST 800-63B-4 (autenticadores criptográficos multifactor / *syncable authenticators*, AAL2); WebAuthn L3 (conditional mediation); Clerk,
  Auth0, Okta y WorkOS ofrecen passkey-first.
- **Propuesta:** contrato `AutenticaSinContrasena` que implementa mfa; `Ingresar` muestra el botón/autocompletado; marca de sesión «aal2» atada a la cuenta.
- **Impacto:** alto a mediano plazo (resistente a phishing; elimina el problema de contraseñas). **Esfuerzo:** L. **Pantalla:** sí (variante del login).
  **César:** sí (decisión de producto y de frontera entre paquetes). **Choca:** mfa 0.3.0 y coexistencia 0.2.2. **Versión:** 0.5.0.

##### ACC-W16 — Perfil de sesión NIST/ASVS como candado de configuración
- **Evidencia:** el paquete acota la vida absoluta (`AcotarVidaDeSesion`, default en ACC-07) pero no comprueba la configuración que la sostiene:
  `grep -rn "session\.\(secure\|http_only\|same_site\|lifetime\|encrypt\)" src` sin resultados, y `hefesto-laravel-candados` tampoco tiene un candado
  de sesión (sus candados: `src/Candados/*.php`, ninguno de sesión). Además `CLAVE_INICIO` se anota en la primera petición autenticada que pasa por el
  middleware (`AcotarVidaDeSesion.php:63-67`), no en el login.
- **Fuente:** NIST 800-63B-4 (timeouts por AAL: tope total e inactividad; cifras a confirmar en la sección vigente); ASVS 5.0 V7 (cookie `Secure`,
  `HttpOnly`, `SameSite`, prefijo `__Host-`, timeouts).
- **Propuesta:** candado `sesionConPerfilAal2()` (secure en prod, http_only, same_site lax/strict, `lifetime` ≤ inactividad elegida, nombre `__Host-` opcional);
  anotar el inicio en el evento `Login` (listener) en vez de en la primera petición.
- **Impacto:** medio. **Esfuerzo:** S. **Pantalla:** no. **César:** no (el número de horas ya lo decide ACC-07). **Choca:** ACC-07 (valor por omisión): coordinar. **Versión:** 0.3.0.

##### ACC-W17 — Documentación desalineada con el código
- **Evidencia:** README:21 «la que supera la jornada (8 h, configurable)» y README:235 «`vigilar_red` viene encendido» contra `config/acceso.php:89-90`
  (0 h y `false`); README:231-233 «el código viaja en claro en el payload del trabajo» contra `CodigoDeAcceso.php:20-23,28` (`ShouldBeEncrypted` desde 0.2.0).
  No hay docs de eventos, amenazas cubiertas ni matriz NIST/ASVS.
- **Fuente:** práctica de Fortify/Breezy/Auth0 (página de seguridad + modelo de amenazas); ASVS como lista de verificación publicada.
- **Propuesta:** corregir README (con `ReadmeTest` que lo amarre a la config), añadir `docs/SEGURIDAD.md` con matriz ASVS V6/V7 → archivo/test.
- **Impacto:** bajo-medio (un adoptante cree que tiene corte de 8 h y vigilancia de red y no los tiene). **Esfuerzo:** S. **Pantalla:** no. **César:** no.
  **Choca:** 0.2.1 edita README (sección SSO) y ACC-07 cambia defaults: hacerlo después de ambos. **Versión:** 0.3.0.

##### ACC-W18 — Riesgo adaptativo (señales → step-up o bloqueo)
- **Evidencia:** la única señal es `vigilar_red` (prefijo de red, todo o nada: corta la sesión, `AcotarVidaDeSesion.php:78-80`). No hay puntuación de
  riesgo (dispositivo nuevo, ASN/país, viaje imposible, ráfaga de fallos sobre muchas cuentas, IP en listas de abuso).
- **Fuente:** NIST 800-63B-4 (autenticación basada en riesgo como complemento); Auth0 Adaptive MFA, Okta ThreatInsight, Keycloak conditional flows, Ory Kratos hooks.
- **Propuesta:** contrato `EvaluaRiesgo` con implementación base (dispositivo conocido de W08, cambio de prefijo, tasa global de fallos) que decide
  «pasar / pedir factor fuerte (W06) / bloquear». Sin geo-IP de terceros por omisión.
- **Impacto:** medio. **Esfuerzo:** L. **Pantalla:** no. **César:** sí (perfilamiento = tratamiento de datos bajo Ley 21.719; base de licitud y aviso).
  **Choca:** depende de W01, W06, W08. **Versión:** 0.5.0.

##### ACC-W19 — Derechos ARCOP sobre los datos de autenticación
- **Evidencia:** el paquete guarda datos personales de auth (cookie `correo_recordado` 90 días `config/acceso.php:62-65`; `two_factor_code`/`expires_at`;
  prefijo de red en sesión; y con W02/W05, rastro y sesiones) sin un punto de export/supresión. `grep -rni "arcop\|exportar\|olvidar" src` solo da la
  migración que anula `remember_token`.
- **Fuente:** Ley 21.719 (acceso, rectificación, supresión, oposición, portabilidad); Clerk/Auth0 exponen export/borrado por usuario.
- **Propuesta:** contrato/servicio `DatosDeAcceso::exportar($cuenta)` y `::suprimir($cuenta)` que el panel ARCOP del ecosistema invoca (el panel ARCOP ya
  existe en shared); incluir sesiones, rastro y marcas.
- **Impacto:** medio (cumplimiento). **Esfuerzo:** S-M. **Pantalla:** no. **César:** no (ya es política del ecosistema), salvo plazos. **Choca:** depende de W02/W05. **Versión:** 0.4.0.

---

#### Resumen por versión
- **0.3.0** (tras 0.2.1/0.2.2): W01, W02, W03 (regla+candado), W09, W10, W11, W16, W17.
- **0.3.x:** W03 (chequeo en login), W08, W12, W13, W14 (condicional a la decisión de coexistencia).
- **0.4.0** (pantallas, requieren a César): W04, W05, W06, W07, W19.
- **0.5.0:** W15, W18.

#### Decisiones que necesitan a César
1. Coexistencia (0.2.2) primero: si acceso delega el 2.º factor a mfa, W13 y W14 se mudan a mfa y W12 se acota.
2. Reflotar o descartar la rama `plan/hefesto-laravel-acceso` (auditoría huérfana con IP completa) — base de W02.
3. Llamada saliente a HIBP (W03) y retención del rastro (W02).
4. Ampliar alcance a recuperación (W04) y pantallas de sesiones/reautenticación (W05/W06).

#### Límites de este análisis
Solo lectura de código; nada ejecutado ni visto en navegador. Vendor de Filament leído es 5.10.1 (develop exige ^5.12.2): W09 y W11 deben
confirmarse en 5.12.2. Numeración exacta de ASVS 5.0 y cifras de timeouts de 800-63B-4 no re-verificadas en línea.


## Anexo B — hefesto-laravel-mfa (detalle)

### Análisis de brecha: hefesto/laravel-mfa frente al estado del arte (1-dic-2026)

#### Base del análisis
- **Línea base: la 0.3.0 planificada, no el checkout de hoy.** Se leyó el worktree `~/ai-worktrees/hefesto-laravel-mfa-todos-los-canales` (HEAD `9e1f77f`), la spec `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`, los planes `mfa-canales`, `mfa-totp-passkeys`, `mfa-ui-metodos` y la estructura de `mfa-canales-debiles`. Como la 0.3.0 porta muni tal cual, se leyó la fuente en `laravel-muni-mfa@4bc09b0` con `git show`. También se leyó la auditoría `auditoria-hefesto-hefesto-laravel-mfa-20261201.md`.
- **El checkout `~/Dev/personal/hefesto-laravel-mfa` está desfasado.** Está en la rama `plan/hefesto-laravel-mfa`, solo con el correo. No sirve como referencia.
- **Ya en curso, no se repite:**
  - la 0.3.0 completa: todos los canales, TOTP con anti-reuso y secreto cifrado obligatorio, passkeys con UV obligatorio y desafío de 32 bytes, la UI de métodos, avisos por correo al agregar o quitar un método o al usar un código de recuperación, la cookie `__Host-`/Strict, el corte de sesiones al cambiar la contraseña y `regenerate(true)`;
  - MFA-01 y MFA-02;
  - Filament 5.12.2;
  - la adopción en hefesto-scaffold.
- **Versiones reales.**
  - `composer.json` pide Filament `^5.10.1` y el vendor local tiene la v5.10.1.
  - La 0.3.0 añade `spatie/laravel-passkeys ^1.8`, `web-auth/webauthn-lib ^5.3.1` y `pragmarx/google2fa ^9.1` (plan `mfa-canales` T2a). El vendor del worktree no está instalado, así que lo que depende de webauthn-lib queda **por verificar en vendor**.
- **Correcciones a las cifras del encargo**, verificadas en NIST SP 800-63B-4 final:
  - La reautenticación de **AAL2** es de **24 h en total y 1 h de inactividad (SHOULD)**. Las cifras 12 h / 15 min son de **AAL3** (SHALL 12 h). Las 12 h / 30 min venían de la rev. 3.
  - El límite de intentos son **100 fallos *consecutivos* por autenticador, deshabilitándolo** (§3.2.2), no «100 en 30 días».
  - El correo **SHALL NOT** usarse como autenticador fuera de banda (§3.1.3). El SMS/PSTN es *restricted*.
  - Los códigos de recuperación guardados por el usuario necesitan **≥64 bits** (§4.2).
  - La verificación AAL2 **SHALL** ofrecer al menos una opción resistente a phishing (§2.2.2).

#### Ítems (ordenados por prioridad)

##### MFA-W01 · Códigos de recuperación: el portado baja de 256 a ~41 bits y prueba 8 bcrypt por intento
- **Evidencia:**
  - Plan `mfa-canales` T2a (`plan.md:230,234`) borra `src/Support/MfaRecoveryCodeManager.php`, que usa un identificador, un secreto de `random_bytes(32)` (`:48`), una sola búsqueda por identificador (`:86`) y un hasher argon (`:54,90`).
  - Lo reemplaza por muni `src/Support/CodigosDeRecuperacion.php:19`: `Str::upper(Str::random(4).'-'.Str::random(4))`, que son 36^8 ≈ 41 bits. Además, `:43` recorre todas las filas sin usar con `Hash::check`, hasta 8 bcrypt por intento.
- **Fuente:**
  - NIST 800-63B-4 §4.2: los códigos guardados necesitan ≥64 bits de aleatoriedad.
  - §3.1.2: los menores de 112 bits van con hash salado de contraseña.
  - ASVS 5.0 6.5.2 y 6.5.4.
  - Referencia: Filament genera `Str::random(10).'-'.Str::random(10)`, unos 119 bits (`vendor/filament/filament/src/Auth/MultiFactor/App/AppAuthentication.php:170`, v5.10.1, verificado).
- **Impacto:** alto. La 0.3.0 saldría por debajo de NIST y por debajo de la propia 0.2.0. El bucle de bcrypt además es un costo de CPU por intento.
- **Arreglo:** conservar el formato `identificador-secreto` de Hefesto (o ≥80 bits) con una sola búsqueda por identificador, dentro de `Support\CodigosDeRecuperacion` (misma API de muni). Muni lo recibe en el portado de vuelta.
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** no (es una corrección de seguridad). **Choca con carril en curso:** **sí**, `mfa-canales` T2a; lo decide el arquitecto antes de construir. **Versión:** **0.3.0**.

##### MFA-W02 · Antigüedad de la verificación: reautenticación por tiempo y step-up por acción sensible
- **Evidencia:**
  - Muni `src/Support/MarcaDeVerificacion.php:32,40` guarda solo el id y el método, sin marca de tiempo. La marca vale toda la vida de la sesión.
  - `StepUp` tiene un `cuando`, pero solo para la ventana entre el primer y el segundo factor (`window_minutes`).
  - La spec lo difiere a 0.3.1 («Step-up por acción sensible con antigüedad máxima… necesita diseño propio»).
- **Fuente:**
  - NIST 800-63B-4 §2.2.3 (AAL2: 24 h / 1 h) y §2.3.3 (AAL3: 12 h / 15 min). §5.2: reautenticar reinicia los dos plazos.
  - Equivalentes en otros productos: `password.confirm` de Laravel (`RequirePassword`, `auth.password_timeout`) y `max_age`/`acr_values` de OIDC (Auth0, Okta, Keycloak). Por eso se mira la antigüedad y no solo la presencia.
- **Diseño:**
  - La marca guarda `verificado_en`, `nivel` (ver W03) y `ultima_actividad`.
  - Config `reautenticacion.{total_horas: 24, inactividad_minutos: 60}`.
  - Middleware `hefesto-mfa.reciente:{segundos}` y helper `MfaReciente::exigir(900)` para las acciones de Filament y Livewire, que no pasan por ruta.
  - Vuelve con `url.intended` a la acción.
- **Esfuerzo:** M. **Pantalla nueva:** no (reusa `/mfa/verificar`). **Requiere a César:** sí, valores por omisión y qué acciones son sensibles en el núcleo. **Choca con carril en curso:** no (es posterior), pero toca `MarcaDeVerificacion` y `ExigirSegundoFactor`. **Versión:** 0.3.1.

##### MFA-W03 · Nivel de garantía (AAL) y «solo resistente a phishing» por rol o ruta
- **Evidencia:**
  - Existe `Contratos\PoliticaDeMfa` (`metodosPermitidos`, `metodoMinimo`) por cuenta, con una implementación global (muni `src/Support/PoliticaMfa.php`).
  - No hay noción de nivel: `fuerza()` vale 3/2/1 y la passkey sincronizable cuenta igual que una ligada.
  - Ninguna ruta puede exigir «solo resistente a phishing».
  - La spec difiere a 0.3.1 la «passkey obligatoria para admins» y la política por organización (decisión abierta 2).
- **Fuente:**
  - NIST 800-63B-4 §2.2.2 (ofrecer una opción resistente a phishing en AAL2) y §2.3.2 (AAL3 sin autenticadores sincronizables).
  - ASVS 5.0 6.3.3 (L3: factor físico resistente a phishing).
  - Okta y Auth0 ofrecen políticas *phishing-resistant* por app o grupo.
  - Keycloak tiene *Level of Authentication* (`acr` → flujo).
- **Diseño:**
  - Enum `Nivel` { `basico` (correo, Telegram, WhatsApp), `aal2` (TOTP, passkey), `resistente_phishing` (passkey), `aal3` (passkey ligada al dispositivo con UV, ver W05) }.
  - La marca registra el nivel alcanzado.
  - Middleware `hefesto-mfa.nivel:resistente_phishing`.
  - Implementación lista `PoliticaPorRol` (mapa rol → métodos permitidos y mínimo) sobre `PoliticaDeMfa`.
- **Esfuerzo:** M. **Pantalla nueva:** no (el selector ya filtra). **Requiere a César:** **sí**, el modelo de tenencia y si los admins quedan solo con passkey. **Choca con carril en curso:** no. **Versión:** 0.3.1 (en el mismo diseño que W02).

##### MFA-W04 · Correo como factor «restringido»: no ofrecerlo para entrar cuando hay un factor fuerte
- **Evidencia:**
  - El correo es siempre el canal de última instancia (`config/hefesto-mfa.php`, comentario de `canales.correo`; muni `canales.email.enabled=true`).
  - El selector lo ofrece aunque la cuenta tenga passkey. Un atacante con la contraseña y el buzón (a menudo la misma credencial reutilizada) pasa la MFA.
- **Fuente:**
  - NIST 800-63B-4 §3.1.3: el correo SHALL NOT usarse para OOB.
  - ASVS 5.0 6.3.6 (L3: el correo no es factor).
  - Clerk y Okta permiten deshabilitar el factor por correo.
- **Diseño:**
  - Config `correo.solo_sin_factor_fuerte` (true en el núcleo Hefesto): con TOTP o passkey registrado, el correo deja de ser método de ingreso.
  - El correo sigue para avisos y para el flujo de recuperación (W07).
  - La UI ya rotula el correo «Seguridad media».
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** **sí**, porque cambia la salida de emergencia de los usuarios. **Choca con carril en curso:** no (toca `SelectorDeMetodos` después de 0.3.0). **Versión:** 0.3.1.

##### MFA-W05 · Passkeys: sincronizable o ligada (BE/BS), attestation con lista de AAGUID y `allowCredentials` en 2FA
- **Evidencia (muni @4bc09b0, se porta tal cual salvo el desafío):**
  - `src/Metodos/Passkey/GenerarOpcionesDeRegistro.php:33`: `ATTESTATION_CONVEYANCE_PREFERENCE_NONE`.
  - `:47`: `authenticatorAttachment` null.
  - `:49`: `residentKey REQUIRED`.
  - `GenerarOpcionesDeDesafio.php:31`: `allowCredentials: []`, aunque en 2FA la cuenta ya se conoce.
  - No se guardan ni se consultan las banderas BE/BS ni el AAGUID: grep `aaguid|backup` en `src/` sin resultados.
- **Fuente:**
  - NIST 800-63B-4 Apéndice B: BE indica si la llave es sincronizable. El RP MAY restringir por BE/BS y SHOULD usar attestation si la hay. AAL3 prohíbe las sincronizables (§2.3.2).
  - W3C WebAuthn L3 (`attestation`, `allowCredentials`).
  - Las propiedades `backupEligible`/`backupStatus`/`aaguid` de `PublicKeyCredentialSource` en webauthn-lib 5.x quedan **por verificar en vendor** (no instalado en el worktree).
- **Diseño:**
  - Guardar BE/BS y AAGUID por passkey y mostrarlos en la lista («sincronizada en tu cuenta de Apple/Google» o «llave física»).
  - Config `passkeys.{attestation: none|indirect|direct, aaguids_permitidos: [], solo_ligadas_para: [roles]}` (requiere MDS para nombres).
  - `allowCredentials` con las credenciales de la cuenta en el desafío de 2FA: funcionan las llaves no residentes y el navegador no ofrece credenciales ajenas.
  - `residentKey: preferred`.
- **Esfuerzo:** M. **Pantalla nueva:** no (datos extra en la lista de métodos). **Requiere a César:** sí, si se ofrece AAL3 o una lista de llaves para admins. **Choca con carril en curso:** **sí**, `mfa-totp-passkeys` T2 toca las mismas clases. Hacerlo después. **Versión:** 0.4.0.

##### MFA-W06 · Enrolamiento obligatorio de un factor fuerte con período de gracia
- **Evidencia:**
  - Muni `src/Support/OfertaDeRespaldo.php:42-46`: la oferta se muestra **una vez** (columna `mfa_respaldo_ofrecido_en`) y se puede saltar.
  - No hay plazo ni bloqueo.
  - `metodo_minimo` solo impide quitar métodos y apagar canales (`AjustesMfa.php:277,365-375`); no obliga a registrar.
- **Fuente:**
  - Filament `->requiresMultiFactorAuthentication()` (`vendor/filament/filament/src/Panel/Concerns/HasAuth.php:195`, v5.10.1, verificado) obliga a configurar la MFA antes de usar el panel.
  - Clerk, Okta y WorkOS tienen políticas de enrolamiento con plazo.
  - NIST §4.1.2.1: SHOULD alentar al menos dos medios de autenticación.
- **Diseño:**
  - Config `exigir_factor_fuerte.{roles, gracia_dias, desde}`.
  - Durante la gracia: banner con la fecha límite (en texto, no solo con color).
  - Vencida la gracia: el panel redirige a `/mfa/metodos` salvo salida y recuperación.
  - Se audita `mfa.gracia_vencida`.
- **Esfuerzo:** M. **Pantalla nueva:** sí (banner e intersticial; reusa la de métodos). **Requiere a César:** **sí** (política). **Choca con carril en curso:** no (`mfa-ui-metodos` tiene parada con César; conviene mostrarle el banner en la misma parada si llega a tiempo). **Versión:** 0.3.1.

##### MFA-W07 · Recuperación asistida cuando se pierden todos los factores (sin consola)
- **Evidencia:**
  - Hoy solo existe `php artisan panel:codigo-de-rescate` (muni `src/Console/CodigoDeRescate.php`) y `RescateDeCuenta::cortar`, que rota la contraseña y revoca dispositivos.
  - Exige acceso al servidor: ni un admin del panel ni el propio usuario pueden iniciarlo, y no hay espera ni aviso multicanal.
- **Fuente:**
  - NIST 800-63B-4 §4.2: la recuperación SIEMPRE notifica. AAL2 pide dos códigos de métodos distintos o una nueva verificación de identidad.
  - ASVS 5.0 6.4.4: la verificación por pérdida de factor debe ser equivalente a la del enrolamiento.
  - Okta y Auth0 ofrecen «Reset MFA» de admin con auditoría.
- **Diseño:**
  1. El usuario pide desde `/mfa/verificar` («Perdí todos mis métodos»).
  2. Un admin con step-up reciente (W02) aprueba. Principio de cuatro ojos: el aprobador no puede ser el mismo usuario.
  3. Espera configurable (24–72 h) con aviso a todos los destinos y un enlace firmado para cancelar.
  4. Se borran los factores, se exige enrolamiento inmediato (W06) y se audita cada paso.
- **Esfuerzo:** L. **Pantalla nueva:** **sí** (solicitud y cola de aprobación en Filament). **Requiere a César:** **sí** (proceso y quién aprueba). **Choca con carril en curso:** no. **Versión:** 0.4.0.

##### MFA-W08 · Avisos de seguridad más allá de T7
- **Evidencia:**
  - T7 (`mfa-canales/plan.md:1143-1227`) cubre método agregado o quitado y código de recuperación usado.
  - No hay aviso de:
    - rescate emitido (`mfa.rescate_emitido` solo se audita);
    - dispositivo confiado o revocado;
    - tope de fallos alcanzado (ráfaga de intentos: señal de contraseña robada);
    - códigos regenerados;
    - «te quedan ≤2 códigos».
  - El «ingreso desde dispositivo nuevo» está en la spec como 0.3.1.
- **Fuente:**
  - NIST 800-63B-4 §4.5: SHOULD avisar al invalidar un autenticador. §4.2: la recuperación siempre notifica.
  - ASVS 5.0 6.3.5 (L3, intentos sospechosos) y 6.3.7 (cambios en la autenticación).
- **Diseño:** mismas notificaciones `ShouldQueue` + `ShouldBeEncrypted`, sin destino ni código, con un aviso por umbral y por ventana para no generar spam.
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** no (extiende la T7 ya cerrada). **Versión:** 0.3.1.

##### MFA-W09 · Eventos de dominio públicos y métricas
- **Evidencia:** el único evento público planificado es `Hefesto\Mfa\Eventos\MetodoMfaAgregado` (T7). El resto vive solo en `activity_log` (muni registra 15 descripciones `mfa.*`, grep de `Auditoria::registrar`). Un anfitrión no puede reaccionar (SIEM, bloqueo adaptativo, Pulse) sin leer la bitácora.
- **Fuente:** Fortify publica eventos por 2FA, por ejemplo `TwoFactorAuthenticationFailed` y `RecoveryCodeReplaced`. Los nombres no se verificaron en un vendor local: no hay Fortify en `~/Dev`.
- **Diseño:**
  - Eventos `DesafioIniciado`, `Verificado`, `Fallido(motivo)`, `TopeAlcanzado`, `MetodoQuitado`, `CodigosRegenerados`, `RescateEmitido`, `DispositivoConfiado`, con solo el id de la cuenta y el método.
  - Grabadora opcional de métricas: tasa de éxito por método, % de cuentas con factor fuerte y tiempo hasta verificar.
- **Esfuerzo:** S-M. **Pantalla nueva:** no (un panel de métricas sería M). **Requiere a César:** no. **Choca con carril en curso:** no. **Versión:** 0.3.1.

##### MFA-W10 · Ley 21.719: exportar y olvidar factores, y retención (ARCOP)
- **Evidencia:**
  - No hay comando ni API de exportación (grep `export` sin resultados en src y planes).
  - Las tablas tienen `cascadeOnDelete` (muni: migraciones `crear_codigos_mfa_recuperacion:13`, `crear_dispositivos_mfa_confiables:13`, `crear_canales_mfa_confirmados:22`, `crear_passkeys:13`), pero:
    - los códigos usados quedan para siempre (`used_at`, `CodigosDeRecuperacion.php` no borra);
    - `activity_log` no tiene purga;
    - el borrado lógico (`SoftDeletes`) del `User` no dispara la cascada.
  - La spec difiere a 0.3.1 la «Purga de bitácora y exportación ARCOP» (decisión abierta 3: plazo).
- **Fuente:** Ley 21.719 (acceso, supresión, minimización y plazo de conservación).
- **Diseño:**
  - `hefesto-mfa:exportar {usuario}` en JSON: métodos por tipo, fecha de alta, último uso, dispositivos (etiqueta y vigencia) y eventos, sin secretos, huellas ni chat_id.
  - `hefesto-mfa:olvidar {usuario}`, con aviso y auditoría.
  - `MassPrunable` para códigos usados, dispositivos vencidos y la bitácora `mfa` más antigua que N meses.
- **Esfuerzo:** M. **Pantalla nueva:** no (consola; la exportación del panel ARCOP es de otro paquete). **Requiere a César:** **sí** (plazo de retención). **Choca con carril en curso:** no. **Versión:** 0.3.1.

##### MFA-W11 · Topes que deshabilitan el autenticador tras N fallos consecutivos
- **Evidencia:**
  - La 0.3.0 tiene ventanas deslizantes por cuenta: `mfa-hora` 30/3600 y `mfa-dia` 100/86400, que solo cuentan fallos (`mfa-canales/plan.md:679-687`).
  - Nunca deshabilitan el método. Una fuerza bruta lenta sostenida (100 por día) sobre TOTP prueba ~3.000 códigos al mes. Con ventana ±1 (3 códigos válidos por paso) son ~0,9 % de acierto por mes y por cuenta, de forma indefinida.
- **Fuente:**
  - NIST 800-63B-4 §3.2.2: ≤100 fallos **consecutivos** por autenticador, deshabilitándolo.
  - ASVS 5.0 6.1.1 y 6.3.1: sin permitir un bloqueo malicioso de la cuenta.
- **Diseño:**
  - Contador persistente de fallos consecutivos por (cuenta, método) que el acierto reinicia.
  - Al llegar a `fallos_consecutivos_maximo` (100) se suspende **ese método**, no la cuenta.
  - Passkey, recuperación y W07 siguen disponibles. Aviso por W08.
- **Esfuerzo:** S-M. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** no (va sobre los `Topes\*` portados). **Versión:** 0.3.1.

##### MFA-W12 · Envío encolado de Telegram y WhatsApp
- **Evidencia:** muni `src/Canales/Telegram.php:367` y `src/Canales/WhatsApp.php:404` hacen el POST HTTP dentro de la petición Livewire (`timeout_seconds` = 5). El correo sí va en cola.
- **Fuente:** Core Web Vitals (INP < 200 ms). Con Octane, una petición bloqueada 5 s ocupa un worker.
- **Diseño:** un job `ShouldBeEncrypted` (como `CodigoDeAcceso`) con `tries` acotado. La pantalla muestra «Enviando…» y luego el estado por evento Livewire. Se respeta el tope global.
- **Esfuerzo:** M. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** **sí**, `mfa-canales-debiles` T1/T2 portan esas clases. Va después. **Versión:** 0.3.1.

##### MFA-W13 · Tope diario de envíos compartido entre canales (MFA-05 sin resolver)
- **Evidencia:**
  - Auditoría MFA-05: ~46 correos por hora y sin tope diario.
  - Los planes no lo recogen: grep `MFA-05` en `.superpowers/minimax` sin resultados. Se mantienen `reenvios` y `envios_por_ventana`, independientes.
  - Telegram y WhatsApp tienen topes propios (spec 4.7 y 4.8), pero no hay un cupo diario por cuenta que sume todos los canales.
- **Fuente:** ASVS 5.0 6.6.3 (OOB con límite de frecuencia).
- **Diseño:** `envios_por_dia.{maximo: 20}` por cuenta, contado en `mount`, `reenviar` y cada canal.
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** roza T6 de `mfa-canales` (topes). Puede ir en 0.3.0 si el arquitecto lo añade, o en 0.3.1. **Versión:** 0.3.0 o 0.3.1.

##### MFA-W14 · Accesibilidad pendiente de la pantalla de código (WCAG 2.2 AA)
- **Evidencia:**
  - Muni `resources/views/verificar-mfa.blade.php:231-232` conserva el autoenvío al sexto dígito (auditoría MFA-07, técnica fallida F36, 3.2.2). La vista se porta.
  - La vigencia de 5 min se muestra como texto fijo «Vence en…» (`:56,86`), sin aviso antes de vencer (2.2.1).
  - El error de recuperación no queda asociado a su campo (MFA-08).
  - A4 del kit (`otp-input` sin grupo ni `aria-invalid`) queda en manos de dev-77.
  - Bien: `autocomplete="one-time-code"` (`:201`) y el pegado (`:287`) ya existen, lo que cumple 3.3.8 para el OTP. La passkey es la alternativa sin transcripción.
- **Fuente:** WCAG 2.2: 3.2.2, 2.2.1, 3.3.1, 3.3.8 y 4.1.3.
- **Diseño:**
  - Quitar el autoenvío o anunciarlo en la bajada.
  - Aviso en `role="status"` un minuto antes de vencer, con «Enviar otro código».
  - Bolsa de error `recuperacion` con `aria-describedby`.
  - En el alta de TOTP: botón «Copiar clave», además del QR.
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** **sí**, `mfa-ui-metodos` T1 toca `verificar-mfa.blade.php`. Ideal meterlo ahí antes de la parada con César; si no, 0.3.1. **Versión:** 0.3.0 o 0.3.1.

##### MFA-W15 · i18n: es-CL base y en
- **Evidencia:**
  - Cero llamadas `__(`/`trans(`/`@lang` en `src` y `resources` de muni (`git grep -c`). Todos los textos son literales, incluidas constantes como `RefuerzoDeSesion::AVISO_*`.
  - Los tests de aceptación de 0.3.0 comprueban frases literales (`MetodosRiesgoHonestoTest`).
- **Fuente:** práctica estándar de Fortify, Breezy y Filament (todos con archivos `lang/`).
- **Por qué:** Hefesto vende fuera de muni (freemium). El correo debe salir en el idioma del destinatario (`HasLocalePreference`).
- **Diseño:** `lang/es_CL` como fuente y `lang/en`. Las vistas y notificaciones usan `__('hefesto-mfa::…')`. Los tests validan la clave y el texto en es_CL.
- **Esfuerzo:** L (son muchos textos). **Pantalla nueva:** no. **Requiere a César:** sí (¿hace falta el inglés ya?). **Choca con carril en curso:** **sí**, en todas las vistas y tests de 0.3.0. Hacerlo después. **Versión:** 0.4.0.

##### MFA-W16 · Anti-reuso de TOTP que sobreviva a la caché
- **Evidencia:** según el diagnóstico 4 de `mfa-totp-passkeys/plan.md:36-39`, el anti-reuso de Filament (`verifyCode(..., shouldPreventCodeReuse: true)`) guarda el último paso en la **caché**. Si se vacía la caché o Redis desaloja la clave (`allkeys-lru`), el mismo código vuelve a valer dentro de la ventana. Lo del almacén está tomado del plan, no verificado en vendor.
- **Fuente:** NIST 800-63B-4 §3.1.4.2 (aceptar el OTP una sola vez). ASVS 5.0 6.5.1.
- **Diseño:** columna `app_authentication_ultimo_paso` (o uso exclusivo de un almacén sin desalojo), con UPDATE condicional `WHERE ultimo_paso < :paso`.
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** roza `mfa-totp-passkeys` T1. Va después. **Versión:** 0.3.1.

##### MFA-W17 · Borrar la marca al cerrar sesión y en otros guards
- **Evidencia:**
  - En la auditoría, «Por confirmar»: `MarcaDeVerificacion` sobrevive a `Auth::logout()` si el anfitrión no invalida la sesión.
  - Muni solo hace logout en `CerrarSesionesRevocadas.php:92`. No hay listener de `Logout` (grep sin resultados).
- **Fuente:** ASVS 5.0 V7 (sesión) y 6.3.4 (mismos controles en todos los caminos).
- **Diseño:** `Event::listen(Logout::class)` que borra `hefesto-mfa.*` (marca, método, step-up y nivel).
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** no (una línea en el proveedor). **Versión:** 0.3.0 si cabe; si no, 0.3.1.

##### MFA-W18 · Documentación de cumplimiento y modelo de amenazas
- **Evidencia:** el README previsto (T8) cubre instalación, variables y compatibilidad. No hay matriz de qué AAL y qué requisitos ASVS alcanza cada configuración, ni guía para el operador del rescate.
- **Fuente:** ASVS 5.0 6.1.1: documentar los topes y cómo evitan el bloqueo malicioso.
- **Diseño:**
  - `docs/cumplimiento.md`: tabla configuración → AAL → ASVS 6.x, y riesgos residuales por canal (de la tabla de la spec).
  - Guía del rescate.
- **Esfuerzo:** S. **Pantalla nueva:** no. **Requiere a César:** no. **Choca con carril en curso:** no. **Versión:** 0.3.1.

#### Revisados y descartados o ya cubiertos

| Candidato | Estado |
|---|---|
| Prevención de reuso de TOTP, ventana de deriva y secreto cifrado | Cubierto por `mfa-totp-passkeys` T1 (`codeWindow(1)`, `shouldPreventCodeReuse`, cast obligatorio). El residuo de caché va en W16 |
| UV obligatorio y desafío de 32 bytes en passkeys | Cubierto por `mfa-totp-passkeys` T2 (y diagnóstico 6) |
| Recordar dispositivo con cookie firmada, ligada y revocable | Cubierto por `mfa-canales` T4: token aleatorio, hash en la base, `__Host-`/Strict, tope de dispositivos, revocación. La revocación al cambiar la contraseña o al rescatar va en T5 y `RescateDeCuenta` |
| Aviso al agregar o quitar un factor y al usar un código de recuperación | Cubierto por `mfa-canales` T7. Lo demás va en W08 |
| Códigos de recuperación: hash, un uso y regeneración | Cubierto en la forma; la **entropía** no (W01) |
| Corte de sesiones al cambiar la contraseña o al rescatar | Cubierto por `mfa-canales` T5 |
| Consentimiento y minimización de teléfono y chat_id | Cubierto por `mfa-canales-debiles` (solo la HMAC del número, chat_id con AES-GCM, consentimiento versionado) |
| Push con *number matching* | Descartado: no hay app móvil propia ni canal push. ASVS 6.6.4 (L3) solo aplica si existe push |
| SMS | Descartado por la spec (el más débil, *restricted* en NIST) |
| Conditional UI y autocompletado de passkeys (ingreso sin contraseña) | Fuera de alcance en la spec («passwordless»). Pertenece a `hefesto-laravel-acceso` (pantalla de ingreso), no a este paquete. Candidato a 0.5 coordinado con acceso |
| Política por organización (tenant) | En la spec como 0.3.1. Se integra en W03 |
| Aviso de ingreso nuevo | En la spec como 0.3.1 (necesita análisis de huella del dispositivo). Se suma a W08 cuando se decida |

#### Riesgos a señalar al arquitecto (sin preguntar)
1. **W01 es una regresión real dentro de un carril sellado.** Si `mfa-canales` T2a se construye tal cual, la 0.3.0 sale con códigos de recuperación por debajo de NIST §4.2. Conviene corregirlo en ronda, sin resellar a escondidas (regla «no rebatir editando el plan»), o como tarea 6.x explícita.
2. La 0.3.0 mantiene el **correo como factor de ingreso aunque haya passkey** (W04). Con contraseña y buzón comprometidos a la vez, la MFA no frena nada. Es una decisión de producto para César.
3. Las cifras de NIST del encargo estaban mezcladas entre la rev. 3 y la -4 (ver «Correcciones» arriba). Las de este informe son de la -4 final.

#### Fuentes
- NIST SP 800-63B-4: https://pages.nist.gov/800-63-4/sp800-63b.html (§2.2.2, §2.2.3/§2.3.3, §3.1.2, §3.1.3, §3.1.4.2, §3.2.2, §4.1.2.1, §4.2, §4.5, §5.2 y Apéndice B; leído el 1-dic-2026).
- OWASP ASVS 5.0.0 V6: https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x15-V6-Authentication.md.
- Filament v5.10.1 (vendor local): `AppAuthentication::recoverable/regenerableRecoveryCodes/recoveryCodeCount/codeWindow`, `generateRecoveryCodes()` (`:170`), `EmailAuthentication::codeExpiryMinutes`, `Panel::requiresMultiFactorAuthentication()`.
- **Sin verificar:** las propiedades de webauthn-lib 5.x para BE/BS/AAGUID (vendor no instalado en el worktree), los nombres exactos de los eventos de Fortify (no hay copia local) y las funciones de Auth0, Clerk, WorkOS, Okta, Keycloak y Kratos citadas de forma general (no se consultó su documentación en esta sesión).


## Anexo C — hefesto-laravel-candados (detalle)

### Análisis de brecha: hefesto-laravel-candados frente a las herramientas de referencia (1-dic-2026)

Solo lectura. No ejecuté la suite ni ninguna herramienta sobre el código. Las versiones son las del `vendor/` del
checkout principal; el worktree de H-01..H-03 trae versiones más nuevas (ver el plan).

#### 0. Estado del repo (lo que cambia la lectura)

- **El checkout principal no está en develop.** `~/Dev/personal/hefesto-laravel-candados` está en la rama local
  `plan/hefesto-laravel-candados`, con un commit sin publicar (`9cff533 chore: publica cambios locales pendientes`).
  Ese commit trae `LaBateriaSeEjecuta`, el `composer.lock`, `testbench.yaml` y `LockSincronizadoTest`.
  `origin/develop` (`641ef01`) tiene 11 candados y no tiene lock. El plan H-01..H-03 da por hecho que el lock no está
  versionado, y esto es cierto en develop pero no en el checkout. Hay que reconciliarlo antes de mezclar.
- **H-04..H-08 no tiene plan escrito todavía.** El worktree `~/ai-worktrees/hefesto-laravel-candados-h04-h08` (rama
  `feature/candados-h04-h08`) no tiene `.superpowers/`. Su alcance solo está en
  `…-h01-h03/.superpowers/minimax/candados-h01-h03/siguientes.md`. Tomé H-01..H-08 según ese archivo y la auditoría.
- Versiones en `vendor/`: laravel/framework v13.37.0, filament v5.10.2, livewire v4.4.8, pest v4.7.8,
  pest-plugin-arch v4.0.2, larastan v3.12.2, phpstan 2.2.17, nikic/php-parser v5.9.0 (llega como transitiva). El
  worktree H-01 trae 13.45.0 / 5.12.4 / 5.10.0.
- El CI (`.github/workflows/ci.yml:54-67`) corre `composer validate --strict`, Pint, PHPStan nivel 8
  (`phpstan.neon`: larastan + extensión de Pest, solo `src`), `composer audit` y Pest. No hay Semgrep, Psalm, mutación
  ni arch tests.

#### 1. Inventario de candados (12 en el checkout; 11 en origin/develop)

| Candado | En `todos()` | Qué detecta | Técnica |
|---|---|---|---|
| SeedersSinCredencialesEnProduccion | sí | `Hash::make(` en un seeder sin guardia de entorno | regex/`str_contains` sobre el texto (H-02 la pasa a AST con php-parser) |
| ImagenDeProduccion | sí | FROM fijado, HEALTHCHECK contra `/up`, curl instalado | regex sobre el Dockerfile |
| ErroresNoSalenDelPais | sí | La clase decisora rechaza `sentry.io` y `bootstrap/app.php` la usa | llamada real a la clase + `str_contains` en el bootstrap |
| ProxiesDeConfianza | sí | TrustProxies sin comodín, lista desde config, una sola declaración | config en tiempo de ejecución + reflexión + una petición con XFF falsificado |
| NadieEmiteCookieDeRecordar | sí | `remember: true`, `attempt($x, …)` en `app/` y `routes/` | 4 regex (H-03 la pasa a AST) |
| CookieDeRecordarInerte | sí | La cookie de recordar no autentica en portada, login ni panel | comportamiento: peticiones HTTP con la cookie fabricada + migración |
| GuardaDeCredencialesDePlantilla | sí | El sistema requiere laravel-shared, sin `dont-discover`, con versión mínima | JSON de `composer.json` e `installed.json` |
| PwaSinRestosDelScaffold | sí | `sw*.js`/`manifest*` servidos sin registrar; hash del andamio | escaneo de archivos + SHA-256 + `str_contains` en vistas |
| LaBateriaSeEjecuta (solo en el checkout) | sí | La suite del consumidor llama a la fachada | regex sobre `tests/` |
| HigieneDeLaEtapaDeAssets | no | `npm ci --omit=dev --ignore-scripts`, cadena de build en `dependencies`, registro npm | regex sobre Dockerfile + JSON de package/lock |
| SinCdnDeFuentesNiIconos | no | Fuentes o iconos desde CDN en `resources/` y en la CSP | regex + petición HTTP (cabecera CSP) |
| NingunResourceSinAutorizacion | no | Resource de Filament sin policy ni `canViewAny()` | `Gate::getPolicyFor` + reflexión (H-01 exige cada habilidad) |

Lo que comparten todos (`src/Candado.php`, `src/CasoDePrueba.php`):
- Cada candado registra `it()` en el archivo del consumidor.
- Un archivo que falta hace fallar el candado.
- No hay identificador estable por regla.
- No hay salida que una máquina pueda leer: el informe es el fallo de Pest.
- No hay mecanismo de excepciones común. Solo `PwaSinRestosDelScaffold` acepta `excepciones: [archivo => motivo]`.
- Los mensajes están solo en español.

En corto, el paquete no tiene hoy ningún candado de seguridad de aplicación en sentido OWASP: inyección, asignación
masiva, CSRF, auth en rutas, throttle, subidas de archivos, cabeceras, cookies de sesión, PII. Lo comprobé buscando en
`src/` los términos `guarded`, `unguard`, `unserialize`, `throttle`, `shouldBeStrict`, `preventLazyLoading`, `Inertia`,
`encrypted`, `APP_DEBUG`, `same_site`, `Http::`, `whereRaw`, `DB::raw`, `redirect`, `mimes`, `PreventRequestForgery`,
`validateCsrfTokens`, `Log::`, `ShouldQueue`, `toUseStrictTypes`, `sarif` y `baseline`: ninguno aparece. Solo
`Content-Security` aparece, en SinCdn. Lo que hay vigila despliegue, autenticación de recordar, telemetría y Filament.

#### 2. Qué ofrecen hoy las herramientas de referencia

| Herramienta | Qué ofrece, verificado | Fuente |
|---|---|---|
| **Larastan v3.12.2** (instalada) | Reglas en `vendor/larastan/larastan/src/Rules/`: `NoEnvCallsOutsideOfConfig` (activa por omisión, `extension.neon:13`), NoModelMake, RelationExistence, OctaneCompatibility (apagada), NoAuthFacade/HelperInRequestScope (apagadas), UnusedViews, NoMissingTranslations, ModelAppends, y chequeos de colas (`checkJobSerializesModels`, `checkDispatchInTransactionAfterCommit`…, apagados). **No tiene reglas de seguridad ni de taint.** | vendor |
| **PHPStan 2.2.x** | Niveles 0–10 (el 10 llegó con la 2.0). `bleedingEdge.neon` adelanta reglas de la próxima versión mayor. `phpstan/phpstan-strict-rules` es aparte y opcional. Admite reglas propias (`Rule<Node>`) y baseline. | phpstan.org, packagist |
| **Psalm 7** (`vimeo/psalm`, actualizado 2026-11-30) | El taint analysis viene **activo por omisión** junto con el chequeo de tipos. Detecta sql, shell, eval, include, callable, html, header, cookie, redirect, file, **ssrf**, **unserialize**, ldap, xpath, extract, llm_prompt, `user_secret`/`system_secret`. Salidas JSON (con CWE) y **SARIF**, con baseline y supresión `@psalm-suppress`. Riesgo: según Packagist lo mantiene una sola persona activa. | psalm.dev/docs/security_analysis, packagist |
| **psalm/plugin-laravel 4.24.0** (2026-11-26) | Necesita Psalm 7 y Laravel 12 o 13 (choca con 13.0–13.19; el vendor tiene 13.37). Su README dice que sigue la entrada del request hasta el sink: `orderBy/orderByRaw`, `DB::select/statement/unprepared`, `redirect()`, `Storage::disk()`, `Http::withOptions()->get()`. Cubre SQLi, XSS, shell, path traversal, redirección abierta, **SSRF**, mal uso de cripto, ataques de tiempo y XSS en Blade (opcional). `DB::raw` no figura en el README. | packagist |
| **Enlightn** | `enlightn/enlightn` está **abandonado** según Packagist, sin reemplazo. Hay un fork, `exin/enlightn`, con soporte para Laravel 12. No verifiqué la lista exacta de sus analizadores: de memoria cubría asignación masiva, modo debug, cookies y CSRF, **sin confirmar**. `enlightn/laravel-security-checker` tuvo su último push en 2023. `jorijn/laravel-security-checker` declara soporte para Laravel 12 y 13. | packagist |
| **Semgrep** (`/usr/local/bin/semgrep`; ya se usa vía `universal-pattern-detector --with-semgrep`; versión no verificada) | `php/laravel/security` tiene 11 reglas: active-debug-code (solo `putenv/config/$_ENV` con debug=true en código), api-route-sql-injection, blade-form-missing-csrf, cookie-http-only, cookie-long-timeout, cookie-null-domain, cookie-same-site, cookie-secure-set, **dangerous-model-construction** (`$guarded = []` en un Model), sql-injection (where/orderBy/whereRaw/selectRaw con entrada) y unsafe-validator (`Rule::unique()->ignore($request…)`). Ojo: la licencia de las reglas del registro es Commons Clause + LGPL. Sirve para uso interno, pero no hay que redistribuirlas dentro del paquete. | registry.semgrep.dev, github semgrep-rules |
| **Pest arch v4** (instalado) | `ArchPresets/Security.php` prohíbe md5, sha1, uniqid, rand, mt_rand, tempnam, str_shuffle, shuffle, array_rand, eval, exec, shell_exec, system, passthru, create_function, **unserialize**, extract, mb_parse_str, dl y assert. `ArchPresets/Laravel.php` prohíbe dd/ddd/dump/**env**/exit/ray, exige **ShouldQueue en `App\Mail` y `App\Jobs`** (`:98-116`) y fija sufijos y herencias. Existen también los presets `Strict`, `Php` y `Relaxed`, y las expectativas `toUseStrictTypes()` (`Expectation.php:521`), `toUseStrictEquality()` y `toHaveAttribute()`. | vendor |
| **Composer** | `composer audit` (el paquete ya lo corre en CI). Desde 2.9, `audit.block-insecure` viene activo por omisión y existe `audit.block-abandoned`, que es opcional. `audit.abandoned` vale `fail` desde 2.7. En 2.10 todo esto se unifica bajo `config.policy`. Estas cifras salen de blogs, no de la documentación oficial: **verificar**. | blog.packagist.com, symfonycasts |
| **roave/security-advisories** | Metapaquete con `conflict` que impide instalar versiones vulnerables. No lo verifiqué esta vez. Con `block-insecure` de Composer 2.9+ queda en buena parte redundante. | sin verificar |
| **Rector** | Refactor automático, no hace detección de seguridad. No aplica como candado. | — |

Conclusión del contraste:
- **Taint** (SQLi, SSRF, redirección abierta, unserialize, path traversal, XSS): lo cubre Psalm 7 + plugin-laravel, y
  Semgrep en parte. **No conviene reimplementarlo con regex en candados.**
- Lo que **ninguna** herramienta externa hace es comprobar **comportamiento en ejecución** de la app arrancada:
  middleware real de cada ruta, configuración resuelta para producción, policies que Filament consulta de verdad, modo
  estricto de Eloquent activo, cabeceras servidas. Ahí está el valor diferencial del paquete, y es su mismo patrón:
  `CookieDeRecordarInerte` y `ProxiesDeConfianza`.

#### 3. Brecha priorizada (no repite H-01..H-08)

Columnas: **Esf.** = esfuerzo S/M/L · **César** = cambio de alcance que necesita su decisión · **Choque** = cruce con
H-01..H-08 · **Ver.** = versión sugerida. En 0.x el caret no sube de minor, así que cada mejora que puede poner suites
en rojo va en minor nuevo.

##### CAN-W01: Toda ruta `web` que muta tiene CSRF, y toda ruta no pública tiene `auth`
- **Evidencia:** ausente. `PreventRequestForgery` y `validateCsrfTokens` no aparecen en `src/`. Laravel 13 trae
  `PreventRequestForgery` con `except()`, `useOriginOnly()` y `allowSameSite()` estáticos
  (`vendor/.../Foundation/Http/Middleware/PreventRequestForgery.php:261-287`) y
  `Middleware::preventRequestForgery(except:, originOnly:, allowSameSite:)` (`Foundation/Configuration/Middleware.php:605`).
- **Cómo:** recorrer `Route::getRoutes()` con `gatherMiddleware()`. Sin auth: toda ruta que no esté en una lista
  pública declarada (`publicas: ['/' => 'motivo']`). Sin CSRF: hacer un POST sin token a cada ruta que muta, esperar
  419 y fallar si hay `except` sin motivo o `allowSameSite` sin motivo.
- **Fuente externa:** Semgrep `laravel-blade-form-missing-csrf` solo mira formularios Blade. Enlightn tenía algo
  parecido (sin verificar, y está abandonado). Ninguna herramienta lo hace con la app arrancada.
- **Impacto:** alto. Cierra IDOR y CSRF por ruta olvidada. **Esf.** M · **César** no · **Choque** no (H-08 prueba la
  cookie en rutas de acceso; este mira middleware) · **Ver.** 0.3.0, fuera de `todos()` hasta medir.

##### CAN-W02: Las rutas públicas que reciben datos y las de autenticación tienen throttle
- **Evidencia:** ausente (`grep throttle src/` no da resultados). Es una regla del ecosistema en el CLAUDE.md global
  ("throttle donde aplique").
- **Cómo:** en las rutas POST sin `auth`, más las de login, MFA, reset y contacto, exigir middleware `throttle:*` o un
  `RateLimiter::for` nombrado. Prueba de comportamiento: N+1 peticiones dan 429.
- **Fuente externa:** ninguna herramienta lo cubre. **Impacto:** alto (fuerza bruta y abuso de formularios). **Esf.** S-M
  · **César** no · **Choque** depende de H-04: con proxies comodín el throttle por IP se evade, así que hay que ordenar
  el trabajo tras H-04 · **Ver.** 0.3.0.

##### CAN-W03: Ningún modelo queda abierto a asignación masiva
- **Evidencia:** ausente (`grep guarded/unguard src/` no da resultados).
- **Cómo:** reflexión sobre cada clase de `app/Models`. Falla si `getGuarded() === []` y `getFillable() === []`, o si
  `Model::isUnguarded()` (`GuardsAttributes.php:166`) es `true` después del arranque. Admite `excepciones: [Modelo => motivo]`.
- **Fuente externa:** Semgrep `laravel-dangerous-model-construction` (verificado: `$guarded = [];` en una clase que
  extiende Model, solo sintáctico, no ve traits ni padres ni `unguard()`). La reflexión sí los ve.
- **Impacto:** alto. **Esf.** S · **César** no · **Choque** no · **Ver.** 0.3.0.

##### CAN-W04: Eloquent estricto fuera de producción
- **Evidencia:** ausente en el paquete. En `hefesto-scaffold/app/Providers/AppServiceProvider.php:277` solo está
  `Model::preventLazyLoading(! isProduction())`. Faltan `preventSilentlyDiscardingAttributes` y
  `preventAccessingMissingAttributes`. La API está en `Eloquent/Model.php:577` (`shouldBeStrict`) y `:2688-2718`.
- **Cómo:** con la app de test arrancada, exigir `Model::preventsLazyLoading()`,
  `preventsSilentlyDiscardingAttributes()` y `preventsAccessingMissingAttributes()`. Detecta N+1 y asignación masiva
  silenciosa en la suite.
- **Fuente externa:** ninguna lo exige; Larastan `checkModelProperties` está apagado. **Impacto:** medio, en rendimiento
  (INP/N+1) y en integridad. **Esf.** S · **César** no, pero el scaffold quedaría en rojo: entra fuera de `todos()` ·
  **Choque** no · **Ver.** 0.3.0.

##### CAN-W05: Integrar taint en lugar de reimplementarlo (SQL crudo, SSRF, redirección abierta, unserialize, path traversal, XSS)
- **Evidencia:** ausente (`whereRaw`, `DB::raw`, `Http::`, `redirect`, `unserialize` no aparecen en `src/`).
- **Cómo:** el paquete no reimplementa el taint. Añade un **metacandado** `elAnalisisDeTaintCorre`, en la misma línea
  que `LaBateriaSeEjecuta`. Comprueba que el consumidor tiene `psalm.xml` con `psalm/plugin-laravel` y sin
  `runTaintAnalysis="false"`, o, como alternativa, que su CI llama a `semgrep --config p/laravel` (o reglas propias
  equivalentes) con salida SARIF.
- **Alternativa mínima, sin dependencia nueva:** un candado AST (php-parser, que H-02 ya hace dependencia directa) para
  el patrón más común: `whereRaw/selectRaw/orderByRaw/havingRaw/DB::raw/DB::statement/unprepared` con un argumento que
  no es literal ni tiene bindings. Es sintáctico y da falsos positivos, así que necesita supresión con motivo.
- **Fuente externa:** Psalm 7 + plugin-laravel 4.24.0 cubre todo lo anterior con SARIF y baseline. Semgrep cubre SQLi.
- **Impacto:** muy alto (la clase OWASP número 1). **Esf.** M (metacandado) o L (adoptar Psalm en los sistemas) ·
  **César: sí.** Adoptar Psalm 7 añade una herramienta que mantiene una sola persona y una segunda pasada de análisis en
  CI; adoptar Semgrep en CI implica una licencia con Commons Clause en las reglas del registro · **Choque** no ·
  **Ver.** 0.4.0.

##### CAN-W06: Configuración segura resuelta para producción (sesión, cookies, debug, hashing)
- **Evidencia:** ausente (`same_site`, `http_only`, `APP_DEBUG` no aparecen en `src/`). Es el mismo problema de fondo
  que H-04: los candados leen la configuración de `testing`, no la de producción.
- **Cómo:** cargar `config/*.php` con un entorno de producción simulado (`APP_ENV=production` + `.env.example` o el
  `.env.production.example` del despliegue) y afirmar:
  - `app.debug === false`
  - `session.secure === true`, `http_only === true`, `same_site ∈ {lax, strict}`, `session.encrypt` según la regla
    del ecosistema
  - `hashing.bcrypt.rounds ≥ 12` o argon2id
  - `app.key` no vacía en el ejemplo
  - `APP_DEBUG=false` en Dockerfile y compose
- **Fuente externa:** las reglas `laravel-cookie-*` y `active-debug-code` de Semgrep solo ven llamadas en el código, no
  la configuración resuelta. **Impacto:** alto. **Esf.** M · **César** no · **Choque** sí con H-04: comparte la técnica
  de «evaluar la config como en producción». Conviene extraer el helper *después* de H-04 y reutilizarlo · **Ver.** 0.4.0.

##### CAN-W07: Cabeceras de seguridad y CSP servidas de verdad
- **Evidencia:** `SinCdnDeFuentesNiIconos.php` lee la CSP, pero solo para buscar hosts de fuentes. No mira
  `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`/`X-Frame-Options`, HSTS, `unsafe-inline`, `unsafe-eval`
  ni `*`.
- **Cómo:** hacer GET a la portada, al login y al panel (todos los `Filament::getPanels()`) y afirmar las cabeceras,
  con una lista permitida y su motivo.
- **Fuente externa:** ninguna estática lo ve. Solo herramientas DAST (ZAP), que no forman parte de la suite.
  **Impacto:** medio-alto. **Esf.** S-M · **César** no · **Choque** no con H-01..08; amplía H-09 (BAJA, fuera del
  trabajo en curso) · **Ver.** 0.3.0.

##### CAN-W08: Las páginas, widgets y clusters de Filament y las acciones de Livewire tienen autorización
- **Evidencia:** H-01 solo cubre Resources. Fuera de su alcance quedan RelationManagers, `reorder` y `replicate`
  (`siguientes.md`). **Nadie** mira las Pages, Widgets y Clusters propios: `canAccess()` existe en
  `Pages/Concerns/CanAuthorizeAccess.php` y `Clusters/Cluster.php`.
- **Cómo:** para cada página o widget registrado en cada panel que no hereda de un Resource, exigir que sobreescriba
  `canAccess()`/`canView()`, o que el panel sea estricto.
- **Fuente externa:** ninguna. **Impacto:** alto (IDOR en el panel). **Esf.** M · **César** no · **Choque:** va en un
  candado nuevo, no en `NingunResourceSinAutorizacion`; mezclar después de H-01. Los RelationManagers siguen siendo
  resto de H-01 y no los propongo · **Ver.** 0.4.0.

##### CAN-W09: Propiedades públicas de Livewire que llevan identificadores tienen `#[Locked]`
- **Evidencia:** ausente. `vendor/livewire/livewire/src/Attributes/Locked.php` y `Authorize.php` existen (Livewire v4.4.8).
- **Cómo:** reflexión sobre los componentes de `app/Livewire` (y los de Filament propios). Toda propiedad pública
  `int|string` cuyo nombre termina en `id`/`Id`/`_id`, o tipada como un Model, sin `#[Locked]`, falla salvo excepción
  con motivo. Los Models tipados se rehidratan desde el id, y ese id es manipulable si no se autoriza en la acción.
- **Fuente externa:** ninguna (ni Psalm ni Semgrep tienen el modelo de estado de Livewire). **Impacto:** alto, porque
  Livewire es el stack por omisión del ecosistema. **Esf.** M · **César** no · **Choque** no · **Ver.** 0.4.0.

##### CAN-W10: Eloquent no viaja a Inertia sin Data class (regla del ecosistema)
- **Evidencia:** ausente (`Inertia` no aparece en `src/`). La regla está en el CLAUDE.md global: "Eloquent nunca viaja
  a Inertia sin Data class".
- **Cómo:** la forma robusta es una **regla PHPStan propia** distribuida por el paquete (`extension.neon`):
  `Inertia::render()`/`inertia()` cuyo array de props tiene algún valor de tipo `Model|Collection<Model>|Paginator<Model>`
  da error. PHPStan ya resuelve los tipos, y una regex no puede. Una variante en ejecución (interceptar las props en
  tests de Feature) es posible, pero solo ve las rutas que se ejercitan.
- **Fuente externa:** ninguna. **Impacto:** alto en exfiltración: atributos ocultos, PII y columnas nuevas salen al
  cliente. **Esf.** M-L · **César: sí.** El paquete pasaría a ser también una extensión de PHPStan, y cambia su
  identidad de "tests heredables" · **Choque** no · **Ver.** 0.5.0.

##### CAN-W11: PII cifrada en reposo (Ley 21.719)
- **Evidencia:** ausente (`encrypted` no aparece en `src/`). El CLAUDE.md global dice que los datos personales
  sensibles van con `EncryptedSeguro`.
- **Cómo:** dos capas. Una declarativa por sistema, `piiCifrada([Modelo::class => ['rut', 'telefono']])`, que exige
  cast `encrypted*`/`EncryptedSeguro` vía `getCasts()`. Otra heurística: columnas reales del esquema de test cuyo
  nombre está en una lista (rut, run, telefono, direccion, fecha_nacimiento, diagnostico…) sin cast cifrado fallan
  salvo excepción con motivo y base de licitud.
- **Fuente externa:** ninguna. **Impacto:** alto (cumplimiento legal). **Esf.** M · **César: sí.** Hay que definir la
  lista de nombres por omisión y si cuenta `EncryptedSeguro` (vive en otro paquete) · **Choque** no · **Ver.** 0.4.0.

##### CAN-W12: Ni logs ni excepciones cargan PII o secretos
- **Evidencia:** ausente (`Log::` no aparece en `src/`).
- **Cómo:** con AST, `Log::*`, `logger()`, `report()` y `info()` cuyo contexto incluye `$request->all()`,
  `->input('password'|'token'|…)` o `$user->toArray()`. En ejecución: `config('logging')` sin canal hacia un destino
  ajeno (es lo mismo que H-05, pero para logs) y `#[\SensitiveParameter]` en los métodos que reciben contraseñas o tokens.
- **Fuente externa:** las fuentes `user_secret`/`system_secret` de Psalm cubren parte, si se adopta W05. **Impacto:**
  medio-alto. **Esf.** S-M · **César** no · **Choque:** H-05 cubre solo excepciones hacia Sentry; esto lo complementa,
  y conviene mezclarlo después · **Ver.** 0.4.0.

##### CAN-W13: Subidas de archivos acotadas
- **Evidencia:** ausente (`mimes` no aparece en `src/`).
- **Cómo:** con AST, cada `FileUpload::make()`/`SpatieMediaLibraryFileUpload` sin `->acceptedFileTypes()` y
  `->maxSize()`, y con disco `public` sin `->visibility('private')` donde aplique. Las reglas `file|image` de Livewire,
  FormRequest y `#[Validate]` sin `mimes|mimetypes` y `max`. `->store()` sobre `$request->file()` sin validación previa
  en el mismo método.
- **Fuente externa:** ninguna (Psalm `file` cubre path traversal, no tipo ni tamaño). **Impacto:** alto (RCE o XSS por
  archivo subido, y DoS). **Esf.** M · **César** no · **Choque** no · **Ver.** 0.4.0.

##### CAN-W14: Metacandado de herramientas conectadas (PHPStan, Larastan, Composer)
- **Evidencia:** ausente. Ningún candado mira el `phpstan.neon` ni la configuración de Composer del consumidor.
  `NoEnvCallsOutsideOfConfig` existe y está activo por omisión en Larastan (`extension.neon:13`), pero solo vale si el
  consumidor incluye la extensión y no lo apaga.
- **Cómo:** en el consumidor exigir:
  - `phpstan.neon` incluye larastan, nivel ≥ 8, `noEnvCallsOutsideOfConfig` no está en `false`, y ningún
    `ignoreErrors` va sin comentario
  - `composer.json` no pone `audit.block-insecure: false` y tiene `audit.abandoned: fail` (o `policy` en 2.10)
  - el CI corre `composer audit`
- **Fuente externa:** las mismas herramientas; el metacandado solo evita que se desconecten. **Impacto:** alto por
  palanca: todo lo de Larastan y Composer pasa a ser obligatorio. **Esf.** S · **César** no · **Choque** no ·
  **Ver.** 0.3.0.

##### CAN-W15: Exponer los presets arch de Pest en lugar de reescribirlos
- **Evidencia:** ausente en el paquete y en `hefesto-scaffold/tests`: no encontré ningún `arch()` ni `preset()`.
- **Cómo:** `Candados::arquitectura()` registra en el consumidor `arch()->preset()->security()->ignoring([...])`, y
  del preset Laravel un subconjunto: sin `dd/dump/ray/env/exit` y ShouldQueue en Mail y Jobs. Se queda fuera lo
  opinable, como la lista de métodos de los controladores. Suma `expect('App')->toUseStrictTypes()`. Esto cubre
  `unserialize`, `eval`, `exec`, `md5` y `rand` sin código propio.
- **Fuente externa:** Pest v4 `ArchPresets/Security.php` y `Laravel.php:98-168` (verificados en vendor).
  **Impacto:** medio. **Esf.** S · **César** no · **Choque** no · **Ver.** 0.3.0.

##### CAN-W16: ¿Panel estricto obligatorio? (`->strictAuthorization()`)
- **Evidencia:** `Panel/Concerns/HasAuth.php:691-698`. H-01 da por bueno un panel estricto, pero no lo exige.
- **Cómo:** un candado que exige `isAuthorizationStrict()` en todos los paneles. Así Filament falla cerrado ante
  cualquier habilidad ausente, ahora y en las versiones futuras.
- **Impacto:** alto por defensa en profundidad. **Esf.** S · **César: sí.** Es una decisión de política y rompe
  paneles que hoy dependen del `allow()` implícito · **Choque:** complementa H-01 sin tocar su archivo; mezclar después ·
  **Ver.** 0.4.0.

##### CAN-W17: Ids de regla estables, excepciones con motivo y vencimiento, y salida JSON
- **Evidencia:** solo `PwaSinRestosDelScaffold` acepta `excepciones` (ver `Candados.php:67`). Ningún candado tiene id,
  no hay salida que una máquina lea y no hay baseline.
- **Cómo:**
  - un id estable por regla (`HEF-SEED-001`…) al principio del mensaje
  - `Candados::excepciones(['HEF-XXX' => ['ruta|clase' => ['motivo' => …, 'vence' => '2027-03-01']]])`; una excepción
    vencida falla
  - un reportero opcional que escribe `build/candados.json` (y SARIF 2.1.0 si se quiere, para el panel de vigilancia)
    desde un hook de Pest o a partir de `--log-junit`
- **Fuente externa:** Psalm, PHPStan y Semgrep tienen baseline y SARIF; es el estándar del sector. **Impacto:** medio
  en DX y adopción: sin excepciones con motivo, un candado ruidoso termina desactivado (el propio
  `Candados.php:201-206` lo reconoce). **Esf.** M · **César** no · **Choque:** toca los mensajes de todos los candados,
  así que debe ir **después** de mezclar H-01..H-08 · **Ver.** 0.5.0.

##### CAN-W18: Rendimiento del propio candado en CI
- **Evidencia:** no lo medí (no ejecuté nada). Cada candado lee y escanea sus archivos por separado. Tras H-02/H-03 dos
  candados parsean PHP sin caché compartida; el plan lo decide así a propósito («dos usos no justifican un helper»).
  `CookieDeRecordarInerte` usa base de datos y HTTP.
- **Cómo:** medir con `pest --profile` en un consumidor real. Si W03, W05, W09, W12 y W13 añaden más usos del AST,
  extraer un índice compartido por proceso (archivo → AST, con clave mtime) y un `->group('candados')` para poder
  correrlos aparte (`--group`/`--parallel`).
- **Impacto:** bajo hoy y medio cuando haya 6 o más candados AST. **Esf.** S · **César** no · **Choque:** después de
  H-02/H-03 · **Ver.** 0.4.x.

##### CAN-W19: Niveles en lugar de una lista blanca manual (adopción)
- **Evidencia:** `todos()` registra 9 de 12 (`Candados.php:43-54`). H-10 ya documenta esto y no está en H-01..H-08,
  así que no lo repito como hallazgo. La brecha es de diseño: con W01..W16 serían alrededor de 25 candados.
- **Cómo:** `Candados::todos()` queda en el núcleo estable. `Candados::estrictos()` suma los nuevos.
  `Candados::nivel(2)`. Un candado que no está en el nivel activo se registra como `->todo()` visible, con el motivo,
  en vez de desaparecer.
- **Impacto:** medio. **Esf.** S · **César: sí** (política de adopción) · **Choque:** solapa con H-10 (fuera del
  trabajo en curso) · **Ver.** 0.3.0.

##### CAN-W20: Documentación e i18n
- **Evidencia:** el README tiene una tabla de una línea por candado. Los mensajes están en español, escritos en duro y
  sin la remediación separada.
- **Cómo:**
  - una página por id de regla (W17) con su porqué, el vector, cómo arreglarlo y cómo hacer una excepción
  - los mensajes en un catálogo (`lang/es/candados.php`) solo si algún día se publica fuera de Hefesto; hoy **no lo
    recomiendo**, porque todo el ecosistema trabaja en español y lo único que añade es indirección
  - el código está en español, contra la regla global de identificadores en inglés; es una convención consolidada del
    paquete y no propongo cambiarla
- **Impacto:** bajo. **Esf.** S · **César** no · **Choque** no · **Ver.** 0.5.0.

#### 4. Lo que **no** conviene hacer como candado (ya lo cubre otra herramienta)

| Tema | Quién lo cubre | Acción en candados |
|---|---|---|
| `env()` fuera de config | Larastan `NoEnvCallsOutsideOfConfig` (activo por omisión) y el preset Laravel de Pest | solo W14 (que no se apague) |
| `unserialize`, `eval`, `exec`, `md5`, `rand` | Pest `preset()->security()` | W15 |
| Jobs y Mail sin ShouldQueue | Pest `preset()->laravel()` (`Laravel.php:98-116`) | W15 (subconjunto) |
| SQLi, SSRF, redirección abierta, XSS por taint | Psalm 7 + plugin-laravel, Semgrep `p/laravel` (SQLi) | W05 (integrar, no copiar) |
| Dependencias vulnerables o abandonadas | `composer audit`, `block-insecure` | W14 |
| `setcookie`/`Cookie::make` inseguros en el código | Semgrep `laravel-cookie-*` | W06 mira la config resuelta, que Semgrep no ve |

#### 5. Orden sugerido

1. **0.3.0**, tras mezclar H-01..H-08: W14, W15, W03, W04, W01, W02, W07, W19.
2. **0.4.0:** W06 (reutiliza la técnica de H-04), W08, W09, W12, W13, W11 (necesita a César), W16 (necesita a César),
   W18.
3. **0.5.0:** W17, W10 (necesita a César), W20. W05 con Psalm cuando César lo apruebe; su variante mínima con AST
   puede ir en 0.4.0.

Decisiones que necesitan a César: W05 (Psalm o Semgrep como dependencia o paso de CI), W10 (el paquete pasa a ser
también una extensión de PHPStan), W11 (lista de PII por omisión), W16 (panel estricto obligatorio), W19 (política de
niveles).

Aviso de entidad: el gemelo `laravel-muni-candados` necesitará el mismo análisis. Hay que hacerlo desde una sesión muni.

#### Fuentes
- [Psalm: Security Analysis](https://psalm.dev/docs/security_analysis/)
- [vimeo/psalm en Packagist](https://packagist.org/packages/vimeo/psalm)
- [psalm/plugin-laravel en Packagist](https://packagist.org/packages/psalm/plugin-laravel)
- [enlightn/enlightn en Packagist (abandonado)](https://packagist.org/packages/enlightn/enlightn)
- [jorijn/laravel-security-checker](https://packagist.org/packages/jorijn/laravel-security-checker)
- [semgrep-rules php/laravel/security](https://github.com/semgrep/semgrep-rules/tree/develop/php/laravel/security)
- [Semgrep: laravel-sql-injection](https://registry.semgrep.dev/rule/php.laravel.security.laravel-sql-injection.laravel-sql-injection)
- [Semgrep: laravel-unsafe-validator](https://registry.semgrep.dev/rule/php.laravel.security.laravel-unsafe-validator.laravel-unsafe-validator)
- [Composer 2.9 Release](https://blog.packagist.com/composer-2-9/) · [Composer 2.10 Release](https://blog.packagist.com/composer-2-10-release/)
- [PHPStan 2.0 (nivel 10)](https://phpstan.org/blog/phpstan-2-0-released-level-10-elephpants) · [What is bleeding edge](https://phpstan.org/blog/what-is-bleeding-edge) · [phpstan-strict-rules](https://packagist.org/packages/phpstan/phpstan-strict-rules)
- vendor local: `pestphp/pest/src/ArchPresets/{Security,Laravel}.php`, `larastan/larastan/{extension.neon,src/Rules}`, `laravel/framework/.../PreventRequestForgery.php`, `Eloquent/Model.php`, `filament/filament/src/Panel/Concerns/HasAuth.php`, `livewire/livewire/src/Attributes/`.


## Anexo D — Dossier externo verificado

### Dossier externo: auth, MFA y chequeos estáticos (verificado al 2026-12-01)

Convención: **[V]** = leído en la fuente citada; **[V-búsq]** = solo en un resumen de búsqueda o fuente secundaria;
**no verificado** = no se confirmó. Las citas textuales son fragmentos cortos.

#### A) NIST SP 800-63B-4

- **Estado:** SP 800-63B-4 **final**, publicada en **julio de 2025**. Historial: "07/31/25: SP 800-63B-4 (Final)". Reemplaza a SP 800-63B (2020). Sin erratas listadas. [V] https://csrc.nist.gov/pubs/sp/800/63/b/4/final
- La 800-63B anterior se retiró el 2025-08-01. [V-búsq] El texto HTML vigente está en https://pages.nist.gov/800-63-4/sp800-63b.html (todo lo que sigue sale de ahí). [V]
- **Contraseñas (§3.1.1.2):**
  - Mínimo de **15** caracteres si la contraseña es el único factor, y **8** si solo se usa dentro de MFA (ítem 1).
  - El máximo admitido "SHOULD" ser de al menos **64** caracteres (ítem 2).
  - "SHALL NOT impose other composition rules" (ítem 5; también §3.1.1.1).
  - "SHALL NOT require subscribers to change passwords periodically", salvo que haya evidencia de compromiso (ítem 6).
  - Las contraseñas nuevas se comparan con una lista de bloqueo de contraseñas "commonly used, expected, or compromised", usando la contraseña entera y no subcadenas. [V]
  - Se debe permitir pegar y usar gestores: "SHALL allow the use of password managers and autofill" y "SHOULD permit … paste". [V]
- **Límite de intentos (§3.2.2):** como máximo **100** fallos consecutivos por autenticador; se permiten límites más bajos. Si el suscriptor no puede autenticarse, se aplica la recuperación de §4.2. [V]
- **Autenticadores restringidos (§3.2.9):**
  - Hoy el único es la PSTN (SMS o voz) como OOB (§3.1.3.3).
  - Obligaciones: "Offer subscribers at least one alternative authenticator that is not restricted", aviso "meaningful notice" sobre los riesgos, y un plan de migración en el DIAS. [V]
  - Correo: "SHALL NOT be used for out-of-band authentication" (§3.1.3.2). [V]
- **Resistencia a phishing:**
  - AAL2 (§2.2.2): "SHALL offer at least one phishing-resistant authentication option".
  - AAL3 (§2.3.2): "SHALL provide phishing resistance" y una clave privada no exportable.
  - Las definiciones están en §3.2.5. [V]
- **Passkeys sincronizables:** se definen en §3.1.7, con requisitos normativos en el Apéndice B; están **integradas en la -4**. [V]
  - No sirven en AAL3: "SHALL NOT be used at AAL3" (§2.3.2), porque sus claves son "inherently exportable" (§3.2.13). [V]
  - El suplemento 800-63Bsup1 (abril de 2024) quedó retirado el 2025-08-01 y reemplazado por la -4. [V-búsq] https://csrc.nist.gov/pubs/sp/800/63/b/sup/final
  - No leí el texto del Apéndice B, así que su detalle queda **no verificado**.
- **Reautenticación (§2.x.3)** [V]:

  | AAL | Plazo total | Inactividad |
  |---|---|---|
  | AAL1 (§2.1.3) | ≤ 30 días (SHOULD) | opcional |
  | AAL2 (§2.2.3) | ≤ 24 h (SHOULD) | ≤ 1 h (SHOULD) |
  | AAL3 (§2.3.3) | ≤ 12 h (SHALL) | ≤ 15 min (SHOULD) |

- **Sesiones (§5):**
  - §5.1 vínculos de sesión: un secreto bearer "SHOULD NOT" sobrevivir a reinicios, y la cookie "SHALL NOT" reemplazar la autenticación.
  - §5.2: al vencer cualquiera de los dos plazos, "the session SHALL be terminated"; la actividad reinicia el plazo de inactividad.
  - §5.3: el monitoreo de sesión es opcional y exige evaluación de privacidad. [V]
- **Recuperación de cuenta (§4.2, nueva en -4 y dentro de 63B):** códigos guardados (§4.2.1.1), códigos emitidos (§4.2.1.2), contactos de recuperación y nueva verificación de identidad. En AAL2 se exigen dos códigos de métodos distintos, o un código más un autenticador de un factor, o una nueva verificación. "An account recovery event always causes one or more notifications". [V]
- **Notificaciones al suscriptor** [V]:
  - Al agregar un autenticador: "the CSP SHALL notify the subscriber" (§4.1.2.1). Se deben permitir varios autenticadores.
  - Al invalidar uno: SHOULD notificar (§4.5).
  - §4.6: como mínimo **dos** direcciones de notificación por cuenta, con instrucciones claras y datos de contacto.
  - §3.2.1: mecanismo para invalidar de inmediato un autenticador reportado como perdido o robado.

#### B) OWASP ASVS 5.0

- **Existe:** v5.0.0, lanzada el **30 de mayo de 2025** en Global AppSec EU Barcelona; es la versión estable vigente. [V-búsq] https://owasp.org/www-project-application-security-verification-standard/
- **Capítulos** (tag v5.0.0): V6 Authentication, V7 Session Management, V8 Authorization, más V9 Self-contained Tokens y V10 OAuth/OIDC. [V] https://github.com/OWASP/ASVS/tree/v5.0.0/5.0/en
- **V6 Authentication** [V] https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x15-V6-Authentication.md
  - Secciones: 6.1 Documentation · 6.2 Password Security · 6.3 General · 6.4 Factor Lifecycle and Recovery · 6.5 General MFA · 6.6 Out-of-Band · 6.7 Cryptographic · 6.8 IdP.
  - Contraseñas:
    - 6.2.1 (L1): mínimo 8 caracteres.
    - 6.2.9 (L2): permitir al menos 64.
    - 6.2.5 (L1): sin reglas de composición.
    - 6.2.7 (L1): permitir pegar, ayudantes del navegador y gestores.
    - 6.2.4 (L1): contrastar con las 3000 contraseñas más comunes.
    - 6.2.12 (L2): contrastar con "a set of breached passwords".
  - Ataques: 6.3.1 (L1) defensas contra credential stuffing y fuerza bruta; 6.6.3 (L2) rate limiting del OOB; 6.6.4 (L3) contra push bombing.
  - MFA y factores:
    - 6.3.3: MFA obligatorio en L2; en L3, un factor de hardware.
    - 6.6.1: PSTN aceptado con condiciones en L2, prohibido en L3.
    - 6.3.6 (L3): el correo no sirve como factor.
    - 6.5.5 (L2): OOB vive como máximo **10 min** y TOTP **30 s**.
  - Notificaciones: 6.3.5 (L3) avisar de intentos sospechosos, exitosos o no; 6.3.7 (L3) avisar tras cambios de credenciales, como un reseteo.
  - Recuperación: 6.4.3 (L2) reseteo seguro; 6.4.4 (L2) si se pierde un factor MFA, repetir la verificación de identidad.
- **V7 Session Management** [V] https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x16-V7-Session-Management.md
  - 7.2.4 (L1): emitir un token nuevo al autenticarse y al reautenticarse.
  - 7.3.1 y 7.3.2 (L2): plazo de inactividad y vida absoluta máxima de la sesión.
  - 7.4.1 (L1): la sesión no se puede usar después del logout. 7.4.2 (L1): cerrar todas las sesiones al deshabilitar o borrar la cuenta.
  - 7.4.3 (L2): ofrecer cerrar las demás sesiones tras cambiar factores.
  - 7.5.1 (L2): reautenticación completa antes de cambiar atributos sensibles.
  - 7.5.2 (L2): el usuario ve sus sesiones y las cierra, reautenticándose con al menos un factor.
- **V8 Authorization** [V] https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x17-V8-Authorization.md
  - 8.2.1 (L1): acceso a funciones solo con permiso explícito.
  - 8.2.2 (L1): acceso a datos específicos solo con permiso explícito (IDOR).
  - 8.2.3 (L2): acceso a nivel de campo.
  - 8.3.1 (L1): las reglas se aplican en una capa de servicio confiable.
  - 8.2.4 (L3): controles adaptativos según el contexto.

#### C) WCAG 2.2

- **3.3.8 Accessible Authentication (Minimum), nivel AA** [V] https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
  - Ningún paso puede exigir una prueba de función cognitiva, como recordar o transcribir, salvo que exista una de estas cuatro salidas: (1) Alternative, otro método sin prueba cognitiva; (2) Mechanism que asista, como pegar o un gestor; (3) Object Recognition; (4) Personal Content.
  - Sirven: copiar y pegar ("can be relied on to avoid transcription"), campos que dejen autocompletar al navegador y a los gestores (H100), enlace mágico por correo (G218) y WebAuthn como alternativa, que la guía menciona como técnica futura sin numerar. Los métodos del sistema operativo (huella, rostro, PIN) no cuentan como prueba cognitiva.
  - OTP: "manual transcription of a verification code is not compliant", así que el código tiene que poder pegarse. Los campos de un dígito por casilla que bloquean pegar son un ejemplo de fallo (F109).
  - Bloquear pegar o pedir solo algunos caracteres (el 1°, 3° y 5°) incumple el criterio.
  - CAPTCHA: debe haber un método sin prueba cognitiva. Reconocer objetos se admite en AA, pero los acertijos matemáticos no.
- **3.3.9 (Enhanced), nivel AAA:** igual que 3.3.8, pero **sin** las excepciones de Object Recognition y Personal Content. [V] (mismo URL)
- **3.3.7 Redundant Entry, nivel A:** lo ya ingresado en el mismo proceso se autocompleta o queda disponible para seleccionar.
  - Excepciones: que repetirlo sea esencial, que lo exija la seguridad o que el dato ya no sea válido.
  - La guía cita como excepción de seguridad no mostrar ni copiar la contraseña y confirmar una contraseña nueva. [V] https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html
- **2.2.1 Timing Adjustable, nivel A:** todo límite de tiempo se puede apagar, ajustar (al menos 10 veces el valor por defecto) o extender (aviso con al menos 20 s y una acción simple).
  - Excepciones: tiempo real, límite esencial o límite mayor a 20 h.
  - Los límites que se ponen por seguridad **sí** cuentan; aplican G198 y G133 para los tiempos de sesión.
  - Un TOTP puede caer en la excepción de "esencial", pero igual le aplican 3.3.7 y 3.3.8. [V] https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html
  - Para un OTP por correo con vencimiento, eso implica permitir reenviar u obtener un código nuevo. Es una inferencia mía, no un texto de la guía.

#### D) Ley 21.719 (Chile)

Fuente primaria: Diario Oficial N° 44.023, viernes **13 de diciembre de 2024**, CVE 2583630. [V] https://www.diariooficial.interior.gob.cl/publicaciones/2024/12/13/44023/01/2583630.pdf

- **Vigencia (VERIFICADO en BCN, idNorma 1230520):** la **Ley 21.855**, publicada en el D.O. N° 44.606 el **lunes 23 de noviembre de 2026** (CVE 2907953), reemplazó en el artículo primero transitorio la fecha original ("día primero del mes vigésimo cuarto posterior a la publicación", es decir el 1-dic-2026) por **"15 de octubre de 2027"**. [V] https://www.diariooficial.interior.gob.cl/publicaciones/2026/11/23/44606/01/2907953.pdf
  - Esa misma ley amplía el Consejo Directivo de la Agencia de 3 a 5 consejeros (art. 30 quáter). [V]
  - Conclusión: **hoy (2026-12-01) la ley 21.719 NO está vigente**; rige desde el 2027-10-15.
  - La promulgación del 19-nov-2026 solo la reporta impulsify.cl. [V-búsq]
- **Principios (art. 3°, texto que reemplaza al de la ley 19.628):**
  - Lista: a) licitud y lealtad · b) finalidad · c) **proporcionalidad**: los datos se limitan "estrictamente a aquéllos que resulten necesarios, adecuados y pertinentes" y se conservan solo el tiempo necesario, para luego suprimirlos o anonimizarlos · d) calidad · e) responsabilidad · f) **seguridad** · g) transparencia e información · h) confidencialidad. [V]
  - La minimización no aparece con ese nombre: está dentro de proporcionalidad y del **art. 14 quáter** (protección desde el diseño y por defecto: "por defecto, sólo … datos … estrictamente necesarios"). [V]
- **Derechos (art. 4°):** acceso, rectificación, supresión, oposición, **portabilidad** (art. 9°) y **bloqueo**. Son personales, intransferibles e irrenunciables. [V]
  - Procedimiento (art. 11): solicitud por correo, formulario o medio electrónico, con autenticación de identidad. El responsable acusa recibo y responde **a más tardar en 30 días corridos**, prorrogables una sola vez por 30 más. [V]
- **Deber de seguridad (art. 14 quinquies):** medidas técnicas y organizativas según el riesgo, entre ellas a) seudonimización y cifrado; b) confidencialidad, integridad, disponibilidad y resiliencia; c) restaurar rápido tras un incidente; d) evaluar las medidas con regularidad. Ante un incidente, **la carga de probar** las medidas recae en el responsable. [V]
- **Brechas (art. 14 sexies):**
  - Se reportan a la Agencia "por los medios más expeditos posibles y sin dilaciones indebidas" cuando hay "riesgo razonable para los derechos y libertades".
  - Hay que **registrar** cada comunicación: naturaleza, efectos, categorías, número aproximado de titulares afectados y medidas.
  - Si la brecha afecta datos sensibles, de menores de 14 años o financieros/comerciales, también se avisa **a cada titular** en lenguaje claro; si no es posible, por un aviso en un medio masivo nacional.
  - **La ley no fija un plazo en horas.** Las cifras de 48 a 72 h que circulan son recomendaciones de practicantes. [V]
- **Agencia de Protección de Datos Personales:** creada por el art. 30; sus funciones están en el art. 30 bis. [V] Según la búsqueda, todavía no está instalada. [V-búsq] https://iapp.org/news/a/protecci-n-de-datos-personales-puntos-pendientes-antes-de-la-entrada-en-vigor-de-la-reforma-en-chile

#### E) Productos (docs oficiales)

- **Auth0** (índice: https://auth0.com/docs/secure/attack-protection) [V]:
  - Breached Password Detection: bloquea contraseñas filtradas. https://auth0.com/docs/secure/attack-protection/breached-password-detection
  - Brute-force Protection: detecta demasiados intentos contra una misma cuenta. https://auth0.com/docs/secure/attack-protection/brute-force-protection
  - Suspicious IP Throttling: detecta muchas combinaciones de usuario y contraseña desde una misma IP. https://auth0.com/docs/secure/attack-protection/suspicious-ip-throttling
  - Bot Detection: muestra CAPTCHA si la IP es sospechosa. https://auth0.com/docs/secure/attack-protection/bot-detection
  - Adaptive MFA: pide MFA solo en logins riesgosos, con señales NewDevice, ImpossibleTravel y UntrustedIP; requiere plan Enterprise más el add-on. [V] https://auth0.com/docs/secure/multi-factor-authentication/adaptive-mfa
  - Aviso de "nuevo dispositivo": **no encontré una función nativa**; la comunidad lo arma con una post-login Action. [V-búsq] https://community.auth0.com/t/detect-user-login-from-different-device-or-location/115168
- **Clerk** [V salvo que se indique]:
  - Chequeo de filtraciones contra HIBP al fijar o cambiar la contraseña; si es filtrada pero correcta, pide resetearla al entrar. Activo por defecto; usa zxcvbn-ts como sugerencia. https://clerk.com/docs/guides/secure/password-protection-and-rules
  - Passkeys: se agregan después del registro y en producción requieren plan de pago. https://clerk.com/docs/guides/configure/auth-strategies/sign-up-sign-in-options
  - Bot protection: Cloudflare Turnstile solo en registros sospechosos (VPN, Tor, proxy). https://clerk.com/docs/guides/protect/bot-protection
  - Device Trust: segundo factor en dispositivos nuevos para usuarios sin MFA; incluido en todos los planes. https://clerk.com/docs/guides/protect/device-trust
  - Bloqueo tras fallos: https://clerk.com/docs/guides/protect/user-lockout
  - Reverification para acciones sensibles: https://clerk.com/docs/guides/secure/reverification
  - Correo al titular por un login nuevo, con botón para cerrar esa sesión: https://clerk.com/docs/guides/secure/best-practices/unauthorized-sign-in
  - Lista de "Active devices" en `<UserProfile />`: existe según el PR #8703 (`ActiveDevicesSection`), pero **no figura en la página de docs del componente** que leí. [V-búsq] https://github.com/clerk/javascript/pull/8703
- **WorkOS AuthKit Radar:** bloquea, pide un código por correo o avisa ante logins sospechosos. Detecta bots, fuerza bruta, viaje imposible y dispositivo no reconocido. [V] https://workos.com/docs/authkit/radar
- **Okta ThreatInsight:** evalúa las IP antes de la autenticación y luego registra, bloquea o ambas cosas. [V] https://help.okta.com/oie/en-us/content/topics/security/threat-insight/about-threatinsight.htm
  - Políticas adaptativas de Okta: **no verificado**.
- **Keycloak** (docs 26.8.2) [V] https://www.keycloak.org/docs/latest/server_admin/index.html
  - Detección de fuerza bruta con tres modos: Lockout permanently, Lockout temporarily y Lockout permanently after temporary lockout (`#password-guess-brute-force-attacks`).
  - WebAuthn passwordless, LoginLess y passkeys con UI condicional (`#passkeys_server_administration_guide`).
  - Step-up con mapeo ACR→LoA (`#_mapping-acr-to-loa-realm`, `#_step-up-flow`).
  - Ver y revocar sesiones de usuario (`#managing-user-sessions`).
  - Chequeo HIBP nativo: **no verificado**; no aparece en la parte leída.
- **Ory Kratos** [V]:
  - HIBP mediante la range API: `haveibeenpwned_enabled` activo por defecto, `haveibeenpwned_on_login` apagado por defecto y nunca bloquea, `max_breaches`, `identifier_similarity_check_enabled`; mínimo de 8 caracteres. https://www.ory.com/docs/concepts/password-policy
  - Privileged session (estilo "sudo"): `selfservice.flows.settings.privileged_session_max_age`; vencido el plazo, hay que reautenticarse. https://www.ory.com/docs/kratos/session-management/session-lifespan
  - Recuperación por `code` (recomendado) o `link` (obsoleto), y flujo de verificación. https://www.ory.com/docs/kratos/self-service/flows/account-recovery-password-reset
  - Passkeys con el método `passkey`: https://www.ory.com/docs/kratos/passwordless/passkeys

#### F) Ecosistema Laravel (docs 13.x, Packagist y código)

- **Versiones al 2026-12-01** (Packagist y GitHub releases) [V]:

  | Paquete | Versión | Fecha |
  |---|---|---|
  | laravel/framework | v13.45.0 | 2026-12-01 |
  | filament/filament | v5.12.4 | 2026-11-30 |
  | laravel/fortify | v1.44.0 | 2026-11-23 |
  | laravel/passkeys | v0.3.0 | 2026-11-10 |
  | jeffgreco13/filament-breezy | v3.2.9 | 2026-11-25 |
  | spatie/laravel-passkeys | 1.8.2 | — |

  - laravel/fortify requiere Laravel ^12|^13 y `laravel/passkeys ^0.3.0`.
  - laravel/passkeys usa `web-auth/webauthn-lib` 5.3.x y tiene versión **0.x**, así que su API puede cambiar.
  - filament-breezy requiere Filament ^4|^5.
- **Validación de contraseñas:** `Password::min(8)->uncompromised($umbral)` consulta haveibeenpwned.com con el modelo **k-Anonymity**; por defecto, una sola aparición ya marca la contraseña como comprometida. `Password::defaults(fn …)` se define en el `boot` de un provider y se usa como `Password::defaults()`. `toPasswordRulesString()` genera el atributo `passwordrules`. [V] https://github.com/laravel/docs/blob/13.x/validation.md
- **Sesiones y confirmación:**
  - `Auth::logoutOtherDevices($currentPassword)` invalida las demás sesiones y requiere el middleware `auth.session` (`Illuminate\Session\Middleware\AuthenticateSession`).
  - `password.confirm` es un middleware con ruta nombrada; la confirmación dura **3 h** por defecto, configurable en `auth.password_timeout`. [V] https://github.com/laravel/docs/blob/13.x/authentication.md
- **Eventos `Illuminate\Auth\Events\`:** Registered, Attempting, Authenticated, Login, Failed, Validated, Verified, Logout, CurrentDeviceLogout, OtherDeviceLogout, Lockout, PasswordReset, PasswordResetLinkSent. [V] (mismo archivo, aprox. línea 829)
- **Fortify:**
  - `Features::twoFactorAuthentication(['confirm'=>true,'confirmPassword'=>true, 'window'=>…])`.
  - **`Features::passkeys(['confirmPassword'=>true])` ya existe** (`Features::canManagePasskeys()`), con secciones de docs para habilitar, autenticar, confirmar la contraseña con passkey, registrar y borrar.
  - La v1.43.0 (2026-11-17) habilitó laravel/passkeys 0.3. [V] https://github.com/laravel/fortify/blob/1.x/stubs/fortify.php · https://github.com/laravel/fortify/blob/1.x/src/Features.php · https://github.com/laravel/docs/blob/13.x/fortify.md
- **Starter kits (13.x):** 2FA TOTP activada por defecto mediante Fortify. En la página de starter kits, las passkeys **solo aparecen en la variante WorkOS AuthKit**. [V] https://github.com/laravel/docs/blob/13.x/starter-kits.md
  - Que los kits no WorkOS ya traigan passkeys de Fortify: **no verificado**.
- **Filament 5 MFA nativo:**
  - `AppAuthentication::make()` (TOTP) con `->recoverable()` (códigos de recuperación, cantidad configurable, opción de impedir regenerarlos) y `->codeWindow(n)`.
  - `EmailAuthentication::make()` con vencimiento configurable.
  - `multiFactorAuthentication([...], isRequired: true)`.
  - Proveedores propios, desafío fuera del login, rate limiting del desafío y una nota sobre envíos concurrentes de códigos de recuperación.
  - **Sin passkeys en el core.** [V] https://github.com/filamentphp/filament/blob/5.x/docs/07-users/02-multi-factor-authentication.md
- **Filament Breezy** (README, "Enhanced security for Filament v4+ Panels") [V] https://github.com/jeffgreco13/filament-breezy
  - 2FA con códigos de recuperación y 2FA obligatoria.
  - Tokens personales de Sanctum.
  - Sesiones del navegador con cierre de las demás.
  - **Passkeys**.
  - Packagist apunta al repo `Jacobtims/filament-breezy`; conviene revisar quién lo mantiene.

#### G) Chequeos estáticos

- **Larastan:** mantenido; v3.15.0 del 2026-11-11, último push 2026-11-22. Es análisis de tipos (PHPStan) y **no hace taint**. [V] https://github.com/larastan/larastan
- **Psalm:** mantenido; 7.24.1 del 2026-11-30. En la rama actual, "Taint analysis runs by default alongside type checking" (se desactiva con `--no-taint-analysis`) y cubre XSS, SQLi, inyección de comandos, path traversal y más. [V] https://github.com/vimeo/psalm/blob/HEAD/docs/security_analysis/index.md
- **psalm/plugin-laravel:** v4.24.0 del 2026-11-26; requiere Psalm ^7.22, PHP 8.2 y Laravel 12 o 13 (la rama 3.x es para Laravel 11).
  - Hace taint desde el Request hasta el sink: SQLi (incluido `orderBy`), XSS, shell, path traversal, **SSRF**, open redirect, comparación de secretos no constante en el tiempo y prompt injection en `laravel/ai`.
  - `init` genera `psalm.xml` con `runTaintAnalysis="true"`. El README dice que "complementa" a Larastan. [V] https://github.com/psalm/psalm-plugin-laravel
- **enlightn/enlightn:** **abandonado**. Packagist lo marca `abandoned`, el repo de GitHub está **archivado** y la última release es v2.10.0 del 2024-04-05. No conviene adoptarlo. [V] https://packagist.org/packages/enlightn/enlightn
- **Semgrep (semgrep-rules):** repo activo, último push 2026-11-19.
  - `php/laravel/security` tiene 11 reglas: active-debug-code, api-route-sql-injection, blade-form-missing-csrf, cookie-http-only, cookie-long-timeout, cookie-null-domain, cookie-same-site, cookie-secure-set, dangerous-model-construction, sql-injection, unsafe-validator.
  - `php/lang/security` tiene alrededor de 24 reglas (48 archivos, entre .php y .yaml).
  - La API de GitHub reporta la licencia como `NOASSERTION`: revisar la licencia (Semgrep Rules License) antes de vendorizar reglas. [V] https://github.com/semgrep/semgrep-rules/tree/develop/php/laravel/security
- **Pest arch presets** (Pest v5.3.7; plugin arch v5.0.0) [V] https://github.com/pestphp/docs/blob/5.x/arch-testing.md
  - Presets: `php`, `security`, `laravel`, `strict`, `relaxed` y `custom`.
  - **`security` (código exacto, rama 5.x):** solo exige que no se usen estas funciones: `md5, sha1, uniqid, rand, mt_rand, tempnam, str_shuffle, shuffle, array_rand, eval, exec, shell_exec, system, passthru, create_function, unserialize, extract, mb_parse_str, dl, assert`. Se excluyen con `->ignoring('md5')`.
  - `security` **no** analiza el flujo de datos, ni el SQL crudo, ni CSRF, ni la autorización. [V] https://github.com/pestphp/pest/blob/5.x/src/ArchPresets/Security.php
  - `php`: prohíbe `die`, `var_dump`, `dump`, `ray`, `ds`, `echo`, `print_r`, `phpinfo`, `goto`, `global`, `mysql_*`, `xdebug_*`, etc. Requiere la extensión `intl`.
  - `strict`: `strict_types`, igualdad estricta, clases `final`, sin métodos protegidos ni clases abstractas, sin `sleep`/`usleep`.
  - `laravel`: convenciones de namespaces (Models extienden Model, Requests con sufijo y `rules`, Middleware con `handle`, Controllers con los métodos REST, etc.). [V] https://github.com/pestphp/pest/tree/5.x/src/ArchPresets

##### Pendientes / no verificado
- El detalle del Apéndice B de 63B-4 (passkeys sincronizables).
- Políticas adaptativas de Okta.
- HIBP nativo en Keycloak.
- La UI de Active devices de Clerk en la documentación oficial.
- Si los starter kits no WorkOS incluyen passkeys de Fortify.
- La fecha de promulgación de la Ley 21.855: solo la reporta impulsify.cl.
