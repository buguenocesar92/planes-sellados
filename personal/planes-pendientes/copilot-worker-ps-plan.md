# Plan: `copilot-worker` pasa el prompt por stdin, no por argv

## Reglas generales

- **Worktree nuevo**: `/home/cesar/Dev/worktrees/copilot-worker-ps`, rama `fix/copilot-worker-prompt-stdin`, creada desde `fix/copilot-review-lista-blanca` DESPUÉS de que esa rama se apruebe. Se crea en la Tarea 0, de `~/Dev/scripts`. No se trabaja en `~/Dev/scripts` directamente ni en `/home/cesar/Dev/worktrees/copilot-review-fix`.
- **Prohibido**: push, merge, `git stash`, `reset --hard`, `--no-verify`. No se toca `/usr/local/bin`: reinstalar la copia es del coordinador, después de aprobar.
- **Hooks**: si un hook rechaza el commit por el nombre de la rama, se detiene y se informa. No se evade.
- **Commit por tarea**: `git add -- <rutas> && git commit --only -m "<mensaje>" -- <rutas>`. Mensaje en español, sin atribución a IA.
- **Dónde correr**: todo desde `/home/cesar/Dev/worktrees/copilot-worker-ps`. Los tests no usan red: `preparar_entorno` pone un `gh` falso en `PATH`.
- **Verificación**: `mkdir -p .superpowers/minimax/copilot-worker-ps`. Cada comando termina en `2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt`. Ese directorio no se commitea.
- **Estilo bats**: `load copilot-ayudante`, `bats_require_minimum_version 1.5.0`, `setup()` con `preparar_entorno` y `crear_repo`, `run --separate-stderr` cuando se necesita `$stderr`.
- **Ningún comando de este plan llama a Copilot real**, salvo la sonda de la Tarea 0, que necesita OK explícito de César.

## Diagnóstico

### El defecto

`/home/cesar/Dev/worktrees/copilot-review-fix/copilot-worker` arma el prompt completo en la variable `PROMPT` (líneas 65-75) y lo pasa como argumento:

```
101:  exec gh copilot -- --model "$MODEL" -p "$PROMPT" --output-format json \
102:    </dev/null >"$WORKDIR/salida.jsonl" 2>"$WORKDIR/stderr"
```

- El argv de un proceso es legible por cualquier usuario local en `/proc/<pid>/cmdline` y en `ps`, mientras corre.
- `copilot-review` mete el diff en ese prompt. Lo envía al worker por stdin (`copilot-review:252`), pero el worker lo vuelve a poner en argv.
- El stdin del worker no tiene fuga. Solo el `-p "$PROMPT"` de la línea 101 la tiene.
- `gh copilot -- ...` hace exec del binario `copilot` con el mismo argv, así que el prompt queda visible en dos procesos.
- La copia instalada `/usr/local/bin/copilot-worker` es idéntica a la de la rama (comprobado con `diff`).

### Qué admite la CLI instalada

`copilot` 1.0.104 en `~/.local/bin/copilot`, `gh` 2.103.0. Solo se ejecutó `--help`.

| Mecanismo | Evidencia | Estado |
|---|---|---|
| `-p, --prompt <text>` | `copilot -p --help` responde "a value is required for '--prompt <text>'". `-p` exige valor y no tiene documentada ninguna forma `-p -` ni `@archivo`. | Solo argv |
| stdin | Solo hay una mención, en `--fleet`: "combine with -i, -p, or piped stdin". Sugiere que la CLI lee stdin cuando no es tty, pero no está documentado cómo se combina con `-p`. | Probable, sin confirmar |
| `--attachment <path>` | "Attach a file (image or native document) to the initial prompt; only valid in non-interactive mode". Es un archivo adjunto, no un prompt. No está claro que acepte texto plano. | Incierto |
| `-p @archivo`, `--prompt-file` | No existen en el `--help`. | No |
| Leer archivos con herramientas | Hoy el worker no pasa `--allow-*`. Dar una herramienta de lectura es otro diseño, con superficie de inyección propia. | Fallback C |
| Variable de entorno con el prompt | No hay ninguna documentada. | No |

Se intentó buscar en las cadenas del binario (198 MB, no se puede ejecutar para esto) el manejo de stdin. No dio nada: o no está en texto plano o la búsqueda es inviable. Por eso la compatibilidad real de stdin con `-p` queda como una sonda manual (Tarea 0), no como una suposición.

