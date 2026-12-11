# Plan: `rotar-token-composer <entidad>` (slug `rotar-token-composer`)

Repo `buguenocesar92/scripts` (checkout `~/Dev/scripts`). Worktree `~/ai-worktrees/scripts-rotar-token`, rama
`feature/rotar-token-composer` desde `origin/main` (842bda8). Ítem 5 de la lista de automatización (28-nov).

Objetivo: cuando César crea un token nuevo para que Composer baje los paquetes privados en el CI, un solo comando
lo carga como secreto `COMPOSER_GH_TOKEN` en todos los repos de UNA entidad que ya lo usan, purga las cachés que se
configuren, comprueba que el token nuevo baja de verdad cada paquete privado que piden los `composer.lock` y avisa
por Telegram. Un modo aparte (`--vencimiento`), pensado para un timer que NO se instala acá, avisa cuando el token
está por vencer.

## Diagnóstico

- No existe nada equivalente: `grep -rn COMPOSER_GH_TOKEN ~/Dev/scripts` no encuentra nada (fuera de `.git`). Hay
  piezas que se reúsan como patrón (no por `source`, ver abajo):
  - `publicar-ramas/lib.sh:23-31` `dueno_de_url`: lista blanca de las dos cuentas (`muni-graneros|buguenocesar92`)
    con regex anclada. Mismo criterio para validar la entidad.
  - `publicar-ramas/lib.sh:99-115` `preparar_auth`: token de la cuenta dueña con `gh auth token --user <cuenta>`,
    `</dev/null`, solo en memoria. Igual acá.
  - `ci-xeon/cve-merge-gate:709`: `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent ... gh auth token --user` para
    que `gh` no se cuelgue esperando el llavero (gotcha de la skill bash-bats). Igual acá, más `timeout 20`.
  - `avisar-telegram.sh:1-14` (instalado como `~/.local/bin/avisar-telegram`): un argumento de texto, rc≠0 si no
    pudo mandar. Regla del propio script: solo estados, nombres y conteos.
  - `publicar-ramas/tests/ayudante.bash:6-55`: patrón de suites bats del repo (`preparar_entorno`, stubs en
    `$BATS_TEST_TMPDIR/bin`, `STUB_LOG`, binarios inyectables por `*_BIN`).
- **Por qué no se hace `source publicar-ramas/lib.sh`**: al cargarse exporta `CLAUDE_SESSION_WHO` (`lib.sh:17`) y
  fija rutas de publicación (`PR_*`); arrastrarlo para dos funciones de cinco líneas acopla dos herramientas sin
  relación. Se escribe una `lib.sh` propia y chica.
- **Trampa de `gh auth token`**: si el entorno ya trae `GH_TOKEN`/`GITHUB_TOKEN`, `gh auth token --user X` devuelve
  ese valor y no el de la cuenta X → mezcla de entidades. Se llama con `env -u GH_TOKEN -u GITHUB_TOKEN`.
- **Secretos de Dependabot**: un repo puede tener `COMPOSER_GH_TOKEN` también como secreto de Dependabot
  (`gh secret list --app dependabot`); si se rota solo el de Actions, Dependabot queda con el viejo. Se revisan las
  dos apps y se actualiza en cada una donde ya exista.
- **Orden seguro**: primero se verifica TODO (listar secretos, leer locks, zipball de cada paquete con el token
  nuevo) y solo si todo salió bien se escriben secretos. Un token nuevo sin acceso a un paquete rompería el CI de
  todos los repos: se aborta sin tocar nada.
- **Formato real de `composer.lock`** (paquete privado servido desde GitHub): `dist.url` =
  `https://api.github.com/repos/<dueño>/<repo>/zipball/<sha>`, `dist.reference` = `<sha>`; `source.url` =
  `https://github.com/<dueño>/<repo>.git` o `git@github.com:<dueño>/<repo>.git`. Un paquete `dev-*` puede no traer
  `dist`. El zipball se pide SIEMPRE a `https://api.github.com/repos/<dueño>/<repo>/zipball/<ref>` armado con valores
  validados por regex, nunca a la URL tal como viene en el lock (SSRF / exfiltración del token).
- `gh 2.106.0`: `gh secret set NOMBRE -R o/r [--app actions|dependabot]` lee el valor por stdin si no hay `--body`;
  `gh secret list --json name`; `gh cache list --key <prefijo> --limit N --json id,key`; `gh cache delete <id> -R`.
- Herramientas: bats 1.13.0, shellcheck 0.9.0, jq 1.8.1 (de sistema).
- Línea base: `bats publicar-ramas/tests` → `1..55`, 55 ok. `~/Dev/scripts` no tiene Makefile; la suite nueva vive
  en `rotar-token-composer/tests/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un script lineal de una pasada (validar → verificar →
  escribir → informar) con una biblioteca de funciones puras; no hay familias de algoritmos intercambiables ni
  jerarquías que lo justifiquen.

## Contrato

### Archivos nuevos

```
rotar-token-composer/
  rotar-token-composer      # ejecutable (chmod 755), set -euo pipefail, carga lib.sh por su ruta real
  lib.sh                    # funciones; no ejecuta nada al cargarse ni fija opciones de shell
  tests/ayudante.bash
  tests/stubs/gh            # chmod 755
  tests/stubs/curl          # chmod 755
  tests/stubs/avisar        # chmod 755
  tests/lib.bats
  tests/rotar.bats
  tests/ejecutar.bats
  tests/vencimiento.bats
```

`rotar-token-composer` carga la biblioteca con
`source "$(dirname "$(readlink -f "${BASH_SOURCE[0]}")")/lib.sh"` (funciona aunque se enlace en `~/.local/bin`).
Identificadores de shell en español, como el resto del repo.

### Uso

```
rotar-token-composer <entidad> --token-archivo <ruta> [--ejecutar] [--vence AAAA-MM-DD]
rotar-token-composer <entidad> --vencimiento [--dias N]
rotar-token-composer <entidad> --registrar-vencimiento AAAA-MM-DD
```

- `<entidad>` es SIEMPRE el primer argumento y debe ser `muni-graneros` o `buguenocesar92` (es a la vez la cuenta de
  `gh`, el dueño de los repos y el dueño de los paquetes privados que se verifican). Cualquier otra →
  `error: entidad no admitida: <x> (muni-graneros|buguenocesar92)` y **salida 2**, sin llamar a nada.
- Sin argumentos → `uso: ...` por stderr, salida 2.
- Opción desconocida → `error: opción desconocida: <opción> (el token nunca va por argumento: usa --token-archivo)`,
  salida 2. El mensaje muestra solo el nombre de la opción, nunca el valor siguiente.
- Rotación sin `--token-archivo` → `error: falta --token-archivo`, salida 2.
- `--vence` y `--registrar-vencimiento` con fecha inválida → `error: fecha inválida: <valor> (AAAA-MM-DD)`, salida 2.
- `--dias` con valor que no calza `^[0-9]{1,3}$` → error, salida 2.
- Mezclar modos (`--vencimiento` o `--registrar-vencimiento` junto con `--token-archivo`, o ambos entre sí) →
  `error: modos incompatibles`, salida 2.
- Salidas: 0 todo bien · 1 fallo (archivo inseguro, verificación fallida, secreto o caché no actualizados, aviso de
  vencimiento no enviado) · 2 uso incorrecto.

### Variables sobreescribibles (las usan los tests)

- `GH_BIN` (defecto `gh`), `CURL_BIN` (defecto `curl`), `AVISAR_BIN` (defecto `avisar-telegram`).
- `RTC_CONFIG_DIR` (defecto `${XDG_CONFIG_HOME:-$HOME/.config}/rotar-token-composer`).
- `RTC_HOY` (defecto `$(date +%F)`): fecha de hoy para `--vencimiento`.
- `RTC_UID` (defecto `$(id -u)`, leído DENTRO de `rtc_archivo_seguro` en cada llamada): uid dueño esperado.
- El host de la API (`api.github.com`) NO es configurable.

### Configuración por entidad (`$RTC_CONFIG_DIR/<entidad>/`, directorio 700)

- `caches.tsv` (opcional; si no existe no se purga nada): se lee como DATOS, nunca con `source`. Debe pasar
  `rtc_archivo_seguro` (regular, no enlace, del usuario, 600 o más cerrado). Líneas vacías y las que empiezan con
  `#` se ignoran. Cada línea: `<repo> <prefijo>` separados por espacios o tabuladores (`read -r repo prefijo resto`),
  `resto` vacío; `repo` calza `^([A-Za-z0-9._-]{1,100}|\*)$` (`*` = todos los repos de la entidad) y `prefijo`
  calza `^[A-Za-z0-9._-]{1,100}$`. Cualquier otra cosa → `error: <archivo> línea <n> inválida` y salida 1 ANTES de
  llamar a `gh`. Ejemplo: `* composer-` purga en todos los repos las cachés cuya clave empieza por `composer-`.
