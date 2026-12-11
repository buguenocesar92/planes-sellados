# Plan ic02-rotar-vpn-r3: el CI del PR #73 en verde (ansible-lint `command-instead-of-module` en el rol wireguard)

> **r3 (4-dic):** el PR #73 (`fix/ic02-rotar-vpn-sin-muni` → `main`, HEAD `54adf8c`) tiene el job
> «Lint (yamllint, ansible-lint, shellcheck)» en `fail` (run 47260467468, paso `ansible-lint`):
> `command-instead-of-module: systemctl used in place of systemd module` en `roles/wireguard/tasks/main.yml:43`
> («Comprobar que no hay una rotación de PSK sin confirmar»), una tarea que agregó este mismo carril (Tarea 5 de
> `ic02-rotar-vpn-r2`, commit `517152a`). «Tests (bats)» y «Secretos (gitleaks)» están en `pass`. Como el paso
> `ansible-lint` falló, el paso `make shellcheck` del mismo job **no llegó a correr** en el CI: este plan corre
> shellcheck en local sobre los scripts del carril y el CI lo confirma al volver a correr.
> - **Base de revisión:** `156127026df537e4a29283e8d022dad4858de42d` (la del `base.txt` de `ic02-rotar-vpn-r2`, anterior
>   al trabajo del carril), para que `revisar` vea el carril entero. El arquitecto sella y deja esa base en el
>   `base.txt` del estado de `ic02-rotar-vpn-r3`.
> - **HEAD esperado al empezar:** `54adf8c`. Al cerrar: `54adf8c` + 1 commit (Tarea 1).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ic02-rotar-vpn ic02-rotar-vpn-r3`
>   (Codex en sandbox escribe, el script verifica y commitea; nunca MiniMax). Este plan no tiene bloques `codigo`: la
>   edición es de texto conocido y la hace un bloque shell determinista.
> - **Con la opción B** las reglas para el «constructor» (espera de carga-segura antes de cada `verificar.sh`, timeouts,
>   escribir bloqueo.md y PARAR, comprobar HEAD y el bloque VERIFICAR abierto) las cumple el guion y `construir-b.py`
>   (sin tope de tiempo; un bloque que sale ≠ 0 escribe bloqueo.md y para). Las reglas siguen vigentes.
> - Sin decisión de producto: es un ajuste de lint sin cambio de comportamiento.

Repo `infra-contabo` (Hefesto, org `Hefesto-spa`). Worktree `/home/cesar/ai-worktrees/infra-contabo-ic02-rotar-vpn`,
rama `fix/ic02-rotar-vpn-sin-muni`, PR #73 con base `main`.

## Trabajo ya implementado (no se reescribe)

Tareas 1–5 de `ic02-rotar-vpn-r2` (plan sellado en el estado del arquitecto y copia en
`.superpowers/minimax/ic02-rotar-vpn-r2/plan.md`, más su `anexo-arquitecto.md`): `befaf59`, `28c3f8f`, `4f63260`,
`62b6258`, `517152a`, y `54adf8c` (retira `.superpowers/minimax/ic02-rotar-vpn/plan.md` del índice). Este plan no
toca nada de eso salvo las líneas 41–44 de `roles/wireguard/tasks/main.yml`.

## Diagnóstico

- `roles/wireguard/tasks/main.yml:43-48`: la tarea «Comprobar que no hay una rotación de PSK sin confirmar» corre
  `ansible.builtin.command: systemctl is-active --quiet wg-revertir.timer` con `failed_when: false` y
  `changed_when: false`, y registra `wireguard_reversion_pendiente`. Es una consulta de solo lectura.
- `:50-59`: «Negarse a aplicar peers con una rotación sin confirmar» lee `wireguard_reversion_pendiente.rc == 0`
  (0 = temporizador activo). El contrato entre las dos tareas es el código de salida de `systemctl is-active`.
- La regla `command-instead-of-module` (perfil `basic`, `.ansible-lint` usa `profile: moderate`) marca todo
  `systemctl` en `command`.
- **Por qué no `ansible.builtin.systemd_service`:** el módulo declara
  `required_one_of=[['state', 'enabled', 'masked', 'daemon_reload', 'daemon_reexec']]` (comprobado en
  `~/.local/share/pipx/venvs/ansible-lint/lib/python3.12/site-packages/ansible/modules/systemd_service.py:357`): no
  admite una consulta pura. Pasarle `state: started|stopped` cambiaría el temporizador (justo lo que la tarea no debe
  hacer); `daemon_reload` tiene efectos. Además `wg-revertir.timer` es una unidad transitoria (`systemd-run`, la arma
  `wg-armar-reversion`) que la mayor parte del tiempo no existe; habría que reescribir también la tarea `fail` para leer
  `status.ActiveState`. Cambio mayor, con riesgo, para un ajuste de lint.
- **Elegido: `# noqa: command-instead-of-module`** en la línea del `command`, con el motivo en comentario. Precedente en
  el repo: `roles/montajes/tasks/main.yml:36` (`mount -o remount /dev/shm # noqa: command-instead-of-module`, con su
  motivo en el comentario de `:33-34`). `.yamllint:6` admite un espacio antes del comentario; la línea queda en 106
  columnas (máximo 120, `.yamllint:3`).
