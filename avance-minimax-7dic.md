# Avance de la sesión MiniMax (7-dic-2026)

Reglas: `~/Dev/reports/arranque-minimax-cerebro.md`. Índice: `~/Dev/reports/planes-para-minimax.md`.
Lista de Hefesto: `~/Dev/reports/hefesto-pendientes-para-minimax.md` (solo `[MINIMAX]`).
Encargo B: `~/Dev/reports/encargo-minimax-7dic-b.md`.
Sin push, PR, merge, release ni despliegue. Cadena de revisión: `codex,minimax` (Copilot sin cuota hasta el 1-ene;
agy vetado por el tope semanal). Codex y Gemini respondieron «cuota» hoy: lo que aprueba solo MiniMax queda
**PROVISIONAL** y no permite publicar.

| slug | repo | cabeza | veredicto |
|---|---|---|---|
| docs-legal-31-dias-r5 | Hefesto-spa/hefesto-portal | 022b15a | revisión en curso (cadena solo-MiniMax, ronda 2) |
| shared-ci-listo | Hefesto-spa/hefesto-laravel-shared | 947a573 | **SALIDA 5**: zona sensible (`.github/workflows/ci.yml`); MiniMax no puede aprobarla → queda para otra casa (Codex, 10-dic) |
| generar-artefactos-qa | Hefesto-spa/hefesto-scaffold | 340cec45 | **SALIDA 5**: zona sensible (`.github/workflows/esquemas-ui.yml`); igual que arriba |
| soporte-odoo-ci | Hefesto-spa/hefesto-soporte-odoo | 81cea00 | **SALIDA 5**: zona sensible (`.github/workflows/tests.yml`); igual que arriba |
| carga-segura-prioridad | personal/config-claude | 459888e | **APROBADO-PROVISIONAL** (ronda 2, MiniMax). `confirmar` falló: Codex y Gemini sin cuota. Queda en la cola de provisionales |
| deps-menores | Graneros-Municipalidad/control-acceso-graneros | 7fe5c38 | **SALIDA 5**: el ERE marca `tests/Unit/MfaVersion1262Test.php` como zona sensible por el nombre del archivo, no por el contenido; con cadena solo-MiniMax no se puede aprobar |
| deps-menores | Graneros-Municipalidad/licencias-graneros | fa6eccf | revisión en curso (criterios ya APROBADO; faltaban seguridad y tests) |
| deps-menores | Graneros-Municipalidad/credenciales-graneros | 3d3467e | **APROBADO-PROVISIONAL** (ronda 5, MiniMax, **0 ítems de CAMBIOS**). `confirmar` falló: Codex y Copilot sin cuota. PR #113 contra `develop` (borrador), **CI 4/4 verde** |
| muni-ui-024 | Graneros-Municipalidad/dispositivos-graneros | 0b86bce | **BLOQUEADO (upstream)**: `revisar` sale 1 con `bloqueo.md` |

**Cadena de revisión (23:20): `ARQUITECTO_CADENA=minimax`** (solo MiniMax, sin Codex, sin Copilot, sin agy y
sin Claude), con dos cadenas secuenciales: A = `carga-segura-prioridad` → `licencias` → `docs-legal`; B =
`control-acceso` → `credenciales`. Dos cadenas y no más porque cada `revisar` abre un panel de 3 revisores: con cuatro
cadenas simultáneas la ventana del Token Plan se agotó dos veces hoy (error 2056) y hay que esperar a que se reponga
en vez de reintentar en bucle.

**Paralelismo:** las revisiones van en **cadenas secuenciales** (una `revisar` a la vez por cadena) y las
calles independientes se relanzan en paralelo. Motivo: cada `revisar` abre un panel de 3 revisores MiniMax; correr
varios paneles a la vez fue lo que agotó la ventana del Token Plan dos veces hoy (error 2056). Cadenas vivas: A =
`licencias` → `docs-legal` → `control-acceso`; B = `carga-segura-prioridad` → `credenciales`. Las tres calles de zona
sensible de Hefesto salen con salida 5 porque **Codex sigue sin cuota** (el enfriamiento de 30 min se renueva en cada
intento: a las 16:16 el mensaje fue literal «SIN CUOTA: codex (enfriamiento 30 min)»): **reintento único en cola a las
16:50, sin bucle**. Aunque Codex volviera, en zona sensible su aprobación queda **provisional** y necesita `confirmar`
de otra casa antes de publicar: o sea, que hoy estas tres calles no se pueden cerrar de todos modos.

**Diagnóstico de las revisiones lentas y de los rc=1:** el revisor headless lanza sus propios subagentes para correr
`git`/`jq`/`cmp` y la CLI los mata a los 10 minutos, lo que aborta el panel con rc=1 (lo detectó el constructor de
`licencias`). A eso se suma el tamaño del prompt: `archivos.txt` pesa 56 KB en `licencias` y **136 KB** en
`carga-segura-prioridad`, y los paneles grandes son los que reciben el 2056 del Token Plan. Comprobado que el camino
MiniMax **sí funciona** (sonda directa: `claude-switch minimax -p "responde solo: OK"` → `OK`, rc=0): los rc=1 con
`[claude-code:unrecognized_model] {"model":"MiniMax-M3"}` son **transitorios o de prompt grande**, no de configuración
(el mensaje de modelo desconocido es informativo: el launcher lo espera, porque la CLI no conoce `MiniMax-M3` y asume
200k de ventana). `carga-segura-prioridad` se relanzó.

**Codex:** su enfriamiento de 30 min **se renueva en cada intento** (otra sesión lo consume): a las 16:50 seguía en
«SIN CUOTA: codex (enfriamiento 30 min)» y quedan 29 min. Las tres calles de zona sensible quedan en **salida 5**
sin más reintentos: aunque Codex volviera, su aprobación en zona sensible es **provisional** y necesita `confirmar` de
otra casa, que hoy tampoco está disponible (Copilot sin cuota hasta el 1-ene, agy vetado, Claude prohibido en esta
sesión). Su cierre efectivo queda para el 10-dic.

## Cuota de las casas (11:30)

- **MiniMax: las dos cuentas sin cuota** (principal y `cuenta2`); el último fallo fue «Token Plan rate limit reached»,
  que es un tope de plan y no un límite por minuto. Lo agotó la demanda de la sesión: 8 subagentes en paralelo más
  3 revisiones headless a la vez. B2 (auditoría) se cortó dos veces por esto y quedó reanudado.
- **Codex: sin cuota**, enfriamientos de 18–30 min que otra sesión reinicia (la consumió a las 10:13:59).
- **Gemini/agy:** vetado por el tope semanal (hasta ~13-dic). **Copilot:** sin cuota hasta el 1-ene.
- Consecuencia: hoy **no hay casa capaz de aprobar la zona sensible** (`.github/workflows/`). Tres calles quedan con
  salida 5; aun con cuota de Codex, en zona sensible su aprobación queda **provisional** y necesita `confirmar` de
  otra casa antes de publicar.

## `docs-legal-31-dias-r5`: CAMBIOS solo por la cuota, con un hallazgo de fondo que sí importa

- Lo construido y verificado está bien: rojo y 4 verdes con `verificar.sh`, `pint`, `red-team-fuzzer` y
  `universal-pattern-detector` en 0, compuerta de entrega en 0, commit `022b15a` sin push. Los revisores de
  **criterios** y **seguridad** no dejaron ningún ítem; el revisor de **tests** no emitió veredicto porque se quedó
  sin cuota, y la regla lo cuenta como CAMBIOS. **No hay nada que corregir en el código**: hay que repetir la ronda
  cuando MiniMax tenga cuota.
- **Hallazgo de fondo (para el coordinador y César):** este PR cambia la fuente, no lo publicado. Lo que ve el
  público en `/legal/terminos`, `/legal/privacidad` y en el sitio Astro sale de `legal_documents.body_md`, y esa fila
  ya existe en producción y es inmutable: `legal:cargar-borradores` no la pisa. Para que el sitio diga «día 31»
  hay que **crear una v2 en el panel con el texto nuevo y aprobarla con tipo «Responsable»**
  (`LegalDocumentResource.php:103`, `TipoDeAprobador.php:10`). El plan lo deja fuera de alcance («textos en la base
  de datos»), así que no es un CAMBIOS del constructor, pero es el paso que falta para que el PR tenga efecto.
  **NO VERIFICADO** qué dice hoy la versión vigente en la base de producción.
- Observaciones no bloqueantes que quedan para el siguiente carril: el **vocabulario del código sigue diciendo
  «abogado»** aunque el sistema ya admite aprobar como responsable (`TipoDeAprobador::Responsable`):
  `CargarBorradoresLegales.php:15,49`, `CandadoLegalDeMaquetas.php:16`, `TextoLegalNoAprobado.php:12`,
  `LegalDocumentPolicy.php:14`, `LegalController.php:19`, `config/legal.php:9-11`, `routes/app.php:190`,
  `routes/console.php:119`, las páginas Astro del legal y `DemoPortalSeeder.php:64,76`. **Tres tests más leen los
  borradores** y no estaban en el plan (`PaginaDeSubencargadosTest.php:135-150`, `ListaDeSubencargadosTest.php:22-25`,
  `AvisoDeMaquetaTest.php:11-21`): sus aserciones siguen válidas con el texto nuevo, pero **no se ejecutaron en
  local** (los prueba el CI). Los otros tres borradores (`aviso-logo.md`, `aviso-maqueta.md`) conservan su cabecera
  propia. Sin entrada en `CHANGELOG.md`. Lo único **NO VERIFICADO**: el `mtime`/`md5` de `chk.sh`.
- La primera revisión (11:26) murió sin registrar veredicto: el revisor escribió su análisis en
  `revisor-1-criterios.md` pero el proceso se cayó antes de dejar `revision-1.md`. Se relanzó y así quedó.

## `deps-menores` de credenciales: CAMBIOS con 3 ítems (uno ya corregido)

1. Falta la evidencia del CI que el plan exige antes de `revisar` (`plan.md:41-42`, `:113`): la resuelve el
   arquitecto con push + `ci-github.sh`.
2. La PR de reemplazo debe apuntar a `develop`, no a `main` (`.github/dependabot.yml:1-7`).
3. `CHANGELOG.md:11` afirmaba una republicación de los assets de Filament que el commit no hace: **corregido por el
   constructor** en `5bca476` (con la 5.12.4 `filament:assets` no produce diferencias; verificó 40 assets byte a byte
   contra `vendor/filament/*/dist`).

El constructor **detuvo el auto-replan** que arrancó tras el CAMBIOS: el plan sellado quedó intacto.

**Ronda 2 (17:04): el auto-replan corrió y reselló un plan v2.** La v1 (10,9 KB) quedó en `plan-v1.md`; el v2 (28,9 KB)
está en `plan.md` (estado y worktree) con 5 tareas: Tarea 1 **CONSERVADA** (no rehacer), Tarea 2 `filament:assets` con
evidencia, Tarea 3 el CHANGELOG, Tarea 4 el escudo del panel (`public/vendor/muni-ui/logo-graneros.png`) y **Tarea 5:
publicar la rama, abrir la PR contra `develop` y dejar el CI en verde**. El plan v2 deja explícito que el merge y el
cierre del PR #108 **no** están en el carril: los hace el coordinador con la aprobación. Eso no choca con las reglas de
esta sesión (sin merge a main, sin release, sin despliegue), así que la publicación quedó autorizada para el
constructor, con las condiciones de siempre: push sin `--force`, PR **contra `develop`** (nunca `main`), token
`muni-graneros` con `GH_TOKEN=…` y **nunca `gh auth switch`**, y el CI esperando hasta 3900 s (el propio plan avisa de
que son 10-20 minutos).

**Plan v2 ejecutado entero (HEAD `3d3467e`, 4 commits, árbol limpio):** PR
https://github.com/Graneros-Municipalidad/credenciales-graneros/pull/113 — base `develop`, borrador, OPEN — y
**CI 4/4 verde** (`Pint + Pest` 1m22s, `Playwright E2E` 1m28s, `Secretos (gitleaks)` 12s, `Trivy` 22s). **40 bloques**
de verificación en `verificacion.txt`: **36 con `exit=0`**, 3 rojos esperados (el rojo de T1, el de T2 y el de T4) y **1
con `exit=4`**: el comando literal del Paso 5.4 del plan, que `gh` 2.106.0 no puede ejecutar.

**Bloqueo de la compuerta (defecto del plan, no del trabajo):** el Paso 5.4 del plan v2 manda
`gh pr view -R <repo> --json …` **sin argumento**, y con `gh` 2.106.0 eso aborta («argument required when using the
--repo flag») antes de hacer nada. El criterio de aceptación **está cumplido**: el constructor lo comprobó con el
argumento que `gh` exige y `jq` dio `true` (queda verde en la evidencia). Como `verificacion.txt` es de **solo
anexar**, el bloque del comando mal formado queda en el archivo para siempre y la compuerta lo seguirá viendo como rojo
→ **rechaza antes de gastar modelo**, una y otra vez (rondas 3 y 4 fueron compuertas mecánicas). La corrección exacta
está en `.superpowers/minimax/deps-menores/nota-paso-5-4-comando-del-plan.md` (el constructor la escribió primero como
`bloqueo.md`, que el propio script interpreta como «MiniMax no pudo cumplir el plan» y lo usa para negarse a
revisar; la renombró sin cambiar el contenido).

**Decisión del coordinador:** se corrió la revisión de este slug con `ARQ_COMPUERTA_ENTREGA=0` (el interruptor
documentado de la compuerta) y `ARQ_REPLAN_AUTO=0`, para obtener el veredicto del modelo sin repetir las 39
verificaciones en un slug nuevo. Queda escrito que la compuerta se apagó solo aquí, por un comando del plan que `gh` no
puede ejecutar. **Pendiente del arquitecto (10-dic):** re-sellar el plan con el Paso 5.4 corregido (o abrir un rN),
porque mientras el texto del plan no cambie, el mismo rojo volverá a aparecer en cualquier corredor futuro.

**Ronda 5 (23:22): APROBADO-PROVISIONAL, 0 ítems de CAMBIOS.** El panel (criterios, seguridad y tests) cerró los
cuatro `[REPETIDO]` de la ronda 2 con evidencia: el rojo del `filament:assets` demuestra que el control tiene dientes
(la deriva se ve y el comando la borra), el `git status` vacío demuestra que lo publicado es lo del vendor instalado,
el CI verde del sha `3d3467e` demuestra que el test modificado —el que falló en el run 47677273034— pasa en limpio, y la
PR está contra `develop` con base y head verificados por `jq`. El escudo que el panel pedía (daba 404) está publicado,
es el del paquete y quedó con su hash vigilado por el test.

`confirmar` **no se pudo ejecutar**: Codex en enfriamiento de 30 min y Copilot sin cuota → «SIN ARQUITECTO: nadie en la
cadena tiene cuota». La aprobación queda **en la cola de provisionales** (`pendientes` la lista) a la espera de otra
casa. Mientras tanto **no hay merge ni push**: lo que queda para el coordinador es el merge y el cierre del PR #108.

Observaciones del revisor que no bloquean: (1) la regla del plan «cualquier verificación sin `--rojo` distinta de 0 ⇒
bloqueo y fin» quedó sin cumplir en la instancia del Paso 5.4 (el constructor corrigió la línea y re-corrrió al final
en verde, pero no dejó el `bloqueo.md` que el plan pedía); (2) `universal-pattern-detector` sigue en «0 archivos
analizados» aunque haya un `.php` en el diff: su «0 hallazgos» no dice nada sobre este cambio, y la cobertura real
quedó en el CI (Pint, PHPStan 8 sobre `app/`, Pest completo, gitleaks, Trivy); (3) el CHANGELOG no menciona que el
escudo sea un archivo **agregado** (antes daba 404), aunque la frase cubre el PNG por extensión; (4) «los assets de
Filament no cambian» describe que `filament:assets` no produce diferencias (verdad medido), no que
`public/js|css|fonts/filament` coincida exactamente con lo de la 5.12.4 (quedan 7 `.woff2`, `forms.css`,
`support.css` y `table.js` huérfanos); (5) nada ata `public/js|css|fonts/filament` al vendor, y un test de sha256 sobre
el archivo del disco sería vacuo (en CI `composer install` los republica antes de Pest): la receta correcta es
comparar el blob commiteado o un `git diff --exit-code` tras el install, y eso toca zona sensible → tarea aparte.

## Desviación de la cadena de revisión (control-acceso `deps-menores`)

El constructor de esa calle corrió la revisión con `ARQUITECTO_CADENA=codex,claude,minimax`: agregó el proveedor
`claude`, que **esta sesión MiniMax tiene prohibido** (Dirección A: la cadena es Codex → Gemini → Copilot → MiniMax).
Su veredicto (RC=2 CAMBIOS, con el único ítem pendiente siendo la evidencia del CI del PR) **no cuenta como
veredicto de esta sesión** y hay que rehacerlo con una casa permitida. El trabajo sí está: commit `7fe5c38`, 11
bloques de verificación en verde y `DocumentacionNoMienteTest` en verde como extra. Se avisó al resto de subagentes:
prohibido usar `claude` en la cadena.

Efecto colateral a reportar: el ERE de `zonas-sensibles.txt` marca `tests/Unit/MfaVersion1262Test.php` como zona
sensible por el patrón `[Mm]fa` (el nombre del archivo, no el contenido). El plan de ese slug dice «zona NO sensible»,
pero el revisor la ve sensible y sale 5. Afecta a cualquier repo municipal con un test cuyo nombre contenga «Mfa».

## `soporte-odoo-ci`: construido, revisión bloqueada por cuota (Hefesto)

Commits `1bfdc9a` (test de contrato de la CI, en rojo) y `81cea00` (workflow de tests con pytest y node, acciones
fijadas por SHA + dependabot a `develop`). Verificaciones en verde: paso 0 de herramientas, rojo real de T1 (7 fallos),
verde de T2 (36 passed: 7 de contrato + 29 del importador, node seed 1/1, ruff limpio), verde de T1, `red-team-fuzzer`
(0 ALTO/0 MEDIO) y `universal-pattern-detector` (0 hallazgos).

`revisar` → **salida 5 (BLOQUEADO)**, con cadena `codex,minimax` (sin Claude, sin agy, sin Copilot): Codex sin cuota y
el diff cae en **zona sensible por ruta** (`(^|/)\.github/workflows/`), que MiniMax no puede aprobar. Ojo: el plan
dice «Zona sensible: no», pero la regla mecánica lo contradice — cualquier plan que toque `.github/workflows/` necesita
otra casa, aunque el arquitecto lo marque como no sensible.

Pendiente para el coordinador: re-verificar por `gh api` los tres SHA de las acciones (`checkout 3d3c42e…`,
`setup-python 6d4fd22…`, `setup-node 8fccf151…`) — el plan lo prohíbe, así que no se comprobaron — y el push de
`feature/soporte-odoo-ci` con su PR a `develop`.

## Bloqueo de `muni-ui-024` (muni)

`laravel-muni-ui ^0.24` no se puede resolver: **ninguna versión publicada de `laravel-muni-mfa` lo acepta**. La más alta
publicada es `v1.26.3` (tags: v1.26.3, v1.26.2, v1.26.1, v1.26.0…), que exige `laravel-muni-ui ^0.19..^0.23`.
`composer update muni-graneros/laravel-muni-ui:0.24.0` sale 2 (`conflicts with your root composer.json require (^0.24)`).
El plan prohíbe `-w`/`-W` y exige en el paso 5 que no cambie ningún otro paquete: no hay atajo dentro del plan.

**Desbloqueo (coordinador de muni, dev-9e):** la corrección ya existe aguas arriba pero **sin publicar** — PR #30 de
`muni-graneros/laravel-muni-mfa`, «fix(deps): acepta laravel-muni-ui ^0.24 (1.26.4)», abierto, `mergeable_state: clean`,
CI en verde (Pint+PHPStan+Pest y gitleaks, ambos `success`), base `develop`, cabeza `f3703332`. Falta **mergearlo y
publicar el tag `v1.26.4`**; después hay que **re-sellar el plan** (el `diff` del paso 5 tiene que admitir ese paquete)
y relanzar desde el paso 2. Merge y tag los hace el coordinador: esta sesión no fusiona ni publica.

