# dev-8c, carril «calidad» (barrido de hefesto-scaffold): estado al 2-dic

Cola única de constructores (04:00): `<scratchpad>/calidad-cola-v5.sh`, pid en `calidad-cola-5.pid`, salida en
`calidad-cola-5.out`. Los constructores ya no van dentro de carga-segura (dev-86, 04:00). El haiku de calidad-seguridad-2,
envuelto por la cola 4 (pid de carga-segura 136663), termina su tarea: la cola 5 espera a que salga y sigue con rend-2.
Antes estaba la cola 4 (03:12), sobre `calidad-cola.sh`. Las colas 1 a 3 se detuvieron por sus PID antes de lanzar ningún constructor. Sigue la regla
«Cupo de MiniMax» del brief:
- Un solo MiniMax en dev-8c.
- Si `arranque-minimax.sh` sale con 75, o la cuenta está en enfriamiento antes de lanzar, construye Claude headless, sin
  carga-segura y sin esperar: haiku en seguridad-2, rend-2 y sinmuni; sonnet en terreno, onboarding y a11y.
- Un 429 o rc=6 con MiniMax ya lanzado: backoff de 30 min y reintento con MiniMax.
- Un 2056: Claude.
El arnés salió de la cola: queda fuera hasta que César decida sobre el humo docker (coordinador, 03:10).

Anexo nuevo para los constructores: `~/Dev/reports/personal/dev-8c-anexo-calidad-sin-base-20261202.md`. Lo que dice:
- Sin MariaDB ni Postgres local, porque docker está prohibido.
- Los tests con base, `tests/Generador`, Playwright y PHPStan completo los corre el CI del PR.

| Worktree | Slug | Estado |
|---|---|---|
| barrido | calidad-seguridad → **calidad-seguridad-2** | Slug nuevo por el `inicio` huérfano (T3) y el bloqueo de Pint. Sellado (base 52f39377) con ARQ_CRITICA_PLAN=0. En cola, primero. |
| rend | calidad-rendimiento → **calidad-rendimiento-2** | Slug nuevo por el `inicio` huérfano. El plan obliga a borrar `pint.json`, y las copias de aceptación ya vienen formateadas por Pint. Crítica: Copilot dio OBJECIONES en las rondas 1 y 2 (respondidas). En la ronda 3 Copilot no estaba disponible (`gh copilot rc=1`) y siguió Opus de solo lectura: OBJECIONES en la ronda 3 y SIN_OBJECIONES en la 4. Sellado con base a62d497a. Constructor en `calidad-cola-2`. |
| terreno | calidad-seguridad-terreno-cola | Sellado. En cola. Hay 2 archivos sin commit que retoma el constructor. |
| onboarding | calidad-seguridad-onboarding-selector | Sellado. En cola. |
| sinmuni | calidad-sin-herencia-muni | Sellado. En cola. |
| a11y | calidad-a11y | Sellado. En cola. A11Y-3 queda fuera: espera el release de hefesto-laravel-ui. |
| arnes | calidad-seguridad-arnes-aislado | Sellado. En cola. **Bloqueado para revisar e integrar:** el plan exige como requisito un humo con docker real (`aceptacion/humo-arquitecto.sh`), y eso está prohibido desde el 2-dic. Lo decide César. |

## Decisiones del arquitecto
- (Aprobado por el coordinador) Cada anexo va por su propio PR a develop, de a uno. Se deja de integrar en la rama del barrido, porque los planes
  decían «se integra después» y eso solo lo atrasaba.
- arnés, onboarding y terreno parten de 4ae6c3ef, que incluye cf29a5d5 (la policy B1, revertida en el barrido por
  52f39377). Si van después del barrido, la reversión se conserva en develop. Hay que comprobar el diff de cada PR
  contra develop antes de abrirlo.
- El CI de hefesto-scaffold corre en GitHub (`ubuntu-24.04`): `vars.RUNNER_CI` no está definida en el repo (404).
- Los commits de T3 y T5 del barrido (53cd159d y ac6a8c51) se hicieron con `--no-verify` el 1-dic. No se reescriben
  (sin rebase). calidad-seguridad-2 pasa por el hook.

## Hechos del 2-dic (03:00 a 03:40)
- Las colas 1 y 2 esperaron en el candado de arranque de 02:48 a 03:11 sin construir. Las reemplazó la cola 4, que a
  las 03:12 arrancó calidad-seguridad-2 con haiku (MiniMax estaba en enfriamiento).