- **Por qué no rompe `tests/wg-reversion.bats:210-222`:** el test toma la tarea con `tarea` (`tests/ayudante.bash:51`,
  `yaml.safe_load` → JSON): el comentario YAML no entra en el valor del `command`, así que sigue conteniendo
  `wg-revertir.timer` y `not ansible_check_mode` (en el `when`). Los `grep -n 'name: …'` de `:215-217` siguen
  encontrando los nombres de tarea sin cambios y en el mismo orden (las dos líneas de comentario nuevas van antes del
  `- name:`). La tarea `fail` no cambia: `wireguard_reversion_activa` y `wg-confirmar` siguen ahí. Con
  `systemd_service` el test también pasaría, pero exigiría reescribir la tarea `fail` (otra superficie) sin ganar nada.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es una anotación de lint sobre una tarea de Ansible; no hay estructura de código que cambiar.

## Tarea 1: `noqa` justificado en la consulta de `wg-revertir.timer`

Archivo: `roles/wireguard/tasks/main.yml` (único).

1. Rojo (reproduce el fallo del CI en local, acotado al rol):
   `bash $S/verificar.sh ic02-rotar-vpn-r3 1 --rojo '~/bin/carga-segura ic02-rotar-vpn-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint --offline roles/wireguard'`
   Debe fallar con `command-instead-of-module` en `roles/wireguard/tasks/main.yml:43`. Si falla por otra causa, se
   anota en `reporte.md` (lo hace el guion leyendo el último bloque de `verificacion.txt`).
2. Cambio (texto exacto). Reemplazar:

```yaml
# deshecho cuando el temporizador restaure wg0.conf.anterior: se niega en vez de revertir una baja de peer.
- name: Comprobar que no hay una rotación de PSK sin confirmar
  ansible.builtin.command: systemctl is-active --quiet wg-revertir.timer
```

   por:

```yaml
# deshecho cuando el temporizador restaure wg0.conf.anterior: se niega en vez de revertir una baja de peer.
# Con command y no con systemd_service: el módulo exige state, enabled, masked o daemon_* (no hay consulta pura) y
# la tarea siguiente lee el código de salida de is-active (0 = temporizador activo).
- name: Comprobar que no hay una rotación de PSK sin confirmar
  ansible.builtin.command: systemctl is-active --quiet wg-revertir.timer # noqa: command-instead-of-module
```

   `git diff --numstat` del archivo: `3	1`. Nada más cambia.
3. Verde:
   `bash $S/verificar.sh ic02-rotar-vpn-r3 1 '~/bin/carga-segura ic02-rotar-vpn-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint --offline roles/wireguard'`
   `bash $S/verificar.sh ic02-rotar-vpn-r3 1 '~/bin/carga-segura ic02-rotar-vpn-r3-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/wireguard'`
   `bash $S/verificar.sh ic02-rotar-vpn-r3 1 '~/bin/carga-segura ic02-rotar-vpn-r3-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/wg-reversion.bats'`
