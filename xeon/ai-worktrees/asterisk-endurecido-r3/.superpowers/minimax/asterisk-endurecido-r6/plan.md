# Plan: asterisk-endurecido-r6 — la comprobación de CDR/CEL mira registros, no directorios vacíos, y deja el listado en la CI

Worktree `/home/cesar/ai-worktrees/asterisk-endurecido-r3`, rama `ci/asterisk-endurecido-r2` (solo CI: nunca se
fusiona), base = HEAD al sellar (`5be05296`, el commit de r5, ya empujado). **Zona sensible** (CI, telefonía,
privacidad Ley 21.719). Entidad: Municipalidad de Graneros. Sin build ni contenedores de Asterisk en local, sin push:
el push lo hace el arquitecto y la prueba real es el workflow `Imagen Asterisk endurecida (solo CI)` en GitHub.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic):

- r5 (`5be05296`) se empujó y su corrida en GitHub (run `48635571031`, job «Compilar y probar la imagen», paso
  «Prueba de humo») cerró con `HUMO CON 1 FALLAS`: `FALLA hay archivos CDR/CEL en /var/log/asterisk`. En la misma
  corrida pasan «ningún módulo cdr_/cel_ corriendo», «cero módulos cdr_/cel_ cargados» y «sin backends CDR
  registrados» (`r5/bloqueo.md`).
- La comprobación es `infra/asterisk/tests/humo.sh:157-158`:
  `docker exec "$CONTENEDOR" sh -c 'ls /var/log/asterisk/Master.csv /var/log/asterisk/master.db /var/log/asterisk/*.db /var/log/asterisk/cdr-* /var/log/asterisk/cel-* 2>/dev/null || true' | grep . >/dev/null && falla … || ok …`.
  Falla si `ls` imprime **cualquier cosa**.
- **Causa probable (el `*.db` no es el sospechoso principal):** `infra/asterisk/Dockerfile:168` corre
  `make … DESTDIR=/staging install`, y el `Makefile` de Asterisk 20.22.0 (líneas 544-549, `INSTALLDIRS`) crea
  `$(ASTLOGDIR)/cdr-csv`, `$(ASTLOGDIR)/cdr-custom` y `$(ASTLOGDIR)/cel-custom` aunque los módulos `cdr_csv`,
  `cdr_custom` y `cel_custom` estén deshabilitados (`Dockerfile:158-162`). `Dockerfile:201` copia `/staging/` entero a
  la imagen final. El glob `cdr-*`/`cel-*` coincide con esos **directorios vacíos**, y `ls` con varios argumentos
  imprime una cabecera `"/var/log/asterisk/cdr-csv:"` por cada directorio aunque esté vacío: salida no vacía →
  `falla`. Reproducido por el arquitecto con un `docker` falso sobre un directorio temporal: la línea actual da
  `FALLA hay archivos CDR/CEL en /var/log/asterisk` con solo los tres directorios vacíos.
- Lo que la CI no dijo: **qué** entrada coincidió. Por eso r6 deja además en el log del paso «Prueba de humo» un
  listado de `/var/log/asterisk` (nombres, tipos, tamaños; nunca contenido) antes de decidir, para confirmar la
  causa en la próxima corrida en vez de suponerla.
- La condición real (Ley 21.719, números de origen) es: **no existe ningún registro CDR/CEL**. Un directorio vacío no
  es un registro; cualquier entrada que no sea directorio y coincida (`Master.csv`, `master.db`, `*.db`, o que viva en
  o se llame `cdr-*`/`cel-*`) sí lo es. La corrección **no relaja** nada: sigue fallando con cada caso que fallaba
  antes (archivo en la raíz), y además falla con archivos **dentro** de `cdr-csv/`, `cdr-custom/`, `cel-custom/` o en
  subdirectorios (`find` es recursivo; el `ls` actual no los veía) y con enlaces simbólicos (`! -type d` no sigue
  enlaces).
