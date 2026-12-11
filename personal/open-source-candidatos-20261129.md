# Candidatos a open source de la cuenta personal (`buguenocesar92`) — 2026-11-29

Relevamiento de solo lectura. No se cambió la visibilidad de ningún repo, no se editó nada y no se hizo push.
Este informe **no contiene valores de secretos**: solo conteos, reglas, rutas y si el hallazgo sigue en HEAD.

## 0. Método y alcance

- **Universo (verificado):** `gh repo list buguenocesar92` devuelve 155 repos: **103 públicos** y 52 privados. Se clonaron
  todos en espejo (`--mirror`, historia completa del remoto) en el scratchpad de la sesión, y además se revisó
  `~/.config-claude` (su remoto es `casa:~/config-claude.git`, no GitHub).
- **Secretos (verificado):** `gitleaks git <espejo> --no-banner --redact` (gitleaks 8.30.1) sobre las 156 historias.
  Resultado: **124 limpios**, 32 con hallazgos (tabla en §5). Los hallazgos se clasificaron por ruta y forma de la línea,
  sin mirar valores.
- **HEAD (verificado):** por repo, presencia de README/LICENSE/CONTRIBUTING/SECURITY/CODE_OF_CONDUCT/workflows/tests y
  conteo (solo conteo) de: `graneros`, `kraftdo`, `codelco|muni-kit`, IPs de Tailscale (100.64/10) o `.ts.net`,
  IPs privadas, nombres de host internos (`xeon-x99`, `vmi…`, `ancondaweb`, `thinkpad`, `/home/cesar`), patrones de RUT,
  correos personales o municipales, `saint patrick` y menciones de AGPL. Licencias según `licenseInfo` de GitHub.
- **Qué NO se verificó:** que el CI esté verde hoy; los commits locales sin push (se escaneó el remoto, que es lo que
  se publicaría); si las credenciales en historia siguen vigentes; similitud de código contra repos municipales
  (salvo lo que ya documentó la reescritura limpia del 23-nov). Donde digo «inferido», es eso.
- **Excluidos como candidatos por regla:** todo `muni-graneros`, todo lo derivado de código municipal (Ley 17.336,
  art. 8 inc. 2: el software hecho por un funcionario en sus funciones pertenece al empleador), entregables de clientes
  y lo que contenga datos de clientes.

## 1. Hallazgos urgentes sobre lo que YA es público (independiente de esta iniciativa)

1. **Credenciales probables en la historia de 5 kits públicos** (verificado: están en la historia y ya no en HEAD; que sean
   reales es inferido por forma: valores aleatorios de 19–65 caracteres asignados a `DB_PASSWORD`, `SECRET_KEY_BASE`,
   `ENCRYPTION_SECRET`, `REDIS_PASSWORD`, `SMTP_PASSWORD`, `DB_ROOT_PASSWORD`) en `scripts/coolify-check.sh`:
   `hefesto-firmas-docuseal-supabase` (4), `hefesto-activos-snipeit-mariadb` (2), `hefesto-atencion-chatwoot-supabase` (2),
   `hefesto-encuestas-limesurvey-mariadb` (3), `hefesto-secretos-privatebin-supabase` (1, `BASIC_AUTH_HASH`).
   **Acción:** asumir comprometidas y rotarlas en Coolify si esos despliegues siguen vivos; reescribir la historia
   o recrear el repo. Borrar de HEAD no las saca de GitHub.
2. **`spaudit-corregido` es público y es un entregable de cliente**: su README nombra al cliente (colegio) y su manual de
   procedimientos 2026-II; tiene 22 menciones del cliente y 18 IPs privadas en HEAD. Su gemelo
   `hefesto-auditoria-saint-patrick` es privado. **Pasarlo a privado.**
3. **`hefesto-probanza` (público)** trae el dominio real del mismo cliente en README, `docs/LIMITES.md` y dos tests, y un
   `vendor/hefesto-anonimizador/` cuyos comentarios dicen «equivalencia con `muni-graneros/laravel-anonimizacion`
   (mismo algoritmo)». Mezcla cliente + municipal: privado hasta limpiarlo.
