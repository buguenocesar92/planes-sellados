# xrc-release-030 — revisión del release v0.3.0 (develop → main, PR #7)

## Objetivo

Revisar con Opus el release v0.3.0 de `buguenocesar92/xeon-rc-orchestrator` antes de fusionar el PR #7
(develop → main). El código ya está construido y fusionado en `develop` por los PR #3, #4, #5, #6 y #8, cada uno con
revisiones aprobadas cuyo modelo no consta; el estado sellado de esos slugs se perdió (10-dic). Este plan pide un
solo cambio de código (Tarea 2, guarda de la reinstalación) y la limpieza de `.superpowers/` (Cierre A, la hace el arquitecto); lo demás se
revisa sin tocar: la base de revisión es `69497aa` (merge-base de `origin/main` y
`origin/develop`) y lo revisado es `69497aa..f30621c` sin `.superpowers/`. Si la revisión pide cambios, se corrigen
en un rN acotado por rama a `develop`.

Tras el merge, el CD (`scripts/cd-desplegar.sh:163-178`) solo despliega con check-runs verdes del commit; como el CI
no corre, quedará en «esperando CI» y v0.3.0 no se desplegará sola. Se informa como pendiente para César; no se
fuerza.

## Paso 0 — comprobar la base (antes de todo)

`git fetch origin && test "$(git merge-base origin/main origin/develop)" = 69497aa30f6888cbb4b97aa463fe2f8df2ce9947 && test "$(git rev-parse origin/develop)" = f30621c102aef9e53a5ccdf078ed1baa2cf4c616`
Si falla, detenerse y reportar (otra sesión movió las ramas).

## Diagnóstico (verificado en el árbol de `develop` f30621c)

- Python fijado: `.python-version` = `3.12`; `install.sh:42` sincroniza con `uv sync --frozen --managed-python` y
  `install.sh:77` aborta si `"$PYTHON_VENV" -P -c 'import xeon_rc'` falla.
- CD con vigilancia del bot: `scripts/cd-desplegar.sh:59-105` (`_bot_sano`, marcadores `bot-caido`/`bot-sigue-caido`,
  reinstalación con `"$CD_INSTALAR"` en `:94-101`); la unidad `deploy/xeon-rc-orchestrator.service.in:6-7` limita
  reinicios (`StartLimitIntervalSec=600`, `StartLimitBurst=10`), `:15-16` `Restart=always`, `RestartSec=5`.
- Traspaso probado contra tmux real: `tests/test_traspaso_real.py:20` (skipif sin tmux), `:127,199,233`; versión
  `0.3.0` en `pyproject.toml:3`, `src/xeon_rc/__init__.py:1` y `uv.lock`.
- Traspaso seguro (XRC-1/XRC-2): `src/xeon_rc/paneles.py:35` `RAICES_VETADAS = ("Dev/muni", "Dev/muni-kit")`,
  `:71-125` (`_vetada`, `_dentro`, `_gitdir_permitido`, `panel_permitido`); `src/xeon_rc/traspaso.py:213,228` filtran
  por `settings.traspaso_roots`; `traspaso.py:255` `_nombre`, `:260` `_escribir_reporte`, `:296` `_mensaje`;
  `src/xeon_rc/config.py:49` raíces por omisión `~/Dev/personal` y `~/ai-worktrees`, validador `:118-133`.
- `.superpowers/` está versionado: 58 archivos en `origin/develop`, 44 en `origin/main`; `.gitignore:1-8` no lo excluye.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? No: es una guarda de una condición en un script de shell y la revisión de código ya
construido; un patrón añadiría estructura sin resolver nada.

## Tarea 1 — rc-venv-python (PR #3)

Criterios: el venv usa el Python 3.12 de `.python-version` gestionado por uv; `install.sh` falla si el venv no importa
`xeon_rc` (con `-P`); el CI usa la misma versión. `tests/test_python_fijado.py:17-21` es una guarda de texto: el
informe de revisión lo dice así y no da por verificado con ella que `install.sh` exija `--managed-python`.
Tests: `tests/test_python_fijado.py:8,12,17,24`; `tests/test_install.py:125,131,146`.
Verificación: `uv sync --frozen --managed-python && test "$(.venv/bin/python -c 'import sys;print(f"{sys.version_info[0]}.{sys.version_info[1]}")')" = 3.12 && uv run pytest -q -p no:cacheprovider tests/test_python_fijado.py tests/test_install.py`

## Tarea 2 — rc-cd-vigila-bot (PR #4) y guarda de la reinstalación (código nuevo)

