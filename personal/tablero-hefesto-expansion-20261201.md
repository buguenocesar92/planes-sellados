# Tablero Hefesto: expansión (1-dic, reparto de dev-8d)

## Reasignación tras el reinicio (1-dic ~20:00, dev-8a = ex dev-8d)
Ya no hay tope de carriles: solo carga-segura sin subir CARGA_MAX. Las tablas de abajo quedan como historia.

| Sesión nueva (antes) | Encargo vigente |
|---|---|
| dev-88 (dev-8c) | acceso 0.2.1 → candados H-01..03 → mfa 0.3.0 → acceso 0.2.2; tren del scaffold (espera Filament); §3b: cobro-flow-contrato, mutacion-nucleo, contrato-vectores-firma |
| dev-a3 (dev-2c Hefesto) | Filament ^5.12.3 del scaffold, gitleaks-rango-pr, nucleo-comun; después clientes, caja, articulos+documentos, inventario. Cierra #162 al entrar Filament |
| dev-3b (dev-78) | respaldos IC-01/IC-05, IC-02 preparado sin ejecutar, veterinaria y arriendos, desplegar-comando-2; §3b islas (6, 7, 15) |
| dev-f7 (dev-9c) | §1.1 cotizaciones y §1.2 POS (borradores de dev-45 en 59cc665d) + §2 sistemas nuevos |
| dev-77 (dev-b3) | 1º CSS seguro de hefesto-laravel-ui (rama bugfix/claude-style-css-seguro-barrido ac1c21e, PR #17); después portafolio y specs de reservas/taller/mantenciones/soporte |
| dev-cc (dev-75) | portal: asistente-minimizacion AN-01, security.txt; Studio/subencargados/passkey esperan a César |
| dev-34 (dev-c3) | anonimizador AN-01 → traductor-e1 → lead finder al núcleo (base de licitud) |
| dev-86 (dev-45) | recordatorios con Filament, cotizador #18/#17 (Xeon) |
| dev-6a (dev-34) | verificar si el cobro que borra el día 31 está desplegado; mora §7.5 (#175); servicios gestionados; manuales |
| dev-64 (dev-e7) | índice de auditoría con los 5 últimos, tablero de medias por dueño, pu-contratos, PR #174 (espera Filament y gitleaks) |
| dev-2c [mun.] | MUNICIPAL (telefonía 1511), no asignarle Hefesto |
| dev-2c [e595f7] | Kit hefesto-laravel-ui: #18, #19, kit-tokens-base, botón, componentes faltantes, modales/contraste y medias del kit |
| dev-5b [82c998] | Muni → Hefesto: specs en sala limpia de los 3 primeros candidatos (sin código; titularidad/probidad abiertas) |
| dev-cf [121790] | Estado 1-dic noche: plan `nucleo-importador` borrador (fd4fb4c6, espera comun aprobado); plan `import-fixture-veterinaria` en #141 (d5d02ec9, espera fin de pausa #407); carril 4 rescate `rescate-extraccion-plan` en redacción (worktree hefesto-rescate-extraccion sobre feature/rescate-diagnostico 6b94326d); carril 5 después. Importadores (1-dic 19:55, reparto de dev-8a): ARNÉS común de importación dentro de P7 (simulacro, informe de diferencias, aprobación antes de escribir, idempotencia, PII §6.1), coordinado con dev-a3; cierre de #141 `scaffold import` y carriles de rescate WP/Woo/Odoo solo si dev-3b los suelta. Los importadores por módulo los escriben sus dueños |

## Mejoras continuas (orden de César, 1-dic noche: «nivel mundial, máximo de tokens»)

> 1-dic noche: César aprobó todo. Las decisiones abiertas de los carriles mejora-* de hefesto-md-crud quedan con la recomendación del arquitecto escrita en cada spec (conciliación en el núcleo; sesiones en Redis con persistencia; buscador ARCOP sin cambio hasta tener un padrón grande; es_CL por omisión; almacenamiento horario sin cambio; validation pt_BR escrito en el repo; stubs Inertia sí; Mailpit en desarrollo; el arranque de producción avisa y no falla con mailer log/array). Las pantallas nuevas (puesta en marcha, selector de idioma) siguen con su parada de diseño.
Cuando una sesión termina lo suyo o queda bloqueada por César, abre carriles de mejora con evidencia (spec y plan sellado, subagentes en paralelo) **en sus propios repos**.
Antes de abrir uno, anótalo en esta tabla: repo · eje · slug · sesión. Si ya figura, no se duplica.
Ejes: brecha frente a los mejores del rubro, WCAG 2.2 AA, rendimiento (LCP/INP/CLS), seguridad (IDOR, inyección, SSRF, Ley 21.719), tests y PHPStan 8, primer uso, docs y manuales, i18n, observabilidad y respaldos.
Límites: seguridad-graneros y el CI municipal mandan en CI y máquina; carga-segura sin subir CARGA_MAX; a producción solo por el flujo normal; pantalla nueva de app pública o cambio de alcance requieren parada con César.

| Repo | Eje | Slug | Sesión | Estado |
|---|---|---|---|---|
| xeon-rc-orchestrator | seguridad (XRC-1/2) | xrc-traspaso-seguro | dev-8a (subagente) | en curso |
| hefesto-scaffold | producto multi-municipio en sala limpia: paso 0 multi-tenencia + specs de atención al vecino, inventario de bienes y credenciales por QR (control de acceso fuera, según inventario muni-a-hefesto); solo specs, parada con César por cada una; titularidad Ley 17.336 y probidad abiertas: nada se publica ni se ofrece | muni-producto-specs | dev-5b [82c998] | 5 specs (paso 0, credenciales QR, atención al vecino, bienes, discapacidad) con decisiones de César registradas, último commit local 1b8b671c sin push; lienzo de diseño: 6 de 13 pantallas publicadas, el resto en local (claude.ai en cuenta municipal desde 22:00, no se publica); abiertas: marca blanca, dónde viven los datos, titularidad, autoría del inventario; informe hefesto-scaffold-muni-producto-specs.md |
| hefesto-scaffold | brecha frente a ERP/SaaS (Odoo, Bsale, Defontana, Shopify POS) | mejora-brecha-erp → conciliación bancaria (fase 1, sin BD) | hefesto-md-crud (ex dev-2c) | spec y plan escritos, sin sellar; pendiente D1 (¿núcleo o Hefesto Caja de dev-9c?) y cartolas de muestra |
| hefesto-scaffold | rendimiento (núcleo: consultas, N+1, Octane, caché) | mejora-rendimiento-nucleo | hefesto-md-crud | spec y plan de 3 tareas escritos, sin sellar (lectura de token con escritura limitada a 1 por minuto, poda del outbox, candado de estado estático); no repite calidad-rendimiento. Para César: H5, sesiones en Redis; H6, buscador ARCOP con LIKE |
| hefesto-scaffold | tests y PHPStan 8 (baseline a cero) | mejora-phpstan-baseline | hefesto-md-crud | spec y plan de 4 tareas, sin sellar; no hay baseline: 4 silencios de PHPStan → 1. El hallazgo D3 (tokens) pasó al carril de seguridad tokens-headless-permiso-propio |
| hefesto-scaffold | i18n (es-CL base, en, pt-BR) | mejora-i18n-nucleo | hefesto-md-crud | spec y plan de 7 tareas, sin sellar (264 cadenas en duro, 0 __()). Para César: es_CL por omisión, guardar en UTC, selector de idioma (pantalla), validation pt_BR propio o laravel-lang |
| hefesto-scaffold | seguridad: tokens Headless emitidos con view_any_user | tokens-headless-permiso-propio | hefesto-md-crud | plan sellado (4cff33b1), se construye cuando se libere la pausa del #407 |
| hefesto-scaffold | primer uso (instalación → primer documento) | mejora-primer-uso | hefesto-md-crud | spec y plan de 5 tareas escritos, sin sellar. Bug: el .env generado no trae MARIADB_PASSWORD (Tarea 1). Para César: el widget «Puesta en marcha» (pantalla nueva), Mailpit en desarrollo y si el arranque de producción falla con mailer log/array |
| hefesto-laravel-acceso, -mfa, -candados | brecha frente a los mejores (Laravel Fortify/Jetstream, Auth0/Clerk/WorkOS, Spatie, larastan rules) + Ley 21.719 + docs/i18n | brecha-paquetes-seguridad (spec) | dev-8c | en curso (solo spec; los carriles salen de ahí) |
| hefesto-laravel-acceso, -mfa | seguridad (NIST AAL2, sudo, step-up, auditoría auth 12/24 m) | mfa-aal-reautenticacion · acceso-sesiones-sudo-avisos · auth-auditoria-arcop (planes) | dev-8c | planes con valores provisionales; construyen tras acceso 0.3.0 y mfa 0.3.0 |
| hefesto-scaffold (servicios gestionados) | docs y manuales | sg-manuales (manual, guía de venta y guion por servicio destacado) | dev-6a (ex dev-34) | en curso: 7 de 9 escritos (Agenda, Boletines, Manual interno, Bóveda, Métricas, Firmas, Atención); corren Documentos y Analítica |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores (Cloudron, Elestio, PikaPods, YunoHost, Coolify Cloud) | sg-brecha-competencia (informe y luego carriles) | dev-6a (ex dev-34) | informe listo: servicios-gestionados-brecha-competencia-20261201.md; salen 10 carriles (filas siguientes) |
| hefesto-scaffold (servicios gestionados) | primer uso | sg-primer-uso (del alta al primer valor, por servicio piloto; spec) | dev-6a (ex dev-34) | pendiente |
| hefesto-scaffold (servicios gestionados) | observabilidad y respaldos | sg-observabilidad (estado real por instancia, sondeo, respaldo y restauración probada; spec) | dev-6a (ex dev-34) | pendiente; lo cubren en parte estado-instancia-visible y restauracion-autoservicio |
| hefesto-bundle | cobro (mora según §5.5 y D21) | cobro-mora-30-60 | dev-6a (ex dev-34) | plan mora-aviso-y-gracia SELLADO (pago tardío + gracia 10 d), construye tras #407; días 30/60/120: contratos de host cerrados con dev-78 (volcado asíncrono, purga con aprobación humana `pending_approval`), falta la 0021 de dev-64; legal: hefesto-portal #41 (borrador, César + abogado) y #42 (ley y Agencia, vigilado por dev-8a) |
| hefesto-scaffold | catálogo de servicios (S1) | sg-catalogo | dev-6a | 1-dic noche: plan reescrito tras la crítica Opus (13 de 14 aceptadas), verificado punto por punto y re-sellado; en la cola serie detrás de la mora |
| hefesto-bundle | CI (shellcheck 0.11 SC2329 + locale UTF-8) | ci-locale-sc2329 | dev-6a | plan sellado; constructor sonnet esperando carga < 30; luego rebasar #9 (ley en packs) |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | restauracion-autoservicio | dev-6a (ex dev-34) | propuesto: restaurar desde el panel; pantalla nueva: parada con César |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | estado-instancia-visible | dev-6a (ex dev-34) | propuesto: disco, versión, eventos y avance del alta; pantalla nueva: parada con César |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | dominio-propio-cname | dev-6a (ex dev-34) | propuesto: dominio del cliente por CNAME; pantalla nueva: parada con César |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | exportacion-en-vida | dev-6a (ex dev-34) | propuesto: exportar sin darse de baja; pantalla nueva: parada con César |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | prueba-mayor-con-copia-real | dev-6a (ex dev-34) | propuesto: probar saltos de versión sobre copia real antes de aplicar |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | avisos-y-retencion-de-parches | dev-6a (ex dev-34) | propuesto: plazos y avisos de parches |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | salud-upstream-en-catalogo | dev-6a (ex dev-34) | propuesto: señal de abandono del proyecto de origen en la ficha |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | correo-transaccional-de-plataforma | dev-6a (ex dev-34) | propuesto: bloqueado: proveedor SMTP sin decidir |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | segunda-copia-de-respaldo | dev-6a (ex dev-34) | propuesto: bloqueado: región sin decidir |
| hefesto-scaffold (servicios gestionados) | brecha frente a los mejores | alcance-de-soporte-en-ficha | dev-6a (ex dev-34) | propuesto: qué cubre el soporte y en qué plazo |
| hefesto-scaffold (sistemas nuevos 1–10, cotizaciones, POS) | brecha frente a los mejores (sección 13 de cada spec, con evidencia) | sn-brecha-en-specs | dev-9c (subagentes) | en curso, dentro de cada spec |
| hefesto-scaffold (módulo requerimientos R1–R8) | brecha frente a los mejores (Jira Product Discovery, Productboard, Linear, Aha!, Canny) | req-brecha-competencia (informe y luego carriles) | dev-9c | en curso |
| hefesto-scaffold | seguridad: OnboardingController::reset() pide un permiso de lectura para borrar progreso ajeno (barrido 1-dic, BAJO) | onboarding-reset-permiso | dev-9c | plan cb168296; espera que se levante la pausa del #407 de seguridad-graneros |
| hefesto-scaffold (req-portal) | defectos frente a su spec + cifrado de respuestas (Ley 21.719) | req-portal-defectos | dev-9c | plan en curso |
| hefesto-scaffold (requerimientos) | brecha: avisos, criterios EARS, similares, priorización (C1–C4) | req-c1..c4 | dev-9c | esperan a César (amplían alcance) |
| hefesto-portal | brecha frente a los mejores SaaS + LCP/INP/CLS medidos + WCAG 2.2 AA + SEO + seguridad + Ley 21.719 | spec-mejoras-mundial (spec con evidencia; de ahí salen los carriles) | dev-cc | spec 80bb804 (feature/spec-mejoras-mundial, sin push), 18 carriles. Sin pantalla: a11y-candado-sitio, presupuesto-rendimiento-ci, csp-sitio-estricta, rum-web-vitals-propio, seo-datos-y-metas. Con parada: arcop-autoservicio, cuenta-seguridad-autoservicio, centro-de-confianza. Mediciones en navegador pendientes por la pausa del #407 |
| hefesto-scaffold (plataforma unificada) | tests (contrato, mutación y compatibilidad de versiones de los esquemas) | pu-contratos-pruebas (propuesta y luego plan) | hefesto-plataforma | en curso (subagente) |
| hefesto-scaffold (plataforma unificada) | primer uso y brecha frente a los mejores (alta, activación y «Mi Hefesto») | pu-primer-uso (propuesta para la spec; pantallas con parada con César) | hefesto-plataforma | en curso (subagente) |
| hefesto-scaffold (plataforma unificada) | observabilidad y respaldos (estado por isla, página de estado, restauración probada, objetivos de servicio) | pu-observabilidad (propuesta para la spec) | hefesto-plataforma | en curso (subagente) |
| hefesto-registro | seguridad (R1, aislamiento entre clientes) | auditoria-rls | hefesto-plataforma | plan en redacción |
| hefesto-laravel-shared | seguridad (H1–H4, RUT y bitácora) | auditoria-rut-bitacora | hefesto-plataforma | plan en redacción |
| recordatorios-mvp | seguridad (M-01, vínculo de Telegram) | auditoria-telegram | hefesto-plataforma | plan en redacción |
| hefesto-scaffold | seguridad (S1 frontera VPN, S3 RLS del preset) | auditoria-frontera-rls | hefesto-plataforma | plan en redacción |
| hefesto-signudoc | seguridad (SIG-01, SIG-02) | auditoria-puente | hefesto-plataforma | plan en redacción |
| cumplimiento-abierto | seguridad (CA-1 a CA-3) | auditoria-triggers-caja | hefesto-plataforma | plan en redacción |
| portafolio-backend | seguridad (B1, tokens de la API) | auditoria-tokens-api | hefesto-plataforma | plan en redacción |
| spaudit-corregido | Ley 21.719 y terceros (anonimizar al colegio cliente) | auditoria-anonimizar | hefesto-plataforma | plan en redacción |
| calify-fit-api | seguridad (Filament ≥5.12.3) y release | filament-5-12-3-seguridad | hefesto-plataforma | subida en curso |
| hefesto-scaffold (POS §1.2, CONSTRUCCIÓN; la spec sigue en dev-f7) | port del MVP hefesto-pos: lo que no depende de §1.0 (esqueleto, 3 máquinas, reglas puras de dinero con Checkout, bitácora encadenada, lector y cuadratura del estado del MVP) | pos-reglas (worktree ~/ai-worktrees/hefesto-pos-reglas, rama feature/pos-reglas) | dev-6d (ex dev-30) | 3-dic: pos-reglas APROBADO y confirmado por Opus (PR #196, f3ceffb6); pos-reglas-endurecer APROBADO por Opus (7e7e74fb, rama local, PR tras #196); ambos esperan CI (Actions sin billing). Ancla de bitácora #210 → dev-24 (feature/pos-bitacora-ancla). POS-1: plan redactado (7 tareas), sin sellar hasta que comun, caja y #210 entren a develop (≥6-dic). |
| hefesto-laravel-ui | WCAG 2.2 AA (foco en Filament, banco de foco con navegador; PR #18) | filament-foco-visible | dev-2c [e595f7] | retomado 1-dic 19:50 |
| hefesto-laravel-ui | docs (spec multistack; PR #19) | kit-multistack-spec | dev-2c [e595f7] | retomado |
| hefesto-laravel-ui | tokens en 3 capas y densidad acotada | kit-tokens-base | dev-2c [e595f7] | diagnóstico |
| hefesto-laravel-ui | cimientos del botón en los 5 stacks | kit-cimientos-boton | dev-2c [e595f7] | diagnóstico |
| hefesto-laravel-ui | WCAG 2.2 AA transversal «modales y contraste» + medias del kit (antes dev-77) | kit-modales-contraste | dev-2c [e595f7] | diagnóstico |
| hefesto-laravel-ui | componentes faltantes que reporten portal y portafolio | (por pedido) | dev-2c [e595f7] | a la espera de reportes |
| calify-fit (CF-1/2/3/6/7), ordenia (ORD-01/02/04/05), hefesto-studio-docker (HSD-01/04), hefesto-laravel-centinela (C-1/2), -onboarding (M-1), -panel-base (P1/P2) | calidad mundial transversal: hallazgos medios + WCAG en navegador real, LCP/INP/CLS medidos, cobertura dinero/autenticación, primer uso, estados vacío/cargando/error, brecha del rubro | calidad-mundial (un carril por hallazgo) | dev-30 [5200ef] | 6 planes sellados (calify-fit, ordenia, studio-estaticos, centinela, onboarding, panel-base) con reglas de aislamiento; legal-vigencia-2027 construido y en revisión; construcción del resto espera el levante de #407. Lista priorizada: hefesto-calidad-mundial-mejoras-20261201.md |
| ordenia (y después hefesto-studio-docker; calify-fit por confirmar) | línea visual Hefesto: tokens, componentes y animaciones del kit, con contraste ORD-04 dentro (reduced-motion, sin regresión de INP/CLS, 3D solo progresivo y bloqueado en Playwright) | linea-hefesto-ordenia | dev-30 [5200ef] | espera la fuente de tokens de dev-2c [e595f7] (el kit en oscuro usa ámbar, la orden pide coral); capturas para César antes de fusionar |
| hefesto-scaffold | rendimiento (N+1 en listados Filament, índice created_at en activity_log, presupuesto de consultas con 10.000 filas) | calidad-rendimiento | hefesto-calidad-rend-86 | en curso (anotado por dev-30 [5200ef] a pedido de dev-8a; no toca WCAG/LCP ni otros repos) |
| hefesto-scaffold | seguridad (S1 policy de tokens de la API headless, S2 frontera VPN en acciones Livewire, S4 422 en escrituras inválidas, S7 permiso v4 del onboarding, cobertura de errores de tokens) | calidad-seguridad | hefesto-calidad-barrido-41 | en curso (anotado por dev-30 [5200ef]; solo policies, middleware, rutas y controllers) |
| hefesto-laravel-candados | seguridad (CAN-W01 CSRF y auth por ruta) | candados-rutas-csrf-auth | dev-8c | sellado tras crítica de Opus y dos rondas de Copilot; construyendo en serie con MiniMax (pesado-8c) |
| hefesto-laravel-candados | seguridad (CAN-W03 asignación masiva + W04 Eloquent estricto) | candados-modelos-estrictos | dev-8c | sellado tras crítica de Opus y dos rondas de Copilot; construyendo en serie con MiniMax (pesado-8c) |
| hefesto-laravel-candados | seguridad (CAN-W07 cabeceras y CSP servidas) | candados-cabeceras-csp | dev-8c | sellado tras crítica de Opus y dos rondas de Copilot; construyendo en serie con MiniMax (pesado-8c) |
| hefesto-laravel-candados | tests y herramientas (CAN-W14 metacandado PHPStan/Composer + W15 arch Pest) | candados-metacandado-herramientas | dev-8c | sellado tras crítica de Opus y dos rondas de Copilot; construyendo en serie con MiniMax (pesado-8c) |
| hefesto-laravel-candados | seguridad, Ley 21.719 (CAN-W12 logs sin PII + W13 subidas acotadas) | candados-logs-subidas | dev-8c | plan con crítica de Opus incorporada; sin sellar: espera el merge de H-01..H-03 (nikic/php-parser) |
| infra-contabo | observabilidad y respaldos | islas-runner-off (IC-10: sin runner en islas con PII) | dev-78 (dev-3b) | sellado; construye tras #407; runners en GitHub los quita César |
| infra-contabo | seguridad / tests | islas-aislamiento-vivo | dev-78 (dev-3b) | sellado; construye tras #407; luego islas-secretos-unicos e islas-caddy-enrutamiento (escritos) |
| infra-contabo | seguridad (registro) | registro-panel-reader (login portal_panel_reader) | dev-78 (dev-3b) | sellado; construye tras #407; secreto opcional; orden portal → 0022 → sops |
| infra-contabo | seguridad (registro) | registro-tls (CA propia de control, verify-full, pg_hba sin comodines) | dev-78 (dev-3b) | sellado; construye tras #407; contrato con dev-64 y dev-cc cerrado |
| infra-contabo | observabilidad y respaldos | ic08-alertas-salen (alertas críticas por Resend) | dev-78 (dev-3b) | sellado; construye tras #407; César: API key Resend solo envío |
| infra-contabo | seguridad / Ley 21.719 | ic09-n8n-purga-humana (backups-purge con aprobación humana + constancia) | dev-78 (dev-3b) | sellado; construye tras #407 |
| infra-contabo | Ley 21.719 / respaldos | tenant-volcado-retiro + tenant-volcado-prueba (volcado cifrado por tenant antes de borrar) | dev-78 (dev-3b) | sellado; construye tras #407; César: token R2, llavero age, regla 75 d |
| infra-contabo | observabilidad y respaldos | observabilidad-encender · recuperacion-llaves · restauracion-app-viva · vigia-externo | dev-78 (dev-3b) | sellado; construye tras #407; César contrata VPS de restauración, vigía y DNS |
| infra-contabo | docs / Ley 21.719 | ley-21719-vigencia (docs/dominio-hefesto-studio.md) | dev-78 (dev-3b) | commit dd4fa10 local; push tras #407 |
| hefesto-rescate (motor) | brecha (rescatar mi sitio, carril 3) | rescate-diagnostico | dev-78 (dev-3b) | sellado; construye tras #407; carriles 4 y 5 pasan a dev-cf |

Orden: `orden-hefesto-expansion-20261201.md`. Roles: Opus arquitecto, MiniMax construye (si da unrecognized_model, sonnet headless), Antigravity critica (sin autenticar: critica Opus y se anota en el PR), Codex revisa, Copilot hace el review.
La lectura, las specs, las auditorías y los diseños van en paralelo y con el máximo de subagentes.
Lo pesado va por carga-segura y respeta dos límites: tope de 4 carriles de Hefesto, y ≥8 GB libres con carga ≤30.
Prioridad del CI y de la máquina: seguridad → inventario → Hefesto.

## Carriles pesados (tope 4)
| # | Sesión | Carril |
|---|---|---|
| 1 | dev-8c | acceso 0.2.1 (SSO exige MFA del IdP); después mfa 0.3.0 |
| 2 | dev-2c | Filament ^5.12.3 del scaffold + gitleaks-rango-pr |
| 3 | hefesto-laravel-ui-bc | CSS seguro en 13 componentes, luego suite #17 |
| 4 | dev-b3 | portafolio (4 contenedores; es lo primero que se pausa) |

Cola: mfa 0.3.0 → recordatorios → desplegar-comando-2 → portal security.txt → piezas comunes del núcleo → cotizaciones.

## Trabajo liviano: specs, auditorías y diseños (en paralelo, ya)
| Sesión | Encargo |
|---|---|
| dev-2c | §1.0 Piezas comunes del núcleo (Clientes con RUT y PII cifrada, máquinas de estado, importador «estado JSON → tablas»; después catálogo con IVA, pagos y caja, inventario, agenda y PDF). Spec y plan. Va en cuanto se libere su carril de Filament. |
| dev-45 | §1.1 cotizaciones y §1.2 POS (desde hefesto-pos): spec y plan sobre las piezas comunes |
| dev-78 | §1.5 veterinaria (scaffold import, PR #141; front en Inertia+React) y §1.6 arriendos: specs. Sigue con desplegar-comando-2 |
| dev-b3 | §1.3 reservas, §1.4 taller, §1.7 mantenciones y distribuidora, §1.8 soporte: specs, en paralelo con portafolio |
| dev-c3 | URGENTE lead finder: sacar `deploy/prueba.env` del árbol (.gitignore + .env.example). Está en GitHub en varias ramas, así que hay que inventariar qué es real y César lo rota con sops. Después, el carril Python del lead finder con base de licitud (Ley 21.719). Sigue con traductor-e1 |
| dev-9c (requerimientos) | §2 Sistemas nuevos, en orden: Cobra → Karin → Licita → Caja → Vuelve → Comunidad → Prevención → Campo → Turismo → Remuneraciones (esta lleva validador laboral externo). Para cada uno: brainstorming y spec, con parada con César |
| dev-34 | B (55 sistemas empaquetados) → servicios gestionados. Mora: decisión de César → si paga entre el día 30 y el 60, se cobra solo desde que vuelve. §3d manuales (skill catalogo-funcional), guías de venta y guiones de video |
| dev-e7 | §3a Auditorías de solo lectura de los ~30 repos (IDOR, SSRF, inyección, WCAG 2.2 AA, rendimiento). Cada hallazgo, con su test que lo reproduce, va al dueño del repo por dev-8d |
| dev-75 | Studio → portal Astro; §3c diseños en canvas (Hefesto UI) del portal, «Mi Hefesto» y las landings por producto, con parada con César. Sigue con security.txt, subencargados y passkey del Dueño |
| hefesto-laravel-ui-bc | §3c diseño en canvas del POS. Densidad global del kit con lista cerrada (tablas, listas y formularios; nunca navegación ni botones), con piso táctil y sin altura fija |
| dev-8c | §3b pruebas faltantes: contrato, mutación en el núcleo y E2E de cobro, MFA e islas (spec, después de acceso y mfa). Bóveda al día (obsidian:sync) |

Reglas: D se archiva, no se borra nada sin respaldo. Al núcleo no entra código AGPL ni GPL. No tocar `facturacion-chile-libredte`, que tiene 24 archivos sin commitear.
Toda pantalla nueva de la app pública lleva parada con César vía dev-ec. Sin Co-Authored-By, sin credenciales y sin mezclar entidades.

- 1-dic noche: las 10 specs de sistemas nuevos están en feature/sistemas-nuevos-specs (local). dev-8a sube los choques a César. La clave offline de terreno va a dev-88, y EncryptedSeguro lo escala dev-8a.