- Segundo defecto de la misma línea, que r6 cierra: con `|| true` dentro del `sh -c`, si `docker exec` falla (contenedor
  caído) la tubería no imprime nada y la comprobación da `ok`: un falso verde de privacidad. El bloque nuevo falla
  explícitamente si no puede listar o revisar el directorio.
- La imagen final es Alpine (`Dockerfile:177`): `find` y `ls` son de BusyBox. Se usan solo opciones que BusyBox
  admite: `find -mindepth`, `!`, `-type d`, `\( … -o … \)`, `-name`, `-path`; `ls -laR`. Nada de `-printf`. Si alguna
  no estuviera, `find` sale distinto de 0 y la comprobación da `FALLA no se pudo revisar /var/log/asterisk`: falla
  cerrado y visible.
- `humo-tuberias.bats` (r5) amarra la línea vieja en dos sitios que hay que cambiar: `t3` (línea 35, `grep -qxF` de la
  línea literal de `ls`) y `t8` (líneas 129-149, que busca esa línea y la ejecuta). `t5` compara la secuencia
  `(&&|\|\|) (ok|falla) "…"` contra `ebd0e471`: el bloque nuevo conserva exactamente
  `&& falla "hay archivos CDR/CEL en /var/log/asterisk" || ok "sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas"`
  y sus dos `falla` nuevos van tras `then`/en un `else`, fuera de ese patrón, así que `t5` no cambia. `t2` no se
  afecta (no hay `| grep -q`).
- Prototipo medido por el arquitecto sobre copias en un directorio temporal: con `humo.sh` actual, t1-t7 pasan y t8 y
  t9 fallan (t8 en el caso «tres directorios vacíos», t9 porque con `docker` caído la línea vieja imprime `ok`); con el
  bloque nuevo, 9/9 verdes, también con `PATH=/usr/bin:/bin`; `shellcheck -S error` en 0. `numstat`: `humo.sh` 9/3,
  `humo-tuberias.bats` 41/12.
- El workflow `.github/workflows/asterisk-imagen.yml` **no se toca**: `ci-imagen.bats` c12 exige los once pasos
  exactos y sin pasos de más. El listado de diagnóstico sale en el log del paso «Prueba de humo», que es el paso que
  falló.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar el criterio de una comprobación de un script de prueba.

## Docker permitido

Solo lo que ya usa la suite `bats infra/asterisk/tests/`, igual que en r4 y r5: renders `docker compose … config` (no
crean nada) y el contenedor efímero `docker run --rm` de `webrtc.bats` (alpine fijado por digest). Nada de
`docker build`, `docker compose up`, `docker run` de la imagen de Asterisk ni de recursos ajenos. Las pruebas t8 y t9
usan un `docker` **falso** (función de bash), no Docker. Si Docker no está accesible, las pruebas que lo necesitan
hacen `skip` con su motivo: cuenta como verde en local y se anota en el reporte.

## Reglas para el constructor

- Solo se tocan `infra/asterisk/tests/humo.sh` e `infra/asterisk/tests/humo-tuberias.bats`. Nada más: ni el
  workflow, ni el Dockerfile, ni otros tests, ni plantillas.
- TDD: primero los tests en rojo con `verificar.sh asterisk-endurecido-r6 1 --rojo '<comando>'`, después el cambio de
  `humo.sh`, después el verde. Registra SIEMPRE con
  `env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r6 <N|final> [--rojo] '<comando>'`.
  Nunca edites ni trunques `verificacion.txt`. Si `verificar.sh` sale 65 o 75, escribe `bloqueo.md` y para.
- Docker solo como dice «## Docker permitido». Sin `carga-segura`, sin `CARGA_MAX*`.
- Commit con `git -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 commit --only -- <rutas>` y el mensaje indicado,
  con los hooks del repo activos (nunca `--no-verify` ni `core.hooksPath=/dev/null`, nunca `*_OMITIR`), sin atribución
  a una IA. Sin push.
