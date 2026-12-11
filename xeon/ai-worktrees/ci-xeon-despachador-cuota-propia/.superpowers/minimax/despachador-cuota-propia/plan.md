# Plan: despachador con cuota propia (GitHub App) y menos llamadas por vuelta

Repo: `buguenocesar92/ci-xeon` (personal). Worktree: `~/ai-worktrees/ci-xeon-despachador-cuota-propia`,
rama `feature/despachador-cuota-propia`, creada desde `origin/feature/ci-prioridad-deploy-20261129` @ `1e2e078`
(lo que corre en vivo). Slug: `despachador-cuota-propia`.

**Reglas para el constructor (obligatorias):**

- Trabaja SOLO en este worktree. No toques `~/Dev/scripts/ci-xeon` (el vivo), no reinicies ni recargues ningún
  servicio (`systemctl` real prohibido fuera de los falsos de los tests) y no ejecutes `despachador.sh` fuera del arnés.
- **No llames al `gh` real ni a la API de GitHub** (la cuota está agotada): todo se prueba con los falsos del arnés.
- Todo lo pesado (bats, shellcheck, escáneres) va por `~/bin/carga-segura <nombre> -- <comando>`. **Prohibido definir,
  exportar o modificar cualquier variable `CARGA_MAX_*`** (ni `CARGA_MAX_TRABAJOS` ni `CARGA_MAX_HOLGADO`), ni editar
  `~/bin/carga-segura` ni `~/.config/carga-segura.max`. Un trabajo a la vez; si carga-segura espera, se espera.
- No modifiques los tests de aceptación (`tests/test-llamadas-vuelta.bats`, `tests/test-app-token.bats`,
  `tests/ayuda-cuota-propia.bash`), ni este plan, ni nada de `~/.claude/skills/`. Si un test de aceptación te parece
  imposible, escribe `bloqueo.md` con el motivo exacto y para.
- Nunca imprimas, registres ni escribas en disco un token o un JWT. Nunca `set -x` en el código nuevo.
- Commits locales, uno por tarea, con `git commit --only -- <rutas>`; mensajes en español, Conventional Commits,
  **sin atribución a ninguna IA**. Sin push.