Criterios existentes: el CD vigila el bot en cada corrida, avisa una sola vez por caída, reinstala y reintenta; no exige
bot sin habilitar; los avisos no llevan rutas; la unidad limita reinicios. `tests/test_cd_units.py:14-19` es una guarda
de texto, no prueba de comportamiento: el informe de revisión lo dice así y no da por verificado con ella que «la unidad
limita reinicios».

Defecto introducido en este release: `scripts/cd-desplegar.sh:94-101` llama a `"$CD_INSTALAR"` (por omisión
`$CD_REPO/install.sh`, `:28`) cuando el bot está caído, antes de las guardas de `:141-151` y sin pasar por el CI, así
que reinstala y reinicia el bot desde una copia con cambios sin commitear o en otra rama.

Entrega (lo único que hace el constructor): en este mismo worktree (`/home/cesar/ai-worktrees/xrc-release-030`),
`git fetch origin && git switch -c fix/xrc-cd-guarda-reinstalar origin/develop` (la rama `release-030-integracion`
queda como está, sin commits; no se borra). Rojo: `git commit --only -m "test(cd): la vigilancia no reinstala desde una copia no desplegable" -- tests/test_cd.py`.
Verde: `git commit --only -m "fix(cd): no reinstalar el bot desde una copia no desplegable" -- scripts/cd-desplegar.sh README.md docs/operacion.md`. Luego
`git push -u origin fix/xrc-cd-guarda-reinstalar` y
`gh pr create -R buguenocesar92/xeon-rc-orchestrator --base develop --head fix/xrc-cd-guarda-reinstalar --title "CD: no reinstalar el bot desde una copia no desplegable" --body "La vigilancia del CD reinstalaba el bot desde la copia de trabajo aunque tuviera cambios, estuviera fuera de main o por delante de origin/main. Ahora avisa una vez y sale con 1."`.
El constructor NO fusiona ningún PR.

Cambio pedido en `scripts/cd-desplegar.sh` (el script corre con `set -euo pipefail`, `:19`):

1. Primera instrucción dentro de `if ! _bot_sano reintentar; then` (`:94`), antes de crear `bot-caido`, del aviso
   «se reinstala», del `reset-failed` y de `"$CD_INSTALAR"`, exactamente este bloque:

```bash
    cambios_copia=$(git -C "$CD_REPO" status --porcelain --untracked-files=no 2>/dev/null || echo error)
    rama_copia=$(git -C "$CD_REPO" symbolic-ref --short HEAD 2>/dev/null || true)
    if [[ -n "$cambios_copia" || "$rama_copia" != "main" ]] \
       || ! git -C "$CD_REPO" merge-base --is-ancestor HEAD refs/remotes/origin/main 2>/dev/null; then
        if [[ ! -e "$CD_ESTADO/bot-caido-copia" ]]; then
            : >"$CD_ESTADO/bot-caido-copia"
            "$CD_AVISAR" "xeon-rc-orchestrator: bot caído y la copia no es desplegable, no se reinstala"
        fi
        exit 1
    fi
```

   (`refs/remotes/origin/main` es la ref traída en corridas anteriores: una copia limpia en `main` con commits locales
   no publicados tampoco se reinstala.)
2. En la recuperación tras reinstalar (`:103-104`) el `rm -f` incluye también `"$CD_ESTADO/bot-caido-copia"`.
3. La rama `elif` de `:114` pasa a
   `elif [[ -e "$CD_ESTADO/bot-caido" || -e "$CD_ESTADO/bot-caido-copia" ]]; then` y su `rm -f` incluye
   `"$CD_ESTADO/bot-caido-copia"`; sigue avisando «bot recuperado».
4. Los comentarios de `:10-13` y `:59-65` se ajustan para decir que la vigilancia no corta el script salvo que la copia
   no sea desplegable: entonces no se reinstala, se avisa una vez (marcador `bot-caido-copia`) y se sale con 1.
5. `README.md:223-226` (vigilancia del bot): se añade la frase «Si la copia tiene cambios sin commitear, no está en
   `main` o va por delante de `origin/main`, no reinstala: avisa una vez y sale con error.»