### Decisión

1. **Primaria: stdin.** El worker escribe el prompt a un archivo temporal 0600 fuera del cwd de Copilot, lo redirige a stdin de `gh copilot` y pasa a `-p` solo una instrucción fija y corta, sin datos. Ese archivo se borra con `trap` en `EXIT`.
2. **Si la sonda dice que stdin se ignora con `-p`**: variante B, `--attachment <archivo>` con la misma instrucción corta.
3. **Si ninguna funciona**: variante C, en el apartado "Si la sonda falla".

`hidepid=2` en `/proc` es del sistema y queda fuera de alcance. Se recomienda como defensa en profundidad, pero no sustituye el arreglo.

### Efectos secundarios a controlar

- El `trap` hoy se fija en la línea 84, después de pedir el token. El archivo temporal debe quedar cubierto desde que se crea.
- El archivo no va dentro de `$WORKDIR`. `COPILOT_CONTEXT_DIR` se copia ahí con `cp -a` (línea 91) y podría pisarlo. Además `$WORKDIR` es el cwd que Copilot puede leer.
- `umask 077` (línea 14) ya hace que `mktemp` y `printf >` creen con 0600. Se verifica con test igualmente.
- Si el worker se invoca como `copilot-worker "<instrucción>"` (uso 2 de la cabecera), esa instrucción seguirá en el argv del propio worker. Eso lo decide el llamador y queda documentado en la cabecera. Los llamadores con datos (`copilot-review`) ya usan stdin.
- Si la CLI ignorara stdin y el worker no lo notara, Copilot recibiría un prompt vacío. Por eso la sonda es obligatoria y el smoke final (Tarea 2) es manual.

## Tarea 0: worktree, base verde y sonda

1. Crear el worktree y la rama:
   ```
   git -C ~/Dev/scripts worktree add -b fix/copilot-worker-prompt-stdin /home/cesar/Dev/worktrees/copilot-worker-ps fix/copilot-review-lista-blanca
   cd /home/cesar/Dev/worktrees/copilot-worker-ps && mkdir -p .superpowers/minimax/copilot-worker-ps
   ```
2. Base verde:
   ```
   bats tests/copilot-worker.bats tests/copilot-review.bats 2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt
   ```
3. **Sonda manual (requiere OK de César; consume una petición).** La corre el coordinador, no el constructor. Va en un directorio que no sea repo municipal y con la cuenta personal:
   ```
   cd ~/Dev/personal/<repo-de-prueba>
   T="$(gh auth token --user buguenocesar92)"
   printf 'La palabra clave es MANZANA-42. Responde solo con la palabra clave.\n' > "$(mktemp)" # archivo 0600
   printf '...mismo texto...' | GH_TOKEN="$T" COPILOT_GITHUB_TOKEN="$T" gh copilot -- --model auto -p 'Las instrucciones llegan por la entrada estándar; síguelas.' --output-format json
   ```
   - Si la respuesta final contiene `MANZANA-42`: stdin funciona con `-p`. Se sigue con la Tarea 1.
   - Si no: repetir con `--attachment <archivo>` y la misma instrucción. Si funciona, se aplica la variante B.
   - Si ninguna funciona: variante C.
   - Registrar el resultado en `verificacion.txt`.

Sin commit.

## Tarea 1: prompt por stdin en `copilot-worker`

Archivos: `tests/copilot-ayudante.bash`, `tests/copilot-worker.bats`, `copilot-worker`.

### 1a. Stub de `gh` (`tests/copilot-ayudante.bash`)

En `preparar_entorno`, exportar dos variables junto a `STUB_PROMPT` (línea 13):

```bash
  export STUB_ARGV="$BATS_TEST_TMPDIR/argv.txt"
  export STUB_STDIN="$BATS_TEST_TMPDIR/stdin.txt"
```

Reemplazar la rama `"copilot --")` del stub (líneas 30-34):

