# Plan: `matriz-paquetes` — matriz de versiones de los paquetes compartidos por sistema, una entidad por corrida

Repo: `/home/cesar/ai-worktrees/scripts-matriz` (worktree de `~/Dev/scripts`, rama `feature/matriz-paquetes` desde
`origin/main` @ 842bda8). Todos los comandos se corren desde esa raíz. Mejora (b) de la lista de automatización (28-nov).

## Diagnóstico

Qué pide César: por entidad (muni o personal, nunca juntas), qué versión de cada paquete compartido tiene instalada
cada sistema contra la última publicada, con el nivel de atraso (parche/menor/mayor), salida md (para
`~/Dev/reports/<muni|personal>/`) o json, y un modo `--aviso` que manda por Telegram (solo nombres y versiones) los
sistemas atrasados más de N menores o con cualquier mayor. Tests bats con gh mockeado; sin timers.

Hallazgos (leídos, con archivo:línea):

1. **Nombres reales de los paquetes** (medido hoy con `jq` sobre los `composer.lock` de `~/Dev/muni/*` y
   `~/Dev/personal/*`):
   - muni: todos son paquetes **Composer** (no npm): `muni-graneros/laravel-muni-shared` (19 sistemas),
     `muni-graneros/laravel-muni-ui` (16; el «muni-ui» del pedido es este, ningún `package.json` de `~/Dev/muni/*`
     declara un paquete muni), `muni-graneros/laravel-muni-candados` (14), `muni-graneros/laravel-muni-mfa` (9).
     Fuera del prefijo quedan `muni-graneros/laravel-anonimizacion` (1), `laravel-arcop-panel` (1) y
     `openrouter-laravel` (2): no son de la familia compartida y no entran.
     Repo de cada uno = mismo nombre en la cuenta: `~/Dev/muni/atencionvecino/composer.lock` →
     `"source": {"url": "https://github.com/muni-graneros/laravel-muni-shared.git"}`.
   - personal: `hefesto/laravel-shared` (8), `hefesto/laravel-ui` (6), `hefesto/laravel-candados` (5); el repo es
     `buguenocesar92/hefesto-laravel-<x>` (`~/Dev/personal/calify-fit-api/composer.lock`:
     `https://github.com/buguenocesar92/hefesto-laravel-shared.git`). El nombre Composer NO es el del repo.
   - Decisión: el repo del paquete se deriva **por convención de la entidad**, nunca de la URL del lock (el lock es
     dato del repo consumidor: dejar que decida a qué repo se consulta sería que «el cliente decide el destino»).
     Prefijos: muni `^muni-graneros/laravel-muni-[a-z0-9-]+$` → `muni-graneros/<sufijo>`; personal
     `^hefesto/laravel-[a-z0-9-]+$` → `buguenocesar92/hefesto-<sufijo>`.
2. **Qué existe y se reutiliza.**
   - `ai-core/cve_watcher.py:285-332` (`rama_remota`, `rutas_lock_remotas`) lee el lock «remoto» del **snapshot
     local** de refs (sin `fetch`, lo dice su docstring `:288-291`): queda tan desfasado como el último fetch de cada
     checkout. Es Python, de otro repo, y su modelo es auditoría CVE: no se reutiliza el código, sí la lección →
     aquí el lock de `develop` se pide a la **API** (`contents` con `Accept: application/vnd.github.raw`).
   - `ai-core/muni_inventario.py:228` es el inventario de servicios/endpoints, no de paquetes: nada que reusar.
   - `publicar-ramas/lib.sh:23-31` (`dueno_de_url`) es el patrón de parseo de origin con lista blanca de cuentas;
     **no** acepta el alias SSH `git@github-graneros:` que usan 14 checkouts de `~/Dev/muni` (p. ej.
     `feria-graneros`, `laravel-muni-mfa`) y `lib.sh` tiene efectos al cargarse (`export CLAUDE_SESSION_WHO`,
     `lib.sh:17`), así que no se hace `source`: se replica el patrón ampliado en `repo_de_url`.
   - `avisar-telegram.sh:1-13` es el canal de Telegram del ecosistema (un argumento de texto, «SOLO estados, nombres
     y conteos»): se invoca tal cual por `MATRIZ_AVISAR_BIN`.
   - Patrón de gh por cuenta de `ci-xeon/despachador.sh` / skill bash-bats:
     `TOKEN="$(gh auth token --user <cuenta>)"` + `GH_TOKEN="$TOKEN" gh …` (token en el entorno del hijo, nunca en
     argv), nunca `gh auth switch`. `gh auth token` devuelve un `GH_TOKEN` heredado del entorno si existe: por eso el
     script hace `unset GH_TOKEN GITHUB_TOKEN` antes de pedirlo (misma trampa documentada en el carril repo-nuevo).
   - Forma de suite: `tests/drive-reporter.bats:1-40` (stubs en `$BATS_TEST_TMPDIR/bin`, el registro lo crea el stub,
     así su existencia prueba que corrió).
3. **Remoto vs checkout local (decisión).** Fuente primaria: `composer.lock` de `develop` del remoto por API. Si el
   remoto responde 404 para `develop` (rama o archivo ausentes), se pide el de la **rama por defecto** (sin `ref`).
   Si ambos dan 404, el sistema va a «Sin datos» como `sin-lock-remoto` y **no** se usa el checkout (un lock solo
   local suele ser de una rama de feature). El checkout local es **respaldo explícito** en dos casos: (a)
   `--origen local` (todo desde los checkouts, p. ej. sin red), (b) por sistema, cuando la API falla con algo que no
   es 404 (502, límite de tasa, red): la fila queda con `origen=local`, se avisa por stderr y la corrida sale con 4
   («incompleta»). Así nunca se mezcla en silencio un dato viejo con uno vigente.
   Medido: checkouts duplicados apuntan al mismo repo (`ferias-api-despliegue-20261026` y `ferias-api-graneros`;
   `web-graneros` y `paginaweb-graneros`; `seguridad-graneros-mfa` y `seguridad-graneros`): se deduplica por repo.
   Medido también: `~/Dev/personal/cas-graneros` tiene origin `https://github.com/muni-graneros/cas-graneros.git`:
   la corrida personal lo **omite** por cuenta (nunca usa el token personal contra un repo muni), y la muni no lo ve
   porque solo recorre `~/Dev/muni` (queda en Fuera de alcance).
4. **Última versión publicada**: tags del repo del paquete por API (`gh api --paginate repos/<o>/<p>/tags --jq
   '.[].name'`), solo los semver estrictos `^v?N.N.N$` (se ignoran `-rc`, `-beta` y nombres sueltos), máximo con
   comparación numérica (`10#`). Un error de la API deja la columna en `?`, nivel `desconocido` y la corrida sale 4.
5. **Datos del lock son no confiables**: una versión con `|`, salto de línea u otros caracteres rompería la tabla
   md o el texto del aviso: se acepta solo `^[A-Za-z0-9._+-]{1,64}$`; si no, se muestra `invalida`.
6. **Herramientas** (verificadas hoy): jq 1.8.1 (`jq -n … --args` funciona), gh 2.106.0, Bats 1.13.0,
   shellcheck en `/usr/bin`.
7. **Línea base de tests**: `~/bin/carga-segura base-matriz -- bats tests/` sobre este worktree (28-nov); el conjunto
   de rojos preexistentes queda en `.superpowers/minimax/matriz-paquetes/linea-base-rojos.txt` (lo deja el
   arquitecto antes de sellar; el constructor **no** lo toca) y la verificación final exige exactamente ese
   conjunto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos entidades con cuatro datos fijos (cuenta, directorio,
  regex de paquete, prefijo de repo) que caben en un `case`; un Strategy por entidad o un Builder para la salida md/json
  sería patternitis en un script de una pasada.

## Contrato del script (vale para todas las tareas)

Archivo: `matriz-paquetes` (raíz del repo, ejecutable, `#!/usr/bin/env bash`). Identificadores en español como el
resto de `~/Dev/scripts`. `shellcheck -x` limpio (cada `disable` con su motivo en la misma línea).