- Nada que ubique al servidor: ninguna IP de tailnet real, nombre de host real ni ruta de un directorio personal.
- Si `shellcheck` no está instalado, escribe `bloqueo.md` y para.
- No corras `claude-arquitecto.sh`. No edites este plan. Si un test es contradictorio con lo que ves, para y escribe
  `bloqueo.md` con el comando, la salida y el motivo.
- Usa `git -C` y `env -C`; nunca `cd`.

## Tarea 1 — CDR/CEL: se buscan registros (no directorios vacíos), se lista el directorio en la CI y un docker caído falla

**Pasos**

1. En `infra/asterisk/tests/humo-tuberias.bats`, borrar **solo** la línea 35 de `t3` (la única que contiene
   `ls /var/log/asterisk/Master.csv` dentro de `t3`; empieza con `  grep -qxF -- 'docker exec "$CONTENEDOR" sh -c`).
   El resto de `t3` queda igual.
2. En el mismo archivo, reemplazar `t8` completo (desde la línea `@test "t8: la comprobación de CDR/CEL falla si
   existe uno solo de los archivos (ls sale 2 por los que faltan)" {` hasta el final del archivo) por exactamente este
   contenido (el archivo termina con la `}` de t9 y un salto de línea):

```bash
@test "t8: CDR/CEL: los directorios vacíos de make install no son registros; cualquier archivo que coincida sí" {
  bloque="$(awk '/^# c2: tras las llamadas originadas/{en=1} /^modulos_cdr_cel=/{exit} en{print}' "$HUMO")"
  [ -n "$bloque" ]
  d="$BATS_TEST_TMPDIR/asterisk-log"
  mkdir -p "$d"
  comprobar='set -euo pipefail
D="$1"
CONTENEDOR=prueba
ok()    { printf "ok %s\n" "$*"; }
falla() { printf "FALLA %s\n" "$*"; }
docker() { [ "$1" = exec ] && [ "$2" = prueba ] || return 97; shift 2; local a=() x; for x in "$@"; do a+=("${x//\/var\/log\/asterisk/$D}"); done; "${a[@]}"; }
eval "$2"'
  OK='ok sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas'
  MAL='FALLA hay archivos CDR/CEL en /var/log/asterisk'
  revisar() { run bash -c "$comprobar" _ "$d" "$bloque"; [ "$status" -eq 0 ]; salida="$(grep -v '^diagnóstico /var/log/asterisk: ' <<< "$output" || true)"; }
  revisar; [ "$salida" = "$OK" ]
  # Lo que deja `make install` de Asterisk 20 (Makefile, INSTALLDIRS): tres directorios vacíos.
  mkdir "$d/cdr-csv" "$d/cdr-custom" "$d/cel-custom"
  revisar; [ "$salida" = "$OK" ]
  grep -E '^diagnóstico /var/log/asterisk: d.* cdr-csv$' <<< "$output" >/dev/null
  # Logs normales de Asterisk: no son CDR ni CEL.
  : > "$d/messages"; : > "$d/full"
  revisar; [ "$salida" = "$OK" ]
  for f in Master.csv master.db astdb.db cdr-csv/Master.csv cdr-custom/Master.csv cel-custom/Master.csv cdr-suelto cel-suelto sub/registros.db; do
    mkdir -p "$(dirname "$d/$f")"
    : > "$d/$f"
    revisar
    [ "$salida" = "$MAL" ] || { echo "no detectó $f: $salida"; false; }
    rm -f "$d/$f"
  done
  ln -s /no-existe "$d/cdr-enlace"
  revisar; [ "$salida" = "$MAL" ]
  rm "$d/cdr-enlace"
  revisar; [ "$salida" = "$OK" ]
}

@test "t9: con docker caído la comprobación de CDR/CEL falla dos veces y nunca da ok" {
  bloque="$(awk '/^# c2: tras las llamadas originadas/{en=1} /^modulos_cdr_cel=/{exit} en{print}' "$HUMO")"
  [ -n "$bloque" ]
  run bash -c 'set -euo pipefail
CONTENEDOR=prueba
ok()    { printf "ok %s\n" "$*"; }
falla() { printf "FALLA %s\n" "$*"; }
docker() { return 1; }
eval "$1"' _ "$bloque"
  [ "$status" -eq 0 ]
  [ "$output" = "FALLA no se pudo listar /var/log/asterisk
FALLA no se pudo revisar /var/log/asterisk" ]
  run grep -c "ls /var/log/asterisk/Master.csv" "$HUMO"
  [ "$output" -eq 0 ]
}
```

