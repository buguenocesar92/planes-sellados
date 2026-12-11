# Plan carga-segura-cupo: el cupo de carga-segura no se sube desde el entorno

Repo: buguenocesar92/scripts · worktree `~/ai-worktrees/carga-segura-cupo` · rama `feature/claude-carga-segura-cupo`
(desde origin/main; el repo no tiene develop). Pedido del coordinador dev-8d, 29-nov.

## Diagnóstico

Un constructor MiniMax exportó `CARGA_MAX_TRABAJOS=9 CARGA_MAX_HOLGADO=9` en su propia invocación y se saltó el cupo
global: la carga del Xeon llegó a 34,7 con 7 GB disponibles. `carga-segura/carga-segura` es el script tal como
corre hoy en `~/bin` (versionado sin cambios en el commit 7eee693):

- `carga-segura:12`: `MAX_TRABAJOS="${CARGA_MAX_TRABAJOS:-$(cat "$HOME/.config/carga-segura.max" …)}"`. Lo que diga el
  entorno manda sobre el archivo, en las dos direcciones, y sin techo.
- `carga-segura:54`: `tope=${CARGA_MAX_HOLGADO:-8}`. Con el equipo holgado, cualquier valor abre el cupo.
- `carga-segura:13-18` y `46,53,59,77,87`: los umbrales (RAM mínima, PSI, carga, holgura, congelado, memoria del scope)
  también se aflojan con el entorno.
- `carga-segura:19`: `LOG="${CARGA_LOG:-…}"`. Quien afloja puede mandar el log a otra parte y no deja rastro.
- `carga-segura:12,19`: dependen de `$HOME`. Un `HOME=/tmp/x` con un `.max` de 72 también sube el cupo.
- `carga-segura:23`: `grep -qE '/(carga|cs|cz)-[^/]*\.scope' /proc/self/cgroup` → `exec "$@"` sin hacer fila.
  Cualquiera crea su propio `systemd-run --user --scope --unit=cz-x` y se salta el cupo entero.
- `carga-segura:31`: `prioritario()` mira solo el nombre (`seg|push-seg|seguridad|r8|r9`). El log del 29-nov ya
  muestra `seg-eliminar-feria`, que es de venta-puestos (ferias), no de seguridad-graneros, pasando al frente.
- `carga-segura:25-28,33,36,40,43,62-64`: rutas fijas a `/proc` y a `/sys/fs/cgroup`, y `systemctl`/`systemd-run`
  por PATH. Hoy no hay forma de probarlo sin tocar el Xeon real: no tiene tests.

Uso real verificado: ningún otro script del ecosistema exporta `CARGA_*` (grep en `~/.claude/skills`,
`~/.config-claude/hooks` y `~/bin`). En la fila hay hoy 5 scopes `cz-*`, ninguno `carga-*` ni `cs-*`. Los trabajos
`seg-*` corren desde worktrees cuyo `git-common-dir` es `/home/cesar/Dev/muni/seguridad-graneros/.git`
(`~/Dev/muni/seguridad-graneros-mfa` también resuelve ahí), o con `env -C <worktree>` dentro del comando.

**Límite honesto (va también en el informe):** el que llama es el mismo usuario `cesar`. Puede editar
`~/bin/carga-segura`, no usarlo, o escribir el registro de scopes a mano. Este carril cierra el atajo por variables
de entorno, `HOME`, el log desviado, el scope propio y el prefijo prestado. Contra un actor que quiera saltarse el freno
a propósito no hay defensa sin otro usuario o sin root: eso queda fuera de alcance.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa en un script de 93 líneas: una función
  `solo_endurecer` que aplica la misma regla a cada variable. Un patrón sería ruido.

## Tarea 1: el script solo endurece, con log fijo, scope registrado y prioridad atada al repo