- `vencimiento`: una línea `AAAA-MM-DD`, archivo 600. Lo escribe `--registrar-vencimiento` (o `--vence` tras una
  rotación exitosa) de forma atómica: `mkdir -p` + `chmod 700` del directorio, `mktemp` en ese mismo directorio,
  `chmod 600`, `mv -f`. Si la ruta destino ya existe y es un enlace simbólico → error y salida 1 sin escribir.

### Funciones de `lib.sh`

Todas escriben sus errores por stderr con `printf 'error: %s\n'` y nunca imprimen el token.

- `rtc_entidad_valida <e>`: rc 0 solo para `muni-graneros` y `buguenocesar92` (comparación exacta).
- `rtc_archivo_seguro <ruta> <descripción>`: rc 0 si es archivo regular, no enlace simbólico, del uid
  `${RTC_UID:-$(id -u)}` y con `(modo & 077) == 0`. Mensajes (rc 1):
  - `<descripción> es un enlace simbólico: <ruta>` (se comprueba PRIMERO, con `-L`)
  - `<descripción> no existe o no es un archivo regular: <ruta>`
  - `<descripción> no pertenece al usuario actual: <ruta>`
  - `<descripción> tiene permisos <modo>; debe ser 600 o más cerrado: <ruta>` (`<modo>` de `stat -c %a`)
- `rtc_leer_token <ruta>`: `rtc_archivo_seguro <ruta> "el archivo del token"`; lee la primera línea con
  `IFS= read -r` (acepta archivo sin salto final), quita un `\r` final y deja el valor en la variable global
  `RTC_TOKEN` (NO exportada, nada por stdout). Valor que no calce `^[A-Za-z0-9_]{20,255}$` →
  `error: el archivo del token no contiene un token válido: <ruta>` y rc 1 (sin mostrar el contenido).
- `rtc_paquetes_privados <dueño> <lock>`: lee el lock con jq; lock que no es JSON → rc 1. Para cada paquete de
  `.packages[]?` y `."packages-dev"[]?` toma `dist.url`, `source.url` y `ref = dist.reference // source.reference`.
  El paquete es de `<dueño>` si (comparando el dueño en minúsculas):
  - `dist.url` calza `^https://api\.github\.com/repos/([A-Za-z0-9-]+)/([A-Za-z0-9._-]+)/zipball/`, o si no,
  - `source.url` calza `^(https://github\.com/|git@github\.com:|ssh://git@github\.com/)([A-Za-z0-9-]+)/([A-Za-z0-9._-]+)$`
    (al nombre se le quita un `.git` final).
  Para los paquetes del dueño, `ref` debe calzar `^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$`; si no → rc 1
  (`error: referencia inválida en el lock para <dueño>/<paquete>`). Imprime `<dueño>/<paquete><TAB><ref>`, una línea
  por par, `LC_ALL=C sort -u`. Los paquetes de otros dueños o de otros hosts se ignoran. Lock sin paquetes → rc 0
  sin salida.
- `rtc_leer_caches <archivo> <repo>`: archivo inexistente → rc 0 sin salida. Si existe: `rtc_archivo_seguro
  <archivo> "el archivo de cachés"` y valida TODAS las líneas (formato de arriba); imprime los prefijos de las líneas
  cuyo repo es `<repo>` o `*`, en orden de aparición y sin duplicados.
- `rtc_fecha_valida <f>`: rc 0 si calza `^[0-9]{4}-[0-9]{2}-[0-9]{2}$` y `date -ud "$f" +%F` devuelve lo mismo.
- `rtc_dias_hasta <fecha> <hoy>`: imprime `(epoch_utc(fecha) - epoch_utc(hoy)) / 86400` (entero, puede ser negativo).
- `rtc_zipball <dueño/paquete> <ref>`: valida `^[A-Za-z0-9-]+/[A-Za-z0-9._-]+$` y la regex de `ref` de arriba (si
  no, rc 1 sin llamar a curl). Ejecuta EXACTAMENTE
  `printf 'header = "Authorization: Bearer %s"\n' "$RTC_TOKEN" | "$CURL_BIN" -sS -o /dev/null -w '%{http_code}' --max-time 20 --proto =https -K - "https://api.github.com/repos/<dueño/paquete>/zipball/<ref>"`
  (la URL es el ÚLTIMO argumento; sin `-L`: un 302 se informa tal cual). Captura con `|| true`; si lo capturado no
  calza `^[0-9]{3}$` imprime `000`. Imprime solo el código.

### Llamadas a `gh` (argv exacto; los stubs y los tests dependen de él)

Todas con `GH_TOKEN="$CUENTA_TOKEN"` en el entorno de ESA llamada (nunca exportado globalmente) y `</dev/null`,
salvo `secret set`, que recibe el token nuevo por stdin:

1. Token de la cuenta: `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent timeout 20 env -u GH_TOKEN -u GITHUB_TOKEN "$GH_BIN" auth token --user <e>`. Vacío o rc≠0 → `error: no hay token de gh para la cuenta <e>`, salida 1.
2. `"$GH_BIN" repo list <e> --limit 1000 --no-archived --json nameWithOwner`. Se quedan solo los `nameWithOwner`
   que empiezan exactamente por `<e>/` y cuyo nombre calza `^[A-Za-z0-9._-]{1,100}$`. Rc≠0 → salida 1.
3. Por repo y por app (`actions` y luego `dependabot`): `"$GH_BIN" secret list -R <e>/<r> --app <app> --json name`;
   el secreto existe si algún `.name` es exactamente `COMPOSER_GH_TOKEN`. Rc≠0 → el repo queda `fallo` con
   `motivo=listar-secretos` (y no se consultan más apps de ese repo).
4. Solo para repos con el secreto en alguna app:
   `"$GH_BIN" api repos/<e>/<r>/contents/composer.lock -H 'Accept: application/vnd.github.raw'` a un temporal (0600,
   en un `mktemp -d` con `trap` de limpieza). Rc≠0 con `HTTP 404` en stderr → el repo no tiene lock (0 paquetes,
   no es fallo). Otro rc≠0, o `rtc_paquetes_privados` con rc 1 → `fallo`, `motivo=leer-lock`.
5. `--ejecutar`, por repo y app con el secreto: `printf '%s' "$RTC_TOKEN" | GH_TOKEN="$CUENTA_TOKEN" "$GH_BIN" secret set COMPOSER_GH_TOKEN -R <e>/<r> --app <app>`.
6. `--ejecutar`, tras actualizar TODAS las apps del repo sin error, por cada prefijo de `rtc_leer_caches`:
   `"$GH_BIN" cache list -R <e>/<r> --key <prefijo> --limit 100 --json id,key`; se borran los `id` cuya `key`
   empieza por el prefijo (filtro propio con jq `startswith`) y cuyo id calza `^[0-9]+$` (si alguno no calza → la
   caché del repo queda `fallo` y no se borra ese id): `"$GH_BIN" cache delete <id> -R <e>/<r>`.

### Flujo de la rotación

1. Argumentos, entidad, `rtc_leer_token`, validación completa de `caches.tsv` (con `rtc_leer_caches <archivo> '*'`
   descartando la salida) — todo esto antes de cualquier llamada a `gh`.
2. Token de la cuenta, lista de repos, secretos por repo/app, locks y paquetes privados por repo.
3. Verificación: un `rtc_zipball` por par `<paquete> <ref>` distinto (de todos los repos juntos). `200` o `302` → OK;
   cualquier otro código → `FALLO`.
4. Si hubo algún repo en `fallo` o algún paquete en `FALLO` → **ABORTADO**: no se escribe ningún secreto ni se purga
   nada; los repos con el secreto y sin error quedan `estado=abortado caches=omitida`; se imprime el informe; con `--ejecutar` se
   avisa por Telegram; salida 1 (también en modo seco).
5. Modo seco (por defecto, sin `--ejecutar`): no escribe secretos, no purga, no avisa por Telegram, no registra
   `--vence`. Repos con el secreto: `estado=seco`, `caches=seco` si tienen prefijos y `caches=ninguna` si no.
6. `--ejecutar`: pasos 5 y 6 de las llamadas. Repo `actualizado` si todas sus apps se actualizaron y sus cachés
   (si las hay) se purgaron sin error; si falló un `secret set` → `estado=fallo caches=omitida` (no se purga); si
   falló la caché → `estado=fallo caches=fallo`. Los demás repos siguen.
7. `--vence <f>` con `--ejecutar` y 0 fallos → registra `<f>` (mismo código que `--registrar-vencimiento`).
8. Aviso (solo `--ejecutar`) con `"$AVISAR_BIN" "<texto>"`; si falla →
   `aviso: no se pudo avisar por Telegram` por stderr, sin cambiar la salida.

### Informe (stdout, en este orden: repos, paquetes, resumen)

```
repo <r> apps=<actions|dependabot|actions,dependabot> paquetes=<n> estado=<seco|actualizado|abortado|fallo> caches=<ninguna|seco|<n>|omitida|fallo>
repo <r> estado=fallo motivo=listar-secretos
repo <r> apps=<...> estado=fallo motivo=leer-lock
paquete <dueño>/<paquete>@<primeros 12 de ref> zipball=<código> <OK|FALLO> repos=<r1,r2,...>
resumen entidad=<e> modo=<seco|ejecutar> repos=<repos con el secreto> actualizados=<X> fallidos=<Y> paquetes=<P> sin_acceso=<Q>
```