3. Registrar el rojo (abajo). Debe fallar exactamente t8 y t9; t1-t7 pasan.
4. En `infra/asterisk/tests/humo.sh`, reemplazar las líneas 156-158 (el comentario `# c2: tras las llamadas originadas
   no hay CDR ni CEL a archivo …` y las dos líneas de `docker exec … ls … && falla … || ok …`) por exactamente estas
   nueve líneas; la línea siguiente (`modulos_cdr_cel="$(rx 'module show like cdr_'; …)"`) queda igual:

```bash
# c2: tras las llamadas originadas no hay registros CDR ni CEL (Ley 21.719: números de origen). `make install` de
# Asterisk deja vacíos cdr-csv/, cdr-custom/ y cel-custom/: un directorio no es un registro, lo que haya dentro sí.
# El listado (nombres, tipos y tamaños; nunca contenido) queda en el log de la CI para diagnosticar un rojo.
if ! docker exec "$CONTENEDOR" ls -laR /var/log/asterisk | sed 's/^/diagnóstico \/var\/log\/asterisk: /'; then falla "no se pudo listar /var/log/asterisk"; fi
if registros_cdr_cel="$(docker exec "$CONTENEDOR" find /var/log/asterisk -mindepth 1 ! -type d \( -name Master.csv -o -name master.db -o -name '*.db' -o -path '/var/log/asterisk/cdr-*' -o -path '/var/log/asterisk/cel-*' \))"; then
  [[ -n "$registros_cdr_cel" ]] && falla "hay archivos CDR/CEL en /var/log/asterisk" || ok "sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas"
else
  falla "no se pudo revisar /var/log/asterisk"
fi
```

5. Hacer el commit (mensaje abajo) y después registrar el verde con el comando de abajo.

**Verificación**

Rojo (después de los pasos 1-2, antes del paso 4). Sale distinto de 0 **solo** con el rojo exacto: t1-t7 pasan y t8 y
t9 fallan cada una. Si falla otra o pasa t8 o t9, sale 0 y `--rojo` lo rechaza: parar y escribir `bloqueo.md`.
Después, correr `env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bats infra/asterisk/tests/humo-tuberias.bats`
(sin `verificar.sh`; sale distinto de 0, es lo esperado) y pegar su salida TAP literal en `reporte.md`: t8 debe fallar
en el caso de los tres directorios vacíos (`revisar; [ "$salida" = "$OK" ]` tras el `mkdir`), y t9 en la comparación
de `$output` (la línea vieja imprime `ok` con docker caído).

```bash
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r6 1 --rojo 'F=infra/asterisk/tests/humo-tuberias.bats; bats --filter "^t[1-7]:" "$F" || exit 0; for t in t8 t9; do bats --filter "^$t:" "$F" >/dev/null && exit 0; done; exit 1'
```

Verde (después del paso 4 y del commit):

```bash
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r6 1 'command -v shellcheck >/dev/null && shellcheck -S error infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-transcripcion.sh && bats infra/asterisk/tests/humo-tuberias.bats && bats infra/asterisk/tests/ && PATH=/usr/bin:/bin bats infra/asterisk/tests/ && test -z "$(git diff --name-only 5be05296 HEAD | grep -vxE "infra/asterisk/tests/(humo\.sh|humo-tuberias\.bats)")" && test "$(git diff --numstat 5be05296 HEAD -- infra/asterisk/tests/humo.sh | cut -f1,2)" = "$(printf "9\t3")" && test "$(git diff --numstat 5be05296 HEAD -- infra/asterisk/tests/humo-tuberias.bats | cut -f1,2)" = "$(printf "41\t12")" && test "$(git grep -c "ls /var/log/asterisk/Master.csv" HEAD -- infra/asterisk/tests/humo.sh | wc -l)" -eq 0'
```

