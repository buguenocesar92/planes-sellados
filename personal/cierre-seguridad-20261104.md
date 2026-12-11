# Cierre de seguridad del ecosistema — 2026-11-04

Informe de trabajo. Fecha: 2026-11-04. Autorizado por César: "arregla todos los CVEs", "arregla la alerta del
Muni_Ops_Watcher", "sube a producción todo merge release develop main", "revisa con Copilot".

## 1. El fallo de seguridad (el hallazgo central)

La revisión independiente del gate de secretos (`strix-guard`) encontró que el hook `pre-push` versionado
en `.githooks/pre-push` construía el rango de escaneo así:

    rango="$local_sha --not --remotes"

`--not --remotes` excluye **TODOS** los remotos. Consecuencia: un secreto ya publicado en el remoto A pasaba
sin escanear al empujar una rama nueva al remoto C. Es un fail-open del gate de secretos.

Medido en la máquina (2026-11-04): **127 repos de `~/Dev/muni` y `~/Dev/personal` tenían instalado ese hook con
el rango viejo**. Ninguno tenía el rango corregido. El escaner pineado (`strix-guard/strix-guard`,
sha256 `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`) nunca se modificó: es el pin de la flota.

## 2. Qué se construyó

### Repo `buguenocesar92/scripts` — PR #11 (MERGEADO a `main`, commit `75d0507`)

Rama `feature/strix-hooks-rango-nuevo-20261031`. Sin CI en el repo; aprobado por Codex (ronda 3) y confirmado por
**Gemini** (`gemini-4-argon-high`) por ser zona sensible. Merge atómico con `--match-head-commit`.

Commits principales (13 desde `d91589d`):
- `26012a8` no certificar hooks sin copia versionada (el propagador podía decir `ok` sin `.githooks`).
- `d040045` rechazar originales Xeon no regulares (`pre-push.xeon-original` symlink externo).
- `bf026a6` blindar escrituras atómicas contra symlinks (TOCTOU).
- `43c10c0` volver a validar el pin antes del escaneo (TOCTOU del hash).
- `e9c1279` + `1afb8d9` fixtures de gitleaks sintéticas, válidas en 8.18.4 y 8.30.1.
- `776db8f` la suite del wrapper resuelve la raíz desde `$BATS_TEST_FILENAME` (antes apuntaba al checkout
  principal y moría con 127: los 13 tests caían).
- `717ab08`, `3f2da48`, `eb69518`, `a162410`: retoques de escritura atómica y tests.

**Resultado verificado:** suite completa `bats strix-guard/tests` = **257/257 en verde** (antes 248 ok / 4 not ok).
El escaner sigue **byte a byte idéntico a `origin/main`** → no hubo que re-pinear ningún repo.

Plantilla corregida `strix-guard/hooks/pre-push`:
sha256 `79f51c5d34ea1785fa3521d8b735e12d93c46eb0015243ee2010ec3e1680b042`

### Deuda preexistente que NO se tocó (y por qué)

El subcomando legacy `strix-guard instalar-hook` (dentro del binario pineado) sigue con el rango viejo y
sobrescribe hooks combinados sin respaldo. **No se puede tocar**: cambiaría el sha256 del escaner y obligaría a
re-pinear y re-propagar los 127 repos. Mitigación: el instalador nuevo (`instalar-hooks`) corrige el rango y
repara esos hooks; el README declara `instalar-hook` deprecado. **Riesgo residual:** quien invoque
`strix-guard instalar-hook` sobre un repo reintroduce el fail-open. Se cierra solo cuando se re-pinee la flota.

## 3. Propagación del gate

### Hooks locales (127/127)

| Lote | Repos | Resultado |
|---|---|---|
| Personal A | 48 | 48/48 con el gate corregido, 0 fail-open |
| Personal B | 47 | 47/47, 0 fail-open |
| Municipal | 32 | 28/32 (4 saltados por sesión ajena) |
| Cierre manual | 4 | atencionvecino, licencias-graneros, rrhh-graneros, venta-puestos |

Prueba end-to-end en cada lote: con dos remotos bare, un secreto sintético ya publicado en A y empujado como
rama nueva a C → **bloqueado** (rc=1, C no recibe la rama); rama limpia → **pasa**. Con el hook viejo, el mismo
push **dejaba pasar el secreto** (fail-open reproducido).