- Registra cada verificación con `bash $S/verificar.sh despachador-cuota-propia <N|final> [--rojo] '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).

## Diagnóstico

**Síntoma (2026-11-30).** El pool municipal se congeló por cuota de la API: quedaban 179 llamadas y el guardia reserva
200 por vuelta (`CI_CUOTA_PRESUPUESTO`, `config.sh:188`; guardia en `despachador.sh:501-531`). El despachador usa el
token de la cuenta (`gh auth token --user "$CI_DUENO"`, `despachador.sh:1242`), o sea las 5.000 llamadas/h de
`muni-graneros`, que comparte con ~28 sesiones que usan `gh`.

**Cada llamada a la API por vuelta** (todas pasan por `api()`, `despachador.sh:105-112`, que apunta cada una en
`$ESTADO/gasto-api`, salvo `rate_limit`):

| Dónde | Llamada | Cuántas |
|---|---|---|
| `despachador.sh:383` (`verificar_repos`) | `GET repos/<d>/<r>` (`.private`) | 1 por repo cada `CI_VERDICTO_MAX_S` (1 h) |
| `despachador.sh:503` (`cuota_suficiente`) | `GET rate_limit` | 1 por vuelta; **no gasta cuota** |
| `despachador.sh:573` (`jobs_en_cola`) | `GET repos/<d>/<r>/actions/runs?per_page=30` | 1 por repo privado cada `CI_CACHE_TTL_S` (150 s) |
| `despachador.sh:554` (`jobs_en_cola`) | `GET …/actions/runs/<id>/jobs?per_page=100` | 1 por run activo cada 150 s |
| `despachador.sh:622` (`runners_esperando`) | `GET …/actions/runners?per_page=100` | 1 por repo con cola cada `CI_CACHE_TTL_RUNNERS_S` (60 s) |
| `despachador.sh:1027` (`estado_runner`, desde `limpiar_slots:1176`) | `GET …/actions/runners/<id>` | 1 por slot vivo en CADA vuelta (60 s) |
| `despachador.sh:1197` (`limpiar_slots`) | `GET …/actions/jobs/<id>` | 1 por slot cuyo job ya no figura en curso |
| `despachador.sh:1041` (`estado_run`, desde `revalidar_slot:1114`) | `GET …/actions/runs/<id>` | 1 por slot reservado > 30 min, cada 300 s |
| `despachador.sh:899` (`lanzar`) | `POST …/actions/runners/generate-jitconfig` | 1 por VM arrancada |
| `despachador.sh:914`, `:969`, `:981` | `DELETE …/actions/runners/<id>` | 1 por baja |
| `despachador.sh:970`, `:983` | `GET …/actions/runners/<id>` | sólo tras una baja rechazada |

**Medición de antes (vivo, 2026-11-30 03:31, leyendo `~/.local/state/ci-xeon/gasto-api`, sin gastar cuota):**
1.449 llamadas en la última hora (entre 73 y 150 por tramo de 5 min), con 25 repos privados servidos, 6 slots y ~100
jobs en cola. Casi todas son GET que vuelven a pedir un recurso que no cambió desde la vez anterior.

**Lo que se midió antes de decidir (gh real 2.106.0, dos llamadas a `actions/runs?per_page=1`):**

- La primera respuesta trae `Etag: W/"…"` y `Vary: Accept, Authorization, …`; `X-Ratelimit-Used: 915`.
- La segunda, con `-H 'If-None-Match: <etag>'`: `HTTP/2.0 304 Not Modified`, **`X-Ratelimit-Used: 915` (no gastó)**.
  `gh api -i` imprime la línea de estado y las cabeceras por stdout, escribe `gh: HTTP 304` en stderr y **sale con 1**.
- `Vary: Authorization`: el ETag depende del token. Al cambiar de token (App ↔ cuenta, o al renovar el de la App) la
  primera petición de cada recurso puede costar un 200. Es correcto y barato; no hay que hacer nada especial.

**Decisiones.**

1. **Consultas condicionales en todos los GET repetitivos** (las filas 573, 554, 622, 1027, 1197 y 1041 de la tabla).
   Un 304 significa «el mismo cuerpo que ya tengo»: no cambia ninguna decisión del despachador, sólo quién paga.
2. **GraphQL agrupado: descartado.** GraphQL no expone lo que el despachador necesita de un job (las etiquetas
   `labels`, el `runner_name`, los pasos en curso) ni los runners propios; habría que mantener las llamadas REST de
   todas formas. Y «consultar jobs sólo de los repos con actividad» ya ocurre: los jobs sólo se piden de los runs
   activos, y con la condicional un repo ocioso cuesta 0.
3. **Red de seguridad contra un 304 mentiroso:** un cuerpo guardado hace más de `CI_ETAG_MAX_S` (900 s) se vuelve a
   pedir sin condición. Un 304 equivocado dejaría la cola colgada sin avisar, que es el modo de falla que más daño
   ha hecho en este repo; el costo es de a lo sumo 4 llamadas/h por recurso.
4. **Token propio:** una GitHub App instalada en la cuenta, con cuota aparte (mínimo 5.000/h por instalación). Si no
   hay App o su token falla, se vuelve al token de la cuenta con un aviso en el journal.
5. **Biblioteca de la App: vendorizada, no `source` por ruta.** Se reutiliza `github-app/lib.sh` de
   `buguenocesar92/scripts` PR #25 (rama `feature/github-app-tokens` @ `a37099a`): `gha_validar_entidad`,
   `gha_seguro`, `gha_dir_entidad`, `gha_client_id`, `gha_clave`, `gha_no_compartida`, `gha_jwt`, `gha_api`,
   `gha_revocar`. Se copia SIN MODIFICAR a `vendor/github-app/lib.sh`, con su commit y su sha256 fijados en un test.
   Por qué no `source ~/Dev/scripts/github-app/lib.sh`: (a) el PR #25 no está fusionado y esa ruta no existe en el
   checkout vivo de `~/Dev/scripts` (está en otra rama); (b) ese checkout cambia de rama con las sesiones paralelas, y
   un servicio que arranca VMs con `sudo` no puede depender de qué rama tenga otro repo: perdería el token en silencio;
   (c) una copia exacta y fijada no duplica lógica: es la misma, con la deriva a la vista (el test T6 falla si cambia).
   Lo único que NO se reutiliza es `gha_pedir_token`: está escrito para Composer (pide `contents:read` sobre una lista
   de paquetes y rechaza cualquier otro permiso). El despachador pide otros permisos, así que su petición va en
   `app-token.sh`, armada con las primitivas de la biblioteca.
6. **App aparte de la de Composer, en otro directorio.** La App de Composer (PR #25) vive en
   `~/.config/gh-app/<entidad>/` y su clave se copia a los secretos de los repos. La del despachador necesita
   `Administration: write` (los runners propios de un repo cuelgan de ese permiso): mezclarlas pondría ese permiso al
   alcance de cualquier workflow. Va en `CI_APP_DIR` = `~/.config/gh-app-despachador/<entidad>/`, con las mismas
   reglas (700/600, del usuario, sin enlaces) porque las aplica la misma biblioteca vía `GH_APP_DIR`.
7. **La instancia personal no cambia.** `CI_API_CONDICIONAL` y `CI_APP_TOKEN` vienen encendidos sólo con
   `CI_ENTIDAD=muni`. La personal se coordina con dev-45 y se enciende con dos variables en su `personal.env`.

**Permisos que el despachador usa de verdad** (verificado contra «Permissions required for GitHub Apps» de la
documentación de GitHub): `GET repos/<d>/<r>` → Metadata: read · `actions/runs`, `runs/<id>`, `runs/<id>/jobs`,
`jobs/<id>` → Actions: read · `actions/runners` y `runners/<id>` (GET) → Administration: read ·
`runners/generate-jitconfig` (POST) y `runners/<id>` (DELETE) → Administration: write. `rate_limit` no pide permiso.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en un script de shell (una función que
  envuelve los GET con caché condicional y otra que elige el token); no hay tres casos que justifiquen una jerarquía ni
  un acoplamiento probado que un patrón resuelva.

## Contratos (valen para todas las tareas)

**Variables nuevas de `config.sh`** (mismo estilo que las demás, cada una con su comentario de por qué):

```bash
# Por entidad: encendido en la municipal, apagado en la personal (se coordina aparte).
if [[ "$CI_ENTIDAD" == muni ]]; then
  CI_API_CONDICIONAL="${CI_API_CONDICIONAL:-1}"
  CI_APP_TOKEN="${CI_APP_TOKEN:-auto}"