Estructura obligatoria: cabecera de comentarios → **funciones** → guard
`if [[ "${BASH_SOURCE[0]}" != "$0" ]]; then return 0; fi` → recién ahí `set -euo pipefail`, `export LC_ALL=C`,
`umask 077` y el flujo principal (los tests hacen `source` del script para probar funciones sin alterar las opciones
de bats). Trampas de `set -euo pipefail` que hay que evitar: contadores con `k=$((k + 1))`, nunca `((k++))`;
arreglos asociativos con `declare -A` en el nivel superior del flujo (o `declare -gA` dentro de una función) y
consultados con `[[ -v 'TAGS[$k]' ]]` o `${TAGS[$k]+x}`, nunca `${TAGS[$k]}` sin defecto; ninguna función termina en
`[[ … ]] && cmd` (devolvería 1); arreglos posiblemente vacíos con `${arr[@]+"${arr[@]}"}`.

```
uso: matriz-paquetes --entidad muni|personal [--formato md|json] [--origen remoto|local] [--menores N] [--aviso] [--reporte]
```

- `--entidad` **obligatoria** (sin defecto: una corrida = una entidad elegida a propósito). Lista blanca exacta
  `muni|personal`; otra cosa → `error: entidad inválida: <x> (muni|personal)`, 2. Si falta →
  `error: falta --entidad` + línea `uso:` por stderr, 2.
- `--formato md|json` (defecto md) → si no, `error: formato inválido: <x>`, 2.
- `--origen remoto|local` (defecto remoto) → si no, `error: origen inválido: <x>`, 2.
- `--menores N`: `^[0-9]+$` y 0..99 (defecto 2) → si no, `error: menores inválido: <x>`, 2. Aviso cuando
  `menores > N` (nivel menor) o nivel mayor.
- `--aviso`, `--reporte`: banderas.
- Toda opción con valor sin valor (`$# -lt 2`) → `error: falta el valor de <opción>`, 2.
- `-h|--help` → la línea `uso:` por stdout, 0.
- Cualquier otro argumento → `error: opción desconocida: <x> (los secretos nunca van por argumento)`, 2.
- Variables (sobreescribibles; validadas; error → `error: <VAR> inválido|inválida`, 2):
  `MATRIZ_DEV` (defecto `$HOME/Dev`), `MATRIZ_REPORTES` (defecto `$HOME/Dev/reports`), `MATRIZ_GH_BIN` (defecto
  `gh`; el script invoca gh **siempre** por esta variable), `MATRIZ_AVISAR_BIN` (defecto
  `<dir real del script>/avisar-telegram.sh`, con `readlink -f "${BASH_SOURCE[0]}"`), `MATRIZ_GH_TIMEOUT` (defecto
  60, `^[0-9]+$` y 1..600 → si no `error: MATRIZ_GH_TIMEOUT inválido`), `MATRIZ_FECHA` (defecto `date +%F`, regex
  `^[0-9]{4}-[0-9]{2}-[0-9]{2}$` → si no `error: MATRIZ_FECHA inválida`).
- Validación de las cuatro variables restantes: `MATRIZ_DEV` y `MATRIZ_REPORTES` deben empezar con `/` (si no
  `error: <VAR> inválido`, 2); `MATRIZ_GH_BIN` debe resolverse con `command -v` (si no `error: falta gh`, 1, en el
  paso 2 junto a jq); `MATRIZ_AVISAR_BIN` se valida solo con `--aviso`, con `[[ -x ]]` (si no
  `error: MATRIZ_AVISAR_BIN inválido`, 2).
- Mensajes: `error() { printf 'error: %s\n' "$*" >&2; }` (no sale), `exit N` explícito. Avisos no fatales por stderr
  con prefijo `aviso: `.
- Códigos de salida: **0** matriz completa · **1** fallo (falta jq, sin token, no existe el directorio de la
  entidad, falta gh, falló el envío a Telegram o la escritura del reporte) · **2** uso o dato inválido · **4** matriz emitida pero incompleta (algún lock
  cayó al respaldo local por fallo de API, o algún tag no se pudo leer). Prioridad: 2 → 1 → 4 → 0.

Tabla de entidades: una función `datos_entidad <entidad>` definida **antes** del guard, con un `case` que fija las
globales `CUENTA`, `DIR`, `RE`, `PREFIJO_REPO` y `CARPETA` (sale 1 si la entidad no está en la tabla);
`repo_del_paquete` la usa (funciona tras un `source`) y el flujo principal la llama tras validar `--entidad`:

| entidad | cuenta | directorio | regex de paquete | repo del paquete | carpeta de reporte |
|---|---|---|---|---|---|
| muni | `muni-graneros` | `$MATRIZ_DEV/muni` | `^muni-graneros/laravel-muni-[a-z0-9-]+$` | `muni-graneros/<sufijo>` | `muni` |
| personal | `buguenocesar92` | `$MATRIZ_DEV/personal` | `^hefesto/laravel-[a-z0-9-]+$` | `buguenocesar92/hefesto-<sufijo>` | `personal` |

(`<sufijo>` = lo que sigue a la `/` del nombre Composer.)

Funciones (nombres exactos; se prueban con `source`):

- `nivel_atraso <instalada> <ultima>` → imprime `<nivel> <menores>`. Normaliza quitando un `v`/`V` inicial; semver
  estricto `^([0-9]{1,9})\.([0-9]{1,9})\.([0-9]{1,9})$` en ambas (componentes de más de 9 dígitos → `desconocido 0`:
  `10#` se desbordaría en silencio) (si alguna no lo es, o `ultima` es `?` → `desconocido 0`).
  Compara con `10#`: mayor(ult) > mayor(inst) → `mayor 0`; mismo mayor y menor(ult) > menor(inst) →
  `menor <diferencia>`; mismo mayor y menor y parche(ult) > parche(inst) → `parche 0`; si no (igual o instalada más
  nueva) → `al-dia 0`.
- `ultima_version` → lee nombres de tags por stdin, imprime el máximo semver estricto (`^v?([0-9]{1,9})\.([0-9]{1,9})\.([0-9]{1,9})$`) **sin** la `v`;
  si no hay ninguno, no imprime nada y sale 1.
- `repo_de_url <url>` → imprime `<owner>/<repo>` o sale 1. Se quita un `.git` final y se exige la regex completa
  `^(https://github\.com/|ssh://git@github\.com/|git@github(-[A-Za-z0-9]+)*:)([A-Za-z0-9-]{1,39})/([A-Za-z0-9._-]{1,100})$`;
  la regex va en una variable local; owner = `BASH_REMATCH[3]`, repo = `BASH_REMATCH[4]` (el grupo 2 es el sufijo
  del alias). `<repo>` `.` o `..` → 1. Una URL con userinfo (`https://tok@github.com/…`), otro host, ruta extra o vacía → 1.
- `repo_del_paquete <entidad> <nombre>` → imprime el repo según la tabla; nombre fuera de la regex de **esa**
  entidad → 1.

Flujo principal (orden obligatorio; nada de 1-3 llama a gh):

1. Argumentos y variables (todo lo de salida 2).
2. `command -v jq` → si falta `error: falta jq`, 1; `command -v "$GH"` → si falta `error: falta gh`, 1.
3. `[[ -d "$DIR" ]]` → si no `error: no existe el directorio de la entidad: <DIR>`, 1.
4. Token: `unset GH_TOKEN GITHUB_TOKEN GIT_DIR GIT_WORK_TREE GIT_INDEX_FILE GIT_COMMON_DIR GIT_CONFIG_PARAMETERS`
   (un `GIT_DIR` heredado haría que `git -C` leyera siempre el mismo repo); `TOKEN="$(timeout 20 "$GH" auth token --user "$CUENTA" 2>/dev/null)" || TOKEN=""`;
   vacío → `error: sin token de gh para <CUENTA> (gh auth login --user <CUENTA>)`, 1. (También con `--origen local`:
   los tags siempre van por API.) Envoltorio único:
   `gh_cuenta() { GH_TOKEN="$TOKEN" timeout "$GH_TIMEOUT" "$GH" "$@"; }`. Nunca `gh auth switch`, nunca el token en
   argv, stdout, stderr ni archivos.
