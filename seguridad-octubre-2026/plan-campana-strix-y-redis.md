# Plan maestro: campaña Strix sobre los sistemas sin escanear + Redis con contraseña

Fecha: 2026-10-26 · Entidad: Municipalidad de Graneros (`muni-graneros`) · Arquitecto: Claude · Construye: MiniMax (con subagentes)
Pedido de César: «usar Strix contra los sistemas que faltan, la API y SIGDOM, y todo lo pendiente (contraseña de Redis, etc.),
para que MiniMax lo haga con subagentes».

## Reglas que valen para todas las fases
- **Memoria del Xeon:** el 26-oct, dos construcciones simultáneas la agotaron. **Máximo 1 escaneo Strix + 1 construcción MiniMax a la vez.**
  Antes de lanzar cada uno: `free -h`; si quedan < 12 GB disponibles, esperar.
- **Strix** se lanza solo con `strix-guard` (`~/Dev/scripts/strix-guard/strix-guard`), que copia el repo, aplica timeout y
  presupuesto, y deja informe y SARIF. `flock` impide dos escaneos a la vez. Un escaneo cortado por timeout queda **NO VERIFICADO**,
  nunca «limpio».
- **Arreglos:** un plan sellado por repo (`.superpowers/minimax/<slug>/plan.md`), worktree propio desde `origin/develop`, rama
  `bugfix/claude-<slug>`, TDD, `git commit --only`, sin push. El arquitecto revisa (`claude-arquitecto.sh revisar`), luego vienen
  el push (con el escáner del pin que corresponda), el PR a develop, el release a main con `AUTORIZAR_MAIN` y el despliegue.
  **Las paradas obligatorias se mantienen:** migraciones (SQL revisado por César), cambios en producción y claves en SOPS.
- **Pines de strix-guard por repo:** seguridad-graneros usa el pin `9bc615` → push con
  `STRIX_GUARD_BIN=<extracto de ~/Dev/scripts rama feature/mavis-fix-marcador-workdir>`. venta-puestos y paginaweb usan el escáner
  actual (`be8c47`). Si el push falla por el pin, mirar `.githooks/strix-guard.sha256` del repo y usar el binario que calce. **Nunca `--no-verify`.**
- Nada de secretos, RUT ni datos personales en planes, logs, commits ni informes.

## Fase 1: Strix sobre lo que no se escaneó (solo lectura, sin cambios de código)
Orden por riesgo (datos personales y exposición pública primero):

| # | Repo | Por qué | Modo |
|---|---|---|---|
| 1 | `muni/ferias-api-graneros` | API pública nueva (inscripciones, correo, PDF, voucher) | `repo` (full) |
| 2 | `muni/SIGDOM` | Flask; auditoría del 24–26-oct con XSS, sesiones y CORS sin corregir: re-escaneo de base | `repo` |
| 3 | `muni/venta-puestos` | formulario público de ferias (main en producción desde hoy) | `repo` |
| 4 | `muni/plataforma-graneros` | 5 sub-apps; hallazgos del triage sin commit (supresión reversible, XSS en onboarding) | `repo` |
| 5 | `muni/feria-graneros` | fiscalización; IDOR del padrón y credenciales en el compose (triage) | `repo` |
| 6 | `muni/credenciales-graneros` | formulario público que permitía enumerar el nombre por RUT | `repo` |
| 7 | `muni/alerta-graneros` | maplibre CRITICAL en el bundle | `repo` |
| 8 | `muni/dahua-bridge` | servicio Python con acceso a cámaras | `repo` |
| 9 | paquetes `laravel-muni-shared`, `laravel-muni-ui`, `laravel-panel-base`, `laravel-muni-candados`, `laravel-muni-mfa`, `laravel-centinela`, `laravel-arcop-panel`, `laravel-anonimizacion`, `laravel-rag` | superficie común de todos los sistemas | `repo` con `STRIX_GUARD_MAX_TURNS` bajo (paquete UI: 19M tokens en 11 min) |
| 10 | re-escaneo por **diff** de lo desplegado hoy: discapacidad (`0e1b235..main`), paginaweb (`7f17a7e..main`), seguridad (`6d44e21..main`), atencionvecino (`3a462da..main`) | cambios grandes de hoy | `diff` |

Comando por repo (secuencial, en segundo plano, una línea por repo en `~/Dev/reports/seguridad-octubre-2026/strix/bitacora.txt`):
`STRIX_GUARD_TIMEOUT=30m ~/Dev/scripts/strix-guard/strix-guard repo ~/Dev/muni/<repo>`
Al terminar todos: consolidar en `~/Dev/informes/strix-guard/consolidado/2026-10-2X/` con el mismo formato que `INDICE-muni.md`.