else
  CI_API_CONDICIONAL="${CI_API_CONDICIONAL:-0}"
  CI_APP_TOKEN="${CI_APP_TOKEN:-0}"
fi
CI_ETAG_MAX_S="${CI_ETAG_MAX_S:-900}"
CI_APP_DIR="${CI_APP_DIR:-$HOME/.config/gh-app-despachador}"
CI_APP_RENOVAR_S="${CI_APP_RENOVAR_S:-600}"
CI_APP_REINTENTO_S="${CI_APP_REINTENTO_S:-300}"
```

Cada valor numérico se valida con `^[0-9]+$` antes de usarlo en aritmética (si no es un entero, vale su defecto).

**Línea del contador en el journal** (una por vuelta completa, por `log`, formato EXACTO):

```
api-vuelta: gastan=<N> sin_costo=<M> (200=<a> 304=<M> error=<e> otras=<o>) token=<app|cuenta> hora=<H>
```

`N = a + e + o`. `otras` son las llamadas de `api()` (visibilidad, JIT, bajas); `rate_limit` no se cuenta en ningún
lado. `H` es `cuota_gasto_propio` (lo gastado en la última hora) leído al final de la vuelta.

## Tarea 1 — Biblioteca vendorizada y `app-token.sh`

**Archivos:** `vendor/github-app/lib.sh` (nuevo, copia exacta), `vendor/github-app/ORIGEN` (nuevo), `app-token.sh`
(nuevo, ejecutable).

1. Copia exacta (no la edites, ni un espacio):

   ```bash
   mkdir -p vendor/github-app
   git -C ~/ai-worktrees/scripts-gh-app show a37099a20476b24278fd971a22e14c581ff2e0eb:github-app/lib.sh > vendor/github-app/lib.sh
   sha256sum vendor/github-app/lib.sh   # 0cdd3bf62037b9ff7d86b1a0ab35b91a2140792475e383e134fdad1bc8114e82
   ```

   `vendor/github-app/ORIGEN` (texto): repo `buguenocesar92/scripts`, PR #25, rama `feature/github-app-tokens`,
   commit `a37099a20476b24278fd971a22e14c581ff2e0eb`, ruta `github-app/lib.sh`, el sha256 de arriba, la orden para
   actualizarla (la de arriba con el commit nuevo, y cambiar el sha en `tests/ayuda-cuota-propia.bash`) y la frase
   «copia sin modificar: cualquier cambio se hace en el repo de origen».

2. `app-token.sh <entidad>`: pide un token de instalación de la App del despachador.

   - Cabecera: `set -euo pipefail`, `umask 077`, `export LC_ALL=C`. `source` de `vendor/github-app/lib.sh` relativo al
     script (`readlink -f`). `GH_APP_DIR="${CI_APP_DIR:-$HOME/.config/gh-app-despachador}"` (es lo que lee la biblioteca).
   - Exactamente un argumento y `gha_validar_entidad`; si no, `error` y `exit 2`. Sin opciones: un argumento que
     empiece por `-` es un error.
   - Orden (todo lo local ANTES de tocar la red): `gha_dir_entidad` → `gha_client_id` → `gha_clave` →
     `gha_no_compartida`. Recién después crea `GHA_TMP="$(mktemp -d "${XDG_RUNTIME_DIR:-${TMPDIR:-/tmp}}/ci-xeon-app.XXXXXX")"`
     y pone un `trap … EXIT` que, si existe `$GHA_TMP/token` y el token no se entregó, llama a `gha_revocar` (sin
     volcar su salida) y siempre borra `$GHA_TMP`.
   - Red, con las primitivas de la biblioteca: `gha_jwt` → `gha_api GET "/users/<entidad>/installation"` (exige 200,
     `.id` numérico y `.account.login == <entidad>`; si no, error y salida 1 SIN pedir el token) →
     `gha_api POST "/app/installations/<id>/access_tokens"` con el cuerpo exacto
     `{"permissions":{"actions":"read","administration":"write","metadata":"read"}}` (sin `repositories`: el alcance
     lo fija la instalación) y exige 201.
   - Validación cerrada de la respuesta, en este orden:
     1. `.token` casa con `^ghs_[A-Za-z0-9._-]{20,1024}$`; si no, error y salida 1 (no se guarda ni se intenta revocar).
     2. Se guarda en `$GHA_TMP/token` (600) para que el `trap` pueda revocarlo.
     3. `.permissions` es EXACTAMENTE `{"actions":"read","administration":"write","metadata":"read"}`
        (`jq -e '. == {…}'`); de más o de menos → `error "el token trae permisos distintos de los pedidos"`, salida 1
        (el `trap` lo revoca).
     4. `.expires_at` casa con `^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}Z$` y su epoch (`date -u -d`) es mayor que ahora.
   - Éxito: stdout son EXACTAMENTE dos líneas, el token y el epoch de vencimiento; nada más. Salida 0, sin revocar.
   - Cualquier fallo: stdout vacío, salida ≠ 0 y en stderr sólo mensajes de `error` de texto fijo (rutas y códigos
     HTTP sí; nunca el token, el JWT ni el cuerpo de una respuesta).

**Tests (ya escritos, no se tocan):** `tests/test-app-token.bats`, casos T1 a T6.

**Verificación:**

```bash
bash $S/verificar.sh despachador-cuota-propia 1 --rojo '~/bin/carga-segura cp-t1-rojo -- bats -f "^T[0-9]" tests/test-app-token.bats'   # antes del código
bash $S/verificar.sh despachador-cuota-propia 1 '~/bin/carga-segura cp-t1 -- bats -f "^T[0-9]" tests/test-app-token.bats'              # después: 10 tests, 0 fallos
bash $S/verificar.sh despachador-cuota-propia 1 '~/bin/carga-segura cp-t1-sc -- shellcheck -x app-token.sh'
```

**Criterios de aceptación:** T1–T6 en verde; `shellcheck -x app-token.sh` sin avisos; `vendor/github-app/lib.sh` con
el sha256 fijado; ningún token o JWT en argv, logs ni disco tras salir.

## Tarea 2 — Consultas condicionales y contador por vuelta

**Archivos:** `config.sh` (las variables de «Contratos»), `despachador.sh`.

1. **Contador de la vuelta.** `CUENTA_VUELTA="$ESTADO/llamadas-vuelta"` junto a `CUOTA_GASTO`. Una función
   `vuelta_anotar <200|304|error|otras>` añade esa palabra como línea (nunca falla). Es un archivo, no una variable,
   por la misma razón que `CUOTA_GASTO` (`despachador.sh:97-104`: las llamadas ocurren en subshells).
   - `api()`: además de lo que hace hoy, `vuelta_anotar otras` (salvo `rate_limit`).
   - `vuelta_resumen`: cuenta las líneas de cada clase y escribe con `log` la línea «api-vuelta:» del contrato.
   - En el bucle principal: `: > "$CUENTA_VUELTA"` y la poda de la caché justo ANTES de `verificar_repos`
     (hoy `despachador.sh:1248`), y `vuelta_resumen` justo antes de `TOKEN=""` (hoy `:1301`). Una vuelta cortada
     (pausa, sin token, sin cuota) no escribe la línea.

2. **`api_get <ruta>`**: GET con caché condicional. Imprime el cuerpo JSON por stdout y devuelve 0 con un 200 o un
   304; con cualquier error no imprime NADA por stdout, reenvía a stderr lo que `gh` escribió en stderr y devuelve ≠ 0.
   En éxito no escribe nada en stderr (los que la llaman con `2>&1` leen el cuerpo).

   - Caché en `$ESTADO/condicional/` (se crea con `mkdir -p`). Nombre: `<sha256 de la ruta>.cuerpo` y
     `<sha256 de la ruta>.etag` (`printf '%s' "$ruta" | sha256sum`); la ruta de la API nunca forma parte de un nombre
     de archivo. Escrituras atómicas (temporal en el mismo directorio + `mv -f`). Sólo se lee una caché si los dos
     archivos son regulares y no enlaces.
   - Con `CI_API_CONDICIONAL` distinto de `1`: `GH_TOKEN="$TOKEN" gh api "$ruta"` (sin `-i`, sin cabeceras, sin
     caché). Éxito → `vuelta_anotar 200` y una línea en `CUOTA_GASTO`; fallo → `vuelta_anotar error` y una línea en
     `CUOTA_GASTO`.
   - Con `CI_API_CONDICIONAL=1`:
     - Si hay cuerpo y etag guardados, el cuerpo tiene menos de `CI_ETAG_MAX_S` segundos (por su mtime) y el etag
       casa con `^(W/)?"[A-Za-z0-9+/=_.:-]{1,200}"$`, se manda `-H "If-None-Match: <etag>"`. Si no, sin condición.
     - `GH_TOKEN="$TOKEN" gh api -i [-H …] "$ruta"`, con stdout y stderr a dos temporales (se borran siempre).
     - Se mira la PRIMERA línea de stdout (sin el `\r`):
       - `HTTP/<v> 304 …` y se mandó etag → `vuelta_anotar 304`, **sin** línea en `CUOTA_GASTO`, se imprime el cuerpo
         guardado, 0. El mtime del cuerpo NO se toca (así `CI_ETAG_MAX_S` cuenta desde el último 200).
       - `HTTP/<v> 200 …` → el cuerpo es todo lo que sigue a la primera línea vacía (las cabeceras terminan en
         `\r\n`); se guarda el cuerpo y el `Etag` (la cabecera se busca sin distinguir mayúsculas; si falta o no casa
         con el patrón, se borran los dos archivos de esa ruta para que la próxima vaya sin condición);
         `vuelta_anotar 200`, una línea en `CUOTA_GASTO`, se imprime el cuerpo, 0.
       - `HTTP/<v> <otro código>` (incluido un 304 sin haber mandado etag) → `vuelta_anotar error`, una línea en
         `CUOTA_GASTO`, stderr de `gh` a stderr, ≠ 0. **Nunca** se responde con el cuerpo guardado ante un error.
       - Sin línea `HTTP/` (un `gh` que no imprime cabeceras): si `gh` salió 0, todo stdout es el cuerpo → se imprime,
         `vuelta_anotar 200`, una línea en `CUOTA_GASTO`, 0, sin guardar caché; si salió ≠ 0, es un error como arriba.
   - `condicional_podar`: `find "$ESTADO/condicional" -maxdepth 1 -type f -mmin +1440 -delete` (silencioso).

3. **Los GET repetitivos pasan a `api_get`** (el filtro `--jq` de `gh` se cambia por `jq -r` local, con el MISMO
   filtro; nada más cambia en esas funciones):

   | Hoy | Queda |
   |---|---|
   | `despachador.sh:573-576` `api "…/actions/runs?per_page=30" --jq '<f>' 2>/dev/null` | `api_get "…/actions/runs?per_page=30" 2>/dev/null \| jq -r '<f>' 2>/dev/null` |
   | `:554` `jobs="$(api "…/jobs?per_page=100" 2>/dev/null)" \|\| jobs='{"jobs":[]}'` | igual con `api_get` |
   | `:622` `api "…/actions/runners?per_page=100" 2>/dev/null \| jq …` | igual con `api_get` |
   | `:1027` (`estado_runner`) `salida="$(api "…/runners/<id>" --jq '<f>' 2>&1)"` | `if salida="$(api_get "…/runners/<id>" 2>&1)"; then jq -r '<f>' <<<"$salida"; elif …404… ; else echo error; fi` |
   | `:1041` (`estado_run`) | lo mismo que `estado_runner` |
   | `:1197-1198` `api "…/actions/jobs/${job}" --jq '<f>' 2>/dev/null \|\| echo "error"` | `api_get "…/actions/jobs/${job}" 2>/dev/null \| jq -r '<f>' 2>/dev/null \|\| echo "error"` |

   No se convierten: `verificar_repos` (`:383`), `rate_limit` (`:503`), el JIT (`:899`), las bajas y sus
   comprobaciones (`:914`, `:969-970`, `:981-983`). Siguen por `api()`.

4. Comentario de cabecera de `api_get` con la medición (304 no mueve `X-Ratelimit-Used`; gh sale con 1) y el porqué
   de `CI_ETAG_MAX_S`. Actualiza los comentarios de `config.sh:150-168` que describen el gasto.

**Tests (ya escritos, no se tocan):** `tests/test-llamadas-vuelta.bats`, V1 a V10. Como el resultado de la Tarea 3
aún no existe, en esta tarea la línea «api-vuelta:» puede llevar `token=cuenta` fijo (una variable global
`TOKEN_ORIGEN="cuenta"` que la Tarea 3 actualizará).

**Verificación:**

```bash
bash $S/verificar.sh despachador-cuota-propia 2 --rojo '~/bin/carga-segura cp-t2-rojo -- bats tests/test-llamadas-vuelta.bats'   # antes del código
bash $S/verificar.sh despachador-cuota-propia 2 '~/bin/carga-segura cp-t2 -- bats tests/test-llamadas-vuelta.bats'              # después: 11 tests, 0 fallos
bash $S/verificar.sh despachador-cuota-propia 2 '~/bin/carga-segura cp-t2-viejos -- bats tests/test-cuota.bats tests/test-slot-reserva.bats tests/test-colgada.bats tests/test-reparto-slots.bats tests/test-visibilidad-cache.bats'
bash $S/verificar.sh despachador-cuota-propia 2 '~/bin/carga-segura cp-t2-desp -- bash tests/test-despachador.sh'
```

Si un test VIEJO falla sólo porque su `gh` falso dependía de recibir `--jq` en un GET que ahora va por `api_get`, se
adapta ese falso (nunca sus aserciones) y se deja anotado en el mensaje del commit qué falso y por qué.

**Criterios de aceptación:** V1–V10 en verde; la suite vieja sigue en verde; en el escenario del arnés una vuelta sin
cambios pasa de 10 llamadas que gastan cuota a 0, y el journal lo dice.

## Tarea 3 — Token de la App con respaldo al de la cuenta

**Archivos:** `despachador.sh`, `docs/cuota-propia.md` (nuevo).

1. Globales (nunca `export`): `TOKEN_ORIGEN="cuenta"`, `APP_TOKEN=""`, `APP_EXPIRA=0`, `APP_PROXIMO_INTENTO=0`,
   `APP_AVISADA_SIN=0`.

2. `token_app_descartar <motivo>`: vacía `APP_TOKEN`, `APP_EXPIRA=0`, `APP_PROXIMO_INTENTO=ahora+CI_APP_REINTENTO_S` y
   escribe con `log`: `AVISO: la GitHub App de <CI_DUENO> no entregó un token válido (<motivo>); uso el token de la
   cuenta (cuota compartida) y reintento la App en <CI_APP_REINTENTO_S> s.`

3. `token_vuelta` (se llama en el shell principal, nunca en una subshell: guarda el token en memoria). Deja `TOKEN` y
   `TOKEN_ORIGEN` y devuelve 0 si hay token:

   - Si `CI_APP_TOKEN` es `0`: no mira la App.
   - Si `"$CI_APP_DIR/$CI_DUENO"` no existe (ni como enlace): una sola vez por proceso, `log "AVISO: sin GitHub App
     configurada para <CI_DUENO> en <CI_APP_DIR>; uso el token de la cuenta (cuota compartida con el resto de las
     sesiones)."`.
   - Si existe: se usa `APP_TOKEN` mientras `APP_EXPIRA - ahora > CI_APP_RENOVAR_S`. Si no hay token o está por
     vencer, y `ahora >= APP_PROXIMO_INTENTO`, se pide con `"$AQUI/app-token.sh" "$CI_DUENO"` (stdout a una variable;
     stderr a un temporal en `$ESTADO` que se borra siempre). Éxito = salida 0, dos líneas, la primera casa con
     `^ghs_[A-Za-z0-9._-]{20,1024}$` y la segunda con `^[0-9]+$`. Si falla: `token_app_descartar` con la PRIMERA
     línea del stderr, recortada a 160 caracteres; si esa línea contiene `gh[a-z]_` o `eyJ`, el motivo es el texto
     fijo `motivo omitido`.
   - Con `APP_TOKEN` en mano, **en cada vuelta** se comprueba gratis que la API lo acepta:
     `GH_TOKEN="$APP_TOKEN" gh api rate_limit --jq '.resources.core.remaining'` tiene que dar un entero. Si no:
     `token_app_descartar "la API no aceptó el token"`. Si sí: `TOKEN="$APP_TOKEN"`, `TOKEN_ORIGEN=app`, devuelve 0.
     (Va antes de `verificar_repos`: con un token rechazado, la comprobación de visibilidad fallaría y sacaría
     repos de la vuelta.)
   - Respaldo (sin App, App apagada, o descartada): `TOKEN="$(gh auth token --user "$CI_DUENO" 2>/dev/null || true)"`,
     `TOKEN_ORIGEN=cuenta`; devuelve 0 si no está vacío.