6. `docs/operacion.md:22-24`: el arreglo del venv ya no está «sin fusionar»; se reescribe como «fusionado en v0.3.0
   (PR #3)» y se quita la frase «Hasta que se fusione…».
Nada más cambia en el script. Efecto aceptado, que el informe debe anotar: mientras la copia no sea desplegable y el bot
siga caído, la unidad del CD queda en `failed` en cada corrida y no hay otro aviso hasta que el bot se recupere; la
guarda va antes del `fetch` (`:120`), así que usa la `refs/remotes/origin/main` del último fetch, y sin esa ref la copia
nunca se reinstala sola (fallo cerrado).

Tests nuevos al final de `tests/test_cd.py` (rojo antes del cambio, verde después):

```python
AVISO_COPIA = "AVISO xeon-rc-orchestrator: bot caído y la copia no es desplegable, no se reinstala"


def _sin_reinstalar(texto):
    avisos = [linea for linea in texto.splitlines() if linea.startswith("AVISO")]
    assert "INSTALAR" not in texto and "reset-failed" not in texto and ", se reinstala" not in texto
    assert avisos and all("/" not in a for a in avisos)
    assert texto.splitlines().count(AVISO_COPIA) == 1


def test_vigila_no_reinstala_con_arbol_sucio(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False, instalar_repara=True)
    (repo / "a.txt").write_text("sucio\n")
    r1 = _run(e)
    r2 = _run(e)
    assert r1.returncode == 1 and r2.returncode == 1
    _sin_reinstalar(log.read_text())
    assert (tmp / "st" / "bot-caido-copia").exists() and not (tmp / "st" / "bot-caido").exists()


def test_vigila_no_reinstala_fuera_de_main(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False, instalar_repara=True)
    _git(repo, "checkout", "-q", "-b", "otra")
    r1 = _run(e)
    r2 = _run(e)
    assert r1.returncode == 1 and r2.returncode == 1
    _sin_reinstalar(log.read_text())


def test_vigila_no_reinstala_head_separado(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False, instalar_repara=True)
    _git(repo, "checkout", "-q", "--detach")
    r = _run(e)
    assert r.returncode == 1
    _sin_reinstalar(log.read_text())


def test_vigila_no_reinstala_con_commit_local_sin_publicar(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False, instalar_repara=True)
    _git(repo, "config", "user.email", "t@t")
    _git(repo, "config", "user.name", "t")
    (repo / "b.txt").write_text("local\n")
    _git(repo, "add", "b.txt")
    _git(repo, "commit", "-qm", "local")
    r = _run(e)
    assert r.returncode == 1
    _sin_reinstalar(log.read_text())


def test_vigila_copia_no_desplegable_se_rearma(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False, instalar_repara=False)
    (repo / "a.txt").write_text("sucio\n")
    _run(e)
    _git(repo, "checkout", "--", "a.txt")
    (tmp / "activo").touch()
    _run(e)
    texto = log.read_text()
    assert not (tmp / "st" / "bot-caido-copia").exists()
    assert texto.count("bot recuperado") == 1
    (tmp / "activo").unlink()
    (repo / "a.txt").write_text("x\n")
    _run(e)
    assert log.read_text().splitlines().count(AVISO_COPIA) == 2


def test_vigila_reinstalacion_limpia_marcador_copia(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False, instalar_repara=True)
    (tmp / "st").mkdir(exist_ok=True)
    (tmp / "st" / "bot-caido-copia").touch()
    r = _run(e)
    assert r.returncode == 0 and log.read_text().count("INSTALAR") == 1
    assert not (tmp / "st" / "bot-caido-copia").exists()


def test_vigila_reinstala_con_archivo_sin_seguimiento(env):
    tmp, repo, log, _ = env
    e = _vigilado(env, activo=False, instalar_repara=True)
    (repo / "nuevo.txt").write_text("x\n")
    r = _run(e)
    assert r.returncode == 0 and log.read_text().count("INSTALAR") == 1
```

Los tests existentes `tests/test_cd.py:63-247` siguen en verde sin cambios.
Verificación (rojo, antes del cambio): `uv run pytest -q -p no:cacheprovider tests/test_cd.py -k "no_reinstala or se_rearma or limpia_marcador_copia" >"$out"; cat "$out"; grep -qE '^6 failed' "$out" && ! grep -qiE '\berror' "$out"` (con `out=$(mktemp)` delante)
(`reinstala_con_archivo_sin_seguimiento` ya pasa hoy: protege `--untracked-files=no`).
Verificación (verde): `uv run pytest -q -p no:cacheprovider tests/test_cd.py tests/test_cd_units.py && bash -n scripts/cd-desplegar.sh && shellcheck scripts/cd-desplegar.sh`

## Tarea 3 — rc-traspaso-prueba (PR #5) y versión 0.3.0

Criterios: el traspaso reconecta paneles y reinicia la flota contra un tmux real con socket aislado, respeta paneles
ocupados y el servidor por omisión no deja rastros; versión 0.3.0 coherente en paquete, pyproject y lock. Ningún test
puede quedar saltado: tmux es obligatorio en esta verificación.
Tests: `tests/test_traspaso_real.py:127,199,233`; `tests/test_version.py:14,19,23`.
Verificación: `out=$(mktemp) && { command -v tmux >/dev/null || { echo 'falta tmux'; false; }; } && { uv run pytest -q -rs -p no:cacheprovider tests/test_traspaso_real.py tests/test_version.py >"$out"; rc=$?; cat "$out"; test $rc -eq 0 && ! grep -qiE '\bskipped\b' "$out"; }`

## Tarea 4 — documentación (PR #6)

Criterios: `README.md`, `CHANGELOG.md` (entrada 0.3.0), `docs/operacion.md` y `docs/PENDIENTE.md` no llevan secretos,
tokens, emails ni rutas de usuario; `docs/operacion.md` no da por pendiente nada que el release ya incluye; el `TRASPASO_ROOTS` documentado coincide con `config.py:49` y las raíces vetadas
con `paneles.py:35` (está en `README.md:250-252` y `CHANGELOG.md:7`).
Verificación: `! git diff 69497aa..f30621c -- README.md CHANGELOG.md docs/ | grep -nE '^\+.*([A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}|/home/[a-z]|ghp_|github_pat_|[0-9]{8,10}:[A-Za-z0-9_-]{30,}|Dev/muni/)' && grep -qE '^## .*0\.3\.0' CHANGELOG.md && grep -q '~/Dev/personal:~/ai-worktrees' README.md && grep -q '~/Dev/muni-kit' README.md && grep -q 'TRASPASO_ROOTS' CHANGELOG.md && ! grep -q 'sin fusionar' docs/operacion.md` (el último punto se cumple tras el verde de la Tarea 2)

## Tarea 5 — xrc-traspaso-seguro (PR #8, XRC-1 y XRC-2)

Criterios: XRC-1, el aviso de Telegram y el reporte no llevan email ni rutas (solo `reporte.name`, nombres saneados
con `_nombre`). XRC-2, solo se reconectan paneles con cwd dentro de `TRASPASO_ROOTS`, con muni vetado aunque se
configure, symlinks y `gitdir` de worktrees resueltos sin escapar, `.git` ilegible, con NUL o FIFO rechazado sin lanzar
ni bloquear, y sin ejecutar subprocesos. Mezcla de entidades: `config.py:48` `allowed_roots` por omisión incluye
`~/Dev/muni`, pero es anterior a este release (`git diff 69497aa..f30621c -- src/xeon_rc/config.py` solo añade
`traspaso_roots`); no es bloqueante aquí y se informa como pendiente para César.
Tests: `tests/test_paneles_raices.py:33-172` (incluidos `:164` NUL y `:172` FIFO);
`tests/test_traspaso.py:292,308,324,357,380`.
Verificación: `uv run pytest -q -p no:cacheprovider tests/test_paneles_raices.py tests/test_traspaso.py`

## Cierre A — limpieza previa al merge (la hace el arquitecto tras `revisar` con salida 0; no el constructor)

Origen: César, 10-dic, en el encargo de cierre de PR («si la PR arrastra `.superpowers/` versionado, sácalo con
`git rm --cached` antes de fusionar»), y la regla del 2-dic «los planes no se versionan». El repo es privado
(`gh repo view … --json visibility` = PRIVATE); la historia conserva los planes viejos y reescribirla queda fuera de
alcance (lo decide César). Al avanzar `main`, Git borrará los `.superpowers/` versionados del checkout principal y de
los worktrees que traigan `develop`: se anota en el informe. Los scripts de la skill no hacen `git add`/`git commit`
sobre `.superpowers/` (comprobado con `grep -nE 'git .*(add|commit).*superpowers' scripts/*.sh`: sin resultados).

Orden:
1. `gh pr merge <N> -R buguenocesar92/xeon-rc-orchestrator --merge --match-head-commit "$(git rev-parse fix/xrc-cd-guarda-reinstalar)"` (PR de la Tarea 2).
2. `git fetch origin && git switch -c chore/release-030-limpieza origin/develop && BASE=$(git rev-parse HEAD)`; comprobar
   que el merge de la Tarea 2 es ancestro de HEAD.
3. `git merge --no-edit origin/main` (no cambia el árbol: `git merge-tree --write-tree origin/develop origin/main` =
   árbol de develop).
4. `git rm -r -q --cached .superpowers && printf '.superpowers/\n' >> .gitignore && git add .gitignore && git commit -m "Deja de versionar .superpowers: los planes no se versionan"`
   (commit normal, sin `--only`, sin `git add -A` ni `git add .`).
5. `git push -u origin chore/release-030-limpieza`.
6. `gh pr create -R buguenocesar92/xeon-rc-orchestrator --base develop --head chore/release-030-limpieza --title "Deja de versionar los planes" --body "Saca .superpowers del índice y lo ignora; trae el merge de la release anterior para que main quede contenido en develop."`.
7. `gh pr merge <N> -R buguenocesar92/xeon-rc-orchestrator --merge --match-head-commit "$(git rev-parse HEAD)"`.
8. Aceptación (abajo).
Aceptación: `test "$(git ls-tree -r --name-only HEAD -- .superpowers | wc -l)" -eq 0 && grep -qx '.superpowers/' .gitignore && test -z "$(git diff --stat "$BASE" HEAD -- . ':!.superpowers' ':!.gitignore')"`
(en el Cierre, sobre `origin/develop`, solo las dos primeras comprobaciones).

## Verificación final

`command -v tmux >/dev/null || { echo 'falta tmux'; false; } && uv sync --frozen && out=$(mktemp) && { PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -rs -p no:cacheprovider >"$out"; rc=$?; cat "$out"; test $rc -eq 0 && ! grep -qiE '\bskipped\b' "$out"; } && uv run ruff check . && uv run ruff format --check . && { ok=1; for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f" || { echo "sintaxis: $f"; ok=0; }; done; test "$ok" = 1; } && { command -v shellcheck >/dev/null || { echo 'falta shellcheck'; false; }; } && shellcheck install.sh scripts/*.sh termux/*.sh`
Si falta shellcheck se reporta como bloqueo (está instalado en el host: `/usr/bin/shellcheck`).
(los pasos de `.github/workflows/ci.yml:64-76` más `ruff format --check`; el CI de GitHub no corre: Actions de la
cuenta sin facturación y el runner self-hosted del Xeon apagado desde el 2-dic; César aceptó la suite local como
evidencia).

## Cierre B — fusión del release (arquitecto)

Solo con salida 0 de `revisar` (revisor opus) y después de Cierre A, siempre:
1. En `/home/cesar/ai-worktrees/xrc-release-030`, con `git status --porcelain --untracked-files=no` vacío:
   `git fetch origin && D=$(git rev-parse origin/develop) && git switch --detach "$D"`; repetir la verificación final y la
   aceptación de Cierre A (solo `ls-tree` y `.gitignore`) y la verificación de la Tarea 4 con el rango `69497aa.."$D"`.
2. `test "$(gh api repos/buguenocesar92/xeon-rc-orchestrator/compare/main...develop --jq .behind_by)" -eq 0`.
3. `gh pr merge 7 -R buguenocesar92/xeon-rc-orchestrator --merge --match-head-commit "$D"` (merge commit, sin squash,
   sin `--delete-branch`, nunca `--admin`). Si GitHub lo rechaza por checks requeridos, detenerse y reportar.

## Revisión

`ARQ_COMPUERTA_ENTREGA=0 CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus ARQUITECTO_CADENA=claude ARQ_REPLAN_AUTO=0 bash $S/claude-arquitecto.sh revisar xrc-release-030`
(compuerta de entrega apagada con `compuerta-apagada-20261210.md`: sin CI en GitHub). El informe nombra la casa y el
modelo que aprobó; si no fue Claude/Opus (`consultas.log`), no se pasa al Cierre B.

## Sellado forzado (César, 10-dic)

Tras 5 rondas de crítica Opus quedaron solo objeciones de precisión (comandos y orden), todas incorporadas en este
texto; se sella con `ARQ_CRITICA_PLAN=0` según el brief del 10-dic.

## Reglas de trabajo

- Sin Docker. No cambies `CARGA_MAX_*` ni otra variable de carga-segura.
- No toques el checkout principal `~/Dev/personal/xeon-rc-orchestrator` (lo usa el CD).

## Fuera de alcance

- Funcionalidad nueva o refactor no pedido por la revisión.
- Escribir `~/.local/state/xeon-rc-orchestrator-cd/desplegado`, correr `install.sh` en el checkout principal, instalar
  o reiniciar el bot a mano, tocar `~/.config/xeon-rc-orchestrator/env` o la credencial de Telegram.
- Reactivar el CI del Xeon o la facturación de Actions.
- Convertir las guardas de texto de `test_cd_units.py`/`test_python_fijado.py` en pruebas de comportamiento, salvo
  que el revisor lo exija.

PLAN_LISTO
