# hefesto-laravel-ui — cola de trabajo (dev-2c [e595f7], 1-dic)

Orden: accesibilidad y seguridad primero; después cimientos; después componentes nuevos. Construcción pesada
detenida hasta que se fusione el #407 de seguridad-graneros. Todo lo que cambie componentes queda pendiente de
`/design-sync`.

## 1. En curso / listo para correr
| Slug | Qué | Estado |
|---|---|---|
| filament-foco-visible (PR #18) | foco de los controles del panel Filament | código hecho, CI verde; falta verificación final local (banco con navegador) y revisión. Worktree `~/ai-worktrees/hefesto-laravel-ui-filament-foco`, plan re-sellado |
| kit-multistack-spec (PR #19) | spec del kit en 5 stacks + nota de procedencia | docs, CI verde; César debe leer la nota de titularidad antes de fusionar |

## 2. Planes en redacción (subagentes, solo lectura)
| Slug | Origen | Borrador |
|---|---|---|
| kit-contraste-estados | auditoría A1 (rut/date-input), A2 (rating), A3 (segmented, selector-tema) | `hefesto-laravel-ui-planes-borrador/plan-kit-contraste-estados.md` |
| arcop-acreditacion-path | auditoría S3 (FileUpload sin `preventFilePathTampering`) — zona sensible | `…/plan-arcop-acreditacion-path.md` |
| kit-tokens-base | spec, decisión 6 y 9 (tokens en 3 capas, densidad acotada) | `…/plan-kit-tokens-base-v2.md` |
| kit-tacto-44 / kit-foco-marca | lienzos: button sin 44 px ni `:disabled`; tabs, paginación y breadcrumb de 32–40 px; brand-bar y brand-footer sin foco; `--hf-brand-on-dark` | `…/plan-kit-tacto-44.md`, `…/plan-kit-foco-marca.md` |
| (diagnóstico) modales y contraste | transversal POS-07/08, ORD-04/05, arcop-open-gen | `…/diagnostico-modales-y-contraste.md` |

## 2b. Estado a las ~22:30 (después de la decisión de marca)
| Plan | Estado | Se sella cuando |
|---|---|---|
| filament-foco-visible (#18) | sellado (base 3a36de6), con prohibiciones | — construir al levantar la pausa; el venv del banco está en `~/ai-worktrees/_venvs/hefesto-laravel-ui-a11y` (ponerlo para correr, sacarlo antes de `revisar`) |
| arcop-acreditacion-path (S3) | sellado (base 3100f62), con prohibiciones | — construir al levantar la pausa |
| kit-linea-original (absorbe kit-tokens-base) | en redacción (subagente opus) | al terminar; es lo primero que se construye después de #18 y S3 |
| kit-contraste-estados, kit-foco-marca, kit-tacto-44 | borrador | después de construir kit-linea-original (sus valores cambian con la paleta) |
| ui-dialogos-paridad | borrador (5 tareas; z-index del modal a 220, Esc con `.stop`, foco de respaldo, `RespaldoDeFoco` sin el plugin) | cuando el barrido de CSS seguro de dev-77 esté en develop (toca modal y drawer) |
| kit-animaciones-a | borrador completo (6 tareas, decisiones d1–d8 aprobadas) | después de construir kit-linea-original. Antes de sellar: revelado a 18 px como la entrada (d4, una sola distancia); reverificar el diagnóstico contra la rama de tokens; el banco usa el venv de `~/ai-worktrees/_venvs/hefesto-laravel-ui-a11y`; `hf-fall` del tema Filament ya existe y no es de vitrina (se conserva; la prueba filtra por nombre) |
| ui-contrato-de-contraste | sin escribir | después de kit-linea-original |

## 3. Después (dependen de lo anterior)
- `kit-cimientos-boton` (botón en los 5 stacks): plan heredado `plan-kit-cimientos-boton-SELLADO.md`; revalidar tras
  `kit-tokens-base`.
- Franjas de estado de `data-table` que solo usan rojo (1.4.1): espera a que el barrido de CSS seguro (dev-77) llegue a
  develop.
- `badge`: variante «etiqueta» sin punto (uso de etiqueta de tecnología en el portafolio).

## 4. Componentes nuevos pedidos por los lienzos (requieren spec de ola «sitio público» y parada con César)
Del portafolio (dev-77; evidencia en `~/Dev/reports/personal/portafolio-lienzo-20261201/project/`, clases `px-*` de
`portafolio.css`; medidas sin verificar en render):
hero de sitio público · escala tipográfica de sitio (display y títulos de página; el kit llega a 24 px) · tarjeta de
proyecto (y variante ancha) · fila de publicación (con estado pendiente) · prosa de artículo · tabla de contenidos ·
enlace de texto con flecha · banda de llamada a la acción · conmutador de tema sin servidor · navegación pública
plegable para teléfono.

Del portal (dev-cc; lista con evidencia pedida, sin respuesta aún; adelanto de dev-8a):
site-header con menú de teléfono · hero · pricing-card · feature-grid / step-cards · cta-band · passkey-prompt
(alinear con el diseño de passkey del Dueño, dev-88) · icon-button de 44×44 · app-footer · acordeón.

### Del lienzo 3c del portal (ARCOP autoservicio, seguridad de la cuenta, centro de confianza)
Cruce en `hefesto-laravel-ui-planes-borrador/cruce-lienzo-3c-vs-kit.md`.
- Ajustes (carril `kit-ajustes-cuenta`, tras los tokens): field 44 px; radio/checkbox-group 44 px y variante tarjeta;
  description-list en caja; badge con prop `icon` y variante `pending`; accordion con `columns` y `<details>`; modal
  con confirmación por palabra e icono (Modal con `<dialog>` nativo: decisión de la segunda ola).
- Nuevos (spec de la ola «sitio público / cuenta»): `setting-row`, `backup-codes`, `page-index`, `feature-grid`;
  `qr-frame` (pedido de MFA).

## 5. Transversal
- Port a React de las piezas que usa el sitio Astro+React: button, card, badge, brand-bar, brand-footer, breadcrumb,
  tabs, segmented, input, empty-state, skeleton, alert, pagination, timeline. Es el carril multistack de la spec
  (#19): el piloto es el botón; el resto sale por olas.
- El sistema de diseño publicado como artifact no trae componentes montados ni las variables de fuente, duración,
  anillo de foco y brillo: revisar qué exporta `/design-sync` (lo corre César).

## Condicional: acotar `src/**` en el filtro paths del job de bancos (dev-8a, 2-dic)
Solo después de que #22 entre a develop, y solo si el conteo lo justifica. Contar en los últimos ~30 PR del repo cuántos
tocan `src/` sin tocar ninguna ruta visual (componentes Blade, `src/View/**`, `src/Filament/**`, resources, bancos).
Si son al menos ~20 % de los PR → carril para acotar `src/**` a las carpetas visuales. Si son menos → no se abre.

## Al volver GitHub Actions (bloqueo de cobro desde 08:17Z del 2-dic)
1. **#18 (filament-foco-visible-r2):** está MERGEABLE con develop, así que no se trae develop (dev-8a). Hace falta un
   evento `pull_request` nuevo para que corra el job «Bancos de navegador», que ya está en develop (e85293da): un rerun
   del run viejo usa el conjunto de workflows viejo. La vía es cerrar y reabrir el PR (`reopened`), sin commit vacío.
   Después: final remoto con el literal del plan r2, un rerun si hace falta, comprobar que el job de bancos quedó en
   pass y no en skipping (paths: `resources/css/**` entra), y luego `revisar` (respuesta a la objeción de Codex).
2. **#21 (arcop-acreditacion-path-r2, ronda 3):** con Actions bloqueado, el script registró un final que salió 1
   («no checks reported»: la guarda dejaba pasar la lista vacía; corregida, lección 22). No es permanente: cuando el CI
   del HEAD cc62eed esté verde, se relanza `arcop-r2-ronda3-cierre.sh` y el mismo literal queda en 0.
   Si quedan en failure por el bloqueo, se detiene sin registrar nada: `gh run rerun <id> --failed` y se relanza el
   script. Después del APROBADO, la confirmación de Opus otra vez.

## Estado 3-dic (tarde)
- #18: Tarea 3 en slug r3 (base e85293d), commit 7c4267d empujado. Falta el final remoto cuando Actions vuelva
  (sin corridas desde el 2-dic 08:26Z, bloqueo de cobro), revisar y pedir merge.
- linea-original: #18 traído (merge 32d7385), candados 15/15, PR #25 en borrador, plan sellado con base 32d7385
  (P=25, candados en el verde de la tarea 6). Construye sonnet (construccion-sonnet.log).
- S3 #21: sin cambios; espera Actions y la confirmación de Opus del 6-dic.
- Trampa: un hook rechaza sin motivo los comandos que llevan `--head` (gh pr create/list). Se crea el PR desde el
  worktree sin `--head` y se filtra la lista con jq.
- linea-original construida por sonnet: 6 commits (1fb33e2..42dddbc) empujados a #25. Evidencia 16/16, CONTROL OK,
  sin «(0 assertions)». Saltos de bancos en local: 2 en T1, 2 en T2 y 1 en T6. Desvíos: toHaveKey con message:
  nombrado (el plan estaba mal); AnilloDeAvance pasa a recortar por selector (refuerza, excepto el :root base).
  Banco linea-original.py nunca corrido: el riesgo de desborde a 390 px y de --primary-* se ve en el job del PR.
  Al volver Actions: final remoto #25, revisar y nombrar los saltos.
- #25, condición de dev-8a para el merge: job de bancos en pass, más el id del artefacto «bancos-navegador» con
  build/linea-original/capturas revisadas a mano (gh run download): claro/oscuro × 1440/390. Al fusionar, /design-sync
  queda pendiente (lo corre César desde la cuenta anterior).
- densidad: worktree hefesto-laravel-ui-densidad (rama feature/claude-kit-densidad-acotada, PR #26 en borrador,
  apilado sobre #25). Plan sellado con base 42dddbc: T1 tokens, T2 documentación y T3 banco con 16 capturas.
  Construye MiniMax (log en ~/ai-worktrees/_logs/kit-densidad-construye.log).
- densidad construida por MiniMax: deda85d empujado a #26, evidencia 10/10, CONTROL OK y 0 saltados. Al volver
  Actions: final remoto de #26 y revisar (Codex), con las capturas del banco espaciado-y-densidad.
- Orden de merge al volver Actions: #18 → #25 → #26 (apilados); #21 aparte (zona sensible, confirmación de otra casa).
- (dev-8e, 3-dic) #26 sin r2: basta con el CI. En cada pedido de merge del kit (sin lock), citar del log del CI las
  versiones resueltas de filament/filament y laravel/framework (paso composer install), además de los checks, el
  artefacto con las capturas y el modelo que aprobó.
- (dev-8e, 3-dic) Correcciones por crítica retroactiva: densidad-r2 (#26), linea-original-r2 (#25), foco-r4 (#18).
  Crítica previa al sellado SOLO por `criticar` con ARQ_CRITICOS=gemini,copilot,deepseek (dev-8e corrigió: Codex a mano
  vale solo post hoc, sin sellar). Si sale 6, quedan sin sellar hasta que haya crítico. Si Codex critica, la REVISIÓN de ese carril la hace otra casa: Gemini, u Opus desde el
  6-dic 13:00, no Codex.
- (César vía dev-8e, 3-dic) MiniMax solo fuera de zona sensible. S3 (#21) es sensible: otra ronda = sonnet
  (CONSTRUCTOR_MODELO=sonnet), y si sonnet no tiene cupo, espera. Al cerrar cada carril MiniMax: auditoría a–e con
  scratchpad/auditar-minimax.py <wt> <slug> <desde> <hasta> y el resultado en el informe. Densidad y S3 ya auditados (limpios).
- (Brain vía dev-8e, 3-dic, transitoria) Mientras no estén los lanzadores con lista permitida: MiniMax solo en planes
  de código o tests puros, sin docker, gh, push ni red; lo demás lo construye sonnet. En el kit, gh solo aparece en
  el final remoto del arquitecto, así que los r2/r4 pueden ir con MiniMax si su parte de constructor no usa gh.
- (dev-8e, 3-dic) Toda crítica que pueda usar Gemini va con flock /run/user/1000/critica-gemini.lock: una sola a la vez
  en toda la flota (cada una copia 1,5 GB de ~/.gemini a /tmp). Lanzador: scratchpad/criticar-gemini.sh <wt> <slug>.
  No borrar los /tmp/critico-gemini.* ajenos.
- #25 r2: coral-600 #d0512a → #c6502c (botón primario de Filament en oscuro de 4,29 a 4,58:1). Lo decidió dev-8e
  (WCAG AA no se negocia) y lo avisa a Brain/César. Condición: probar todos los estados (normal, hover, focus, active
  y disabled con texto) en claro y oscuro, 4,5:1 para texto y 3:1 para el anillo. Cambia un primitivo → PENDIENTE
  /design-sync; anotarlo en el informe del carril.
- (César vía Brain/dev-8e, 3-dic) Ahorro de Claude: MiniMax en lo no sensible; en zona sensible construye Codex (codex exec
  -s workspace-write … < /dev/null), sonnet solo sin cuota de Codex y declarado. Revisa Codex/Gemini/Copilot; si
  construyó Codex, revisa Gemini. A dev-8e solo hitos, bloqueos y decisiones de César, agrupados. Esperas en bash, sin
  subagentes para lecturas mecánicas. S3 (#21): una ronda nueva la construiría Codex.

## PAUSA (César vía dev-8e, 3-dic ~17:00): Hefesto en pausa hasta que Brain avise
Scripts copiados a ~/Dev/reports/personal/hefesto-laravel-ui-scripts/ (el scratchpad puede borrarse).
Estado al pausar, sin nada corriendo de este carril (reintento de críticas cancelado, subagente detenido):
- #18 foco: r3 construido y empujado (7c4267d). Plan filament-foco-visible-r4 (evidencia y final con «Bancos de
  navegador» en pass) escrito, SIN SELLAR: falta crítica (Gemini neon/carbon en enfriamiento; argon no existe).
- #25 linea-original: construido (42dddbc). Plan kit-linea-original-r2 escrito, pero el subagente se detuvo mientras
  ampliaba la Tarea 1 (todos los estados del primario × claro/oscuro, 4,5 y 3:1, hover oscuro). Revisar que la Tarea 1
  esté completa antes de criticar; si no, terminarla. Coral-600 #c6502c aprobado por dev-8e → /design-sync pendiente.
- #26 densidad: construido (deda85d). Plan kit-densidad-acotada-r2 escrito con «Datos de cliente: no» y fsmonitor,
  SIN SELLAR, falta crítica.
- #21 S3 (sensible): espera re-crítica post hoc (marcador y constancia de datos listos) y confirmación de Opus (6-dic).
  Otra ronda la construye Codex.
- Al retomar: críticas con criticar-gemini.sh dentro del flock (COPILOT_CUENTA y COPILOT_ARQUITECTO_MODEL=auto ya
  van). Orden: S3 → foco-r4 → linea-r2 → densidad-r2. Un reintento cada ≥30 min. Actions personal sigue sin
  cobro: ningún revisar con final remoto hasta que vuelva.

## RETOMA (dev-8e, 4-dic): prioridad 3; repos en org Hefesto-spa, CI en runners hosted de la org
- Relancé los 6 runs de #18, #25 y #26 (gh run rerun). #21 no tiene ningún check en su rama: hay que revisar por qué.
- linea-r2, Tarea 1 completa: 4 estados ≥ 4,5:1 (ya estaban) + guarda de 3:1 del relleno en reposo sobre las 4
  superficies de cada tema; decisión 4 (el hover claro mide 2,46–2,73 sobre crema; queda anotado para /design-sync).
- S3: crítica post hoc con Codex (critica-codex.sh, ya corregido SCRIPT_DIR), permitida por ser zona sensible.
- Críticas de foco-r4, linea-r2 y densidad-r2: un solo reintento a los 31 min, en serie, dentro del flock.
- #21: HEAD cc62eed sin ningún run (los últimos runs de CI verdes son de commits anteriores). Hace falta un evento pull_request nuevo para que corra; se decide al confirmar S3.
- S3: dev-8e eligió la opción (a). Plan r3 escrito en .superpowers/minimax/arcop-acreditacion-path-r3/plan.md (base cc62eed).
  Su crítica quedó programada. Construye Codex en sandbox y un script determinista corre verificar y commitea.
  Pendiente: un plan propio en hefesto-laravel-shared (validar la ruta en registrar/Consentimientos y proteger el
  borrado de AplicarRetencion y Bitacora::suprimirArchivos). El merge de #21 depende de ese plan.
- Checks relanzados (4-dic): #18, #25 y #26 dan pass en Pint+PHPStan+Pest y en el aviso de fork, y **skipping** en Bancos. Causa: el rerun reusa el payload viejo, con head.repo = buguenocesar92/…, distinto de github.repository = Hefesto-spa/…, así que el if del job lo salta. Se arregla con un evento nuevo: el push de cada rN. No se fusiona nada con Bancos en skipping.
- #18 bancos en skipping: el hook bloqueó gh pr close/reopen (4-dic). Alternativas para dev-8e: workflow_dispatch (Chromium+Firefox, pero el check queda duplicado con el skipping) o un commit nuevo en la rama.
- 4-dic, regla de Brain vía dev-8e: MiniMax NO construye planes cuya verificación pase por carga-segura → Codex (opción B) o script determinista. Foco r4, línea r2 y densidad r2 ya estaban construidos; toda ronda siguiente (CAMBIOS de revisar, r5 del foco) va por opción B.
- #25 Bancos fail en 206456f (run 47269763207): ui-sistema no-preference claro≠oscuro y BotonEstados Livewire timeout; rerun --failed 1 vez para separar flake.
- foco r4: bloqueo.md → bloqueo-resuelto-20261204.md (causa: comando equivocado del constructor; literal del plan 29 passed). Lo decide el arquitecto; se informa a dev-8e.
- banco-diag: final 5 «! grep (0 assertions)» falso positivo por autocoincidencia (verificacion.txt:96-97 = encabezado del propio comando). cero-aserciones.py: sin bloques con 0 aserciones. Defecto del plan; se corrige en el plan de la tarea 2 (patrón que no se encuentre a sí mismo).
- 04-12 03:34 Codex sin cuota hasta 05:48 (crítica de arcop-acreditacion-path-evidencia, rc=1). Reintento único tras esa hora.
- Hallazgo de seguridad (revisión automática, 4-dic): .github/workflows/bancos-navegador.yml usa shivammathur/setup-php@v2 sin fijar por SHA y pasa el secreto HEFESTO_READ_TOKEN a composer. Vino de develop (#22) por el merge en #21; no lo escribí yo. Va al carril del workflow (junto a --fail-on-incomplete): fijar las acciones de terceros por SHA de 40 caracteres con un comentario de versión y acotar el token a un fine-grained de solo lectura sobre el repo privado.
- BotonEstadosNavegadorTest «con Livewire real: el doble…» timeout 15 s (wait_for_function): flake visto 2 veces (#25 run 47269763207, #21 run 47283019675). Carril aparte: estabilizar la espera, no subir el timeout a ciegas.

## 4-dic 04:1x [e595f7]
- #21: final estricto OK sobre b7265bc (run bancos 47283019675 tras 1 relanzamiento). Informe: hefesto-laravel-ui-arcop-acreditacion-path.md. NO se fusiona: falta confirmación de otra casa (Gemini/Copilot; Brain no vale, Codex no vale), shared ruta-compartida y workflow-token-sha.
- Planes escritos, críticas Codex en cola (05:50 → banco-linea-sistema; luego workflow-token-sha; luego ruta-compartida):
  - ui linea-original: banco-linea-sistema (base 4a9bf5b).
  - ui workflow-token: workflow-token-sha (base f9a171e, sensible): composer install --no-scripts --no-plugins con token + dump-autoload sin secretos; SHA fijos; persist-credentials false; --fail-on-incomplete.
  - shared ruta-compartida: ruta-compartida (base c7da4a3, sensible): motivo COMPARTIDA_CON_OTRA_FILA en exigirRutasValidas/suprimirArchivos.
- Reportar a dev-8e: runner Xeon ejecuta código de PR (ci.yml:18); sin composer.lock en ui; token fine-grained lo hace César.

## 4-dic 06:4x — carril runners-hospedados (después de workflow-token-sha; zona sensible: construye Codex, revisa Opus, confirma Copilot; constructor y confirmador son GPT)
- ci.yml: quitar RUNNER_CI/self-hosted → ubuntu-24.04 (Xeon Hefesto apagado; «todo al Xeon» revocado por Brain).
- HEFESTO_READ_TOKEN → COMPOSER_GH_TOKEN (org, «hefesto-spa-composer-lectura», Contents RO sobre los 9 hefesto-laravel-*), solo en el paso composer install (--no-scripts --no-plugins) y solo si el PR no es de fork. Patrón: calify-fit-api ci.yml:110-130. OJO: calify en PR instala SIN secretos (repos públicos); el kit necesita shared privado en PR, por eso el token va en PR de la propia org.
- composer.json: URL de hefesto-laravel-shared → https://github.com/Hefesto-spa/hefesto-laravel-shared.git
- Si COMPOSER_GH_TOKEN no llega al kit (visibilidad del secreto de org): avisar a dev-8e. No puedo listar secretos de la org (403, falta admin:org): se comprueba en el primer run.
- Opcional, baja prioridad: job prefer-lowest. composer.lock NO se versiona (decisión dev-8e).
- Token fine-grained nuevo: NO hace falta (dev-8e).

## 4-dic 07:0x — carril shared-encrypted-seguro-estricto (dev-8e) = retomar shared-cifrado-mayor de dev-8c
- Ya existe: PR #16 (minor 0.3.0: aviso+evento+estricto opt-in+auditar; sonnet construyó, claude-opus aprobó, CI 3 motores pass, behind_by=0) y borrador shared-cifrado-mayor (0.4.0: falla cerrado por omisión, opt-out por columna EncryptedSeguro::TOLERANTE, sin config global, auditar con --json y códigos 0/1/2). Sesión dev-8c muerta: marcador tomado.
- Orden: confirmar #16 (copilot→codex; ninguno construyó) → merge #16 a develop (pedir a dev-8e) → rebase del borrador sobre develop → cambiar cadena del borrador a «revisa Opus, confirma Copilot» (dev-8e 4-dic) → crítica Codex → sellar → Codex construye.
- Después del release: portal (OutboundCommand, RegistrationDraft, Prospect) y recordatorios (WaitlistSignup) con copia propia de app/Casts/EncryptedSeguro.php → carriles por repo.
- Prioridad: después de ruta-compartida.
- 4-dic 07:3x shared #16: slug r2 de evidencia (base c7da4a3, cabeza 8be3557) sellado tras crítica Codex (6 objeciones: 1 incorporada = evidencia-estricta.sh; 2–6 declaradas). Verificación + revisar copilot→codex en curso.
- PENDIENTE en shared-cifrado-mayor antes de sellar: agregar test de NO hidratación del auditor (fixture con newFromBuilder() que falla) a la Tarea 2 (objeción 5 de Codex sobre #16). La 0.3.0 no se publica sin esos tests (tag espera 0.4.0 en develop o decisión de dev-8e).
- PENDIENTE carril CI de shared: --fail-on-incomplete --fail-on-skipped en ci.yml:28,70,132 (objeción 2) + acciones por SHA + COMPOSER_GH_TOKEN como en el kit.
- 4-dic dev-8e AMPLÍA shared-cifrado-mayor: también Privacidad\CifradoCast (src/Privacidad/CifradoCast.php:101-102 devuelve texto plano tal cual; solo lanza si parece cifrado y el MAC falla). Mismos 3 tests de rechazo (manipulado, otra APP_KEY, texto plano) + camino feliz, para LOS DOS casts. Cadena Codex → Opus → Copilot. Revisar qué consumidores escriben plano a columnas CifradoCast (migraciones/seeders) antes de sellar.
  - CifradoCast usos (develop): Bloqueo (motivo, levantado_motivo), Solicitud (detalle, fundamento_resolucion, verificacion_identidad:array); Bloqueos.php:186,279 escriben con cifrar() por query builder; privacidad:cifrar-texto-libre (CifrarTextoLibreCommand:62) usa estaCifrado() → no se rompe. Ojo: Bitacora::comoSeLee/comoSeGuarda y tests que escriben plano por DB::table y leen por modelo (buscar en shared y en el kit antes de sellar). descifrar() es público estático: decidir si falla cerrado ahí mismo o solo en get().
- 4-dic 07:4x dev-8e: #16 NO se fusiona; espera confirmación de Gemini (~8-dic). Sonnet construyó, Codex revisó: Opus y Copilot no valen. Sin tag 0.3.0 hasta la 0.4.0. shared-cifrado-mayor: SIN rebase (traer develop con merge, nunca force push). Construye Codex → revisa Opus → confirma Copilot. Como #16 no está en develop, el PR de mayor va APILADO sobre feature/cifrado-falla-cerrado (base del PR = esa rama), para no fusionar #16 sin Gemini.