- Solo aparecen repos con el secreto o con `fallo`. `paquetes=<n>` cuenta los pares distintos de ese repo.
  `caches=<n>` es la cantidad borrada (puede ser 0). Los `repos=` de cada paquete en el orden de la lista de repos.
- `fallidos` = repos en `fallo` (por cualquier motivo). `paquetes` = pares distintos verificados; `sin_acceso` =
  los que dieron `FALLO`.

### Textos de Telegram (exactos; sin token, solo nombres y conteos)

- Éxito o fallos parciales: `rotar-token-composer <e>: <X>/<N> repos actualizados, <P> paquetes con acceso, <Y> fallos`
  y, si `Y>0`, se agrega `; fallidos: <r1,r2,...>`.
- Abortado: `rotar-token-composer <e>: ABORTADO en la verificación (<Q> paquetes sin acceso, <R> repos con error); no se actualizó ningún secreto`.
- Vencimiento: `rotar-token-composer <e>: COMPOSER_GH_TOKEN vence el <f> (faltan <d> días)` y
  `rotar-token-composer <e>: COMPOSER_GH_TOKEN VENCIDO el <f> (hace <d> días)` (`<d>` positivo).

### `--vencimiento [--dias N]` y `--registrar-vencimiento <f>` (no llaman a `gh` ni piden token)

- `--registrar-vencimiento <f>`: escribe el archivo (ver Configuración) e imprime
  `vencimiento registrado entidad=<e> fecha=<f>`; salida 0.
- `--vencimiento`: archivo inexistente → `error: no hay fecha de vencimiento registrada para <e> (usa --registrar-vencimiento AAAA-MM-DD)`, salida 1.
  `rtc_archivo_seguro <archivo> "el archivo de vencimiento"` falla → salida 1. Contenido que no pasa
  `rtc_fecha_valida` → `error: fecha de vencimiento inválida en <ruta>`, salida 1.
  `d = rtc_dias_hasta <f> $RTC_HOY`, umbral `N` (defecto 14):
  - `d < 0` → stdout `vencido fecha=<f> dias=<d>` y aviso VENCIDO.
  - `0 ≤ d ≤ N` → stdout `por-vencer fecha=<f> dias=<d>` y aviso de vence.
  - `d > N` → stdout `vigente fecha=<f> dias=<d>`, sin aviso.
  Salida 0; 1 si el aviso falló (para que un timer lo deje a la vista).

## Reglas para el constructor (todas las tareas)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Trabaja solo en este worktree y solo en
  `rotar-token-composer/`. TDD: escribe primero el test de la tarea tal cual está acá, córrelo rojo con
  `verificar.sh ... --rojo`, implementa lo mínimo, córrelo verde con `verificar.sh`, `shellcheck -x` limpio y
  `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA).
- Los tests no tocan red ni GitHub ni rutas reales: `GH_BIN`/`CURL_BIN`/`AVISAR_BIN` apuntan a los stubs y en el
  `PATH` hay `gh`, `curl` y `avisar-telegram` que solo registran `PROHIBIDO` y salen 97.
- No cambies los tests del plan para hacerlos pasar. Si uno es imposible, deja `bloqueo.md` con el porqué.
- Nada de push, PR, `gh` real, timers, systemd ni cron. No toques otras carpetas del repo ni la skill del arquitecto.
- Nunca `eval`, `bash -c` con datos, `source` de configuración, ni el token en argv, entorno de hijos, logs o salida.

## Tarea 1: `lib.sh`, stubs y ayudante de tests

Archivos: `rotar-token-composer/lib.sh`, `rotar-token-composer/tests/ayudante.bash`,
`rotar-token-composer/tests/stubs/{gh,curl,avisar}`, `rotar-token-composer/tests/lib.bats`.
Implementa las funciones de `lib.sh` del Contrato. Los stubs y el ayudante se copian TAL CUAL (los usan las tareas
siguientes).

`rotar-token-composer/tests/stubs/gh`:

```bash
#!/usr/bin/env bash
# stub de gh para rotar-token-composer: registra cada llamada (con el GH_TOKEN recibido) y responde desde $FIX.
set -uo pipefail
printf 'gh %s [GH_TOKEN=%s]\n' "$*" "${GH_TOKEN:-}" >> "$STUB_LOG"
env >> "$BATS_TEST_TMPDIR/env-gh.log"
repo="" app=actions clave=""
args=("$@")
for ((i = 0; i < ${#args[@]}; i++)); do
  case "${args[i]}" in
    -R) repo="${args[i + 1]:-}" ;;
    --app) app="${args[i + 1]:-}" ;;
    --key) clave="${args[i + 1]:-}" ;;
  esac
done
plano="${repo//\//__}"
case "${1:-} ${2:-}" in
  "auth token")
    [[ "${3:-}" == --user && -n "${4:-}" && -z "${STUB_GH_SIN_CUENTA:-}" ]] || exit 1
    printf 'cuenta-%s\n' "$4"
    exit 0 ;;
  "repo list")
    if [[ -f "$FIX/repos-${3:-}.json" ]]; then cat "$FIX/repos-$3.json"; else echo '[]'; fi
    exit 0 ;;
  "secret list")
    [[ "${STUB_GH_LIST_FALLA:-}" == "$repo" ]] && { echo "HTTP 500" >&2; exit 1; }
    f="$FIX/secretos/$plano.$app"
    if [[ -f "$f" ]]; then jq -Rn '[inputs | select(length > 0) | {name: .}]' < "$f"; else echo '[]'; fi
    exit 0 ;;
  "secret set")
    [[ "${STUB_GH_SET_FALLA:-}" == "$repo" ]] && { cat > /dev/null; echo "HTTP 403" >&2; exit 1; }
    cat > "$BATS_TEST_TMPDIR/set-$plano.$app.${3:-}"
    exit 0 ;;
  "cache list")
    [[ "${STUB_GH_CACHE_FALLA:-}" == "$repo" ]] && { echo "HTTP 500" >&2; exit 1; }
    f="$FIX/caches/$plano.json"
    if [[ -f "$f" ]]; then jq --arg k "$clave" '[.[] | select((.key | tostring) | startswith($k))]' "$f"; else echo '[]'; fi
    exit 0 ;;
  "cache delete")
    exit 0 ;;
esac
if [[ "${1:-}" == api ]]; then
  r="${2:-}"; r="${r#repos/}"; r="${r%/contents/composer.lock}"; plano="${r//\//__}"
  [[ "${STUB_GH_LOCK_FALLA:-}" == "$r" ]] && { echo "gh: Server Error (HTTP 500)" >&2; exit 1; }
  if [[ -f "$FIX/locks/$plano.json" ]]; then cat "$FIX/locks/$plano.json"; exit 0; fi
  echo "gh: Not Found (HTTP 404)" >&2
  exit 1
fi
echo "stub gh: llamada no prevista: $*" >&2
exit 99
```

`rotar-token-composer/tests/stubs/curl`:

```bash
#!/usr/bin/env bash
# stub de curl: la configuración de -K - llega por stdin y se guarda aparte (es el único sitio con el token).
set -uo pipefail
cfg="$(cat)"
printf 'curl %s\n' "$*" >> "$STUB_LOG"
printf '%s\n' "$cfg" >> "$BATS_TEST_TMPDIR/curl-stdin.txt"
env >> "$BATS_TEST_TMPDIR/env-curl.log"
[[ "${STUB_CURL_RC:-0}" == 0 ]] || exit "$STUB_CURL_RC"
url="${*: -1}"
codigo=200
if [[ -n "${STUB_CURL_CODIGO_PARA:-}" && "$url" == *"/repos/${STUB_CURL_CODIGO_PARA%%=*}/zipball/"* ]]; then
  codigo="${STUB_CURL_CODIGO_PARA#*=}"
fi
printf '%s' "$codigo"
```

`rotar-token-composer/tests/stubs/avisar`:

```bash
#!/usr/bin/env bash
# stub de avisar-telegram: registra el texto y el entorno.
printf 'avisar %s\n' "$*" >> "$STUB_LOG"
env >> "$BATS_TEST_TMPDIR/env-avisar.log"
exit "${STUB_AVISAR_RC:-0}"
```

`rotar-token-composer/tests/ayudante.bash`:

```bash
# ayudante: fixtures de las suites de rotar-token-composer (sin red ni GitHub reales).
# shellcheck shell=bash disable=SC2034
RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"
export RAIZ
R="$RAIZ/rotar-token-composer"
TOKEN_NUEVO="ghp_PRUEBAtokenNUEVO0123456789abcdefXYZ"
SHA1="1111111111111111111111111111111111111111"
SHA2="2222222222222222222222222222222222222222"
SHA3="3333333333333333333333333333333333333333"

