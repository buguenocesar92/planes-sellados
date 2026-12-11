# Plan ci-personal-dos-slots: CI de Hefesto en el Xeon con 2 slots como máximo, hasta el 31-dic, con admisión por carga-segura

Worktree: `/home/cesar/ai-worktrees/ci-xeon-personal-dos-slots`, rama `feature/ci-personal-dos-slots`, sobre `a2f6dec`
(el `main` que corre la instancia personal en `~/Dev/scripts/ci-xeon-personal`).

Autorización de César, en persona, 3-dic: «Autorizo hasta fin de mes 2 slots de CI en el Xeon, solo para repos de
buguenocesar92, dentro de carga-segura.» Brain: muni sigue solo en GitHub; poda al terminar. Hoy el código no
garantiza ninguna de las tres condiciones por sí mismo: depende de valores del host que cualquiera puede cambiar.

## Datos de cliente: no

## Diagnóstico

- `despachador.sh:145-194` (`slots_max`/reparto): el tope de la personal sale de `CI_SLOT_PRIMERO..min(CI_SLOTS,
  /etc/ci-xeon/config.env)` cruzado con `CI_SLOTS_SIN_CACHE` y, con préstamo (`:209-238`), puede usar los slots
  municipales. No hay un tope absoluto de VMs simultáneas por instancia.
- No hay fecha de vencimiento: encendido, corre hasta que alguien lo apague.
- `config.sh:69`: sin `CI_DUENO`, el dueño por defecto es `muni-graneros`. Si a `personal.env` le faltara la línea,
  la instancia «personal» despacharía repos municipales.
- `despachador.sh:698-735` (`lanzar`): pide el runner JIT y llama a `sudo lanzar-vm iniciar`. Las VMs son la unidad
  del sistema `ci-xeon-vm@N` (`MemoryMax=8G`, slice del sistema): no pasan por `~/bin/carga-segura`, así que no
  esperan a que el equipo esté tranquilo ni respetan el cupo de trabajos pesados.
