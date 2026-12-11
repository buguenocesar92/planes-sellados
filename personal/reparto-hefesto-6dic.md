# Reparto Hefesto 6-dic (dev-8e)
Común: leer ~/Dev/reports/contexto-ola-6dic.md. Construye sonnet (haiku lo mecánico); revisa Codex; si construyó Codex, revisa Opus. MiniMax sin cuota. Fusiono yo: hito = PR, cabeza, ci-github.sh rc=0, constructor y revisor. Sin cd X && (git -C). Bloqueo > 1 h → a mí.
- dev-da: scaffold — Controller base con AuthorizesRequests (PRIORIDAD 1), caja-anular-misma-caja, #203 #202 #183 #166 #159 #160.
- dev-5e: scaffold — release #247, dependabot #235, #141, verificar comoSeBusca(), borradores ola-2 del scaffold (terminar o cerrar).
- dev-c9: hefesto-app-parqueadero (cobro de salida), hefesto-app-ferreteria (venta de mostrador), hefesto-app-panaderia (doble suma de lote); propagar AuthorizesRequests a las apps generadas cuando dev-da lo tenga en develop.
- dev-dd: paquetes laravel-shared (#15), laravel-ui (#25), laravel-mfa, laravel-candados (#18), laravel-arcop-panel, laravel-acceso; releases.
- dev-71: infra-contabo — islas del cotizador y de recordatorios, despliegue de Calify (con confirmación directa de César), #87 Hermes lo cierro yo.
- dev-00: hefesto-registro (desplegar YA y verificar /up), cotizador (#…), recordatorios, bundle.
- dev-2b: calify-fit y calify-fit-api (cobros r2, legal, #63, release develop→main).
- dev-3a: portafolio-backend (#23 #9 #5 en rojo Pint+Pest), DTE.
- dev-2c [cf4f16]: hefesto-portal (#59 integración, #61 release, #47, registro cerrado por configuración).
- dev-2c [8a09b7] (traductor): kits odoo (cotizaciones-odoo #1, arriendos-odoo #1 en rojo «Estructura del kit y secretos») y kits n8n (~54 faltantes).
- dev-b6: CI fuera del Xeon (GitHub-hosted), «CI listo», patron-oportuno, hefesto-arcop-open-gen-auditor (#6 y los 2 borradores).
- dev-9f: traspaso de MVP, los 58 de integración (plan ~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md).
- dev-a2: traspaso de MVP, los 25 de transformación (mismo plan).
- dev-24 [5b7a5b] (calidad-mundial): deuda de tests de las 3 apps (con dev-c9) y borradores ola-2 fuera del scaffold (terminar o cerrar).

## AJUSTE 6-dic (César, gasto mínimo de Claude): reemplaza la línea «Común» de arriba
- No sensible: construye MiniMax (minimax-construye.sh) y revisa «MiniMax meticuloso» (su eslabón de la cadena). Opus no revisa.
- Sensible (auth, pagos, cifrado, privacidad, datos personales): ESPERA a Codex (10-dic 09:37). Solo si bloquea producción: construye sonnet, revisa Opus, y se avisa a dev-8e antes de lanzar.
- claude-api solo como último recurso (tope 50 USD).
- Opus no lee PR: usa scripts o haiku.
- Mensajes al coordinador: solo hitos y bloqueos.
- Prioridad: lo que lleva apps a producción.
- PARALELISMO (César: «máximo de subagentes, toda la potencia»): varios constructores MiniMax por sesión, un worktree por carril (~/ai-worktrees). Límites: ci-github.sh con --intervalo 120 y un solo vigilante por PR (5.000 req/h compartidas); carga-segura de a uno para lo pesado local (las suites van en GitHub); si el slice del Xeon pasa del 80% de RAM, no lanzar más.

## PAUSA hasta el 10-dic (César, 6-dic tarde): MiniMax sin saldo, Codex sin cuota, Copilot 402, agy roto
SIGUEN (con Claude, mínimo): dev-71 (islas cotizador/recordatorios, gateway hefesto-spa, despliegue Calify), dev-00 (registro: espera deploy keys de la enterprise; islas cotizador/recordatorios con roles PG), dev-2b (calify-legal, bloquea abrir Calify).
PAUSAN: todo lo demás (traspaso MVP, kits/n8n, Bolsillo, sala limpia mfa, oleada 2 Drive, borradores ola-2, portal, scaffold no bloqueante, paquetes, CI/Xeon, DTE). Dejar estado en disco (~/Dev/reports/personal/estado-<sesion>-6dic.md: qué quedó, worktrees, slugs, siguiente paso) y parar sus agentes por PID propio. Lo que ya esté en revisión o CI puede terminar esa corrida y mandar el hito; no se lanza nada nuevo.
El 10-dic se retoma todo con Codex y MiniMax.

## SE LEVANTA LA PAUSA (César, 6-dic noche): «todo a máxima potencia con Claude y MiniMax». Reemplaza la sección PAUSA.
- Se reactivan TODOS los carriles del reparto, con su estado en ~/Dev/reports/personal/estado-<sesion>-6dic.md.
- Constructores: MiniMax si tiene saldo; si no, sonnet (lo normal) o haiku (lo mecánico) con la cuenta NUEVA de Claude. claude-api solo de respaldo (tope 50 USD).
- Revisores: Copilot cuenta 2 (exportar GH_CONFIG_DIR=~/.config/gh-student2 antes de revisar), Opus, y agy cuenta 1 solo invocado DIRECTO (nunca la copia del arnés: rota la sesión de César hasta agy-token-vuelta). Regla de casas: quien construye no revisa (Claude ≠ Claude; Copilot es GPT).
- Sellar: ARQ_CRITICOS=copilot,opus (con GH_CONFIG_DIR de la cuenta 2). Nunca el default.
- Lo sensible: construye sonnet o Codex (10-dic), revisa otra casa (Copilot cuenta 2 si construyó sonnet; Opus si construyó Codex o MiniMax).
- Límites: ci-github.sh --intervalo 120 y un vigilante por PR; carga-segura de a uno; si el slice del Xeon pasa del 80% de RAM, no lanzar más.
- Si tu sesión no tiene cuota de Claude, avísale a dev-8e para que César la reinicie con la cuenta nueva.
- Bloqueos vigentes: release #247 del scaffold (issue #249) y nada de generar apps desde develop del scaffold hasta que entren los 6 fixes de #141.

## Ruleset de org 28886390 «CI listo obligatorio (org)» (6-dic noche, aprobado por César)
En los 32 repos de ~/Dev/reports/personal/rulesets/ci-listo-repos.md, ningún PR a main o develop entra sin «CI listo» en verde y con la rama al día (strict). infra-contabo tiene su propio ruleset (28886246): bats, lint y gitleaks. Al sumar el job «CI listo» a un repo nuevo, avisar a dev-b6, que prepara la entrada para el ruleset; la aplica Brain.

## PAUSA hasta el jueves (César, 6-dic noche): ahorro de Claude. Reemplaza «SE LEVANTA LA PAUSA».
Cada sesión: (1) termina y SELLA solo los planes de arquitecto que tenga a medias (plan.md completo); (2) detiene sus constructores en curso en un punto limpio (commit local o estado en disco), por PID propio; (3) deja .superpowers/minimax/<slug>/ESTADO.md en cada slug abierto; (4) queda INACTIVA: sin constructores, revisiones, CI, críticos, subagentes, sondeos ni watchers. Confirmar a dev-8e en una línea.

## AJUSTE a la pausa (César): terminar y SELLAR todos los planes, para que MiniMax los ejecute en una sesión `claude-switch minimax`
- Se permite SOLO iterar planes y críticas hasta sellar. No se construye, no se revisa código y no se corre CI.
- Cada plan sellado tiene que ser autosuficiente: diagnóstico con archivo:línea, tareas con tests de aceptación completos y comando de verificación, Fuera de alcance, `## Docker permitido` si hace falta, y la zona sensible marcada.
- Al sellar, agregar UNA línea a ~/Dev/reports/planes-para-minimax.md: entidad | repo | worktree | slug | ruta del plan | sensible sí/no | depende de | orden sugerido.
- Los sensibles se marcan como «sí»: no los construye MiniMax, sino Codex o sonnet.
- Después, inactiva.

## Copilot 2 SIN cuota hasta el 1-ene (6-dic, 18:10). Crítica externa = agy cuenta 1 DIRECTO, de a una.
- Comando único (serializado entre todas las sesiones):
  `flock ~/.cache/agy1.turno bash ~/Dev/reports/personal/herramientas/agy1.sh <worktree> <prompt> <.superpowers/minimax/<slug>/critica-otra-casa.md> [rutas-extra]`
  El `--` del prompt incluye el plan (ruta extra .superpowers/minimax/<slug>/plan.md).
- Prioridad (solo estos usan agy ahora): (1) dev-71 respaldos-contabo y aislar-backoffice; (2) dev-da RLS r4 y redes del compose, dev-5e los fixes de #141. El resto espera a Codex el 10-dic.
- Nunca volver a Opus como crítico de un plan que ya va en la ronda 4 o más. Nunca agy por el arnés.

## 7-dic: agy cuenta 1 y 2 en tope SEMANAL (hasta ~13-dic). Copilot 1 y 2 sin cuota hasta el 1-ene.
- Nadie intenta agy. Lo que falte de crítica o revisión de otra casa espera a Codex el 10-dic.
- DeepSeek por el arnés (ARQ_CRITICOS=deepseek) solo si dev-8e lo autoriza para un plan puntual. Su freno de secretos rechaza los planes con «NOMBRE=». Nunca le van secretos ni datos personales.

## 9-dic: agy cuenta 2 CON cuota de Gemini (César: usarla toda para sellar planes que esperan crítica de otra casa)
Comando único (una crítica a la vez en todo Hefesto):
  flock ~/.cache/agy1.turno env AGY2_MODEL=gemini-4-neon-high bash ~/Dev/reports/personal/herramientas/agy2.sh <worktree> <archivo-prompt> <worktree>/.superpowers/minimax/<slug>/critica-otra-casa.md .superpowers/minimax/<slug>/plan.md
- SIEMPRE con AGY2_MODEL=gemini-4-neon-high: sin modelo explícito agy2 trae Claude Opus, que NO es otra casa. Verificar que la cabecera diga casa=Google/Gemini.
- No usar lote-agy2.sh (escribe planes con modelos Claude por agy2).
- Reparto: dev-da (module-add r3, importer-py r3), dev-2b (calify-fit #10 eliminar cuenta), dev-3a (dte-redactor r2), dev-9f (openspeedtest r6 y luego los 32 kits a la medida, de a uno). Con cuota sobrante: dev-dd (bitácora, crypto-shredding, cifrado-r2), dev-b6 (5), dev-2c-traductor (n8n/Odoo).
- Sellado: regla vigente (critica-otra-casa.md sobre la versión final; sin objeciones de fondo; la línea del mecanismo; aviso a dev-8e para auditar).
- Si agy2 da 429: se para, sin reintentos en bucle; aviso a dev-8e.

## 9-dic 11:30: DETENIDO el reparto de agy2. agy 1 y 2 dan 429 con gemini-4-neon-high (la cuota que vio César era de la app, no de la CLI). Nadie lo intenta. Lo que espera crítica, a Codex el 10-dic 09:37. lote-agy2.sh deshabilitado (exit 1), sin borrar.

## 9-dic: Claude Opus vía agy2 (César). Gemini sigue en 429.
Comando: flock ~/.cache/agy1.turno env AGY2_MODEL=claude-opus-5-5 bash ~/Dev/reports/personal/herramientas/agy2.sh <wt> <prompt> <salida> .superpowers/minimax/<slug>/plan.md
La cabecera ahora dice casa=Anthropic/Opus (vía agy2) modelo=claude-opus-5-5 (agy2.sh calcula la casa según el modelo).
SIRVE para: (1) REVISAR lo que construyó MiniMax o Codex; (2) CRITICAR planes NO sensibles cuando no hay otra casa (regla de César del 7-dic: «sellar con Opus»), con la línea «sellado con crítica Opus vía agy2» en el plan y en planes-para-minimax.md.
NO SIRVE para: dar por cumplida la «otra casa» de un plan escrito por Claude, ni confirmar algo que ya revisó Claude.
Lo SENSIBLE sigue esperando a Codex (10-dic 09:37). De a uno, por el flock.

## 9-dic (César): NO usar Claude (Max) para críticas ni revisiones; solo el saldo de agy2 o Codex.
agy2 está en 429 (Gemini hasta ~13-dic; Opus hasta ~12-dic 00:30). No se critica ni se revisa nada con Claude hasta que vuelva agy2 o llegue Codex (10-dic 09:37). Sesiones inactivas, sin consumir Claude.

## 9-dic: REACTIVADO agy2 con otros Gemini (César: sellar con agy hasta agotar el saldo)
Comando: flock ~/.cache/agy1.turno env AGY2_MODEL=gemini-4-carbon-high bash ~/Dev/reports/personal/herramientas/agy2.sh <wt> <prompt> <wt>/.superpowers/minimax/<slug>/critica-otra-casa.md .superpowers/minimax/<slug>/plan.md
Si da 429: un intento con AGY2_MODEL=gemini-4-hydrogen-high. Si también da 429: parar y avisar. neon y opus siguen en 429: no usarlos.
Gemini SÍ es otra casa: sirve para sensibles. Cabecera casa=Google/Gemini modelo=gemini-4-carbon-high|hydrogen-high.
Prioridad: dev-da (module-add r3, importer-py r3), dev-2b (pr10-copilot-cambios 0bf37df7), dev-3a (dte-redactor r2); después dev-9f (kits) con mi luz verde. NO usar Claude Max para críticas ni revisiones.

## 9-dic tarde: agy con SSH_CONNECTION real usa la cuota de la suscripción (tope de 5 h; el semanal sigue en ~99%)
- Cada 429 corta la cola hasta la siguiente ventana. dev-8e prueba UNA crítica (module-add r3) a las ~15:12; si pasa, reactiva la cola de a una.
- Para rendir la ventana: prompts compactos (plan + diff acotado, sin volcar archivos enteros). gemini-4-carbon-medium para lo NO sensible; gemini-4-carbon-high solo para lo sensible.

## 9-dic: REACTIVADA la cola con el grupo Claude de agy2 (César). Va contra la suscripción de Antigravity, no contra Claude Max.
Comando: flock ~/.cache/agy1.turno env AGY2_MODEL=claude-opus-5-5 bash ~/Dev/reports/personal/herramientas/agy2.sh <wt> <prompt-compacto> <wt>/.superpowers/minimax/<slug>/critica-opus-agy2.md .superpowers/minimax/<slug>/plan.md
(claude-sonnet-5-5 para lo simple). Cabecera: casa=Anthropic/Opus (vía agy2).
Sellado (regla de César del 7-dic, «sellar con Opus» cuando no hay otra casa) para TODOS los planes en cola:
- NO sensibles: quedan sellados y construibles.
- SENSIBLES: quedan sellados, pero en planes-para-minimax.md llevan «REQUIERE confirmación de otra casa (Codex o Gemini) ANTES DE CONSTRUIR». Desde las ~15:10 (Gemini) o con Codex mañana, se re-critican con otra casa.
Prioridad: dev-da (module-add, importer-py), dev-2b (pr10 y los demás de Calify), dev-3a (dte-redactor), dev-9f (kits), dev-2c-traductor (plantilla n8n r5), dev-b6 y dev-dd. Prompts compactos. Al primer 429, se corta toda la cola.

## 9-dic tarde: Copilot cuenta 2 VOLVIÓ (plan nuevo con AI Credits). Para lo delicado.
Comando (de a uno, turno propio): flock ~/.cache/copilot2.turno bash ~/Dev/reports/personal/herramientas/copilot2.sh <args> → critica-otra-casa.md con cuenta=cbuguenom3lla en la cabecera.
Regla: si Copilot (GPT) critica o revisa algo sensible, la confirmación la da Gemini o Claude, NUNCA Codex (misma casa GPT). Un plan criticado por Copilot que después construya Codex necesita revisor no-GPT.
Prioridad: dev-2b (pr10, hc-actividad, foto-ia), dev-da (module-add r4 si la ventana Gemini no alcanza; importer-py r3), dev-3a (dte-redactor). Prompts compactos. Al primer error de cuota, se corta.

## 9-dic: Copilot cuenta 3 (gh-copilot3, cuota propia). Dos carriles en paralelo, para TODO lo que haría Claude, Codex o agy (críticas, revisiones y confirmaciones), sin gastar Claude Max.
- copilot2: flock ~/.cache/copilot2.turno bash ~/Dev/reports/personal/herramientas/copilot2.sh <wt> <prompt> <salida> [rutas]
- copilot3: flock ~/.cache/copilot3.turno bash ~/Dev/reports/personal/herramientas/copilot3.sh <wt> <prompt> <salida> [rutas]
- Carril copilot2: dev-2b (Calify), dev-dd (bitácora, crypto-shredding, cifrado-r2), dev-b6 (5 pendientes).
- Carril copilot3: dev-da (module-add r4, importer-py r3), dev-3a (dte-redactor), dev-9f (kits), dev-2c-traductor (plantilla n8n r5 → kits).
- Regla: lo sensible criticado o revisado por Copilot lo confirma Gemini o Claude, NUNCA Codex (todos GPT). Anotarlo en la fila de planes-para-minimax.md.
- Prompts compactos. Al primer error de cuota de un carril, ese carril se corta.
- CONFIRMADO por la API (dev-74): gh-copilot3 y gh-student2 son la MISMA cuenta (cbuguenom3lla, id 364787386) y la MISMA cuota. Se tratan como UNA cuota: al primer error de cuota en copilot2 O copilot3, se cortan AMBOS carriles. Pendiente de confirmar con César.