preparar_entorno() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  export FIX="$BATS_TEST_TMPDIR/fix"; mkdir -p "$FIX/secretos" "$FIX/locks" "$FIX/caches"
  export RTC_CONFIG_DIR="$BATS_TEST_TMPDIR/config"
  export RTC_HOY=2026-11-28
  unset GH_TOKEN GITHUB_TOKEN RTC_UID STUB_GH_SIN_CUENTA STUB_GH_SET_FALLA STUB_GH_LIST_FALLA STUB_GH_LOCK_FALLA \
        STUB_GH_CACHE_FALLA STUB_CURL_CODIGO_PARA STUB_CURL_RC STUB_AVISAR_RC
  export GH_BIN="$RAIZ/tests/stubs/gh" CURL_BIN="$RAIZ/tests/stubs/curl" AVISAR_BIN="$RAIZ/tests/stubs/avisar"
  local b="$BATS_TEST_TMPDIR/bin" n
  mkdir -p "$b"
  for n in gh curl avisar-telegram; do
    # shellcheck disable=SC2016 # $* y $STUB_LOG deben quedar literales en el script generado
    printf '#!/usr/bin/env bash\necho "PROHIBIDO %s $*" >> "$STUB_LOG"\nexit 97\n' "$n" > "$b/$n"
    chmod +x "$b/$n"
  done
  export PATH="$b:$PATH"
}

escribir_token() {
  TOKEN_ARCHIVO="$BATS_TEST_TMPDIR/token"
  printf '%s\n' "$TOKEN_NUEVO" > "$TOKEN_ARCHIVO"
  chmod 600 "$TOKEN_ARCHIVO"
}

# fixture_muni: 3 repos de muni-graneros + uno ajeno en la lista; app-a y app-c tienen el secreto (app-c también en
# dependabot); app-b no. app-a pide 2 paquetes privados (uno solo por source); app-c repite uno y pide uno ajeno.
fixture_muni() {
  cat > "$FIX/repos-muni-graneros.json" <<'EOF'
[{"nameWithOwner":"muni-graneros/app-a"},{"nameWithOwner":"muni-graneros/app-b"},
 {"nameWithOwner":"muni-graneros/app-c"},{"nameWithOwner":"otra/intrusa"}]
EOF
  printf 'COMPOSER_GH_TOKEN\nOTRO\n' > "$FIX/secretos/muni-graneros__app-a.actions"
  printf 'OTRO\nCOMPOSER_GH_TOKEN_VIEJO\n' > "$FIX/secretos/muni-graneros__app-b.actions"
  printf 'COMPOSER_GH_TOKEN\n' > "$FIX/secretos/muni-graneros__app-c.actions"
  printf 'COMPOSER_GH_TOKEN\n' > "$FIX/secretos/muni-graneros__app-c.dependabot"
  printf 'COMPOSER_GH_TOKEN\n' > "$FIX/secretos/otra__intrusa.actions"
  cat > "$FIX/locks/muni-graneros__app-a.json" <<EOF
{"packages":[
 {"name":"muni-graneros/laravel-muni-shared","version":"1.24.0",
  "source":{"type":"git","url":"https://github.com/muni-graneros/laravel-muni-shared.git","reference":"$SHA1"},
  "dist":{"type":"zip","url":"https://api.github.com/repos/muni-graneros/laravel-muni-shared/zipball/$SHA1","reference":"$SHA1"}},
 {"name":"laravel/framework","version":"v12.0.0",
  "source":{"type":"git","url":"https://github.com/laravel/framework.git","reference":"$SHA3"},
  "dist":{"type":"zip","url":"https://api.github.com/repos/laravel/framework/zipball/$SHA3","reference":"$SHA3"}}
],"packages-dev":[
 {"name":"muni-graneros/muni-ui","version":"dev-main",
  "source":{"type":"git","url":"git@github.com:muni-graneros/muni-ui.git","reference":"$SHA2"}}
]}
EOF
  cat > "$FIX/locks/muni-graneros__app-c.json" <<EOF
{"packages":[
 {"name":"muni-graneros/laravel-muni-shared","version":"1.24.0",
  "dist":{"type":"zip","url":"https://api.github.com/repos/muni-graneros/laravel-muni-shared/zipball/$SHA1","reference":"$SHA1"}},
 {"name":"buguenocesar92/hefesto-x","version":"1.0.0",
  "dist":{"type":"zip","url":"https://api.github.com/repos/buguenocesar92/hefesto-x/zipball/$SHA3","reference":"$SHA3"}}
]}
EOF
}

# fixture_personal: un repo de buguenocesar92 con el secreto; su lock pide un paquete propio y uno de muni.
fixture_personal() {
  echo '[{"nameWithOwner":"buguenocesar92/hefesto-y"}]' > "$FIX/repos-buguenocesar92.json"
  printf 'COMPOSER_GH_TOKEN\n' > "$FIX/secretos/buguenocesar92__hefesto-y.actions"
  cat > "$FIX/locks/buguenocesar92__hefesto-y.json" <<EOF
{"packages":[
 {"name":"buguenocesar92/hefesto-x","dist":{"url":"https://api.github.com/repos/buguenocesar92/hefesto-x/zipball/$SHA3","reference":"$SHA3"}},
 {"name":"muni-graneros/laravel-muni-shared","dist":{"url":"https://api.github.com/repos/muni-graneros/laravel-muni-shared/zipball/$SHA1","reference":"$SHA1"}}
]}
EOF
}

# escribir_caches <entidad> <contenido printf>: caches.tsv 600 de la entidad.
escribir_caches() {
  mkdir -p "$RTC_CONFIG_DIR/$1"
  # shellcheck disable=SC2059 # el contenido es un formato printf a propósito (\n y \t)
  printf "$2" > "$RTC_CONFIG_DIR/$1/caches.tsv"
  chmod 600 "$RTC_CONFIG_DIR/$1/caches.tsv"
}

# sin_secretos: falla si el token nuevo aparece en la salida del run, en las llamadas registradas o en el entorno
# que recibieron gh, curl o avisar (curl-stdin.txt es el único sitio legítimo y no se revisa).
sin_secretos() {
  local f
  [[ "${output:-}" != *"$TOKEN_NUEVO"* ]] || { echo "token en la salida"; return 1; }
  for f in "$STUB_LOG" "$BATS_TEST_TMPDIR"/env-*.log; do
    [[ -f "$f" ]] || continue
    if grep -qF "$TOKEN_NUEVO" "$f"; then echo "token en $f"; return 1; fi
  done
}
```

`rotar-token-composer/tests/lib.bats`:

```bash
#!/usr/bin/env bats
# lib.sh de rotar-token-composer: entidad, archivos 600, token, lock, cachés, fechas y zipball.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  preparar_entorno
  # shellcheck source=../lib.sh
  source "$RAIZ/lib.sh"
}

@test "rtc_entidad_valida acepta solo las dos cuentas de César" {
  rtc_entidad_valida muni-graneros
  rtc_entidad_valida buguenocesar92
  run rtc_entidad_valida otra-org; [ "$status" -eq 1 ]
  run rtc_entidad_valida ""; [ "$status" -eq 1 ]
  run rtc_entidad_valida "muni-graneros/../x"; [ "$status" -eq 1 ]
  run rtc_entidad_valida "Muni-Graneros"; [ "$status" -eq 1 ]
}

@test "rtc_archivo_seguro acepta 600 y 400 y rechaza permisos de grupo u otros con el motivo" {
  f="$BATS_TEST_TMPDIR/a"; echo x > "$f"
  chmod 600 "$f"; rtc_archivo_seguro "$f" "el archivo del token"
  chmod 400 "$f"; rtc_archivo_seguro "$f" "el archivo del token"
  chmod 640 "$f"
  run --separate-stderr rtc_archivo_seguro "$f" "el archivo del token"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"el archivo del token tiene permisos 640; debe ser 600 o más cerrado"* ]]
  chmod 604 "$f"
  run rtc_archivo_seguro "$f" "x"; [ "$status" -eq 1 ]
}

@test "rtc_archivo_seguro rechaza un enlace simbólico aunque apunte a un archivo 600" {
  f="$BATS_TEST_TMPDIR/real"; echo x > "$f"; chmod 600 "$f"
  ln -s "$f" "$BATS_TEST_TMPDIR/enlace"
  run --separate-stderr rtc_archivo_seguro "$BATS_TEST_TMPDIR/enlace" "el archivo del token"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"el archivo del token es un enlace simbólico"* ]]
}

@test "rtc_archivo_seguro rechaza inexistente y directorio" {
  run --separate-stderr rtc_archivo_seguro "$BATS_TEST_TMPDIR/no" "el archivo del token"
  [ "$status" -eq 1 ]; [[ "$stderr" == *"no existe o no es un archivo regular"* ]]
  mkdir "$BATS_TEST_TMPDIR/d"; chmod 700 "$BATS_TEST_TMPDIR/d"
  run rtc_archivo_seguro "$BATS_TEST_TMPDIR/d" "x"; [ "$status" -eq 1 ]
}