5. Descubrimiento: para cada `"$DIR"/*/` (orden del glob con `LC_ALL=C`) con `composer.json` regular: url =
   sin `<dir>/.git` (archivo o directorio) → se ignora en silencio (así `git` nunca sube a un repo padre);
   `git -C "<dir>" config --get remote.origin.url` (solo `config`: no ejecuta fsmonitor ni hooks del checkout);
   sin url o `repo_de_url` falla → se ignora en silencio; owner ≠ `CUENTA` → stderr
   `aviso: omitido: <basename> (origin de otra cuenta)` y se ignora. Deduplicar por repo: el checkout representante
   es el de basename igual al nombre del repo si existe; si no, el primero. El **sistema** se muestra con el nombre
   del repo.
6. Lock de cada sistema (archivo temporal bajo `mktemp -d` + `trap 'rm -rf …' EXIT`; stderr de gh a un temporal,
   nunca impreso):
   - `--origen remoto`: L1 = `gh_cuenta api -H 'Accept: application/vnd.github.raw' "repos/<o>/<r>/contents/composer.lock?ref=develop"`.
     rc 0 → origen `remoto:develop`. rc≠0 y el stderr contiene `HTTP 404` → L2 = la misma llamada sin `?ref=develop`:
     rc 0 → `remoto:defecto`; 404 → «Sin datos» `sin-lock-remoto` (sin respaldo local). Cualquier otro fallo de L1 o
     L2 → respaldo: si `<representante>/composer.lock` es archivo regular → origen `local`, `INCOMPLETA=1`, stderr
     `aviso: <sistema>: falló la API; se usa el checkout local (puede estar desfasado)` (`<sistema>` = nombre del repo
     sin el owner); si no → «Sin datos» `sin-lock`
     e `INCOMPLETA=1`.
   - `--origen local`: `<representante>/composer.lock` → origen `local`; si no es archivo regular → `sin-lock`. Sin
     llamadas de lock a la API.
   - Parseo: `jq -r --arg re "$RE" '[(.packages // [])[], (."packages-dev" // [])[]] | .[] | select((.name|type)=="string" and (.name|test($re)) and (.name|test("\n")|not)) | [.name, (.version|tostring)] | @tsv'`.
     (el `$` de `test()` de jq acepta un salto de línea final: por eso el filtro extra). Por cada fila,
     `repo="$(repo_del_paquete "$ENTIDAD" "$nombre")" || continue`.
     jq falla → «Sin datos» `lock-invalido`; ninguna fila → `sin-paquetes`. Versión fuera de
     `^[A-Za-z0-9._+-]{1,64}$` → `invalida`. Instalada se muestra sin `v` inicial si es semver estricto; si no, tal
     cual (p. ej. `dev-develop`).
7. Última versión por paquete, **una sola llamada por repo de paquete en toda la corrida** (arreglo asociativo):
   `gh_cuenta api --paginate "repos/<o>/<p>/tags" --jq '.[].name'` (en ese orden de argumentos) → `ultima_version`.
   rc≠0 → `?`, `INCOMPLETA=1`, stderr `aviso: no se pudieron leer los tags de <o>/<p>`. Sin semver → `?` (sin
   marcar incompleta). Forma obligatoria (sin tubería, para no confundir ambos casos bajo `pipefail`):
   `if out="$(gh_cuenta api --paginate "repos/$prepo/tags" --jq '.[].name' 2>"$tmp/err")"; then ult="$(ultima_version <<<"$out")" || ult='?'; else ult='?'; INCOMPLETA=1; …aviso…; fi`.
8. Filas ordenadas con `LC_ALL=C sort` por sistema y paquete; «Sin datos» por sistema.
9. Salida por stdout según `--formato` (abajo). Con `--reporte`, además se escribe **siempre en md** en
   `$MATRIZ_REPORTES/<carpeta>/matriz-paquetes-<FECHA>.md` (`mkdir -p`, temporal en el mismo directorio + `mv -f`,
   permisos 600 por el umask) y stderr `reporte: <ruta>`. Si falla `mkdir`, `mktemp`, la escritura o `mv`
   (capturado con `if !`/`||`, nunca abortando por `set -e`) → `error: no se pudo escribir el reporte: <ruta>`,
   se sigue con el aviso y la salida final es 1.
10. `--aviso`: si hay filas con aviso, una sola llamada `"$AVISAR" "<texto>"` con su stdout y stderr redirigidos a
    stderr del script (`>&2`, para no ensuciar el JSON); rc≠0 → `error: no se pudo enviar el aviso por Telegram`, 1.
    Sin filas con aviso → stderr `aviso: nada que avisar` y no se llama.
    Texto (una línea): `matriz-paquetes <entidad>: <k> atrasado(s) (más de <N> menores o mayor): ` + ítems
    `<sistema> <sufijo> <instalada>→<ultima> <nivel>` separados por `; ` (en el orden de las filas), máximo 15; si
    hay más, se agrega `; y <resto> más`. Solo nombres y versiones.
11. Salida: 1 si falló el aviso o el reporte; si no, 4 si `INCOMPLETA=1`; si no, 0.

Formato md (exacto; `<origen-lock>` = `remoto (develop, si no la rama por defecto)` con `--origen remoto` y
`checkout local (puede estar desfasado)` con `--origen local`):

```
# Matriz de paquetes compartidos — <entidad> (<FECHA>)

Cuenta: <CUENTA> · lock: <origen-lock> · aviso: más de <N> menores o cualquier mayor

| Sistema | Paquete | Instalada | Última | Atraso | Origen |
|---|---|---|---|---|---|
| <sistema> | <paquete> | <instalada> | <ultima> | <atraso> | <origen> |

## Sin datos

| Sistema | Motivo |
|---|---|
| <sistema> | <motivo> |

Matriz incompleta: hubo fallos de la API (ver stderr).
Atrasos con aviso: <k>
```

- `<atraso>`: `al día` · `parche` · `menor (<n>)` · `mayor` · `desconocido`; si la fila amerita aviso se agrega
  ` **aviso**` (`menor (3) **aviso**`, `mayor **aviso**`).
- El encabezado de la tabla principal se imprime siempre, aunque no haya filas.
- La sección «Sin datos» (con su línea en blanco previa) solo si tiene filas; la línea «Matriz incompleta…» solo si
  `INCOMPLETA=1`. Entre la tabla (o «Sin datos») y las líneas finales, una línea en blanco.

Formato json (`jq -n`, una sola salida):
`{"entidad","cuenta","fecha","origen_lock":"remoto|local","umbral_menores":<int>,"incompleta":<bool>,
"filas":[{"sistema","paquete","instalada","ultima","nivel","menores":<int>,"origen","aviso":<bool>}],
"sin_datos":[{"sistema","motivo"}]}` (`nivel` = `al-dia|parche|menor|mayor|desconocido`).

## Tarea 1 — esqueleto, argumentos y funciones puras

Archivos: `matriz-paquetes`, `tests/matriz-paquetes-ayudante.bash`, `tests/matriz-paquetes.bats`.

Alcance: contrato hasta el paso 3 del flujo + las cuatro funciones. El resto del flujo puede quedar sin hacer (los
tests de esta tarea no lo ejercitan).

`tests/matriz-paquetes-ayudante.bash` (exacto, se usa en todas las tareas):

