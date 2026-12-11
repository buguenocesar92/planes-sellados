# Estado de dev-9f al pausar (6-dic tarde, orden de César vía dev-8e). Se retoma el 10-dic.

Carril: traspaso de MVP, grupo A (integración de kits externos): 66 kits (58 del plan más 8 que vienen del grupo C de dev-a2).
El reparto completo y las decisiones de dev-8e están en `traspaso-mvp-grupoA-6dic.md`.
Herramientas en `dev64-herramientas/`: `kit-plantilla.md` (plantilla del plan), `kit-plan.sh <kit>` (crea el worktree y el plan) y
`kit-carril.sh <kit>` (sella, construye con MiniMax y revisa con MiniMax meticuloso). Mediciones: `estado-grupoA.tsv` y `estado-develop.txt`.

## Agentes
Detenidos por PID propio (tarea bkx9mr23g, los 3 kit-carril). No queda ningún proceso ni contenedor `ensayo-*` mío.

## Tanda 1: no se publicó nada
| Kit | Worktree (~/ai-worktrees/) | Slug | Estado |
|---|---|---|---|
| actas-hedgedoc-supabase | hefesto-actas-hedgedoc-supabase-integ | integ-actas-hedgedoc-supabase | Tarea 1 commiteada (1c09bdd). Sin commitear: ensayo, README, VALIDACION.txt, RESPALDOS.md. Construcción cortada a medias |
| alertas-ntfy-supabase | hefesto-alertas-ntfy-supabase-integ | integ-alertas-ntfy-supabase | Tarea 1 commiteada (bfda375). Sin commitear: compose.yaml, restore.py, restore.bats, VALIDACION.txt. Cortada a medias |
| encuestas-limesurvey-mariadb | hefesto-encuestas-limesurvey-mariadb-integ | integ-encuestas-limesurvey-mariadb | 6 commits: las 4 tareas y el ensayo contra MariaDB real. Revisión 1 = CAMBIOS **solo por compuertas mecánicas**: faltan `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con salida 0 en verificacion.txt. Rondas 2 y 3 sin construir: MiniMax rc=6, sin saldo |

Rama de los tres: `feature/integracion-ensayo-6dic`, sin push.

## Siguiente paso (10-dic)
1. **Plantilla arreglada (6-dic):** `kit-plantilla.md` tiene ahora la sección «Verificación final: escáneres obligatorios»,
   con `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, cada uno en su propia entrada `final` y con salida 0.
   Los 3 planes ya sellados de la tanda 1 no la tienen (no se re-sellan), así que esos escáneres se corren a mano con verificar.sh.
   Falta arreglar `kit-carril.sh`: si la construcción sale rc=6 (sin saldo), cortar el bucle en vez de revisar.
2. limesurvey: correr los dos escáneres con verificar.sh, volver a revisar y, si aprueba, publicar el PR a develop.
3. actas y ntfy: revisar a mano lo que quedó sin commitear antes de relanzar la construcción.
4. Siguientes tandas de 3: los 11 con develop por delante de main (sus releases van en un solo hito a dev-8e), después los 8
   que están en main sin ensayo y después los 10 sin empezar; más appsmith, mailu, dify (primero el arreglo de Trivy) y langfuse.
5. Sensibles, con Codex: vaultwarden, libredte, docuseal, dolibarr, kopia e infisical.
6. Pendiente de decisión de César: soporte-odoo-impl, que no tiene repo en Hefesto-spa.

## Otros pendientes de antes (Hefesto, pausa del 3-dic)
Ver `dev9f-estado-pausa-20261203.md`: rls-r2 con 4 objeciones de Codex sin clasificar; frontera-rls y pu-contratos-r2 sin crítica;
conteo de transcripts de spaudit sin resultado.

## Reanudado (6-dic noche, se levantó la pausa)
- MiniMax sin saldo (las 2 cuentas): construye sonnet headless (`kit-construye-claude.sh`) y revisa Copilot cuenta 2 (casa distinta).
  Sellar: `ARQ_CRITICOS=copilot,opus` con GH_CONFIG_DIR=~/.config/gh-student2. `kit-carril.sh` corta si el constructor sale rc=6.
  Los 6 sensibles van con `kit-carril-sensible.sh` (nunca MiniMax).
