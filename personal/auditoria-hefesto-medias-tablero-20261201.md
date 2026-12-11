# Auditoría Hefesto: tablero de hallazgos medios por dueño (1-dic-2026)

99 hallazgos medios en 35 repos. El detalle (vector, test que lo reproduce y arreglo) está en el informe de cada repo.
Dueños según el reparto del coordinador dev-8a (1-dic, tras el reinicio). Los repos sin dueño propio los lleva hefesto-plataforma, un carril por repo, empezando por datos personales y autenticación.

## Arreglos que valen para varios repos (hacer una vez y propagar)
- **OTP del segundo factor forzable** (5 intentos/min sin tope total, no se anula al fallar): hefesto-scaffold S2, recordatorios R-02, calify-fit-api API-1, portafolio-backend B2. Se corrige en el paquete de MFA y se propaga. Dueño: dev-88 (lo propaga desde mfa 0.3.0 y acceso).
- **Exenciones de MFA por token Sanctum**: hefesto-laravel-acceso ACC-02, hefesto-laravel-mfa MFA-02. Además acceso y mfa chocan si se instalan juntos. Dueño: dev-88.
- **Pantalla de MFA sin error accesible**: hefesto-scaffold A11Y-3, hefesto-portal A1, hefesto-laravel-ui A4 (el campo `otp-input` del kit). Dueño: dev-77 (en el kit).
- **Datos personales en claro o imborrables**: hefesto-registro R2, hefesto-pos POS-03, ordenia ORD-03, hefesto-lead-finder LF-01, hefesto-laravel-shared H5, cumplimiento-abierto CA-4, hefesto-laravel-centinela C-3, hefesto-studio-docker HSD-03. Patrón: dev-a3; adopción por repo en la tabla de abajo.
- **HTML del CMS sin sanear**: hefesto-studio-docker HSD-02, portafolio F1. Dueño: dev-cc.
- **Modales sin trampa de foco y contraste bajo**: hefesto-pos POS-07/08, ordenia ORD-04/05, arcop-open-gen (2). Dueño: dev-77 (en el kit).

## Datos personales: patrón del núcleo y quién lo adopta

Patrón definido por dev-a3 en la §6.1 de la spec de piezas comunes (`~/ai-worktrees/hefesto-piezas-comunes`, commit `3c8638c5`); la implementación de referencia es el plan `nucleo-clientes`. Cada repo lo adopta con su propio plan sellado y con las 4 pruebas obligatorias: (a) la fila cruda no contiene el valor en claro; (b) una búsqueda con otro formato de RUT encuentra al mismo cliente; (c) tras la supresión, ni la fila ni las fuentes devuelven el valor y la bitácora sigue intacta; (d) un dato cifrado manipulado lanza una excepción.

| Hallazgo | Parte del patrón que lo cierra | Dueño | Estado |
|---|---|---|---|
| hefesto-registro R2 (RUT, correo, teléfono y razón social en claro) | 1 cifrado en reposo, 2 índice ciego, 7 pruebas | hefesto-plataforma | pendiente |
| hefesto-laravel-shared H5 (`ip_hash` SHA-256 sin sal) | 6 `BlindIndex` con clave y purga; la migración recalcula o anula los hashes existentes | hefesto-plataforma | pendiente |
| hefesto-laravel-shared H1 (RUT con ceros a la izquierda) | 2 normalización canónica en `IndiceDeBusqueda` | hefesto-plataforma | en plan (carril rut-bitacora) |
| hefesto-pos POS-03 (datos de clientes y proveedores en claro) | 1, 2 y 7 | dev-f7 | pendiente |
| hefesto-lead-finder LF-01 (borrado lógico) | 5 supresión real: anonimizar (en Python, mismo contrato: columnas cifradas y seudónimo HMAC) | dev-34 | pendiente |
| cumplimiento-abierto CA-4 (bitácora con RUT y nombres) | 4 solo referencias opacas en registros que no se borran | hefesto-plataforma | pendiente |
| ordenia ORD-03 (datos personales y de salud en claro, sin supresión) | 1, 2, 5 y 7 | hefesto-plataforma | pendiente |
| hefesto-laravel-centinela C-3 (`usuario_id` en avisos que no caducan) | 4 referencia opaca y purga | hefesto-plataforma | pendiente |
| hefesto-studio-docker HSD-03 (formulario público guarda correos de terceros) | 1, 2 y 7, más plazo de conservación | hefesto-plataforma | pendiente |