4. Commit:
   `git -c core.fsmonitor=false commit --only -m "wireguard: la consulta de wg-revertir.timer sigue con systemctl is-active y noqa de ansible-lint (systemd_service no consulta sin cambiar estado y la tarea siguiente lee el código de salida)" -- roles/wireguard/tasks/main.yml`

## Final

```
bash $S/verificar.sh ic02-rotar-vpn-r3 final '~/bin/carga-segura ic02-rotar-vpn-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh ic02-rotar-vpn-r3 final '~/bin/carga-segura ic02-rotar-vpn-r3-final -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh ic02-rotar-vpn-r3 final '~/bin/carga-segura ic02-rotar-vpn-r3-final -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck scripts/wg-peer-rotar-psk.sh roles/wireguard/files/wg-armar-reversion roles/wireguard/files/wg-confirmar roles/wireguard/files/wg-revertir tests/stubs/rotar-psk-make tests/stubs/rotar-psk-ping tests/stubs/rotar-psk-sudo tests/stubs/rotar-psk-wg tests/stubs/rotar-psk-wg-quick tests/stubs/rotar-psk-ssh'
```

- El tercero cubre en local lo que el CI no llegó a correr (paso `make shellcheck` saltado tras el fallo de
  `ansible-lint`), con el mismo `shellcheck` sin `-x` que usa `make shellcheck` (`Makefile:93-94`), sobre los scripts
  de este carril que están en `SCRIPTS_SH` (`Makefile:71,84`).
- `ansible-lint` del repo entero, `yamllint -s .`, `make shellcheck` completo, la suite bats y gitleaks los corre el CI.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar la rama. **El guion del ejecutor no lo corre**:

```
bash $S/verificar.sh ic02-rotar-vpn-r3 final 'P=73 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto: «skipping» no vale.

## Límites del constructor

- Motor: bats y los linters del repo (`ansible-lint --offline`, `yamllint`, `shellcheck`), cada uno envuelto en
  `~/bin/carga-segura`. Nunca `CARGA_MAX_TRABAJOS` ni `CARGA_MAX`. Sin red (`--offline`: no instala `requirements.yml`).
- (a) Prohibido docker y toda inspección de contenedores o procesos ajenos. No hay `## Docker permitido`.
- (b) Prohibido leer `.env`, sops, tokens o llaves; nada contra servidores (`make apply|check|verificar`, `VIA=`, ssh).
- (c) Prohibido editar `verificacion.txt` a mano; solo `verificar.sh ic02-rotar-vpn-r3 …` lo escribe.
- (d) Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, bloqueo.md y parar.
- (e) Prohibido `gh`, push y el final remoto.
- Nunca commitear nada bajo `.superpowers/` (ignorado, `.gitignore:12`; `tests/gitignore.bats` falla si se rastrea).

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ic02-rotar-vpn ic02-rotar-vpn-r3`.
Sin bloques `codigo`.

```guion tarea=0 fase=shell
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
if [ "$(git rev-parse HEAD)" != "$(git rev-parse 54adf8c)" ]; then
  echo "HEAD no es 54adf8c (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura ic02-rotar-vpn-r3-espera -- true
bash $S/verificar.sh ic02-rotar-vpn-r3 1 --rojo '~/bin/carga-segura ic02-rotar-vpn-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint --offline roles/wireguard'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *command-instead-of-module* ]]; then
  printf '%s\n' "- Tarea 1, rojo t1: ansible-lint no falló por command-instead-of-module (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
python3 - <<'PY'
p = "roles/wireguard/tasks/main.yml"
t = open(p, encoding="utf-8").read()
viejo = """# deshecho cuando el temporizador restaure wg0.conf.anterior: se niega en vez de revertir una baja de peer.
- name: Comprobar que no hay una rotación de PSK sin confirmar
  ansible.builtin.command: systemctl is-active --quiet wg-revertir.timer
"""
nuevo = """# deshecho cuando el temporizador restaure wg0.conf.anterior: se niega en vez de revertir una baja de peer.
# Con command y no con systemd_service: el módulo exige state, enabled, masked o daemon_* (no hay consulta pura) y
# la tarea siguiente lee el código de salida de is-active (0 = temporizador activo).
- name: Comprobar que no hay una rotación de PSK sin confirmar
  ansible.builtin.command: systemctl is-active --quiet wg-revertir.timer # noqa: command-instead-of-module
"""
if t.count(viejo) == 1:
    t = t.replace(viejo, nuevo)