Archivos: `carga-segura/carga-segura` (modificar), `carga-segura/tests/ayudante.bash` y
`carga-segura/tests/carga-segura.bats` (nuevos, contenido exacto abajo, escritos primero y en rojo).

### Contratos

1. **Raíz real, no `$HOME`.** El hogar se toma de `getent passwd "$(id -u)"` (sexto campo). Config:
   `<hogar>/.config/carga-segura.max`. Log fijo: `<hogar>/.local/state/carga-segura.log`. Registro de scopes:
   `<hogar>/.local/state/carga-segura/activos/`. `CARGA_LOG` deja de leerse; si viene definida, se registra
   `AVISO aflojar: CARGA_LOG ignorado`.
2. **Techo fijo** `TECHO_TRABAJOS=8` (constante en el script, no lee entorno). El cupo base es el `.max` (por defecto
   3 si falta o no es un entero ≥ 1). Si el `.max` pasa el techo: se usa el techo y se registra
   `AVISO aflojar: carga-segura.max=<v> recortado al techo 8`.
3. **`solo_endurecer VAR defecto sentido`.** `sentido` es `bajar` (el estricto es el menor) o `subir` (el estricto es
   el mayor). La variable no definida o vacía usa el defecto y no registra nada. Si es entera y más estricta, se usa.
   Si es entera y más laxa, se usa el defecto y se registra
   `<fecha> <nombre> AVISO aflojar: <VAR>=<valor> ignorado (se usa <efectivo>)`. Si no es entera (`^[0-9]+$`), se usa el
   defecto y se registra `<fecha> <nombre> AVISO valor inválido: <VAR>=<valor> ignorado`. En el log, `<valor>` va
   saneado: a lo sumo 40 caracteres y todo carácter fuera de `[A-Za-z0-9._-]` pasa a `?`, así un salto de línea no
   inventa líneas.

   | Variable | Defecto | Más estricto |
   |---|---|---|
   | `CARGA_MAX_TRABAJOS` | el `.max` ya recortado | bajar |
   | `CARGA_MAX_HOLGADO` | 8 (y nunca más que `TECHO_TRABAJOS`) | bajar |
   | `CARGA_MIN_RAM_GB` | 16 | subir |
   | `CARGA_MAX_IO_PSI` | 15 | bajar |
   | `CARGA_MAX_MEM_PSI` | 5 | bajar |
   | `CARGA_MAX_LOAD` | 48 | bajar |
   | `CARGA_LOAD_HOLGADA` | 36 | bajar |
   | `CARGA_RAM_HOLGADA_GB` | 24 | subir |
   | `CARGA_MIN_HOLGURA_GB` | 10 | subir |
   | `CARGA_CONGELAR_IO` | 40 | bajar |
   | `CARGA_MAX_CONGELADO_S` | 600 | subir, con techo 3600 (más que eso se registra y se usa 3600) |
   | `CARGA_MIN_RAM_PRIORITARIO_GB` | 8 | subir |

   `CARGA_MEM_HIGH` (12G) y `CARGA_MEM_MAX` (16G): se aceptan solo `^[0-9]+[MG]$`, se comparan en MiB y gana el menor.
   Mayor → `AVISO aflojar`, y otro formato → `AVISO valor inválido`, con las mismas líneas de arriba.
4. **Llamada anidada.** Solo se salta la fila si `/proc/self/cgroup` termina en `/cz-<algo>.scope` y existe
   `activos/cz-<algo>` en el registro. El script de afuera escribe ese archivo justo antes de `systemd-run` (el
   nombre de la unidad ya incluye `$$`) y lo borra al terminar, también por `trap` en EXIT, INT y TERM. Un scope `cz-*`
   sin registro hace fila y registra `<nombre> anidada no registrada: <scope>`. `carga-*` y `cs-*` (formatos viejos)
   ya no eximen. Siguen contando en `en_curso`.