4. **Tres forks públicos de repos municipales en la cuenta personal**: `laravel-arcop-panel`, `laravel-anonimizacion` y
   `demo-engine` son forks de `muni-graneros/*` (los padres son públicos y **sin LICENSE**, o sea todos los derechos
   reservados para la Municipalidad). En el perfil personal se leen como obra propia. Archivar o borrar los forks; el
   crédito legítimo es «contribuí al software público de la Municipalidad», con permiso de la Municipalidad.
5. **`recordatorios` (público, 1026 archivos)**: 153 menciones de `graneros` en HEAD (reglas `.ai/rules/*` y skills
   copiadas del scaffold municipal), 117 de `kraftdo` y skills de terceros versionadas (`.claude/skills/seguridad-web`,
   `laravel-best-practices`) que son las que disparan 23 de sus 24 hallazgos (falsos positivos, ejemplos de `curl`).
   Mezcla de entidades + licencias de terceros: privado o limpiar.
6. **`venta-puestos` (privado, OBSOLETO)**: código municipal en la cuenta personal, con 5 `gcp-api-key` (claves web de
   Firebase, en bundles rescatados y `app/src/lib/firebase.js`). Las claves web de Firebase son semipúblicas por diseño,
   pero deben estar restringidas por dominio. Borrar el duplicado; el canónico es `muni-graneros/venta-puestos`.
7. **Correo personal en los commits**: los repos usan `buguenocesar92@gmail.com` como autor. Para lo nuevo que se publique,
   usar el correo `noreply` de GitHub y activar «Block command line pushes that expose my email».
8. **Ruido en el perfil**: 27 `hefesto-app-*` públicos de 1–6 commits, sin LICENSE y sin CI (7–18 tests cada uno, RUT
   de ejemplo en varios), y ~50 kits `hefesto-*` públicos. Para un reclutador se leen como repos generados en serie y
   diluyen los buenos. Recomendación: archivarlos o juntarlos en un monorepo (`hefesto-verticales` ya existe, vacío) y
   fijar en el perfil solo los 6 de la ola 1 y la ola 2.

## 2. (a) Tabla priorizada de candidatos

Valor 1–5 = reputación (originalidad, utilidad para otros, calidad visible, tema de moda). Trabajo S/M/L = esfuerzo
para dejarlo publicable. «Repo nuevo» = publicar desde un repo **sin historia** (árbol limpio exportado), que es lo
recomendado en casi todos porque la historia trae `.superpowers/` (planes, `verificacion.txt` con salidas de tests y
rutas locales).

| # | Origen → nombre público sugerido | Valor | Riesgo | Gitleaks (historia) | Licencia hoy → sugerida | Trabajo | Ola |
|---|---|---|---|---|---|---|---|
| 1 | `~/.config-claude/hooks` + skills propias → `claude-code-guardrails` | 5 | limpiable | 30, **todos** en skills de terceros (`seguridad-web`, `cloudflare`, `workers-best-practices`) y 1 fixture bats; **0 en hooks** | ninguna → MIT | S | 1 |
| 2 | `xeon-rc-orchestrator` → `claude-rc-fleet` | 4 | limpiable | 0 | ninguna → MIT | M | 1 |
| 3 | `ai-quota-monitor` → `ai-quota-monitor` | 4 | limpiable | 10, todos en `.superpowers/minimax/monitor-cuotas/verificacion.txt` (salida de tests; real o no, sin verificar) | ninguna → MIT | M | 1 |
| 4 | `portafolio` (ya público) | 3 | limpiable | 0 | ninguna → MIT (código) + CC BY 4.0 (texto) | S | 1 |
| 5 | `patron-oportuno` | 5 | limpiable (licencia de terceros) | 0 | Apache-2.0 (ya está) → Apache-2.0 | M | 2 |
| 6 | `ci-xeon` (extraer el patrón) → `ephemeral-vm-runners` | 5 | limpiable, mezcla de entidades | 0 | ninguna → Apache-2.0 | L | 2 |
| 7 | `hefesto-laravel-arcop-panel` 1.0.0 (reescritura limpia) → `laravel-arcop` | 5 | limpiable si se publica solo el árbol limpio | 0 | propietaria → Apache-2.0 | M | 2 |
| 8 | `hefesto-anonimizador` → `presidio-cl` / `anonimizador-cl` | 5 | limpiable | 0 | ninguna → Apache-2.0 | M | 2 |
| 9 | `hefesto-laravel-candados` → `laravel-security-locks` | 4 | **por verificar** el origen | 0 | propietaria → MIT | M | 2 |
| 10 | `hefesto-probanza` (ya público, limpiar) | 4 | limpiable (cliente + muni) | 0 | ninguna → AGPL-3.0 | M | 3 |
| 11 | `scripts/strix-guard` + `sesion` → `strix-guard` | 4 | limpiable, mezcla | 8, fixtures bats y planes | ninguna → MIT | M | 3 |
| 12 | `infra-contabo` (extraer roles) → `ansible-vps-hardening` | 4 | limpiable con mucho trabajo | 1 (script con clave de MiniMax como argumento, sin valor literal aparente) | ninguna → MIT | L | 3 |
| 13 | `hefesto-home-sentinel` / `vigilancia-ia` | 3 | limpiable | 3 / 0 (`.env.example`) | ninguna → AGPL-3.0 | M | 3 |
| 14 | `xeon-monitor` | 2 | limpiable | 4, en `verificacion.txt` | ninguna → MIT | S | opcional |
| 15 | `hefesto-signudoc` (puente API) | 2 | ninguno para el upstream; el puente es producto | 7 (tests y docs) | MIT del upstream | — | no |