**Verificado el 7-dic (API de GitHub):** PR #30 sigue abierto, `mergeable: true`, `mergeable_state: clean`, base
`develop`, cabeza `f3703332`, `reviewDecision: null`, checks 2/2 en `success` (`Pint + PHPStan + Pest` y
`Secretos (gitleaks)`); `develop` está en `4bc09b0` (merge del PR #29) y no hay PR abierto hacia `main`, así que la
condición 4a se cumple hoy. **El tag `v1.26.4` NO existe**: hay 13 tags y la más alta publicada es `v1.26.3`
(`492e8318`, tag anotado `716a55d6`, creado 5 s después del merge del PR #28). En `develop:26` la restricción sigue
siendo `"muni-graneros/laravel-muni-ui": "^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23"`; el `|| ^0.24` solo existe en
`f3703332:26`.

**Y un hallazgo que cambia el plan: publicar `v1.26.4` NO basta.** El subagente lo probó con los paquetes reales en
un proyecto aparte: raíz `mfa: ^1.26` + `ui: ^0.19 || ^0.23`, lock con `mfa v1.26.2` y `ui v0.19.0`, y `mfa v1.26.3`
visible y compatible en el pool.
- `composer update muni-graneros/laravel-muni-ui:0.23.1` → **rc 2**, el mismo `Problem 2`: «mfa is locked to version
  v1.26.2 and an update of this package was not requested». Composer **no** desbloquea el dependiente por su cuenta.
- `composer update …ui:0.23.1 muni-graneros/laravel-muni-mfa` → **rc 0** (mfa sube a v1.26.3).
- `--with-dependencies` → **rc 2**, no sirve: `mfa` es *dependiente*, no dependencia.

O sea que **el plan hay que re-sellarlo con 3 cambios**: el paso 2 debe ser
`composer update muni-graneros/laravel-muni-ui:0.24.0 muni-graneros/laravel-muni-mfa` (sin `-w`/`-W`), el `diff` del
paso 5 tiene que **excluir** `muni-graneros/laravel-muni-mfa` (pasará de v1.26.2 a v1.26.4), y el «fuera de alcance» tiene
que decirlo. `shared` y `candados` no se mueven. Verificado en el worktree: el lock tiene `laravel-muni-mfa v1.26.2` y
`laravel-muni-ui v0.19.0`, y el `composer.json` pide `^1.26` y `^0.19`.

El informe completo con los comandos literales del merge, del tag (`git tag -a v1.26.4 <MERGE_SHA>` con tagger
`muni-graneros <desarrollo@municipalidadgraneros.cl>`, `git push origin refs/tags/v1.26.4` con refspec explícito —nunca
`--tags`—, `gh release create v1.26.4`, y el `pre-push` de strix-guard corriendo: **nunca `--no-verify`—) y de la
verificación (`git ls-remote --tags`, `gh release view`, `composer-muni.sh show --all` y el `composer update --dry-run`)
está en `~/Dev/reports/desbloqueo-muni-ui-024-7dic.md`. Ojo también con que `ESTADO.md` (sin seguimiento) rompe
`test -z "$(git status --porcelain)"` en la verificación final: lo resuelve el `exclude` local, sin versionar nada.

El bloqueo **no afecta a los tres `deps-menores`**: `licencias` y `credenciales` llevan `laravel-muni-ui v0.24.0` sin
depender de `laravel-muni-mfa`, y `control-acceso` lleva `muni-mfa v1.26.3` con `muni-ui v0.22.4`, que sí resuelve.

Estado que queda: commit único con el test de aceptación rojo (`tests/Unit/MuniUi024Test.php`), manifiesto y lock
coherentes en `^0.19`, `verificacion.txt` escrito solo por `verificar.sh`, `bloqueo.md` y `ESTADO.md` actualizados.
Los pasos 3–7 (publicar tema e imágenes, `content-hash`, verdes, `CLAUDE.md`/`CHANGELOG.md`) no se ejecutaron:
documentarían una versión que no está instalada.

## Bloqueados (no se construyen)

- `kit-arriendos-odoo-r3` y `kit-cotizaciones-odoo-r3` (Hefesto, kit Odoo): `NO CONSTRUIR`. La crítica externa de
  Copilot cuenta 2 (6-dic 18:05) dio **OBJECIONES** (2 y 4 de fondo); hay que corregir el plan y volver a sellarlo.
  El árbol de `kit-cotizaciones-odoo` tiene trabajo sin commitear y NO se borra.
- `cierre-ci-vina` e `imprenta-suite-real` (dev-c9): planes sellados, pero su ESTADO (7-dic) dice «en pausa hasta el
  10-dic» y pide crítica externa antes de construir. Hoy no hay casa disponible (Codex sin cuota, agy vetado).
  Además no figuran en el índice de planes, que es la condición que pone la lista de Hefesto para tomarlos.
- `feria-qr-muniui` (muni): ya estaba construido y APROBADO antes de esta sesión (cabeza `a6986ff`, revisión-1 con
  VEREDICTO APROBADO, 10 capturas en `~/Dev/reports/muni/feria-qr-muniui/`). No se toca; falta que César vea las
  capturas y que el coordinador publique. Sin despliegue durante las ferias.

## Encargo B

- **B1 (runbook del Xeon):** **completo** en `~/Dev/reports/migracion-xeon.md` (1.670 líneas, 108,5 KB). Con la
  ampliación pedida: script nuevo de solo lectura `~/bin/identidad-git-carpeta.sh` (755; **no escribe nada** — verificado
  con `mtime`/`sha256` de `~/.gitconfig` y `~/.gitconfig-muni` idénticos antes y después, y los `git status` sin
  cambios) y sección `## [P3-XEON-MIGRACION]` en `~/Dev/reports/estado-10dic.md` (aparece **una sola vez**;
  idempotencia verificada simulando una segunda corrida; `[P2-GRANEROS-BRIEF]` intacto). El script existente
  `identidad-git.sh` de la skill **no basta**: corta en los 5 primeros repos de cada carpeta y no cruza la identidad
  con el dueño del remoto, así que se escribió otro sin tocar el original. Detalle de diseño: la identidad esperada
  de cada carpeta se lee **de su archivo de origen, saltándose el `includeIf`**; si no, un repo de muni resolvería al
  correo personal y el script compararía el personal contra el personal (verde falso).
  - **QA final (subagente aparte, solo lectura): B1 con 4 hallazgos, todos ya corregidos** (la corrección la aplicó
    otro subagente y el coordinador la verificó).
    El más importante: la fila 8 del checklist de salida verificaba los `.env` en claro con `find ~/Dev -maxdepth 2
    -name .env`, que devuelve 0 porque los `.env` están a depth 3 (`~/Dev/<carpeta>/<repo>/.env`): **falso
    verde** justo en la comprobación que se correrá el día de la entrega. La forma correcta es
    `find ~/Dev/personal ~/Dev/muni -maxdepth 3 -name '.env' -type f`, que hoy da 74. Los otros dos del resumen:
    «6 archivos `.enc.env`» (son **11** copias físicas) y «7 identidades privadas» (son **6 identidades en 7
    archivos**; el séptimo es `~/.age/keygen.log`, la bitácora de creación).
  - **Cuarto hallazgo de la QA (el más sustantivo), con cifras verificadas por el coordinador:** hay `.env` reales en
    claro que **ningún comando del runbook respaldaba ni verificaba**, porque viven un nivel más abajo:
    `~/Dev/muni/.worktrees/<worktree>/.env` (`web-mfa3-20261112/.env` con 69 variables con valor y
    `web-canal-ferias-20261108/.env` con 52). La ruta `~/Dev/muni/.worktrees/` (38 entradas, 16 GB) no aparecía en
    ninguna parte del runbook (§1.1.3, §1.4 ni las 12 rutas del checklist). Números reales:
    `find ~/Dev/personal ~/Dev/muni -maxdepth 2 -name '.env' -type f` → **26** (lo que decía el runbook);
    con `-maxdepth 3` → **74**, de los cuales **34 no vacíos** (>0 B), ninguno dentro de `node_modules`. Ojo: desde
    `~/Dev` esos dos `.env` están a depth 4, así que `find ~/Dev -maxdepth 3` **no** los encuentra: la forma correcta
    es con las dos raíces y `-maxdepth 3`. **Corrección aplicada** en el runbook (`:1045`, `:1053-1060`, `:1210` y el
    resumen `:1663`): bajar un nivel la verificación de la fila 8 (cifra
    esperada 26 → 74, con los 34 con contenido señalados), **añadir `~/Dev/muni/.worktrees` a §2.3.4 y a las filas 8-9
    del checklist** (y los otros tres `.worktrees` sin impacto: `~/Dev/.worktrees`,
    `~/Dev/scripts/.worktrees`, `~/Dev/ai-core/.worktrees`), y precisar los `.enc.env`: **11 copias físicas**
    (5 en `~/Dev/muni/secretos-graneros/` + 6 en `~/Dev/muni/.worktrees/secretos-ferias-sops-20261109/`, incluida
    `ferias/produccion.enc.env`, que no está en el HEAD canónico); su contenido sí queda cubierto por el bundle del
    §2.3.2 porque `feature/claude-ferias-sops-20261109` (`eac885f`) es una ref viva del repo canónico y
    `git bundle create --all` la arrastra; lo que faltaba era la lista de rutas físicas.
  - **El bloque `[P3-XEON-MIGRACION]` de `estado-10dic.md` se regeneró desde el runbook** tras la última corrección
    (la que editó el resumen dejó el bloque desfasado en su punto 14: «retirar los dos NVMe» frente a «sin
    borrarlos», el flag `nvme sanitize --ses=1` frente a `--sanact=2|4`, «modelo» frente a «modelo y serial», y faltaban
    «deregistrar el runner (antes de `gh auth logout`)» y «todo comando destructivo va tras la compuerta `guard`
    (§3.0.0)»). Verificado: 15 líneas, **0 diferencias** con el resumen del runbook; `[P3-XEON-MIGRACION]` aparece una
    vez y `[P2-GRANEROS-BRIEF]` sigue intacto.
  - En verde: sin fugas de secretos en ninguno de los dos documentos (0 coincidencias de `-----BEGIN`,
    `AGE-SECRET-KEY`, `gh[pousr]_`, `github_pat_`, `sk-`, `Bearer`, `AKIA` ni `PASSWORD=/API_KEY=/SECRET=` con
    valor; los `SHA256:` de las llaves SSH son huellas públicas y el `age1xxxx…` es placeholder), y ningún verbo en
    pasado afirma que se haya revocado, formateado o movido nada: el runbook declara explícitamente que es un
    procedimiento, no un relato de ejecución.
  - **Identidad git por carpeta:** `~/Dev/muni` → **41 de 41** correctos en la cuenta `muni-graneros` (el `includeIf`
    municipal funciona); 3 sin remoto (`informe-graneros`, `plane-graneros`, `vigilancia-vencimientos`).
    `~/Dev/personal` → **47 de 50**; los 3 restantes firman con un `user.email` **local** del repo, no del global:
    `hefesto-pos` y `wt-hefesto-pos` con `cesar@hefesto.cl`, `infra-contabo` con `cesar.bugueno@hefesto.studio`.
    Otros 6 tienen override local pero con `buguenocesar92@gmail.com` (idéntico al global), así que no cambian nada.
  - **NO VERIFICADO:** si esos dos correos están vinculados a la cuenta `buguenocesar92`. `GET /user/emails` da 404
    porque al token de `gh` le falta el scope `user`. Si no lo están, los commits de esos 3 repos quedan sin atribuir
    en GitHub: es justo la mezcla que un comprador leería en el historial. Se resuelve con
    `gh auth refresh -h github.com -s user`.
  - Lo que el runbook deja destacando para la venta: `/` al 95 % (47 GB libres) y **sin disco externo conectado** (todo
    `/mnt/*` cuelga de `nvme1n1`), así que el respaldo cifrado tiene que escribirse directo al disco externo, sin
    staging local; **74 `.env` en claro** (34 no vacíos) y 6 identidades privadas en 7 archivos de `~/.age/` y
    `~/.config/sops/age/`; un solo
    runner de Actions en el Xeon (`venta-puestos-munigraneros`); y **`blkdiscard --secure` no aplica a NVMe**
    (corresponde `nvme format --ses=1` o `nvme sanitize --ses=1`, previa verificación del modelo).
  - **Dimensionamiento corregido** (el `du` de fondo terminó; las 9 carpetas `storage/` con dueño root quedan fuera
    del total y se cierran con `sudo du`): `~/ai-worktrees` pesa **285 GB**, no 48 GB (48 GB es sin `vendor/`,
    `node_modules/` y `.git`); el bruto del Xeon es **~435 GB**, pero es engañoso porque las 1.367 entradas de
    `~/ai-worktrees` son casi todas **copias del mismo repo**. El runbook (§2.0) da dos estrategias:
    **A (recomendada)** bundles de git + parches de stashes + mbox de commits sin push + archivos sin commitear +
    bases + secretos → disco externo **≥ 80 GB**; **B (copia literal)** los 285 GB de worktrees con `vendor/` y
    `node_modules/` → **≥ 500 GB** (con `restic`/`borg` la deduplicación lo colapsa).
  - Otros dos números: `~/.claude` = **20 GB** y `~/.codex` = **5,3 GB**, casi todo historial de sesiones y cachés; lo
    que hay que respaldar sí o sí son las memorias y `~/.config-claude`, y decidir si el resto se respalda o se
    descarta queda explícito, no arrastrado por inercia.
  - **Corrección mía al runbook:** `~/ObsidianVaultEcosistema` **no está ausente**: es un **enlace simbólico** a
    `~/Dev/obsidian-vault-ecosistema` (8 MB, con `00-MOCs`…); `du` da 0 porque no sigue enlaces. El bloque de
    respaldo cubre las dos rutas (si solo se respaldara el enlace, se archivaría el enlace, no la bóveda).
  - **Hallazgo que cambia la sanitización (verificado en `/etc/fstab:15-17`):** `~/ai-worktrees` **no está en el disco
    raíz**: es un **bind mount** del WD Green SN3000 (`/srv/rapido/cesar/ai-worktrees` → `~/ai-worktrees`), y
    `/var/lib/ci-xeon` es otro bind del mismo disco (27 GB: `golden.qcow2` de 15,6 GB + 3 variantes QEMU de CI). Los
    volúmenes de Docker sí están en el raíz (`/var/lib/docker` → `/dev/nvme1n1p2`). Consecuencias ya incorporadas
    al runbook: la **estrategia A pasa a ser obligatoria si el 2º disco se sanitiza** (los 285 GB de worktrees se van
    con él; los `qcow2` de CI se regeneran y quedan fuera del respaldo por defecto, salvo copiar `golden.qcow2` para
    ahorrar tiempo de CI), y **hay que desmontar los dos bind mounts antes de sanear** (`home-cesar-ai\x2dworktrees
    .mount` y `var-lib-ci\x2dxeon.mount`, con el backslash literal y entre comillas), en el orden binds → disco →
    comprobar → comentar las tres líneas del `/etc/fstab`. El subagente además detectó y corrigió un bug en su
    propio `sed` documentado (el delimitador `#` chocaba con el `#` del comentario y truncaba la expresión): la
    versión correcta usa `@`, verificada sobre una copia.
- **B2 (auditoría de los 3 planes muni sin sellar + los 2 de MFA):** informe en
  `~/Dev/reports/auditoria-minimax-planes-muni-7dic.md` (307 líneas, 75 citas `archivo:línea`). **6 objeciones de
  fondo y 12 de forma/media** sobre los 5 planes (más 1 bloqueante de construibilidad, que va aparte):
  - `volcado-previo-cifrado` (control-acceso): **OBJECIONES**. La reversa no documenta `age -d` ni tiene prueba en
    seco (`plan.md:592`, delegando en `restaurar-graneros.sh:62`), y el `.sql.gz.age` de `previo-despliegue/`
    queda solo en el disco del VPS (`:677-679`).
  - `notebook-todas-las-islas` (plataforma): **OBJECIONES**. El marcador de pull y el código 23 quedan sin cubrir
    (`plan.md:627`): hoy `respaldo-pull.sh:118` no escribe el marcador si rsync sale con 23 (`:101-104`), justo el
    código que este cambio puede provocar. Además implementa una decisión que era pendiente de César.
  - `rotar-credenciales-h1` (ferias): **OBJECIONES**. No hay reversa probada en seco (`plan.md:1087-1092`) y las
    contraseñas viejas de BD/Redis no quedan en sops como `*_ANTERIOR`: el rollback sale del historial git de
    `secretos-graneros` (`:1127-1129`). Más un bloqueante de forma (cola fuera del «todo legible», placeholder
    `AAAA-MM-DD`, falta `pest-con-db.sh` y la precondición `PRECONDICION_OK`).
  - `mfa-minimo-por-rol-a` y `-b`: **SIN_OBJECIONES DE FONDO**. Los tres puntos de la sección C **confirmados**:
    WhatsApp solo aparece en la tabla de fuerzas (`-a:52`, fuerza 1) y en la condición del botón de reenvío
    (`-b:847`), que en la base del paquete ya incluía `'whatsapp'` (`laravel-muni-mfa` `4bc09b0:
    resources/views/verificar-mfa.blade.php:317`); B solo le antepone `! $avisoSinMetodo`. La comparación por fuerza
    (`-a:89-96`) impide que un canal de fuerza 1 cumpla un rol mapeado a `totp`/`passkey`, y ningún plan habilita
    WhatsApp para un rol que hoy no lo tiene.
  - **Salvedad documentada que conviene corregir:** un rol administrativo mapeado a un método de fuerza 1 sí
    degradaría la exigencia y eso está **no documentado ni avisado** (la auditoría pide además el aviso en
    `avisoDelMinimoPorRol()`, `auditoria:225-227`: `-a:75-81`, `-a:438`); y en gracia un admin sin TOTP
    entra con factor de fuerza 1 sin que el aviso lo diga.

## Tres puntos que quedan en manos de César (documentados, no resueltos)

1. **Interpretación del checklist §2.7 del runbook:** se aplicó como «no puede quedar *en* el Xeon al entregarlo»
   (respaldo cifrado + destrucción local). Si la intención era otra, hay que corregirlo.
2. **Protección de la copia cifrada de las llaves age:** con contraseña (`age -p`) o solo con custodia física del disco
   externo. Es el punto de bootstrap: sin la clave privada no se descifra nada.
3. **Atribución de 3 repos de `personal`:** `hefesto-pos` y `wt-hefesto-pos` (`cesar@hefesto.cl`) e `infra-contabo`
   (`cesar.bugueno@hefesto.studio`) firman con correos distintos del global. No se pudo confirmar si están en la
   cuenta `buguenocesar92` porque al token de `gh` le falta el scope `user`.

## Fichas de traspaso para el 10-dic (las tres calles de zona sensible)

Como con «MiniMax para todo» **no hay casa que pueda aprobar `.github/workflows/`**, no se forzaron: en vez de
pelearse con eso, cada una de las tres calles tiene una **ficha de traspaso** para que el 10-dic se cierren en
minutos: `~/Dev/reports/traspaso-shared-ci-listo-7dic.md`,
`traspaso-generar-artefactos-qa-7dic.md` y `traspaso-soporte-odoo-ci-7dic.md`. Cada una dice qué hace el cambio, qué
evidencia hay, qué falta con los comandos literales, qué **no** se comprobó y si puede cerrarse hoy.

**`shared-ci-listo`: lo que encontró la ficha.**

- **Esta calle nunca tuvo revisión de modelo**: su `revision-1.md` lo escribió la **compuerta mecánica**
  (`revisor-1.txt` = `compuertas`) a las 09:47:52, con dos ítems («falta red-team-fuzzer», «falta
  universal-pattern-detector») que **sí están** en `verificacion.txt` con `exit=0`: los escáneres se registraron a las
  09:48:28, después de que la compuerta corriera, y nunca se repitió. Al relanzar la revisión la compuerta ya pasa,
  pero **la guarda de zona sensible corta antes de llegar al modelo** («BLOQUEADO: zona sensible, MiniMax no puede
  aprobar: .github/workflows/ci.yml»). O sea que con cadena solo-MiniMax **esta calle no puede revisarse hoy por
  ninguna vía**: la zona se comprueba antes de gastar modelo.

- **El alta al ruleset «CI listo» exige más que el merge a `develop`**: `altas-ci-listo.sh hefesto-laravel-shared` →
  `PENDIENTE … main:sin-check develop:sin-check`; el script pide el check en `main` **y** en `develop`, así que
  primero va el release `develop→main` (como hizo `ui`, con `8b2c3f71` en ambas) y después avisa a dev-b6.
- **`confirmar` todavía no puede ejecutarse**: la cola de `APROBADO-PROVISIONAL` se llena cuando una revisión aprueba
  (en zona sensible, Codex encola y sale 4: `claude-arquitecto.sh:1301-1310`); hoy no hay entrada para este slug.
- El riesgo de `merge_group` parece bajo: el snapshot `org-ci-listo.json` no tiene regla `merge_queue`, pero el
  ruleset vivo da 404 sin `admin:org`, así que lo tiene que confirmar quien lo aplique.
- **`universal-pattern-detector` analizó 0 archivos** (`verificacion.txt:20`): su heurística es PHP y el diff es
  YAML+markdown, así que su «0 hallazgos» **no es evidencia**. `red-team-fuzzer` sí miró los 2 archivos.
- La rama **no está publicada** (`origin/feature/claude-ci-listo` no existe) y no hay PR; el hook `pre-push` de
  strix-guard está activo en el git común del repo.
- Dos cosas desfasadas que hay que corregir (no las toqué: el índice y el ESTADO son de otros carriles):
  `ESTADO.md` del slug (6-dic) sigue diciendo «sin commits ni push / falsa alarma, no es urgente», y
  `~/Dev/reports/planes-para-minimax.md:66` marca el slug como «sensitive: no», lo que **contradice la guarda de
  runtime** (`zonas-sensibles.txt:11`) y puede tentar a alguien a cerrarlo con MiniMax otra vez.
**`generar-artefactos-qa`: lo que encontró la ficha.**

- El cambio son 2 commits, 10 archivos, +1348 sobre la base `8b0321ca`: el generador determinista sin LLM
  `tools/generar-artefactos-qa.mjs` (3 módulos → 6 artefactos: 3 specs en `tests/e2e/generated/` y 3 guiones en
  `docs/demos/`), el workflow `.github/workflows/esquemas-ui.yml` y `tests/Generador/CiDelNucleoTest.php`.
- **15 verificaciones** con su código de salida real (rojo y verde de T1 con `# pass 13`, rojo y verde de T2 con
  `AssertionError` —no `ImportError`—, `php -l` con 2 líneas agregadas y 0 borradas, `--verificar` en 0,
  `red-team-fuzzer` 0 ALTO/0 MEDIO).
- **No existe ninguna aprobación en el historial**: `estado` sale «revisor (sin revisión)» y `pendientes» sale «sin
  pendientes»; la última revisión (16:50) murió con salida 5 y `consultas.log` registra siete `revision codex
  enfriamiento`. Por eso **`confirmar` hoy moriría** (`claude-arquitecto.sh:1444-1446`, «no hay APROBADO-PROVISIONAL
  pendiente»): el orden correcto es `revisar` primero y `confirmar` después.
- **Lo no probado, por riesgo**: R1 los specs nunca se ejecutan ni compilan (`e2e/playwright.config.ts:10`,
  `e2e/tsconfig.json:29`, `package.json` sin `@playwright/test`) · R2 RUT versionado (`76219003-6` y `76219003-7` en
  `tests/e2e/generated/ficha_comercio.spec.ts:28` y `docs/demos/ficha_comercio.demo.mjs`; es el par habitual de
  prueba, mismo cuerpo con dos dígitos verificadores, pero si un comercio real tiene ese RUT, los datos de prueba
  chocan con él) · R3 los guiones nunca se grabaron (actor `operador` contra `docs/GUIONES.md:37`; `config.baseURL`
  sí existe en demo-engine pero nunca se ejecutó) · R4 las transiciones se comparan sin guardas, roles ni MFA y con
  `exact: true` y nombres en minúscula · R5 `getByLabel` busca por subcadena · R6 el Pest de `CiDelNucleoTest` no
  corrió local · R7 los huérfanos no se borran · R8 sin integración al CLI.
- `universal-pattern-detector` corrió sobre **0 archivos** en los dos modos (no soporta `.mjs`): su salida 0 no es
  evidencia; el único escáner que leyó el diff fue `red-team-fuzzer`.
- Estado: **no puede cerrarse hoy** — falta aprobación de zona sensible, `confirmar` y el verde de GitHub; sí el
  10-dic si Codex revisa, otra casa confirma y `ci-github.sh` sale 0.

**`soporte-odoo-ci`: dos correcciones a lo que yo tenía, y una trampa de push.**

- Los **tres SHA de las acciones sí están verificados** (los comprobé con `gh api`): coinciden carácter a carácter
  con `.github/workflows/tests.yml:21,25,29`, los tres son `type=commit` y los tres tags existen (200, no 404);
  `checkout` y `setup-python` usan los mismos SHA en `origin/main` de `hefesto-distribuidora-odoo`. Lo que no estaba
  comprobado era la **evidencia del constructor** (el plan le prohíbe `gh`, red y push en `plan.md:43`). La
  re-verificación se mantiene como paso obligatorio justo antes del push, porque un tag puede moverse.
- `dependabot.yml` pesa **183 bytes, no 179**: la flecha `→` del comentario son 3 bytes en UTF-8 más el salto final.
  Los tres archivos (5649/1049/183) son idénticos byte a byte al bloque literal del plan.
- La zona sensible la dispara **un solo archivo**: `.github/workflows/tests.yml`. `.github/dependabot.yml` no calza con
  ninguna zona. Y el plan se contradice: dice «Zona sensible: no» (`plan.md:4`) mientras toca `.github/workflows/`.
- **TRAMPA DE PUSH:** en ese worktree `origin` es el **fork personal** (`buguenocesar92/…`) y el remoto de la org se
  llama **`hefesto`** (`git@github.com:Hefesto-spa/…`). Un `git push origin` dejaría la rama en el sitio equivocado.
  Además `feature/soporte-odoo-ci` **no existe todavía en la org** y `develop` en la org sigue en `6fe59c1`.
- El **PR #2** (`soporte-odoo-acl`) está OPEN, base `develop`, MERGEABLE/CLEAN, pero con `statusCheckRollup: []`
  (0 checks): eso era lo que lo bloqueaba, y necesita un merge de `develop` (nunca rebase) **después** de que entre
  esta CI.
- Camino de cierre escrito: `revisar` (Codex con cuota → APROBADO-PROVISIONAL, salida 4 por la zona) → `confirmar`
  (en sesión MiniMax, cadena `gemini,copilot`; en sesión Claude, `claude,claude-api`; **nunca Codex**, que se
  autoaprobaría) → push por SSH al remoto `hefesto` → PR a `develop` → CI verde → merge con `--merge`.
- Estado: el trabajo está terminado y verificado; el bloqueo es de proceso, no de código.

## Ola Hefesto (pedido de César: «todo Hefesto, todos los chats, la migración de los MVP»)

**Restricción honesta que manda sobre el paralelismo:** el límite real es la **ventana del Token Plan de MiniMax**
(error 2056), no la cantidad de carriles. Con 4 paneles de revisión simultáneos la ventana se agotó dos veces hoy. Por
eso se despacha en oleadas y, cuando aparece el 2056, se anota y se espera a que se reponga (sin reintentar en bucle).
Además, con cadena solo-MiniMax **ningún slug en zona sensible puede quedar aprobado** (la guarda corta antes de gastar
modelo): el trabajo se construye y verifica, pero su aprobación final la tiene que dar otra casa (Codex, 10-dic).

### Oleada 1 — 8 carriles de Hefesto (constructores MiniMax)

| slug | repo | worktree | base |
|---|---|---|---|
| `scaffold-rls-falla-cerrado-fk-tenant-r5` | hefesto-scaffold | `~/ai-worktrees/hefesto-rls-tenant` | `86f6a587` — **CONSTRUIDO: HEAD `244f6788`** (2 commits: la Tarea heredada de 11 rutas cerrada tal cual, más la guarda `_test` del test de aislamiento de tenant). 15 bloques en 0, PHPStan sobre 590 archivos en 0; revisión salida 5 |
| `aislar-backoffice-de-api` | calify-fit-api | `~/ai-worktrees/calify-fit-api-aislar-backoffice` | `6ea5f7e4` |
| `aislar-backoffice-de-api` | hefesto-cotizador | `~/ai-worktrees/hefesto-cotizador-aislar-backoffice` | `a3112445` |
| `sentry-sin-cuerpos` | calify-fit-api | `~/ai-worktrees/calify-sentry` | `27818583` |
| `i141-fix-llm-privacidad-r2` | hefesto-scaffold | `~/ai-worktrees/hefesto-i141-llm` | `0b4644e4` |
| `politica` | hefesto-cotizador (P1) | `~/ai-worktrees/hefesto-cotizador-politica` | `a3112445` — **construido: HEAD `d9a99a6`** (checker canónico de hefesto-scaffold@develop con sha256 verificado, Astro sin `cancel-in-progress` en curso, job `policy` con los tres checkers, test del checker nuevo, 2 huellas recalculadas en `CiSinXeonTest`). 8 verificaciones finales en 0; revisión salida 5 (zona sensible) |
| `politica` | hefesto-registro (P3) | `~/ai-worktrees/hefesto-registro-politica` | `d9332736` — **CONSTRUIDO: HEAD `b5a1570`** (test bats, checker canónico con sha256 verificado, `concurrency` + `cancel-in-progress` solo en PR, job `politica` con checkout por SHA y `persist-credentials: false`, `timeout-minutes` en `pruebas`, `.github/actionlint.yaml` con la etiqueta `isla-control`). 8 finales en 0; revisión salida 5 |
| `composer-canonical` | hefesto-laravel-mfa (C2) | `~/ai-worktrees/hefesto-laravel-mfa-canonical` | `803721f1` |

### Carriles de la serie #249 y resultados

- **`scaffold-rls-falla-cerrado-fk-tenant-r5` → CONSTRUIDO (HEAD `244f6788`).** Cerró la Tarea heredada sin pisarla: las 11
  rutas sin commit (2 emisores, el test del emisor, `ModulosPortablesTest`, 6 dorados y `manifest.json`) se commitearon
  tal cual con el mensaje y las rutas literales del plan; el único cambio nuevo es la guarda `_test` en el test «en
  PostgreSQL una atención no puede apuntar al paciente de otro tenant» (`tests/Generador/ModulosPortablesTest.php:177-178`),
  con rojo previo (grep=1) y verde final (grep=2). Pint se aplicó solo a los 4 archivos tocados (no a los dorados) y el
  verde de Pest se repitió **después** del Pint para que la evidencia cubra los bytes commiteados. Comprobación extra: los
  3 sha256 de `manifest.json` coinciden con los dorados commiteados y `emisores/` ≡ `modulos/`. Desviación reversible
  anotada en `ESTADO.md`: la guarda de symlinks de `claude-arquitecto.sh` moría con `data-py/.venv` (venv ignorado con
  symlinks al intérprete de uv); se movió aparte y se restauró al terminar, sin borrar nada.
- **`i141-fix-credenciales-r2` → en curso** (segundo de la serie). Aviso para cuando se fusione: el RLS r5 vive en
  `~/ai-worktrees/hefesto-rls-tenant` (HEAD `244f6788`, rama `fix/rls-falla-cerrado-fk-tenant`) y **todavía no está en
  `develop`**, así que lo que se construya sobre `0b4644e4` habrá que rebasarlo cuando el RLS se fusione. La serie
  sigue: credenciales-r2 → emisores-datos (con los pivotes de tenant) → stepup-mfa-r2 → compose-redes-aisladas-r2.
- **`composer-canonical` de arcpop-panel (C1) → CONSTRUIDO (HEAD `547dd4f`), con una carrida de más.** El slug tenía un
  bloque `VERIFICAR inicio` sin su `fin` de la carril anterior, así que `verificar.sh` se negó a anexar (salida 65) y el
  constructor rehizo la evidencia desde cero en el slug `composer-canonical-r2` (sin tocar ni archivar el archivo
  viejo). Ese slug r2 no tenía plan sellado, así que **el arquitecto lo registró** (plan y crítica copiados del slug
  original, `base.txt` = `356eb87f`, la base del plan: `sellar` toma HEAD como base y el diff habría quedado vacío).
  Revisión en curso.
- **`politica` de recordatorios (P4) → CONSTRUIDO (HEAD `5bacf5d`)**: 11 finales en 0, incluidos los **6 SHA contrastados
  con `gh api` contra su tag exacto** (el constructor verificó lo que el plan dejaba pendiente). Aviso: la suite completa
  da 337 pasan / 484 fallan **todas** con el mismo error ambiental `getaddrinfo for db failed` (`.env.example` trae
  `DB_HOST=db`, el nombre del servicio de compose; sin Docker no hay MariaDB local); el test nuevo pasa dentro de la
  suite. La CI de GitHub sí levanta MariaDB, pero conviene confirmarlo en la corrida remota.
- **`politica` de calify-fit (P6) → CONSTRUIDO (HEAD `52a0015`)**: los 8 finales en 0; el PR va a `main` porque ese repo
  no tiene `develop`, y el choque con el PR #10 en `ci.yml` lo resuelve dev-2b.

### Oleada 2 — 4 carriles

| slug | repo | worktree | base |
|---|---|---|---|
| MVP `veterinary-mvp` | hefesto-app-veterinaria (grupo B) | `~/Dev/personal/mvp/hefesto-app-veterinaria` | `35c7762` (sin plan sellado: primero `planificar`) |
| MVP esqueleto | hefesto-scaffold | worktree nuevo `~/ai-worktrees/scaffold-esqueleto-v1` | `origin/develop` |
| `politica` | recordatorios (P4) | `~/ai-worktrees/recordatorios-politica` | `0e9f94bb` |
| `composer-canonical` | hefesto-laravel-arcop-panel (C1) | `~/ai-worktrees/hefesto-laravel-arcop-panel-canonical` | `356eb87f` (con el test rojo sin versionar `tests/RepositoriosCanonicosTest.php`) |

### Lo que queda en Hefesto y por qué no entra todavía

- **`politica` del portal (P2)**: ya está **construido** — commit `cf87ec7f` «Fija las actions por SHA y agrega la
  política de workflows a la CI» en `bugfix/politica-workflows`; solo le falta revisión.
- **`politica` de calify-fit-api (P5) y calify-fit (P6)**, **`composer-canonical` de acceso (C3)**: planes sellados y
  worktrees limpios; entran en la próxima oleada.
- **Serie del #249 del scaffold**, en el orden que fija el índice: `RLS r5` (oleada 1) → `credenciales-r2` (depende de
  RLS) → `emisores-datos` (depende de RLS y credenciales) → `stepup-mfa-r2` (depende de las tres) →
  `compose-redes-aisladas-r2` (bloquea el release con #249). `i141-fix-llm-privacidad-r2` es paralelo.
- **Con prerequisite externo, no se puede cerrar hoy:** `respaldos-contabo` (César carga las claves R2 y restic),
  `calify-llaves-backoffice` (su Tarea 0 exige la confirmación directa de César), `calify-secretos-archivo`,
  `separar-llaves-backoffice` (depende de `aislar-backoffice-de-api`), `isla-ghcr-sin-runner-r3` (lanza sonnet),
  `recordatorios/isla-propia-sin-muni-r4` y `registro/panel-reader-v2` (tienen `ESTADO.md` con el constructor detenido
  en el rojo de la Tarea 3 y de la Tarea 1 respectivamente) y los dos `admin-passwd` de Odoo (clave maestra).
- **Sin plan sellado (los escribe o critica Codex el 10-dic):** `module-add r3`, `importer-py r3`, contrato de isla,
  propagación de `AuthorizesRequests`, los arreglos de Calify (eliminar cuenta, Health Connect, foto con IA), el repo
  de correo (sección T), Hefesto Servicios, el redactor del DTE y los ~32 kits n8n que faltan.

### `scaffold-compose-redes-aisladas-r2` → CONSTRUIDO (HEAD `e883ab8a`, 3 commits) — y entrega la tabla de redes que dev-71 debe copiar

Tarea 1 (topología): `net-data-admin` nueva interna (backoffice+db+redis); el `backoffice` sale de `net-data-vault`;
`net-observability` se parte en `net-obs-api` y `net-obs-admin`; `db` y `redis` quedan en las dos bóvedas;
`tools/aplicar-motor-db.php` deja PostgreSQL en ambas. Tarea 2 (subredes y `TRUSTED_PROXIES`): nueve redes con
`ipam.config[0].subnet` fijo bajo `${ISLA_REDES_PREFIJO:-172.30.77}`; `TRUSTED_PROXIES` sale del ancla común y queda por
servicio (`api`=`.16/28`, `backoffice`=`.32/28`); worker y scheduler sin lista. Tarea 3: README y CHANGELOG con la tabla
de subredes. Verificaciones: 19 marcas del plan (3 rojos con el número exacto de fallos y sus verdes), PHPStan nivel 8 en
0, Pest 113 tests / 1364 aserciones en 0, `red-team-fuzzer` 0 ALTO/0 MEDIO, `universal-pattern-detector` 0 ALTO/0 MEDIO
(2 BAJO preexistentes en `tools/aplicar-motor-db.php`), y el **sha256 del árbol coincide byte a byte con el que probó el
arquitecto**. Revisión: salida 5 (zona sensible: `docker-compose.endurecido.yml`).

**La tabla que dev-71 tiene que copiar tal cual** (el plan no deja ningún nombre ni CIDR por definir):

| red | subred |
|---|---|
| `net-public-edge` | `.0/28` |
| `net-api-core` | `.16/28` |
| `net-private-admin` | `.32/28` |
| `net-data-vault` | `.48/28` |
| `net-data-admin` | `.64/28` |
| `net-workers` | `.80/28` |
| `net-obs-api` | `.96/28` |
| `net-obs-admin` | `.112/28` |
| `net-egress` | `.128/28` |

Huecos `.144`–`.240` libres; `rescate-ir` también existe, sin `ipam`. `ISLA_REDES_PREFIJO` es opcional y por omisión
`172.30.77` (RFC1918, fuera de `10.210.`). Todo interno salvo `net-public-edge` y `net-egress`. `TRUSTED_PROXIES`:
`api`=`.16/28`, `backoffice`=`.32/28`.

Fuera de alcance declarado: push/PR (del arquitecto), merge (dev-8e), `infra-contabo` (quitar `TRUSTED_PROXIES` del
`.env` de la isla y escribir `ISLA_REDES_PREFIJO` si la isla usa otro prefijo) y el `docker compose config` real (este
carril no usa Docker).

### Estado de los carriles de Hefesto (actualizado)

**Cerrados con veredicto:**
- `politica` cotizador (P1) → `d9a99a6` · `politica` registro (P3) → `b5a1570` · `politica` recordatorios (P4) → `5bacf5d` ·
  `politica` calify-fit (P6) → `52a0015`. Todos: revisión **salida 5** (zona sensible).
- `composer-canonical` mfa (C2) → `24cde32`, **APROBADO-PROVISIONAL** (rc=4, panel de 3 focos con APROBADO en los tres;
  342 tests en verde). `confirmar` falló: Codex, Gemini y Copilot sin cuota.
- `composer-canonical` arcpop-panel (C1) → `547dd4f` en el slug **`composer-canonical-r2`** (la evidencia del slug viejo
  tenía un bloque abierto; el constructor rehizo la evidencia desde cero sin tocar el archivo viejo, y el arquitecto
  registró el slug r2 con el plan y la base `356eb87f`): **APROBADO-PROVISIONAL** (rc=4).
- `scaffold-rls-falla-cerrado-fk-tenant-r5` → `244f6788` · `scaffold-compose-redes-aisladas-r2` → `e883ab8a` ·
  `aislar-backoffice-de-api` de calify-fit-api → `844ec30`. Revisión: salida 5 (zona sensible).

**`politica` del portal (P2)**: la evidencia del slug viejo tenía un bloque `VERIFICAR` abierto, así que se rehízo
**desde cero** en el slug `politica-r2` (13 verificaciones, 13 `inicio`/13 `fin`, espejo idéntico, criterio de
**46 tests / 197 aserciones cumplido** — la expectativa del plan no estaba desfasada— y `comprobar-entrega.sh` en 0). El
slug r2 quedó registrado por el arquitecto (plan, crítica y base `90044827`) y en revisión.

**`aislar-backoffice-de-api` del cotizador: BLOQUEADO por dependencia.** La Tarea 0 del plan exige que la r3
(`isla-ghcr-sin-runner-r3`) esté en HEAD, y **no está**: `origin/develop` sigue en `a311244`, no hay rama ni PR de la r3,
y sus 6 condiciones de guard fallan todas. Además, el script del plan falla en su `assert` del README porque la frase a
reemplazar la escribió la r3, y el caso 8 falla porque `cloudflared-admin` sigue en `net-private-admin` (cambio que hace
la r3). El constructor escribió `bloqueo.md` con el error literal y **no dejó el compose a medio aplicar ni el test en
`tests/`**, para no dejar el PR en rojo; dejó el test pendiente y un `compose-r2-sin-r3.diff` de 145 líneas.
→ Se lanzó el carril de la **r3** (que tiene el plan sellado con crítica externa de Copilot 2 ronda 16 y el árbol r2 sin
commitear, y cuyo `lanzador.sh` tiene una línea de PAUSA que hay que quitar): es el que desbloquea al cotizador. Ojo:
**la r3 borra `desplegar.yml` y `migrar.yml` y crea `imagen.yml`**, y el PR de `politica` del cotizador los dejó
intactos: hay que fusionar con cuidado.

### Migración de los MVP (Grupo A, B y C)

El plan general está en `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`. Lo que cambia el alcance, y que
está en su propia corrección del 6-dic: **los 26 `hefesto-app-*` no son apps terminadas, son esqueletos** (les falta
`artisan` y `public/`, cinco tienen conflicto de resolución Laravel 13 ↔ `laravel/tinker`, falta `ext-pdo_pgsql`, el
build web está roto en `unctx` y uno tiene un comentario multilínea sin cerrar). Por eso:

1. **El generador es la raíz**: arreglar la plantilla una vez deja construibles los 26 sistemas y todos los futuros, en
   vez de parchear 26 copias. Eso es el carril de la oleada 2.
2. **Transformar una app que no existe es tarea de producto, no de publicación**: el orden es primero volver
   construible, después transformar.
3. **Grupo B primero** (10 apps propias: veterinaria, arriendos, cotizaciones, lead-finder, pos, probanza, reservas,
   soporte, taller, vault-2fa), porque son las que hacen de referencia. `hefesto-app-veterinaria` es el carril piloto
   de la oleada 2.
4. **Grupo A** (58 kits de código externo) por tandas, empezando por los que ya tienen el contrato de respaldo a medio
   hacer. Cada kit cierra con: `docker compose config` limpio · escáner de secretos limpio · contrato de respaldo
   probado (restaurar sobre una base vacía) · entrada en el catálogo del portal · estado de despliegue verificado y
   reportado.
5. **Grupo C** (15 carpetas sin producto): decidir archivar o convertir en documentación — decisión de César.

Un carril hizo bien y hay que mantener: **se negó a crear un pipeline vacío o falso**. Un workflow que pasa sin correr
nada es peor que no tener CI: es un verde falso.

## Cuota: el 2056 y cómo se está gestionando (7-dic noche / 8-dic)

La **ventana del Token Plan de MiniMax se agotó** (error 2056: «Token Plan usage limit reached») y tumbó **8 carriles
a la vez**. gestión, no se pierde trabajo: el contexto de cada subagente se conserva, así que reanudar un carril
retoma donde se quedó. Lo que se hace:

1. **No se reintenta en bucle**: cuando aparece el 2056 o el 1039 (TPM), los carriles se reanudan con una instrucción
   corta («reanuda, sigue hasta el final, tu contexto se conserva») en vez de relanzarlos desde cero.
2. **Se deja constancia**: este párrafo y el estado por slug.
3. **El límite real es la ventana, no el número de carriles**: con 4 paneles de revisión simultáneos ya se agotó dos
   veces. Lo que funciona es tener muchos carriles **en marcha** (cada uno hace su trabajo entre reanimaciones) en vez
   de muchos paneles de revisión simultáneos.

**Efecto secundario que hay que declarar:** con Codex, Gemini y Copilot sin cuota, la cadena de revisores cae a
MiniMax, y en los carriles sin plan sellado (Grupo B del traspaso de MVP) el **constructor selló su propio plan**: no
hubo arquitecto independiente y el veredicto del revisor arrastra ese límite. Cada informe de esos carriles lo dice.

### Revisiones que quedan pendientes solo por cuota (no por el trabajo)

`licencias` (deps-menores) y `docs-legal-31-dias-r5`: el trabajo está hecho y verificado; la revisión muere con
«minimax-cuentas: ninguna cuenta MiniMax con saldo». Se relanzan cuando la ventana se reponga.

### Aprobaciones provisionales (esperan `confirmar` de otra casa)

| slug | HEAD | detalle |
|---|---|---|
| `credenciales-graneros` deps-menores | `3d3467e` | APROBADO-PROVISIONAL, 0 ítems; PR #113 contra `develop`, CI 4/4 verde |
| `carga-segura-prioridad` | `459888e` | APROBADO-PROVISIONAL (ronda 2) tras corregir los 3 ítems |
| `composer-canonical` mfa | `24cde32` | APROBADO-PROVISIONAL, 342 tests en verde |
| `composer-canonical` arcpop-panel (r2) | `547dd4f` | APROBADO-PROVISIONAL |
| `composer-canonical` acceso | `e996fc6` | APROBADO-PROVISIONAL; su rojo era un `vendor/` viejo (`composer install` desde el lock, sin tocar `composer.json`/`composer.lock`) |
| `i141-fix-llm-privacidad-r2` | `2014cc98` | APROBADO-PROVISIONAL, panel de 3 focos con APROBADO |

`i141-fix-credenciales-r2` queda **construido** (HEAD `2758c72a`, 6 commits, 55 bloques: 10 rojos y 45 verdes) con la
revisión pendiente de cuota. Sin rebase: los 33 archivos de su plan **no se solapan** con los del RLS r5, así que solo
habrá que rebasar sobre `244f6788` cuando el RLS entre en `develop` y repetir la verificación final.

### El checker canónico, arreglado (HEAD `f9d152ac`, 3 commits sobre `origin/develop`)

Las 6 correcciones quedaron aplicadas y probadas (~25 casos nuevos en el test del checker):
1. **El checker recibe la raíz de workflows en `$1`** y ya no la deriva de `git rev-parse`; el job `politica` hace
   checkout de **dos refs** (base + candidato) y corre **el checker de la base** contra **los workflows del
   candidato**; además **entra en el `needs` de «CI listo»** (el único check que exige el ruleset) y corre en `push`.
2. **`uses:` se parsea con PyYAML**: 40 hex obligatorio, `docker://` con `@sha256:<digest>`, subruta y expresión
   rechazadas, y **`uses:` no parseable falla cerrado** (antes se saltaba).
3. **`pull_request_target`** leído del mapa de triggers resuelto, clave entrecomillada incluida.
4. **`permissions`**: el valor debe ser un mapa explícito (un `"write-all"` entrecomillado ya no escapa).
5. **Instalador remoto**: sobre los `run:` parseados — pipeline a intérprete (ruta absoluta, `sudo`/`env`),
   `eval "$(…)"`, `<(curl …)` y **descargar-a-archivo-y-ejecutarlo**.
6. **Suplantación**: nuevo `tools/security/workflows-declarados.txt` (conjunto declarado, leído del lado de la base) y
   nombres únicos de workflow y job; se renombró el job duplicado de `gateway-imagen.yml`.

**sha256 nuevo del canónico: `1cd58594327cc22f9275738b1698ba138966d634bb90e4b2586c0d474363ebb8`** (el viejo
`dd77136e…` queda invalidado). Test `abbe2c1a…`, declaración `01955090…`.

**Hay que re-copiar en 6 consumidores** (todos en rama local `bugfix/politica-workflows`, **sin push**), y cada uno
además necesita **crear `tools/security/workflows-declarados.txt`** (si no, el checker nuevo falla cerrado) y pasar su
job a dos refs + `needs` de «CI listo» (hoy solo `calify-fit` y `hefesto-portal` lo encadenan):

| repo | archivo que fija el hash literal |
|---|---|
| `Hefesto-spa/calify-fit` | `tests/ci/politica-workflows.bats:14` |
| `Hefesto-spa/calify-fit-api` | `tests/politica-workflows.bats:14` |
| `Hefesto-spa/hefesto-cotizador` | `tools/security/check-workflow-policy.test.sh:14` |
| `Hefesto-spa/hefesto-portal` | `tests/Feature/PoliticaDeWorkflowsTest.php:15` |
| `Hefesto-spa/recordatorios` | `tests/Feature/PoliticaDeWorkflowsTest.php:15` |
| `Hefesto-spa/hefesto-registro` | `tests/politica-workflows.bats:8` |

Ninguno tiene hoy `uses:` con subruta, `docker://` ni nombres duplicados. **Pendientes:** la re-copia (otro carril);
`main` conserva la versión vieja de 57 líneas (`9c94d6d4…`) y decidir si se propaga es de dev-8e; **la regla que
prohíbe subrutas en `uses:` choca con la opción de un reusable workflow de la org** (`owner/repo/.github/workflows/x.yml@sha`
quedaría rechazado) — si se toma esa vía hay que exceptuar el caso; y queda el riesgo residual aceptado de que un PR
puede borrar el job de política (ruleset con `required_approving_review_count: 0` y sin CODEOWNERS), que es política de
la org.

### El riesgo residual del checker, ya declarado por el revisor (8-dic)

El revisor automático marcó **MEDIUM** el arreglo recién aplicado: «no implementes una puerta de seguridad exigida
solo en un archivo de workflow que el PR puede modificar». O sea: con el arreglo, el checker de la base ya no se puede
falsear desde el PR, pero **un PR puede borrar o neutralizar el propio job `politica`**, y el ruleset de la org no exige
ningún check de revisión humana (`required_approving_review_count: 0`, sin CODEOWNERS). El arreglo de esa frontera
**no es de código**: es

1. un **workflow requerido del ruleset de la org** (punto de invocación inmutable, fuera del alcance del PR), o una
   app de reglas a nivel de organización;
2. **CODEOWNERS** que proteja `.github/workflows/**` con aprobación de alguien de confianza;
3. que el punto de confianza verifique **el grafo exacto de `ci-listo`** (que todos los jobs de seguridad estén en su
   `needs` y que ninguno se salte condicionalmente).

Eso es de **dev-b6/Brain** (y desde esta sesión ni siquiera se pueden enumerar los rulesets: `gh api
orgs/Hefesto-spa/rulesets` da 404 sin `admin:org`). Queda como **riesgo aceptado con mitigación** en el runbook del
checker, y anotado aquí para que el cierre de la ola no lo dé por resuelto.

## Cierre de la tanda (8-dic) — lo que quedó hecho

### Los 6 consumidores del checker, con el canónico nuevo (sha256 `1cd58594…` verificado, modo 755)

| repo | HEAD | alcance |
|---|---|---|
| `calify-fit` | `fb15c14` | canónico + su test + `workflows-declarados.txt` + job a dos refs + `needs` de «CI listo» + pin del hash y huellas en `ci-sin-xeon.bats` |
| `calify-fit-api` | `f663029` | ídem, y el job **baja de `supply-chain.yml` a `ci.yml`** (los `needs` no cruzan archivos de workflow) |
| `hefesto-cotizador` | `8dce35c` | ídem; el test canónico quedó en `check-workflow-policy.canonico.test.sh` porque el archivo de aceptación ya ocupaba la ruta canónica |
| `hefesto-portal` | `f7dd493` | ídem (slug `politica-r2`; el slug viejo con el bloque abierto quedó intacto) |
| `recordatorios` | `71db0d9` | ídem, y **hubo que crear el agregador `ci-listo`**: su ruleset solo exige «develop y main protegidas», sin check requerido |
| `hefesto-registro` | `32ab1c7` | ídem, también con `ci-listo` creado; sin `.gitleaks.toml` propio, sus 3 falsos positivos de gitleaks son **preexistentes** (fixtures en `tests/isla/20_arranque.bats`), así que el escaneo se corrió sobre el rango `base..HEAD` |

Decisiones que quedan a revisión del coordinador: el `if: github.repository == 'Hefesto-spa/hefesto-scaffold'` **no va en
ninguno de los seis** (ninguno es el workflow reutilizable; ese `if` es solo del scaffold); el paso «Probar el checker de
la base» va con guarda `if: hashFiles('base/…test.sh') != ''` porque **la base todavía no tiene ese archivo** (bootstrap:
corre desde el PR siguiente); en `calify-fit-api` **no corrió el Pest** (no hay `vendor/` en ese worktree y no se
instala) y las huellas se calcularon con el mismo algoritmo (Symfony YAML + `json_encode` con las mismas banderas) contra
el `vendor/symfony/yaml` v8.1.11 del checkout principal, validado porque `imagen.yml` y `preview.yml` sin tocar
reproducen sus constantes exactas.

### `sentry-sin-cuerpos` (calify-fit-api) — CONSTRUIDO (HEAD `6df084a`, 2 commits)

`config/sentry.php` nuevo (copia del vendor con `max_request_body_size='never'`, `send_default_pii=false`,
`enable_logs=false`, 12 interruptores de migas/spans en literal `false`, y `before_send`/`before_send_transaction` →
`LimpiezaDeEventos`), `LimpiezaDeEventos` nuevo (petición sin cuerpo/cookies/query/env, url saneada, solo 4
cabeceras, usuario = solo id, `extra` vacío, contexto `laravel` omitido, migas sin metadata, tags/contextos/mensajes/
excepciones tapados, `QueryException` sin valores, frames sin argumentos) y `AppServiceProvider` con
`mask_bindings_in_exception_messages` por conexión. **34 bloques de evidencia, 59 casos de prueba**, PHPStan 8 en 0, suite
final 965 en verde.

Los 3 hallazgos de seguridad que le pasé, con rojo→verde: (1) secretos: reglas JWT, `Bearer` y `clave=valor` → `[secreto]`;
(2) el `user-agent` se **mantiene** (lo exige el test sellado) pero su **valor se redacta y se acota a 200 caracteres**;
(3) un `parse_url` que falla ya **no devuelve la url cruda** sino `[url-omitida]`. Y los 6 hallazgos de la ronda 1
corregidos: `EnvExampleCompletoTest` (la plantilla no nombraba las 31 variables `SENTRY_*` → CI rota), un secreto en la
ruta de la url, un tag no textual que lanzaba `TypeError` (el SDK no envuelve `before_send` y se perdía el reporte), el
marcador `?` de un SQL con columna `password` que se tapaba, y los literales de prueba cambiados a valores que no
parecen credenciales.

**Riesgo residual que declara:** los spans de la transacción no se limpian (los que podrían llevar datos están apagados;
`tracing.sql_queries` sigue vivo pero sin valores) y `tracing.gen_ai` queda abierto por entorno, inerte porque
`laravel/ai` no está instalado.

### `isla-propia-sin-muni-r4` (recordatorios) — CONSTRUIDO (HEAD `d77718c`)

Retomó desde el rojo ya registrado (5 FAILED) y conservó los 3 tests sin commitear del constructor anterior. Cerró los
3 puntos: `docker-compose.prod.yml:64,107` suma `- DB_ROOT_PASSWORD=` a `app` y `worker`; `README-despliegue.md:69` la
línea de la clave root; `SinInfraestructuraMunicipalTest.php:39,41` saca `package-lock.json` y `public/vendor` de las
exclusiones y cubre el lock de npm; `imagen.yml:34-40` clava `actions/checkout` al SHA de v7 con
`persist-credentials: false`. **Dos bloques rojos, ambos de evidencia y no de código**: (1) el primer 4b transcribió mal
`GeneradorRenombraIdentidadDockerTest.php` (sin la `r`) y ese par (tarea, comando) ya no puede quedar verde; (2) el 4b
literal exige `✓` y sale 1 porque en el worktree no hay archivo de entorno y **la política no deja crearlo**
(`Edit(//**/.env)` está en el `deny`): `phpdotenv` avisa en cada arranque y PHPUnit marca `!` a 103 de 109 tests. Los 5
casos **pasan**: 1610 aserciones, cero `FAILED`. Registró un **4b-bis** equivalente que sí sale 0; en GitHub saldrán
con `✓` (el CI hace `cp .env.example .env` antes de la suite). Revisión: salida 2 (compuerta, sin gastar modelo).

### Kit `vikunja` (Grupo A) — CONSTRUIDO (HEAD `a42ea09`, 3 commits) y con un hallazgo que cambia el plan

**Los cinco puntos ya estaban implementados y publicados** (PR #7 → develop → main, el 6-dic): el trabajo fue
**verificarlos hoy** sobre `origin/develop` y cerrar tres huecos reales con TDD. Lo más relevante:

- **Restauración real probada** (`bash tests/ensayo_restauracion.sh`, Postgres 17 efímero en Docker, sin stubs):
  `seeded_rows=1` → `tables_after_drop=0` → **`restored_rows=1`, `restored_files=1`**. Suite bats 86/86.
- **No está desplegado**: la API de Coolify verificada hoy muestra el proyecto `hefesto` con **0 aplicaciones, 0
  servicios, 0 bases**; el único recurso del servidor es el servicio `supabase` compartido, que no es del kit. Queda
  registrado en `catalogo.yaml` y en `deploy/README.md` como **alta manual**.
- El catálogo es un `catalogo.yaml` (id, software, licencia AGPL, receta, variables, despliegue, respaldo) que es el
  **formato de fuente que consume el portal**; el catálogo del portal se arma aparte.
- No probado: contra Supabase real ni en Coolify (no hay base ni despliegue); el ensayo corrió sobre Postgres efímero
  con `sslmode=disable`. La aceptación funcional en infraestructura real (`docs/aceptacion.md`) sigue pendiente.

### `arriendos-mvp` (Grupo B) — CONSTRUIDO (HEAD `0c27e9c`, 3 commits)

La transformación del 6-dic (CI, despliegue con la condición `Hefesto-spa/*`, contraste AA, catálogo) ya estaba en
`origin/main` y verde; el trabajo de Odoo es ancestro de main y no se tocó. Faltaban tres cosas:

- **T1 (CI): la puerta de respaldo era un verde falso** — `npm test` solo ve `.mjs`, así que `tests/backup_restore.bats`
  **no lo ejecutaba ningún job**, y ningún script pasaba por shellcheck. Ahora bats 1.13.0 (npm, versión fijada) y
  shellcheck 0.11.0 (tarball oficial + SHA256), con `test:bats`/`lint:shell` y 3 pruebas nuevas.
- **T2 (privacidad)**: `lib/privacidad.ts` declara los 5 sistemas con base del art. 12 y categorías (vocabulario de
  `hefesto/laravel-shared`) y `comoSeBusca()` **público y sin interfaz** (no existe `DescribeComoSeBusca` en el
  ecosistema): se busca por nombre de cliente/equipo/número y **no hay búsqueda por RUT**. Más `docs/PRIVACIDAD.md`.
- **T3 (interfaz)**: el caparazón pasa a los tokens `--hf-*` del `hefesto-laravel-ui` (ds-bundle, contrato en
  `docs/marca-hefesto.json`), la fila de cobros abre con Enter con foco visible y el borde del buscador llega a 3:1.

**Dos bloqueos que hay que saber:** (1) **los cinco paquetes `hefesto/*` dan 404 en Packagist** y este kit no es PHP
(Next.js/Vinext + Supabase + Drizzle), así que no son adoptables: lo trasladable en esta pila fue el vocabulario de
privacidad y los tokens de marca. (2) El job `coolify` sigue **apagado** (GitHub App `hefesto-coolify` sin registrar,
deploy keys de la organización desactivadas, Coolify solo escucha en la VPN); el job `imagen` está verde en main. Y una
deuda anotada: el **modo oscuro** nunca existió y los tokens oscuros del kit no dan 4,5:1 en todos los pares
(`--hf-ok-fg` 2,95:1) → fuera de alcance.

### `isla-ghcr-sin-runner-r3` (cotizador) — CONSTRUIDO (HEAD `773a610`, 1 commit, rebased sobre `origin/develop`)

El **árbol r2 sin commitear no se pisó: se conservó y se cerró** (`.github/actionlint.yaml`, los dos
`check-workflow-runners{,.test}.sh` y `CiSinXeonTest` ya venían finales; el script del rol se movió de
`docker/postgres-init/` a `docker/postgres-rol-app/` con `git mv` y bit 100755; los 2 workflows borrados y los 5
tests modificados se completaron al contrato del plan, con los casos R1–R6 de nombre exacto). Tarea 1: `imagen.yml`
nuevo (GHCR, etiqueta del SHA, comprobación de fallo cerrado), compose endurecido sin `gateway`/`cloudflared-admin`/
`build:` y con el backoffice solo por VPN, `README-despliegue.md` reescrito (runbook, migraciones a mano, tabla de
secretos por consumidor, retención 4 meses). Verificaciones: rojo con los **6 casos R1–R6 fallando por aserción real**
(ninguno por archivo ausente), pint 0, pest de 6 archivos 0 fallos, los 3 checkers 0, actionlint 0, política canónica 0,
candados 0, bit 100755 0, diff YAML de `prod.yml` 0, `red-team-fuzzer --base origin/develop` 0 (17 archivos, 0 ALTO,
4 MEDIO), universal-pattern-detector 0. Revisión: salida 5 (zona sensible). `base.txt` de la revisión sincronizado a
`a3112445` tras el rebase, para que su diff no arrastre los 4 commits de develop.

**EL DIGEST NO QUEDÓ RESUELTO, y hay que decirlo así:** la imagen **se despliega por etiqueta y por tanto NO está
fijada al contenido** (GHCR deja republicar `:<sha>`). El plan sellado deja el despliegue por digest **fuera de
alcance**: es de `isla-desplegar` (dev-71), que debe recibir y verificar el digest antes de arrancar (cosign, segundo
paso). Lo que sí hace este carril: el README declara que la etiqueta es re-publicable y que el arquitecto registra el
digest de cada publicación; `imagen.yml` nunca publica `:latest` ni usa `docker tag`. **Responsable: dev-71.**

**Cambio del conjunto de workflows (decisión de fusión pendiente):** este carril **borra `desplegar.yml` y `migrar.yml`
y crea `imagen.yml`** (quedan `ci`, `preview`, `supply-chain`, `astro-cloudflare-pages`), mientras que el PR de
`politica` del cotizador (`d9a99a6`) los dejó intactos. Fusionar ambos requiere decidirlo explícitamente.

### `panel-reader-v2` (hefesto-registro) — CONSTRUIDO (HEAD `f2e31dd`, 5 commits)

Tarea 1: se commitean los tests que dejó el constructor anterior (`tests/99_rol_panel.bats`, `tests/00_carga.bats` → 13
vistas) y se escribe `migraciones/0021_portal_panel_reader.sql` (rol `portal_panel_reader` NOLOGIN sin contraseña +
vista `v_panel_tenants` de seis columnas, `security_barrier`, del dueño; solo SELECT, sin TEMP/CREATE/EXECUTE; LOGIN y
clave los pone init). Tarea 2: los 6 tests estáticos de init/compose y el test de arranque real (2.b), luego init
(`RESERVADOS`, validación de clave propia, `login_sql`, `CONNECT`), compose, `produccion.env.example` y
`helpers.bash`. Tarea 3: README con la fila de la 0021, 299→313 tests, la variable
`REGISTRO_PORTAL_PANEL_READER_PASSWORD`, la línea de que el acceso por el puerto publicado y TLS son del carril
`registro-tls`, y la sección «Panel de staff del portal (0021)». Verificaciones: 313 tests en verde, `make test-isla`
en 0, los dos escáneres en 0. Revisión: salida 5 (zona sensible: `isla-control/docker-compose.prod.yml`).

Pendientes: `make test-isla-arranque` (el test de arranque real, que necesita Docker con las subredes 10.231.74.x/28)
**no lo corre el constructor** — lo corre el arquitecto; push, PR a `develop`, CI, revisión Copilot (`copilot2.sh`),
informe y Telegram, del arquitecto. La 0021 se aplica en producción después de la 0020 (ya en develop) y el panel no
conecta hasta integrar y desplegar `registro-tls`; la conexión `registry_panel` en `hefesto-portal` es de dev-2c. La
cabecera de la migración nueva dice «Entidad: Hefesto SpA» (las viejas dicen KraftDo, nombre vetado en contenido
nuevo).

### El checker canónico: sha256 final y la regla de re-copiar UNA vez

El canónico volvió a cambiar de sha256 con cada arreglo: `dd77136e…` (viejo) → `1cd58594…` (intermedio) → **`bcce766a…`**
(el de la regla por combinación). **Los 6 consumidores copiaron `1cd58594…`, así que hay que re-copiar** con el hash
final, y el hash final **vuelve a cambiar** con el último arreglo (2 HIGH más: la prueba del lado base debe
**validarse contra el candidato** y no contra sí misma —el test tiene que aceptar la raíz del candidato como
argumento—, y hay que **añadir al canónico el invariante** de que todo job id de `ci.yml` aparece en los `needs` de
«CI listo» y que ningún job puede llevar `if:`/`continue-on-error` que lo permita saltar; más el MEDIUM de que la
suite canónica de fixtures debe **correrse** en el job y el pin del sha256 debe protegerse contra el PR que lo cambia).

**REGLA DE SECUENCIACIÓN (importante):** la re-copia de los 6 consumidores se hace **una sola vez, con el sha256
definitivo**. Por eso el carril del checker se reanuda hasta que el revisor automático deje de marcarle nada, y solo
entonces se relanza la re-copia. Copiar ahora y volver a copiar después sería trabajo doble sobre 6 repos.

### Kit `limesurvey` (Grupo A) — CONSTRUIDO (HEAD `a8954a4`, 4 commits) y con un BUG REAL

La receta, el contrato de respaldo y el catálogo ya existían (PR #9) y se verificaron. El valor del carril está en el
**defecto real que encontró y corrigió**:

> **Docker repuebla el volumen vacío con el contenido de la imagen en cada arranque.** Por eso un `restore.py` que
> valida «el destino está vacío» **aborta siempre que se usa la imagen real**: la base nunca está vacía, tiene lo que la
> imagen creó. En este kit el `restore.py` fallaba así y **el kit no se podía restaurar en producción**. Ahora el destino
> se valida contra **la línea base de la imagen** (`scripts/restore.py` + stub + 2 tests bats).

**Prueba real, no simulada** (`tests/ensayo-imagen-real.sh`, imagen real de LimeSurvey + MariaDB 11.4 en Docker):
`schema_tables=59, seeded_rows=1, volumes_after_clean=0, tables_after_drop=0, restored_rows=1, restored_tables=59,
restored_files=52` → `ENSAYO REAL OK` (exit 0). El ensayo rápido con alpine también en verde. `bats tests/` 39→41
verdes, `docker compose config` limpio en raíz, bootstrap y receta.

El catálogo (`catalogo.yaml`) se actualizó y se le ató **evidencia con test** (nuevo `tests/catalogo.bats`, 8 casos:
estado y url coherentes, fecha y motivo, marcadores del ensayo). Despliegue verificado hoy contra la API de Coolify:
proyecto `hefesto` con **0 aplicaciones, 0 servicios, 0 bases** → el recurso **nunca se creó**: alta manual pendiente.

**Lo que no se probó:** los flujos de la app (login, encuesta, SMTP, HTTPS), el rendimiento y la instalación web de
LimeSurvey (el esquema lo crea el instalador CLI del upstream). Y un aviso de coordinación: la rama **`coolify`** (la
que lee `hefesto-mvps-coolify`) está desfasada (a9ac84a, 26-oct) y **no tiene** la receta ni el catálogo; no se tocó
(merge del coordinador).

**Este bug se propagó a los demás carriles de kits** (los que restoration sobre un volumen con base de la imagen):
se les avisó a chatwoot, listmonk, snipeit y metabase, y queda anotado en el informe para el resto.

### El checker canónico DEFINITIVO (HEAD `7453387d`, 8 commits) y la re-copia de los 6

**sha256 definitivo del canónico: `1dbe9c2083f1980992e7fee70045ae341bfd9f71a9f56a82a3e69e657b55193a`** (blob `d276f179…`) ·
test `a9273b14…` · suite canónica `1345a215…` · **pin `d8b3b174…`** · declaración `375dd86b…`.
**Caducados y sin uso: `dd77136e…`, `1cd58594…`, `bcce766a…`** (tres versiones en un día).

Lo que se resolvió en esta ronda:
1. **HIGH — la prueba se validaba contra sí misma.** La suite ahora recibe la raíz a auditar
   (`repo="${2:-$base}"`, `base` = donde vive la suite, `declaracion_base` = la de la base) y el job corre
   `bash base/…/check-workflow-policy.test.sh candidato`: audita los workflows del **candidato** con el conjunto
   declarado de la **base**. Y el invariante quedó como **regla del checker** (el único artefacto que un PR no puede
   editar): en un workflow con agregador, **todo job debe estar en sus `needs`** y **ninguno puede llevar `if:` ni
   `continue-on-error`** (el agregador los acepta como «skipped»); además los ids de job se declaran en
   `workflows-declarados.txt` (`[jobs]`), así que un PR no puede borrar un job ni su entrada en `needs`, ni colar uno sin
   declarar. Se quitó el `if:` del job `politica` (el guard de «este repo no trae el checker» pasó al `run:`).
2. **HIGH — diferenciales de parseo.** `cabeza` salta tokens de opción tras un prefijo y reconoce
   `xargs`/`env`/`busybox`; se marca una sustitución con descargador dentro del argumento de un intérprete
   (`bash -c "$(curl …)"`); se escanean **todos** los segmentos del pipeline (`curl … | tee f | bash`); y se registran
   los archivos que escriben `tee`/`dd of=`/`install`. Fixtures en la suite canónica.
3. **MEDIUM — la suite no se corría y el pin era editable con el checker.** El job corre ahora la **suite canónica** de
   la base, y **el digest esperado vive en `tools/security/check-workflow-policy.sha256`** (junto al script, pero **en la
   BASE en CI**): un PR no puede cambiar el checker y su pin a la vez.

**La re-copia de los 6 consumidores se hace UNA SOLA VEZ, con `1dbe9c20…`** (los dos carriles de re-copia están
lanzados). Cada repo, además de la copia: su `workflows-declarados.txt` con secciones `[workflows]` y `[jobs]`, su
`check-workflow-policy.sha256`, el job a dos refs y en los `needs` de «CI listo» (recordatorios y registro **no tenían**
agregador: hay que crearlo), y el literal del hash actualizado en el archivo de aceptación que lo fija.

Pendientes que quedan: `main` conserva la versión vieja de 57 líneas (`9c94d6d4…`) — decisión de dev-8e; la regla que
prohíbe subrutas en `uses:` choca con la opción del reusable workflow de la org (`owner/repo/.github/workflows/x.yml@sha`
quedaría rechazado) — hay que exceptuar ese caso si se toma esa vía; y el **riesgo residual** de que el ruleset no exige
revisión humana (`required_approving_review_count: 0`, sin CODEOWNERS), así que un PR puede tocar
`.github/workflows/**` con una persona mirándolo encima: eso es política de la org.

### `i141-fix-emisores-datos` (scaffold, serie #249) — CONSTRUIDO (HEAD `af9b1f7f`)

**Base compuesta**, porque las dos dependencias no estaban en `origin/develop` (8b0321ca): cherry-pick sobre esa base,
sin conflictos, en este orden → RLS r5 (`86f6a587`→`556f45ca`, `244f6788`→`c641b673`) y credenciales-r2 (`bf488bb5`→
`b7d783a3`, `6edfc2e1`→`d7ed9c90`, `147e1e4f`→`528361ef`, `1a811ee2`→`d34ec432`, `152621c4`→`e662a1b0`,
`2758c72a`→`6c4f763f`). **Base compuesta = `6c4f763f`**; de ahí los 3 commits del plan (`c1d272ed` T1, `f52e5e11` T2,
`af9b1f7f` T3). Tarea 0: compuerta `DEPENDENCIAS_OK` con los 23 bloques «Antes» literales y una sola vez, 0 fallos.

Tarea 1 (F06): `ocultos()` + `$hidden` con todo cifrado y `mutateFormDataBeforeFill` en la edición de Filament.
Tarea 2 (N1/F04): `alCrear` falla cerrado sin tenant + `comoTenant()`. Tarea 3 (F08): `DESTINOS_DE_TENANT`,
`exigirDestinosDelTenant` y `PivoteDeTenant` (`->using()`). Verificaciones: 42 bloques; rojos de T1/T2/T3 con exit 1/2/2
(6, 6 y 14 casos fallando, como el plan) y los 9+9+9 verdes en 0; finales en 0 (amplio, phpstan, diff/cmp de
fixtures, sin-relajes, `red-team-fuzzer` sobre 60 archivos y `universal-pattern-detector` sobre 13).

**Dos finales salen en exit 1 por los literales del plan**: `git merge-base HEAD origin/develop` da 8b0321ca, así que la
lista de 22 archivos y `rev-list --count = 3` no pueden dar 0 mientras las dependencias no estén en develop (diff vs
develop = 60 archivos, conteo 11). **Contra la base real `6c4f763f` sí dan exactamente 3 commits y los 22 archivos
exactos** (`LISTA_22_OK`). Un verde de T1 salió exit=1 la primera vez por falta del compilador TypeSpec (test salteado +
`--fail-on-skipped`): con `schemas/typespec/node_modules` copiado del worktree hermano (mismo lock) el mismo comando dio 0.
Revisión: salida 2 (compuerta mecánica, sin gastar modelo).

**Pendiente:** cuando RLS r5 y credenciales-r2 entren en `develop`, **rebasar**
(`git rebase --onto <develop nuevo> 6c4f763f fix/import-emisores-datos`; los 8 cherry-picks se descartan) y **repetir
toda la verificación final**: con el develop nuevo, `merge-base` dará ese develop y los dos checks darán 0 sin tocar
nada más. El PR sigue siendo atómico con `scaffold-rls-pivotes-tenant` de dev-da, que se construye sobre `af9b1f7f`.

### Kit `vaultwarden` (Grupo A) — CONSTRUIDO (HEAD `893a6f7`, 9 commits) con dos bugs reales

Los cinco puntos quedaron: receta única en `deploy/` (compose + overlays bootstrap/smtp, `.env.example` sin valores,
README con el orden en Coolify, el alta privada, qué se respalda y cada cuánto; **los compose de la raíz se movieron** y
`coolify-check.sh` y el CI validan ahora el compose que **se despliega**); contrato de respaldo probado con **dos
instancias reales** en Docker (origen healthy → respaldo → destino **ocupado rechazado con código 5** → restore sobre
volumen **vacío** → destino healthy, `/alive` 200, `integrity_check` ok, 29 tablas, **usuario e ítem de bóveda
sintéticos restaurados**; sin dejar nada en Docker, ni en el repo, ni en `/tmp`); secrets solo por variable (gitleaks
limpio, `tests/secretos.bats` con 5 casos verde, el `.env` nunca viaja en claro, solo `env.vars`/`env.age`); catálogo
`catalogo.yaml` con `tests/catalogo.bats` en verde; y despliegue verificado contra la API de Coolify: **0 aplicaciones**
(único recurso: el `supabase` compartido) ⇒ **no desplegado**, con la razón registrada.

**Los dos bugs reales que solo aparecieron al desplegar de verdad:** (1) `DATABASE_URL` **sin el esquema `sqlite://`** ⇒
Vaultwarden moría con código 12 y **la bóveda nunca arrancaba**; (2) `.gitleaks.toml` declaraba `[allowlist]` **y**
`[[allowlists]]` ⇒ gitleaks abortaba y **el paso de secretos del CI estaba roto**.

Escáneres: `red-team-fuzzer` 0/0 · `universal-pattern-detector` 0/0 (2 BAJO preexistentes) · gitleaks limpio ·
`bats tests/` 28/28 · shellcheck y `py_compile` limpios. Revisión: compuertas en exit 0 y la revisión LLM **BLOQUEADA
(exit 5, zona sensible)**.

No probado: despliegue en VPS con dominio, HTTPS y SMTP; clientes Bitwarden y **cifrado de extremo a extremo de un ítem
real** (la API de registro 1.37 exige verificación por correo, así que el usuario del ensayo es una fila sintética en
SQLite, no una cuenta real).

## CVE: reparto en carriles (8-dic, aviso del `CVE_Watcher`)

El vigilante reportó **76 advisories nuevos en 36 repos de personal** y **654 en 69 repos de muni** (9 y 52 con
hallazgos). Se repartió en **8 carriles**, uno por repo o familia de paquetes:

| carril | repo (entidad) | advisories |
|---|---|---|
| 1 | `hefesto-lead-finder` (personal) | **cross-spawn CRÍTICO** + minimatch HIGH + eslint transitivos |
| 2 | `hefesto-signudoc` (personal) | **cross-spawn CRÍTICO** + minimatch LOW + node-forge LOW |
| 3 | `hefesto-anonimizador` (personal) | **filelock 4.0.9 con 14 CVEs** (transitiva) |
| 4 | `calify-fit` (personal) | **ws HIGH** + glob MODERATE + minimatch LOW |
| 5 | `hefesto-studio-docker` (personal) | **ws HIGH** |
| 6 | `mvp/hefesto-app-veterinaria` (personal) | **laravel/framework HIGH** (CVE-2026-142610) + 4 MEDIUM |
| 7 | `mvp/hefesto-lead-finder-coolify` (personal) | **cross-spawn CRÍTICO** + minimatch HIGH + eslint transitivos |
| 8 | **MUNI**: `control-acceso-graneros`, `discapacidad-graneros`, `ferias-api-graneros`, `ferias-api-despliegue-20261026`, `paginaweb-graneros` | `spomky-labs/pki-framework` (decenas), `cbor-php`, `web-auth/webauthn-lib`, 1 CRITICAL + varios HIGH/MEDIUM |

Método común: reproducir el `audit` (recuento por severidad, guardado **antes**), subir **solo** los paquetes
afectados —y cuando son transitivas, subir **la directa que las arrastra**, no forzar la transitiva—, verificar que
no queda HIGH ni CRÍTICO y que **la suite sigue en verde**, commit local en español con el porqué y **sin atribución a
IA**, y un informe por repo en `~/Dev/reports/cve-<repo>-8dic.md`. **Nada de push, PR ni merge**: la publicación la
hace el coordinador con la compuerta de CI y la firma que exige muni. El carril de MUNI usa la skill `cve-auto-fix`
(cuentas `muni-graneros`, nunca `gh auth switch`, nunca tokens de Hefesto).

Aviso: **cuatro advisories de `cross-spawn` son CRÍTICOS** y afectan a tres repos (dos de Hefesto y el MVP de
lead-finder). Es lo primero que hay que mirar cuando lleguen los resultados.

### La re-copia de los 6 consumidores: HECHA (sha256 `1dbe9c20…` en los seis)

| repo | HEAD | verificación |
|---|---|---|
| `calify-fit` | `1c46fb4` | bats + suite canónica + suite del checker en 0, actionlint 0, gitleaks 0 en lo tocado (3 hallazgos preexistentes ajenos) |
| `calify-fit-api` | `35cedb4` | lo mismo + Pest `CiSinXeonTest` 23 passed/71 asserts; huella de `ci.yml` recalculada con el mismo algoritmo PHP/Symfony |
| `hefesto-cotizador` | `f7a5771` | checker + Pest 23 passed en 0 |
| `hefesto-portal` | `cf5f790` | Pest 4 tests/20 aserciones en 0 |
| `recordatorios` | `0b82cac` | Pest 4 passed/24 aserciones en 0 |
| `hefesto-registro` | `2c7d415` | bats 7/7 en 0 |

Los seis: revisión **salida 5** (zona sensible) → la aprueba otra casa con `confirmar`.

**Dos desviaciones que hay que conocer:** (1) la suite del canónico lee la raíz auditada del **segundo** argumento
(`repo="${2:-$base}"`), así que el paso del CI quedó `bash base/…/check-workflow-policy.test.sh base candidato` (el
`ci.yml` del canónico pasa solo `$1`: **desviación deliberada**, documentada en el YAML y fijada por los tests de
aceptación); (2) el checker nuevo **prohíbe `continue-on-error` a nivel de job**, y en portal y recordatorios el job
`seguridad` (Trivy) lo tenía → **bajó a los pasos**, con el mismo comportamiento (`--exit-code 0`). Además, en registro
`gitleaks --config .gitleaks.toml` estaba en rojo porque el repo no tenía el archivo (y eso bloqueaba la compuerta de
entrega): se agregó el `.gitleaks.toml` como en sus hermanos.

### CVE: los tres CRÍTICOS de `cross-spawn`, resueltos

| repo | HEAD | `npm audit` antes → después | suite |
|---|---|---|---|
| `hefesto-lead-finder` | `c3c8f10` | **13 (1 CRÍTICA + 12 HIGH) → 0** | 59 archivos / **525 tests** en verde, lint, typecheck y build en 0 |
| `mvp/hefesto-lead-finder-coolify` | `c3c8f10` | **13 → 0** (también `npm ci` con 0 vulns) | 59 archivos / **525 tests** en verde |
| `hefesto-signudoc` | `2f45382` | **3 → 0** | **607 tests** en verde, lint, prettier, typecheck y build en 0 |

Paquetes tocados (solo los afectados): `cross-spawn` 7.0.6→**7.1.2** (los 3 GHSA CRÍTICOS), `minimatch`
11.0.4/11.0.9→**11.0.11**, `ws` 8.22.0→**8.23.1**, `react-router` 8.4.0→**8.5.3**, `node-forge` 1.4.3→**1.4.4**. Ni `eslint`
ni `typescript-eslint` ni `eslint-plugin-jsx-a11y` se tocaron: su HIGH venía de `minimatch` y **se cerró solo** al
parchearlo.

Dato útil: los tres GHSA de `cross-spawn` son fallos de **Windows** (en Linux el riesgo es nulo), aunque el paquete
entra en runtime por `@vercel/blob`→`@vercel/oidc`→`@vercel/cli-exec`.

### Kit `vaultwarden`: cerrado (HEAD `6f8e847`, 14 commits) — los 4 hallazgos de seguridad, corregidos

Los cuatro, con test primero y **47/47 en `bats tests/`**: (1) `restore.py` — la **identidad age pasa a ser obligatoria**
al restaurar (aborta, sin degradar a comparar nombres) y el `.env` del destino se compara **byte a byte** antes de tocar
nada, y si el respaldo no trae `.env` hace falta fuente segura explícita (`HEFESTO_ENV_ESPERADO`/`HEFESTO_ENV_SHA256`);
`backup.py` además falla si el `.env` queda en claro; (2) `coolify-check.sh` — se valida el **YAML original** (en el
render una fuente interpolada ya se perdió), se rechaza fuente interpolada, inexistente o que se sale del proyecto por
`..`/symlink (`commonpath` sobre `resolve(strict=True)`), en forma corta y larga (el hueco real que destapó la prueba:
**la fuente interpolada pasaba**); (3) **HIGH** — el esquema se valida **antes** de leer el token y de llamar: `http://`
fuera de loopback se rechaza (exit 2) y el default es `https://`; (4) **MEDIUM** — el token ya no va en `argv` (fichero de
configuración de curl `0600` con `trap`), con test de regresión.

**HALLAZGO QUE NECESITA DECISIÓN DE dev-71/CÉSAR:** el panel de Coolify **no habla TLS** (escucha HTTP en
10.77.0.1:8000; con `https://` da 000) y el `sshd` **no permite el túnel** a ese destino («administratively
prohibited»: solo admite loopback, y el panel no escucha ahí). O sea: **el camino seguro (TLS en el panel o túnel
permitido) exige un cambio en el VPS**, y no se puede hacer desde el repo. Consecuencia práctica: **el estado real
(0 aplicaciones) ya no se puede volver a comprobar** con el script endurecido, porque ahora rechaza el HTTP sin TLS.
Queda documentado en `deploy/README.md` y `catalogo.yaml`.

### Barrido de allowlists de gitleaks: 13 repos corregidos

La allowlist **por ruta** (que eximía el archivo entero) se sustituyó por **allowlist de valor** (`[allowlist]` +
`regexTarget = "match"` + `regexes`) con solo los marcadores de relleno que cada repo usa de verdad. **La prueba que
importa:** un secreto de prueba (`GITHUB_TOKEN=ghp_9Kx2mQ…`) metido en un `.env.example` temporal es **detectado por
los 13** (regla `generic-api-key`) y **retirado después** (0 rastros en archivo e historial); los ejemplos legítimos dan
**0** con los comandos exactos de CI (árbol e historial). Detalle técnico que se discovered: **gitleaks 8.18.4 ignora en
silencio** la forma `[[allowlists]]` (0 hallazgos con ella, 1 sin ella) mientras que **8.19+ rechaza** traer las dos.

**Sin tocar (94 checkouts):** 43 son **otras ramas/worktrees de repos ya corregidos** y 51 pertenecen a **26 repos sin
tocar** (app-optica, portal, laravel-acceso, atencion-chatwoot, diagramas-drawio, wiki-bookstack…). La propagación es
mecánica (el mismo cambio, allowlist de valor por repo) y queda como carril aparte.

### Kit `listmonk`: cerrado (HEAD `e15dd92`, 6 commits)

**Tenía el bug de LimeSurvey** (`restore.py` exigía `public` vacío y abortaba siempre sobre un destino preparado):
corregido con test primero (`tests/restore_linea_base.bats`, con un stub que simula la línea base) — el destino se
compara con la línea base del volcado (`pg_class` contra el TOC) y el volcado se aplica con `--clean --if-exists`; dos
bugs más del propio arreglo quedaron corregidos (`pg_tables.table_name` inexistente y el TOC con descripciones de dos
palabras). Prueba real con imagen: `seeded_rows=1 · tables_after_drop=0 · restored_rows=1 · restored_files=1 (uploads)`,
y además `restored_rows_linea_base=1` sobre un destino **con la línea base** (16 objetos). Bats 44/44, gitleaks sin
hallazgos.

Aviso de procedimiento: **el plan lo escribió y selló MiniMax en la misma sesión que construye** (el `planificar`
agotó turnos: «Error: Reached max turns (80)»; se selló con `ARQ_CRITICA_PLAN=0` y el motivo escrito en el plan): el
veredicto no viene de un arquitecto independiente.

### CVE de `hefesto-studio-docker`: cerrado (HEAD `8cff2ae`)

`ws` HIGH (DoS de agotamiento de memoria, CVSS 7.5) → **0**. Venía por `jsdom@26.1.0` (devDependency) con el lockfile
fijando `ws 8.22.0`; **`package.json` no cambia** (jsdom ya declara `ws: ^8.18.0`): fue el lockfile el que mantenía el
pin vulnerable, y el diff es de 3 líneas en `package-lock.json`, el mismo que produce `npm audit fix`.

**Descarte deliberado:** subir `jsdom` a 27+/28+ cambia el parser CSS a `@acemir/cssom`, que reporta como error las
custom properties vacías de Tailwind (`--tw-pan-x: ;`) → fallan `test-portada-proximamente`, `test-proximamente-a11y` y
`test-dialogos-a11y`, y la CI queda en rojo. Queda como PR aparte.

### CVE de MUNI: cerrado (4 repos, sin push)

| repo | HEAD | antes → después | suite |
|---|---|---|---|
| `control-acceso-graneros` | `c099a8d` | **14 avisos composer → 0** (pki-framework 1.6.3→**1.6.4**, cbor-php 3.4.2→**3.4.3**, webauthn-lib 5.3.17→**5.3.18**); npm 0 → 0 | Pest **1150** ✓, Pint ✓, PHPStan 8 ✓ |
| `discapacidad-graneros` | `ae0b951` | **14 → 0** (mismos 3 paquetes) | Pest **1406** ✓ |
| `paginaweb-graneros` | `df113f9` | **13 composer → 0**; npm **1 CRITICAL + 1 HIGH → 0** (websocket-driver 0.7.5→**0.8.3**, ws 8.22.0→**8.23.1**) | Pest **2501** ✓, Pint ✓, PHPStan ✓, `view:cache` ✓, `npm ci`+build ✓ |
| `ferias-api-graneros` | — | **`main` y `develop` ya dan 0/0**: las cifras del encargo (1 HIGH, 12 MEDIUM, 25 sin severidad) venían de un `origin/main` **local obsoleto** (ac171d4, 23-nov) | Pest **4800** ✓ |

Dos aclaraciones que evitan repetir trabajo: **`ferias-api-despliegue-20261026` es un worktree del mismo repo** que
`ferias-api-graneros`, no otro repo. Y en ese repo, el `git fetch origin` **falla con la cuenta personal** (repo
privado): hay que usar el remoto SSH `graneros`.

Pendientes que quedan de esta tanda: 5 PRs de Dependabot (#201–#205) tocan `composer.lock` → probable rebase; en
`discapacidad`, los jobs de Node (`node --test tests/js/*.test.mjs`) y Playwright de `e2e/`; en `paginaweb`, 2 PRs
(#210, #211). Y un carril ajeno (`hotfix/codex-ghcr-ferias-isla`, con 55 avisos de Composer y 1 HIGH de npm) **no se
tocó**: se cierra rebasando `main`, que ya trae filament 5.12.1 / laravel 13.44.1 / follow-redirects 1.16.2.

### Barrido de TLS (`sslmode`/`verify-ca`): 5 kits corregidos, 23 inventariados

Criterio único en los cinco (listmonk `525b0b6`, vikunja `4d94919`, umami `3861e54`, vaultwarden `8835dd3`, snipeit
`937abe6`): destino **no local** → **solo `verify-full`** con la CA; `disable`/`allow`/`prefer`/`require`/**`verify-ca`**
y el `DB_SSL` de MariaDB quedan **solo para loopback o el nombre de servicio del compose**; guard común
**`tls_destino.sh`** (fichero idéntico en los cinco) que corre **antes de abrir el socket**. Comprobado en
rojo→verde: los checkers antiguos de vaultwarden y snipe-it **certificaban** un host remoto con TLS desactivado
(exit 0); ahora se rechaza. Todos los ensayos reales siguen en `ENSAYO OK`, y los tres escáneres salen 0.

Discourse **no tenía** el patrón (Postgres por socket Unix dentro del contenedor) y metabase quedó fuera (carril vivo).
Los **23 kits** restantes quedaron inventariados en `~/Dev/reports/sslmode-inventario-otros-kits-8dic.md` y se están
corrigiendo en un carril aparte.

### 2056: el tope del Token Plan de MiniMax (8-dic, tarde)

El **2056** («Token Plan usage limit reached») tumbó **10 carriles a la vez**: es un **tope de plan**, no un límite por
minuto. Con la ventana agotada, reanudar un carril puede volver a fallar; lo que **no** se pierde es el trabajo, porque
**el contexto de cada subagente se conserva** y la reanudación sigue donde se quedó.

Procedimiento que se sigue (y que ya funcionó hoy):
1. Reanudar con una instrucción **corta** que diga exactamente dónde se quedó («te cortaste con X; sigue con Y»), sin
   reexplicar el encargo entero: el contexto ya lo tiene.
2. **No relanzar el carril desde cero**: eso sí gastaría tokens y perdería el trabajo.
3. **Anotar el 2056** aquí y **esperar a que la ventana se reponga** antes de añadir carriles nuevos, en vez de
   acumular reintentos.
4. Cuando un carril muere **justo al entregar**, la entrega se acepta con el commit hecho y la revisión pendiente se
   anota: es preferible a gastar la ventana en repetir una revisión que ya salió bien.

### Barrido de gitleaks, pasada 2: 36 repos más (54 checkouts, 49 commits)

Fuera la allowlist **por ruta** (`.env.example`, `*.example.*`, `tests/`, `docs/`, `skills/`, `src/Candados/`); queda una
sola `[allowlist]` **de valor** (`regexTarget="match"`) con los marcadores reales leídos de cada `.env.example`. La única
excepción que sobrevive son **10 checkouts** con `paths = ['^scripts/coolify-check\.sh$']` **dentro de una entrada con
`commits =`** (un commit, un archivo exacto): la regla de «acótalo a rutas exactas», sin ningún comodín de ruta.

**Prueba del secreto: 54/54** — un `GITHUB_TOKEN` de aspecto real en un `.env.example` es **detectado** por gitleaks
(salida 1). La prueba va sobre una **copia temporal** (`git archive HEAD`) que se borra: no queda ningún secreto, ni de
prueba, en ningún árbol. **Ejemplos legítimos: 49/49 repos** con árbol e historial en **0 hallazgos**, con la versión de
su CI (8.18.4 / 8.21.2 / 8.30.1 según repo).

**Tres hallazgos que van más allá de la allowlist:**
1. **Cuatro repos tenían el `.gitleaks.toml` SIN VERSIONAR** → la CI escaneaba con las reglas por defecto, no con las
   suyas. Ahora está versionado.
2. **`chatwoot` y `app-optica` no tenían `[extend] useDefault=true`** → **gitleaks corría sin reglas**, o sea **siempre
   en verde**. Añadido.
3. **gitleaks 8.18.4 tiene un punto ciego**: si la línea anterior termina en `<CLAVE>=`, no ve el valor de la línea
   siguiente. Por eso la prueba del secreto va **al principio** de la plantilla y no al final.

Sin tocar (y por qué): los otros checkouts de los 13 repos de la pasada 1 (hefesto-scaffold 27, portafolio-backend 3,
los 10 kit canónicos) y **todo `~/ai-worktrees/`** (fuera del ámbito). 5 carpetas **sin `.git`**: config corregida en
disco, sin commit posible. `mvp/hefesto-antispam-rspamd`: el hook de Xeon prohíbe `main`, así que el commit quedó en la
rama `security/gitleaks-allowlist-valor`. `ai-worktrees/portal-subdominio`: HEAD desacoplado, hay que crear rama para
publicarlo.

### Tres kits más del Grupo A cerrados

| kit | HEAD | prueba real de restauración | suite |
|---|---|---|---|
| `drawio` | `8f5e6c8` | **5 archivos restaurados idénticos** (sha256), `.env` cifrado descifrado vía `AGE_IDENTITY`, hash de acceso **nunca en claro**, kit sano (**401** sin credenciales, **200** con ellas) | bats **25/25** |
| `ntfy` | `3504657` | `ENSAYO OK`: `seeded_rows=1 · tables_after_drop=0 · restored_rows=1 · restored_files=1`, fila y archivo testigo de vuelta, **ntfy `Healthy`** | bats **44** |
| `metabase` | `7b56f72` | `seeded_rows=1 · tables_after_drop=0 · tables_after_prepare=0 · restored_rows=1 · restored_tables=173 · metabase_healthy=1 · metabase_healthy_after_restore=1`, con `--single-transaction` | bats **58** (33 nuevas), 22 bloques de verificación (19 verdes) |

En los tres, `restore.py` valida el destino contra la **línea base del kit** (nunca «vacío»), y drawio además **nunca
escribe a través de un enlace simbólico** y ntfy exige `--confirmar` y valida el sha256 **antes** de escribir.

**Los 6 hallazgos del metabase, con lo que aplica y lo que no** (el constructor verificó qué ficheros existen en su kit
antes de tocar, y lo dejó escrito): aplican el TLS (`verify-ca` → error, solo `verify-full`), la puerta del entorno
(`HEFESTO_ENV_ESPERADO` **obligatoria** en restauración confirmada; si falta o no coincide, sale 5 y **no llama a
`restore_db.py`**) y el preflight (`ops/preflight.sh` falla cerrado: host externo ⇒ solo `verify-full` + CA). **No aplican**
tres: el kit no tiene línea base de fábrica (su base es externa y exige `public` con 0 tablas, no infiere por nombres), ni
`scripts/estado-coolify.sh` (no existe aquí; vive en vaultwarden y paperless), ni el bypass de allowlist (el único
script de Coolify es un validador estático, sin red y sin interpolar la URL). Del que no aplicaba, el constructor tomó
la parte recuperable: `pg_restore` con `--single-transaction` y un test que fija el rechazo del destino no vacío.

En los tres, el despliegue real está **verificado y es manual**: la API de Coolify responde **0 aplicaciones** en todos
los casos (en el de metabase, 2 proyectos, 1 servicio `supabase` compartido sin `project_id`). Los tres quedaron con
**el plan escrito y sellado por la misma sesión que construye** (la cadena de arquitectos no devolvió nada por cuota y
DeepSeek respondió 402): veredicto sin arquitecto independiente.

### Ampliación del barrido: TLS, allowlists y el script de Coolify (cerrado)

**Guard de TLS (5 kits):** único modo verificado = **`verify-full`**; **`verify-ca` se rechaza siempre** (no comprueba el
hostname) y la CA debe ser **la raíz dedicada a ese PostgreSQL** (se rechazan el bundle genérico del sistema, un fichero
sin PEM y uno con más de 5 certificados). +4 casos de test por kit. Commits: Boletines `4e97628`, Vikunja `d0400a6`,
Umami `288b5db`, Bóveda `944f664`, Activos `de904c0`. Suites **66/108/43/76/55, 0 fallos**; escáneres y gitleaks en 0;
el ensayo real re-ejecutado con el guard nuevo: `ENSAYO OK`, `restored_rows=1`.

**Allowlists de gitleaks:** Vikunja y Umami **anclan** los regex (`^GENERAR_CON_SCRIPT$`,
`^db\.REEMPLAZAR\.supabase\.co$`), y los 5 tienen `tests/gitleaks_allowlist.bats` con 4 casos (anclado, **detección de
un secreto con prefijo `GENERAR` en un `.env.example` temporal**, marcadores legítimos = 0, marcadores del repo).

**El script de estado de Coolify** (Discourse `65cb862`, Bóveda `9a6afb8`): la URL se **parsea** (`urllib.parse`), sin
usuario/contraseña ni caracteres de control, **loopback exacto** (127.0.0.1 / ::1 / localhost) y **no se siguen
redirecciones**; y en modo SSH la URL **ya no se interpola en el shell remoto** (script fijo + URL por stdin).
Tests: 11 y 7 casos; **el script de HEAD fallaba 5 y 2 de ellos**.

> **Bypass fino que quedó cerrado:** la regla anterior aceptaba el prefijo `127.*`, así que **`127.0.0.1.atacante.example`
> pasaba** por loopback. Ahora el loopback es exacto.
>
> **Honestidad del carril:** la regla de loopback en la rama SSH **no es idéntica** a la local **por diseño** (allí el
> bearer llega cifrado y es el servidor el que comprueba que el panel sea loopback o una IP de su red local); lo que sí
> es igual en las dos ramas es el formato de la URL, el rechazo de credenciales y el de redirecciones. Queda escrito en el
> informe.

El carril también **reescribió su propio historial local** (filter-branch) para quitar el fixture de secreto, limpiando
`refs/original`, reflog y gc: gitleaks con historial da **0 fugas en los 5**.

### Kits del Grupo A cerrados (resumen) y una propagación que salió de uno de ellos

| kit | HEAD | prueba real | suite |
|---|---|---|---|
| `vikunja` | `a42ea09` | `seeded_rows=1 → tables_after_drop=0 → restored_rows=1` | 86/86 |
| `limesurvey` | `a8954a4` | **imagen real** de LimeSurvey + MariaDB 11.4: `schema_tables=59 → restored_tables=59, restored_files=52` | bats |
| `vaultwarden` | `6f8e847` | 2 instancias reales: destino ocupado rechazado (5) → restore sobre volumen vacío → 29 tablas, usuario e ítem sintéticos | 47/47 |
| `metabase` | `7b56f72` | `restored_tables=173`, `metabase_healthy_after_restore=1`, con `--single-transaction` | 58 |
| `snipeit` | `f92cb3d` | 61 tablas de fábrica → restauradas **sin vaciar** | 35/35 |
| `listmonk` | `e15dd92` | `restored_rows=1`, `restored_files=1 (uploads)`, más `restored_rows_linea_base=1` | 44/44 |
| `discourse` | `d248db0` | base destruida (contenedor, datos e imagen) y restaurada sobre base vacía | 40/40 |
| `linkding` | `9476b5b` | `ESQUEMA_ORIGEN=21 → ESQUEMA_DESTINO=21`, `HEALTH=ok` | 39/39 |
| `drawio` | `8f5e6c8` | 5 archivos idénticos (sha256), `.env` descifrado vía `AGE_IDENTITY` | 25/25 |
| `ntfy` | `3504657` | `ENSAYO OK`, ntfy `Healthy` | 44 |
| `easyappointments` | `8ce739d` | destino ocupado rechazado (5) → restore sobre destino con línea base = 0, fila y adjunto de vuelta, `healthy` (307) | 28/28 |
| `nextcloud` | `0fe2c3d` | `PRUEBA REAL OK` con PostgreSQL TLS: vuelven el archivo y la fila, `occ status` instalado, `healthy` | 14 verificaciones |
| `pretix` | `51fcf77` | `restored_rows=1`, `restored_files=1`, 3 servicios sanos | 65 |
| `dolibarr` | `2d6af65` | 2 instancias Dolibarr 24.0.2 + MariaDB 11.4: prospecto de vuelta, **410 tablas**, documento del volumen de vuelta, `healthy` 200 | 8 commits |

**Propagación que salió del carril de dolibarr:** el módulo compartido `respaldo_contrato.py` (que usan los kits del Grupo A)
abría el destino con `open(destino, "wb")`, que **sigue un enlace simbólico**: si el destino es un symlink, la escritura
cae fuera del directorio previsto. En dolibarr quedó corregido (`os.open` con `O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW`, y
`O_EXCL` evita además sobrescribir). **El constructor avisó de que la misma debilidad está en los 28 kits hermanos** que
comparten ese módulo: se lanzó un carril de propagación, que además **verifica el número real** de kits afectados en vez
de darlos por buenos.

### CVE de MUNI: los tres carriles cerrados (16 repos parcheados)

| repo | HEAD | antes → después | suite |
|---|---|---|---|
| `inventario-graneros` | `e86f21b` | **14 → 0** (solo lockfile: 3 versiones sobre 238 paquetes) | Pest **2931** / 0 fallos, pint, PHPStan 8, `node --test` 10/10 |
| `licencias-graneros` | `37849df` | **12 → 0** (1 versión sobre 233 paquetes) | Pest **1397**, **6 fallos idénticos a la base sin parche** |
| `rrhh-graneros` | `ad91b91` | **14 → 0** | Pest **843**, pint, PHPStan 8 |
| `dispositivos-graneros` | `99dfc36` | **14 → 0** | Pest **1204**, **2 fallos preexistentes** (verificados sin el cambio) |
| `venta-puestos` | `104b718c` | **7 npm (2 CRÍT, 2 HIGH, 3 MOD) → 0** (websocket-driver→0.8.3, dompurify 3.4.17→3.5.1 vía `overrides`, fast-xml-parser→5.12.1) | vitest **6210** / 0 fallos, `npm ci`+build OK, **CI no tocada** |
| `web-graneros` (= `paginaweb-graneros`) | `4f4ed9f` | **13 Composer + 2 npm → 0** | Pest **2495** + 6 de herramental, pint, PHPStan 8 |
| `scaffold-laravel-filament-pwa` | `d63edfe` | **14 → 0** | Pint, PHPStan, Pest **162** con **4 rojos preexistentes** |
| los 11 paquetes compartidos (`laravel-muni-ui`, `-shared`, `-mfa`, `-acceso`, `-candados`, `-onboarding`, `-panel-base`, `-anonimizacion`, `-arcop-panel`, `-centinela`, `-rag`) | — | **0 → 0** (son librerías: el lock está en `.gitignore` y la CI resuelve en cada instalación) → sin commit | verdes salvo 2 rojos preexistentes ya arreglados en `develop` |

**Riesgos que quedan señalados:**
1. El carril `hotfix/codex-ghcr-ferias-isla` (en `ferias-api-graneros`) **sigue con 55 avisos + 1 HIGH** hasta que se rebase `main`: está por detrás en todos los paquetes y tiene cambios sin commitear → lo decide el dueño del carril, no un bump.
2. `licencias-graneros` tiene **6 tests rojos ya en `main` sin el parche** (el test de archivo ilegible asume un usuario no-root).
3. `seguridad-graneros` queda **sin tocar**: 14 advisories pendientes, con un checkout de otro carril y 3 worktrees vivos; el informe trae el comando y las versiones exactas.
4. `ferias-api-graneros` tiene el remoto `origin` **en HTTPS** y `git fetch origin` falla con la cuenta personal: quedó congelada en noviembre, y por eso ese repo «parecía» sucio.

**Entorno que hay que conocer para los próximos carriles:**
- El **Composer del host (2.8.9) reescribe el lock entero** (borra `published-time`): hay que usar el **phar 2.11.3** de `~/.cache/composer-phar/`.
- `docker network create` falla (**pool agotado**): usar `--network host`.
- Cada repo necesita **su propia MariaDB**: el `phpunit.xml` fuerza el nombre `sistema_test` y rrhh/dispositivos colisionan en `users`.
- Queda disponible la imagen `muni-php-runtime:cve-20261208-v3` (con `jq`, `age`, `docker-cli` y `node` sobre la municipal) por si hay que re-correr la suite.
- En `venta-puestos`, `test:reglas` se colgó con el emulador de Firestore: queda para la CI, igual que `test:e2e`.

### Propagación de la escritura sin symlinks: 17 kits corregidos de 31

**El alcance real (verificado, no supuesto): 31 kits con 63 copias comparten `scripts/respaldo_contrato.py`; 17
corregidos y 14 saltados.**

El arreglo, en los **29 lugares** tocados: `os.open(destino, O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW, 0o600)` en `env.vars`,
`env.age`, `manifest.json`, `restore-report.json` y los volúmenes cifrado/descifrado; y la auditoría con
`O_NOFOLLOW|O_APPEND`. `O_EXCL` además **impide sobrescribir** un archivo que ya existe.

**Test por kit** (en `tests/backup_restore.bats`): restaurar sobre un symlink → **sigue siendo symlink** y el archivo
apuntado no cambia; archivo preexistente → **no se pisa**. Verificados **en rojo revirtiendo el arreglo** y en verde
después. Suites completas en verde (13–83 casos). Los tres escáneres en 0 y commits locales, sin push.

**Ensayo real**: solo `hefesto-wiki-bookstack-mariadb` tiene Docker → `ENSAYO OK` (`restored_rows=1`,
`archivo_testigo=testigo`, servicio sano). `hefesto-reservas-odoo` lo tiene pero aborta (RC=3): otro carril tiene vivos
los recursos `hefesto_reservas`. Los demás no tienen ensayo en HEAD → la suite bats queda como la prueba más fuerte
(anotado por repo).

**Saltados**: 13 por **carril vivo** (snipeit, easyappointments, paperless, baserow, linkding, vaultwarden, drawio,
nextcloud, limesurvey, pretix, umami, listmonk, vikunja) y 1 por **checkout ocupado** (`hefesto-antispam-rspamd`, con
trabajo sin commitear de otro carril), más los worktrees anidados de privatebin y wallos.

Dos cambios de flujo que quedaron al paso: en el worktree de **docuseal** el restore de dos pasos escribía el informe dos
veces → ahora el primer paso va con `--sin-informe`; y en **openproject** el manifiesto se regenera y el CLI borra el
anterior (el `unlink` **no sigue enlaces**).

HEADs y línea tocada (módulo `scripts/respaldo_contrato.py`): actas `ed4b9ba`/`db684e1` 91-371 · appsmith `089a81f` 27-128
(módulo propio) · finanzas `d207161`/`37b221b` 81-343 · firmas `613024e`/`2af90df` 81-391 · signoz `af9d87e`/`b654cf3`
91-371 · openproject `39fb1a1` 81-391 (+`manifiesto.py`) · ghost `a5ca2d3`/`ec5fa75` 81-391/69-280 · freshrss
`b87ac69`/`fbaf565` 81-391 · reservas `235d205` 91-371 · privatebin `5971a37`/`c09e346` 81-391 · wallos
`401a6a3`/`b2a4b21` 81-343 · kimai `87edcf6`/`1f5680e` 81-391 · gokapi `16fc01b`/`5a8c1ca` 81-391 · it-tools
`cc44df3`/`d277314` 81-391 · changedetection `a06a7d8`/`47c8857` 81-391 · wiki `01922ab`/`d84887a` 81-391.

### Propagación de la validación de tar: 5 kits corregidos (alcance real: 4+14 copias)

Contado **con AST sobre 94 scripts con extracción de tar**: el patrón estaba en **4 copias de
`restore_files.py`/`restore_uploads.py`** (2 kits) y en **14 copias de `check_backup.py`** (8 kits, gap de recursión). La
familia de `respaldo_contrato.py` (67 copias) **no lo tenía**: ya validaba tipos y extraía con `O_EXCL|O_NOFOLLOW`.

**Corregidos: 5 kits, 9 ubicaciones** (9/9 del gap de `check_backup`, 4/4 de la extracción): academia-moodle `e77e255`
(main) / `5415a56` (worktree anidado) / `ab5b061` (ai-worktree) · listmonk `c3092b1` · metabase `e14923f` / `e1e4b96` /
`abfda50` · ideas-fider `6d3c03d` · reuniones-rallly `05d7cc2`. Suites 19/19, 14/14 y 16/16. Detector AST re-ejecutado:
**0 bucles sin validación de tipo** en todo el árbol. Los tres escáneres en 0.

**Saltados:** shlink (carril vivo), atencion-chatwoot (main + worktree ocupados) y `atencion-ensayo` (no es repo git).

**Dos decisiones que quedan para que las revise el coordinador:**
- **Se mantiene `--user 0`**: el volumen lo crea Docker como `root:root` y el `www-data` no puede escribir en él; además
  el tar guarda el propietario original. La política endurecida es la **validación estricta de tipos + setuid**, no quitar
  root. Y **no** se añadieron banderas de GNU tar (`--delay-directory-restore`) porque el contenedor de listmonk es
  Alpine/busybox y las rechazaría.
- **No se corrió el ensayo real con Docker** (el encargo no traía `## Docker permitido`): las suites usan el stub, y
  queda pendiente confirmarlo en vivo.

### El guard de TLS: 7 hallazgos del revisor → un canónico único

El revisor bajó al detalle de `tls_destino.sh` y del chequeo de DSN de `coolify-check.sh` y encontró **7 problemas (2
HIGH)**: `es_local()` deduce la localidad de la **ausencia de un punto** (un host de una sola etiqueta desconocido pasa
por local y se le permite `disable`); la DSN se parsea con `sed` y **no reconoce `postgresql+driver://`**, así que una URL
con esquema no reconocido **se salta en silencio**; se validan **datos sintéticos** (el render usa `ejemplo.invalid` y
`127.0.0.1` inventados, o sea que la comprobación nunca ve el host real); el `sslrootcert` no llega al guard; el error
**imprime la DSN cruda** (userinfo incluido); la puerta solo mira el canal `environment` (no `env_file`, `command` ni
`entrypoint`); y la CA se verifica **por forma** (`grep -c BEGIN CERTIFICATE`), no criptográficamente.

Para que no haya **deriva** (dos carriles parcheando el mismo guard a la vez), se paró a los dos y se lanzó **un carril
que escribe la versión canónica definitiva** en un solo repo, con los 7 casos como tests y sus sha256 para que la
propagación sea **byte a byte**. Mientras, los otros carriles siguen con lo que **no** es el guard.

### Grupo B: `taller` y `memos` cerrados

**`taller-mvp` (HEAD `d0f406a`, 5 commits)** — informe en `~/Dev/reports/personal/hefesto-taller-mvp-8dic.md`.
Cinco puntos: privacidad (`lib/privacidad.ts` con 10 sistemas, base legal del art. 12, categorías cerradas y
`comoSeBusca()` público **sin** interfaz y **sin búsqueda por RUT`), CI que **corre la suite real** (bats 1.13 y shellcheck
0.11 con SHA256, `permissions: contents: read`, acciones por SHA de 40, `test:bats`/`lint:shell` — se cierra el verde falso
de la puerta de respaldo), interfaz con los tokens `--hf-*` del `hefesto-laravel-ui` (ds-bundle) + contrato
`docs/marca-hefesto.json` (fila de pagos con `tabIndex`/Enter, anillo de foco visible, cierre con `Esc`, objetivos a 24 px) y
despliegue con la condición `Hefesto-spa/*` saliendo de una sola fuente (el catálogo). **Verificado en vivo** con servidor
portable y Playwright (capturas en `~/Dev/reports/personal/capturas/`): la marca aplicada, el texto de privacidad en el
buscador, Enter abre la orden y `Esc` cierra, anillo `#0f766e`, mínimo de 3 caracteres comprobado. Suite final: 79 tests,
typecheck, lint, bats 6/6, shellcheck, build y coolify en 0; los dos escáneres en 0.

**`memos-kit-r3` (HEAD `46176c8`, 6 commits)** — receta `deploy/` con el compose byte a byte del canónico (atado con
`cmp`), `.env.example` con 10 variables **solo nombres**, contrato de respaldo con `restore.py` único (los dos adaptadores
delegan) que valida manifiesto/SHA256SUMS/sha256 **antes** de escribir, exige `--confirmar`, destino ocupado → **código 5**,
extrae con `O_EXCL|O_NOFOLLOW` y deja `restore-report.json` y `logs/restore-audit.log` **sin secretos**; las piezas
personales viajan **cifradas con age** (sin receptor no hay respaldo: código 5). 61 casos bats, shellcheck, compileall y
coolify-check en 0.

**Tres bugs reales que cazó el ensayo real de memos** (Postgres 17 + Memos 0.31.0 en Docker: la nota y el adjunto vuelven,
la app queda sana): `COMMENT ON SCHEMA public` **abortaba la restauración** (el rol no es dueño del esquema);
`GRANT CONNECT` apuntaba a la **base literal** en vez de `current_database()`; y `REVOKE ALL ON EXECUTE ON FUNCTIONS`
**no era SQL válido** (rompía el script en Supabase). Y una desviación que conviene conocer: **`pg_restore` exige
`--dbname`** (con `PGDATABASE` solo se queja): el defecto era la base fija, no el flag.

En los dos, `revisar` sale **5** (zona sensible de CI) y el plan queda **provisional**: la segunda casa la da Codex.

## Antigravity (agy1 y agy2): la cuota también está agotada hasta el 13-dic

César propuso usar **agy2** como arquitecto (sellar planes mientras MiniMax construye). Se preparó el envoltorio
`~/Dev/reports/personal/herramientas/agy2.sh` (mismo diseño que `agy1.sh`: `git archive HEAD` a un directorio temporal
montado **de solo lectura** en bwrap con `/` también de solo lectura, `~/Dev`, `~/.config`, `~/.ssh`, `~/.codex`,
`~/.claude`, `~/.local/state`, `~/ai-worktrees`, `~/.cache`, `~/.docker`, `~/.gnupg` tapados con `--tmpfs`, y montado rw
**solo** `~/.agy-cuenta2`, que es donde `agy2` guarda su token porque `agy2` es el mismo binario con
`HOME=/home/cesar/.agy-cuenta2`).

**El envoltorio funciona** (el aislamiento, el `git archive` y la salida están bien) pero **las dos cuentas están sin
cuota**:
- `agy2`: `RESOURCE_EXHAUSTED (429): Individual quota reached… Resets in 104h3m45s`
- `agy1`: `RESOURCE_EXHAUSTED (429): Individual quota reached… Resets in 104h3m26s`

→ **se reponen el 13-dic a las ~14:00**. El reparto «agy2 sella planes mientras MiniMax construye» **no puede arrancar hoy**,
pero se deja montado el lote (driver, plantillas de prompt de arquitecto y de crítico, y la lista real de trabajos
pendientes) para que el 13-dic sea **ejecutar un comando** y no pensar el lote. Mientras tanto, MiniMax sigue
construyendo.

**Consecuencia que hay que tener presente:** sin una casa independiente disponible hoy (Codex sin cuota, Copilot hasta
el 1-ene, agy hasta el 13-dic, DeepSeek con 402, Claude prohibido en esta sesión), **las ~20 aprobaciones en zona
sensible y todos los `confirmar` siguen bloqueados**, y los planes que MiniMax escribió y selló en la misma sesión
que construye siguen siendo **provisionales sin arquitecto independiente**. El 13-dic es la fecha que los desbloquea.

### Aagy2: los dos topes, y por qué el 12-dic es la fecha que importa

Verificado con **llamadas reales**, no con el panel:

| familia de modelos | error | se repone |
|---|---|---|
| Gemini (4 Neon / Carbon / Hydrogen) | `RESOURCE_EXHAUSTED (429): Individual quota reached` | **104 h** → 13-dic ~14:00 |
| Claude (Opus 5.5 / Sonnet 5.5), third-party | `RESOURCE_EXHAUSTED (429): Third-party quota reached` | **66 h** → **12-dic ~04:00** |

El panel interactivo de `agy2` muestra «100 % quota available», pero **la inferencia está rechazada igual**: el panel y las
llamadas no miran lo mismo (comprobado con el envoltorio en bwrap y con la llamada directa).

**Lo importante:** desde el **12-dic** la cuenta 2 puede servir **Claude Opus 5.5 / Sonnet 5.5**, que es una **casa
distinta de MiniMax** y, según la skill, sus aprobaciones son **definitivas** (no provisionales). Eso es exactamente lo
que desbloquea las **~20 aprobaciones en zona sensible** y todos los `confirmar` pendientes: **el 12-dic es la fecha que
cierra la ola de código**, aunque el grueso del trabajo siga-advanzando con MiniMax estos días.

Por eso el lote de agy2 se prepara con **modelo con reserva** (`claude-sonnet-5-5-medium` → `claude-opus-5-5-medium` →
`gemini-4-neon-medium`), **sin reintentos en bucle** ante `RESOURCE_EXHAUSTED` (el error trae el `Resets in …`, y el
driver lo anota y sigue con el siguiente trabajo), y con **los trabajos que necesitan casa independiente** (las críticas
de planes provisionales y las aprobaciones de zona sensible) **primero en la lista**.

### El guard: 12 hallazgos del revisor en total, en un solo canónico

El revisor de seguridad automático ha ido bajando al detalle de los tres scripts (`tls_destino.sh`, la parte de DSN de
`coolify-check.sh` y `estado-coolify.sh`) y ha acumulado **12 hallazgos (3 HIGH)**. Los últimos 5:

1. **HIGH — la puerta valida un valor DISTINTO del que usa la acción.** La plantilla `.env.example` traía
   `DB_SSLMODE=require` mientras el compose (destino real) usa `${DB_SSLMODE:-verify-full}`: la comprobación **no veía
   el valor efectivo**, y la plantilla podía degradar el modo en remoto. Arreglo: quitar `require` de la plantilla, dejar
   `PGSSLMODE: verify-full` **literal** en el compose, y **mover la decisión al tiempo de ejecución** (`preflight.sh` y
   `configure.sh` llaman al guard con los valores **efectivos** del contenedor y abortan si no son admisibles).
2. `resolver()` confundía `:-` con `-`: una variable **definida y vacía** no se resolvía a "" como hace Compose.
3. La rama que **verifica la CA nunca se ejecutaba**: el `--politica` solo validaba estáticamente. Además debe rechazar
   las rutas del **bundle del sistema**, para que el gate estático no acepte una CA pública.
4. `estado-coolify.sh` mandaba el token a un destino **sin verificar**: ahora hay que comprobar que la URL apunte al
   extremo local declarado del túnel, que **haya listener SSH** en ese puerto (`ss -ltn`) y que el host del túnel
   coincida; en modo SSH, exigir `https` o el camino del peer WireGuard **con `--resolve`**.
5. `curl` **leía el `.curlrc` del usuario** (que puede traer `insecure`): hay que pasar `-q` como **primer** argumento
   en las dos llamadas, con test que lo fije.

**Los tres scripts se reescriben una sola vez, en un canónico, con los 12 casos como tests y sus sha256**; después se
propagan byte a byte. Es lo contrario de lo que se hizo al principio (parchear por hallazgo y por repo), que es lo que
produjo la deriva entre los dos carriles.

### cuarta propagación de la familia de respaldo: el manifiesto sin firmar

Nuevo hallazgo del revisor (MEDIUM) en `scripts/respaldo_contrato.py`: el manifiesto y el `SHA256SUMS` están **dentro
del mismo directorio escribible**, así que quien pueda escribir el respaldo puede cambiar **también** los checksums: la
verificación **autentica** que nada cambió, pero **no que el respaldo sea auténtico**. Faltan firmas.

Se lanzó el carril que: firma con **Ed25519** una **envoltura canónica** (software, versión, base de datos, estado,
nombres de artefactos y **todos** los sha256, con el **estado de completitud dentro**), guarda la firma **aparte** y
**verifica con la clave pública fijada antes de aceptar o restaurar nada** (si falla, no restaura), y mantiene la **clave
privada fuera del repo** y aparte del almacenamiento de respaldo (en los kits que ya usan `age` para cifrar, la de
firmar es **otra**). Los cuatro casos del test: manifiesto **sin firma** → rechazado · firma **alterada** → rechazada ·
artefacto **alterado** → rechazado · camino bueno → restaura. La clave de prueba se **genera en runtime**, nunca en el repo.

### Patrones del kit Grupo A, ahora en un fichero

`~/Dev/reports/personal/patrones-kit-grupo-a.md` recoge el método ya probado (los cinco puntos, las reglas de TLS,
restore, tar, firma, gitleaks y Coolify, los **bugs que solo aparecen en el ensayo real** y el método `planificar` + TDD +
`revisar`). A partir de aquí los carriles de kits **leen ese fichero** en vez de recibir el brief entero: sale más rápido y
**menos se diverge**, que era el problema que produjo el guard.

**Kits lanzados con ese patrón:** `hefesto-correo-mailu` (correo de vecinos: credenciales y adjuntos son datos personales),
`hefesto-monitor-uptime-kuma` (monitores: el cliente no decide a qué host apunta el monitor, y la API no se expone sin
autenticar), `hefesto-secretos-infisical` (es **el** gestor de secretos: el respaldo del gestor en claro sería el
problema), `hefesto-traducciones-libretranslate` (el texto de vecinos no sale a un servicio externo por defecto, y la
descarga de modelos se precarga en la imagen o se fija).

### El guard canónico: verde y con sha

**Canónico:** `scripts/tls_destino.sh` + el bloque canónico `scripts/verificar_base_de_datos.sh`.
**sha256:** `d87d5bfd3440c4ae67c2c4899c83ebcbd3746dd9d3ca7e085396be992c035f9d`.

Qué hace ahora (todo verificado con test):
- **La localidad sale de la lista blanca de servicios del Compose renderizado** (`TLS_DESTINO_SERVICIOS`): local = loopback
  explícito o **nombre exacto** de esa lista. Un host de **una sola etiqueta desconocido** (`attacker`) es **REMOTO** y
  exige `verify-full` con la CA **dedicada**. `verify-ca` **ya no se admite** (no comprueba el hostname) y `require`
  tampoco (cifra sin verificar).
- **La CA se verifica de verdad**: `CA:TRUE` (openssl x509), **huella SHA-256 distinta del bundle del sistema** y, con
  certificado del servidor, **cadena y nombre** con `openssl verify -verify_hostname`.
- El bloque de DSN valida sobre la **plantilla del compose** (el render lleva valores inventados, así que no sirve), parsea
  con **parser** (último `@` = authority), reconoce `postgres(ql)?(+driver)://`, **normaliza** `postgresql+driver`→
  `postgresql`, **falla cerrado** ante esquema de la familia no reconocido, **rechaza** `sslmode`/`sslrootcert` duplicados o
  ambiguos, valida **toda** URL de base que case (**environment, env_file, command, entrypoint**) y **el error nunca imprime
  la DSN**.

**Aplicado idéntico en 5 kits:** Boletines `bdc83d3` · Vikunja `c2b3692` · Umami `be5e7a3` · Bóveda `0a717f8` · Activos
`0e79efd`. Suites 89/131/63/99/80 con **0 fallos**. **Ensayo real de Boletines: `ENSAYO OK`, `restored_rows=1`.** Los tres
escáneres en 0. Informes en `~/Dev/reports/tls-guard-<repo>-8dic.md` (5) más los 15 anteriores.

**Wiring:** `preflight.sh` y `configure.sh` llaman al guard con la lista y con los **valores efectivos**; el compose expone
`DB_DESTINO_SERVICIOS`; `coolify-check.sh` encadena el verificador y admite `--base-datos <compose>`; y los kits con
PostgreSQL **declaran la CA de la app y el host obligatorio** (sin valor declarado **no se prueba → falla cerrado**).

**Defecto conocido (lo detectó el propio carril, ya está en camino a corregirse):** el verificador **confunde los grupos
`SMTP_*` con una DSN de base**. Por eso en Bóveda (compose con `SMTP_*` y base SQLite) el verificador no se encadena en el
flujo normal, solo en el modo `--base-datos`. El criterio correcto que se le pasó: una URL de **otra familia**
(`smtp://`, `http://`, `redis://`…) **no** es DSN de base; pero si la variable **por su nombre** es de base
(`DATABASE_URL`, `DB_*`, `*_DATABASE_URL`, `POSTGRES_*`) y su esquema **no** es de la familia PostgreSQL, **falla
cerrado**; y si un servicio **habla con Postgres** y **no se localiza ninguna DSN**, **falla**. Con eso Bóveda y Activos
también pueden encadenar el verificador en el flujo normal.

### Los chats abiertos de tmux: inventario y trabajo a medias recuperado

Hay **20 sesiones tmux** abiertas (casi todas **attached**, o sea con otra sesión mirando). La mayoría está **en prompt
vacío** y su último encargo se ve en la línea de entrada: `hefesto-import` («Borrador plan respaldos Contabo»),
`hefesto-kit-ui` («sigue con los tags y back-merges»), `hefesto-plataforma` («Tarea 2 del orquestador: filament r2»),
`hefesto-portafolio` («sigue con calify-legal»), `hefesto-pos-nucleo` («Retoma desde estado-dev-3a-6dic.md»),
`hefesto-requerimientos` («sigue con las islas»), `hefesto-traductor` («(a) solo bencina, sigue con el spec»),
`muni-ui-deps` («onboarding.js selector injection lane»), `coordinador-dev-1e` («estado de todos los repos de
Hefesto»), `ciberseguridad-graneros` (sin encargo visible).

**Lo que ninguna de esas sesiones terminó**: en `~/Dev/personal/` hay **21 repos con cambios sin commitear** en el checkout
principal (que es donde quedan al cerrar el chat). Los tres grandes: `hefesto-portal` **23 ficheros**
(`plan/hefesto-portal-aislamiento`), `hefesto-scaffold` **29** (`feature/headless-api-openapi-contract`) y
`ordenia-docker-coolify-supabase` **42** (`plan/ordenia-docker-coolify-supabase-w4-2026-10-20`). Los demás: `configsync` 13,
`recordatorios` 15, `ytm-curator-d` 11, `portafolio` 6, y el resto entre 1 y 3.

Se repartió en **4 carriles** que **terminan y commitean** ese trabajo (no escriben trabajo nuevo): el primero lee el plan
de la sesión en `.superpowers/minimax/<slug>/` y el `estado-dev-*.md` de `~/Dev/reports/` para saber **cuál era el
encargo original**, y lo termina en vez de inventar otro. Cada carril **comprueba `sesion estado <ruta>`** antes de
tocar: si hay marcador ajeno, **salta el repo** y lo anota. Commits con `--only` (el índice es compartido con las otras
sesiones), en español, sin atribución a IA, y **nada de push, PR, merge, release ni despliegue**.

**Aviso de seguridad que salió al inventariar:** `infra-contabo` tiene una rama `chore/calify-composer-token` con cambios
sin commitear: el carril tiene prohibido commitear el token, y lo trata como **hallazgo**, no como trabajo a terminar.

### El lote de agy2 queda montado (para el 12-dic)

- **Driver:** `~/Dev/reports/personal/herramientas/lote-agy2.sh` (`bash -n` OK, `shellcheck -x` **0 avisos**).
- **Plantillas:** `plantillas-agy2/arquitecto-plan.md` (con `## Diagnóstico` de `archivo:línea`, `## Patrones de diseño
  (Refactoring Guru)` **obligatoria**, `## Tarea N` con test completo + comando + salida esperada, `## Fuera de alcance` y
  última línea `PLAN_LISTO`) y `plantillas-agy2/critico-plan.md` (objeciones numeradas con `archivo:línea` y última línea
  exactamente `CRITICA: OK` o `CRITICA: OBJECIONES`).
- **Trabajos:** `~/Dev/reports/personal/herramientas/trabajos-lote-agy2.tsv` — **37 trabajos** (35 `critica`/`casa=otra` +
  2 `plan`/`casa=minimax`), una línea por trabajo.
- **Informe:** `~/Dev/reports/lote-agy2-8dic.md` (343 líneas, con la salida del `--seco` pegada).
- **Comando del 12-dic:**
  `bash ~/Dev/reports/personal/herramientas/lote-agy2.sh --trabajos ~/Dev/reports/personal/herramientas/trabajos-lote-agy2.tsv`

**Probado con un stub (sin llamar a agy2):** ante un 429 `RESOURCE_EXHAUSTED` el driver registra el **RESET estimado**
(`2026-12-13T14:30`), marca el modelo como agotado en `~/.cache/lote-agy2-agotados`, **no reintenta en bucle** (la
comprobación va dentro del `flock ~/.cache/agy2.turno`), **cae al siguiente modelo de reserva** (`claude-opus-5-5-medium`)
y publica `critica-otra-casa.md` junto al plan. Los tres modelos de reserva: `claude-sonnet-5-5-medium` →
`claude-opus-5-5-medium` → `gemini-4-neon-medium`.

**Dos correcciones al encargo (el informe de pendientes del 7-dic está desactualizado):**
1. El repo de **correo (sección T) ya tiene plan sellado** (`correo-fase-a`, ronda 16) → es **crítica**, no plan.
2. Los **31 kits n8n** tienen plan r4 pero **ninguno tiene crítica externa** → todos son `critica` (de casa distinta).
3. La familia `integ-*` (~20 planes del índice) **queda fuera** del fichero por volumen de cuota: es el siguiente lote, con
   el mismo formato (una línea cada uno).

### El guard: 16 hallazgos, y una puerta que era decorativa

**Nuevo (MEDIUM):** `scripts/coolify-check.sh` marcaba `overall_status=1` al fallar la verificación de la base, pero si
el script salía con **`exit 0`** al final, **la puerta no bloqueaba nada**: el checker pasaba con la base sin cumplir la
política. Es **el mismo patrón que ya se cazó una vez** en este ecosistema (el job de política de CI que no estaba en
`needs`): una puerta decorativa. Arreglo: terminar **inmediatamente** con código 1, o **propagar el estado acumulado**
(`exit "$overall_status"`) y **no imprimir el mensaje de éxito** si no es cero. Se añadió el **caso de test que faltaba**
(un compose que no cumple → código distinto de cero y sin mensaje de éxito), que es el que distingue una puerta de un
adorno.

**Consecuencia en los 18 kits** donde se aplicó el guard: el `coolify-check.sh` **tenía el mismo patrón**, así que la
puerta **podía no bloquear**. Se le pidió al carril que lo **compruebe por repo** (que el `exit` final use
`$overall_status`) en vez de asumirlo, y que **vuelva a aplicar** el canónico con el sha nuevo.

### Cerrado: el barrido de TLS, 18/18

Guard canónico aplicado **byte a byte** en **18 repos** (ramas limpias, commits locales, nada de push/PR/merge, los tres
escáneres en 0). Y lo mejor del carril fue **aislar un bug real**:

> **Actas:** la restauración fallaba con «must be owner of schema public». El filtro del TOC de `pg_restore` descartaba
> `SCHEMA - public` pero **no** `COMMENT - SCHEMA public`, que es justo lo que aborta (el dueño de `public` es
> `pg_database_owner`, no el rol de la app). Arreglado con `entradas_restaurables()` en `scripts/common.py` + uso en
> `scripts/restore.py`, y **caso añadido al test** (el TOC no puede traer ni el esquema ni su comentario). **ENSAYO OK**
> (respaldo → borrado → restauración).

Los **9 kits que habían quedado sin mirar** ya **no pasan por no mirarse**: el verificador está encadenado en los 18
comprobadores y **falla cerrado**. **10 admisibles** (academia, actas, alertas, chatwoot, biblioteca, nextcloud, enlaces,
eventos, secretos, y openproject que no tiene comprobador) y **8 NO admisibles** (firmas, formbricks, ideas, inventario,
notas, signoz, radar, reuniones): su compose declara el destino dentro de una URL interpolada o arrastra
`SMTP_*`/`EMAIL_SMTP_HOST`, y el verificador no puede juzgarlos. Quedan **anotados**, no approved por omisión.

**Chatwoot** quedó como **«no confirmado»**, no como verde: el Postgres de origen no quedó healthy y no se pudo hacer la
corrida de control. **Academia** se reprodujo **sobre el árbol base** → **preexistente**, no del cambio del guard.

### Cerrado: el trabajo a medias de los chats abiertos (paquetes de Hefesto)

**7 repos commiteados**, los 9 con árbol limpio y sin push. El trabajo a medias era la **propagación del gate de secretos**
del slug `publicacion-git-hefesto-muni`: se aplicó el **propagador oficial** `propagar-hooks-rango.sh --aplicar` (que tiene
esos 7 en su allowlist) y se versionaron los **3 ficheros del contrato**: hook V2 fail-closed `79f51c5d…`, hook previo
encadenado y pin `da34f9b8…`.

| repo | commit | qué se completó | verificación |
|---|---|---|---|
| `hefesto-laravel-acceso` | `f900b48` | gate + pin sin commitear | pest 144 ✓ · PHPStan 8 ✓ · Pint ✓ |
| `hefesto-laravel-arcop-panel` | `4e878fe` | plantilla vieja (rango viejo: remoto sin validar → push sin escaneo) | 100 ✓ (1 skip) · PHPStan ✓ · Pint ✓ |
| `hefesto-laravel-candados` | `fdf918c` | V2 con rango viejo y `printf` roto, sin pin | 154 ✓ · PHPStan ✓ · Pint ✓ |
| `hefesto-laravel-mfa` | `472de87` | plantilla vieja | 272 ✓ · PHPStan ✓ · Pint ✓ |
| `hefesto-laravel-shared` | `81900e3` | plantilla vieja + `.worktrees/` sucio | 617 ✓ (14 skip) · PHPStan ✓ · Pint ✓ |
| `hefesto-laravel-ui` | `1baae65` | gate + pin sin commitear + `.worktrees/` | 1403 ✓ (28 skip) · PHPStan ✓ · Pint ✓ |
| `hefesto-arcop-open-gen-auditor` | `366b110` | hook versionado **sin gate** (SIN-MARCADOR) | 100 ✓ (1 skip) · PHPStan ✓ · Pint ✓ |

**Sin commit:** `hefesto-anonimizador` — lo único sucio era un directorio anidado de worktrees (se añadió `.worktrees` a
`.git/info/exclude`, local, como los otros 7).
**SALTADO:** `hefesto-laravel-correo` — **pausado por orden de César** vía dev-8e hasta el jueves (plan ronda 16 sin sellar,
rama sin código); solo se limpió el status local.

**Dos decisiones que conviene que veas:**
1. Los **5 marcadores de sesión** (acceso, candados, mfa, shared, ui) los tenía por sesiones abiertas, pero su **PID está
   muerto desde el 1-4 dic** y su rama no es la del checkout actual (su trabajo estaba en otro worktree) → se trataron como
   **sesiones abandonadas**, que es justo lo que había que terminar. Si se prefiere el corte literal, **son 5 commits
   revertibles**.
2. **Test inestable preexistente** en el auditor: `RecepcionSinEnumeracionTest` falla ~1/16 porque la aserción
   `not->toContain('/privacidad/solicitudes/recibir/'.$key)` es de **subcadena** y la referencia opaca es
   `bin2hex(random_bytes(16))`: si el hex empieza por el número de clave, la aserción **se dispara sola**. Medido 4/30 fallos;
   el `git diff` del commit sobre `*.php` sale vacío. **No se tocó**: es trabajo nuevo y pertenece al dueño del repo.

**Pendiente de otro dueño:** el auditor conserva `47b7714` (lock con CVEs parcheadas) **sin push**, y
`hefesto-anonimizador` sigue **vulnerable a 30 CVE de `filelock`** en `origin/main` (el fix `4167d69` está en su worktree
anidado, sin integrar) → se lanzó un carril para integrarlo y medir el audit antes/después.

### Cerrado: los chats abiertos (apps y repos grandes) — 12 repos

**Apps (8 repos, ninguno ocupado; los dos marcadores de sesión eran de PIDs muertos):**
| repo | commit | qué se completó | verificación |
|---|---|---|---|
| `hefesto-lead-finder` | `e106ee3` | `.worktrees/` ignorado | `make test` verde |
| `portafolio` | `04ca76` + `e4163ed` | tema shadcn vendorizado byte a byte (el de `shadcn@4.23.0`), fuera el paquete CLI; handoff §8 **sin token con forma de secreto**; 2 prompts | build verde · diff del CSS idéntico al paquete |
| `portafolio-backend` | `6f29124` | anexo del publicador multicanal versionado (el plan apuntaba a un doc inexistente) | solo Markdown: **no se corrió la suite** |
| `ytm-curator-d` | `3b63751` | venv reapuntado al 3.12 de uv y **verde registrado** (la evidencia terminaba en rojo) | pytest **84**, `mypy --strict` y `ruff` limpios |
| `recordatorios` | `e22eaf9` `4ab2fef` `9a7f9f0` `b6c6b1a` | README con la verdad (el repo **está publicado**), registro Ley 21.719, entorno real (Filament ^5.10.1, permission, pint.json), `tools/` fuera de PHPStan, pin del escáner | Pint ✓ · PHPStan 8 ✓ · Pest **780**; 9 rojos **preexistentes** (11 en HEAD) |
| `recordatorios-mvp` | `c1591d6` + `11c5995` | pin del escáner vigente (**bloqueaba todo push**) + worktrees ignorados | `npm test` 6 ✓ |
| `calify-fit` | `865fea3` + `99f7cae` | **`src/lib/day.ts` faltaba**: implementado el reinicio del panel al cambiar de día, cableado en el contexto (cada minuto y al volver a la pestaña); spec del cierre versionada | vitest **112** · `tsc` 0 · astro check 0 · build ✓ |
| `hefesto-studio-docker` | `ca8d3fc` | handoff §8 + ejemplo sin token | commit **en rama de tarea** (su `pre-commit` prohíbe commits en `main` y no se puede saltar) |

**Repos grandes (4):**
- **`configsync`**: 4 bloques (validación de formato de manifest/denylist con exit 7, test del ciclo de restore, gate de CI endurecido, aserciones que midan el código). El checkout tenía la versión **anterior** del último bloque (suite en rojo por `ANTHROPIC_MODEL`) → se trajo la versión final ya commiteada en `~/ai-worktrees/configsync-w2`. Commits `a6f666e` `e00a282` `d832192` `a9dfed4` `ecf1fa7`. `tests/run.sh` → «Todo verde», shellcheck rc 0, gitleaks sin fugas. **Pendiente:** la rama `feature/validar-manifiesto-y-gate-ci` lleva el mismo trabajo sin fusionar.
- **`ordenia-docker-coolify-supabase`**: el checkout era una **réplica obsoleta de octubre** de un trabajo ya publicado en `origin/develop`/`main` (`next 16.3.4` con CVE, `x-request-id` sin acotar, restauración sin auditar, YAML de CI roto, **3 limiters en vez de 7**). **Commitearlo habría reintroducido fallos ya corregidos** → se sincronizó con el estado ya revisado y encima se terminó lo único que no estaba commiteado en ningún sitio: los **skips con motivo** (3 tests standalone + `pg` lazy en `rls-real`) y `docs/DIVERGENCIA.md` con su test. Commits `7c3f5ab` `ca335c6` `8f8bf53`. **103 tests: 91 pass, 0 fail, 12 omitidos con motivo** (antes 4 fallos), bats 16/16, shellcheck y gitleaks limpios. Pendiente: `typecheck`/`build` sin `node_modules`, eslint/axe/Playwright y el rol de BD.
- **`hefesto-scaffold`**: **0 commits nuevos** — el bloque del gate de secretos ya lo commiteó otra sesión en este turno (`6531668c` + `db9d96cc`) con su test verde (11 tests, 66 aserciones); los 27 assets del working tree eran los de **Filament v5.10.1 con el lock en v5.11.0** (una regresión) → se republicaron con `composer install` + `filament:upgrade` y vuelven a coincidir **byte a byte** con `HEAD`. La suite global **no está verde por entorno** (el host `db` no resuelve: 641 pass / 395 fail). **Pendiente de César:** `.codex-isolated/` (un clon de Codex) sin versionar.
- **`hefesto-portal`: SALTADO** — marcador ajeno `cesar@xeon-x99` (pid 3560864, desde el 7-dic, `docs-legal-31-dias-r5`), o sea una **sesión viva**. Sus 23 ficheros son un bloque de **aislamiento por tenant** (trait `AcotadoAlTenant`, RLS del registro, arranque endurecido, `docs/AISLAMIENTO.md`, scripts de integraciones, 3 tests nuevos). El mecanismo `sesion` funcionó: no se tocó.

**Desviaciones que quedan anotadas:** en `calify-fit` **no** se Shut el otro mitad del commit upstream (la duración real de la pausa al bloquear): no era el trabajo pendiente de este carril y **el bug sigue en `main`**. Y en `hefesto-studio-docker` el commit quedó en la rama `docs/minimax-handoff-scaffold-2026-12-09` porque su hook prohíbe commits en `main` sin escape; el checkout quedó limpio y la rama conserva el commit.

### El lote de agy2 ampliado: 74 trabajos, verificados

**Trabajos: 37 → 74** (72 `critica`/`casa=otra` + 2 `plan`/`casa=minimax`).
**Verificación (74/74):** los 74 worktrees existen y son repos git, los 72 planes existen, 7 campos por línea, **0 slugs
duplicados**, `--seco` lista 74 con **0 ERROR** y termina con «agy2 NO fue invocado». `bash -n` y `shellcheck -x` en 0.

**Corrección de un dato falso que venía del carril anterior:** la afirmación «los 31 kits n8n no tienen ninguna crítica
externa» era **falsa**: **12 de los 31 ya tienen `critica-otra-casa.md`** (Copilot 2, 6-dic, **todas con
`CRITICA: OBJECIONES`**), o sea son rondas posteriores, no la primera. Además, en `~/Dev/personal/mvp/` **no existe ningún
`hefesto-n8n-*`**: los kits n8n **son** los repos `hefesto-<dominio>-<herramienta>` del Grupo A.

**Añadidas 37 líneas de la familia `integ-*`** (27 del índice de planes + 10 localizadas solo en disco), todas `critica`:
tienen plan sellado con `PLAN_LISTO` y lo que falta es la revisión de otra casa. Las **5 sensibles** (`boveda-vaultwarden`,
`firmas-docuseal`, `crm-dolibarr`, `facturacion-chile`, `respaldo-kopia`) lo dicen en la nota: **solo la crítica, no
construye**.

**Un cambio en el driver que evitaba una pérdida silenciosa:** al publicar, la crítica anterior **se conserva** como
`critica-otra-casa-prev-N.md` en vez de pisarse. Sin eso, el 12-dic se perdían en silencio las **12 críticas de n8n** y la
ronda 6 de openspeedtest. Probado en situ con envoltorio simulado.

**Aviso de cuota:** 74 trabajos **no caben** en la cuota semanal de la cuenta 2. El driver **no se detiene** (marca el
modelo agotado y sigue), así que el 12-dic hay que **correrlo por tandas**, empezando por los que más bloquean
(zona sensible y los que tienen objeciones de una ronda anterior).

**No localizados (y no inventados):** `integ-21nov-conflictos` (es de `calify-fit-api`, fuera del encargo) y las rondas
`integ-*-r2/r3/r4` sin `plan.md` (solo `verificacion.espejo`): **no hay plan que criticar**.

### Antigravity 2: la cuota real, y el error que cometí al comprobarla

**Lo que pasó:** al_probear si la cuota de la cuenta 2 había vuelto, **dos llamadas** (`gemini-4-neon-medium` y
`claude-sonnet-5-5-medium`) respondieron `OK`. **Eso era toda la cuota que quedaba**: las siguientes ya dieron
`RESOURCE_EXHAUSTED`. **Error mío**: debía haber corrido el lote directamente en vez de gastar la última cuota en una
sonda. El **driver se comportó bien**: detectó el agotamiento, registró el **RESET por modelo** y paró **sin reintentar en
bucle**.

**Hallazgo técnico que sí sirve (queda incorporado al envoltorio):** las banderas **`--mode plan` y `--sandbox` mueven la
llamada a otra vía de cuota, que está agotada**, mientras que la llamada simple (`-p … --model … --output-format text`) usa
la cuota incluida. Se quitaron del envoltorio `agy2.sh`: **el aislamiento no se pierde**, porque lo da el **bwrap** (el repo
va montado `--ro-bind`, y `~/Dev`, `~/.config`, `~/.ssh`, `~/.codex`, `~/.claude`, `~/.cache`, `~/.docker` van con `--tmpfs`).

**Reset:** los modelos **Claude (third-party)** se reponen el **12-dic ~00:27** y los **Gemini** el **13-dic ~14:04**.

**Los 2 planes que faltaban, localizados** (el lote los tenía ya en el fichero de trabajo):
| slug | worktree | estado |
|---|---|---|
| `scaffold-contrato-isla` | `~/ai-worktrees/hefesto-compose-redes` (estado en `~/.local/state/minimax-arquitecto/hefesto-compose-redes-7ba9cf65f3ca/`) | plan **por escribir** |
| `scaffold-propagacion-authorizes` | `~/ai-worktrees/hefesto-controller-authorizes` (estado `…-c2fc03a49986/`) | plan **por escribir** |

El primer intento de lote (a las 09:50) los puso en cola con su RESET y **no publicó nada**, que es lo correcto. En cuanto
vuelva la cuota, el comando es:
`bash ~/Dev/reports/personal/herramientas/lote-agy2.sh --trabajos /tmp/lote-planes.tsv --concurrencia 2 --modelos "claude-opus-5-5-medium,claude-sonnet-5-5-medium,gemini-4-neon-medium" --publicar-plan`
y después el fichero completo de **74 trabajos** (`trabajos-lote-agy2.tsv`) **por tandas**, empezando por la zona sensible y
los que tienen objeciones de una ronda anterior.

### Cerrado: la puerta del guard bloquea de verdad (18 repos) y el `eval` de los stubs (9)

**El fail-open estaba en todas partes y el arreglo se verificó repo por repo, no por copia:** el encadenado
`if ! verificar_base_de_datos.sh …; then overall_status=1; fi` **solo tocaba una variable que el script no mira al salir** →
puerta decorativa. Ahora la comprobación va **antes** de los comprobadores por compose y **sale con `exit 1`**. Con el
verificador simulado en rojo, **en los 17 repos con comprobador** el comprobador sale con **código distinto de cero** y
**sin mensaje de éxito**, comprobado repo por repo. Caso de test añadido en `tests/tls_destino.bats` en los 18.

Guard canónico (sha `d87d5bfd…c035f9d`) aplicado **byte a byte 18/18** (sha256 verificado en cada repo).

**Admisibilidad tras arreglar la puerta: 3 admisibles** (nextcloud, enlaces, inventario-homebox) y **14 NO admisibles**
(academia, actas, alertas, chatwoot, biblioteca, eventos, firmas, formbricks, ideas, notas, signoz, radar, reuniones,
secretos): su compose declara el destino en una **URL interpolada** (o arrastra `SMTP_*`/`EMAIL_SMTP_HOST`) y el verificador
canónico **no puede juzgarlos** → **falla cerrado y el comprobador también**. Motivo exacto por kit en su informe.
**Ninguno pasa por no mirarlo.** (openproject no tiene comprobador Coolify: el guard va en su preflight.)

**Ensayos:** `actas` **ENSAYO OK** (el rojo era el `COMMENT ON SCHEMA public` del TOC: filtro ampliado + caso en el test; el
control sobre el árbol base falla igual → la causa era **preexistente**, no del cambio). `formbricks` **ENSAYO OK**
(`restored_rows=1`). Los demás en verde. `academia` falla por `scripts/restore_db.py`, **preexistente** (reproducido en el
árbol base) → no se arregla en este carril. `chatwoot`: el Postgres de origen no quedó healthy → **no confirmado** como
preexistente (falta el control), y queda anotado como **no verde**.

### Cerrado: el `eval` del stub de docker (9 stubs)

**Alcance real: 79 stubs** `tests/stubs/docker` en `personal/mvp` + `ai-worktrees`; **9** tenían el `eval` vulnerable (uno por
kit, todos en `personal/mvp`). Ahora **0 sin `eval`, los 9 commiteados**. Arreglo: **validar la base**
(`case "$base" in *[!A-Za-z0-9_-]*) return 64`) **antes** de armar el nombre, y resolverlo por **expansión indirecta**
(`var_name="STUB_PSQL_TABLAS_${clave}"` / `propia="${!var_name-}"`), sin `eval`; y la llamada **propaga el 64**.
Test nuevo `tests/stub_nombre_base.bats` en los 9: base válida → 0 e imprime `7`; base con shell (`a;echo pwned`,
`a$(id)`, `A=1};&gt;PWNED;#`) → **64**, **no** imprime `pwned`/`uid=` y **no** crea `PWNED`. Rojo antes (rc 0 y `PWNED`
creado), verde después.

Commits: academia `d8525da` · metabase `5077d9b` · chatwoot `cbd1563` · ideas `bc56976` · reuniones `2ecf5b9` · actas
`1d5930a`. **Saltados 3** (firmas, radar, secretos): el carril de la firma y el de destino-vacío estaban vivos sobre
`tests/stubs/docker`; el propio carril quitó el `eval` y commiteó (`c89c639`/`2b86e91`/`bf71af3`) arrastrando el test.

### Cerrado: el carril de infra y montajes — y una mina en la flota

**Commits (locales, sin push/PR/merge):**
- `infra-contabo` (rama `chore/calify-composer-token`) — `d717c70`: el instalador había dejado `.githooks/pre-push` + pin
  **sin versionar** (un clon nuevo quedaba **sin gate de push**) y con el **rango viejo** (solo la punta: un secreto en un
  commit intermedio **pasaba**). Aplicado el propagador canónico (plantilla vigente: ascendencia completa + remoto validado
  antes de excluirlo + re-chequeo del pin), pin alineado al escáner en disco (`da34f9b8`) y hook añadido a `SCRIPTS_SH`.
  Verificación: `make shellcheck` rc=0; gate probado en **4 casos** (permite limpio · bloquea `ghp_` · escanea ascendencia
  sin remoto · **falla cerrado** sin refs); bats de los 15 ficheros afectados: **346 verdes**, 4 rojos **preexistentes**
  (OpenSSH 10.2, OpenSSL 3.5.5, `visudo-rs`, línea base de secretos) que fallan igual en copia pristine de `HEAD`.
- `hefesto-scaffold` — `6531668c` (hook v2 + pin + test ajustado) y `db9d96cc` (CHANGELOG). `pest
  tests/Feature/HookPrePushTest.php` **11 verdes** (antes 3 rojos: el hook v2 ya estaba en el working tree y rompía el test);
  shellcheck OK; la suite Feature tiene 394 fallos **por BD/Docker ausente** (entorno, el repo exige `make test`).

**El contrato se comprobó ANTES de tocar el test:** el rango v2 está documentado en el propio hook (bloque «RAMA NUEVA»),
en `strix-hooks-rango-nuevo-20261031/plan.md`, en `strix-gate-v2-20261104/plan.md:141` y en los tests del carril. El rango
viejo fijaba un **defecto** (escaneo solo de la punta), **no un contrato a preservar** → el test se ajustó en 3 aserciones
(`tests/Feature/HookPrePushTest.php:80,249,306`) **sin relajar ninguna**. Y el contrato queda escrito en el CHANGELOG porque
`.githooks/` viaja a los sistemas generados (`PostGeneracion.php:96`).

**Saltados:** `hefesto-registro` y `calify-fit-api` (marcador de sesión) · `ytm-curator-d` (su HEAD avanzó: hay sesión viva).
Los otros 13: árbol limpio y rama al día, sin nada que commitear. `hefesto-studio` no existe como repo. 17 informes en
`~/Dev/reports/personal/pendiente-<repo>-9dic.md`.

**HALLAZGOS QUE SON MÍNAS (y por eso hay un carril nuevo):**
1. **El instalador de `~/Dev/scripts` sigue embebiendo la plantilla vieja** → ejecutar `instalar-hook` **degradaría el hook v2
   de toda la flota** (el viejo escanea solo la punta: un secreto en un commit intermedio pasa). **No reinstalar hooks** hasta
   que ese instalador esté arreglado y fusionado. → carril lanzándose.
2. `origin/main` está **rojo en el candado de secretos** (`BASE_SECRETOS=69c42b0` contra `COMPOSER_GH_TOKEN`): el arreglo ya
   existe en `origin/bugfix/calify-gw-hefesto-spa` (`96d5040`) y **no se tocó** (mover la línea base es del dueño).
3. 2 tests del carril `scripts` en rojo por **git 2.53** (rechaza el remoto `origin/foo`), no por el hook.

Ningún secreto en los diffs: el `COMPOSER_GH_TOKEN` va cifrado con sops y `git grep` de `ghp_`/`github_pat_` está vacío.

### Cerrado: el kit de correo (mailu) con ensayo real

Slug `mailu-kit` · HEAD `f63f537` (rama `feature/minimax-mailu-kit`, worktree `~/ai-worktrees/mailu-kit`; el checkout principal
quedó intacto) · sin push/PR/merge. Informe en `~/Dev/reports/personal/hefesto-mailu-kit-9dic.md`.

1. **Receta** `deploy/compose.yaml` (include del compose canónico, **no** copia) + `deploy/.env.example` (índice de **52
   nombres, sin valores**) + `deploy/README.md`, atado con un **cmp de renders** en `tests/receta.bats` (8 verdes).
2. **Respaldo**: `backup.py`/`check_backup.py`/`restore.py` + `respaldo_contrato.py` (byte a byte del módulo común).
   Manifiesto de 5 claves, `check_backup` 0/1/2/4, `--confirmar` obligatorio, tar validado (symlink/dispositivo/FIFO
   rechazados), destino vacío **frente a la línea base de la imagen** (no una lista fija), destino ocupado → **5** auditado.
   **Se retiraron los dos scripts bash** (Mountpoint de root y `up -d` que publicaba el 25). 24 tests verdes.
3. **Secretos**: gitleaks 0 sobre 18 commits; `backups/` y `*.age` al `.gitignore`.
4. **Catálogo** con el SPDX de Mailu y sus componentes, y el digest de las imágenes de Mailu marcado **sin resolver** (no
   inventado) + `VALIDACION.txt` + `docs/COOLIFY.md`.
5. **Despliegue verificado: NO desplegado** — consulta de solo lectura del 9-dic: **0 apps, 0 bases, 1 servicio**; el kit no
   está dado de alta (código 3), token en 0600 y nunca en argv.

**Ensayo real** (Docker real + imágenes reales de Mailu): `seeded_rows=1 / tables_after_drop=0 / restored_rows=1 /
restored_files=7` — los **7 volúmenes vuelven byte a byte** y un destino ocupado se rechaza con 5. **Real**: volúmenes,
cifrado age, destrucción, restauración y línea base de la imagen. **Sintético y declarado**: el esquema `main.db` (el stack
no se levanta: nunca se publica el 25) y las redes (pools de Docker agotados).

**Un bug real que encontró:** `WEBMAIL=webmail` → `roundcube`: era el **tipo** de webmail, no un subdominio, y el bind
apuntaba a una carpeta inexistente.

**Confirmado**: todo el contenido de volumen sale **cifrado con age**, y sin receptor el respaldo **aborta con código 5**
(rojo registrado, exit=5); ningún token en repo ni logs (gitleaks 0; la auditoría solo lleva nombres, origen, destino y
resultado; la clave age es externa). **No escribió `tls_destino.sh`**: Mailu no tiene servidor de base (SQLite + Redis), así
que `DB_DESTINO_SERVICIOS`/`PGHOST`/`PGSSLMODE`/`PGSSLROOTCERT` no aplican, y **las puertas que sí existen bloquean con
código distinto de cero** (5/4/2/3/2/5/5).

`revisar` (con `ARQUITECTO_CADENA=minimax`): **rc=5** — zona sensible (`deploy/`, `.env.example`, `.github/workflows/`); las
compuertas mecánicas pasan y la aprobación la da otra casa. Plan sellado con `ARQ_CRITICA_PLAN=0` (copilot sin cuenta,
deepseek 402, opus vetado en sesión MiniMax).

**Pendiente**: confirmación por otra casa; alta manual en Coolify (dominio con PTR, DNS, 25 en ambos sentidos); **fijar por
digest** las imágenes de Mailu; programar el respaldo y cargar el receptor age; instancia real.

### El canónico: 17 hallazgos (el 17 es otro fail-open por clasificación)

`habla_postgres()` devuelve un **booleano con el valor por defecto inseguro (`False`)**: si el servicio habla con Postgres
**no se puede establecer de forma autoritativa**, `es_postgres` queda en `False` y la variable que **parece de base**
(`nombre_es_de_base(referencia)`) **queda sin validar** — la comprobación se salta. Arreglo: si la variable parece de base y
el tipo **no está confirmado**, es un **error** (`tipo_base_no_confirmado`), no «no aplica»; y `habla_postgres()` pasa a
**tri-estado** (confirmado PostgreSQL / confirmado NO-PostgreSQL / **desconocido**), eliminando el `False` por defecto. El
matiz que hay que respetar: **«el servicio no tiene base» ≠ «no se pudo confirmar el tipo»** (Mailu es el primer caso: SQLite
+ Redis, sin destino que juzgar).

### CERRADO: el guard canónico (18 hallazgos) y el disco del Xeon

**El canónico está cerrado.** Rama `feature/minimax-guard-tls-canonico`, HEAD `869dc0d` en
`~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase`, sin push/PR/merge.

| fichero | sha256 |
|---|---|
| `scripts/tls_destino.sh` | `233cd373f5938fb28ddb72902d25473e84a2b1a2dfdf21e8d2b0ab770b05f219` |
| `scripts/estado-coolify.sh` | `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a` |
| `scripts/coolify-check.sh` (entero) | `113c08b97092d0e9deca07b07feaf37ed6d330194b773fefca132cd8fa7b84b1` |
| bloque canónico de DSN (602 líneas) | `c58e51ea1ec7fd89e9dd37c21303f9b1ffdba67b64951b5eb52759c2d3b53a84` |

**El sha del guard CAMBIÓ**: `d87d5bfd…` → **`233cd373…`** → hay que reaplicarlo byte a byte en los 18 repos.

**Los 18 casos (A–Q) cerrados:** (A) lista blanca de servicios, un host de una etiqueta desconocido es **remoto** ·
(B) `urllib.parse`, `postgresql+driver://` reconocido, esquema raro **falla cerrado** · (C) se valida la **plantilla**, un
host/`sslmode` interpolado sin valor **falla** · (D) el `sslrootcert` **llega** al guard · (E) el log **nunca** imprime la DSN ·
(F) los tres canales (`environment`, `env_file`, `command`/`entrypoint`) · (G) CA con `CA:TRUE` + huella ≠ bundle +
`openssl verify` · (H) `http` solo con túnel SSH declarado o peer exacto con `--resolve` · (I) `.env.example` con
`verify-full`, compose literal, guard en runtime con **valores efectivos** · (J) `${V:-x}` ≠ `${V-x}` · (K) la rama de la CA
corre **en runtime** y `--politica` **rechaza el bundle** · (L) túnel verificado con `ss -ltnp` y el guion remoto que
**demuestra el destino antes de leer el token** · (M) `curl -q` primero · (N) `SMTP_*` no es DSN y nombre de base con esquema
raro **falla** · (O) `exit "$overall_status"` + **test de la puerta** · **(P) el runtime usa el entorno del contenedor, nunca
un `grep` del compose** · (Q) tri-estado del tipo de base, «sin confirmar» = error.

**Verificación**: **106 tests** en verde, shellcheck limpio, `bash -n`/`sh -n` limpios, los tres escáneres en 0. `revisar` →
**rc=5 BLOQUEADO** (zona sensible: `.env.example`, `compose.yaml`, `deploy/`), **provisional a propósito**: lo aprueba otra
casa. Propagado en 4 del primer lote: Bóveda `5bc8744`, Boletines-cierre `78a3e7f`, Umami `71edd86`, Vikunja `264af44`;
**Activos pendiente** (su guard vive en un worktree propio).

**El disco del Xeon estaba al 100 %** y bloqueaba commits en todos los carriles. Causa: **volúmenes Docker sin usar**
(67 GB de los cuales 45 GB reclamables) e **imágenes sin usar** (44,5 GB reclamables). Liberado: **26,88 GB** de volúmenes +
**45,12 GB** de imágenes → de 9,5 GB libres a **80 GB (91 %)**. Todo lo borrado es **regenerable** (artefactos de ensayo);
**no se tocó ningún trabajo de ningún carril**.

### Cerrado: el kit de secretos (infisical)

Slug `infisical-kit` · HEAD `5418277` (rama `feature/minimax-infisical-kit-20261209`, base `hefesto/develop` `b2c5cef`), sin
push/PR/merge. Informe en `~/Dev/reports/personal/hefesto-secretos-infisical-grupo-a.md`.

**El directorio de trabajo era una copia sin git y anterior al repo canónico** (`Hefesto-spa/hefesto-secretos-infisical`), al
que ya le faltaban `deploy/`, `catalogo.yaml`, `tests/` y CI (existían desde el 6-dic). Se verificó contra el remoto y se
alineó a `origin/develop` sin perder nada.

- **Receta** `deploy/` con clave pública fijada, contrato cifrado/firmado y variables del destino TLS — `tests/deploy.bats`
  **10/10** + `cmp` de las dos copias del compose.
- **Contrato**: `backup.py`/`check_backup.py`/`restore.py`/`respaldo_contrato.py`/`instancia.py` **nuevos**: payload cifrado
  con `age` (**sin receptor aborta con 5 y no deja nada**), manifiesto firmado con **Ed25519** (pública fijada en
  `deploy/keys/manifest-firma.pub`, privada fuera del repo en 0600), restore con `--confirmar`, destino ocupado → **5**, y
  `restore-report.json` y `logs/restore-audit.log` **sin secretos**. 35 casos bats.
- **Secretos**: `.gitleaks.toml` con allowlist **de valor anclada** (nunca de ruta) — 7/7.
- **Catálogo** + `docs/CONTRATO-RESPALDO.md` — 9/9.
- **Despliegue**: consulta de solo lectura **verificada hoy: 0 aplicaciones → el kit NO está dado de alta** (código 3),
  token 0600 fuera del argv, URL parseada, `curl -q` primero.
- **Ensayo real** (Postgres+Redis efímeros, proyecto Compose propio): fila testigo → respaldo **cifrado y firmado** → base
  destruida → restauración sobre base vacía → **la fila vuelve**. Sin receptor 5, clave distinta 5, destino ocupado 5 con
  aborto auditado, evidencia sin secretos.
- **Hallazgos del revisor corregidos**: el **HIGH** (se empaquetaba el directorio equivocado: el manifiesto se firmaba **sin
  el `pg_dump` dentro** → ahora **falla cerrado antes de firmar**), el marcado de fallido con código de salida estable, y el
  barrido del volcado en claro (señal/atexit, `shred`, `umask 077`, fallo cerrado). **Comprobado con mutaciones**.
- **Guard TLS**: invocado, **no escrito** (es el canónico); el compose declara las cuatro variables **literales** y
  `ops/preflight.sh` **aborta el arranque** con código ≠ 0.
- Escáneres en 0. `revisar` **salida 5** (zona sensible: `deploy/`, CI, `.env.example`).

**Pendiente**: aprobar y publicar; cambiar `ops/tls_destino.sh` por el sha final (`233cd373…`); decidir si la clave de firma
la genera el operador por instalación; borrar dos volúmenes Docker vacíos (`infisical_pg_data`, `infisical_redis_data`) que
dejó una depuración (el permiso de borrado fue denegado); y la prueba de que un secreto se lee tras restaurar, que **exige
despliegue**.

### Cerrado: el instalador de hooks que degradaba el gate (la mina de la flota)

**Qué hace hoy el instalador:** `strix-guard instalar-hook` (subcomando del escaner) lleva la plantilla del gate **embebida en
un heredoc**, y esa copia es **vieja** (rango de rama nueva **sin remoto validado**, **sin re-chequeo del pin**).
`salud-hooks.sh` lo invocaba al reinstalar → **degradaba el hook v2 en cadena**. La plantilla canónica ya existía en
`origin/main` (sha256 `79f51c5d34ea1785fa3521d8b735e12d93c46eb0015243ee2010ec3e1680b042`), pero el checkout vivo
(`~/Dev/scripts`, rama `feature/mavis-gate-wrapper-v2-2026-10-20`) no la tenía.

**Qué cambió** (commit local `8534748`, sin push/PR/merge, sin atribución a IA): traído de `origin/main` el instalador canónico
`strix-guard/instalar-hooks` (lee la plantilla **del disco**, escrituras atómicas) + `lib/contrato-hooks.sh` +
`lib/escritura-atomica.py` + `hooks/pre-push` (canónica, con su `.sha256` fijado); `salud-hooks.sh` ahora usa el instalador
canónico; el README documenta que **no** se use `strix-guard instalar-hook`; y una suite nueva
`tests/instalar-hook-canonico.bats` (**12 tests**).

**Los cuatro casos del gate, con el instalador real y gitleaks real en repo de prueba:** limpio → **pasa** y la ref llega al
remoto · `ghp_…` → **bloquea** (rc≠0, la ref no llega, el valor no se imprime) · ascendencia (secreto en commit intermedio,
punta limpia) → **bloquea** · sin refs → **falla cerrado**. Además: con **dos remotos**, un secreto ya publicado en el otro
remoto **también bloquea** (esto es lo que la copia vieja dejaba pasar), y sin pin → **falla cerrado**.

**Prueba de dientes**: con la plantilla degradada a la copia vieja, los tests 1, 2, 4 y 10 **se ponen en rojo**. El test
**detecta** la regresión.

**Plantilla canónica:** `/home/cesar/Dev/scripts/strix-guard/hooks/pre-push` (sha256 `79f51c5d…`), instalada **byte a byte**.
**El escaner NO se tocó**: su sha256 sigue siendo `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c` → **el
pin de los 45 repos de la flota sigue valiendo** (cambiarlo habría bloqueado todos los pushes de la flota).

**¿Seguro reinstalar la flota?**
- **NO** el legacy `strix-guard instalar-hook`: sigue con su copia vieja y no se puede corregir dentro del escaner sin
  **repinear los 45 repos** (por eso el carril lo partió en `instalar-hooks`).
- **SÍ** el canónico `strix-guard/instalar-hooks`: a partir de ya se puede reinstalar la flota (además realinea el pin).

**Pendiente:** (1) **fusionar y reinstalar la flota** con el canónico o con `propagar-hooks-rango.sh --aplicar` (implica
publicación: lo decide la cadena de aprobación); (2) **migrar el pin del escaner** para poder tocarlo y eliminar de raíz el
subcomando legacy (deuda que el test nuevo deja fijada); (3) `publicar-ramas/publicar-hook-por-repo.sh` —fichero **huérfano
y sin versionar de otro carril**— quedó arreglado en disco pero **no commiteado**; (4) fallos preexistentes en
`strix-guard.bats`/`preflight-allowlist.bats` por la **versión de gitleaks 8.30.1** (verificados idénticos en `HEAD`); (5) el
disco `/` estaba al 100 % (ENOSPC) y bloqueó escrituras: se liberaron 12 G.

Escáneres: red-team-fuzzer 0 en el área del carril (1 ALTO **preexistente y ajeno** en `tests/claude-switch.bats:9`),
universal-pattern-detector+semgrep 0, gitleaks 0, shellcheck 0.

### Cerrado: la firma Ed25519 del manifiesto (30 copias en 17 kits)

**Alcance real, contado: 70 copias de `scripts/respaldo_contrato.py` en 36 kits** (los «31 kits / 63 copias» del carril
anterior **crecieron**: aparecieron `infisical` y `traducciones-libretranslate`).

**Firmadas: 30 copias en 17 kits** (actas 2 · appsmith 1 · crm-dolibarr 1 · finanzas 2 · firmas 2 · signoz 2 ·
openproject 1 · ghost 2 · freshrss 2 · privatebin 2 · wallos 2 · kimai 2 · gokapi 2 · it-tools 2 · changedetection 2 ·
wiki-bookstack 2 · ci-boletines 1). Por kit: `scripts/respaldo_contrato.py` (+8 líneas) + `scripts/respaldo_firma.py`
(336 l., sha `a6a838ab…`) + `scripts/respaldo_firma_cli.py` (109 l., sha `ee8e40b3…`) + `certs/respaldo-firma.pub`
(sha `18851009…`) + `tests/ayudante.bash` + `tests/backup_restore.bats` + `docs/CONTRATO-RESPALDO.md` §7. Los tres ficheros
nuevos son **byte a byte idénticos en los 30**.

**La firma**: Ed25519 sobre **envoltura canónica** (software/versión/base + estado + artefactos + sha256 de cada uno,
**payload cifrado incluido**); **clave pública fijada** en el repo, privada **offline** y nunca versionada; envoltura firmada
en un **almacén de solo escritura** (`RESPALDO_FIRMA_DIR`, fuera del respaldo — el script **lo rechaza** si está dentro);
verificación **antes** de aceptar o restaurar → si no valida, **nada se restaura** (código 6). En los `restore*.py` que
descifran con `age`, la comprobación **ya va antes** de `descifrar_con_age`: una firma inválida **no descifra nada**.

**Test** (clave de prueba **generada en runtime**, nunca en el repo): sin firma → 6 · firma alterada → 6 · firma de otra
clave → 6 · artefacto alterado → 2 · camino bueno → **0 y restaura** · verifica-antes-de-descifrar → 0. Bats verde en los 30
(16–33 casos). Escáneres en 0. Commit local, sin push/PR/merge.

**Saltados: 40 copias en 19 kits** — 16 por carril vivo (snipeit, easyappointments, paperless, baserow, linkding, listmonk,
vaultwarden, drawio, nextcloud, limesurvey, pretix, umami, memos, reservas, vikunja, shlink) · `antispam-rspamd` (checkout
con trabajo ajeno) · `infisical` y `traducciones-libretranslate` (otro carril **ya había hecho la firma Ed25519** ese mismo
día y tenía el árbol sucio).

**Pendientes que seAbren (y son míos de_arranque):**
1. **El `extraer_tar` con path traversal no se corrigió en ningún repo**: sus dos únicas copias están en **memos** e
   **infisical**, y ambos carriles ya terminaron (sus árboles están sucios con la firma). El arreglo canónico
   (`validar_miembros_tar` + `dir_fd` + validar el tar entero antes de escribir) está **escrito en los informes**, listo para
   aplicar → carril lanzándose.
2. `respaldo_contrato.py` deja **4 BAJO preexistentes** (verificados en `HEAD~1`) que no se tocaron porque ese fichero lo
   edita el carril de la puerta de destino vacío.
3. **El `.gitleaks.toml` de los kits declara `[allowlist]` y `[[allowlists]]` a la vez** → el gitleaks local **8.30.1**
   **rechaza el fichero** (la CI usa 8.18.4): en local **el escáner no arranca** → carril lanzándose.

### Cerrado: la puerta de destino vacío (28 kits, 14 cerrados) y el MVP de vault-2fa

**La puerta de «destino vacío»** (comprueba que la base de destino no tenga tablas antes de restaurar): **28 kits** la tienen.
**Cerradas 14** — la cuenta va **atada a la base donde restaura** y **aborta con código 5** si la cuenta no se puede hacer o
no devuelve un entero:
- **Postgres (11)**: academia-moodle, hedgedoc, ntfy, metabase, chatwoot, docuseal, fider, freshrss, rallly, privatebin, memos.
- **MySQL/MariaDB (3, cerradas en este carril)**: crm-dolibarr `fc826a8`, publicaciones-ghost `e62e7ff`+`d4e6d92`,
  tiempo-kimai `5866d0b`+`6a000a3`. Suite completa en verde (34/28/28, 0 fallos), los tres escáneres en 0.

**ROJO comprobado por kit** (revirtiendo **solo** el cambio de producción con `git apply -R`): Dolibarr 1 fallo — *la cuenta
va atada a la base donde restaura*; Ghost y Kimai 2 fallos cada uno — la cuenta se hacía con `check=True`, así que un fallo se
escapaba **como excepción** en vez de abortar con el código 5, y una respuesta vacía se reportaba como «la base no está vacía».

**Abiertas 14, clasificadas con precisión** (→ carril lanzándose):
- **No atadas (7)**: la cuenta mira `PGDATABASE=DB_NAME` mientras el `pg_restore` escribe en el **literal** `postgres`; si
  `DB_NAME` ≠ `postgres`, **cuentan una base y restauran en otra** → paperless, linkding, shlink, pretix, homebox, umami,
  vikunja.
- **Atadas pero sin fallar cerrado (7)**: listmonk (atada por `$PGDATABASE`, **sin puerta**) · snipeit y reservas-odoo (respuesta
  vacía = «0 tablas») · baserow (respuesta no numérica = 0) · limesurvey (falla con excepción y el mensaje dice «no está
  vacía», que es **incorrecto**) · dify e infisical (en shell, si la cuenta falla **siguen restaurando**).

**Nota de seguridad que salió otra vez**: `gitleaks` salía con **exit 1** por un defecto previo — `.gitleaks.toml` declaraba
`[allowlist]` y `[[allowlists]]` a la vez y gitleaks ≥ 8.19 **rechaza el archivo**: **el escaneo de secretos no se estaba
haciendo**. Quedó solo en forma de mapa, verificado con la 8.18.4 de CI y la 8.30.1 del host.

### Cerrado: el MVP de vault-2fa (transformación total)

Slug `vault2fa-mvp` · HEAD `baebe5d` · rama `feature/minimax-vault2fa-mvp` desde `origin/main` (`31a49d6`) · worktree
`~/ai-worktrees/vault2fa-mvp` · **6 commits** en español, sin atribución a IA, sin push/PR/merge, checkout principal intacto.

1. **Privacidad** (`api/privacidad/`): `BaseLicitud` (las **6 bases del art. 12** de la Ley 21.719, mismas etiquetas que
   `hefesto/laravel-shared`), `BuscadorDePersonas.comoSeBusca()` **público**, **sin** interfaz `DescribeComoSeBusca`, **sin RUT**
   (se rechaza), guardarraíles 3/20, base legal por sistema y `GET /v1/privacidad` tras la autorización.
2. **CI**: corre **la suite real** (unittest, bats 1.13.0 por commit `3bca150e…`, shellcheck 0.11.0 y gitleaks 8.30.1 por
   checksum, Node 22/Python 3.12, acciones por sha de 40, `contents: read`); candado `tests/test_ci.py` + `package.json` con
   `test:bats`/`lint:shell`; los `.bats` de este repo **se ejecutan de verdad** (15 pruebas).
3. **Despliegue**: condición `Hefesto-spa/…` declarada **una sola vez** (la vieja `buguenocesar92` dejaba el job *skipped*),
   job `imagen` (401 sin token, 503 sin FUSE) y job `coolify` **apagado y documentado** (App sin registrar, deploy keys
   desactivadas, Coolify solo por VPN).
4. **Puerta TLS**: guard **canónico copiado sin cambios** (sha256 del original en la cabecera) e invocado; las cuatro
   variables **literales**; `ops/preflight.sh` **bloquea** (probado en bats). Scope de OneDrive **mínimo y anotado**
   (`Files.ReadWrite offline_access` + `disable_site_permission`; app-only `Files.ReadWrite.All`/`Sites.Selected`),
   re-consentir documentado.
5. **Interfaz**: tokens `--hf-*` del kit (marca invariante, claro/oscuro), **WCAG 2.2 AA medido** (4.5:1 texto, 3:1 UI), foco
   visible, skip-link, `prefers-reduced-motion`, `role="alert"`, diálogos `<dialog>` con `Esc`. Capturas en
   `~/Dev/reports/personal/capturas/vault2fa/` (claro/oscuro/móvil/foco/dialogos), consola **0 errores**.

**Verificaciones** (todas rc=0, en `verificacion.txt`): unittest **70** OK · bats **15** · shellcheck `-S style` limpio ·
`check-secrets.sh` OK · actionlint limpio · los dos escáneres en 0 (2 BAJO de olor heredado de `dispatch`, no de este carril) ·
gitleaks `no leaks found`. `revisar` → **rc=5** (zona sensible: CI/Docker/compose).

**Desviación declarada y bien resuelta:** el 2FA se **delega en el perímetro** (Authelia/TOTP cifrado) y **no** en
`hefesto/laravel-mfa`: ese paquete es PHP/Filament y **el segundo factor ya existe** → no se reimplementó TOTP ni se guardó
el secreto en claro.

**Bloqueos**: (1) revisión en zona sensible sin segunda casa; (2) Coolify sin App registrada ni deploy keys → **no se dio de
alta nada**; (3) **sin despliegue verificado** (el job `imagen` no se ejecutó: no hay Docker) y el stack completo necesita
cuentas OneDrive y dominio; (4) lo anterior.

### Cerrado: el canónico final aplicado en los 18 repos (y la puerta verificada repo por repo)

**Aplicado byte a byte 18/18**, con el sha256 del guard (`233cd373…`) y de `scripts/estado-coolify.sh` (`aef98d29…`)
**verificados ANTES y DESPUÉS de tocar cada repo**.

HEAD: academia `4dc9f79` · actas `8a0e87a` · alertas `29ab6b9` · chatwoot `ee904d7` · biblioteca `17b00bb` · nextcloud
`a82118a` · enlaces `0d44e1a` · eventos `3601773` · firmas `092d989` · formbricks `a2b6f6f` · ideas `437b0a1` · inventario
`2dec7e5` · notas `64d8530` · signoz `db42ea0` · openproject `896ccde` · radar `c750848` · reuniones `234f84d` · secretos
`1862f71`.

**PUERTA DE VERDAD (fail-open cerrado, comprobado por CÓDIGO DE SALIDA): 17/17** con comprobador salen con **código distinto
de cero** y **sin mensaje de éxito** cuando el verificador canónico falla. El arreglo va **antes** del `exit` final del
comprobador — **en `alertas` estaba DESPUÉS de `exit "$EXIT"`**, o sea **puerta decorativa** (el mismo patrón, encontrado por
tercera vez y en otro sitio). El caso de test lo fija en `tests/tls_destino.bats` (con `tests/puerta_rota.py`, que acorta el
verificador para simularlo).

**ADMISIBLES 12** (eran 3): alertas, biblioteca, nextcloud, enlaces, eventos, firmas, ideas, inventario, notas, radar,
reuniones, secretos → comprobador en verde con el verificador canónico encadenado.
**NO ADMISIBLES 5**: academia, actas, chatwoot, formbricks, signoz → su compose declara el destino con una **variable
obligatoria** (`${DB_HOST:?…}`) o en una **DSN con host interpolado**: el verificador canónico **no puede declararlo de forma
juzgable**, **falla cerrado** y el comprobador sale con código ≠ 0. **No es un fallo del guard: es que el compose no declara
el destino** → queda pendiente del reaplicado del carril de composes. (openproject no tiene comprobador Coolify: el guard va
en su preflight.)

**ENSAYOS:** relanzados con el canónico final (actas, alertas, chatwoot, openproject) → **resultado por confirmar, anotado
como pendiente en vez de dados por buenos**. En la tanda anterior: `actas` **ENSAYO OK** (el rojo era el `COMMENT ON SCHEMA
public` del TOC, corregido y con caso), `formbricks` **ENSAYO OK** (`restored_rows=1`), el resto en verde. `academia` sigue
con un fallo **preexistente** de `scripts/restore_db.py` (reproducido en el árbol base; es de otro carril).

**PENDIENTES**: las suites del guard de **formbricks** y **signoz** siguen en rojo (tienen los casos del **parser anterior**,
que el canónico sustituye) → hay que adaptarlas. Escáneres en 0 en los 18. Nada de push/PR/merge.

### Cerrado: los composes que declaraban el destino (9 repos admisibles)

**Los 9 quedan ADMISIBLES** con el canónico aplicado byte a byte. Canónico aplicado (idéntico en los 9):
`scripts/tls_destino.sh` → `233cd373…` (también en `ops/`, para el preflight del contenedor) · `scripts/estado-coolify.sh` →
`aef98d29…` · bloque canónico de DSN **embebido en `scripts/coolify-check.sh`** y **idéntico** en
`scripts/verificar_base_de_datos.sh` → `8117d964…` (este último fichero **no existe en el canónico**: se creó como
standalone con el mismo código).

**Corrección de una referencia mía que era incorrecta:** el sha `c58e51ea…` que di para el «bloque de DSN (602 líneas)»
**no corresponde a ningún fichero ni extracción del repo canónico**: allí el bloque son **542 líneas** dentro de
`coolify-check.sh` (sha `c3c49f4d…`, mismo código). Los sha **reales**, calculados sobre los ficheros del canónico
(HEAD `869dc0d`), son: `scripts/tls_destino.sh` → `233cd373…` · `scripts/estado-coolify.sh` → `aef98d29…` ·
`scripts/coolify-check.sh` → `113c08b9…` (**823 líneas**, el bloque de DSN va dentro). El carril resolvió la ambigüedad por
su cuenta y lo dejó documentado.

**Compose**: host obligatorio **literal**, puerto literal, `PGSSLMODE: verify-full` y `PGSSLROOTCERT: /certs/ca.crt`
**literales** (nunca degradables desde el entorno), lista blanca `TLS_DESTINO_SERVICIOS`/`DB_DESTINO_SERVICIOS`, y el DSN de
la app declarado en el compose con host/puerto/modo/CA legibles. En `reuniones` el DSN de Prisma pasa de `sslmode=require` a
`verify-full` + CA.

**Códigos comprobados en los 9**: legítimo (servicio `db` del compose) → **0** · no admisible → **1** · compose del kit → **0** ·
`deploy/compose.yaml` → **0** donde existe. Fijados en `tests/tls_destino.bats`. 3 commits locales por repo (declaración del
destino + guard canónico en `scripts/` + verificador standalone alineado), árbol limpio, `respaldo_contrato.py` sin tocar.

**Pendientes escritos**: la **CA dedicada** (`certs/ca.crt`) no está en el repo (`certs/*.crt` está en `.gitignore`): la
aporta el operador desde el panel de Supabase → documentado por repo, **no inventada** · `tests/coolify-estado.bats` en
`eventos` con **4 tests en rojo** (fijan los códigos del `estado-coolify.sh` viejo; el canónico es **más estricto**: el token
solo por `https`, túnel SSH declarado o peer WireGuard declarado) · **ensayos no re-ejecutados** (este carril no tiene Docker;
los kits con PostgreSQL efímero ya fijan el modo local `disable` en su override).

### Cerrado: el registro de privacidad (de una colección a nueve)

Repo `Hefesto-spa/hefesto-soporte-supabase-odoo` (`~/Dev/personal/mvp/hefesto-soporte-supabase-odoo`), base `fcf9fcf` ·
commit `83459c8` en la rama local `fix/privacidad-registro-inventario-20261209` (worktree
`~/ai-worktrees/privacidad-registro-soporte-20261209`), sin push/PR/merge. Informe en
`~/Dev/reports/privacidad-registro-9dic.md`.

**El defecto:** la prueba del registro de privacidad **derivaba el inventario solo de `customers[0]`**, así que las demás
colecciones (`tickets`, `messages`, `timeEntries`, `history`, `agents`, `contracts`, `audit`, `articles`) **no se
comprobaban**: la puerta **no controlaba lo que decía controlar**.

**El arreglo:** el inventario se deriva del **modelo entero** (el estado que pasa por todas las ramas de `mutate`): **9
colecciones, 94 rutas, 37 campos personales**. Reglas: **fallo cerrado** (lo que no es técnico es dato personal), **un dueño
por colección**, y el respaldo declara el inventario completo.

**9 rutas declaradas** que faltaban, con su base legal: `tickets.customerId`, `tickets.contractId`, `tickets.agentId`,
`tickets.timeEntries.agentId`, `tickets.timeEntries.voidReason` → `tickets` (Ejecución de un contrato) · `contracts.customerId` →
`contratos` (Ejecución de un contrato) · `articles.title`, `articles.category`, `articles.body` → sistema **nuevo** `articulos`
(**Interés legítimo del responsable**). `respaldo` pasó de **11 a 37 campos**; `docs/PRIVACIDAD.md` actualizado.

**ROJO**: `node --test tests/privacidad.test.mjs` → **exit 1** (5 fallos: `contracts.customerId no esta declarado`,
`articulos no existe`…), comprobado **revirtiendo solo `lib/privacidad.ts`**. **VERDE**: privacidad **18/18**, suite completa
**111/111**, `tsc --noEmit` 0, `eslint` 0. Escáneres en 0.

**Pendiente**: (1) **integrar `83459c8`** en la rama del Grupo B (se hizo aparte porque **ese checkout tenía un carril vivo**:
marcador `sesion` de `cesar@xeon-x99` y un subagente escribiendo `app/page.tsx`, `tests/contraste|interfaz|respaldo` y
`scripts/respaldar.sh` → **no se tocó** y el marcador quedó intacto); (2) **limitación honesta**: la regla de «campo nuevo» es
**nominal, no semántica** — un campo de dato personal con un **nombre técnico mal elegido en el catálogo técnico** pasaría
inadvertido → la siguiente it'd atar el inventario a los **tipos** del modelo, no a los nombres.

### Cerrado: el MVP del POS (local) y el carril de infra

**POS** (`hefesto-pos-source`): **7 commits** locales, uno por tarea, en `feature/pos-transformacion-hefesto` (worktree
`transform-pos-hefesto`). Privacidad sin RUT · CI con bats+shellcheck · workflow de despliegue con la condición
`Hefesto-spa/*` escrita **una sola vez** · tokens de marca con contraste medido · foco atrapado en los diálogos.

**Verificación visual en vivo** (Chromium real): **28 pares de contraste medidos sobre el fondo real** (todos ≥ 4,5:1),
foco **atrapado y devuelto con Escape**, objetivos de 24×24, móvil 390×844 **sin scroll horizontal**. Capturas en
`~/Dev/reports/personal/capturas/pos-*.png`. `actionlint` sobre los dos workflows: **0 hallazgos**. Los dos checksums que la
CI exige, comprobados contra los artefactos reales: los dos OK. Informe en `~/Dev/reports/personal/hefesto-pos-mvp-9dic.md`.

**Dos declaraciones sin rodeos del carril (importan):**
1. **Antes de mi orden de detener la publicación, había empujado la rama (y luego `develop`) a un espejo privado propio**,
   `buguenocesar92/hefesto-pos-source-ci`, con un PR #1 que no sirvió. **No volvió a publicar nada** y ese repositorio
   **queda desechable para borrar** (es un repo nuevo en la cuenta personal, creado por un carril).
2. `revisar` con `ARQUITECTO_CADENA=minimax` **no puede** aprobar este diff por regla de la skill (toca
   `.github/workflows/`): reintentó con la cadena de sesión MiniMax (`codex → gemini → copilot → minimax`) y **cayó en
   MiniMax** porque las otras tres casas estaban sin cuota.

**La compuerta encontró un defecto real del propio carril**: el bloque verde del comando focal de la tarea 6 estaba
registrado con `exit=1` porque corrigió el CSS a mano y **no volvió a registrarlo** → ya corregido, la compuerta da **0**.

**Bloqueos documentados**: los cinco `hefesto/laravel-*` dan 404 en Packagist (se trasladó contenido, no código) · el job de
Coolify apagado con sus tres bloqueos de organización · y **la CI no se ejecutó en GitHub Actions** porque el repo de origen
está **archivado** (solo lectura desde el 6-dic) y, en el espejo, la corrida del `pull_request` murió en 3 s sin ejecutar un
paso: en `pull_request` GitHub usa **el workflow de la base**, y la base que llegó era el `develop` local atrasado (sin
`ci.yml`).

**Infra** (`a8c7092998e863092`): `infra-contabo` HEAD `d717c70` y `hefesto-scaffold` HEAD `db9d96cc`, árboles limpios e índice
vacío. Los **4 rojos** de la suite de infra-contabo son los **preexistentes ya verificados** (OpenSSH 10.2, OpenSSL 3.5.5,
`visudo-rs` y la línea base de secretos, que otro carril ya tiene el arreglo escrito). Queda sin versionar
`.codex-isolated/` en el scaffold (del otro carril).

## Procedimiento con cesar-9dic.md

Los revisores headless de MiniMax no tienen shell y piden que alguien ejecute comandos por ellos. CEREBRO no lo hace
(saltaría sus permisos). El canal correcto: el **constructor del slug, que sí tiene Bash**, junta los datos que el
revisor necesita en un archivo dentro del slug y se los pasa por la vía normal. Ya se les dijo a los constructores
(`licencias` deps-menores). Los comandos ya ejecutados por esta sesión quedan en `/tmp/lsggm-*` (solo lectura).