elif t.count(nuevo) != 1:
    raise SystemExit("roles/wireguard/tasks/main.yml no tiene el texto esperado")
open(p, "w", encoding="utf-8").write(t)
PY
test "$(git diff --name-only)" = roles/wireguard/tasks/main.yml
test "$(git diff --numstat -- roles/wireguard/tasks/main.yml | cut -f1,2)" = "$(printf '3\t1')"
~/bin/carga-segura ic02-rotar-vpn-r3-espera -- true
bash $S/verificar.sh ic02-rotar-vpn-r3 1 '~/bin/carga-segura ic02-rotar-vpn-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint --offline roles/wireguard'
~/bin/carga-segura ic02-rotar-vpn-r3-espera -- true
bash $S/verificar.sh ic02-rotar-vpn-r3 1 '~/bin/carga-segura ic02-rotar-vpn-r3-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/wireguard'
~/bin/carga-segura ic02-rotar-vpn-r3-espera -- true
bash $S/verificar.sh ic02-rotar-vpn-r3 1 '~/bin/carga-segura ic02-rotar-vpn-r3-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/wg-reversion.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!roles/wireguard/tasks/main.yml')"
git -c core.fsmonitor=false commit --only -m "wireguard: la consulta de wg-revertir.timer sigue con systemctl is-active y noqa de ansible-lint (systemd_service no consulta sin cambiar estado y la tarea siguiente lee el código de salida)" -- roles/wireguard/tasks/main.yml
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura ic02-rotar-vpn-r3-espera -- true
bash $S/verificar.sh ic02-rotar-vpn-r3 final '~/bin/carga-segura ic02-rotar-vpn-r3-final -- red-team-fuzzer .'
~/bin/carga-segura ic02-rotar-vpn-r3-espera -- true
bash $S/verificar.sh ic02-rotar-vpn-r3 final '~/bin/carga-segura ic02-rotar-vpn-r3-final -- universal-pattern-detector --with-semgrep .'
~/bin/carga-segura ic02-rotar-vpn-r3-espera -- true
bash $S/verificar.sh ic02-rotar-vpn-r3 final '~/bin/carga-segura ic02-rotar-vpn-r3-final -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck scripts/wg-peer-rotar-psk.sh roles/wireguard/files/wg-armar-reversion roles/wireguard/files/wg-confirmar roles/wireguard/files/wg-revertir tests/stubs/rotar-psk-make tests/stubs/rotar-psk-ping tests/stubs/rotar-psk-sudo tests/stubs/rotar-psk-wg tests/stubs/rotar-psk-wg-quick tests/stubs/rotar-psk-ssh'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 54adf8c..HEAD)" = 1
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/ic02-rotar-vpn-r3/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de ic02-rotar-vpn-r3 (2026-12-04 02:11, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/ic02-rotar-vpn-r3/plan.md:14` — `construir-b.py` no puede ejecutarse: no existe el plan sellado `~/.local/state/minimax-arquitecto/infra-contabo-ic02-rotar-vpn-32af9120bc95/ic02-rotar-vpn-r3/plan.md` (solo existen estados r2 y anterior). Corrección exacta: sellar este plan creando ese `plan.md` y su `base.txt` antes de invocar `construir-b.py`.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: La objeción de «plan sin sellar» es falso positivo: el arquitecto sella después de la crítica.

## Fuera de alcance

- Cambiar la tarea a `ansible.builtin.systemd_service` o tocar la tarea `fail` (ver Diagnóstico).
- Cualquier otro cambio del carril IC-02 (Tareas 1–5 de r2 ya implementadas) y la rotación real de la PSK.
- Hallazgos de `make shellcheck` en scripts que no son de este carril: se anotan en `reporte.md`, no se corrigen aquí.
- Push, PR y merge (los hace el arquitecto o César).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