4. Bucle principal: las líneas `despachador.sh:1242-1246` pasan a `if ! token_vuelta; then log "sin token de gh
   para …" (el mismo texto de hoy); sleep "$CI_INTERVALO"; continue; fi`. `vuelta_resumen` usa `TOKEN_ORIGEN`.
   `APP_TOKEN` NO se vacía al final de la vuelta (vive en memoria hasta vencer); `TOKEN=""` sigue como hoy.

5. Comentario de cabecera (`despachador.sh:48-49`, «El token: …») al día: App con cuota propia, respaldo a la
   cuenta, el token vive sólo en memoria, a la VM sólo llega el JIT.

6. `docs/cuota-propia.md` (corto, en español): qué hace cada pieza (App, condicional, contador), las variables de
   `config.sh`, cómo leer la línea «api-vuelta:» (`journalctl --user -u ci-xeon-despachador | grep api-vuelta`), la
   medición de antes (1.449 llamadas/h) y cómo comparar después, cómo se enciende en la instancia personal
   (`CI_API_CONDICIONAL=1` y `CI_APP_TOKEN=auto` en su `personal.env`, tras coordinar con dev-45), cómo actualizar la
   biblioteca vendorizada, y los riesgos: la App lleva `Administration: write` sobre los repos donde se instala (hoy el
   despachador ya usa el token completo de la cuenta, así que es una reducción, pero la clave es una credencial de
   larga duración: 600, sin copias, rotación como en `docs/github-app/PASOS-CESAR.md` del PR #25) y el token de
   instalación dura 1 h y no se revoca al parar el servicio.

**Tests (ya escritos, no se tocan):** `tests/test-app-token.bats`, D1 a D7 (los cuatro que usan `vueltas_seguidas`
tardan 20 s cada uno: es lo esperado).

**Verificación:**

```bash
bash $S/verificar.sh despachador-cuota-propia 3 --rojo '~/bin/carga-segura cp-t3-rojo -- bats -f "^D[0-9]" tests/test-app-token.bats'   # antes del código
bash $S/verificar.sh despachador-cuota-propia 3 '~/bin/carga-segura cp-t3 -- bats tests/test-app-token.bats tests/test-llamadas-vuelta.bats'   # 31 tests, 0 fallos
```

**Criterios de aceptación:** D1–D7 en verde; ningún token en journal, stdout ni `$ESTADO`; la instancia personal
(`CI_ENTIDAD=personal`) no mira la App ni manda `If-None-Match` salvo que se le pida.

## Verificación final

```bash
bash $S/verificar.sh despachador-cuota-propia final '~/bin/carga-segura cp-final-bats -- bats tests/'
bash $S/verificar.sh despachador-cuota-propia final '~/bin/carga-segura cp-final-desp -- bash tests/test-despachador.sh'
bash $S/verificar.sh despachador-cuota-propia final '~/bin/carga-segura cp-final-sc -- shellcheck -x despachador.sh config.sh app-token.sh'
bash $S/verificar.sh despachador-cuota-propia final '~/bin/carga-segura cp-final-rtf -- red-team-fuzzer .'
bash $S/verificar.sh despachador-cuota-propia final '~/bin/carga-segura cp-final-upd -- universal-pattern-detector --with-semgrep .'
```

Si `bats tests/` trae rojos, se comprueba si YA estaban rojos en la base: se corre ese mismo archivo de test en un
worktree aparte de la base (`git worktree add --detach ~/ai-worktrees/ci-xeon-cp-base 1e2e078`, por carga-segura, y se
borra al terminar con `git worktree remove`). Los que ya estaban rojos se listan con su evidencia en
`.superpowers/minimax/despachador-cuota-propia/linea-base-rojos.txt`; ningún rojo nuevo es aceptable.

## Fuera de alcance

- Desplegar, reiniciar servicios, tocar el checkout vivo, push, PR o merge (lo hace el arquitecto tras la revisión).
- Crear la GitHub App o instalarla (lo hace César a mano; los pasos van en un informe aparte).
- Cambiar la instancia personal (`instalar-personal.sh`, `personal.env`) o sus valores por defecto: se coordina con dev-45.
- Cambiar `CI_INTERVALO`, los TTL de las cachés, `CI_CUOTA_MIN` o `CI_CUOTA_PRESUPUESTO`: se decide después de medir
  con el contador nuevo en producción.
- `cuota-github.sh`, el notificador, el bot y cualquier otro script que llame a `gh`.
- Modificar `vendor/github-app/lib.sh` o el PR #25 de `buguenocesar92/scripts`.
- GraphQL (descartado en el diagnóstico).
- Subir cualquier `CARGA_MAX_*` o tocar `carga-segura`.

PLAN_LISTO