```bash
  "copilot --")
    # argv real del proceso (lo que vería `ps`), una entrada por línea.
    tr '\0' '\n' </proc/$$/cmdline >"$STUB_ARGV"
    # De dónde viene stdin y con qué permisos (archivo temporal 0600 del worker).
    echo "$(readlink /proc/$$/fd/0) $(stat -L -c %a /proc/$$/fd/0)" >"$STUB_LOG.stdin"
    cat >"$STUB_STDIN"
    cp "$STUB_STDIN" "$STUB_PROMPT"
    if [[ ! -s "$STUB_STDIN" ]]; then   # compatibilidad: prompt por -p (versión anterior)
      prev=""
      for a in "$@"; do [[ "$prev" == "-p" ]] && printf '%s' "$a" >"$STUB_PROMPT"; prev="$a"; done
    fi
    echo "$PWD" >"$STUB_LOG.workdir"
    [[ "${STUB_COPILOT_RC:-0}" == 0 ]] || { echo "Error: no Copilot access (403)" >&2; exit "$STUB_COPILOT_RC"; }
```

El resto de la rama (JSON simulado) no cambia. Con esto `copilot-review.bats` sigue leyendo `$STUB_PROMPT` sin tocarse, venga el prompt por stdin o por argv.

### 1b. Tests (añadir al final de `tests/copilot-worker.bats`)

```bash
@test "el prompt viaja por stdin: su contenido no aparece en el argv real de gh copilot" {
  cd "$MUNI"
  printf 'LINEA1 CANARIO-ARGV-777\n+diff "comillas" $x `cmd`\n' >"$BATS_TEST_TMPDIR/p.txt"
  run "$WORKER" <"$BATS_TEST_TMPDIR/p.txt"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q 'CANARIO-ARGV-777' "$STUB_STDIN"
  run ! grep -q 'CANARIO-ARGV-777' "$STUB_ARGV"
  run ! grep -q 'comillas' "$STUB_ARGV"
  grep -qx -- '-p' "$STUB_ARGV"
  [ "$(wc -c <"$STUB_ARGV")" -lt 1000 ]
}

@test "el prompt llega íntegro por stdin: saltos de línea, comillas, \$ y backticks intactos" {
  cd "$MUNI"
  printf 'a "b" $x `c` \\n\n\ttab\n\nfin\n' >"$BATS_TEST_TMPDIR/p.txt"
  run "$WORKER" <"$BATS_TEST_TMPDIR/p.txt"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  diff "$BATS_TEST_TMPDIR/p.txt" "$STUB_STDIN"
}

@test "argumento + contexto por stdin: ninguno de los dos datos de contexto va al argv" {
  cd "$MUNI"
  run "$WORKER" "Analiza esto" <<<"CANARIO-CTX-555"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q -- '--- CONTEXTO A ANALIZAR ---' "$STUB_STDIN"
  grep -q 'CANARIO-CTX-555' "$STUB_STDIN"
  grep -q 'Analiza esto' "$STUB_STDIN"
  run ! grep -q 'CANARIO-CTX-555' "$STUB_ARGV"
  run ! grep -q 'Analiza esto' "$STUB_ARGV"
}

@test "archivo temporal del prompt: 0600, fuera del cwd de Copilot y borrado al salir" {
  cd "$MUNI"
  export TMPDIR="$BATS_TEST_TMPDIR/tmp"; mkdir -p "$TMPDIR"
  mkdir -p "$BATS_TEST_TMPDIR/ctx"; echo dato >"$BATS_TEST_TMPDIR/ctx/nota.txt"
  COPILOT_CONTEXT_DIR="$BATS_TEST_TMPDIR/ctx" run "$WORKER" <<<"hola"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  read -r ruta perm <"$STUB_LOG.stdin"
  [ "$perm" = 600 ]
  [[ "$ruta" == "$TMPDIR"/* ]]
  wd="$(cat "$STUB_LOG.workdir")"
  [[ "$ruta" != "$wd"/* ]]
  [ ! -e "$ruta" ]
  [ -z "$(ls -A "$TMPDIR")" ]
}

@test "si Copilot falla, tampoco queda archivo de prompt ni workdir en TMPDIR" {
  cd "$MUNI"
  export TMPDIR="$BATS_TEST_TMPDIR/tmp"; mkdir -p "$TMPDIR"
  STUB_COPILOT_RC=1 run "$WORKER" <<<"CANARIO-FALLA-1"
  [ "$status" -eq 3 ]
  [ -z "$(ls -A "$TMPDIR")" ]
  [[ "$output" != *"CANARIO-FALLA-1"* ]]
}

@test "sin entidad (exit 3) no se escribe ningún archivo de prompt" {
  crear_repo "$BATS_TEST_TMPDIR/otro"; cd "$BATS_TEST_TMPDIR/otro"
  export TMPDIR="$BATS_TEST_TMPDIR/tmp"; mkdir -p "$TMPDIR"
  run "$WORKER" <<<"CANARIO-SIN-ENTIDAD"
  [ "$status" -eq 3 ]
  [ -z "$(ls -A "$TMPDIR")" ]
}
```

