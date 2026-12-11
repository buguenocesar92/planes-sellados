# Plan M9: fallos silenciosos de los detectores (versión 2, corrige la revisión 1)

No modifiqué ningún archivo. La revisión 1 es la única que hay y ningún ítem viene marcado [REPETIDO]. Tiene un solo punto pendiente: en `verificacion.txt` la salida de H1, H2 y los barridos quedó filtrada o recortada, y en "H2 git" faltan las dos líneas `exit=`. Las Tareas 1 a 5 y la Tarea final ya están cumplidas y la revisión las aprobó, así que se conservan sin cambios. Para ese punto agrego la **Tarea 6**: un script fijo que se corre una sola vez y sin filtros, y comandos `awk` que comprueban el resultado.

## Reglas generales (valen para todas las tareas)

- **Directorio de trabajo:** `/home/cesar/Dev/worktrees/rg-m9`, rama `feature/rg-m9`. Las rutas son relativas a esa raíz.
- **`HEAD_INICIAL`:** `34ef1039a160b51c33886978958dc909a3a2c3c3` (está en la línea 1 de `verificacion.txt`).
- **Variable `V`:** `V=.superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt`.
- **Prohibido:** `git push`, `merge`, `stash`, `reset --hard`, `checkout --`, `restore` y editar a mano `verificacion.txt` (solo se le agrega con `tee -a`). No toques `api-exports/`: después de cada tarea, `git status --short -- api-exports` tiene que salir vacío.
- **Commits:** uno por tarea, con `git commit --only -m "..." -- <rutas>`. Mensaje en español y sin ninguna atribución a IA.
- **Suite:** `python3 -m unittest discover -s tests -p 'test_*.py'`.
- **Alcance de edición:** nada fuera de las rutas que lista cada tarea.

## Diagnóstico

### Estado del repo (verificado)

Commits en `feature/rg-m9`:
- `70a800f`: Tarea 2.
- `2b47178`: Tarea 3.
- `d1c7495`: Tarea 4.
- `1c5fb5e`: Tarea 5.
- `5ba6a04`: artefactos.
- La Tarea 1 está en un commit anterior a esos.

Según la revisión 1, la suite pasó de 269 a 290 tests, todo OK, con skipped=1 igual que en la línea base.

### Problema pendiente (revisión 1, punto 1): `verificacion.txt` no muestra salida cruda

- **`verificacion.txt:495-498` (H1):** la salida pasó por un filtro de Python. Aparece `{'ALTO': 0, 'MEDIO': 0, 'BAJO': 1} [...]` (un dict de Python, no JSON) y no está el JSON completo.
- **`verificacion.txt:499-519` (H2 sin git):** cada JSON empieza en `  "no_analizados": [`, así que la parte de arriba se cortó (`tail`).
- **`verificacion.txt:520-548` (H2 git):** se cortó igual, y además **faltan las dos líneas `exit=`**. Sin ellas no se puede comprobar el criterio "Exit 0 en todos; nunca 2 ni traceback".
- **`verificacion.txt:574-602` (barridos):** solo está la cola de cada salida. Falta el principio del `red-team-fuzzer`, y el del detector no tiene encabezado.

La causa es que quien implementó agregó pipes (`| tail`, `| python3 -c ...`) o recortes entre el comando y `tee`. La Tarea 6 lo evita: todos los comandos van dentro de un script fijo que se ejecuta con una sola tubería `2>&1 | tee -a "$V"`, sin nada más.

### Hallazgos originales (ya resueltos; se dejan como referencia)

- **H1 (ALTO), semgrep:**
  - **Antes:** `analizar_semgrep` descartaba los `errors[]` de nivel `warn` (Timeout, PartialParsing) y no leía `paths.skipped`, así que un `eval` en un archivo que llegaba a Timeout terminaba en "0 ALTO, exit 0" sin aviso.
  - **Ahora:** `_fallos_semgrep` los manda a `no_analizados` y se pasa `--max-target-bytes=MAX_BYTES`.
- **H2 (MEDIO), directorios ilegibles:**
  - **Antes:** `os.walk` no tenía `onerror` y `p.is_file()` lanzaba `PermissionError`. Además, los avisos de `git ls-files --others` se ignoraban.
  - **Ahora:** `_dirs_ilegibles_git`, `_motivo_dir_ilegible`, `onerror` y un `try/except OSError`.
- **H3 (MEDIO), texto final:**
  - **Antes:** con archivos sin analizar, el texto decía "Arquitectura limpia".
  - **Ahora:** dice "Sin hallazgos en lo analizado; N archivo(s) sin analizar", y el exit no cambia.
