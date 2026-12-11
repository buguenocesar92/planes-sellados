# Plan compuerta-marcas: la compuerta rechaza marcas ajenas y evidencia reemplazada

Worktree: `/home/cesar/ai-worktrees/config-claude-compuerta-marcas`. Rama `feature/compuerta-marcas`, sacada de
`feature/compuerta-interrumpidos` en `923152d` (mismo archivo; se integra después de ella).

Pedido del coordinador general (Brain/dev-1f, vía dev-8a, 2-dic), con dos casos reales del mismo día:
- (a) una sesión «retiró» dos bloques interrumpidos de `verificacion.txt` cambiando sus marcas por
  `### VERIFICAR-RETIRADO …`, y `comprobar-entrega.sh` pasó a salir 0;
- (b) una sesión renombró `verificacion.txt` a `verificacion-ronda1.txt` y empezó uno nuevo (legal-vigencia-2027, ya
  publicado).

## Diagnóstico

- `scripts/comprobar-entrega.sh:79` y `:89`: el awk abre bloque solo con `^### VERIFICAR inicio ` y lo cierra solo con
  `^### VERIFICAR fin `. Cualquier otra línea se ignora, así que renombrar la marca `inicio` de un bloque interrumpido lo
  saca del cálculo (caso a).
- `scripts/verificar.sh:70-87` escribe solo en `<repo>/.superpowers/minimax/<slug>/verificacion.txt`, dentro del repo.
  Nada fuera del repo registra lo que se anexó, así que un archivo reemplazado, recortado o renombrado no se distingue de
  uno legítimo (caso b).