### 1c. Rojo esperado

```
bats tests/copilot-worker.bats 2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt
```

Con el worker sin cambiar:

- Fallan los tests 1, 2, 3 y 4 del bloque nuevo.
  - Test 1: `CANARIO-ARGV-777` aparece en `$STUB_ARGV` y `$STUB_STDIN` queda vacío.
  - Test 2: `diff` contra un stdin vacío.
  - Test 3: `CANARIO-CTX-555` aparece en el argv.
  - Test 4: `read` da perm vacío, porque el stdin es `/dev/null`.
- El test 5 ("si Copilot falla...") puede pasar ya: hoy no se crea archivo alguno, y su valor es de regresión.
- El test 6 ("sin entidad") pasa ya y funciona igual como guardia de regresión: el archivo no se crea antes de validar la entidad.
- Los tests existentes siguen verdes gracias a la compatibilidad del stub.

Guardar la salida roja en `verificacion.txt`.

### 1d. Cambio exacto en `copilot-worker`

1. **Cabecera (línea 6-8).** Añadir tras la línea 8:
   ```
   # El prompt NUNCA va en el argv de gh copilot (visible en ps y /proc/<pid>/cmdline): se escribe a un
   # archivo 0600 temporal y entra por stdin; en -p solo va una instrucción fija sin datos. Ojo: el
   # argumento "<instrucción>" de este mismo script sí queda en SU argv; los datos deben ir por stdin.
   ```
2. **Constante** junto a `MODEL` (línea 22):
   ```bash
   INSTRUCCION_FIJA="Las instrucciones y el material completo llegan por la entrada estándar. Síguelos tal cual."
   ```
3. **Reemplazar las líneas 82-84.** El trap debe quedar fijado antes de crear cualquier archivo, con las variables inicializadas por `set -u`:
   ```bash
   # 4. Directorio de trabajo privado (0700) y efímero + archivo del prompt (0600) fuera de él: el cwd
   #    de Copilot y la copia de COPILOT_CONTEXT_DIR no deben poder ver ni pisar el prompt.
   WORKDIR="" ENTRADA=""
   trap 'rm -rf -- "$WORKDIR" "$ENTRADA"' EXIT
   WORKDIR="$(mktemp -d "${TMPDIR:-/tmp}/copilot-worker.XXXXXX")"
   ENTRADA="$(mktemp "${TMPDIR:-/tmp}/copilot-worker-prompt.XXXXXX")"
   printf '%s\n' "$PROMPT" >"$ENTRADA"
   unset PROMPT INPUT
   ```
   `printf` y `>` son internos de bash: el prompt no pasa por ningún argv.
4. **Reemplazar las líneas 101-102:**
   ```bash
     exec gh copilot -- --model "$MODEL" -p "$INSTRUCCION_FIJA" --output-format json \
       <"$ENTRADA" >"$WORKDIR/salida.jsonl" 2>"$WORKDIR/stderr"
   ```
5. Nada más cambia: el resto (token, extracción del JSON, redacción de tokens en stderr) queda igual. Como `copilot-review` ya envía por stdin al worker, no requiere cambios.

### 1e. Verificación

```
bats tests/copilot-worker.bats tests/copilot-review.bats 2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt
shellcheck copilot-worker tests/copilot-ayudante.bash 2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt
bash -n copilot-worker 2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt
git diff main...HEAD -- copilot-worker 2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt   # solo 1d
```

Todo verde; los 6 tests nuevos pasan.

### 1f. Commit

```
git add -- copilot-worker tests/copilot-worker.bats tests/copilot-ayudante.bash
git commit --only -m "copilot-worker: el prompt va por stdin desde un archivo 0600 y no en el argv de gh copilot" -- copilot-worker tests/copilot-worker.bats tests/copilot-ayudante.bash
```

## Tarea 2: verificación integral y smoke final

1. Suite completa de la rama:
   ```
   bats tests/ 2>&1 | tee -a .superpowers/minimax/copilot-worker-ps/verificacion.txt
   ```