- limesurvey: los 2 escáneres dieron 0 hallazgos; revisión en curso con copilot,claude (construyó MiniMax).
- hedgedoc y ntfy: relanzados con sonnet. Tanda 2 en curso: academia-moodle, activos-snipeit, antispam.
- limesurvey: APROBADO (revision-4, Opus). PR #9 a develop, cabeza ca74536, CI 2/2 verde. Hito enviado a dev-8e para que fusione.
- ntfy: construido con sonnet (3 commits, ensayo real `restored_rows=1`); la revisión espera a que Copilot salga del enfriamiento (tarea bg4c1ycp0).
- hedgedoc: construido con sonnet, pero `verificacion.txt` de r1 quedó con un bloque abierto por la pausa → slug `integ-actas-hedgedoc-supabase-r2`
  (mismo plan; solo rehace la evidencia y arregla una línea de docs/RESPALDOS.md). Construye sonnet y revisa Copilot.
- Tanda 2: la crítica de Opus objetó los 3 planes con puntos propios de cada kit. `kit-carril2.sh` + `kit-incorporar.py`
  incorporan la crítica como sección obligatoria (con su sha256) y sellan con ARQ_CRITICA_PLAN=0 sin volver a criticar.
- Fallos en mis carriles: (1) kit-plan.sh regeneraba plan.md al relanzar y lo desalineaba del sellado; restauré la copia
  sellada en los 3 de la tanda 1, y kit-carril2 ya no regenera si hay sello o crítica. (2) Edité kit-carril.sh con 5
  instancias corriendo; lo revertí al contenido exacto y los cambios van en archivos nuevos.
- limesurvey #9 fusionado por dev-8e: 32094edc (verificado con gh). Tanda 3 en curso: diagramas-drawio y eventos-pretix (solo 2 por RAM al 73%).
- BLOQUEO de revisión (6-dic 16:15): la «Copilot cuenta 2» no funciona desde el arnés. copilot-worker:109 pide el token de
  buguenocesar92, y GH_CONFIG_DIR=gh-student2 solo tiene cbuguenom3lla → rc 3, que se registra como cuota. La cuenta 1 también
  está sin cuota. Lo construido con sonnet (ntfy, hedgedoc r2, tanda 2, tanda 3) no tiene revisor de otra casa. Avisé a dev-8e
  (le pregunté si autoriza agy cuenta 1 directo) y a dev-74 (arnés). No se publica nada sin revisión.
- 16:25: no se exporta más GH_CONFIG_DIR (dev-74 y dev-8e). Maté los padres kit-carril2 (5) y el bucle de hedgedoc r2:
  los constructores sonnet siguen huérfanos hasta terminar y nadie revisa por el arnés. Vías de revisión autorizadas:
  copilot2.sh de dev-da (se la pedí) o agy cuenta 1 DIRECTO; salida a revision-N.md con revisor y cuenta en la primera línea, y el diff completo.
  hedgedoc r2: construido (rc=0), sin revisar.
- 16:20: revisión de otra casa por `kit-revisar-cp2.sh` (envuelve el copilot2.sh de dev-da: Copilot cuenta 2 directo, con el diff
  completo, el plan y verificacion.txt; deja revision-N.md). `kit-ciclo-cp2.sh` hace revisar → sonnet corrige → revisar, hasta 3 veces.
  ntfy revision-1: CAMBIOS reales (el ensayo no compara el contenido; restore.py valida los destinos tarde; ruta local en VALIDACION.txt).
  Ciclos en curso (tarea b53jtkwd7) para ntfy, hedgedoc r2, drawio, academia-moodle, snipeit, rspamd y pretix.

