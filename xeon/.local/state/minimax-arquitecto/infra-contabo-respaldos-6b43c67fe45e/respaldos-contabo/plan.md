# respaldos-contabo: encender los respaldos restic en Contabo, plan plataforma (7d/4s/3m) para las islas propias, premium 12 mensuales solo clientes y retención legal por isla (calify 28 días: forget 05:00/11:00, por fecha absoluta y alerta de antigüedad)

Base de la revisión: `f629a94` (punta de `main` = `origin/main`, merge de #91). HEAD esperado al empezar: `f629a94`.
Rama `feature/respaldos-contabo` (worktree `/home/cesar/ai-worktrees/infra-contabo-respaldos`), PR nuevo contra
`main` de `Hefesto-spa/infra-contabo`.

> **Zona sensible: sí.** Infra de producción de Hefesto: respaldos restic, su retención y una promesa legal publicada
> al titular (calify: «los respaldos se borran dentro de 30 días»).

Sin Docker: ninguna tarea lo necesita (no hay sección «Docker permitido»); `tests/respaldos-postgres-docker.bats` corre
solo en el CI de GitHub. Este PR **no toca** `group_vars/contabo/secretos.sops.yaml`.

Revisión 3 (6-dic): atiende las 7 objeciones de `critica-plan.md`, los requisitos (a) alerta de antigüedad y (b) borrado
por fecha absoluta, y la decisión de César del 6-dic (plan `plataforma`). Detalle en «Respuesta a la crítica».

## Diagnóstico

- Decisión de César y del coordinador: encender los respaldos restic de Contabo con la restauración de prueba mensual
  real; retención por plan con un plan nuevo `plataforma` para las islas propias; retención legal por isla para calify.
- Interruptores: `roles/respaldos/defaults/main.yml:4` (`respaldos_activo: false`) y `:94`
  (`respaldos_restaurar_activo: false`). Los defaults se quedan en false (`tests/respaldos-rol.bats:36,45` lo exigen);
  el cambio va en `group_vars/contabo/vars.yml`, cuyo comentario `:300-301` dice «apagados hasta probar una
  restauración» (`:302` es `respaldos_cuenta_islas: hefesto`). `tests/multi-servidor.bats:77-113` fija con su valor
  toda variable nueva de Contabo respecto de la línea base (`nuevas`): se suman ahí las dos.
- **Planes (decisión de César, 2026-12-06):** `roles/respaldos/files/respaldo:257-264` (`politica()`) tiene basico,
  intermedio y premium (`:261`, `--keep-monthly 3`); `roles/respaldos/vars/main.yml:87`
  `respaldos_planes: [basico, intermedio, premium]`.
  - Nuevo `plataforma` = `--keep-daily 7 --keep-weekly 4 --keep-monthly 3` (~4 meses) para **`isla-control`**
    (`group_vars/contabo/vars.yml:139-141`, hoy premium) e **`isla-hefestocotizador`** (`:283-284`, hoy premium).
    Ley 21.719 (minimización): las islas propias no pasan de ~4 meses.
  - `premium` sube a `--keep-monthly 12` (~1 año) y queda **solo para islas de clientes** con ese plan (hoy: calify,
    cuyo forget usa además su retención legal, ver abajo).
  - Tests que fijan la política: `tests/respaldos.bats:349-360` (política) y `:362-376` (techo; exige «Retención
    máxima» en `docs/dominio-hefesto-studio.md` §6.2, `:333-346`). También la nombran `README.md:702-703` y
    `docs/islas-hefesto-ejemplo.yml:96`. `tests/isla-cotizador.bats:63` fija el `.respaldo` del cotizador con
    `"plan":"premium"`: pasa a `"plataforma"` en la Tarea 3.
  - El rol no validaba el `respaldo.plan` de las islas (solo servidor/nfc `validar.yml:30-31`, tenants `:49` y
    adicionales `:97`): un plan mal escrito recién fallaba en el forget. La Tarea 2 agrega «Validar el plan de
    respaldo de las islas» (msg fijo).
  - El techo actual (`:362`) solo mira `--keep-X <número>`: una opción `--keep-within "${VAR}d"` pasaría sin control; el
    test nuevo lo cierra (solo esa forma exacta, una vez).
- `cmd_forget` (`respaldo:266-279`) aplica siempre la política del plan. `cargar_repo` (`:110-123`) lee del `.conf`
  solo `RESPALDOS_PLAN RESPALDOS_TIPO RESPALDOS_DOCKER_HOST RESPALDOS_CUENTA` (con `cargar_env`, como datos) y pone en
  vacío las que lee: la nueva `RESPALDOS_RETENCION_DIAS` se agrega igual (vacía antes de leer, para que el entorno de
  quien llama no la inyecte).
- **Garantía de borrado de la retención legal** (repos con `RESPALDOS_RETENCION_DIAS`, en `cmd_forget`):
  1. `retencion()`: `forget --prune --keep-within <N>d --group-by '' --max-unused 0`.
     - `--group-by ''`: restic agrupa por `host,paths` por omisión y conserva siempre el último snapshot de cada grupo;
       `cmd_backup` solo pasa las rutas que existen (`respaldo:229-233`) y cada dump es su propio snapshot. Sin grupos,
       la retención se aplica a todo el repo. Costo (declarado en §6.2): si un dump falla más de N días seguidos, sus
       snapshots caducan.
     - `--max-unused 0`: `prune` tolera por omisión 5 % de datos sin uso en packs mixtos; con 0 reescribe esos packs y
       no deja blobs borrados. Opción de prune que `forget --prune` acepta (`cmd/restic/cmd_prune.go`,
       `AddLimitedFlags`; `doc/060_forget.rst`, «Customizing pruning»).
  2. **(b) Borrado por fecha absoluta** (`borrar_por_fecha`): `--keep-within` cuenta desde el snapshot MÁS NUEVO, no
     desde hoy (`doc/060_forget.rst`): si el backup deja de correr, lo viejo no caducaría. Por eso, después del
     keep-within, `restic snapshots --json` lista id y fecha, y los de fecha anterior a `ahora - N días` se borran con
     `restic forget --prune --max-unused 0 <ids>`. Funciona sin snapshot nuevo. El reloj sale de `date +%s`, o de
     `RESPALDOS_AHORA_EPOCH` si es un epoch válido (`^[1-9][0-9]{8,10}$`; solo para los tests). Un id que no sea hex de
     64 o una fecha que `date -d` no lea → `RESPALDO_FALLO … etapa=fecha rc=formato` y no borra nada de ese listado.
  3. **(a) Alerta de antigüedad**: el mecanismo existente de `cmd_cuota` (`respaldo:296-406`: `RESPALDO_ANTIGUO` si el
     snapshot más nuevo tiene más de `RESPALDOS_MAX_HORAS`, 26 h por omisión, o no hay) se extrae a `antiguedad()` y
     el forget de los repos con retención legal lo llama también (dos veces al día, no solo en el informe de uso).
  4. **No comprobado contra el binario 0.19.1** (no está instalado en este equipo): `--group-by ''`, `--max-unused 0` y
     `forget <ids>` con `--prune`. El arquitecto lo confirma en Contabo antes del apply (comando exacto en «Final
     remoto»).
- **Horario y margen (objeciones 1 y 7):** backup 01:30 + hasta 1 h de jitter (`defaults/main.yml:84-85`); el forget
  de los repos con retención legal corre a las **05:00 y 11:00** + hasta 1 h (`respaldos_calendario_forget_retencion`,
  mismo jitter que `:88`).
  - Lock: `RETRY_LOCK=30m` (`respaldo:29`). A las 05:00 el backup terminó salvo que dure más de ~2,5 h desde su
    arranque más tardío (02:30 → 05:00, + 30 min de espera). Si el de las 05:00 pierde el lock (backup largo, check de
    los miércoles, restauración del día 1) o falla, el de las 11:00 lo cubre: un fallo suma 6 h, no un día.
  - Peor caso con el borrado absoluto y N = 28: un dato borrado en origen justo después del snapshot de D (≤ 02:30)
    vive en ese snapshot, que pasa a ser borrable en D+28 ≤ 02:30 y se borra en el forget de D+28 05:00-06:00:
    **≈ 28 días y 3,5 h**. Fallos seguidos: 1 → D+28 11:00-12:00; 2 → D+29 05:00-06:00; 3 → D+29 11:00-12:00
    (≈ 29 días y 9,5 h, todavía < 30). **Se toleran 3 forget fallidos seguidos; el 4.º incumple los 30 días.** Cada
    fallo avisa `RESPALDO_FALLO` (y `RESPALDO_ANTIGUO` si además el backup no corre), con 1,5 días de margen para
    actuar. Por eso la invariante del rol es `retencion_dias + bloqueo ≤ 28` y calify queda en **28** (decisión del
    coordinador).
- Islas → repos: `roles/respaldos/vars/main.yml:19-31` (`respaldos_repos_islas`) arma cada repo `isla-<slug>` desde
  `i.respaldo`; `retencion_dias` se agrega al dict solo si la isla la declara (los tests que comparan repos enteros,
  `tests/respaldos-rol.bats:78` y `tests/islas.bats:284-302`, no cambian). `roles/respaldos/templates/repo.conf.j2`
  escribe el `.conf` (`:4-9` ya hace lo mismo con `RESPALDOS_CUENTA` y `RESPALDOS_DOCKER_HOST`).
- **Timers (objeción 6):** `roles/respaldos/tasks/main.yml:181-194` instala `respaldo-forget@.timer` (plantilla
  `templates/respaldo.timer.j2`, `OnCalendar` = `respaldos_calendario_forget`, domingos 04:00, `defaults:86`) con
  `notify: Recargar systemd para los respaldos`; `:289-302` hace `flush_handlers` y habilita
  `respaldo-forget@<repo>.timer`.
  - El forget de los repos con retención legal va como drop-in
    `/etc/systemd/system/respaldo-forget@<repo>.timer.d/diario.conf` (`OnCalendar=` vacío resetea el semanal; luego
    `OnCalendar=*-*-* 05:00:00` y `OnCalendar=*-*-* 11:00:00`), dentro del bloque `Instalar los respaldos` (antes del
    flush).
  - El directorio `.timer.d` entero se retira de los repos que ya no tienen retención (find + reject, como las
    credenciales de cuentas sin uso en `:117-133`) y también en el bloque `Retirar los respaldos desactivados`
    (`:327-351`).
  - Un timer ya activo puede no rearmarse con el calendario nuevo solo con `daemon-reload`: la tarea «Reiniciar los
    timers de forget cuyo calendario cambió» (después de «Habilitar los timers de respaldo de cada repositorio») hace
    `state: restarted` solo de los timers cuyo drop-in se instaló o retiró con `changed` en esa pasada
    (`respaldos_forget_reiniciar`, en `vars/main.yml`), filtrado a repos vigentes. El test la renderiza con registros
    falsos.
  - Después del apply, el arquitecto comprueba el calendario efectivo con `systemctl show … -p TimersCalendar`
    (comando y salida esperada en «Final remoto»).
- **Validación (objeciones 4 y 5):** `roles/respaldos/tasks/validar.yml` usa `fail` con mensaje fijo (nombra repo y
  variable, nunca valores, `:5`). Invariantes nuevas:
  - `retencion_dias` entero ≥ 1 (en Jinja `true is integer` es falso; `"28"`, `28.5`, `null` y `[28]` fallan);
  - `respaldos_bloqueo_dias` (Bucket Lock, PR #71; hoy no existe), si está definido, entero ≥ 0: `"7d"`, `"7"`, `-1`
    y `1.5` fallan (ya no se convierte en 0 con `| int`);
  - `retencion_dias + bloqueo ≤ 28`;
  - Hetzner solo programa backup (`roles/respaldos/vars/main.yml:68-70`, sin forget): con `respaldos_hetzner_activo` y
    algún repo con retención legal, el rol falla.
  - Los tests comparan el **texto exacto** del `msg` (normalizado: `ansible-playbook` lo imprime en YAML partido en
    líneas; `tr -s ' \n' ' '` y `grep -o "msg: '[^']*'"`), no subcadenas sueltas de la salida.
- Rol islas: `roles/islas/tasks/validar.yml` **no** valida las claves del bloque `respaldo`; no se toca.
  `tests/isla-calify.bats:272-281` compara el `.respaldo` del inventario con el de `docs/islas-calify-ejemplo.yml`: la
  Tarea 3 agrega `retencion_dias: 28` a los dos (`ejemplo:72-74`, `vars.yml:226-228`).
- Calify: `group_vars/contabo/vars.yml:159` (`- slug: calify`), bloque `respaldo` en `:226-237` (plan premium).

## Prerrequisitos y compuerta de merge (objeción 3)

Por los NOMBRES de las claves de `secretos.sops.yaml` (sin descifrar) faltan `respaldos_r2_endpoint`,
`respaldos_r2_bucket`, `respaldos_r2_access_key_id` y `respaldos_r2_secret_access_key` (cuenta principal: repo
`servidor`) y las claves restic `servidor` e `isla-hefestocotizador`.

**Efecto real del merge sin ellas:** `validar.yml:6-20` hace `fail` del host, y `respaldos` va antes de `tenants_host`,
`borde` e `islas` en `site.yml` (`tests/respaldos-rol.bats:62-69`). Con `respaldos_activo: true` en `main` y sin los
secretos, **todo `make apply` completo de Contabo aborta** y bloquea también los despliegues de islas y borde. Por eso
**este PR no se mergea antes que el PR de secretos**: la compuerta está en «Final remoto» y si falla no se mergea.

Ese **PR aparte** (R2: César; claves restic: el arquitecto con `make respaldo-clave REPO=servidor` y
`REPO=isla-hefestocotizador`) cambia en `tests/multi-servidor.bats`:
- `BASE_SECRETOS` (`:15`): al commit de ese PR, con su historial en `:9-14` y en el comentario del test (`:173-174`),
  con la aprobación de César anotada como las anteriores.
- `permitidas` (`:49-50`): sumar los cuatro `respaldos_r2_*`.
- La lista exacta de claves restic (`:126-127`): sumar `"isla-hefestocotizador"` y `"servidor"` (queda
  `"coolify", "isla-calify", "isla-control", "isla-hefestocotizador", "isla-leadfinder", "isla-portal", "servidor",
  "supabase"`).

## Respuesta a la crítica (`critica-plan.md`, ronda 3, 7 objeciones)

1. **Margen.** Aceptada con otra solución: forget dos veces al día (05:00 y 11:00) y borrado por fecha absoluta. Peor
   caso ≈ 28 días y 3,5 h; se toleran 3 forget fallidos seguidos y el 4.º incumple (declarado en el diagnóstico, en
   `defaults/main.yml`, en `validar.yml` y en §6.2). Calify sigue en 28 con `≤ 28` (decisión del coordinador).
2. **Decisión abierta del cotizador.** Resuelta por César (6-dic): plan `plataforma` 7d/4s/3m para `isla-control` e
   `isla-hefestocotizador`; premium 12 mensuales solo para clientes. Tests: la política (`tests/respaldos.bats`, 3
   mensuales en plataforma y 12 en premium), el plan conocido (`tests/respaldos-rol.bats`) y el inventario real
   (Tarea 3: control y hefestocotizador en plataforma, calify en premium, `.conf` con `RESPALDOS_PLAN=plataforma`).
3. **Efecto del merge.** Aceptada: «Prerrequisitos y compuerta de merge» y compuerta ejecutable en «Final remoto»
   (`origin/main` ya trae las claves del PR de secretos en `multi-servidor.bats` y la rama contiene `origin/main`).
4. **Aserciones de mensajes.** Aceptada: los tests comparan el `msg` exacto (`msg_de`), en T2 y T3.
5. **`respaldos_bloqueo_dias | int`.** Aceptada: si está definido tiene que ser entero ≥ 0; casos `"7d"`, `"7"`, `-1`
   y `1.5` fallan con el msg exacto.
6. **Timer ya activo.** Aceptada: tarea de reinicio condicionado (solo timers cuyo drop-in cambió, de repos vigentes)
   con test, y comprobación post-apply con `systemctl show -p TimersCalendar` y salida esperada.
7. **Choque con el lock.** Aceptada: hora con margen (05:00, ~2,5 h después del backup más tardío; 30 min de
   `RETRY_LOCK`) y segunda corrida a las 11:00 que cubre un forget perdido; declarado.

Requisitos del coordinador: (a) `RESPALDO_ANTIGUO` (> 26 h o sin snapshot) en el forget de los repos con retención,
con test de texto exacto; (b) borrado por fecha absoluta con reloj inyectable, con test (30 días se borra, 27 se
conserva, sin snapshot nuevo; fecha ilegible → `etapa=fecha rc=formato`).

## Prueba en seco (estado real)

Revisión 3 (6-dic, worktree desechable `/home/cesar/ai-worktrees/_prueba-respaldos` desde `f629a94`, ya borrado),
scripts aplicados en orden:
- T1: con solo los tests, `bats -f forget tests/respaldos.bats` 6 `not ok`; con el código, `tests/respaldos.bats`
  52/52 `ok`; `make shellcheck` 0.
- T2: con solo los tests, `bats -f "retencion|retención|plataforma" tests/respaldos-rol.bats` 4 `not ok` de 5 (el 5.º
  es un test previo); con el código, `tests/respaldos-rol.bats` completo 49/49 `ok`; `yamllint -s roles/respaldos` 0.
- T3: con solo los tests, el test nuevo de contabo `not ok`; con el inventario, `tests/respaldos-rol.bats
  tests/isla-cotizador.bats tests/isla-calify.bats tests/multi-servidor.bats` 87/87 `ok`; yamllint de los tres yml 0.
- **NO corrido:** `ansible-lint roles/respaldos` en la revisión 3 (la revisión 1 dio 0 fallos; ahora se suman un
  `fail`, dos `register` y una tarea `systemd_service` del mismo estilo); `tests/islas.bats`,
  `tests/acciones-respaldos.bats`, `tests/respaldo-clave.bats`; `respaldos-postgres-docker.bats` (Docker, solo CI).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es un interruptor de inventario, un plan más en `politica()`, una rama más en `cmd_forget`
y un drop-in de systemd.

## Tarea 1: plan plataforma, premium 12 mensuales y retención legal en `respaldo forget` (keep-within, fecha absoluta, RESPALDO_ANTIGUO)

1. Tests (rojo): aplicar con `python3 - . <<'PY'` este script (reemplazos exactos con `assert count == 1`) sobre
   `tests/respaldos.bats`: cambia el test de la política (`:349`) a cuatro planes (plataforma 3 mensuales, premium 12)
   y a ignorar una `RESPALDOS_RETENCION_DIAS` del entorno, endurece el techo (`:362`) y agrega cuatro tests
   (keep-within, retención inválida, (b) fecha absoluta con `RESPALDOS_AHORA_EPOCH`, (a) `RESPALDO_ANTIGUO`).

```python
import sys
raiz = sys.argv[1]
p = f"{raiz}/tests/respaldos.bats"
s = open(p, encoding="utf-8").read()


def reemplazar(viejo, nuevo):
    global s
    assert s.count(viejo) == 1, (viejo[:60], s.count(viejo))
    s = s.replace(viejo, nuevo)


# 1. Planes: plataforma (islas propias de Hefesto) 7d+4s+3m; premium (clientes) 7d+4s+12m. Una
#    RESPALDOS_RETENCION_DIAS del entorno de quien llama no manda sobre el .conf.
reemplazar('''@test "forget: la política sale del plan (básico 7d, intermedio 7d+4s, premium 7d+4s+3m) y siempre con --prune" {
  for p in basico intermedio premium; do
    repo "t-$p" tenant "$p"
    inicializado "t-$p"
    run "$RS" forget "t-$p"
    [ "$status" -eq 0 ]
  done
  grep -E 'repo=.*/t-basico .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-daily 7$'
  grep -E 'repo=.*/t-intermedio .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-daily 7 --keep-weekly 4$'
  grep -E 'repo=.*/t-premium .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-daily 7 --keep-weekly 4 --keep-monthly 3$'
  [ "$(lineas RESPALDO_OK | grep -c 'operacion=forget')" -eq 3 ]
}''', '''@test "forget: la política sale del plan (básico 7d, intermedio 7d+4s, plataforma 7d+4s+3m, premium 7d+4s+12m) y siempre con --prune" {
  for p in basico intermedio plataforma premium; do
    repo "t-$p" tenant "$p"
    inicializado "t-$p"
    # La retención legal solo sale del .conf del repo: la del entorno de quien llama no cuenta.
    RESPALDOS_RETENCION_DIAS=1 run "$RS" forget "t-$p"
    [ "$status" -eq 0 ]
  done
  grep -E 'repo=.*/t-basico .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-daily 7$'
  grep -E 'repo=.*/t-intermedio .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-daily 7 --keep-weekly 4$'
  grep -E 'repo=.*/t-plataforma .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-daily 7 --keep-weekly 4 --keep-monthly 3$'
  grep -E 'repo=.*/t-premium .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-daily 7 --keep-weekly 4 --keep-monthly 12$'
  run ! grep -q -- '--keep-within' "$STUB_LOG"
  run ! grep -q ' snapshots' "$STUB_LOG"
  [ "$(lineas RESPALDO_OK | grep -c 'operacion=forget')" -eq 4 ]
}''')

# 2. El techo: --keep-within solo con la variable validada (1-30 días); cualquier otra opción o valor lo rompe.
reemplazar('''@test "forget: ningún plan retiene más que el techo declarado (Ley 21.719: ≤35 diarios, ≤8 semanales, ≤12 mensuales)" {
  # Una baja o supresión borrada de la base sigue en los respaldos hasta que caduca la retención: el techo está
  # declarado en docs/dominio-hefesto-studio.md §6.2 y no puede crecer sin cambiar esa declaración.
  run grep -oE -- '--keep-(daily|weekly|monthly|yearly|last|hourly|within)[^)]*' "$RS"
  [ "$status" -eq 0 ]
  while read -r opcion valor _; do
    case $opcion in
      --keep-daily) ((valor <= 35)) ;;
      --keep-weekly) ((valor <= 8)) ;;
      --keep-monthly) ((valor <= 12)) ;;
      *) echo "opción de retención no acotada: $opcion"; false ;;
    esac || { echo "excede: $opcion $valor"; false; }
  done < <(grep -oE -- '--keep-[a-z]+ [0-9]+' "$RS")
  grep -qF 'Retención máxima' "$RAIZ/docs/dominio-hefesto-studio.md"
}''', '''@test "forget: ningún plan retiene más que el techo declarado (Ley 21.719: ≤35 diarios, ≤8 semanales, ≤12 mensuales; retención legal ≤30 días)" {
  # Una baja o supresión borrada de la base sigue en los respaldos hasta que caduca la retención: el techo está
  # declarado en docs/dominio-hefesto-studio.md §6.2 y no puede crecer sin cambiar esa declaración. Cada --keep-* del
  # script cuenta: diarios, semanales y mensuales con un número acotado, o --keep-within SOLO con la variable de la
  # retención legal (validada a 1-30 días antes de usarse, ver el test de retención inválida). Nada más.
  local n=0 opcion valor
  while read -r opcion valor; do
    n=$((n + 1))
    case $opcion in
      --keep-daily) [[ $valor =~ ^[0-9]+$ ]] && ((valor <= 35)) ;;
      --keep-weekly) [[ $valor =~ ^[0-9]+$ ]] && ((valor <= 8)) ;;
      --keep-monthly) [[ $valor =~ ^[0-9]+$ ]] && ((valor <= 12)) ;;
      --keep-within) [ "$valor" = '"${RESPALDOS_RETENCION_DIAS}d"' ] ;;
      *) false ;;
    esac || { echo "fuera del techo: $opcion $valor"; false; }
  done < <(grep -oE -- '--keep-[a-z-]+( [^ )]+)?' "$RS")
  [ "$n" -eq 10 ] || { echo "se esperaban 10 opciones --keep-* y hay $n"; false; }
  [ "$(grep -c -- '--keep-within' "$RS")" -eq 1 ]
  grep -qF 'Retención máxima' "$RAIZ/docs/dominio-hefesto-studio.md"
  grep -qF '12 mensuales' "$RAIZ/docs/dominio-hefesto-studio.md"
  grep -qF 'retencion_dias' "$RAIZ/docs/dominio-hefesto-studio.md"
}

@test "forget: con retención legal (RESPALDOS_RETENCION_DIAS del .conf) poda con --keep-within <N>d sin grupos y sin datos sueltos, no con el plan" {
  repo isla-calify isla premium
  printf 'RESPALDOS_RETENCION_DIAS=28\\n' >> "$RESPALDOS_DIR/repos/isla-calify.conf"
  inicializado isla-calify
  run "$RS" forget isla-calify
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Sin snapshots viejos (el stub lista []), un solo forget: el de keep-within.
  [ "$(grep -cE ' forget ' "$STUB_LOG")" -eq 1 ]
  # --group-by '' (vacío; el stub lo registra como dos espacios seguidos): un grupo viejo (rutas, dump u host que
  # cambió) no conserva para siempre su último snapshot. --max-unused 0: prune no deja blobs borrados en packs mixtos.
  grep -E 'repo=.*/isla-calify .* forget ' "$STUB_LOG" | grep -qE -- ' forget --prune --keep-within 28d --group-by  --max-unused 0$'
  run ! grep -qE -- '--keep-(daily|weekly|monthly)' "$STUB_LOG"
  [ "$(lineas RESPALDO_OK)" = "RESPALDO_OK repo=isla-calify backend=r2 operacion=forget" ]
  run ! grep -q RESPALDO_FALLO "$LOG_ALERTAS"
}

@test "forget: una retención legal inválida (31, 0, 100, -1, abc, 029 o con texto de más) no poda nada y avisa etapa=retencion" {
  local i=0 v
  for v in 31 0 abc 029 100 '29 --keep-last 9999' '-1'; do
    i=$((i + 1))
    repo "r$i" isla premium
    printf 'RESPALDOS_RETENCION_DIAS=%s\\n' "$v" >> "$RESPALDOS_DIR/repos/r$i.conf"
    inicializado "r$i"
    run "$RS" forget "r$i"
    [ "$status" -ne 0 ] || { echo "aceptó: $v"; false; }
    lineas RESPALDO_FALLO | grep -qx "RESPALDO_FALLO repo=r$i backend=r2 operacion=forget etapa=retencion rc=config" ||
      { echo "sin aviso para: $v"; false; }
  done
  run ! grep -qE ' (forget|snapshots)' "$STUB_LOG"
  run ! grep -q RESPALDO_OK "$LOG_ALERTAS"
}

@test "forget: con retención legal borra además por fecha absoluta (hoy - N días), aunque no haya un snapshot nuevo" {
  # Reloj fijo (RESPALDOS_AHORA_EPOCH, solo tests): un snapshot de hace 30 días se borra por id; uno de hace 27 se queda.
  # Ninguno es reciente: keep-within (relativo al más nuevo) no borraría nada; la fecha absoluta sí.
  local ahora viejo joven
  ahora=$(date -d '2026-12-06T05:00:00-03:00' +%s)
  viejo=$(printf 'a%.0s' {1..64})
  joven=$(printf 'b%.0s' {1..64})
  repo isla-calify isla premium
  printf 'RESPALDOS_RETENCION_DIAS=28\\n' >> "$RESPALDOS_DIR/repos/isla-calify.conf"
  inicializado isla-calify
  jq -n --arg v "$viejo" --arg j "$joven" \\
    --arg tv "$(date -d "@$((ahora - 30 * 86400))" --iso-8601=seconds)" \\
    --arg tj "$(date -d "@$((ahora - 27 * 86400))" --iso-8601=seconds)" \\
    '[{id: $v, short_id: $v[0:8], time: $tv}, {id: $j, short_id: $j[0:8], time: $tj}]' > "$BATS_TEST_TMPDIR/snaps.json"
  RESPALDOS_AHORA_EPOCH=$ahora STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/snaps.json" run "$RS" forget isla-calify
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Primero keep-within; después, el forget por id solo del de hace 30 días.
  [ "$(grep -cE ' forget ' "$STUB_LOG")" -eq 2 ]
  [ "$(grep -E ' forget ' "$STUB_LOG" | sed -n 1p | grep -cE -- ' forget --prune --keep-within 28d --group-by  --max-unused 0$')" -eq 1 ]
  [ "$(grep -E ' forget ' "$STUB_LOG" | sed -n 2p | grep -cE -- " forget --prune --max-unused 0 $viejo\\$")" -eq 1 ]
  run ! grep -F "$joven" "$STUB_LOG"
  [ "$(lineas RESPALDO_OK)" = "RESPALDO_OK repo=isla-calify backend=r2 operacion=forget" ]
  # Una fecha o un id ilegible no borra nada por fecha y avisa (no se adivina).
  repo isla-otra isla premium
  printf 'RESPALDOS_RETENCION_DIAS=28\\n' >> "$RESPALDOS_DIR/repos/isla-otra.conf"
  inicializado isla-otra
  printf '[{"id": "%s", "time": "ayer"}]\\n' "$viejo" > "$BATS_TEST_TMPDIR/malo.json"
  RESPALDOS_AHORA_EPOCH=$ahora STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/malo.json" run "$RS" forget isla-otra
  [ "$status" -ne 0 ]
  [ "$(grep -E 'repo=.*/isla-otra .* forget ' "$STUB_LOG" | grep -c -- '--keep-within')" -eq 1 ]
  [ "$(grep -E 'repo=.*/isla-otra .* forget ' "$STUB_LOG" | grep -vc -- '--keep-within')" -eq 0 ]
  lineas RESPALDO_FALLO | grep -qx 'RESPALDO_FALLO repo=isla-otra backend=r2 operacion=forget etapa=fecha rc=formato'
}

@test "forget: con retención legal avisa RESPALDO_ANTIGUO si el snapshot más nuevo tiene más de 26 h (o no hay)" {
  local ahora
  ahora=$(date -d '2026-12-06T05:00:00-03:00' +%s)
  for r in isla-calify isla-fresca isla-vacia; do
    repo "$r" isla premium
    printf 'RESPALDOS_RETENCION_DIAS=28\\n' >> "$RESPALDOS_DIR/repos/$r.conf"
    inicializado "$r"
  done
  printf '[{"id": "%s", "time": "%s"}]\\n' "$(printf 'c%.0s' {1..64})" \\
    "$(date -d "@$((ahora - 30 * 3600))" --iso-8601=seconds)" > "$BATS_TEST_TMPDIR/viejo.json"
  printf '[{"id": "%s", "time": "%s"}]\\n' "$(printf 'd%.0s' {1..64})" \\
    "$(date -d "@$((ahora - 20 * 3600))" --iso-8601=seconds)" > "$BATS_TEST_TMPDIR/fresco.json"
  RESPALDOS_AHORA_EPOCH=$ahora STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/viejo.json" run "$RS" forget isla-calify
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  RESPALDOS_AHORA_EPOCH=$ahora STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/fresco.json" run "$RS" forget isla-fresca
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  RESPALDOS_AHORA_EPOCH=$ahora run "$RS" forget isla-vacia
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  diff <(lineas RESPALDO_ANTIGUO) - <<'ESPERADO'
RESPALDO_ANTIGUO repo=isla-calify backend=r2 horas=30
RESPALDO_ANTIGUO repo=isla-vacia backend=r2 horas=-
ESPERADO
  # Un repo sin retención legal no lo revisa en el forget (lo hace cuota, a diario, para todos).
  repo t1 tenant basico
  inicializado t1
  RESPALDOS_AHORA_EPOCH=$ahora STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/viejo.json" run "$RS" forget t1
  [ "$status" -eq 0 ]
  run ! grep -q 'RESPALDO_ANTIGUO repo=t1 ' "$LOG_ALERTAS"
}''')
open(p, "w", encoding="utf-8").write(s)
```

2. Código (verde): aplicar con `python3 - . <<'PY'` este script (script `respaldo`, README, ejemplo de islas y §6.2):

```python
import sys
raiz = sys.argv[1]


def reemplazar(ruta, viejo, nuevo):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


RS = "roles/respaldos/files/respaldo"
reemplazar(RS, "#   respaldo [--backend r2|hetzner] forget <repo>        forget --prune según el plan del repo\n",
           "#   respaldo [--backend r2|hetzner] forget <repo>        forget --prune según el plan del repo (o su retención legal)\n")
reemplazar(RS, '''  RESPALDOS_CUENTA=""
  cargar_env "$DIR/repos/$REPO.conf" RESPALDOS_PLAN RESPALDOS_TIPO RESPALDOS_DOCKER_HOST RESPALDOS_CUENTA
''', '''  RESPALDOS_CUENTA=""
  RESPALDOS_RETENCION_DIAS=""
  cargar_env "$DIR/repos/$REPO.conf" RESPALDOS_PLAN RESPALDOS_TIPO RESPALDOS_DOCKER_HOST RESPALDOS_CUENTA \\
    RESPALDOS_RETENCION_DIAS
''')
# Reloj inyectable (solo tests) junto a restic().
reemplazar(RS, '''restic() { "$RESTIC" --retry-lock "$RETRY_LOCK" "$@"; }
''', '''restic() { "$RESTIC" --retry-lock "$RETRY_LOCK" "$@"; }

# ahora: epoch actual. RESPALDOS_AHORA_EPOCH existe SOLO para los tests (reloj fijo); las unidades no lo fijan (sin
# Environment) y un valor que no es un epoch de 9 a 11 dígitos se ignora.
ahora() {
  if [[ ${RESPALDOS_AHORA_EPOCH:-} =~ ^[1-9][0-9]{8,10}$ ]]; then
    printf '%s\\n' "$RESPALDOS_AHORA_EPOCH"
  else
    date +%s
  fi
}
''')
reemplazar(RS, '''# Política por plan (investigación 2B; semántica de calendario de restic forget).
politica() {
  case $1 in
    basico) POLITICA=(--keep-daily 7) ;;
    intermedio) POLITICA=(--keep-daily 7 --keep-weekly 4) ;;
    premium) POLITICA=(--keep-daily 7 --keep-weekly 4 --keep-monthly 3) ;;
    *) return 1 ;;
  esac
}

cmd_forget() {
  local rc=0
  if ! politica "${RESPALDOS_PLAN:-}"; then
    fallo forget plan config
    return 1
  fi
  asegurar_repo forget || return 1
  restic forget --prune "${POLITICA[@]}" > /dev/null || rc=$?
  if ((rc != 0)); then
    fallo forget forget "$rc"
    return 1
  fi
  ok forget
}
''', '''# Política por plan (investigación 2B; semántica de calendario de restic forget). plataforma: islas propias de Hefesto
# (control, cotizador), ~4 meses por minimización (César, 6-dic); premium: clientes con plan premium, ~1 año.
politica() {
  case $1 in
    basico) POLITICA=(--keep-daily 7) ;;
    intermedio) POLITICA=(--keep-daily 7 --keep-weekly 4) ;;
    plataforma) POLITICA=(--keep-daily 7 --keep-weekly 4 --keep-monthly 3) ;;
    premium) POLITICA=(--keep-daily 7 --keep-weekly 4 --keep-monthly 12) ;;
    *) return 1 ;;
  esac
}

# Retención legal de un repo (RESPALDOS_RETENCION_DIAS en su .conf: isla con respaldo.retencion_dias). Manda sobre la
# política del plan: lo publicado al titular (calify: «los respaldos se borran dentro de 30 días»). Aquí el techo duro
# es 1 a 30 días (el rol exige además retencion_dias + bloqueo del bucket <= 28); cualquier otro valor no poda nada y
# avisa (nunca cae a la política del plan, que retiene meses). keep-within de restic cuenta desde el snapshot MÁS
# NUEVO: por eso borrar_por_fecha corre después. Sin grupos (group-by vacío): un grupo viejo (rutas, dump u host que
# cambió) no conserva para siempre su último snapshot; el costo es que un dump que falla más días que la retención
# pierde sus snapshots. max-unused 0: prune reescribe los packs mixtos y no deja blobs borrados.
retencion() {
  local dias=$1
  [[ $dias =~ ^[1-9][0-9]?$ ]] || return 1
  ((dias <= 30)) || return 1
  POLITICA=(--keep-within "${RESPALDOS_RETENCION_DIAS}d" --group-by '' --max-unused 0)
}

# borrar_por_fecha <dias>: forget --prune por id de los snapshots cuyo time es anterior a HOY - <dias> (fecha
# absoluta): lo viejo caduca aunque los backups lleven días fallando y no haya un snapshot nuevo. Un id o una fecha
# ilegible no borra nada por fecha y avisa (no se adivina).
borrar_por_fecha() {
  local dias=$1 limite json id t e rc=0
  local -a ids=()
  limite=$(($(ahora) - dias * 86400))
  json=$(restic snapshots --json 2> /dev/null) || rc=$?
  if ((rc != 0)); then
    fallo forget fecha "$rc"
    return 1
  fi
  while read -r id t; do
    if [[ ! $id =~ ^[0-9a-f]{64}$ ]] || ! e=$(date -d "$t" +%s 2> /dev/null); then
      fallo forget fecha formato
      return 1
    fi
    if ((e < limite)); then
      ids+=("$id")
    fi
  done < <(jq -r '.[] | "\\(.id // "-") \\(.time // "-")"' <<<"$json" 2> /dev/null || echo "- -")
  ((${#ids[@]} > 0)) || return 0
  restic forget --prune --max-unused 0 "${ids[@]}" > /dev/null || rc=$?
  if ((rc != 0)); then
    fallo forget fecha "$rc"
    return 1
  fi
}

# antiguedad: RESPALDO_ANTIGUO si el snapshot más nuevo del repo cargado tiene más de RESPALDOS_MAX_HORAS (26) horas,
# o si no hay ninguno. cuota la corre a diario para todos los repos; forget, dos veces al día para los de retención
# legal (un backup que deja de correr es lo que más alarga lo publicado).
antiguedad() {
  local epoch horas max_horas=${RESPALDOS_MAX_HORAS:-26}
  read -r _ epoch <<<"$(ultimo_snapshot)"
  if [[ -z ${epoch:-} ]]; then
    avisar_una_vez "$REPO $BACKEND ANTIGUO" RESPALDO_ANTIGUO "repo=$REPO backend=$BACKEND horas=-"
    return 0
  fi
  horas=$((($(ahora) - epoch) / 3600))
  ((horas <= max_horas)) ||
    avisar_una_vez "$REPO $BACKEND ANTIGUO" RESPALDO_ANTIGUO "repo=$REPO backend=$BACKEND horas=$horas"
  return 0
}

cmd_forget() {
  local rc=0 fallos=0
  if [[ -n ${RESPALDOS_RETENCION_DIAS:-} ]]; then
    if ! retencion "$RESPALDOS_RETENCION_DIAS"; then
      fallo forget retencion config
      return 1
    fi
  elif ! politica "${RESPALDOS_PLAN:-}"; then
    fallo forget plan config
    return 1
  fi
  asegurar_repo forget || return 1
  restic forget --prune "${POLITICA[@]}" > /dev/null || rc=$?
  if ((rc != 0)); then
    fallo forget forget "$rc"
    fallos=1
  fi
  if [[ -n ${RESPALDOS_RETENCION_DIAS:-} ]]; then
    # Después del keep-within, y aunque haya fallado: la fecha absoluta es la garantía de lo publicado.
    borrar_por_fecha "$RESPALDOS_RETENCION_DIAS" || fallos=1
    antiguedad
  fi
  ((fallos == 0)) || return 1
  ok forget
}
''')
# cuota usa la misma revisión de antigüedad (sin duplicarla).
reemplazar(RS, '''  local parcial=0 rc bytes limite umbral pct ultimo epoch horas k etiqueta extra
  local -A total_por=() cuentas_por=() parcial_por=()
  local max_horas=${RESPALDOS_MAX_HORAS:-26}
''', '''  local parcial=0 rc bytes limite umbral pct k etiqueta extra
  local -A total_por=() cuentas_por=() parcial_por=()
''')
reemplazar(RS, '''    avisar_una_vez "$REPO $BACKEND USO" RESPALDO_USO "repo=$REPO backend=$BACKEND bytes=$bytes"
    read -r ultimo epoch <<<"$(ultimo_snapshot)"
    if [[ -z ${epoch:-} ]]; then
      avisar_una_vez "$REPO $BACKEND ANTIGUO" RESPALDO_ANTIGUO "repo=$REPO backend=$BACKEND horas=-"
    else
      horas=$((($(date +%s) - epoch) / 3600))
      ((horas <= max_horas)) ||
        avisar_una_vez "$REPO $BACKEND ANTIGUO" RESPALDO_ANTIGUO "repo=$REPO backend=$BACKEND horas=$horas"
    fi
  done < <(repos_configurados)
''', '''    avisar_una_vez "$REPO $BACKEND USO" RESPALDO_USO "repo=$REPO backend=$BACKEND bytes=$bytes"
    antiguedad
  done < <(repos_configurados)
''')

# README: planes y retención legal.
reemplazar("README.md", "`intermedio` 7 diarios + 4 semanales, `premium` 7 + 4 + 3 mensuales. `servidor` y `nfc` son `intermedio`.",
           "`intermedio` 7 diarios + 4 semanales, `plataforma` 7 + 4 + 3 mensuales (islas propias: control, cotizador),\n"
           "  `premium` 7 + 4 + 12 mensuales (clientes premium). `servidor` y `nfc` son `intermedio`.\n"
           "  Una isla con `respaldo.retencion_dias: N` poda con `forget --prune --keep-within Nd` (sin grupos, `--max-unused 0`)\n"
           "  y además borra por id lo anterior a hoy - N días, a las 05:00 y 11:00 (retención legal publicada; calify: 28).")
# Ejemplo de islas: control usa plataforma.
reemplazar("docs/islas-hefesto-ejemplo.yml",
           "      # premium (7 diarios + 4 semanales + 3 mensuales): el registro es la fuente de verdad de tenants, planes y cobros;\n"
           "      # una corrupción que se nota tarde (fin de mes) todavía tiene de dónde volver.\n"
           "      plan: premium\n",
           "      # plataforma (7 diarios + 4 semanales + 3 mensuales): el registro es la fuente de verdad de tenants, planes y\n"
           "      # cobros; una corrupción que se nota tarde todavía tiene de dónde volver. Minimización: no más de ~4 meses.\n"
           "      plan: plataforma\n")
# Declaración §6.2.
D = "docs/dominio-hefesto-studio.md"
reemplazar(D, '''- **Política (sin cambios respecto de lo que ya usa el rol):** `intermedio` = 7 diarios + 4 semanales; `premium` = 7
  diarios + 4 semanales + 3 mensuales (solo `isla-control`: el registro es la fuente de verdad de tenants, planes y
  cobros, y una corrupción que se nota a fin de mes todavía tiene de dónde volver). `forget --prune` corre en su propio
  timer (domingos 04:00), **aunque el backup del día haya fallado**: la poda no depende de un respaldo exitoso.''',
'''- **Política:** `basico` = 7 diarios; `intermedio` = 7 diarios + 4 semanales; `plataforma` = 7 diarios + 4 semanales +
  3 mensuales (islas propias: `isla-control`, porque el registro es la fuente de verdad de tenants, planes y cobros, e
  `isla-hefestocotizador`; ~4 meses por minimización, decisión de César del 6-dic); `premium` = 7 diarios + 4 semanales
  + 12 mensuales (solo islas de clientes con plan premium). `forget --prune` corre en su propio timer (domingos 04:00;
  los repos con `retencion_dias`, a diario 05:00 y 11:00), **aunque el backup del día haya fallado**: la poda no
  depende de un respaldo exitoso.
- **Retención legal por isla (`respaldo.retencion_dias`):** manda sobre el plan. Cada forget hace `forget --prune
  --keep-within <N>d --group-by '' --max-unused 0` y después borra por id todo snapshot con fecha anterior a **hoy - N
  días** (fecha absoluta: caduca aunque no haya un snapshot nuevo). Corre dos veces al día, 05:00 y 11:00 (+ hasta 1 h;
  drop-in del timer). La validación del rol exige `retencion_dias + respaldos_bloqueo_dias ≤ 28` (entero) y
  `isla-calify` = 28 (calify publica «los respaldos se borran dentro de 30 días»). Peor caso: un dato borrado justo
  después del backup de D (01:30 + hasta 1 h) sale en el forget de D+28 05:00-06:00 (~28 días y 3,5 h); cada forget
  fallido suma 6 a 18 h, así que se toleran **3 forget fallidos seguidos** (~29 días y 9,5 h) y el 4.º incumple (cada
  fallo deja `RESPALDO_FALLO`). A las 05:00 el backup ya terminó salvo que dure más de ~2,5 h (el lock espera 30 min);
  el check (miércoles 04:00) o la restauración mensual (día 1, 05:00) pueden tomar el lock: lo cubre la corrida de las
  11:00. Ese mismo forget avisa `RESPALDO_ANTIGUO` si el snapshot más nuevo tiene más de 26 h. `--group-by ''`: si un
  dump falla más de 28 días seguidos sus snapshots caducan (el `RESPALDO_FALLO` diario lo avisa mucho antes).
  `--max-unused 0`: prune no deja datos borrados en packs compartidos con datos vigentes. Hetzner no tiene forget: el
  rol no deja activarlo con repos de retención legal.''')
reemplazar(D, '''- **Retención máxima (declarada):** con los planes actuales un dato borrado de una base sigue en los respaldos como
  mucho **~5 semanas** (intermedio) y **~4 meses** (premium: `isla-control`). Techo que el código no puede superar sin
  cambiar esta declaración (`tests/respaldos.bats` lo comprueba): **35 diarios, 8 semanales y 12 mensuales**.''',
'''- **Retención máxima (declarada):** con los planes actuales un dato borrado de una base sigue en los respaldos como
  mucho **~5 semanas** (intermedio), **~4 meses** (plataforma: `isla-control`, `isla-hefestocotizador`) y **~1 año**
  (premium: islas de clientes con ese plan; hoy ninguna en Contabo sin retención legal); con `retencion_dias`, **30
  días**. Techo que el código no puede superar sin cambiar esta declaración (`tests/respaldos.bats` lo comprueba):
  **35 diarios, 8 semanales y 12 mensuales**, o `--keep-within` de 1 a 30 días.''')
```

Verificación:
- Rojo (solo el paso 1): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 1 --rojo '~/bin/carga-segura respaldos-contabo-t1 -- env PATH=/usr/bin:$PATH bats -f forget tests/respaldos.bats'` → falla (`rojo=1`; 6 tests `not ok`).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 1 '~/bin/carga-segura respaldos-contabo-t1 -- env PATH=/usr/bin:$PATH bats tests/respaldos.bats'` → 0 (52/52).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 1 'make shellcheck'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 1 'yamllint -s docs/islas-hefesto-ejemplo.yml'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 1 'test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "README.md docs/dominio-hefesto-studio.md docs/islas-hefesto-ejemplo.yml roles/respaldos/files/respaldo tests/respaldos.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "respaldos: plan plataforma (7d/4s/3m) para las islas propias, premium retiene 12 mensuales y una retención legal por repo (RESPALDOS_RETENCION_DIAS, 1-30) poda con --keep-within, borra por fecha absoluta y avisa RESPALDO_ANTIGUO, para cumplir lo publicado al titular (calify: 30 días) aunque el backup deje de correr" -- README.md docs/dominio-hefesto-studio.md docs/islas-hefesto-ejemplo.yml roles/respaldos/files/respaldo tests/respaldos.bats`.

Prueba en seco (revisión 3): con solo el paso 1, `bats -f forget tests/respaldos.bats` dio 6 `not ok`; con el paso 2,
`tests/respaldos.bats` 52/52 `ok` y `make shellcheck` 0.

## Tarea 2: el rol conoce `plataforma`, propaga `retencion_dias`, valida (entero, bloqueo entero, ≤28, sin Hetzner) y pone el forget 05:00/11:00 con reinicio del timer

1. Tests (rojo): aplicar con `python3 - . <<'PY'` (inserta antes del test «repos: la clave de la CA del despachador…»
   de `tests/respaldos-rol.bats`):

```python
import sys
raiz = sys.argv[1]
p = f"{raiz}/tests/respaldos-rol.bats"
s = open(p, encoding="utf-8").read()
ancla = '''@test "repos: la clave de la CA del despachador y la del servidor no viajan a R2 con /etc" {'''
assert s.count(ancla) == 1
nuevo = '''# Retención legal por isla (plan respaldos-contabo): calify con 28 días, portal sin retención.
ISLA_RET='{"islas_activo": true, "islas_lista": [{"slug": "calify", "uid": 2110, "respaldo": {"plan": "premium",
  "retencion_dias": 28}}, {"slug": "portal", "uid": 2101, "respaldo": {"plan": "intermedio"}}]}'
# El msg de un fail tal como lo imprime ansible-playbook (YAML partido en líneas), en una sola línea.
msg_de() { tr -s ' \\n' ' ' <<<"$1" | grep -o "msg: '[^']*'"; }
MSG_RET="msg: 'Repositorio isla-calify: respaldo.retencion_dias debe ser un entero >= 1, respaldos_bloqueo_dias un \\
entero >= 0 y retencion_dias + respaldos_bloqueo_dias (bloqueo del bucket) no puede pasar de 28 días.'"
MSG_HZ="msg: 'respaldos_hetzner_activo=true con repos de retencion legal (isla-calify): Hetzner no tiene forget y su \\
copia no caducaria. Apagar Hetzner o quitar retencion_dias.'"
# isla_ret <retencion_dias como JSON>: la isla calify con esa retención.
isla_ret() {
  printf '{"islas_activo": true, "islas_lista": [{"slug": "calify", "uid": 2110, "respaldo": {"plan": "premium", "retencion_dias": %s}}]}' "$1"
}

@test "repos: respaldo.retencion_dias de una isla pasa a su repo (solo si está) y al .conf como RESPALDOS_RETENCION_DIAS" {
  run repos -e "$ISLA_RET"
  [ "$(jq -c '[.[] | [.nombre, .retencion_dias]]' <<<"$output")" = '[["servidor",null],["isla-calify",28],["isla-portal",null]]' ]
  [ "$(jq -c '[.[] | has("retencion_dias")]' <<<"$output")" = '[false,true,false]' ]
  renderizar "$R/templates/repo.conf.j2" "$BATS_TEST_TMPDIR/c.conf" \\
    -e '{"respaldos_repo": {"nombre": "isla-calify", "tipo": "isla", "plan": "premium", "retencion_dias": 28}}'
  grep -qx 'RESPALDOS_RETENCION_DIAS=28' "$BATS_TEST_TMPDIR/c.conf"
  renderizar "$R/templates/repo.conf.j2" "$BATS_TEST_TMPDIR/p.conf" \\
    -e '{"respaldos_repo": {"nombre": "isla-portal", "tipo": "isla", "plan": "intermedio"}}'
  run ! grep -q RESPALDOS_RETENCION_DIAS "$BATS_TEST_TMPDIR/p.conf"
}

@test "validar: retencion_dias es un entero ≥1, respaldos_bloqueo_dias un entero ≥0 y su suma ≤ 28; sin Hetzner; msg fijo sin claves" {
  local claves v hz
  claves="{\\"respaldos_restic_claves\\": {\\"servidor\\": \\"$CLAVE\\", \\"isla-calify\\": \\"$CLAVE\\"}}"
  for v in 28 1; do
    run validar -e "$R2_OK" -e "$claves" -e "$(isla_ret "$v")"
    [ "$status" -eq 0 ] || { echo "rechazó retencion_dias=$v"; echo "$output"; false; }
  done
  # 27 + 1 día de bloqueo del bucket = 28: pasa.
  run validar -e "$R2_OK" -e "$claves" -e "$(isla_ret 27)" -e '{"respaldos_bloqueo_dias": 1}'
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # 29, 30 y 31 pasan del margen (2 días bajo los 30 publicados, por el jitter del backup y del forget).
  for v in 29 30 31 0 -1 '"28"' 28.5 true null '[28]'; do
    run validar -e "$R2_OK" -e "$claves" -e "$(isla_ret "$v")"
    [ "$status" -ne 0 ] || { echo "aceptó retencion_dias=$v"; false; }
    [ "$(msg_de "$output")" = "$MSG_RET" ] || { echo "msg distinto con $v: $(msg_de "$output")"; false; }
    [[ "$output" != *"$CLAVE"* && "$output" != *"$SECRETO_PRUEBA"* ]] || { echo "mostró una clave: $v"; false; }
  done
  # 28 + 1 día de bloqueo = 29: falla.
  # «retencion_dias bloqueo»: 28 + 1 = 29, y un bloqueo que no es un entero ≥ 0 ("7d", "7", -1, 1.5): fallan, mismo msg.
  for v in '28 1' '20 "7d"' '20 "7"' '20 -1' '20 1.5'; do
    run validar -e "$R2_OK" -e "$claves" -e "$(isla_ret "${v%% *}")" -e "{\\"respaldos_bloqueo_dias\\": ${v#* }}"
    [ "$status" -ne 0 ] || { echo "aceptó respaldos_bloqueo_dias=$v"; false; }
    [ "$(msg_de "$output")" = "$MSG_RET" ] || { echo "msg distinto con bloqueo $v: $(msg_de "$output")"; false; }
    [[ "$output" != *"$CLAVE"* && "$output" != *"$SECRETO_PRUEBA"* ]]
  done
  # Sin retencion_dias en ningún repo, el bloqueo no cuenta (cada repo sigue su plan).
  run validar -e "$R2_OK" -e "{\\"respaldos_restic_claves\\": {\\"servidor\\": \\"$CLAVE\\", \\"isla-portal\\": \\"$CLAVE\\"}}" \\
    -e '{"islas_activo": true, "islas_lista": [{"slug": "portal", "uid": 2101, "respaldo": {"plan": "intermedio"}}]}' \\
    -e '{"respaldos_bloqueo_dias": 5}'
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Hetzner solo hace backup (no tiene forget): con un repo de retención legal, la copia allá no caducaría nunca.
  hz="{\\"respaldos_hetzner_activo\\": true, \\"respaldos_hetzner_bucket\\": \\"respaldos-hz\\",
    \\"respaldos_hetzner_access_key_id\\": \\"$ID_PRUEBA\\", \\"respaldos_hetzner_secret_access_key\\": \\"$SECRETO_PRUEBA\\"}"
  run validar -e "$R2_OK" -e "$claves" -e "$(isla_ret 28)" -e "$hz"
  [ "$status" -ne 0 ]
  [ "$(msg_de "$output")" = "$MSG_HZ" ] || { echo "$output"; false; }
  [[ "$output" != *"$CLAVE"* && "$output" != *"$SECRETO_PRUEBA"* ]]
  # El mismo Hetzner sin repos de retención legal sigue pasando.
  run validar -e "$R2_OK" -e "{\\"respaldos_restic_claves\\": {\\"servidor\\": \\"$CLAVE\\"}}" -e "$hz"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validar: plataforma es un plan conocido (islas propias de Hefesto, 7d/4s/3m); uno inventado sigue fallando" {
  local claves
  grep -qx 'respaldos_planes: \\[basico, intermedio, plataforma, premium\\]' "$R/vars/main.yml"
  claves="{\\"respaldos_restic_claves\\": {\\"servidor\\": \\"$CLAVE\\", \\"isla-control\\": \\"$CLAVE\\"}}"
  run validar -e "$R2_OK" -e "$claves" \\
    -e '{"islas_activo": true, "islas_lista": [{"slug": "control", "uid": 2102, "respaldo": {"plan": "plataforma"}}]}'
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run validar -e "$R2_OK" -e "$claves" \\
    -e '{"islas_activo": true, "islas_lista": [{"slug": "control", "uid": 2102, "respaldo": {"plan": "oro"}}]}'
  [ "$status" -ne 0 ]
  [ "$(msg_de "$output")" = "msg: 'Islas con respaldo.plan desconocido (isla-control): plan basico, intermedio, \\
plataforma o premium.'" ] || { echo "$output"; false; }
}

@test "tareas: los repos con retención legal tienen forget a las 05:00 y 11:00 (drop-in que resetea OnCalendar); los demás lo pierden" {
  diff <(sed -n '/^respaldos_calendario_forget_retencion:/,/^[^ ]/p' "$R/defaults/main.yml" | grep '^ ') - <<'ESPERADO'
  - "*-*-* 05:00:00"
  - "*-*-* 11:00:00"
ESPERADO
  printf '{{ respaldos_repos_retencion | map(attribute="nombre") | to_json }}|{{ respaldos_forget_diario_dirs | to_json }}' \\
    > "$BATS_TEST_TMPDIR/r.j2"
  renderizar "$BATS_TEST_TMPDIR/r.j2" "$BATS_TEST_TMPDIR/r" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" -e "$ISLA_RET"
  [ "$(cat "$BATS_TEST_TMPDIR/r")" = '["isla-calify"]|["/etc/systemd/system/respaldo-forget@isla-calify.timer.d"]' ]
  renderizar "$BATS_TEST_TMPDIR/r.j2" "$BATS_TEST_TMPDIR/r" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml"
  [ "$(cat "$BATS_TEST_TMPDIR/r")" = '[]|[]' ]
  # El drop-in: OnCalendar= vacío borra el calendario semanal del timer base y deja solo el diario.
  renderizar "$R/templates/respaldo-forget-diario.conf.j2" "$BATS_TEST_TMPDIR/d.conf" -e "@$R/defaults/main.yml" \\
    -e '{"respaldos_repo": {"nombre": "isla-calify"}}'
  diff <(grep -v '^#' "$BATS_TEST_TMPDIR/d.conf") - <<'ESPERADO'
[Timer]
OnCalendar=
OnCalendar=*-*-* 05:00:00
OnCalendar=*-*-* 11:00:00
ESPERADO
  run tarea roles/respaldos/tasks/main.yml "Directorio del forget diario de los repos con retención legal"
  [[ "$output" == *'/etc/systemd/system/respaldo-forget@{{ respaldos_repo.nombre }}.timer.d'* ]]
  [[ "$output" == *'"state": "directory"'* && "$output" == *'"loop": "{{ respaldos_repos_retencion }}"'* ]]
  run tarea roles/respaldos/tasks/main.yml "Instalar el forget diario de los repos con retención legal"
  [[ "$output" == *'"src": "respaldo-forget-diario.conf.j2"'* ]]
  [[ "$output" == *'/etc/systemd/system/respaldo-forget@{{ respaldos_repo.nombre }}.timer.d/diario.conf'* ]]
  [[ "$output" == *'"mode": "0644"'* && "$output" == *'"loop": "{{ respaldos_repos_retencion }}"'* ]]
  [[ "$output" == *'"notify": "Recargar systemd para los respaldos"'* ]]
  [[ "$output" == *'"register": "respaldos_forget_diario_instalado"'* ]]
  run tarea roles/respaldos/tasks/main.yml "Buscar los forget diarios instalados"
  [[ "$output" == *'"patterns": "respaldo-forget@*.timer.d"'* && "$output" == *'"file_type": "directory"'* ]]
  run tarea roles/respaldos/tasks/main.yml "Retirar el forget diario de los repos sin retención legal"
  [[ "$output" == *'"state": "absent"'* && "$output" == *'"path": "{{ respaldos_dir_diario }}"'* ]]
  [[ "$output" == *"reject('in', respaldos_forget_diario_dirs)"* ]]
  [[ "$output" == *'"notify": "Recargar systemd para los respaldos"'* ]]
  [[ "$output" == *'"register": "respaldos_forget_diario_retirado"'* ]]
  # Tras el daemon-reload y la habilitación, se reinician los timers cuyo drop-in cambió (así toman el calendario ya).
  [ "$(grep '^- name:' "$R/tasks/main.yml" | grep -A1 -x -- '- name: Habilitar los timers de respaldo de cada repositorio' \\
    | tail -1)" = '- name: Reiniciar los timers de forget cuyo calendario cambió' ]
  run tarea roles/respaldos/tasks/main.yml "Reiniciar los timers de forget cuyo calendario cambió"
  [[ "$output" == *'"state": "restarted"'* && "$output" == *'"loop": "{{ respaldos_forget_reiniciar }}"'* ]]
  [[ "$output" == *'"name": "{{ respaldos_timer }}"'* && "$output" == *'"when": "respaldos_activo | bool"'* ]]
  # Cuáles: los instalados o retirados con changed, solo de repos vigentes (isla-vieja ya no está: queda detenido).
  printf '{{ respaldos_forget_reiniciar | to_json }}' > "$BATS_TEST_TMPDIR/z.j2"
  renderizar "$BATS_TEST_TMPDIR/z.j2" "$BATS_TEST_TMPDIR/z" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" \\
    -e "$ISLA_RET" -e '{"respaldos_forget_diario_instalado": {"results": [
      {"changed": true, "respaldos_repo": {"nombre": "isla-calify"}}]},
    "respaldos_forget_diario_retirado": {"results": [
      {"changed": true, "respaldos_dir_diario": "/etc/systemd/system/respaldo-forget@isla-portal.timer.d"},
      {"changed": true, "respaldos_dir_diario": "/etc/systemd/system/respaldo-forget@isla-vieja.timer.d"},
      {"changed": false, "respaldos_dir_diario": "/etc/systemd/system/respaldo-forget@servidor.timer.d"}]}}'
  [ "$(cat "$BATS_TEST_TMPDIR/z")" = '["respaldo-forget@isla-calify.timer", "respaldo-forget@isla-portal.timer"]' ] \\
    || { cat "$BATS_TEST_TMPDIR/z"; false; }
  renderizar "$BATS_TEST_TMPDIR/z.j2" "$BATS_TEST_TMPDIR/z" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" \\
    -e "$ISLA_RET" -e '{"respaldos_forget_diario_instalado": {"results": [
      {"changed": false, "respaldos_repo": {"nombre": "isla-calify"}}]},
    "respaldos_forget_diario_retirado": {"results": []}}'
  [ "$(cat "$BATS_TEST_TMPDIR/z")" = '[]' ]
  # Antes del flush_handlers que recarga systemd y habilita los timers (dentro del bloque de respaldos_activo).
  run tarea roles/respaldos/tasks/main.yml "Instalar los respaldos"
  [[ "$output" == *'Instalar el forget diario de los repos con retención legal'* ]]
  [[ "$output" == *'Retirar el forget diario de los repos sin retención legal'* ]]
  # Con los respaldos desactivados no quedan drop-ins huérfanos.
  run tarea roles/respaldos/tasks/main.yml "Retirar los respaldos desactivados"
  [[ "$output" == *'Buscar los forget diarios que hayan quedado'* ]]
  [[ "$output" == *'Borrar los forget diarios de los respaldos desactivados'* ]]
  run tarea roles/respaldos/tasks/main.yml "Borrar los forget diarios de los respaldos desactivados"
  [[ "$output" == *'"state": "absent"'* && "$output" == *'respaldos_forget_quedados.files'* ]]
  [[ "$output" == *'"notify": "Recargar systemd para los respaldos"'* ]]
}

'''
s = s.replace(ancla, nuevo + ancla)
open(p, "w", encoding="utf-8").write(s)
```

2. Código (verde): aplicar con `python3 - . <<'PY'` (defaults, vars, `repo.conf.j2`, plantilla nueva
   `respaldo-forget-diario.conf.j2`, `validar.yml` y `tasks/main.yml`; el paso 9 suma `plataforma` a los mensajes de
   planes y valida el plan de las islas):

```python
import sys
raiz = sys.argv[1]


def reemplazar(ruta, viejo, nuevo):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


# 1. defaults: horas del forget de los repos con retención legal.
reemplazar("roles/respaldos/defaults/main.yml", '''respaldos_calendario_forget: "Sun *-*-* 04:00:00"
''', '''respaldos_calendario_forget: "Sun *-*-* 04:00:00"
# Repos con retención legal (respaldo.retencion_dias de una isla): su respaldo-forget@ corre DOS veces al día (drop-in
# que reemplaza el calendario semanal), con el mismo jitter (+ hasta 1 h). 05:00: el backup (01:30 + 1 h) ya terminó
# salvo que dure más de ~2,5 h (el lock espera 30 min). 11:00: cubre un forget de las 05:00 que perdió el lock (check
# del miércoles, restauración del día 1) o falló; así un fallo suma 6 h y no un día.
respaldos_calendario_forget_retencion:
  - "*-*-* 05:00:00"
  - "*-*-* 11:00:00"
''')

# 2. vars: retencion_dias de la isla al repo (solo si está), el plan plataforma y los derivados del forget diario.
reemplazar("roles/respaldos/vars/main.yml", '''# ~/config (el .env) no viaja: sus secretos ya viven en sops.
respaldos_repos_islas: >-
  {%- set r = [] -%}
  {%- if islas_activo | default(false) | bool -%}
  {%- for i in islas_lista | default([]) if i.respaldo is defined -%}
  {%- set home = (islas_raiz | default('/srv/islas')) ~ '/' ~ i.slug -%}
  {%- set _ = r.append({'nombre': 'isla-' ~ i.slug, 'tipo': 'isla', 'plan': i.respaldo.plan | default('intermedio'),
      'rutas': [home ~ '/datos', home ~ '/.local/share/docker/volumes'],
      'excluir': i.respaldo.excluir | default([]), 'dumps': i.respaldo.dumps | default([]),
      'docker_host': 'unix:///run/user/' ~ i.uid ~ '/docker.sock',
      'cuenta': i.respaldo.cuenta | default(respaldos_cuenta_islas)}) -%}
  {%- endfor -%}
''', '''# ~/config (el .env) no viaja: sus secretos ya viven en sops. respaldo.retencion_dias (opcional): retención legal del
# repo (forget por keep-within y por fecha absoluta, dos veces al día, en vez de la política del plan); solo viaja si
# la isla la declara.
respaldos_repos_islas: >-
  {%- set r = [] -%}
  {%- if islas_activo | default(false) | bool -%}
  {%- for i in islas_lista | default([]) if i.respaldo is defined -%}
  {%- set home = (islas_raiz | default('/srv/islas')) ~ '/' ~ i.slug -%}
  {%- set repo = {'nombre': 'isla-' ~ i.slug, 'tipo': 'isla', 'plan': i.respaldo.plan | default('intermedio'),
      'rutas': [home ~ '/datos', home ~ '/.local/share/docker/volumes'],
      'excluir': i.respaldo.excluir | default([]), 'dumps': i.respaldo.dumps | default([]),
      'docker_host': 'unix:///run/user/' ~ i.uid ~ '/docker.sock',
      'cuenta': i.respaldo.cuenta | default(respaldos_cuenta_islas)} -%}
  {%- set _ = r.append(repo | combine({'retencion_dias': i.respaldo.retencion_dias})
      if i.respaldo.retencion_dias is defined else repo) -%}
  {%- endfor -%}
''')
reemplazar("roles/respaldos/vars/main.yml", '''# Cuentas de R2 distintas de la principal que usa algún repo (cada una deja su backend-r2-<cuenta>.env).
''', '''# Repos con retención legal y el directorio de drop-ins de su respaldo-forget@ (forget diario; tasks/main.yml).
respaldos_repos_retencion: "{{ respaldos_repos | selectattr('retencion_dias', 'defined') | list }}"
respaldos_forget_diario_dirs: >-
  {{ respaldos_repos_retencion | map(attribute='nombre')
     | map('regex_replace', '^', '/etc/systemd/system/respaldo-forget@')
     | map('regex_replace', '$', '.timer.d') | list }}
# Timers de forget cuyo drop-in se puso o se quitó en esta pasada (registros de tasks/main.yml): se reinician tras el
# daemon-reload para que tomen el calendario nuevo ya. Solo los de repos vigentes: un repo retirado tiene su timer
# detenido y no se vuelve a levantar.
respaldos_forget_reiniciar: >-
  {{ ((respaldos_forget_diario_instalado.results | default([]) | selectattr('changed')
       | map(attribute='respaldos_repo.nombre') | list)
      + (respaldos_forget_diario_retirado.results | default([]) | selectattr('changed')
       | map(attribute='respaldos_dir_diario') | map('basename') | map('regex_replace', '^respaldo-forget@', '')
       | map('regex_replace', '\\.timer\\.d$', '') | list))
     | select('in', respaldos_repos | map(attribute='nombre') | list) | unique
     | map('regex_replace', '^', 'respaldo-forget@') | map('regex_replace', '$', '.timer') | list }}

# Cuentas de R2 distintas de la principal que usa algún repo (cada una deja su backend-r2-<cuenta>.env).
''')
reemplazar("roles/respaldos/vars/main.yml", '''respaldos_planes: [basico, intermedio, premium]
''', '''# plataforma: islas propias de Hefesto (~4 meses, minimización); premium: solo clientes con ese plan (~1 año).
respaldos_planes: [basico, intermedio, plataforma, premium]
''')

# 3. repo.conf.j2: RESPALDOS_RETENCION_DIAS solo si el repo la declara.
reemplazar("roles/respaldos/templates/repo.conf.j2", '''{% if respaldos_repo.docker_host is defined %}
RESPALDOS_DOCKER_HOST={{ respaldos_repo.docker_host }}
{% endif %}
''', '''{% if respaldos_repo.docker_host is defined %}
RESPALDOS_DOCKER_HOST={{ respaldos_repo.docker_host }}
{% endif %}
{% if respaldos_repo.retencion_dias is defined %}
RESPALDOS_RETENCION_DIAS={{ respaldos_repo.retencion_dias }}
{% endif %}
''')

# 4. Plantilla del drop-in.
open(f"{raiz}/roles/respaldos/templates/respaldo-forget-diario.conf.j2", "w", encoding="utf-8").write(
    """# Gestionado por Ansible (infra-contabo, rol respaldos). Retención legal de {{ respaldos_repo.nombre }}: forget diario.
# OnCalendar= vacío borra el calendario semanal de respaldo-forget@.timer; quedan solo los de aquí.
[Timer]
OnCalendar=
{% for respaldos_hora in respaldos_calendario_forget_retencion %}
OnCalendar={{ respaldos_hora }}
{% endfor %}
""")

# 5. validar.yml: la invariante de la retención legal y Hetzner.
reemplazar("roles/respaldos/tasks/validar.yml", '''# Los ejemplos (docs/islas-hefesto-ejemplo.yml) dejan PENDIENTE''', '''# Retención legal (respaldo.retencion_dias de una isla): entero >= 1 y, sumado al bloqueo del bucket
# (respaldos_bloqueo_dias, Bucket Lock, entero >= 0 si se define: lo borrado sigue en R2 hasta que vence), no más de 28
# días: margen bajo los 30 publicados al titular (calify: «los respaldos se borran dentro de 30 días») para el jitter
# del backup y del forget y hasta 3 forget fallidos seguidos (docs/dominio-hefesto-studio.md §6.2). fail con mensaje
# fijo: nombra el repo y las variables, nunca valores.
- name: Validar la retención legal de cada repositorio
  ansible.builtin.fail:
    msg: >-
      Repositorio {{ respaldos_repo.nombre }}: respaldo.retencion_dias debe ser un entero >= 1, respaldos_bloqueo_dias
      un entero >= 0 y retencion_dias + respaldos_bloqueo_dias (bloqueo del bucket) no puede pasar de 28 días.
  when: >-
    respaldos_repo.retencion_dias is not integer
    or respaldos_repo.retencion_dias < 1
    or (respaldos_bloqueo_dias is defined
        and (respaldos_bloqueo_dias is not integer or respaldos_bloqueo_dias < 0))
    or respaldos_repo.retencion_dias + (respaldos_bloqueo_dias | default(0) | int) > 28
  loop: "{{ respaldos_repos_retencion }}"
  loop_control:
    loop_var: respaldos_repo
    label: "{{ respaldos_repo.nombre }}"

# Hetzner solo programa backup (respaldos_unidades_hetzner, sin forget): la copia de un repo con retención legal no
# caducaría nunca allá.
- name: Validar que Hetzner no copia repos con retención legal
  ansible.builtin.fail:
    msg: >-
      respaldos_hetzner_activo=true con repos de retencion legal ({{ respaldos_repos_retencion | map(attribute='nombre')
      | join(', ') }}): Hetzner no tiene forget y su copia no caducaria. Apagar Hetzner o quitar retencion_dias.
  when: (respaldos_hetzner_activo | bool) and (respaldos_repos_retencion | length > 0)

# Los ejemplos (docs/islas-hefesto-ejemplo.yml) dejan PENDIENTE''')

# 6. tasks/main.yml: drop-ins del forget diario (instalar y retirar), antes del flush_handlers.
reemplazar("roles/respaldos/tasks/main.yml", '''    - name: Instalar el informe de uso de R2
''', '''    # Retención legal: el respaldo-forget@ de esos repos corre dos veces al día (drop-in); los demás vuelven al semanal.
    - name: Directorio del forget diario de los repos con retención legal
      ansible.builtin.file:
        path: "/etc/systemd/system/respaldo-forget@{{ respaldos_repo.nombre }}.timer.d"
        state: directory
        owner: root
        group: root
        mode: "0755"
      loop: "{{ respaldos_repos_retencion }}"
      loop_control:
        loop_var: respaldos_repo
        label: "{{ respaldos_repo.nombre }}"

    - name: Instalar el forget diario de los repos con retención legal
      ansible.builtin.template:
        src: respaldo-forget-diario.conf.j2
        dest: "/etc/systemd/system/respaldo-forget@{{ respaldos_repo.nombre }}.timer.d/diario.conf"
        owner: root
        group: root
        mode: "0644"
      loop: "{{ respaldos_repos_retencion }}"
      loop_control:
        loop_var: respaldos_repo
        label: "{{ respaldos_repo.nombre }}"
      register: respaldos_forget_diario_instalado
      notify: Recargar systemd para los respaldos

    - name: Buscar los forget diarios instalados
      ansible.builtin.find:
        paths: /etc/systemd/system
        patterns: "respaldo-forget@*.timer.d"
        file_type: directory
      register: respaldos_forget_diarios

    - name: Retirar el forget diario de los repos sin retención legal
      ansible.builtin.file:
        path: "{{ respaldos_dir_diario }}"
        state: absent
      loop: >-
        {{ respaldos_forget_diarios.files | map(attribute='path') | reject('in', respaldos_forget_diario_dirs) | list }}
      loop_control:
        loop_var: respaldos_dir_diario
      register: respaldos_forget_diario_retirado
      notify: Recargar systemd para los respaldos

    - name: Instalar el informe de uso de R2
''')
# 7. Reinicio de los timers cuyo calendario cambió, tras habilitarlos (el flush ya hizo el daemon-reload).
reemplazar("roles/respaldos/tasks/main.yml", '''- name: Habilitar el informe de uso de R2
''', '''# Un timer ya activo puede no rearmarse con el calendario del drop-in solo con daemon-reload: se reinicia (sin tocar
# el servicio) el de los repos cuyo drop-in se puso o se quitó en esta pasada.
- name: Reiniciar los timers de forget cuyo calendario cambió
  ansible.builtin.systemd_service:
    name: "{{ respaldos_timer }}"
    state: restarted
  loop: "{{ respaldos_forget_reiniciar }}"
  loop_control:
    loop_var: respaldos_timer
  when: respaldos_activo | bool
  ignore_errors: "{{ ansible_check_mode }}"

- name: Habilitar el informe de uso de R2
''')
# 8. Con los respaldos desactivados no quedan drop-ins del forget diario.
reemplazar("roles/respaldos/tasks/main.yml", '''    - name: Borrar credenciales y claves de respaldo del servidor
''', '''    # Los drop-ins del forget diario (retención legal) no quedan huérfanos.
    - name: Buscar los forget diarios que hayan quedado
      ansible.builtin.find:
        paths: /etc/systemd/system
        patterns: "respaldo-forget@*.timer.d"
        file_type: directory
      register: respaldos_forget_quedados

    - name: Borrar los forget diarios de los respaldos desactivados
      ansible.builtin.file:
        path: "{{ respaldos_dir_diario }}"
        state: absent
      loop: "{{ respaldos_forget_quedados.files | map(attribute='path') | list }}"
      loop_control:
        loop_var: respaldos_dir_diario
      notify: Recargar systemd para los respaldos

    - name: Borrar credenciales y claves de respaldo del servidor
''')

# 9. plataforma en los mensajes de los planes y validación del plan de las islas (antes solo fallaba en el forget).
reemplazar("roles/respaldos/tasks/validar.yml", '''los planes de servidor/nfc (basico, intermedio,
      premium) no son válidos.''', '''los planes de servidor/nfc (basico, intermedio,
      plataforma, premium) no son válidos.''')
reemplazar("roles/respaldos/tasks/validar.yml", '''(no 'servidor', 'nfc' ni isla-*, sin repetir) y plan basico, intermedio o premium.''',
           '''(no 'servidor', 'nfc' ni isla-*, sin repetir) y plan basico, intermedio, plataforma o premium.''')
reemplazar("roles/respaldos/tasks/validar.yml", '''tenants; plan basico,
      intermedio o premium.''', '''tenants; plan basico,
      intermedio, plataforma o premium.''')
reemplazar("roles/respaldos/tasks/validar.yml", '''# Retención legal (respaldo.retencion_dias de una isla)''', '''# respaldo.plan de una isla: uno de respaldos_planes (plataforma solo para las islas propias de Hefesto, premium para
# clientes con ese plan). Sin esto, un plan mal escrito recién fallaba en el forget semanal.
- name: Validar el plan de respaldo de las islas
  ansible.builtin.fail:
    msg: >-
      Islas con respaldo.plan desconocido ({{ respaldos_repos | selectattr('tipo', 'eq', 'isla')
      | rejectattr('plan', 'in', respaldos_planes) | map(attribute='nombre') | join(', ') }}): plan basico,
      intermedio, plataforma o premium.
  when: >-
    respaldos_repos | selectattr('tipo', 'eq', 'isla') | rejectattr('plan', 'in', respaldos_planes) | list | length > 0

# Retención legal (respaldo.retencion_dias de una isla)''')
```

3. `git add -- roles/respaldos/templates/respaldo-forget-diario.conf.j2` (archivo nuevo: sin esto `git commit --only`
   lo rechaza por pathspec y `git diff --name-only HEAD` no lo lista).

Verificación:
- Rojo (solo el paso 1): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 2 --rojo '~/bin/carga-segura respaldos-contabo-t2 -- env PATH=/usr/bin:$PATH bats -f "retencion|retención|plataforma" tests/respaldos-rol.bats'` → falla (`rojo=1`; 4 `not ok`).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 2 '~/bin/carga-segura respaldos-contabo-t2 -- env PATH=/usr/bin:$PATH bats tests/respaldos-rol.bats tests/respaldos.bats tests/islas.bats tests/isla-calify.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 2 'yamllint -s roles/respaldos'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 2 'ansible-lint roles/respaldos'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 2 'test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "roles/respaldos/defaults/main.yml roles/respaldos/tasks/main.yml roles/respaldos/tasks/validar.yml roles/respaldos/templates/repo.conf.j2 roles/respaldos/templates/respaldo-forget-diario.conf.j2 roles/respaldos/vars/main.yml tests/respaldos-rol.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "respaldos: plan plataforma conocido y validado en las islas; retencion_dias de una isla llega a su repo, se valida (entero, bloqueo del bucket entero, suma ≤ 28 días, sin Hetzner) y su forget corre a las 05:00 y 11:00 por drop-in, con reinicio del timer que cambió, para que lo borrado no quede en R2 más de lo publicado" -- roles/respaldos/defaults/main.yml roles/respaldos/tasks/main.yml roles/respaldos/tasks/validar.yml roles/respaldos/templates/repo.conf.j2 roles/respaldos/templates/respaldo-forget-diario.conf.j2 roles/respaldos/vars/main.yml tests/respaldos-rol.bats`.

Prueba en seco (revisión 3): con solo el paso 1, los 4 tests nuevos `not ok`; con el paso 2,
`tests/respaldos-rol.bats` 49/49 `ok` y `yamllint -s roles/respaldos` 0.

## Tarea 3: encender los respaldos en Contabo, islas propias en plataforma y la retención legal de calify (28 días)

1. Tests (rojo): aplicar con `python3 - . <<'PY'` (inserta antes del mismo test ancla de `tests/respaldos-rol.bats` y
   cambia `tests/isla-cotizador.bats:63` a `"plan":"plataforma"`):

```python
import sys
raiz = sys.argv[1]
p = f"{raiz}/tests/respaldos-rol.bats"
s = open(p, encoding="utf-8").read()
ancla = '''@test "repos: la clave de la CA del despachador y la del servidor no viajan a R2 con /etc" {'''
assert s.count(ancla) == 1
nuevo = '''@test "contabo: respaldos y restauración mensual encendidos; calify con retención legal de 28 días y forget 05:00/11:00; islas propias en plataforma" {
  local c v islas claves r
  c="$RAIZ/group_vars/contabo/vars.yml"
  grep -qx 'respaldos_activo: true' "$c"
  grep -qx 'respaldos_restaurar_activo: true' "$c"
  v=$(python3 -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' "$c")
  # Solo calify declara retención legal: 28 días (2 de margen bajo los 30 publicados; sin bloqueo del bucket aún).
  [ "$(jq -c '[.islas_lista[] | select(.respaldo.retencion_dias != null) | [.slug, .respaldo.retencion_dias]]' <<<"$v")" = \\
    '[["calify",28]]' ]
  # Planes: las islas propias de Hefesto (control, hefestocotizador) en plataforma (7d/4s/3m); calify (cliente,
  # datos de salud) en premium; ninguna isla propia en premium.
  [ "$(jq -c '[.islas_lista[] | select(.slug == "control" or .slug == "hefestocotizador" or .slug == "calify")
    | [.slug, .respaldo.plan]] | sort' <<<"$v")" = '[["calify","premium"],["control","plataforma"],["hefestocotizador","plataforma"]]' ]
  # El bloque de calify cita la política legal publicada.
  awk '/^  - slug: calify$/{p=1; next} p && /^  - slug: /{exit} p' "$c" | grep -qF 'se borran dentro de 30 días'
  islas=$(jq -c '{islas_activo, islas_lista, respaldos_cuenta_islas}' <<<"$v")
  # Con las islas reales: solo isla-calify tiene forget diario y su .conf lleva RESPALDOS_RETENCION_DIAS=28.
  printf '{{ respaldos_forget_diario_dirs | to_json }}' > "$BATS_TEST_TMPDIR/d.j2"
  renderizar "$BATS_TEST_TMPDIR/d.j2" "$BATS_TEST_TMPDIR/d" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" -e "$islas"
  [ "$(cat "$BATS_TEST_TMPDIR/d")" = '["/etc/systemd/system/respaldo-forget@isla-calify.timer.d"]' ]
  r=$(repos -e "$islas" | jq -c '.[] | select(.nombre == "isla-calify")')
  [ -n "$r" ]
  renderizar "$R/templates/repo.conf.j2" "$BATS_TEST_TMPDIR/c.conf" -e "{\\"respaldos_repo\\": $r}"
  grep -qx 'RESPALDOS_RETENCION_DIAS=28' "$BATS_TEST_TMPDIR/c.conf"
  grep -qx 'RESPALDOS_CUENTA=hefesto' "$BATS_TEST_TMPDIR/c.conf"
  grep -qx 'RESPALDOS_PLAN=premium' "$BATS_TEST_TMPDIR/c.conf"
  # control y hefestocotizador llegan al .conf con RESPALDOS_PLAN=plataforma (respaldo politica(): 3 mensuales).
  for r in isla-control isla-hefestocotizador; do
    renderizar "$R/templates/repo.conf.j2" "$BATS_TEST_TMPDIR/$r.conf" \\
      -e "{\\"respaldos_repo\\": $(repos -e "$islas" | jq -c --arg n "$r" '.[] | select(.nombre == $n)')}"
    grep -qx 'RESPALDOS_PLAN=plataforma' "$BATS_TEST_TMPDIR/$r.conf" || { echo "$r"; cat "$BATS_TEST_TMPDIR/$r.conf"; false; }
    run ! grep -q RESPALDOS_RETENCION_DIAS "$BATS_TEST_TMPDIR/$r.conf"
  done
  # La validación del rol pasa con lo real (relleno de credenciales y claves); con 1 día de bloqueo del bucket, no.
  claves=$(repos -e "$islas" | jq -c --arg c "$CLAVE" '{respaldos_restic_claves: (map({key: .nombre, value: $c}) | from_entries)}')
  run validar -e "$R2_OK" -e "$HEFESTO_OK" -e "$claves" -e "$islas"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run validar -e "$R2_OK" -e "$HEFESTO_OK" -e "$claves" -e "$islas" -e '{"respaldos_bloqueo_dias": 1}'
  [ "$status" -ne 0 ]
  [ "$(tr -s ' \\n' ' ' <<<"$output" | grep -o "msg: '[^']*'")" = "msg: 'Repositorio isla-calify: \\
respaldo.retencion_dias debe ser un entero >= 1, respaldos_bloqueo_dias un entero >= 0 y retencion_dias + \\
respaldos_bloqueo_dias (bloqueo del bucket) no puede pasar de 28 días.'" ] || { echo "$output"; false; }
  [[ "$output" != *"$CLAVE"* && "$output" != *"$SECRETO_PRUEBA"* ]]
}

'''
s = s.replace(ancla, nuevo + ancla)
open(p, "w", encoding="utf-8").write(s)

# El cotizador es una isla propia de Hefesto: plan plataforma (decisión de César del 2026-12-06).
p = f"{raiz}/tests/isla-cotizador.bats"
s = open(p, encoding="utf-8").read()
a = '''[ "$(jq -c '.respaldo' <<<"$c")" = '{"plan":"premium","dumps'''
assert s.count(a) == 1
open(p, "w", encoding="utf-8").write(s.replace(a, '''[ "$(jq -c '.respaldo' <<<"$c")" = '{"plan":"plataforma","dumps'''))
```

2. Inventario y ejemplo de calify (verde): aplicar con `python3 - . <<'PY'` (el mismo bloque en
   `group_vars/contabo/vars.yml` y `docs/islas-calify-ejemplo.yml`, que `tests/isla-calify.bats:272-281` mantiene
   alineados; control y hefestocotizador a `plan: plataforma`; las variables nuevas en `tests/multi-servidor.bats`):

```python
import sys
raiz = sys.argv[1]


def reemplazar(ruta, viejo, nuevo):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


V = "group_vars/contabo/vars.yml"
# Inventario y ejemplo de calify con el mismo bloque: tests/isla-calify.bats:272-281 exige `.respaldo` idéntico.
for ruta in (V, "docs/islas-calify-ejemplo.yml"):
  reemplazar(ruta, '''    respaldo:
      # premium: datos de salud de personas (Ley 21.719, datos sensibles).
      plan: premium
''', '''    respaldo:
      # premium: datos de salud de personas (Ley 21.719, datos sensibles).
      plan: premium
      # Retención legal: la política de privacidad de calify publica «los respaldos se borran dentro de 30 días».
      # forget a las 05:00 y 11:00 (keep-within 28d y borrado por fecha absoluta) en vez de la política premium;
      # validar.yml exige retencion_dias + respaldos_bloqueo_dias (bloqueo del bucket) <= 28: 2 días de margen.
      retencion_dias: 28
''')
reemplazar(V, '''# Las islas respaldan en la cuenta/bucket de Hefesto (secretos: respaldos_r2_cuentas.hefesto). Los respaldos siguen
# apagados (respaldos_activo) hasta probar una restauración: decisión del dueño.
respaldos_cuenta_islas: hefesto
''', '''# Las islas respaldan en la cuenta/bucket de Hefesto (secretos: respaldos_r2_cuentas.hefesto).
respaldos_cuenta_islas: hefesto
# Respaldos ENCENDIDOS (César, plan respaldos-contabo) con la restauración de prueba mensual real. El apply exige antes
# en sops las credenciales de R2 de la cuenta principal (respaldos_r2_*, servidor) y la clave restic de cada repo
# (make respaldo-clave REPO=<repo>): sin ellas validar.yml falla antes de instalar nada.
respaldos_activo: true
respaldos_restaurar_activo: true
''')
reemplazar("tests/multi-servidor.bats", '''          "respaldos_cuenta_islas": "hefesto",
''', '''          "respaldos_cuenta_islas": "hefesto",
          # Respaldos encendidos con la restauración mensual (plan respaldos-contabo, decisión de César).
          "respaldos_activo": True, "respaldos_restaurar_activo": True,
''')

# Islas propias de Hefesto en plataforma (7d/4s/3m, decisión de César del 2026-12-06): premium queda para clientes.
reemplazar(V, '''    respaldo:
      # premium: el registro es la fuente de verdad de tenants, planes y cobros.
      plan: premium
''', '''    respaldo:
      # plataforma (7 diarios + 4 semanales + 3 mensuales): el registro es la fuente de verdad de tenants, planes y
      # cobros; una corrupción que se nota tarde todavía tiene de dónde volver. Minimización: no más de ~4 meses.
      plan: plataforma
''')
reemplazar(V, '''    respaldo:
      plan: premium
      # pg_dump -Fc dentro de hefestocotizador-db''', '''    respaldo:
      # plataforma (7d/4s/3m): isla propia de Hefesto; premium (12 mensuales) queda solo para clientes.
      plan: plataforma
      # pg_dump -Fc dentro de hefestocotizador-db''')
```

Verificación:
- Rojo (solo el paso 1): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 3 --rojo '~/bin/carga-segura respaldos-contabo-t3 -- env PATH=/usr/bin:$PATH bats -f "contabo: respaldos|respaldo" tests/respaldos-rol.bats tests/isla-cotizador.bats'` → falla (`rojo=1`).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 3 '~/bin/carga-segura respaldos-contabo-t3 -- env PATH=/usr/bin:$PATH bats tests/respaldos-rol.bats tests/multi-servidor.bats tests/isla-calify.bats tests/isla-cotizador.bats tests/islas.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 3 'yamllint -s group_vars/contabo/vars.yml docs/islas-calify-ejemplo.yml'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo 3 'test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "docs/islas-calify-ejemplo.yml group_vars/contabo/vars.yml tests/isla-cotizador.bats tests/multi-servidor.bats tests/respaldos-rol.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "contabo: respaldos restic y restauración de prueba mensual encendidos, control y hefestocotizador en plan plataforma (minimización, decisión de César) y calify con retención legal de 28 días (su política publica que los respaldos se borran dentro de 30 días)" -- docs/islas-calify-ejemplo.yml group_vars/contabo/vars.yml tests/isla-cotizador.bats tests/multi-servidor.bats tests/respaldos-rol.bats`.

Prueba en seco (revisión 3): con solo el paso 1, `bats -f "contabo: respaldos|respaldo" tests/respaldos-rol.bats
tests/isla-cotizador.bats` dio 1 `not ok` (el test nuevo de contabo); con el paso 2, `tests/respaldos-rol.bats
tests/isla-cotizador.bats tests/isla-calify.bats tests/multi-servidor.bats` 87/87 `ok` y `yamllint -s
group_vars/contabo/vars.yml docs/islas-calify-ejemplo.yml docs/islas-hefesto-ejemplo.yml` 0.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count f629a94..HEAD)" = 3 && test "$(git rev-list --count --merges f629a94..HEAD)" = 0'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo final '~/bin/carga-segura respaldos-contabo-tf -- env PATH=/usr/bin:$PATH bats tests/respaldos.bats tests/respaldos-rol.bats tests/acciones-respaldos.bats tests/respaldo-clave.bats tests/multi-servidor.bats tests/islas.bats tests/isla-calify.bats tests/isla-cotizador.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo final 'yamllint -s . && make shellcheck'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-contabo final 'universal-pattern-detector --with-semgrep .'`

`tests/respaldos-postgres-docker.bats` necesita un dockerd (sin él FALLA en `setup_file`, no se salta) y el constructor no
tiene Docker: no corre en local. Corre en el job «Tests (bats)» de GitHub (con Docker); el final remoto exige sus 2 `ok`.
El cambio no toca el camino del dump (`cmd_backup`), solo `cargar_repo` y `cmd_forget`.

`universal-pattern-detector` solo mira `.php`/`.ts`/`.py`: aquí analiza 0 archivos (limitación de la herramienta, como en
#80, #83, #84 y #91). La evidencia sustituta es la suite bats completa del job «Tests (bats)», shellcheck y el job Lint
(yamllint, ansible-lint).

### Final remoto (solo el arquitecto)

Tras empujar `feature/respaldos-contabo` y abrir el PR contra `main`:

- `bash $S/verificar.sh respaldos-contabo final 'P=$(gh pr list -R Hefesto-spa/infra-contabo --head feature/respaldos-contabo --json number -q ".[0].number") && test -n "$P" && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh respaldos-contabo final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch feature/respaldos-contabo --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && test "$(grep -cE "(^|[[:space:]])ok [0-9]+ (forget: la política sale del plan|forget: con retención legal|forget: una retención legal inválida|repos: respaldo.retencion_dias|validar: retencion_dias es un entero|validar: plataforma es un plan conocido|tareas: los repos con retención legal|contabo: respaldos y restauración)" <<<"$L")" = 10 && test "$(grep -cE "(^|[[:space:]])ok [0-9]+ (pg_dump -Fc real con la clave|archivo de clave VACÍO)" <<<"$L")" = 2 && ! grep -qE "ok [0-9]+ (forget|repos|validar|tareas|contabo): .*# skip" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L"'`

**Compuerta de merge (objeción 3; si falla, NO se mergea):** el PR de secretos ya está en `origin/main` y esta rama lo
contiene.

- `bash $S/verificar.sh respaldos-contabo final 'git fetch origin main && git show origin/main:tests/multi-servidor.bats | grep -qF "\"isla-hefestocotizador\", \"isla-leadfinder\", \"isla-portal\", \"servidor\", \"supabase\"" && git merge-base --is-ancestor origin/main HEAD'` → 0.
  Si da ≠ 0: o falta el PR de secretos (avisar a César: sin él, todo `make apply` de Contabo aborta en «Validar las
  credenciales de R2» y bloquea islas y borde), o falta rebasar esta rama sobre `origin/main` (rebase, y repetir el
  final remoto completo sobre el commit nuevo).

**Antes del primer apply del rol, en Contabo** (como root; confirma las opciones que no se comprobaron contra el
binario 0.19.1):

- `/usr/local/bin/restic forget --help | grep -cE -- '--max-unused|--group-by'` → `2`.
- `/usr/local/bin/restic version` → empieza por `restic 0.19.1`.

**Después del apply, en Contabo** (calendario efectivo de los timers; objeción 6):

- `v=$(systemctl show respaldo-forget@isla-calify.timer -p TimersCalendar --value); [[ $v == *"OnCalendar=*-*-* 05:00:00"* && $v == *"OnCalendar=*-*-* 11:00:00"* && $v != *Sun* ]] && echo ok` → `ok`.
- `v=$(systemctl show respaldo-forget@isla-portal.timer -p TimersCalendar --value); [[ $v == *Sun* && $v != *"05:00:00"* ]] && echo ok` → `ok` (los repos sin retención siguen semanales).
- `systemctl is-active respaldo-forget@isla-calify.timer` → `active`.
- Al día siguiente: `journalctl -u respaldo-forget@isla-calify.service --since today | grep -c RESPALDO_FALLO` → `0`.
  Si el timer de isla-calify sigue con `Sun` tras el apply: `systemctl daemon-reload && systemctl restart
  respaldo-forget@isla-calify.timer`, repetir la comprobación y reportarlo como fallo de la tarea de reinicio.

## Fuera de alcance

- Todo cambio de `group_vars/contabo/secretos.sops.yaml`: este PR no lo toca. Las credenciales de R2 de la cuenta
  principal (`respaldos_r2_*`) las carga César y las claves restic `servidor` e `isla-hefestocotizador` las genera el
  arquitecto (`make respaldo-clave`), en un PR aparte que mueve `BASE_SECRETOS` (`tests/multi-servidor.bats:15`, con su
  historial en `:9-14` y `:173-174`), suma los cuatro `respaldos_r2_*` a `permitidas` (`:49-50`) y suma
  `"isla-hefestocotizador"` y `"servidor"` a la lista de `:126-127` (detalle en «Prerrequisitos»).
- `make apply` en Contabo y la primera restauración de prueba real.
- Bucket Lock de R2 y la variable `respaldos_bloqueo_dias` (PR #71): aquí solo se valida (entero ≥ 0 si se define).
- Docker (el plan no autoriza Docker al constructor; `tests/respaldos-postgres-docker.bats` lo cubre el CI de GitHub).
- El rol islas (no valida claves del bloque `respaldo`) y la retención legal de islas distintas de calify.
- Cambiar el plan de islas de clientes distintas de calify o de repos que no son islas.
- La política de privacidad del portal y de Lead Finder (tarea de César/abogado, §6.2).

## Datos de cliente: no

## Sellado
Sellado con crítica externa: /home/cesar/ai-worktrees/infra-contabo-respaldos/.superpowers/minimax/respaldos-contabo/critica-otra-casa.md
(agy cuenta 1 directo, 2026-12-06 19:33, sobre esta versión del plan: SIN OBJECIONES DE FONDO; 5 de forma, no
bloqueantes, que el constructor NO aplica por su cuenta). Regla temporal de César vía dev-8e (6-dic).

PLAN_LISTO
