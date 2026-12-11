# Reglas vigentes de la sesión dev-8c (1-dic, noche)

## ✅ PAUSA LEVANTADA (César, 2-dic 02:30, vía dev-1f): NADA DE CARGA EN EL XEON NUNCA MÁS
Cita: «continues con el plan de arquitecto con todo hefesto sin ci cd de xeon solo codigo ci local cd con los minutos
de la cuenta free personal … nada de carga en este xeon nunnca mas todo por github solo construccion de codigo».
- CI/CD del Xeon APAGADO. RUNNER_CI=github. CI y CD en GitHub Actions (Hefesto: minutos gratis de la cuenta personal).
- En el Xeon solo se construye código (Opus planifica, MiniMax/sonnet/haiku construyen). PROHIBIDO local: docker, suites
  completas, E2E, Playwright, builds pesados, PHPStan completo. Solo el test PUNTUAL de la tarea, liviano, por
  carga-segura (vía pesado-8c.sh).
- La verificación pesada la hace el CI del PR. Evidencia final: push de la rama, PR a develop y
  `verificar.sh <slug> final 'gh pr checks <N> --watch --fail-fast -R <dueño>/<repo>'`; todo pass/skipping y
  headRefOid = HEAD. Sin `gh event listen` con la cuenta personal: consultar cada ≥5 min.
- `verificacion.txt` solo se anexa: un `inicio` sin `fin` se rehace con SLUG NUEVO.
- Prioridad seguridad-graneros. Sin pkill -f, sin subir CARGA_MAX_TRABAJOS, entidades separadas.
- Las reglas de abajo sobre pest.sh/PHPStan/[ARQUITECTO] locales quedan reemplazadas por el CI del PR.

- Roles (César 02:40 vía dev-1f): Opus 5.5 arquitecto, MiniMax construye, Codex revisa, Antigravity critica y Copilot
  hace review (Hefesto, cuenta personal). Codex y Copilot no se confirman entre sí. Máximos subagentes, acelerar.
- MiniMax: la sonda de 2-dic 02:45 dio ok, así que construye MiniMax por la cuenta principal. Los arranques se
  escalonan con `<scratchpad>/arranque-minimax.sh` (≥180 s entre uno y otro). Los constructores ya no van por
  pesado-8c.sh, porque solo corren tests puntuales por carga-segura.
- Anexo común del constructor: ~/Dev/reports/personal/dev-8c-anexo-constructor-20261202.md

## Carga
- Un solo trabajo pesado a la vez en toda dev-8c (constructor, tests, build, PHPStan, Playwright, composer install).
- Nada nuevo mientras la carga de 1 min supere 40.
- Envoltorio obligatorio: `/tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/pesado-8c.sh <comando>`.
- Prohibido usar nice o ionice y saltarse carga-segura.

## Constructor (César, 1-dic noche)
- MiniMax SÍ tiene saldo. El «sin_saldo» de la sonda suele ser un 429 de ritmo.
- Siempre la cuenta principal: `pesado-8c.sh ~/bin/carga-segura <nombre> -- env MINIMAX_CUENTAS_DIR=/var/empty bash $S/minimax-construye.sh <slug> > <log> 2>&1`, con arranques escalonados (un 429 enfría la cuenta 30 min para TODOS).
- Ante un 429 de ritmo: ESPERA al menos 30 min (el enfriamiento es para todos) y reintenta. NO caigas a Claude (sonnet/haiku). Si falla por otra causa, reporta el mensaje EXACTO al coordinador. Nunca fable.
- Si MiniMax responde el TOPE DEL PLAN («Token Plan usage limit reached», código 2056): MiniMax = NO DISPONIBLE. El constructor pasa a sonnet o haiku headless (`ARQUITECTO_ESTRICTO=0 claude -p --model sonnet`) por pesado-8c.sh y carga-segura, un trabajo a la vez, y NUNCA en zona sensible con datos de clientes. dev-8a sondea cada 30 min y avisa cuando vuelve el cupo: no sondees tú.
- Desde 1-dic ~21:10 el 2056 está CONFIRMADO (logs de u3 y cobro-flow). Mientras dev-8a no avise que volvió el cupo, el rc=6 «ninguna cuenta MiniMax con saldo» de minimax-construye.sh cuenta como 2056: pasa directo a sonnet, sin esperar el enfriamiento.
- El constructor NO corre pest.sh ni nada con docker: esos pasos son [ARQUITECTO] con verificar.sh. Dentro del candado, el constructor no vuelve a llamar a pesado-8c.sh (se bloquearía).
- Prohibido para el constructor: docker ajeno, leer el entorno o las credenciales de otros, editar verificacion.txt a mano y cambiar el motor de pruebas.

## Crítica de planes antes de sellar
- **Zona sensible** (auth, permisos, datos personales, pagos, infra, migraciones): critica **Copilot**.
  ```bash
  cd <worktree> && C=$(mktemp -d) && cp .superpowers/minimax/<slug>/plan.md <archivos que cita> "$C"/ && \
  COPILOT_CUENTA=buguenocesar92 COPILOT_CONTEXT_DIR="$C" copilot-worker "Eres el crítico del plan (plan.md). Contrástalo con los archivos adjuntos y busca rutas o APIs inexistentes, pasos ambiguos, tests que pasarían con código malo, criterios no verificables y riesgos de seguridad (inyección, IDOR, SSRF, secretos). Da una lista numerada con la corrección exacta. La última línea: CRITICA: SIN_OBJECIONES o CRITICA: OBJECIONES."
  ```
  - Lánzalo DESDE el worktree del repo (copilot-worker decide la entidad por el cwd; desde el scratchpad responde «negado»). El contexto va a un `mktemp -d` en /tmp, no escribe en el repo.
  - El prompt es visible en `ps`: nada de secretos en él.
  - Anota en el plan la crítica y su veredicto. Si hay OBJECIONES, se corrige y se vuelve a criticar.
  - Opus de solo lectura solo si Copilot falla, y nunca con datos de cliente.
- **Resto:** `ARQ_CRITICA_PLAN=0`, con el porqué escrito en el plan.

## Revisión
```
ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude \
GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high \
COPILOT_CUENTA=buguenocesar92 COPILOT_ARQUITECTO_MODEL=auto
```
- Antes de cada revisión, grep de `docker|inspect|_PASSWORD` sobre lo que hizo el constructor (diff, logs y sus entradas en verificacion.txt).

## Publicación
- Los PR a develop van de a uno; no se abre otro mientras el CI del anterior corre.
- Sin tags (son de César). Nunca `--delete-branch` ni `gh auth switch`.
- Las pantallas nuevas paran antes de main.
- Artifacts de Hefesto: viven en la cuenta ANTERIOR. Nada en la cuenta actual. Los diseños quedan en local y se publican el 3-dic.

## Evidencia remota: comando literal (dev-1f/dev-74, 2-dic). Reemplaza al del paso 4
Para el verde de cada tarea y para el `final` cuando hace falta Postgres, MariaDB, docker o una suite pesada:
```
bash $S/verificar.sh <slug> <N|final> 'gh pr checks P -R buguenocesar92/REPO --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/REPO --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/REPO --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
(el GH_TOKEN va en línea delante de `bash`).
- HEAD tiene que estar empujado.
- Justo después del push sale «no checks reported»: espera a que aparezcan los checks antes de correrlo.
- `--rojo` solo vale con checks ya registrados y terminados. Un pendiente o un «no checks» no es un rojo válido.
- Nunca uses `gh pr checks` a secas como verde: sale 0 con cancelados y con un sha viejo.
