# Plan r2: vault2fa-mvp — corregir las siete objeciones de la revisión 1 y rehacer la evidencia

- Repo `Hefesto-spa/hefesto-vault-onedrive-api-2fa-v3` · worktree `/home/cesar/ai-worktrees/vault2fa-mvp` (`<wt>`)
- Rama `feature/minimax-vault2fa-mvp` (HEAD `e4dee81`, 7 commits sobre `origin/develop` = `origin/main` = 31a49d6). PR a `develop`.
- Zona sensible (credenciales de Coolify, 2FA, TLS): construye Sonnet, revisa Opus; la PR queda abierta **sin merge**
  hasta la confirmación de otra casa.
- El plan r1 (`.superpowers/minimax/vault2fa-mvp/plan.md`) manda en el contenido de las Tareas 1–6; este r2 solo
  corrige lo que objetó la revisión, con el detalle que fija abajo.
- Existe otro worktree en la misma rama (`/home/cesar/Dev/ai-worktrees/tlsfix-vault2fa`): no se toca.

## Datos de cliente: no

Sin datos de clientes ni personas. Todos los valores de los tests son sintéticos.

## Diagnóstico

Revisión `vault2fa-mvp` ronda 1 (Opus, 10-dic) = CAMBIOS. Cada objeción y cómo se resuelve:

1. «La verificación final no cubre el commit `e4dee81`» (`verificacion.txt:159-242` es de las 11:01; `e4dee81` de
   las 17:02; «Ran 70 tests» no incluye los 13 de `tests/test_workflow_coolify.py`; `npm run lint:shell` nunca pasó
   por `scripts/coolify-despliegue.sh`) → Tarea final, sobre el HEAD final, con el número exacto de tests comprobado
   por el propio comando. Medido hoy en `e4dee81`: `python3 -m unittest discover -s tests -p 'test_*.py'` → «Ran 83 tests».
2. «No hay ninguna evidencia en rojo» de la puerta TLS → Tarea 4. En `aebf02d` no existe `ops/`, así que `bash "$GUARD"`
   sale con 127 y `tests/tls_destino.bats:32-39` («el destino remoto sin verificar se rechaza») **pasa sin el guard**:
   ese rojo no prueba la puerta. Se descarta `aebf02d`; el rojo se hace sobre el HEAD en un worktree temporal: (a) sin `ops/tls_destino.sh` ni
   `ops/preflight.sh`, y (b) con un guard que sale 1 sin dar motivo. En los dos casos el bats viejo pasa el caso de
   rechazo y el nuevo no. El bats se endurece para exigir que el script exista y el mensaje concreto.
3. «La comprobación del túnel SSH acepta otro puerto»: `scripts/coolify-despliegue.sh` `socket_de_ssh` (`:151-172`)
   compara por subcadena — `:155` `*"$host:$puerto"*` (127.0.0.1:80 casa con 127.0.0.1:8080), `:159` `*ssh*` (casa
   con cualquier texto de la línea), y `:164` `*"pid=$pid_esperado"*` (`pid=42` casa con `pid=4242`) — sobre
   `ss -ltnp` (`:170`). La URL ya se exige igual al túnel en `:200`, `es_loopback` (`:126-131`) acepta
   `127.0.0.1|localhost|::1`. → Tarea 1 (seguridad, primero).
4. «El nombre de la cuenta personal sigue en el workflow»: `.github/workflows/desplegar.yml:20` lo nombra en un
   comentario; `tests/test_ci.py:89` y `tests/test_despliegue.py:30` lo buscan en `sin_comentarios` → Tarea 2.
5. «El catálogo no es el del plan» (`catalogo.yaml` en vez de `CATALOGO.md`; `.env.rclone.example` sin revisión
   escrita) → Tarea 3.
6. «Los nombres de test no coinciden» (`test_no_existe_interfaz_describe_como_se_busca`,
   `test_minimo_de_caracteres_y_tope_de_resultados`, `test_el_endpoint_exige_token_y_devuelve_el_registro` no existen
   en `tests/test_privacidad.py`; hoy están `:63`, `:73`, `:78`, `:150`, `:154`, y `:73-76` y `:80` pasan aunque
   `buscar` devuelva siempre `[]`) → Tarea 5.
7. «Falta la evidencia de la verificación visual» → Tarea 6.

Herramientas medidas hoy (10-dic): `bats`, `shellcheck`, `python3` 3.14 (`/usr/bin/python3`, **sin** el módulo
`playwright`), `uv` (`~/.local/bin/uv`). `~/.local/bin/playwright` es el paquete de Python instalado para 3.12, que no
existe en el host: no sirve. Probado: `uv run --no-project --with playwright==1.65.3 python -c '…'` lanza chromium
headless y renderiza (paquete ya en la caché de `uv`; navegadores en `~/.cache/ms-playwright`). No hay Playwright para Node.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son correcciones puntuales de un script, tests, un comentario,
  documentación y un script de capturas.

## Reglas para el constructor