```bash
# shellcheck shell=bash
# Ayudante de tests/matriz-paquetes.bats: árbol ~/Dev falso con checkouts git, stub de gh por archivos y stub del aviso.
# Los registros ($STUB_LOG, $AVISO_LOG) NO se crean aquí: los crea el stub al correr, así su existencia prueba que corrió.
RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
MATRIZ="$RAIZ/matriz-paquetes"

preparar() {
  export HOME="$BATS_TEST_TMPDIR/home"; mkdir -p "$HOME"
  unset GH_TOKEN GITHUB_TOKEN
  export MATRIZ_DEV="$BATS_TEST_TMPDIR/dev"
  export MATRIZ_REPORTES="$BATS_TEST_TMPDIR/reports"
  export MATRIZ_FECHA=2026-11-28
  export STUB_GH_DIR="$BATS_TEST_TMPDIR/gh"
  export STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  export AVISO_LOG="$BATS_TEST_TMPDIR/aviso.log"
  mkdir -p "$MATRIZ_DEV/muni" "$MATRIZ_DEV/personal" "$STUB_GH_DIR"
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/gh" <<'EOF'
#!/usr/bin/env bash
# Stub de gh: registra "GH_TOKEN=<valor> gh <args>" y responde desde $STUB_GH_DIR.
printf 'GH_TOKEN=%s gh %s\n' "${GH_TOKEN:-}" "$*" >> "$STUB_LOG"
if [[ "${1:-} ${2:-}" == "auth token" ]]; then
  [[ "${3:-}" == "--user" && -n "${4:-}" ]] || exit 1
  [[ -e "$STUB_GH_DIR/sin-token-$4" ]] && exit 1
  printf 'tok-%s-SECRETO\n' "$4"; exit 0
fi
[[ "${1:-}" == api ]] || { echo "stub gh: comando no previsto: $*" >&2; exit 99; }
shift
ruta=""
while [[ $# -gt 0 ]]; do
  case "$1" in
    -H|--jq) shift 2 ;;
    --paginate) shift ;;
    *) ruta="$1"; shift ;;
  esac
done
case "$ruta" in
  repos/*/contents/composer.lock\?ref=develop) r="${ruta#repos/}"; r="${r%/contents/*}"; f="$STUB_GH_DIR/lock/$r@develop" ;;
  repos/*/contents/composer.lock) r="${ruta#repos/}"; r="${r%/contents/*}"; f="$STUB_GH_DIR/lock/$r@defecto" ;;
  repos/*/tags) r="${ruta#repos/}"; r="${r%/tags}"; f="$STUB_GH_DIR/tags/$r" ;;
  *) echo "stub gh: ruta no prevista: $ruta" >&2; exit 99 ;;
esac
if [[ -e "$STUB_GH_DIR/falla/${r//\//_}" ]]; then echo "gh: Bad Gateway (HTTP 502)" >&2; exit 1; fi
[[ -e "$f" ]] || { echo "gh: Not Found (HTTP 404)" >&2; exit 1; }
cat "$f"
EOF
  cat > "$B/avisar" <<'EOF'
#!/usr/bin/env bash
# Stub de avisar-telegram.sh: exige exactamente un argumento y lo registra.
[[ $# -eq 1 ]] || { echo "stub avisar: se esperaba 1 argumento, llegaron $#" >&2; exit 98; }
# El token de gh no debe heredarse fuera de gh_cuenta (p. ej. por un `export GH_TOKEN`).
[[ -z "${GH_TOKEN:-}${GITHUB_TOKEN:-}${TOKEN:-}" ]] || { echo "stub avisar: token en el entorno" >&2; exit 97; }
printf '%s\n' "$1" >> "$AVISO_LOG"
echo "aviso enviado"
exit "${STUB_AVISO_RC:-0}"
EOF
  chmod +x "$B/gh" "$B/avisar"
  export PATH="$B:$PATH"
  export MATRIZ_AVISAR_BIN="$B/avisar"
}

# cargar: source del script para probar sus funciones (el guard corta antes del flujo principal).
cargar() {
  # shellcheck source=/dev/null  # la ruta se resuelve en tiempo de test; el script se analiza aparte
  source "$MATRIZ"
}

# sistema <muni|personal> <dir> <url-origin>: checkout con composer.json y origin.
sistema() {
  local d="$MATRIZ_DEV/$1/$2"
  mkdir -p "$d"; echo '{}' > "$d/composer.json"
  git -C "$d" init -q
  git -C "$d" remote add origin "$3"
}

# lock_json <nombre> <versión> [<nombre> <versión> ...]: composer.lock mínimo por stdout.
lock_json() {
  jq -n '$ARGS.positional | [range(0; length; 2) as $i | {name: .[$i], version: .[$i+1]}] | {packages: ., "packages-dev": []}' --args "$@"
}

# lock_remoto <owner/repo> <develop|defecto> <nombre> <versión> ...: lo que devuelve la API para ese ref.
lock_remoto() {
  local repo="$1" ref="$2"; shift 2
  mkdir -p "$STUB_GH_DIR/lock/${repo%/*}"
  lock_json "$@" > "$STUB_GH_DIR/lock/$repo@$ref"
}

# lock_local <muni|personal> <dir> <nombre> <versión> ...: composer.lock del checkout.
lock_local() {
  local d="$MATRIZ_DEV/$1/$2"; shift 2
  lock_json "$@" > "$d/composer.lock"
}

# tags <owner/repo> <tag> ...: nombres de tags que devuelve la API (ya pasados por --jq '.[].name').
tags() {
  local repo="$1"; shift
  mkdir -p "$STUB_GH_DIR/tags/${repo%/*}"
  printf '%s\n' "$@" > "$STUB_GH_DIR/tags/$repo"
}

# falla_api <owner/repo>: toda llamada (lock o tags) a ese repo responde HTTP 502.
falla_api() {
  mkdir -p "$STUB_GH_DIR/falla"
  : > "$STUB_GH_DIR/falla/${1//\//_}"
}

# mundo_muni: dos sistemas muni con atrasos de los tres niveles (umbral por defecto 2).
mundo_muni() {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  sistema muni feria-graneros git@github-graneros:muni-graneros/feria-graneros.git
  lock_remoto muni-graneros/atencionvecino develop \
    muni-graneros/laravel-muni-mfa v1.24.0 muni-graneros/laravel-muni-shared 1.23.0 laravel/framework v12.0.0
  lock_remoto muni-graneros/feria-graneros develop \
    muni-graneros/laravel-muni-shared v1.26.0 muni-graneros/laravel-muni-ui v0.9.1
  tags muni-graneros/laravel-muni-mfa v1.24.0 v1.26.0 v1.27.0-rc1
  tags muni-graneros/laravel-muni-shared v1.23.0 v1.26.0 v1.26.2
  tags muni-graneros/laravel-muni-ui v0.9.1 v1.0.0
}

# mundo_personal: un sistema Hefesto y un checkout muni metido en ~/Dev/personal (cas-graneros).
mundo_personal() {
  sistema personal hefesto-cotizador https://github.com/buguenocesar92/hefesto-cotizador.git
  sistema personal cas-graneros https://github.com/muni-graneros/cas-graneros.git
  lock_remoto buguenocesar92/hefesto-cotizador develop hefesto/laravel-ui v0.1.0 hefesto/laravel-shared v0.1.0
  lock_remoto muni-graneros/cas-graneros develop hefesto/laravel-ui v0.1.0
  tags buguenocesar92/hefesto-laravel-ui v0.1.0 v0.2.0
  tags buguenocesar92/hefesto-laravel-shared v0.1.0 v0.2.0
}

# sin_secretos: falla si el token del stub aparece en la salida del último `run`.
sin_secretos() {
  if grep -q SECRETO <<<"${output:-}${stderr:-}"; then echo "fuga de token en la salida"; return 1; fi
}
```

`tests/matriz-paquetes.bats` (cabecera exacta + tests de la Tarea 1):