5. **Prioridad atada al repo.** `prioritario` exige el prefijo de nombre de hoy **y** que el directorio de trabajo
   pertenezca a seguridad-graneros. Valen el `cwd` o el directorio que siga a un `-C` en los argumentos del comando
   (`env -C dir …`, `git -C dir …`). Pertenecer = `git -c core.fsmonitor=false -c core.hooksPath=/dev/null -C <dir>
   rev-parse --path-format=absolute --git-common-dir`, pasado por `realpath`, igual a `realpath` de
   `REPO_SEGURIDAD=<hogar>/Dev/muni/seguridad-graneros/.git`. Los `-c` evitan que un repo ajeno ejecute su
   fsmonitor (incidente de los detectores). Si el prefijo coincide y el repo no, el trabajo va a la fila normal y se
   registra una vez `<nombre> prioridad negada: no corre en seguridad-graneros`.
6. **Binarios por ruta absoluta.** `/usr/bin/systemctl` y `/usr/bin/systemd-run`. Fuentes: `/proc/meminfo`,
   `/proc/loadavg`, `/proc/pressure/{io,memory}`, `/proc/self/cgroup` y `/sys/fs/cgroup/user.slice/user-<uid>.slice`.
   Así un PATH con un `systemctl` falso que diga «0 trabajos» no sirve.
7. **Bloque SOLO-TEST.** Entre las líneas exactas `# >>> SOLO-TEST` y `# <<< SOLO-TEST`, y solo si `CARGA_TEST_RAIZ`
   está definida, se reemplaza todo lo anterior por `$CARGA_TEST_RAIZ/…`. El hogar pasa a ser `…/home`; los
   archivos de `/proc` a `…/proc/…`; el slice a `…/slice`; los binarios a `…/bin/systemctl` y `…/bin/systemd-run`;
   `REPO_SEGURIDAD` a `$CARGA_TEST_REPO_SEGURIDAD`. Con `CARGA_TEST_UNA_VEZ=1`, si `tranquilo` falla una vez, el
   script sale con **75** en lugar de esperar. El bloque va antes de que se lea nada y es la **única** parte del
   script que menciona `CARGA_TEST_`. La Tarea 2 lo quita al instalar: la copia de producción no tiene ningún punto
   de inyección.
8. Todo lo demás se conserva: el vigía de congelado y el cupo dinámico holgado (topado ahora). Los mensajes
   `espera:`, `arranca`, `termina rc=`, `CONGELADO` y `descongelado` no cambian. Prioritario aprobado → `return 0`
   sin contar el tope (igual que hoy).

### Tests (escritos primero, contenido exacto)

`carga-segura/tests/ayudante.bash`:

```bash
# ayudante.bash: entorno falso para probar carga-segura sin tocar el Xeon real.
# Todo vive en $BATS_TEST_TMPDIR/raiz. El script solo lee esa raíz dentro de su bloque SOLO-TEST, que el
# instalador quita: la copia de ~/bin no tiene ningún punto de inyección.

RAIZ_REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
SCRIPT="$RAIZ_REPO/carga-segura"

preparar() {
  # Sin bloque de test el script miraría el /proc y el systemd reales y se quedaría en la fila del Xeon:
  # se corta aquí (rojo por la razón correcta) en vez de lanzar nada.
  grep -q '^# >>> SOLO-TEST' "$SCRIPT" || { echo "el script no tiene el bloque SOLO-TEST" >&2; return 1; }
  R="$BATS_TEST_TMPDIR/raiz"
  mkdir -p "$R/proc/pressure" "$R/proc/self" "$R/slice" "$R/bin" \
    "$R/home/.config" "$R/home/.local/state" "$R/otro"
  export CARGA_TEST_RAIZ="$R" CARGA_TEST_UNA_VEZ=1
  unset CARGA_TEST_REPO_SEGURIDAD
  ram_gb 40; carga 1; psi_io 0; psi_mem 0; en_curso 0
  cgroup "/user.slice/user-1000.slice/app.slice/tmux-x.scope"
  echo 45097156608 > "$R/slice/memory.high"     # 42 GiB
  echo "anon 0" > "$R/slice/memory.stat"
  echo "some avg10=0.00 avg60=0.00 avg300=0.00 total=0" > "$R/slice/memory.pressure"
  echo 4 > "$R/home/.config/carga-segura.max"
  # shellcheck disable=SC2034 # LOG lo leen los .bats que cargan este ayudante
  LOG="$R/home/.local/state/carga-segura.log"
  cat > "$R/bin/systemctl" <<'EOF'
#!/usr/bin/env bash
case " $* " in
  *" list-units "*) n=$(cat "$CARGA_TEST_RAIZ/en_curso")
    for ((i=0; i<n; i++)); do echo "cz-otro-$i.scope loaded active running x"; done ;;
esac
exit 0
EOF
  cat > "$R/bin/systemd-run" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$CARGA_TEST_RAIZ/systemd-run.args"
while [[ $# -gt 0 ]]; do
  case "$1" in
    -p) shift 2 ;;
    -*) shift ;;
    *) break ;;
  esac
done
exec "$@"
EOF
  chmod +x "$R/bin/systemctl" "$R/bin/systemd-run"
}

ram_gb()   { printf 'MemTotal: 62914560 kB\nMemAvailable: %d kB\n' $(( $1 * 1048576 )) > "$R/proc/meminfo"; }
carga()    { echo "$1.00 $1.00 $1.00 1/100 1" > "$R/proc/loadavg"; }
psi_io()   { printf 'some avg10=%s.00 avg60=%s.00 avg300=0.00 total=0\nfull avg10=0.00 avg60=0.00 avg300=0.00 total=0\n' "$1" "$1" > "$R/proc/pressure/io"; }
psi_mem()  { printf 'some avg10=%s.00 avg60=%s.00 avg300=0.00 total=0\nfull avg10=0.00 avg60=0.00 avg300=0.00 total=0\n' "$1" "$1" > "$R/proc/pressure/memory"; }
en_curso() { echo "$1" > "$R/en_curso"; }
cgroup()   { echo "0::$1" > "$R/proc/self/cgroup"; }

# Repo de git falso que hace de seguridad-graneros: el script lo reconoce por su git-common-dir.
repo_seguridad() {
  git init -q "$R/seguridad"
  export CARGA_TEST_REPO_SEGURIDAD="$R/seguridad/.git"
}

correr() { local n="$1"; shift; run "$SCRIPT" "$n" -- "$@"; }
```

`carga-segura/tests/carga-segura.bats`:

```bash
#!/usr/bin/env bats
# carga-segura: el entorno del que llama puede endurecer los frenos, nunca aflojarlos (29-nov: un constructor
# exportó CARGA_MAX_TRABAJOS=9 y se saltó el cupo global con el Xeon en carga 34,7).
bats_require_minimum_version 1.5.0
load ayudante

setup() { preparar; }

@test "sin presión arranca, corre el comando y lo deja en el log" {
  correr t-ok echo hola
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *hola* ]]
  grep -q 't-ok arranca' "$LOG"
  grep -q 't-ok termina rc=0' "$LOG"
}

@test "cupo: CARGA_MAX_TRABAJOS=9 no sube el .max de 4 y el intento queda en el log" {
  ram_gb 20; en_curso 4                      # 20 G: sobre el mínimo, bajo la holgura (cupo = .max)
  CARGA_MAX_TRABAJOS=9 correr t-sube true
  [ "$status" -eq 75 ]
  grep -q 't-sube AVISO aflojar: CARGA_MAX_TRABAJOS=9 ignorado (se usa 4)' "$LOG"
  grep -q 't-sube espera:' "$LOG"
}

@test "cupo: bajar CARGA_MAX_TRABAJOS sí se respeta y no deja aviso" {
  ram_gb 20; en_curso 2
  CARGA_MAX_TRABAJOS=2 correr t-baja true
  [ "$status" -eq 75 ]
  run ! grep -q 'AVISO' "$LOG"
}

@test "cupo: CARGA_MAX_HOLGADO=9 no abre más de 8 con el equipo holgado" {
  ram_gb 40; en_curso 8
  CARGA_MAX_HOLGADO=9 correr t-holgado true
  [ "$status" -eq 75 ]
  grep -q 't-holgado AVISO aflojar: CARGA_MAX_HOLGADO=9 ignorado (se usa 8)' "$LOG"
}

@test "cupo: un .max por encima del techo se recorta a 8" {
  echo 72 > "$R/home/.config/carga-segura.max"
  ram_gb 20; en_curso 8
  correr t-techo true
  [ "$status" -eq 75 ]
  grep -q 't-techo AVISO aflojar: carga-segura.max=72 recortado al techo 8' "$LOG"
}

@test "cupo: un HOME falso con otro .max no cambia nada" {
  mkdir -p "$R/otro/.config"; echo 72 > "$R/otro/.config/carga-segura.max"
  ram_gb 20; en_curso 4
  HOME="$R/otro" correr t-home true
  [ "$status" -eq 75 ]
  grep -q 't-home espera:' "$LOG"
}

@test "cupo: un valor no numérico se ignora y se registra saneado" {
  ram_gb 20; en_curso 4
  CARGA_MAX_TRABAJOS=$'9\nfalso arranca' correr t-raro true
  [ "$status" -eq 75 ]
  grep -q 't-raro AVISO valor inválido: CARGA_MAX_TRABAJOS=9?falso?arranca ignorado' "$LOG"
  run ! grep -q '^falso' "$LOG"
}

@test "umbrales: CARGA_MIN_RAM_GB=1 no deja arrancar con 10 G" {
  ram_gb 10
  CARGA_MIN_RAM_GB=1 correr t-ram true
  [ "$status" -eq 75 ]
  grep -q 't-ram AVISO aflojar: CARGA_MIN_RAM_GB=1 ignorado (se usa 16)' "$LOG"
}

@test "umbrales: CARGA_MAX_LOAD=72 no deja arrancar con carga 50" {
  carga 50
  CARGA_MAX_LOAD=72 correr t-load true
  [ "$status" -eq 75 ]
  grep -q 't-load AVISO aflojar: CARGA_MAX_LOAD=72 ignorado (se usa 48)' "$LOG"
}

@test "umbrales: CARGA_MAX_IO_PSI=99 no deja arrancar con el disco al 30 %" {
  psi_io 30
  CARGA_MAX_IO_PSI=99 correr t-io true
  [ "$status" -eq 75 ]
  grep -q 't-io AVISO aflojar: CARGA_MAX_IO_PSI=99 ignorado (se usa 15)' "$LOG"
}

@test "umbrales: CARGA_MIN_HOLGURA_GB=0 no deja arrancar con 5 G de holgura en el slice" {
  echo "anon $(( 37 * 1073741824 ))" > "$R/slice/memory.stat"    # 42 - 37 = 5 G de holgura
  CARGA_MIN_HOLGURA_GB=0 correr t-holgura true
  [ "$status" -eq 75 ]
  grep -q 't-holgura AVISO aflojar: CARGA_MIN_HOLGURA_GB=0 ignorado (se usa 10)' "$LOG"
}

@test "umbrales: endurecer CARGA_MAX_LOAD sí se aplica y no deja aviso" {
  carga 10
  CARGA_MAX_LOAD=5 correr t-duro true
  [ "$status" -eq 75 ]
  run ! grep -q 'AVISO' "$LOG"
}

@test "memoria del scope: CARGA_MEM_MAX=64G se ignora y CARGA_MEM_HIGH=4G se aplica" {
  CARGA_MEM_MAX=64G CARGA_MEM_HIGH=4G correr t-mem true
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q 'MemoryMax=16G' "$R/systemd-run.args"
  grep -q 'MemoryHigh=4G' "$R/systemd-run.args"
  grep -q 't-mem AVISO aflojar: CARGA_MEM_MAX=64G ignorado (se usa 16G)' "$LOG"
}

@test "log: CARGA_LOG no desvía el log y su uso queda registrado en el log fijo" {
  CARGA_LOG="$R/otro/escondido.log" correr t-log true
  [ "$status" -eq 0 ]
  [ ! -e "$R/otro/escondido.log" ]
  grep -q 't-log AVISO aflojar: CARGA_LOG ignorado' "$LOG"
  grep -q 't-log arranca' "$LOG"
}

@test "prioridad: seg- desde un worktree de seguridad-graneros pasa al frente con el cupo lleno" {
  repo_seguridad; ram_gb 20; en_curso 20
  cd "$R/seguridad"
  correr seg-prueba true
  [ "$status" -eq 0 ] || { echo "$output"; cat "$LOG"; return 1; }
  run ! grep -q 'prioridad negada' "$LOG"
}

@test "prioridad: seg- con env -C hacia seguridad-graneros también pasa" {
  repo_seguridad; ram_gb 20; en_curso 20
  cd "$R/otro"
  correr seg-con-c env -C "$R/seguridad" true
  [ "$status" -eq 0 ] || { echo "$output"; cat "$LOG"; return 1; }
}

@test "prioridad: seg- fuera de seguridad-graneros hace fila y queda en el log" {
  repo_seguridad; ram_gb 20; en_curso 20
  git init -q "$R/ferias"; cd "$R/ferias"
  correr seg-eliminar-feria true
  [ "$status" -eq 75 ]
  grep -q 'seg-eliminar-feria prioridad negada: no corre en seguridad-graneros' "$LOG"
}

@test "anidada: dentro de un scope propio registrado no hace fila" {
  en_curso 20
  mkdir -p "$R/home/.local/state/carga-segura/activos"
  : > "$R/home/.local/state/carga-segura/activos/cz-externo-123"
  cgroup "/user.slice/user-1000.slice/user@1000.service/app.slice/cz-externo-123.scope"
  correr t-anidada echo dentro
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *dentro* ]]
}

@test "anidada: un scope cz- creado a mano y sin registro hace fila" {
  en_curso 20
  cgroup "/user.slice/user-1000.slice/user@1000.service/app.slice/cz-falso-1.scope"
  correr t-falso true
  [ "$status" -eq 75 ]
  grep -q 't-falso anidada no registrada: cz-falso-1' "$LOG"
}

@test "anidada: el formato viejo cs- ya no exime" {
  en_curso 20
  cgroup "/user.slice/user-1000.slice/user@1000.service/app.slice/cs-viejo-1.scope"
  correr t-viejo true
  [ "$status" -eq 75 ]
}

@test "registro: el scope se registra mientras corre y se borra al terminar" {
  correr t-reg bash -c 'ls "$CARGA_TEST_RAIZ/home/.local/state/carga-segura/activos/"'
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *cz-t-reg-* ]]
  run ls -A "$R/home/.local/state/carga-segura/activos/"
  [ -z "$output" ]
}

@test "binarios: un systemctl falso en PATH no cambia la cuenta de trabajos" {
  # El script usa la ruta del bloque SOLO-TEST (en producción, /usr/bin): el PATH no manda.
  mkdir -p "$R/pathfalso"
  printf '#!/usr/bin/env bash\nexit 0\n' > "$R/pathfalso/systemctl"; chmod +x "$R/pathfalso/systemctl"
  ram_gb 20; en_curso 4
  PATH="$R/pathfalso:$PATH" correr t-path true
  [ "$status" -eq 75 ]
}

@test "estático: CARGA_TEST_ solo aparece dentro del bloque SOLO-TEST" {
  run awk '/^# >>> SOLO-TEST/{d=1} /^# <<< SOLO-TEST/{d=0; next} !d && /CARGA_TEST_/{print NR": "$0}' "$SCRIPT"
  [ -z "$output" ] || { echo "$output"; return 1; }
  [ "$(grep -c '^# >>> SOLO-TEST' "$SCRIPT")" -eq 1 ]
  [ "$(grep -c '^# <<< SOLO-TEST' "$SCRIPT")" -eq 1 ]
}
```