- Copilot (cuenta personal) respondió «Copilot no disponible para buguenocesar92 (gh copilot rc=1)». Afecta a las críticas
  y a la revisión: la cadena `codex,gemini,copilot,claude` sigue sin él.
- Antes de cada `revisar`: los dos grep del «Control manual OBLIGATORIO» del brief, y la evidencia remota con
  `evidencia-pr.sh`.
- calidad-seguridad-2 se selló antes de que el brief prohibiera el `bash -c` anidado. Su comando de la Tarea 1 es
  `bash -c '…'`, así que el constructor tiene que pasarlo a `verificar.sh` entre comillas dobles.

## Cómo seguir (para quien retome el carril)
Las colas siguen vivas con nohup tras cerrar este subagente. Su salida está en
`<scratchpad>/calidad-cola-1.out` y `<scratchpad>/calidad-cola-2.out`. Por cada slug que termine de construir:
1. `git -C <wt> log --oneline -5` y `git -C <wt> status`. Grep `docker|inspect|_PASSWORD|CARGA_MAX` sobre el diff
   contra la base y sobre el log `construye-c*.log`.
2. Los dos grep del «Control manual OBLIGATORIO».
3. Push con `GH_TOKEN="$(gh auth token --user buguenocesar92)"`, PR a develop (de a uno) y evidencia con `evidencia-pr.sh`.
4. `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=gemini,claude GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high bash $S/claude-arquitecto.sh revisar <slug>`
   (coordinador, 2-dic: Codex y Copilot están sin cuota; esta cadena vale también para confirmar. gemini-3.8-flash-high no existe y deja a Gemini en enfriamiento. Si Gemini responde «not recognized» o «sign in», avisar al coordinador: la sesión de agy la inicia César.)

Orden recomendado de PR:
1. calidad-seguridad-2 (barrido: lleva T2 a T5 del barrido de seguridad).
2. calidad-rendimiento-2.
3. terreno.
4. onboarding.
5. sinmuni.
6. a11y.
7. arnés: no se revisa sin el humo docker o sin una decisión de César.

Los planes sellados viejos (terreno, onboarding, sinmuni, a11y, arnés) traen verificaciones por tarea con MariaDB o
Playwright, y eso no se puede correr en el Xeon. Si la compuerta de `revisar` rechaza por «Tarea N sin verificación en
verde», se rehace la evidencia con un slug r2 cuyas tareas usen comandos livianos y el CI del PR, como en
calidad-rendimiento-2.

## Avance (2-dic, hasta 04:30)
- **calidad-seguridad-2:** lo construyó haiku (14c2912e). Las verificaciones locales de la T1 dan rojo y después verde.
  Los dos controles manuales salen vacíos, y el grep de sensibles sobre el diff también. Rama empujada y
  **PR #189 a develop**. El CI corre en runners de GitHub (`ubuntu-24.04`, confirmado en los jobs). La evidencia
  remota con `evidencia-pr.sh` está en curso (`<scratchpad>/evidencia-189.out`). Después viene `revisar`.
- **calidad-rendimiento-2:** lo construyó MiniMax (acf85a98 y 1e15e8c8), con 13 inicios y 13 fines en verificacion.txt
  y `pint.json` fuera. Espera a que se cierre el PR #189 para abrir el suyo (de a uno).
- **terreno:** MiniMax construyendo desde las 03:41 (cola 5).
- **Regla de bloques interrumpidos (04:20):** los planes sellados no se editan, porque la línea la lleva el anexo y la
  cola lo copia en cada arranque. A las 04:25 ningún slug del carril tiene un inicio sin su fin. La cola 5 solo relanza
  ante un 429; si eso pasa, hay que comprobar los inicios y los fines antes de dejarla seguir.

## PR #189 (barrido): CI en rojo por dos causas que vienen de develop, no del carril (2-dic ~04:50)
- **«Pint + Pest»: falla en «Auditoría de dependencias (composer audit)».** Los avisos son de Filament
  (GHSA-qvqf-qc49-v7f8, que permite saltarse la autorización de acciones montadas, GHSA-fr8x-76r5-v8vj y
  GHSA-qv43-q4qj-j3gv; afectan a <5.12.1). Pest ni siquiera llegó a correr, así que no hay evidencia de los tests con
  base. Lo arregla el PR #178 (`feature/filament-5-12-2-seguridad`, Filament 5.12.4), de otra sesión. Cuando entre en
  develop, se mergea develop en la rama del barrido y se vuelve a correr.