Detalle de riesgo por candidato (HEAD, verificado):

- **1 hooks:** los 9 hooks (415 líneas) tienen **0** referencias a `/home/cesar`, Xeon, Tailscale, Contabo o muni; hay un
  solo test (`tests/guard-env-archivos.test.sh`). Skills propias publicables tras pasar por limpieza:
  `delegacion-por-esfuerzo` (0 menciones de Graneros), `inertia-react-design` (0), `bash-bats` (1), `xeon-ci` y
  `xeon-gitflow` (1 cada una, se generalizan). **No incluir:** skills de terceros (`cloudflare*`, `agents-sdk`,
  `durable-objects`, `wrangler`, `sandbox-sdk`, `supabase*`, `vercel-react-best-practices`, `ponytail*`, `fastapi`,
  `livewire-development`, `seguridad-web`, `find-skills`, `turnstile-spin`, `web-perf`, `logo-design`,
  `ansible-good-practices` que es GPL-3.0), ni las municipales (`informe-graneros`, `requerimientos-graneros`,
  `cve-auto-fix`), ni `CLAUDE.md`/`settings.json` (describen frentes, proveedores y cómo se llega a la red municipal:
  lo dice el propio README de `.config-claude`).
- **2 rc-orchestrator:** 118 commits, 41 archivos de test, CI. HEAD: 272 referencias a host/rutas locales y 13 a
  `seguridad-graneros` (ejemplos en tests de `project_label`). Cambiar por `org/repo-ejemplo`, parametrizar raíces y
  host. Sin historia (o `git filter-repo`) porque la historia trae los nombres.
- **3 ai-quota-monitor:** 101 commits, 17 tests, CI. HEAD: 61 IPs/referencias de Tailscale y 92 de host local; 2 de
  Graneros (comentarios que citan `docs/CI-RUNNERS-XEON.md` de seguridad-graneros). Sacar `.superpowers/`.
- **4 portafolio:** público, 3 workflows, 0 tests. 20 menciones de KraftDo (`content/kraftdo.json`,
  `/proyectos/kraftdo/` como «caso de estudio insignia») y 2 de Graneros. Renombrar el caso a Hefesto y revisar
  que lo que diga de Graneros sea descripción de cargo, no código ni datos.
- **5 patron-oportuno:** 220 commits, 53 tests, CI, Apache-2.0 + NOTICE. El README dice explícitamente «no se publica
  hasta contar con el permiso de Refactoring Guru» (el catálogo cita sus fichas). Además 985 referencias a host/rutas
  (corpus y fixtures) y 8 a KraftDo (fragmentos de `recordatorios` en el corpus). Publicable sin ese corpus y con un
  catálogo propio redactado desde cero (los nombres de las técnicas de Fowler no son protegibles; el texto de RG sí).
- **6 ci-xeon:** 119 commits, 34 tests, **269 menciones de Graneros** (CI_REPOS, nombres de repos, despachos), 24 de
  host, 8 IPs privadas, bot de Telegram. Es la pieza más vistosa para DevSecOps, pero hay que extraer el patrón
  (despachador, slots, VMs QEMU/KVM efímeras, caché, tren de PR) a un repo nuevo con la configuración por variables y
  ejemplos ficticios. Lo hiciste para la Muni y para ti: el patrón y el código del host son tuyos solo si no se hicieron
  como encargo municipal. **Decisión tuya** antes de publicarlo (inferido, no verificable desde el código).