@test "rtc_archivo_seguro rechaza un archivo de otro dueño" {
  f="$BATS_TEST_TMPDIR/a"; echo x > "$f"; chmod 600 "$f"
  RTC_UID=99999 run --separate-stderr rtc_archivo_seguro "$f" "el archivo del token"
  [ "$status" -eq 1 ]; [[ "$stderr" == *"no pertenece al usuario actual"* ]]
}

@test "rtc_leer_token deja el token en RTC_TOKEN sin imprimirlo" {
  escribir_token
  run rtc_leer_token "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ]; [ -z "$output" ]
  rtc_leer_token "$TOKEN_ARCHIVO"
  [ "$RTC_TOKEN" = "$TOKEN_NUEVO" ]
  run bash -c 'declare -p RTC_TOKEN 2>/dev/null'
  [ "$status" -ne 0 ]
}

@test "rtc_leer_token acepta un archivo sin salto final y quita el CR" {
  printf '%s\r' "$TOKEN_NUEVO" > "$BATS_TEST_TMPDIR/t"; chmod 600 "$BATS_TEST_TMPDIR/t"
  rtc_leer_token "$BATS_TEST_TMPDIR/t"
  [ "$RTC_TOKEN" = "$TOKEN_NUEVO" ]
}

@test "rtc_leer_token rechaza vacío, corto o con espacios sin mostrar el contenido" {
  local v
  for v in "" "corto_123" "ghp_con espacio_0123456789abcdef"; do
    printf '%s\n' "$v" > "$BATS_TEST_TMPDIR/t"; chmod 600 "$BATS_TEST_TMPDIR/t"
    run --separate-stderr rtc_leer_token "$BATS_TEST_TMPDIR/t"
    [ "$status" -eq 1 ]
    [[ "$stderr" == *"no contiene un token válido"* ]]
    [[ -z "$v" || "$stderr" != *"$v"* ]]
  done
}

@test "rtc_leer_token rechaza permisos abiertos" {
  escribir_token; chmod 644 "$TOKEN_ARCHIVO"
  run rtc_leer_token "$TOKEN_ARCHIVO"
  [ "$status" -eq 1 ]
}

@test "rtc_paquetes_privados devuelve los paquetes de la entidad por dist o por source, ordenados" {
  fixture_muni
  run --separate-stderr rtc_paquetes_privados muni-graneros "$FIX/locks/muni-graneros__app-a.json"
  [ "$status" -eq 0 ]
  [ "$output" = "$(printf 'muni-graneros/laravel-muni-shared\t%s\nmuni-graneros/muni-ui\t%s' "$SHA1" "$SHA2")" ]
}

@test "rtc_paquetes_privados ignora los paquetes de la otra entidad" {
  fixture_muni
  run rtc_paquetes_privados muni-graneros "$FIX/locks/muni-graneros__app-c.json"
  [ "$output" = "$(printf 'muni-graneros/laravel-muni-shared\t%s' "$SHA1")" ]
  run rtc_paquetes_privados buguenocesar92 "$FIX/locks/muni-graneros__app-c.json"
  [ "$output" = "$(printf 'buguenocesar92/hefesto-x\t%s' "$SHA3")" ]
}

@test "rtc_paquetes_privados compara el dueño sin mayúsculas y no acepta hosts parecidos" {
  cat > "$BATS_TEST_TMPDIR/l.json" <<EOF
{"packages":[
 {"name":"a/b","source":{"url":"https://github.com/Muni-Graneros/pkg-a.git","reference":"$SHA1"}},
 {"name":"c/d","dist":{"url":"https://api.github.com.evil.example/repos/muni-graneros/pkg-b/zipball/$SHA2","reference":"$SHA2"}},
 {"name":"e/f","source":{"url":"https://gitlab.com/muni-graneros/pkg-c.git","reference":"$SHA2"}}
]}
EOF
  run rtc_paquetes_privados muni-graneros "$BATS_TEST_TMPDIR/l.json"
  [ "$status" -eq 0 ]
  [ "$output" = "$(printf 'muni-graneros/pkg-a\t%s' "$SHA1")" ]
}

@test "rtc_paquetes_privados falla cerrado con lock que no es JSON o con referencia inválida" {
  echo 'no es json' > "$BATS_TEST_TMPDIR/l.json"
  run rtc_paquetes_privados muni-graneros "$BATS_TEST_TMPDIR/l.json"
  [ "$status" -eq 1 ]
  cat > "$BATS_TEST_TMPDIR/l.json" <<'EOF'
{"packages":[{"name":"x","dist":{"url":"https://api.github.com/repos/muni-graneros/p/zipball/x","reference":"../../evil"}}]}
EOF
  run --separate-stderr rtc_paquetes_privados muni-graneros "$BATS_TEST_TMPDIR/l.json"
  [ "$status" -eq 1 ]; [[ "$stderr" == *"referencia inválida"* ]]
}

@test "rtc_paquetes_privados con un lock sin paquetes no imprime nada" {
  echo '{}' > "$BATS_TEST_TMPDIR/l.json"
  run rtc_paquetes_privados muni-graneros "$BATS_TEST_TMPDIR/l.json"
  [ "$status" -eq 0 ]; [ -z "$output" ]
}

@test "rtc_leer_caches sin archivo no purga nada" {
  run rtc_leer_caches "$BATS_TEST_TMPDIR/no.tsv" app-a
  [ "$status" -eq 0 ]; [ -z "$output" ]
}

@test "rtc_leer_caches devuelve los prefijos del repo y los de *, en orden y sin duplicados" {
  f="$BATS_TEST_TMPDIR/c.tsv"
  printf '# comentario\n\napp-a composer-\n*\tcomposer-\napp-b otro-\napp-a   vendor-php\n' > "$f"; chmod 600 "$f"
  run rtc_leer_caches "$f" app-a
  [ "$status" -eq 0 ]; [ "$output" = "$(printf 'composer-\nvendor-php')" ]
  run rtc_leer_caches "$f" app-c
  [ "$output" = "composer-" ]
}

@test "rtc_leer_caches rechaza líneas inválidas con su número" {
  f="$BATS_TEST_TMPDIR/c.tsv"
  printf 'app-a composer-\napp-a $(rm -rf /)\n' > "$f"; chmod 600 "$f"
  run --separate-stderr rtc_leer_caches "$f" app-a
  [ "$status" -eq 1 ]; [[ "$stderr" == *"línea 2 inválida"* ]]
  printf 'app-a composer- extra\n' > "$f"
  run rtc_leer_caches "$f" app-a; [ "$status" -eq 1 ]
  printf 'solo-repo\n' > "$f"
  run rtc_leer_caches "$f" app-a; [ "$status" -eq 1 ]
}

@test "rtc_leer_caches exige permisos 600" {
  f="$BATS_TEST_TMPDIR/c.tsv"
  printf 'app-a composer-\n' > "$f"; chmod 644 "$f"
  run rtc_leer_caches "$f" app-a
  [ "$status" -eq 1 ]
}

@test "rtc_fecha_valida y rtc_dias_hasta" {
  rtc_fecha_valida 2026-12-12
  run rtc_fecha_valida 2026-02-30; [ "$status" -eq 1 ]
  run rtc_fecha_valida 12-12-2026; [ "$status" -eq 1 ]
  run rtc_fecha_valida "2026-12-12 x"; [ "$status" -eq 1 ]
  run rtc_dias_hasta 2026-12-12 2026-11-28; [ "$output" = 14 ]
  run rtc_dias_hasta 2026-11-27 2026-11-28; [ "$output" = -1 ]
  run rtc_dias_hasta 2027-03-01 2026-11-28; [ "$output" = 93 ]
}

@test "rtc_zipball manda el token por stdin (-K -) a api.github.com y devuelve el código" {
  RTC_TOKEN="$TOKEN_NUEVO"
  run rtc_zipball muni-graneros/muni-ui "$SHA2"
  [ "$status" -eq 0 ]; [ "$output" = 200 ]
  grep -qF "header = \"Authorization: Bearer $TOKEN_NUEVO\"" "$BATS_TEST_TMPDIR/curl-stdin.txt"
  grep -qE -- "-K - https://api\.github\.com/repos/muni-graneros/muni-ui/zipball/$SHA2\$" "$STUB_LOG"
  grep -qF -- "--proto =https" "$STUB_LOG"
  run ! grep -qF -- " -L" "$STUB_LOG"
  sin_secretos
}

@test "rtc_zipball no llama a curl con un nombre o una referencia inválidos" {
  RTC_TOKEN="$TOKEN_NUEVO"
  run rtc_zipball "muni-graneros/x?y=1" "$SHA1"; [ "$status" -eq 1 ]
  run rtc_zipball "muni-graneros/x" "a/../b"; [ "$status" -eq 1 ]
  run rtc_zipball "evil.example/x" "$SHA1"; [ "$status" -eq 1 ]
  run ! grep -q '^curl' "$STUB_LOG"
}