```bash
#!/usr/bin/env bats
# matriz-paquetes: matriz de versiones de los paquetes compartidos por sistema, una entidad por corrida.
# Contrato: lock de develop por API (respaldo local explícito), última versión por tags, atraso por nivel, aviso
# por Telegram solo con nombres y versiones, y entidades nunca mezcladas (token, repos y destinos de su cuenta).
bats_require_minimum_version 1.5.0
load matriz-paquetes-ayudante

setup() { preparar; }

@test "uso: sin --entidad sale con 2 y no llama a gh" {
  run --separate-stderr "$MATRIZ"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"falta --entidad"* ]]
  [[ "$stderr" == *"uso: matriz-paquetes"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: entidad fuera de la lista blanca sale con 2 (muni-kit no se admite)" {
  for e in muni-kit Muni personal2 ''; do
    run --separate-stderr "$MATRIZ" --entidad "$e"
    [ "$status" -eq 2 ] || { echo "aceptó: '$e'"; return 1; }
    [[ "$stderr" == *"entidad inválida"* ]]
  done
  [ ! -e "$STUB_LOG" ]
}

@test "uso: --formato distinto de md|json sale con 2" {
  run --separate-stderr "$MATRIZ" --entidad muni --formato html
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"formato inválido: html"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: --origen distinto de remoto|local sale con 2" {
  run --separate-stderr "$MATRIZ" --entidad muni --origen cache
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"origen inválido: cache"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: --menores no numérico o fuera de 0..99 sale con 2" {
  for v in x -1 100 1.5 ''; do
    run --separate-stderr "$MATRIZ" --entidad muni --menores "$v"
    [ "$status" -eq 2 ] || { echo "aceptó: '$v'"; return 1; }
    [[ "$stderr" == *"menores inválido"* ]]
  done
  [ ! -e "$STUB_LOG" ]
}

@test "uso: opción con valor pero sin valor sale con 2 y dice cuál" {
  run --separate-stderr "$MATRIZ" --entidad
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"falta el valor de --entidad"* ]]
  run --separate-stderr "$MATRIZ" --entidad muni --menores
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"falta el valor de --menores"* ]]
}

@test "uso: opción desconocida sale con 2 y recuerda que los secretos no van por argumento" {
  run --separate-stderr "$MATRIZ" --entidad muni --token abc
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"opción desconocida: --token"* ]]
  [[ "$stderr" == *"secretos"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "uso: -h imprime el uso por stdout y sale 0" {
  run --separate-stderr "$MATRIZ" -h
  [ "$status" -eq 0 ]
  [[ "$output" == *"uso: matriz-paquetes --entidad muni|personal"* ]]
}

@test "uso: MATRIZ_GH_TIMEOUT fuera de 1..600 sale con 2" {
  for v in 0 601 abc; do
    export MATRIZ_GH_TIMEOUT="$v"
    run --separate-stderr "$MATRIZ" --entidad muni
    [ "$status" -eq 2 ] || { echo "aceptó: '$v'"; return 1; }
    [[ "$stderr" == *"MATRIZ_GH_TIMEOUT inválido"* ]]
  done
  [ ! -e "$STUB_LOG" ]
}

@test "uso: MATRIZ_FECHA con formato inválido sale con 2 (va en la ruta del reporte)" {
  export MATRIZ_FECHA='2026-11-28/../../x'
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"MATRIZ_FECHA inválida"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "entidad: directorio inexistente sale 1 sin llamar a gh" {
  rm -rf "$MATRIZ_DEV/muni"
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no existe el directorio de la entidad"* ]]
  [ ! -e "$STUB_LOG" ]
}

@test "nivel_atraso: mayor, menor con conteo, parche, al día y desconocido" {
  cargar
  [ "$(nivel_atraso 1.24.0 2.0.0)" = "mayor 0" ]
  [ "$(nivel_atraso v1.23.0 v1.26.1)" = "menor 3" ]
  [ "$(nivel_atraso 1.26.0 1.26.4)" = "parche 0" ]
  [ "$(nivel_atraso 1.26.4 1.26.4)" = "al-dia 0" ]
  [ "$(nivel_atraso 1.27.0 1.26.4)" = "al-dia 0" ]
  [ "$(nivel_atraso 2.0.0 1.99.0)" = "al-dia 0" ]
  [ "$(nivel_atraso dev-develop 1.26.4)" = "desconocido 0" ]
  [ "$(nivel_atraso 1.2.0 '?')" = "desconocido 0" ]
  [ "$(nivel_atraso 1.2.0-rc1 1.3.0)" = "desconocido 0" ]
  [ "$(nivel_atraso 1.08.0 1.10.0)" = "menor 2" ]
}

@test "ultima_version: el mayor semver de los tags, sin v, ignora prerelease y nombres sueltos" {
  cargar
  [ "$(printf '%s\n' v1.9.0 v1.10.0 1.10.1-rc1 latest v1.2.3 | ultima_version)" = "1.10.0" ]
  [ "$(printf '%s\n' 0.2.0 v0.10.0 | ultima_version)" = "0.10.0" ]
  run ultima_version <<<$'latest\nv2.0.0-beta'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "repo_de_url: acepta https, ssh y el alias github-graneros; rechaza otros hosts, userinfo y rutas raras" {
  cargar
  [ "$(repo_de_url https://github.com/muni-graneros/atencionvecino.git)" = "muni-graneros/atencionvecino" ]
  [ "$(repo_de_url git@github-graneros:muni-graneros/feria-graneros.git)" = "muni-graneros/feria-graneros" ]
  [ "$(repo_de_url git@github.com:buguenocesar92/hefesto-scaffold.git)" = "buguenocesar92/hefesto-scaffold" ]
  [ "$(repo_de_url ssh://git@github.com/buguenocesar92/recordatorios)" = "buguenocesar92/recordatorios" ]
  for u in https://gitlab.com/muni-graneros/x.git https://tok@github.com/muni-graneros/x.git \
           https://github.com/muni-graneros/x/extra git@evil.com:muni-graneros/x.git \
           https://github.com/muni-graneros/.. 'https://github.com/muni-graneros/x y' ''; do
    run repo_de_url "$u"
    [ "$status" -eq 1 ] || { echo "aceptó: '$u'"; return 1; }
  done
}

@test "repo_del_paquete: convención de cada entidad, nunca cruza cuentas" {
  cargar
  [ "$(repo_del_paquete muni muni-graneros/laravel-muni-mfa)" = "muni-graneros/laravel-muni-mfa" ]
  [ "$(repo_del_paquete muni muni-graneros/laravel-muni-ui)" = "muni-graneros/laravel-muni-ui" ]
  [ "$(repo_del_paquete personal hefesto/laravel-ui)" = "buguenocesar92/hefesto-laravel-ui" ]
  run repo_del_paquete muni hefesto/laravel-ui
  [ "$status" -eq 1 ]
  run repo_del_paquete personal muni-graneros/laravel-muni-mfa
  [ "$status" -eq 1 ]
  run repo_del_paquete muni muni-graneros/laravel-anonimizacion
  [ "$status" -eq 1 ]
  run repo_del_paquete muni-kit muni-graneros/laravel-muni-mfa
  [ "$status" -eq 1 ]
}
```

Rojo (antes de crear `matriz-paquetes`):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh matriz-paquetes 1 --rojo 'bats tests/matriz-paquetes.bats'`
→ falla porque el script no existe (verificar.sh sale 0 con `--rojo`).

Verde:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh matriz-paquetes 1 'bats tests/matriz-paquetes.bats && shellcheck -x matriz-paquetes tests/matriz-paquetes-ayudante.bash'`
→ todos `ok`, exit 0.

Criterios: tests de la Tarea 1 en verde, `shellcheck -x` limpio (en esta tarea se permite
`# shellcheck disable=SC2034  # se usa en las Tareas 2-3` sobre las variables aún sin uso; se quita en la Tarea 3); commit `feat(matriz-paquetes): argumentos, entidades y comparación de versiones`
con `chmod +x matriz-paquetes && git add -- matriz-paquetes tests/matriz-paquetes-ayudante.bash tests/matriz-paquetes.bats && git commit --only -- matriz-paquetes tests/matriz-paquetes-ayudante.bash tests/matriz-paquetes.bats`
(los archivos son nuevos: `--only` sin `git add` previo falla con «pathspec did not match»).

## Tarea 2 — descubrimiento, lock remoto con respaldo local, tags y salida md/json

Archivos: `matriz-paquetes`, `tests/matriz-paquetes.bats` (agregar al final).

Alcance: pasos 4-9 del flujo (sin `--reporte`, que es de la Tarea 3) y paso 11 sin aviso.