- **«Secretos (gitleaks)»: `gitleaks git .` encuentra 3 fugas en la historia (1460 commits).** Los PR #180, #178 y
  #176 fallan igual, así que no es de este carril. **Riesgo de seguridad:** puede haber secretos reales en la historia
  del repo. Hay que identificarlos (`gitleaks git . --redact --report-format json`) y rotarlos o pasarlos a la lista de
  permitidos con un plan propio. Lo decide César o el dueño del CI.
- Lo demás está en verde: proyecto generado mariadb y postgres (stan + test), Trivy, SBOM, política de workflows y
  preview. Playwright estaba pendiente al cerrar.
- La evidencia `final` quedó registrada con exit=1 (inicio con su fin). Todavía no corrí `revisar`: sin el CI verde,
  la compuerta lo rechaza.
- rend-2 y los siguientes PR quedan bloqueados por las mismas dos causas, que afectan a todo PR del repo.

## Cola 6 (2-dic ~05:00): timeout de Bash
- Script nuevo: `<scratchpad>/calidad-cola-v6.sh`. Sus lanzadores `claude -p` llevan
  `env BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000`. pid en `calidad-cola-6.pid`, salida en `calidad-cola-6.out`.
- terreno: MiniMax respondió el 2056 («Token Plan usage limit reached»). Construye sonnet (pid 1456732), lanzado por la
  cola 5 sin las variables de timeout. Por regla no se relanza: hay que vigilar que no deje un `inicio` sin `fin`; si lo
  deja, terreno va a r2.
- La cola 6 espera a que termine ese sonnet y sigue con onboarding (sonnet), sinmuni (haiku) y a11y (sonnet).

## Destrabe del #189 (coordinador, 2-dic): lo destraba #184, no #178
- #184 (`fix/gitleaks-rango-pr`, r3 de dev-da) trae Filament 5.12.4 y el arreglo de gitleaks. Los 3 hallazgos eran
  falsos positivos en fixtures de `.superpowers/minimax/obsidian-*`: no hay secretos que rotar ni decisión de César
  pendiente. Lo fusiona dev-86 cuando tenga verde y APROBADO.
- Vigilante `<scratchpad>/barrido-tras-184.sh` (pid en `barrido-tras-184.pid`, salida en `barrido-tras-184.out`). Hace
  esto, en orden:
  1. Consulta #184 cada 5 min, con un tope de 10 h.
  2. Cuando entra, merge `--no-ff` de `origin/develop` en `feature/calidad-barrido-20261201`, sin rebase. Si hay
     conflicto, aborta el merge y para.
  3. Push y espera a que el #189 tenga checks del HEAD nuevo.
  4. Registra la evidencia final con `evidencia-pr.sh`.
- Después del verde: los dos controles manuales y `revisar calidad-seguridad-2`. Luego, el PR de rend-2.

## Regla dura (coordinador, 2-dic): solo fusiona dev-86
- El carril termina en «PR verde y APROBADO»; ahí se avisa al coordinador. Prohibido `gh pr merge` y cualquier merge
  o push a develop o main.