## arcop-open-gen-auditor-sistema-completo · dueño: hefesto-plataforma (carril propio) · 5

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| CA-1 El receptor del puente ARCOP rechaza todos los eventos legítimos: el cuerpo crudo nunca llega a la verificación de firma | seguridad (falla cerrada; integridad del flujo ARCOP) | `apps/gen-auditor/server/app.js:19` (`app.use(express.json({limit:'64kb'}))` global, montado antes) → `app.js:263-264` (segundo `express.json({verify: r.rawBody | pendiente |
| CA-2 Gen-Auditor registra como evidencia del consentimiento la IP y el user-agent del operador (y del proxy), no los del titular | seguridad (Ley 21.719: licitud y prueba del consentimiento; minimización) | `apps/gen-auditor/server/app.js:240-241` (`ip_ciphertext = encrypt(req.ip…)`, `user_agent_ciphertext = encrypt(req.get('user-agent')…)` en `POST /api/v1/consent | pendiente |
| CA-3 La pausa de un plan de remediación acepta cualquier `approved_by` que mande el cliente, incluido uno mismo | seguridad (separación de funciones / integridad de la evidencia de auditoría) | `apps/gen-auditor/server/app.js:170-171` (`approved_by: uuid` del cuerpo → `pause_approved_by=$3`); `sql/004_assets_remediation.sql:291,305-306` solo exige que  | pendiente |
| CA-7 Los diálogos de Gen-Auditor no atrapan el foco ni cierran con Esc | accesibilidad (WCAG 2.1.2, 2.4.3) | `apps/gen-auditor/web/main.jsx` tiene 4 `role="dialog"` con `aria-modal`, pero ningún `onKeyDown` en todo el archivo (0 coincidencias) ni lógica de trampa de fo | pendiente |
| CA-8 Indicador de foco con contraste insuficiente y texto de 9–10 px | accesibilidad (WCAG 1.4.11 / 2.4.7; legibilidad) | `apps/gen-auditor/web/style.css`: `button:focus-visible,input:focus-visible,…{outline:3px solid #4fd1c580}` (turquesa al 50 % de opacidad; sobre fondo claro que | pendiente |

## calify-fit · dueño: dev-30 (CF-1, CF-2, CF-3, CF-6, CF-7) · 5

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| CF-1 CSP de producción con `script-src 'unsafe-inline'`; el arreglo existe en una rama sin fusionar | seguridad | `public/_headers:8` (`script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'`); `scripts/csp-headers.mjs` solo reescribe `connect-src` y `form-action`. La rama `o | pendiente |
| CF-2 El despliegue en contenedor Nginx sale sin CSP ni HSTS y con otra Permissions-Policy | seguridad | `nginx.conf:7-10` (solo `nosniff`, `Referrer-Policy`, `Permissions-Policy: camera=()`, `X-Frame-Options`); `nginx.conf:14-17` usa `add_header` dentro de `locati | pendiente |
| CF-3 Las fotos de comida se envían a la API con sus metadatos EXIF (posible GPS) sin limpiar | seguridad (Ley 21.719, minimización) | `src/services/api.ts:296-301` (`form.append('photo', file)` con el `File` original del `<input type="file">`). | pendiente |
| CF-6 La contraseña del álbum de fotos no tiene etiqueta accesible | accesibilidad (WCAG 1.3.1, 3.3.2, 4.1.2) | `src/components/views/Nutrition.tsx:24` (`<div className="vault-unlock"><input type="password" ... placeholder="Contraseña del álbum">` sin `<label>`, `aria-lab | pendiente |
| CF-7 LCP móvil sobre el objetivo: toda la app (incluido Recharts) se carga y renderiza en el cliente antes de pintar | rendimiento | `src/pages/index.astro:5` (`<App client:only="react" />`, nada se prerenderiza); `src/components/App.tsx:8-10` importa estáticamente `Nutrition`, `Mind` y `Goal | pendiente |

## calify-fit-api · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| API-1 El código MFA del panel se puede adivinar sin tope total: 5 intentos/minuto indefinidamente y el código no se invalida tras fallar | seguridad | `app/Livewire/VerificarMfa.php:236-262` (`verificar()`: `RateLimiter::tooManyAttempts($clave, maxAttempts: 5)` con `RateLimiter::hit($clave, decaySeconds: 60)`) | pendiente |

## configsync · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| CS-1 Un `pull` instala código ejecutable del otro equipo sin revisión: comprometer el notebook da ejecución persistente en el Xeon | seguridad | `manifest.conf:7-10,14-16,21,26-36,43-44` (settings.json con hooks, `.claude/hooks`, `.claude/skills`, `.bashrc`, `.profile`, `~/bin`, `~/.local/bin/*`, units ` | pendiente |

## cumplimiento-abierto · dueño: hefesto-plataforma (carril propio) · 4

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| CA-1 Triggers de Postgres resuelven tablas sin esquema: una tabla temporal del rol de aplicación los engaña | seguridad (integridad de la bitácora) | `src/Bitacora/Base/SentenciasPgsql.php:37` (`FROM $c` = `bitacora_cabezas` sin esquema), | pendiente |
| CA-2 La sala limpia deja `.git` del repo escribible: el constructor puede ejecutar código fuera de la caja | seguridad (escape del sandbox / ejecución de comandos) | `privado/sala-limpia/caja.sh:29` (exige `.git` directorio real), `:60` (`--bind "$repo" "$repo"` rw, | pendiente |
| CA-3 La caja monta rw el estado del arquitecto: el constructor puede reescribir el plan sellado y la base | seguridad (integridad del arnés de revisión) | `privado/sala-limpia/caja.sh:96-98` (`--bind "$estado" "$estado"` sobre | pendiente |
| CA-4 `actor` y `objeto` de la bitácora inmutable admiten RUT y nombres: datos personales imborrables | seguridad / datos personales (Ley 21.719: minimización y derecho de supresión) | `src/Bitacora/AsientoNuevo.php:16` (`REFERENCIA_OPACA = ^[a-z][a-z0-9_]{0,31}:[A-Za-z0-9_-]{1,95}$`), | pendiente |

## hefesto-anonimizador · dueño: dev-34 · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| AN-02 `/embeber` solo rechaza RUT, correo y teléfono: nombres y direcciones en crudo se vectorizan | seguridad (datos personales) | `anonimizador/app.py:254-269` usa `motor.contiene_pii_estructurada` (`motor.py:640-653`), que solo corre `self._estructurados` (RUT, correo, teléfono y los dete | pendiente |
| AN-03 `/embeber` y `/anonimizar` comparten el mismo pool de hilos sin prioridad: una ráfaga de lotes de embeddings deja sin servicio la anonimización | rendimiento (disponibilidad) | rutas síncronas (`def`) en `app.py:212-278`, que FastAPI ejecuta en el threadpool; `principal.py:37,43` (`workers=1`, `limit_concurrency=16`); compose con `cpus | pendiente |

## hefesto-arcop-open-gen-auditor · dueño: hefesto-plataforma (carril propio) · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| HA-1 Cualquier `owner`/`security` cierra un hallazgo como «resuelto» con un clic, sin re-escaneo ni segunda persona | seguridad (integridad de la evidencia de auditoría) | `apps/gen-auditor/server/app.js:85` (`PATCH /api/v1/findings/:id` → `UPDATE gen_auditor.vulnerabilities SET status=$2, resolved_at=…` con `status` en `in_progre | pendiente |
| HA-2 Consentimiento con IP y user-agent del operador como evidencia del titular | seguridad (mantenimiento) | los dos repos tienen `develop`, `main`, ramas `bugfix/*` y dependabot; los arreglos de dependencias se aplican dos veces (`ec1ee28`/`504ff98`). | pendiente |

## hefesto-cotizador · dueño: hefesto-plataforma (carril propio) · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| COT-1 El tope por IP del cotizador no limita a IPv6 y el tope global se agota antes de Turnstile | seguridad (disponibilidad) | `app/Providers/AppServiceProvider.php:346-354` (limitador `cotizador.public`, clave `'ip:'.$request->ip()`), | pendiente |
| COT-2 La ruta pública del cotizador no queda publicada en ningún modelo de despliegue | seguridad (fronteras de red) / funcional | `app/Http/Middleware/FronteraDeRol.php:32-36` (rol `api` solo atiende `api/v1` y `api/v1/*`), | pendiente |

## hefesto-laravel-acceso · dueño: dev-88 · 3

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| ACC-01 El tope de intentos de contraseña se comprueba antes y se cuenta después: peticiones concurrentes lo atraviesan | seguridad (fuerza bruta de contraseña) | `src/Filament/Ingresar.php:68` (`puedeSeguirIntentando` → `RateLimiter::tooManyAttempts` en `:167`), `:81` (`parent::authenticate()`, bcrypt de decenas de ms),  | pendiente |
| ACC-02 `eximir_tokens_api` exime del segundo factor a CUALQUIER token personal de Sanctum, incluido el de alcance total `*` | seguridad (salto de MFA, opt-in) | `src/Http/Middleware/TwoFactorAuthentication.php:83` y `:152-160` (basta `is_a($token, PersonalAccessToken)`); `config/acceso.php:161`. | pendiente |
| ACC-03 Con el segundo factor apagado, la pantalla MARCA la sesión como verificada: al volver a encenderlo esas sesiones siguen sin segundo factor | seguridad (salto de MFA condicionado) | `src/Livewire/VerificarMfa.php:67-68` (`if (! config('acceso.mfa.activa')) { TwoFactorAuthentication::marcar($usuario); … }`); la marca vive toda la sesión (`Tw | pendiente |

## hefesto-laravel-arcop-panel · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| ARCOP-01 Un solo funcionario puede fabricar una solicitud de acceso o supresión para cualquier vecino y ejecutarla (copia completa o borrado) sin segunda persona ni resolución previa | seguridad (abuso interno / Ley 21.719, deber de seguridad y trazabilidad) | — | pendiente |

## hefesto-laravel-candados · dueño: dev-88 · 5

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| H-04 ProxiesDeConfianza: se comprueba el valor de `testing`, no el de producción; y no ve comodines equivalentes | seguridad | `src/Candados/ProxiesDeConfianza.php:36` (solo `'*'`, `'**'`), `:70-81` (lee el valor del proceso de test), | pendiente |
| H-05 ErroresNoSalenDelPais: bendice una lista negra de `sentry.io`; otro destino extranjero o un punto final pasan | seguridad (Ley 21.719, transferencia internacional) | `src/Candados/ErroresNoSalenDelPais.php:38-63` (los únicos DSN «ajenos» son de `sentry.io`), `:194-205` | pendiente |
| H-06 HigieneDeLaEtapaDeAssets: el flag se busca en la línea, no en lo que ejecuta la shell | seguridad (cadena de suministro de la imagen) | `src/Candados/HigieneDeLaEtapaDeAssets.php:91-113` (`str_contains` de `--omit=dev`/`--ignore-scripts` sobre la | pendiente |
| H-07 PwaSinRestosDelScaffold: el service worker del scaffold, registrado, pasa en verde | seguridad | `src/Candados/PwaSinRestosDelScaffold.php:179-185` (si alguna vista menciona el nombre, `return` sin mirar el | pendiente |
| H-08 CookieDeRecordarInerte: «ninguna ruta» se prueba en tres; la de acceso con otro nombre se omite | seguridad | `src/Candados/CookieDeRecordarInerte.php:76-98` (portada, `ingresar`, panel por omisión), `:124-126` y | pendiente |

## hefesto-laravel-centinela · dueño: dev-30 (C-1, C-2); C-3 hefesto-plataforma (patrón PII) · 3

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| C-1 Una falla al escribir la señal convierte la respuesta en 500 | seguridad (disponibilidad) / robustez | `src/Http/Middleware/CaptarFriccion.php:137-151` (`anotar()` sin try/catch, llamado después de `$siguiente()` en `:47`), `src/Livewire/CaptarValidacionLivewire. | pendiente |
| C-2 Captador Livewire global, sin acotar al panel ni throttle | seguridad (abuso / DoS de almacenamiento) + rendimiento | `src/CentinelaServiceProvider.php:36-38` (registro automático si existe Livewire), `src/Livewire/CaptarValidacionLivewire.php:47-79`; contraste con README `:148 | pendiente |
| C-3 `usuario_id` incrustado en avisos que no caducan | seguridad (Ley 21.719: minimización y plazo de conservación) | `src/Reglas/PermisoQueFalta.php:34-35` (huella `permiso-que-falta/<huella>/<usuario_id>` y título), `src/Silenciador.php:72-79` (crea el aviso), `src/Comandos/P | pendiente |

## hefesto-laravel-mfa · dueño: dev-88 · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| MFA-01 El tope diario bloquea también el código de rescate y los de recuperación: un atacante con la contraseña deja fuera a la víctima 24 h sin salida | seguridad (disponibilidad / lógica de recuperación) | `src/Livewire/VerificarMfa.php:366-379` (tope `mfa-dia:{id}`, se evalúa ANTES de la rama de recuperación en `:382` y del canal en `:412`); mensaje que promete l | pendiente |
| MFA-02 `eximir_tokens_personales` trata un token Sanctum con `abilities = []` como «permisos mínimos» y lo exime del segundo factor | seguridad (salto de MFA, opt-in) | `src/Http/Middleware/ExigirSegundoFactor.php:72` (activación), `:181-184` (`$abilities === []` → exime); `config/hefesto-mfa.php:218,241`. | pendiente |

## hefesto-laravel-onboarding · dueño: dev-30 · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| M-1 `pre_action_selector` sin restricción: quien edita pasos hace que el tour pulse cualquier botón en el navegador de otros | seguridad | `src/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php:51-55` (campo libre, | pendiente |

## hefesto-laravel-panel-base · dueño: dev-30 · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| P1 Texto secundario con contraste insuficiente en modo oscuro (3,7:1) | accesibilidad (WCAG 1.4.3) | `resources/css/panel-base.css:62-66` (`.pb-detalle`), `:89` (`.pb-cifra`), `:99` (`.pb-pie`): `color: var(--gray-500)` sin regla `.dark`. Lo usan el detalle de  | pendiente |
| P2 Palabras de estado «bien» y «lento» bajo 4,5:1 en modo claro | accesibilidad (WCAG 1.4.3) | `resources/css/panel-base.css:80-83` (`.pb-palabra--bien` → `--success-600`, `.pb-palabra--lento` → `--warning-600`, 12px, peso 500). | pendiente |

## hefesto-laravel-shared · dueño: hefesto-plataforma (carril propio) · 5

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| H1 `RutHelper` acepta ceros a la izquierda: el mismo RUT tiene varias formas «canónicas» | seguridad (integridad de identidad) | `src/RutHelper.php:15-18` (`clean` no quita ceros iniciales), `:21-30` (`normalize` los conserva), `:48-64` (`validate` los acepta: el 0 no altera el módulo 11, | pendiente |
| H2 `RutValido` valida una cadena con basura arbitraria si el RUT va dentro | seguridad (validación de entrada / inyección almacenada) | `src/RutValido.php:18` → `src/RutHelper.php:17` (`preg_replace('/[^0-9kK]/', '', …)` descarta todo lo demás antes de validar). | pendiente |
| H3 `SsoClaims::rutDeClaims` toma el RUT de `preferred_username` (u otro atributo editable) | seguridad (autenticación / suplantación) | `src/Sso/SsoClaims.php:205-220` — recorre `rut`, `RUT`, `run`, `preferred_username` y devuelve el primero que pase el módulo 11. | pendiente |
| H4 Bitácora: `titular_type` (y `created_at`) quedan reescribibles bajo el trigger de inmutabilidad | seguridad (integridad de la evidencia) | `src/Privacidad/InmutabilidadEnBaseDeDatos.php` — `COLUMNAS['privacidad_bitacora'] = ['sistema','evento','datos','ocurrido_en']`, `COLUMNAS_SOLO_HACIA_NULL = [' | pendiente |
| H5 `ip_hash` es SHA-256 sin sal de la IP: la IP en claro con otra ropa, en filas vivas | seguridad (datos personales, Ley 21.719 — minimización/pseudonimización) | `src/Privacidad/Consentimientos.php:113`, `src/Privacidad/Informaciones.php:69` (`hash('sha256', $ip)`); columnas `ip_hash` en las migraciones `2026_08_13_00000 | pendiente |

## hefesto-laravel-ui · dueño: dev-77 · 5

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| A1 El error de `rut-input` y `date-input` queda en 4,17:1 en oscuro (sin fondo propio) | accesibilidad (1.4.3) | `resources/views/components/rut-input.blade.php:241` (veredicto del dígito verificador) y `resources/views/components/date-input.blade.php:221` (aviso «el hasta | pendiente |
| A2 `rating`: la estrella llena y la vacía solo se distinguen por el tono (1,01 a 1,76:1) | accesibilidad (1.4.1 y 1.4.11, estado) | `resources/views/components/rating.blade.php:47-58,64-71`. Llena y vacía usan el mismo glifo `★`. Solo cambia el color: `--hf-hint` contra `--star`. Diferencia  | pendiente |
| A3 `segmented` (y `selector-tema`): la opción elegida difiere menos de 3:1 de las demás | accesibilidad (1.4.11, estado; 1.4.1) | `resources/views/components/segmented.blade.php:136,189-191,213-218`. La píldora elegida se marca con fondo `--hf-surface` sobre el contenedor `--hf-surface-2`  | pendiente |
| A4 `otp-input` (pantalla de MFA) no tiene etiqueta de grupo, ni error, ni `aria-invalid` | accesibilidad (1.3.1, 3.3.1, 3.3.2, 4.1.2) | `resources/views/components/otp-input.blade.php:1-44`. Sus únicas props son `length` y `name`. Las casillas se llaman «Dígito 1…6» y no hay `role="group"` con n | pendiente |
| S3 ARCOP: `acreditacion_path` acepta una ruta inyectada y la supresión borra después ese archivo ajeno | seguridad (subida de archivos / integridad de evidencia, Ley 21.719) | `src/Filament/Privacidad/SolicitudResource.php:199-218`. El `FileUpload` no llama a `->preventFilePathTampering()`, que en Filament v5 viene apagado por omisión | pendiente |

## hefesto-lead-finder · dueño: hefesto-plataforma (carril propio) · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| LF-01 Derecho de supresión no implementable: el «borrado» de un negocio es lógico y conserva los datos personales | seguridad (datos personales, Ley 21.719) | `backend/app/api/businesses.py:104-110` (`DELETE /api/businesses/{id}` solo pone `excluded=True` y la marca `deleted`); `backend/app/models.py:108-126` (`Contac | pendiente |
| LF-02 Parseo HTML de hasta 5 MB dentro del bucle de eventos del crawler | rendimiento | `backend/app/crawler/client.py:202` llama a `_links()` → `client.py:212` `BeautifulSoup(page, "html.parser")` de forma síncrona en la corrutina `_crawl_loop`; e | pendiente |

## hefesto-portal · dueño: dev-cc · 4

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| A1 Pantalla del segundo factor (`/verificar-mfa`) fuera del sistema accesible del resto | accesibilidad | `resources/views/livewire/verificar-mfa.blade.php:2-122` (CSS propio con colores fijos), | pendiente |
| A2 Contorno de los campos del formulario de contacto por debajo de 3:1 | accesibilidad | `resources/views/contacto/formulario.blade.php:18` (`border border-borde` en inputs y textarea) → | pendiente |
| A3 La app del cliente (Inertia) no mueve el foco ni anuncia el cambio de página | accesibilidad | `resources/js/consola/app.tsx:52-91` (sin `router.on('navigate')` ni equivalente; grep sin resultados en | pendiente |
| R1 La pregunta al asistente retiene un worker de Octane hasta 23 s | rendimiento | `app/Http/Controllers/Asistente/ConsultaFaqController.php:24` y | pendiente |

## hefesto-pos · dueño: dev-f7 · 4

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| POS-03 Datos personales de clientes y proveedores en claro y entregados completos en cada carga | seguridad (datos personales, Ley 21.719: minimización) | `db/schema.ts:6` (blob en texto plano); `lib/pos.ts:198` (`email`, `rut`, `limit`), `lib/advanced.ts:22` (proveedor: `rut`, `email`, `phone`, `contact`); `app/a | pendiente |
| POS-04 El barrido y el primer intento de sync con Odoo reescriben el blob y provocan 409 al cajero | rendimiento / integridad operativa | `app/api/pos/route.ts:143-146` (`after()` → `runSaleSync`), `lib/odoo/sweep.ts:75-105` (marca intentos con `write(expectedVersion, payload)`), `lib/odoo/sweep-d | pendiente |
| POS-07 Accesibilidad: contraste insuficiente y textos de 8–10 px en casi toda la interfaz | accesibilidad (WCAG 1.4.3, 1.4.11) | `app/globals.css:2` `--muted:#7a8580` sobre blanco ≈ 3,8:1 (p, small, labels); `.nav-label #919b94` 9 px, `.breadcrumb #8d9790`, `.empty-cart #b3beb0` (≈ 1,9:1) | pendiente |
| POS-08 Accesibilidad: foco poco visible, modales sin trampa de foco y botones de icono sin nombre | accesibilidad (WCAG 2.4.7, 2.4.11, 2.1.2, 4.1.2, 2.5.8) | `app/globals.css:2` foco de botones `#94b99d` (≈ 2,2:1 sobre blanco) y `:9` `input:focus,select:focus{outline:2px solid #c5d5b6}` (≈ 1,5:1) — ambos < 3:1; `app/ | pendiente |

## hefesto-registro · dueño: hefesto-plataforma (carril propio) · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| R1 Sin RLS: `portal_reader` lee las filas de TODOS los tenants; el aislamiento depende solo del portal | seguridad | `migraciones/0001_esquema.sql:810-857` (vistas `v_portal_*` sin filtro), `:898-900` (GRANT a `portal_reader`), `:915-925` (RLS comentado como «opcional»); `migr | pendiente |
| R2 RUT, correo, teléfono y razón social en texto plano en la base y en sus respaldos | seguridad (datos personales, Ley 21.719) | `migraciones/0001_esquema.sql:223-228` (`tenants.legal_name`, `rut`, `contact_email`, `contact_phone`; el propio comentario remite a «PREGUNTAS.md sobre cifrado | pendiente |

## hefesto-scaffold · dueño: hefesto-plataforma (carril propio) · 8

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| S1 La frontera VPN del backoffice solo cubre las rutas de Filament; Livewire, `/verificar-mfa`, `/api/onboarding/*` y la consola Inertia quedan alcanzables fuera de la VPN | seguridad | — | pendiente |
| S2 El OTP del segundo factor se puede forzar por fuerza bruta sin límite total: 5 intentos/min sostenidos y el código no se invalida al fallar | seguridad | `app/Livewire/VerificarMfa.php:233-260` (limitador `mfa:{id}`, 5 intentos con decaimiento de 60 s, sin tope acumulado ni bloqueo); `:75-77` + `:117` (el código  | pendiente |
| S3 RLS del preset `mvp-supabase`: quien sale de una organización sigue leyendo y borrando los registros que creó en ella | seguridad (aislamiento por organización) | `presets/mvp-supabase/archivos/database/migrations/001_init.sql:51-52` (`records_select_member`: `owner_id = auth.uid() OR is_org_member(...)`) y `:63-65` (`rec | pendiente |
| A11Y-1 El aviso «urgente» del escritorio no se ve ni se lee: solo color, y el color no se pinta | accesibilidad | `resources/views/filament/widgets/requiere-tu-atencion.blade.php:40-46` (el comentario dice «junto al punto va | pendiente |
| A11Y-3 MFA: el error del código no se asocia al campo ni se anuncia | accesibilidad | `resources/views/livewire/verificar-mfa.blade.php:172-175` (input sin `aria-invalid` ni `aria-describedby`; el | pendiente |
| PERF-1 El escritorio desvanece las tarjetas desde opacidad 0 por CSS, justo lo que el JS evitó por LCP | rendimiento | `public/css/panel.css:119-129` (`.fi-wi > * { animation: pb-entrada … }` con `from { opacity: 0 }`; `.fi-wi` es el | pendiente |
| PERF-2 Correo de MFA y de restablecimiento se envían dentro de la petición (SMTP síncrono) | rendimiento | `app/Notifications/SystemNotification.php:12` (no implementa `ShouldQueue`) · | pendiente |
| PERF-3 La portada Astro serializa el catálogo completo en las props de una isla `client:load` | rendimiento | `presets/astro-react/archivos/frontend-astro/src/pages/index.astro:8-11, 40-44` · `src/lib/hefesto-api.ts:119-143` | pendiente |

## hefesto-signudoc · dueño: hefesto-plataforma (carril propio) · 3

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| SIG-01 Una llave de tenant filtrada se auto-rota y deja al dueño legítimo fuera (toma del tenant) [propio] | seguridad | `src/app/api/v1/keys/rotate/route.ts:10` [propio] → `src/lib/api-keys.ts:660-745` (`rotateTenantApiKey`) [propio]: la nueva llave nace con `expiresAt: null` (`: | pendiente |
| SIG-02 La "evidencia" hashea lo que hay hoy en el almacenamiento, no lo que se firmó [propio] | seguridad (integridad de la evidencia) | `src/lib/api/evidence.ts:53-75` (`hashStoredPdf`) y `:88-102` [propio]; contraste con upstream, que guarda `envelopes.signed_pdf_sha256` al completar (`src/lib/ | pendiente |
| SIG-03 Foco casi invisible en los campos de la página pública de firma (upstream) | accesibilidad (WCAG 2.4.7 / 1.4.11) | `src/components/signing/signing-live-shell.tsx:1832-1844`, `:1858-1871`, `:1886-1892`: `input`/`select` con `outline-none`; el único cambio al enfocar es `focus | pendiente |

## hefesto-studio-docker · dueño: dev-30 (HSD-01, HSD-04); HSD-03 hefesto-plataforma (patrón PII); HSD-02 dev-cc · 4

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| HSD-01 Límite de peticiones y bitácora dependen de un XFF cuya confianza no está fijada | seguridad | `portable/server.mjs:52-68` (`limited`), `portable/auditoria.mjs:65-79` (`ipDeCliente`), `portable/server.mjs:25-29` (Map `buckets` sin tope), `portable/server. | pendiente |
| HSD-02 HTML y URLs del CMS se publican sin sanear, con CSP que permite script en línea | seguridad | `src/lib/hefesto-scaffolding.ts:506-526` (legal remoto con slug nuevo se acepta tal cual) → `src/pages/legal/[slug]/index.html.ts:14` (se sirve como `text/html` | pendiente |
| HSD-03 Formulario público de cotización guarda PII arbitraria sin anti-bot, verificación ni plazo de conservación | seguridad (datos personales, Ley 21.719) | `portable/server.mjs:88-104`, `portable/core.mjs:10-34`, `portable/migrations/001_initial.sql:3`; propagación en `portable/core.mjs:104-110` (crea cliente en In | pendiente |
| HSD-04 Servidor estático sin caché, sin compresión y leyendo archivos enteros a memoria | rendimiento | `portable/server.mjs:216-251` | pendiente |

## infra-contabo · dueño: dev-3b · 6

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| IC-03 `restaurar-vpn.sh` pasa la PSK por argv a un `sudo` (queda en el log de sudo y en /proc) | seguridad (secreto en logs) | `scripts/cf-apex/restaurar-vpn.sh:10` (`sudo python3 - "$C" "$PSK"`). | pendiente |
| IC-04 El 443 "solo Cloudflare" se salta desde cualquier cuenta de Cloudflare (sin Authenticated Origin Pulls) | seguridad (perímetro) | `roles/firewall/templates/docker-user.rules.j2` (bloque `fw_puertos_solo_cloudflare`, filtra solo por IP de origen), `group_vars/contabo/vars.yml:4,20-22` (IP d | pendiente |
| IC-05 El token de R2 de los respaldos puede borrar: root comprometido en Contabo destruye también las copias | seguridad (resiliencia ante ransomware) | `roles/respaldos/defaults/main.yml:21-22` ("R2 no ofrece tokens por prefijo ni 'escribir sin borrar'"), `roles/respaldos/files/respaldo:256-262` (el propio host | pendiente |
| IC-08 Las alertas de seguridad de producción no salen del servidor | operación (detección) | `group_vars/contabo/vars.yml:42` `alertas_envio_activo: false`; `roles/monitoreo/defaults/main.yml:4` `monitoreo_activo: false` y `:36` `monitoreo_latido_activo | pendiente (segunda pasada) |
| IC-09 n8n puede borrar sin intervención humana los respaldos de un tenant, y el filtro «solo tenants» deja pasar ids sin configuración local | seguridad (integridad y disponibilidad de datos). Hoy latente: el rol solo está encendido en ensayo. | `roles/tenants_host/files/ops-dispatch:163-166,255-269` (`backups-purge <id>` es un verbo del perfil `ops`); `roles/tenants_host/files/acciones/backups-purge:17 | pendiente (segunda pasada) |
| IC-10 Runner permanente de GitHub en las islas `portal` y `control` (las que tienen datos personales) | seguridad (cadena de suministro, aislamiento de isla) | `roles/islas/defaults/main.yml:17` (`runner: true` por omisión); `group_vars/contabo/vars.yml:58-64` (portal) y `:102-116` (control) sin `runner: false`; `roles | pendiente (segunda pasada) |

## ordenia · dueño: dev-30 (ORD-01, 02, 04, 05); ORD-03 hefesto-plataforma (patrón PII) · 5

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| ORD-01 Sin límite de uso en endpoints autenticados que consumen IA/recursos, con registro abierto | seguridad (abuso/costo) y rendimiento | `app/api/classify/route.ts:2` → `app/organizer.ts:12` (llamada a `N8N_CLASSIFY_URL` hasta 20 s por petición); | pendiente |
| ORD-02 Login por server action: el límite por IP de Supabase Auth ve la IP del servidor, no la del atacante | seguridad (fuerza bruta / denegación) | `app/login/actions.ts:4-8` (`signInWithPassword`, `signUp`, `resetPasswordForEmail` se ejecutan en el servidor | pendiente |
| ORD-03 Datos personales sensibles en claro, sin supresión al borrar la cuenta (Ley 21.719) | seguridad (datos personales) | `supabase/migrations/001_ordenia.sql:3-14` (`entries.original`/`title` en texto plano; `connections.phone` en | pendiente |
| ORD-04 Contraste insuficiente generalizado e indicador de foco por debajo de 3:1 | accesibilidad (WCAG 1.4.3, 1.4.11, 2.4.7 / 2.4.13) | `app/globals.css:2` — texto `p` `#8c9a90` sobre `#fff` = 2,94:1; placeholders `#abb4ad` = 2,13:1; `.entry small` | pendiente |
| ORD-05 Modales sin trampa de foco ni foco inicial; el de revisión y el de reclasificar no cierran con Esc | accesibilidad (WCAG 2.1.2, 2.4.3) | `app/dashboard.tsx:31` (diálogos «Démosle su lugar» y reclasificar: `role="dialog"` sin manejador de `Escape`, | pendiente |

## patron-oportuno · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| PO-01 El CD instala dependencias transitivas sin fijar ni hashes: lo desplegado no es lo que probó el CI | seguridad (cadena de suministro) | `scripts/cd_deploy.sh:311` (`uv pip install --python "$NUEVO/bin/python" "$TMP/src[mcp]"`); contraste con | pendiente |

## portafolio · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| F1 El HTML del CMS se inyecta sin sanear en la página del caso y el JSON-LD permite salir del `<script>` | seguridad (XSS almacenado en el sitio público) | `src/lib/cms.ts:52` (`html = raw.body_html` sin sanear) → `src/pages/cases/[slug].astro:35` (`<Fragment set:html={c.html} />`); `src/lib/cms.ts:50,60` (`title`/ | pendiente |

## portafolio-backend · dueño: dev-77 (B1, en construcción); B2 dev-88 · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| B1 Emitir y revocar tokens de la Headless API solo exige el permiso de LECTURA de usuarios | seguridad | `app/Filament/Resources/HeadlessApiTokenResource.php:42-45` (`canViewAny` → `can('view_any_user')`); la acción `issueToken` de `app/Filament/Resources/HeadlessA | pendiente |
| B2 El OTP por correo de 6 dígitos se puede probar a ritmo constante sin bloqueo progresivo | seguridad | `app/Livewire/VerificarMfa.php:233-261` (`RateLimiter` 5 intentos por cuenta con `decaySeconds: 60`, el código no se invalida tras fallos); el código se renueva | pendiente |

## recordatorios · dueño: hefesto-plataforma (carril propio) · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| R-01 Borrado masivo de usuarios no aplica la policy por registro: un rol delegado puede borrar a un super_admin (o a sí mismo) | seguridad | `app/Filament/Resources/UserResource.php:142` y `:181-193` (`deleteBulkAction()` con `->action()` propio, sin `authorizeIndividualRecords`); la regla que se sal | pendiente |
| R-02 OTP del segundo factor: el código no se invalida tras fallos y el límite es de ventana fija de 60 s | seguridad | `app/Livewire/VerificarMfa.php:235` (tope `maxAttempts: 5`) y `:260` (`RateLimiter::hit($clave, decaySeconds: 60)`); el código (`:133`, `random_int(100000, 9999 | pendiente |

## recordatorios-mvp · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| M-01 Fijación de vínculo de Telegram: un tercero hace que el bot oficial le escriba a la víctima con texto suyo, y desconecta los avisos propios de la víctima | seguridad | `supabase/migrations/20261005000600_cuenta_y_canales.sql:38-47` (`create_telegram_link_token`: el token no queda ligado a ningún chat ni a confirmación en la ap | pendiente |

## spaudit-corregido · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| SP-1 El repo identifica al cliente y reproduce su manual interno, aunque el `.gitignore` dice que eso es confidencial | seguridad (confidencialidad del cliente; Ley 21.719 si hay datos de personas) | `.gitignore:1` («Evidencia del cliente: nombre del colegio, manuales internos»), pero el nombre del colegio está en `README.md:3`, `PARTE.txt:3`, y su dominio e | pendiente |

## storage-onedrive-docker-2fa · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| ST-1 Contenedor con `SYS_ADMIN` + `apparmor:unconfined` que corre como root desde la imagen `rclone/rclone:latest` | seguridad (cadena de suministro / escape de contenedor) | `docker-compose.yml:9-13` (`image: ${RCLONE_IMAGE:-rclone/rclone:latest}`, `cap_add: [SYS_ADMIN]`, `devices: /dev/fuse`, `security_opt: [apparmor:unconfined]`,  | pendiente |

## xeon-rc-orchestrator · dueño: dev-8a (xrc-traspaso-seguro) · 2

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| XRC-1 El aviso de traspaso de cuenta manda a Telegram el email y las rutas absolutas de sesiones de cualquier entidad | seguridad (fuga de datos y mezcla de entidades) | `src/xeon_rc/traspaso.py:273-286` (`_mensaje`: `Cuenta nueva: {email}` y `- {p.sesion}:{p.ventana} — {p.cwd}`), | pendiente |
| XRC-2 El traspaso teclea `/remote-control` en todos los paneles `claude` del host, sin filtrar por raíz ni entidad | seguridad (control de acceso y mezcla de entidades) | `src/xeon_rc/paneles.py:42-59` (lista todos los paneles cuyo comando es `claude`, cualquier sesión tmux del | pendiente |

## ytm-curator-d · dueño: hefesto-plataforma (carril propio) · 1

| Hallazgo | Categoría | Dónde | Estado |
|---|---|---|---|
| YT-1 loguru con `diagnose=True` vuelca valores de variables en las trazas: riesgo de filtrar cookies de Google o la clave del LLM a los logs | seguridad | `ytm_curator/daemon.py:196-198` (`logger.add(sys.stderr, level=level, serialize=...)` sin `diagnose=False`; en loguru 0.7.3 `LOGURU_DIAGNOSE` vale `True` por om | pendiente |

- 1-dic: arcop-open-gen-auditor (las dos copias): sumar al CI `node --test apps/gen-auditor/tests/` (texto-legal, dialogos, accesibilidad-css) en la versión que sobreviva a la decisión de César (archivar o rehacer en sala limpia; origen municipal Muni\Arcop v0.4.1).