Tests (agregar exactos):

```bash
@test "md: matriz completa con los tres niveles, aviso marcado y formato exacto" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  cat > "$BATS_TEST_TMPDIR/esperado.md" <<'EOF'
# Matriz de paquetes compartidos — muni (2026-11-28)

Cuenta: muni-graneros · lock: remoto (develop, si no la rama por defecto) · aviso: más de 2 menores o cualquier mayor

| Sistema | Paquete | Instalada | Última | Atraso | Origen |
|---|---|---|---|---|---|
| atencionvecino | muni-graneros/laravel-muni-mfa | 1.24.0 | 1.26.0 | menor (2) | remoto:develop |
| atencionvecino | muni-graneros/laravel-muni-shared | 1.23.0 | 1.26.2 | menor (3) **aviso** | remoto:develop |
| feria-graneros | muni-graneros/laravel-muni-shared | 1.26.0 | 1.26.2 | parche | remoto:develop |
| feria-graneros | muni-graneros/laravel-muni-ui | 0.9.1 | 1.0.0 | mayor **aviso** | remoto:develop |

Atrasos con aviso: 2
EOF
  diff <(printf '%s\n' "$output") "$BATS_TEST_TMPDIR/esperado.md"
  sin_secretos
}

@test "token: el de la cuenta de la entidad, ignora un GH_TOKEN heredado y jamás va en argv" {
  mundo_muni
  export GH_TOKEN=tok-ajeno-SECRETO GITHUB_TOKEN=tok-ajeno2-SECRETO
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  grep -qxF 'GH_TOKEN= gh auth token --user muni-graneros' "$STUB_LOG"
  [ "$(grep -c ' gh api ' "$STUB_LOG")" -gt 0 ]
  [ "$(grep ' gh api ' "$STUB_LOG" | grep -vc '^GH_TOKEN=tok-muni-graneros-SECRETO gh api ')" -eq 0 ]
  run ! grep -q 'tok-ajeno' "$STUB_LOG"
  run ! grep -q 'buguenocesar92' "$STUB_LOG"
  [ "$(sed 's/^GH_TOKEN=[^ ]* gh //' "$STUB_LOG" | grep -c SECRETO)" -eq 0 ]
}

@test "llamadas: lock de develop con Accept raw y tags paginados una sola vez por paquete" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  T='GH_TOKEN=tok-muni-graneros-SECRETO gh api'
  [ "$(grep -cxF "$T -H Accept: application/vnd.github.raw repos/muni-graneros/atencionvecino/contents/composer.lock?ref=develop" "$STUB_LOG")" -eq 1 ]
  [ "$(grep -cxF "$T -H Accept: application/vnd.github.raw repos/muni-graneros/feria-graneros/contents/composer.lock?ref=develop" "$STUB_LOG")" -eq 1 ]
  [ "$(grep -cxF "$T --paginate repos/muni-graneros/laravel-muni-shared/tags --jq .[].name" "$STUB_LOG")" -eq 1 ]
  [ "$(grep -cxF "$T --paginate repos/muni-graneros/laravel-muni-mfa/tags --jq .[].name" "$STUB_LOG")" -eq 1 ]
  [ "$(grep -cxF "$T --paginate repos/muni-graneros/laravel-muni-ui/tags --jq .[].name" "$STUB_LOG")" -eq 1 ]
  run ! grep -q 'laravel/framework\|repos/laravel' "$STUB_LOG"
}

@test "lock: sin develop usa la rama por defecto y lo marca remoto:defecto" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  lock_remoto muni-graneros/atencionvecino defecto muni-graneros/laravel-muni-mfa v1.26.0
  tags muni-graneros/laravel-muni-mfa v1.26.0
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"| atencionvecino | muni-graneros/laravel-muni-mfa | 1.26.0 | 1.26.0 | al día | remoto:defecto |"* ]]
  grep -qF 'repos/muni-graneros/atencionvecino/contents/composer.lock?ref=develop' "$STUB_LOG"
  grep -qE ' repos/muni-graneros/atencionvecino/contents/composer\.lock$' "$STUB_LOG"
}

@test "lock: 404 en develop y en la rama por defecto va a Sin datos y NO usa el checkout local" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  lock_local muni atencionvecino muni-graneros/laravel-muni-mfa v1.20.0
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"## Sin datos"* ]]
  [[ "$output" == *"| atencionvecino | sin-lock-remoto |"* ]]
  [[ "$output" != *"1.20.0"* ]]
  [[ "$output" != *"| local |"* ]]
}

@test "lock: la API falla (502) y se usa el checkout local como respaldo explícito, salida 4" {
  mundo_muni
  falla_api muni-graneros/atencionvecino
  lock_local muni atencionvecino muni-graneros/laravel-muni-mfa v1.20.0
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 4 ]
  [[ "$output" == *"| atencionvecino | muni-graneros/laravel-muni-mfa | 1.20.0 | 1.26.0 | menor (6) **aviso** | local |"* ]]
  [[ "$output" == *"Matriz incompleta: hubo fallos de la API (ver stderr)."* ]]
  [[ "$stderr" == *"aviso: atencionvecino: falló la API; se usa el checkout local (puede estar desfasado)"* ]]
  [[ "$output" == *"| feria-graneros | muni-graneros/laravel-muni-ui | 0.9.1 | 1.0.0 | mayor **aviso** | remoto:develop |"* ]]
  sin_secretos
}

@test "lock: la API falla y no hay checkout con lock: Sin datos sin-lock y salida 4" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  falla_api muni-graneros/atencionvecino
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 4 ]
  [[ "$output" == *"| atencionvecino | sin-lock |"* ]]
}

@test "--origen local: lee solo los checkouts y no pide locks a la API (los tags sí)" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  lock_local muni atencionvecino muni-graneros/laravel-muni-mfa v1.24.0
  tags muni-graneros/laravel-muni-mfa v1.26.0
  run --separate-stderr "$MATRIZ" --entidad muni --origen local
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"lock: checkout local (puede estar desfasado)"* ]]
  [[ "$output" == *"| atencionvecino | muni-graneros/laravel-muni-mfa | 1.24.0 | 1.26.0 | menor (2) | local |"* ]]
  run ! grep -q 'contents/composer.lock' "$STUB_LOG"
  grep -qF 'repos/muni-graneros/laravel-muni-mfa/tags' "$STUB_LOG"
}

@test "tags: la API falla, la última queda en ?, nivel desconocido y salida 4" {
  mundo_muni
  falla_api muni-graneros/laravel-muni-ui
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 4 ]
  [[ "$output" == *"| feria-graneros | muni-graneros/laravel-muni-ui | 0.9.1 | ? | desconocido | remoto:develop |"* ]]
  [[ "$stderr" == *"aviso: no se pudieron leer los tags de muni-graneros/laravel-muni-ui"* ]]
  [[ "$output" == *"Atrasos con aviso: 1"* ]]
}

@test "tags: un paquete sin tags semver queda en ? sin marcar la matriz incompleta" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  lock_remoto muni-graneros/atencionvecino develop muni-graneros/laravel-muni-mfa dev-develop
  tags muni-graneros/laravel-muni-mfa latest v2.0.0-beta
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"| atencionvecino | muni-graneros/laravel-muni-mfa | dev-develop | ? | desconocido | remoto:develop |"* ]]
  [[ "$output" != *"Matriz incompleta"* ]]
}

@test "descubrimiento: solo checkouts con composer.json y origin de la cuenta; un repo con dos checkouts cuenta una vez" {
  sistema muni cas-ajeno https://github.com/buguenocesar92/cas-graneros.git
  lock_remoto buguenocesar92/cas-graneros develop muni-graneros/laravel-muni-mfa v1.0.0
  mkdir -p "$MATRIZ_DEV/muni/sin-composer"
  git -C "$MATRIZ_DEV/muni/sin-composer" init -q
  git -C "$MATRIZ_DEV/muni/sin-composer" remote add origin https://github.com/muni-graneros/sin-composer.git
  sistema muni web-graneros https://github.com/muni-graneros/paginaweb-graneros.git
  sistema muni paginaweb-graneros https://github.com/muni-graneros/paginaweb-graneros.git
  lock_remoto muni-graneros/paginaweb-graneros develop muni-graneros/laravel-muni-shared v1.26.2
  tags muni-graneros/laravel-muni-shared v1.26.2
  mkdir -p "$MATRIZ_DEV/muni/sin-git"; echo '{}' > "$MATRIZ_DEV/muni/sin-git/composer.json"
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(grep -c 'repos/muni-graneros/paginaweb-graneros/contents/composer.lock' "$STUB_LOG")" -eq 1 ]
  [[ "$stderr" == *"aviso: omitido: cas-ajeno (origin de otra cuenta)"* ]]
  [[ "$output" == *"| paginaweb-graneros | muni-graneros/laravel-muni-shared | 1.26.2 | 1.26.2 | al día | remoto:develop |"* ]]
  [ "$(grep -c '^| paginaweb-graneros |' <<<"$output")" -eq 1 ]
  # Los `run !` van al final: `run` pisa $output y borra $stderr.
  run ! grep -q 'buguenocesar92' "$STUB_LOG"
  run ! grep -q 'sin-composer\|sin-git' "$STUB_LOG"
}

@test "lock inválido y lock sin paquetes compartidos van a Sin datos con su motivo" {
  sistema muni roto https://github.com/muni-graneros/roto.git
  mkdir -p "$STUB_GH_DIR/lock/muni-graneros"
  echo 'esto no es json' > "$STUB_GH_DIR/lock/muni-graneros/roto@develop"
  sistema muni vacio https://github.com/muni-graneros/vacio.git
  lock_remoto muni-graneros/vacio develop laravel/framework v12.0.0 muni-graneros/laravel-anonimizacion v1.0.0
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"| roto | lock-invalido |"* ]]
  [[ "$output" == *"| vacio | sin-paquetes |"* ]]
  run ! grep -q 'laravel-anonimizacion' "$STUB_LOG"
}

@test "lock hostil: una versión con | o < se muestra como invalida y no rompe la tabla" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  lock_remoto muni-graneros/atencionvecino develop muni-graneros/laravel-muni-mfa '1.2.0|<script>'
  tags muni-graneros/laravel-muni-mfa v1.26.0
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"| atencionvecino | muni-graneros/laravel-muni-mfa | invalida | 1.26.0 | desconocido | remoto:develop |"* ]]
  [[ "$output" != *"<script>"* ]]
}

@test "lock hostil: un nombre con salto de línea final no pasa el filtro ni corta la corrida" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  lock_remoto muni-graneros/atencionvecino develop $'muni-graneros/laravel-muni-mfa\n' v1.0.0
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"| atencionvecino | sin-paquetes |"* ]]
  [[ "$output" == *"Atrasos con aviso: 0"* ]]
}

@test "--menores 3 sube el umbral: menor (3) deja de avisar" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni --menores 3
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"aviso: más de 3 menores o cualquier mayor"* ]]
  [[ "$output" == *"| atencionvecino | muni-graneros/laravel-muni-shared | 1.23.0 | 1.26.2 | menor (3) | remoto:develop |"* ]]
  [[ "$output" == *"Atrasos con aviso: 1"* ]]
}

@test "json: estructura estable y valores tipados" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni --formato json
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  jq -e '.entidad == "muni" and .cuenta == "muni-graneros" and .fecha == "2026-11-28"
         and .origen_lock == "remoto" and .umbral_menores == 2 and .incompleta == false
         and (.filas | length) == 4 and .sin_datos == []' <<<"$output"
  jq -e '.filas[1] == {sistema:"atencionvecino",paquete:"muni-graneros/laravel-muni-shared",instalada:"1.23.0",ultima:"1.26.2",nivel:"menor",menores:3,origen:"remoto:develop",aviso:true}' <<<"$output"
  jq -e '.filas[3].nivel == "mayor" and .filas[3].aviso == true and .filas[0].aviso == false' <<<"$output"
}

@test "json: incompleta y sin_datos se reflejan" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  falla_api muni-graneros/atencionvecino
  run --separate-stderr "$MATRIZ" --entidad muni --formato json
  [ "$status" -eq 4 ]
  jq -e '.incompleta == true and .sin_datos == [{sistema:"atencionvecino",motivo:"sin-lock"}] and .filas == []' <<<"$output"
}

@test "sin token de la cuenta: sale 1 sin llamar a la API" {
  mundo_muni
  : > "$STUB_GH_DIR/sin-token-muni-graneros"
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"sin token de gh para muni-graneros"* ]]
  [ "$(grep -c ' gh api ' "$STUB_LOG")" -eq 0 ]
}

@test "personal: cuenta buguenocesar92, repos hefesto-laravel-* y el checkout muni en ~/Dev/personal se omite" {
  mundo_personal
  run --separate-stderr "$MATRIZ" --entidad personal
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  grep -qxF 'GH_TOKEN= gh auth token --user buguenocesar92' "$STUB_LOG"
  [ "$(grep ' gh api ' "$STUB_LOG" | grep -vc '^GH_TOKEN=tok-buguenocesar92-SECRETO gh api ')" -eq 0 ]
  [[ "$stderr" == *"aviso: omitido: cas-graneros (origin de otra cuenta)"* ]]
  [[ "$output" == *"# Matriz de paquetes compartidos — personal (2026-11-28)"* ]]
  [[ "$output" == *"Cuenta: buguenocesar92"* ]]
  [[ "$output" == *"| hefesto-cotizador | hefesto/laravel-shared | 0.1.0 | 0.2.0 | menor (1) | remoto:develop |"* ]]
  [[ "$output" == *"| hefesto-cotizador | hefesto/laravel-ui | 0.1.0 | 0.2.0 | menor (1) | remoto:develop |"* ]]
  grep -qF 'repos/buguenocesar92/hefesto-laravel-ui/tags' "$STUB_LOG"
  run ! grep -q 'muni-graneros' "$STUB_LOG"
}

@test "muni: la corrida muni nunca toca ~/Dev/personal ni la cuenta personal" {
  mundo_muni
  mundo_personal
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [[ "$output" == *"| atencionvecino |"* ]]
  [[ "$output" != *"hefesto"* ]]
  grep -qxF 'GH_TOKEN= gh auth token --user muni-graneros' "$STUB_LOG"
  run ! grep -q 'buguenocesar92\|hefesto' "$STUB_LOG"
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh matriz-paquetes 2 --rojo 'bats tests/matriz-paquetes.bats'`
→ fallan los tests nuevos (el flujo aún no consulta la API).

Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh matriz-paquetes 2 'bats tests/matriz-paquetes.bats && shellcheck -x matriz-paquetes tests/matriz-paquetes-ayudante.bash'`
→ todos `ok` (Tareas 1-2), exit 0.

Criterios: tests de las Tareas 1-2 en verde; `shellcheck -x` limpio; commit
`feat(matriz-paquetes): lock de develop por API con respaldo local explícito y salida md/json`
(`git commit --only -- matriz-paquetes tests/matriz-paquetes.bats`).

## Tarea 3 — `--aviso` por Telegram y `--reporte` en ~/Dev/reports

Archivos: `matriz-paquetes`, `tests/matriz-paquetes.bats` (agregar al final).

Alcance: pasos 9 (`--reporte`), 10 y 11 completos.

Tests (agregar exactos):

```bash
@test "aviso: manda una línea con solo nombres y versiones de los que ameritan aviso" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni --aviso
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(wc -l < "$AVISO_LOG")" -eq 1 ]
  [ "$(cat "$AVISO_LOG")" = "matriz-paquetes muni: 2 atrasado(s) (más de 2 menores o mayor): atencionvecino laravel-muni-shared 1.23.0→1.26.2 menor; feria-graneros laravel-muni-ui 0.9.1→1.0.0 mayor" ]
  run ! grep -q SECRETO "$AVISO_LOG"
}