@test "rtc_zipball con curl caído y sin código devuelve 000" {
  RTC_TOKEN="$TOKEN_NUEVO"
  STUB_CURL_RC=7 run rtc_zipball muni-graneros/muni-ui "$SHA2"
  [ "$status" -eq 0 ]; [ "$output" = 000 ]
}
```

Nota sobre `rtc_zipball "evil.example/x"`: el punto no está permitido en el dueño (`^[A-Za-z0-9-]+/`), por eso falla.

Comandos:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 1 --rojo 'bats rotar-token-composer/tests/lib.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 1 'bats rotar-token-composer/tests/lib.bats && shellcheck -x rotar-token-composer/lib.sh rotar-token-composer/tests/stubs/gh rotar-token-composer/tests/stubs/curl rotar-token-composer/tests/stubs/avisar'
```

Salida esperada: `1..22`, 22 ok; shellcheck sin salida; rc 0.

Criterios: ninguna función imprime el token; `RTC_TOKEN` no se exporta; ninguna llamada a curl sin pasar la
validación; `lib.sh` no ejecuta nada al cargarse.

## Tarea 2: `rotar-token-composer` — argumentos, verificación y modo seco

Archivos: `rotar-token-composer/rotar-token-composer` (755), `rotar-token-composer/tests/rotar.bats`.
Implementa el uso, la validación previa, las llamadas 1-4 a `gh`, la verificación de zipballs, el ABORTADO, el modo
seco y el informe. `--ejecutar` en esta tarea puede ya escribir el aviso de ABORTADO (lo prueba el test 12); la
escritura de secretos y cachés es de la Tarea 3.

`rotar-token-composer/tests/rotar.bats`:

```bash
#!/usr/bin/env bats
# rotar-token-composer: argumentos, entidad, archivo del token, verificación de zipballs y modo seco.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  preparar_entorno
  fixture_muni
  escribir_token
}

@test "sin argumentos sale con 2 y no llama a nada" {
  run --separate-stderr "$R"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"uso:"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "una entidad que no es de César sale con 2 sin tocar gh" {
  run --separate-stderr "$R" otra-org --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"entidad no admitida: otra-org"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "el token por argumento se rechaza sin repetirlo" {
  run "$R" muni-graneros --token "$TOKEN_NUEVO"
  [ "$status" -eq 2 ]
  [[ "$output" == *"opción desconocida: --token"* ]]
  sin_secretos
  [ ! -s "$STUB_LOG" ]
}

@test "falta --token-archivo sale con 2" {
  run --separate-stderr "$R" muni-graneros
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"falta --token-archivo"* ]]
}

@test "token con permisos 644: sale 1 con el motivo y no llama a gh" {
  chmod 644 "$TOKEN_ARCHIVO"
  run --separate-stderr "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"debe ser 600 o más cerrado"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "token por enlace simbólico: sale 1 y no llama a gh" {
  ln -s "$TOKEN_ARCHIVO" "$BATS_TEST_TMPDIR/enlace"
  run --separate-stderr "$R" muni-graneros --token-archivo "$BATS_TEST_TMPDIR/enlace"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"enlace simbólico"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "sin token de gh para la cuenta: sale 1 y no lista nada" {
  STUB_GH_SIN_CUENTA=1 run --separate-stderr "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no hay token de gh para la cuenta muni-graneros"* ]]
  run ! grep -q 'secret list' "$STUB_LOG"
}

@test "modo seco por defecto: solo repos de la entidad con el secreto, verifica zipballs y no escribe nada" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=seco caches=ninguna"* ]]
  [[ "$output" == *"repo app-c apps=actions,dependabot paquetes=1 estado=seco caches=ninguna"* ]]
  [[ "$output" != *"repo app-b"* ]]
  [[ "$output" != *"intrusa"* ]]
  [[ "$output" == *"paquete muni-graneros/laravel-muni-shared@111111111111 zipball=200 OK repos=app-a,app-c"* ]]
  [[ "$output" == *"paquete muni-graneros/muni-ui@222222222222 zipball=200 OK repos=app-a"* ]]
  [[ "$output" == *"resumen entidad=muni-graneros modo=seco repos=2 actualizados=0 fallidos=0 paquetes=2 sin_acceso=0"* ]]
  [[ "$output" != *"hefesto-x"* ]]
  [[ "$output" != *"laravel/framework"* ]]
  run ! grep -q 'secret set' "$STUB_LOG"
  run ! grep -q 'cache ' "$STUB_LOG"
  run ! grep -q '^avisar' "$STUB_LOG"
  run ! grep -q 'PROHIBIDO' "$STUB_LOG"
  run ! grep -q 'otra/intrusa' "$STUB_LOG"
  [ "$(grep -c '^curl' "$STUB_LOG")" -eq 2 ]
  grep -qF 'gh repo list muni-graneros --limit 1000 --no-archived --json nameWithOwner' "$STUB_LOG"
  grep -qF 'gh secret list -R muni-graneros/app-c --app dependabot --json name' "$STUB_LOG"
  grep -qF "gh api repos/muni-graneros/app-a/contents/composer.lock -H Accept: application/vnd.github.raw" "$STUB_LOG"
  run ! grep -q 'api repos/muni-graneros/app-b' "$STUB_LOG"
  sin_secretos
}

@test "todas las llamadas a gh usan el token de la cuenta de la entidad" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  local l
  while IFS= read -r l; do
    [[ "$l" == "gh auth token"* ]] && continue
    [[ "$l" == *"[GH_TOKEN=cuenta-muni-graneros]" ]] || { echo "llamada sin la cuenta correcta: $l"; return 1; }
  done < <(grep '^gh ' "$STUB_LOG")
  grep -qF 'gh auth token --user muni-graneros' "$STUB_LOG"
  run ! grep -q 'buguenocesar92' "$STUB_LOG"
}

@test "un GH_TOKEN heredado no se usa para pedir el token de la cuenta" {
  GH_TOKEN=heredado-de-otra-cuenta GITHUB_TOKEN=heredado-2 run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qF 'gh auth token --user muni-graneros [GH_TOKEN=]' "$STUB_LOG"
  run ! grep -q 'GH_TOKEN=heredado' "$STUB_LOG"
}

@test "la entidad buguenocesar92 usa su cuenta y solo sus paquetes" {
  fixture_personal
  run "$R" buguenocesar92 --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"paquete buguenocesar92/hefesto-x@333333333333 zipball=200 OK repos=hefesto-y"* ]]
  [[ "$output" != *"laravel-muni-shared"* ]]
  grep -qF 'gh auth token --user buguenocesar92' "$STUB_LOG"
  run ! grep -q 'muni-graneros' "$STUB_LOG"
}

@test "un paquete sin acceso con el token nuevo aborta antes de tocar secretos, también con --ejecutar" {
  STUB_CURL_CODIGO_PARA="muni-graneros/muni-ui=404" run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 1 ]
  [[ "$output" == *"paquete muni-graneros/muni-ui@222222222222 zipball=404 FALLO repos=app-a"* ]]
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=abortado"* ]]
  [[ "$output" == *"resumen entidad=muni-graneros modo=ejecutar repos=2 actualizados=0 fallidos=0 paquetes=2 sin_acceso=1"* ]]
  run ! grep -q 'secret set' "$STUB_LOG"
  run ! grep -q 'cache ' "$STUB_LOG"
  grep -qxF 'avisar rotar-token-composer muni-graneros: ABORTADO en la verificación (1 paquetes sin acceso, 0 repos con error); no se actualizó ningún secreto' "$STUB_LOG"
  sin_secretos
}

@test "en modo seco un paquete sin acceso sale 1 y no avisa por Telegram" {
  STUB_CURL_CODIGO_PARA="muni-graneros/muni-ui=401" run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 1 ]
  [[ "$output" == *"zipball=401 FALLO"* ]]
  run ! grep -q '^avisar' "$STUB_LOG"
}

@test "un 302 del zipball cuenta como acceso" {
  STUB_CURL_CODIGO_PARA="muni-graneros/muni-ui=302" run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ]
  [[ "$output" == *"paquete muni-graneros/muni-ui@222222222222 zipball=302 OK"* ]]
}

@test "un error al leer un lock (que no es 404) falla cerrado y no escribe secretos" {
  STUB_GH_LOCK_FALLA=muni-graneros/app-c run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 1 ]
  [[ "$output" == *"repo app-c apps=actions,dependabot estado=fallo motivo=leer-lock"* ]]
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=abortado"* ]]
  run ! grep -q 'secret set' "$STUB_LOG"
  grep -qxF 'avisar rotar-token-composer muni-graneros: ABORTADO en la verificación (0 paquetes sin acceso, 1 repos con error); no se actualizó ningún secreto' "$STUB_LOG"
}

@test "un repo con el secreto y sin composer.lock se informa con 0 paquetes y no es fallo" {
  rm "$FIX/locks/muni-graneros__app-c.json"
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"repo app-c apps=actions,dependabot paquetes=0 estado=seco caches=ninguna"* ]]
  [[ "$output" == *"paquete muni-graneros/laravel-muni-shared@111111111111 zipball=200 OK repos=app-a"* ]]
}

@test "un error al listar secretos falla cerrado" {
  STUB_GH_LIST_FALLA=muni-graneros/app-b run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 1 ]
  [[ "$output" == *"repo app-b estado=fallo motivo=listar-secretos"* ]]
  [[ "$output" == *"fallidos=1"* ]]
}

@test "modos incompatibles salen con 2" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --vencimiento
  [ "$status" -eq 2 ]
  [[ "$output" == *"modos incompatibles"* ]]
  [ ! -s "$STUB_LOG" ]
}
```