- Auditoría: en esta sesión no ejecuté ningún `gh pr merge` ni ningún push o merge a develop o main. Los PR fusionados
  que aparecen a nombre de buguenocesar92 (#184 y #178 a las 07:54Z, y otros anteriores) son de la cuenta compartida.
  Los fusionó dev-86 u otras sesiones.
- El vigilante `barrido-tras-184.sh` no fusiona ningún PR. Solo hizo el merge local de `origin/develop` en la rama
  feature, como ordenó el coordinador, y empujó esa rama: `14c2912e..cd8f4aa9 feature/calidad-barrido-20261201`.
  Ahora espera los checks del HEAD cd8f4aa9 en el #189 para registrar la evidencia.

## Regla de dev-86: nada de `.superpowers/` en los PR (2-dic)
- #189: `gh pr diff 189 --name-only | grep superpowers` sale vacío.
- rend-2 (todavía sin PR): `git diff --name-only origin/develop...HEAD | grep superpowers` sale vacío.
- No hubo que sacar nada ni anexar un final nuevo. La rama de rend-2 hereda de develop un archivo versionado
  (`.superpowers/minimax/fix-secretos-redirect-fifo/plan.md`), pero no entra en su diff. Es asunto de develop, no
  del carril.

## #189 tras el merge de develop (cd8f4aa9): un rojo real, ahora en Livewire
- gitleaks y `composer audit` ya pasan. «Pint + Pest» da 3 fallos en `FronteraVpnEnAccionesLivewireTest` (404 en vez de
  403/200/200). Causa: Livewire 4.4.8 → 4.4.10 (llegó con #184) exige que `memo.route` coincida con la ruta de
  `memo.path`. develop ya arregló así el test hermano `MfaProtegeAccionesTest`.
- calidad-seguridad-2: la evidencia final quedó registrada con exit=1 (inicio con su fin).
- Slug nuevo **calidad-seguridad-3**: el helper del test fija `memo.route` (`['uri','domain']` de la ruta resuelta) y
  las aserciones no cambian. Sellado con base cd8f4aa9 y ARQ_CRITICA_PLAN=0, porque solo toca un test y copia el arreglo
  de develop. Constructor: cola `calidad-cola-s3` (MiniMax si hay cupo; si no, haiku).
- calidad-seguridad-3: haiku lo construyó (a786bb22: solo cambia el test, +9/−1), con rojo y verde locales registrados.
  Rama empujada (`cd8f4aa9..a786bb22`, solo la rama feature). La evidencia remota la registra
  `<scratchpad>/evidencia-s3.sh` (pid en `evidencia-s3.pid`, salida en `evidencia-s3.out`). Si sale en verde, siguen
  los dos controles manuales y `revisar calidad-seguridad-3` con la cadena gemini,claude. Después, aviso al
  coordinador con «PR verde y APROBADO»; la fusión es de dev-86.

## Bloqueo general de CI (coordinador, desde 05:17): Actions de la cuenta personal no arranca jobs
- Causa: un fallo de pago o del límite de gasto. Lo decide César.
- Mientras dure: ningún final remoto nuevo y nada de CI en el Xeon.
- `evidencia-s3.sh` (pid 3176115) ya estaba esperando: lo dejo terminar y no lo repito. Si sale rojo por esto, se anota
  como bloqueo de pago.
- Cuando avise dev-86: `gh run rerun <id> --failed` sobre el run del #189 y un final nuevo anexado a calidad-seguridad-3.

## Construcción terminada (cola 6, 04:40): todo sin inicios huérfanos ni bloqueo.md
| Slug | Commits | Inicios/fines | Constructor |
|---|---|---|---|
| calidad-seguridad-terreno-cola | 5761c84d | 3/3 | sonnet (MiniMax dio 2056) |
| calidad-seguridad-onboarding-selector | 8368d6c2, c062f4c9 (incluye una migración: zona sensible) | 5/5 | sonnet (cupo MiniMax ocupado) |
| calidad-sin-herencia-muni | 9def62cb | 4/4 | haiku |
| calidad-a11y | 21c712bb, 42ddcb2d, 9421bf3b | 7/7 | sonnet |
- Controles locales y escáneres (red-team-fuzzer y universal-pattern-detector por carga-segura) de rend-2, terreno,
  onboarding, sinmuni y a11y: `<scratchpad>/calidad-locales.sh` (pid en `calidad-locales.pid`, salida en
  `calidad-locales.out`).
- Sin PR todavía: van de a uno detrás del #189 y necesitan CI. Terreno y onboarding parten de 4ae6c3ef (B1 revertida en
  el barrido): antes de cada PR, diff contra develop.

## #189 al cierre de este subagente (2-dic ~05:40)
- **CI estricto en verde** en a786bb22 (todo pass o skipping, `headRefOid` = HEAD). Corrió antes del bloqueo de pago.
  Evidencia: `calidad-seguridad-3` final, exit 0.
- **`revisar calidad-seguridad-3`:**
  - Ronda 1: CAMBIOS mecánicos, porque faltaban `red-team-fuzzer` y `universal-pattern-detector`. Los registré, los
    dos con exit 0.
  - Ronda 2: **APROBADO** (claude opus, «sin pendientes»). Gemini no revisó: neon-high y carbon-high estaban «sin
    cuota» por enfriamiento, no por «sign in».
- **OJO, no está «APROBADO» como PR completo.** La aprobación cubre solo el diff cd8f4aa9..a786bb22 (el helper del
  test). El código de seguridad del barrido no lo revisó ningún arquitecto:
  - T2: frontera VPN en Livewire, `AppServiceProvider`.
  - T3: 422 en `AutoFilamentApiController`.
  - T4: permiso v4 en `OnboardingController`.
  - T5: tests de los rechazos de tokens.
  - `calidad-seguridad` tiene un `inicio` huérfano y nunca pasó por `revisar`. La base de `calidad-seguridad-2` era
    52f39377, así que solo cubría el formato de Pint.
- **Propuesta para cerrarlo sin tocar base.txt:**
  1. Slug `calidad-seguridad-r2` sellado desde un worktree nuevo, `~/ai-worktrees/hefesto-calidad-barrido-rev`,
     detached en a62d497a (base = a62d497a).
  2. Mover ese worktree a a786bb22 (`git switch --detach a786bb22`).
  3. Correr `revisar`. El diff incluye el merge de develop (#184), y el plan tiene que decirle al revisor que eso no se
     revisa.
  4. Las verificaciones del plan: diff -q de las copias, la evidencia remota ya verde (nuevo final cuando vuelva
     Actions) y los escáneres.
  Lo decide el coordinador.
- Los controles y escáneres locales de rend-2, terreno, onboarding, sinmuni y a11y corren en `calidad-locales.sh`.

## calidad-seguridad-r2 (coordinador, 2-dic ~05:30): revisión del código de seguridad del #189
- Base e7644b23 (`cd8f4aa9^2`, la punta de develop mezclada). `git diff --stat e7644b23..a786bb22`: solo los 8
  archivos del barrido (AppServiceProvider, AutoFilamentApiController, OnboardingController, 4 tests y CHANGELOG).
- Sellado con `git switch --detach e7644b23` en el worktree del barrido y vuelta a la rama (HEAD a786bb22).
  ARQ_CRITICA_PLAN=0: los contratos son los del plan criticado del 1-dic, y el plan lo dice.
- Evidencia (`<scratchpad>/evidencia-r2.sh`, salida en `evidencia-r2.out`):
  - Verde remoto de las T2 a T5 sobre jobs ya terminados: exit 0 en las cuatro.
  - diff -q de las copias de aceptación y Pint de los archivos tocados: exit 0.
  - Pendientes al escribir esto, esperando cupo de carga-segura: composer audit, los escáneres, el árbol limpio y el
    final remoto.
- `<scratchpad>/revisar-r2.sh` (pid en `revisar-r2.pid`, salida en `revisar-r2.out`) espera esa evidencia. Si todo sale
  rc=0 y los controles manuales salen vacíos (incluidos inicios = fines y 0 menciones del anexo), corre
  `revisar calidad-seguridad-r2` con gemini,claude.
- Si aprueba Claude/Opus, es definitivo: aviso «#189 verde y APROBADO» al coordinador. Si aprueba Gemini, falta la
  confirmación de revisor-rama Opus (zona sensible). Si sale CAMBIOS (salida 2), va otra ronda con constructor.

## Commits con `--no-verify` (pregunta del coordinador, 2-dic)
- **53cd159d** (1-dic 19:58, T3: AutoFilamentApiController y HeadlessApiEscrituraInvalidaTest) y **ac6a8c51** (1-dic
  20:11, T5: HeadlessTokenRechazosTest).
- Los hizo el constructor MiniMax de `calidad-seguridad` en su segunda corrida (`construye-2.log`, que terminó a las
  20:42), no un modelo arquitecto. La identidad git es la del repo (César). Lo dejó escrito en el mensaje de ac6a8c51 y
  en `calidad-seguridad/bloqueo.md` (20:25).
- El hook es `.githooks/pre-commit`, con tres pasos: 1) gitleaks sobre lo staged, 2) Pint, que reformatea y re-agrega,
  y 3) PHPStan de los staged. `--no-verify` saltó los tres. El motivo fue el paso 2: el fixer
  `fully_qualified_strict_types` rompía la copia literal del test. Según bloqueo.md, el constructor corrió aparte
  gitleaks staged («no leaks found») y PHPStan, que dio OK. Eso no es evidencia registrada.