- **H4 (BAJO), catálogo:**
  - **Antes:** si `REFACTORING_GURU_CATALOG` no servía, no pasaba nada visible.
  - **Ahora:** hay un aviso en stderr y el exit no cambia.
- **Hueco de test:** `_verificar_version_git()` no tenía test que detectara si se borraba su llamada. Ahora lo cubre la Tarea 1.

---

## Tarea 1: tests de la verificación de versión de git (solo tests) — CUMPLIDA, no rehacer

**Rutas:** `tests/test_detectores_fallos_silenciosos.py` (creado).

**Lo que se hizo:**
- Se creó el archivo con el encabezado y los imports: `BaseRepoTemporal`, `MAX_BYTES`, `PRINCIPAL`, `PY_SEIS_PARAMETROS`, `PY_SINTAXIS_VIEJA`, `SECUNDARIO` y `cargar_modulo`, todos desde `test_detectores_seguridad`.
- Se agregaron `GIT_FALSO_VIEJO`, `escribir_ejecutable` y `es_root`.
- Se agregó la clase `TestVersionGitSeVerificaAntesDeUsarGit`, con tres tests:
  - `test_unitario_principal_raiz_git`
  - `test_unitario_secundario_archivos_git`
  - `test_cli_rechaza_git_viejo_con_exit_2`

  Los unitarios usan un `subprocess.run` simulado que responde `git version 2.30.0` y lanza `AssertionError` ante cualquier otro comando git. El de CLI usa un `git` falso puesto primero en `PATH` y espera exit 2 con "git demasiado antiguo".
- Mutación sobre una copia (se quitó `\n    _verificar_version_git()\n` de los dos detectores): fallaron los 3 tests. Está registrado en `$V`.

**Criterios (ya cumplidos):**
- Pasan los 3 tests.
- La mutación hace fallar los 3.
- No hubo cambios de código.

---

## Tarea 2: catálogo explícito fallido avisa en stderr (H4) — CUMPLIDA (`70a800f`), no rehacer

**Rutas:** `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_fallos_silenciosos.py`.

**Lo que se hizo:**
- `cargar_catalogo` recorre candidatas `(ruta, explicita)`.
- Si la candidata explícita (`REFACTORING_GURU_CATALOG`) falla, imprime en stderr:
  `<prefijo>: aviso: REFACTORING_GURU_CATALOG=<ruta>: <motivo>; se usa el siguiente catálogo disponible (o el embebido)`
- Los motivos posibles son:
  - `no existe o no es un archivo`
  - `no se pudo leer (<Excepción>)`
  - `no tiene un objeto 'patrones'`
- El exit no cambia.
- Los tests están en la clase `TestCatalogoExplicitoFallido`: `test_no_existe`, `test_json_corrupto`, `test_sin_patrones`, `test_catalogo_valido_no_avisa` y `test_sin_variable_no_avisa`.

**Criterios (ya cumplidos):**
- Los 5 tests pasan.
- La función es idéntica en los dos detectores, salvo el prefijo.
- Los encabezados documentan el aviso.

---

## Tarea 3: directorios ilegibles y archivos inaccesibles en `no_analizados` (H2) — CUMPLIDA (`2b47178`), no rehacer

**Rutas:** `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_fallos_silenciosos.py`.

**Lo que se hizo:**
- `import errno` en los dos detectores.
- Un bloque idéntico en ambos: `_ERRNO_POR_TEXTO`, `RE_DIR_ILEGIBLE_GIT = re.compile(r"^warning: could not open directory '(.+)': (.+)$")`, `_motivo_dir_ilegible(codigo)` y `_dirs_ilegibles_git(stderr)`.
- `os.walk(..., onerror=lambda e: _no_analizado(Path(e.filename or objetivo), _motivo_dir_ilegible(e.errno)))`.
- `is_file()` protegido con `try/except OSError`, con el motivo `no se pudo leer (<Excepción>)`.
- Se lee el stderr de cada `git ls-files --others`. En PD se resuelve contra `top_dir` (`pattern-detector.py:1363-1365`).
- Tests en dos clases:
  - `TestParidadDirectoriosIlegibles`: 1 test.
  - `TestDirectoriosIlegibles`: 3 tests, que son sin git, git con un directorio no rastreado y git con un archivo rastreado dentro de un directorio ilegible.

