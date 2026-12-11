# Plan open source de Hefesto / cuenta personal (1-dic-2026)

Solo un plan. No se publicó nada, no se cambió la visibilidad de ningún repo, no hubo push ni PR ni cambios de
código. Hacer público un repo lo decide César, repo por repo. Alcance: `~/Dev/personal`, `~/Dev/scripts` (solo
para identificar piezas), `~/ai-quota-monitor`, `~/vigilancia-ia`, skills propias de `~/.claude/skills` y los
repos públicos de `buguenocesar92`. No se miró `~/Dev/muni` ni `~/Dev/muni-kit` ni la cuenta `muni-graneros`.
No se leyeron `.env` ni secretos: los secretos se buscaron con gitleaks (`--redact`) y con conteos de patrones.

## Resumen ejecutivo

1. Hoy la cuenta personal tiene **92 repos públicos, 0 estrellas, y solo 2 con licencia propia** (ninguna detectada
   por GitHub): casi todo es legalmente «todos los derechos reservados» y no suma reputación. Cuatro deberían volver
   a privado ya (`hefesto-studio-docker`, `portafolio`, `hefesto-pos-source`, `hefesto-acceso-remoto-wireguard`):
   exponen rutas locales, hosts, topología o hallazgos ALTOS. Los «5 públicos» de la memoria son
   paquetes municipales de otra cuenta y quedan fuera de este plan.
2. La mayoría del valor técnico más visible (paquetes `hefesto-laravel-*`, `hefesto-laravel-ui`, `hefesto-scaffold`,
   los dos `arcop-open-gen-auditor`) **nace de una «Importación inicial desde la base propia» que era código municipal
   con namespaces cambiados**. Quedan excluidos hasta que se resuelva la titularidad (Ley 17.336), y aun entonces
   se publican solo reescrituras limpias en repos sin historia.
3. Lo publicable con procedencia limpia es tooling nacido en noviembre en la cuenta personal: **patron-oportuno**
   (plugin de Claude Code, ya Apache-2.0), **cumplimiento-abierto** (diseñado para abrirse, ya Apache-2.0, con
   CONTRIBUTING/SECURITY/COC), el crate Rust **hefesto-chile** (RUT, IVA, DTE, UF; 0 menciones municipales), un pack
   de **skills de Claude Code** propias y, generalizados, **xeon-rc-orchestrator** y **ai-quota-monitor**.
4. Bloqueante crítico: **cumplimiento-abierto tiene en su historia un token con forma de GitHub PAT real**
   (alta entropía, no parece de ejemplo) en un `plan.md` de `.superpowers/`. Revocarlo ya, aunque el repo nunca se abra.
5. Limpieza transversal: purgar `.superpowers/` de la historia (planes, verificaciones y rutas `/home/cesar`: 962 de
   las 985 rutas de patron-oportuno están ahí), nombres de host (`xeon-x99`), IPs de Tailscale y la marca KraftDo.
6. Orden propuesto: **Ola 1** (dic): patron-oportuno + hefesto-chile (como `chile-rs`) + pack de skills.
   **Ola 2** (ene): cumplimiento-abierto + arquitecto/constructor multi-modelo + escáneres estáticos + orquestador de
   Remote Control + monitor de cuotas. **Ola 3** (feb–mar): vectores de firma canónica, motor declarativo,
   CI efímero en una sola máquina, anonimizador de PII chilena.
7. Licencias: MIT para skills y herramientas pequeñas, Apache-2.0 para librerías y servicios (patente), MIT/Apache
   dual para el crate Rust. AGPL solo donde una dependencia lo obliga (vigilancia-ia usa `ultralytics`, AGPL-3.0).
   No hay GPL de terceros vendorizado en los candidatos de las olas 1–2 (`nette/*` es dual BSD/GPL; dompdf es LGPL).
8. CI pública sin exponer el Xeon: los repos abiertos corren en runners alojados de GitHub (gratis en públicos),
   sin `runs-on` del Xeon, sin secretos en PR de forks, y con espejo «publicar desde privado» para que el trabajo
   diario siga en el repo privado con CI del Xeon.
9. Esfuerzo total estimado: ola 1 ≈ 2 semanas, ola 2 ≈ 4–5 semanas, ola 3 ≈ 6–8 semanas de una persona, más la
   limpieza de los 92 públicos actuales (licencias, secretos de ejemplo, archivar los que no aportan).
10. Decisiones pendientes de César: titularidad de lo de origen municipal, revocación del PAT, nombre/marca pública
    (Hefesto vs. nombre personal), qué públicos actuales archivar, y aprobar repo por repo antes de cambiar visibilidad.

## Tabla de candidatos

Leyenda de ola: 1 = diciembre, 2 = enero, 3 = febrero–marzo, X = excluido hasta resolver titularidad, — = no abrir.

