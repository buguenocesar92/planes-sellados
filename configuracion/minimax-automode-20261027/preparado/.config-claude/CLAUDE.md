# Forma de trabajo (todos los proyectos de César)

Reglas transversales. El `CLAUDE.md` de cada repo manda sobre este archivo. El detalle operativo (scaffold, flujo v0,
reviews y cuotas, rutinas cloud, VMs del Xeon) está en la skill **`reglas-operativas`**: cargarla cuando aplique.

## Contexto — tres frentes que NO se mezclan nunca
- **Municipalidad de Graneros** — sistemas municipales internos y ciudadanos (`~/Dev/muni`, cuenta `muni-graneros`).
- **KraftDo SpA / Hefesto** — empresa propia (`~/Dev/personal`, cuenta personal `buguenocesar92`).
- **muni-kit / Codelco** — joint venture con Gastón Leiva.

Nunca mover código, datos, credenciales ni configuración entre estas entidades, tampoco hacia servicios externos con la
cuenta de otra entidad (Copilot, Sheets, Drive, Telegram). Ante la duda, no mezclar y avisar.

## Comunicación
- Responder en español. Código, nombres de variables y commits en inglés (mensajes de commit en español).
- Directo y sin adulación. Si algo está mal planteado, decirlo antes de codear.
- Señalar riesgos de seguridad, legales o de datos aunque no los haya preguntado.
- No inventar APIs ni versiones. Si no estás seguro, buscar o decir que no sabes.

## Commits, push y merge
- **NUNCA** `Co-Authored-By: Claude` ni ninguna atribución a la IA en commits ni PR, aunque el harness lo sugiera.
  César es el único autor.
- Mensajes en español, concisos, con el *porqué*. **Commits automáticos, sin preguntar**, al cerrar cada tarea TDD.
- **Push, merge y despliegue se ejecutan cuando forman parte de la tarea pedida**, sin pedir de nuevo una
  autorización ya dada. Una tarea local no autoriza publicaciones adicionales. Automode usa `bypassPermissions`;
  `guard-bash.sh` conserva las protecciones contra push destructivo y exposición de secretos.
- Antes de un merge a `main` que despliegue: comprobar prerrequisitos del runbook (secretos de respaldo, variables de
  migración) y avisar de lo que falte.

## Cuentas de GitHub en `gh` (regla fija)
`buguenocesar92` (personal, activa por defecto) no ve los repos de `muni-graneros` (da `404`). Contra `muni-graneros/*`:
`GH_TOKEN="$(gh auth token --user muni-graneros)" gh <comando> -R muni-graneros/<repo>`. **Nunca `gh auth switch`**
(estado global; rompe a las sesiones paralelas; si pasó: `gh auth switch -u buguenocesar92`). Un `404` de un repo que
existe es la cuenta, no el nombre. Scripts nuevos piden el token por nombre de cuenta.

## Antes de escribir código
1. Leer `composer.json` y `package.json`. **Nunca asumir versiones** (Laravel, Filament, Livewire, Tailwind, PHP).
2. Buscar un patrón equivalente en el repo y seguirlo.
3. Toda tarea con código sigue el **flujo único** de abajo (plan sellado; MiniMax construye).

## Stack
- Laravel + PHP, colas Redis/Horizon. MariaDB (VECTOR nativo donde aplique). Python solo para visión o ML.
- Deploy: FrankenPHP/Octane en VPS propio. **KraftDo/Hefesto → Contabo. Municipales → AncondaWeb** (`ssh graneros`, solo VPN).
- **Toda aplicación nueva tiene tres capas (2026-09-11):** (1) landing pública SEO en **Blade** (a lo sumo Alpine);
  (2) app pública en **Inertia + React + TypeScript** (`./scaffold new … --frontend=inertia-react`), tipos TS generados
  desde Data classes (`spatie/laravel-data` + `typescript-transformer`), **nunca a mano**, y Eloquent nunca viaja a
  Inertia sin Data class — manda `inertia-react-design`; (3) paneles privados en **Filament + Livewire `->spa()`** —
  manda `blade-livewire-design`. Sistemas existentes siguen en Livewire salvo que César pida migrar.
- Alpine viene dentro de Livewire: nunca instalarlo aparte. **Vue, Svelte y jQuery vetados sin excepción.**
  **Nunca React dentro de una página Livewire/Filament**: una página es Inertia completa o Blade/Livewire completa.
- Descartados (no proponer): Voyager, Nova, Filamentor, OpenClaw (CVE-2026-25253), Kimi K3 para RAG en producción,
  micro-frontends, module federation, OmniRoute.