- **7 ARCOP:** la reescritura limpia 1.0.0 está en el **PR #7 abierto** (sin merge) a `develop`
  (`hefesto-laravel-arcop-panel` y `hefesto-laravel-shared`). La historia del repo conserva el código derivado del
  municipal (la integración fue `merge --allow-unrelated-histories`), así que solo se publica el árbol 1.0.0 en un repo
  nuevo, con el informe de `similitud.sh` adjunto (anexos en `~/Dev/reports/personal/hefesto-reescritura-limpia-anexos/`).
  HEAD actual: 17 patrones de RUT (probablemente fixtures, inferido). Depende de `hefesto-laravel-shared`, que tiene que
  salir antes o quedar como dependencia opcional.
- **8 anonimizador:** 42 commits, 35 tests, CI; Presidio + spaCy + bge-m3, fail-closed. HEAD: 5 KraftDo (README
  «servicio interno de KraftDo SpA»), 8 Graneros (una tabla de comunas de Chile y la frase «no toca sistemas de la
  Municipalidad»: inocuo), 66 patrones de RUT y 24 correos (fixtures; verificar que sean sintéticos, inferido).
  Riesgo a revisar: que sus reglas de detección no sean copia de `muni-graneros/laravel-anonimizacion` (el port JS de
  probanza dice que el algoritmo es el mismo). Pasarlo por `similitud.sh` antes.
- **9 candados:** 23 commits, 76 tests, CI. La memoria de la reescritura dice que `shared`, `arcop-panel` y
  «probablemente `ui`, `mfa` y los dos auditor» venían del código municipal; `candados` y `centinela` no están
  nombrados. **Sin verificar**: correr `similitud.sh` antes de decidir.

## 3. (b) No publicables (con motivo)