**Triage (MiniMax con subagentes, uno por repo):** cada hallazgo critical/high se verifica contra el código (archivo:línea +
vector concreto + test que lo reproduce) o se marca falso positivo con el porqué. Salida: `TRIAGE-STRIX-2026-10-2X.md`, como
`~/Dev/TRIAGE-STRIX-2026-10-25.md`. El arquitecto valida el triage antes de planificar los arreglos.

## Fase 2: Redis con contraseña en las islas que no la tienen
Estado verificado en el servidor el 26-oct (re-chequeo con `unset REDISCLI_AUTH`: el primero dio un falso «sin clave» en las islas
que autentican redis-cli por esa variable): **exigen clave** atencionvecino, dispositivos-graneros y ferias-api-graneros.
**Sin clave** (y sin puerto publicado): `web-graneros` (paginaweb), `discapacidad-graneros` y `seguridad-graneros`
(y `panel-redis-1` de Infisical en app-secretos: fuera de este plan, es un tercero).

Patrón de referencia (ya en producción en atencionvecino, commits `7a5d0b9`, `ee28194`, `5795687`, #128):
- `docker-compose.yml`: el servicio redis recibe `REDIS_PASSWORD: ${REDIS_PASSWORD:?Defina REDIS_PASSWORD}` por entorno y arranca
  con `requirepass` escrito en un archivo de configuración (`umask 077`, escapando `\` y `"`), nunca en argv; `user: redis`.
- app y worker reciben `REDIS_PASSWORD=${REDIS_PASSWORD:?…}`; `config/database.php` ya lee `env('REDIS_PASSWORD')`.
- Test de config/compose que falle si redis no exige clave o si la clave va en argv.
- **Lección del 26-oct:** un valor literal `null`, `empty`, `true` o `false` en el `.env` hace que compose lo pase como texto y que
  Laravel lo convierta. Es lo que causó el NOAUTH. Agregar un **guardia de arranque** que falle con un mensaje claro si
  `REDIS_PASSWORD` es vacía o es uno de esos literales.

Un plan sellado por repo, en este orden (de menor a mayor riesgo de despliegue):
1. `ferias-api-graneros`: ya exige clave. Falta (a) **`session.upload_progress.enabled=Off`** en `docker/php-seguridad.ini`
   (mitigación del tercer fallo de PHP2Shell, CVE-2026-115560); (b) sacar la clave de los argumentos de `redis-server`
   (hoy `--requirepass "$$REDISCLI_AUTH"` en `docker-compose.prod.yml:115`, visible en `ps`) y pasarla por archivo de configuración; (c) el guardia de literales.
2. `paginaweb-graneros` (web).
3. `discapacidad-graneros`.
4. `seguridad-graneros`.
(dispositivos-graneros ya exige clave: solo el guardia de literales, sin urgencia.)

**Parada obligatoria antes de desplegar cada uno (la hace César):** en `secretos-graneros/<sistema>/produccion.enc.env` poner un
`REDIS_PASSWORD` real, generado sin imprimirlo (dentro de `sops edit`, pegar `openssl rand -hex 32` sin mostrarlo), y commit + push.
Hoy discapacidad y seguridad tienen el literal `null`; la web, probablemente `"null"` entre comillas. Verificación previa
(solo nombres y largos, sin valores): el comando awk sobre `/srv/app-<isla>/repo/.env` usado el 26-oct.
Al desplegar se recrea redis: se pierden las sesiones (el personal vuelve a iniciar sesión) y la cola de ese momento. Hacerlo en
horario tranquilo.

## Fase 2b: CVE pendientes en PHP, Python y Node.js (pedido de César, 26-oct)
Inventario de partida: `~/Dev/reports/muni/cve-2026-10-26.md` + `npm audit`/`composer audit` corridos el 26-oct. **Volver a medir
antes de planificar cada repo**, porque develop cambió hoy.

**Paso 0 (subagentes en paralelo, solo lectura, uno por ecosistema):** para cada repo de `~/Dev/muni` que esté en producción o sea un
paquete compartido, correr y guardar en `~/Dev/reports/seguridad-octubre-2026/cve/<repo>-<ecosistema>.txt`:
- PHP: `composer audit --locked --format=json` (y `--no-dev` aparte, para separar lo que llega a producción).
- Node: `npm audit --json` y `npm audit --omit=dev --json` (lo que va al navegador o al servidor vs. solo build).
- Python (SIGDOM, dahua-bridge, dahua-reports, network_discovery): `pip-audit -r requirements*.txt -f json` en un venv aislado
  (en el Xeon no hay `pip-audit` y PyPI está bloqueado en el sandbox: correrlo fuera del sandbox o con `uvx pip-audit`). Hoy
  esos 4 repos quedan en `ERROR_AUDITORIA`: no se sabe su estado.
- Runtimes: versión de PHP, Node y Python en cada `Dockerfile` (`FROM …`) y en la imagen que corre en cada isla.
Consolidar en `cve/INVENTARIO.md`: repo · paquete · advisory · severidad · ¿llega a producción? · versión que lo arregla.

**Pendientes ya conocidos (validar en el paso 0):**
| Ecosistema | Qué | Dónde | Llega a producción |
|---|---|---|---|
| PHP | `livewire/livewire` 4.4.7/4.4.2, PKSA-xhv3-nr94-h8db (salto de autorización en `#[Authorize]`) → 4.4.8 | laravel-muni-shared, laravel-muni-mfa, laravel-centinela, seguridad-graneros-mfa | sí |
| PHP | `filament/filament` 5.7.6, CVE-2026-104181 (MFA sin reautenticación) → ≥5.8.3 | seguridad-graneros-mfa | sí |
| PHP | `symfony/yaml` CVE-2026-109413 → 8.1.6 | seguridad-graneros-mfa | sí (bajo impacto) |
| PHP runtime | PHP2Shell (CVE-2026-109618/109619) | revisar islas sin verificar: control-acceso (isla vacía), licencias, rrhh y plataforma (¿dónde corren?) | — |
| Node | `maplibre-gl` 4.7.1 CRÍTICO (bypass del sanitizador → XSS) → ≥6.4 (versión mayor) | alerta-graneros | sí, en el navegador |
| Node | `hono`, `undici` (≥7.29.1), `nanoid`, `zod`, `sharp`, miniflare/wrangler | alerta-graneros | revisar con `--omit=dev` |
| Node | `vite`, `shell-quote`/`concurrently`, `postcss`, `tailwind`, `follow-redirects` | varios (seguridad-graneros-mfa, credenciales, etc.) | casi siempre solo build/dev; se corrigen igual |
| Node runtime | Node.js 21-oct (AVC26-00743, 10 CVE altos): corregido en 22.23.4 / 24.22.1 / 26.12.1; **la rama 20.x no recibe parche** | **el Xeon corre Node v20.19.5** (host del CI y de las herramientas); imágenes `node:24-alpine`/`node:26-alpine` en las etapas de build; runners | host: sí |
| Python | sin medir (`ERROR_AUDITORIA`) | SIGDOM, dahua-bridge, dahua-reports, network_discovery | sí |
| Python runtime | 3.12.15 ya fijado en seguridad-graneros (#211, desplegado); revisar el resto | SIGDOM, dahua-* | — |

**Arreglo:** un plan sellado por repo (MiniMax con subagentes por ecosistema dentro del repo). Reglas:
- Subir **solo** el paquete afectado (`composer update vendor/pkg --with-dependencies`, `npm install pkg@x`, `pip install pkg==x` y re-lock),
  nunca un `update` general. Test de regresión de la funcionalidad que toca el paquete. Para `maplibre-gl` (cambio de versión mayor): plan
  propio con E2E del mapa en claro y oscuro.
- Imágenes: fijar la versión parchada exacta del runtime (y el digest cuando el repo ya lo use) y un test que lo cobre (como en #211).
- **Node del Xeon (v20, sin parche):** subir a 22.23.4 LTS o 24.22.1. Toca el host, el CI y las herramientas (Strix, scripts de ferias,
  playwright). Es un cambio de infraestructura: **parada obligatoria con César**, hacerlo en una ventana sin despliegues y con
  `node --version` + la suite de los scripts antes y después.
- Paquetes compartidos (`laravel-muni-*`): release con tag y después bump en cada sistema que lo use (propagador, repo por repo).

## Fase 3: HIGH pendientes ya diagnosticados (un plan por repo)
- `control-acceso-graneros`: los commits `ccdada6` y `4b878c4` (la asistencia contaba accesos denegados; token heredado del bridge)
  están **solo en una rama local**, bloqueados por el pin. Subir con el escáner del pin → PR → release → despliegue. Apagar
  `BRIDGE_LEGACY_TOKEN_ENABLED` solo cuando César confirme que los terminales migraron.
- `licencias-graneros`: inyección del Host header que envenena los enlaces de restablecimiento (toma de cuenta) y semilla TOTP de demo versionada.
- `rrhh-graneros`: el borrado masivo del panel salta los candados de `UserPolicy`; la CSP del panel no contiene XSS.
- Antes de planificar cada uno: `sesion estado` y buscar en ramas remotas si otra sesión ya lo hizo (pasó con atencionvecino y con #210).

## Fase 4: deuda menor
- `venta-puestos/main`: los 8 tests rotos del código de autorización y el contraste de bordes `border-slate-300` (≈1,6:1 < 3:1, WCAG 1.4.11).
- Validar `gradle-wrapper.jar` con `gradle/actions/wrapper-validation` en seguridad-graneros.
- Restaurar los symlinks retirados con skip-worktree en los worktrees de paginaweb al cerrarlos.

## Fuera de alcance de este plan
- Rotación de credenciales expuestas (Anthropic, Cloudflare, GitHub, Graph, R2, historial de git): la hace César en cada consola.
- Redis de Infisical (tercero) y los repos de KraftDo/Hefesto (otra entidad: plan aparte, nunca mezclados).

## Hallazgos de Strix + Claude (26-oct): ferias-api, pasada 2 (enfocada) — 3 MEDIUM, a plan sellado
Fuente: `~/Dev/reports/seguridad-octubre-2026/strix/ferias-api-pasada2-hallazgos.md` (run ferias-api-graneros_b59f).
1. CWE-269 `app/Policies/UserPolicy.php:36`: con `update_user`/`create_user` se edita (incluida la contraseña) o se crea cualquier cuenta de un rol ≠ super_admin → escalada. Arreglo: una cuenta solo puede gestionar roles de su nivel o inferior, y cambiar la contraseña de otro exige un permiso explícito. Test candado por rol.
2. CWE-532 `app/Listeners/RegistrarAcceso.php:39`: el login fallido guarda el identificador ingresado tal cual en activity_log. Arreglo: guardar un hash con sal (como `ip_hash`) o nada; nunca el texto. Test que lo cobre.
3. CWE-640 `app/Notifications/Auth/RestablecerContrasenaNotification.php:34`: el enlace de reset usa el Host de la petición. Arreglo: `URL::forceRootUrl(config('app.url'))` y/o `trustHosts` en `bootstrap/app.php`; el enlace se arma desde APP_URL. Test con un Host falsificado. **Mismo patrón que el HIGH de licencias: correr `variante-en-ecosistema` sobre todos los repos muni.**

## PRIORIDAD ALTA agregada el 26-oct (inventario de CVE, `cve/INVENTARIO.md`)
- **venta-puestos/main (producción desde hoy)**: en el bundle del navegador van `jspdf` 3.0.3 (**CRÍTICO**, GHSA-wfv2-pwc8-crg5, inyección HTML más varias de PDF/DoS → la versión que lo corrige es posterior a 4.2.0, salto mayor) y `dompurify` 3.3.0 (**ALTO**, unos 20 bypass del sanitizador → ≥3.4.17; hoy fijado por un `override`). En el build: `astro` 5.15.3 (crítico GHSA-26w7-cxv4-gfx2, RCE en AVIF; todo cerrado en ≥7.3.2, salto mayor), `rollup` 4.52.5 (override → ≥4.59.0), `sharp` (≥0.35.5) y `zod` (≥4.6.6). Las versiones viejas venían de la "fidelidad" del rescate: **ya no aplica, main está en producción**. Plan sellado propio: primero dompurify y jspdf, con test de generación del voucher/PDF y E2E del formulario; astro en un plan aparte (salto mayor con verificación del build y del smoke).
- Fallos heredados 8.1–8.4: **verificados corregidos en main** (contraseña fuera de Firestore, el borrado revoca por reglas, código con crypto.getRandomValues, reglas corregidas). Pendiente: actualizar el aviso desactualizado de `docs/seguridad-heredada.md`, que todavía dice «no desplegar».
- **network_discovery**: paramiko 4.0.0, CVE-2026-44405 (acepta firmas RSA con SHA-1) en runtime; sin release corregida (solo el commit a448945): mitigar (deshabilitar `ssh-rsa` en los `disabled_algorithms`) o fijar ese commit.
- **Host Xeon**: además de `/usr/bin/node` v20.19.5 (sin parche), el default de nvm es **v22.23.2, también sin parche** (lo corrige 22.23.4). Parada de infraestructura con César.
- Cerrados (confirmado por el inventario): Filament CVE-2026-104181, livewire ≥4.4.8 en todo lo desplegable, alerta-graneros (maplibre 6.15.0 por el PR #1), Python de dahua/SIGDOM limpio; todos los runtimes PHP (8.5.12/8.4.27) y node:24/26 de las imágenes parchados.