Nota: el stub registra `"$*"`, por eso `-H 'Accept: application/vnd.github.raw'` aparece sin comillas en el log.

Comandos:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 2 --rojo 'bats rotar-token-composer/tests/rotar.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 2 'bats rotar-token-composer/tests/lib.bats rotar-token-composer/tests/rotar.bats && shellcheck -x rotar-token-composer/rotar-token-composer rotar-token-composer/lib.sh'
```

Salida esperada: `1..40` (22 + 18), todos ok; shellcheck sin salida; rc 0.

Criterios: ninguna llamada a `gh` antes de validar entidad, token y `caches.tsv`; la verificación entera antes de
cualquier escritura; ningún dato de la otra entidad en llamadas, salida ni avisos.

## Tarea 3: `--ejecutar` — secretos por stdin, cachés, aviso y `--vence`

Archivos: `rotar-token-composer/rotar-token-composer`, `rotar-token-composer/tests/ejecutar.bats`.
Implementa las llamadas 5 y 6, los estados `actualizado|fallo` y `caches=<n>|omitida|fallo`, el aviso final y
`--vence`.

`rotar-token-composer/tests/ejecutar.bats`:

```bash
#!/usr/bin/env bats
# rotar-token-composer --ejecutar: secreto por stdin en cada repo/app, purga de cachés, aviso y --vence.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  preparar_entorno
  fixture_muni
  escribir_token
}

@test "--ejecutar actualiza el secreto por stdin en cada repo y app que ya lo tenía, después de verificar" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  local f
  for f in muni-graneros__app-a.actions muni-graneros__app-c.actions muni-graneros__app-c.dependabot; do
    [ "$(cat "$BATS_TEST_TMPDIR/set-$f.COMPOSER_GH_TOKEN")" = "$TOKEN_NUEVO" ] || { echo "mal $f"; return 1; }
  done
  [ ! -e "$BATS_TEST_TMPDIR/set-muni-graneros__app-b.actions.COMPOSER_GH_TOKEN" ]
  [ "$(grep -c 'secret set' "$STUB_LOG")" -eq 3 ]
  grep -qF 'gh secret set COMPOSER_GH_TOKEN -R muni-graneros/app-a --app actions [GH_TOKEN=cuenta-muni-graneros]' "$STUB_LOG"
  grep -qF 'gh secret set COMPOSER_GH_TOKEN -R muni-graneros/app-c --app dependabot [GH_TOKEN=cuenta-muni-graneros]' "$STUB_LOG"
  ultimo_curl="$(grep -n '^curl' "$STUB_LOG" | tail -1 | cut -d: -f1)"
  primer_set="$(grep -n 'secret set' "$STUB_LOG" | head -1 | cut -d: -f1)"
  [ "$ultimo_curl" -lt "$primer_set" ]
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=actualizado caches=ninguna"* ]]
  [[ "$output" == *"repo app-c apps=actions,dependabot paquetes=1 estado=actualizado caches=ninguna"* ]]
  [[ "$output" == *"resumen entidad=muni-graneros modo=ejecutar repos=2 actualizados=2 fallidos=0 paquetes=2 sin_acceso=0"* ]]
  sin_secretos
}

@test "aviso por Telegram con nombres y conteos, nunca el token" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qxF 'avisar rotar-token-composer muni-graneros: 2/2 repos actualizados, 2 paquetes con acceso, 0 fallos' "$STUB_LOG"
  [ "$(grep -c '^avisar' "$STUB_LOG")" -eq 1 ]
  sin_secretos
}

@test "un secret set que falla marca el repo, no purga sus cachés, sigue con los demás y sale 1" {
  escribir_caches muni-graneros '* composer-\n'
  echo '[{"id":11,"key":"composer-abc"}]' > "$FIX/caches/muni-graneros__app-a.json"
  STUB_GH_SET_FALLA=muni-graneros/app-a run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 1 ]
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=fallo caches=omitida"* ]]
  [[ "$output" == *"repo app-c apps=actions,dependabot paquetes=1 estado=actualizado caches=0"* ]]
  [[ "$output" == *"actualizados=1 fallidos=1"* ]]
  run ! grep -q 'cache list -R muni-graneros/app-a' "$STUB_LOG"
  [ -e "$BATS_TEST_TMPDIR/set-muni-graneros__app-c.dependabot.COMPOSER_GH_TOKEN" ]
  grep -qxF 'avisar rotar-token-composer muni-graneros: 1/2 repos actualizados, 2 paquetes con acceso, 1 fallos; fallidos: app-a' "$STUB_LOG"
  sin_secretos
}

@test "purga solo las cachés configuradas, por prefijo y después de actualizar el secreto" {
  escribir_caches muni-graneros 'app-a composer-\n'
  echo '[{"id":11,"key":"composer-abc"},{"id":12,"key":"composer-def"},{"id":13,"key":"npm-xyz"}]' \
    > "$FIX/caches/muni-graneros__app-a.json"
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qF 'gh cache list -R muni-graneros/app-a --key composer- --limit 100 --json id,key [GH_TOKEN=cuenta-muni-graneros]' "$STUB_LOG"
  grep -qF 'gh cache delete 11 -R muni-graneros/app-a [GH_TOKEN=cuenta-muni-graneros]' "$STUB_LOG"
  grep -qF 'gh cache delete 12 -R muni-graneros/app-a [GH_TOKEN=cuenta-muni-graneros]' "$STUB_LOG"
  set_a="$(grep -n 'secret set COMPOSER_GH_TOKEN -R muni-graneros/app-a' "$STUB_LOG" | cut -d: -f1)"
  lista_a="$(grep -n 'cache list -R muni-graneros/app-a' "$STUB_LOG" | cut -d: -f1)"
  [ "$set_a" -lt "$lista_a" ]
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=actualizado caches=2"* ]]
  [[ "$output" == *"repo app-c apps=actions,dependabot paquetes=1 estado=actualizado caches=ninguna"* ]]
  # Las aserciones negativas van al final: `run !` reescribe $output con el del grep.
  run ! grep -q 'cache delete 13' "$STUB_LOG"
  run ! grep -q 'cache list -R muni-graneros/app-c' "$STUB_LOG"
}

@test "en modo seco con cachés configuradas no lista ni borra nada" {
  escribir_caches muni-graneros '* composer-\n'
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=seco caches=seco"* ]]
  run ! grep -q 'cache ' "$STUB_LOG"
}

@test "un id de caché que no es numérico no se borra y marca fallo" {
  escribir_caches muni-graneros 'app-a composer-\n'
  echo '[{"id":"1 -R otra/repo","key":"composer-x"}]' > "$FIX/caches/muni-graneros__app-a.json"
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 1 ]
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=fallo caches=fallo"* ]]
  # La aserción negativa va al final: `run !` reescribe $output con el del grep.
  run ! grep -q 'cache delete' "$STUB_LOG"
}

@test "un fallo al listar cachés marca el repo pero el secreto ya quedó actualizado" {
  escribir_caches muni-graneros 'app-a composer-\n'
  STUB_GH_CACHE_FALLA=muni-graneros/app-a run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 1 ]
  [[ "$output" == *"repo app-a apps=actions paquetes=2 estado=fallo caches=fallo"* ]]
  [ -e "$BATS_TEST_TMPDIR/set-muni-graneros__app-a.actions.COMPOSER_GH_TOKEN" ]
}

@test "un caches.tsv inválido aborta antes de llamar a gh" {
  escribir_caches muni-graneros 'app-a composer- sobra\n'
  run --separate-stderr "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"línea 1 inválida"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "--vence registra la fecha en un archivo 600 solo si la rotación salió entera" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar --vence 2027-02-26
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  v="$RTC_CONFIG_DIR/muni-graneros/vencimiento"
  [ "$(cat "$v")" = 2027-02-26 ]
  [ "$(stat -c %a "$v")" = 600 ]
  [ ! -e "$RTC_CONFIG_DIR/buguenocesar92/vencimiento" ]
}

@test "--vence no registra nada en modo seco ni si hubo fallos" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --vence 2027-02-26
  [ "$status" -eq 0 ]
  [ ! -e "$RTC_CONFIG_DIR/muni-graneros/vencimiento" ]
  STUB_GH_SET_FALLA=muni-graneros/app-a run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar --vence 2027-02-26
  [ "$status" -eq 1 ]
  [ ! -e "$RTC_CONFIG_DIR/muni-graneros/vencimiento" ]
}