| Repo | Motivo |
|---|---|
| `laravel-arcop-panel`, `laravel-anonimizacion`, `demo-engine` (forks públicos) | Código de la Municipalidad (forks de `muni-graneros`). Archivar o borrar. |
| `venta-puestos` | Código municipal duplicado (OBSOLETO); 5 claves Firebase en historia. Borrar. |
| `hefesto-arcop-open-gen-auditor`, `arcop-open-gen-auditor-sistema-completo` | Derivados del ARCOP municipal (22 menciones de Graneros en HEAD); ya pasados a privado el 17-oct. |
| `hefesto-laravel-ui`, `-mfa`, `-acceso`, `-onboarding`, `-panel-base`, `-centinela` | Derivados probables del código municipal («importación inicial desde la base propia»); solo con reescritura limpia. |
| `hefesto-laravel-shared` (historia actual) | Derivado municipal hasta que se fusione la reescritura 1.0.0 (PR #7) y se publique sin historia. |
| `hefesto-scaffold` | Base del negocio, portada del scaffold municipal (excepción interna del 23-nov: portar sí, publicar no); 294 RUT y 66 refs Tailscale en HEAD. |
| `hefesto-auditoria-saint-patrick`, `spaudit-corregido` | Entregable de cliente (el segundo hoy es **público**). |
| `hefesto-portal`, `hefesto-cotizador`, `calify-fit`, `calify-fit-api`, `hefesto-pos`, `hefesto-bundle`, `hefesto-registro` | Producto que diferencia el negocio; además 35 hallazgos (portal, por skills de terceros versionadas y ejemplos `curl`), 76 KraftDo y 133 IPs privadas en el portal. |
| `hefesto-lead-finder` | Prospección B2B con datos de terceros; 11 hallazgos y 23 menciones de Graneros. |
| `infra-contabo` (completo) | Topología real del VPS (`vmi…`, 743 IPs privadas, 420 KraftDo). Solo roles extraídos (ola 3). |
| `~/.config-claude` (completo), `configsync` | Describen frentes, proveedores y el acceso a la red municipal; `configsync` trae 1 `private-key` en un plan (sin verificar si es real) y 114 refs de host. |
| `ai-core` | Mezcla: `tests/test_muni_redaccion.py` (1 `private-key`, probablemente fixture), 76 Graneros, 19 KraftDo, 9 RUT; el `cve_watcher` reporta por entidad. |
| `scripts` (completo), `ci-xeon` (completo) | 431 y 269 menciones de Graneros; solo piezas extraídas. |
| `prompts-contabo`, `ecosistema-obsidian`, `notion-obsidian`, `laya-local` | Notas internas (prompts-contabo: 195 KraftDo, 117 IPs privadas; obsidian: 139 Graneros). |
| `recordatorios`, `recordatorios-mvp` | Reglas y skills del scaffold municipal + skills de terceros; recordatorios es **público** hoy. |
| `l2farm` | Bot de visión para Lineage 2: probable infracción de los términos del juego; no suma para el perfil. |
| `hefesto-signudoc` | Espejo de un proyecto MIT ajeno (NYLLON-SOFTWARE/SignuDoc) más el puente propio con el portal: publicar el espejo no te da crédito; el puente es producto. |
| `hefesto-hermes` | Bridge para Hermes Agent: valor bajo, licencia «otra». Opcional, no prioritario. |
| Verticales privados sin prefijo (`gimnasio`, `imprenta`, `flota-vehiculos`, `fotografia`, `guarderia`) | Gemelos de los `hefesto-app-*` públicos; producto. |

## 4. (c) Plan por olas

Reglas comunes para todo repo de las olas:
- Publicar **desde un repo nuevo sin historia** (`git archive` del árbol revisado → `git init` → commit único firmado
  con el correo `noreply`), salvo que `gitleaks git` dé 0 y la historia no tenga `.superpowers/`, nombres de host ni
  de la Muni.
- Antes de cambiar la visibilidad: `gitleaks git . --no-banner --redact` = 0; `git grep -i -E 'graneros|kraftdo|codelco|muni-kit|xeon-x99|vmi[0-9]{6}|100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.|/home/cesar'` = 0; sin `.superpowers/`, `CLAUDE.md`/`AGENTS.md` internos ni `.env*` reales.
- Archivos de comunidad: `README.md` (inglés) + `README.es.md`, `LICENSE`, `CONTRIBUTING.md`, `SECURITY.md` (correo de
  reporte y plazo de respuesta), `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1), plantillas de issue/PR, `CHANGELOG.md`.
- CI público en runners de GitHub (los repos públicos no consumen minutos; el despachador del Xeon ignora públicos por
  diseño): lint + tests + gitleaks + CodeQL o semgrep; badge en el README. Releases con tag semver.
- Topics, descripción en inglés, demo (GIF o asciinema) arriba del README, y el repo fijado en el perfil.

### Ola 1 — mayor impacto, menor riesgo (2–3 semanas de trabajo parcial)

**1. `claude-code-guardrails`** (hooks + skills propias; MIT; S)
- [ ] Copiar `hooks/*.sh` y `hooks/tests/`; generalizar rutas por variables (`$CLAUDE_PROJECT_DIR`, `$HOME`).
- [ ] Añadir tests bats para `guard-bash.sh` y `arquitecto-guard-push.sh` (hoy solo hay uno, para `guard-env-archivos`).
- [ ] Skills: `delegacion-por-esfuerzo`, `bash-bats`, `inertia-react-design` (revisar que no cite repos privados) y una
      versión genérica del flujo arquitecto/constructor (`minimax-con-arquitecto-claude` sin Graneros: 7 menciones).
- [ ] Ejemplo de `settings.json` mínimo (sin permisos reales) y una tabla «qué bloquea cada hook y por qué».
- [ ] Empaquetarlo como plugin de Claude Code (marketplace propio) para instalarlo con un comando.
- [ ] Topics: `claude-code`, `ai-agents`, `devsecops`, `guardrails`, `hooks`, `llm-security`.

**2. `claude-rc-fleet`** (desde `xeon-rc-orchestrator`; MIT; M)
- [ ] Reemplazar las 13 referencias a `seguridad-graneros` en tests por repos ficticios; parametrizar host y raíces.
- [ ] Sacar las 272 referencias a host/rutas; documentar el modelo de amenaza (token del bot fuera del entorno de los
      procesos, lista blanca de repos, Tailscale como requisito y no como dato).
- [ ] GIF: listar sesiones desde Telegram y reanudar una.
- [ ] CI en GitHub (`uv run pytest`), badge.
- [ ] Topics: `claude-code`, `telegram-bot`, `tmux`, `remote-control`, `ai-agents`, `homelab`.

**3. `ai-quota-monitor`** (MIT; M)
- [ ] Repo nuevo sin `.superpowers/` (ahí están los 10 hallazgos de gitleaks).
- [ ] `TAILSCALE_BIND_IP` solo como variable; sacar las 61 IPs/refs y los 2 comentarios que citan seguridad-graneros.
- [ ] Captura del dashboard con datos falsos; `docker compose up` de un comando con modo demo.
- [ ] Dejar claro en el README qué es «real» y qué es «estimado» (ya está la tabla: es un punto fuerte).
- [ ] Topics: `llm`, `observability`, `claude`, `codex`, `copilot`, `cost-monitoring`, `self-hosted`.

**4. `portafolio`** (ya público; MIT + CC BY 4.0; S)
- [ ] Renombrar el caso «kraftdo» a Hefesto; revisar las 2 menciones de Graneros (solo cargo y logros, sin código ni datos).
- [ ] Enlazar los repos de la ola 1 desde la sección de proyectos.
- [ ] Añadir LICENSE.

**Antes de la ola 1 (no es publicación, es higiene):** los 8 puntos del §1, en especial rotar las credenciales de los 5 kits,
pasar a privado `spaudit-corregido`, `hefesto-probanza` y `recordatorios`, y archivar los forks municipales.

### Ola 2 — producto y cumplimiento (1–2 meses)

**5. `patron-oportuno`** (Apache-2.0; M)
- [ ] Decidir: esperar el permiso de Refactoring Guru o reemplazar el catálogo por texto propio y quitar el corpus.
- [ ] Sacar fragmentos de `recordatorios` del corpus (8 KraftDo) y las 985 rutas locales de fixtures.
- [ ] Publicar en PyPI y como plugin de Claude Code; benchmark reproducible en el README.

**6. `ephemeral-vm-runners`** (desde `ci-xeon`; Apache-2.0; L)
- [ ] Tu decisión explícita sobre la titularidad (se usó para la Muni).
- [ ] Extraer despachador, slots, imagen guest, caché y tren de PR; configuración por archivo de ejemplo.
- [ ] Sin bot de Telegram en el núcleo (módulo opcional); sin nombres de repos reales.
- [ ] Diagrama de arquitectura y comparación con ARC/actions-runner-controller.

**7. `laravel-arcop`** (Apache-2.0; M)
- [ ] Fusionar el PR #7 de `hefesto-laravel-arcop-panel` y `hefesto-laravel-shared` (o la parte de shared que necesita).
- [ ] Repo nuevo con solo el árbol 1.0.0; adjuntar el informe de similitud como evidencia de sala limpia.
- [ ] Revisión del abogado del texto legal (plazos de la Ley 21.719); aviso «no es asesoría legal».
- [ ] Publicar en Packagist; CI con matriz PHP 8.3/8.4 y MariaDB/Postgres.

**8. `anonimizador-cl`** (Apache-2.0; M)
- [ ] `similitud.sh` contra `muni-graneros/laravel-anonimizacion`.
- [ ] Sacar «KraftDo SpA»; confirmar fixtures sintéticos (66 RUT, 24 correos).
- [ ] Imagen Docker publicada; benchmark de recall/precisión con un corpus sintético chileno.

**9. `laravel-security-locks`** (MIT; M) — solo si `similitud.sh` sale limpio.

### Ola 3 — extracción y casa (cuando haya tiempo)

`hefesto-probanza` limpio (AGPL-3.0), `strix-guard` + `sesion` como herramientas aisladas (MIT), roles Ansible de
endurecimiento extraídos de `infra-contabo` (MIT), `hefesto-home-sentinel`/`vigilancia-ia` como «videovigilancia local
sin nube» (AGPL-3.0). Checklist igual a la común, con foco en IPs y topología.

## 5. Estrategia open-core para Hefesto

**Por qué licencias distintas.** Lo que quieres que otros adopten (librerías y herramientas de desarrollo) va con
**MIT** o **Apache-2.0**. Ninguna empresa evita una dependencia MIT/Apache, y Apache suma concesión de patentes y
`NOTICE`, que pesan más en cumplimiento y seguridad. Lo que podría convertirse en un SaaS de un tercero sobre tu trabajo
(un servicio autoalojable completo) va con **AGPL-3.0**: el que lo ofrezca como servicio tiene que publicar sus cambios,
y tú sigues pudiendo vender licencia comercial porque eres el único titular (para eso, CLA o DCO desde el primer PR externo).

| Abrir (atrae y prueba criterio) | Licencia | Mantener privado (lo que diferencia el negocio) |
|---|---|---|
| ARCOP Laravel limpio (`laravel-arcop`) | Apache-2.0 | `hefesto-portal` (autoservicio, onboarding, facturación) |
| Anonimizador fail-closed | Apache-2.0 | Integración del asistente IA con el FAQ curado y los prompts |
| Candados (reglas de seguridad como tests heredables) | MIT | `hefesto-scaffold` y su motor declarativo / generador |
| Probanza (consentimiento ↔ envío) como servicio | AGPL-3.0 | Catálogo de verticales y su configuración por cliente |
| Patrón de CI efímero en VMs | Apache-2.0 | `infra-contabo` concreto (topología, inventario, secretos SOPS) |
| Orquestador de sesiones por Telegram | MIT | `hefesto-lead-finder` y cualquier cosa con datos de terceros |
| Hooks y skills de Claude Code | MIT | Cotizador y modelo de precios; plantillas de documentos de venta |
| Kits de despliegue (ya públicos, respetando la licencia upstream: varios son AGPL) | la del upstream | Contratos, entregables y auditorías de clientes |

El núcleo de cumplimiento abierto (ARCOP + anonimizador + probanza) es tu mejor argumento comercial: un comprador que
puede auditar el código de privacidad confía más, y el valor que cobras queda en el portal, la operación y la integración.

## 6. (d) README de perfil y publicaciones de LinkedIn

### Plantilla de `buguenocesar92/buguenocesar92/README.md`

```markdown
### Hi, I'm César Bugueño (ES abajo)

DevSecOps and Laravel engineer in Chile. I build privacy-first systems under Chile's new data protection law
(Ley 21.719), self-hosted CI on ephemeral VMs, and guardrails for AI coding agents.

**What I work on**
- Privacy engineering: ARCOP rights workflows, fail-closed PII anonymization before any LLM call.
- DevSecOps: ephemeral VM runners, secret scanning gates, security rules as inherited tests.
- Applied AI: guardrails and orchestration for Claude Code and multi-model agent pipelines.
- Stack: Laravel · Filament · Livewire · Inertia/React/TS · Python · MariaDB/Postgres · Docker · Ansible.

**Featured**
| Project | What it does |
|---|---|
| [claude-code-guardrails](…) | Hooks that stop an AI agent from leaking secrets or pushing unreviewed code. |
| [claude-rc-fleet](…) | Resume and launch Claude Code sessions from your phone (Telegram + tmux). |
| [ai-quota-monitor](…) | One dashboard for Claude, Codex, Copilot and more: real vs. estimated usage. |
| [laravel-arcop](…) | Ley 21.719 data subject rights (ARCOP) for any Laravel app. |

**Principles:** accessibility (WCAG 2.2 AA) is not optional · data minimization by default · tests before claims.

---
**ES:** Ingeniero DevSecOps y Laravel en Chile. Construyo sistemas con privacidad desde el diseño (Ley 21.719),
CI propio en VMs efímeras y barandas para agentes de IA. Fundador de Hefesto.

LinkedIn: … · Portafolio: …
```


### Tres publicaciones de LinkedIn ligadas a las olas

1. **Ola 1 — «Le puse barandas a mi agente de IA».** El problema real (un agente con permisos amplios puede hacer
   `git push` de un `.env` o saltarse una revisión), los 3 hooks que lo frenan, un caso concreto que bloquearon y el
   enlace a `claude-code-guardrails`. Cierre: «la autonomía se gana con controles, no con confianza».
2. **Ola 1/2 — «Mi CI corre en VMs que viven 10 minutos».** Por qué se dejó de usar runners pagados, cómo se aíslan los
   PR en VMs efímeras con caché, la cifra de tiempo o costo antes y después (medirla antes de publicar), y enlace a
   `ai-quota-monitor` hoy y a `ephemeral-vm-runners` cuando salga.
3. **Ola 2 — «Ley 21.719 en código: el derecho ARCOP no es un formulario».** Qué exige la ley (plazos, trazabilidad,
   minimización), por qué el anonimizador es fail-closed antes de llamar a un LLM y cómo probanza responde «¿este envío
   tenía consentimiento?». Enlace a `laravel-arcop` y `anonimizador-cl`. Aviso explícito: no es asesoría legal.

## 7. Anexo — hallazgos de gitleaks por repo (historia completa; conteo y reglas, sin valores)

Limpios (0): 124 repos, entre ellos `xeon-rc-orchestrator`, `patron-oportuno`, `ci-xeon`, `hefesto-anonimizador`,
`hefesto-probanza`, `hefesto-laravel-arcop-panel`, `hefesto-laravel-shared`, `hefesto-laravel-candados`,
`vigilancia-ia`, `portafolio`, `spaudit-corregido`, `hefesto-hermes`, `l2farm` y los 27 `hefesto-app-*` salvo `optica`.

| Repo | Vis. | N | Reglas | Dónde / clasificación |
|---|---|---|---|---|
| hefesto-portal | priv | 35 | curl-auth-header 16, curl-auth-user 4, generic-api-key 15 | skills de terceros versionadas + ejemplos; no candidato |
| _config-claude (local) | — | 30 | curl-auth-header 19, curl-auth-user 4, generic-api-key 7 | skills de terceros (`seguridad-web`, `cloudflare`) y 1 bats; hooks 0 |
| recordatorios | **pub** | 24 | curl-auth-header 16, curl-auth-user 4, generic-api-key 4 | skills de terceros + 1 test; falsos positivos probables |
| hefesto-lead-finder | priv | 11 | generic-api-key 11 | sin clasificar en detalle |
| ai-quota-monitor | priv | 10 | generic-api-key 10 | `.superpowers/.../verificacion.txt` |
| scripts | priv | 8 | generic-api-key 8 | fixtures bats y planes |
| calify-fit | priv | 8 | generic-api-key 8 | sin clasificar en detalle |
| hefesto-signudoc | priv | 7 | generic-api-key 7 | tests y docs (triage del 29-nov: falsos positivos) |
| venta-puestos | priv | 5 | gcp-api-key 5 | Firebase web (municipal) |
| hefesto-dify-ia-aplicada | pub | 5 | generic-api-key 5 | `.env.example` comentado (valores por defecto del upstream, inferido) |
| xeon-monitor | priv | 4 | generic-api-key 4 | `verificacion.txt` |
| calify-fit-api | priv | 4 | generic-api-key 4 | sin clasificar en detalle |
| **hefesto-firmas-docuseal-supabase** | **pub** | 4 | generic-api-key 4 | `coolify-check.sh` en historia: **rotar** |
| hefesto-scaffold, hefesto-cotizador, hefesto-pos, hefesto-home-sentinel, hefesto-registro, hefesto-mvps-coolify | priv/pub | 3 c/u | generic-api-key (registro: +curl-auth-header) | tests, `.env.example`; mvps-coolify: texto descriptivo en `apps.tsv` (falso positivo) |
| **hefesto-encuestas-limesurvey-mariadb** | **pub** | 3 | generic-api-key 3 | `coolify-check.sh` en historia: **rotar** |
| **hefesto-activos-snipeit-mariadb** | **pub** | 2 | generic-api-key 2 | `coolify-check.sh` en historia: **rotar** |
| **hefesto-atencion-chatwoot-supabase** | **pub** | 2 | generic-api-key 2 | `coolify-check.sh` en historia: **rotar** |
| hefesto-inventario-homebox-supabase | pub | 2 | generic-api-key 2 | `coolify-ops-test.sh` en HEAD (contraseñas de prueba, inferido) |
| hefesto-observabilidad-ia-langfuse | pub | 2 | curl-auth-user 2 | ejemplo en docs |
| hefesto-secretos-infisical | pub | 2 | generic-api-key 2 | ejemplo marcado DEMOSTRACIÓN |
| configsync | priv | 2 | generic-api-key 1, private-key 1 | bats + clave en un plan (sin verificar si es real) |
| **hefesto-secretos-privatebin-supabase** | **pub** | 1 | generic-api-key 1 | `BASIC_AUTH_HASH` en historia: **rotar** |
| ai-core | priv | 1 | private-key 1 | `tests/test_muni_redaccion.py` (fixture probable) |
| infra-contabo, hefesto-laravel-acceso, hefesto-cotizaciones-supabase-odoo, hefesto-app-optica | priv/pub | 1 c/u | generic-api-key | script, candados (falso positivo según triage), placeholder, docs |