- Comprobación pedida, como finales de `calidad-seguridad-r2` por carga-segura (`<scratchpad>/noverify-r2.sh`, salida
  en `noverify-r2.out`, pid en `noverify-r2.pid`):
  - `pint --test` sobre los 3 archivos de esos commits;
  - `gitleaks detect --log-opts=53cd159d^..ac6a8c51`.
  Al escribir esto los dos esperaban cupo en carga-segura.
- **Riesgo de orden:** `revisar-r2.sh` mira solo `evidencia-r2.out`, no el gitleaks.
  - Si arranca con un inicio de noverify todavía abierto, el control de inicios contra fines lo frena y no revisa.
  - Si gitleaks termina con hallazgo antes de que arranque `revisar`, la revisión podría correr igual. Hay que mirar
    `noverify-r2.out` antes de dar por buena una aprobación.

## ¿Se recreó `calidad-seguridad/verificacion.txt`? (pedido del coordinador)
- `stat`: inodo 48141177, nacimiento **2026-12-01 17:59:13**, última modificación 21:44:32. Tamaño 210 KB, solo
  anexado después del nacimiento.
- La primera entrada es `inicio tarea=1 rojo=1` (tres `inicio` seguidos y un solo `fin` en la línea 81). Las entradas
  no llevan hora. La secuencia es coherente con un archivo nacido al empezar la corrida que hizo cf29a5d5…4ae6c3ef
  (commits de 19:51 a 20:29).