2. Comprobar con un proceso real que el argv no contiene datos. Se usa un `gh` falso que duerme y un lector de `/proc`, sin red:
   ```
   B=$(mktemp -d); printf '#!/usr/bin/env bash\ncase "$1 ${2:-}" in "auth token") echo t;; "copilot --") tr "\\0" " " </proc/$$/cmdline >"$B/cmd"; cat >/dev/null; echo "{\"type\":\"assistant.message\",\"data\":{\"content\":\"ok\"}}";; esac\n' >"$B/gh"; chmod +x "$B/gh"
   cd ~/Dev/personal/<repo> && echo CANARIO-PS | PATH="$B:$PATH" COPILOT_DEV_RAIZ=$HOME/Dev copilot-worker; grep -c CANARIO-PS "$B/cmd"   # esperado: 0
   ```
   Se ejecuta con la copia de la rama, no con la instalada, y se limpia `$B` al final.
3. **Smoke real (manual, lo hace el coordinador tras aprobar; consume una petición).** Reinstalar `copilot-worker` en `/usr/local/bin` y correr `echo "Responde solo OK" | copilot-worker` en un repo personal. Mientras corre, confirmar con `ps -ef | grep copilot` que el prompt no se ve. Después, `COPILOT_BIN_DIR=/usr/local/bin bats tests/copilot-*.bats` para validar la copia instalada.
4. Sin commit si no hay cambios.

## Si la sonda falla

### Variante B: `--attachment`

Solo si stdin se ignora con `-p`, pero un adjunto de texto sí funciona.

- **Worker**: el mismo `ENTRADA` 0600 se pasa con `--attachment "$ENTRADA"`, sin la redirección `<"$ENTRADA"` (se vuelve a `</dev/null`). El argv contiene solo la ruta del archivo y la instrucción fija, que debe decir "sigue el archivo adjunto".
- **Tests**: el stub lee el valor tras `--attachment` y copia ese archivo a `$STUB_STDIN`. Se mantienen los 6 tests, con la misma comprobación de "el contenido no está en el argv". El test de permisos 0600 se hace sobre el archivo adjunto.
- **Atención**: el archivo debe seguir fuera de `$WORKDIR`. Si Copilot exige que el adjunto esté dentro del cwd o de un `--add-dir`, no se amplía el acceso: se pasa a la variante C.

### Variante C: ni stdin ni adjunto

No se puede ocultar el prompt del argv con esta CLI. No se inventa un arreglo parcial. Se entrega esto:

1. **Documentar** en la cabecera del worker que el prompt es visible en `ps` mientras corre, y la causa (la CLI solo acepta `-p <text>`).
2. **Mitigación de sistema (fuera de alcance de este plan, para el administrador)**: montar `/proc` con `hidepid=2` y `gid` de un grupo de confianza. Es la única defensa real si el prompt debe ir por argv.
3. **Mitigación de diseño posible, con riesgo propio (requiere otro plan y revisión de seguridad)**: reducir el prompt a una referencia a archivos dentro de `COPILOT_CONTEXT_DIR`, que Copilot lee con una herramienta de lectura acotada (`--allow-tool` de lectura solamente, `--available-tools`, `--deny-tool` para shell y escritura, cwd en el workdir privado). Hay que evaluar que un diff con instrucciones inyectadas ahora puede intentar leer otros archivos del snapshot, y que el diff seguiría pasando por ese directorio en vez de por argv. Se descarta en este plan: exige habilitar herramientas hoy deshabilitadas, lo que aumenta la superficie de ataque a cambio de una fuga local que es de menor gravedad que una inyección con herramientas.

Decisión sobre C: **no se implementa**. Se documenta y se escala a César junto con la recomendación de `hidepid=2`.

## Fuera de alcance

- `hidepid=2` y cualquier cambio de configuración del sistema.
- Reinstalar `/usr/local/bin/copilot-worker` (lo hace el coordinador tras aprobar).
- Cambiar la política de cuentas por entidad, la extracción del JSON o `copilot-review` (ya usa stdin hacia el worker).
- El argumento `"<instrucción>"` del propio worker (uso 2 de la cabecera): queda en su argv por decisión del llamador. Se documenta, no se cambia.
- Habilitar herramientas de Copilot (`--allow-tool`, `--allow-all-tools`) o acceso a archivos.
- Manejo extra de señales (`INT`/`TERM`) más allá del `trap` en `EXIT`: bash ya ejecuta el trap de `EXIT` en esas señales.
- Otros scripts que llamen a `gh copilot` con el prompt en argv: el `grep` actual no encontró más que `copilot-worker` y `copilot-review`.

PLAN_LISTO