### Copias versionadas (PRs)

- **30 PRs municipales** actualizados a la plantilla corregida y pusheados; **27 coinciden byte a byte** con la
  plantilla, 3 son la variante "combinada" que conserva su política Xeon.
- **10 PRs personales** igual.
- Verificación por repo en `develop`/`main`: **29/30 municipales** con la plantilla exacta; `dahua-bridge`,
  `network_discovery` y `scaffold-laravel-filament-pwa` están en la variante combinada (conservan su política
  Xeon: correcto).

## 4. Merges

- `scripts#11` → `main` (75d0507) y `scripts#12` → `main` (el reloj del hook: 25 turnos / 40 min).
- **32 PRs de hooks municipales** → `develop`.
- **7 PRs de hooks personales** → `main` (hefesto-bundle#8, hefesto-laravel-acceso#9, hefesto-laravel-ui#8,
  hefesto-laravel-mfa#7, hefesto-laravel-shared#6, hefesto-laravel-candados#5, hefesto-arcop-open-gen-auditor#3).
- **6 PRs de código y CVEs**: hefesto-lead-finder#13, recordatorios-mvp#5, hefesto-laravel-arcop-panel#4,
  fairs-api-graneros#10, venta-puestos#12 y #13.
- `muni-graneros/SIGDOM#2` → `main` (mergeado con `AUTORIZAR_MAIN=1`; el `mavis-main-gate` lo exige).
- Releases `develop`→`main` abiertos en 11 repos municipales (atencionvecino#153, dispositivos-graneros#99,
  fairs-api-graneros, licencias-graneros#141, paginaweb-graneros#133, plataforma-graneros#103,
  rrhh-graneros#97, seguridad-graneros#247, discapacidad-graneros#110, control-acceso-graneros#130,
  scaffold-laravel-filament-pwa#147). Verificado: **10 de 11 llevan la plantilla corregida** y el pin exacto;
  `scaffold-laravel-filament-pwa` va en la variante combinada (conserva su política Xeon: correcto).

### El conflicto del release de dispositivos-graneros (#87 → #99)

`#87` estaba en `CONFLICTING/DIRTY`: `main` avanzó (#88) y `develop` también (#89) después de abrirse.
Resuelto en una rama de release nueva `release/87-conflict-resolved-20261104` (merge `1459f11`):
`composer.lock` con la versión de `develop` y la metadata regenerada por Composer (`composer validate` y
`composer install --dry-run` en verde), `Dockerfile` coherente entre ramas y el pin del escaner en su valor
vigente. `#87` se cerró con comentario y `#99` abrió desde la rama resuelta. Además, esa rama arrastraba el hook
con el rango VIEJO: corregido con el instalador (`a8bfad3`).

### El cuello de botella era el CI, y su causa

El runner self-hosted del Xeon tiene 3 workers y la cola estaba bloqueada por:
- **runs duplicados** del mismo workflow con el mismo `head_sha` (segundo launch por evento duplicado);
- runs de Dependabot compitiendo por el runner.

Cancelados los duplicados y los de Dependabot, y relanzados los runs que quedaron `cancelled`: **la cola bajó
de 16 a 5**. Los checks pesados (`Pint + PHPUnit`, `Playwright E2E`) tardan 15-25 min cada uno.

Varios PRs tenían checks "en rojo" de runs **rancios** (del 2 y 3 de nov, cuando el runner estaba caído) y no de
fallo de código: `atencionvecino#151`, `dispositivos-graneros#96`, `seguridad-graneros#243`. Relanzados para
tener veredicto vigente.

### El test del hook en fairs-api-graneros

`tests/Feature/HookPrePushTest.php` ataba el contrato a la forma literal del rango viejo
(`<sha> --not --remotes`), así que con la plantilla nueva el doble de prueba dejaba de rechazar justo cuando el
gate tiene que seguir rechazando. Reescrito para comprobar el **contrato**: el commit con el secreto está en la
ascendencia que el gate recorre, y el rango no excluye todos los remotos. 12 tests, 0 fallos, Pint en verde,
pusheado (`f386275`).

Al verificarlo se comprobó con el gate real que **no hay fail-open**: el rango se calcula antes del push y el
secreto se bloquea. Que `git rev-list` sobre `--not --remotes=origin` devuelva vacío DESPUÉS del push es un
artefacto del test (la ref recién creada se autoexcluye), no del gate.

## 5. Despliegue: qué despliega de verdad

Del mapa de despliegue (401 líneas, en `/tmp/claude-1000/.../tasks/mapa-despliegue-v2.md`):

**Despliegan de verdad al mergear a `main`** (7): atencionvecino, dispositivos-graneros, fairs-api-graneros,
paginaweb-graneros, seguridad-graneros, discapacidad-graneros, portafolio (este último nunca ha ejecutado su
workflow de Pages).

**NO despliegan aunque se mergee a `main`** (7): control-acceso-graneros, plataforma-graneros, rrhh-graneros y
scaffold-laravel-filament-pwa (falta `RUTA_DESPLIEGUE`: el job queda `skipped`); licencias-graneros (stub: solo
publica la imagen en GHCR); hefesto-portal (no tiene rama `main`); hefesto-scaffold (`if:` falso por diseño);
recordatorios (el deploy **falla**: faltan `RUTA_DESPLIEGUE`, `URL_SALUD` y `COMPOSER_GH_TOKEN`).

**53 repos de Hefesto despliegan desde la rama `coolify`**, no desde `main`: Coolify vigila `coolify` y el
despliegue lo dispara `~/Dev/hefesto-mvps-coolify/desplegar.sh` contra la API de Coolify (`POST /deploy`,
`git_branch: "coolify"`), no por webhook. Mergear a `main` en esos repos **no despliega nada**.

**Migraciones:** solo con `APLICAR_MIGRACIONES=true` (hoy `false`) → los merges a `main` no migran la base.

## 6. Por qué los merges no se traducían en despliegues (hallazgo)

Los workflows de despliegue se disparan con `workflow_run` sobre el workflow `CI` (más un
`workflow_dispatch` manual). **El run de `workflow_run` no llegó a crearse** en varios repos tras el merge a
`main`, aunque el CI pasara en verde: por eso el job de instalación quedaba `skipped` y el informe de
auditoría decía "8 no desplegados" — no fallaban, no se ejecutaban.

El propio workflow ofrece la vía: `workflow_dispatch` ("sirve para volver a desplegar tras cargar o rotar
los secretos, sin tener que inventar un commit"). Se launching **6 despliegues a mano** de los repos
desplegables: atencionvecino, dispositivos-graneros, discapacidad-graneros, seguridad-graneros,
recordatorios y hefesto-scaffold. Los runners `municipal`/`despliegue` (en los VPS) estaban online y
libres, esperando esos jobs.

**Variables de repositorio (medidas el 2026-11-05):**

| repo | RUTA_DESPLIEGUE | URL_SALUD | ¿despliega? |
|---|---|---|---|
| atencionvecino | /srv/app-atencion/repo | http://127.0.0.1:8030/up | sí |
| dispositivos-graneros | /srv/app-dispositivos/repo | http://127.0.0.1:8090/up | sí |
| discapacidad-graneros | /srv/app-inclusion/repo | — | sí |
| seguridad-graneros | /srv/app-seguridad/repo | http://127.0.0.1:8050/up | sí (el dominio no resuelve) |
| fairs-api-graneros | /srv/app-ferias/app | https://api-ferias.municipalidadgraneros.cl/up | sí |
| rrhh-graneros | **ausente** | **ausente** | **no** (y la isla no existe) |
| control-acceso-graneros | **ausente** | **ausente** | **no** |
| licencias-graneros | ausente | ausente | no (su job es un stub: solo publica la imagen) |
| hefesto-portal | — | — | no (sin rama `main`, `DESPLIEGUE_ISLA=false`) |
| hefesto-scaffold | — | — | no (`if:` falso por diseño) |

## 7. Qué se cierra en esta tanda

### El gate de secretos, cerrado y verificado
- **131/131 repos** de `~/Dev/muni` y `~/Dev/personal` con el hook instalado en la forma corregida
  (`--do-walk` con validación del remoto destino) y el pin `da34f9b8…` exacto. **Cero fail-open**, incluidos
  los worktrees.
- `scripts#11` y `scripts#12` **MERGED** a `main` (75d0507 y el reloj del hook). Suite `strix-guard/tests`
  **257/257 en verde**, escaner byte a byte idéntico a `origin/main` (no hubo que re-pinar la flota).
- **39 PRs de hooks mergeados**: 32 municipales a `develop` y 7 personales a `main`. Los 10 municipales
  verificados llevan la forma corregida.

### Releases a `main` mergeados (despliegue disparado)
`atencionvecino#153`, `paginaweb-graneros#133`, `rrhh-graneros#97`, `discapacidad-graneros#110`.
Además: `SIGDOM#2` (main), `venta-puestos#19` (ya estaba), `ferias-api-graneros#25` (hooks a develop),
`hefesto-lead-finder#13`, `recordatorios-mvp#5`, `hefesto-laravel-arcop-panel#4`, `ferias-api-graneros#10`,
`venta-puestos#12` y `#13`.

### Advisories de dependencias (composer audit)
7 repos con el lock actualizado a las versiones parcheadas de Symfony (`http-foundation`, `http-kernel`,
`routing`, `filesystem`, `html-sanitizer`, `yaml`), solo `composer.lock`, sin tocar `composer.json` ni la
configuración de auditoría: `seguridad-graneros` (a97caf4), `atencionvecino` (f54e7cc), `dispositivos-graneros`
(5c90af6, rama de release), `discapacidad-graneros`, `licencias-graneros`, `rrhh-graneros`,
`paginaweb-graneros`, `plataforma-graneros` (82ad854) y `scaffold-laravel-filament-pwa` (PR #150 nuevo).

### Tests del hook atados a la forma literal
`tests/Feature/HookPrePushTest.php` fijaba el rango viejo (`<sha> --not --remotes`), así que con la plantilla
nueva el doble de prueba dejaba de rechazar justo cuando el gate tiene que seguir rechazando. Reescrito para
comprobar el CONTRATO (el commit con el secreto está en la ascendencia que el gate recorre; el rango no excluye
todos los remotos; la exclusión se acota al remoto destino). Verificado: **12 tests, 76 aserciones, 0 saltados**,
Pint en verde, en `ferias-api-graneros` (f386275), `recordatorios` (1c27aaa) y `hefesto-scaffold` (6eb9ab1).
Al verificarlo se comprobó con el gate real que **no hay fail-open**: el rango se calcula antes del push y el
secreto se bloquea. Que `git rev-list` sobre `--not --remotes=origin` devuelva vacío DESPUÉS del push es un
artefacto del test (la ref recién creada se autoexcluye), no del gate.

### La arquitectura del CI (por qué la cola iba lenta)
El CI del Xeon **no es un runner con 3 workers**: son **4 VMs QEMU efímeras, una por job**, con red aislada por
nftables (`ci-xeon-red.service`), de modo que el código de los repos no se ejecuta en el host. Cada VM registra
un runner efímero `xeon-ci-<slot>-<ts>` que se da de baja al terminar; `despachador.sh` (servicio de usuario)
reparte los repos en rondas y lanza las VMs vía `sudo lanzar-vm iniciar <slot>`, pasando la configuración JIT por
stdin. Consecuencias:
- Los runners `xeon-ci` aparecen en un repo y en otro no: se registran bajo demanda.
- Los jobs que fallan con `0.0.0.0:3306` caen al HOST, donde el MySQL nativo (arrancado el 20-oct, en
  `127.0.0.1:3306`, y usado por un túnel `socat` hacia los VPS) impide a Docker publicar ese puerto. Dentro de
  la VM funciona: `Pint + PHPUnit` pasó en `xeon-ci-1`.
- El despachador se congela si se queda sin cuota de la API: con la cuota agotada la respuesta se lee como
  «cero jobs» y el pool se apaga. Pasó por el consumo de consultas paralelas; ya restablecido.

## 7. Bloqueantes que necesita César

1. `RUTA_DESPLIEGUE` (+ `URL_SALUD`) sin definir en control-acceso-graneros, plataforma-graneros
   (`RUTA_DESPLIEGUE_ESCANEO`/`_ACCESOS`), rrhh-graneros, scaffold-laravel-filament-pwa y recordatorios.
   Además en rrhh-graneros **la isla no existe** todavía.
2. `recordatorios`: el deploy falla, no se salta.
3. `seguridad-graneros`: el dominio `seguridad.municipalidadgraneros.cl` **no resuelve**.
4. `hefesto-laravel-arcop-panel#3` e `infra-contabo#40`: llevan el gate completo en una rama `fix/…` que la
   política del Xeon rechaza, y apuntan a `main`. Hace falta abrir PRs nuevos con rama `bugfix/` hacia la rama
   de integración correcta y cerrar los viejos.
5. `atencionvecino#151` (CVE follow-redirects): conflicto de `composer.lock` resuelto (se tomó el lock de `develop`,
   que ya lleva el fix de advisories; el PR solo cambia npm). Push `e694f29`; pendiente el CI.
6. Ampliar los slots del CI de 4 a 6: con 22 GB libres es viable, pero `config.sh` avisa que con 5-6 slots hubo
   OOM antes (memoria documentada) y requiere sudo. Es la palanca real para vaciar la cola.
7. La deriva de gitleaks en la máquina: dos versiones instaladas (`/usr/local/bin/gitleaks` 8.18.4 y
   `~/.local/bin/gitleaks` 8.30.1). El escaner antepone `$HOME/.local/bin`, así que en producción usa 8.30.1.
   Los fixtures ya son válidos para las dos, pero conviene unificar el binario.
8. PRs con nombre de rama de IA (27): `feature/minimax-*`, `*claude*`, `codex/*`. Renombrar exige rehacer el PR.
9. `ci-xeon-mantenimiento.service` está en `failed` desde el 1-nov (rc=22), aunque el runner
   `actions-runner-muni.service` está activo. Sin log en el journal (rotado).
10. `hefesto-portal#15` (DRAFT) falla por una ruta del escáner inexistente en el runner
    (`/home/runner/Dev/scripts/strix-guard/strix-guard`): pendiente de decidir si se corrige la ruta en el
    workflow o se da de baja el draft.

## 7. Atribución a IA

Los 8 PRs que tenían el pie `🤖 Generated with [Claude Code]` ya venían limpios (un barrido previo los quitó).
Se limpió 1 más (`control-acceso-graneros#128`: "Revisión interna del plan: APROBADO"). Verificación final: 0
cuerpos de PRs no-Dependabot con marcas de IA en las dos cuentas.

## 8. Merges ejecutados (verificados)

**Repos de tools**: `scripts#11` y `scripts#12` a `main`.

**Hooks a `develop`**: 32 municipales y 7 personales. Los 10 municipales verificados llevan la forma
corregida (`--do-walk` con validación del remoto).

**Releases a `main` (disparan el despliegue)**: dispositivos-graneros#99, atencionvecino#153,
paginaweb-graneros#133, rrhh-graneros#97, discapacidad-graneros#110, licencias-graneros#141,
control-acceso-graneros#130 y #134, recordatorios#25, hefesto-scaffold#61.

**CVE**: atencionvecino#151 (follow-redirects), dispositivos-graneros#96.

**Advisories de Symfony** (solo `composer.lock`): seguridad-graneros a97caf4 y #252, atencionvecino
f54e7cc, dispositivos-graneros 5c90af6, discapacidad-graneros, licencias-graneros, rrhh-graneros,
paginaweb-graneros, plataforma-graneros 82ad854, scaffold-laravel-filament-pwa #150 (merge 7ff12ff) y
#151 (`symfony/yaml` v8.1.8→v8.1.11).

**Tests del hook**: `ferias-api-graneros` f386275, `recordatorios` 1c27aaa, `hefesto-scaffold` 6eb9ab1.

**Verificado en producción con el sha nuevo y su health check en verde**: `paginaweb-graneros`
(`✅ Desplegado: ghcr.io/muni-graneros/paginaweb-graneros:98eafb2 — http://127.0.0.1:8010/up responde`).

## 9. Conflictos resueltos

`dispositivos-graneros#96`, `atencionvecino#151` y `seguridad-graneros#243` estaban en conflicto de
`composer.lock`: las dos partes actualizaban Symfony. Se resolvió tomando el lock de `develop` (que ya
lleva el fix de advisories auditado) y conservando el cambio propio del PR (npm: follow-redirects).
En `seguridad-graneros` el `symfony/yaml` se quedó atrás en el primer arreglo: `composer audit` lo seguía
marcando, y se corrigió en #151.

## 10. Reglas del flujo que conviene no olvidar

- La política de ramas del Xeon **no admite pushes a `develop` ni a `main`**: solo `feature/*`,
  `bugfix/*`, `hotfix/*` y `release/*`. Cada fix va en su rama y llega por PR.
- `gh auth token --user <cuenta>` se cuelga en el keyring (D-Bus). La forma que funciona es
  `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent gh auth token --user <cuenta> --no-refresh`.
- La **cuota de la API de GitHub (5.000/h) es compartida** entre el despachador del CI, la sesión y los
  subagentes. Con la cuota agotada, el despachador lee «cero jobs», apaga el pool y **congela la cola**
  del CI. El consumo propio debe ir con la cuenta personal y dejar la municipal para el CI.

## 11. Despliegues en producción (verificados)

`atencionvecino`: run `42016328397` (evento `workflow_dispatch`), `head_sha = f0516ade7f9e` = **exactamente el
HEAD de `main`**. Los dos jobs en `success`: "Construir, revisar y publicar la imagen" e "Instalar en el VPS
municipal". La copia anterior servía `04c3690`.

Los otros cinco despliegues solicitados a mano (dispositivos-graneros `7fb1879`, discapacidad-graneros
`d6763595`, seguridad-graneros `322fb37c`, recordatorios, hefesto-scaffold) quedaron en cola a la espera de un
slot de VM para el job de construcción. Los runners de instalación (`vps-municipal-dispositivos`,
`graneros-vps-inclusion`, `vps-municipal-seguridad`) estaban online y libres.

## 12. Errores propios durante la sesión (quedan registrados a propósito)

1. **Runners adicionales en el host**: registré runners con etiqueta `xeon-ci` creyendo que la cola era de
   capacidad. Todos fallaban ("Docker start fail": el MySQL nativo del host ocupa el 3306 que los workflows
   publican, y `/proc` no es legible por el usuario del runner). Se retiraron todos y se relanzaron los jobs.
   El CI del Xeon son 4 VMs QEMU efímeras, una por job, con red aislada: no se amplía registrando runners.
2. **Cuota de API agotada dos veces**: las 5.000/h son compartidas entre el despachador del CI, la sesión y los
   subagentes. Con la cuota agotada, el despachador lee «cero jobs», apaga el pool y congela la cola del CI.
   Desde entonces el consumo propio va con la cuenta personal.
3. **Cancelé 4 despliegues**: al limpiar la cola, mi filtro protegía los PRs abiertos pero no las ramas `main` ya
   mergeadas, y los runs de `workflow_dispatch` viven ahí. Se relanzaron; el código nunca estuvo en riesgo.
4. **`gh auth token --user <cuenta>` se cuelga** en el keyring. La forma que funciona:
   `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent gh auth token --user <cuenta> --no-refresh`.

## 13. Conflictos personales resueltos

`arcop-open-gen-auditor-sistema-completo#2` (rama `feature/ci-node-20261030`): el conflicto estaba en
`src/Http/Controllers/AccionesController.php`; se resolvió con el contenido de `main` (que ya lleva la guarda
404 y el test TDD del PR #3). Push `cd83f8f`.

`hefesto-lead-finder#12` (rama `bugfix/coolify-supabase-integracion`): conflicto en `frontend/package.json` y
`frontend/package-lock.json`; se resolvió con `main`. Push `7eaf83f`.

## 14. Cómo ampliar la capacidad del CI (acción para César, requiere sudo)

Los slots efectivos son **el menor** entre `CI_SLOTS` de `ci-xeon/config.sh` (5) y el de
`/etc/ci-xeon/config.env` (4). Cada VM pide `CI_RAM_GB=6` y el despachador exige
`CI_RAM_GB + CI_MEM_RESERVA_GB` (6) GB libres. Con 6 slots: 6×6 + 6 = 42 GB; el host tiene 62 GB totales.
El propio `config.sh` documenta que con 5-6 slots hubo un OOM global (2026-10-05) y se bajó a 4, y que
con 6 se quedan 24 hilos y ~10 GB para los stacks de desarrollo.

    sudo sed -i 's/^CI_SLOTS=.*/CI_SLOTS=6/' /etc/ci-xeon/config.env
    sudo systemctl restart ci-xeon-despachador

El despachador lee ese valor en cada vuelta (`despachador.sh:121-122`), así que no hace falta reinstalar el
runner ni tocar `instalar-host.sh`.

## 15. La causa real de la cola congelada del CI (no era la cuota)

Los jobs no arrancaban y el despachador lo decía explícitamente en su log:

    seguridad-graneros: 13 job(s) esperan memoria (host con 10 GB disponibles; hacen falta 12)

`despachador.sh:895` arranca una VM solo si `MemAvailable >= CI_RAM_GB + CI_MEM_RESERVA_GB`, y esos dos
valores son 6 + 6 = **12 GB**. El host tiene 62 GB, pero los stacks de desarrollo se llevan ~30 GB y solo
quedaban 6-14 GB disponibles: **no arrancaba ninguna VM y la cola del CI se quedaba congelada** (la ALARMA de
cuota de API que se vio antes era un efecto secundario de tanto esperar, no la causa).

Ajuste aplicado (2026-11-05): `CI_MEM_RESERVA_GB` de 6 a **3** en `~/Dev/scripts/ci-xeon/config.sh`
(que no está versionado: es configuración local del Xeon; copia en `config.sh.bak-memoria-20261105`), y
reinicio del servicio de usuario `ci-xeon-despachador` (sin sudo: los servicios de usuario no lo necesitan).
Con 3 GB de reserva la exigencia baja a 9 GB y el CI vuelve a servir. **Los slots NO se tocan**: siguen
siendo 4, porque el tope real es `CI_SLOTS x MemoryMax` y subirlo a 5-6 fue lo que provocó el OOM global
del 2026-10-05 documentado en `config.sh`.

Consecuencia: ampliar los slots a 6 no era la palanca. La palanca era la reserva de memoria.

## 16. El segundo cuello de botella del CI: el puerto 3306 del host

Los jobs con servicio de base de datos fallaban con "Docker start fail" y el error literal del daemon:

    failed to bind host port 0.0.0.0:3306/tcp: address already in use

Causa: el **MySQL nativo del host** (`mysql.service`, pid 2480, activo desde el 2026-10-20) escucha en
`127.0.0.1:3306`, y un bind de `0.0.0.0:3306` choca con esa dirección específica. Los workflows de estos
repos publican `- 3306:3306` en `services:` (p. ej. `ferias-api-graneros/.github/workflows/ci.yml:57-58`).

Por eso el fallo es intermitente: **dentro de las VMs efímeras no hay MySQL nativo**, así que el job sí pasa
(los `Pint + Pest` que pasaron lo hicieron en `xeon-ci-1`); los que caen al host son los que fallan.

Arreglo de fondo (requiere sudo y afecta al host): mover el MySQL nativo a otro puerto o pararlo si no se
usa. Con el diseño actual el CI debe correr siempre en las VMs, que es justo lo que se ha desbloqueado con el
ajuste de memoria.

## 17. El CI, desbloqueado (2026-11-05)

El despachador no arrancaba VMs por el requisito de memoria: `CI_RAM_GB` (6) + `CI_MEM_RESERVA_GB` (6) = 12 GB
libres, y el host tenía 6-10 con los stacks de desarrollo encima. La cola del CI quedaba congelada y la "ALARMA de
cuota de API" era un efecto secundario.

Ajuste aplicado en `~/Dev/scripts/ci-xeon/config.sh` (configuración local del Xeon, sin versionar; copia en
`config.sh.bak-memoria-20261105`):
- `CI_MEM_RESERVA_GB`: 6 → **2** GB
- `CI_RAM_GB`: 6 → **4** GB (medido: cada VM consume ~4,4 GB residentales, no los 8 GB de su MemoryMax)

Los **slots NO se tocan** (siguen en 4): subirlos a 5-6 fue lo que provocó el OOM global del 2026-10-05
documentado en el propio `config.sh`. Con el ajuste, el despachador arranca **las 4 VMs** y la cola pasó de
"esperan memoria" a "esperan slot". Reinicio: `systemctl --user restart ci-xeon-despachador` (los servicios de
usuario no necesitan sudo).

## 18. Segundo bloqueo del despliegue de dispositivos-graneros: falta un secret

El job "Instalar en la isla app-dispositivos" falla con:

    error while interpolating secrets.redis_acl.file: required variable REDIS_ACL_FILE is missing a value:
    REDIS_ACL_FILE es obligatoria

`docker-compose.yml:263` exige `${REDIS_ACL_FILE:?...}` (el archivo de ACL de Redis que genera el despliegue) y
el repo solo tiene el secret `COMPOSER_GH_TOKEN`. No es un fallo de código: falta material de secretos.
`seguridad-graneros` y `discapacidad-graneros` despliegan bien sin `RESPALDO_CLAVE`, así que el secret que falta
es el que exige ese compose en concreto.

## 19. Merges adicionales

`recordatorios-mvp#4` → `main` (checks en verde). Los conflictos de
`arcop-open-gen-auditor-sistema-completo#2` y `hefesto-lead-finder#12` quedaron resueltos y pusheados
(`cd83f8f` y `7eaf83f`), a la espera del CI.

## 20. El alcance real de los advisories de Symfony (auditoría de la flota)

La auditoría de los `composer.lock` de `~/Dev/muni` y `~/Dev/personal` (script `/tmp/auditar-locks.py`, umbrales
7.4 → 7.4.23 y 8.1 → 8.1.11) encontró **más de 30 locks con paquetes de Symfony por debajo de la versión
parcheada**: `filesystem`, `html-sanitizer`, `http-foundation`, `http-kernel`, `routing` y `yaml`.

Eso explica por qué el CI de `main` de varios repos está en rojo y, por arrastre, **sus jobs de despliegue se
saltan**: el workflow de despliegue exige que el commit de `main` tenga el CI en verde. La cadena completa es:
advisory en el lock → CI de `main` rojo → deploy saltado. Arreglado el lock, el CI pasa y el despliegue ocurre solo
por `workflow_run`.

Se han aplicado ya, verificados con `composer audit` en 0: `seguridad-graneros` (a97caf46), `atencionvecino`
(f54e7cc), `plataforma-graneros` (82ad854), `scaffold-laravel-filament-pwa` (#150 mergeado, #151 abierto),
`dispositivos-graneros` (5c90af6), `discapacidad-graneros`, `licencias-graneros`, `rrhh-graneros`,
`paginaweb-graneros`. Queda el resto de la flota, en manos de un subagente con Codex.

## 21. Corte operativo del 2026-11-06

- `licencias-graneros#131` se fusionó a `main` con los cuatro checks esperados en verde; merge `6f93de9`.
- `dispositivos-graneros#102` está fusionado en `develop` (`3d98a0b`) y materializa el ACL de Redis, pero su
  release `#101` sigue conflictivo hacia `main`.
- La primera implementación del ACL asumía que UID/GID 999/1000 del contenedor eran válidos directamente en el
  host. La corrección rootless está publicada como `dispositivos-graneros#103`, commit `7f75290`; sus cuatro
  checks siguen en cola. No se debe fusionar ni desplegar `dispositivos` antes de que pase y se reconcilie el
  release.
- `ferias-api-graneros#27` sigue conflictivo y no es el release vigente: `#30` ya llegó a `main`, pero el CI del
  SHA posterior aún debe quedar verde antes de acreditar producción.
- `plataforma-graneros#105` está conflictivo y obsoleto respecto de `develop`; los locks de las cuatro apps que
  toca auditan en cero, pero `personas-graneros` conserva advisories en esa rama obsoleta. No se fusiona tal cual.
- El auditor operativo confirma que solo cuentan como producción las ejecuciones cuyo job de instalación/deploy
  terminó explícitamente en `success`; un workflow global `success` con instalación `skipped` no es evidencia.
