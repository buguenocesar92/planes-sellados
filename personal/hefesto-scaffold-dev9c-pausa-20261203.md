# Estado de los carriles de dev-9c en la pausa de Hefesto (3-dic, 16:2x)

Hefesto queda en pausa por orden de César (vía Brain y dev-8e). No se lanzó nada nuevo. Se retoma cuando Brain lo avise.

## Corriendo al pausar (termina solo)
- **Crítica post hoc de `data-py-typespec-real-r2` (#214), Codex a mano en modo read-only.** Escribe en `~/ai-worktrees/hefesto-tsp-ci/.superpowers/minimax/data-py-typespec-real-r2/critica-codex-<fecha>.md`, con el sha256 del plan sellado y el HEAD. Al retomar, leer su línea `CRITICA:`:
  - si hay objeciones reales, se corrigen con un carril r3;
  - si no hay, se lanza `revisar`, pero solo cuando vuelva Actions.

## Cancelado
- El reintento del sellado de `req-throws-autoload-r4` a las 16:50 (`sellar-r4-unico.sh`).
- El bucle de reintentos de 15 min (`reintentos.sh`), que no cumplía la regla de 30 min.

## Por carril
- **#206** (`chore/sacar-planes-develop`, HEAD 9a0f64ce): aprobado por Opus.
  - Falta el CI, porque Actions está bloqueado por billing.
  - Hay que listar los jobs obligatorios por nombre al pedir el merge.
  - El post hoc de `mover-humo-datapy` espera a Gemini.
- **#197** (`feature/req-portal`, HEAD 60faac81, borrador): r3 tiene revisión de Gemini y confirmación de Opus.
  - La auditoría a)-e) del carril MiniMax `req-portal` salió limpia, y ese carril es solo el frontend Astro.
  - El post hoc de `mover-humo-integracion` espera a Gemini.
  - Falta el CI y `gh pr ready 197`.
- **#213** (`fix/req-throws-autoload`, HEAD local d63e4672, sin push; origin en 42fa9349):
  - r2 terminado (lo construyó MiniMax y solo verifica).
  - r3 construido por MiniMax, con la auditoría a)-e) limpia.
  - Gemini objetó r3 en 5 puntos. Por eso se escribió `req-throws-autoload-r4`, que tiene el plan listo y probado y NO está sellado.
  - El r4 se sella con `ARQ_CRITICOS=gemini,copilot` (`copilot,deepseek` mientras Gemini siga en enfriamiento), dentro de `flock /run/user/1000/critica-gemini.lock`. Lleva `COPILOT_CUENTA=buguenocesar92` y `COPILOT_ARQUITECTO_MODEL=auto`.
  - Una vez sellado, lo construye MiniMax (solo test).
  - Final remoto: 9 jobs obligatorios por nombre.
- **#214** (`ci/data-py-typespec-real`, HEAD 0b9c91af, sin push): r2 construido por sonnet. Le falta la crítica post hoc (Codex, en curso) y, después, `revisar`.
- **#211** (`feature/cotizaciones-dominio`, congelado):
  - La Tarea 2 de `cotizaciones-tenant-update` se escribe como un rN cuando `nucleo-comun-r2` esté aprobado y confirmado.
  - origin r2 = 31e5cb19, y el fix 260940d4 ya es su ancestro.
  - El rN exige ese ancestro y prueba destinos B, null y ''.
  - El update masivo queda fuera de alcance, declarado como «comun-tenant-update-masivo (pendiente dev-a3)».
  - Constructor: Codex, porque es zona sensible. Revisor: Gemini.
- **Spec POS** (local b39601ba y d74580ec): la autoautorización queda pendiente de César.

## Reglas vigentes al retomar (3-dic)
- **Constructores.** MiniMax solo construye código o tests puros, sin docker, gh ni red. En zona sensible construye Codex; sonnet solo si Codex no tiene cuota, y se declara en el informe.
- **Revisión.** Revisa Codex, Gemini o Copilot. Si construyó Codex, revisa Gemini. Opus queda solo como confirmación final en zona sensible.
- **Críticas.** Siempre con crítica de otra casa, nunca con `ARQ_CRITICA_PLAN=0` salvo en cambios solo de documentación. Gemini corre dentro de flock. Un reintento por carril cada 30 min como mínimo.
- **Commits.** `git -c core.fsmonitor=false commit --only -- <rutas>`, sin hooksPath ni --no-verify.
- **Final remoto.** El literal más los jobs obligatorios por nombre en pass.
- **Mensajes a dev-8e.** Solo hitos, bloqueos y decisiones para César.