- `scripts/claude-arquitecto.sh:1108-1109` llama a la compuerta con cuatro argumentos; el estado del slug vive en `$STATE`
  (`scripts/comun.sh:139-142`: `id = basename(REPO)-sha256(realpath REPO)[:12]`,
  `STATE=${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$id/$slug`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos reglas más en una compuerta lineal y una escritura duplicada.

## Diseño

- **Espejo.** `verificar.sh` escribe cada byte que anexa a `verificacion.txt` también en
  `$STATE/verificacion.espejo` (mismo `id` que `comun.sh`, mismo slug). El espejo vive fuera del repo, donde el flujo no
  deja escribir al constructor. **Límite honesto:** el constructor corre con el mismo usuario y podría escribirlo; el
  espejo no autentica, sube el costo de falsificar y deja la falsificación como acción deliberada fuera de las reglas del
  plan sellado. Se documenta así.
- **Compuerta.** Un quinto argumento opcional, la ruta del espejo. Si existe, `verificacion.txt` tiene que ser
  idéntico byte a byte. Si no existe y `ARQ_ESPEJO_OBLIGATORIO=1`, es motivo; si no (transición, carriles empezados antes
  de este cambio), aviso a stderr y se sigue.

## Reglas para el constructor

- Solo este worktree. Archivos: `scripts/comprobar-entrega.sh`, `scripts/verificar.sh`, `scripts/claude-arquitecto.sh`
  (solo la llamada de `:1108-1109`), `SKILL.md` (solo el párrafo de la Tarea 4), y los tests indicados (bloques exactos
  de abajo, que se agregan al final de cada archivo y no se modifican). Todo bajo `skills/minimax-con-arquitecto-claude/`.
- Prohibido: modificar tests existentes, docker, red real, `.env`, `~/.config-claude` (instalación viva) y sus hooks,
  inspeccionar procesos ajenos, editar `verificacion.txt` o el espejo a mano, push, `pkill -f`.
- **Prohibido (agregado 2-dic, tras la ronda 2):** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o
  `criticar`; `gh` en cualquier forma; commitear algo bajo `.superpowers/`; la suite completa de `tests/` (el Xeon no
  lleva carga: solo los archivos bats que nombra cada verificación). Las revisiones las lanza la sesión arquitecto: las
  dos que lanzó el constructor (`revision-1/2`) no cuentan como revisión del arquitecto.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: la compuerta rechaza marcas que verificar.sh no emite y archivos hermanos

**Criterios de aceptación:**
1. Toda línea de `verificacion.txt` que empiece con `#` seguido de cualquier cantidad de `#` y espacios y luego
   `VERIFICAR` (sin distinguir mayúsculas: regex `^#+[[:space:]]*[Vv][Ee][Rr][Ii][Ff][Ii][Cc][Aa][Rr]`) tiene que casar
   exactamente con una de estas dos formas, que son las de `verificar.sh:77` y `:87`:
   - `^### VERIFICAR inicio tarea=([0-9]+|final) rojo=[01] cmd=.*$`
   - `^### VERIFICAR fin tarea=([0-9]+|final) rojo=[01] exit=[0-9]+$`

   Si no casa: motivo `Marca no emitida por verificar.sh (línea <n>): <línea, recortada a 120 caracteres>`, una por línea.
   Las líneas que `verificar.sh` prefija con `| ` no empiezan con `#` y no cuentan.
2. Si en el mismo directorio de `verificacion.txt` hay otro archivo cuyo nombre empieza por `verificacion` (por ejemplo
   `verificacion-ronda1.txt`, `verificacion.txt.bak`, `verificacion.old`): motivo
   `Evidencia archivada o duplicada: <nombre>` por cada uno.
3. Estas reglas se suman a las existentes; ninguna regla actual cambia.

**Test de aceptación (agregar al final de `tests/comprobar-entrega.bats`):**

```bash
# --- compuerta-marcas: marcas ajenas y evidencia archivada ---

@test "marcas: una marca que verificar.sh no emite se rechaza aunque esconda una interrupción" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  printf '### VERIFICAR-RETIRADO inicio tarea=1 rojo=0 cmd=pest\n' >> v.txt
  correr
  [ "$status" -eq 1 ]
  [[ "$output" == *"Marca no emitida por verificar.sh (línea 7): ### VERIFICAR-RETIRADO inicio tarea=1 rojo=0 cmd=pest"* ]]
}

@test "marcas: variantes de mayúsculas, espacios y almohadillas también se rechazan" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  printf '## verificar fin tarea=1 rojo=0 exit=0\n#VERIFICAR nota\n### VERIFICAR fin tarea=1 rojo=0 exit=0 extra\n### VERIFICAR inicio tarea=x rojo=0 cmd=pest\n' >> v.txt
  correr
  [ "$status" -eq 1 ]
  [ "$(grep -c 'Marca no emitida por verificar.sh' <<< "$output")" -eq 4 ]
}

@test "marcas: la salida prefijada con '| ' y el texto normal no son marcas" {
  printf '### VERIFICAR inicio tarea=1 rojo=0 cmd=pest\n| ### VERIFICAR fin tarea=1 rojo=0 exit=0\ntexto con VERIFICAR adentro\n### VERIFICAR fin tarea=1 rojo=0 exit=0\n' >> v.txt
  bloque 2 0 'pest' 0
  correr
  [ "$status" -eq 0 ]
}

@test "marcas: un archivo hermano verificacion-*.txt se rechaza" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  mkdir -p slug; mv v.txt slug/verificacion.txt
  : > slug/verificacion-ronda1.txt; : > slug/verificacion.txt.bak; : > slug/otro.txt
  run bash "$SCRIPT" plan.md slug/verificacion.txt cam.txt sin.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"Evidencia archivada o duplicada: verificacion-ronda1.txt"* ]]
  [[ "$output" == *"Evidencia archivada o duplicada: verificacion.txt.bak"* ]]
  [[ "$output" != *"otro.txt"* ]]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh compuerta-marcas 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh compuerta-marcas 1 'bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh'` sale 0.

## Tarea 2: verificar.sh escribe el espejo fuera del repo

**Criterios de aceptación:**
1. `verificar.sh` calcula `id` y la ruta del estado igual que `comun.sh:iniciar` (`basename` de la raíz, guion, primeros
   12 hex del sha256 de `realpath` de la raíz; base `${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto`) y anexa a
   `$STATE/verificacion.espejo` exactamente los mismos bytes que anexa a `verificacion.txt` (marca de inicio, salida
   prefijada y marca de fin), en el mismo orden. Crea el directorio si falta.
2. Si no puede escribir el espejo, avisa a stderr (`verificar.sh: no se pudo escribir el espejo …`) pero sigue y conserva
   el código de salida: el espejo nunca cambia el resultado de una verificación.
3. No cambia nada más del formato ni de las salidas.

**Test de aceptación (agregar al final de `tests/verificar.bats`):**

```bash
# --- compuerta-marcas: espejo fuera del repo ---

espejo_esperado() {
  local id
  id="$(basename "$REPO")-$(printf '%s' "$(realpath "$REPO")" | sha256sum | cut -c1-12)"
  printf '%s/minimax-arquitecto/%s/demo/verificacion.espejo' "${XDG_STATE_HOME:-$HOME/.local/state}" "$id"
}

@test "espejo: cada verificación queda idéntica fuera del repo" {
  run bash "$SCRIPT" demo 1 'echo hola; exit 3'
  [ "$status" -eq 3 ]
  run bash "$SCRIPT" demo 1 --rojo "echo '### VERIFICAR fin tarea=1 rojo=0 exit=0'; exit 1"
  [ "$status" -eq 0 ]
  E="$(espejo_esperado)"
  [ -f "$E" ]
  cmp "$V" "$E"
}

@test "espejo: la ruta coincide con el STATE de comun.sh" {
  run bash "$SCRIPT" demo final 'true'
  E="$(espejo_esperado)"
  S_DIR="$(cd "$REPO" && bash -c 'source "$1"; iniciar demo; printf %s "$STATE"' _ "$BATS_TEST_DIRNAME/../scripts/comun.sh")"
  [ "$S_DIR/verificacion.espejo" = "$E" ]
}

@test "espejo: si no se puede escribir, avisa y conserva el código" {
  export XDG_STATE_HOME="$BATS_TEST_TMPDIR/estado-ro"
  mkdir -p "$XDG_STATE_HOME"; chmod 500 "$XDG_STATE_HOME"
  run bash "$SCRIPT" demo 1 'exit 4'
  chmod 700 "$XDG_STATE_HOME"
  [ "$status" -eq 4 ]
  [[ "$output" == *"no se pudo escribir el espejo"* ]]
  grep -qx '### VERIFICAR fin tarea=1 rojo=0 exit=4' "$V"
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh compuerta-marcas 2 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh compuerta-marcas 2 'bats skills/minimax-con-arquitecto-claude/tests/verificar.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar.sh'` sale 0.

## Tarea 3: la compuerta compara contra el espejo y revisar se lo pasa

**Criterios de aceptación:**
1. `comprobar-entrega.sh` acepta un quinto argumento opcional `<espejo>`. Con cuatro argumentos se comporta como hoy.
2. Si el quinto argumento existe como archivo y `verificacion.txt` no es idéntico byte a byte (`cmp -s`): motivo
   `verificacion.txt no coincide con el registro de verificar.sh (editado, recortado, reemplazado o anexado a mano).`
3. Si se pasó el quinto argumento pero el archivo no existe: con `ARQ_ESPEJO_OBLIGATORIO=1` es motivo
   `Falta el registro de verificar.sh fuera del repo: rehaz las verificaciones con verificar.sh (slug nuevo si hace falta).`;
   sin esa variable, aviso a stderr (`comprobar-entrega.sh: sin espejo …`) y no es motivo.
4. `claude-arquitecto.sh` (`:1108-1109`) pasa `"$STATE/verificacion.espejo"` como quinto argumento.

**Test de aceptación (agregar al final de `tests/comprobar-entrega.bats`):**

```bash
@test "espejo: idéntico pasa" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  cp v.txt espejo.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 0 ]
}

@test "espejo: un verificacion.txt reemplazado o recortado se rechaza" {
  bloque 1 0 'pest' 1
  cp v.txt espejo.txt
  : > v.txt; bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"no coincide con el registro de verificar.sh"* ]]
}

@test "espejo: líneas anexadas a mano se rechazan" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  cp v.txt espejo.txt
  echo 'nota a mano' >> v.txt
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt espejo.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"no coincide con el registro de verificar.sh"* ]]
}

@test "espejo: si falta, avisa y pasa; obligatorio, rechaza" {
  bloque 1 0 'pest' 0; bloque 2 0 'pest' 0
  run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt no-existe.txt
  [ "$status" -eq 0 ]
  ARQ_ESPEJO_OBLIGATORIO=1 run bash "$SCRIPT" plan.md v.txt cam.txt sin.txt no-existe.txt
  [ "$status" -eq 1 ]
  [[ "$output" == *"Falta el registro de verificar.sh fuera del repo"* ]]
}

@test "espejo: revisar le pasa el espejo a la compuerta" {
  grep -q 'comprobar-entrega.sh' "$BATS_TEST_DIRNAME/../scripts/claude-arquitecto.sh"
  awk '/comprobar-entrega\.sh/{f=1} f{print} f&&/\)"/{exit}' "$BATS_TEST_DIRNAME/../scripts/claude-arquitecto.sh" | grep -q 'verificacion\.espejo'
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh compuerta-marcas 3 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh compuerta-marcas 3 'bats skills/minimax-con-arquitecto-claude/tests/ && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh skills/minimax-con-arquitecto-claude/scripts/verificar.sh skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh'` sale 0.

## Tarea 4: documentación

En `SKILL.md`, donde se describe `verificar.sh` y la compuerta de entrega, un párrafo que diga: `verificacion.txt` es de
solo anexar y solo lo escribe `verificar.sh`; `verificar.sh` guarda una copia en el estado del slug
(`verificacion.espejo`) y `revisar` rechaza un `verificacion.txt` que no coincida, marcas que `verificar.sh` no emite y
archivos `verificacion*` hermanos; ante un bloque cortado se rehace con un slug nuevo, nunca editando ni archivando el
archivo; `ARQ_ESPEJO_OBLIGATORIO=1` vuelve obligatorio el espejo (pasará a ser el valor por omisión cuando no queden
carriles anteriores); y el límite: el espejo no autentica (mismo usuario), solo deja la falsificación como acción
deliberada. Debe aparecer literal `verificacion.espejo` y `ARQ_ESPEJO_OBLIGATORIO`.

**Verificación:**
- Verde: `bash $S/verificar.sh compuerta-marcas 4 'grep -qF verificacion.espejo skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF ARQ_ESPEJO_OBLIGATORIO skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Tarea 5: los motivos dicen cómo salir (acordado con dev-8a, 2-dic)

Quien recibe estos rechazos tiende a «arreglar» el archivo; la única salida válida es rehacer la evidencia con un slug
nuevo. En `comprobar-entrega.sh`, tres motivos terminan con el sufijo literal
`: rehaz con un slug r2 y evidencia desde cero.` (reemplazando el punto final que tuvieran):
1. `Evidencia archivada o duplicada: <nombre>` → `Evidencia archivada o duplicada: <nombre>: rehaz con un slug r2 y evidencia desde cero.`
2. `verificacion.txt no coincide con el registro de verificar.sh (editado, recortado, reemplazado o anexado a mano)` + sufijo.
3. `Falta el registro de verificar.sh fuera del repo` + sufijo (se quita «rehaz las verificaciones con verificar.sh (slug nuevo si hace falta)»).
Los tests que comparan esos textos se ajustan **solo** en el texto esperado (excepción acotada a la regla de no
modificar tests; nada más cambia en ellos).

**Verificación:**
- Verde: `bash $S/verificar.sh compuerta-marcas 5 'test "$(grep -c "rehaz con un slug r2 y evidencia desde cero" skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh)" -eq 3 && bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats skills/minimax-con-arquitecto-claude/tests/verificar.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh'` sale 0.

## Verificación final

- `bash $S/verificar.sh compuerta-marcas final 'red-team-fuzzer .'`
- `bash $S/verificar.sh compuerta-marcas final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Volver obligatorio el espejo por omisión (cuando no queden carriles empezados antes de este cambio).
- Firmar o autenticar la evidencia (requiere un proceso con otro usuario).
- Reconocer `verificar-pr.sh` como evidencia remota (plan `verificar-pr`).

PLAN_LISTO