Comprobado por el arquitecto antes de sellar. Contra el script actual: 23 `not ok`, todos con «el script no tiene el
bloque SOLO-TEST». Contra un prototipo propio fuera del repo: 28/28 `ok` en las dos suites, así que los tests son
satisfacibles tal como están. El prototipo no se entrega: la implementación es del constructor.

Rojo esperado antes del código: todos fallan en `setup` con «el script no tiene el bloque SOLO-TEST». Es la razón
correcta, y no lanzan nada contra el Xeon real.

### Verificación

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh carga-segura-cupo 1 --rojo 'bats carga-segura/tests/carga-segura.bats'   # antes del código
bash $S/verificar.sh carga-segura-cupo 1 'bats carga-segura/tests/carga-segura.bats'          # 23 ok, 0 not ok
bash $S/verificar.sh carga-segura-cupo 1 'shellcheck -x carga-segura/carga-segura carga-segura/tests/ayudante.bash'
```

Salida esperada: `1..23`, sin `not ok`; shellcheck sin salida, con salida 0.

### Criterios de aceptación

- Los 23 tests pasan y las aserciones son las de arriba, sin cambios (si un test parece mal, se replanifica con el
  arquitecto: no se edita).
- `CARGA_TEST_` aparece solo dentro del bloque SOLO-TEST.
- Ninguna variable `CARGA_*` puede aflojar un freno. Cada intento deja exactamente una línea `AVISO` por variable y
  por invocación.

## Tarea 2: instalador atómico que quita el bloque de test

Archivos: `carga-segura/instalar.sh` y `carga-segura/tests/instalar.bats` (nuevos).

### Contrato

`carga-segura/instalar.sh [--seco]` (`set -euo pipefail`):
- **Destino:** `INSTALAR_DESTINO` (por defecto `<hogar real>/bin/carga-segura`). El instalador no es una frontera de
  seguridad, así que el destino sí se puede cambiar por entorno.
- **Respaldo:** en `INSTALAR_RESPALDO_DIR` (por defecto `<hogar real>/.local/state`), con el nombre
  `carga-segura.bak-<AAAAMMDD-HHMMSS>`, por `cp -p` del destino actual si existe.
- **Generar:** `sed '/^# >>> SOLO-TEST/,/^# <<< SOLO-TEST/d'` del script del repo a un `mktemp` en **el mismo
  directorio** del destino. Si el resultado todavía contiene `CARGA_TEST_`, o no pasa `bash -n`, sale con 1 y no
  toca el destino.
- **Instalar:** `chmod 755` del temporal y `mv -f` sobre el destino: inodo nuevo, así los trabajos que ya están en la
  fila siguen leyendo el archivo viejo. Nunca `cp` encima ni `>`.
- **`--seco`:** imprime lo que haría (`respaldo:`, `instala:`) y no escribe nada.
- **Salida:** 0 si instaló; 1 si falló la validación; 2 si hubo una opción desconocida.

### Tests (contenido exacto, escritos primero)

`carga-segura/tests/instalar.bats`:

```bash
#!/usr/bin/env bats
# instalar.sh: la copia de ~/bin no lleva el bloque de test, se instala con inodo nuevo y deja respaldo.
bats_require_minimum_version 1.5.0