@test "aviso: sin atrasos que lo ameriten no llama a Telegram" {
  sistema muni atencionvecino https://github.com/muni-graneros/atencionvecino.git
  lock_remoto muni-graneros/atencionvecino develop muni-graneros/laravel-muni-mfa v1.26.0
  tags muni-graneros/laravel-muni-mfa v1.26.0 v1.26.1
  run --separate-stderr "$MATRIZ" --entidad muni --aviso
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ ! -e "$AVISO_LOG" ]
  [[ "$stderr" == *"aviso: nada que avisar"* ]]
}

@test "aviso: sin --aviso nunca se llama a Telegram aunque haya atrasos" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ ! -e "$AVISO_LOG" ]
}

@test "aviso: si Telegram falla sale 1 con la matriz ya impresa" {
  mundo_muni
  export STUB_AVISO_RC=1
  run --separate-stderr "$MATRIZ" --entidad muni --aviso
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"error: no se pudo enviar el aviso por Telegram"* ]]
  [[ "$output" == *"Atrasos con aviso: 2"* ]]
}

@test "aviso: más de 15 atrasados se truncan con «y N más»" {
  for i in $(seq -w 1 20); do
    sistema muni "s$i" "https://github.com/muni-graneros/s$i.git"
    lock_remoto "muni-graneros/s$i" develop muni-graneros/laravel-muni-ui v0.9.1
  done
  tags muni-graneros/laravel-muni-ui v1.0.0
  run --separate-stderr "$MATRIZ" --entidad muni --aviso
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(grep -o '→' "$AVISO_LOG" | wc -l)" -eq 15 ]
  [[ "$(cat "$AVISO_LOG")" == "matriz-paquetes muni: 20 atrasado(s) (más de 2 menores o mayor): s01 laravel-muni-ui 0.9.1→1.0.0 mayor;"* ]]
  [[ "$(cat "$AVISO_LOG")" == *"s15 laravel-muni-ui 0.9.1→1.0.0 mayor; y 5 más" ]]
}