Salida esperada: `exit=0`. Se admiten el `skip` de `ci-imagen.bats` c10 sin `actionlint` y los de tests que exigen
Docker cuando Docker no está accesible; cada `skip` se copia con su motivo en `reporte.md`. Cualquier otro `skip` es
bloqueo (crítica ronda 1, objeción 3).

**Commit:** `git -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 commit --only -m "ci(asterisk): la prueba de humo busca registros CDR/CEL y no los directorios vacíos que deja make install; lista /var/log/asterisk y falla si no puede revisarlo" -- infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-tuberias.bats`

## Tarea final — Escáneres, estado limpio y reporte

**Pasos**

1. Comprobar que no queda nada sin commitear fuera de `.superpowers/`.
2. Correr los dos escáneres.
3. Escribir `.superpowers/minimax/asterisk-endurecido-r6/reporte.md` (commit, salidas, cualquier desvío). No se
   commitea.

**Verificación**

```bash
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r6 final 'test -z "$(git status --porcelain -- . ":!.superpowers")"'
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r6 final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r6 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `exit=0` en los tres. Si un escáner sale distinto de 0 y algún hallazgo cae en `humo.sh` o
`humo-tuberias.bats`: `bloqueo.md` con la salida literal y parar. Si no: copiar la salida literal en `reporte.md` como
preexistente, fuera de alcance.

**Después del constructor (lo hace el arquitecto):** push de la rama (sin `--no-verify`) y
`verificar.sh asterisk-endurecido-r6 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha <HEAD empujado>'`,
con `GH_TOKEN` de la cuenta `muni-graneros`, en segundo plano y esperando su fin (el workflow compila Asterisk,
`timeout-minutes: 120`): nunca un bloque «inicio» sin «fin». Con `exit=0`, el arquitecto copia del log del paso
«Prueba de humo» las líneas `diagnóstico /var/log/asterisk: …` (confirman qué había en el directorio),
`ok   sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas` y `HUMO OK`, y las registra con `verificar.sh … final`
antes de `revisar`. Si sale distinto de 0, copia el paso, el listado de diagnóstico y las líneas `FALLA …` en
`bloqueo.md` y abre r7; no se corrige dentro de r6. Si el listado muestra un archivo real (no un directorio) que coincide,
la comprobación tiene razón y lo que se corrige en r7 es la imagen, nunca el criterio.

**Revisión:** Opus no ha revisado aún `humo.sh` (el script completo, no solo este bloque) ni `t8`/`t9`: la revisión
de r6 debe leer `humo.sh` entero y los tests nuevos con atención (falsos verdes en comprobaciones negadas, `set -e`
dentro de `if`, el `docker` falso de los tests).

## Fuera de alcance

- Las comprobaciones negadas con `pipefail` cuyo productor falla (`humo.sh:119, 122, 137, 141` y
  `humo-transcripcion.sh:138`): un productor caído da `ok`. Ya declarado en r5; sigue pendiente para otro slug.
- Quitar de la imagen los directorios vacíos `cdr-csv/`, `cdr-custom/`, `cel-custom/` (Dockerfile): no son registros y
  no hace falta; el criterio correcto es la ausencia de registros.
- El workflow `.github/workflows/asterisk-imagen.yml`, las plantillas, el Dockerfile y los demás tests.
- Correr la prueba de humo en local o en el laboratorio (prohibido cargar ese servidor, 2-dic).
- Fusionar esta rama: es solo de CI.

PLAN_LISTO