- `<wt>` = `/home/cesar/ai-worktrees/vault2fa-mvp`. No uses `cd`: `git -C <wt>` y
  `env -C <wt> bash $S/verificar.sh vault2fa-mvp-r2 <N|final> [--rojo] '<cmd>'`.
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- TDD: en cada tarea con cambio de comportamiento, primero el test nuevo y su rojo con `--rojo`, después el código.
- **Una verificación a la vez**, nunca en segundo plano ni con `timeout`. `verificacion.txt` es de solo anexar.
- Commit por tarea con el mensaje dado: `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Para rutas **nuevas** (que git aún no conoce: `CATALOGO.md` en la Tarea 3; `tests/visual/capturas.py` y
  `docs/capturas/*.png` en la Tarea 6), primero `git -C <wt> add -- <rutas nuevas>` y luego el `commit --only` con
  todas las rutas de la tarea (`--only` rechaza un pathspec que git no conoce).
  Sin atribución a IA; nada de `--no-verify`, `core.hooksPath`, `SKIP_PREPUSH*`, `SKIP=`, `*_OMITIR`. Sin Docker.
  Nada de push, PR ni merge. No leas ni abras `.env*` (tampoco `.env.rclone.example`) ni credenciales; ningún token
  real en tests (solo valores sintéticos, como `TOKEN-DE-EJEMPLO-NO-SECRETO`).
- No instales nada con `pip`/`npm`; la única dependencia externa permitida es la de la Tarea 6 vía `uv run --with`.
- No debilites ningún test existente salvo lo que una tarea ordene explícitamente.
- Si un test es contradictorio o algo es imposible, escribe `bloqueo.md` con la salida literal y PARA.

## Tarea 1: el túnel SSH de Coolify se valida por dirección local exacta, proceso ssh y pid exactos

Decisiones del arquitecto (no quedan a criterio):
- `:170` pasa de `ss -ltnp` a `ss -ltnpH` (sin cabecera).
- `:152` se conserva como `local host="$1" puerto="$2" pid_esperado="$3"` (se quita solo `linea`, que queda sin uso;
  sin esta línea el script muere por `set -u` con «unbound variable»). Se reemplazan **solo** `:153-171` (el `while` y
  el `return 1`) por un solo `awk` alimentado con here-string, y `:172` (`}`) queda igual. **Nunca con
  tubería** (el script corre con `set -euo pipefail`, `:39`; un `ss | awk` que sale en la primera coincidencia puede
  dar SIGPIPE y fallar al azar). Forma exacta:
  ```bash
  awk -v hp="$host:$puerto" -v p="$pid_esperado" '
    $4 == hp && index($0, "users:((\"ssh\",") && (p == "" || index($0, "users:((\"ssh\",pid=" p ",")) { print; ok = 1; exit }
    END { exit !ok }' <<<"$(ss -ltnpH 2>/dev/null)"
  ```
  (campo de dirección local exacto; primer proceso del socket exactamente `ssh`; el pid exacto y **del proceso ssh**,
  no de otro proceso del mismo socket). Si `ss` falla, la entrada queda vacía y se rechaza. La función conserva su
  firma y su salida (imprime la línea y devuelve 0, o devuelve 1).
- `localhost` y `::1` **fallan cerrado**: `ss` imprime `127.0.0.1:p` o `[::1]:p`, nunca `localhost:p`, así que un túnel
  declarado `bastion:localhost:p` nunca casa y se rechaza; `::1` ni siquiera se puede declarar (el `IFS=':'` de `:179`
  lo parte). No se normaliza: el único extremo admitido en la práctica es `127.0.0.1`. `es_loopback` no se toca.
- `COOLIFY_SSH_PID` se valida antes de usarlo: justo después del bloque `if [ -n "$COOLIFY_SSH_TUNNEL" ]; then … fi`
  (`:177-190`, el que termina con el `case "$TUNEL_PUERTO"`), agregar literal:
  ```bash
  case "${COOLIFY_SSH_PID:-}" in
    '') ;;
    *[!0-9]*)
      error "COOLIFY_SSH_PID no es un pid"
      exit 2
      ;;
  esac
  ```
  (`awk -v` interpreta escapes y el pid se busca con `index`: un valor como `1,fd=3)),("x",pid=42` cambiaría lo que se
  busca).
- Al comentario `:32-38` se le agrega, al final: «Diferencia con el canónico: aquí `socket_de_ssh` compara la
  dirección local, el proceso `ssh` y el pid de forma exacta; el guion canónico (otro repo) conserva la comparación
  por subcadena y queda pendiente de endurecer.»

**Pasos**
1. `tests/test_workflow_coolify.py`: agregar el helper `_ss_falso(base, linea)`, gemelo de `_ip_falso` (`:122-141`):
   escribe `linea` tal cual en `base/ss.txt` (`(base / 'ss.txt').write_text(linea + '\n')`, sin pasar por el shell) y
   `base/bin/ss` ejecutable con el contenido exacto `#!/usr/bin/env bash\ncat '<base>/ss.txt'\n` (con `<base>` la ruta
   absoluta): ignora sus argumentos, imprime la línea sin perder comillas ni paréntesis y sale 0. Nunca un `echo` de
   `linea` dentro del bash generado (borraría las comillas de `users:(("ssh",...))`). Entorno común de los tests
   nuevos (`ENTORNO_TUNEL`): `COOLIFY_URL=http://127.0.0.1:80`, `COOLIFY_SSH_TUNNEL=bastion:127.0.0.1:80`,
   `COOLIFY_APP_UUID=uuid-de-prueba`, `COOLIFY_TOKEN=TOKEN_FALSO` (la constante de `:29`). Correr con `self._correr`.
2. Agregar siete tests (en esta clase, con `_curl_falso`):
   - `test_tunel_rechaza_listener_ssh_en_otro_puerto`: `ss` = `LISTEN 0 128 127.0.0.1:8080 0.0.0.0:* users:(("ssh",pid=4242,fd=3))`.
   - `test_tunel_rechaza_linea_que_solo_menciona_ssh_fuera_del_proceso`: `ss` = `LISTEN 0 128 127.0.0.1:80 0.0.0.0:* users:(("nginx",pid=4243,fd=3)) sshd`.
   - `test_tunel_rechaza_pid_que_solo_es_prefijo`: `COOLIFY_SSH_PID=42`, `ss` = `LISTEN 0 128 127.0.0.1:80 0.0.0.0:* users:(("ssh",pid=4242,fd=3))`.
   - `test_tunel_en_localhost_falla_cerrado`: entorno con `COOLIFY_URL=http://localhost:80` y
     `COOLIFY_SSH_TUNNEL=bastion:localhost:80`, `ss` = `LISTEN 0 128 127.0.0.1:80 0.0.0.0:* users:(("ssh",pid=4242,fd=3))`.
   - `test_tunel_rechaza_pid_de_otro_proceso_del_socket`: `COOLIFY_SSH_PID=42`, `ss` =
     `LISTEN 0 128 127.0.0.1:80 0.0.0.0:* users:(("ssh",pid=1,fd=3),("x",pid=42,fd=4))`.
   - `test_tunel_acepta_listener_ssh_exacto`: `COOLIFY_SSH_PID=4242`, `ss` = `LISTEN 0 128 127.0.0.1:80 0.0.0.0:* users:(("ssh",pid=4242,fd=3))`.
   - `test_tunel_rechaza_pid_no_numerico`: `COOLIFY_SSH_PID='42,fd=3'`, `ss` = `LISTEN 0 128 127.0.0.1:80 0.0.0.0:* users:(("ssh",pid=42,fd=3))`;
     `assertNotEqual(resultado.returncode, 0)`, `assertIn('COOLIFY_SSH_PID no es un pid', resultado.stderr)` y
     `assertFalse(falso['marca'].exists())`.
   En `test_tunel_acepta_listener_ssh_exacto`, además: `assertIn('users:(("ssh",pid=4242', (base / 'ss.txt').read_text())`,
   para probar que la línea llegó literal al falso.
   En `test_tunel_rechaza_listener_ssh_en_otro_puerto`, `test_tunel_rechaza_linea_que_solo_menciona_ssh_fuera_del_proceso`,
   `test_tunel_rechaza_pid_que_solo_es_prefijo`, `test_tunel_en_localhost_falla_cerrado` y
   `test_tunel_rechaza_pid_de_otro_proceso_del_socket`: `assertNotEqual(resultado.returncode, 0)`,
   `assertIn('no hay ningun socket de SSH', resultado.stderr)` y `assertFalse(falso['marca'].exists())` (el curl no se
   invocó). En `test_tunel_acepta_listener_ssh_exacto`: `assertEqual(resultado.returncode, 0, resultado.stderr)`, `assertTrue(falso['marca'].exists())`
   y `assertNotIn(TOKEN_FALSO, falso['argv'].read_text())`.
3. Rojo, **uno por uno** (cada comando por separado, cada uno con `--rojo` → 0):
   `python3 -m unittest tests.test_workflow_coolify.WorkflowCoolify.test_tunel_rechaza_listener_ssh_en_otro_puerto -v`,
   ídem `…test_tunel_rechaza_linea_que_solo_menciona_ssh_fuera_del_proceso`, `…test_tunel_rechaza_pid_que_solo_es_prefijo`
   , `…test_tunel_rechaza_pid_de_otro_proceso_del_socket` y `…test_tunel_rechaza_pid_no_numerico` (los cinco fallan
   con el código actual: los cuatro primeros porque compara por subcadena; el último porque no valida el pid y
   `*"pid=42,fd=3"*` casa con la línea de `ss`).
   `test_tunel_en_localhost_falla_cerrado` y `test_tunel_acepta_listener_ssh_exacto` ya pasan hoy: son guardas de
   regresión y **no** llevan rojo.
4. Aplicar las decisiones de arriba en `scripts/coolify-despliegue.sh` (`:153-171`, la validación del pid y el
   comentario `:32-38`). Ningún otro cambio.
5. Verde y commit.

**Verificación**
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 1 'python3 -m unittest tests.test_workflow_coolify -v'` → 0.
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 1 'shellcheck -S style -x scripts/coolify-despliegue.sh'` → 0.
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 1 '! grep -nE "[*]ssh[*]|[*][\"]pid=|[*][\"][$]host:" scripts/coolify-despliegue.sh'` → 0
  (no queda ninguna comparación por subcadena).

**Commit**: «El túnel de Coolify se valida por dirección local, proceso ssh y pid exactos: una subcadena dejaba mandar el token a otro puerto» — rutas `scripts/coolify-despliegue.sh tests/test_workflow_coolify.py`.

## Tarea 2: ningún workflow nombra la cuenta personal, ni en comentarios

**Pasos**
1. Tests, literalmente:
   - `tests/test_ci.py:84-90`: borrar el comentario `:84-85` y la variable `sin_comentarios` (`:86-88`, solo la usa esta
     aserción); la aserción queda `self.assertNotIn('buguenocesar92', texto_de(workflow), f'{workflow.name} nombra la cuenta personal')`.
   - `tests/test_despliegue.py:26-30`: borrar el comentario `:26-27` y `sin_comentarios` (`:28-29`); la aserción queda
     `self.assertNotIn('buguenocesar92', self.texto)`.
   - Docstring `tests/test_despliegue.py:3`: `` (`buguenocesar92/...`) `` → `` (`la cuenta personal/...`) ``.
2. Rojo: `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 2 --rojo 'python3 -m unittest tests.test_ci tests.test_despliegue -v'` → 0.
3. `.github/workflows/desplegar.yml:20`: `(buguenocesar92/...)` → `(la cuenta personal/...)`. Nada más.
4. Verde y commit.

**Verificación**
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 2 'python3 -m unittest tests.test_ci tests.test_despliegue -v'` → 0.
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 2 '! grep -rn "buguenocesar92" .github/'` → 0.
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 2 'test "$(grep -c buguenocesar92 tests/test_despliegue.py)" -eq 1'` → 0
  (solo queda el literal de la aserción; el docstring ya no lo nombra).

**Commit**: «Los workflows ya no nombran la cuenta personal, tampoco en comentarios, y los tests miran el texto completo» — rutas `.github/workflows/desplegar.yml tests/test_ci.py tests/test_despliegue.py`.

## Tarea 3: `CATALOGO.md` como pide el plan, alineado por test con `catalogo.yaml`, y revisión escrita de `.env.rclone.example`

Decisión del arquitecto sobre `.env.rclone.example`: **no cambia**. Los scopes mínimos y `disable_site_permission = true`
viven en `config/rclone/rclone.conf.example:19-20,27-28` (los fija `ScopeDeOneDrive`, `tests/test_documentacion.py:25-46`)
y la ausencia de valores en todos los `.env*.example` la fija `Secretos.test_los_ejemplos_de_entorno_no_traen_valores`.
El constructor **no abre** ese archivo; solo un test lo lee.

**Pasos**
1. `tests/test_documentacion.py`: junto a `CATALOGO` (`:14`) agregar `CATALOGO_MD = RAIZ / 'CATALOGO.md'`.
   `test_existe_el_documento_de_transformacion` (`:82-84`) y `test_el_catalogo_no_inventa_url` (`:100-105`) siguen
   leyendo `catalogo.yaml` sin cambios. Agregar en la clase `Documentacion`:
   - `test_catalogo_md_tiene_los_seis_campos`: el archivo existe; para cada etiqueta de
     (`Código`, `Nombre`, `Propósito`, `Stack`, `Estado`, `Recipe`) hay exactamente una línea que casa con
     `re.compile(rf'(?m)^\*\*{etiqueta}\*\*: (\S.*)$')`; y `re.search(r'https?://', texto)` es `None` en **todo** el archivo.
   - `test_catalogo_md_coincide_con_catalogo_yaml`: lee `catalogo.yaml` línea a línea, sin PyYAML (`^kit: (.+)$`,
     `^nombre: (.+)$`, `^descripcion: (.+)$`, `^software: (.+)$`, `^estado: (.+)$`, `^  estado_coolify: (.+)$`, y las
     líneas `^  (\w+): (.+)$` que siguen a `^receta:$` hasta la primera línea vacía, en orden) y exige: valor de
     `Código` == `kit`; `Nombre` == `nombre`; `Propósito` == `descripcion`; `Stack` == `software`; `Estado` contiene
     `estado` y contiene `estado_coolify`; `Recipe` == `', '.join(valores de receta en orden)` (hoy:
     `docker-compose.yml, .env.example, .env.rclone.example, .env.api.example, README.md, CREDENTIALS.md, REPLICATION.md`,
     `catalogo.yaml:12-19`).
   - `test_el_documento_registra_la_revision_de_env_rclone`: `docs/transformacion-hefesto.md` tiene una línea igual a
     esta constante (comparada con `in texto.splitlines()`):
     ```python
     REVISION_ENV_RCLONE = ('- `.env.rclone.example` revisado (10-dic): no cambia. Los scopes mínimos y '
                            '`disable_site_permission = true` viven en `config/rclone/*.conf.example`, '
                            'y el archivo no trae valores reales: solo nombres de variable o marcadores.')
     ```
     y las líneas no comentadas de `.env.rclone.example` no contienen `Files.Read.All`,
     `Files.ReadWrite.All` ni `Sites.Read.All`.
2. Rojo: `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 3 --rojo 'python3 -m unittest tests.test_documentacion -v'` → 0.
3. Crear `CATALOGO.md`: título `# Catálogo — Hefesto Vault`, y las seis líneas `**Etiqueta**: valor` con este mapeo
   desde `catalogo.yaml` (copiar los valores, no inventar): Código=`kit`; Nombre=`nombre`; Propósito=`descripcion`;
   Stack=`software`; Estado=`<estado> (Coolify: <coolify.estado_coolify>)`; Recipe=los valores de `receta.*` separados
   por `, `. Sin ninguna URL. `catalogo.yaml` se conserva (lo lee el portal; fuera de alcance borrarlo).
4. `docs/transformacion-hefesto.md`: insertar esa línea (el valor de `REVISION_ENV_RCLONE`, en columna 0, en una sola
   línea) inmediatamente después de `:153` (`  - Reducir o cambiar los scopes **exige re-consentir**.`) y antes de
   `:154` (`- **Segundo factor**: …`), para no partir la lista del bloque «Scope mínimo de OneDrive» (`:144-153`).
5. Verde y commit.

**Verificación**
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 3 'python3 -m unittest tests.test_documentacion -v'` → 0.
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 3 'bash scripts/check-secrets.sh'` → 0.

**Commit**: «Catálogo en CATALOGO.md alineado por test con catalogo.yaml, y revisión escrita de .env.rclone.example» — rutas `CATALOGO.md docs/transformacion-hefesto.md tests/test_documentacion.py`.

## Tarea 4: la puerta TLS en rojo de verdad

**Pasos**
1. `tests/tls_destino.bats` (commit propio):
   - al principio del cuerpo de «el destino remoto sin verificar se rechaza», «un servicio de la lista blanca es local»
     y «el guard invocado es el canonico, con su procedencia» agregar `[ -f "$GUARD" ]`; al principio de los cuatro
     «la puerta …» agregar `[ -f "$PREFLIGHT" ]`;
   - en «el destino remoto sin verificar se rechaza», después de cada `[ "$status" -ne 0 ]`: para `disable` y `prefer`,
     `[[ "$output" == *"TLS sin verificar"* ]]`; para `verify-ca`, `[[ "$output" == *"verify-ca no se admite"* ]]`
     (textos medidos hoy en la salida de `ops/tls_destino.sh`).
2. Verde sobre la rama: `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 4 'bats tests/tls_destino.bats'` → 0. Commit.
3. Primero, si quedó de un intento anterior:
   `git -C <wt> worktree list --porcelain | grep -qx 'worktree /home/cesar/ai-worktrees/.tmp-vault2fa-rojo' && git -C <wt> worktree remove --force /home/cesar/ai-worktrees/.tmp-vault2fa-rojo`
   (solo esa ruta exacta; si no existe, el `grep` sale 1 y no se hace nada). Después
   `git -C <wt> worktree add --detach /home/cesar/ai-worktrees/.tmp-vault2fa-rojo HEAD` (el HEAD con el commit del
   paso 2). Llamemos `<tmp>` a esa ruta. Copiar ahí el bats anterior como contraste:
   `git -C <wt> show "$(git -C <wt> log -1 --format=%H -- tests/tls_destino.bats)~1:tests/tls_destino.bats" > <tmp>/tests/tls_viejo.bats`
   (el padre del último commit que tocó el bats, no `HEAD~1`: sigue valiendo aunque entre otro commit) y comprobar
   `! grep -q 'TLS sin verificar' <tmp>/tests/tls_viejo.bats` (es el bats viejo de verdad).
4. **Rojo (a), guard ausente:** `rm <tmp>/ops/tls_destino.sh <tmp>/ops/preflight.sh`.
   - `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 4 --rojo 'bats <tmp>/tests/tls_destino.bats'` → 0.
   - `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 4 'bats <tmp>/tests/tls_destino.bats | tee /dev/stderr | grep -cE "^not ok [0-9]+ (el destino remoto sin verificar se rechaza|un servicio de la lista blanca es local|el guard invocado es el canonico, con su procedencia|la puerta .*)$" | grep -qx 7'` → 0.
   - Contraste (el bats viejo pasaba ese caso sin guard):
     `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 4 'bats <tmp>/tests/tls_viejo.bats | tee /dev/stderr | grep -qE "^ok [0-9]+ el destino remoto sin verificar se rechaza$"'` → 0.
5. **Rojo (b), guard que rechaza sin decir por qué:** `git -C <tmp> checkout -- ops/` y
   `printf '#!/usr/bin/env bash\nexit 1\n' > <tmp>/ops/tls_destino.sh`.
   - `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 4 'bats <tmp>/tests/tls_destino.bats | tee /dev/stderr | grep -qE "^not ok [0-9]+ el destino remoto sin verificar se rechaza$"'` → 0.
   - Contraste: `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 4 'bats <tmp>/tests/tls_viejo.bats | tee /dev/stderr | grep -qE "^ok [0-9]+ el destino remoto sin verificar se rechaza$"'` → 0.
   (Sin `pipefail` a propósito en estos comandos: bats sale ≠ 0 y lo que cuenta es el `grep`.)
6. `git -C <wt> worktree remove --force /home/cesar/ai-worktrees/.tmp-vault2fa-rojo` (solo el worktree temporal que
   creó esta tarea). **Este paso se ejecuta siempre**, también si un paso anterior falló o se escribió `bloqueo.md`. En los comandos, `<tmp>` se escribe con la ruta absoluta completa.

**Commit** (paso 2): «La puerta TLS exige que el guard exista y el mensaje concreto: sin eso un guard ausente pasaba el test de rechazo» — ruta `tests/tls_destino.bats`.

## Tarea 5: los nombres de test del plan, con aserciones que no pasan con un buscador roto

**Pasos**
1. `tests/test_privacidad.py`:
   - renombrar `test_el_paquete_no_declara_la_interfaz_describe_como_se_busca` (`:63`) a
     `test_no_existe_interfaz_describe_como_se_busca` (mismo cuerpo);
   - reemplazar `test_minimo_de_caracteres` (`:73-76`) y `test_tope_de_resultados` (`:78-80`) por
     `test_minimo_de_caracteres_y_tope_de_resultados`, con: las tres aserciones de `:74-76`;
     `self.assertTrue(self.buscador().buscar('adm'))` (3 caracteres sí busca); y con 50 titulares `Cuenta {i}`,
     `self.assertEqual(len(BuscadorDePersonas(titulares).buscar('cuenta')), 20)`;
   - reemplazar `test_el_endpoint_exige_token` (`:150-152`) y `test_el_endpoint_devuelve_el_registro` (`:154-…`) por
     `test_el_endpoint_exige_token_y_devuelve_el_registro`, con todas las aserciones de ambos sin cambios.
2. Rojo de las aserciones nuevas contra un buscador roto (`buscar` siempre `[]`):
   `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 5 --rojo 'python3 -c "import sys, unittest; sys.path[:0] = [\"api\", \"tests\"]; import privacidad; privacidad.BuscadorDePersonas.buscar = lambda self, q: []; import test_privacidad; r = unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.loadTestsFromName(\"test_privacidad.Buscador.test_minimo_de_caracteres_y_tope_de_resultados\")); sys.exit(not r.wasSuccessful())"'` → 0.
3. Rojo del tope (el buscador con tope 50 devuelve las 50 cuentas; `buscar` lee el global en
   `api/privacidad/buscador.py:70`):
   `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 5 --rojo 'python3 -c "import sys, unittest; sys.path[:0] = [\"api\", \"tests\"]; import privacidad.buscador as b; b.TOPE_RESULTADOS = 50; import test_privacidad; r = unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.loadTestsFromName(\"test_privacidad.Buscador.test_minimo_de_caracteres_y_tope_de_resultados\")); sys.exit(not r.wasSuccessful())"'` → 0
   (la salida muestra el fallo en `assertEqual(…, 20)`: `50 != 20`).
4. Commit.

**Verificación**
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 5 'python3 -m unittest tests.test_privacidad -v'` → 0.
- `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 5 'set -o pipefail; python3 -m unittest -v tests.test_privacidad 2>&1 | tee /dev/stderr | grep -cE "^(test_no_existe_interfaz_describe_como_se_busca|test_minimo_de_caracteres_y_tope_de_resultados|test_el_endpoint_exige_token_y_devuelve_el_registro) .* ok$" | grep -qx 3'` → 0.

**Commit**: «Los tests de privacidad llevan los nombres del plan y ya no pasan con un buscador que devuelve vacío» — ruta `tests/test_privacidad.py`.

## Tarea 6: verificación visual de la consola con Playwright (Python, claro/oscuro, escritorio/móvil, con datos y sin API)

**Pasos**
1. Crear `tests/visual/capturas.py` (Python, `playwright.sync_api`, solo biblioteca estándar además de Playwright):
   - Docstring: «Capturas de la consola con un servidor de prueba local: modo `datos` (la API responde JSON
     sintético) y modo `sin-api` (la API responde 503). Se ejecuta con
     `uv run --no-project --with playwright==1.65.3 python tests/visual/capturas.py`.»
   - Rutas absolutas: `RAIZ = Path(__file__).resolve().parents[2]`; se sirve `RAIZ / 'ui'` y se escribe en
     `RAIZ / 'docs' / 'capturas'` (no depende del directorio desde el que se corra).
   - Servidor propio en un hilo: `http.server.ThreadingHTTPServer(('127.0.0.1', 0), functools.partial(Handler,
     directory=str(RAIZ / 'ui')))` (puerto libre elegido por el SO). `Handler` hereda de `SimpleHTTPRequestHandler`,
     tiene un atributo de clase `modo` (`'datos'` o `'sin-api'`, se cambia entre series) y **sobrescribe `do_GET`**:
     si la ruta (sin query) empieza por `/api/v1/`, responde según el modo; si no, delega en `super().do_GET()`.
     Además sobrescribe `do_POST`, `do_PUT`, `do_PATCH` y `do_DELETE`: toda ruta `/api/v1/*` con un método distinto
     de GET responde **503** con el cuerpo de error de abajo (en los dos modos); cualquier otra ruta, 405. Toda
     respuesta de `/api/v1/*` lleva `Content-Type: application/json; charset=utf-8` (`ui/app.js:20` rechaza otro tipo
     con «Sesión vencida…»).
     - Modo `sin-api`: toda `/api/v1/*` → 503 con `{"error": "API no disponible en la captura"}`.
     - Modo `datos` (valores sintéticos, literales):
       - `/api/v1/health` → 200 `{"storage": "mounted", "max_upload_bytes": 1048576}` (`ui/app.js:192-194`);
       - `/api/v1/files` (cualquier `?path=`) → 200 `{"items": [{"name": "Carpeta de ejemplo", "type": "directory", "size": 0, "modified": 1700000000}, {"name": "respaldo-de-ejemplo.txt", "type": "file", "size": 2048, "modified": 1700000000}], "total": 2}` (`ui/app.js:142-179`);
       - `/api/v1/privacidad` → 200 con los campos que lee `ui/app.js:206-213`: `{"ley": "Ley 21.719", "articulo": "art. de ejemplo", "base_licitud_etiqueta": "Base de licitud de ejemplo", "finalidad": "Finalidad de ejemplo", "categorias": ["Categoría de ejemplo"], "conservacion": "Plazo de ejemplo", "destinatarios": ["Destinatario de ejemplo"], "como_se_busca": "Descripción de ejemplo"}`;
       - cualquier otra `/api/v1/*` por GET → 503 con el cuerpo de error.
   - Imprime `AVISO: capturas con un servidor de prueba local (datos sintéticos y sin API)` al empezar. Apaga el
     servidor (`shutdown`) en un `finally`.
   - Antes de generar, borra `docs/capturas/consola-*.png` que existan; crea `docs/capturas/` si falta.
   - Chromium headless. Por cada modo en (`datos`, `sin-api`), cada `color_scheme` en (`light`, `dark`) y cada viewport
     en (escritorio 1280×800, móvil 390×844): `browser.new_context(color_scheme=…, viewport=…, device_scale_factor=1)`,
     `goto` a la raíz, y **en este orden**:
     1. Esperar el estado (no confiar en `networkidle`):
        - `datos`: `page.wait_for_function("document.querySelectorAll('#file-list tr').length === 2")` y
          `page.wait_for_function("document.getElementById('mount-status').textContent === 'Conectado'")`; después
          comprobar `page.locator('#error').is_hidden()`; y
          `page.wait_for_function("document.querySelectorAll('#privacidad-datos dt').length === 5")` (la privacidad es
          una petición aparte, `ui/app.js:203-227`).
        - `sin-api`: `page.wait_for_function("document.getElementById('error').textContent === 'API no disponible en la captura'")`,
          `page.wait_for_function("document.getElementById('privacidad-resumen').textContent === 'No se pudo consultar la base legal del sistema.'")`
          y `page.wait_for_function("document.getElementById('mount-status').textContent === 'Sin conexión'")`.
     2. Guardar la captura con el foco todavía en el documento (sin pulsar `Tab`):
        `docs/capturas/consola-{datos,sin-api}-{claro,oscuro}-{escritorio,movil}.png` con
        `page.screenshot(path=…, full_page=True)` (página completa: la tabla `#file-list` y `#error` quedan bajo los
        800 px del viewport).
     3. Después, comprobar el `skip-link`: `a.skip-link` existe, pulsar `Tab` y
        `page.evaluate("document.activeElement.classList.contains('skip-link')")` es verdadero. No se guarda otra captura.
   - Tras guardar, por cada PNG: tamaño > 10 240 bytes, firma PNG y ancho de la cabecera IHDR (bytes 16–20,
     big-endian) igual al ancho del viewport y alto IHDR (bytes 20–24, big-endian) mayor o igual al alto del viewport. Cualquier fallo (espera agotada, aserción) → mensaje en stderr y salida 1.
2. `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 6 'uv run --no-project --with playwright==1.65.3 python tests/visual/capturas.py && test "$(find docs/capturas -name "consola-*.png" -newer tests/visual/capturas.py | wc -l)" -eq 8 && test "$(find docs/capturas -name "consola-datos-*.png" | wc -l)" -eq 4 && test "$(find docs/capturas -name "consola-sin-api-*.png" | wc -l)" -eq 4'` → 0.
3. Si `uv run` no puede obtener `playwright` o chromium no arranca, `bloqueo.md` con el error literal y PARA (no
   instales nada por otra vía).
4. El arquitecto mira las 8 imágenes antes de aprobar (`revisar` no lo sustituye): en `datos`, la tabla con dos filas,
   «Conectado» y la base legal; en `sin-api`, el mensaje de error.
5. `docs/transformacion-hefesto.md:137`: `` `~/Dev/reports/personal/capturas/vault2fa/` `` → `` `docs/capturas/` (servidor de prueba local: datos sintéticos y sin API) ``.

**Commit** (con `git add` previo de las rutas nuevas): «Verificación visual de la consola en claro y oscuro, escritorio y móvil, con datos sintéticos y sin API, con su script» — rutas `tests/visual/capturas.py docs/capturas/ docs/transformacion-hefesto.md`.

## Tarea final

Número exacto de tests de unittest al final: 83 (hoy) + 7 (Tarea 1) + 3 (Tarea 3) − 2 (fusiones de la Tarea 5) = **91**.

Por `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-mvp-r2 final '<cmd>'`, una a la vez, sobre el HEAD final, → 0:
- `for c in gitleaks bats shellcheck jq uv npm; do command -v "$c" >/dev/null || { echo "falta $c"; exit 1; }; done`
  (la primera; si falta alguno, `bloqueo.md` y PARA; medido hoy: están todos. `command -v` con varios nombres sale 0 si
  encuentra uno solo, por eso va uno por uno)
- `set -o pipefail; python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee /dev/stderr | awk '/^Ran [0-9]+ tests?/{n=$2} END{exit !(n==91)}'`
- `bats tests`
- `npm run --silent lint:shell` (el mismo comando de `package.json:13`; `npm run` no instala nada)
- `bash scripts/check-secrets.sh`
- `gitleaks detect --source . --redact --no-banner`
- `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
- `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`
- `test -z "$(git status --porcelain -- . ":!.superpowers")"`

## Fuera de alcance

- Estilo de `#error`: `error()` le pone `className = 'error'` (`ui/app.js:12`), pero la hoja solo estiliza
  `#message.error` (`ui/style.css:389`), así que en la serie `sin-api` el error sale como texto sin caja de peligro.
  Es un defecto visual conocido y queda fuera de este plan (no se toca `ui/style.css`); en la revisión del paso 4 de la
  Tarea 6 **no** es motivo de rechazo: basta con que el texto del error se lea en las 4 capturas `sin-api`.

- Lo mismo que el r1: paquetes `hefesto/laravel-*`, Authelia/TOTP propio, ampliar scopes, Coolify/App/deploy keys,
  arquitectura de archivos, E2E contra un despliegue real.
- Endurecer el guion canónico `scripts/estado-coolify.sh` del otro repo (queda anotado en el comentario).
- Contenido de `.env.rclone.example` (decidido: no cambia).
- Push, PR y merge: los hace el arquitecto; merge pendiente de confirmación de otra casa (zona sensible).

## Crítica del plan (registro)

- Ronda 3 (10-dic, Opus, 9 objeciones), todas incorporadas: `:152` se conserva (solo se reemplazan `:153-171`);
  validación numérica de `COOLIFY_SSH_PID` con su test (total 91); `git add` previo para rutas nuevas; diagnóstico 2
  alineado con la Tarea 4; worktree temporal idempotente y su limpieza siempre; Tarea 6 con rutas absolutas, espera
  explícita del estado, captura antes del `Tab`, `do_GET` y métodos no GET a 503, y serie con datos sintéticos además
  de la serie sin API (8 capturas); `command -v` de las herramientas y `npm run --silent lint:shell` en la final;
  `env -C <wt>` en todas las verificaciones.

## Crítica ronda 4 (Opus, 10-dic): 4 objeciones, incorporadas

(1) la compuerta de herramientas de la Tarea final comprueba una por una con un `for`; (2) `_ss_falso` escribe la línea
en `base/ss.txt` con `write_text` y el falso `ss` hace `cat`, más una aserción de que la línea llegó literal; (3) el
test del catálogo compara también Propósito, Stack y Recipe completo contra `catalogo.yaml`; (4) `REVISION_ENV_RCLONE`
dice «no trae valores reales: solo nombres de variable o marcadores», que es lo que prueba
`Secretos.test_los_ejemplos_de_entorno_no_traen_valores` (`tests/test_documentacion.py:51-62`).

## Crítica ronda 5 (Opus, 10-dic): 5 objeciones, incorporadas

(1) Tarea 1 nombra los cinco tests de rechazo y el de aceptación, con `resultado.returncode`; (2) capturas con
`full_page=True` y alto IHDR ≥ viewport; (3) esperas de la privacidad y de «Sin conexión»; (4) estilo de `#error`
declarado en «Fuera de alcance»; (5) el bats viejo sale del padre del último commit que lo tocó, con comprobación.

## Sellado forzado (César, 10-dic)

Quinta ronda de crítica Opus cumplida (tope que fijó César). Las 5 objeciones de la ronda 5 están incorporadas; no
queda ninguna objeción pendiente conocida. Se sella con `ARQ_CRITICA_PLAN=0` para no abrir una sexta ronda. La única
decisión que se tomó en vez de corregir es el estilo de `#error` (objeción 4): es cosmético, no afecta la seguridad ni
los tests, y queda en «Fuera de alcance» para que César decida si entra en otro plan.

PLAN_LISTO