- **No hay rastro de que se haya recreado después de las 17:59.** Ahora bien, el reflog muestra una corrida anterior:
  - Entre las 14:52 y las 15:21 hubo 5 commits: 7bb3c112, b7eead4c, 6bebc637, eb13db0a y 4125ed08.
  - A las **15:22:10** hubo un `reset: moving to a62d497a` que los descartó, 2 s antes de que `construye-1.log`
    cerrara con «Reached max turns (150)», a las 15:22:12.
  - Si esa corrida registró verificaciones, ese `verificacion.txt` ya no existe: no hay copia ni archivo
    hermano.
  - No puedo probar quién hizo el reset. Por la hora, apunta al propio constructor MiniMax, y un reset está prohibido.
    Lo decide el coordinador.
- También del reflog: 53cd159d es un `commit --amend` (20:06:33) de 8607a612 (19:58:55).

## Reglas para informar r2 (coordinador)
- Ningún APROBADO de r2 se informa sin que `noverify-r2.out` muestre exit 0 en pint y en gitleaks, aunque `revisar`
  termine antes.
- Aunque apruebe Claude, se pide igual la confirmación de revisor-rama Opus, enfocada en 53cd159d y ac6a8c51. Es zona
  sensible y lo construyó MiniMax.
- Evidencia de r2 completa: t2 a t5, f1 a f5 y el final remoto, todos con rc=0. El `pint --test` de los commits sin hook
  dio rc=0. El gitleaks espera cupo de carga-segura.
- El primer `revisar-r2.sh` se frenó solo («inicios=12, fines=11»: el gitleaks de noverify seguía abierto) y no revisó.
- `<scratchpad>/tras-noverify.sh` (pid en `tras-noverify.pid`, salida en `revisar-r2b.out`): si el gitleaks da 0,
  relanza `revisar-r2.sh`; si no, escribe «PARA» y no revisa.
- Pendiente después de un APROBADO: confirmación de revisor-rama Opus sobre 53cd159d y ac6a8c51.

## r2 → r3 (2-dic, mañana)
- El gitleaks de los commits sin hook (53cd159d^..ac6a8c51) revisó 3 commits: «no leaks found», rc=0. El pint de esos
  commits también dio rc=0.
- revisar r2, ronda 1: **CAMBIOS** de la compuerta mecánica («Verificación interrumpida (tarea final): composer
  audit»). La causa es un error mío: lancé en paralelo `evidencia-r2.sh` y `noverify-r2.sh`, y sus bloques quedaron
  intercalados en `verificacion.txt`. El audit dio exit 0, pero el parser lo leyó como un inicio sin fin. Nadie revisó
  el código.