**Criterios (ya cumplidos):**
- Los 4 tests pasan.
- El exit es 0 o 1, nunca 2 ni un traceback.
- El código auxiliar es idéntico en los dos detectores.

---

## Tarea 4: lo que semgrep no pudo analizar va a `no_analizados` (H1) — CUMPLIDA (`d1c7495`), no rehacer

**Rutas:** `universal-pattern-detector`, `pattern-detector.py` (solo `_no_analizado`), `tests/test_detectores_fallos_silenciosos.py`.

**Lo que se hizo:**
- `_no_analizado` agrupa por archivo y une los motivos con `"; "`. Es igual en los dos detectores.
- En UPD:
  - `SEMGREP_SALTOS_IRRELEVANTES = {"wrong_language", "irrelevant_rule"}`.
  - `_ruta_semgrep(ruta, raiz)`.
  - `_fallos_semgrep(data, raiz) -> (fallos, avisos)`: lee `errors[]` de nivel distinto de `error`, con `type` como str o como `[str, spans]` y la ruta desde `path` o `spans[0].file`. Lee `paths.skipped` si viene.
- En `analizar_semgrep`:
  - `f"--max-target-bytes={MAX_BYTES}"` en `cmd`.
  - Los fallos van a `_no_analizado`.
  - Los avisos sin ruta se imprimen como `universal-pattern-detector: aviso: <texto>` en stderr.
  - Un error de nivel `error` sigue dando exit 2.
- Tests:
  - `TestAyudantesSemgrepYParidad`: 2 tests.
  - `TestSemgrepNoAnalizadoSeDeclara`: 4 tests, con `semgrep` falso.
  - `TestSemgrepRealPartialParsing`: 1 test, que se salta si no hay semgrep.

**Criterios (ya cumplidos):** los 7 tests pasan o quedan skipped de forma justificada, y el encabezado de UPD está actualizado.

---

## Tarea 5: el texto final nunca dice "limpia" con archivos sin analizar (H3) — CUMPLIDA (`1c5fb5e`), no rehacer

**Rutas:** `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_fallos_silenciosos.py`.

**Lo que se hizo:**
- **UPD:** si no hay hallazgos y hay archivos sin analizar, imprime `Sin hallazgos en lo analizado; N archivo(s) sin analizar (ver avisos en stderr): este resultado no cubre todo el alcance.`
- **`_reporte_conveniencia(..., n_sin_analizar: int = 0)`:** imprime `N archivo(s) sin analizar ...` después de la línea "Alcance:".
- **PD:** en el mismo caso imprime `[!] Sin hallazgos en lo analizado; ...`. "Arquitectura limpia" solo aparece si no hay ningún archivo sin analizar.
- La decisión de que el exit no cambia está documentada en los encabezados y en el comentario de `NO_ANALIZADOS`.
- Tests en `TestTextoFinalConNoAnalizados`: 2 tests.

**Criterios (ya cumplidos):** los 2 tests pasan y el exit no cambia.

---

## Tarea final: verificación de cierre — CUMPLIDA en parte; lo que falta lo hace la Tarea 6

Ya está en `$V`, y no hay que repetirlo:
- La suite completa: 290 tests, OK, skipped=1.
- H3 y H4, que están completos y con sus `exit=0`.
- El commit de artefactos `5ba6a04`.

Los bloques H1, H2 (sin git y con git) y los dos barridos quedaron registrados con salida filtrada o recortada. Se rehacen en la Tarea 6.

---

## Tarea 6: reverificación cruda de H1, H2 y barridos (corrige la revisión 1, punto 1)

**Rutas:** solo se agrega al final de `.superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt`. No se toca código ni tests.

Esta tarea no cambia código, así que no tiene un test nuevo. Lo que la prueba son los comandos de comprobación del paso 3, que tienen una salida esperada exacta.

### Paso 1: crear el script FUERA del repo

Copia este bloque tal cual en la terminal, desde la raíz del repo. No cambies ni una línea del heredoc:

```bash
cd /home/cesar/Dev/worktrees/rg-m9
V=.superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt
SD=$(mktemp -d)
S="$SD/reverif.sh"
cat > "$S" <<'EOF'
#!/usr/bin/env bash
# Reverificación rg-m9, revisión 1. Salida CRUDA: prohibido filtrar.
REPO="$1"
HEAD_INICIAL="$2"
cd "$REPO" || { echo "no pude entrar a $REPO"; exit 99; }
T=$(mktemp -d)
trap 'chmod -R u+rwx "$T" 2>/dev/null; rm -rf "$T"' EXIT
export REFACTORING_GURU_CATALOG=

echo "== R1 H1"
mkdir "$T/h1"
python3 -c "import sys; open(sys.argv[1],'w').write('x=1\n'*300000+'eval(input())\n')" "$T/h1/big.py"
timeout 900 ./universal-pattern-detector --json --with-semgrep "$T/h1/big.py"; echo "exit=$?"

echo "== R1 H2 sin git"
mkdir -p "$T/h2/sub"; echo 'x=1' > "$T/h2/sub/s.py"; echo 'x=1' > "$T/h2/a.py"; chmod 0 "$T/h2/sub"
./universal-pattern-detector --json --todo "$T/h2"; echo "exit=$?"
python3 pattern-detector.py --json "$T/h2"; echo "exit=$?"

echo "== R1 H2 git"
chmod 700 "$T/h2/sub"
git -C "$T/h2" init -q
git -C "$T/h2" add -A
git -C "$T/h2" -c user.name=x -c user.email=x@x commit -qm b
chmod 0 "$T/h2/sub"
./universal-pattern-detector --json --todo "$T/h2"; echo "exit=$?"
python3 pattern-detector.py --json "$T/h2"; echo "exit=$?"
chmod 700 "$T/h2/sub"

echo "== R1 barrido fuzzer"
if command -v red-team-fuzzer >/dev/null 2>&1; then
  red-team-fuzzer .; echo "exit=$?"
else
  echo "red-team-fuzzer no está en PATH"
fi

echo "== R1 barrido detector"
./universal-pattern-detector --with-semgrep --base "$HEAD_INICIAL" .; echo "exit=$?"

echo "== R1 FIN"
EOF
chmod 700 "$S"
```

### Paso 2: ejecutarlo UNA sola vez, con esta línea exacta

```bash
bash "$S" "$PWD" 34ef1039a160b51c33886978958dc909a3a2c3c3 2>&1 | tee -a "$V"
```

**Reglas para este paso:**
- La línea no se cambia. No se agrega `| head`, `| tail`, `| grep`, `| python3`, `>/dev/null` ni ninguna otra redirección.
- No se resume ni se reformatea nada.
- Puede tardar varios minutos: semgrep tiene hasta 900 s en H1. No lo interrumpas.
- Si la terminal muestra mucha salida, es lo esperado.

### Paso 3: comprobar (copiar y pegar, con `V` ya definida)

```bash
echo "--- C1 exits H2 git";      awk '/^== R1 H2 git$/{f=1;next} /^== R1 /{f=0} f && /^exit=/' "$V"
echo "--- C2 exits H2 sin git";  awk '/^== R1 H2 sin git$/{f=1;next} /^== R1 /{f=0} f && /^exit=/' "$V"
echo "--- C3 JSON crudo H2 git"; awk '/^== R1 H2 git$/{f=1;next} /^== R1 /{f=0} f && /^\{$/' "$V" | wc -l
echo "--- C4 JSON crudo H2 sin git"; awk '/^== R1 H2 sin git$/{f=1;next} /^== R1 /{f=0} f && /^\{$/' "$V" | wc -l
echo "--- C5 JSON crudo H1";     awk '/^== R1 H1$/{f=1;next} /^== R1 /{f=0} f && /^\{$/' "$V" | wc -l
echo "--- C6 H1 resultado";      awk '/^== R1 H1$/{f=1;next} /^== R1 /{f=0} f' "$V" | grep -E '^exit=|"motivo": "semgrep: Timeout"|^ *"ALTO": [0-9]+'
echo "--- C7 tracebacks";        awk '/^== R1 H1$/{f=1} /^== R1 FIN$/{f=0} f' "$V" | grep -c Traceback
echo "--- C8 dict python";       awk '/^== R1 H1$/{f=1} /^== R1 FIN$/{f=0} f' "$V" | grep -c "{'ALTO'"
echo "--- C9 secciones";         grep -cE '^== R1 (H1|H2 sin git|H2 git|barrido fuzzer|barrido detector|FIN)$' "$V"
echo "--- C10 barridos exit";    awk '/^== R1 barrido fuzzer$/{f=1} /^== R1 FIN$/{f=0} f && (/^exit=/ || /no está en PATH/)' "$V"
git status --short -- api-exports
```

**Salida esperada:**