## PAUSA (dev-8e, decisión de Brain por capacidad de carga-segura) — detenido por PID
Detenidos: ciclos kit-ciclo-cp2 (tarea b53jtkwd7), constructores sonnet de ntfy, hedgedoc-r2, academia-moodle, snipeit, pretix y sus ensayos de restauración. Ningún proceso ni contenedor de ensayo mío vivo.
Estado en disco (HEAD / cambios sin commitear / revisiones):
- alertas-ntfy-supabase 88a872b, limpio, 3 revisiones (cortado en corrección r3).
- actas-hedgedoc-supabase-r2 a032d55, limpio, 2 revisiones (cortado en corrección r3).
- academia-moodle-supabase 8380ff3, 5 archivos sin commitear, sin revisión.
- activos-snipeit-mariadb 8b6a50d, limpio, sin revisión (constructor iba en slug r3).
- eventos-pretix-supabase 09d77a8, 1 archivo sin commitear, sin revisión.
- antispam-rspamd 8673fe7, limpio, 3 revisiones.
- diagramas-drawio 6e66949, limpio: 3 revisiones con CAMBIOS, cortado por tope (diagnóstico a mano al reanudar).
Al reanudar: no relanzar constructores con slug nuevo sin revisar antes verificacion.txt (cortes a media verificación → slug rN).
- 17:27 PAUSA hasta el jueves: ESTADO.md escrito en cada slug abierto; ningún plan a medias por sellar; sesión inactiva.

## 6-dic tarde: planes del grupo A — cierre (decisión de dev-8e)
- 27 planes sellados con crítica Opus fuera del arnés + ARQ_CRITICA_PLAN=0: NO VALEN. Marcados «NO CONSTRUIR» en ~/Dev/reports/planes-para-minimax.md y con ESTADO.md. Los 6 restantes (infisical, s3-gateway, reservas-odoo, openproject, dify, nextcloud) sin plan.
- Mecánica temporal (César vía dev-8e): sello con ARQ_CRITICA_PLAN=0 solo con critica-otra-casa.md (Copilot 2 por copilot2.sh o agy directo; nunca Claude ni el arnés) OK sobre el sha256 vigente del plan. kit-sellar.sh la implementa; corta en cada objeción para lectura del arquitecto.
- Prueba openspeedtest: 5 rondas de Copilot 2, plan reescrito a la medida; ronda 6 sin respuesta (rc=1, probable cuota). Plan sha256 331c7036…, pendiente de la ronda 6.
- LECCIÓN: la plantilla genérica no pasa; cada kit necesita plan a la medida y 4-6 rondas. Los 32 se retoman el 10-dic con Codex escribiendo el plan y Copilot/agy criticando.
- Sesión inactiva.
- 9-dic: agy2 (gemini-4-neon-high) en 429 hasta ~13-dic; kit-sellar.sh deja CRITICO=codex por defecto para el 10-dic (codex exec -s read-only, cabecera casa=OpenAI/Codex, rc=7 si sin cuota). Retomar: openspeedtest ronda 6 (RESELLAR=1 RONDA=6 RONDA_MAX=6), luego los 32 a la medida de a uno. Inactivo.
- Orden de dev-8e (9-dic): el 10-dic, apenas abra Codex, solo openspeedtest r6. La serie de 32 kits NO hasta luz verde de dev-8e ese día (Codex primero para Calify y #249).
- 9-dic 15:40: agy2 (carbon-medium) 429 en openspeedtest r6 (apartado *-429.md). Ventana 19:50 solo para dev-da. Mis kits: Codex el 10-dic con luz verde de dev-8e tras producción. OJO: kit-sellar.sh tiene CRITICO=agy2 por defecto; mañana correr con CRITICO=codex.

## 9-dic 19:20 — serie copilot3 cortada por cuota
Sellados con crítica Copilot cuenta 3 (7): openspeedtest, uptime-kuma, actual-budget, node-red, metabase, formbricks, docuseal (sensible).
Plan escrito sin criticar: vaultwarden (sensible). Diferido: chatwoot (falta ensayo real). Resto: espera a Codex el 10-dic.
kit-sellar.sh: tope 4 rondas, aviso de copia sin .git, SELLO_POR_REGLA, nota sensible corregida (Gemini o Claude, no Codex).
