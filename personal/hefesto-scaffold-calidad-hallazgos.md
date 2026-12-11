# hefesto-scaffold: hallazgos del barrido de calidad (1-dic-2026)

Base auditada: `origin/develop` @ a62d497a, en el worktree `~/ai-worktrees/hefesto-calidad-barrido` (rama
`feature/calidad-barrido-20261201`). La auditoría es estática, de solo lectura y hecha por subagentes: dos pasadas de
auditor-seguridad, una de rendimiento, una de tests de error y una de a11y y código muerto. Los arreglos van en los
planes `calidad-seguridad`, `calidad-rendimiento` y `calidad-a11y`.

Contexto del núcleo:
- No hay multi-tenant (no existen `team_id` ni `tenant`), así que el «IDOR por tenant» se evaluó como IDOR entre roles.
- No hay RAG ni LLM: el grep de proveedores en `app/`, `config/`, `routes/` y `presets/…/app` no encontró nada, así que
  la inyección de prompt no aplica.
- No hay exportación CSV, así que la inyección CSV no aplica.

**`claude-security:scan` no corrió.** Necesita la herramienta Workflow, que la sesión de subagente no tiene. Hay que
lanzarlo como agente principal: `claude --agent claude-security:claude-security`, desde el worktree.

## Seguridad

No hay hallazgos de severidad alta. Los medios con arreglo barato entran en el plan; los demás quedan para decisión.

| ID | Sev. | Hallazgo | Dónde | Estado |
|---|---|---|---|---|
| S1 | media | Los tokens de la API headless no tienen policy propia. Cualquier rol con `view_any_user` emite tokens `write:cms` y revoca el de Astro, sin dejar auditoría. | `HeadlessApiTokenResource.php:42-45,86-100`; `ListHeadlessApiTokens.php:23-53` | calidad-seguridad T1 |
| S2 | media | La frontera VPN del panel no es persistente en Livewire. Una sesión válida fuera de la VPN sigue operando el panel por `/livewire-*/update`. | `AdminPanelProvider.php:211`; `AppServiceProvider.php:241` | calidad-seguridad T2, parcial: siguen sin frontera `filament/exports/*/download`, `imports/*/failed-rows/download`, la subida temporal y la previsualización de Livewire, `/verificar-mfa` y `api/onboarding/*` |
| T1 | media | El enlace de restablecimiento de contraseña se arma con el `Host` de la petición (envenenamiento del Host): falta `forceRootUrl` en producción. | `AppServiceProvider.php:285-287`; Filament `RequestPasswordReset.php:89` | pendiente: decisión de César con infra-contabo. `forceRootUrl(APP_URL)` rompería el panel si se sirve tras la VPN en otro host; `trustHosts` necesita la lista de hosts del panel por despliegue. Hay un test escrito y retirado del plan |
| T2 | media | El tope de intentos de ingreso no es atómico: se comprueba antes del bcrypt y se suma después, así que peticiones en paralelo lo superan. | `app/Filament/Pages/Auth/Ingresar.php:79-101,182,211-212` | pendiente: reescribe el flujo de ingreso, plan aparte |
| S3 | media* | Un delegado con `create_user` o `update_user` asigna cualquier rol distinto de super_admin y toma cuentas con más permisos que las suyas. | `UserResource.php:102-116`; `UserPolicy.php:34-49` | pendiente: decisión de César (cambia la regla de delegación y el selector de roles) |
| S4 | baja | `store` y `update` de la API headless devuelven 500 ante una violación de NOT NULL o UNIQUE. | `AutoFilamentApiController.php:216-219,249-251` | calidad-seguridad T3 |
| S5 | baja | La API headless no tiene throttle, y un token `read:ssg` lee las métricas. | `routes/api.php:43-56,69-74` | pendiente |
| S6 | baja | MFA: unos 7.200 intentos al día, el código queda en claro en la BD y la sesión no se regenera al verificar. | `VerificarMfa.php:133,233-261`; `User.php:107` | pendiente |
| T3 | baja | La CSP del panel lleva `unsafe-inline` y `unsafe-eval`. La decisión está documentada, por Filament y Alpine. | `app/Support/Csp/PoliticaDelPanel.php:34` | pendiente |
| T4 | baja | El grupo `sitio` sirve un nonce en una respuesta `s-maxage=300`, lo que contradice su propio docblock. | `bootstrap/app.php:96-104`; `NoncePorPeticion.php:29-32` | pendiente |
| T5 | baja | Cualquiera puede mantener bloqueado el ingreso de una cuenta concreta: es el costo del tope por cuenta. | `Ingresar.php:177-178,211` | se acepta |
| S7 | info | El onboarding pregunta por el permiso con nombre de Shield v3 (`view_any_onboarding::tour`). Falla cerrado: rompe la delegación, pero no abre nada. | `OnboardingController.php:35,132` | calidad-seguridad T4 |
| S8 | info | `users.direccion` se guarda en texto plano (Ley 21.719). | `User.php:109` | pendiente |
| — | info | Ziggy comparte la lista completa de rutas en el preset Inertia. | preset inertia-react | pendiente |