| Repo / pieza | Valor para terceros | Estado | Licencia | Limpieza antes de abrir | Ola | Decisión de César pendiente |
|---|---|---|---|---|---|---|
| patron-oportuno | Plugin de Claude Code (hook + MCP + CLI) que avisa refactors con tree-sitter (PHP/Python/TS) | Maduro: 231 commits, 53 archivos de test, 1 workflow, README en español | Apache-2.0 (ya) | Purgar `.superpowers/` de la historia, rutas en `docs/`, README en inglés, PO-01 (CD sin hashes) o sacar el CD | 1 | Nombre público y si lo publica en el marketplace de plugins |
| hefesto-chile (crate de `hefesto-scaffold/core-rs`) | RUT, IVA, DTE, índices (UF), checkout en Rust + Wasm, útil a cualquier dev chileno | En `develop` del scaffold desde 13-nov; 0 menciones municipales; dep única `rust_decimal` | MIT OR Apache-2.0 | Extraer a repo nuevo sin historia (el scaffold arrastra la importación municipal), quitar `publish=false`/`UNLICENSED`, README inglés, docs.rs | 1 | Confirmar que la lógica no se portó de `laravel-muni-shared` (RUT) y el nombre (`chile-rs`) |
| Pack de skills limpias (`delegacion-por-esfuerzo`, `v0-a-inertia`, `python-servicio`, `inertia-react-design`, `bash-bats`) | Skills reutilizables para Claude Code (delegar por costo, portar v0 a Inertia, servicios Python, tests bats) | Escritas por César, 0–1 menciones municipales (salvo bash-bats: 23 de infra) | MIT | Traducir al inglés, quitar referencias a Xeon/Contabo/cuentas, ejemplos genéricos | 1 | Qué skills entran |
| cumplimiento-abierto | Bitácora de evidencia encadenada por sha256 e inmutable por triggers, guardia de publicación y sala limpia bwrap | 25 commits, sin remoto, 25 tests, README en inglés, CONTRIBUTING/SECURITY/COC ya escritos | Apache-2.0 (ya) | **Revocar y purgar el PAT de la historia**; quitar `.superpowers/`; 40 IPs privadas y 12 rutas `/home/cesar`; revisar las 10 menciones municipales y que no aparezca el cliente de probanza; cerrar CA-1..CA-4 | 2 | Revocar el token; confirmar que nada viene de probanza (cliente) |
| Arquitecto/constructor multi-modelo (generalizar `minimax-con-arquitecto-claude`) | Flujo de plan sellado + constructor barato + compuerta de verificación + revisor de otra casa: muy demandado en la comunidad de agentes | 38 archivos, en uso diario | MIT | 30 menciones municipales, cuentas, cadenas de proveedores y cuotas propias; reescribir como plantilla genérica | 2 | Si se abre la metodología o solo un artículo |
| red-team-fuzzer + universal-pattern-detector | Escáneres estáticos de patrones de riesgo en Laravel/Livewire/Filament sobre el diff | 636 y 1595 líneas; viven en `/usr/local/bin` y en el repo `scripts` (mezclado) | Apache-2.0 | Repo nuevo sin la historia de `scripts`; tests; aclarar en README que no es fuzzing; quitar 2 menciones municipales | 2 | Confirmar que no se escribieron por encargo municipal |
| xeon-rc-orchestrator → `claude-rc-fleet` | Controlar sesiones de Claude Code Remote Control en tmux desde Telegram/Termux | 156 commits, 41 tests, CI | MIT (python-telegram-bot es LGPL-3.0: compatible como dependencia) | 208 rutas `/home/cesar`, 842 menciones de Xeon/Tailscale, 13 municipales; cerrar XRC-1/XRC-2; config genérica | 2 | Nombre y si quita el traspaso de cuenta |
| ai-quota-monitor | Tablero de cuotas de Claude, Codex, Copilot, MiniMax, DeepSeek, Antigravity | 104 commits, 24 tests | MIT | 10 hallazgos gitleaks en `.superpowers/` (verificaciones), 75 rutas, 250 infra, 51 IPs; quitar scraping de cuentas propias; deploy genérico | 2 | Revisar si alguna fuente de cuota viola términos de un proveedor |
| Vectores de firma canónica (M9 de `pu-contratos`, `hefesto-crypto::merkle`, esquemas `hefesto.*/v1`) | Vectores de conformidad JCS + sha256 + Merkle RFC 6962 entre PHP, TS y Rust | Propuesta (M9 «chico ahora»); crate merkle en `develop` sin prueba de consistencia | Apache-2.0 | Terminar M9; extraer sin historia; nombres neutros | 3 | Esperar a que `pu-contratos` cierre |
| Motor declarativo (TypeSpec → manifiesto UI → validadores) | Generar formularios/validaciones multi-stack desde un contrato | En `feature/motor-declarativo` + carriles `md-*`, no integrado | Apache-2.0 | Integrar primero; extraer sin historia del scaffold | 3 | Si es ventaja comercial o se abre |
| ci-xeon → «runners efímeros QEMU en una sola máquina» | CI barato y aislado en hardware propio | 303 commits, 48 tests, en producción | Apache-2.0 | Reescritura: 415 menciones municipales, 1201 de infra, topología completa de la red y de los runners | 3 | Si se abre; riesgo de topología alto |
| hefesto-anonimizador | Seudonimización fail-closed de PII chilena (RUT, teléfono, nombres) antes de un LLM | 48 commits, 35 tests, mediciones de recall en README | Apache-2.0 | Cerrar AN-01 (recall persona 0,65) o documentarlo como límite; quitar «KraftDo SpA»; modelo `es_core_news_md` con licencia GPL-3.0 según su ficha (verificar): descargarlo, no empaquetarlo | 3 | Confirmar procedencia (existe `laravel-anonimizacion` municipal) |
| hefesto-laravel-ui | Kit de 90 componentes Blade/Alpine + tema Filament 5 | `develop` derivado de código ajeno/municipal; reescritura limpia (PR #9) cerrada con 12 de 90 componentes | — | Reescritura completa en sala limpia y repo sin historia | X | Titularidad + terminar la reescritura |
| hefesto-laravel-shared, -mfa, -acceso, -candados, -centinela, -onboarding, -panel-base, -arcop-panel | Paquetes Laravel genéricos (privacidad Ley 21.719, MFA, candados de seguridad…) | v0.1.0; shared y arcop-panel reescritos limpios el 23-nov pero conservan la historia vieja | — | Titularidad; reescritura limpia de los que faltan; publicar desde repo sin historia | X | Titularidad |
| hefesto-scaffold (y su generador) | Base única Laravel + presets | Muy endurecido; nace de la importación municipal | — | Igual que arriba | X | Titularidad |
| arcop-open-gen-auditor (x2) | Auditor ARCOP | 46 menciones municipales; código municipal según la memoria de la sala limpia | — | — | X | Titularidad |
| ↳ actualización 1-dic noche (César) | | `hefesto-arcop-open-gen-auditor`: archivado. `arcop-open-gen-auditor-sistema-completo`: la copia PHP (`Muni\Arcop`, 43/45 archivos idénticos a muni-graneros/laravel-arcop-panel v0.4.1) se RETIRA del monorepo, sin panel Blade mientras no haya cliente. El código JS (`apps/gen-auditor`, `packages/arcop-open`) es de César, hecho por su cuenta y copiado después a la Municipalidad: procedencia anotada en el NOTICE y el README del repo (carril `fix/retirar-copia-php`) | MIT, tras la limpieza | Retirar copia PHP; NOTICE de procedencia; aprobación de César repo por repo | condicional | Aprobación de César |
| strix-guard (en `scripts`) | Compuerta pre-push | 107 menciones municipales, 36 archivos | — | Reescritura | X | Titularidad |
| ai-core | Daemons de CVE y radar | Autor `kraftdo.cl`, 485 menciones municipales | — | — | X | — |
| scripts (repo completo) | Operación mixta | Mezcla Hefesto y municipal | — | Extraer piezas, nunca el repo | — | — |
| hefesto-signudoc | Fork de SignuDoc (MIT, upstream de terceros) con puente multi-tenant | 602 commits, mayoría del upstream | MIT (upstream) | Contribuir el puente al upstream en vez de abrir un fork propio | 3 (PR upstream) | Si contribuye upstream |
| spaudit-corregido, probanza | Proyectos de cliente | Identifican al cliente (SP-1) | — | — | — | Nunca |
| ecosistema-obsidian | Superseded por `obsidian:sync` | 159 menciones municipales | — | — | — | Archivar |
| configsync, vigilancia-ia, ytm-curator-d, notion-obsidian | Herramientas personales | Funcionan; datos y topología personales | ytm: MIT; vigilancia: AGPL-3.0 obligada | Mucha (cámaras, cookies, dotfiles) | 3 opcional (solo ytm y notion-obsidian) | Si quiere proyectos «de fin de semana» en el perfil |

---

## 1. Hallazgos que cambian el planteamiento

### 1.1 Lo que ya es público no suma y puede restar

- 92 repos públicos en `buguenocesar92`, **0 estrellas, 0 forks**, y GitHub no detecta licencia en ninguno. Sin
  licencia nadie puede reutilizarlos legalmente; para un reclutador se ven como volcado masivo (la mayoría se
  actualizó por última vez en tres ráfagas: 18-oct, 27-oct y 30-oct).
- Tipos: ~52 kits de despliegue de software de terceros (Ghost, Mautic, Discourse, BookStack, Odoo…), 27
  «aplicaciones verticales» `hefesto-app-*`, 7 apps Node/Odoo y algunos sueltos (`portafolio`,
  `hefesto-studio-docker`, `ordenia-docker-coolify-supabase`).
- Los 17 hallazgos gitleaks de los públicos parecen ejemplos o fixtures; lo grave son los rastros internos
  (`HANDOFF-MAESTRO-ECOSISTEMA.md`, `.superpowers`, rutas, hosts, topología). Detalle por repo en §6.
- `hefesto-pos-source` es público y su auditoría tiene dos hallazgos ALTOS (POS-01 token compartido sin identidad,
  POS-02 negocio en una fila JSON): abierto así, documenta cómo atacar a quien lo use.

### 1.2 Procedencia: la mitad del código «genérico» viene de la base municipal

- Los nueve `hefesto-laravel-*` y `hefesto-scaffold` empiezan con el commit «Importación inicial desde la base propia»
  (4 y 5-oct). La memoria de la sala limpia del 23-nov lo describe como código municipal con namespaces cambiados.
  Solo `hefesto-laravel-shared` y `hefesto-laravel-arcop-panel` se reescribieron en sala limpia (1.0.0, PR #7), y se
  integraron con `merge --allow-unrelated-histories`: **la historia vieja sigue dentro del repo**.
- `hefesto-laravel-ui`: el PR #9 de reescritura limpia se cerró con 12 de 90 componentes; el commit `e4d2882` dice
  que la implementación anterior era «derivada de código ajeno».
- Regla del encargo: todo eso queda **excluido** hasta que César resuelva la titularidad. Si se resuelve a su favor,
  igual se publica desde un repo nuevo sin historia, con solo el código reescrito.
- **Dependencia pendiente:** `~/Dev/reports/personal/hefesto-historia-origen-muni-20261201.md` no existía al escribir
  este plan (lo está redactando otro agente). Repos con sospecha de origen municipal a contrastar con ese informe:
  los 9 `hefesto-laravel-*`, `hefesto-laravel-ui`, `hefesto-scaffold` (incluido `generador/`, que viene de la misma
  importación), `arcop-open-gen-auditor-sistema-completo`, `hefesto-arcop-open-gen-auditor`, `hefesto-anonimizador`
  (coincide en propósito con `laravel-anonimizacion`), `strix-guard`, `red-team-fuzzer`, `universal-pattern-detector`,
  `ci-xeon`, `ai-core` y las skills `blade-livewire-design`, `auditoria-seguridad`, `publicar-paquete`,
  `catalogo-funcional`, `mapa-funcional`, `propagar-fix`, `variante-en-ecosistema`, `cerrar-rama`.

### 1.3 Secretos y rastros (conteos; ningún valor impreso)

| Repo | gitleaks (historia) | Qué es | Acción |
|---|---|---|---|
| cumplimiento-abierto | 2 (`github-pat`, `generic-api-key`) en `.superpowers/minimax/cumplimiento-c1/plan.md`, commit `4d279139` | El PAT tiene 40 caracteres y entropía 4,25: **parece real** | Revocar en GitHub ya; `git filter-repo` antes de cualquier remoto público |
| ai-quota-monitor | 10, en `.superpowers/minimax/monitor-cuotas/verificacion.txt` | Salida de verificación pegada | Purgar `.superpowers/`; rotar si alguno es real |
| scripts | 15 (bats y planes) | Mayoría fixtures de test, algunos en planes | No se abre el repo |
| hefesto-scaffold | 3 en `.superpowers/…/ObsidianSyncTest.php.txt` | Fixtures | Repo excluido |
| hefesto-signudoc | 7, tests y `docs/hefesto/api-puente.md` | Fixtures + doc del puente | Revisar el doc si se contribuye upstream |
| hefesto-lead-finder | 6, todos en `tests/` | Fixtures | No candidato |

Rastros de entorno en candidatos: `/home/cesar` (patron-oportuno 985, xeon-rc 208, ai-quota-monitor 75,
cumplimiento 12), nombres de host e infraestructura (`xeon`, `contabo`, `tailscale`: xeon-rc 842, ai-quota 250),
IPs privadas o de Tailscale (cumplimiento 40, ai-quota 51), autores con correo de host (`xeon.local`, `xeon-x99`) y
**commits con autor `anthropic.com`** en hefesto-signudoc, hefesto-lead-finder, hefesto-anonimizador,
ecosistema-obsidian, hefesto-laravel-acceso y -mfa. Con la regla de «sin atribución a IA», reescribir esos autores
(`git filter-repo --mailmap`) antes de abrir cualquiera que los tenga.

---

## 2. Ficha por candidato

### Ola 1

**patron-oportuno** — «refactor radar» para agentes.
- Valor y público: devs que usan Claude Code u otros agentes; mide lo que el agente acaba de escribir y propone la
  técnica de refactor concreta (Extract Method, objeto parámetro, mapa en vez de `switch`). Encaja con la
  conversación actual sobre calidad del código generado por IA.
- Estado: 231 commits, 508 archivos, 53 de tests, CI (1 workflow, hoy en el Xeon), release con lock por hash,
  dependencias fijadas (tree-sitter 0.26 y gramáticas, `mcp==2.3.0` opcional), todas MIT.
- Licencia: Apache-2.0 con NOTICE (ya).
- Limpieza: `git filter-repo --path .superpowers --invert-paths`; quitar rutas de `docs/revision-corpus-*` y
  `corpus/herramientas`; README y mensajes en inglés (mantener `README.es.md`); el CD (`scripts/cd_deploy.sh`) es
  interno: fuera del repo público o reescrito con `uv sync --locked` (cierra PO-01).
- Esfuerzo: S–M (3–5 días). Riesgo: bajo (no toca red ni datos; el hook lee solo el árbol local).

**chile-rs (crate `hefesto-chile`)**.
- Valor: validación y cálculo chileno (RUT, IVA, DTE, UF, checkout) en Rust con bindings Wasm para JS/PHP/Python.
  Hay muchos validadores de RUT sueltos, pero no una librería común multi-lenguaje con IVA y DTE: hueco real.
- Estado: crate creado el 13-nov en `core-rs` (147 archivos del workspace), 0 menciones municipales, una dependencia
  (`rust_decimal`, MIT). Workspace declara `license = "UNLICENSED"` y `publish = false`.
- Licencia: `MIT OR Apache-2.0` (convención del ecosistema Rust).
- Limpieza: extraer `core-rs/crates/hefesto-chile` (+ bindings Wasm si aplica) con `git filter-repo --subdirectory-filter`
  a un repo nuevo, comprobar que no queda historia de la importación, renombrar sin marca, docs en inglés, ejemplos
  y `cargo publish --dry-run`.
- Esfuerzo: S (3–4 días) + publicar en crates.io y npm. Riesgo: bajo. Atención: un error en IVA/DTE en una librería
  pública tiene impacto; tests con vectores del SII y descargo claro.

**Pack de skills de Claude Code**.
- Valor: skills reutilizables y probadas en uso real. Primera tanda limpia: `delegacion-por-esfuerzo`,
  `v0-a-inertia`, `python-servicio`, `inertia-react-design`, `bash-bats`.
- No entran: skills de terceros instaladas (cloudflare, supabase, vercel, ponytail, logo-design, ansible —esta GPL-3.0—,
  livewire-development, security-audit, seguridad-web, synced), las municipales (`informe-graneros`,
  `requerimientos-graneros`, `cve-auto-fix`, `nuevo-sistema`, `deploy-isla`) y las de operación del Xeon (`xeon-*`).
- Licencia: MIT. Limpieza: inglés, ejemplos neutros, quitar Xeon/Contabo/cuentas (bash-bats tiene 23 menciones de
  infraestructura). Esfuerzo: S (2–3 días). Riesgo: bajo.

### Ola 2

**cumplimiento-abierto**.
- Valor: núcleo abierto para reunir evidencia de cumplimiento (bitácora encadenada por inquilino, inmutable por
  triggers de Postgres, guardia que impide publicar datos de clientes, sala limpia con bwrap). Público: equipos que
  preparan auditorías (Ley 21.719, ISO 27001) y quien construye con agentes sin contaminar procedencia.
- Estado: repo nuevo del 29-nov «sin historia heredada», 104 archivos, Pest 4, README inglés + español, CONTRIBUTING,
  SECURITY, CODE_OF_CONDUCT, CHANGELOG. Sin remoto. Hay cambios sin commitear en el checkout.
- Licencia: Apache-2.0 (ya).
- Limpieza: revocar y purgar el PAT; purgar `.superpowers/`; 40 IPs y 12 rutas; revisar las 10 menciones municipales y
  que ningún fixture o texto venga de probanza (cliente); cerrar CA-1 (triggers sin esquema), CA-2/CA-3 (la sala
  limpia deja `.git` y el estado del arquitecto escribibles) y CA-4 (PII en la bitácora inmutable).
- Esfuerzo: M (1–2 semanas). Riesgo: medio (se presenta como herramienta de seguridad: los hallazgos abiertos se
  notarían).

**Arquitecto/constructor multi-modelo** (desde `minimax-con-arquitecto-claude`).
- Valor: el flujo «el modelo caro planifica y sella; uno barato construye con TDD; la compuerta guarda el código de
  salida real; revisa otra casa» es la pieza más original del ecosistema y el mejor material para LinkedIn.
- Estado: 38 archivos, uso diario, muchas lecciones (re-plan que borra el plan, constructor que toca el arnés…).
- Licencia: MIT. Limpieza: 30 menciones municipales, nombres de cuentas, cadenas de proveedores, cuotas y rutas;
  reescribir como plantilla con adaptadores de proveedor. Esfuerzo: M (1–2 semanas). Riesgo: bajo-medio (no revelar
  qué cuentas o entidades usan cada proveedor).

**Escáneres estáticos** (`red-team-fuzzer`, `universal-pattern-detector`).
- Valor: reglas de riesgo para Laravel/Livewire/Filament aplicadas al diff, pensadas para revisar código de agentes.
- Estado: scripts únicos (636 y 1595 líneas), sin repo propio; `universal-pattern-detector` vive en `scripts`.
- Licencia: Apache-2.0. Limpieza: repo nuevo, tests de reglas, renombrar `red-team-fuzzer` (el propio docstring
  admite que no hace fuzzing: el nombre engaña), salida SARIF para GitHub code scanning.
- Esfuerzo: S–M. Riesgo: bajo. Condición: confirmar procedencia (sospecha municipal, §1.2).

**claude-rc-fleet** (desde `xeon-rc-orchestrator`).
- Valor: abrir, reanudar y cerrar sesiones de Claude Code Remote Control desde el teléfono. Nicho pero muy compartible.
- Estado: 156 commits, 41 tests, CI, Python 3.12, `python-telegram-bot` (LGPL-3.0, válido como dependencia de MIT).
- Limpieza: 208 rutas, 842 menciones de host/Tailscale, 13 municipales; cerrar XRC-1 (manda email y rutas a Telegram)
  y XRC-2 (teclea en todos los paneles sin filtrar por raíz); hacer opcional el traspaso de cuenta.
- Esfuerzo: M. Riesgo: medio (es un control remoto de una shell: el modelo de amenazas tiene que estar en el README).

**ai-quota-monitor**.
- Valor: un tablero de cuotas para varios proveedores de IA; mucha gente paga varios planes y no sabe cuánto le queda.
- Estado: 104 commits, 24 tests. Limpieza: 10 hallazgos gitleaks en `.superpowers/`, 75 rutas, 51 IPs, 250 menciones
  de infraestructura; quitar todo lo que lee sesiones o cookies de cuentas propias si algún proveedor lo prohíbe.
- Licencia: MIT. Esfuerzo: M. Riesgo: medio (términos de servicio de los proveedores; revela qué planes usa César).

### Ola 3

- **Vectores de firma canónica**: repo de vectores de conformidad (JCS, sha256 del catálogo como bytes del archivo,
  ULID y fechas acotadas, Merkle RFC 6962 con prueba de consistencia) con harness en PHP, TS y Rust. Apache-2.0.
  Esperar a M9 y a que `pu-contratos` cierre. Esfuerzo M. Riesgo bajo.
- **Motor declarativo**: TypeSpec → manifiesto de UI → validadores PHP/Astro/móvil/Python. Integrar antes; luego
  decidir si es ventaja comercial. Esfuerzo L. Apache-2.0.
- **Runners efímeros QEMU en una sola máquina** (desde `ci-xeon`): reescritura con config de ejemplo, sin
  topología, sin listas de repos, sin reglas de entidades. Esfuerzo L. Riesgo alto si se abre el original.
- **Anonimizador de PII chilena**: Apache-2.0 tras cerrar AN-01/AN-02 o documentarlos; `es_core_news_md` se
  descarga en tiempo de ejecución (su ficha indica GPL-3.0: verificar antes de redistribuir en una imagen).
  Esfuerzo M. Condición: procedencia.
- **SignuDoc**: proponer el puente multi-tenant como PR al upstream (MIT) en vez de abrir un fork propio.
- Opcionales «de fin de semana»: `ytm-curator-d` (MIT; cerrar YT-1 `diagnose=True`, 31 rutas) y `notion-obsidian`
  (limpio, pequeño). `vigilancia-ia` no: cámaras domésticas, y `ultralytics` obligaría a AGPL-3.0.

---

## 3. Olas, narrativa y cadencia

### Ola 1 — «Herramientas para trabajar con agentes sin perder calidad» (diciembre)
- **GitHub**: patron-oportuno con un GIF del hook avisando un Extract Method en una función que el agente acaba de
  inflar; chile-rs con un playground Wasm (validar un RUT y calcular IVA en el navegador); `claude-skills` con una
  tabla de qué hace cada skill.
- **LinkedIn** (3 publicaciones, una por semana): (1) «El agente escribe rápido; ¿quién mide si escribe bien?» con el
  antes/después de patron-oportuno; (2) «Una librería chilena para RUT, IVA y DTE en Rust que corre en PHP y JS»;
  (3) «5 skills de Claude Code que uso a diario» con un caso de cada una.
- Por qué importa: muestra criterio de ingeniería con IA, no solo uso de IA; chile-rs da visibilidad local.

### Ola 2 — «Agentes con disciplina: planes sellados, evidencia y compuertas» (enero)
- **GitHub**: el flujo arquitecto/constructor con un ejemplo de punta a punta (plan sellado → constructor → compuerta
  que rechaza sin gastar modelo → revisor de otra casa); cumplimiento-abierto con una demo de la bitácora que detecta
  una fila alterada; escáneres con salida SARIF en un PR de ejemplo; claude-rc-fleet con un video del teléfono.
- **LinkedIn**: un artículo largo con métricas reales del flujo (p. ej. tasa de aprobación a la primera; la línea
  base del 1-nov fue 27 %), más una publicación por repo. Reutilizar las lecciones de la memoria (re-plan que
  reescribió un plan sellado, constructor que tocó el arnés de revisión) como historias de fallos: es el tipo de
  contenido que más se comparte.
- Por qué importa: posiciona a César como alguien que opera agentes en producción con controles, no con demos.

### Ola 3 — «Infraestructura propia y contratos verificables» (febrero–marzo)
- **GitHub**: vectores de firma (badge «conforme» para implementaciones de terceros), motor declarativo, runners QEMU.
- **LinkedIn**: «CI aislado por VM en una sola máquina de segunda mano», «cómo probamos que PHP, TS y Rust firman lo
  mismo». Charla posible en una comunidad local (Laravel Chile, Rust Chile) con la ola 2 y 3.

### Cadencia
- Una salida por semana como máximo, martes o miércoles por la mañana (hora de Chile), con release etiquetado y
  firmado el mismo día y publicación en LinkedIn al día siguiente.
- Antes de cada salida: checklist de §5 en verde y aprobación explícita de César del repo concreto.
- Cada mes: un «changelog público» corto en LinkedIn con lo que entró y lo que aprendió.

### Métricas de éxito (revisar a 30, 90 y 180 días)
| Métrica | 30 días | 90 días | 180 días |
|---|---|---|---|
| Estrellas totales en repos abiertos por este plan | 50 | 300 | 1000 |
| Forks / dependientes (crates.io, npm, Packagist) | 3 | 15 | 40 |
| Issues o PR de terceros | 1 | 10 | 25 |
| Descargas de chile-rs (crates.io + npm) | 100 | 1000 | 5000 |
| Impresiones LinkedIn por publicación técnica | 2000 | 5000 | 10 000 |
| Menciones externas (blogs, newsletters, listas «awesome») | 0 | 2 | 5 |
| Seguidores GitHub | +30 | +150 | +400 |
Las cifras son objetivos de referencia, no predicciones; lo que importa es la tendencia y la proporción issues/estrellas.

---

## 4. Riesgos de abrir (seguridad y legal)

- **Topología**: ci-xeon, xeon-rc-orchestrator, ai-quota-monitor y vigilancia-ia describen el host, sus servicios,
  puertos, cuentas y Tailscale. Solo se abren reescritos con configuración de ejemplo; nunca el repo original ni su
  historia.
- **Cruce de entidades**: varios repos personales mencionan a la municipalidad (ci-xeon 415, ai-core 485,
  ecosistema-obsidian 159, scripts 150). Abrir uno de ellos publicaría información de otra entidad: prohibido.
- **Herramientas de seguridad con hallazgos abiertos**: candados (3 ALTAS), cumplimiento (4 MEDIAS) y escáneres
  serán leídos por gente que busca fallos. Abrir solo con los ALTOS y MEDIOS cerrados o declarados en SECURITY.md.
- **Probidad** (ver `muni-a-hefesto-inventario-20261201.md` §4.2): publicar con marca Hefesto productos parecidos a
  sistemas municipales puede leerse como aprovechamiento del cargo. Lo de olas 1–2 no tiene relación de dominio con
  la municipalidad; aun así conviene que el perfil no mencione a la municipalidad junto a Hefesto.
- **Clientes**: spaudit y probanza identifican a un colegio; nunca se abren, y cumplimiento-abierto se revisa contra
  ellos.
- **Ley 17.336**: cada repo abierto lleva LICENSE, NOTICE con terceros y `SPDX-License-Identifier` en las cabeceras;
  verificar con `composer licenses`, `pip-licenses`, `cargo deny check licenses` en CI que no entra GPL/AGPL en algo
  permisivo.

---

## 5. Requisitos transversales para cada repo abierto

1. **Historia**: repo público nuevo publicado desde el privado sin historia previa (o con `git filter-repo` probado):
   sin `.superpowers/`, `AGENTS.md`/`CLAUDE.md`/`AI_GITFLOW_RULES.md` internos, autores `anthropic.com` ni hosts
   locales; `gitleaks git` y `trufflehog` en 0 sobre la historia final.
2. **Documentos**: README en inglés (con `README.es.md`), LICENSE, NOTICE si aplica, CONTRIBUTING, SECURITY.md (canal
   privado de reporte con GitHub Private Vulnerability Reporting), CODE_OF_CONDUCT (Contributor Covenant 2.1),
   CHANGELOG, plantillas de issue/PR. cumplimiento-abierto sirve de modelo.
3. **CI pública sin exponer el Xeon**:
   - El repo público usa solo `runs-on: ubuntu-latest` (minutos gratis en públicos). Sin etiquetas del Xeon, sin
     self-hosted: un PR de un fork nunca debe ejecutarse en hardware propio.
   - `permissions: contents: read` por omisión, `pull_request` (no `pull_request_target`), sin secretos en PR de forks,
     acciones fijadas por SHA, Dependabot/Renovate para acciones.
   - Desarrollo diario en el repo privado con CI del Xeon como hoy; un workflow «publicar» (manual, desde el privado)
     empuja al público solo la rama y el tag liberados, tras pasar la guardia de publicación de cumplimiento-abierto
     y gitleaks. Así el despachador del Xeon sigue ignorando los públicos por diseño y nada del Xeon aparece afuera.
   - Análisis gratuitos para públicos: CodeQL, OpenSSF Scorecard, `cargo deny`/`composer audit`/`pip-audit`.
4. **Firma**: commits firmados (SSH signing de git, clave dedicada para lo público, «Vigilant mode» en GitHub), tags
   firmados, releases con artefactos firmados por Sigstore (`cosign`/attestations de GitHub) y SBOM. Publicación en
   registros con «trusted publishing» (crates.io, PyPI, npm con provenance) en vez de tokens largos.
5. **Calidad mínima**: tests en verde en CI pública, badge de cobertura, ejemplo ejecutable en 5 minutos, versión
   semántica desde 0.1.0.
6. **Atribución**: César como único autor; sin coautoría ni menciones a IA en commits, releases ni README.
7. **Perfil**: README de perfil en GitHub con las tres olas fijadas (pinned), y archivar o volver privados los
   públicos que no aporten (ver §6).

---

## 6. Repos públicos actuales: limpieza

Auditoría de los 92 públicos (clonados completos en un directorio temporal, escáner de conteos + gitleaks
`--redact`; las licencias upstream son de conocimiento general, inferidas de la imagen y de los `LICENSE-*`, a
verificar las que tienen `ee/` o términos comerciales: Formbricks, Dify, Authentik, Langfuse, Infisical, SigNoz).

**Composición.** ~52 kits de despliegue de software de terceros (solo referencian imágenes Docker; ninguno copia
código upstream), 27 `hefesto-app-*` verticales (1–6 commits cada una), 7 apps Node/Next/Odoo
(`*-supabase-odoo`, `distribuidora`, `pos-source`) y 3 sueltos (`hefesto-studio-docker`, `portafolio`,
`ordenia-docker-coolify-supabase`). Todos los README en español; todos los commits con el correo personal.

**Licencias.** Solo `hefesto-academia` y `hefesto-academia-moodle-supabase` tienen un MIT propio (con titular difuso:
«Hefesto deployment configuration contributors»); `hefesto-marketing-mautic-mysql` tiene un texto propio no estándar;
16 kits traen solo el `LICENSE-<Software>` del upstream y los dos de LibreDTE el `COPYING` AGPL. Las apps propias no
tienen licencia. Resultado: el código propio de casi todos es «todos los derechos reservados».

**Secretos.** 17 hallazgos gitleaks en 7 repos, todos con aspecto de ejemplo o fixture según contexto (no se
imprimieron valores): `dify-ia-aplicada` (5, `.env.example`), `mvps-coolify` (3, `apps.tsv`), `secretos-infisical`
(2, ejemplo de demostración), `observabilidad-ia-langfuse` (2, `curl -u` en docs), `inventario-homebox-supabase`
(2, script de prueba), `app-optica` (1, doc de arquitectura), `cotizaciones-supabase-odoo` (1, script). Los `.env`
de la historia son plantillas (`.env.prod.example`, `.env.example.plantilla`). `hefesto-vault-onedrive-api-2fa-v3`
tiene 4 archivos con nombre de credenciales/secretos en la historia que **no se abrieron**: revisarlos a mano.

**Problemas graves y recomendación por repo** (solo recomendación; la decisión es de César):

| Repo | Problema | Recomendación |
|---|---|---|
| hefesto-studio-docker | `dist/`, `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`, `.superpowers`/`.claude`, rutas `/home/cesar/Dev/personal/...`, lista de repos con sus checkouts, hosts `xeon.local`/`xeon-x99`, 273 menciones KraftDo | Volver privado ya; si se quiere público, repo nuevo sin historia |
| portafolio | Repite el HANDOFF y rutas locales, 13 menciones de infra, «KraftDo» como primer cliente, 1 «Municipalidad» en un seeder, README de plantilla Astro | Volver privado y rehacer el portafolio como vitrina de las olas (es la portada del perfil) |
| hefesto-academia, hefesto-academia-moodle-supabase | `.superpowers/minimax/cve-2026-126714/{reporte.md,verificacion.txt}` con rutas locales en la historia; duplicados | Purgar historia o archivar uno y rehacer el otro |
| hefesto-pos-source | README dice «privada», nombra a un competidor, y la auditoría tiene POS-01/POS-02 ALTOS | Volver privado |
| hefesto-acceso-remoto-wireguard | 92 menciones de xeon/contabo/tailscale: describe la topología aunque el rango sea de ejemplo | Volver privado o genericizar |
| ordenia-docker-coolify-supabase, hefesto-enlaces-shlink-supabase, hefesto-eventos-pretix-supabase, hefesto-metricas-umami-supabase | Menciones KraftDo (1–4) | Reemplazar la marca |
| hefesto-app-flota-vehiculos | 1 mención municipal | Revisar el contexto y quitarla |
| Parejas duplicadas: academia/academia-moodle, facturacion-chile-libredte/libredte-facturacion, coolify-vps-gestionado/vps-administrado-coolify, storage-onedrive-docker-2fa/vault-onedrive-api-2fa-v3 | Ruido y mantenimiento doble | Archivar uno de cada pareja |
| 27 `hefesto-app-*` + 7 apps Node/Odoo | Sin licencia, 1–6 commits, sin tests visibles: no son «open source» y diluyen el perfil | O se les pone licencia y README en inglés, o se archivan/privatizan; para reputación, mejor menos repos y más cuidados |
| ~52 kits de despliegue | Útiles para pymes, pero son configuración de terceros sin licencia propia | Consolidar en **un** repo `self-hosted-kits` (monorepo) con licencia MIT para la configuración propia, NOTICE con la licencia de cada upstream (varios AGPL/GPL: Moodle, Mautic, Dolibarr, Kimai, listmonk, Metabase, pretix, HedgeDoc, Vaultwarden, FreshRSS, Vikunja, Gokapi, LibreTranslate, Rallly, Homebox, Paperless-ngx, Discourse, IT-Tools, Wallos, Easy!Appointments) y aclarar que solo referencia imágenes |
| Los 17 falsos positivos de gitleaks | Ensucian el escaneo de cualquier contribuidor | Valores de ejemplo obvios (`changeme`) o `.gitleaksignore` |

Orden sugerido para esta limpieza (antes de la ola 1, para que el perfil esté presentable cuando lleguen visitas):
privatizar `hefesto-studio-docker`, `portafolio`, `hefesto-pos-source` y `hefesto-acceso-remoto-wireguard`;
archivar duplicados; decidir el destino de las apps verticales; consolidar kits en un monorepo. Esfuerzo ≈ 3–5 días.

---

## 7. Fuentes y límites

- Fuentes: `auditoria-hefesto-*-20261201.md` e índice, `muni-a-hefesto-inventario-20261201.md`,
  `hefesto-laravel-ui-*-20261201.md`, `pu-contratos-pruebas-propuesta-20261201.md`,
  `probanza-a-nucleo-diagnostico-20261201.md`, memoria del proyecto, metadatos git locales, `gh repo list`.
- Métricas: un escáner propio por repo (conteos de patrones en `HEAD`, nombres de archivo sensibles en la historia,
  dominios de autor, gitleaks `--redact` sobre la historia completa); los públicos se clonaron en un directorio
  temporal y se borraron.
- No se ejecutaron tests ni se midió cobertura; «estado» sale de conteos y de las auditorías del 1-dic.
- Las licencias de modelos y de software upstream marcadas «verificar» deben confirmarse en su fuente antes de abrir.
- `hefesto-historia-origen-muni-20261201.md` no existía: la clasificación X/condicional de §1.2 debe revisarse cuando
  esté.