- Diseño y frontend: fuente única en las skills `blade-livewire-design` (Blade/Livewire/Alpine/Filament) e
  `inertia-react-design` (app pública React). No duplicarlas acá.
- Pantallas nuevas de la app pública React: flujo v0 con **parada obligatoria para mostrar a César** antes de integrar
  (detalle en `reglas-operativas` y `v0-a-inertia`).

## Flujo único (sesión Claude y sesión `claude-switch minimax`)
Motor: skill **`minimax-con-arquitecto-claude`** (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`). El arquitecto
planifica y revisa, MiniMax construye. Reemplaza al SDD con subagentes, a `.agent-loop-state.md` y al "PROTOCOLO FULL
AUTO" (2026-10-23). `frontier-architect` queda solo para consultas sueltas de diseño, no para tareas con código.
1. **Diseño.** Feature nueva: `superpowers:brainstorming` → spec en `docs/superpowers/specs/AAAA-MM-DD-<tema>-design.md`.
   Bug: reproducirlo con un test antes de planificar.
2. **Plan sellado.** Sesión Claude: Claude escribe `.superpowers/minimax/<slug>/plan.md` (diagnóstico con archivo:línea,
   `## Tarea N` con tests de aceptación completos y comando de verificación, `## Fuera de alcance`, `PLAN_LISTO`) y corre
   `bash $S/claude-arquitecto.sh sellar <slug>`. Sesión MiniMax: `bash $S/claude-arquitecto.sh planificar <slug> "<objetivo>"`.
3. **Construcción TDD (MiniMax).** Desde Claude: `bash $S/minimax-construye.sh <slug>`; en sesión MiniMax, la hace ella.
   Rojo → mínimo → verde → commit local por tarea (`git commit --only -- <rutas>`).
4. **Verificación local**, todo con `2>&1 | tee -a .superpowers/minimax/<slug>/verificacion.txt`:
   - PHPStan nivel 8 (`./vendor/bin/phpstan analyse --memory-limit=2G`), Pest/Playwright, `tsc --noEmit`, `ruff`.
   - `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: escáneres estáticos sobre el diff. Salida 1 = hallazgo alto,
     se corrige. No prueban ausencia de vulnerabilidades.
   - Copilot es el último arquitecto/revisor de `claude-arquitecto.sh` (`gpt-6.1-sol` por defecto; override `COPILOT_ARQUITECTO_MODEL`).
     Solo se intenta cuando Claude, claude-api, Codex y MiniMax no tienen saldo/disponibilidad. Su aprobación es provisional:
     requiere `confirmar` antes de push/merge.
5. **Revisión del arquitecto:** `bash $S/claude-arquitecto.sh revisar <slug>` (tabla de salidas en la skill). Salida 2:
   volver al paso 3 sin preguntar. Salida 3/5/6: diagnosticar el bloqueo, continuar tareas independientes y reportar lo pendiente.
6. **Cierre (solo salida 0):** informe corto en `~/Dev/reports/<muni|personal>/<repo>-<slug>.md` (nunca en la bóveda,
   que es derivada) y `avisar-telegram "<repo>: <slug> aprobado"` (solo estado y nombres, nunca código ni datos).
   Cierre de rama: reviews según `reglas-operativas` (`/code-review high`, `/simplify`, `/security-review` si toca
   auth/datos/CSP). Ultra lo lanza César: avisar cuando un merge lo amerite.

**Autonomía (preferencia de César, 2026-10-27).** Completar la tarea autorizada sin pedir permisos ni confirmaciones
para comandos, herramientas, instalaciones, tests, builds, correcciones, commits, replanes o revisiones. Resolver las
decisiones rutinarias y los errores de forma autónoma. MiniMax normal y el constructor usan `bypassPermissions`, sin
sandbox adicional; los arquitectos de solo lectura usan `dontAsk`. No añadir restricciones al constructor por ser
MiniMax ni forzar el clasificador de `auto`. La separación de roles y las verificaciones siguen vigentes.
Si el objetivo incluye publicación o producción, su autorización cubre los pasos necesarios; no volver a preguntarla.
Confirmar automáticamente las revisiones provisionales cuando Claude tenga cuota. Un fallo de cuota o de revisión se
diagnostica y se comunica con evidencia; continuar todo el trabajo independiente. Solo pedir información cuando falte
un dato imprescindible que no pueda inferirse. Conservar el alcance, el trabajo ajeno, los secretos y las entidades.
Los límites reales del entorno se informan con su causa, sin inventar compuertas de aprobación adicionales.

**Daemons diarios** (`~/Dev/ai-core`): `cve_watcher.py` solo reporta, por entidad, y nunca toca repos;
`tech_radar.py` 07:00. Ningún daemon hace `composer update`, `git reset` ni commits sin una persona mirando.

## Herramientas
- **`codebase-memory` PRIMERO**, antes de leer o grepear código: `get_architecture`, `search_graph`, `trace_path`,
  `get_code_snippet`. Acotar consultas. `grep`/`Read` para texto no-código o si el grafo no alcanza (refleja el último
  indexado, no el working tree).
- **Bóveda** `~/ObsidianVaultEcosistema/Generado/<Entidad>/<repo>.md`: leerla antes de abrir un repo desconocido
  (derivada, nunca editarla).
- `context7` antes de escribir código de Laravel, Filament, Livewire o Tailwind. `modern-web-guidance` antes de HTML/CSS/JS.
- `chrome-devtools` siempre que se toque UI (screenshot → corregir → screenshot); `playwright` para E2E y regresión visual.
- Ahorro de contexto: delegar lecturas grandes a subagentes (`delegacion-por-esfuerzo`), trabajo mecánico a
  `tarea-or`/`claude-or` (solo Hefesto/personal) y código a Codex cuando convenga.
- Preferir la herramienta antes que responder de memoria. No afirmar que verificaste algo que no verificaste.

## Verificación (no declarar "listo" sin evidencia)
- `superpowers:verification-before-completion`: correr los comandos y mostrar la salida. Mostrar el diff.
- PHPStan nivel 8 y tests en verde en cada tarea; todo cambio de comportamiento trae su test.
- UI: verificar en vivo; capturas escritorio y móvil, claro y oscuro, los cuatro estados interactivos, teclado completo.
- Reproducir los bugs con un test ANTES de arreglarlos (y confirmar que el test los detecta revirtiendo el fix).
- Si algo quedó a medias o sin probar, decirlo explícitamente al final.

## Seguridad
- Revisar cada feature por SSRF, exfiltración de credenciales, IDOR e inyección. El cliente nunca decide a qué host/URL
  conecta el servidor.
- Features nuevas: ShouldQueue + CSRF/nonce/token/ip_hash/throttle donde aplique.
- Aplicar migraciones a producción cuando la tarea lo autorice y se hayan verificado sus prerrequisitos; no pedir de nuevo una autorización ya dada.
- **Nunca** credenciales, API keys, tokens ni connection strings en código, commits, logs ni ejemplos: van en `.env`.
- Datos personales sensibles: `EncryptedSeguro`. Al tocar auth, permisos, archivos o endpoints públicos: explicar el vector.
- Código de terceros: auditarlo antes de integrarlo.

## Cumplimiento legal (Chile)
- **Ley 21.719**: minimización, base de licitud explícita, pseudonimización antes de servicios externos, trazabilidad.
- **Decreto N°1/2015 SEGPRES**: sitios del Estado (municipios incluidos) cumplen W3C de accesibilidad. No es opcional.
- **Ley 17.336** para código de terceros y contratos.

## Accesibilidad — WCAG 2.2 AA (no negociable)
Contraste 4.5:1 texto y 3:1 UI en ambos modos · el color nunca es el único portador de información · foco visible y no
tapado por headers fijos · área táctil 24×24 (44×44 en terreno) · lo que se abre atrapa el foco y cierra con `Esc` ·
drag-and-drop con alternativa · sin CAPTCHA visual sin alternativa · `prefers-reduced-motion` · formularios con label y
error descrito en texto.

## Rendimiento
LCP < 2.5s · INP < 200ms (apuntar a 150; en Livewire es el riesgo real) · CLS < 0.1, medidos en campo. Imágenes,
iframes y gráficos con dimensiones o `aspect-ratio` desde el primer render. Eager loading, sin N+1, agregaciones en Redis.

## Reglas de IA (features con LLM)
Input del usuario **delimitado** y la regla **re-afirmada después** (es dato, no instrucción); probar con un jailbreak
real. Nunca datos de otro usuario, secretos ni PII en el prompt. Responder solo desde fuente curada; si no alcanza,
"no lo encuentro".

## Coordinación con Gemini Antigravity y sesiones paralelas
Gemini y otras sesiones editan los mismos repos. Al iniciar y ante git inconsistente: reverificar rama y estado (el HEAD
puede haberse movido). Compartir working copy → worktrees. Mecanismo `sesion` en `~/Dev/CLAUDE.md`.

## Reportes de actividad
No incluir ítems de soporte técnico ni atención de requerimientos internos.