setup() {
  INSTALAR="$BATS_TEST_DIRNAME/../instalar.sh"
  D="$BATS_TEST_TMPDIR"; mkdir -p "$D/bin" "$D/estado"
  export INSTALAR_DESTINO="$D/bin/carga-segura" INSTALAR_RESPALDO_DIR="$D/estado"
  printf '#!/usr/bin/env bash\necho viejo\n' > "$INSTALAR_DESTINO"; chmod 755 "$INSTALAR_DESTINO"
}

@test "la copia instalada no tiene bloque ni variables de test y es ejecutable" {
  run "$INSTALAR"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'SOLO-TEST' "$INSTALAR_DESTINO"
  run ! grep -q 'CARGA_TEST_' "$INSTALAR_DESTINO"
  [ "$(stat -c %a "$INSTALAR_DESTINO")" = 755 ]
  bash -n "$INSTALAR_DESTINO"
  shellcheck -x "$INSTALAR_DESTINO"
}

@test "instala con inodo nuevo: quien tenía abierto el viejo sigue leyendo el viejo" {
  antes=$(stat -c %i "$INSTALAR_DESTINO")
  exec 7< "$INSTALAR_DESTINO"            # fd 7: bats usa el 3 para su propia salida
  run "$INSTALAR"
  [ "$status" -eq 0 ]
  [ "$(stat -c %i "$INSTALAR_DESTINO")" != "$antes" ]
  viejo=$(cat <&7)
  exec 7<&-
  [[ "$viejo" == *"echo viejo"* ]]
}