| Comprobación | Qué debe salir |
|---|---|
| C1 | Exactamente dos líneas: `exit=0` y `exit=0` |
| C2 | Exactamente dos líneas: `exit=0` y `exit=0` |
| C3 | `2` |
| C4 | `2` |
| C5 | `1` |
| C6 | Una de dos variantes (semgrep no es determinista; las dos son válidas). **A:** una línea con `"ALTO": 0` (o similar), la línea `"motivo": "semgrep: Timeout"` y `exit=0`. **B:** `"ALTO": 1` y `exit=1`. **Inválido:** `"ALTO": 0` sin la línea de `semgrep: Timeout`. |
| C7 | `0` |
| C8 | `0` |
| C9 | `6` |
| C10 | Dos líneas. La primera es `exit=<n>` o `red-team-fuzzer no está en PATH`; la segunda, `exit=<n>` |
| `git status --short -- api-exports` | Vacío |

Notas sobre la tabla:
- En C6, `"ALTO": [0-9]+` coincide con la línea dentro de `por_severidad`.
- En C10 los valores se reportan tal cual: en el fuzzer, exit 1 por los placeholders `AKIA…` de `strix-guard/tests/*.bats` ya está explicado y no es un fallo. En el detector, exit 1 significa que hay ALTO y no es un fallo del plan.

**Qué hacer si alguna comprobación falla:**
- **C1 o C2 con algo distinto de `exit=0`, o C7 > 0:** hay un bug real en H2. Detente, anota en `$V` qué viste (con `echo "..." | tee -a "$V"`) y repórtalo. No toques código sin un plan.
- **C3, C4, C5, C8 o C9 con otro valor:** el paso 2 no se ejecutó como estaba escrito. Vuelve a correr el paso 2 cambiando todos los `R1` por `R2`:
  - En el script: `sed -i 's/== R1 /== R2 /' "$S"`.
  - En las comprobaciones del paso 3: reemplaza `R1` por `R2`.
  - No borres las secciones R1 del archivo.

### Paso 4: commit (solo `verificacion.txt`)

```bash
git commit --only -m "chore(patrones): reverificación cruda de H1, H2 y barridos de rg-m9 (revisión 1)" -- .superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt
git show --stat --format='%s' HEAD
rm -rf "$SD"
```

**Salida esperada de `git show --stat`:** el asunto del commit y **un solo** archivo, `.superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt`, con solo inserciones. En particular, **no** deben entrar ni `construccion-1.log` ni `revision-1.md`.

### Criterios de aceptación de la Tarea 6

1. `verificacion.txt` tiene, después de lo que ya había, las secciones `== R1 H1`, `== R1 H2 sin git`, `== R1 H2 git`, `== R1 barrido fuzzer`, `== R1 barrido detector` y `== R1 FIN`, todas con salida cruda (C3, C4, C5, C8 y C9).
2. En "H2 git" hay `exit=0` después del principal y `exit=0` después del secundario (C1). Lo mismo en "H2 sin git" (C2).
3. Ningún traceback en las secciones R1 (C7).
4. H1 cumple la variante A o la B de C6. Nunca "ALTO 0" con `no_analizados` vacío.
5. Un único commit nuevo que toca solo `verificacion.txt`. `api-exports/` queda intacto.
6. No se cambiaron líneas anteriores de `verificacion.txt`: `git diff HEAD~1 -- "$V" | grep -c '^-[^-]'` da `0`.

---

## Cambios al plan

- No cambia ningún criterio de aceptación de las Tareas 1 a 5 ni de la Tarea final.
- Se agrega la Tarea 6 para cumplir los criterios de H1 y H2 que ya estaban en la Tarea final ("Exit 0 en todos; nunca 2 ni traceback" y "nunca ALTO 0 con `no_analizados` vacío") con evidencia cruda. Las secciones se marcan con el prefijo `R1` para separarlas de las corridas anteriores, que no se borran.

## Fuera de alcance

- Cualquier cambio de código o de tests en `universal-pattern-detector`, `pattern-detector.py` o `tests/`. Las Tareas 1 a 5 están aprobadas.
- Borrar o editar a mano líneas que ya existen en `verificacion.txt`.
- Commitear `construccion-1.log` o `revision-1.md`.
- Corregir los ALTO de `strix-guard/tests/*.bats` (placeholders `AKIA…`) que reporta el fuzzer.
- Cambiar el exit de los detectores por `no_analizados`, convertir un catálogo fallido en exit 2, subir el `--timeout` de semgrep o reintentar los Timeout, agregar `-v` a semgrep, y resolver las rutas de `results` respecto de `raiz`.
- Todo lo que hizo M8, y `api-exports/`.

PLAN_LISTO