@test "aviso: la corrida personal no menciona nada de muni" {
  mundo_muni
  mundo_personal
  lock_remoto buguenocesar92/hefesto-cotizador develop hefesto/laravel-ui v0.1.0
  tags buguenocesar92/hefesto-laravel-ui v1.0.0
  run --separate-stderr "$MATRIZ" --entidad personal --aviso
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(cat "$AVISO_LOG")" = "matriz-paquetes personal: 1 atrasado(s) (más de 2 menores o mayor): hefesto-cotizador laravel-ui 0.1.0→1.0.0 mayor" ]
  run ! grep -q 'muni\|atencionvecino\|feria' "$AVISO_LOG"
}

@test "aviso con --formato json: stdout sigue siendo JSON válido (la salida del aviso va a stderr)" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni --formato json --aviso
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  jq -e '.filas | length == 4' <<<"$output"
  [[ "$stderr" == *"aviso enviado"* ]]
}

@test "reporte: escribe el md en reports/muni con la fecha, 600, y stdout sigue en el formato pedido" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni --reporte --formato json
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  f="$MATRIZ_REPORTES/muni/matriz-paquetes-2026-11-28.md"
  [ -f "$f" ]
  [ "$(head -1 "$f")" = "# Matriz de paquetes compartidos — muni (2026-11-28)" ]
  grep -qxF 'Atrasos con aviso: 2' "$f"
  [ "$(stat -c %a "$f")" = "600" ]
  jq -e '.entidad == "muni"' <<<"$output"
  [[ "$stderr" == *"reporte: $f"* ]]
  [ ! -e "$MATRIZ_REPORTES/personal" ]
}

@test "reporte: la corrida personal escribe en reports/personal y no crea reports/muni" {
  mundo_personal
  run --separate-stderr "$MATRIZ" --entidad personal --reporte
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ -f "$MATRIZ_REPORTES/personal/matriz-paquetes-2026-11-28.md" ]
  [ ! -e "$MATRIZ_REPORTES/muni" ]
}

@test "reporte: dos corridas el mismo día reemplazan el archivo sin dejar temporales" {
  mundo_muni
  run --separate-stderr "$MATRIZ" --entidad muni --reporte
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  run --separate-stderr "$MATRIZ" --entidad muni --reporte --menores 5
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  [ "$(find "$MATRIZ_REPORTES/muni" -mindepth 1 | wc -l)" -eq 1 ]
  grep -qF 'aviso: más de 5 menores o cualquier mayor' "$MATRIZ_REPORTES/muni/matriz-paquetes-2026-11-28.md"
}

@test "secretos: el token no aparece en stdout, stderr, reporte, aviso ni en argv de gh" {
  mundo_muni
  falla_api muni-graneros/laravel-muni-ui
  run --separate-stderr "$MATRIZ" --entidad muni --reporte --aviso
  [ "$status" -eq 4 ]
  sin_secretos
  [ -f "$MATRIZ_REPORTES/muni/matriz-paquetes-2026-11-28.md" ]
  [ -s "$AVISO_LOG" ]
  run ! grep -rq SECRETO "$MATRIZ_REPORTES"
  run ! grep -q SECRETO "$AVISO_LOG"
  [ "$(sed 's/^GH_TOKEN=[^ ]* gh //' "$STUB_LOG" | grep -c SECRETO)" -eq 0 ]
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh matriz-paquetes 3 --rojo 'bats tests/matriz-paquetes.bats'`
→ fallan los tests de aviso/reporte.

Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh matriz-paquetes 3 'bats tests/matriz-paquetes.bats && shellcheck -x matriz-paquetes tests/matriz-paquetes-ayudante.bash'`
→ todos `ok` (Tareas 1-3), exit 0.

Criterios: tests de las Tareas 1-3 en verde, sin ningún `disable=SC2034` provisional de la Tarea 1; commit `feat(matriz-paquetes): aviso por Telegram y reporte md por entidad`
(`git commit --only -- matriz-paquetes tests/matriz-paquetes.bats`).

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh matriz-paquetes final 'set -o pipefail; s="${TMPDIR:-/tmp}/mp-suite-$$.txt"; trap "rm -f \"$s\"" EXIT; bats tests/matriz-paquetes.bats && shellcheck -x matriz-paquetes tests/matriz-paquetes-ayudante.bash && { ~/bin/carga-segura final-matriz -- bats tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/matriz-paquetes/linea-base-rojos.txt && ~/bin/carga-segura rtf-matriz -- ./red-team-fuzzer . && ~/bin/carga-segura upd-matriz -- ./universal-pattern-detector --with-semgrep .'
```

(`grep -q "^1\.\."` exige que la suite completa haya corrido de verdad.) Salida esperada: exit 0 — suite nueva en
verde, `shellcheck` limpio, la suite completa con **exactamente** los rojos de `linea-base-rojos.txt` (ni uno nuevo)
y los dos escáneres sin hallazgo alto. Un hallazgo alto en `matriz-paquetes` se corrige; uno en archivos ajenos se
reporta sin tocarlos.

## Fuera de alcance

- Correr el script contra GitHub real, `gh` real, push, PR, merge, CI (orden del carril). La primera corrida real la
  hace César: `matriz-paquetes --entidad muni --reporte` y `--entidad personal --reporte`.
- Timers, cron, systemd, instalarlo en `~/.local/bin` o en el PATH.
- Paquetes npm: ningún `package.json` de `~/Dev/muni/*` ni `~/Dev/personal/*` declara un paquete compartido propio.
- Paquetes fuera de la familia (`laravel-anonimizacion`, `laravel-arcop-panel`, `openrouter-laravel`), muni-kit/Codelco.
- `~/Dev/personal/cas-graneros` (origin muni en el árbol personal): la corrida personal lo omite y la muni solo recorre
  `~/Dev/muni`; moverlo de carpeta lo decide César.
- Repos muni sin checkout local: el descubrimiento parte de los checkouts de `~/Dev/<entidad>`.
- Abrir PR de actualización de dependencias o tocar `composer.json`/`composer.lock` de ningún sistema.
- Corregir los rojos preexistentes de la suite.

PLAN_LISTO