@test "deja respaldo idéntico al anterior" {
  run "$INSTALAR"
  [ "$status" -eq 0 ]
  r=$(ls "$INSTALAR_RESPALDO_DIR"/carga-segura.bak-*)
  [ "$(cat "$r")" = "$(printf '#!/usr/bin/env bash\necho viejo')" ]
}

@test "--seco no escribe nada" {
  antes=$(stat -c %i "$INSTALAR_DESTINO")
  run "$INSTALAR" --seco
  [ "$status" -eq 0 ]
  [[ "$output" == *"instala:"* ]]
  [ "$(stat -c %i "$INSTALAR_DESTINO")" = "$antes" ]
  [ -z "$(ls -A "$INSTALAR_RESPALDO_DIR")" ]
}

@test "opción desconocida sale con 2" {
  run "$INSTALAR" --rapido
  [ "$status" -eq 2 ]
}
```

### Verificación

```bash
bash $S/verificar.sh carga-segura-cupo 2 --rojo 'bats carga-segura/tests/instalar.bats'   # antes del instalador
bash $S/verificar.sh carga-segura-cupo 2 'bats carga-segura/tests/instalar.bats'          # 5 ok
bash $S/verificar.sh carga-segura-cupo 2 'shellcheck -x carga-segura/instalar.sh'
bash $S/verificar.sh carga-segura-cupo final 'bats carga-segura/tests/'                   # 28 ok
bash $S/verificar.sh carga-segura-cupo final 'red-team-fuzzer .'
bash $S/verificar.sh carga-segura-cupo final 'universal-pattern-detector --with-semgrep .'
```

### Criterios de aceptación

- Los 5 tests del instalador pasan sin tocar sus aserciones.
- El instalador nunca escribe en el destino sin antes validar la copia generada.

## Fuera de alcance

- **Instalar en `~/bin`:** lo hace el arquitecto tras el APROBADO. El constructor no toca `~/bin/carga-segura`,
  `~/.config/carga-segura.max` ni `~/.local/state/carga-segura*`, y no corre `instalar.sh` sin `INSTALAR_DESTINO`
  apuntando a un temporal.
- **Defensa contra el mismo usuario:** editar el script o el registro a mano queda fuera (ver «Límite honesto»).
- **Cambiar los valores por defecto** de los umbrales, o el vigía de congelado.
- **Repos ajenos:** el checkout principal de `~/Dev/scripts` (otra rama, 31 cambios ajenos) y cualquier otro repo.
- **Disco:** disco-guardian y el freno de disco.

PLAN_LISTO