\* S3 es baja en el scaffold, que solo trae `administrator` y `user`, y media en los sistemas derivados que deleguen roles.

**Sin hallazgos:**
- **Tokens.** Se guarda solo el SHA-256 de 40 caracteres aleatorios y se comprueban revocación, vencimiento, lista de IP y
  capacidad.
- **Publicación y webhook.** La publicación falla cerrado. El webhook usa HMAC con `hash_equals`, ventana de tiempo y
  `event_id` acotado.
- **Respaldos.** Pasan por `basename` más la lista de respaldos existentes, llevan `HasPageShield` y quedan en la auditoría.
- **SSRF.** Hosts fijos o de entorno, con timeout: `ApiPersonaResolver` (comentado), `CloudflareGitRebuilder`, `Geocoder`,
  `VerificadorDeFiltraciones`.
- **`SecretosDeArchivo`.** Valida con `realpath`.
- **Proxies.** Sin comodines, solo `X-Forwarded-For` y `-Proto`, `X-Forwarded-Host` cerrado.
- **Observabilidad.** `ready` y `metrics` exigen token y los detalles se pueden apagar.
- **Preset Inertia.** Usa `Gate::authorize` y el `share()` está enumerado.
- **XSS.** El único `{!! !!}` usa `JSON_HEX_TAG`.

**Contagio:** T1 (Host) y, por construcción, S1 y S2 están en el molde. El auditor encontró el patrón T1 en varios
sistemas derivados, muni y personales. Hay que propagarlo cuando el arreglo esté aprobado y cada entidad en su repo.

## PHPStan

Nivel 8: `[OK] No errors`, exit 0. `phpstan.neon` no tiene baseline, y el plan prohíbe agregar baseline o `ignoreErrors`.

## Tests de caminos de error

Ya cubiertos:
- `UserPolicy` (escalada y último super_admin).
- Middleware `FronteraDeRol`, `AcotarVidaDeSesion`, MFA, recordarme y frontera VPN/túnel.
- `Respaldos`.
- `Geocoder`, `VerificadorDeFiltraciones` y el outbox.
- `SolicitudPolicy`, por reflexión en `PoliciesCubrenTodoTest`.

Huecos que entran:
- Rechazos de token: `unauthenticated`, `invalid_token` (revocado o vencido), `ip_not_allowed`, scope y API apagada.
- 401 y 422 del onboarding.
- 422 de la API (S4).

## Rendimiento

- `preventLazyLoading` ya está activo en tests (`AppServiceProvider.php:290`).
- Los listados usan el eager loading automático de Filament y `withCount`, sin N+1 a la vista. Lo cobra una prueba de
  consultas con 5 frente a 60 filas.
- `activity_log` no tiene índice en `created_at`. Eso afecta al widget `ActividadReciente.php:59-63`, que hace un escaneo
  completo cada 10 minutos, y al orden por fecha del visor. Va un índice y una prueba con 10 mil filas que mide consultas
  y milisegundos por petición.
- LCP ya se mide en `e2e/tests/rendimiento.spec.ts`; INP no se mide.

## Accesibilidad

- `e2e/tests/accesibilidad.spec.ts` ya corre axe (WCAG 2.2 AA, serious y critical) en claro y oscuro, sobre 6 pantallas.
- Faltan auditoría, tokens, onboarding (lista y crear), respaldos y perfil.
- La configuración no fija `reducedMotion` ni los argumentos de Chromium sin GPU.
- No hay WebGL ni three.js en la app.

## Código muerto

No hay ningún elemento muerto comprobado. Los candidatos sin referencia directa se usan por convención:
- policies descubiertas por convención;
- comandos de Artisan;
- `RolePolicy`, documentada.

No se borra nada.