- `despachador.sh:1000`: el script se puede cargar con `source` sin entrar al bucle. Así lo usan los tests
  (`tests/test-dueno-despachador.bats:8-42`, con `gh` y `systemctl` simulados y `FAKE_ACTIVOS`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: tres guardas de entrada en `lanzar` y una al arrancar.

## Reglas para el constructor

- Solo este worktree. Archivos permitidos: `despachador.sh` y `tests/test-cupo-personal.bats` (nuevo). Nada bajo `.superpowers/` se commitea.
- **Prohibido:** arrancar, habilitar o detener unidades de systemd; `sudo`; `lanzar-vm` real; `gh` real (en los tests
  va simulado); `gh variable set`; tocar `~/.config/ci-xeon/personal.env`, `/etc/ci-xeon` o
  `~/Dev/scripts/ci-xeon-personal`; push; docker; subir `CARGA_MAX_*`; `pkill -f`; `.env`; leer tokens; correr
  verificaciones que este plan no pide. Si una verificación se corta: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh ci-personal-dos-slots <N|final> [--rojo] '<comando exacto>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Test antes que código.

## Tarea 1: tope de simultáneas, vencimiento, dueño fijo y admisión por carga-segura

**Criterios de aceptación (`despachador.sh`):**

1. **`CI_MAX_SIMULTANEOS`** (opcional, entero ≥ 1; inválido → `log` de error y `exit 2` al arrancar, antes del
   bucle). Función `slots_ocupados_instancia`: cuenta los archivos `"$ESTADO/slot-N"` cuya VM está activa
   (`slot_activo N`). Al principio de `lanzar`, si está definido y `ocupados ≥ CI_MAX_SIMULTANEOS`:
   `log "slot ${slot}: tope de ${CI_MAX_SIMULTANEOS} VMs simultáneas alcanzado; no lanzo ${r}"` y `return 0`, sin
   pedir JIT. Sin la variable no cambia nada (la municipal sigue igual).
2. **`CI_VENCE`** (opcional, `AAAA-MM-DD`; inválido → `exit 2` al arrancar). Al principio de `lanzar`, si
   `date +%F` es posterior a `CI_VENCE`:
   `log "VENCIDO: la autorización de CI_VENCE=${CI_VENCE} terminó; no lanzo ${r}"` y `return 0` sin pedir JIT. La
   limpieza de slots y bajas sigue funcionando. El 31-dic todavía lanza; el 1-ene ya no.
3. **Dueño fijo de la personal**: al arrancar (junto a la validación de `CI_ENTIDAD`, `despachador.sh:1007-1010`),
   si `CI_ENTIDAD=personal` y `CI_DUENO` no es exactamente `buguenocesar92`:
   `log "ERROR: la instancia personal solo despacha repos de buguenocesar92 (CI_DUENO=${CI_DUENO}); no arranco"` y
   `exit 2`. La validación va en una función `validar_instancia` que el bucle llama y los tests pueden llamar.
4. **`CI_CARGA_SEGURA=1`**: en `lanzar`, después de los criterios 1 y 2 y **antes** de pedir el JIT (fuera de
   `CI_SECO`), admisión con `timeout "${CI_CARGA_ESPERA_S:-60}" carga-segura "ci-xeon-${CI_ENTIDAD:-muni}-slot-${slot}" -- true`.
   Si sale distinto de 0: `log "slot ${slot}: carga-segura no admitió el lanzamiento (rc=<rc>); reintento en la próxima vuelta"`
   y `return 0`, sin JIT ni runner creado. `CI_CARGA_ESPERA_S` inválido → 60. Sin `CI_CARGA_SEGURA` no cambia nada.
5. Orden en `lanzar`: vencimiento → tope → admisión → (lo de hoy). `CI_SECO=1` aplica vencimiento y tope, pero no
   llama a carga-segura.

**Test nuevo `tests/test-cupo-personal.bats`** (lo escribe el constructor, **commiteado en rojo antes del código**,
con el mismo `setup` que `tests/test-dueno-despachador.bats:8-42` más un `carga-segura` simulado en
`$BATS_TEST_TMPDIR/bin` que anota sus argumentos en `$BATS_TEST_TMPDIR/carga.log` y sale con
`$(cat $BATS_TEST_TMPDIR/carga.rc 2>/dev/null || echo 0)`, y un `sudo` simulado que anota en `sudo.log` y sale 0).
Casos exactos, uno por `@test`:
- `cp1`: `CI_MAX_SIMULTANEOS=2`, slots 4 y 5 con `slot-N` en `$ESTADO` y VM activa (`FAKE_ACTIVOS`), `lanzar repo 6`
  → sale 0, la salida tiene «tope de 2 VMs simultáneas», `gh.log` no tiene `generate-jitconfig`, `sudo.log` vacío.
- `cp2`: `CI_MAX_SIMULTANEOS=2` con un solo slot activo → `gh.log` sí tiene `generate-jitconfig`.
- `cp3`: `CI_MAX_SIMULTANEOS=2` con `slot-4` en `$ESTADO` pero VM **inactiva** → cuenta 0 ocupados y lanza.
- `cp4`: `CI_VENCE` = ayer (`date -d yesterday +%F`) → «VENCIDO», sin `generate-jitconfig`.
- `cp5`: `CI_VENCE` = hoy → lanza (pide JIT).
- `cp6`: `CI_ENTIDAD=personal CI_DUENO=muni-graneros`, `run validar_instancia` → status 2 y el mensaje del criterio 3;
  con `CI_DUENO=buguenocesar92` → status 0; con `CI_ENTIDAD=muni CI_DUENO=muni-graneros` → status 0.
- `cp7`: `CI_MAX_SIMULTANEOS=abc` o `CI_VENCE=31-12-2026` → `validar_instancia` status 2.
- `cp8`: `CI_CARGA_SEGURA=1`, `carga.rc` = 1 → «carga-segura no admitió», sin `generate-jitconfig`, y `carga.log`
  contiene `ci-xeon-personal-slot-5 -- true` (con `CI_ENTIDAD=personal`, slot 5).
- `cp9`: `CI_CARGA_SEGURA=1`, `carga.rc` = 0 → pide JIT y llama a `sudo` (lanzar-vm).
- `cp10`: sin `CI_MAX_SIMULTANEOS`, `CI_VENCE` ni `CI_CARGA_SEGURA` y 3 slots activos → lanza igual que hoy y
  `carga.log` no existe.

**Verificación:**
- Rojo: `bash $S/verificar.sh ci-personal-dos-slots 1 --rojo 'bats tests/test-cupo-personal.bats'` ≠ 0.
- Verde: `bash $S/verificar.sh ci-personal-dos-slots 1 'carga-segura ci-personal-dos-slots -- bats tests/'` sale 0
  (suite completa del repo).

## Verificación final

- `bash $S/verificar.sh ci-personal-dos-slots final 'shellcheck -x despachador.sh'`
- `bash $S/verificar.sh ci-personal-dos-slots final 'red-team-fuzzer .'`
- `bash $S/verificar.sh ci-personal-dos-slots final 'universal-pattern-detector --with-semgrep .'` (exigido por la
  compuerta instalada; sobre bash analiza 0 archivos: no es evidencia de calidad)
- `bash $S/verificar.sh ci-personal-dos-slots final 'test -z "$(git diff --name-only a2f6dec..HEAD | grep -vxE "despachador\.sh|tests/test-cupo-personal\.bats")"'`

## Fuera de alcance (pasos de despliegue, los hace el arquitecto tras la aprobación, con aviso previo a Brain)

1. Integrar la rama en el checkout `~/Dev/scripts/ci-xeon-personal` (y PR en GitHub según el flujo del repo).
2. `~/.config/ci-xeon/personal.env`: `CI_MAX_SIMULTANEOS=2`, `CI_VENCE=2026-12-31`, `CI_CARGA_SEGURA=1`; quitar o
   dejar vacías `CI_PRESTAMO_*` (sin préstamo de slots municipales); comparar `CI_REPOS` con sus `.bak` y dejar solo
   repos de buguenocesar92 con PR activos.
3. Para tener 2 slots y no 1: `CI_SLOTS_SIN_CACHE="4 5"` en `/etc/ci-xeon/config.env` (sudo: lo corre César).
4. `RUNNER_CI=xeon` (variable de repo) solo en los repos Hefesto con PR activos; `patron-oportuno` manda Dependabot
   al Xeon aunque no tenga la variable (su `ci.yml:12`): revisarlo antes.
5. `systemctl --user start ci-xeon-despachador-personal.service` solo después del aviso a Brain. La municipal sigue
   apagada.
6. Límite honesto: carga-segura **admite** el lanzamiento (espera calma y cupo), pero la VM corre en la unidad del
   sistema con `MemoryMax=8G` (16 GB para 2 VMs), no en el slice de usuario de 64G ni en el scope de carga-segura;
   y el cupo de carga-segura no cuenta las VMs ya en marcha. Contarlas es un carril aparte en config-claude
   (`carga-segura` se instala desde ahí).

PLAN_LISTO