@test "--vence con una fecha inválida sale 2 sin llamar a gh" {
  run "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar --vence 2027-02-30
  [ "$status" -eq 2 ]
  [[ "$output" == *"fecha inválida: 2027-02-30"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "si avisar-telegram falla se informa por stderr y la salida no cambia" {
  STUB_AVISAR_RC=1 run --separate-stderr "$R" muni-graneros --token-archivo "$TOKEN_ARCHIVO" --ejecutar
  [ "$status" -eq 0 ]
  [[ "$stderr" == *"aviso: no se pudo avisar por Telegram"* ]]
}
```

Nota (corrección del arquitecto tras la construcción, 28-nov): en la versión sellada a las 16:42 dos tests ponían
`run ! grep …` ANTES de aserciones sobre `$output`; `run` reescribe `$output`, así que eran imposibles. El
constructor lo documentó (`bloqueo-resuelto.md`) y movió esas líneas al final sin cambiar ninguna aserción; este
texto queda igual a lo construido.

Comandos:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 3 --rojo 'bats rotar-token-composer/tests/ejecutar.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 3 'bats rotar-token-composer/tests/lib.bats rotar-token-composer/tests/rotar.bats rotar-token-composer/tests/ejecutar.bats && shellcheck -x rotar-token-composer/rotar-token-composer rotar-token-composer/lib.sh'
```

Salida esperada: `1..52` (22 + 18 + 12), todos ok; shellcheck sin salida; rc 0.

Criterios: el token nuevo solo viaja por stdin de `gh secret set` y de `curl -K -`; ninguna caché se borra sin
prefijo configurado ni en modo seco; `--vence` es atómico y solo tras 0 fallos.

## Tarea 4: `--vencimiento` y `--registrar-vencimiento`

Archivos: `rotar-token-composer/rotar-token-composer`, `rotar-token-composer/tests/vencimiento.bats`.

`rotar-token-composer/tests/vencimiento.bats`:

```bash
#!/usr/bin/env bats
# rotar-token-composer --vencimiento / --registrar-vencimiento: fecha por entidad en un archivo 600, aviso diario.
bats_require_minimum_version 1.5.0
load ayudante

setup() {
  preparar_entorno
  V="$RTC_CONFIG_DIR/muni-graneros/vencimiento"
}

registrar() {
  mkdir -p "$(dirname "$V")"
  printf '%s\n' "$1" > "$V"
  chmod 600 "$V"
}

@test "--registrar-vencimiento escribe la fecha en un archivo 600 de la entidad, en un directorio 700" {
  run "$R" muni-graneros --registrar-vencimiento 2027-02-26
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"vencimiento registrado entidad=muni-graneros fecha=2027-02-26"* ]]
  [ "$(cat "$V")" = 2027-02-26 ]
  [ "$(stat -c %a "$V")" = 600 ]
  [ "$(stat -c %a "$(dirname "$V")")" = 700 ]
  [ ! -e "$RTC_CONFIG_DIR/buguenocesar92/vencimiento" ]
  [ ! -s "$STUB_LOG" ]
}

@test "--registrar-vencimiento con fecha inválida sale 2 y no escribe" {
  run "$R" muni-graneros --registrar-vencimiento 26-02-2027
  [ "$status" -eq 2 ]
  [ ! -e "$V" ]
}

@test "--registrar-vencimiento no escribe a través de un enlace simbólico" {
  mkdir -p "$(dirname "$V")"
  echo original > "$BATS_TEST_TMPDIR/otro"
  ln -s "$BATS_TEST_TMPDIR/otro" "$V"
  run "$R" muni-graneros --registrar-vencimiento 2027-02-26
  [ "$status" -eq 1 ]
  [ "$(cat "$BATS_TEST_TMPDIR/otro")" = original ]
}

@test "--vencimiento sin fecha registrada sale 1 con el motivo" {
  run --separate-stderr "$R" muni-graneros --vencimiento
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no hay fecha de vencimiento registrada para muni-graneros"* ]]
}

@test "vigente: no avisa ni llama a gh" {
  registrar 2027-02-26
  run "$R" muni-graneros --vencimiento
  [ "$status" -eq 0 ]
  [[ "$output" == *"vigente fecha=2027-02-26 dias=90"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "faltan 14 días (umbral por defecto): avisa" {
  registrar 2026-12-12
  run "$R" muni-graneros --vencimiento
  [ "$status" -eq 0 ]
  [[ "$output" == *"por-vencer fecha=2026-12-12 dias=14"* ]]
  grep -qxF 'avisar rotar-token-composer muni-graneros: COMPOSER_GH_TOKEN vence el 2026-12-12 (faltan 14 días)' "$STUB_LOG"
  run ! grep -q '^gh' "$STUB_LOG"
}

@test "15 días no avisa con el umbral por defecto pero sí con --dias 20" {
  registrar 2026-12-13
  run "$R" muni-graneros --vencimiento
  [[ "$output" == *"vigente fecha=2026-12-13 dias=15"* ]]
  [ ! -s "$STUB_LOG" ]
  run "$R" muni-graneros --vencimiento --dias 20
  [ "$status" -eq 0 ]
  [[ "$output" == *"por-vencer fecha=2026-12-13 dias=15"* ]]
  grep -q '^avisar ' "$STUB_LOG"
}

@test "vence hoy cuenta como por vencer" {
  registrar 2026-11-28
  run "$R" muni-graneros --vencimiento
  [[ "$output" == *"por-vencer fecha=2026-11-28 dias=0"* ]]
}

@test "vencido: avisa con los días transcurridos" {
  registrar 2026-11-20
  run "$R" muni-graneros --vencimiento
  [ "$status" -eq 0 ]
  [[ "$output" == *"vencido fecha=2026-11-20 dias=-8"* ]]
  grep -qxF 'avisar rotar-token-composer muni-graneros: COMPOSER_GH_TOKEN VENCIDO el 2026-11-20 (hace 8 días)' "$STUB_LOG"
}

@test "archivo de vencimiento con permisos 644 o contenido inválido sale 1" {
  registrar 2026-12-12; chmod 644 "$V"
  run "$R" muni-graneros --vencimiento
  [ "$status" -eq 1 ]
  registrar "mañana"
  run --separate-stderr "$R" muni-graneros --vencimiento
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"fecha de vencimiento inválida"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "--dias inválido sale 2" {
  registrar 2026-12-12
  run "$R" muni-graneros --vencimiento --dias -3
  [ "$status" -eq 2 ]
  run "$R" muni-graneros --vencimiento --dias abc
  [ "$status" -eq 2 ]
}

@test "si el aviso de vencimiento falla, sale 1 para que el timer lo deje a la vista" {
  registrar 2026-12-01
  STUB_AVISAR_RC=1 run "$R" muni-graneros --vencimiento
  [ "$status" -eq 1 ]
}

@test "cada entidad lee solo su archivo" {
  registrar 2026-12-01
  run --separate-stderr "$R" buguenocesar92 --vencimiento
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"no hay fecha de vencimiento registrada para buguenocesar92"* ]]
  [ ! -s "$STUB_LOG" ]
}
```

Comandos:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 4 --rojo 'bats rotar-token-composer/tests/vencimiento.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer 4 'bats rotar-token-composer/tests/ && shellcheck -x rotar-token-composer/rotar-token-composer rotar-token-composer/lib.sh'
```

Salida esperada: `1..65` (22 + 18 + 12 + 13), todos ok; shellcheck sin salida; rc 0.

Criterios: `--vencimiento` no pide token ni llama a `gh` (apto para un timer sin sesión); escritura atómica 600;
nunca sigue enlaces simbólicos.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rotar-token-composer final 'bats rotar-token-composer/tests/ publicar-ramas/tests/ && shellcheck -x rotar-token-composer/rotar-token-composer rotar-token-composer/lib.sh rotar-token-composer/tests/stubs/gh rotar-token-composer/tests/stubs/curl rotar-token-composer/tests/stubs/avisar && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Salida esperada: `1..120` (65 nuevos + 55 de publicar-ramas, línea base intacta), todos ok; shellcheck sin salida;
ambos escáneres sin hallazgos ALTO; rc 0.

## Fuera de alcance

- Crear o revocar el token en GitHub (lo hace César a mano) y la fecha real de vencimiento (la registra César con
  `--registrar-vencimiento` o `--vence`).
- Instalar el timer/systemd/cron del aviso diario, enlazar el script en `~/.local/bin`, push, PR o cualquier
  llamada real a GitHub. Sugerencia para César cuando lo active: un `.timer` diario por entidad que corra
  `rotar-token-composer <entidad> --vencimiento`.
- Secretos de entorno (`gh secret set --env`) y secretos de organización: las dos cuentas son de usuario.
- Repos archivados (`--no-archived`) y `composer.lock` fuera de la raíz del repo (monorepos).
- Paquetes privados de la OTRA entidad pedidos por un lock: no se verifican con este token (sería mezclar
  entidades); si existen, César decide aparte.
- Más de 1000 repos o 100 cachés por prefijo (hoy son ~30 y ~10).
- Riesgo residual para César: el token nuevo queda en el archivo 600 que él creó; el script no lo borra. Conviene
  `shred -u` tras una rotación exitosa.

PLAN_LISTO