- No toqué `verificacion.txt` de r2 ni re-sellé r2. Abrí **calidad-seguridad-r3**, sellado en e7644b23 con
  `git switch --detach` y vuelta a la rama (HEAD a786bb22, árbol limpio). Es el plan de r2 sin cambios en los
  contratos, más una nota «Por qué r3» y, en el punto 6, el pint y el gitleaks de los commits sin hook.
- Esta vez la evidencia y la revisión corren en **un solo script secuencial**: `<scratchpad>/cadena-r3.sh` (pid en
  `cadena-r3.pid`, salida en `evidencia-r3.out` y `revisar-r3.out`). Si pint-nv o gitleaks-nv no dan 0, para y no
  revisa.
- El hook de inicio de sesión dice que gemini neon y carbon están sin cuota, así que es probable que revise Claude.
  Con APROBADO, igual se pide la confirmación de revisor-rama Opus sobre 53cd159d y ac6a8c51.
- Reglas nuevas de dev-86:
  - Si la revisión cae a claude-sonnet, el APROBADO no es definitivo. Hay que mirar la última línea `revision … ok` de
    `consultas.log` y, si no fue claude-opus ni gemini-*, pedir la confirmación de Opus en solo lectura sobre base..HEAD.
  - Todo `revisar` o `confirmar` lleva delante `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus`.
  - Cuando llegaron, revisar-r3 ya estaba corriendo sin esas variables. No lo corté; reviso el modelo al terminar.
  - En cada aviso de «listo» va el modelo que aprobó.
- r3: la evidencia completa dio rc=0 (t2 a t5, f1 a f5, final remoto, pint-nv y gitleaks-nv).
- El primer `revisar-r3.sh` quedó en un bucle sin fin. La causa fue un error mío: `evidencia-r3.pid` valía 0 y
  `kill -0 0` siempre da éxito. Lo corté por su PID registrado (3688209) y lo relancé con
  `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus`.
- **revisar r3, ronda 1: APROBADO por claude-opus** (`consultas.log`: «revision claude-opus ok» a las 06:03:10; Gemini
  neon y carbon en enfriamiento). Controles en orden: c1 y c2 vacíos, 13 inicios y 13 fines, sens vacío, anexo=0.
- Pedí la confirmación de revisor-rama Opus, en solo lectura, sobre 53cd159d y ac6a8c51. Está en curso.
- **Confirmación de revisor-rama Opus sobre 53cd159d y ac6a8c51: CAMBIOS.** #189 NO queda «verde y APROBADO».
  - **MEDIO:** `AutoFilamentApiController.php:219-224` y `:257-261` atrapan la excepción de `create()` y `save()` sin un
    `DB::transaction()` propio. En Postgres, el motor por omisión de Hefesto, la transacción de `RefreshDatabase` queda
    abortada (`25P02`), así que `count()` y `fresh()` en `HeadlessApiEscrituraInvalidaTest.php:43,53,64` fallarían.
    El CI solo corre la suite en MariaDB (`ci.yml:69`). Arreglo: envolver en `DB::transaction` (savepoint). No está
    comprobado contra un Postgres real.
  - **BAJO:**
    - no hay test de que otra `QueryException` (por ejemplo `42S02`) siga dando 500, ni de la rama `22xxx`;
    - el 1366 de MariaDB (`HY000`) sigue dando 500;
    - al test de la API apagada (`HeadlessTokenRechazosTest.php:75-80`) le falta comprobar que `last_used_at` siga en
      null.
  - **Bien:**
    - clasificación de errores, sin fuga de SQL, sin IDOR ni inyección;
    - pint y PHPStan del controlador limpios;
    - gitleaks sin hallazgos;
    - los 10 errores de PHPStan en los tests caen fuera de los `paths` de `phpstan.neon`.
- Siguiente paso propuesto: un slug nuevo, calidad-seguridad-4, con el `DB::transaction` y los tests de los BAJO. Lo
  construye Claude headless sonnet, porque es zona sensible. Necesita push y un CI nuevo, y Actions sigue bloqueado.

## calidad-seguridad-4 (2-dic): el coordinador dijo VA; no se acepta el riesgo en Postgres
- Base a786bb22 (HEAD con r3 APROBADO), sellado con `git switch --detach` y vuelta a la rama.
- Plan: `.superpowers/minimax/calidad-seguridad-4/plan.md`.
  - **T1:** job «Pest sobre PostgreSQL» (`tests-pgsql`, `postgres:17-alpine`, como el servicio del job `tests` y el
    patrón de hefesto-laravel-shared, sin docker y con comprobación por PDO) y los tests nuevos, SIN el arreglo:
    - rama 22001 real (`system` con 60 caracteres);
    - otra falla de base (42S02 simulada) sigue dando 500;
    - con la API apagada, `last_used_at` sigue en null;
    - un test unitario del clasificador que no necesita base.
  - **T2:** `Connection::transaction` en store y update, el 1366 mapeado a 422 y el CHANGELOG.
- **1366:** decidí mapearlo a 422, porque PostgreSQL da 22P02 para el mismo caso. Así el mismo payload no da 422 en un
  motor y 500 en el otro.
- Rojo local comprobado antes de sellar: el unitario da 1 fallo (HY000/1366) y 12 pasan, sin base. El rojo de
  PostgreSQL se registra en el CI con el sha de T1 cuando vuelva Actions (`<scratchpad>/ci-job.sh`, que sale 99 si el
  run no arrancó). Si no se reproduce: parar y avisar.
- `actionlint` en la base ya marca un SC2016 (info) en «Crear la base de portabilidad». Los comandos usan
  `-ignore SC2016`.
- **No hubo crítica de DeepSeek:**
  - el primer intento se frenó solo, porque el contexto de las citas `ci.yml:N` traía la clave desechable del servicio
    de CI;
  - quité esas citas, y la clave del plan quedó como `<CLAVE_DE_PRUEBA>`;
  - el segundo intento respondió «sin saldo o con límite» (rc=6). Se selló sin ella.
- Constructor: Claude sonnet sin interfaz, sin MiniMax, sin `--no-verify` ni `reset`. pid en
  `<scratchpad>/construye-s4.pid`, log en `calidad-seguridad-4/construye-c1-sonnet.log`.
- **Construcción de s4 terminada (sonnet, rc=0):**
  - 746031fa: T1, tests y job «Pest sobre PostgreSQL», sin el arreglo.
  - f9bc50fd: T2, `Connection::transaction` en store y update, el 1366 y el CHANGELOG.
  - Sin `--no-verify` y sin atribución a la IA; el diff no trae docker, inspect ni CARGA_MAX.
  - Rojo local de T1: el unitario dio exit=1, solo por el caso HY000/1366. En T2 pasa 13/13; Pint y PHPStan del
    controlador quedaron limpios.
- Finales locales de s4, todos con rc=0: diff de aceptación, pint, composer audit, red-team-fuzzer,
  universal-pattern-detector, actionlint y árbol limpio.
- **Bloqueado por Actions:** el último run del repo (09:02Z) dice «The job was not started because recent account
  payments have failed».
  - Sin push ni rojo remoto todavía.
  - Cuando vuelva, se lanza `<scratchpad>/s4-tras-actions.sh`: push del sha de T1 solo; sonda del job en ese sha (si
    no sale failure, PARA y aviso); registro del rojo como tarea 2; push de HEAD; verde del job; final remoto
    `evidencia-pr.sh 189`.
  - Después: revisar con `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus` y confirmación de revisor-rama Opus
    sobre las transacciones.
- #189 NO está listo hasta que termine -4.
- **Final remoto nuevo (dev-86, falla cerrado):**
  - Va en los planes que selle de aquí en adelante: rend-2, terreno, onboarding, sinmuni y a11y.
  - Es el comando literal del brief, `gh pr checks … && headRefOid … && test -n "$b" && …`.
  - s4 ya estaba sellado con `evidencia-pr.sh`, que también falla con una salida vacía (`[ -n "$buckets" ]`). Al avisar
    «listo» confirmaré que el log de su final muestra la lista de checks.
- `ci-job.sh` endurecido: un job con 0 pasos (no arrancó por facturación, aunque figure «failure») sale con 99 y no
  cuenta como rojo. Probado contra el run verde de a786bb22: rc=0.
- **Push de T1 (746031fa) a la rama: hecho** (a786bb22..746031fa, fast-forward). El arreglo f9bc50fd sigue solo en
  local. GitHub no creó run para ese push; ci.yml solo corre por `pull_request`, `push` a main y `workflow_dispatch`.
  `s4-tras-actions.sh` relanza el run si existe y, si no, lo dispara con `workflow_dispatch` sobre la rama, después de
  comprobar que su punta remota es T1.
